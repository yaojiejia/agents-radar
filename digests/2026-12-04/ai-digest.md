# 📡 AI Ecosystem Digest — 2026-12-04

> Generated 2026-12-03 21:59 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 158,003 | 23 | 1 | 0 | 2 |
| [OpenAI Codex](https://github.com/openai/codex) | 137,252 | 16 | 3 | 50 | 10 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,565 | 0 | 0 | 2 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,500 | 18 | 7 | 0 | 4 |
| [OpenCode](https://github.com/anomalyco/opencode) | 230,874 | 35 | 10 | 5 | 1 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,103 | 15 | 5 | 8 | 3 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 395,623 | 157 | 84 | 197 | 1 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 268,070 | 25 | 10 | 9 | 0 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,135 | 44 | 13 | 42 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,356 | 26 | 17 | 37 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 137,160 | 26 | 20 | 24 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 189,012 | 6 | 7 | 8 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,436 | 37 | 25 | 84 | 1 |
| [Unsloth](https://github.com/unslothai/unsloth) | 80,704 | 29 | 3 | 270 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,225 | 2 | 6 | 2 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,619 | 19 | 6 | 2 | 0 |

---

## ✨ Highlights

- **Claude Code** released versions [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336) and [v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335).
- **OpenAI Codex** made significant progress with the merged PRs including [#65580](https://github.com/openai/codex/pull/65580) to refresh custom status lines and [#65578](https://github.com/openai/codex/pull/65578) to track legacy CLI config overrides.
- **OpenClaw** released version [v2026.12.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2) and merged multiple PRs addressing UI and connectivity fixes.
- **Qwen Code** saw high activity with new issues like [#19056](https://github.com/QwenLM/qwen-code/issues/19056) regarding CI failures, generating notable interest with 44 comments.
- **LiteLLM** encountered several reported bugs including [#55987](https://github.com/BerriAI/litellm/issues/55987) related to message redaction, capturing user attention with 3 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 158,003 · **Open issues:** 16,113 · **Last push:** <1h ago

On December 4, 2026, Claude Code released version 2.1.336, which introduced hooks and a status line for settings managed in Anthropic's Enterprise Admin Console, along with support for base URLs on multiple cloud connections. Version 2.1.335 added the command `claude mcp add --web` for terminal users to add remote MCP servers as connectors and improved usability with tab completion for various commands. No pull requests were merged on this day, but several new issues were reported, notably issue #113656, which requests a feature to continue sessions across accounts without a prompt, and #113831, highlighting a bug where nearly 50% of the weekly Ultra limit was consumed within four hours without any activity.

#### 🚀 New Releases
- [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336) v2.1.336
- [v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335) v2.1.335

#### 🐛 New Issues
- [#113656](https://github.com/anthropics/claude-code/issues/113656) [FEATURE] Setting to continue a session after switching between my two accounts, without the "This session belongs to another account" prompt `enhancement` `platform:windows` `area:auth` 💬2
- [#113831](https://github.com/anthropics/claude-code/issues/113831) [BUG] ~50% of weekly Ultra limit used in under 4 hours with no activity, and no way to trace it `bug` `platform:macos` `area:cost` 💬2
- [#113695](https://github.com/anthropics/claude-code/issues/113695) Desktop (Code tab) 18.19841: typing/scrolling stalls — per-update scan over all held sessions incl. ~10k archived ones `bug` `platform:macos` `performance` `area:desktop` 💬2
- [#113844](https://github.com/anthropics/claude-code/issues/113844) [FEATURE] Use UUIDv7 for newly created session IDs `enhancement`
- [#113805](https://github.com/anthropics/claude-code/issues/113805) [BUG] Any settings `permissions.defaultMode` overrides the mode a session inherits (`--inherit-permission-mode`), so agent-view sessions lose the parent's permission mode `bug` `has repro` `platform:linux` `area:permissions` 💬1
- [#113839](https://github.com/anthropics/claude-code/issues/113839) [BUG] Scheduled tasks: API trigger token can't be generated `bug` `has repro` `platform:macos` `regression`
- [#113856](https://github.com/anthropics/claude-code/issues/113856) [BUG] Unrequested "__warming_v7__" / "__warming_v8__" sessions appear on my account, apparently counted against usage limits `bug` `platform:windows` `area:cost` `area:desktop`
- [#113855](https://github.com/anthropics/claude-code/issues/113855) [BUG] Desktop Code tab: built-in Artifact tool retracted mid-session as "replaced" by claude-artifacts, which cannot open anything, while Artifact stays in the tools array `bug` `platform:macos` `area:tools` `area:mcp`
- [#113853](https://github.com/anthropics/claude-code/issues/113853) [FEATURE] Desktop: comment on a selected region of a PDF in the file pane and send it to Claude `enhancement` `area:desktop`
- [#113854](https://github.com/anthropics/claude-code/issues/113854) [BUG] Desktop Code tab: new "New" unread divider; sessions open at last-read position and no longer auto-scroll to bottom `bug` `has repro` `platform:windows` `regression`
- [#113852](https://github.com/anthropics/claude-code/issues/113852) [BUG] `claude remote-control` (server mode) exits after a <3 min network outage, and the sessions it served cannot be brought back `bug` `platform:macos` `area:networking`
- [#113851](https://github.com/anthropics/claude-code/issues/113851) Agent is unable to show user a multi-step interactive questionnaire card `bug` `area:tools`
- [#113850](https://github.com/anthropics/claude-code/issues/113850) [Bug] Safeguard Incorrectly Blocks Benign Test and PR Requests `bug` `platform:macos` `area:security`
- [#113849](https://github.com/anthropics/claude-code/issues/113849) Summarized thinking sometimes shows the summarizer refusing instead of a summary `bug` `area:model`
- [#113848](https://github.com/anthropics/claude-code/issues/113848) Remote Control fails silently when the Claude Code sign-in expires, and the only fix needs physical access to the machine `enhancement` `platform:macos` `area:auth`
- [#113785](https://github.com/anthropics/claude-code/issues/113785) [Opus 5.5 Medium] Ignored stop request, made homeserver to overheat, casing popped open due to heat `bug` `platform:linux` `area:model` `model`
- [#113847](https://github.com/anthropics/claude-code/issues/113847) [Bug] Opus 5.5 safeguards flag non-cybersecurity session with false positive [cyber] API error `bug` `duplicate` `platform:macos` `area:model`
- [#113846](https://github.com/anthropics/claude-code/issues/113846) You really need to get the "Bypass Permissions" issue straightened out on Windo… `bug` `platform:windows` `area:permissions`
- [#113845](https://github.com/anthropics/claude-code/issues/113845) What happened: Project settings have no scheduled tasks toggle. Scheduled tasks… `bug` `platform:macos`
- [#113843](https://github.com/anthropics/claude-code/issues/113843) [DOCS] plugins/README.md and issue template link to legacy docs.claude.com URLs and a deprecated npm install `bug` `documentation` `area:docs`
- [#113842](https://github.com/anthropics/claude-code/issues/113842) [FEATURE] Desktop: keep Browser pane history per session and restore tabs lost when a dev server stops `enhancement` `area:desktop`
- [#113841](https://github.com/anthropics/claude-code/issues/113841) Vou cancelar o plano, pois está cada vez menos uso, sério! `bug` `area:cost`
- [#113840](https://github.com/anthropics/claude-code/issues/113840) [BUG] Cowork tool-server mode: plugin hooks can't identify the user (CLAUDE_CODE_USER_EMAIL unset, no oauthAccount in ~/.claude.json) `bug` `has repro` `area:auth` `area:hooks`

#### 🔒 Closed Issues
- [#113785](https://github.com/anthropics/claude-code/issues/113785) [Opus 5.5 Medium] Ignored stop request, made homeserver to overheat, casing popped open due to heat

### OpenAI Codex (`openai/codex`)

**Stars:** 137,252 · **Open issues:** 29,435 · **Last push:** <1h ago

On December 4, 2026, the latest release of OpenAI Codex included multiple updates to the Rust library, with versions ranging from rust-v0.175.0-alpha.17 to rust-v0.175.0-alpha.26. Among the key changes merged today, significant enhancements include the groundwork for caching web search metadata per turn (#65571), improvements in multi-agent skill guidance (#65551), and simplifications in the configuration tests to promote easier management across core features (#65540). Notably, a newly raised issue highlights a bug where homebrew-installed Codex prompts users to upgrade unnecessarily when already current (#65485).

#### 🚀 New Releases
- [rust-v0.175.0-alpha.26](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.26) 0.175.0-alpha.26
- [rust-v0.175.0-alpha.25](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.25) 0.175.0-alpha.25
- [rust-v0.175.0-alpha.24](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.24) 0.175.0-alpha.24
- [rust-v0.175.0-alpha.23](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.23) 0.175.0-alpha.23
- [rust-v0.175.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.22) 0.175.0-alpha.22
- [rust-v0.175.0-alpha.21](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.21) 0.175.0-alpha.21
- [rust-v0.175.0-alpha.20](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.20) 0.175.0-alpha.20
- [rust-v0.175.0-alpha.19](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.19) 0.175.0-alpha.19
- [rust-v0.175.0-alpha.18](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.18) 0.175.0-alpha.18
- [rust-v0.175.0-alpha.17](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.17) 0.175.0-alpha.17

#### ✅ Merged PRs
- [#65580](https://github.com/openai/codex/pull/65580) Refresh custom status lines on input changes and retry reads
- [#65578](https://github.com/openai/codex/pull/65578) Track legacy CLI config override usage
- [#65577](https://github.com/openai/codex/pull/65577) Cap MCP planned actions in synchronous Guardian reviews
- [#65575](https://github.com/openai/codex/pull/65575) Deduplicate agent configuration tests
- [#65572](https://github.com/openai/codex/pull/65572) Show long first WebSocket retry waits
- [#65571](https://github.com/openai/codex/pull/65571) Lay groundwork for caching web search metadata per turn
- [#65570](https://github.com/openai/codex/pull/65570) Record request authorization denials in turn analytics
- [#65569](https://github.com/openai/codex/pull/65569) Skip Guardian history checkpoints for reviewer forks
- [#65564](https://github.com/openai/codex/pull/65564) Allow per-model overrides of the Code Mode tool catalog format
- [#65563](https://github.com/openai/codex/pull/65563) Scope `--approve-for-me` to the initial conversation
- [#65562](https://github.com/openai/codex/pull/65562) Consolidate configuration layer tests
- [#65561](https://github.com/openai/codex/pull/65561) Consolidate keymap and notice config edit tests
- [#65560](https://github.com/openai/codex/pull/65560) Emit a turn milestone when a matching direct Apps tool starts
- [#65555](https://github.com/openai/codex/pull/65555) Simplify MCP config tests with shared fixtures
- [#65554](https://github.com/openai/codex/pull/65554) Consolidate network permission configuration tests
- [#65552](https://github.com/openai/codex/pull/65552) Parameterize web search and service tier config tests
- [#65551](https://github.com/openai/codex/pull/65551) Keep hosted multi-agent skill guidance with custom mode hints
- [#65550](https://github.com/openai/codex/pull/65550) Deduplicate setup in managed config tests
- [#65545](https://github.com/openai/codex/pull/65545) Simplify permission profile test setup
- [#65544](https://github.com/openai/codex/pull/65544) Deduplicate agent and MCP configuration tests
- [#65540](https://github.com/openai/codex/pull/65540) Share base configuration loaders across core tests
- [#65533](https://github.com/openai/codex/pull/65533) Simplify requirements and TUI config test fixtures
- [#65531](https://github.com/openai/codex/pull/65531) Skip guardian history checkpoints in reviewer compaction
- [#65527](https://github.com/openai/codex/pull/65527) Keep the last duplicate channel description in Guardian routing
- [#65522](https://github.com/openai/codex/pull/65522) Ignore unrouted channel descriptions in Guardian housekeeping
- [#65520](https://github.com/openai/codex/pull/65520) Truncate oversized Guardian channel descriptions
- [#65518](https://github.com/openai/codex/pull/65518) Wait for Codex CLI exit in the TypeScript turn failure test
- [#65517](https://github.com/openai/codex/pull/65517) Organize configuration tests by behavior in `codex-config`
- [#65514](https://github.com/openai/codex/pull/65514) Group core configuration tests by behavior
- [#65511](https://github.com/openai/codex/pull/65511) Split core configuration tests into focused modules
- [#65510](https://github.com/openai/codex/pull/65510) Deduplicate config layer loader test setup
- [#65505](https://github.com/openai/codex/pull/65505) Move worktree hook tests into the config loader crate
- [#65500](https://github.com/openai/codex/pull/65500) Move project trust tests into the config loader
- [#65499](https://github.com/openai/codex/pull/65499) Move config layer selection and discovery tests to codex-config
- [#65498](https://github.com/openai/codex/pull/65498) Move cloud config layer tests into `codex-config`
- [#65496](https://github.com/openai/codex/pull/65496) Move macOS managed preferences loader tests to `codex-config`
- [#65494](https://github.com/openai/codex/pull/65494) Move config layer precedence tests to `codex-config`
- [#65493](https://github.com/openai/codex/pull/65493) Expose the startup tool allowlist on `CodexThread`
- [#65492](https://github.com/openai/codex/pull/65492) Move managed requirements unit tests into codex-config
- [#65488](https://github.com/openai/codex/pull/65488) Move config diagnostic tests into `codex-config`
- [#65486](https://github.com/openai/codex/pull/65486) Move MCP and permission profile TOML tests to `codex-config`
- [#65484](https://github.com/openai/codex/pull/65484) Move `ConfigToml` parsing tests into `codex-config`
- [#65483](https://github.com/openai/codex/pull/65483) Move TUI config parsing tests to `codex-config`
- [#65479](https://github.com/openai/codex/pull/65479) Ground Guardian v3 authorization in original instructions
- [#65473](https://github.com/openai/codex/pull/65473) Respect thread auto-compaction settings in background compaction
- [#65472](https://github.com/openai/codex/pull/65472) Exclude the config fixture from Bazel core library sources
- [#65469](https://github.com/openai/codex/pull/65469) Reuse ConfigFixture in permission profile loader tests
- [#65463](https://github.com/openai/codex/pull/65463) Share setup for managed permission profile tests
- [#65438](https://github.com/openai/codex/pull/65438) Preserve model-facing ID aliases across workers and forks
- [#65434](https://github.com/openai/codex/pull/65434) Require explicit tool targets in multi-environment turns

#### 🐛 New Issues
- [#65485](https://github.com/openai/codex/issues/65485) Homebrew-installed Codex repeatedly prompts to upgrade when the cask is already current `bug` `TUI` `CLI` 💬3
- [#65455](https://github.com/openai/codex/issues/65455) [macOS desktop 33106] An active Local scheduled run displays the saved prompt twice before it has a result `bug` `app` `automations` 💬2
- [#65566](https://github.com/openai/codex/issues/65566) Repeated cyber safety blocks interrupt authorized code reviews `bug` `code-review` `CLI` `safety-check` 💬2
- [#65422](https://github.com/openai/codex/issues/65422) Clipboard copies do not reach the attached Herdr viewer when only HC_TERMINAL_ID identifies the session `bug` `TUI` `CLI` `remote` 💬2
- [#65556](https://github.com/openai/codex/issues/65556) TUI: offer a keyboard action to open a local Markdown image when only its alt text is shown `enhancement` `TUI` `CLI` 💬2
- [#65558](https://github.com/openai/codex/issues/65558) codex exec: explicit -m rejected as "not in accessible catalog" on a ChatGPT account that can use the same model in a newer CLI; default run does not surface the actual model `bug` `exec` `CLI` 💬2
- [#65579](https://github.com/openai/codex/issues/65579) [Android Remote][Ubuntu] Completed chats stay locked by an idle app-server and cannot resume on either client `bug` `app-server` `remote` 💬1
- [#65576](https://github.com/openai/codex/issues/65576) Dazed and Confused `bug` `app` `safety-check` 💬1
- [#65574](https://github.com/openai/codex/issues/65574) [Windows] PDF preview path bar flickers as the leading ellipsis appears and disappears `bug` `windows-os` `app` 💬1
- [#65567](https://github.com/openai/codex/issues/65567) TUI `/goal` errors show only "thread/goal/set failed in TUI" and drop the server's reason (e.g. "no goal exists") `bug` `TUI` `CLI` `app-server` 💬1
- [#65573](https://github.com/openai/codex/issues/65573) Bring regular conversational ChatGPT into Codex with local file access and shared project memory `enhancement` `app` `subagent` `memory` 💬1
- [#65568](https://github.com/openai/codex/issues/65568) communication between dot, codex and chat. 2 way. `enhancement` `app` `subagent` `app-server` 💬1
- [#65581](https://github.com/openai/codex/issues/65581) Feature request: A built-in Design System workspace for Codex Pro `enhancement` `app` `memory`
- [#65565](https://github.com/openai/codex/issues/65565) Codex subagent thresholds by subscription tier `enhancement` `rate-limits` `app` `subagent`
- [#65423](https://github.com/openai/codex/issues/65423) Pasting two PNGs from File Explorer attaches only one image in Codex CLI `bug` `windows-os` `TUI` `CLI`
- [#65346](https://github.com/openai/codex/issues/65346) TUI prints “Stop the current turn” when quitting an idle session `bug` `TUI` `CLI`

#### 🔒 Closed Issues
- [#65485](https://github.com/openai/codex/issues/65485) Homebrew-installed Codex repeatedly prompts to upgrade when the cask is already current
- [#36804](https://github.com/openai/codex/issues/36804) codex exec --json: OTEL tool_result traces splice raw multi-line tool stdout into stderr, so stderr can carry text indistinguishable from the NDJSON protocol
- [#43151](https://github.com/openai/codex/issues/43151) macOS desktop renderer stalls and reconnects while reasoning summaries update

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,565 · **Open issues:** 787 · **Last push:** 3h ago

On December 4, 2026, Gemini CLI released version v0.73.0-nightly.20261203.gd2d10b90a, which includes a crucial update that introduces a time limit to web searches, stopping retries upon abort, contributed by @sanvisasanapuri. Additionally, the team merged two significant pull requests: #30598, which cherry-picked fixes to create version v0.73.0-preview.3, and #30593, which updated version v0.72.0 to v0.72.1 with similar adjustments. There were no new issues reported in the last 24 hours, marking a stable day for the project.

#### 🚀 New Releases
- [v0.73.0-nightly.20261203.gd2d10b90a](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261203.gd2d10b90a) Release v0.73.0-nightly.20261203.gd2d10b90a

#### ✅ Merged PRs
- [#30598](https://github.com/google-gemini/gemini-cli/pull/30598) fix(patch): cherry-pick d2d10b9 to release/v0.73.0-preview.2-pr-30415 to patch version v0.73.0-preview.2 and create version 0.73.0-preview.3
- [#30593](https://github.com/google-gemini/gemini-cli/pull/30593) fix(patch): cherry-pick d2d10b9 to release/v0.72.0-pr-30415 to patch version v0.72.0 and create version 0.72.1

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,500 · **Open issues:** 2,192 · **Last push:** 1h ago

On December 4, 2026, GitHub Copilot CLI released version 1.0.121-0, introducing the ability to install marketplace plugins from HTTPS ZIP archives with optional SHA-256 verification and enhancing the dashboard experience by unifying `/settings` and `/config`. Additionally, version 1.0.120 added the `--extension-preload` flag for loading trusted Node.js modules, improving usability for local CLI sessions. Noteworthy bug fixes included preventing duplicate MCP policy warnings and ensuring correct warnings on non-interactive runs. Among new issues, #5651 emerged as a notable concern, addressing the repeated need for interactive re-sign-in for remote MCP servers due to issues with OAuth credentials.

#### 🚀 New Releases
- [v1.0.121-0](https://github.com/github/copilot-cli/releases/tag/v1.0.121-0) 1.0.121-0
- [v1.0.120](https://github.com/github/copilot-cli/releases/tag/v1.0.120) 1.0.120
- [v1.0.120-2](https://github.com/github/copilot-cli/releases/tag/v1.0.120-2) 1.0.120-2
- [v1.0.120-1](https://github.com/github/copilot-cli/releases/tag/v1.0.120-1) 1.0.120-1

#### 🐛 New Issues
- [#5667](https://github.com/github/copilot-cli/issues/5667) . `triage` `invalid` 💬1
- [#5651](https://github.com/github/copilot-cli/issues/5651) Remote MCP servers repeatedly require interactive re-sign-in: persisted OAuth credentials become unreadable, cached refresh grants are lost `triage:needs-human` 💬1
- [#5655](https://github.com/github/copilot-cli/issues/5655) `preToolUse` and `permissionRequest` report different `toolName` for the same MCP tool call (`server-tool` vs `server/tool`), so one matcher can't cover both `area:plugins` `area:mcp` 💬1
- [#5669](https://github.com/github/copilot-cli/issues/5669) Feature request: setting to raise the 50 image per session limit (for example to 500) `triage`
- [#5668](https://github.com/github/copilot-cli/issues/5668) Download the Copilot Desktop App `triage`
- [#5666](https://github.com/github/copilot-cli/issues/5666) Restore option to show full, persistent reasoning output (not a 2-line rolling summary) `triage`
- [#5665](https://github.com/github/copilot-cli/issues/5665) Recurring /every schedule silently misses trigger despite active session on macOS `triage`
- [#5662](https://github.com/github/copilot-cli/issues/5662) [Windows] --sandbox gives powershell an open stdin pipe, causing pathless rg to block indefinitely and stall session completion `triage`
- [#5664](https://github.com/github/copilot-cli/issues/5664) Final answer hidden: Opus 5.5 `narration` block shown as reasoning, and since 1.0.118 task_complete summary no longer repeats it `triage`
- [#5663](https://github.com/github/copilot-cli/issues/5663) Copying text removes spaces at the beginning of lines `triage`
- [#5661](https://github.com/github/copilot-cli/issues/5661) OTel: document and stabilise gen_ai.tool.call.arguments schema per built-in tool `triage`
- [#5660](https://github.com/github/copilot-cli/issues/5660) OTel: emit url.full/server.address and file.path on execute_tool spans without full content capture `triage`
- [#5658](https://github.com/github/copilot-cli/issues/5658) OTel: emit provenance (source, path, SHA-256) for loaded hooks, skills, custom agents, plugins and MCP configs `triage`
- [#5659](https://github.com/github/copilot-cli/issues/5659) OTel: include MCP server transport, command and remote host on mcp.server.lifecycle events `triage`
- [#5657](https://github.com/github/copilot-cli/issues/5657) OTel: emit active permission mode and per-call approval outcome (auto-approved / user-approved / denied) `triage`
- [#5656](https://github.com/github/copilot-cli/issues/5656) host.publishSession fails with "published session metadata conflicts with its catalog identity" when workspace.yaml cwd diverges from AHP catalog working_directory `area:sessions` `area:platform-windows`
- [#5654](https://github.com/github/copilot-cli/issues/5654) `--resume` holds the entire events.jsonl in native memory: grows ~3 KB/event, reaches 13 GB (synthetic repro included) `area:sessions`
- [#5653](https://github.com/github/copilot-cli/issues/5653) OTel: `chat` span trace context is not propagated to outbound model requests (missing `traceparent` on `llmInference.httpRequestStart` / model HTTP headers) `area:non-interactive`

#### 🔒 Closed Issues
- [#5577](https://github.com/github/copilot-cli/issues/5577) v1.0.115 remote CLI session switch hangs with reported memory leak and an auth-change log storm
- [#4805](https://github.com/github/copilot-cli/issues/4805) Sessions become unrevivable: a stale `inuse.<pid>.lock` from a crashed host is never reclaimed on open
- [#3430](https://github.com/github/copilot-cli/issues/3430) Esc in /tasks overlay also dismisses active question prompt
- [#5667](https://github.com/github/copilot-cli/issues/5667) .
- [#4032](https://github.com/github/copilot-cli/issues/4032) AI Credit Usage for uninstalling a plugin.
- [#924](https://github.com/github/copilot-cli/issues/924) session list is painfull to go though with only 10 items
- [#5632](https://github.com/github/copilot-cli/issues/5632) Google Workspace MCP: no way to provide a confidential OAuth client secret ("client_secret is missing" after #4606 fix)

### OpenCode (`anomalyco/opencode`)

**Stars:** 230,874 · **Open issues:** 4,201 · **Last push:** <1h ago

On December 4, 2026, OpenCode released version 2.4.4, introducing key features such as Custom Model Responses in HTTP Hooks, which enables plugins to respond directly to model HTTP requests, as well as a new pop-out settings window with a live color swatch theme picker. Significant merged pull requests included fixes for Safari display of legal pages, improvements to handling lost reply streams in MCP tool calls, and ensuring agent() and llm() are only offered when an implementation is registered. Notably, a new issue has arisen regarding a malfunctioning feature, referenced as no funsiona, garnering eight comments and indicating user frustration. Additional critical bugs related to session management and desktop permissions have also been reported, highlighting areas that may require urgent attention.

#### 🚀 New Releases
- [v2.4.4](https://github.com/anomalyco/opencode/releases/tag/v2.4.4) v2.4.4

#### ✅ Merged PRs
- [#68124](https://github.com/anomalyco/opencode/pull/68124) fix(site): print the legal pages correctly in Safari
- [#68117](https://github.com/anomalyco/opencode/pull/68117) docs(enterprise): hardening template for managed fleets
- [#68068](https://github.com/anomalyco/opencode/pull/68068) fix(core): fail an MCP tool call whose reply stream is lost instead of waiting for the deadline
- [#67381](https://github.com/anomalyco/opencode/pull/67381) fix(core): offer agent() and llm() only when an implementation is registered
- [#67070](https://github.com/anomalyco/opencode/pull/67070) fix(core): stop a machine process whose output can't be resumed

#### 🐛 New Issues
- [#67994](https://github.com/anomalyco/opencode/issues/67994) no funsiona `triaging` `type/bug` `area/network` 💬8
- [#68057](https://github.com/anomalyco/opencode/issues/68057) [BUG] Usage with deepskeek v4.1 Flash 1017 `pending close` `triaging` `type/bug` `area/service` 💬5
- [#68060](https://github.com/anomalyco/opencode/issues/68060) V2 drops unsigned thinking blocks for Anthropic-compatible providers, with no config to keep them `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬3
- [#67916](https://github.com/anomalyco/opencode/issues/67916) core(jobs): subagent job stays running after the child session completes successfully `type/bug` `area/core` `version/v2` `platform/windows` 💬3
- [#68056](https://github.com/anomalyco/opencode/issues/68056) [BUG]: Desktop permission modal replaces the request on screen instead of queueing FIFO `pending close` `triaging` `type/bug` `area/desktop` 💬3
- [#68040](https://github.com/anomalyco/opencode/issues/68040) Desktop: permission prompt for a long command fills the window and can't be scrolled `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬3
- [#68115](https://github.com/anomalyco/opencode/issues/68115) tui: option to show the session's agent in the tab subtitle `type/feature` `area/tui` `version/v2` `platform/linux` 💬2
- [#68116](https://github.com/anomalyco/opencode/issues/68116) Session auto-title can overwrite a manual rename to the same text `status/repro-simulated` 💬2
- [#68109](https://github.com/anomalyco/opencode/issues/68109) core: interrupted retry backoff or restart can leave an assistant step open `status/repro-simulated` 💬2
- [#68119](https://github.com/anomalyco/opencode/issues/68119) [FEATURE]: desktop: show project icons on session rows in New navigation `triaging` `type/bug` `area/desktop` `version/v2` 💬2
- [#68096](https://github.com/anomalyco/opencode/issues/68096) tui: redo leaves the undone prompt in the composer `status/repro-simulated` 💬2
- [#68076](https://github.com/anomalyco/opencode/issues/68076) core: a declined tool does not abort its running sibling `status/repro-simulated` 💬2
- [#68088](https://github.com/anomalyco/opencode/issues/68088) core: moving an idle session starts an unsolicited model turn `status/repro-simulated` 💬2
- [#68084](https://github.com/anomalyco/opencode/issues/68084) tui: an escape armed in one run interrupts the next run on its first press `status/repro-simulated` 💬2
- [#68078](https://github.com/anomalyco/opencode/issues/68078) core: deleting or moving a session leaves pending forms and permissions unanswerable `reproduced` 💬2
- [#68072](https://github.com/anomalyco/opencode/issues/68072) core: duplicate caller-supplied permission request ID returns 500 instead of 409 `reproduced` 💬2
- [#67992](https://github.com/anomalyco/opencode/issues/67992) Nothing happens after message 'Model does not support image modality' `triaging` `type/bug` `area/providers` `platform/windows` 💬2
- [#68058](https://github.com/anomalyco/opencode/issues/68058) tui: reasoning expand renders the whole thinking block inline with no height bound `type/feature` `area/tui` `version/v2` `platform/linux` 💬2
- [#68025](https://github.com/anomalyco/opencode/issues/68025) New question UI can submit a hovered option instead of the typed answer `type/bug` `status/repro-simulated` `area/web` `version/v2` 💬2
- [#68049](https://github.com/anomalyco/opencode/issues/68049) Automations labels a cron schedule that skips :45 as Every 15 minutes `type/bug` `status/repro-simulated` `area/web` `version/v2` 💬2
- [#68048](https://github.com/anomalyco/opencode/issues/68048) desktop: session tab list stops persisting after launch, restart restores a stale strip `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#68001](https://github.com/anomalyco/opencode/issues/68001) tui: pasted Windows screenshot paths are not resolved as attachments in WSL `type/bug` `status/repro-simulated` `area/tui` `version/v2` 💬2
- [#68121](https://github.com/anomalyco/opencode/issues/68121) desktop: Go provider not grouped under the Console account header in the model picker `type/bug` `area/desktop` `inference/go` `version/v2` 💬1
- [#68110](https://github.com/anomalyco/opencode/issues/68110) core: SharedCache ages a slow load's result from load start instead of delivery `bug` `core` `status/repro-plausible` 💬1
- [#68089](https://github.com/anomalyco/opencode/issues/68089) core: a prompt admitted during delete starts a new turn and hangs DELETE 💬1
- [#68105](https://github.com/anomalyco/opencode/issues/68105) web: no way to show local images inline in chat over remote connections (markdown media 401, tool images collapsed) `type/feature` `area/web` `version/v2` `platform/windows` 💬1
- [#68101](https://github.com/anomalyco/opencode/issues/68101) app: a timed-out provider or agent catalog read never retries, so a draft holds Enter forever `status/repro-plausible` 💬1
- [#68087](https://github.com/anomalyco/opencode/issues/68087) tui: add vision indicator for image/screenshot-capable models `type/feature` `area/tui` `version/v2` `platform/macos` 💬1
- [#68070](https://github.com/anomalyco/opencode/issues/68070) fs.read API returns FileNotFoundError for existing files with non-ASCII (Cyrillic) path on Windows; ASCII paths work `triaging` `type/bug` `area/sdk-api` `version/v2` 💬1
- [#68069](https://github.com/anomalyco/opencode/issues/68069) [FEATURE]: count PDFs in the request media budget `type/feature` `area/core` `version/v2` 💬1
- [#68065](https://github.com/anomalyco/opencode/issues/68065) [FEATURE]: desktop: allow sorting pinned threads in the sidebar `type/feature` `area/desktop` `version/v2` 💬1
- [#68066](https://github.com/anomalyco/opencode/issues/68066) [FEATURE]: inline MP3 player for audio files in sessions `type/feature` `area/web` `version/v2` 💬1
- [#68063](https://github.com/anomalyco/opencode/issues/68063) desktop: Go usage meter missing when the opencode group has only free models `type/bug` `status/repro-plausible` `area/providers` `inference/go` 💬1
- [#68055](https://github.com/anomalyco/opencode/issues/68055) [FEATURE]: Offer to widen a permission rule after repeated identical approvals `type/feature` `area/core` `version/v2` `platform/macos` 💬1
- [#68050](https://github.com/anomalyco/opencode/issues/68050) [FEATURE]:Set Context limit `type/support` `area/core` 💬1

#### 🔒 Closed Issues
- [#67994](https://github.com/anomalyco/opencode/issues/67994) no funsiona
- [#67916](https://github.com/anomalyco/opencode/issues/67916) core(jobs): subagent job stays running after the child session completes successfully
- [#68040](https://github.com/anomalyco/opencode/issues/68040) Desktop: permission prompt for a long command fills the window and can't be scrolled
- [#68119](https://github.com/anomalyco/opencode/issues/68119) [FEATURE]: desktop: show project icons on session rows in New navigation
- [#67992](https://github.com/anomalyco/opencode/issues/67992) Nothing happens after message 'Model does not support image modality'
- [#68025](https://github.com/anomalyco/opencode/issues/68025) New question UI can submit a hovered option instead of the typed answer
- [#68049](https://github.com/anomalyco/opencode/issues/68049) Automations labels a cron schedule that skips :45 as Every 15 minutes
- [#68001](https://github.com/anomalyco/opencode/issues/68001) tui: pasted Windows screenshot paths are not resolved as attachments in WSL
- [#65389](https://github.com/anomalyco/opencode/issues/65389) [FEATURE]: run an automation now, or make automation create safe to retry (caller-chosen id)
- [#68050](https://github.com/anomalyco/opencode/issues/68050) [FEATURE]:Set Context limit

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,103 · **Open issues:** 2,637 · **Last push:** <1h ago

On December 4, 2026, Qwen Code released version v0.29.3, which introduced a revamped Web Shell that includes an estimated tooltip for streaming status, a clickable stop button, improved cancel hints, and enhanced Chinese localization. Additionally, the SDK TypeScript version 0.1.44 was published, bundling the latest CLI version. Merged pull requests featured enhancements like idle-guarded bulk delete in Web Shell, clickable multi-option suggestion chips, and configurable navigation fixes when requestAnimationFrame is missing. Among new issues, the most pressing concern is a CI failure related to the live-journal-recovery E2E tests, which throws an error indicating that requestAnimationFrame is undefined due to JSDOM limitations.

#### 🚀 New Releases
- [v0.29.3](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.3) Release v0.29.3
- [sdk-typescript-v0.1.44](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.44) SDK TypeScript Release v0.1.44
- [v0.29.2-nightly.20261202.6a8017e8](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.2-nightly.20261202.6a8017e8) Release v0.29.2-nightly.20261202.6a8017e8

#### ✅ Merged PRs
- [#19073](https://github.com/QwenLM/qwen-code/pull/19073) fix(web-shell): configure turn navigation when requestAnimationFrame is missing
- [#19012](https://github.com/QwenLM/qwen-code/pull/19012) feat(core): run ACP sessions on the event-bus kernel by default
- [#15518](https://github.com/QwenLM/qwen-code/pull/15518) test(feishu): consolidate inbound-file coverage and pin scoped rollback
- [#18922](https://github.com/QwenLM/qwen-code/pull/18922) feat(web-shell): add idle-guarded bulk delete and workspace select-all to sidebar multiselect
- [#18917](https://github.com/QwenLM/qwen-code/pull/18917) feat(web-shell,serve): add clickable overload diagnostics, slow-route hotspots, and non-blocking autofix watch scans
- [#18856](https://github.com/QwenLM/qwen-code/pull/18856) feat(web-shell): add clickable multi-option follow-up suggestion chips
- [#18852](https://github.com/QwenLM/qwen-code/pull/18852) fix(ci): extend visual capture timeout for self-hosted runners
- [#18855](https://github.com/QwenLM/qwen-code/pull/18855) feat(scheduled-tasks): support multiple Channel delivery targets

#### 🐛 New Issues
- [#19056](https://github.com/QwenLM/qwen-code/issues/19056) Main CI failed: E2E Tests — cli/qwen-serve-web-shell-live-journal-recovery.test.ts > … > repairs once after terminal without another mode… `status/needs-triage` `type/bug` 💬44
- [#19126](https://github.com/QwenLM/qwen-code/issues/19126) Main CI failed: Qwen Code CI — scripts/tests/check-failsafe-reports.test.js > … > selects and verifies each whole class assigned to workspace (+11 more) `status/needs-triage` `type/bug` 💬8
- [#19113](https://github.com/QwenLM/qwen-code/issues/19113) bug(managed-agent): Closing one LOCAL Session can block another Session from warming in the same Workspace `priority/P2` `type/bug` `category/core` `scope/session-management` 💬3
- [#19118](https://github.com/QwenLM/qwen-code/issues/19118) main CI red: live-journal-recovery E2E throws requestAnimationFrame is not defined (JSDOM lacks pretendToBeVisual) `priority/P0` `type/bug` `scope/testing` `scope/ci-cd` 💬3
- [#19108](https://github.com/QwenLM/qwen-code/issues/19108) Managed Agent reports extension upload HTTP 413 as invalid runtime attestation `priority/P2` `type/bug` `managed-agent-server` 💬3
- [#19131](https://github.com/QwenLM/qwen-code/issues/19131) ci: every pull_request_target workflow fails at startup repo-wide, blocking all automated review and approval `priority/P1` `status/needs-triage` `status/blocked` `type/bug` 💬2
- [#19129](https://github.com/QwenLM/qwen-code/issues/19129) feat(telemetry): log the likely cause when cached input tokens drop 💬2
- [#19083](https://github.com/QwenLM/qwen-code/issues/19083) Reduce unsolicited metaphors in Qwen4 Max technical replies `type/feature-request` `category/core` `scope/model-performance` `need-discussion` 💬2
- [#19018](https://github.com/QwenLM/qwen-code/issues/19018) Expose composable, typed tool results in Code Mode and the persistent REPL `priority/P2` `type/feature-request` `category/core` `scope/shell` 💬2
- [#19043](https://github.com/QwenLM/qwen-code/issues/19043) Discover Code Mode tools inside exec without a top-level tool_search `priority/P3` `type/feature-request` `category/tools` 💬2
- [#19114](https://github.com/QwenLM/qwen-code/issues/19114) bug(managed-agent): Writer lease keeps renewing after a Hosted Harness work-poll stall `priority/P2` `type/bug` `category/core` `scope/session-management` 💬2
- [#19116](https://github.com/QwenLM/qwen-code/issues/19116) fix(core,serve): follow-up hardening for Rust session scanner timeout cooldown, postinstall execFileSync, and async cache reverify `category/core` `category/performance` `category/security` `scope/session-management` 💬2
- [#19132](https://github.com/QwenLM/qwen-code/issues/19132) Main CI failed: SDK Java — EventTransportMultiNodeGate.theFleetRollsTheFlagBackAndForth (+4 more) `status/needs-triage` `type/bug`
- [#19127](https://github.com/QwenLM/qwen-code/issues/19127) Release Failed for v0.29.4 on 2026-12-03 `type/bug` `status/ready-for-agent` `autofix/approved`
- [#19030](https://github.com/QwenLM/qwen-code/issues/19030) SDK Release Failed for v0.1.44 on 2026-12-03

#### 🔒 Closed Issues
- [#19083](https://github.com/QwenLM/qwen-code/issues/19083) Reduce unsolicited metaphors in Qwen4 Max technical replies
- [#19018](https://github.com/QwenLM/qwen-code/issues/19018) Expose composable, typed tool results in Code Mode and the persistent REPL
- [#19043](https://github.com/QwenLM/qwen-code/issues/19043) Discover Code Mode tools inside exec without a top-level tool_search
- [#18731](https://github.com/QwenLM/qwen-code/issues/18731) Responses reasoning/media conversion has three remaining follow-up regressions
- [#19030](https://github.com/QwenLM/qwen-code/issues/19030) SDK Release Failed for v0.1.44 on 2026-12-03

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

**Stars:** 395,623 · **Open issues:** 9,735 · **Last push:** <1h ago

On December 4, 2026, OpenClaw released version 2026.12.2, introducing notable improvements such as enhanced handling of updates on tight disk spaces and reliable service account installations, which streamline the finalization process during updates. Among the merged pull requests, significant fixes include allowing users to send subsequent messages after a silent reply and refreshing the user interface locales. Additionally, the Gateway has improved responsiveness during provider error handling, ensuring a smoother user experience. A hot new issue emerged regarding SQLite's automatic session maintenance, which is currently failing due to preparation problems, highlighting ongoing challenges within the system.

#### 🚀 New Releases
- [v2026.12.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2) openclaw 2026.12.2

#### ✅ Merged PRs
- [#211733](https://github.com/openclaw/openclaw/pull/211733) fix(wear): let you send the next message after retrying a silent reply
- [#211773](https://github.com/openclaw/openclaw/pull/211773) chore(ui): refresh control ui locales
- [#211753](https://github.com/openclaw/openclaw/pull/211753) fix: disconnect each affected profile once on merge
- [#211759](https://github.com/openclaw/openclaw/pull/211759) fix(ci): keep the hourly retry separation test valid for two-hour jobs
- [#211730](https://github.com/openclaw/openclaw/pull/211730) refactor(meta): use a profile for Muse Spark 1.3 reasoning
- [#211308](https://github.com/openclaw/openclaw/pull/211308) fix(ui): stop refetching a rejected widget document URL on every board update
- [#211745](https://github.com/openclaw/openclaw/pull/211745) fix: keep your place when editing a queued chat message
- [#210897](https://github.com/openclaw/openclaw/pull/210897) feat(acpx): run Google Antigravity through the agy CLI's own ACP server
- [#211727](https://github.com/openclaw/openclaw/pull/211727) fix(agents): bound harness tool error text once, like results
- [#211679](https://github.com/openclaw/openclaw/pull/211679) refactor(media-understanding): one automatic provider order for audio, image and video
- [#211742](https://github.com/openclaw/openclaw/pull/211742) feat(models): apply prepared defaults to profile-owned catalog rows
- [#211751](https://github.com/openclaw/openclaw/pull/211751) chore(i18n): refresh native locales
- [#211728](https://github.com/openclaw/openclaw/pull/211728) fix(voice-call): decide restored inbound calls with the first-webhook admission
- [#210752](https://github.com/openclaw/openclaw/pull/210752) fix: tell scheduled jobs when their reply appears in the conversation
- [#211736](https://github.com/openclaw/openclaw/pull/211736) fix(acp): reopen short chats after a large paste
- [#211345](https://github.com/openclaw/openclaw/pull/211345) fix: verify the jobs saved by live cron QA
- [#211631](https://github.com/openclaw/openclaw/pull/211631) fix: refresh Daybreak access before rejecting a run
- [#211732](https://github.com/openclaw/openclaw/pull/211732) feat(minimax): source M3.1 Flash defaults from a profile
- [#211717](https://github.com/openclaw/openclaw/pull/211717) fix: avoid a false timeout when testing chat after a private child reply
- [#211718](https://github.com/openclaw/openclaw/pull/211718) fix: clear unused exports from the dependency scan
- [#210573](https://github.com/openclaw/openclaw/pull/210573) fix(qa): count the actual parent requests in the visible-child reply test
- [#211719](https://github.com/openclaw/openclaw/pull/211719) improve: read archived transcript stats without scanning retained events
- [#211725](https://github.com/openclaw/openclaw/pull/211725) test(gateway): expect the failure alert in the owning conversation and bound its waits
- [#211697](https://github.com/openclaw/openclaw/pull/211697) refactor(discord): build component and group DM turns through host ingress
- [#211716](https://github.com/openclaw/openclaw/pull/211716) fix(ci): format the macOS startup error properties
- [#211370](https://github.com/openclaw/openclaw/pull/211370) fix: acknowledge a successful Stop in Slack
- [#211671](https://github.com/openclaw/openclaw/pull/211671) fix(prompts): label quoted data by source, not trust
- [#206083](https://github.com/openclaw/openclaw/pull/206083) fix(macOS): explain protected token failures on local Gateways
- [#211715](https://github.com/openclaw/openclaw/pull/211715) fix: wait for the editor before checking mention redo in CI
- [#211677](https://github.com/openclaw/openclaw/pull/211677) fix: keep tool output downloads available when chat refreshes
- [#211698](https://github.com/openclaw/openclaw/pull/211698) fix: verify profile binding after a retired client reconnects
- [#211487](https://github.com/openclaw/openclaw/pull/211487) fix(browser): extension relay screenshots no longer raise the user's window
- [#211713](https://github.com/openclaw/openclaw/pull/211713) refactor(zai): move GLM-5.3's thinking default into a model profile
- [#211368](https://github.com/openclaw/openclaw/pull/211368) fix(qa): test bare goal continuation as a separate turn
- [#211704](https://github.com/openclaw/openclaw/pull/211704) fix: keep login checks from timing out the CLI transport cleanup test
- [#211673](https://github.com/openclaw/openclaw/pull/211673) fix: show automation runs while they are still running
- [#211297](https://github.com/openclaw/openclaw/pull/211297) fix(ios): clear share-sheet findings from the dead-code scan
- [#211708](https://github.com/openclaw/openclaw/pull/211708) chore(i18n): refresh native locales
- [#211703](https://github.com/openclaw/openclaw/pull/211703) fix(agents): refuse owner-only tool calls at the turn gate, not inside tools
- [#209432](https://github.com/openclaw/openclaw/pull/209432) fix: send the memory flush on the session's cached prefix
- [#211655](https://github.com/openclaw/openclaw/pull/211655) refactor(models): preserve catalog default sources for profiles
- [#211665](https://github.com/openclaw/openclaw/pull/211665) fix(agents): dispatch_action passes the target's content through
- [#211657](https://github.com/openclaw/openclaw/pull/211657) fix(cli): list generation providers in the runtime selector's order
- [#211659](https://github.com/openclaw/openclaw/pull/211659) fix(status): show accepted native reasoning defaults
- [#210582](https://github.com/openclaw/openclaw/pull/210582) fix: stop counting Responses replay metadata as a prompt-cache break in Gateway tests
- [#211366](https://github.com/openclaw/openclaw/pull/211366) fix: keep the focused session group in view when older conversations load
- [#211334](https://github.com/openclaw/openclaw/pull/211334) fix: play the chosen OpenAI Talk voice with a compatible model
- [#211683](https://github.com/openclaw/openclaw/pull/211683) test(providers): validate Groq and NVIDIA catalog hooks
- [#211642](https://github.com/openclaw/openclaw/pull/211642) fix: build every session's image read roots in one place
- [#211615](https://github.com/openclaw/openclaw/pull/211615) fix: let release managers acknowledge the exact list of changes missing from stable notes
- [#211663](https://github.com/openclaw/openclaw/pull/211663) fix: expect a billing problem in the real-Gateway quota test
- [#211654](https://github.com/openclaw/openclaw/pull/211654) fix(gateway): carry the device token identity into plugin HTTP route clients
- [#211644](https://github.com/openclaw/openclaw/pull/211644) fix: keep sideways table swipes from loading older chat messages
- [#211593](https://github.com/openclaw/openclaw/pull/211593) feat(anthropic): add Haiku 5.5 model profile
- [#211643](https://github.com/openclaw/openclaw/pull/211643) feat(media-generation): show provider live model lists in generate action=list
- [#211361](https://github.com/openclaw/openclaw/pull/211361) fix: explain why an update could not find its release
- [#211637](https://github.com/openclaw/openclaw/pull/211637) docs: clarify which tools a prompt hook can block
- [#211351](https://github.com/openclaw/openclaw/pull/211351) fix: stabilize the Telegram voice-note fallback check
- [#211355](https://github.com/openclaw/openclaw/pull/211355) fix(qa): recognize a subagent result the requester already reported
- [#211628](https://github.com/openclaw/openclaw/pull/211628) fix: clear the shared Swift scan for compact model names
- [#211591](https://github.com/openclaw/openclaw/pull/211591) feat(anthropic): add Sonnet 5.5 model profile
- [#211664](https://github.com/openclaw/openclaw/pull/211664) chore(ui): refresh control ui locales
- [#211571](https://github.com/openclaw/openclaw/pull/211571) fix: keep session cleanup working across database path aliases
- [#211607](https://github.com/openclaw/openclaw/pull/211607) fix: keep the original request in nested Claude CLI forks
- [#211611](https://github.com/openclaw/openclaw/pull/211611) improve: show a project move as a quiet line in the iPhone and Android chat
- [#211629](https://github.com/openclaw/openclaw/pull/211629) fix: explain why chat can’t edit an automation with a human owner
- [#211650](https://github.com/openclaw/openclaw/pull/211650) fix(release): use pinned notes for core npm stable carry
- [#211344](https://github.com/openclaw/openclaw/pull/211344) fix(qa): recognize native file reads across model switches
- [#211566](https://github.com/openclaw/openclaw/pull/211566) refactor: source the Opus 5.5 reasoning default from its model profile
- [#211600](https://github.com/openclaw/openclaw/pull/211600) refactor(channels): build Slack and Mattermost command turns through host ingress
- [#211624](https://github.com/openclaw/openclaw/pull/211624) fix(security): stop framing the owner's own attachments, files and imported history as external content
- [#211598](https://github.com/openclaw/openclaw/pull/211598) refactor(google): declare the Gemini 3.5 Flash reasoning default
- [#211563](https://github.com/openclaw/openclaw/pull/211563) feat(anthropic): classify exact Claude 5.5 identities for model profiles
- [#210905](https://github.com/openclaw/openclaw/pull/210905) fix: use fallback model thinking defaults in chat
- [#211630](https://github.com/openclaw/openclaw/pull/211630) feat(codex): honor model profile verbosity defaults
- [#211572](https://github.com/openclaw/openclaw/pull/211572) fix(cron): a collected failed collector child no longer fails a silent run
- [#210902](https://github.com/openclaw/openclaw/pull/210902) fix: keep chat replies running when a read-only command arrives
- [#211605](https://github.com/openclaw/openclaw/pull/211605) fix: open search results from before a chat was cleared
- [#211357](https://github.com/openclaw/openclaw/pull/211357) fix: let Knowledge save facts when its bundled vocabulary is hardlinked
- [#211610](https://github.com/openclaw/openclaw/pull/211610) fix: read each large chat message once during PostgreSQL memory indexing
- [#211594](https://github.com/openclaw/openclaw/pull/211594) fix(plugins): answer request-scoped web provider lookups from the Gateway registry
- [#211247](https://github.com/openclaw/openclaw/pull/211247) fix: keep toolSummary in agent JSON after an empty-reply retry
- [#211602](https://github.com/openclaw/openclaw/pull/211602) fix: let arrow keys recall history in interactive terminals
- [#211612](https://github.com/openclaw/openclaw/pull/211612) refactor(media-generation): one owner for automatic generation provider order
- [#211596](https://github.com/openclaw/openclaw/pull/211596) fix(release): publish refreshed notes for a signed stable tag
- [#211613](https://github.com/openclaw/openclaw/pull/211613) fix: keep unread command diagnostics available in Code Mode
- [#211597](https://github.com/openclaw/openclaw/pull/211597) fix: paste plain answers into shell prompts without extra bytes
- [#211595](https://github.com/openclaw/openclaw/pull/211595) fix: run upgrade checks when reinstalling a named profile
- [#211609](https://github.com/openclaw/openclaw/pull/211609) fix: show both checkout and template lock errors when session creation fails
- [#211614](https://github.com/openclaw/openclaw/pull/211614) test(lint): lower the channel-operator-authority permission-read count to 5
- [#211555](https://github.com/openclaw/openclaw/pull/211555) fix: keep the selected Node when starting a stopped macOS Gateway
- [#211375](https://github.com/openclaw/openclaw/pull/211375) fix: let OpenClaw ID nodes connect when the temporary path contains a space
- [#211559](https://github.com/openclaw/openclaw/pull/211559) fix: keep side answers visible when toggling thinking in the TUI
- [#211601](https://github.com/openclaw/openclaw/pull/211601) fix: show the Telegram topic an automation will notify
- [#211099](https://github.com/openclaw/openclaw/pull/211099) fix: explain chat-model options when non-interactive llama.cpp setup stops
- [#211404](https://github.com/openclaw/openclaw/pull/211404) fix: deliver deferred system events to a reminder that can actually run
- [#211549](https://github.com/openclaw/openclaw/pull/211549) test(gateway): keep the Template Add plugin inventory read inside its test file
- [#211560](https://github.com/openclaw/openclaw/pull/211560) refactor: carry model profile thinking defaults through replies and status
- [#211553](https://github.com/openclaw/openclaw/pull/211553) refactor(security): delete log-only injection regexes and inline the cron hook frame
- [#211592](https://github.com/openclaw/openclaw/pull/211592) fix: keep requested quotes on queued WhatsApp replies
- [#211365](https://github.com/openclaw/openclaw/pull/211365) fix(qa): start live runtime comparisons without migrating duplicate credentials
- [#211407](https://github.com/openclaw/openclaw/pull/211407) fix: scroll the focused chat with Space and Shift+Space instead of typing into the draft
- [#211102](https://github.com/openclaw/openclaw/pull/211102) fix(llama-cpp): show the missing Linux library fix when managed setup fails
- [#211556](https://github.com/openclaw/openclaw/pull/211556) fix(agents): spill over-budget MCP results from dispatch_action instead of dropping them
- [#211195](https://github.com/openclaw/openclaw/pull/211195) fix: stop stable publication when a release pick still needs a correction
- [#210744](https://github.com/openclaw/openclaw/pull/210744) fix: refresh the usable context window when an oMLX server changes it
- [#211541](https://github.com/openclaw/openclaw/pull/211541) fix: keep images available on later turns when a session runs in a worktree
- [#211557](https://github.com/openclaw/openclaw/pull/211557) fix(providers): send unlisted model ids to the provider
- [#211579](https://github.com/openclaw/openclaw/pull/211579) fix(mcp-relay): end grant authority at revocation and coalesce last-use writes
- [#211481](https://github.com/openclaw/openclaw/pull/211481) refactor: prepare reply profiles before thinking
- [#211576](https://github.com/openclaw/openclaw/pull/211576) fix: keep device access upgrades from breaking reconnects
- [#211558](https://github.com/openclaw/openclaw/pull/211558) improve: avoid copying unneeded archive payloads during cleanup
- [#211569](https://github.com/openclaw/openclaw/pull/211569) fix: use the channel’s speech provider for Gateway conversions
- [#211583](https://github.com/openclaw/openclaw/pull/211583) chore(ui): refresh control ui locales
- [#210734](https://github.com/openclaw/openclaw/pull/210734) fix: let Ollama models call tools when JSON output is configured
- [#210189](https://github.com/openclaw/openclaw/pull/210189) fix: keep your theme when an OpenClaw ID owner device opens the Control UI
- [#211570](https://github.com/openclaw/openclaw/pull/211570) fix(release): load the core roster readback with tsx
- [#210805](https://github.com/openclaw/openclaw/pull/210805) fix: let doctor end running session windows left behind by deleted sessions
- [#211476](https://github.com/openclaw/openclaw/pull/211476) refactor(agents): prepare model profiles before thinking
- [#209678](https://github.com/openclaw/openclaw/pull/209678) improve: show in the chat which project it moved to
- [#210712](https://github.com/openclaw/openclaw/pull/210712) fix: keep WhatsApp sends working while the connection reconnects
- [#211157](https://github.com/openclaw/openclaw/pull/211157) fix(agents): give every turn of a session one automations definition
- [#209749](https://github.com/openclaw/openclaw/pull/209749) fix(skills): sandboxed runs ignore skills.limits.maxSkillsPromptChars
- [#211284](https://github.com/openclaw/openclaw/pull/211284) fix: let the Gateway start through a brief webhook state lock
- [#211522](https://github.com/openclaw/openclaw/pull/211522) improve: ship less CSS for catalog rows and the microphone picker
- [#211545](https://github.com/openclaw/openclaw/pull/211545) chore(acpx): capture prepared model and prompt order
- [#211194](https://github.com/openclaw/openclaw/pull/211194) fix: stop a stable release whose notes miss later commits
- [#211214](https://github.com/openclaw/openclaw/pull/211214) fix(release): block a new stable line that drops fixes the previous stable shipped
- [#211537](https://github.com/openclaw/openclaw/pull/211537) fix: stop false provider errors in realtime Talk
- [#211528](https://github.com/openclaw/openclaw/pull/211528) docs(media): state the provider rule instead of fixed lists
- [#211505](https://github.com/openclaw/openclaw/pull/211505) fix: let the model picker select provider-prefixed models
- [#211188](https://github.com/openclaw/openclaw/pull/211188) refactor(openai): move GPT-5 generation defaults into profiles
- [#211300](https://github.com/openclaw/openclaw/pull/211300) fix: keep macOS chat widget tests running through WebKit teardown
- [#211417](https://github.com/openclaw/openclaw/pull/211417) fix(channels): decide a channel sender's linked operator state once
- [#211477](https://github.com/openclaw/openclaw/pull/211477) fix(gateway): let a command change permissions beside its own queued turn
- [#211521](https://github.com/openclaw/openclaw/pull/211521) chore(muse): capture prompt and reasoning changes on a bound session
- [#211507](https://github.com/openclaw/openclaw/pull/211507) fix: restore GPT Transcribe through LiteLLM proxies
- [#211158](https://github.com/openclaw/openclaw/pull/211158) fix: let plugins uninstall promptly after Windows Gateway shutdown
- [#211503](https://github.com/openclaw/openclaw/pull/211503) fix(google): keep internal voice hooks non-enumerable
- [#211509](https://github.com/openclaw/openclaw/pull/211509) refactor(gateway): remove shadowed update handler
- [#211510](https://github.com/openclaw/openclaw/pull/211510) chore(agentsapi): capture hosted and self-hosted prompt refresh
- [#211498](https://github.com/openclaw/openclaw/pull/211498) fix: let skills lint recognize links to folders
- [#211518](https://github.com/openclaw/openclaw/pull/211518) chore(i18n): refresh native locales
- [#211484](https://github.com/openclaw/openclaw/pull/211484) fix: keep WhatsApp group messages received during a reply
- [#211217](https://github.com/openclaw/openclaw/pull/211217) fix: let Doctor recover model capabilities before saving other config repairs
- [#211483](https://github.com/openclaw/openclaw/pull/211483) chore(copilot): capture native and BYOK session preparation
- [#210713](https://github.com/openclaw/openclaw/pull/210713) fix: keep the first gateway status query available across rollback
- [#211480](https://github.com/openclaw/openclaw/pull/211480) test: check publication refresh at its scheduled deadline
- [#201741](https://github.com/openclaw/openclaw/pull/201741) fix(macos): launch alert shows the CLI's schema refusal instead of generic credential steps
- [#211374](https://github.com/openclaw/openclaw/pull/211374) fix: keep slow replies from failing the preflight watchdog tests
- [#208341](https://github.com/openclaw/openclaw/pull/208341) refactor: simplify managed update tests
- [#211471](https://github.com/openclaw/openclaw/pull/211471) fix(gateway): give the model chat.send voice transcripts before dispatch
- [#211458](https://github.com/openclaw/openclaw/pull/211458) fix: keep pinned tool definitions on every listing surface
- [#211448](https://github.com/openclaw/openclaw/pull/211448) fix(agents): keep collector test workers isolated and log failed final-answer reads
- [#211440](https://github.com/openclaw/openclaw/pull/211440) fix(sessions): keep the message tool definition when a session alternates sources
- [#211459](https://github.com/openclaw/openclaw/pull/211459) fix: let Doctor finish config repair after a plugin refresh
- [#211449](https://github.com/openclaw/openclaw/pull/211449) fix(gateway): reload plugins when a provider selection moves the plugin set
- [#210144](https://github.com/openclaw/openclaw/pull/210144) fix: tell the owning conversation when its isolated automation fails
- [#211451](https://github.com/openclaw/openclaw/pull/211451) fix(media): label voice transcripts without calling the sender untrusted
- [#211443](https://github.com/openclaw/openclaw/pull/211443) fix(media): show static media model lists as examples
- [#211413](https://github.com/openclaw/openclaw/pull/211413) fix: identify update restarts in Gateway shutdown notices
- [#211411](https://github.com/openclaw/openclaw/pull/211411) feat(slack): show the model's commentary as the native progress card's rows
- [#211258](https://github.com/openclaw/openclaw/pull/211258) fix: report access revocation and process Stop accurately
- [#210575](https://github.com/openclaw/openclaw/pull/210575) fix: keep retired workspace cleanup contained
- [#211423](https://github.com/openclaw/openclaw/pull/211423) fix(ci): restore macOS Swift formatting checks
- [#211437](https://github.com/openclaw/openclaw/pull/211437) chore(ui): refresh control ui locales
- [#210574](https://github.com/openclaw/openclaw/pull/210574) fix: preserve existing FaceTime caller settings
- [#211430](https://github.com/openclaw/openclaw/pull/211430) fix: show state upgrade timing during Gateway startup
- [#210600](https://github.com/openclaw/openclaw/pull/210600) feat: support account-qualified command owners
- [#211406](https://github.com/openclaw/openclaw/pull/211406) refactor(agents): remove per-call Gateway URL and token from agent tools
- [#210599](https://github.com/openclaw/openclaw/pull/210599) fix: preserve retained workspace ownership
- [#211432](https://github.com/openclaw/openclaw/pull/211432) chore(ui): refresh control ui locales
- [#211257](https://github.com/openclaw/openclaw/pull/211257) fix: stop a removed member’s work across paired workers
- [#211256](https://github.com/openclaw/openclaw/pull/211256) fix: apply permission changes to the requesting session
- [#211384](https://github.com/openclaw/openclaw/pull/211384) docs: use the sized AWS warmup for OpenClaw PR builds
- [#211288](https://github.com/openclaw/openclaw/pull/211288) fix: wait for WhatsApp installation before stopping the upgrade test
- [#211416](https://github.com/openclaw/openclaw/pull/211416) fix(telegram): skip join intros for channel direct-messages chats
- [#211255](https://github.com/openclaw/openclaw/pull/211255) fix: recover queued work under its original requester
- [#211263](https://github.com/openclaw/openclaw/pull/211263) fix: distinguish blank replies from provider failures in fallback QA
- [#211310](https://github.com/openclaw/openclaw/pull/211310) fix: keep queued notices when a one-shot reminder moves
- [#211264](https://github.com/openclaw/openclaw/pull/211264) fix: wait for worker lease loss in PostgreSQL conformance
- [#210306](https://github.com/openclaw/openclaw/pull/210306) fix: retain the requester on automations created in Discord guilds
- [#211275](https://github.com/openclaw/openclaw/pull/211275) fix: play Android Talk replies that take longer to generate
- [#211333](https://github.com/openclaw/openclaw/pull/211333) feat: use Gemini 4 for live conversations and speech translation in Talk
- [#211395](https://github.com/openclaw/openclaw/pull/211395) chore(ui): refresh control ui locales
- [#211104](https://github.com/openclaw/openclaw/pull/211104) refactor(openclaw-id): move the Access page into core Control UI
- [#211379](https://github.com/openclaw/openclaw/pull/211379) fix: apply name-keyed Slack channel entries to message tool channel actions
- [#211294](https://github.com/openclaw/openclaw/pull/211294) fix: keep a stopped Linux Gateway stopped on reinstall
- [#210329](https://github.com/openclaw/openclaw/pull/210329) fix(ci): wait for worker providers to start before testing teardown deadlines
- [#211252](https://github.com/openclaw/openclaw/pull/211252) fix: keep window coordinates out of desktop pointer moves
- [#211376](https://github.com/openclaw/openclaw/pull/211376) fix: stop plugins from an interrupted install loading without capability approval
- [#211292](https://github.com/openclaw/openclaw/pull/211292) fix: open pinned sessions in their saved Dashboard view
- [#211249](https://github.com/openclaw/openclaw/pull/211249) fix: keep Skills from preloading chat after leaving New Session
- [#211283](https://github.com/openclaw/openclaw/pull/211283) fix(slack): avoid repeating an edited bold reply in a thread
- [#211262](https://github.com/openclaw/openclaw/pull/211262) fix: keep the published Google Meet plugin loading after a host upgrade
- [#211274](https://github.com/openclaw/openclaw/pull/211274) improve(knowledge): show recorded attribution beside recalled memories
- [#211360](https://github.com/openclaw/openclaw/pull/211360) fix(test): check mixed-mention replies in saved chat history

#### 🐛 New Issues
- [#211568](https://github.com/openclaw/openclaw/issues/211568) [Feature]: Durable Goal pursuit: recover autonomously after run failures instead of requiring manual Resume `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `impact:session-state` 💬5
- [#211209](https://github.com/openclaw/openclaw/issues/211209) [Bug]: SQLite automatic session maintenance fails every cycle: "expected Session maintenance preparation to be defined" (worker releases preparation via late metadata cleanup) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬4
- [#211387](https://github.com/openclaw/openclaw/issues/211387) [Bug]: Anthropic prompt cache busted <5m across Telegram and internal/A2A wakes (tool emoji schema / Reasoning= toggle) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#211410](https://github.com/openclaw/openclaw/issues/211410) [Bug]: an operator can't resolve a retained automation blocker (blocked/needs_attention) from the Gateway `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#211343](https://github.com/openclaw/openclaw/issues/211343) [Bug]: Enabling a plugin in openclaw.json triggers full plugin-reload that times out stopping memory-core-index (5s) and leaves /readyz permanently failing: ["plugin-reload"] `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬3
- [#211280](https://github.com/openclaw/openclaw/issues/211280) [Bug]: Knowledge writes fail with "The ontology is unavailable" after the plugin-files location is re-pointed mid-session `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬3
- [#211219](https://github.com/openclaw/openclaw/issues/211219) [Bug]: Unreliable native Computer Use targeting with local Gemma 4 E4B on Windows `bug` `bug:behavior` `P2` `clawsweeper:needs-info` 💬3
- [#211701](https://github.com/openclaw/openclaw/issues/211701) [Bug]: Ctrl-C on a local agent turn orphans a process holding the state DB; later --local runs demand "exclusive offline state ownership" and point at a gateway that isn't running `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#211739](https://github.com/openclaw/openclaw/issues/211739) [Feature]: Expose the running Gateway’s startup-selected config and held state root `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#211373](https://github.com/openclaw/openclaw/issues/211373) A successful npm upgrade drops bundled fixes and breaks local gateway discovery `P1` `issue-rating: 🦪 silver shellfish` `impact:other` 💬2
- [#211534](https://github.com/openclaw/openclaw/issues/211534) [Bug]: OpenRouter Anthropic routes reject an assistant-last turn (prefill 400), masked by silent fallback routing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#211270](https://github.com/openclaw/openclaw/issues/211270) [Bug]: Slack native Stop aborts the run but reports "The selected session changed before its operation committed" `bug` `bug:behavior` `P2` `clawsweeper:source-repro` 💬2
- [#211392](https://github.com/openclaw/openclaw/issues/211392) [Bug]: Extension relay (attachOnly, headed Chrome): every screenshot and new tab raises the user's window on 2026.12.1 `bug` `no-stale` `bug:behavior` `P1` 💬2
- [#211529](https://github.com/openclaw/openclaw/issues/211529) github_publish fails on Git < 2.42: attribute check runs `git var GIT_ATTR_GLOBAL` and the failure is reported as workspace_changed `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#211234](https://github.com/openclaw/openclaw/issues/211234) Update failure: requested (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#211359](https://github.com/openclaw/openclaw/issues/211359) [Bug]: Frozen source install fails with ERR_PNPM_TRUST_DOWNGRADE `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#211619](https://github.com/openclaw/openclaw/issues/211619) [Bug]: 2026.12.1 stops injecting skills catalog into system prompt after post-boot rescan; persisted snapshots ignored `P2` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬2
- [#211618](https://github.com/openclaw/openclaw/issues/211618) [Bug]: 2026.12.1 stops injecting skills catalog into system prompt after post-boot rescan — persisted session_entry_snapshots ignored, empty rebuild `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬2
- [#211363](https://github.com/openclaw/openclaw/issues/211363) Telegram approval buttons fail: approval lookup cannot resolve non-env SecretRefs for Telegram bot tokens ("approval lookup unavailable") `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#211408](https://github.com/openclaw/openclaw/issues/211408) [Bug]: standalone doctor --fix on PostgreSQL families aborts with "Pre-repair recovery copy was unavailable" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#211588](https://github.com/openclaw/openclaw/issues/211588) [Bug]: Plugin loads during agent runs recopy every package and dependency on the Gateway main thread (2.5–11.7 s stalls, 2026.12.1) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#211491](https://github.com/openclaw/openclaw/issues/211491) [Bug]: Models whose ID starts with the provider ID are rejected as "model not allowed" when picked in the Control UI `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#211120](https://github.com/openclaw/openclaw/issues/211120) [Bug]: Stop does not end the model loop, and a run starts with continuation=restart without a gateway restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#211452](https://github.com/openclaw/openclaw/issues/211452) [Bug]: skills library silently drops an explicitly empty --skill-id/--revision, widening refresh/attach scope `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#211436](https://github.com/openclaw/openclaw/issues/211436) [Feature]: Add Adaption to the official external provider catalog `P3` `impact:ux-friction` 💬2
- [#211757](https://github.com/openclaw/openclaw/issues/211757) Memory search v2 times out on already indexed results while session indexing catches up `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211726](https://github.com/openclaw/openclaw/issues/211726) Wear OS: Send again can block the next message after a silent reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211670](https://github.com/openclaw/openclaw/issues/211670) [Bug]: Local server out-of-memory HTTP 500 is retried for about a minute, then reported as "The AI service is having trouble. Please try again in a moment." `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211721](https://github.com/openclaw/openclaw/issues/211721) [Bug]: Signal container transport: signal-cli-rest-api 0.101 returns /v2/send as an array, so every messageId is "unknown" and approval reactions never register `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211741](https://github.com/openclaw/openclaw/issues/211741) [Bug]: A local model reply that is only reasoning ends as "No answer was returned" with no cause `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211731](https://github.com/openclaw/openclaw/issues/211731) [Bug]: Token counts sent only as llama.cpp-style `timings.prompt_n` / `predicted_n` are not recovered; usage shows as unavailable `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211737](https://github.com/openclaw/openclaw/issues/211737) [Bug]: Saving a queued chat edit jumps to the latest reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211735](https://github.com/openclaw/openclaw/issues/211735) [Bug]: Code Mode bridge validation warnings omit rejected tool and field, blocking unattended remediation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211658](https://github.com/openclaw/openclaw/issues/211658) Install the npm update tarball into an empty staging prefix instead of reinstalling inside it `P1` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:other` 💬1
- [#211738](https://github.com/openclaw/openclaw/issues/211738) [Bug]: LM Studio setup says "could not be reached… Start LM Studio" when the server answered 200 with a different model list `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211729](https://github.com/openclaw/openclaw/issues/211729) PostgreSQL session search misses a phrase after repeated words in one message `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211749](https://github.com/openclaw/openclaw/issues/211749) Detached image completion can pass the sandbox projection into the managed-worktree ownership check `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211747](https://github.com/openclaw/openclaw/issues/211747) Add MiniMax-M4 to the MiniMax provider catalog `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211723](https://github.com/openclaw/openclaw/issues/211723) ACP cannot reopen a short Claude CLI chat after a large paste `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211709](https://github.com/openclaw/openclaw/issues/211709) Private child completion test reports a timeout before the next chat reply arrives `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211582](https://github.com/openclaw/openclaw/issues/211582) [Bug]: One failed model listing empties the discovered vLLM model list until the next successful refresh `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211350](https://github.com/openclaw/openclaw/issues/211350) [Bug]: Corrupt completion outcome aborts the pending input repair pass `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#211722](https://github.com/openclaw/openclaw/issues/211722) [Bug]: `openclaw models set <bare-id>` saves `openai/<id>` when a configured local provider is the only one that lists the model `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211724](https://github.com/openclaw/openclaw/issues/211724) [Bug]: WhatsApp connect/disconnect notices fill an idle session's system-event queue (20) and block later events `P2` `impact:session-state` 💬1
- [#211707](https://github.com/openclaw/openclaw/issues/211707) Chat mention redo browser test can fail before the editor loads `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211641](https://github.com/openclaw/openclaw/issues/211641) Download disappears from an open tool output when chat refreshes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211691](https://github.com/openclaw/openclaw/issues/211691) Profile binding wire test waits for a reply on a retired connection `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#211354](https://github.com/openclaw/openclaw/issues/211354) Live goal QA treats a steered continue as a missing completion reply `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#211699](https://github.com/openclaw/openclaw/issues/211699) Agent exec cleanup test can time out while its fake Claude CLI hangs on login checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211695](https://github.com/openclaw/openclaw/issues/211695) [Bug]: Tool call with arguments sent as a JSON object fails the turn with a TypeError and a generic reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211680](https://github.com/openclaw/openclaw/issues/211680) [Bug]: Managed llama.cpp chat model with a missing file fails with "OpenClaw couldn't finish this reply" and no recovery step `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211306](https://github.com/openclaw/openclaw/issues/211306) Gateway cache-prefix test counts replayed assistant status as an extra compaction `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#211692](https://github.com/openclaw/openclaw/issues/211692) [Bug]: Interrupted managed llama.cpp download leaves a .partial file that is never cleaned up or resumed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#211702](https://github.com/openclaw/openclaw/issues/211702) [Bug]: Stopped local model server: connection refused retried for 107 s, classified as timeout, and reported as "check your connection" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#211700](https://github.com/openclaw/openclaw/issues/211700) [Bug]: exec is unusable in agent --local mode — node resolution demands gateway credentials when no gateway exists `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:other` 💬1
- [#211299](https://github.com/openclaw/openclaw/issues/211299) Talk saves Cedar for OpenAI tts-1, then cannot speak replies `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211687](https://github.com/openclaw/openclaw/issues/211687) Google provider: "Models unavailable" and "Invalid response" for google/gemini-2.5-flash on Windows[Bug]: Control UI: `bug` `bug:behavior` `clawsweeper:needs-info` `impact:auth-provider` 💬1
- [#211686](https://github.com/openclaw/openclaw/issues/211686) [Bug]: Windows npm backup stops at managed-browser directory realpath with EPERM and no actionable recovery diagnostic `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#211636](https://github.com/openclaw/openclaw/issues/211636) [Bug]: Swiping sideways across a chat table loads older messages `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211668](https://github.com/openclaw/openclaw/issues/211668) [Bug]: Ollama chat with a model that is not pulled says "Choose another model" instead of suggesting ollama pull `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211648](https://github.com/openclaw/openclaw/issues/211648) [Bug]: Local server with a smaller real context than the saved 128,000 dead-ends in "Context overflow… Try /reset"; auto-compaction finds nothing to compact `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211656](https://github.com/openclaw/openclaw/issues/211656) [Bug]: Any HTTP 400 mentioning "role" from a local server is shown as "Message ordering conflict… use /new" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211324](https://github.com/openclaw/openclaw/issues/211324) Live QA times out after the requester has reported its child’s result `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211398](https://github.com/openclaw/openclaw/issues/211398) [Bug]: auth-profile rate_limit cooldown outlives the provider limit and cannot be cleared on a running Gateway (state rewritten from memory) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211620](https://github.com/openclaw/openclaw/issues/211620) [Feature]: Add a copy button to Template file previews in the Control UI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211621](https://github.com/openclaw/openclaw/issues/211621) [Bug]: Templates detail page previews only SOUL.md, though the docs say all workspace files are readable before Add `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🦪 silver shellfish` 💬1
- [#211662](https://github.com/openclaw/openclaw/issues/211662) [Feature]: Browse local models you could run, with hardware fit, before pulling them `P3` `impact:ux-friction` 💬1
- [#211661](https://github.com/openclaw/openclaw/issues/211661) [Bug]: Third-party plugin harnesses do not receive a trajectory recorder `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211586](https://github.com/openclaw/openclaw/issues/211586) A nested Claude CLI fork can lose the original user request `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211651](https://github.com/openclaw/openclaw/issues/211651) [Feature]: Revocable SDK lifetime for member-started Gateway resources `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#211647](https://github.com/openclaw/openclaw/issues/211647) [Bug]: 2026.12.1 WSL gateway restart intermittently restarts twice and times out `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#211639](https://github.com/openclaw/openclaw/issues/211639) [Docs Bug]: Session JSON example uses model values that do not match the CLI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211638](https://github.com/openclaw/openclaw/issues/211638) Wiki pages cannot be found by ID after a YAML field beginning with three dashes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211633](https://github.com/openclaw/openclaw/issues/211633) [Feature]: Share compute from a multiplayer OpenClaw Gateway `P3` 💬1
- [#211307](https://github.com/openclaw/openclaw/issues/211307) [Bug]: Cron run marked error "child-session handoff completed without a final assistant payload" after agents_wait already collected a failed collect=true child (2026.12.1) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#211632](https://github.com/openclaw/openclaw/issues/211632) [Feature]: Settable session observer timeout `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#211567](https://github.com/openclaw/openclaw/issues/211567) Chat search finds a message from before /clear but cannot open it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211580](https://github.com/openclaw/openclaw/issues/211580) PostgreSQL memory indexing repeatedly fetches large messages from the same chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211371](https://github.com/openclaw/openclaw/issues/211371) [Bug]: Up cannot recall history in a running Node REPL started with exec `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211606](https://github.com/openclaw/openclaw/issues/211606) [Docs Bug]: Ollama thinking example runs openclaw agent without a message and exits with an error `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211584](https://github.com/openclaw/openclaw/issues/211584) [Bug]: Memory search blames a settings change and returns nothing when Ollama's /api/tags fails `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211603](https://github.com/openclaw/openclaw/issues/211603) [Docs Bug]: Ollama page says baseURL is accepted, but config validation rejects it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211590](https://github.com/openclaw/openclaw/issues/211590) [Docs Bug]: LM Studio and Ollama config examples omit the required model name and fail validation `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211599](https://github.com/openclaw/openclaw/issues/211599) Code Mode process poll drops an early stderr diagnostic after large stdout `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#211577](https://github.com/openclaw/openclaw/issues/211577) Process paste adds escape bytes to a plain shell prompt `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#211554](https://github.com/openclaw/openclaw/issues/211554) [Bug]: Reinstalling with a named profile reports success but skips upgrade checks `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211372](https://github.com/openclaw/openclaw/issues/211372) macOS: starting a stopped Gateway silently switches away from the Node selected by the LaunchAgent `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#211329](https://github.com/openclaw/openclaw/issues/211329) OpenClaw ID nodes cannot reach pairing when the temporary directory contains a space `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211578](https://github.com/openclaw/openclaw/issues/211578) [Bug]: Automation preview shows a different Telegram topic from the outgoing report `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211323](https://github.com/openclaw/openclaw/issues/211323) Deferred system event gets stuck on a repeating reminder whose active hours never open `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211585](https://github.com/openclaw/openclaw/issues/211585) Queued WhatsApp swipe replies lose an explicitly requested quote `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211380](https://github.com/openclaw/openclaw/issues/211380) Space and Shift+Space type into the composer instead of scrolling the focused chat `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211608](https://github.com/openclaw/openclaw/issues/211608) Copilot Auto can show “selected model unavailable” on a successful Control UI reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#211604](https://github.com/openclaw/openclaw/issues/211604) Release tooling: simplify stale-notes recovery for already-signed stable tags `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#211561](https://github.com/openclaw/openclaw/issues/211561) Approving a Session Share permission can lock a paired device out `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#211589](https://github.com/openclaw/openclaw/issues/211589) Let channel senders create conversation-scoped automations without full operator.admin `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#211581](https://github.com/openclaw/openclaw/issues/211581) [Bug]: Premature Ollama compaction despite valid contextUsage causes full prompt reprocessing on second chat turn `bug` `bug:behavior` `P2` `impact:session-state` 💬1
- [#211564](https://github.com/openclaw/openclaw/issues/211564) Gateway speech conversion rejects a model supported by the channel’s provider `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#211573](https://github.com/openclaw/openclaw/issues/211573) Feishu Bitable comment notifications are dropped before reaching the agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211565](https://github.com/openclaw/openclaw/issues/211565) [Bug]: plugin subagent.run without requester makes woken sessions children of agent main; Stop on main kills their subagents `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211562](https://github.com/openclaw/openclaw/issues/211562) Codex: report omitted tool-output images with count and source references `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211551](https://github.com/openclaw/openclaw/issues/211551) [Bug]: openclaw wiki compile rewrites hand-written frontmatter on reports/*.md `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211548](https://github.com/openclaw/openclaw/issues/211548) Quiet automation run is marked failed when the model revises its accepted record_result `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211207](https://github.com/openclaw/openclaw/issues/211207) Gateway startup can fail when a short schema lock overlaps the webhook completion read `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211540](https://github.com/openclaw/openclaw/issues/211540) [Docs Bug]: "Cold local model times out" advice sets timeoutSeconds to the value loopback models already get `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211532](https://github.com/openclaw/openclaw/issues/211532) [Bug]: Realtime Talk shows "Realtime provider error" every turn when a relay sends its own response.create `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211533](https://github.com/openclaw/openclaw/issues/211533) [Bug]: Custom OpenAI-compatible server on localhost gets the 30 s remote setup check, not the 90 s local one `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211527](https://github.com/openclaw/openclaw/issues/211527) [Bug]: Managed llama.cpp setup rejects 8 GiB hosts unless 6 GiB is free at that moment `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211531](https://github.com/openclaw/openclaw/issues/211531) Recurring condition job stops evaluating after a cold-start admission failure, and a heartbeat waits until shutdown `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#211494](https://github.com/openclaw/openclaw/issues/211494) [Bug]: Audio transcription with gpt-transcribe fails through LiteLLM proxies (verbose_json rejected) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211523](https://github.com/openclaw/openclaw/issues/211523) [Bug]: Ollama setup says the server could not be reached when the base URL is typed without http:// `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211520](https://github.com/openclaw/openclaw/issues/211520) [Bug]: A local model server that fails to start or is killed mid-reply is reported as a connection problem or timeout, with no exit status or stderr `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211516](https://github.com/openclaw/openclaw/issues/211516) mcp serve: exec/plugin approvals are never pushed to MCP clients, and expiry is silent and indistinguishable from unknown `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#211512](https://github.com/openclaw/openclaw/issues/211512) [Bug]: A second request can stop a local model server that is still answering the first one `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211378](https://github.com/openclaw/openclaw/issues/211378) Skills lint reports an existing folder as missing when a Markdown link ends in / `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211508](https://github.com/openclaw/openclaw/issues/211508) [Feature]: Allow independent session writes to run concurrently within one PostgreSQL agent store `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211515](https://github.com/openclaw/openclaw/issues/211515) [Feature]: Use Gemini's speech-to-text models for voice notes and live transcription `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#211504](https://github.com/openclaw/openclaw/issues/211504) [Bug]: Concurrent requests on lean-profile Gateways repeatedly rotate and respawn session-store workers `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211497](https://github.com/openclaw/openclaw/issues/211497) [Bug]: Ollama reply text is dropped from the assistant message when the stream fails or is stopped mid-answer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211513](https://github.com/openclaw/openclaw/issues/211513) Update failure: plugin-target-unavailable (2026.9.4) `P0` `impact:ux-release-blocker` 💬1
- [#211313](https://github.com/openclaw/openclaw/issues/211313) WhatsApp: group messages received during a reply are missing from the next mention `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211502](https://github.com/openclaw/openclaw/issues/211502) [Bug]: openai-completions clamps max_tokens to a useless value (16..2048) instead of compacting first — turn ends with stopReason=length and a 132-token "one heading" reply `P2` `impact:other` 💬1
- [#211501](https://github.com/openclaw/openclaw/issues/211501) Localizable text and button labels for approval cards (exec, plugin, resolved/expired) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211490](https://github.com/openclaw/openclaw/issues/211490) [Bug]: Managed llama.cpp model download is cut off after 30 minutes and restarts from zero `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#211180](https://github.com/openclaw/openclaw/issues/211180) Doctor model metadata persistence check retains four generated fields on main `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#211486](https://github.com/openclaw/openclaw/issues/211486) [Bug]: Windows npm update to 2026.12.1 rolls back at Codex plugin Doctor preparation `bug` `regression` `P1` `clawsweeper:no-new-fix-pr` 💬1
- [#211485](https://github.com/openclaw/openclaw/issues/211485) [Bug]: Unattended Ollama setup requests a model download when it cannot list installed models `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211488](https://github.com/openclaw/openclaw/issues/211488) [Bug]: Scheduled jobs on an on-demand local model server are skipped as "provider down" instead of starting the server `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211489](https://github.com/openclaw/openclaw/issues/211489) [Feature]: Configurable Responses model for Codex OAuth image generation (currently hard-coded to gpt-6-astra) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211478](https://github.com/openclaw/openclaw/issues/211478) [Feature]: Support MiniMax-M4 (adaptive thinking, default effort max) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211472](https://github.com/openclaw/openclaw/issues/211472) [Bug]: Node and browser reconnect delays restart after every short successful connection `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211474](https://github.com/openclaw/openclaw/issues/211474) [Bug]: Resized browser screenshots omit viewport click mapping `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211466](https://github.com/openclaw/openclaw/issues/211466) doctor --fix with isolated OPENCLAW_STATE_DIR deletes another gateway's session-archive-read-cache: repair resolves the host /tmp/openclaw root, not the state dir `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211469](https://github.com/openclaw/openclaw/issues/211469) Update to 2026.12.1 always rolls back (doctor-failed): post-activation doctor rejects legacy agents.defaults.heartbeat before migrating it `P1` `maturity:stable` `impact:ux-friction` 💬1
- [#211465](https://github.com/openclaw/openclaw/issues/211465) [Bug]: Channel failure replies tell non-operator chat users to run `openclaw configure` / `openclaw doctor --fix` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211468](https://github.com/openclaw/openclaw/issues/211468) [Feature]: diagnostics-otel: expose content-free tool result status on tool.execution spans `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#211399](https://github.com/openclaw/openclaw/issues/211399) [Bug]: npm upgrade 2026.11.7 → 2026.12.1: `doctor --fix` fails with "Plugin codex Doctor source must be prepared before loading" (version-bound codex plugin left as a pending deferred migration); re-running doctor fails the same way `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#211464](https://github.com/openclaw/openclaw/issues/211464) [Feature]: Add a Knowledge section to the iOS app `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211460](https://github.com/openclaw/openclaw/issues/211460) [Docs Bug]: Automation guides omit completion-bound catch-up pacing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211456](https://github.com/openclaw/openclaw/issues/211456) xAI Responses costs ignore the provider-reported bill `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211455](https://github.com/openclaw/openclaw/issues/211455) [Bug]: "Automation did not start" notice ignores failureAlert opt-outs and posts raw operator errors to the owner chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211453](https://github.com/openclaw/openclaw/issues/211453) [Bug]: Google Chat drops the destination of links inserted with the Format menu `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211439](https://github.com/openclaw/openclaw/issues/211439) [Bug]: cron startup overflow jobs stall behind a long immediate agent run when startup scheduling is retried (2026.12.1) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211446](https://github.com/openclaw/openclaw/issues/211446) Gateway chat path persists the user turn before `before_agent_run`; a `block` verdict leaves the refused prompt in history and resends it on the next turn `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#211444](https://github.com/openclaw/openclaw/issues/211444) [Bug]: Session disk budget never reaches its target on a busy Gateway because each pass stops at the first momentarily blocked WAL checkpoint `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211425](https://github.com/openclaw/openclaw/issues/211425) [Bug]: Ollama setup offers a 9.6 GB model download when it cannot list installed models `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211426](https://github.com/openclaw/openclaw/issues/211426) [Bug]: Memory status reports semantic vectors ready after the Ollama embedding check fails `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211427](https://github.com/openclaw/openclaw/issues/211427) [Bug]: doctor reports a Matrix account's client/credentials.sqlite as a "state" store with 40 pending migrations (false warning that --fix never clears) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211286](https://github.com/openclaw/openclaw/issues/211286) Upgrade tests stop OpenClaw before its configured WhatsApp plugin finishes installing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211388](https://github.com/openclaw/openclaw/issues/211388) [Bug]: Telegram join-intro infinite retry loop on Channel Direct Messages (is_direct_messages: true) spawns isolated LLM turn every ~3m `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211251](https://github.com/openclaw/openclaw/issues/211251) Fallback QA scenario expects a backup after a normally completed blank reply `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#211282](https://github.com/openclaw/openclaw/issues/211282) Moving a one-shot reminder earlier loses its queued system event `P2` `clawsweeper:source-repro` `impact:data-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#211266](https://github.com/openclaw/openclaw/issues/211266) Android Talk drops speech that takes longer than 45 seconds to generate `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#211389](https://github.com/openclaw/openclaw/issues/211389) [Bug]: Telegram and Discord step list disappears after each turn while steps are still open `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211402](https://github.com/openclaw/openclaw/issues/211402) [Bug]: Automations saved on the Codex runtime can't be moved after the model's route switches to openclaw `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211393](https://github.com/openclaw/openclaw/issues/211393) [Bug]: Automations Owner field cannot set the ownership required for chat edits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#211397](https://github.com/openclaw/openclaw/issues/211397) Docs: explain reconnecting to an existing hosted Chrome desktop after pause `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1

#### 🔒 Closed Issues
- [#160719](https://github.com/openclaw/openclaw/issues/160719) [Bug]: sessions.delete returns ok:true / deleted:false and silently keeps a running session_windows row when its session_nodes entry is empty and invalid (entry_valid=-1) — no CLI, doctor or reaper path can retire it
- [#164065](https://github.com/openclaw/openclaw/issues/164065) Telegram requireMention does not gate bare slash commands in groups
- [#162026](https://github.com/openclaw/openclaw/issues/162026) [Bug]: Selected tab sharing hangs in Dia when tab groups do not settle
- [#143206](https://github.com/openclaw/openclaw/issues/143206) Bug: Dreaming run with failed and pending narratives is recorded as OK without retry
- [#201468](https://github.com/openclaw/openclaw/issues/201468) fix(macos): launch alert gives generic credential recovery steps when the bundled CLI refuses a schema migration for an older Gateway service
- [#176260](https://github.com/openclaw/openclaw/issues/176260) [Bug]: Enabling context-mode de laysgateway startup by~170s on ARM64/PROot
- [#152916](https://github.com/openclaw/openclaw/issues/152916) [Bug]: Heartbeat scratch emptiness check treats boilerplate markdown as content, so one agent runs heartbeat turns while sibling agents skip
- [#142681](https://github.com/openclaw/openclaw/issues/142681) Update failure: doctor-failed (2026.9.2)
- [#176223](https://github.com/openclaw/openclaw/issues/176223) workboard: refreshDiagnostics bumps workboard_cards.updated_at for every scanned card, defeating staleness heuristics
- [#176183](https://github.com/openclaw/openclaw/issues/176183) Model fallback abandoned after first candidate in continuation sub-runs (lane FailoverError thrown before next_fallback step)
- [#151790](https://github.com/openclaw/openclaw/issues/151790) Discord direct-mode CLI send can outlive the message by 30-47s; callers' deadlines kill it mid-bookkeeping
- [#144179](https://github.com/openclaw/openclaw/issues/144179) sessions delete permanently vetoed by a retired Codex binding generation on non-Codex sessions
- [#176236](https://github.com/openclaw/openclaw/issues/176236) docs(browser): no recovery steps for "Chromium profile lock names another hostname"
- [#176159](https://github.com/openclaw/openclaw/issues/176159) [Bug]: Node bootstrap artifact prepare returns a deleted tarball path when the provider closes mid-preparation
- [#211209](https://github.com/openclaw/openclaw/issues/211209) [Bug]: SQLite automatic session maintenance fails every cycle: "expected Session maintenance preparation to be defined" (worker releases preparation via late metadata cleanup)
- [#211387](https://github.com/openclaw/openclaw/issues/211387) [Bug]: Anthropic prompt cache busted <5m across Telegram and internal/A2A wakes (tool emoji schema / Reasoning= toggle)
- [#157587](https://github.com/openclaw/openclaw/issues/157587) [Bug]: Session Activity Indicators missing/not working MacOS App
- [#178397](https://github.com/openclaw/openclaw/issues/178397) [Bug]: Combined MCP catalog serves stale sibling tools when invalidation lands during discovery
- [#178396](https://github.com/openclaw/openclaw/issues/178396) [Bug]: Remote model catalog is published while a plugin replacement drain is pending
- [#177455](https://github.com/openclaw/openclaw/issues/177455) [Bug]: Chat metadata catch-up can overwrite a publication failure with "available"
- [#177393](https://github.com/openclaw/openclaw/issues/177393) [Bug]: Model fallback restoration notice is committed after the model selection changes mid-write
- [#176162](https://github.com/openclaw/openclaw/issues/176162) [Bug]: Disposed context engine can be retained and run again for deferred maintenance
- [#211280](https://github.com/openclaw/openclaw/issues/211280) [Bug]: Knowledge writes fail with "The ontology is unavailable" after the plugin-files location is re-pointed mid-session
- [#144881](https://github.com/openclaw/openclaw/issues/144881) [Feature]: Make the 256 KB workspace file preview cap configurable (or raise the default)
- [#211270](https://github.com/openclaw/openclaw/issues/211270) [Bug]: Slack native Stop aborts the run but reports "The selected session changed before its operation committed"
- [#211392](https://github.com/openclaw/openclaw/issues/211392) [Bug]: Extension relay (attachOnly, headed Chrome): every screenshot and new tab raises the user's window on 2026.12.1
- [#211359](https://github.com/openclaw/openclaw/issues/211359) [Bug]: Frozen source install fails with ERR_PNPM_TRUST_DOWNGRADE
- [#211619](https://github.com/openclaw/openclaw/issues/211619) [Bug]: 2026.12.1 stops injecting skills catalog into system prompt after post-boot rescan; persisted snapshots ignored
- [#211618](https://github.com/openclaw/openclaw/issues/211618) [Bug]: 2026.12.1 stops injecting skills catalog into system prompt after post-boot rescan — persisted session_entry_snapshots ignored, empty rebuild
- [#210724](https://github.com/openclaw/openclaw/issues/210724) [Bug]: Ollama JSON format prevents a local model from calling tools
- [#202440](https://github.com/openclaw/openclaw/issues/202440) WhatsApp outbound send fails with 'No active WhatsApp Web listener' during an app-silent watchdog reconnect instead of waiting for the replacement listener
- [#209711](https://github.com/openclaw/openclaw/issues/209711) [Bug]: Sandboxed runs ignore `skills.limits.maxSkillsPromptChars` — skills catalog is rebuilt at the 18,000-char default
- [#211491](https://github.com/openclaw/openclaw/issues/211491) [Bug]: Models whose ID starts with the provider ID are rejected as "model not allowed" when picked in the Control UI
- [#211726](https://github.com/openclaw/openclaw/issues/211726) Wear OS: Send again can block the next message after a silent reply
- [#211737](https://github.com/openclaw/openclaw/issues/211737) [Bug]: Saving a queued chat edit jumps to the latest reply
- [#210707](https://github.com/openclaw/openclaw/issues/210707) Scheduled-job prompt text ignores `sessionTarget: session:<key>` jobs (delivery off)
- [#211723](https://github.com/openclaw/openclaw/issues/211723) ACP cannot reopen a short Claude CLI chat after a large paste
- [#211709](https://github.com/openclaw/openclaw/issues/211709) Private child completion test reports a timeout before the next chat reply arrives
- [#211724](https://github.com/openclaw/openclaw/issues/211724) [Bug]: WhatsApp connect/disconnect notices fill an idle session's system-event queue (20) and block later events
- [#211707](https://github.com/openclaw/openclaw/issues/211707) Chat mention redo browser test can fail before the editor loads
- [#211641](https://github.com/openclaw/openclaw/issues/211641) Download disappears from an open tool output when chat refreshes
- [#211691](https://github.com/openclaw/openclaw/issues/211691) Profile binding wire test waits for a reply on a retired connection
- [#211354](https://github.com/openclaw/openclaw/issues/211354) Live goal QA treats a steered continue as a missing completion reply
- [#211699](https://github.com/openclaw/openclaw/issues/211699) Agent exec cleanup test can time out while its fake Claude CLI hangs on login checks
- [#211306](https://github.com/openclaw/openclaw/issues/211306) Gateway cache-prefix test counts replayed assistant status as an extra compaction
- [#211299](https://github.com/openclaw/openclaw/issues/211299) Talk saves Cedar for OpenAI tts-1, then cannot speak replies
- [#211636](https://github.com/openclaw/openclaw/issues/211636) [Bug]: Swiping sideways across a chat table loads older messages
- [#211324](https://github.com/openclaw/openclaw/issues/211324) Live QA times out after the requester has reported its child’s result
- [#211586](https://github.com/openclaw/openclaw/issues/211586) A nested Claude CLI fork can lose the original user request
- [#211307](https://github.com/openclaw/openclaw/issues/211307) [Bug]: Cron run marked error "child-session handoff completed without a final assistant payload" after agents_wait already collected a failed collect=true child (2026.12.1)
- [#211567](https://github.com/openclaw/openclaw/issues/211567) Chat search finds a message from before /clear but cannot open it
- [#211580](https://github.com/openclaw/openclaw/issues/211580) PostgreSQL memory indexing repeatedly fetches large messages from the same chat
- [#211371](https://github.com/openclaw/openclaw/issues/211371) [Bug]: Up cannot recall history in a running Node REPL started with exec
- [#211599](https://github.com/openclaw/openclaw/issues/211599) Code Mode process poll drops an early stderr diagnostic after large stdout
- [#211577](https://github.com/openclaw/openclaw/issues/211577) Process paste adds escape bytes to a plain shell prompt
- [#211554](https://github.com/openclaw/openclaw/issues/211554) [Bug]: Reinstalling with a named profile reports success but skips upgrade checks
- [#211372](https://github.com/openclaw/openclaw/issues/211372) macOS: starting a stopped Gateway silently switches away from the Node selected by the LaunchAgent
- [#211329](https://github.com/openclaw/openclaw/issues/211329) OpenClaw ID nodes cannot reach pairing when the temporary directory contains a space
- [#211578](https://github.com/openclaw/openclaw/issues/211578) [Bug]: Automation preview shows a different Telegram topic from the outgoing report
- [#211323](https://github.com/openclaw/openclaw/issues/211323) Deferred system event gets stuck on a repeating reminder whose active hours never open
- [#211585](https://github.com/openclaw/openclaw/issues/211585) Queued WhatsApp swipe replies lose an explicitly requested quote
- [#211380](https://github.com/openclaw/openclaw/issues/211380) Space and Shift+Space type into the composer instead of scrolling the focused chat
- [#210723](https://github.com/openclaw/openclaw/issues/210723) [Bug]: Refreshing oMLX models keeps the old context limit after the server changes it
- [#209867](https://github.com/openclaw/openclaw/issues/209867) Images fail to load on later turns when the session runs in a worktree
- [#211561](https://github.com/openclaw/openclaw/issues/211561) Approving a Session Share permission can lock a paired device out
- [#211581](https://github.com/openclaw/openclaw/issues/211581) [Bug]: Premature Ollama compaction despite valid contextUsage causes full prompt reprocessing on second chat turn
- [#211564](https://github.com/openclaw/openclaw/issues/211564) Gateway speech conversion rejects a model supported by the channel’s provider
- [#211207](https://github.com/openclaw/openclaw/issues/211207) Gateway startup can fail when a short schema lock overlaps the webhook completion read
- [#211532](https://github.com/openclaw/openclaw/issues/211532) [Bug]: Realtime Talk shows "Realtime provider error" every turn when a relay sends its own response.create
- [#211494](https://github.com/openclaw/openclaw/issues/211494) [Bug]: Audio transcription with gpt-transcribe fails through LiteLLM proxies (verbose_json rejected)
- [#211378](https://github.com/openclaw/openclaw/issues/211378) Skills lint reports an existing folder as missing when a Markdown link ends in /
- [#211513](https://github.com/openclaw/openclaw/issues/211513) Update failure: plugin-target-unavailable (2026.9.4)
- [#211313](https://github.com/openclaw/openclaw/issues/211313) WhatsApp: group messages received during a reply are missing from the next mention
- [#211502](https://github.com/openclaw/openclaw/issues/211502) [Bug]: openai-completions clamps max_tokens to a useless value (16..2048) instead of compacting first — turn ends with stopReason=length and a 132-token "one heading" reply
- [#211180](https://github.com/openclaw/openclaw/issues/211180) Doctor model metadata persistence check retains four generated fields on main
- [#211469](https://github.com/openclaw/openclaw/issues/211469) Update to 2026.12.1 always rolls back (doctor-failed): post-activation doctor rejects legacy agents.defaults.heartbeat before migrating it
- [#211399](https://github.com/openclaw/openclaw/issues/211399) [Bug]: npm upgrade 2026.11.7 → 2026.12.1: `doctor --fix` fails with "Plugin codex Doctor source must be prepared before loading" (version-bound codex plugin left as a pending deferred migration); re-running doctor fails the same way
- [#210143](https://github.com/openclaw/openclaw/issues/210143) Failure alerts for owned isolated automations are lost when no channel route resolves
- [#211286](https://github.com/openclaw/openclaw/issues/211286) Upgrade tests stop OpenClaw before its configured WhatsApp plugin finishes installing
- [#211388](https://github.com/openclaw/openclaw/issues/211388) [Bug]: Telegram join-intro infinite retry loop on Channel Direct Messages (is_direct_messages: true) spawns isolated LLM turn every ~3m
- [#211251](https://github.com/openclaw/openclaw/issues/211251) Fallback QA scenario expects a backup after a normally completed blank reply
- [#211282](https://github.com/openclaw/openclaw/issues/211282) Moving a one-shot reminder earlier loses its queued system event
- [#210258](https://github.com/openclaw/openclaw/issues/210258) [Bug]: Discord-created automation saves its origin but omits the authenticated requester
- [#211266](https://github.com/openclaw/openclaw/issues/211266) Android Talk drops speech that takes longer than 45 seconds to generate

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 268,070 · **Open issues:** 54,279 · **Last push:** <1h ago

There were no new releases for Hermes Agent on December 4, 2026, but several significant updates were merged, including the restoration of the update/version button to the status bar (#163620) and a unification of the Items display into Overview, along with a new live Bot Computer Screen feature in the right panel (#163412). Key fixes were implemented to improve desktop functionality, such as ensuring that unattended turns can no longer push to main through git (#163680) and resolving a display issue with Thai sans-serif font fallbacks in the UI (#163415). A notable new issue has emerged concerning corrupt WhatsApp bridge sessions after reconnects, which may indicate deeper underlying problems that need urgent attention (#163178). Overall, it was a day focused on enhancements and addressing bugs within the system.

#### ✅ Merged PRs
- [#163620](https://github.com/NousResearch/hermes-agent/pull/163620) Desktop: the update/version button is back at the right end of the redesign's status bar
- [#163715](https://github.com/NousResearch/hermes-agent/pull/163715) fix(desktop): keep chat-plus only on the Agents header stand-in (HADESK-277)
- [#163680](https://github.com/NousResearch/hermes-agent/pull/163680) Unattended turns can no longer push to main through git --git-dir=…/.git, or edit a release
- [#163626](https://github.com/NousResearch/hermes-agent/pull/163626) Desktop tests: a Webapp boot retry test no longer fails at random
- [#163412](https://github.com/NousResearch/hermes-agent/pull/163412) feat(desktop): live Bot Computer Screen in Overview & right panel, unify Items into Overview (HADESK-194, HADESK-311)
- [#163644](https://github.com/NousResearch/hermes-agent/pull/163644) fix(desktop): Oswald Regular 400 / -1px display headers (HADESK-332)
- [#163632](https://github.com/NousResearch/hermes-agent/pull/163632) fix(desktop): line Library's Added dates up in their column; keep the item-details copy button inline (HADESK-274)
- [#163679](https://github.com/NousResearch/hermes-agent/pull/163679) feat(desktop): two-row Plugins & skills header with per-tab tools (HADESK-336)
- [#163415](https://github.com/NousResearch/hermes-agent/pull/163415) fix(desktop): add native Thai sans-serif font fallbacks to UI font stack (HADESK-266)

#### 🐛 New Issues
- [#163178](https://github.com/NousResearch/hermes-agent/issues/163178) WhatsApp bridge sessions corrupt silently after reconnect (Bad MAC / registered=false loop) `type/bug` `comp/gateway` `comp/plugins` `platform/whatsapp` 💬5
- [#163187](https://github.com/NousResearch/hermes-agent/issues/163187) [Bug]: Redesigned Desktop sidebar shares avatar artwork across gateways with the same profile ID `type/bug` `tool/file` `P2` `comp/desktop` 💬3
- [#163640](https://github.com/NousResearch/hermes-agent/issues/163640) [Bug]: Edit-agent dialog doubles its width when 高级 is expanded, and the avatar artwork grid scales with it (32px cells → 80px, 2 visible rows) `type/bug` `P2` `comp/desktop` 💬2
- [#163323](https://github.com/NousResearch/hermes-agent/issues/163323) Prompt cache clock: subprocess-transport routes (DirectSDK `process://`) are classified as OpenAI spec and as a local endpoint, so the cache never gets an expiry estimate `type/bug` `comp/agent` `P3` 💬2
- [#163610](https://github.com/NousResearch/hermes-agent/issues/163610) [Bug]: Desktop (redesign) - version/update pill and other classic status bar items are buried in Settings → System; no update-available signal in the shell `type/bug` `P2` `comp/desktop` `desktop/settings` 💬1
- [#163414](https://github.com/NousResearch/hermes-agent/issues/163414) [Bug]: Desktop (redesign) - the right panel's Items list is cut off, so some items can't be reached `type/bug` `P2` `comp/desktop` `area/webapp` 💬1
- [#163444](https://github.com/NousResearch/hermes-agent/issues/163444) [Bug]: Desktop (redesign) - narrow windows lose navigation: nav gone below 640px, chat list gone below 1024px `type/bug` `P2` `comp/desktop` `desktop/shell` 💬1
- [#163710](https://github.com/NousResearch/hermes-agent/issues/163710) browser.inactivity_timeout reaps the browser while the agent waits on clarify; no idle signal in results `type/bug` `comp/gateway` `comp/tools` `tool/browser` 💬1
- [#163475](https://github.com/NousResearch/hermes-agent/issues/163475) Desktop on Windows freezes 15-25s every few minutes: one blocking python.exe CreateProcess per profile `type/bug` `P2` `comp/desktop` `area/profiles` 💬1
- [#163671](https://github.com/NousResearch/hermes-agent/issues/163671) [Bug]: patch tool rewrites untouched LF lines to CRLF in mixed line-ending files `type/bug` `comp/tools` `tool/file` `P2` 💬1
- [#163727](https://github.com/NousResearch/hermes-agent/issues/163727) [Bug]: Resuming a bound Codex app-server thread via thread/resume omits newer Hermes session messages `bug`
- [#163321](https://github.com/NousResearch/hermes-agent/issues/163321) [Bug]: Model picker silently swaps to the fallback provider when the picked provider's login is dead (no error, no notice) `type/bug` `comp/agent` `provider/nous` `area/auth`
- [#163719](https://github.com/NousResearch/hermes-agent/issues/163719) [Bug]: Whitespace-only Anthropic thinking signatures pass truthiness checks and replay as HTTP 400 `type/bug` `comp/agent` `provider/anthropic` `P3`
- [#163718](https://github.com/NousResearch/hermes-agent/issues/163718) [Bug]: kanban PR acceptance pins GH_CONFIG_DIR=<profile>/gh, but routed profiles keep their gh login under <profile>/home/.config/gh (always 'gh has no login') `type/bug` `comp/cli` `comp/cron` `area/auth`
- [#163712](https://github.com/NousResearch/hermes-agent/issues/163712) Cron output delivered into Bot Chat reaches memory providers as the user's own message `type/bug` `comp/cron` `tool/memory` `P2`
- [#163711](https://github.com/NousResearch/hermes-agent/issues/163711) Linux/Wayland: headed Chrome for Testing never opens its DevTools port without --ozone-platform=x11 (working recipe) `type/bug` `comp/cli` `tool/browser` `area/config`
- [#163709](https://github.com/NousResearch/hermes-agent/issues/163709) browser_exec: click_at_xy dispatches off-screen coordinates silently `type/bug` `comp/tools` `tool/browser` `P3`
- [#163706](https://github.com/NousResearch/hermes-agent/issues/163706) [Bug]: Structural no-op backoff stays armed mid-turn and lets oversized CJK tool loops bypass compression `type/bug` `comp/agent` `P2` `area/compression`
- [#163705](https://github.com/NousResearch/hermes-agent/issues/163705) Remote app re-sends a message queued during a running turn after every subsequent reply (duplicate user turns) `type/bug` `P2`
- [#163703](https://github.com/NousResearch/hermes-agent/issues/163703) [Bug]: Bot "Edit agent" — the embedded live-capabilities list cannot scroll (overflow-hidden body × overflow:visible list cancel out) `type/bug` `P2` `comp/desktop` `desktop/settings`
- [#163701](https://github.com/NousResearch/hermes-agent/issues/163701) [Bug]: Delegated subagents in API server runs lose parent approval routing and fail as unattended `type/bug` `comp/agent` `comp/tools` `tool/terminal`
- [#163696](https://github.com/NousResearch/hermes-agent/issues/163696) [Bug]: Codex runtime unconditionally declines external MCP elicitation requests regardless of approval policy `type/bug` `comp/agent` `tool/mcp` `P2`
- [#163695](https://github.com/NousResearch/hermes-agent/issues/163695) Anthropic OAuth: bridge tools (tool_describe/tool_call/tool_search) not unprefixed, trigger 'Auto-repaired tool name' every call `type/bug` `comp/agent` `tool/mcp` `provider/anthropic`
- [#163690](https://github.com/NousResearch/hermes-agent/issues/163690) [Bug]: Webhook sessions expose clarify tool and hang waiting for an unreachable reply `type/bug` `comp/gateway` `comp/tools` `platform/webhook`
- [#163683](https://github.com/NousResearch/hermes-agent/issues/163683) [Bug]: patch fuzzy matching overwrites unchanged context lines and drops original bytes `type/bug` `comp/tools` `tool/file` `P2`

#### 🔒 Closed Issues
- [#163187](https://github.com/NousResearch/hermes-agent/issues/163187) [Bug]: Redesigned Desktop sidebar shares avatar artwork across gateways with the same profile ID
- [#163099](https://github.com/NousResearch/hermes-agent/issues/163099) [Bug]: Desktop (redesign) - Library: "Added" dates misaligned in the Links table; copy button wraps in item details
- [#163080](https://github.com/NousResearch/hermes-agent/issues/163080) [Bug]: Desktop (redesign) - Thai text, and Thai mixed with English, renders in a mismatched fallback font
- [#163414](https://github.com/NousResearch/hermes-agent/issues/163414) [Bug]: Desktop (redesign) - the right panel's Items list is cut off, so some items can't be reached
- [#162979](https://github.com/NousResearch/hermes-agent/issues/162979) desktop: local skins lose customCSS on the boot path, so skin CSS never reaches the window
- [#163444](https://github.com/NousResearch/hermes-agent/issues/163444) [Bug]: Desktop (redesign) - narrow windows lose navigation: nav gone below 640px, chat list gone below 1024px
- [#154196](https://github.com/NousResearch/hermes-agent/issues/154196) [Feature]: /new in long-lived gateway chats: "Conversation started" should reflect the reset boundary (opt-in flag)
- [#163475](https://github.com/NousResearch/hermes-agent/issues/163475) Desktop on Windows freezes 15-25s every few minutes: one blocking python.exe CreateProcess per profile
- [#163671](https://github.com/NousResearch/hermes-agent/issues/163671) [Bug]: patch tool rewrites untouched LF lines to CRLF in mixed line-ending files
- [#163102](https://github.com/NousResearch/hermes-agent/issues/163102) [UX]: Desktop (redesign) - two identical + buttons next to the sidebar's Agents heading do different things

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,135 · **Open issues:** 11,778 · **Last push:** <1h ago

On December 4, 2026, there were no new releases for vLLM; however, notable merged pull requests included enhancements related to ROCm and performance, such as the fix for `hipccl` include paths and improvements to the KV cache write on gfx950. The ongoing development also saw a focus on bug fixes, including addressing issues with the FlashInfer metadata builder and modern model components like the ModernBertDecoder. Among the new issues, a bug was reported where `get_device_attribute` only caches the first call, potentially causing stale values for subsequent queries. This day's activities reflect continued refinement and optimization of vLLM's capabilities within the AI ecosystem.

#### ✅ Merged PRs
- [#71149](https://github.com/vllm-project/vllm/pull/71149) [ROCm][Misc] Keep the indexer gather despecialization to the per-chunk sizes
- [#71664](https://github.com/vllm-project/vllm/pull/71664) [ROCm][CI] Build ci-selector's ROCm kernel recorder in the AMD Docker Build Metadata step
- [#71625](https://github.com/vllm-project/vllm/pull/71625) [Build] Declare CUDA kernel sources with per-compiler arch lists
- [#70906](https://github.com/vllm-project/vllm/pull/70906) [Core] PP microbatch cap: count waiting requests' computed tokens
- [#70889](https://github.com/vllm-project/vllm/pull/70889) [ROCm][MoE] Support routed-experts capture on monolithic MXFP4 experts
- [#71640](https://github.com/vllm-project/vllm/pull/71640) [CI] Skip failing inkling2 test on ROCm requiring humming until #67685 lands
- [#71120](https://github.com/vllm-project/vllm/pull/71120) [CI] Bump Transformers version to 5.25.1
- [#70540](https://github.com/vllm-project/vllm/pull/70540) [ROCm][Perf] Launch the per-token-head KV cache write with one wave on gfx950
- [#71212](https://github.com/vllm-project/vllm/pull/71212) [Spec Decode] Give HY-V4 DFly draft layers a construction-time writable KV alias
- [#70801](https://github.com/vllm-project/vllm/pull/70801) [XPU] Refactor XPU_MLA_SPARSE onto the common sparse MLA classes
- [#71276](https://github.com/vllm-project/vllm/pull/71276) [Feature][Nemotron Shortcut] Long-context BF16 serving: bounded SDSA workspaces and SDSA decode context parallelism
- [#68083](https://github.com/vllm-project/vllm/pull/68083) [Bugfix][Multimodal] Pass FlashInfer metadata in the Qwen3-Omni audio encoder
- [#71628](https://github.com/vllm-project/vllm/pull/71628) [CI] Fix a cross-stream race in the SimpleCPUOffload round-trip test
- [#71423](https://github.com/vllm-project/vllm/pull/71423) [Elastic EP] Fix CuteDSL accuracy after scaling
- [#71608](https://github.com/vllm-project/vllm/pull/71608) [Bugfix][Multimodal] Charge the stacked output of video/jpeg frame sequences
- [#70961](https://github.com/vllm-project/vllm/pull/70961) [Bugfix][Attention] Avoid invalid or draft-inherited skip_page_size_padded on SWA
- [#61584](https://github.com/vllm-project/vllm/pull/61584) [Bugfix] Reserve peer microbatch workspaces after profiling
- [#71267](https://github.com/vllm-project/vllm/pull/71267) [Bugfix][HiSparse] Keep residency scatter inputs contiguous
- [#71538](https://github.com/vllm-project/vllm/pull/71538) [CI][ROCm] Keep vLLM out of the spawned HIP memory probe in tests
- [#69390](https://github.com/vllm-project/vllm/pull/69390) [Bugfix][ROCm][Quantization] Use kFp8StaticChannelSym for FBGEMM & ModelOpt per-channel FP8
- [#71321](https://github.com/vllm-project/vllm/pull/71321) [Perf][Model Loader] Stream runai_streamer weights to the GPU on one rank
- [#71442](https://github.com/vllm-project/vllm/pull/71442) [Bugfix] Fix ModernBertDecoder on middle pipeline parallel stages
- [#71496](https://github.com/vllm-project/vllm/pull/71496) [CI] Enforce banned torch.cuda APIs with Ruff
- [#68033](https://github.com/vllm-project/vllm/pull/68033) [ROCm][DSv4.1] gfx942 large-step MoE for decode steps above the mono limit
- [#71357](https://github.com/vllm-project/vllm/pull/71357) [ROCm] Fix `hipccl` include path for `ROCm 10.3`
- [#71601](https://github.com/vllm-project/vllm/pull/71601) [CI] Allow time for cold MoE kernel compilation
- [#71076](https://github.com/vllm-project/vllm/pull/71076) [Bugfix][EPLB] Avoid duplicate profile buffer allocation and skip NCCL profile reservation for `torch_gloo`
- [#69369](https://github.com/vllm-project/vllm/pull/69369) [NIXL] Allow Mamba/SSM hybrids under PP and DCP in push mode
- [#69422](https://github.com/vllm-project/vllm/pull/69422) [Perf][Gemma4] Run attention and FFN only for logit rows in the last KV-producing layer
- [#71570](https://github.com/vllm-project/vllm/pull/71570) [MoE] Route compressed-tensors MXFP4 W4A16 MoE through the MXFP4 oracle
- [#70957](https://github.com/vllm-project/vllm/pull/70957) [CI/Build] Install `libturbojpeg` and `libwebp` for `vllm-rs` in Docker images
- [#71597](https://github.com/vllm-project/vllm/pull/71597) [Bugfix][Rust Frontend] Keep the continued DeepSeek V3.2 assistant turn's reasoning
- [#71596](https://github.com/vllm-project/vllm/pull/71596) [Rust Frontend] Export KVCR secondary-tier metrics
- [#71578](https://github.com/vllm-project/vllm/pull/71578) [Rust Frontend] Match Qwen3 Coder tool-call wrappers by token identity
- [#71595](https://github.com/vllm-project/vllm/pull/71595) [Rust Frontend] Accept top_k -1 on /v1/messages
- [#71535](https://github.com/vllm-project/vllm/pull/71535) [MM] Support mm_device_do_normalize for DiffusionGemma
- [#67585](https://github.com/vllm-project/vllm/pull/67585) [Model] Add Alpamayo 2 Edge (reasoning model)
- [#68978](https://github.com/vllm-project/vllm/pull/68978) [LoRA][MoE] Match plain checkpoint names on LoRA-wrapped experts
- [#67535](https://github.com/vllm-project/vllm/pull/67535) [KV Offload] Add tiering lookup sync time counters, deprecate the sync delay histogram
- [#71498](https://github.com/vllm-project/vllm/pull/71498) [Perf][EC Connector] Build NIXL transfer descriptors as an Nx3 array
- [#71190](https://github.com/vllm-project/vllm/pull/71190) [Inkling2] Warn when sharing KV across loop passes
- [#71579](https://github.com/vllm-project/vllm/pull/71579) [CI] Fix check-dead-code failures on main

#### 🐛 New Issues
- [#71462](https://github.com/vllm-project/vllm/issues/71462) [RFC]: Shared `mm_device_do_resize`: image resize + patchify on GPU 💬6
- [#71521](https://github.com/vllm-project/vllm/issues/71521) [Bug]: `get_device_attribute` in `csrc/cuda_utils_kernels.cu` caches only the first call in a single `static int`, returning stale values for all subsequent `(attribute, device)` queries `bug` `rocm` 💬4
- [#71487](https://github.com/vllm-project/vllm/issues/71487) [Performance]: Batch-invariant matmul on A100 (SM 8.0) has no tuned or generic config; decode 2-3x slower than with batch invariance off `batch-invariance` 💬3
- [#71486](https://github.com/vllm-project/vllm/issues/71486) [Performance]: Breakable CUDA graphs cost Gemma-2-9B ~18% prefill / ~15% decode under VLLM_BATCH_INVARIANT=1 (H100) `batch-invariance` 💬3
- [#71537](https://github.com/vllm-project/vllm/issues/71537) [RFC]: Pad unaligned vision MLP intermediate sizes for faster BF16 inference `quantization` 💬3
- [#71443](https://github.com/vllm-project/vllm/issues/71443) Weight-checker verdict lacks candidate/update identity; stale verdict can be reused 💬3
- [#71494](https://github.com/vllm-project/vllm/issues/71494) [Bug]: FlashInfer metadata builder: paged_kv_indptr staging buffer can be overwritten by the next step while its async H2D copy is still in flight `bug` 💬3
- [#71647](https://github.com/vllm-project/vllm/issues/71647) [RFC]: Fused gated-MLP GEMM epilogue `RFC` 💬2
- [#71499](https://github.com/vllm-project/vllm/issues/71499) [Bug]: Greedy output diverges when a batch mixes `repetition_penalty` and `n>1` and a later request joins `bug` 💬2
- [#71610](https://github.com/vllm-project/vllm/issues/71610) [Bug]: Qwen3.5 next-token logprobs vary with prefill chunking when FlashInfer GDN CP is enabled `bug` `qwen` 💬1
- [#71623](https://github.com/vllm-project/vllm/issues/71623) [Bug]: --cpu-offload-gb no longer reduces GPU memory for an AWQ (Marlin) model (0.33.0 and 0.34.0; worked in 0.25.1) `quantization` 💬1
- [#71632](https://github.com/vllm-project/vllm/issues/71632) [RFC]: Network-cost-aware EPLB: the rearrangement gate on every platform, topology-aware migration and locality-aware replica selection 💬1
- [#71531](https://github.com/vllm-project/vllm/issues/71531) [RFC]: GQA-aware per-channel int4 KV-cache decode kernel to close the int4-vs-bf16 decode gap (measured 3.3-3.7x on MI300X) `rocm` 💬1
- [#71520](https://github.com/vllm-project/vllm/issues/71520) [Bug]: Qwen3.5/3.6/3.8 tokenized with Qwen2's split rule under transformers 5.16 (NVIDIA 26.09 container) — Thai/Hindi/Arabic combining marks split off, generation drops vowel/tone marks `qwen` `nvidia` 💬1
- [#71503](https://github.com/vllm-project/vllm/issues/71503) [Performance][ROCm] CDNA ranks ROCM_ATTN first for models with sliding-window layers, where it runs the Triton paged-attention fallback (~10x slower than ROCM_AITER_UNIFIED_ATTN on MI355X at 100k context) `rocm` `quantization` 💬1
- [#71430](https://github.com/vllm-project/vllm/issues/71430) [RFC]: [CPU] Inkling 2 Mini on Xeon (AMX): is an inkling2/cpu/ backend wanted, and what first? `quantization` `inkling` 💬1
- [#71440](https://github.com/vllm-project/vllm/issues/71440) [Bug]: Garbage output after the GPU sits idle on RTX PRO 4500 Blackwell (sm_120), with enforce_eager; only a process restart recovers 💬1
- [#71427](https://github.com/vllm-project/vllm/issues/71427) [RFC]: Allocate per-loop KV cache by each request's loop count `RFC` `quantization` 💬1
- [#71429](https://github.com/vllm-project/vllm/issues/71429) [Bug]: PyNccl grouped send/recv (all_to_all_single, batch-sharded sampling) raises "NCCL operation in progress" when NCCL_COMM_BLOCKING=0 `rocm` 💬1
- [#71690](https://github.com/vllm-project/vllm/issues/71690) [Bug]: FlashInfer all-reduce fallback to backend=trtllm produces NaN / corrupted generations at TP=8 on B200 (SM100)
- [#71688](https://github.com/vllm-project/vllm/issues/71688) [Doc]: Contributing guide test steps fail on CPU with missing tblib
- [#71672](https://github.com/vllm-project/vllm/issues/71672) [Bug]: Audio transcriptions silently ignore top-level no_repeat_ngram_size
- [#71666](https://github.com/vllm-project/vllm/issues/71666) [RFC]: Fine-grained parallelism `RFC`
- [#71658](https://github.com/vllm-project/vllm/issues/71658) [Feature]: Support language-backbone LoRA for LFM3-VL
- [#71651](https://github.com/vllm-project/vllm/issues/71651) [Bug]: verbose_json transcriptions omit duration-based usage
- [#71643](https://github.com/vllm-project/vllm/issues/71643) [Bug]: _has_module logs a false "was found but failed to import" traceback when a parent package is not installed (torchcodec)
- [#71642](https://github.com/vllm-project/vllm/issues/71642) [Bug]: _copy_runs_kernel takes ~42 ms per copy-on-write on hybrid models with LBNHC: _block_copy_runs splits contiguous pages into 144-byte runs
- [#71638](https://github.com/vllm-project/vllm/issues/71638) [RFC]: Auto-enable FlashInfer PCIe IPC all-reduce for small messages on single-node PCIe hosts with full peer access `RFC`
- [#71630](https://github.com/vllm-project/vllm/issues/71630) [RFC] Carry prompt block hashes in `GenerateRequest`
- [#71600](https://github.com/vllm-project/vllm/issues/71600) [Security] Request remediation and release timeline for 26 Snyk findings in vLLM 0.34.0 `bug`
- [#71588](https://github.com/vllm-project/vllm/issues/71588) [Bug]: Inkling 2 HummingNVFP4Experts.bmm passes tile-padded plan.rows as valid_shape_m instead of routed rows `bug` `quantization` `inkling`
- [#71590](https://github.com/vllm-project/vllm/issues/71590) [Feature]: Option to release the model weights in checkpoint prepare `feature request`
- [#71553](https://github.com/vllm-project/vllm/issues/71553) [RFC]: Prefill lane: prefill long prompts concurrently with decode `RFC`
- [#71539](https://github.com/vllm-project/vllm/issues/71539) [Bug]: Mooncake connector applies one kernel-block split ratio to every KV cache group
- [#71545](https://github.com/vllm-project/vllm/issues/71545) [RFC]: [NIXL Push] Let the producer cover a slow or failed decode-side Store read `RFC` `kv-connector`
- [#71515](https://github.com/vllm-project/vllm/issues/71515) [Feature]: Warn when an EAGLE-3 draft vocabulary cannot draft the served language `speculative-decoding`
- [#71516](https://github.com/vllm-project/vllm/issues/71516) [RFC]: Should hybrid KV cache groups share capacity at different physical page sizes?
- [#71514](https://github.com/vllm-project/vllm/issues/71514) [Doc]: Suffix decoding guidance for high-fertility scripts (e.g. Indian languages)
- [#71509](https://github.com/vllm-project/vllm/issues/71509) [Feature]: [RFC]: UMBP framework observability roadmap `feature request`
- [#71506](https://github.com/vllm-project/vllm/issues/71506) [Bug]: RayExecutorV2 leaks workers on init failure and triggers Ray auto-init / ActorHandleNotFoundError on disconnected shutdown
- [#71500](https://github.com/vllm-project/vllm/issues/71500) [Feature]: Add support for Tencent OmniEVIE-4B multimodal multi-vector embedding model `feature request` `multi-modality` `pooling`
- [#71483](https://github.com/vllm-project/vllm/issues/71483) [Performance]: CPU KV hint release scans unrelated pending retains on the scheduler thread `scheduler`
- [#71480](https://github.com/vllm-project/vllm/issues/71480) [RFC]: Consolidate SM120 Fused-MoE Backend Defaults (RTX 5090 & RTX PRO 6000 Benchmark Matrix) `quantization`
- [#71465](https://github.com/vllm-project/vllm/issues/71465) Ripple-65B-Preview [Docs] Feedback for `/en/latest/design/plugin_system/` `documentation`

#### 🔒 Closed Issues
- [#48297](https://github.com/vllm-project/vllm/issues/48297) [RFC] LoRA Correctness and Lifecycle for RL Training
- [#53013](https://github.com/vllm-project/vllm/issues/53013) [Bug]: CUDA graph memory profiling estimation is too huge
- [#67865](https://github.com/vllm-project/vllm/issues/67865) [RFC]: Opt-in online quantization of the target model LM head
- [#51220](https://github.com/vllm-project/vllm/issues/51220) [RFC][Rust Frontend] Complete RL control-plane endpoint parity
- [#70636](https://github.com/vllm-project/vllm/issues/70636) [Bug][KV Offload]: GDS offload (FSOffloadingSpec) with canonical_layout and TP>=2 silently loads another rank's KV
- [#69490](https://github.com/vllm-project/vllm/issues/69490) [XPU][INC] Should `VLLM_XPU_INC_WNA16_BACKEND=auto` keep selecting ARK for sym int4 on Arc Pro B70? w4a16 decodes 17–33% faster end to end
- [#69388](https://github.com/vllm-project/vllm/issues/69388) [Bug]: FBGEMM & ModelOpt per-channel FP8 emit kFp8StaticTokenSym, bypassing ROCm AITER linear kernels
- [#69010](https://github.com/vllm-project/vllm/issues/69010) [Feature]: Use Ruff banned-api to block torch.cuda calls
- [#71520](https://github.com/vllm-project/vllm/issues/71520) [Bug]: Qwen3.5/3.6/3.8 tokenized with Qwen2's split rule under transformers 5.16 (NVIDIA 26.09 container) — Thai/Hindi/Arabic combining marks split off, generation drops vowel/tone marks
- [#67851](https://github.com/vllm-project/vllm/issues/67851) Race in auto NUMA binding when workers start concurrently: AssertionError in _mp_set_executable
- [#71407](https://github.com/vllm-project/vllm/issues/71407) [Doc]:
- [#71483](https://github.com/vllm-project/vllm/issues/71483) [Performance]: CPU KV hint release scans unrelated pending retains on the scheduler thread
- [#63945](https://github.com/vllm-project/vllm/issues/63945) [Bug]: FLEX_ATTENTION fails on EmbeddingGemma 2 (encoder-only): create_block_mask compiled with mode="reduce-overhead" returns CUDAGraph outputs that get overwritten

### SGLang (`sgl-project/sglang`)

**Stars:** 39,356 · **Open issues:** 7,824 · **Last push:** <1h ago

On December 4, 2026, SGLang saw no new releases but a series of important merged pull requests that enhance its functionality and performance. Notable improvements include the introduction of grouped attention for high-quality steps in diffusion processes (#54887) and documentation enhancements related to per-model choices of MoE and linear attention (#55093). Significant fixes were made to ensure compatibility with various models and to address issues such as normalization in fused add-norm kernels (#54242) and padding audio embeddings in batching (#54241). Among new issues, a particularly concerning bug was reported related to EAGLE/EAGLE3 speculative decoding on OPT models, which caused crashes due to an attribute error (#54854).

#### ✅ Merged PRs
- [#51710](https://github.com/sgl-project/sglang/pull/51710) [CI] test-kits: Report their metrics through dump_metric
- [#53825](https://github.com/sgl-project/sglang/pull/53825) [Feat] pd: Negotiate the transfer backend and control-plane wire version on /route
- [#54887](https://github.com/sgl-project/sglang/pull/54887) [Perf] Diffusion: Use grouped attention on late HiDream-O1 high-quality steps on SM100
- [#55093](https://github.com/sgl-project/sglang/pull/55093) [Doc] speculative: Document per-model MoE and linear-attention choices
- [#55054](https://github.com/sgl-project/sglang/pull/55054) [Refactor] moe: Retire the draft MoE swap contexts and read per-model values in a model scope
- [#55053](https://github.com/sgl-project/sglang/pull/55053) [Fix] speculative: Build and run STANDALONE and multi-layer EAGLE drafts with their own MoE runner
- [#55052](https://github.com/sgl-project/sglang/pull/55052) [Refactor] moe: Resolve MoE backends and the shared-expert layout once per model
- [#55051](https://github.com/sgl-project/sglang/pull/55051) [Refactor] attention: Resolve linear-attention kernels once per model
- [#55050](https://github.com/sgl-project/sglang/pull/55050) [Refactor] model-runner: Bind a runner's per-model values in one scope
- [#54242](https://github.com/sgl-project/sglang/pull/54242) [Fix] [CPU] normalization: Respect residual strides in fused add-norm kernels
- [#54241](https://github.com/sgl-project/sglang/pull/54241) [Fix] gemma3n: Pad audio embeddings before batching
- [#54224](https://github.com/sgl-project/sglang/pull/54224) [Fix] multimodal: Preserve token IDs in MiMo-ASR audio prompts
- [#54561](https://github.com/sgl-project/sglang/pull/54561) [Feat] mem_cache: Tell the KV pool which request rows static storage handed out, at the next forward
- [#52402](https://github.com/sgl-project/sglang/pull/52402) [Feat] hicache: Publish KVCR DRAM residency for Dynamo
- [#52125](https://github.com/sgl-project/sglang/pull/52125) [Fix] rust-server: Resume streamed Gemma 4 reasoning after a tool response
- [#51821](https://github.com/sgl-project/sglang/pull/51821) [Fix] multimodal: Match the uncached RGB conversion on artifact cache misses
- [#51754](https://github.com/sgl-project/sglang/pull/51754) [Feat] rust-server: Accept the encoder an external router selected
- [#54060](https://github.com/sgl-project/sglang/pull/54060) [Fix] weight_cache: Include MoE runner in cache compatibility checks
- [#54426](https://github.com/sgl-project/sglang/pull/54426) [Fix] multimodal: Keep KV prefix sharing across requests with different media
- [#54925](https://github.com/sgl-project/sglang/pull/54925) [Doc] install: Add native build prerequisites before first launch
- [#49773](https://github.com/sgl-project/sglang/pull/49773) [Doc] hicache: Document buffer_only anchor-lock cap and DP-attention scaling of schedule conservativeness
- [#54945](https://github.com/sgl-project/sglang/pull/54945) [Perf] Diffusion: Avoid repeated quality-fusion scans on unmarked transformers
- [#53509](https://github.com/sgl-project/sglang/pull/53509) [Refactor] mem_cache: Split path components through one shared node-split policy
- [#54961](https://github.com/sgl-project/sglang/pull/54961) [AMD] amd_march: Rebase onto v1.0.0
- [#55076](https://github.com/sgl-project/sglang/pull/55076) [Perf] Diffusion: Fuse SANA-WM bidirectional temporal K filtering
- [#54331](https://github.com/sgl-project/sglang/pull/54331) [Refactor] cleanup: Remove dead code left by recent refactors, with no behavior change
- [#54995](https://github.com/sgl-project/sglang/pull/54995) [Perf] Diffusion: Replay camera-conditioned SANA-WM Stage 1 denoising with breakable CUDA graphs
- [#55059](https://github.com/sgl-project/sglang/pull/55059) [Fix] tests: Initialize device capability in the FA4 tree attention fixture
- [#55075](https://github.com/sgl-project/sglang/pull/55075) [Fix] tests: Set the Mooncake metrics port in the speculative HiCache storage test
- [#53351](https://github.com/sgl-project/sglang/pull/53351) [Feat] [Intel] quantization: Support AutoRound W8A16 and mixed W4/W8/W16
- [#54973](https://github.com/sgl-project/sglang/pull/54973) [Perf] Diffusion: speed up the high-quality Qwen decoder upsample on SM103
- [#54392](https://github.com/sgl-project/sglang/pull/54392) [Fix] [AMD] diffusion: Set not default to aiter attention on gfx1151
- [#49827](https://github.com/sgl-project/sglang/pull/49827) [Perf] [NVIDIA] minimax-h3: add prepared QKV exchange for dense and SubBlock Sage
- [#51578](https://github.com/sgl-project/sglang/pull/51578) [Fix] fp8: Accept pre-quantized MXFP8 experts in a weight update
- [#55065](https://github.com/sgl-project/sglang/pull/55065) [Doc] cookbook: Add GLM-5.3-Flash AgentX launches and refresh SemiAnalysis AgentX lanes
- [#48400](https://github.com/sgl-project/sglang/pull/48400) [Chore] [AMD] Triton3.9: triton3.9 for rocm10 gfx950
- [#54947](https://github.com/sgl-project/sglang/pull/54947) [Perf] Diffusion: Use native grouped SDPA for masked HiDream attention

#### 🐛 New Issues
- [#55024](https://github.com/sgl-project/sglang/issues/55024) [Feature] Complete sgl-router gateway loopback mode over sglang.api.v1 💬2
- [#55026](https://github.com/sgl-project/sglang/issues/55026) [CI] test_tree_attention.py fails on main: FlashAttentionBackend has no attribute device_capability 💬2
- [#54960](https://github.com/sgl-project/sglang/issues/54960) [Feature] Experimental Ascend 310P backend support 💬2
- [#54854](https://github.com/sgl-project/sglang/issues/54854) [Bug] EAGLE/EAGLE3 speculative decoding on OPT crashes: `'OPTModel' object has no attribute 'embed_tokens'` 💬2
- [#54851](https://github.com/sgl-project/sglang/issues/54851) [Bug] `--attention-backend flashmla` on a non-MLA model crashes with `'ModelConfig' object has no attribute 'kv_lora_rank'` 💬2
- [#54910](https://github.com/sgl-project/sglang/issues/54910) [Bug] Inkling2 on GB10 (sm_121): FA4 extend fails with CUDA_LAUNCH_INVALID_CONFIG after a long cached prefix 💬1
- [#54867](https://github.com/sgl-project/sglang/issues/54867) [Bug] `--kv-canary` on hybrid linear-attention models crashes: no attacher registered for `HybridLinearKVPool` 💬1
- [#55113](https://github.com/sgl-project/sglang/issues/55113) [Bug] minimax-m3 tool parser: Optional[int] arguments come back as strings, and non-streaming strips trailing newlines from string values
- [#55108](https://github.com/sgl-project/sglang/issues/55108) [Feature] Serve Amazon Ergo on Hopper (SM90) via W4AFP8 (INT4 experts + FP8 activations)
- [#55090](https://github.com/sgl-project/sglang/issues/55090) [Bug] Llama 3.2 tool-call parser drops the first character of trailing text
- [#55055](https://github.com/sgl-project/sglang/issues/55055) [RFC] Share the API server and make routing policies optional
- [#55056](https://github.com/sgl-project/sglang/issues/55056) [Bug] Main server process initializes CUDA at import, so idle GPUs stay at boost clocks and CUDA_DISABLE_PERF_BOOST can't be set by a flag
- [#55023](https://github.com/sgl-project/sglang/issues/55023) [Bug] sgl-router rejects thinking.display="updates" from Claude Code with HTTP 400
- [#54979](https://github.com/sgl-project/sglang/issues/54979) [CI] [AMD] Runner maintenance switch for PR Test (AMD)
- [#54972](https://github.com/sgl-project/sglang/issues/54972) [Bug] DeepSeek-V4 HiSparse rejects valid decode page allocations when C4 is full
- [#54928](https://github.com/sgl-project/sglang/issues/54928) [Bug][NPU] logprob_processor selects CUDA-only paths on Ascend because Tensor.is_cuda is aliased to NPU
- [#54926](https://github.com/sgl-project/sglang/issues/54926) [Bug] Streaming with stop_regex emits part of the stop sequence before the match completes
- [#54904](https://github.com/sgl-project/sglang/issues/54904) PyTorch sampler: use the `torch.topk(max_top_k)` shortcut when capturing the sampling mask
- [#54900](https://github.com/sgl-project/sglang/issues/54900) [Bug] Xing4_0 drops JSON tool calls when argument text contains <param_key>
- [#54860](https://github.com/sgl-project/sglang/issues/54860) [Bug] --dtype float32 fails at startup on B200: rmsnorm / qknorm kernels have no float32 path
- [#54857](https://github.com/sgl-project/sglang/issues/54857) [Bug] Triton attention on MLA models OOMs at startup on B200 (attn_logits sized by 256 KV splits x max_running_requests)
- [#54855](https://github.com/sgl-project/sglang/issues/54855) [Bug] EAGLE/NEXTN with omitted `--speculative-eagle-topk` crashes: `'>' not supported between instances of 'NoneType' and 'int'`
- [#54852](https://github.com/sgl-project/sglang/issues/54852) [Bug] Invalid `--log-level` raises `AttributeError: module 'logging' has no attribute ...` instead of a validation error
- [#54850](https://github.com/sgl-project/sglang/issues/54850) [Bug] `--encoder-only` on a multimodal model crashes with `IndexError: list index out of range` while initializing the Triton KV pool
- [#54824](https://github.com/sgl-project/sglang/issues/54824) [Bug] gpt-oss with --speculative-algorithm NGRAM is rejected at startup on B200
- [#54818](https://github.com/sgl-project/sglang/issues/54818) [Bug] float16 hybrid (mamba/GDN) models crash at the first prefill: conv-state pool is always bfloat16

#### 🔒 Closed Issues
- [#45816](https://github.com/sgl-project/sglang/issues/45816) [RFC] Complete migration to the shared api.v1 backend API
- [#42369](https://github.com/sgl-project/sglang/issues/42369) [Bug][KV Cache] nvfp4 KV silently reuses the checkpoint's fp8-calibrated k/v_scale as NVFP4 global scale → deterministic long-context corruption (single-variable proof, sm_120)
- [#41743](https://github.com/sgl-project/sglang/issues/41743) [Bug] `--enable-return-routed-experts` returns all-zero routings on the triton-kernels / flashinfer top-k paths
- [#48232](https://github.com/sgl-project/sglang/issues/48232) [RFC] Engine-free render service for sglang-processor over gRPC (Lower/Respond), including Messages and Responses
- [#55026](https://github.com/sgl-project/sglang/issues/55026) [CI] test_tree_attention.py fails on main: FlashAttentionBackend has no attribute device_capability
- [#42367](https://github.com/sgl-project/sglang/issues/42367) [Bug] SM120: DeepSeek-V4.1-Flash decode CUDA graph capture fails with FlashInfer 0.7.0 because `_DECODE_DSV4_DISPATCH` is no longer iterable
- [#51866](https://github.com/sgl-project/sglang/issues/51866) [Feature] muse-spark: Cap Marlin M blocks at 16 rows for small batches under EP
- [#51865](https://github.com/sgl-project/sglang/issues/51865) [Feature] muse-spark: trtllm_mha is ~12% faster than the default fa3 on H200 (TP8/EP8, FP8 KV, DFLASH)
- [#54592](https://github.com/sgl-project/sglang/issues/54592) [Bug] multimodal: Per-request media cache_salt (#47120) wipes KV prefix cache on every multi-turn image append (fixed by #54426)
- [#46418](https://github.com/sgl-project/sglang/issues/46418) [Bug] JIT link fails with the pip CUDA toolkit: -L$CUDA_HOME/lib64 -lcudart doesn't match its lib/libcudart.so.13 layout
- [#42397](https://github.com/sgl-project/sglang/issues/42397) [Bug] --speculative-token-map crashes at TP>1 (device-side assert in init_lm_head): global hot-token ids index a vocab-sharded lm_head
- [#42373](https://github.com/sgl-project/sglang/issues/42373) [Bug] DeepSeekV31Detector streaming drops the arguments when a complete tool call arrives in one delta
- [#42327](https://github.com/sgl-project/sglang/issues/42327) [Bug] DeepSeek V3 tool-call parser streams arguments "{}" when the closing fence and end tokens arrive in one stream event (MTP / --stream-interval > 1)
- [#53179](https://github.com/sgl-project/sglang/issues/53179) [Bug] Nemotron VL: a text prompt with several images puts every image at the first placeholder
- [#53178](https://github.com/sgl-project/sglang/issues/53178) [Bug] Nemotron 3.5 Super VL: video frames are resized to a 224 px square instead of the checkpoint's aspect-preserving size
- [#53177](https://github.com/sgl-project/sglang/issues/53177) [Bug] Nemotron VL: every video request returns HTTP 500 on the default GPU video decode
- [#53597](https://github.com/sgl-project/sglang/issues/53597) [Bug] sampling: a custom_params that is not an object of scalars crashes the scheduler

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 137,160 · **Open issues:** 2,765 · **Last push:** <1h ago

Today, the llama.cpp project released version b12969, featuring the new qwen4 model, and improved performance for the hexagon's conv2d_dw 5x5 kernels in version b12966. Additionally, several user interface enhancements were merged, including a fix for CORS origin handling in #33602 and an updated image slideshow feature in #33622. Notably, new issues surfaced, including a significant bug in checkpoint loading related to attention biases for qwen3 and related models (#33594), which could impact users' workflows. Overall, it was an active day in development, with key updates enhancing both model capabilities and user experience.

#### 🚀 New Releases
- [b12969](https://github.com/ggml-org/llama.cpp/releases/tag/b12969) b12969
- [b12966](https://github.com/ggml-org/llama.cpp/releases/tag/b12966) b12966
- [b12963](https://github.com/ggml-org/llama.cpp/releases/tag/b12963) b12963
- [b12962](https://github.com/ggml-org/llama.cpp/releases/tag/b12962) b12962
- [b12957](https://github.com/ggml-org/llama.cpp/releases/tag/b12957) b12957
- [b12952](https://github.com/ggml-org/llama.cpp/releases/tag/b12952) b12952
- [b12951](https://github.com/ggml-org/llama.cpp/releases/tag/b12951) b12951
- [b12950](https://github.com/ggml-org/llama.cpp/releases/tag/b12950) b12950
- [b12948](https://github.com/ggml-org/llama.cpp/releases/tag/b12948) b12948
- [b12946](https://github.com/ggml-org/llama.cpp/releases/tag/b12946) b12946

#### ✅ Merged PRs
- [#32982](https://github.com/ggml-org/llama.cpp/pull/32982) hexagon: move conv2d_dw kernels to a separate file
- [#33221](https://github.com/ggml-org/llama.cpp/pull/33221) vulkan: add subgroup shader for pool1d
- [#33611](https://github.com/ggml-org/llama.cpp/pull/33611) rpc : fix stale alloc_size cache entry reused for larger src tensor
- [#33622](https://github.com/ggml-org/llama.cpp/pull/33622) ui: one slideshow for every image of the conversation, in its order
- [#33626](https://github.com/ggml-org/llama.cpp/pull/33626) model: qwen4
- [#32979](https://github.com/ggml-org/llama.cpp/pull/32979) hexagon: conv2d_dw 5x5 performance improvement
- [#33575](https://github.com/ggml-org/llama.cpp/pull/33575) gguf-py : allow F64 and integer tensors in gguf_convert_endian
- [#33615](https://github.com/ggml-org/llama.cpp/pull/33615) ui: rejoin a dropped reply once the page is back
- [#33619](https://github.com/ggml-org/llama.cpp/pull/33619) ui: fix build OOM in eslint by dropping the type-aware lint of plain .ts files
- [#33548](https://github.com/ggml-org/llama.cpp/pull/33548) gguf-py : parse bool values in gguf-set-metadata
- [#33602](https://github.com/ggml-org/llama.cpp/pull/33602) ui: answer a list of CORS origins with the origin that asked
- [#33557](https://github.com/ggml-org/llama.cpp/pull/33557) models: laguna/afmoe: move inp_out_ids crop before attn_o_proj in last layer
- [#32916](https://github.com/ggml-org/llama.cpp/pull/32916) vulkan: SSM_SCAN optimizations and coopmat2 support
- [#31022](https://github.com/ggml-org/llama.cpp/pull/31022) vulkan: hoist K-quant dequant in mul_mat_vecq
- [#25584](https://github.com/ggml-org/llama.cpp/pull/25584) ggml : fix view init skipped after buft max_size split
- [#33598](https://github.com/ggml-org/llama.cpp/pull/33598) ui: name the MCP server of each tool in /tools, and let MCP servers' icons load
- [#33600](https://github.com/ggml-org/llama.cpp/pull/33600) CUDA: add internal ops
- [#33599](https://github.com/ggml-org/llama.cpp/pull/33599) ui: lighten the secondary badge in light mode
- [#33587](https://github.com/ggml-org/llama.cpp/pull/33587) tests: fix test-jinja build on Windows with MSVC
- [#33389](https://github.com/ggml-org/llama.cpp/pull/33389) cuda : add flat 1D kernel for small-ne0 non-contiguous CONCAT
- [#33507](https://github.com/ggml-org/llama.cpp/pull/33507) CUDA: vectorize Inkling 2 depth_mix with float4
- [#33495](https://github.com/ggml-org/llama.cpp/pull/33495) deepseek41 : cut the indexer candidate mask memory
- [#33534](https://github.com/ggml-org/llama.cpp/pull/33534) metal : remove the quantized FA kernels for head sizes that are not multiples of 32
- [#33000](https://github.com/ggml-org/llama.cpp/pull/33000) ggml : add internal ops

#### 🐛 New Issues
- [#33580](https://github.com/ggml-org/llama.cpp/issues/33580) Misc. bug: ggml-hrx: deadlock in cleanup path on Windows (affects all binaries) `bug-unconfirmed` 💬2
- [#33594](https://github.com/ggml-org/llama.cpp/issues/33594) Eval bug: attention_bias=true checkpoints fail to load for qwen3, qwen3moe, olmo2, arcee, smollm3 and command-r (attn_output.bias is not created) 💬2
- [#33631](https://github.com/ggml-org/llama.cpp/issues/33631) Feature Request: show input-layer weights (token_embd, per_layer_token_embd) apart in the memory breakdown 💬1
- [#33593](https://github.com/ggml-org/llama.cpp/issues/33593) Eval bug: Qwen2-MoE checkpoints with tied embeddings fail to load (output.weight not found), and mlp_only_layers fails to convert 💬1
- [#33568](https://github.com/ggml-org/llama.cpp/issues/33568) Misc. bug: memory breakdown for --split-mode tensor is reported on "Meta()" instead of per GPU `bug-unconfirmed` 💬1
- [#33637](https://github.com/ggml-org/llama.cpp/issues/33637) Eval bug: HIP tensor split deadlocks in internal AllReduce copy-engine path during long prefill (2x RX 6900 XT, gfx1030)
- [#33635](https://github.com/ggml-org/llama.cpp/issues/33635) Misc. bug: CUDA: flash attention over K/V rows (#29510) is disabled on Volta, so --kv-unified keeps the multi-sequence penalty `bug-unconfirmed`
- [#33634](https://github.com/ggml-org/llama.cpp/issues/33634) Misc. bug: SYCL LIGHTNING_INDEXER returns NaN/inf for q4_0/q4_1/q5_1 K with one oneAPI image only `bug-unconfirmed`
- [#33633](https://github.com/ggml-org/llama.cpp/issues/33633) Misc. bug: SYCL GROUP_NORM ignores ne[3] (test-backend-ops GROUP_NORM ne=[3,1,1,65537] fails) `bug-unconfirmed`
- [#33632](https://github.com/ggml-org/llama.cpp/issues/33632) Eval bug: SYCL tg regression (~18%) on Qwen3.5/3.6 (qwen35, qwen35moe) on Arrow Lake iGPU between 07ba74b and b9fcf77 `bug-unconfirmed`
- [#33630](https://github.com/ggml-org/llama.cpp/issues/33630) Metal: run every kernel at any SIMD-group width (Intel 8/16/32, AMD 64) through a virtual 32-lane simdgroup
- [#33627](https://github.com/ggml-org/llama.cpp/issues/33627) Misc. bug: [UI] Conversation navigation shortcuts conflict with standard macOS text editing shortcuts `bug-unconfirmed`
- [#33625](https://github.com/ggml-org/llama.cpp/issues/33625) Vulkan: pp regression on Radeon 780M (RDNA3 iGPU, RADV) since #32528
- [#33574](https://github.com/ggml-org/llama.cpp/issues/33574) Misc. bug: gguf_convert_endian.py rejects F64 and integer tensors `bug-unconfirmed`
- [#33623](https://github.com/ggml-org/llama.cpp/issues/33623) Feature Request: gguf-new-metadata: set or add any scalar metadata key
- [#33616](https://github.com/ggml-org/llama.cpp/issues/33616) Eval bug: Ergo + draft-dspark on Metal: missing t_layer_inp, FP16 overflow NaN in prefill and in draft flash attention
- [#33605](https://github.com/ggml-org/llama.cpp/issues/33605) Compile bug: XTheadVector build fails as the incorrect macro is checked in ggml-cpu in vec.cpp `bug-unconfirmed`
- [#33603](https://github.com/ggml-org/llama.cpp/issues/33603) Misc. bug: HIP ~19% prompt-processing regression on gfx1151 (Strix Halo) since #31617 `bug-unconfirmed`
- [#33601](https://github.com/ggml-org/llama.cpp/issues/33601) cuda/cpu/vulkan: `wrap_around` in `ggml_pad_ext_circular` (`pad.cu`, `ops.cpp`, `pad.comp`) produces negative indices and out-of-bounds global reads when `lp > ne` `bug-unconfirmed`
- [#33597](https://github.com/ggml-org/llama.cpp/issues/33597) Eval bug: most text graphs ignore the activation in config.json (hidden_act / hidden_activation); e.g. DanTagGen (Llama + mish) runs with SiLU
- [#33596](https://github.com/ggml-org/llama.cpp/issues/33596) Feature Request: Add Support for Granite Docling V2 2B in llama.cpp `enhancement`
- [#33590](https://github.com/ggml-org/llama.cpp/issues/33590) Eval bug: : google/cellgemma-e4b, outputs only <ctrl32> `bug-unconfirmed`
- [#33592](https://github.com/ggml-org/llama.cpp/issues/33592) Eval bug: HF-format GLM-4 conversion (GlmForCausalLM) ignores rms_norm_eps and max_position_embeddings
- [#33577](https://github.com/ggml-org/llama.cpp/issues/33577) ERNIE 5.5: converter layout mismatch with the official Preview checkpoint; working dspark draft path + supersede offer `bug-unconfirmed`
- [#33573](https://github.com/ggml-org/llama.cpp/issues/33573) Eval bug: hy_v4_flash vision MLP uses tanh GELU, transformers and vLLM use exact GELU
- [#33572](https://github.com/ggml-org/llama.cpp/issues/33572) Eval bug: GGML_ASSERT(src_ss[0].axis != GGML_BACKEND_SPLIT_AXIS_0) failed; SIGABRT with -sm tensor (gemma-4-12B-it-qat) `bug-unconfirmed`

#### 🔒 Closed Issues
- [#26116](https://github.com/ggml-org/llama.cpp/issues/26116) allow `llama serve -hf` to use llama-server in router mode
- [#29798](https://github.com/ggml-org/llama.cpp/issues/29798) Eval bug: OpenCL set_tensor drops writes to q8_0 views, so restoring a sequence state with a q8_0 KV cache yields an empty cache
- [#30799](https://github.com/ggml-org/llama.cpp/issues/30799) Eval bug: serve slow down after 1st request vulkan multigpu moe
- [#32603](https://github.com/ggml-org/llama.cpp/issues/32603) Feature Request: Vulkan support for K/V rows in FLASH_ATTN_EXT
- [#29078](https://github.com/ggml-org/llama.cpp/issues/29078) convert_hf_to_gguf.py: very large models need either the full model in RAM or 2x its size on disk (streaming two-pass mode?)
- [#29371](https://github.com/ggml-org/llama.cpp/issues/29371) CUDA flash attention inefficiency in quantized KV cache handling, worsening with context length
- [#30240](https://github.com/ggml-org/llama.cpp/issues/30240) Misc. bug: Vulkan: MUL_MAT_ID small tile hangs Intel Arc A770 (DG2) at small batch sizes → VK_ERROR_DEVICE_LOST
- [#33325](https://github.com/ggml-org/llama.cpp/issues/33325) Eval bug: Vulkan: `GGML_ASSERT(tensors[i]->data != NULL && "tensor not allocated")` in `server_slot::prompt_save` on Vulkan when a second request reuses the cached slot (CPU backend works)
- [#33304](https://github.com/ggml-org/llama.cpp/issues/33304) ggml-cpu: AMX extra buffer aborts Clef GET_ROWS during graph scheduling
- [#30075](https://github.com/ggml-org/llama.cpp/issues/30075) Eval bug: --split-mode tensor output degenerates into repeated garbage tokens after 2-3 requests (meta backend, 2x Tesla P100)
- [#30624](https://github.com/ggml-org/llama.cpp/issues/30624) Eval bug: GGML_SYCL_SPARSE_FA set to 1 causes corrupt token output at long contexts on Windows SYCL + Arc B70 Pro
- [#30638](https://github.com/ggml-org/llama.cpp/issues/30638) [Regression]: draft-mtp decode ~10-13% slower on master vs a02c7f58c (RADV, RDNA3) — verify-step slowdown + cache-reuse-dependent acceptance instability
- [#30790](https://github.com/ggml-org/llama.cpp/issues/30790) Feature Request: native q8_0 KV in the CUDA flash-attention TILE kernel (bs=1 decode)
- [#28841](https://github.com/ggml-org/llama.cpp/issues/28841) Feature Request: skip redundant recurrent-state gather when n_rs == 1 && n_seqs == 1
- [#30786](https://github.com/ggml-org/llama.cpp/issues/30786) Misc. bug: Incorrect affected and patched versions in security advisories
- [#30822](https://github.com/ggml-org/llama.cpp/issues/30822) Feature Request: Add i18n / multi-language support to Web UI for Chinese and other languages
- [#30834](https://github.com/ggml-org/llama.cpp/issues/30834) Misc. bug: llama-server: Unbounded from_json recursion causes SIGSEGV
- [#30844](https://github.com/ggml-org/llama.cpp/issues/30844) tq2
- [#33574](https://github.com/ggml-org/llama.cpp/issues/33574) Misc. bug: gguf_convert_endian.py rejects F64 and integer tensors
- [#33547](https://github.com/ggml-org/llama.cpp/issues/33547) Misc. bug: gguf-set-metadata cannot set a bool field to false

### Ollama (`ollama/ollama`)

**Stars:** 189,012 · **Open issues:** 4,930 · **Last push:** <1h ago

On December 4, 2026, Ollama did not release any new versions, but several important features and fixes were merged into the codebase. Notably, PR #20133 introduced logging for failed thinking processes, while PR #20131 added molmo3 grounding support, enhancing the overall functionality of the platform. Additionally, PR #20015 streamlined the macOS menu by removing Claude and ChatGPT switches, likely improving user experience. Among the new issues reported, #20134 highlighted concerns around making YaRN optional for qwen3.5 and the need to download older model revisions, indicating ongoing discussions about user flexibility and model management.

#### ✅ Merged PRs
- [#20133](https://github.com/ollama/ollama/pull/20133) int: log thinking on failure
- [#20131](https://github.com/ollama/ollama/pull/20131) server: add molmo3 grounding support
- [#17058](https://github.com/ollama/ollama/pull/17058) launch: pass fixed local context to Claude Code
- [#20126](https://github.com/ollama/ollama/pull/20126) Add molmo3 model to MLX
- [#20106](https://github.com/ollama/ollama/pull/20106) ux: show multiple licenses
- [#20015](https://github.com/ollama/ollama/pull/20015) app: remove Claude and ChatGPT switches from the macOS menu bar
- [#20046](https://github.com/ollama/ollama/pull/20046) model/parsers: return an error for Gemma 4 tool calls that fail to parse
- [#20105](https://github.com/ollama/ollama/pull/20105) openai: emit SSE errors when completion streams fail

#### 🐛 New Issues
- [#20134](https://github.com/ollama/ollama/issues/20134) Make YaRN optional on qwen3.5 / Download older model revisions `feature request` 💬2
- [#20119](https://github.com/ollama/ollama/issues/20119) macOS update not working `bug` 💬2
- [#20114](https://github.com/ollama/ollama/issues/20114) Default --fit free-VRAM target (1024 MiB) puts layers on the CPU on 4 GB GPUs even when the model fits (1.6× slower) 💬2
- [#20130](https://github.com/ollama/ollama/issues/20130) MLX runner stopped by the scheduler never exits; untracked process holds 99–145 GB until macOS kills it (0.40.19)
- [#20129](https://github.com/ollama/ollama/issues/20129) embeddinggemma fails to load on 0.40.19: wrong number of tensors; expected 316, got 314
- [#20121](https://github.com/ollama/ollama/issues/20121) `ollama launch chatgpt` leaves openai_base_url in ~/.codex/config.toml permanently; Codex app hangs on "Reconnecting… waiting for network" whenever Ollama is not running

#### 🔒 Closed Issues
- [#16890](https://github.com/ollama/ollama/issues/16890) ollama-cloud /api/chat rejects num_predict > 65536 for deepseek-v4-pro despite published 384K output / 1M context specs
- [#19833](https://github.com/ollama/ollama/issues/19833) the model (qwen3.8:27b-mtp_q8)uses 127g vram instead of 51g before
- [#20119](https://github.com/ollama/ollama/issues/20119) macOS update not working
- [#19517](https://github.com/ollama/ollama/issues/19517) ollama-cloud: deepseek-v4-pro rejects max_tokens > 65536 despite model's ~384k output capability
- [#19800](https://github.com/ollama/ollama/issues/19800) Ollama wont run on alpine linux
- [#19782](https://github.com/ollama/ollama/issues/19782) Windows: /api/embed returns 400 because the runner POST /tokenize to 127.0.0.1:<high-port> is actively refused (connectex)
- [#19921](https://github.com/ollama/ollama/issues/19921) CUDA_VISIBLE_DEVICES set on dual-GPU host (RTX 4090 + RTX 5090): 5090 is discovered, then filtered as "didn't fully initialize" -> CPU-only inference (0.40.18)

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,436 · **Open issues:** 5,832 · **Last push:** <1h ago

Today, LiteLLM released version 1.108.24, marking its latest Long Term Support (LTS) update. Key merged changes include improvements to the proxy and cost mapping, notably soft budget alerts for tags and model access groups (PR #56063) and the addition of new rows for the Fal FLUX 3.1 Image (PR #56080). Multiple critical fixes were also implemented, such as addressing error responses from vertex AI (PR #56093) and ensuring that the cost-map reflects updated Azure AI rates (PR #56064). Among the new issues, a significant bug (#55999) was raised regarding vertex_ai's deepseek-v4.1-flash model, which is reportedly causing 400 errors due to incorrect max_output_tokens settings.

#### 🚀 New Releases
- [v1.108.24](https://github.com/BerriAI/litellm/releases/tag/v1.108.24) 1.108.24 (LTS)

#### ✅ Merged PRs
- [#56098](https://github.com/BerriAI/litellm/pull/56098) fix(cost-map): move five azure_ai deprecation dates to the latest Azure date
- [#56093](https://github.com/BerriAI/litellm/pull/56093) fix(vertex_ai): return the provider's error when a MaaS model answers HTTP 200 with an error body
- [#56049](https://github.com/BerriAI/litellm/pull/56049) fix(pass-through): only send interaction poll credentials to the provider's own host
- [#53297](https://github.com/BerriAI/litellm/pull/53297) fix(cost): bill whitespace characters for OpenAI speech
- [#56087](https://github.com/BerriAI/litellm/pull/56087) fix(fal_ai): match lowercase resolution values to the uppercase image tier prices
- [#53116](https://github.com/BerriAI/litellm/pull/53116) test(cost): drop inference_geo and speed from the Mantle claude-opus-5-5 messages usage fixture
- [#56029](https://github.com/BerriAI/litellm/pull/56029) test(cost): sync 12 hour cache write price fields on azure gpt-6.1-terra and gpt-6-luna
- [#56063](https://github.com/BerriAI/litellm/pull/56063) fix(proxy): send soft budget alerts for tags and model access groups
- [#55027](https://github.com/BerriAI/litellm/pull/55027) ci(rust): run the feature combination tests in their own job
- [#28078](https://github.com/BerriAI/litellm/pull/28078) Remove logger suppression function
- [#55352](https://github.com/BerriAI/litellm/pull/55352) fix(decisions): accept multipart image uploads on /v1/systemone
- [#56089](https://github.com/BerriAI/litellm/pull/56089) test: fix three integration tests that fail on lts/1.108.x
- [#55912](https://github.com/BerriAI/litellm/pull/55912) feat(proxy): default drop_params on for opencode requests
- [#56074](https://github.com/BerriAI/litellm/pull/56074) fix(proxy): reset customers on a key's end_user_budget_id when that tier's window closes
- [#56064](https://github.com/BerriAI/litellm/pull/56064) fix(cost-map): refresh Perplexity Gemini 4 Agent API rates
- [#56043](https://github.com/BerriAI/litellm/pull/56043) fix(db): honor libpq verify-ca as a chain-only check in the Rust pool
- [#56080](https://github.com/BerriAI/litellm/pull/56080) feat(cost-map): add Fal FLUX 3.1 Image and FLUX 3.1 Image Fast rows
- [#56085](https://github.com/BerriAI/litellm/pull/56085) fix(responses): forward caller fields named like bridge keywords instead of answering 500 (lts/1.108.x)
- [#56086](https://github.com/BerriAI/litellm/pull/56086) fix(ollama_chat): split a replayed tool call whose arguments glue JSON objects (lts/1.108.x)
- [#55348](https://github.com/BerriAI/litellm/pull/55348) fix(responses): forward caller fields named like bridge keywords instead of answering 500
- [#55781](https://github.com/BerriAI/litellm/pull/55781) fix(ollama_chat): split a replayed tool call whose arguments glue JSON objects
- [#55888](https://github.com/BerriAI/litellm/pull/55888) feat(fal_ai): price Tripo, Meshy and Hunyuan 3D models from fal's billable units header
- [#56079](https://github.com/BerriAI/litellm/pull/56079) fix(cost-map): add github_copilot/mai-code-1.1-flash deprecation date 2026-12-18
- [#56081](https://github.com/BerriAI/litellm/pull/56081) fix(cost-map): drop the footnote digit from the azure_ai Cohere command-a successor_model
- [#56072](https://github.com/BerriAI/litellm/pull/56072) test(integration): expect the regular gpt-5.6-sol price on the Bedrock Mantle Responses body
- [#56071](https://github.com/BerriAI/litellm/pull/56071) test(integration): compare usage.speed again in the native and bridged Responses contract
- [#51238](https://github.com/BerriAI/litellm/pull/51238) feat(agents): add workload_principal_id column to LiteLLM_AgentIdentity
- [#56057](https://github.com/BerriAI/litellm/pull/56057) fix(accounting): apply retried spend deliveries in batches
- [#56076](https://github.com/BerriAI/litellm/pull/56076) test(management): expect a permitted member's bulk update of another member's key to be refused per key
- [#56048](https://github.com/BerriAI/litellm/pull/56048) fix(responses): forward reasoning.effort for a Router deployment of a model the cost map does not list
- [#56070](https://github.com/BerriAI/litellm/pull/56070) test(router): pin the clock in the refused image fallback rate limit tests
- [#56058](https://github.com/BerriAI/litellm/pull/56058) fix(proxy): require an enterprise license for model_max_budget on /user/update, /user/bulk_update and /customer/new
- [#56059](https://github.com/BerriAI/litellm/pull/56059) fix(reset-budget): skip a scheduled reset when the budget changed after it was read
- [#56068](https://github.com/BerriAI/litellm/pull/56068) docs(pr template): rename the Caveats heading, dropping "(if any)"
- [#56056](https://github.com/BerriAI/litellm/pull/56056) fix(proxy): start without a shared prometheus directory when no temp directory is usable
- [#53448](https://github.com/BerriAI/litellm/pull/53448) fix(agents): skip an agent row this version cannot read instead of dropping every agent
- [#56053](https://github.com/BerriAI/litellm/pull/56053) chore: bump versions on lts/1.108.x
- [#55871](https://github.com/BerriAI/litellm/pull/55871) fix(proxy): release the budget reservation when a client leaves an unbilled stream after output started
- [#55884](https://github.com/BerriAI/litellm/pull/55884) fix(proxy): keep a user's budget when /user/update resends the internal_user role
- [#55883](https://github.com/BerriAI/litellm/pull/55883) fix(proxy): fail closed when the cached spend is above the counter and nothing verified it
- [#56047](https://github.com/BerriAI/litellm/pull/56047) fix(proxy): refuse pass-through batch create from another caller's input file
- [#55975](https://github.com/BerriAI/litellm/pull/55975) test(integration): size the stream scope Postgres outage test timeout from the measured boot budget
- [#54429](https://github.com/BerriAI/litellm/pull/54429) fix(rust-auth-aws): hash SigV4 payloads and canonical requests in the AWS-LC FIPS module
- [#54422](https://github.com/BerriAI/litellm/pull/54422) fix(rust-auth): verify JWT signatures in the AWS-LC FIPS module
- [#55907](https://github.com/BerriAI/litellm/pull/55907) fix(proxy): fall back on any Redis refusal of the cold seed script on lts/1.108.x
- [#55516](https://github.com/BerriAI/litellm/pull/55516) fix(proxy): backport cold spend counter seeding to lts/1.108.x (#52806)
- [#56046](https://github.com/BerriAI/litellm/pull/56046) fix(proxy): reject null values for key generation required_params
- [#55969](https://github.com/BerriAI/litellm/pull/55969) test(integration): match the Langfuse limit sweep on the LLM span's response id
- [#55376](https://github.com/BerriAI/litellm/pull/55376) feat(cost): switch cost map prices by date with scheduled_pricing
- [#56042](https://github.com/BerriAI/litellm/pull/56042) fix(cost-map): lower max_output_tokens for vertex_ai deepseek-v4.1-flash maas rows
- [#55875](https://github.com/BerriAI/litellm/pull/55875) fix(cost-map): update Azure Gov embedding limits, Azure Whisper retirement, grok-4-1-fast Data Zone and scx-ai/GLM-5.4 prices, and Mistral alias retirements
- [#55755](https://github.com/BerriAI/litellm/pull/55755) test(cost): sync gemini cache_read usage shape and azure gpt-6-luna 12h cache write price field
- [#56044](https://github.com/BerriAI/litellm/pull/56044) fix(batches): name the creating key's project on managed batch cost events
- [#56015](https://github.com/BerriAI/litellm/pull/56015) fix(proxy): stop the cached master key from carrying one end user's budget to the next
- [#55930](https://github.com/BerriAI/litellm/pull/55930) ci(e2e): install e2e-dev for record and replay and look up the bundle by name
- [#56039](https://github.com/BerriAI/litellm/pull/56039) feat(elevenlabs): add scribe_v3_live realtime transcription (lts/1.108.x)
- [#56019](https://github.com/BerriAI/litellm/pull/56019) feat(ui): set per-model TPM and RPM limits on keys from the create and edit forms
- [#55963](https://github.com/BerriAI/litellm/pull/55963) test(integration): give the guardrail Postgres outage test 360 seconds
- [#55962](https://github.com/BerriAI/litellm/pull/55962) test(integration): hold the S3 sink rejecting until the failed flush is logged
- [#55953](https://github.com/BerriAI/litellm/pull/55953) test(integration): expect the billed usage.cost on non-streaming Responses bodies in the extensions group
- [#55966](https://github.com/BerriAI/litellm/pull/55966) test(proxy): read router usage across the turn of a minute in the streaming disconnect drain tests
- [#55950](https://github.com/BerriAI/litellm/pull/55950) test(caching): fix flaky open circuit breaker log test
- [#56035](https://github.com/BerriAI/litellm/pull/56035) fix(azure): use a caller's own azure_ad_token on a deployment that has an API key
- [#56030](https://github.com/BerriAI/litellm/pull/56030) feat(elevenlabs): add scribe_v3_live realtime transcription
- [#56032](https://github.com/BerriAI/litellm/pull/56032) perf(batches): skip the team and project allocation read when a save raises no pooled allocation
- [#55941](https://github.com/BerriAI/litellm/pull/55941) fix(anthropic): keep charging refusals from pass-through hosts other than Anthropic's API
- [#55952](https://github.com/BerriAI/litellm/pull/55952) fix(proxy): add user, end user and tag spend to the cached row in one step
- [#55938](https://github.com/BerriAI/litellm/pull/55938) fix(proxy): cap a temp-increase team member at the temp amount when the team member budget is 0 or null
- [#56033](https://github.com/BerriAI/litellm/pull/56033) fix(cost-map): date chatgpt/gpt-5.6-sol and chatgpt/gpt-5.6-terra for the December 23, 2026 ChatGPT sign-in retirement
- [#54476](https://github.com/BerriAI/litellm/pull/54476) fix(router): keep published rates on a deployment that only overrides service-tier prices
- [#55596](https://github.com/BerriAI/litellm/pull/55596) fix(proxy): isolate AgentCore A2A sessions for custom-auth users
- [#56009](https://github.com/BerriAI/litellm/pull/56009) fix(proxy): keep request headers in failure callbacks for keys rate limited before the body is read
- [#55945](https://github.com/BerriAI/litellm/pull/55945) test(images): drop unset render settings from the image routing fixture
- [#55924](https://github.com/BerriAI/litellm/pull/55924) test(integration): allow usage.speed in the native and bridged Responses contract
- [#55920](https://github.com/BerriAI/litellm/pull/55920) test(integration): expect the billed usage.cost on Databricks and fallback Responses bodies
- [#55929](https://github.com/BerriAI/litellm/pull/55929) fix(responses): keep usage.cost off chat completions served through the Responses API
- [#55982](https://github.com/BerriAI/litellm/pull/55982) docs(agents): never commit placeholder secrets that trip secret scanners
- [#55974](https://github.com/BerriAI/litellm/pull/55974) fix(cost-map): move Bedrock gpt-5.6-sol rows to the regular price after the promotion ended
- [#55944](https://github.com/BerriAI/litellm/pull/55944) test(responses): expect usage.speed only on the bridged reply in the native and bridged contract check
- [#55948](https://github.com/BerriAI/litellm/pull/55948) docs(agents): always use the Oxford comma in human-facing text
- [#55933](https://github.com/BerriAI/litellm/pull/55933) test(responses): expect usage.cost and usage.speed on Responses translation replies
- [#55934](https://github.com/BerriAI/litellm/pull/55934) feat(zoom_ai): backport Zoom Scribe speech-to-text to lts/1.108.x (#55420)
- [#55885](https://github.com/BerriAI/litellm/pull/55885) feat(zoom_ai): add Zoom Scribe speech-to-text on /v1/audio/transcriptions (internal copy of #51370)
- [#55877](https://github.com/BerriAI/litellm/pull/55877) fix(proxy): validate prefix block hashes against recorded prompt usage

#### 🐛 New Issues
- [#55999](https://github.com/BerriAI/litellm/issues/55999) [Bug]: vertex_ai deepseek-v4.1-flash(-1017)-maas cost map rows set max_output_tokens = full context window (1048576), every capped request returns 400 `bug` `llm translation` 💬2
- [#55987](https://github.com/BerriAI/litellm/issues/55987) [Bug]: Message redaction replaces DecisionsResponse with a dict in callback `bug` 💬3
- [#55854](https://github.com/BerriAI/litellm/issues/55854) [Bug]: Published images ship protobuf 5.29.6 (CVE-2025-4565); grpcio-status 1.71.2 and the ci-extra google-generativeai pin block the upgrade 💬3
- [#55976](https://github.com/BerriAI/litellm/issues/55976) [Feature]: Let the proxy refuse the standalone MCP GET stream with 405 `claude code`
- [#55919](https://github.com/BerriAI/litellm/issues/55919) [Bug]: Responses API refuses reasoning.effort once a Router registers the model `llm translation` 💬2
- [#55899](https://github.com/BerriAI/litellm/issues/55899) [Bug]: Completed Google Interactions status responses omit usage.cost `llm translation` 💬1
- [#56010](https://github.com/BerriAI/litellm/issues/56010) [Bug]: 1.112.0 native DB pool rejects Cloud SQL server certs (SAN ends in a dot), so every keyed request returns 503 no_db_connection 💬1
- [#55901](https://github.com/BerriAI/litellm/issues/55901) [Bug]: A scheduled budget reset can apply after the budget configuration changes 💬1
- [#55900](https://github.com/BerriAI/litellm/issues/55900) [Bug]: Spend logs drop known model or deployment attribution on calls without router metadata `llm translation` 💬1
- [#55894](https://github.com/BerriAI/litellm/issues/55894) key_generation_settings.required_params is bypassed by explicitly sending team_id: null - the official dashboard sends exactly this 💬1
- [#55984](https://github.com/BerriAI/litellm/issues/55984) [Bug]: Missing Azure AI Data Zone prices for grok-4-1-fast-reasoning (azure_ai/us/, azure_ai/eu/) `llm translation` 💬1
- [#56003](https://github.com/BerriAI/litellm/issues/56003) [Bug]: prompt compression leaves single-line messages untruncated, so the request stays far over the compression target 💬1
- [#55898](https://github.com/BerriAI/litellm/issues/55898) [Bug]: Native Vertex Live transcription loses duration-based cost without usageMetadata `llm translation` 💬1
- [#55897](https://github.com/BerriAI/litellm/issues/55897) [Bug]: Bedrock Runtime Responses cannot retrieve, cancel, or delete a stored response `llm translation` 💬1
- [#55896](https://github.com/BerriAI/litellm/issues/55896) [Bug]: Azure MAI image edits return HTTP 400 when the client sends n=1 `llm translation` 💬1
- [#56052](https://github.com/BerriAI/litellm/issues/56052) [Bug]: litellm-non_root image not published for any release after v1.110.4 (v1.111.x / v1.112.x missing)
- [#56051](https://github.com/BerriAI/litellm/issues/56051) [Feature]: Option to keep API-equivalent cost for Claude subscription OAuth requests (opt out of $0 allowance pricing from #52901) `llm translation` `claude code`
- [#56041](https://github.com/BerriAI/litellm/issues/56041) [Feature]: Admin UI: show deployment count and source (api_base) per model in the Models page `enhancement` `llm translation`
- [#56036](https://github.com/BerriAI/litellm/issues/56036) Team budgets can't be capped by working hours, so local models get overloaded
- [#56028](https://github.com/BerriAI/litellm/issues/56028) [Bug]: response_obj.model and standard_logging_object hand a CustomLogger the served model without streaming and the requested model with it `llm translation`
- [#56026](https://github.com/BerriAI/litellm/issues/56026) [Bug]: fallback_on_unsupported_params=false is not honored after the first failover hop `llm translation`
- [#56024](https://github.com/BerriAI/litellm/issues/56024) [Feature]: Support map-based envVars (or shared envVars) in componentized Helm chart
- [#56017](https://github.com/BerriAI/litellm/issues/56017) [Bug]: cancel_on_disconnect leaves a TLS upstream connection open for 30 s on non-streaming requests `bug` `llm translation`
- [#56014](https://github.com/BerriAI/litellm/issues/56014) [Bug]: MCP gateway never re-initializes a persistent upstream session after upstream returns 404 "Session not found" `bug`
- [#56001](https://github.com/BerriAI/litellm/issues/56001) [Bug]: Logs page reads every spend log row in its window, so busy proxies hit the 30s read limit `llm translation`
- [#55989](https://github.com/BerriAI/litellm/issues/55989) [Bug]: Azure Managed Redis Workload Identity fails in native Rust Redis stores `bug` `llm translation`
- [#55988](https://github.com/BerriAI/litellm/issues/55988) [Feature]: Add native Gnani AI Evon v3.5 LLM support `llm translation`
- [#55964](https://github.com/BerriAI/litellm/issues/55964) [Bug]: Proxy keeps the backend model name in DecisionsResponse instead of the requested model `bug` `llm translation`
- [#55954](https://github.com/BerriAI/litellm/issues/55954) [Feature]: Timeout on reading data from socket" is misleading — it's really LiteLLM's stream_timeout `enhancement` `llm translation`
- [#55939](https://github.com/BerriAI/litellm/issues/55939) [Bug]: User Usage export relabels historical spend after a virtual key changes owner
- [#55940](https://github.com/BerriAI/litellm/issues/55940) [Feature]: Batch per-user spend reports from daily usage rollups
- [#55844](https://github.com/BerriAI/litellm/issues/55844) [Bug]: /v1/audio/speech drops `instructions` for Vertex Gemini TTS (no mapping to speechMetadata.style) `llm translation`
- [#55915](https://github.com/BerriAI/litellm/issues/55915) [Bug]: Interaction polls and deletes log callback errors although nothing failed `llm translation`
- [#55895](https://github.com/BerriAI/litellm/issues/55895) Two accounts with the same proxy_admin role see different Create Key pages - one is forced to pick a team, the other is not
- [#55837](https://github.com/BerriAI/litellm/issues/55837) [Bug]: Regression in v1.103.2 — GET/DELETE /v1/responses/{id} returns unclear error `bug` `llm translation`
- [#55835](https://github.com/BerriAI/litellm/issues/55835) [Feature]: word timestamps and speaker diarization for vertex_ai/gemini-3.5-transcribe `enhancement` `llm translation`
- [#55833](https://github.com/BerriAI/litellm/issues/55833) [Bug]: vertex_ai/gemini-3.5-transcribe drops timestamp_granularities, so no word timestamps or speakers come back `bug` `llm translation`

#### 🔒 Closed Issues
- [#29142](https://github.com/BerriAI/litellm/issues/29142) [Bug]: Cross-end-user budget leak: cached UserAPIKeyAuth retains per-request end_user_max_budget across requests sharing one virtual key
- [#54315](https://github.com/BerriAI/litellm/issues/54315) [Bug]: JSONDecodeError in litellm/llms/ollama/chat/transformation.py
- [#55999](https://github.com/BerriAI/litellm/issues/55999) [Bug]: vertex_ai deepseek-v4.1-flash(-1017)-maas cost map rows set max_output_tokens = full context window (1048576), every capped request returns 400
- [#51456](https://github.com/BerriAI/litellm/issues/51456) [Bug]: Bedrock Llama native streaming drops provider usage and undercounts prompt tokens
- [#29012](https://github.com/BerriAI/litellm/issues/29012) [Bug]: Admin UI "Add Model" dropdown lists models past their deprecation_date
- [#36285](https://github.com/BerriAI/litellm/issues/36285) [Feature Request] Add Vertex AI RAG Engine as a vector store provider for /rag/ingest and vector_stores/search
- [#44623](https://github.com/BerriAI/litellm/issues/44623) [Bug]: uv.lock pins uvloop 0.22.1, which can close unrelated sockets after a cancelled connect
- [#45883](https://github.com/BerriAI/litellm/issues/45883) [Bug]: per_user_oauth Copilot models in responses mode fail with "requires litellm_credential_name"
- [#55919](https://github.com/BerriAI/litellm/issues/55919) [Bug]: Responses API refuses reasoning.effort once a Router registers the model
- [#38474](https://github.com/BerriAI/litellm/issues/38474) [Bug]: DashScope MaaS endpoints use different base URLs for Chat Completions vs Responses API — PR #30286 fix incomplete for workspace-specific URLs
- [#38537](https://github.com/BerriAI/litellm/issues/38537) [Bug]: Vertex Gemini 3.7 Flash rejects chat history ending in a text-only assistant message
- [#56010](https://github.com/BerriAI/litellm/issues/56010) [Bug]: 1.112.0 native DB pool rejects Cloud SQL server certs (SAN ends in a dot), so every keyed request returns 503 no_db_connection
- [#55901](https://github.com/BerriAI/litellm/issues/55901) [Bug]: A scheduled budget reset can apply after the budget configuration changes
- [#55894](https://github.com/BerriAI/litellm/issues/55894) key_generation_settings.required_params is bypassed by explicitly sending team_id: null - the official dashboard sends exactly this
- [#55984](https://github.com/BerriAI/litellm/issues/55984) [Bug]: Missing Azure AI Data Zone prices for grok-4-1-fast-reasoning (azure_ai/us/, azure_ai/eu/)
- [#55734](https://github.com/BerriAI/litellm/issues/55734) [Bug]: [Bug]: /v1/ocr returns 500 `cannot pickle '_thread.lock' object` when an output guardrail runs with OpenTelemetry tracing enabled
- [#55692](https://github.com/BerriAI/litellm/issues/55692) [Bug]: Helm metrics sidecar crashes on start when gateway.securityContext sets readOnlyRootFilesystem
- [#40358](https://github.com/BerriAI/litellm/issues/40358) [Bug]: github_copilot rejects tool schemas whose `pattern` uses Unicode-property regex escapes (e.g. Claude Code's built-in Artifact tool) - 400 invalid_request_body
- [#38467](https://github.com/BerriAI/litellm/issues/38467) [Feature]: Add Google-built OpenTelemetry Collector sidecars to GCP Terraform module
- [#38569](https://github.com/BerriAI/litellm/issues/38569) [Bug]: Bedrock streaming is buffered for one deployment - all chunks arrive in a single burst at the end
- [#55172](https://github.com/BerriAI/litellm/issues/55172) [Bug]: Accounting delivery on many pods queues on the same team advisory lock and the backlog stops draining
- [#55141](https://github.com/BerriAI/litellm/issues/55141) [Bug]: Vertex Interactions pass-through misses background completion and streaming usage
- [#48567](https://github.com/BerriAI/litellm/issues/48567) [Bug]: github_copilot usage normalization drops copilot_usage.token_details — prompt cache read/write tokens are never surfaced
- [#53540](https://github.com/BerriAI/litellm/issues/53540) Responses API usage drops `speed`, so fast-mode pricing is lost on the Responses bridge
- [#55833](https://github.com/BerriAI/litellm/issues/55833) [Bug]: vertex_ai/gemini-3.5-transcribe drops timestamp_granularities, so no word timestamps or speakers come back

### Unsloth (`unslothai/unsloth`)

**Stars:** 80,704 · **Open issues:** 696 · **Last push:** <1h ago

On December 4, 2026, there were no releases from Unsloth, but several important pull requests were merged, enhancing the functionality and testing capabilities of the project. Notably, improvements in testing included enhancements to the portable resume trainer and updates to the LoRA GGUF export functionality for Qwen3.8-Flash-Next. Additionally, several strides were made in optimizing training processes, such as reducing optimizer step times with the 8-bit Adam implementation and refining the handling of specific tensor types for better compatibility. A significant new issue was reported regarding the auto-selection of DSpark, which negatively impacts the decoding speed on a 12 GB RTX 4070, indicating potential performance concerns that may need addressing in future updates.

#### ✅ Merged PRs
- [#21251](https://github.com/unslothai/unsloth/pull/21251) Tests: build the portable resume trainer with the stock Trainer.__init__
- [#21254](https://github.com/unslothai/unsloth/pull/21254) LoRA GGUF export: Qwen3.8-Flash-Next expert LoRA (qwen4_exp_text) exports per expert like Qwen3.5 MoE
- [#21249](https://github.com/unslothai/unsloth/pull/21249) Tests: gate the adamw_4bit CUDA cases on a real CUDA device
- [#21253](https://github.com/unslothai/unsloth/pull/21253) Studio GGUF training: read the tokenizer of Qwen3.8-Flash-Next (qwen4exp) GGUFs outside the packed load
- [#21245](https://github.com/unslothai/unsloth/pull/21245) Studio H3-Image FP8: one-pass exact per-row fp8 activation quant for torchao per-row Linears
- [#21242](https://github.com/unslothai/unsloth/pull/21242) Tests: resolve the Muon TrainingArguments import under the unsloth stand-ins
- [#21250](https://github.com/unslothai/unsloth/pull/21250) Tests: read the GGUF training pin sources as UTF-8
- [#21252](https://github.com/unslothai/unsloth/pull/21252) adamw_4bit: comment the constexpr parameters of its Triton kernels
- [#21236](https://github.com/unslothai/unsloth/pull/21236) Studio: a render never waits for a whole-module background compile; is_compiling answered per thread
- [#21228](https://github.com/unslothai/unsloth/pull/21228) 8-bit Adam: fuse bfloat16 stochastic rounding into the multi-tensor launch (SR-on optimizer step 72.5 -> 39.9 ms on L4)
- [#21240](https://github.com/unslothai/unsloth/pull/21240) qat_int4: comment the constexpr parameters of the symmetric intx kernels
- [#21237](https://github.com/unslothai/unsloth/pull/21237) Studio: keep FLUX.2 klein bf16 all-resident on 32 GB cards instead of streaming its text encoder per prompt
- [#21246](https://github.com/unslothai/unsloth/pull/21246) CI: comment the Lion / AdEMAMix constexprs, read fp fusion through spread launch options
- [#21224](https://github.com/unslothai/unsloth/pull/21224) Run an installed bitsandbytes' Adam / AdamW steps on Unsloth's Triton kernels (bit-identical, 0.23-0.91x optimizer step time)
- [#21248](https://github.com/unslothai/unsloth/pull/21248) GGUF packed: the dense 16-bit base carries the frozen n-gram / engram tables
- [#21247](https://github.com/unslothai/unsloth/pull/21247) GGUF: no 16bit note when a dense gguf_file load is retried packed (Qwen3.8-Flash-Next)
- [#21235](https://github.com/unslothai/unsloth/pull/21235) Studio diffusion: route a float32 DiT through the small-host path; name int8 in the float16 int8 TE refusal
- [#21241](https://github.com/unslothai/unsloth/pull/21241) RL trainers: train a plain transformers + PEFT model not loaded through FastLanguageModel
- [#21222](https://github.com/unslothai/unsloth/pull/21222) Studio Windows ROCm: wide-head SDPA guard in the LTX-2.5 text encoder worker, real torchao check in H3-Image Auto
- [#21230](https://github.com/unslothai/unsloth/pull/21230) Add optim="adamw_4bit_unsloth": 4-bit AdamW state in Triton + torch
- [#21226](https://github.com/unslothai/unsloth/pull/21226) Studio DDP: ranks after rank 0 read the per-GPU VRAM budget of their own physical GPU
- [#21243](https://github.com/unslothai/unsloth/pull/21243) GGUF: load Qwen3.8-Flash-Next (and other packed-only architectures) packed instead of failing with 'not supported yet in transformers'
- [#21233](https://github.com/unslothai/unsloth/pull/21233) AsyncDistillation: score the JSD support with the fused head kernel instead of TRL's per-chunk log_softmax
- [#21221](https://github.com/unslothai/unsloth/pull/21221) bitsandbytes stand-in: Lion and AdEMAMix (8-bit and 32-bit) on Triton, bit-identical to bitsandbytes
- [#21238](https://github.com/unslothai/unsloth/pull/21238) Studio: batched multi-LoRA training accepts optim = muon
- [#21216](https://github.com/unslothai/unsloth/pull/21216) NVFP4: Triton decode GEMV for 1 to 8 rows (RL rollouts without vLLM)
- [#21220](https://github.com/unslothai/unsloth/pull/21220) PEFT MoE conversion backfill: qwen4_moe_text is not a fused conversion
- [#21231](https://github.com/unslothai/unsloth/pull/21231) Streamline optional engine installs and enable native Windows ExLlamaV3
- [#21208](https://github.com/unslothai/unsloth/pull/21208) Expert parallel: leave trailing padding rows out of the expert dispatch
- [#21229](https://github.com/unslothai/unsloth/pull/21229) LoRA: rotated int8 frozen base by default on GeForce RTX 50 cards
- [#21232](https://github.com/unslothai/unsloth/pull/21232) GKD teacher and reference-model scoring forwards: pass use_cache=False
- [#21165](https://github.com/unslothai/unsloth/pull/21165) DPO precompute_ref_log_probs: key the cached reference log-probs on ld_alpha
- [#21223](https://github.com/unslothai/unsloth/pull/21223) bnb stand-in GPU tests: float16 below sm80, where bfloat16 has no Triton route
- [#21225](https://github.com/unslothai/unsloth/pull/21225) Merged QAT-LoRA: auto keeps expert masters in host memory when the GPU cannot hold them, and checks host RAM first
- [#21218](https://github.com/unslothai/unsloth/pull/21218) Studio accounts: authorize a gated upstream served from Studio's public mirror as that mirror
- [#21164](https://github.com/unslothai/unsloth/pull/21164) Qwen-Image-2.1: restore bit-identical batched edit decode steps, and update the stale CUDA graph tests
- [#21219](https://github.com/unslothai/unsloth/pull/21219) Muon: optim = "muon" with batched Newton-Schulz, AdamW for embeddings and norms
- [#21198](https://github.com/unslothai/unsloth/pull/21198) Block swap test harnesses: exec _utils functions as unsloth.models._utils so relative imports resolve
- [#20819](https://github.com/unslothai/unsloth/pull/20819) Studio RAG media: load the vision projector only while needed, describe media with a loaded vision model
- [#21217](https://github.com/unslothai/unsloth/pull/21217) DeepSeek-V4.1: the indexer's sorted top-k as one op under torch.compile (no Triton sort kernel)
- [#21214](https://github.com/unslothai/unsloth/pull/21214) FSDP2 mixed-device resume test: gate the NCCL case on a real CUDA device
- [#21180](https://github.com/unslothai/unsloth/pull/21180) EP merged QAT test: count host masters as well as buffer masters
- [#21162](https://github.com/unslothai/unsloth/pull/21162) Studio images: the idle batch race never records a CUDA graph, compiles or queues a row race
- [#21212](https://github.com/unslothai/unsloth/pull/21212) Merged QAT-LoRA: fused tail for the int8 and cactus recipes
- [#21160](https://github.com/unslothai/unsloth/pull/21160) OnlineDPO full fine-tuning: keep TRL's reference copy when the model has no adapter
- [#21203](https://github.com/unslothai/unsloth/pull/21203) Tensor parallel save: keep rank 0's store alive for late readers
- [#21211](https://github.com/unslothai/unsloth/pull/21211) GRPO / RLOO: use model.generate when continuous batching cannot run on Unsloth's forward
- [#21215](https://github.com/unslothai/unsloth/pull/21215) Inkling 2: write the release dtypes on GGUF-packed merged 16-bit saves
- [#21210](https://github.com/unslothai/unsloth/pull/21210) Block compile: C++ wrapper auto mode on A100 from torch 2.15
- [#21193](https://github.com/unslothai/unsloth/pull/21193) Studio sd.cpp CPU: fold the FLUX.2 VAE decoder upsamplers on x86-64
- [#21039](https://github.com/unslothai/unsloth/pull/21039) Studio: keep a finished parallel chat from taking over the chat on screen
- [#20856](https://github.com/unslothai/unsloth/pull/20856) Move live tool status above the chat composer
- [#21053](https://github.com/unslothai/unsloth/pull/21053) Studio: re-check the visible chat after a history read, skip loading chats
- [#21200](https://github.com/unslothai/unsloth/pull/21200) fp8-int4 QAT: an all-zero fp16 weight group is 0, not NaN
- [#21201](https://github.com/unslothai/unsloth/pull/21201) Base-only QAT: quantize the frozen base weight with autocast off so training matches the export
- [#19429](https://github.com/unslothai/unsloth/pull/19429) README: shorten Advanced launch options with tables and a collapsible section
- [#21207](https://github.com/unslothai/unsloth/pull/21207) Merged QAT-LoRA weight cache: skip base weights FSDP2 reshards
- [#21170](https://github.com/unslothai/unsloth/pull/21170) Pipeline parallel: per-stage loading for mixture-of-experts models
- [#21202](https://github.com/unslothai/unsloth/pull/21202) Exec literal baseline: record the AsyncDistillation per-teacher stats patch
- [#21182](https://github.com/unslothai/unsloth/pull/21182) Studio: no H3-Image VAE tile graphs on Windows ROCm
- [#21167](https://github.com/unslothai/unsloth/pull/21167) EP packed test helper: read NUM_EXPERTS at call time so the one-expert cases build E == world
- [#21057](https://github.com/unslothai/unsloth/pull/21057) Studio: one-time hint pointing new users at the composer + menu
- [#21070](https://github.com/unslothai/unsloth/pull/21070) Studio: Scheduled tasks pick their model with Chat's model picker
- [#21168](https://github.com/unslothai/unsloth/pull/21168) Merged QAT-LoRA: quantize with autocast off so the eager fallback matches the fused kernels and the export
- [#21179](https://github.com/unslothai/unsloth/pull/21179) MoE router aux loss from per-expert statistics instead of a [layers * tokens, k, E] one_hot
- [#21174](https://github.com/unslothai/unsloth/pull/21174) Studio: offer the opt-in fp32 prompt encode on Z-Image
- [#21209](https://github.com/unslothai/unsloth/pull/21209) Native FSDP2: step torchao 8-bit / 4-bit / fp8 Adam on bfloat16 and float16 weights
- [#21188](https://github.com/unslothai/unsloth/pull/21188) Portable resume: decline the 1-GPU export when stage groups differ in hyperparameters
- [#21195](https://github.com/unslothai/unsloth/pull/21195) FSDP2 auto CPU offload: plan a kept 8-bit AdamW at its state size
- [#21135](https://github.com/unslothai/unsloth/pull/21135) Studio: the image batch race measures real k-row calls with fresh prompt encodes
- [#21166](https://github.com/unslothai/unsloth/pull/21166) AdapterOffTeacher: score the adapter-off teacher with dropout off
- [#21187](https://github.com/unslothai/unsloth/pull/21187) Portable resume: an expert shard that never stepped votes Adam step 0
- [#21131](https://github.com/unslothai/unsloth/pull/21131) Native FSDP2 resume: load a model or optimizer state that spans two devices
- [#21196](https://github.com/unslothai/unsloth/pull/21196) Cross entropy: CPU logits take the torch loss instead of the Triton kernel
- [#21172](https://github.com/unslothai/unsloth/pull/21172) qat_int4: comment the constexpr parameters of the fp8-int4 kernel
- [#21151](https://github.com/unslothai/unsloth/pull/21151) Optimizer state offload: step bitsandbytes 32-bit embedding state in element ranges (-1.9 GiB on a T4 Qwen3-4B run with trainable embeddings)
- [#21191](https://github.com/unslothai/unsloth/pull/21191) ROCm gfx1151: 2-16 row 4-bit decode through bitsandbytes matmul_4bit instead of dequantize + GEMM
- [#21181](https://github.com/unslothai/unsloth/pull/21181) Merged QAT-LoRA: refuse an unmergeable adapter added after install
- [#21185](https://github.com/unslothai/unsloth/pull/21185) Portable resume: keep torchao's tensor lr when loading a float lr checkpoint
- [#21186](https://github.com/unslothai/unsloth/pull/21186) Portable resume: match parameter names through torch.compile's _orig_mod
- [#21184](https://github.com/unslothai/unsloth/pull/21184) GRPO: park torchao 4-bit / 8-bit / fp8 optimizer state during rollout instead of crashing
- [#21163](https://github.com/unslothai/unsloth/pull/21163) AsyncDistillation: float32 per-teacher stats on a rank with no teacher signal; warn when beta = 1 without the tail bucket
- [#21147](https://github.com/unslothai/unsloth/pull/21147) Pipeline parallel keep_replica: move and count packed expert scales with the kept layers
- [#21177](https://github.com/unslothai/unsloth/pull/21177) Inkling 2: write the released checkpoint dtypes on 16-bit full finetune saves
- [#21025](https://github.com/unslothai/unsloth/pull/21025) Studio: keep typed model IDs when the endpoint lists or drops them
- [#21148](https://github.com/unslothai/unsloth/pull/21148) Context parallel: first batch guard also hashes pixel and modality inputs
- [#21159](https://github.com/unslothai/unsloth/pull/21159) GGUF packed lm_head: decode it once for preference, distillation and RL trainers
- [#21134](https://github.com/unslothai/unsloth/pull/21134) Merged QAT-LoRA expert stacks: master in host memory (opt-in, and for offloaded stacks); refuse an offload that cannot adopt the refreshed stack
- [#21161](https://github.com/unslothai/unsloth/pull/21161) AsyncGRPO / AsyncDistillation merged sync: refuse offloaded layers for a dense model too
- [#21145](https://github.com/unslothai/unsloth/pull/21145) Studio chat: keep following the reply while a thinking block or tool card collapses
- [#20924](https://github.com/unslothai/unsloth/pull/20924) Studio: let OpenRouter vision models take Browser Use screenshots
- [#20945](https://github.com/unslothai/unsloth/pull/20945) Studio: keep the columns of ruled tables in attached PDFs
- [#20948](https://github.com/unslothai/unsloth/pull/20948) Studio: keep the newest chat context and attached files in Deep Research
- [#21140](https://github.com/unslothai/unsloth/pull/21140) GGUF packed: dequantize a float gate / up source merged with a quantized one
- [#21154](https://github.com/unslothai/unsloth/pull/21154) Studio fine-tuning API: train GPT-2 style Conv1D models alone instead of batched
- [#21150](https://github.com/unslothai/unsloth/pull/21150) Async checkpoint: keep a failed background write out of auto resume
- [#21130](https://github.com/unslothai/unsloth/pull/21130) ROCm skinny linear: add the LoRA term after the split K reduction from rank 64
- [#21142](https://github.com/unslothai/unsloth/pull/21142) Expert parallel: NF4 experts cut to one per rank stay 16 bit, the 4-bit shard check refuses them
- [#21152](https://github.com/unslothai/unsloth/pull/21152) Studio DeepSeek-OCR collator: keep interleaved multi-image rows in order
- [#21141](https://github.com/unslothai/unsloth/pull/21141) GGUF readers: optional DeepSeek-V4.1 YaRN keys and qwen4exp attention interval, SmolLM digit split
- [#21133](https://github.com/unslothai/unsloth/pull/21133) Tensor / expert parallel resume: vote on an unreadable rank state file instead of raising before the vote
- [#21120](https://github.com/unslothai/unsloth/pull/21120) GRPO tool loop: await every row's async tools together, cap post-tool decode at each row's budget
- [#20952](https://github.com/unslothai/unsloth/pull/20952) Studio: keep replies to image-only messages out of chat training data
- [#21123](https://github.com/unslothai/unsloth/pull/21123) GGUF experts: one compiled block graph for every expert type mix
- [#21139](https://github.com/unslothai/unsloth/pull/21139) offload_layers: refuse PiSSA-style LoRA inits on layers a load-time block swap moved to host
- [#21126](https://github.com/unslothai/unsloth/pull/21126) Tests: Inkling 2 save routing loads its real helper; QAT cudagraph test gates on a real CUDA device
- [#21138](https://github.com/unslothai/unsloth/pull/21138) Test that expert parallel loading cuts Mxfp4StackedExperts to this rank's experts
- [#21129](https://github.com/unslothai/unsloth/pull/21129) CPU optimizer step: stage final gradients in one pinned ring, not a pinned buffer per weight
- [#21132](https://github.com/unslothai/unsloth/pull/21132) Optimizer state offload: step schedule-free optimizers in chunks
- [#21127](https://github.com/unslothai/unsloth/pull/21127) Merged QAT-LoRA: fuse fp8-int4's weight fake quant into one Triton pass (-19% to -34% L4 step)
- [#21118](https://github.com/unslothai/unsloth/pull/21118) Studio: move the sd.cpp prebuilt pin to ue027360 (chunked Vulkan VAE attention, Vulkan CPU variants)
- [#21109](https://github.com/unslothai/unsloth/pull/21109) Studio: decode a Qwen-Image VAE batch in row chunks when it does not fit the free memory
- [#21128](https://github.com/unslothai/unsloth/pull/21128) Optimizer state offload: step torch.optim.Muon and Adafactor in chunks
- [#21125](https://github.com/unslothai/unsloth/pull/21125) Studio multi-LoRA: take the loss from the final hidden states, never B x T x V logits
- [#21116](https://github.com/unslothai/unsloth/pull/21116) Studio sd.cpp: pass --threads when a cgroup quota sets the CPU count
- [#21121](https://github.com/unslothai/unsloth/pull/21121) Studio: pin streamed weights on native Windows within the pin budget
- [#21122](https://github.com/unslothai/unsloth/pull/21122) int8 GEMM wheel: version 1.0.1 for the sm100 (B200) kernels
- [#21110](https://github.com/unslothai/unsloth/pull/21110) Qwen-Image-2.1 decode step: project only the target tokens through img_in
- [#21124](https://github.com/unslothai/unsloth/pull/21124) GGUF shared graph: input-permuted Linears (Qwen3.5 out_proj) join it
- [#21119](https://github.com/unslothai/unsloth/pull/21119) Spark-TTS handoff test: bind the trainer's _audio_rows helper
- [#21117](https://github.com/unslothai/unsloth/pull/21117) DiffusionGemma: encode the prefix once for self-conditioning
- [#21048](https://github.com/unslothai/unsloth/pull/21048) Studio: int8 ConvRot on B200 runs a tcgen05 GEMM with the dequant fused and a fused rotation + act quant
- [#21114](https://github.com/unslothai/unsloth/pull/21114) QAT fp8 export: write an all-zero weight row as zeros, not NaN
- [#21092](https://github.com/unslothai/unsloth/pull/21092) Native FSDP2: shard packed GGUF blocks only when they would not fit whole
- [#21094](https://github.com/unslothai/unsloth/pull/21094) Studio CI: MPS idle race follows the Mac identity, drafter parity runs with trl, pretokenized defers annotations
- [#21111](https://github.com/unslothai/unsloth/pull/21111) Merged QAT-LoRA: no weight cache entry during a cudagraph tree warmup (and none for NVFP4 flashinfer operands)
- [#21103](https://github.com/unslothai/unsloth/pull/21103) GGUF readers: read RoPE scaling for Qwen3-MoE / LFM2 MoE, treat optional keys like llama.cpp
- [#21113](https://github.com/unslothai/unsloth/pull/21113) Make the QAT int4 spill test run on Triton 3.2 through 3.9
- [#21108](https://github.com/unslothai/unsloth/pull/21108) GGUF packed export: fetch offloaded layers back before reading their weights
- [#21104](https://github.com/unslothai/unsloth/pull/21104) Optimizer state offload: keep torchao 8-bit / 4-bit Adam state packed on the host
- [#21107](https://github.com/unslothai/unsloth/pull/21107) Inkling 2 GGUF: merged_16bit of a packed GGUF load merges onto the dequantized base
- [#21112](https://github.com/unslothai/unsloth/pull/21112) Studio audio preprocessing: write processed rows to an Arrow file instead of a Python list
- [#21096](https://github.com/unslothai/unsloth/pull/21096) Native FSDP2 resume: read the LR scheduler through the saved optimizer groups
- [#21102](https://github.com/unslothai/unsloth/pull/21102) CPU backend: give dense GGUF loads the extra pre-tokenizer splits
- [#21106](https://github.com/unslothai/unsloth/pull/21106) CPU optimizer step: ask for exact pinned blocks before the first pin
- [#21105](https://github.com/unslothai/unsloth/pull/21105) Q-GaLore weight_quant: resume INT8 weights on their saved grid
- [#21101](https://github.com/unslothai/unsloth/pull/21101) GGUF packed: decide the expert parallel cut on the packed row length of transposed stacks
- [#21099](https://github.com/unslothai/unsloth/pull/21099) Native FSDP2: save sharded packed expert stacks as packed stacks, not raw codes
- [#21095](https://github.com/unslothai/unsloth/pull/21095) Tensor parallel resume: keep offloaded optimizer moments on the host while loading
- [#21098](https://github.com/unslothai/unsloth/pull/21098) Native FSDP2 sharded resume: find saved optimizer state for compiled submodules
- [#21100](https://github.com/unslothai/unsloth/pull/21100) GGUF packed: let a GgufExpertParam stack pickle by name
- [#21090](https://github.com/unslothai/unsloth/pull/21090) Packed expert loading: keep transposed NVFP4 / MXFP8 stacks packed, read per-expert Qwen3-VL-MoE checkpoints
- [#21097](https://github.com/unslothai/unsloth/pull/21097) DDP skip anchor: give the anchor no gradient, so a parameter no rank used is not stepped
- [#21093](https://github.com/unslothai/unsloth/pull/21093) Exec literal baseline: record the AsyncDistillation lm_head matmul patch
- [#21085](https://github.com/unslothai/unsloth/pull/21085) Portable resume: write torchao packed Adam moments as float32 and load them back packed
- [#20990](https://github.com/unslothai/unsloth/pull/20990) GGUF packed: one compiled block graph when per-type graphs would not fit
- [#21074](https://github.com/unslothai/unsloth/pull/21074) vLLM standby: sleep the engine for Distillation, SDFT and GOLD
- [#21083](https://github.com/unslothai/unsloth/pull/21083) Fused DPO: LD-DPO split counts completion tokens, RPO / SFT NLL keeps token id 0
- [#21091](https://github.com/unslothai/unsloth/pull/21091) Expert parallel: scale the gradients of an adapter activated after sharding, refuse a rank-local state_dict save
- [#21089](https://github.com/unslothai/unsloth/pull/21089) Studio: synchronize the other busy GPUs before empty_cache under expandable segments
- [#21078](https://github.com/unslothai/unsloth/pull/21078) Portable resume: no 1-GPU optimizer state for expert shards that stepped apart, saved names for named optimizers
- [#21028](https://github.com/unslothai/unsloth/pull/21028) Studio MiniMax-H3-Image: round the fused q/k norm + RoPE once, as the video denoiser
- [#21086](https://github.com/unslothai/unsloth/pull/21086) Studio: save batched multi-LoRA target_modules that reload onto the trained layers only
- [#21073](https://github.com/unslothai/unsloth/pull/21073) qat_int4: restore the constexpr comments of the symmetric int4 kernel
- [#21087](https://github.com/unslothai/unsloth/pull/21087) Studio: refuse batched multi-LoRA for every MoE expert-count spelling
- [#21082](https://github.com/unslothai/unsloth/pull/21082) AsyncDistillation: bf16 lm_head matmul into fp32 logits
- [#21075](https://github.com/unslothai/unsloth/pull/21075) RLOO: score text batches with GRPO's varlen sequence packing
- [#21081](https://github.com/unslothai/unsloth/pull/21081) AsyncDistillation: GA window token mean, packed GGUF merged sync, VLM text config, packed VLM rows
- [#20967](https://github.com/unslothai/unsloth/pull/20967) Studio: keep each export tied to the checkpoint its window loaded
- [#21088](https://github.com/unslothai/unsloth/pull/21088) Studio: bound each batched multi-LoRA member to the single job's max_steps rows
- [#21084](https://github.com/unslothai/unsloth/pull/21084) Diffusion masked loss: hidden-state chunked CE for a frozen head under DDP
- [#21068](https://github.com/unslothai/unsloth/pull/21068) Studio: run the LoRA GGUF export on every rank when the save is collective
- [#21079](https://github.com/unslothai/unsloth/pull/21079) ServerDistillation: warn once when beta=1 without the tail bucket trains nothing
- [#21077](https://github.com/unslothai/unsloth/pull/21077) Optimizer state offload: offload the bitsandbytes stand-in's paged AdamW state
- [#21080](https://github.com/unslothai/unsloth/pull/21080) Routing replay: gather child module DTensor params when priming under FSDP2
- [#21076](https://github.com/unslothai/unsloth/pull/21076) Tests: packed GGUF lm_head test fails when gguf_packed_head is missing
- [#21071](https://github.com/unslothai/unsloth/pull/21071) Studio drafter: train on the labels SFT trained, give each regenerated answer its own budget
- [#21062](https://github.com/unslothai/unsloth/pull/21062) dataset_num_proc fallback copy: split the map worker budget between ranks on one host
- [#21072](https://github.com/unslothai/unsloth/pull/21072) OPD scoring: run each chunk's forward only to its own longest row
- [#21055](https://github.com/unslothai/unsloth/pull/21055) Studio: MPS card identity so measured races key and persist verdicts on Macs
- [#21060](https://github.com/unslothai/unsloth/pull/21060) Context parallel: seed dataloader workers by data parallel rank so cp peers crop the same sample
- [#21063](https://github.com/unslothai/unsloth/pull/21063) Tests: NF4 cudagraph tree test gates on the real CUDA device
- [#21058](https://github.com/unslothai/unsloth/pull/21058) Tests: TP vocab CE zero n_items grads use a scaled tolerance and run MKL portable kernels
- [#21061](https://github.com/unslothai/unsloth/pull/21061) SwiGLU / GeGLU backward: keep dg in fp32 for fp16 so it does not overflow
- [#20966](https://github.com/unslothai/unsloth/pull/20966) Studio: stop reporting Compare complete when a pane fails
- [#20965](https://github.com/unslothai/unsloth/pull/20965) Studio: let scheduled tasks read the files attached in their chat
- [#21064](https://github.com/unslothai/unsloth/pull/21064) Studio resume: accept native FSDP2 checkpoints whose optimizer state is in optimizer_dcp/
- [#20968](https://github.com/unslothai/unsloth/pull/20968) Studio: make the seed decide which image captions are trained on
- [#21065](https://github.com/unslothai/unsloth/pull/21065) Studio VRAM estimate: count LFM2-MoE and LFM2 weights and LoRA from their own layer shapes
- [#21052](https://github.com/unslothai/unsloth/pull/21052) Studio sd.cpp: refuse a Vulkan bundle whose ggml-vulkan module cannot load
- [#21069](https://github.com/unslothai/unsloth/pull/21069) Studio pretokenized datasets: validate the Arrow table a slice at a time
- [#21067](https://github.com/unslothai/unsloth/pull/21067) Studio: pick DeepSeek-OCR training from the loaded architecture, not the model name
- [#21029](https://github.com/unslothai/unsloth/pull/21029) Studio video batching: key clips on the steps and guidance they run
- [#20959](https://github.com/unslothai/unsloth/pull/20959) Studio: keep each scatter series' own X values in PowerPoint charts
- [#20963](https://github.com/unslothai/unsloth/pull/20963) Studio: keep original names when translating subtitles
- [#20828](https://github.com/unslothai/unsloth/pull/20828) Expert parallel vLLM: admit mixtral and qwen3_next
- [#20871](https://github.com/unslothai/unsloth/pull/20871) Studio images: run the batch race by itself in idle time
- [#21054](https://github.com/unslothai/unsloth/pull/21054) CPU backend: GGUF loads on mps without MLX, LoRA GGUF export without Triton
- [#21049](https://github.com/unslothai/unsloth/pull/21049) Name the CUDA reinstall and the CPU opt-in when a CPU torch meets an NVIDIA GPU
- [#21045](https://github.com/unslothai/unsloth/pull/21045) Tests: stop the CPU backend test from replacing unsloth.trainer for its whole xdist worker
- [#21037](https://github.com/unslothai/unsloth/pull/21037) GGUF experts: fp16 lift bounds for both directions from one decode, dropped when new blocks are copied in
- [#21035](https://github.com/unslothai/unsloth/pull/21035) Q-GaLore: keep the grid when the end codes round a few ulps outside [0, 255]
- [#21032](https://github.com/unslothai/unsloth/pull/21032) Studio: run the gated-delta conv in fp32 under the opt-in fp32 text encoder, and offer it for MOSS-Image
- [#21046](https://github.com/unslothai/unsloth/pull/21046) QAT distillation: score the dense full-logits fallback in row chunks (-48% step peak on L4)
- [#21051](https://github.com/unslothai/unsloth/pull/21051) GGUF packed: no graph break on the kept-decode pop under torch.compile
- [#21034](https://github.com/unslothai/unsloth/pull/21034) GGUF packed: keep an untied lm_head in its GGUF blocks
- [#21040](https://github.com/unslothai/unsloth/pull/21040) DSV4.1 expert LoRA test: warm up zoo's grouped_mm probes before counting host reads
- [#21044](https://github.com/unslothai/unsloth/pull/21044) Merged QAT-LoRA: fuse int8-int4's symmetric int4 weight fake quant into one Triton pass (-13.7% to -21.1% L4 step)
- [#21026](https://github.com/unslothai/unsloth/pull/21026) Studio: scale the FLUX.2 klein only-masked inpaint render into the crop box
- [#21041](https://github.com/unslothai/unsloth/pull/21041) QAT: keep all-zero fp8 rows and NVFP4 tensors / experts finite
- [#21042](https://github.com/unslothai/unsloth/pull/21042) Merged QAT-LoRA: refuse two active adapters, keep the merged forward for adapter_names=None
- [#21043](https://github.com/unslothai/unsloth/pull/21043) Tests: run the packed GGUF offload-at-load tests on unified-memory GPUs
- [#21036](https://github.com/unslothai/unsloth/pull/21036) Block compile: keep Gemma 3n shared-KV gradient leaves on the writer's scratch carrier
- [#21038](https://github.com/unslothai/unsloth/pull/21038) NF4 dequant cache: no admission during a cudagraph tree warmup (fixes the default QLoRA crash under block CUDA graphs)
- [#16988](https://github.com/unslothai/unsloth/pull/16988) fix(studio): retain completed image checkpoints
- [#21031](https://github.com/unslothai/unsloth/pull/21031) AdamWBF16 under optimizer state offload: step a weight over the chunk cap in element ranges (-15.8% peak on a Qwen3-1.7B full fine-tune)
- [#21017](https://github.com/unslothai/unsloth/pull/21017) Studio: Wan 2.2 A14B and Wan 2.1 14B stay fp16 on cards without bf16
- [#21033](https://github.com/unslothai/unsloth/pull/21033) Dequant cache: keep hitting through a compiled backward's alias of the cached weight
- [#21030](https://github.com/unslothai/unsloth/pull/21030) GGUF metadata defaults: read GLM5-Next router keys, gpt-oss sliding pattern, dense tokenizer splits and big-endian stamps like llama.cpp
- [#21024](https://github.com/unslothai/unsloth/pull/21024) Expert parallel row chunks: recompute on the fake-quantized expert stacks under QAT
- [#21027](https://github.com/unslothai/unsloth/pull/21027) Decode graphs: classify packed linears for the ROCm default without decoding their weight
- [#21022](https://github.com/unslothai/unsloth/pull/21022) Expert parallel: a whole-model save keeps every rank's per-expert buffers
- [#21018](https://github.com/unslothai/unsloth/pull/21018) Studio tests: GPU selection route test stubs the preflight with its result type; lint the rest
- [#21009](https://github.com/unslothai/unsloth/pull/21009) AsyncGRPO fast_inference: do not fill an omitted min_p from the generation config
- [#20992](https://github.com/unslothai/unsloth/pull/20992) Studio: batched prompt encodes reuse per-row cache entries and encode repeated prompts once
- [#20484](https://github.com/unslothai/unsloth/pull/20484) Studio: size the slot-save cap check by the chat's cached tokens, not the whole window (#9037)
- [#21021](https://github.com/unslothai/unsloth/pull/21021) DeepSeek-V4.1 packed experts: expert LoRA as grouped GEMMs, no per-layer host read
- [#21004](https://github.com/unslothai/unsloth/pull/21004) glm5-next follow-ups: map the text causal LM where register() is a no-op; LoRA GGUF export harness
- [#21019](https://github.com/unslothai/unsloth/pull/21019) Expert parallel: one expert per rank on the packed, FP8 and sharded load paths when E == ep
- [#21023](https://github.com/unslothai/unsloth/pull/21023) Expert parallel fp16: drop the no-gradient rank's placeholder before the optimizer steps
- [#21020](https://github.com/unslothai/unsloth/pull/21020) Tensor parallel vocab CE: n_items 0 gives a 0 loss and zero grads, not NaN
- [#21015](https://github.com/unslothai/unsloth/pull/21015) offload_layers: Unsloth forwards on the attached tail layers, and no dequant cache hits across a shared swap slot
- [#21014](https://github.com/unslothai/unsloth/pull/21014) Q-GaLore weight_quant: drop the INT8 codes while the weight is dense (-1 B/param peak), and stop the zero-update requant drift
- [#21016](https://github.com/unslothai/unsloth/pull/21016) Optimizer state and reference offload: pin exact-size host blocks on torch 2.14+ without Unsloth gradient checkpointing
- [#20986](https://github.com/unslothai/unsloth/pull/20986) Studio: LTX-2.5 weightless RMSNorm uses F.rms_norm on the video backend, per instance
- [#20999](https://github.com/unslothai/unsloth/pull/20999) Studio: MiniMax-H3-Image FP8 fuses Q/K/V into one activation quant and one GEMM on Blackwell
- [#21013](https://github.com/unslothai/unsloth/pull/21013) AdamWBF16 resume under optimizer state offload: keep the FP32 moments on the host while loading
- [#21008](https://github.com/unslothai/unsloth/pull/21008) AsyncGRPO: token mean over the whole gradient accumulation window
- [#21003](https://github.com/unslothai/unsloth/pull/21003) OPD scoring: keep the fused head route under pure expert parallel
- [#21007](https://github.com/unslothai/unsloth/pull/21007) Risky loader baseline: record the async distillation trainer import from #21000
- [#21011](https://github.com/unslothai/unsloth/pull/21011) DeepSeek-V4.1 tests: clamp the engram gate in the packed gradient check, skip GC cells without the zoo replay
- [#21012](https://github.com/unslothai/unsloth/pull/21012) Async checkpoint: keep torchao 4-bit / 8-bit optimizer state quantized in the host snapshot
- [#20998](https://github.com/unslothai/unsloth/pull/20998) Studio: list a GGUF LoRA export as its adapter, not the first file the directory yields
- [#20926](https://github.com/unslothai/unsloth/pull/20926) Studio: a removed or zero-weight LoRA on an int8 load runs the plain load's GEMMs
- [#20979](https://github.com/unslothai/unsloth/pull/20979) Studio GGUF training: accept gemma4 and glm5-next like Core; fix the adapter-config test fake
- [#21001](https://github.com/unslothai/unsloth/pull/21001) Studio tests: VAE fold race accuracy gate in float32 on CPU
- [#20984](https://github.com/unslothai/unsloth/pull/20984) Tests: repair three checks red on main (encodings, skip guards, async GRPO harness)
- [#20995](https://github.com/unslothai/unsloth/pull/20995) Tests: Spark-TTS fake owner, GKDTrainer on TRL 1.19, EP adapter reload device
- [#20997](https://github.com/unslothai/unsloth/pull/20997) Studio tests: trainer fakes carry gguf_file; the forced 16-bit check skips the GGUF branch
- [#21002](https://github.com/unslothai/unsloth/pull/21002) Routing replay: prime Gemma 4 routers and let DeepSeek-V4.1's router return its logits
- [#20987](https://github.com/unslothai/unsloth/pull/20987) Studio: run the LTX-2.5 fused QK norm + RoPE Triton kernel on ROCm behind its float64 probe
- [#20985](https://github.com/unslothai/unsloth/pull/20985) Studio: Wan VAE upsample fold runs on every decode chunk
- [#21000](https://github.com/unslothai/unsloth/pull/21000) Keep a PEFT student adapter-only in TRL's AsyncDistillationTrainer
- [#20994](https://github.com/unslothai/unsloth/pull/20994) gguf_packed: keep raw DeepSeek V4 special tokens whole in the GGUF tokenizer
- [#20996](https://github.com/unslothai/unsloth/pull/20996) gguf_packed: warn once when float32 is asked for but the quantized experts compute in bfloat16
- [#20991](https://github.com/unslothai/unsloth/pull/20991) Studio: keep the HF repo of a GGUF LoRA base so the pair survives the cache moving
- [#20956](https://github.com/unslothai/unsloth/pull/20956) GGUF packed LFM2-MoE: decide head tying over every shard and accept an int token count
- [#20993](https://github.com/unslothai/unsloth/pull/20993) Packing: PLE wrappers take the decoder kwargs transformers 5.25 passes
- [#20981](https://github.com/unslothai/unsloth/pull/20981) PPO: keep only the sampled token log-probs in the generation fallback
- [#20973](https://github.com/unslothai/unsloth/pull/20973) Portable resume: float32 optimizer moments on every rank before the expert gather
- [#20927](https://github.com/unslothai/unsloth/pull/20927) gguf_packed: load GLM-5.3-Flash (glm5-next) GGUFs and export their LoRA to llama.cpp
- [#20988](https://github.com/unslothai/unsloth/pull/20988) LoRA GGUF export: write gpt-oss routed-expert LoRA as stacked ffn_*_exps pairs
- [#20989](https://github.com/unslothai/unsloth/pull/20989) LoRA GGUF export: write GLM-5.3-Flash (glm5-next) routed-expert LoRA per expert
- [#20983](https://github.com/unslothai/unsloth/pull/20983) Studio installer: datasets 4.8.4 when the install lands torchvision 0.26+
- [#20980](https://github.com/unslothai/unsloth/pull/20980) Studio i18n: localize the GGUF training reasons from #20872
- [#20975](https://github.com/unslothai/unsloth/pull/20975) Tests: compare the CPU SR route with zoo in its bfloat16 moment mode; record the parallel_launch nccl_env loader
- [#20977](https://github.com/unslothai/unsloth/pull/20977) Expert parallel: an adapter reload loads its base per rank, each rank reading only its routed experts
- [#20982](https://github.com/unslothai/unsloth/pull/20982) Studio: plan and launch llama.cpp on the CPUs a restricted host allows; REAP probe matches Core
- [#20901](https://github.com/unslothai/unsloth/pull/20901) Server distillation: score a trainable 16-bit head's K support ids in one vocabulary pass
- [#20918](https://github.com/unslothai/unsloth/pull/20918) Studio: opt-in fp32 prompt encoding for FLUX.2 klein, FLUX.3 klein and Qwen-Image-2.1
- [#20976](https://github.com/unslothai/unsloth/pull/20976) SDFT: skip the rollout old-logprob forward when nothing reads it
- [#20972](https://github.com/unslothai/unsloth/pull/20972) Expert parallel fp16: a rank with no gradient records an inf check and skips or steps with its peers
- [#20978](https://github.com/unslothai/unsloth/pull/20978) FastLanguageModel: packed GGUF with offload_layers trains with right padding again
- [#20895](https://github.com/unslothai/unsloth/pull/20895) Studio: decide the VAE upsample fold per card with an idle race, fold the 2D shortcut bias
- [#20974](https://github.com/unslothai/unsloth/pull/20974) Merged QAT-LoRA under expert parallel: auto falls back to base-only QAT, merged refuses up front
- [#20947](https://github.com/unslothai/unsloth/pull/20947) Studio: H3-Image edits read the reference latent cache before placing the VAE
- [#20946](https://github.com/unslothai/unsloth/pull/20946) Studio: Wan 2.2 A14B applies guidance_scale_2 when guidance_scale is 1 or less
- [#20950](https://github.com/unslothai/unsloth/pull/20950) Studio: fix DeepSeek-OCR collator setup and keep EOS targets in audio VLM training
- [#20949](https://github.com/unslothai/unsloth/pull/20949) GRPO: keep TRL's QLoRA adapter bf16 cast off under its new args.bf16 guard
- [#20944](https://github.com/unslothai/unsloth/pull/20944) Studio: the idle INT8 step check hands the card to a request within one short unit

#### 🐛 New Issues
- [#21204](https://github.com/unslothai/unsloth/issues/21204) Auto selects DSpark and slows down Inkling 2 Mini decode on a 12 GB RTX 4070 💬1
- [#21056](https://github.com/unslothai/unsloth/issues/21056) [Bug] Reasoning is deactivated during MCP tool calls (specifically when accessing Memories). `feature request` `bug` 💬2
- [#21115](https://github.com/unslothai/unsloth/issues/21115) unsloth/Qwen3.8-27B-NVFP4: tokenizer.json uses Qwen2's pre-tokenizer regex (\p{L}+) instead of Qwen3.5's ([\p{L}\p{M}]+) — combining marks split off 💬1
- [#21244](https://github.com/unslothai/unsloth/issues/21244) [Bug] XPU: bf16 tl.fma in RoPE kernel kills the training process silently (exit code 8) on Intel LTS drivers `feature request` `bug` 💬1
- [#21176](https://github.com/unslothai/unsloth/issues/21176) [Feature] Add copy, import, and export for Run settings presets (per-model & global) `feature request` 💬1
- [#21189](https://github.com/unslothai/unsloth/issues/21189) [Feature][Feature] Hide Delete chat by default (favor Archive) & auto-delete archived chats after 30 days `feature request` 💬1
- [#21175](https://github.com/unslothai/unsloth/issues/21175) [UI/UX] Enforce single-open accordion behavior for collapsible sections in Run settings panel `feature request` 💬1
- [#21171](https://github.com/unslothai/unsloth/issues/21171) [Bug] Context length hidden before model load, blocking OOM recovery (plus auto-clamp fallback) `feature request` `bug`
- [#21010](https://github.com/unslothai/unsloth/issues/21010) [Bug] MCP lazy loading fails to register tools with complex JSON schemas for GGUF models `feature request` `bug` 💬1
- [#21271](https://github.com/unslothai/unsloth/issues/21271) [Feature] 3D Object / Mesh generation support `feature request`
- [#21263](https://github.com/unslothai/unsloth/issues/21263) Studio vLLM and SGLang engines accept an EXL3 checkpoint, then fail after unloading the current model
- [#21262](https://github.com/unslothai/unsloth/issues/21262) Studio ExLlamaV3 engine accepts bitsandbytes, FP8 and compressed-tensors checkpoints, then fails after unloading the current model
- [#21261](https://github.com/unslothai/unsloth/issues/21261) OnlineDPOTrainer with use_transformers_paged=True still uses TRL's paged generate_batch on an Unsloth model
- [#21260](https://github.com/unslothai/unsloth/issues/21260) save_pretrained raises TypeError when unsloth_zoo's bitsandbytes stub is installed
- [#21259](https://github.com/unslothai/unsloth/issues/21259) torchao exports crash when no tokenizer is passed
- [#21257](https://github.com/unslothai/unsloth/issues/21257) [Studio] Long chats: ~60-90 s before every new message while the whole history is token-counted again
- [#21255](https://github.com/unslothai/unsloth/issues/21255) [Feature] Persist collapsed/uncollapsed state of sidebar sections like Projects and Recent chats `feature request`
- [#21234](https://github.com/unslothai/unsloth/issues/21234) [Bug] Model Hub readme.md embedded image rendering problem `feature request` `bug`
- [#21197](https://github.com/unslothai/unsloth/issues/21197) [UI/UX] Fix clipped GGUF pill badge in model selector and add "Remember my decision" for external links `feature request` `bug`
- [#21194](https://github.com/unslothai/unsloth/issues/21194) [UI/UX] Hide "Delete files and sandbox folder" toggle when chat has no user files (and auto-clean empty sandboxes) `feature request`
- [#21192](https://github.com/unslothai/unsloth/issues/21192) [UI/UX] Format auto-generated conversation titles in Title Case `feature request`
- [#21190](https://github.com/unslothai/unsloth/issues/21190) [UI/UX] Suppress redundant "Starting model..." toast when inline model loader is visible `feature request`
- [#21183](https://github.com/unslothai/unsloth/issues/21183) [Feature] Unified app-native right-click context menu across chat, inputs, and sidebar `feature request`
- [#21178](https://github.com/unslothai/unsloth/issues/21178) [Feature] Support toggling, reordering, and promoting sidebar sub-items to main navigation `feature request`
- [#21173](https://github.com/unslothai/unsloth/issues/21173) [Feature] Add one-click "Copy Info / Diagnostics" button in Settings → About `feature request` `bug`
- [#21169](https://github.com/unslothai/unsloth/issues/21169) [Bug] Error toast auto-dismisses when unfocused, lacks hover-pause/copy, and duplicates top-bar error `feature request` `bug`
- [#21136](https://github.com/unslothai/unsloth/issues/21136) During generation, text appears behind the input box and scrolling stops `feature request` `bug`
- [#21059](https://github.com/unslothai/unsloth/issues/21059) [Feature] Only show relevant models while a given workflow is selected. `feature request`
- [#21005](https://github.com/unslothai/unsloth/issues/21005) Backend release notes scanner drifted from the frontend: code span escapes and list markers sharing a line

#### 🔒 Closed Issues
- [#21189](https://github.com/unslothai/unsloth/issues/21189) [Feature][Feature] Hide Delete chat by default (favor Archive) & auto-delete archived chats after 30 days
- [#21175](https://github.com/unslothai/unsloth/issues/21175) [UI/UX] Enforce single-open accordion behavior for collapsible sections in Run settings panel
- [#21136](https://github.com/unslothai/unsloth/issues/21136) During generation, text appears behind the input box and scrolling stops

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,225 · **Open issues:** 447 · **Last push:** 3h ago

On December 4, 2026, AIBrix did not have any new releases, but there were notable developments in merged pull requests. Significant changes included the addition of support for scorer lists for prefill and decode score policies in pull request #3724, and a bug fix in pull request #3668 that addresses the deletion of all done markers during the finalize process, ensuring that pending and missing markers are also removed. Among the new issues, bug #3728 highlights concerns about an engine that retains its old prefixes in the KV-sync index after an in-place restart, potentially impacting request handling. Additionally, bug #3736 points out that the RayClusterFleet writes its revision annotation through the status subresource, preventing it from being saved correctly.

#### ✅ Merged PRs
- [#3724](https://github.com/vllm-project/aibrix/pull/3724) [Feat] gateway/pd: support scorer lists for prefill and decode score policies
- [#3668](https://github.com/vllm-project/aibrix/pull/3668) [Bug] Delete all done markers at finalize, including pending and missing ones

#### 🐛 New Issues
- [#3728](https://github.com/vllm-project/aibrix/issues/3728) [Bug] An engine that restarts in place keeps its old prefixes in the KV-sync index until it serves a request `kind/bug` `area/gateway` `bug` `triage` 💬6
- [#3736](https://github.com/vllm-project/aibrix/issues/3736) [Bug] RayClusterFleet writes its revision annotation through the status subresource, so it is never saved `kind/bug` `area/testing` `area/orchestration` 💬1

#### 🔒 Closed Issues
- [#3691](https://github.com/vllm-project/aibrix/issues/3691) [Bug] A request that is still in routing is not in the running count, so later decisions read its pod as idle
- [#3680](https://github.com/vllm-project/aibrix/issues/3680) [Bug] Media-aware token estimation validates and scans large chat bodies unnecessarily
- [#3702](https://github.com/vllm-project/aibrix/issues/3702) [Bug] Envoy OTLP exports can stay saturated after a Collector restart
- [#3706](https://github.com/vllm-project/aibrix/issues/3706) [Gateway] least-request: weight active async jobs above one request
- [#3727](https://github.com/vllm-project/aibrix/issues/3727) Priority-tier rewrite can push a body at bufferLimit over the limit and cause a 413
- [#3726](https://github.com/vllm-project/aibrix/issues/3726) Envoy 1.33.2 does not reliably enforce bufferLimit for ext_proc-buffered request bodies

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,619 · **Open issues:** 724 · **Last push:** <1h ago

On December 4, 2026, there were no new releases for the Semantic Router; however, notable progress was made with the merging of two important pull requests: #7794 addressed issues with recreating Router Pods for ReadWriteOncePod model claims, and #7821 improved the application of model filters to Dashboard sessions. The team also identified several new issues, with the most significant being #7937, which reports a deadlock caused by tool-loop locks on 503 responses when request admission drops the locked candidate. Additional bugs were logged around Helm and Kubernetes interactions, reflecting ongoing compatibility challenges. Overall, the day's developments demonstrate active maintenance and enhancement efforts within the Semantic Router ecosystem.

#### ✅ Merged PRs
- [#7794](https://github.com/vllm-project/semantic-router/pull/7794) [Bug] Recreate Router Pods for ReadWriteOncePod model claims
- [#7821](https://github.com/vllm-project/semantic-router/pull/7821) [Bug] Apply the model filter to Dashboard sessions

#### 🐛 New Issues
- [#7937](https://github.com/vllm-project/semantic-router/issues/7937) [Bug] Tool-loop lock deadlocks on 503 when request admission drops the locked candidate (same-decision variant of #5563) `bug` `accepted` `wg/mom-routing` 💬3
- [#7967](https://github.com/vllm-project/semantic-router/issues/7967) [Feature] Model runtime: exact fused kernels on RDNA4 (gfx1201) `enhancement` `needs-acceptance` `wg/router-models-inference-runtime` 💬2
- [#7978](https://github.com/vllm-project/semantic-router/issues/7978) [Bug] Kubernetes auto selects CUDA when the only GPU node has an untolerated taint `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬1
- [#7972](https://github.com/vllm-project/semantic-router/issues/7972) [Bug] Helm renders an invalid Dashboard HTTPRoute for an empty hostname `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬1
- [#7982](https://github.com/vllm-project/semantic-router/issues/7982) [Bug] Standalone skips context-length fallback when the upstream error body exceeds 64 KiB `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬1
- [#7990](https://github.com/vllm-project/semantic-router/issues/7990) [Bug] Standalone drops model retry conditions when only a routing decision enables retries `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬1
- [#7989](https://github.com/vllm-project/semantic-router/issues/7989) [Feature] Add an SR-only adapter for unmodified vLLM Router with execution evidence and switch-aware decisions `enhancement` `needs-acceptance` 💬1
- [#7969](https://github.com/vllm-project/semantic-router/issues/7969) [Bug] Helm deletes the Dashboard PVC when existingClaim names the current claim `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬1
- [#7949](https://github.com/vllm-project/semantic-router/issues/7949) [Feature] Support native prefix caching on KVMapperConnector consumers `needs-acceptance` `wg/mom-routing` 💬1
- [#7965](https://github.com/vllm-project/semantic-router/issues/7965) [Bug] Model runtime: vllm-srun cannot start on Windows because cli.py imports pwd `bug` `accepted` `wg/router-models-inference-runtime` 💬1
- [#7966](https://github.com/vllm-project/semantic-router/issues/7966) [Bug] Helm upgrade to v0.5.0 retains an incompatible v0.3 ConfigMap in ext_proc mode `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬1
- [#8001](https://github.com/vllm-project/semantic-router/issues/8001) [Feature] Run the Dashboard behind a proxy, read-only, against a configuration of hundreds of recipes `enhancement` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#7988](https://github.com/vllm-project/semantic-router/issues/7988) [Feature] Model runtime: reuse verified file digests across restarts instead of re-hashing every pinned file at each start `needs-acceptance` `wg/router-models-inference-runtime`
- [#7987](https://github.com/vllm-project/semantic-router/issues/7987) [Bug] Model runtime: a Box or track question next to answerable ones fails the whole request with 500 on vela2, vela3 and vela3.1-pico `needs-acceptance` `wg/router-models-inference-runtime`
- [#7979](https://github.com/vllm-project/semantic-router/issues/7979) [Bug] Explicit Kubernetes platform selection retains incompatible GPU settings from a Helm profile `bug` `accepted` `ready-for-dev` `wg/enterprise-environment`
- [#7976](https://github.com/vllm-project/semantic-router/issues/7976) [Bug] Kubernetes CLI cannot deploy the Dashboard with an operator-supplied management token `bug` `accepted` `ready-for-dev` `wg/enterprise-environment`
- [#7975](https://github.com/vllm-project/semantic-router/issues/7975) [Bug] Helm deletes the Dashboard management Secret when existingSecret reuses its name `bug` `accepted` `ready-for-dev` `wg/enterprise-environment`
- [#7973](https://github.com/vllm-project/semantic-router/issues/7973) [Bug] Helm ext_proc upgrades can point Services and probes at a port the Router does not listen on `bug` `accepted` `ready-for-dev` `wg/enterprise-environment`
- [#7971](https://github.com/vllm-project/semantic-router/issues/7971) [Bug] Helm removes the model and Router data PVCs during same-name existingClaim upgrades `bug` `accepted` `ready-for-dev` `wg/enterprise-environment`

#### 🔒 Closed Issues
- [#3269](https://github.com/vllm-project/semantic-router/issues/3269) [Feature] Allow explicit non-loopback management API binding without application-level authentication for network-isolated deployments
- [#5533](https://github.com/vllm-project/semantic-router/issues/5533) [Feature] recipe-lab sub-issue 6: agentic routing evaluation - session attribution and task-level grading
- [#5497](https://github.com/vllm-project/semantic-router/issues/5497) [Feature] recipe-lab sub-issue 5: agent skill and harness-grade CLI for driving the improvement loop
- [#7937](https://github.com/vllm-project/semantic-router/issues/7937) [Bug] Tool-loop lock deadlocks on 503 when request admission drops the locked candidate (same-decision variant of #5563)
- [#7806](https://github.com/vllm-project/semantic-router/issues/7806) [Bug] The Model filter changes request totals but leaves the Sessions list unfiltered
- [#7793](https://github.com/vllm-project/semantic-router/issues/7793) [Bug] Operator rollouts stall with a single-replica Router on a ReadWriteOncePod claim

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*