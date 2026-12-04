# 📡 AI Ecosystem Digest — 2026-12-04

> Generated 2026-12-04 11:27 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 158,066 | 11 | 27 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 137,303 | 16 | 1 | 50 | 10 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,586 | 0 | 0 | 1 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,504 | 11 | 6 | 0 | 4 |
| [OpenCode](https://github.com/anomalyco/opencode) | 230,978 | 33 | 11 | 27 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,114 | 24 | 17 | 16 | 4 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 395,636 | 198 | 120 | 201 | 1 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 268,215 | 25 | 3 | 10 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,187 | 39 | 61 | 42 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,384 | 19 | 19 | 30 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 137,231 | 26 | 17 | 22 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 189,077 | 9 | 12 | 8 | 1 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,478 | 40 | 20 | 62 | 2 |
| [Unsloth](https://github.com/unslothai/unsloth) | 80,782 | 26 | 6 | 168 | 3 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,228 | 3 | 1 | 3 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,625 | 19 | 15 | 1 | 0 |

---

## ✨ Highlights

- **Claude Code** released version [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336), addressing ongoing improvements.  
- **OpenAI Codex** merged a significant PR, [#65680](https://github.com/openai/codex/pull/65680), adding names-only hints for deferred tool namespaces.  
- **Gemini CLI** launched version [v0.73.0-nightly.20261204.gd2d10b90a](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261204.gd2d10b90a) as part of its continuous delivery process.  
- **OpenClaw** released version [v2026.12.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2) incorporating various bug fixes and enhancements.  
- **Qwen Code** reported an unusually high engagement with issue [#19126](https://github.com/QwenLM/qwen-code/issues/19126), which has accrued 12 comments regarding CI failures.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 158,066 · **Open issues:** 16,025 · **Last push:** 9h ago

On December 4, 2026, Claude Code released version v2.1.336, introducing several enhancements including the addition of hooks and a status line to settings managed from Anthropic's Enterprise Admin Console, as well as support for base URLs on connections for Amazon Bedrock, Mantle, Google Cloud's Agent Platform, and Microsoft Foundry. There were no merged pull requests in the past 24 hours. Among the newly reported issues, a significant feature request was raised to increase the folder cap on the Desktop Code tab, while a bug was noted concerning organizations on hold for over two weeks with no human review possible. Additionally, users reported an issue with the VS Code extension failing to add a server on Windows due to an unknown option error.

#### 🚀 New Releases
- [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336) v2.1.336

#### 🐛 New Issues
- [#113870](https://github.com/anthropics/claude-code/issues/113870) [FEATURE] Desktop Code tab: raise the 6-folder cap on Settings > Code > Folders (or make it configurable) `enhancement` `platform:macos` `area:desktop` 💬2
- [#113950](https://github.com/anthropics/claude-code/issues/113950) [BUG] Organization on Hold for 2+ Weeks – Appeal Stuck at "Review requested" – No Human Review Possible `invalid` 💬1
- [#113964](https://github.com/anthropics/claude-code/issues/113964) [BUG] VS Code extension /mcp dialog fails with `error: unknown option '--scope'` when adding server on Windows `bug` `platform:windows` `area:mcp` `area:ide` 💬1
- [#113978](https://github.com/anthropics/claude-code/issues/113978) [FEATURE] Voice dictation: add Urdu (ur) — Urdu speakers currently get Hindi/Devanagari text they cannot read `enhancement` `platform:linux` `platform:vscode` `area:vscode`
- [#113985](https://github.com/anthropics/claude-code/issues/113985) Add Folder option for Projects(Beta) does not allow for new folders to be added. `bug`
- [#113983](https://github.com/anthropics/claude-code/issues/113983) [VS Code] Render images inline in assistant messages and tool results `enhancement` `platform:macos` `area:ide` `platform:vscode`
- [#113984](https://github.com/anthropics/claude-code/issues/113984) auto-close-duplicates and backfill-duplicate-comments scripts exit 0 when they fail `bug` `has repro` `area:tools`
- [#113982](https://github.com/anthropics/claude-code/issues/113982) pour linatnt cela repond a mes demandes `bug` `needs-info`
- [#113980](https://github.com/anthropics/claude-code/issues/113980) Upgrading a project to the new format removed browser access, and there's no wa… `enhancement` `area:chrome`
- [#113981](https://github.com/anthropics/claude-code/issues/113981) Je ne reçois aucune notification pour la partie "Projets". `bug` `needs-info`
- [#113979](https://github.com/anthropics/claude-code/issues/113979) [FEATURE] Desktop: session tool to move a side session under another session `enhancement` `area:agents` `area:desktop`

#### 🔒 Closed Issues
- [#90743](https://github.com/anthropics/claude-code/issues/90743) [FEATURE] Desktop: Add a keyboard shortcut to focus the chat composer
- [#105136](https://github.com/anthropics/claude-code/issues/105136) [FEATURE] Desktop: add a keyboard shortcut to toggle the Session Rail
- [#109546](https://github.com/anthropics/claude-code/issues/109546) Desktop terminal panel doesn't answer DA1, stalling fish 10s
- [#113422](https://github.com/anthropics/claude-code/issues/113422) [BUG] Desktop silent update drops Remote Control on local Code sessions; restore pass doesn't run
- [#106110](https://github.com/anthropics/claude-code/issues/106110) [FEATURE] Desktop: navigate the Ctrl+Tab session switcher with Up/Down arrow keys
- [#97042](https://github.com/anthropics/claude-code/issues/97042) Queued prompts which are sent and queued after there are no available tokens for the current session, are deleted when the desktop app closes, even though draft (not sent) prompts survive
- [#113870](https://github.com/anthropics/claude-code/issues/113870) [FEATURE] Desktop Code tab: raise the 6-folder cap on Settings > Code > Folders (or make it configurable)
- [#110385](https://github.com/anthropics/claude-code/issues/110385) Desktop app (Windows), Code tab: "Walk through in diff" ignores a popped-out diff window and opens a docked pane
- [#97940](https://github.com/anthropics/claude-code/issues/97940) bug: desktop slash menu lists /fast twice, once as "Custom command"
- [#99491](https://github.com/anthropics/claude-code/issues/99491) [BUG] Windows desktop: Quick Entry keyboard shortcut stops working after every restart or update (startup skips it when legacyQuickEntryEnabled is false)
- [#103806](https://github.com/anthropics/claude-code/issues/103806) [BUG] Desktop renders a stale transcript when session cwd is a symlink: one session id maps to two transcript files
- [#102372](https://github.com/anthropics/claude-code/issues/102372) [BUG] Desktop file pane does not open scratchpad files when CLAUDE_CODE_TMPDIR is set
- [#113706](https://github.com/anthropics/claude-code/issues/113706) [BUG] Desktop (Linux): Remote Control sessions never show the unread dot on the viewing machine
- [#113375](https://github.com/anthropics/claude-code/issues/113375) [BUG] Desktop: local Code tab session gets the cloud execution-environment system prompt
- [#113715](https://github.com/anthropics/claude-code/issues/113715) [GitHub integration] Malformed Authorization header blocks sign-in
- [#113475](https://github.com/anthropics/claude-code/issues/113475) [FEATURE] Add keyboard shortcuts to increase/decrease reasoning effort level in Claude Desktop
- [#110455](https://github.com/anthropics/claude-code/issues/110455) [Desktop] "Claude finished a task" notifications are always passive and silent, so they never appear on screen
- [#113208](https://github.com/anthropics/claude-code/issues/113208) [BUG] Desktop app (macOS): "task complete" notifications never show a banner or play a sound — sent with passive interruption level
- [#107187](https://github.com/anthropics/claude-code/issues/107187) [BUG] Desktop app: context recovery sends /compact itself after "Prompt is too long", ignoring DISABLE_AUTO_COMPACT / autoCompactEnabled=false, with no opt-out
- [#109489](https://github.com/anthropics/claude-code/issues/109489) [BUG] Desktop app (Windows) leaks GDI objects during built-in browser downloads, crashes at ~10,000
- [#96450](https://github.com/anthropics/claude-code/issues/96450) [BUG] Windows: idle sessions spin at ~1 core after a branch switch deletes the project's .claude/ — #77983 still reproduces on 2.1.280
- [#112170](https://github.com/anthropics/claude-code/issues/112170) [BUG] Desktop: change_directory's move is dropped when a Stop hook runs longer than about 6 seconds
- [#111426](https://github.com/anthropics/claude-code/issues/111426) [BUG] Desktop Code tab: bind_pr refuses GitLab MRs on repos in subgroups ("not a repository this session works in")
- [#113133](https://github.com/anthropics/claude-code/issues/113133) Hidden <widget_context_hint> shows in the message bubble and is passed as command arguments when a message is a slash command
- [#113131](https://github.com/anthropics/claude-code/issues/113131) [Desktop] Hidden <widget_context_hint> shows in the message bubble and is passed as command arguments for slash commands
- [#106919](https://github.com/anthropics/claude-code/issues/106919) [Desktop] /goal clear sets a new goal instead of clearing it when a widget is open (widget_context_hint appended to command args)
- [#108686](https://github.com/anthropics/claude-code/issues/108686) [BUG] Desktop (Code tab): can't rewind to the first prompt after /compact

### OpenAI Codex (`openai/codex`)

**Stars:** 137,303 · **Open issues:** 29,487 · **Last push:** <1h ago

On December 4, 2026, the OpenAI Codex ecosystem saw the release of rust-v0.174.0, which introduced the ability to start and resume cloud chats using `codex --cloud` along with enhanced environment management in the terminal. Additionally, multiple alpha releases from rust-v0.176.0 to rust-v0.175.0-alpha.25 were made available. Notably, merged pull requests included enhancements for remote environment outage reporting, improved TUI paste detection, and preserving live replies during thread switches. A significant new issue reported that the selected model is at capacity, prompting users to try different models, indicating potential demand challenges.

#### 🚀 New Releases
- [rust-v0.174.0](https://github.com/openai/codex/releases/tag/rust-v0.174.0) 0.174.0
- [rust-v0.176.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.5) 0.176.0-alpha.5
- [rust-v0.176.0-alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.4) 0.176.0-alpha.4
- [rust-v0.176.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.3) 0.176.0-alpha.3
- [rust-v0.176.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.2) 0.176.0-alpha.2
- [rust-v0.176.0-alpha.1](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.1) 0.176.0-alpha.1
- [rust-v0.175.0-alpha.28](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.28) 0.175.0-alpha.28
- [rust-v0.175.0-alpha.27](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.27) 0.175.0-alpha.27
- [rust-v0.175.0-alpha.26](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.26) 0.175.0-alpha.26
- [rust-v0.175.0-alpha.25](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.25) 0.175.0-alpha.25

#### ✅ Merged PRs
- [#65680](https://github.com/openai/codex/pull/65680) Add names-only hints for deferred tool namespaces
- [#65679](https://github.com/openai/codex/pull/65679) Report remote environment outages to the model
- [#65667](https://github.com/openai/codex/pull/65667) Preview the first typed character during TUI paste detection
- [#65665](https://github.com/openai/codex/pull/65665) Release unused startup sessions after switching tasks
- [#65662](https://github.com/openai/codex/pull/65662) Use a single query for thread history search candidates
- [#65659](https://github.com/openai/codex/pull/65659) Find and restore archived tasks in Agent Center
- [#65651](https://github.com/openai/codex/pull/65651) Hide plugin and connector install tools in `codex exec`
- [#65650](https://github.com/openai/codex/pull/65650) Reject `--output-schema` in `codex exec review`
- [#65646](https://github.com/openai/codex/pull/65646) Keep live replies streaming when switching threads in the TUI
- [#65644](https://github.com/openai/codex/pull/65644) Match Guardian v3 evidence routes by source ID
- [#65630](https://github.com/openai/codex/pull/65630) Retain Guardian housekeeper history as complete batches
- [#65610](https://github.com/openai/codex/pull/65610) Recover from route count mismatches in Guardian v3 housekeeping
- [#65609](https://github.com/openai/codex/pull/65609) Enforce `allow_local` when initializing Codex sessions
- [#65608](https://github.com/openai/codex/pull/65608) Add outbound MCP request hooks for extension servers
- [#65607](https://github.com/openai/codex/pull/65607) Honor workspace permissions for TUI pull request lookups
- [#65606](https://github.com/openai/codex/pull/65606) Preserve agent message phases in `codex exec --json`
- [#65604](https://github.com/openai/codex/pull/65604) Fail early when codex exec needs OpenAI credentials
- [#65601](https://github.com/openai/codex/pull/65601) Reduce oversized legacy notify payloads on Windows
- [#65600](https://github.com/openai/codex/pull/65600) Preserve integer precision in MCP elicitation forms
- [#65599](https://github.com/openai/codex/pull/65599) Refresh skill lists when effective plugins change
- [#65597](https://github.com/openai/codex/pull/65597) Preserve JSON Schema constraints in Code Mode signatures
- [#65596](https://github.com/openai/codex/pull/65596) Parse each app-server stdio message only once
- [#65592](https://github.com/openai/codex/pull/65592) Extract model lookup and reasoning effort validation into protocol
- [#65591](https://github.com/openai/codex/pull/65591) Show clearer file preview messages in the TUI sidebar
- [#65590](https://github.com/openai/codex/pull/65590) Drain pending mouse reports on exit when startup DA1 times out
- [#65589](https://github.com/openai/codex/pull/65589) Allow image edits to use references from multiple environments
- [#65588](https://github.com/openai/codex/pull/65588) Derive `Clone` for critical path analytics event parameters
- [#65586](https://github.com/openai/codex/pull/65586) Support non-interactive Cloud runs in `codex exec`
- [#65585](https://github.com/openai/codex/pull/65585) Ignore late interrupts in the Guardian V2 WebSocket mock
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

#### 🐛 New Issues
- [#65639](https://github.com/openai/codex/issues/65639) Selected model is at capacity. Please try a different model. `bug` `rate-limits` `app` `performance` 💬7
- [#65568](https://github.com/openai/codex/issues/65568) communication between dot, codex and chat. 2 way. `enhancement` `app` `subagent` `app-server` 💬3
- [#65677](https://github.com/openai/codex/issues/65677) [Linux Desktop 26.1123.101703] Reproducible SIGILL (exit 132) prevented by explicitly setting CODEX_SQLITE_HOME `bug` `app` `app-server` 💬2
- [#65681](https://github.com/openai/codex/issues/65681) New chat beside Recents can inherit the active project in Codex desktop `bug` `app` `session` 💬1
- [#65670](https://github.com/openai/codex/issues/65670) Windows Defender detects Codex-generated PowerShell command as Trojan:Win32/RegPersis.B!MTB `bug` `windows-os` `tool-calls` `app` 💬1
- [#65617](https://github.com/openai/codex/issues/65617) You updated my bios without knowing its consequences `bug` `model-behavior` `CLI` 💬1
- [#65673](https://github.com/openai/codex/issues/65673) Repeated cybersecurity false positives during normal software development with GPT-6.2 Sol `bug` `windows-os` `CLI` `safety-check` 💬1
- [#65530](https://github.com/openai/codex/issues/65530) Opening Settings with Azure provider triggers rapid cloud authentication retries and UI lag `bug` `auth` `azure` `app` 💬1
- [#65668](https://github.com/openai/codex/issues/65668) [Windows][Work] New project chats lose local workflow continuity: folder selection, file actions, and project tools `bug` `windows-os` `tool-calls` `app` 💬1
- [#65678](https://github.com/openai/codex/issues/65678) Codex fails to manage and terminate spawned Node.js processes, causing excessive memory consumption `bug` `app` `performance`
- [#65676](https://github.com/openai/codex/issues/65676) codex exec --json / SDK: file_change events lose the destination of apply_patch file moves `bug` `exec` `CLI` `app-server`
- [#65675](https://github.com/openai/codex/issues/65675) [Linux desktop] Pinyin letters intermittently split between the chat composer and candidate window with no clear trigger `bug` `app`
- [#65674](https://github.com/openai/codex/issues/65674) [macOS][In-app browser] 1688 product and messaging origins blocked by site-safety gate `bug` `app` `browser`
- [#65672](https://github.com/openai/codex/issues/65672) Windows Chrome extension: full-page screenshot repeatedly times out while DOM and viewport captures work `bug` `windows-os` `tool-calls` `app`
- [#65671](https://github.com/openai/codex/issues/65671) [macOS] Python language server downloaded despite dependency installation being disabled `bug` `app` `config`
- [#65669](https://github.com/openai/codex/issues/65669) App-server: thread/search misses text saved with JSON Unicode escapes `bug` `CLI` `app-server`

#### 🔒 Closed Issues
- [#65530](https://github.com/openai/codex/issues/65530) Opening Settings with Azure provider triggers rapid cloud authentication retries and UI lag

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,586 · **Open issues:** 792 · **Last push:** <1h ago

On December 4, 2026, Gemini CLI released version v0.73.0-nightly.20261204.gd2d10b90a, which includes various updates since the previous nightly version. A significant merge was made with PR #30598, which cherry-picked changes from the previous patch version to create v0.73.0-preview.3, ensuring continuity and improvements in the earlier release. No new issues were reported in the last 24 hours, indicating a steady state for the project. Overall, the day focused on refining releases without any major disruptions.

#### 🚀 New Releases
- [v0.73.0-nightly.20261204.gd2d10b90a](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261204.gd2d10b90a) Release v0.73.0-nightly.20261204.gd2d10b90a

#### ✅ Merged PRs
- [#30598](https://github.com/google-gemini/gemini-cli/pull/30598) fix(patch): cherry-pick d2d10b9 to release/v0.73.0-preview.2-pr-30415 to patch version v0.73.0-preview.2 and create version 0.73.0-preview.3

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,504 · **Open issues:** 2,195 · **Last push:** 10h ago

On December 4, 2026, GitHub Copilot CLI released version 1.0.121-2, which fixed the issue of follow-up questions failing to display with uppercase field types and improved user experience by showing rate-limit reset times in local time zones. This version also ensured that background sub-agents remain available after a restart and maintained connectivity for MCP servers during list-change subscription recs. In addition, version 1.0.121-1 introduced a new `transparentBackground` setting and immediate reporting for sandbox startup failures, while version 1.0.121-0 allowed the installation of marketplace plugins from HTTPS ZIP archives with SHA-256 verification. Notably, several new issues emerged, including #5674, which addresses a failure in OAuth discovery when using an API gateway that requires a key header, highlighting ongoing challenges in managing integration.

#### 🚀 New Releases
- [v1.0.121-2](https://github.com/github/copilot-cli/releases/tag/v1.0.121-2) 1.0.121-2
- [v1.0.121-1](https://github.com/github/copilot-cli/releases/tag/v1.0.121-1) 1.0.121-1
- [v1.0.121-0](https://github.com/github/copilot-cli/releases/tag/v1.0.121-0) 1.0.121-0
- [v1.0.120](https://github.com/github/copilot-cli/releases/tag/v1.0.120) 1.0.120

#### 🐛 New Issues
- [#5674](https://github.com/github/copilot-cli/issues/5674) MCP OAuth discovery ignores the server's configured headers (fails behind an API gateway that requires a key header) `triage`
- [#5673](https://github.com/github/copilot-cli/issues/5673) Session wedged after model retirement: model_switch compaction runs on the retired model and fails with 400 model_not_supported 💬1
- [#5667](https://github.com/github/copilot-cli/issues/5667) . `triage` `invalid` 💬1
- [#5672](https://github.com/github/copilot-cli/issues/5672) Still reproduces in 1.0.120: memory spike / `auth_change` telemetry-consent loop when opening an AHP-hosted session (follow-up to #5577) `triage`
- [#5671](https://github.com/github/copilot-cli/issues/5671) `showReasoning` / Ctrl+T no longer expands finished reasoning; thoughts can't be shown without expanding every tool call `area:configuration` `area:terminal-rendering`
- [#5670](https://github.com/github/copilot-cli/issues/5670) Built-in edit schema omits required old_str and new_str arguments `area:tools`
- [#5669](https://github.com/github/copilot-cli/issues/5669) Feature request: setting to raise the 50 image per session limit (for example to 500) `area:context-memory` `area:configuration`
- [#5668](https://github.com/github/copilot-cli/issues/5668) Download the Copilot Desktop App
- [#5666](https://github.com/github/copilot-cli/issues/5666) Restore option to show full, persistent reasoning output (not a 2-line rolling summary) `area:terminal-rendering`
- [#5665](https://github.com/github/copilot-cli/issues/5665) Recurring /every schedule silently misses trigger despite active session on macOS `area:sessions`
- [#5664](https://github.com/github/copilot-cli/issues/5664) Final answer hidden: Opus 5.5 `narration` block shown as reasoning, and since 1.0.118 task_complete summary no longer repeats it `area:agents` `area:models`

#### 🔒 Closed Issues
- [#5577](https://github.com/github/copilot-cli/issues/5577) v1.0.115 remote CLI session switch hangs with reported memory leak and an auth-change log storm
- [#4805](https://github.com/github/copilot-cli/issues/4805) Sessions become unrevivable: a stale `inuse.<pid>.lock` from a crashed host is never reclaimed on open
- [#2129](https://github.com/github/copilot-cli/issues/2129) Loop / Scheduled commands to allow long-running tasks
- [#5673](https://github.com/github/copilot-cli/issues/5673) Session wedged after model retirement: model_switch compaction runs on the retired model and fails with 400 model_not_supported
- [#5667](https://github.com/github/copilot-cli/issues/5667) .
- [#5632](https://github.com/github/copilot-cli/issues/5632) Google Workspace MCP: no way to provide a confidential OAuth client secret ("client_secret is missing" after #4606 fix)

### OpenCode (`anomalyco/opencode`)

**Stars:** 230,978 · **Open issues:** 4,156 · **Last push:** <1h ago

There were no new releases today for OpenCode, but the development team made significant progress with 17 merged pull requests. Notable updates included enhancements to the AI functionalities, such as the introduction of the OpenCode provider for every API format (#68233) and a new cancel tool for background tasks (#68207). Additionally, fixes were made to improve the user experience, including keeping focused question answers on Ctrl+Enter (#68026) and maintaining server model order in various settings (#68247). Among the new issues, a particularly noteworthy entry (#68216) reported that the TUI's take-back and staged undo features could irreversibly commit a revert, highlighting a potential risk that needs addressing.

#### ✅ Merged PRs
- [#68240](https://github.com/anomalyco/opencode/pull/68240) fix(tui): open the composer on running subagents first
- [#68248](https://github.com/anomalyco/opencode/pull/68248) fix(cli-rs): keep a toggled group's header on its line
- [#68247](https://github.com/anomalyco/opencode/pull/68247) fix(cli-rs): keep the server's model order in the mini picker and ACP
- [#68246](https://github.com/anomalyco/opencode/pull/68246) fix(cli-rs): keep vertical tabs vertical at every width
- [#68245](https://github.com/anomalyco/opencode/pull/68245) fix(cli-rs): keep idle tabs still when the rail opens
- [#68249](https://github.com/anomalyco/opencode/pull/68249) test(cli-rs): wait for the app's tasks before recording a twin step
- [#68244](https://github.com/anomalyco/opencode/pull/68244) fix(cli-rs): keep server order for tied model search results
- [#68026](https://github.com/anomalyco/opencode/pull/68026) fix(app): keep focused question answers on Ctrl+Enter
- [#68239](https://github.com/anomalyco/opencode/pull/68239) fix(ai): accept hosted tools in ai.loop types
- [#68233](https://github.com/anomalyco/opencode/pull/68233) feat(ai): OpenCode provider for every API format
- [#68232](https://github.com/anomalyco/opencode/pull/68232) fix(ai): end schema loops with the answer when sibling tools run in the same step
- [#68207](https://github.com/anomalyco/opencode/pull/68207) feat(core): add a cancel tool for background work
- [#68228](https://github.com/anomalyco/opencode/pull/68228) fix(core): keep MCP skills of servers with / in their name, and resolve unlisted skill attachments
- [#68230](https://github.com/anomalyco/opencode/pull/68230) fix(ai): linear tool-argument streaming and complete loop tool answers
- [#68229](https://github.com/anomalyco/opencode/pull/68229) fix(ai): keep automatic cache placements for omitted cache keys
- [#68213](https://github.com/anomalyco/opencode/pull/68213) fix(cli-rs): port redo prompt clear, mid-stream text, interrupt disarm and WSL paths
- [#68225](https://github.com/anomalyco/opencode/pull/68225) refactor(ai): name the Gemini API generate-content
- [#68212](https://github.com/anomalyco/opencode/pull/68212) feat(ai): provider kind accessors, hide media routes, promote speech and transcription
- [#68210](https://github.com/anomalyco/opencode/pull/68210) feat(ai): report every modality's usage on one Usage type
- [#68067](https://github.com/anomalyco/opencode/pull/68067) fix(core): keep MCP skills listed while their server is down
- [#68209](https://github.com/anomalyco/opencode/pull/68209) feat(ai): one job shape for image, video and transcription
- [#67974](https://github.com/anomalyco/opencode/pull/67974) chore(cli-rs): pin psychoscript to the 0.2 integration branch
- [#68204](https://github.com/anomalyco/opencode/pull/68204) fix(codemode): allow values nested up to 256 levels
- [#68182](https://github.com/anomalyco/opencode/pull/68182) fix(ai): send thinking back exactly as the endpoint streamed it
- [#68193](https://github.com/anomalyco/opencode/pull/68193) refactor(ai): keep Api internals private, auth as data, option types from schemas
- [#68198](https://github.com/anomalyco/opencode/pull/68198) fix(cli): wait for background scripts in opencode run, and say how a backgrounded script reports back
- [#68199](https://github.com/anomalyco/opencode/pull/68199) feat(core): support local paths in machine.copy and machine.move

#### 🐛 New Issues
- [#68216](https://github.com/anomalyco/opencode/issues/68216) TUI take-back and staged undo can irreversibly commit a revert (v2.4.4) `severity:high` `type/bug` `status/repro-simulated` `area/tui` 💬5
- [#68022](https://github.com/anomalyco/opencode/issues/68022) [FEATURE]: Agent dock — persistent bot list in Desktop/Web (avatars, per-agent memory, multi-agent channels) `type/feature` `area/desktop` `version/v2` 💬3
- [#68191](https://github.com/anomalyco/opencode/issues/68191) [FEATURE]: tui: add tabs.scope "location" so the tab strip only shows session of current directory `type/feature` `area/tui` `version/v2` `platform/windows` 💬3
- [#68234](https://github.com/anomalyco/opencode/issues/68234) desktop: make attached image previews keyboard accessible `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬3
- [#68060](https://github.com/anomalyco/opencode/issues/68060) V2 drops unsigned thinking blocks for Anthropic-compatible providers, with no config to keep them `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬3
- [#68235](https://github.com/anomalyco/opencode/issues/68235) [FEATURE]: Show the scrollbar on the permission prompt's command list `type/feature` `area/desktop` `version/v2` 💬2
- [#68181](https://github.com/anomalyco/opencode/issues/68181) compaction: pre-turn auto compaction runs on opencode/big-pickle and switches the session model `type/bug` `area/core` `inference/free-tier` `version/v2` 💬2
- [#68218](https://github.com/anomalyco/opencode/issues/68218) session: text of a step with a tool call is not stored, turn ends with an empty stop `triaging` `type/bug` `area/sessions-storage` `version/v2` 💬2
- [#68215](https://github.com/anomalyco/opencode/issues/68215) [FEATURE]: acp: advertise skills as /skills:<id> so they are distinguishable from commands `type/feature` `area/ide-acp` `version/v2` `platform/macos` 💬2
- [#68220](https://github.com/anomalyco/opencode/issues/68220) desktop: identify attachments in remove button names `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#68169](https://github.com/anomalyco/opencode/issues/68169) [FEATURE]: Per-session attribution of agent commits and PRs `type/feature` `area/plugins` `version/v2` `platform/macos` 💬2
- [#68195](https://github.com/anomalyco/opencode/issues/68195) [Bug] Pasting text from Microsoft Word into the chat input inserts an image instead of text `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#68156](https://github.com/anomalyco/opencode/issues/68156) [FEATURE]: prevent risk deletion of disk data `triaging` `type/bug` `area/core` `version/v2` 💬2
- [#68143](https://github.com/anomalyco/opencode/issues/68143) service: mobile setup launchd job restarts service every ~10s, killing all active sessions `triaging` `type/bug` `area/service` `version/v2` 💬2
- [#68127](https://github.com/anomalyco/opencode/issues/68127) desktop: patch rejected despite loaded edit allow rule `triaging` `type/bug` `area/core` `version/v2` 💬2
- [#68243](https://github.com/anomalyco/opencode/issues/68243) tui: PageUp/PageDown and Home/End scroll the transcript instead of moving the cursor in the prompt `type/feature` `area/tui` `version/v2` `platform/linux` 💬1
- [#68237](https://github.com/anomalyco/opencode/issues/68237) [Bug]: Web UI: Pressing Ctrl+<key> with Caps Lock active triggers Ctrl+Shift+<key> shortcuts `type/bug` `area/web` `version/v2` `platform/windows` 💬1
- [#68226](https://github.com/anomalyco/opencode/issues/68226) [FEATURE]: in-app browser: per-origin insecure-certificate opt-in for private/lab HTTPS endpoints `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#68224](https://github.com/anomalyco/opencode/issues/68224) [FEATURE]: TUI plugin API for inline composer diagnostics `type/feature` `area/plugins` `version/v2` 💬1
- [#68223](https://github.com/anomalyco/opencode/issues/68223) [FEATURE]: acp: delegate file edits and shell commands to client fs/terminal capabilities `type/feature` `area/ide-acp` `version/v2` `platform/macos` 💬1
- [#68221](https://github.com/anomalyco/opencode/issues/68221) [FEATURE]: Hold phone push notifications while I'm active on my computer `type/feature` `area/core` `version/v2` `platform/linux` 💬1
- [#68214](https://github.com/anomalyco/opencode/issues/68214) config: `agents.<id>.permission` ignored in `opencode run --auto` (deprecated `agent.<id>` key works) `type/bug` `area/core` `version/v2` `platform/windows` 💬1
- [#68211](https://github.com/anomalyco/opencode/issues/68211) [FEATURE]: acp: model labels truncate the model name — use compact provider names and add metadata descriptions `type/feature` `area/ide-acp` `version/v2` `platform/macos` 💬1
- [#68208](https://github.com/anomalyco/opencode/issues/68208) claude-agent: tool calls aren't streamed, so edit/write cards appear only after the full input is generated `type/feature` `area/providers` `version/v2` `platform/macos` 💬1
- [#68206](https://github.com/anomalyco/opencode/issues/68206) Sidebar width `triaging` `type/bug` `area/desktop` 💬1
- [#68202](https://github.com/anomalyco/opencode/issues/68202) Desktop v2: allow disabling recurring update checks on restricted networks `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#68201](https://github.com/anomalyco/opencode/issues/68201) [Bug] Mermaid display bug in TUI `triaging` `type/bug` `area/tui` 💬1
- [#68200](https://github.com/anomalyco/opencode/issues/68200) desktop: renderer process gone (exitCode -36861) during GPU TDR on Windows `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#68196](https://github.com/anomalyco/opencode/issues/68196) [FEATURE]: Expose resolved move paths and post-format identity to V2 tool hooks `type/feature` `area/plugins` `version/v2` 💬1
- [#68194](https://github.com/anomalyco/opencode/issues/68194) Responses: DataInspectionFailed is classified as retryable 500, causing repeated blocked requests `type/bug` `area/providers` `version/v1` `platform/linux` 💬1
- [#68187](https://github.com/anomalyco/opencode/issues/68187) Feedback: When the agent edits a markdown file, it forces it to switch to preview mode when I was on code mode. `type/feature` `area/desktop` `version/v2` 💬1
- [#68179](https://github.com/anomalyco/opencode/issues/68179) desktop: console workspace is parsed out of provider names 💬1
- [#68178](https://github.com/anomalyco/opencode/issues/68178) 新增文件时，文件树中不会立即显示，需要切换会话后才会显示 `type/bug` 💬1

#### 🔒 Closed Issues
- [#68060](https://github.com/anomalyco/opencode/issues/68060) V2 drops unsigned thinking blocks for Anthropic-compatible providers, with no config to keep them
- [#68181](https://github.com/anomalyco/opencode/issues/68181) compaction: pre-turn auto compaction runs on opencode/big-pickle and switches the session model
- [#68169](https://github.com/anomalyco/opencode/issues/68169) [FEATURE]: Per-session attribution of agent commits and PRs
- [#68156](https://github.com/anomalyco/opencode/issues/68156) [FEATURE]: prevent risk deletion of disk data
- [#68143](https://github.com/anomalyco/opencode/issues/68143) service: mobile setup launchd job restarts service every ~10s, killing all active sessions
- [#68127](https://github.com/anomalyco/opencode/issues/68127) desktop: patch rejected despite loaded edit allow rule
- [#60150](https://github.com/anomalyco/opencode/issues/60150) ai: LLM.generate keeps a partial parse of the tool input on every tool-input-delta (heap OOM on long tool calls)
- [#68214](https://github.com/anomalyco/opencode/issues/68214) config: `agents.<id>.permission` ignored in `opencode run --auto` (deprecated `agent.<id>` key works)
- [#68194](https://github.com/anomalyco/opencode/issues/68194) Responses: DataInspectionFailed is classified as retryable 500, causing repeated blocked requests
- [#68179](https://github.com/anomalyco/opencode/issues/68179) desktop: console workspace is parsed out of provider names
- [#68178](https://github.com/anomalyco/opencode/issues/68178) 新增文件时，文件树中不会立即显示，需要切换会话后才会显示

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,114 · **Open issues:** 2,641 · **Last push:** <1h ago

On December 4, 2026, Qwen Code released version v0.29.4, which introduces support for native TLS and optional mutual TLS with named SSL bundles in the Managed Agent's internal listener, along with in-place certificate rotation. The release also includes an enhancement to the Web Shell that provides opt-in task suggestions for trusted workspaces. Additionally, the nightly release v0.29.4-nightly.20261204.dc0f3308 featured an update marking the Rust session scanner design as implemented and addressed a fix to stop activation lease renewal on Hosted Harness work-poll stalls. Among the merged pull requests, several performance improvements were made in the managed-agent, including reducing redundant SQL locks and moving OSS I/O off DB locks. A significant new issue reported is that the main CI system has failed due to red test results, blocking automated review and approval processes across the repository.

#### 🚀 New Releases
- [v0.29.4](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.4) Release v0.29.4
- [v0.29.4-nightly.20261204.dc0f3308](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.4-nightly.20261204.dc0f3308) Release v0.29.4-nightly.20261204.dc0f3308
- [sdk-typescript-v0.1.45](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.45) SDK TypeScript Release v0.1.45
- [sdk-typescript-v0.1.44](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.44) SDK TypeScript Release v0.1.44

#### ✅ Merged PRs
- [#19168](https://github.com/QwenLM/qwen-code/pull/19168) fix(managed-agent): bound extension source import by caller deadline
- [#18155](https://github.com/QwenLM/qwen-code/pull/18155) feat(managed-agent): confine selected Hosted Workspace Shell
- [#18084](https://github.com/QwenLM/qwen-code/pull/18084) chore(scripts): stop generating unused core git-commit.ts
- [#19128](https://github.com/QwenLM/qwen-code/pull/19128) fix: unblock main's unit lanes (duplicate Hosted shard entry, stale Code Mode exposure test)
- [#19154](https://github.com/QwenLM/qwen-code/pull/19154) ci: restore PR lifecycle automation under the Actions event policy
- [#19102](https://github.com/QwenLM/qwen-code/pull/19102) perf(managed-agent): reduce redundant SQL locks and Java pinning (batch 1)
- [#19103](https://github.com/QwenLM/qwen-code/pull/19103) perf(managed-agent): move OSS I/O off DB locks and cut publication/GC contention (batch 2)
- [#19112](https://github.com/QwenLM/qwen-code/pull/19112) fix(managed-agent-server): preserve extension package upload 413/5xx status
- [#19104](https://github.com/QwenLM/qwen-code/pull/19104) perf(managed-agent): downgrade read locks to FOR SHARE, defer stream locks, and convert CAS paths (batch 3)
- [#19117](https://github.com/QwenLM/qwen-code/pull/19117) docs(design): mark Rust session scanner design as implemented
- [#19111](https://github.com/QwenLM/qwen-code/pull/19111) docs(design): record the overload diagnostics merge commit and its tracking issue
- [#19106](https://github.com/QwenLM/qwen-code/pull/19106) feat(core): register autofix_pr tool on demand when bundled autofix-pr skill activates
- [#18470](https://github.com/QwenLM/qwen-code/pull/18470) fix(ci): isolate fork review model credentials
- [#19027](https://github.com/QwenLM/qwen-code/pull/19027) chore(repo): add TypeScript production file-size ratchet
- [#19026](https://github.com/QwenLM/qwen-code/pull/19026) chore(cli): remove dead files and enforce eslint allowlist freshness
- [#19148](https://github.com/QwenLM/qwen-code/pull/19148) fix(core): preserve read metadata for normalized empty results (#19036)

#### 🐛 New Issues
- [#19126](https://github.com/QwenLM/qwen-code/issues/19126) Main CI failed: Qwen Code CI — scripts/tests/check-failsafe-reports.test.js > … > selects and verifies each whole class assigned to workspace (+11 more) `status/needs-triage` `type/bug` 💬12
- [#19118](https://github.com/QwenLM/qwen-code/issues/19118) main CI red: live-journal-recovery E2E throws requestAnimationFrame is not defined (JSDOM lacks pretendToBeVisual) `priority/P0` `type/bug` `scope/testing` `scope/ci-cd` 💬4
- [#19110](https://github.com/QwenLM/qwen-code/issues/19110) Overload diagnostics: 7 deferred review items re-verified on main (arbitration, Arabic bidi, copy guards, two unasserted arms) `priority/P2` `type/bug` `category/ui` `scope/web-shell` 💬4
- [#19129](https://github.com/QwenLM/qwen-code/issues/19129) feat(telemetry): log the likely cause when cached input tokens drop 💬4
- [#19116](https://github.com/QwenLM/qwen-code/issues/19116) fix(core,serve): follow-up hardening for Rust session scanner timeout cooldown, postinstall execFileSync, and async cache reverify `category/core` `category/performance` `category/security` `scope/session-management` 💬3
- [#19131](https://github.com/QwenLM/qwen-code/issues/19131) ci: every pull_request_target workflow fails at startup repo-wide, blocking all automated review and approval `priority/P1` `status/needs-triage` `status/blocked` `type/bug` 💬3
- [#19113](https://github.com/QwenLM/qwen-code/issues/19113) bug(managed-agent): Closing one LOCAL Session can block another Session from warming in the same Workspace `priority/P2` `type/bug` `category/core` `scope/session-management` 💬3
- [#19108](https://github.com/QwenLM/qwen-code/issues/19108) Managed Agent reports extension upload HTTP 413 as invalid runtime attestation `priority/P2` `type/bug` `managed-agent-server` 💬3
- [#19180](https://github.com/QwenLM/qwen-code/issues/19180) Web Shell: Channel configuration dialog shows two vertical scrollbars `priority/P2` `type/bug` `category/ui` `scope/components` 💬2
- [#19175](https://github.com/QwenLM/qwen-code/issues/19175) Managed extension shells cannot receive approved host endpoint configuration `priority/P2` `type/bug` `category/platform` `scope/extensions` 💬2
- [#19166](https://github.com/QwenLM/qwen-code/issues/19166) Managed Agent extension source import ignores the caller's deadline during Harness preparation `priority/P2` `type/bug` `scope/latency` 💬2
- [#19157](https://github.com/QwenLM/qwen-code/issues/19157) Support Skill allowedTools in Managed Agent `priority/P2` `type/feature-request` `category/integration` `scope/extensions` 💬2
- [#19135](https://github.com/QwenLM/qwen-code/issues/19135) Release Failed for v0.29.3-nightly.20261203.b9c6eee4 on 2026-12-03 `type/bug` `status/ready-for-agent` `autofix/approved` 💬2
- [#19162](https://github.com/QwenLM/qwen-code/issues/19162) ACP session/new only advertises the current model despite a populated provider catalog `priority/P2` `type/bug` `category/core` `scope/model-switching` 💬2
- [#19161](https://github.com/QwenLM/qwen-code/issues/19161) ci: follow-up tightening for PR #19091 workflow concurrency and landlock path assertions `priority/P3` `type/feature-request` `category/development` `scope/ci-cd` 💬2
- [#19160](https://github.com/QwenLM/qwen-code/issues/19160) ci(review): follow-ups for fork review credential isolation (#18470) `status/needs-triage` `type/feature-request` 💬2
- [#19159](https://github.com/QwenLM/qwen-code/issues/19159) perf(ci): Lint & Static follow-ups from #18991 (helper tests, Prettier/oxfmt, shellcheck, incremental test) `type/feature-request` `category/performance` `scope/ci-cd` `type/enhancement` 💬2
- [#19165](https://github.com/QwenLM/qwen-code/issues/19165) Support approvalMode for Managed Agent extension subagents `type/feature-request` `category/core` `scope/extensions` `managed-agent-server` 💬2
- [#19164](https://github.com/QwenLM/qwen-code/issues/19164) Support daemon MCP server options in Managed Agent extensions `priority/P2` `type/feature-request` `category/integration` `scope/mcp` 💬2
- [#19141](https://github.com/QwenLM/qwen-code/issues/19141) feat(web-shell): let embedding hosts choose which channel setup entries to show `priority/P3` `type/feature-request` `category/ui` `scope/web-shell` 💬2
- [#19127](https://github.com/QwenLM/qwen-code/issues/19127) Release Failed for v0.29.4 on 2026-12-03 `type/bug` 💬2
- [#19114](https://github.com/QwenLM/qwen-code/issues/19114) bug(managed-agent): Writer lease keeps renewing after a Hosted Harness work-poll stall `priority/P2` `type/bug` `category/core` `scope/session-management` 💬2
- [#19151](https://github.com/QwenLM/qwen-code/issues/19151) ECS runner fleet is stale: the qwen update failed `type/bug` `scope/ci-cd` 💬1
- [#19137](https://github.com/QwenLM/qwen-code/issues/19137) Main CI failed: Qwen Code CI — scripts/tests/ts-file-size-ratchet.test.js > … > keeps production TS/TSX files within their size ratchet (+1 more) `status/needs-triage` `type/bug` 💬1

#### 🔒 Closed Issues
- [#18252](https://github.com/QwenLM/qwen-code/issues/18252) Main CI failed: E2E Tests — cli/cron-tools.test.ts > … > should have cron tools registered by default (+73 more)
- [#19056](https://github.com/QwenLM/qwen-code/issues/19056) Main CI failed: E2E Tests — cli/qwen-serve-web-shell-live-journal-recovery.test.ts > … > repairs once after terminal without another mode…
- [#18288](https://github.com/QwenLM/qwen-code/issues/18288) Main CI failed: Managed Agent gate — no test identified (latest: 2026-12-03)
- [#15499](https://github.com/QwenLM/qwen-code/issues/15499) release: managed runtime v0.26.1 stops at immutable-publication preflight
- [#19126](https://github.com/QwenLM/qwen-code/issues/19126) Main CI failed: Qwen Code CI — scripts/tests/check-failsafe-reports.test.js > … > selects and verifies each whole class assigned to workspace (+11 more)
- [#19075](https://github.com/QwenLM/qwen-code/issues/19075) perf(managed-agent): Audit and reduce unnecessary SQL and Java locks in managed-agent-server
- [#19036](https://github.com/QwenLM/qwen-code/issues/19036) Code Mode: read_file marks a zero-byte file as truncated and drops its line count
- [#19113](https://github.com/QwenLM/qwen-code/issues/19113) bug(managed-agent): Closing one LOCAL Session can block another Session from warming in the same Workspace
- [#19108](https://github.com/QwenLM/qwen-code/issues/19108) Managed Agent reports extension upload HTTP 413 as invalid runtime attestation
- [#19166](https://github.com/QwenLM/qwen-code/issues/19166) Managed Agent extension source import ignores the caller's deadline during Harness preparation
- [#19135](https://github.com/QwenLM/qwen-code/issues/19135) Release Failed for v0.29.3-nightly.20261203.b9c6eee4 on 2026-12-03
- [#19141](https://github.com/QwenLM/qwen-code/issues/19141) feat(web-shell): let embedding hosts choose which channel setup entries to show
- [#19127](https://github.com/QwenLM/qwen-code/issues/19127) Release Failed for v0.29.4 on 2026-12-03
- [#19114](https://github.com/QwenLM/qwen-code/issues/19114) bug(managed-agent): Writer lease keeps renewing after a Hosted Harness work-poll stall
- [#19003](https://github.com/QwenLM/qwen-code/issues/19003) Release Failed for v0.29.3-preview.0 on 2026-12-02
- [#18569](https://github.com/QwenLM/qwen-code/issues/18569) Release Failed for v0.28.7-nightly.20261127.cc652838 on 2026-11-27
- [#19137](https://github.com/QwenLM/qwen-code/issues/19137) Main CI failed: Qwen Code CI — scripts/tests/ts-file-size-ratchet.test.js > … > keeps production TS/TSX files within their size ratchet (+1 more)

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

**Stars:** 395,636 · **Open issues:** 9,774 · **Last push:** <1h ago

On December 4, 2026, OpenClaw released version 2026.12.2, which included 108 commits and introduced updates to various features. Among the key changes were fixes for issues related to workspace-only sessions, gateway update rollbacks, and video options for fal MiniMax Live and HeyGen. Notable merged pull requests addressed stability in test environments and ensured that outbound provider downloads were safeguarded, while also improving the handling of shared contexts in messaging. However, the day was marked by several critical bugs, including a reported failure of Control-UI initiated updates that resulted in no available Git release for npm installs, which has drawn significant attention from the community.

#### 🚀 New Releases
- [v2026.12.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2) openclaw 2026.12.2

#### ✅ Merged PRs
- [#212199](https://github.com/openclaw/openclaw/pull/212199) test(line): pass the channel runtime in the LINE question Gateway test
- [#212191](https://github.com/openclaw/openclaw/pull/212191) fix(worktrees): explain errors after a removal is recorded
- [#212089](https://github.com/openclaw/openclaw/pull/212089) fix(update): prevent another Gateway from rolling back your update
- [#212167](https://github.com/openclaw/openclaw/pull/212167) fix: let workspace-only sessions read their own durable command logs
- [#212182](https://github.com/openclaw/openclaw/pull/212182) fix: preserve provider prefixes in proxy model IDs
- [#212140](https://github.com/openclaw/openclaw/pull/212140) fix: skip unused work in model connection checks
- [#212181](https://github.com/openclaw/openclaw/pull/212181) fix: use the configured vision server for pinned Ollama image descriptions
- [#212184](https://github.com/openclaw/openclaw/pull/212184) fix(test): require a real database replacement in Session Share checks
- [#211352](https://github.com/openclaw/openclaw/pull/211352) fix: keep an acknowledged follow-up when a restart interrupts its start
- [#212179](https://github.com/openclaw/openclaw/pull/212179) fix: make the tagged reply stream regression test independent of runner speed
- [#211926](https://github.com/openclaw/openclaw/pull/211926) fix: show the supported video options for fal MiniMax Live and HeyGen
- [#212174](https://github.com/openclaw/openclaw/pull/212174) fix: stabilize the worker bootstrap receipt check on slow CI runners
- [#212176](https://github.com/openclaw/openclaw/pull/212176) fix: make the queued-child Stop regression test deterministic
- [#212119](https://github.com/openclaw/openclaw/pull/212119) fix(net): guard outbound provider downloads, web_fetch fallback and Web Push by default
- [#212168](https://github.com/openclaw/openclaw/pull/212168) fix: restore installer version checks in CI
- [#212108](https://github.com/openclaw/openclaw/pull/212108) fix: keep WhatsApp group context after /help
- [#212145](https://github.com/openclaw/openclaw/pull/212145) fix: keep child results available when a parent chat restarts
- [#212129](https://github.com/openclaw/openclaw/pull/212129) fix: show the current turn’s thinking level and fast mode in session status
- [#205265](https://github.com/openclaw/openclaw/pull/205265) fix: repair orphaned Workboard card rows with Doctor
- [#205190](https://github.com/openclaw/openclaw/pull/205190) fix(test): keep outbound recovery checks stable under host stalls
- [#189408](https://github.com/openclaw/openclaw/pull/189408) fix(bedrock): stop hidden retries before provider fallback
- [#212150](https://github.com/openclaw/openclaw/pull/212150) fix(codex): update bundled app-server to 0.174.0
- [#212154](https://github.com/openclaw/openclaw/pull/212154) fix(release): close out the pushed stable version
- [#212028](https://github.com/openclaw/openclaw/pull/212028) fix: keep the Gateway port when rerunning the shell installer
- [#212165](https://github.com/openclaw/openclaw/pull/212165) fix: keep sandbox reply attachments within their workspace
- [#212177](https://github.com/openclaw/openclaw/pull/212177) chore(i18n): refresh native locales
- [#212147](https://github.com/openclaw/openclaw/pull/212147) fix: let lint run on fresh Crabbox AWS runners
- [#212132](https://github.com/openclaw/openclaw/pull/212132) fix: read PDFs whose download link redirects to an unnamed file
- [#212042](https://github.com/openclaw/openclaw/pull/212042) fix(worktrees): let idle cleanup resume on busy Btrfs hosts
- [#211098](https://github.com/openclaw/openclaw/pull/211098) fix(gateway): retry startup probe credential resolution
- [#206990](https://github.com/openclaw/openclaw/pull/206990) fix(ci): prepare Telegram artifact mount for the suite user
- [#210993](https://github.com/openclaw/openclaw/pull/210993) fix(doctor): keep model checks working without an ambient owner
- [#204959](https://github.com/openclaw/openclaw/pull/204959) fix(release): resume accepted core npm publication without republishing
- [#204965](https://github.com/openclaw/openclaw/pull/204965) fix(test): report the runtime selected by Vitest wrappers
- [#212128](https://github.com/openclaw/openclaw/pull/212128) fix(codex): stop session-tool denies from disabling Codex native delegation
- [#212120](https://github.com/openclaw/openclaw/pull/212120) fix(browser): bind every CDP connection to its profile's policy
- [#212105](https://github.com/openclaw/openclaw/pull/212105) fix(android): clarify which alert previews reach OpenClaw
- [#212116](https://github.com/openclaw/openclaw/pull/212116) chore: use the signed Bun 1.4.5 runtime
- [#212118](https://github.com/openclaw/openclaw/pull/212118) perf(usage): sum usage.cost from SQLite report rows
- [#212152](https://github.com/openclaw/openclaw/pull/212152) fix(browser): keep the managed NO_PROXY list free of [::1] during CDP calls
- [#212092](https://github.com/openclaw/openclaw/pull/212092) fix(agents): bound a recorded tool result once, after the write hooks
- [#212141](https://github.com/openclaw/openclaw/pull/212141) fix(google): shorten the Google AI Ultra sign-in sheet
- [#212111](https://github.com/openclaw/openclaw/pull/212111) fix: keep other saved models unchanged when editing image support in setup
- [#212047](https://github.com/openclaw/openclaw/pull/212047) refactor(channels): require the host context builder in buzz, clickclack, iMessage and LINE
- [#212122](https://github.com/openclaw/openclaw/pull/212122) fix: restore the Discord live policy integration check
- [#212062](https://github.com/openclaw/openclaw/pull/212062) fix(exec): run bash when the service user has a placeholder shell
- [#212090](https://github.com/openclaw/openclaw/pull/212090) fix: set the first chat model when its listing arrives late
- [#212121](https://github.com/openclaw/openclaw/pull/212121) fix: skip the image question for versioned InternVL and GLM vision models
- [#212110](https://github.com/openclaw/openclaw/pull/212110) fix(update): restore bundled files that an old updater replaced while staging
- [#211340](https://github.com/openclaw/openclaw/pull/211340) test(gateway): reject stale readiness responders
- [#157095](https://github.com/openclaw/openclaw/pull/157095) fix: restore release code-owner review routing
- [#212104](https://github.com/openclaw/openclaw/pull/212104) fix: let forked Claude agents see the screenshot they were asked about
- [#212133](https://github.com/openclaw/openclaw/pull/212133) chore(i18n): refresh native locales
- [#212099](https://github.com/openclaw/openclaw/pull/212099) fix: let text-only agents use a separate Ollama server to view images
- [#212100](https://github.com/openclaw/openclaw/pull/212100) Revert "fix(agents): list one tool set on every session surface (#211712)"
- [#212123](https://github.com/openclaw/openclaw/pull/212123) fix(control-ui): limit simultaneous title lookups for session links
- [#212109](https://github.com/openclaw/openclaw/pull/212109) fix(release): finish the publish run red while ENEEDAUTH plugins stay unpublished
- [#207893](https://github.com/openclaw/openclaw/pull/207893) ci: announce newly merged plugins to Discord maintainers
- [#212114](https://github.com/openclaw/openclaw/pull/212114) fix: keep queued notices when a repeating reminder becomes a one-shot
- [#212072](https://github.com/openclaw/openclaw/pull/212072) fix: give commands a real terminal on paired Linux devices
- [#212081](https://github.com/openclaw/openclaw/pull/212081) fix: let long-running CLI tools finish without restarting the turn
- [#212124](https://github.com/openclaw/openclaw/pull/212124) fix(release): keep the retired extended-stable line eligible for two weeks
- [#212113](https://github.com/openclaw/openclaw/pull/212113) fix: paste plain answers after a terminal reset
- [#212046](https://github.com/openclaw/openclaw/pull/212046) fix: name X conversations after the request
- [#211941](https://github.com/openclaw/openclaw/pull/211941) fix(doctor): keep cold plugins from blocking config backup recovery
- [#212060](https://github.com/openclaw/openclaw/pull/212060) fix: keep the selected model in native subagent receipts
- [#212097](https://github.com/openclaw/openclaw/pull/212097) fix(google): Gemini Interactions turns fail with HTTP 400 after an empty tool result
- [#212074](https://github.com/openclaw/openclaw/pull/212074) fix: show the Details button even when desktop chat is busy
- [#212096](https://github.com/openclaw/openclaw/pull/212096) fix: stop setup before saving when agent data needs an upgrade
- [#211987](https://github.com/openclaw/openclaw/pull/211987) fix: confirm image support for ambiguous custom models
- [#212069](https://github.com/openclaw/openclaw/pull/212069) fix: wait for the reply preview to load in the chat test
- [#212055](https://github.com/openclaw/openclaw/pull/212055) fix: show the matching passage when an assistant searches chat history
- [#212058](https://github.com/openclaw/openclaw/pull/212058) fix: keep unrelated sidebar requests from failing the Usage tooltip check
- [#212054](https://github.com/openclaw/openclaw/pull/212054) fix: stop HTTP tool calls from registering workspace plugins twice
- [#212034](https://github.com/openclaw/openclaw/pull/212034) fix: keep a stopped Linux Gateway offline when rerunning the installer
- [#211761](https://github.com/openclaw/openclaw/pull/211761) chore(release): close out 2026.12.2 on main
- [#166852](https://github.com/openclaw/openclaw/pull/166852) fix: retain Doctor failure evidence in release validation
- [#211890](https://github.com/openclaw/openclaw/pull/211890) chore(release): update appcast for 2026.12.2
- [#207164](https://github.com/openclaw/openclaw/pull/207164) docs(release): clarify regular npm reviewer eligibility
- [#212095](https://github.com/openclaw/openclaw/pull/212095) fix(gateway): load complete large session list pages
- [#212008](https://github.com/openclaw/openclaw/pull/212008) fix: keep Python httpx child processes working under managed proxy routing
- [#212106](https://github.com/openclaw/openclaw/pull/212106) chore(ui): refresh control ui locales
- [#210858](https://github.com/openclaw/openclaw/pull/210858) fix(release): start core once 90% of accepted plugin publishes read back
- [#211320](https://github.com/openclaw/openclaw/pull/211320) fix(release): honor version-scoped recovery waivers
- [#212039](https://github.com/openclaw/openclaw/pull/212039) fix: keep the selected chat preview visible after closing Find
- [#212041](https://github.com/openclaw/openclaw/pull/212041) fix: resume archived checkout cleanup without waiting for the next hourly sweep
- [#210556](https://github.com/openclaw/openclaw/pull/210556) feat: finish Google AI Ultra sign-in from the phone apps without a paste
- [#212063](https://github.com/openclaw/openclaw/pull/212063) fix(qa): test Slack verbosity with one foreground command
- [#212066](https://github.com/openclaw/openclaw/pull/212066) fix: make room before starting a worker from a full snapshot
- [#211714](https://github.com/openclaw/openclaw/pull/211714) fix: remove the Gateway upgrade notice and keep empty Apple chat fields compact
- [#211956](https://github.com/openclaw/openclaw/pull/211956) fix: remove title labels followed by a fullwidth colon from session names
- [#212032](https://github.com/openclaw/openclaw/pull/212032) fix: keep update notices clear of task progress
- [#211986](https://github.com/openclaw/openclaw/pull/211986) fix: offer Send now while chat waits on a background command
- [#212027](https://github.com/openclaw/openclaw/pull/212027) fix(codex): keep Codex native subagents on default threads
- [#212064](https://github.com/openclaw/openclaw/pull/212064) fix: point to the saved log when durable command output is cut short
- [#212079](https://github.com/openclaw/openclaw/pull/212079) chore(i18n): refresh native locales
- [#212071](https://github.com/openclaw/openclaw/pull/212071) fix: check the tool result delivered by the bundled plugin E2E
- [#211640](https://github.com/openclaw/openclaw/pull/211640) docs: match session JSON examples to the CLI's model fields
- [#212053](https://github.com/openclaw/openclaw/pull/212053) fix(mattermost): keep command access when an authorized user clicks a button
- [#193244](https://github.com/openclaw/openclaw/pull/193244) fix(opencode): preserve healthy fallbacks after Zen model access refusals
- [#212065](https://github.com/openclaw/openclaw/pull/212065) fix: keep the Codex subscription CI test independent of startup speed
- [#211975](https://github.com/openclaw/openclaw/pull/211975) fix(agents): bound tool errors, hook results and CLI results like other long tool output
- [#211546](https://github.com/openclaw/openclaw/pull/211546) feat(usage): store report usage as SQLite rows created on first use
- [#212068](https://github.com/openclaw/openclaw/pull/212068) docs: complete the Discord thread example in the scoring guide
- [#212005](https://github.com/openclaw/openclaw/pull/212005) fix: keep empty publication commits from blocking DCO checks
- [#212050](https://github.com/openclaw/openclaw/pull/212050) fix: verify saved cold-storage settings after restart and recovery
- [#212061](https://github.com/openclaw/openclaw/pull/212061) fix: wait for archive dialog layout before checking button order in CI
- [#193127](https://github.com/openclaw/openclaw/pull/193127) fix(imap): trusted mail is rejected when authserv IDs include comments
- [#211968](https://github.com/openclaw/openclaw/pull/211968) fix: keep sessions on paired devices working behind a proxy
- [#212037](https://github.com/openclaw/openclaw/pull/212037) fix(wear): let the next message send after a stopped retry
- [#211969](https://github.com/openclaw/openclaw/pull/211969) fix(browser): match wait URLs with the plugin glob matcher
- [#210450](https://github.com/openclaw/openclaw/pull/210450) fix(qa): avoid loading session storage for onboarding coverage checks
- [#212022](https://github.com/openclaw/openclaw/pull/212022) fix(update): follow a package tree's launcher marker when reading the service release
- [#211147](https://github.com/openclaw/openclaw/pull/211147) feat(ios): open PR links in the PR sheet, choose OpenClaw or GitHub, filter PR pills
- [#210577](https://github.com/openclaw/openclaw/pull/210577) fix: wait for the selected chat in the standalone UI test
- [#211514](https://github.com/openclaw/openclaw/pull/211514) fix: preserve interrupted Ollama replies
- [#212038](https://github.com/openclaw/openclaw/pull/212038) fix(worktrees): remove temporary packs left by failed managed fetches
- [#212012](https://github.com/openclaw/openclaw/pull/212012) fix: keep Gateway connections working after an incomplete certificate renewal
- [#194228](https://github.com/openclaw/openclaw/pull/194228) docs(ollama): clarify compatible context configuration
- [#211998](https://github.com/openclaw/openclaw/pull/211998) refactor(channels): require the host context builder in Discord and Slack
- [#212000](https://github.com/openclaw/openclaw/pull/212000) fix: send Ollama image descriptions to the configured vision server
- [#211760](https://github.com/openclaw/openclaw/pull/211760) fix: keep bundled dependencies intact when npm stages an update
- [#212030](https://github.com/openclaw/openclaw/pull/212030) fix: keep queued notices with reminders when their interval changes
- [#211928](https://github.com/openclaw/openclaw/pull/211928) fix: let agents start repo-backed sessions on a paired device or cloud worker
- [#211990](https://github.com/openclaw/openclaw/pull/211990) test: show a configured provider name in Models, the picker and a failed reply
- [#211222](https://github.com/openclaw/openclaw/pull/211222) fix(ios): check the lifetime of a shared chat subscription in CI
- [#211024](https://github.com/openclaw/openclaw/pull/211024) docs: add 2026.12.2 patch release notes
- [#211999](https://github.com/openclaw/openclaw/pull/211999) fix(agents): label summarizer provider failures by provider status
- [#211973](https://github.com/openclaw/openclaw/pull/211973) fix: preload LM Studio models for local inference
- [#211972](https://github.com/openclaw/openclaw/pull/211972) fix: honor the selected agent's embedding configuration
- [#212009](https://github.com/openclaw/openclaw/pull/212009) fix: return readable text instead of raw PDF and Office file bytes
- [#211983](https://github.com/openclaw/openclaw/pull/211983) fix: open search results from earlier transcripts of the same chat
- [#211712](https://github.com/openclaw/openclaw/pull/211712) fix(agents): list one tool set on every session surface
- [#212001](https://github.com/openclaw/openclaw/pull/212001) fix: stop the Gateway cleanly on terminal hangup
- [#211819](https://github.com/openclaw/openclaw/pull/211819) docs: clarify when context overflow can switch models
- [#212002](https://github.com/openclaw/openclaw/pull/212002) fix: show the task title in Processes
- [#212018](https://github.com/openclaw/openclaw/pull/212018) chore(ui): refresh control ui locales
- [#212011](https://github.com/openclaw/openclaw/pull/212011) docs(agents): clarify admission and access-loss Stop
- [#211669](https://github.com/openclaw/openclaw/pull/211669) fix: let invited guests move a conversation into a project their role can use
- [#212004](https://github.com/openclaw/openclaw/pull/212004) chore(ui): refresh control ui locales
- [#211950](https://github.com/openclaw/openclaw/pull/211950) fix(ci): compare the Periphery reports that iOS and macOS actually uploaded
- [#211923](https://github.com/openclaw/openclaw/pull/211923) fix: open the desktop attached to the current chat
- [#204788](https://github.com/openclaw/openclaw/pull/204788) fix(sqlite): retain raced admission descriptors until owner retirement
- [#211976](https://github.com/openclaw/openclaw/pull/211976) fix(wear): send repeated messages after reconnecting
- [#211930](https://github.com/openclaw/openclaw/pull/211930) refactor(channels): build bundled channel contexts from the admitted ingress binding
- [#211974](https://github.com/openclaw/openclaw/pull/211974) fix(acp): show the rest of Claude’s reply after a tool call
- [#211740](https://github.com/openclaw/openclaw/pull/211740) fix: only open granted private repositories for people with GitHub access
- [#211966](https://github.com/openclaw/openclaw/pull/211966) fix: let CI check that Responses streams close between test files
- [#211939](https://github.com/openclaw/openclaw/pull/211939) fix: let Windows health and channel checks reach a running Gateway
- [#211789](https://github.com/openclaw/openclaw/pull/211789) fix(worktrees): stop failed base fetches from filling disk
- [#211964](https://github.com/openclaw/openclaw/pull/211964) fix(acp): reopen saved Claude CLI chats with legacy messages
- [#211965](https://github.com/openclaw/openclaw/pull/211965) fix(ui): bring back the Needs attention group in the Automations sidebar
- [#211892](https://github.com/openclaw/openclaw/pull/211892) fix: tell the model how to recover when exec names a node and no Gateway answers
- [#201391](https://github.com/openclaw/openclaw/pull/201391) feat: preview cross-thread messages with sender descriptions
- [#211957](https://github.com/openclaw/openclaw/pull/211957) fix: keep direct Crabbox desktops connected for their lease
- [#211672](https://github.com/openclaw/openclaw/pull/211672) fix: check a recovered Anthropic account without restarting
- [#211946](https://github.com/openclaw/openclaw/pull/211946) fix: offer the right plugin when setting up a named app
- [#211907](https://github.com/openclaw/openclaw/pull/211907) fix(agents): run wake turns on their producing run's model
- [#211944](https://github.com/openclaw/openclaw/pull/211944) fix: keep command output swipes from loading older chat messages
- [#211807](https://github.com/openclaw/openclaw/pull/211807) docs: clarify which output the repetition detector checks
- [#211933](https://github.com/openclaw/openclaw/pull/211933) fix: show why cloud worker archive extraction failed
- [#211945](https://github.com/openclaw/openclaw/pull/211945) improve: show which sources fill a system-event queue
- [#211936](https://github.com/openclaw/openclaw/pull/211936) fix: finish the iOS Settings test when WebKit rejects an error page
- [#211524](https://github.com/openclaw/openclaw/pull/211524) fix: show local model server failures instead of connection errors
- [#211924](https://github.com/openclaw/openclaw/pull/211924) fix: keep session menu actions in place while owners load
- [#211871](https://github.com/openclaw/openclaw/pull/211871) fix: tell users when local Ollama is not responding
- [#211876](https://github.com/openclaw/openclaw/pull/211876) fix(sessions): delete a chat's spill files when its session is deleted
- [#211940](https://github.com/openclaw/openclaw/pull/211940) improve: recommend MiniMax M4 before M3
- [#211627](https://github.com/openclaw/openclaw/pull/211627) docs: make local-model thinking examples run a turn
- [#211938](https://github.com/openclaw/openclaw/pull/211938) fix: check the installed gateway port when starting the service
- [#211069](https://github.com/openclaw/openclaw/pull/211069) fix: keep other session groups still when loading more
- [#211935](https://github.com/openclaw/openclaw/pull/211935) test(subagents): move ancestor control to another session in the native cancellation case
- [#211623](https://github.com/openclaw/openclaw/pull/211623) docs: make local-provider config examples pass validation
- [#211868](https://github.com/openclaw/openclaw/pull/211868) fix: expect displayed provider names in error and model settings tests
- [#211921](https://github.com/openclaw/openclaw/pull/211921) fix: keep queued notices with rescheduled cron reminders
- [#211911](https://github.com/openclaw/openclaw/pull/211911) fix: clean up healthy archived checkouts after a sibling stops retrying
- [#211864](https://github.com/openclaw/openclaw/pull/211864) fix(worktrees): suggest a new name when the requested branch exists
- [#211913](https://github.com/openclaw/openclaw/pull/211913) fix: keep viewed worker desktops through idle suspension checks
- [#211897](https://github.com/openclaw/openclaw/pull/211897) fix(control-ui): read-only settings state for config.get projection
- [#211916](https://github.com/openclaw/openclaw/pull/211916) chore(ui): refresh control ui locales
- [#211826](https://github.com/openclaw/openclaw/pull/211826) fix(ci): check additive agent schema bumps by content
- [#211901](https://github.com/openclaw/openclaw/pull/211901) fix: make Ctrl+Home and Ctrl+End work in terminal pickers
- [#211635](https://github.com/openclaw/openclaw/pull/211635) fix: let Doctor repair other sessions when a saved input result is unreadable
- [#211903](https://github.com/openclaw/openclaw/pull/211903) fix: clarify how subagents return task results
- [#211882](https://github.com/openclaw/openclaw/pull/211882) fix: let new sessions start after an interrupted checkout
- [#211842](https://github.com/openclaw/openclaw/pull/211842) fix: keep the local Gateway stopped when Doctor repairs a remote profile
- [#211875](https://github.com/openclaw/openclaw/pull/211875) fix: copy and paste text between a remote desktop and your computer
- [#211896](https://github.com/openclaw/openclaw/pull/211896) fix(slack): keep final answers below thread clarifications
- [#211887](https://github.com/openclaw/openclaw/pull/211887) fix(tts): warn when no provider accepts a reply’s model
- [#211834](https://github.com/openclaw/openclaw/pull/211834) improve: skip unused worktree history when freeing a slot
- [#211854](https://github.com/openclaw/openclaw/pull/211854) fix: stop printing pairing codes with the wrong certificate
- [#211856](https://github.com/openclaw/openclaw/pull/211856) fix(gateway): refuse a turn whose role leaves it no model at model selection
- [#211752](https://github.com/openclaw/openclaw/pull/211752) fix: show pinned and official plugins first in each category
- [#211867](https://github.com/openclaw/openclaw/pull/211867) fix(android): stop the archived-chat deletion test from waiting on the wrong list
- [#211850](https://github.com/openclaw/openclaw/pull/211850) improve(memory): skip unrelated transcript revisions during indexing
- [#211862](https://github.com/openclaw/openclaw/pull/211862) fix: find pasted words with combining accents in transcript search
- [#211821](https://github.com/openclaw/openclaw/pull/211821) fix: keep deferred notices off reminders that never run during their active hours
- [#211835](https://github.com/openclaw/openclaw/pull/211835) refactor: carry classified provider failures into reply notices
- [#211720](https://github.com/openclaw/openclaw/pull/211720) fix: keep automation runs going after mid-turn compaction instead of failing on a re-sent prompt
- [#211858](https://github.com/openclaw/openclaw/pull/211858) refactor(tts): one provider-choice order for sync, async and Gateway status
- [#211855](https://github.com/openclaw/openclaw/pull/211855) fix(gateway): root requester-less plugin subagent runs at the woken session

#### 🐛 New Issues
- [#211931](https://github.com/openclaw/openclaw/issues/211931) [Bug]: Control-UI initiated update fails with no-target ("No Git release is available for this channel") on npm installs; CLI path works `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `P0` `issue-rating: 🦪 silver shellfish` 💬6
- [#211954](https://github.com/openclaw/openclaw/issues/211954) [Docs Bug]: Android notification forwarding docs omit the default target session and any warning that forwarded text is third-party content `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬4
- [#211953](https://github.com/openclaw/openclaw/issues/211953) [Bug]: Android: enabling Forward Notifications forwards all apps by default (empty Blocklist), contrary to the "selected alerts" label `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬4
- [#211982](https://github.com/openclaw/openclaw/issues/211982) [Bug]: Android notification title and text reach the agent without the external-content boundary `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬4
- [#211929](https://github.com/openclaw/openclaw/issues/211929) [Bug]: Android: Notification forwarding has no Route Session Key field, so forwarded notifications can only go to the system agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬4
- [#212169](https://github.com/openclaw/openclaw/issues/212169) [Bug]: OpenClaw upgrade issue. `bug` `regression` `P2` `clawsweeper:no-new-fix-pr` 💬3
- [#212040](https://github.com/openclaw/openclaw/issues/212040) Update failure: package-doctor (2026.11.3) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬3
- [#211859](https://github.com/openclaw/openclaw/issues/211859) [Bug]: 2026.12.1 → 2026.12.2 rolls back after 20 minutes despite serving Gateway on Raspberry Pi 5 `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬3
- [#211534](https://github.com/openclaw/openclaw/issues/211534) [Bug]: OpenRouter Anthropic routes reject an assistant-last turn (prefill 400), masked by silent fallback routing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬3
- [#211777](https://github.com/openclaw/openclaw/issues/211777) [Bug]: 2026.12.2 managed-release Gateway retains shared-state worker policy refusals after clean restart `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬3
- [#211992](https://github.com/openclaw/openclaw/issues/211992) Mattermost: button clicks are dispatched with CommandAuthorized: false, so an authorized owner's click runs with reduced authority `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬3
- [#212013](https://github.com/openclaw/openclaw/issues/212013) [Feature]: Gateway setting for the agent or session that forwarded phone notifications go to `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#212057](https://github.com/openclaw/openclaw/issues/212057) [Bug]: Chat Completions tool error replay ends on assistant prefill `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#212175](https://github.com/openclaw/openclaw/issues/212175) [Feature]: Let plugins record spans through the Gateway's diagnostics-otel pipeline `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#212156](https://github.com/openclaw/openclaw/issues/212156) [Bug]: macOS app dashboard window freezes, WebContent spins in rAF microtask loop and grows to 19 GB; app never recovers (2026.12.1) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#211918](https://github.com/openclaw/openclaw/issues/211918) [Bug]: openclaw chat / terminal (tui --local) writes TUI escape codes to non-TTY stdout and exits 0 instead of refusing `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#212159](https://github.com/openclaw/openclaw/issues/212159) [Bug]: database-migration-owner-live refusal fires only after ~8 minutes of update preparation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#212101](https://github.com/openclaw/openclaw/issues/212101) Update failure: requested (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#212142](https://github.com/openclaw/openclaw/issues/212142) [Bug]: sessions_spawn always fails from browser Talk delegated turns ("Operator subagent spawn requires its current Gateway binding") while the Gateway socket is live `P1` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬2
- [#212020](https://github.com/openclaw/openclaw/issues/212020) Update failure: outcome (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#212052](https://github.com/openclaw/openclaw/issues/212052) Update failure: requested (2026.11.10) `clawsweeper:needs-info` `P0` `issue-rating: 🦐 gold shrimp` `impact:ux-release-blocker` 💬2
- [#212075](https://github.com/openclaw/openclaw/issues/212075) [Regression 2026.12.1] Control UI: only first image attachment per chat session sends; subsequent image sends fail with 'Browser attachment storage is unavailable' `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#212045](https://github.com/openclaw/openclaw/issues/212045) Durable background commands say earlier output is unrecoverable even when the log still has it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#211971](https://github.com/openclaw/openclaw/issues/211971) Update failure: requested (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#211516](https://github.com/openclaw/openclaw/issues/211516) mcp serve: exec/plugin approvals are never pushed to MCP clients, and expiry is silent and indistinguishable from unknown `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#211958](https://github.com/openclaw/openclaw/issues/211958) [Bug]: Authorized `/new` in a Matrix room is accepted but never rotates the session — `successor-barrier` stays `waiting` with no matching `settled` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#212017](https://github.com/openclaw/openclaw/issues/212017) [Bug]: mid-turn precheck route=compact_only fails the run with 0 compactions at 120 tokens over budget (tool loop); next turn compacts fine `P2` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬2
- [#211995](https://github.com/openclaw/openclaw/issues/211995) openclaw update --tag rejects composed archives that npm install -g accepts (ERESOLVE, baileys audio-decode peer) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#211874](https://github.com/openclaw/openclaw/issues/211874) sessions_spawn with placement + projectGitUrl always fails with `sessions.create projectGitUrl requires an initial turn` `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#212026](https://github.com/openclaw/openclaw/issues/212026) Supported first update for a macOS LaunchAgent with active work preserved? `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#211870](https://github.com/openclaw/openclaw/issues/211870) Session dispatch fails when bundled skill trees are hardlinked (npm install layout) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#211827](https://github.com/openclaw/openclaw/issues/211827) [Bug]: Codex root threads in isolated automation turns end early with ~10x fewer reasoning tokens after 2026.9.36 → 2026.10.34 `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#211621](https://github.com/openclaw/openclaw/issues/211621) [Bug]: Templates detail page previews only SOUL.md, though the docs say all workspace files are readable before Add `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🦪 silver shellfish` 💬2
- [#211784](https://github.com/openclaw/openclaw/issues/211784) [Bug]: cold transcript selection takes 5-130 s per pass (sql only, no lock wait) on 2026.12.1 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#211806](https://github.com/openclaw/openclaw/issues/211806) [Bug]: Control UI: a bug in processing `bug` `regression` `P1` `clawsweeper:no-new-fix-pr` 💬2
- [#211796](https://github.com/openclaw/openclaw/issues/211796) [Bug]: Workboard board automation link cannot be removed, and its session-end nudge runs the job without its condition `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#211738](https://github.com/openclaw/openclaw/issues/211738) [Bug]: LM Studio setup says "could not be reached… Start LM Studio" when the server answered 200 with a different model list `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#211686](https://github.com/openclaw/openclaw/issues/211686) [Bug]: Windows npm backup stops at managed-browser directory realpath with EPERM and no actionable recovery diagnostic `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#211701](https://github.com/openclaw/openclaw/issues/211701) [Bug]: Ctrl-C on a local agent turn orphans a process holding the state DB; later --local runs demand "exclusive offline state ownership" and point at a gateway that isn't running `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#211739](https://github.com/openclaw/openclaw/issues/211739) [Feature]: Expose the running Gateway’s startup-selected config and held state root `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#211529](https://github.com/openclaw/openclaw/issues/211529) github_publish fails on Git < 2.42: attribute check runs `git var GIT_ATTR_GLOBAL` and the failure is reported as workspace_changed `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#212216](https://github.com/openclaw/openclaw/issues/212216) [Feature]: Add a Gateway-wide opt-out for app preview portals `clawsweeper:intake:feature` 💬1
- [#212217](https://github.com/openclaw/openclaw/issues/212217) [Feature]: Let operators turn off agent presence queries without disabling Gateway connection tracking `clawsweeper:intake:feature` 💬1
- [#212208](https://github.com/openclaw/openclaw/issues/212208) [Bug]: A refused pinned update switches the saved release channel `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212215](https://github.com/openclaw/openclaw/issues/212215) [Feature]: Omit theme and terminal agent tools when their respective features are disabled `clawsweeper:intake:feature` 💬1
- [#212214](https://github.com/openclaw/openclaw/issues/212214) [Bug]: After a guard-plugin hot replacement, before_tool_call silently stops dispatching (fail-open, zero logs) until a full gateway restart (2026.12.1) `clawsweeper:intake:bug` 💬1
- [#212207](https://github.com/openclaw/openclaw/issues/212207) [Bug]: /readyz stays ready while Gateway maintenance timers have stopped firing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212210](https://github.com/openclaw/openclaw/issues/212210) Slow links are treated as dead by the Gateway heartbeat, the Control UI and the iOS app: costly reconnect loops on high-latency networks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-live-repro` 💬1
- [#212211](https://github.com/openclaw/openclaw/issues/212211) Clearing a chat breaks search results from its earlier transcripts `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#212203](https://github.com/openclaw/openclaw/issues/212203) [Feature]: Let operators disable the Gateway node subsystem and omit node-only agent tools `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212209](https://github.com/openclaw/openclaw/issues/212209) [Feature]: Let operators turn off agent desktop control without disabling vision or other tools `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212006](https://github.com/openclaw/openclaw/issues/212006) Update rolled back because another Gateway on the same release launcher restarted `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212201](https://github.com/openclaw/openclaw/issues/212201) [Feature]: Let operators turn off the Gateway GitHub integration without a tool deny policy `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212149](https://github.com/openclaw/openclaw/issues/212149) Workspace-only read cannot open the full log of its own durable command `P2` `clawsweeper:source-repro` `impact:security` `issue-rating: 🦞 diamond lobster` 💬1
- [#212178](https://github.com/openclaw/openclaw/issues/212178) [Bug]: openai provider models with ids starting with "openai/" fail with "Unable to materialize ... for its prepared api-key route" `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212198](https://github.com/openclaw/openclaw/issues/212198) [Bug]: Replying under Slack compact progress starts a second session and leaves a deleted thread parent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211925](https://github.com/openclaw/openclaw/issues/211925) [Bug]: fal lists unsupported video settings for MiniMax Live and HeyGen `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212189](https://github.com/openclaw/openclaw/issues/212189) [Bug]: Control UI / WebChat turns without a `message` tool are instructed to reply via `message(action=send)` on peer `sessions_send` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212186](https://github.com/openclaw/openclaw/issues/212186) Update failure: staging (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#212098](https://github.com/openclaw/openclaw/issues/212098) WhatsApp: using /help makes the next mention forget earlier group messages `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212049](https://github.com/openclaw/openclaw/issues/212049) session_status reports the session's stored thinking level during a run that has a per-run override `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212173](https://github.com/openclaw/openclaw/issues/212173) [Bug]: Quoted message-tool reply to a steered message is missing from chat history `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212023](https://github.com/openclaw/openclaw/issues/212023) Rerunning install.sh moves a Gateway installed with --port back to 18789 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212148](https://github.com/openclaw/openclaw/issues/212148) PostgreSQL chat search returns a digest-only preview instead of the matching line `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212158](https://github.com/openclaw/openclaw/issues/212158) [Bug]: Update falsely refused on multi-install host: state-dir ownership derived from an unrelated default-profile systemd unit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212153](https://github.com/openclaw/openclaw/issues/212153) [Bug]: Reply is lost when a background command started by another agent's message finishes `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#212143](https://github.com/openclaw/openclaw/issues/212143) Linux Quick Chat keeps showing Interrupted when a reply finishes while disconnected `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212078](https://github.com/openclaw/openclaw/issues/212078) Setup pins the provider API on other saved models when one model is changed to text-only `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#212117](https://github.com/openclaw/openclaw/issues/212117) Custom model setup asks whether InternVL3 can accept images `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212136](https://github.com/openclaw/openclaw/issues/212136) [Feature]: Privacy-preserving targeted context diagnostics `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212044](https://github.com/openclaw/openclaw/issues/212044) [Bug]: A hidden Claude CLI fork gets the spawning message’s text but not its pasted screenshot `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#212088](https://github.com/openclaw/openclaw/issues/212088) Ollama: view_image sends the PNG to the chat server instead of the configured vision server `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#212082](https://github.com/openclaw/openclaw/issues/212082) Opening a pinned Dashboard in a new tab can open Chat instead `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212102](https://github.com/openclaw/openclaw/issues/212102) Changing an hourly reminder to a one-shot drops its queued notice `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#211985](https://github.com/openclaw/openclaw/issues/211985) [Bug]: Reply-stall watchdog (~360 s) silently aborts healthy CLI-backend turns — native agy/Claude-CLI tool activity produces no semantic progress; auto-continuation replay livelocks `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:message-loss` 💬1
- [#212126](https://github.com/openclaw/openclaw/issues/212126) [Feature]: Add WorldRouter as a bundled model provider `P3` 💬1
- [#212103](https://github.com/openclaw/openclaw/issues/212103) Process paste adds escape bytes to a plain answer after a terminal reset `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211604](https://github.com/openclaw/openclaw/issues/211604) Release tooling: simplify stale-notes recovery for already-signed stable tags `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#212048](https://github.com/openclaw/openclaw/issues/212048) Google Interactions: a tool result with empty text makes every Gemini turn fail with HTTP 400 `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212077](https://github.com/openclaw/openclaw/issues/212077) Classic setup saves changes before reporting a required database migration after a manual upgrade `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211885](https://github.com/openclaw/openclaw/issues/211885) [Bug]: Custom-provider setup saves Mistral Small 3.x, Llama 4 and Phi-4-multimodal as known text-only models, so setup never asks about image input `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212021](https://github.com/openclaw/openclaw/issues/212021) Chat history search can return an excerpt without the matching word `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212025](https://github.com/openclaw/openclaw/issues/212025) Rerunning the regular Linux installer starts a Gateway I explicitly stopped `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212115](https://github.com/openclaw/openclaw/issues/212115) Local channel plugins never get a verified sender, so their DM senders cannot manage their own jobs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#211980](https://github.com/openclaw/openclaw/issues/211980) Old worker runtimes can leave too little room to unpack the next runtime `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🦪 silver shellfish` 💬1
- [#212091](https://github.com/openclaw/openclaw/issues/212091) Classic ACP child permission requests do not reach the approval broker `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211952](https://github.com/openclaw/openclaw/issues/211952) Generated session names retain “Título” when the provider uses a fullwidth colon `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211927](https://github.com/openclaw/openclaw/issues/211927) [Bug]: Update staging toast overlays a stale task-progress card `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211977](https://github.com/openclaw/openclaw/issues/211977) Send now is missing while chat waits on a background command `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212084](https://github.com/openclaw/openclaw/issues/212084) test: Codex run-attempt filtered-catalog test fails on main after the fixed tool listing `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#211639](https://github.com/openclaw/openclaw/issues/211639) [Docs Bug]: Session JSON example uses model values that do not match the CLI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211831](https://github.com/openclaw/openclaw/issues/211831) [Bug]: subagent registry sweep retries forever when the child's agent was removed from config (sessions.delete: Unknown agent id) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211963](https://github.com/openclaw/openclaw/issues/211963) Managed proxy injects bracketed IPv6 `[::1]` into `no_proxy`, breaking Python httpx child processes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212070](https://github.com/openclaw/openclaw/issues/212070) [Feature]: Cloud placement for the claude-cli runtime, so Claude Code agent turns can run off the Gateway host `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#211947](https://github.com/openclaw/openclaw/issues/211947) [Bug]: Managed draft publication adds a commit without DCO sign-off `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#211873](https://github.com/openclaw/openclaw/issues/211873) Worker processes ignore OPENCLAW_PROXY_URL: sessions on proxy-only nodes fail with `worker could not reach gateway … ENOTFOUND` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212043](https://github.com/openclaw/openclaw/issues/212043) [Bug]: setup.sh hangs forever at "Waiting for gateway health" on Ubuntu 25.10+ (uutils coreutils `timeout`) `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#212035](https://github.com/openclaw/openclaw/issues/212035) Wear OS blocks the next message after retrying a stopped reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211497](https://github.com/openclaw/openclaw/issues/211497) [Bug]: Ollama reply text is dropped from the assistant message when the stream fails or is stopped mid-answer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211996](https://github.com/openclaw/openclaw/issues/211996) [Bug]: Gateway accepts an incomplete CA bundle during renewal and new clients cannot connect `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212036](https://github.com/openclaw/openclaw/issues/212036) Ollama context configuration: configured num_ctx differs from standalone CLI runtime context `bug` `regression` 💬1
- [#211984](https://github.com/openclaw/openclaw/issues/211984) Ollama image descriptions go to the chat server instead of the configured vision server `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211658](https://github.com/openclaw/openclaw/issues/211658) Install the npm update tarball into an empty staging prefix instead of reinstalling inside it `P1` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:other` 💬1
- [#211989](https://github.com/openclaw/openclaw/issues/211989) Updates from 2026.11.x run a second Doctor while the Gateway is down when any plugin is installed from a path or archive `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211994](https://github.com/openclaw/openclaw/issues/211994) Shortening a reminder’s interval leaves its queued notice waiting for the old time `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212024](https://github.com/openclaw/openclaw/issues/212024) Update failure: updater-runtime-retention (2026.10.2) `P2` `impact:ux-friction` 💬1
- [#211970](https://github.com/openclaw/openclaw/issues/211970) Chat search finds an earlier message after an idle reset but cannot open it `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211891](https://github.com/openclaw/openclaw/issues/211891) [Bug]: `openclaw infer embedding create` uses OpenAI when `memory.search.provider` is a local provider `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212016](https://github.com/openclaw/openclaw/issues/212016) Finished automation results are hard to find in the Control UI `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211919](https://github.com/openclaw/openclaw/issues/211919) [Bug]: Gateway does not handle SIGHUP — terminates immediately with no graceful drain, leaves -wal/-shm `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#211902](https://github.com/openclaw/openclaw/issues/211902) [Bug]: LM Studio: `infer model run --local` skips the model preload that agent turns do, so it fails when the model is not loaded `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212019](https://github.com/openclaw/openclaw/issues/212019) [Feature]: Native app sign-in for non-Cloudflare identity-aware proxies (oauth2-proxy / OIDC) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#211812](https://github.com/openclaw/openclaw/issues/211812) [Docs Bug]: Models FAQ says context-overflow errors never reach model fallback, but they do once recovery is exhausted `no-stale` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬1
- [#211886](https://github.com/openclaw/openclaw/issues/211886) Show what a running command is doing when the Processes pane has no output `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#211898](https://github.com/openclaw/openclaw/issues/211898) [Bug]: Custom local provider without an `api` field fails with "No API key found", though docs say `api` defaults to `openai-completions` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211988](https://github.com/openclaw/openclaw/issues/211988) [Feature]: LiteLLM plugin: transcribe inbound audio through the LiteLLM provider `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211942](https://github.com/openclaw/openclaw/issues/211942) [Bug]: Periphery can reject completed iOS and macOS reports before comparing them `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#211959](https://github.com/openclaw/openclaw/issues/211959) Wear OS skips a repeated message after the phone reconnects `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211904](https://github.com/openclaw/openclaw/issues/211904) [Bug]: ACP session/prompt on claude-cli runtime returns end_turn at the first text delta after a tool call; rest of the reply is never streamed `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:message-loss` 💬1
- [#211960](https://github.com/openclaw/openclaw/issues/211960) CI: Responses teardown test exits before its first request `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#211845](https://github.com/openclaw/openclaw/issues/211845) Windows: health and channel probes time out when the Gateway listener is the release launcher's child `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211979](https://github.com/openclaw/openclaw/issues/211979) Reference another session by dropping it into the chat composer `enhancement` `clawsweeper:intake:feature` 💬1
- [#211788](https://github.com/openclaw/openclaw/issues/211788) [Bug]: Failed managed-worktree base fetches can fill disk through idle retries `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211948](https://github.com/openclaw/openclaw/issues/211948) ACP cannot reopen a saved Claude CLI chat when older history is available only by offset `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#211700](https://github.com/openclaw/openclaw/issues/211700) [Bug]: exec is unusable in agent --local mode — node resolution demands gateway credentials when no gateway exists `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:other` 💬1
- [#211962](https://github.com/openclaw/openclaw/issues/211962) Cron: a job removed from an agent turn hands that turn's request scope to the next queued job `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211961](https://github.com/openclaw/openclaw/issues/211961) Transcript projection counter drift breaks every turn with "Active transcript bounded message page is incomplete" (2026.11.10) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211778](https://github.com/openclaw/openclaw/issues/211778) [Bug]: Exec completion wake in an isolated cron session runs on the agent default model instead of the job's model (cold cache, cost) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211943](https://github.com/openclaw/openclaw/issues/211943) Swiping down inside command output loads older chat messages on Android `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211801](https://github.com/openclaw/openclaw/issues/211801) [Docs Bug]: Ollama troubleshooting says the repetition detector is limited to models under 34B; it runs on every model `clawsweeper:intake:docs` 💬1
- [#211893](https://github.com/openclaw/openclaw/issues/211893) Cloud worker setup suggests installing tar when extraction fails for another reason `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211520](https://github.com/openclaw/openclaw/issues/211520) [Bug]: A local model server that fails to start or is killed mid-reply is reported as a connection problem or timeout, with no exit status or stderr `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211606](https://github.com/openclaw/openclaw/issues/211606) [Docs Bug]: Ollama thinking example runs openclaw agent without a message and exits with an error `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211922](https://github.com/openclaw/openclaw/issues/211922) Gateway start reports “still starting” when the installed service is ready on a different port `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211932](https://github.com/openclaw/openclaw/issues/211932) Active Memory: let operators add literal recall-intent phrases alongside the built-ins `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211844](https://github.com/openclaw/openclaw/issues/211844) [Bug]: Sharing from iPhone to a deleted chat creates a new chat and shows “Sent” `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#211590](https://github.com/openclaw/openclaw/issues/211590) [Docs Bug]: LM Studio and Ollama config examples omit the required model name and fail validation `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211909](https://github.com/openclaw/openclaw/issues/211909) Moving a daily reminder earlier leaves its queued notice at the old time `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#211905](https://github.com/openclaw/openclaw/issues/211905) A checkout that stops retrying can indefinitely block cleanup of healthy archived siblings `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211917](https://github.com/openclaw/openclaw/issues/211917) [Bug]: Node < 20 crashes at startup inside the Node-runtime recovery path — toSorted is not a function `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211914](https://github.com/openclaw/openclaw/issues/211914) Update failure: gateway-recovery-verification (2026.12.2) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#211912](https://github.com/openclaw/openclaw/issues/211912) [Docs Bug]: vLLM page starts the server without `--enable-auto-tool-choice` / `--tool-call-parser`; agent turns then get HTTP 400 `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211895](https://github.com/openclaw/openclaw/issues/211895) Ctrl+Home and Ctrl+End sent through OpenClaw leave the middle item selected in fzf `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211910](https://github.com/openclaw/openclaw/issues/211910) [Bug]: Ollama model listed in config as the docs show (`params.keep_alive` only) is sent without `num_ctx` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211460](https://github.com/openclaw/openclaw/issues/211460) [Docs Bug]: Automation guides omit completion-bound catch-up pacing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211866](https://github.com/openclaw/openclaw/issues/211866) A failed checkout can keep the last slot and make a new session report the wrong branch `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211828](https://github.com/openclaw/openclaw/issues/211828) Doctor --fix restarts a stopped local Gateway after switching to remote mode `P2` `clawsweeper:source-repro` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` 💬1
- [#211841](https://github.com/openclaw/openclaw/issues/211841) Pairing QR codes pin the replacement certificate before the Gateway serves it `P2` `clawsweeper:source-repro` `impact:security` `issue-rating: 🦞 diamond lobster` 💬1
- [#211894](https://github.com/openclaw/openclaw/issues/211894) A full runtime-only worker image cannot be rebuilt from a clean base while retaining rollback `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-live-repro` 💬1
- [#211879](https://github.com/openclaw/openclaw/issues/211879) [Bug]: State on NFS (Amazon EFS): sidecar locks, SQLite identities and the scoped migration snapshot all fail `P1` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#211883](https://github.com/openclaw/openclaw/issues/211883) [Bug]: Mobile Control UI counts an idle cron-target session as a running subagent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#211843](https://github.com/openclaw/openclaw/issues/211843) PostgreSQL transcript search misses pasted words with combining accents `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211790](https://github.com/openclaw/openclaw/issues/211790) [Bug]: Custom-provider setup re-run with a trailing slash in the base URL creates a duplicate `-2` provider `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211565](https://github.com/openclaw/openclaw/issues/211565) [Bug]: plugin subagent.run without requester makes woken sessions children of agent main; Stop on main kills their subagents `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211848](https://github.com/openclaw/openclaw/issues/211848) ACP editors cannot reopen a long chat after switching from Claude Code to an OpenAI model `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211863](https://github.com/openclaw/openclaw/issues/211863) Doctor migration backups in a configured external agent database root cannot be safely retired `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#211849](https://github.com/openclaw/openclaw/issues/211849) Discord button answers reference the click instead of the card `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211853](https://github.com/openclaw/openclaw/issues/211853) Session disk budget counts Doctor SQLite startup-migration backups `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211820](https://github.com/openclaw/openclaw/issues/211820) Shift+Space does not load earlier messages at the top of a chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211846](https://github.com/openclaw/openclaw/issues/211846) Windows: elevated gateway install --force moves an interactive task to S4U and the interactive CLI cannot supervise it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#211830](https://github.com/openclaw/openclaw/issues/211830) [Bug]: diagnostics-prometheus still imports retired plugin-sdk barrels (plugin-runtime, security-runtime), so Doctor always flags it `security` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#211811](https://github.com/openclaw/openclaw/issues/211811) [Bug]: System-event queue saturation omits producer and drain diagnostics `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211798](https://github.com/openclaw/openclaw/issues/211798) OpenRouter Gemini: replay strips the encrypted reasoning stored on tool calls, so each follow-up run rewrites history and misses the prompt cache `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211785](https://github.com/openclaw/openclaw/issues/211785) [Bug]: The documented `extra_body.tool_choice: "required"` override is sent on requests that have no tools `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#211782](https://github.com/openclaw/openclaw/issues/211782) [Bug]: `openclaw memory index` reports "Memory index updated… 0 files indexed" and exits 0 when managed local embeddings fail `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211757](https://github.com/openclaw/openclaw/issues/211757) Memory search v2 times out on already indexed results while session indexing catches up `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211662](https://github.com/openclaw/openclaw/issues/211662) [Feature]: Browse local models you could run, with hardware fit, before pulling them `P3` `impact:ux-friction` 💬1
- [#211633](https://github.com/openclaw/openclaw/issues/211633) [Feature]: Share compute from a multiplayer OpenClaw Gateway `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#211731](https://github.com/openclaw/openclaw/issues/211731) [Bug]: Token counts sent only as llama.cpp-style `timings.prompt_n` / `predicted_n` are not recovered; usage shows as unavailable `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211729](https://github.com/openclaw/openclaw/issues/211729) PostgreSQL session search misses a phrase after repeated words in one message `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211735](https://github.com/openclaw/openclaw/issues/211735) [Bug]: Code Mode bridge validation warnings omit rejected tool and field, blocking unattended remediation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211721](https://github.com/openclaw/openclaw/issues/211721) [Bug]: Signal container transport: signal-cli-rest-api 0.101 returns /v2/send as an array, so every messageId is "unknown" and approval reactions never register `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211726](https://github.com/openclaw/openclaw/issues/211726) Wear OS: Send again can block the next message after a silent reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211670](https://github.com/openclaw/openclaw/issues/211670) [Bug]: Local server out-of-memory HTTP 500 is retried for about a minute, then reported as "The AI service is having trouble. Please try again in a moment." `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211741](https://github.com/openclaw/openclaw/issues/211741) [Bug]: A local model reply that is only reasoning ends as "No answer was returned" with no cause `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211737](https://github.com/openclaw/openclaw/issues/211737) [Bug]: Saving a queued chat edit jumps to the latest reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211749](https://github.com/openclaw/openclaw/issues/211749) Detached image completion can pass the sandbox projection into the managed-worktree ownership check `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211747](https://github.com/openclaw/openclaw/issues/211747) Add MiniMax-M4 to the MiniMax provider catalog `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211723](https://github.com/openclaw/openclaw/issues/211723) ACP cannot reopen a short Claude CLI chat after a large paste `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211709](https://github.com/openclaw/openclaw/issues/211709) Private child completion test reports a timeout before the next chat reply arrives `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211582](https://github.com/openclaw/openclaw/issues/211582) [Bug]: One failed model listing empties the discovered vLLM model list until the next successful refresh `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211722](https://github.com/openclaw/openclaw/issues/211722) [Bug]: `openclaw models set <bare-id>` saves `openai/<id>` when a configured local provider is the only one that lists the model `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211724](https://github.com/openclaw/openclaw/issues/211724) [Bug]: WhatsApp connect/disconnect notices fill an idle session's system-event queue (20) and block later events `P2` `impact:session-state` 💬1
- [#211707](https://github.com/openclaw/openclaw/issues/211707) Chat mention redo browser test can fail before the editor loads `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211641](https://github.com/openclaw/openclaw/issues/211641) Download disappears from an open tool output when chat refreshes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211691](https://github.com/openclaw/openclaw/issues/211691) Profile binding wire test waits for a reply on a retired connection `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#211699](https://github.com/openclaw/openclaw/issues/211699) Agent exec cleanup test can time out while its fake Claude CLI hangs on login checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211695](https://github.com/openclaw/openclaw/issues/211695) [Bug]: Tool call with arguments sent as a JSON object fails the turn with a TypeError and a generic reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211680](https://github.com/openclaw/openclaw/issues/211680) [Bug]: Managed llama.cpp chat model with a missing file fails with "OpenClaw couldn't finish this reply" and no recovery step `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211692](https://github.com/openclaw/openclaw/issues/211692) [Bug]: Interrupted managed llama.cpp download leaves a .partial file that is never cleaned up or resumed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#211702](https://github.com/openclaw/openclaw/issues/211702) [Bug]: Stopped local model server: connection refused retried for 107 s, classified as timeout, and reported as "check your connection" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#211687](https://github.com/openclaw/openclaw/issues/211687) Google provider: "Models unavailable" and "Invalid response" for google/gemini-2.5-flash on Windows[Bug]: Control UI: `bug` `bug:behavior` `clawsweeper:needs-info` `impact:auth-provider` 💬1
- [#211636](https://github.com/openclaw/openclaw/issues/211636) [Bug]: Swiping sideways across a chat table loads older messages `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#211668](https://github.com/openclaw/openclaw/issues/211668) [Bug]: Ollama chat with a model that is not pulled says "Choose another model" instead of suggesting ollama pull `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211648](https://github.com/openclaw/openclaw/issues/211648) [Bug]: Local server with a smaller real context than the saved 128,000 dead-ends in "Context overflow… Try /reset"; auto-compaction finds nothing to compact `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211656](https://github.com/openclaw/openclaw/issues/211656) [Bug]: Any HTTP 400 mentioning "role" from a local server is shown as "Message ordering conflict… use /new" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211620](https://github.com/openclaw/openclaw/issues/211620) [Feature]: Add a copy button to Template file previews in the Control UI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#211661](https://github.com/openclaw/openclaw/issues/211661) [Bug]: Third-party plugin harnesses do not receive a trajectory recorder `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1

#### 🔒 Closed Issues
- [#176260](https://github.com/openclaw/openclaw/issues/176260) [Bug]: Enabling context-mode de laysgateway startup by~170s on ARM64/PROot
- [#105729](https://github.com/openclaw/openclaw/issues/105729) [Bug]: OpenAI-compatible proxy transport clamps max_completion_tokens to 1 after context precheck
- [#206136](https://github.com/openclaw/openclaw/issues/206136) [Bug]: `openclaw agent` returns an empty "ok" when the turn calls sessions_yield, and the reply after the subagent finishes never reaches the caller
- [#176223](https://github.com/openclaw/openclaw/issues/176223) workboard: refreshDiagnostics bumps workboard_cards.updated_at for every scanned card, defeating staleness heuristics
- [#176183](https://github.com/openclaw/openclaw/issues/176183) Model fallback abandoned after first candidate in continuation sub-runs (lane FailoverError thrown before next_fallback step)
- [#211954](https://github.com/openclaw/openclaw/issues/211954) [Docs Bug]: Android notification forwarding docs omit the default target session and any warning that forwarded text is third-party content
- [#176236](https://github.com/openclaw/openclaw/issues/176236) docs(browser): no recovery steps for "Chromium profile lock names another hostname"
- [#176159](https://github.com/openclaw/openclaw/issues/176159) [Bug]: Node bootstrap artifact prepare returns a deleted tarball path when the provider closes mid-preparation
- [#211209](https://github.com/openclaw/openclaw/issues/211209) [Bug]: SQLite automatic session maintenance fails every cycle: "expected Session maintenance preparation to be defined" (worker releases preparation via late metadata cleanup)
- [#211777](https://github.com/openclaw/openclaw/issues/211777) [Bug]: 2026.12.2 managed-release Gateway retains shared-state worker policy refusals after clean restart
- [#191716](https://github.com/openclaw/openclaw/issues/191716) [Bug]: iOS app cannot load full conversation history while desktop shows older messages
- [#178397](https://github.com/openclaw/openclaw/issues/178397) [Bug]: Combined MCP catalog serves stale sibling tools when invalidation lands during discovery
- [#178396](https://github.com/openclaw/openclaw/issues/178396) [Bug]: Remote model catalog is published while a plugin replacement drain is pending
- [#177455](https://github.com/openclaw/openclaw/issues/177455) [Bug]: Chat metadata catch-up can overwrite a publication failure with "available"
- [#177393](https://github.com/openclaw/openclaw/issues/177393) [Bug]: Model fallback restoration notice is committed after the model selection changes mid-write
- [#176162](https://github.com/openclaw/openclaw/issues/176162) [Bug]: Disposed context engine can be retained and run again for deferred maintenance
- [#212075](https://github.com/openclaw/openclaw/issues/212075) [Regression 2026.12.1] Control UI: only first image attachment per chat session sends; subsequent image sends fail with 'Browser attachment storage is unavailable'
- [#212045](https://github.com/openclaw/openclaw/issues/212045) Durable background commands say earlier output is unrecoverable even when the log still has it
- [#211995](https://github.com/openclaw/openclaw/issues/211995) openclaw update --tag rejects composed archives that npm install -g accepts (ERESOLVE, baileys audio-decode peer)
- [#194226](https://github.com/openclaw/openclaw/issues/194226) [Docs]: Ollama compatible-mode guide overstates num_ctx enforcement
- [#211874](https://github.com/openclaw/openclaw/issues/211874) sessions_spawn with placement + projectGitUrl always fails with `sessions.create projectGitUrl requires an initial turn`
- [#194759](https://github.com/openclaw/openclaw/issues/194759) [Bug]: classifyCompactionReason labels a provider 429 on the summarizer as guard_blocked (the safeguard prefix contains "guard"), so compaction-diag and lifecycle events blame the quality guard
- [#183723](https://github.com/openclaw/openclaw/issues/183723) [Docs]: Windows token-recovery instructions omit .cmd workaround for Restricted PowerShell policy
- [#211270](https://github.com/openclaw/openclaw/issues/211270) [Bug]: Slack native Stop aborts the run but reports "The selected session changed before its operation committed"
- [#211392](https://github.com/openclaw/openclaw/issues/211392) [Bug]: Extension relay (attachOnly, headed Chrome): every screenshot and new tab raises the user's window on 2026.12.1
- [#212006](https://github.com/openclaw/openclaw/issues/212006) Update rolled back because another Gateway on the same release launcher restarted
- [#212149](https://github.com/openclaw/openclaw/issues/212149) Workspace-only read cannot open the full log of its own durable command
- [#212178](https://github.com/openclaw/openclaw/issues/212178) [Bug]: openai provider models with ids starting with "openai/" fail with "Unable to materialize ... for its prepared api-key route"
- [#211337](https://github.com/openclaw/openclaw/issues/211337) A graceful restart can lose an acknowledged follow-up before its reply starts
- [#211925](https://github.com/openclaw/openclaw/issues/211925) [Bug]: fal lists unsupported video settings for MiniMax Live and HeyGen
- [#212098](https://github.com/openclaw/openclaw/issues/212098) WhatsApp: using /help makes the next mention forget earlier group messages
- [#212049](https://github.com/openclaw/openclaw/issues/212049) session_status reports the session's stored thinking level during a run that has a per-run override
- [#212023](https://github.com/openclaw/openclaw/issues/212023) Rerunning install.sh moves a Gateway installed with --port back to 18789
- [#212078](https://github.com/openclaw/openclaw/issues/212078) Setup pins the provider API on other saved models when one model is changed to text-only
- [#212117](https://github.com/openclaw/openclaw/issues/212117) Custom model setup asks whether InternVL3 can accept images
- [#209620](https://github.com/openclaw/openclaw/issues/209620) [Release]: Bind gbrain npm trusted publishing and investigate ENEEDAUTH deferral
- [#212044](https://github.com/openclaw/openclaw/issues/212044) [Bug]: A hidden Claude CLI fork gets the spawning message’s text but not its pasted screenshot
- [#212088](https://github.com/openclaw/openclaw/issues/212088) Ollama: view_image sends the PNG to the chat server instead of the configured vision server
- [#212102](https://github.com/openclaw/openclaw/issues/212102) Changing an hourly reminder to a one-shot drops its queued notice
- [#211985](https://github.com/openclaw/openclaw/issues/211985) [Bug]: Reply-stall watchdog (~360 s) silently aborts healthy CLI-backend turns — native agy/Claude-CLI tool activity produces no semantic progress; auto-continuation replay livelocks
- [#212103](https://github.com/openclaw/openclaw/issues/212103) Process paste adds escape bytes to a plain answer after a terminal reset
- [#212048](https://github.com/openclaw/openclaw/issues/212048) Google Interactions: a tool result with empty text makes every Gemini turn fail with HTTP 400
- [#212077](https://github.com/openclaw/openclaw/issues/212077) Classic setup saves changes before reporting a required database migration after a manual upgrade
- [#211885](https://github.com/openclaw/openclaw/issues/211885) [Bug]: Custom-provider setup saves Mistral Small 3.x, Llama 4 and Phi-4-multimodal as known text-only models, so setup never asks about image input
- [#212021](https://github.com/openclaw/openclaw/issues/212021) Chat history search can return an excerpt without the matching word
- [#212025](https://github.com/openclaw/openclaw/issues/212025) Rerunning the regular Linux installer starts a Gateway I explicitly stopped
- [#211980](https://github.com/openclaw/openclaw/issues/211980) Old worker runtimes can leave too little room to unpack the next runtime
- [#211952](https://github.com/openclaw/openclaw/issues/211952) Generated session names retain “Título” when the provider uses a fullwidth colon
- [#211927](https://github.com/openclaw/openclaw/issues/211927) [Bug]: Update staging toast overlays a stale task-progress card
- [#211977](https://github.com/openclaw/openclaw/issues/211977) Send now is missing while chat waits on a background command
- [#211639](https://github.com/openclaw/openclaw/issues/211639) [Docs Bug]: Session JSON example uses model values that do not match the CLI
- [#211963](https://github.com/openclaw/openclaw/issues/211963) Managed proxy injects bracketed IPv6 `[::1]` into `no_proxy`, breaking Python httpx child processes
- [#211947](https://github.com/openclaw/openclaw/issues/211947) [Bug]: Managed draft publication adds a commit without DCO sign-off
- [#193126](https://github.com/openclaw/openclaw/issues/193126) IMAP sender gate rejects valid comments around a trusted authserv-id
- [#211873](https://github.com/openclaw/openclaw/issues/211873) Worker processes ignore OPENCLAW_PROXY_URL: sessions on proxy-only nodes fail with `worker could not reach gateway … ENOTFOUND`
- [#212035](https://github.com/openclaw/openclaw/issues/212035) Wear OS blocks the next message after retrying a stopped reply
- [#211497](https://github.com/openclaw/openclaw/issues/211497) [Bug]: Ollama reply text is dropped from the assistant message when the stream fails or is stopped mid-answer
- [#211996](https://github.com/openclaw/openclaw/issues/211996) [Bug]: Gateway accepts an incomplete CA bundle during renewal and new clients cannot connect
- [#211984](https://github.com/openclaw/openclaw/issues/211984) Ollama image descriptions go to the chat server instead of the configured vision server
- [#211658](https://github.com/openclaw/openclaw/issues/211658) Install the npm update tarball into an empty staging prefix instead of reinstalling inside it
- [#211994](https://github.com/openclaw/openclaw/issues/211994) Shortening a reminder’s interval leaves its queued notice waiting for the old time
- [#200642](https://github.com/openclaw/openclaw/issues/200642) web_fetch returns a PDF as raw bytes instead of its text
- [#212024](https://github.com/openclaw/openclaw/issues/212024) Update failure: updater-runtime-retention (2026.10.2)
- [#211970](https://github.com/openclaw/openclaw/issues/211970) Chat search finds an earlier message after an idle reset but cannot open it
- [#211891](https://github.com/openclaw/openclaw/issues/211891) [Bug]: `openclaw infer embedding create` uses OpenAI when `memory.search.provider` is a local provider
- [#211919](https://github.com/openclaw/openclaw/issues/211919) [Bug]: Gateway does not handle SIGHUP — terminates immediately with no graceful drain, leaves -wal/-shm
- [#211902](https://github.com/openclaw/openclaw/issues/211902) [Bug]: LM Studio: `infer model run --local` skips the model preload that agent turns do, so it fails when the model is not loaded
- [#211812](https://github.com/openclaw/openclaw/issues/211812) [Docs Bug]: Models FAQ says context-overflow errors never reach model fallback, but they do once recovery is exhausted
- [#211942](https://github.com/openclaw/openclaw/issues/211942) [Bug]: Periphery can reject completed iOS and macOS reports before comparing them
- [#211959](https://github.com/openclaw/openclaw/issues/211959) Wear OS skips a repeated message after the phone reconnects
- [#211904](https://github.com/openclaw/openclaw/issues/211904) [Bug]: ACP session/prompt on claude-cli runtime returns end_turn at the first text delta after a tool call; rest of the reply is never streamed
- [#211960](https://github.com/openclaw/openclaw/issues/211960) CI: Responses teardown test exits before its first request
- [#211845](https://github.com/openclaw/openclaw/issues/211845) Windows: health and channel probes time out when the Gateway listener is the release launcher's child
- [#211788](https://github.com/openclaw/openclaw/issues/211788) [Bug]: Failed managed-worktree base fetches can fill disk through idle retries
- [#211948](https://github.com/openclaw/openclaw/issues/211948) ACP cannot reopen a saved Claude CLI chat when older history is available only by offset
- [#211700](https://github.com/openclaw/openclaw/issues/211700) [Bug]: exec is unusable in agent --local mode — node resolution demands gateway credentials when no gateway exists
- [#211398](https://github.com/openclaw/openclaw/issues/211398) [Bug]: auth-profile rate_limit cooldown outlives the provider limit and cannot be cleared on a running Gateway (state rewritten from memory)
- [#211778](https://github.com/openclaw/openclaw/issues/211778) [Bug]: Exec completion wake in an isolated cron session runs on the agent default model instead of the job's model (cold cache, cost)
- [#211943](https://github.com/openclaw/openclaw/issues/211943) Swiping down inside command output loads older chat messages on Android
- [#211801](https://github.com/openclaw/openclaw/issues/211801) [Docs Bug]: Ollama troubleshooting says the repetition detector is limited to models under 34B; it runs on every model
- [#211893](https://github.com/openclaw/openclaw/issues/211893) Cloud worker setup suggests installing tar when extraction fails for another reason
- [#211520](https://github.com/openclaw/openclaw/issues/211520) [Bug]: A local model server that fails to start or is killed mid-reply is reported as a connection problem or timeout, with no exit status or stderr
- [#211606](https://github.com/openclaw/openclaw/issues/211606) [Docs Bug]: Ollama thinking example runs openclaw agent without a message and exits with an error
- [#211922](https://github.com/openclaw/openclaw/issues/211922) Gateway start reports “still starting” when the installed service is ready on a different port
- [#211590](https://github.com/openclaw/openclaw/issues/211590) [Docs Bug]: LM Studio and Ollama config examples omit the required model name and fail validation
- [#211909](https://github.com/openclaw/openclaw/issues/211909) Moving a daily reminder earlier leaves its queued notice at the old time
- [#211905](https://github.com/openclaw/openclaw/issues/211905) A checkout that stops retrying can indefinitely block cleanup of healthy archived siblings
- [#211895](https://github.com/openclaw/openclaw/issues/211895) Ctrl+Home and Ctrl+End sent through OpenClaw leave the middle item selected in fzf
- [#211350](https://github.com/openclaw/openclaw/issues/211350) [Bug]: Corrupt completion outcome aborts the pending input repair pass
- [#211866](https://github.com/openclaw/openclaw/issues/211866) A failed checkout can keep the last slot and make a new session report the wrong branch
- [#211828](https://github.com/openclaw/openclaw/issues/211828) Doctor --fix restarts a stopped local Gateway after switching to remote mode
- [#211841](https://github.com/openclaw/openclaw/issues/211841) Pairing QR codes pin the replacement certificate before the Gateway serves it
- [#211843](https://github.com/openclaw/openclaw/issues/211843) PostgreSQL transcript search misses pasted words with combining accents
- [#211565](https://github.com/openclaw/openclaw/issues/211565) [Bug]: plugin subagent.run without requester makes woken sessions children of agent main; Stop on main kills their subagents
- [#211848](https://github.com/openclaw/openclaw/issues/211848) ACP editors cannot reopen a long chat after switching from Claude Code to an OpenAI model
- [#211103](https://github.com/openclaw/openclaw/issues/211103) [Bug]: Final-reply recovery describes a full context window as the model’s output token limit
- [#211849](https://github.com/openclaw/openclaw/issues/211849) Discord button answers reference the click instead of the card
- [#211820](https://github.com/openclaw/openclaw/issues/211820) Shift+Space does not load earlier messages at the top of a chat
- [#211757](https://github.com/openclaw/openclaw/issues/211757) Memory search v2 times out on already indexed results while session indexing catches up
- [#211731](https://github.com/openclaw/openclaw/issues/211731) [Bug]: Token counts sent only as llama.cpp-style `timings.prompt_n` / `predicted_n` are not recovered; usage shows as unavailable
- [#211729](https://github.com/openclaw/openclaw/issues/211729) PostgreSQL session search misses a phrase after repeated words in one message
- [#211735](https://github.com/openclaw/openclaw/issues/211735) [Bug]: Code Mode bridge validation warnings omit rejected tool and field, blocking unattended remediation
- [#183928](https://github.com/openclaw/openclaw/issues/183928) [Bug]: macOS Mac tab reloads with no limit after its web content process crashes
- [#183927](https://github.com/openclaw/openclaw/issues/183927) [Bug]: macOS Mac tab shows a blank white page with no error when a load fails
- [#211721](https://github.com/openclaw/openclaw/issues/211721) [Bug]: Signal container transport: signal-cli-rest-api 0.101 returns /v2/send as an array, so every messageId is "unknown" and approval reactions never register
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

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 268,215 · **Open issues:** 54,399 · **Last push:** <1h ago

Today, Hermes Agent released canary version v0.23.6 (canary.20261204T064749Z), making it available for download on macOS with Apple Silicon support. Significant changes include the refactoring of MCP components, notably with a reduced number of global variables and a newly added interactive MCP picker, enhancing utility and performance. Among the bug fixes, the desktop version now resolves issues related to state management during testing. Additionally, key new issues were raised, including a critical bug concerning the desktop redesign where the new chat row lost functionality, impacting user experience. Overall, the updates indicate a focused effort on enhancing performance and stability.

#### 🚀 New Releases
- [canary.20261204T064749Z-v0.23.6](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261204T064749Z-v0.23.6) Hermes Agent canary canary.20261204T064749Z-v0.23.6

#### ✅ Merged PRs
- [#163585](https://github.com/NousResearch/hermes-agent/pull/163585) perf(ci): cache main ruff + ty baseline in lint.yml
- [#163981](https://github.com/NousResearch/hermes-agent/pull/163981) test(mcp): collapse 99 mocked MCP test files into 10 integration suites
- [#163961](https://github.com/NousResearch/hermes-agent/pull/163961) chore(mcp): /no-comments pass across tools/mcp and MCP CLI/gateway (740 comments removed)
- [#163956](https://github.com/NousResearch/hermes-agent/pull/163956) test(mcp): consolidate 65 single-issue MCP test files into 9 topic suites (492/492 preserved 1-to-1)
- [#163952](https://github.com/NousResearch/hermes-agent/pull/163952) refactor(mcp): replace 20 client.py globals with typed MCPRuntimeStore, delete 7 legacy modules (23->16)
- [#163933](https://github.com/NousResearch/hermes-agent/pull/163933) refactor(mcp): collapse auth (7->4), merge elicitation+sampling, fold osv_check and liveness
- [#163904](https://github.com/NousResearch/hermes-agent/pull/163904) test(mcp): add live MCPManager reconcile conformance and consolidate 15 small MCP test files
- [#163900](https://github.com/NousResearch/hermes-agent/pull/163900) refactor(mcp): add frozen domain specs, per-profile MCPManager, parallel parked wake, fold node_abi
- [#163891](https://github.com/NousResearch/hermes-agent/pull/163891) feat(mcp): add interactive /mcp picker and unified plugin MCP server enable/disable
- [#163989](https://github.com/NousResearch/hermes-agent/pull/163989) fix(desktop): eliminate Vitest isolate:false cross-file state and async-import leaks

#### 🐛 New Issues
- [#163911](https://github.com/NousResearch/hermes-agent/issues/163911) [Bug]: Desktop (redesign) — the New chat row lost "Open in split" and cannot be dragged to a pane edge `type/bug` `P2` `comp/desktop` `area/sessions` 💬2
- [#164005](https://github.com/NousResearch/hermes-agent/issues/164005) bug(gemini): stale-stream kill cannot abort hung GeminiNativeClient / GeminiClient / SolsticeClient sockets (tcp_force_closed=0) `type/bug` `comp/agent` `provider/gemini` `P2` 💬2
- [#163789](https://github.com/NousResearch/hermes-agent/issues/163789) Worker persistence: a gateway stall longer than RECEIPT_RECOVERY_S (180 s) still kills every worker; make the window configurable and keep waiting while the owner is alive `type/bug` `comp/cli` `area/config` `P2` 💬2
- [#164029](https://github.com/NousResearch/hermes-agent/issues/164029) [Bug] ATIF export emits every tool call twice plus a phantom hermes.tool_call step (breaks NeMo Compass analysis) `type/bug` `comp/cli` `P2` 💬1
- [#164028](https://github.com/NousResearch/hermes-agent/issues/164028) [Bug] Control-socket-minted session tickets rejected at /api/ws with "unknown ticket" (two ticket stores in the gateway process; documented attach flow can never succeed) `type/bug` `comp/cli` `area/auth` `P2` 💬1
- [#163909](https://github.com/NousResearch/hermes-agent/issues/163909) [Bug]: Desktop (redesign) — with a session tile focused, Chats in the nav rail is a no-op while Settings is open (it folds a covered sidebar instead of leaving the overlay) `type/bug` `P2` `comp/desktop` `desktop/settings` 💬1
- [#163606](https://github.com/NousResearch/hermes-agent/issues/163606) [Bug]: Running sessions from another gateway appear in the scoped Desktop sidebar `type/bug` `P2` `comp/desktop` `area/sessions` 💬1
- [#164004](https://github.com/NousResearch/hermes-agent/issues/164004) [Bug]: Discord delivers the text reply only after the auto-TTS voice message finishes `type/bug` `comp/gateway` `tool/tts` `platform/discord` 💬1
- [#163834](https://github.com/NousResearch/hermes-agent/issues/163834) Custom endpoint ignores the exact models.dev entry it already has on disk: qwen4-max resolves to the bare "qwen" catch-all (131,072 instead of 1,000,000) `type/bug` `comp/agent` `P2` `area/compression` 💬1
- [#164033](https://github.com/NousResearch/hermes-agent/issues/164033) Kanban task_events record no actor for status / promoted / unblock changes, so bulk moves cannot be traced `type/bug` `comp/cron` `comp/plugins` `P2`
- [#164032](https://github.com/NousResearch/hermes-agent/issues/164032) Kanban crash records quote a previous run's output: worker_output is the tail of a log appended across runs `type/bug` `comp/cron` `comp/plugins` `P2`
- [#164031](https://github.com/NousResearch/hermes-agent/issues/164031) [Bug]: Remote Desktop pointed at the dashboard port silently loses the Inbox surface (legacy dispatcher has no inbox.* RPC) `type/bug` `comp/gateway` `P2`
- [#164027](https://github.com/NousResearch/hermes-agent/issues/164027) [Bug]: Desktop sidebar — carrying a chat out to split a pane also reorders the session list `type/bug` `P2` `comp/desktop` `desktop/sessions`
- [#164024](https://github.com/NousResearch/hermes-agent/issues/164024) [Bug] Control-socket-minted session tickets rejected at /api/ws with "unknown ticket" (two ticket stores in the gateway process; documented attach flow can never succeed) `type/bug` `comp/cli` `area/auth` `P2`
- [#164015](https://github.com/NousResearch/hermes-agent/issues/164015) Structured 404s from OpenAI-compatible routers (llama-swap code: not_found) fall through the error classifier and burn retries `type/bug` `comp/agent` `P2` `provider/other`
- [#163760](https://github.com/NousResearch/hermes-agent/issues/163760) [Bug]: Desktop (redesign) - an opened step inside a tool-call group loses its padding and falls out of line with the other steps `type/bug` `P3` `comp/desktop` `desktop/chat`
- [#164009](https://github.com/NousResearch/hermes-agent/issues/164009) [Bug]: Desktop project draft shows the previous profile’s model `type/bug` `P2` `comp/desktop` `area/sessions`
- [#164008](https://github.com/NousResearch/hermes-agent/issues/164008) Desktop: session sidebar shows no chats for a device until switching back to it `type/bug` `P2` `comp/desktop` `area/sessions`
- [#164006](https://github.com/NousResearch/hermes-agent/issues/164006) [Feature]: Desktop (redesign) — the 80px global nav rail has no zero-width state, so an immersive chat is unreachable at wide widths `type/feature` `P3` `comp/desktop` `desktop/shell`
- [#164003](https://github.com/NousResearch/hermes-agent/issues/164003) [Bug]: Desktop (redesign) — Message bubble transparency slider has no effect in the portal shell `type/bug` `tool/file` `P2` `comp/desktop`
- [#164002](https://github.com/NousResearch/hermes-agent/issues/164002) [Feature]: Support OpenAI Native web search for Codex MoA aggregators `type/bug` `comp/agent` `tool/web` `provider/openai`
- [#163995](https://github.com/NousResearch/hermes-agent/issues/163995) [Bug]: Auto-reset/compression continuation session does not inherit the parent's user-set title — it gets re-titled by the LLM `type/bug` `comp/agent` `P2` `area/sessions`
- [#163994](https://github.com/NousResearch/hermes-agent/issues/163994) A mid-thinking send the client retries carries a new submission_id: the message runs twice, or lands minutes late with no pending state shown `type/bug` `P2` `comp/desktop` `area/sessions`
- [#163992](https://github.com/NousResearch/hermes-agent/issues/163992) Desktop: Stop and mid-thinking corrections are parked behind unrelated slow RPCs on the same socket, then lost when the 30 s deadline closes it `type/bug` `comp/gateway` `P2` `comp/tui-gateway`
- [#163987](https://github.com/NousResearch/hermes-agent/issues/163987) [Bug]: prompt-cache generation count does a table lookup for every inactive message row of the session (seconds and ~100 MB of reads per call on long sessions) `type/perf` `P2` `area/sessions`

#### 🔒 Closed Issues
- [#164005](https://github.com/NousResearch/hermes-agent/issues/164005) bug(gemini): stale-stream kill cannot abort hung GeminiNativeClient / GeminiClient / SolsticeClient sockets (tcp_force_closed=0)
- [#164028](https://github.com/NousResearch/hermes-agent/issues/164028) [Bug] Control-socket-minted session tickets rejected at /api/ws with "unknown ticket" (two ticket stores in the gateway process; documented attach flow can never succeed)
- [#164004](https://github.com/NousResearch/hermes-agent/issues/164004) [Bug]: Discord delivers the text reply only after the auto-TTS voice message finishes

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,187 · **Open issues:** 11,784 · **Last push:** <1h ago

On December 4, 2026, vLLM experienced a routine maintenance day with no new releases. However, several significant changes were made through merged pull requests, including the implementation of offset positions for RoBERTa-style encoders and enhanced support for language-backbone LoRA in LFM3-VL. Notable bug fixes were also introduced, such as ensuring explicit zero penalties in gRPC and addressing NaN errors that arose during FlashInfer operations. Among the newly reported issues, a bug regarding top-p sampling being batch-dependent was highlighted as a significant concern that may affect model behavior.

#### ✅ Merged PRs
- [#70577](https://github.com/vllm-project/vllm/pull/70577) [Bugfix][Transformers backend] Offset positions of RoBERTa-style encoders by their padding_idx
- [#71832](https://github.com/vllm-project/vllm/pull/71832) [Doc][AMD] Add Kimi-K3.1-Pro MoRI P/D recipe
- [#71663](https://github.com/vllm-project/vllm/pull/71663) [Rust Frontend] Support repetition detection over gRPC
- [#71156](https://github.com/vllm-project/vllm/pull/71156) [Rust Frontend] Export HiSparseConnector metrics
- [#70649](https://github.com/vllm-project/vllm/pull/70649) [MM] Support mm_device_do_normalize for LLaVA
- [#71491](https://github.com/vllm-project/vllm/pull/71491) [XPU][UT] Use current_platform.device_type in single_pp_stage_test_worker
- [#71653](https://github.com/vllm-project/vllm/pull/71653) [Bugfix][Rust Frontend] Keep explicit zero penalties over gRPC
- [#67145](https://github.com/vllm-project/vllm/pull/67145) [ROCm][Attention] AITER FA: FP8-query prefill attention (use_prefill_query_quantization)
- [#69435](https://github.com/vllm-project/vllm/pull/69435) [LoRA][Perf] Route absorbed MLA kv_b_proj through Punica
- [#71792](https://github.com/vllm-project/vllm/pull/71792) [CI][ROCm] Run Inkling 2 tests from the repository root
- [#71613](https://github.com/vllm-project/vllm/pull/71613) [CI][ROCm] Fill the model info cache in the background at AMD job start
- [#71736](https://github.com/vllm-project/vllm/pull/71736) [LoRA] Support language-backbone LoRA for LFM3-VL
- [#61962](https://github.com/vllm-project/vllm/pull/61962) [AMD][DSV4.1Flash] Quantize MoE activations to MXFP8 before the MoRI dispatch
- [#67506](https://github.com/vllm-project/vllm/pull/67506) [Perf] Batch per-output sample logprobs in EngineCoreOutputs for transport
- [#71527](https://github.com/vllm-project/vllm/pull/71527) [Rust Frontend][gRPC] Report prompt cache counts on the prompt frame
- [#71796](https://github.com/vllm-project/vllm/pull/71796) [Recipe] Kimi-K3.1-Pro: B200 AgentX preset, align with InferenceX#5279
- [#57153](https://github.com/vllm-project/vllm/pull/57153) [Doc] Fix security endpoint inventory: dev-only RL routes, fault_tolerance, metrics
- [#71018](https://github.com/vllm-project/vllm/pull/71018) [Rust Frontend] Add lossless JSON forms for gRPC `Struct` fields
- [#71566](https://github.com/vllm-project/vllm/pull/71566) [Misc][AuxOutput] Warn when missing routed experts refuse KV connector hits
- [#69771](https://github.com/vllm-project/vllm/pull/69771) [RL] Aux outputs: release the samples that share a cache salt one by one
- [#71508](https://github.com/vllm-project/vllm/pull/71508) [CI][XPU] Re-enable test_speculators_correctness.py in Intel CI
- [#66485](https://github.com/vllm-project/vllm/pull/66485) [ROCm][Perf] Use 64 split-KV segments for small decode batches on gfx942
- [#71117](https://github.com/vllm-project/vllm/pull/71117) [Model] Add Ergo support
- [#70913](https://github.com/vllm-project/vllm/pull/70913) [Frontend][Multimodal] Support Azure Blob Storage in features.kwargs_refs
- [#70949](https://github.com/vllm-project/vllm/pull/70949) [Bugfix][EC] Invalidate CPU embeddings on encoder cache reset
- [#53918](https://github.com/vllm-project/vllm/pull/53918) [ROCm][Perf] Enable AITER fuse_qk_norm_rope_kvcache for Gemma4 (head_dim 512 + V-norm)
- [#66484](https://github.com/vllm-project/vllm/pull/66484) [ROCm][Perf] Tune MXFP4 MoE tiles on gfx942
- [#68189](https://github.com/vllm-project/vllm/pull/68189) [Bugfix][ROCm][DSv4.1] Fix online fp8_per_channel on gfx942 with and without --monokernel
- [#66013](https://github.com/vllm-project/vllm/pull/66013) [Bugfix][EPLB] Fix startup hangs with a pipeline stage that has no MoE layers
- [#67532](https://github.com/vllm-project/vllm/pull/67532) [KV Connector][Mooncake] Support KV cache reuse across different PP sizes or layer partitions
- [#71076](https://github.com/vllm-project/vllm/pull/71076) [Perf][EPLB] Avoid duplicate profile buffer allocation and skip NCCL profile reservation for `torch_gloo`
- [#60358](https://github.com/vllm-project/vllm/pull/60358) [ROCm] [Feat] Enable HiSparse on ROCm
- [#71316](https://github.com/vllm-project/vllm/pull/71316) [Bugfix][Model] Nemotron Shortcut: remove GPU syncs from ragged MTP verify in GDP
- [#69378](https://github.com/vllm-project/vllm/pull/69378) [ROCm][Perf] AITER FA: build the extend metadata without a host sync
- [#71560](https://github.com/vllm-project/vllm/pull/71560) [ROCm][Perf][DSv4.1] Build the SWA decode metadata in one or two launches at any batch size on gfx950
- [#71741](https://github.com/vllm-project/vllm/pull/71741) [Recipe] Enable Qwen4-35B-A3B FP8 on M890
- [#70788](https://github.com/vllm-project/vllm/pull/70788) [KV Connector] Update FlexKVConnectorV1 to the current connector API
- [#69539](https://github.com/vllm-project/vllm/pull/69539) [Rust Frontend][gRPC] Stream KV cache events
- [#62530](https://github.com/vllm-project/vllm/pull/62530) [ROCm][CI] Bump the ROCm 10.1 image to torch 2.14
- [#71737](https://github.com/vllm-project/vllm/pull/71737) [Recipe] Add Qwen4-35B-A3B
- [#71525](https://github.com/vllm-project/vllm/pull/71525) [ROCm][Perf][DSv4.1] Use MHCPostOp for the DSpark draft's last post-mix
- [#61310](https://github.com/vllm-project/vllm/pull/61310) [XPU][LoRA] Support FP8 and W4A16 MoE LoRA via XpuFusedMoe hooks

#### 🐛 New Issues
- [#71701](https://github.com/vllm-project/vllm/issues/71701) [Bug]: top-p sampling is still batch-dependent under VLLM_BATCH_INVARIANT=1 after #66792 `batch-invariance` 💬4
- [#71747](https://github.com/vllm-project/vllm/issues/71747) [RFC]: Enable deferred GDN state stores with prefix caching `RFC` `kv-cache-manager` 💬3
- [#71763](https://github.com/vllm-project/vllm/issues/71763) [Bug]: scheduler_reserve_full_isl admits long prompts past the KV cache and preempts them, with chunked prefill 💬3
- [#71690](https://github.com/vllm-project/vllm/issues/71690) [Bug]: FlashInfer all-reduce fallback to backend=trtllm produces NaN / corrupted generations at TP=8 on B200 (SM100) 💬2
- [#71666](https://github.com/vllm-project/vllm/issues/71666) [RFC]: Fine-grained parallelism `RFC` 💬2
- [#71647](https://github.com/vllm-project/vllm/issues/71647) [RFC]: Fused gated-MLP GEMM epilogue `RFC` 💬2
- [#71730](https://github.com/vllm-project/vllm/issues/71730) [Feature]: Let the platform or model allow GQA DCP above tp_size // num_kv_heads 💬1
- [#71723](https://github.com/vllm-project/vllm/issues/71723) [Performance]: count_reasoning_tokens re-parses tool calls, quadratic in the tool argument length `tool-calling` 💬1
- [#71781](https://github.com/vllm-project/vllm/issues/71781) [Bug]: TRITON_ATTN with per-token-head KV quant and a sliding window multiplies the null block's V scale into the output `quantization` 💬1
- [#71658](https://github.com/vllm-project/vllm/issues/71658) [Feature]: Support language-backbone LoRA for LFM3-VL 💬1
- [#71782](https://github.com/vllm-project/vllm/issues/71782) [Bug]: FLEX_ATTENTION multiplies the unwritten tail of each request's last KV block by 0, so NaN there reaches the output 💬1
- [#71790](https://github.com/vllm-project/vllm/issues/71790) [Bug]: NaN logits make structured-output requests fail as "grammar rejected tokens [0]" (HTTP 500), hiding the NaN `structured-output` 💬1
- [#71757](https://github.com/vllm-project/vllm/issues/71757) [Bug]: Tensorizer export looks up the served model alias on Hugging Face for a local model `bug` 💬1
- [#71610](https://github.com/vllm-project/vllm/issues/71610) [Bug]: Qwen3.5 next-token logprobs vary with prefill chunking when FlashInfer GDN CP is enabled `bug` `qwen` 💬1
- [#71623](https://github.com/vllm-project/vllm/issues/71623) [Bug]: --cpu-offload-gb no longer reduces GPU memory for an AWQ (Marlin) model (0.33.0 and 0.34.0; worked in 0.25.1) `quantization` 💬1
- [#71632](https://github.com/vllm-project/vllm/issues/71632) [RFC]: Network-cost-aware EPLB: the rearrangement gate on every platform, topology-aware migration and locality-aware replica selection 💬1
- [#71849](https://github.com/vllm-project/vllm/issues/71849) [Bug]: Hopper FA4 compiles head-dim 512 FP8 KV kernels on the first cached-prefix continuation `quantization`
- [#71829](https://github.com/vllm-project/vllm/issues/71829) [RFC]: Miss-only KV refill and two-layer prefetch for dense decode
- [#71806](https://github.com/vllm-project/vllm/issues/71806) [Bug]: Weight checker can miss an omitted all-zero parameter after reset `bug`
- [#71767](https://github.com/vllm-project/vllm/issues/71767) [Performance]: EPLB profile reservation reserves a full MoE layer that the real P2P transfer path never allocates `performance`
- [#71749](https://github.com/vllm-project/vllm/issues/71749) [Bug]: Rust vllm-bench silently ignores --num-runs and sweep flags for modes it doesn't run `rust`
- [#71731](https://github.com/vllm-project/vllm/issues/71731) [Feature]: Opt-in decode priority for K steps after a large prefill step
- [#71729](https://github.com/vllm-project/vllm/issues/71729) [Feature]: BlockPool hooks for KV connectors: watch reuse of free blocks, prefer consecutive block ids
- [#71728](https://github.com/vllm-project/vllm/issues/71728) [Performance]: FastIncrementalDetokenizer primes the decode stream with the whole prompt
- [#71727](https://github.com/vllm-project/vllm/issues/71727) [Performance]: Send new requests' prompt token ids to workers as an int32 array
- [#71726](https://github.com/vllm-project/vllm/issues/71726) [Performance]: HybridKVCacheCoordinator calls every group's manager per request per step (many Mamba align groups)
- [#71725](https://github.com/vllm-project/vllm/issues/71725) [Feature]: Partial hash hits when the DCP split lives inside the KV cache spec
- [#71724](https://github.com/vllm-project/vllm/issues/71724) [Feature]: Exact segment-cached tokenization for long multi-turn chat prompts
- [#71706](https://github.com/vllm-project/vllm/issues/71706) [Feature]: Support Sirocco-ASR-v1 main checkpoint (HybridAsrForConditionalGeneration)
- [#71688](https://github.com/vllm-project/vllm/issues/71688) [Doc]: Contributing guide test steps fail on CPU with missing tblib
- [#71672](https://github.com/vllm-project/vllm/issues/71672) [Bug]: Audio transcriptions silently ignore top-level no_repeat_ngram_size
- [#71651](https://github.com/vllm-project/vllm/issues/71651) [Bug]: verbose_json transcriptions omit duration-based usage
- [#71643](https://github.com/vllm-project/vllm/issues/71643) [Bug]: _has_module logs a false "was found but failed to import" traceback when a parent package is not installed (torchcodec)
- [#71642](https://github.com/vllm-project/vllm/issues/71642) [Bug]: _copy_runs_kernel takes ~42 ms per copy-on-write on hybrid models with LBNHC: _block_copy_runs splits contiguous pages into 144-byte runs
- [#71638](https://github.com/vllm-project/vllm/issues/71638) [RFC]: Auto-enable FlashInfer PCIe IPC all-reduce for small messages on single-node PCIe hosts with full peer access `RFC`
- [#71630](https://github.com/vllm-project/vllm/issues/71630) [RFC] Carry prompt block hashes in `GenerateRequest`
- [#71600](https://github.com/vllm-project/vllm/issues/71600) [Security] Request remediation and release timeline for 26 Snyk findings in vLLM 0.34.0 `bug`
- [#71588](https://github.com/vllm-project/vllm/issues/71588) [Bug]: Inkling 2 HummingNVFP4Experts.bmm passes tile-padded plan.rows as valid_shape_m instead of routed rows `bug` `quantization` `inkling`
- [#71590](https://github.com/vllm-project/vllm/issues/71590) [Feature]: Option to release the model weights in checkpoint prepare `feature request`

#### 🔒 Closed Issues
- [#49816](https://github.com/vllm-project/vllm/issues/49816) [Feature]: per gpu gpu-memory-utilization
- [#50084](https://github.com/vllm-project/vllm/issues/50084) [Bug]: NVFP4 KV writes V block scales in the SM100 trtllm-gen swizzle unconditionally, silently corrupting the SM120 FlashInfer XQA route
- [#50235](https://github.com/vllm-project/vllm/issues/50235) [Bug]: Kimi-K3 prefix cache miss when prompt length is exactly a 1536-token boundary
- [#50438](https://github.com/vllm-project/vllm/issues/50438) [RFC]: Lookahead-aware prefix-cache hashing for EAGLE-style draft models
- [#50616](https://github.com/vllm-project/vllm/issues/50616) [Bug]: runai_streamer multi-node: aux (non-tensor) files are not pulled on peer nodes
- [#51409](https://github.com/vllm-project/vllm/issues/51409) [Bug]: LoRA set_lora on merged QKV/gate_up raises IndexError when lora_a is a single tensor
- [#49826](https://github.com/vllm-project/vllm/issues/49826) [Bug]: Cross-node Pipeline Parallelism (PP) fails with "invalid device ordinal" at PyNccl warmup on ROCm (AMD RDNA4 / R9700), reproducible on first inference even after context-corruption workaround
- [#50159](https://github.com/vllm-project/vllm/issues/50159) [Bug]: Model Runner V2 + Gemma-4: memory profiler reports ~0.9 GiB more "available KV" than MRv1 → no runtime headroom → CUDA OOM under saturating load (no spec involved); with EAGLE it crashes earlier at cudagraph capture (stable-ABI aten::empty)
- [#50206](https://github.com/vllm-project/vllm/issues/50206) [New Model]: Support GLM-5.2-Vision-NVFP4
- [#50425](https://github.com/vllm-project/vllm/issues/50425) [Bug][PD][Mooncake] Client disconnect on decode node does not release prefill KV cache
- [#50557](https://github.com/vllm-project/vllm/issues/50557) [Bug]: MiniMax-M3-NVFP4 illegal memory access
- [#50577](https://github.com/vllm-project/vllm/issues/50577) [Bug]: AxionML/Gemma-4-12B-NVFP4 fails with shape mismatch in flashinfer_scaled_fp4_mm on RTX 5060 Ti (sm_120)
- [#50781](https://github.com/vllm-project/vllm/issues/50781) FlashInfer MLA decode workspace buffer overflow with decode-context-parallel
- [#57117](https://github.com/vllm-project/vllm/issues/57117) [Doc]: security.md miscategorizes dev-only endpoints as production and omits /fault_tolerance/*, /metrics
- [#49810](https://github.com/vllm-project/vllm/issues/49810) [Bug]: PCP (#46570) broken for non-compress models (GLM-5.2, compress_ratio=1) — multiple crash paths
- [#50031](https://github.com/vllm-project/vllm/issues/50031) [RFC]: Back-pressure detection for KV cache offloading tiers
- [#50158](https://github.com/vllm-project/vllm/issues/50158) [Bug]: EAGLE embed_tokens sharing decision is made per-rank without cross-rank agreement — TP ranks build different drafters (rank0 keeps drafter embeddings, rank1 ties target's); acceptance collapses to ~0.45/draft
- [#50271](https://github.com/vllm-project/vllm/issues/50271) [Bug]: Rust HF benchmark hard-codes the Dataset Viewer endpoint and can stall when it is unreachable
- [#50292](https://github.com/vllm-project/vllm/issues/50292) VLLM_ATTENTION_BACKEND env var is silently ignored — attention_backend= LLM()/EngineArgs kwarg is the only mechanism that works
- [#50433](https://github.com/vllm-project/vllm/issues/50433) [Performance][MooncakeStoreConnector] Overlapping async cold-prefix loads cause duplicate Gets into distinct GPU blocks
- [#50623](https://github.com/vllm-project/vllm/issues/50623) [Bug] gdn_attn: cudagraph padding branch guards on num_decodes but slices by batch_size
- [#50925](https://github.com/vllm-project/vllm/issues/50925) [Bug]: NVFP4 MoE falls back to Marlin on sm_121 (GB10) in published builds, making the model unservable on a unified 121 GiB pool
- [#50953](https://github.com/vllm-project/vllm/issues/50953) [Bug][Rocm] LMcache running issues for the kimik3 Dspark
- [#50954](https://github.com/vllm-project/vllm/issues/50954) [Bug]: System crash: Rust panic loading a tiktoken vocab file with duplicate ranks
- [#51163](https://github.com/vllm-project/vllm/issues/51163) [Bug]: cache_config_info reports block_size=4 despite --block-size 256, and num_gpu_blocks × block_size ≠ kv_cache_size_tokens (DeepSeek-V4, fp8_ds_mla)
- [#58246](https://github.com/vllm-project/vllm/issues/58246) [Bug]: An Anthropic messages test is not compatible with Anthropic SDK 1.x
- [#49783](https://github.com/vllm-project/vllm/issues/49783) [Bug]: DeepGEMM 2.6.x UE8M0 assert - vLLM passes uninitialized FP32 scale-factor padding to the packing kernel
- [#49861](https://github.com/vllm-project/vllm/issues/49861) [Bug]: VLLM_WSL2_ENABLE_PIN_MEMORY=1 is silently ignored on the ROCm platform
- [#49886](https://github.com/vllm-project/vllm/issues/49886) [Bug]: GLM-5.2-NVFP4 produces garbled/incorrect output and hits NotImplementedError in forward_mha on GB10 (SM121a) with FLASHINFER_MLA_SPARSE_SM120
- [#49983](https://github.com/vllm-project/vllm/issues/49983) [Bug]: /metrics returns 500 when PROMETHEUS_MULTIPROC_DIR resolves to a network-backed/mounted volume (TP>1)
- [#50012](https://github.com/vllm-project/vllm/issues/50012) DSpark: num_speculative_tokens < dspark_block_size guard (from #47419) has no corresponding code path — should be a warning
- [#50018](https://github.com/vllm-project/vllm/issues/50018) [CI Failure]: LM Eval Qwen3.5 Models Accuracy issues
- [#50151](https://github.com/vllm-project/vllm/issues/50151) [Feature]: Balanced MoE routing between GPUs
- [#50179](https://github.com/vllm-project/vllm/issues/50179) [Bug]: Multicast check disables the symmetric memory two-shot all-reduce path, which never uses multicast
- [#50184](https://github.com/vllm-project/vllm/issues/50184) [CI Failure]: test_deep_ep_v2_moe FP8 output tolerance failure
- [#50427](https://github.com/vllm-project/vllm/issues/50427) [Bug]: FlexAttention paged K/V offsets overflow int32 once `num_gpu_blocks ≥ 2**31 / (block_size · 2 · num_kv_heads · head_size)` — crash *or* silent wrong output
- [#50430](https://github.com/vllm-project/vllm/issues/50430) [Bug]: vllm hangs at using NCCL message on 8xB200
- [#50454](https://github.com/vllm-project/vllm/issues/50454) [Bug]: EngineCore crash: AssertionError at num_locally_computed_tokens in OffloadingConnector (kv offloading + mamba-hybrid + prefix caching + MTP) on 0.25.1
- [#50963](https://github.com/vllm-project/vllm/issues/50963) [Feature]: shared expert fusion via Flashinfer kernels
- [#51106](https://github.com/vllm-project/vllm/issues/51106) [Bug]: DeepSeek-V4-Flash-0731 crashes on RTX PRO 5000 because FlashInfer cannot reshape a tensor with 0 elements into the shape [0, -1]
- [#51122](https://github.com/vllm-project/vllm/issues/51122) [Bug]: `enable_prompt_embeds` + `enable_lora` on Llama crashes with `illegal memory access` under concurrency
- [#58841](https://github.com/vllm-project/vllm/issues/58841) [Tracking] Gemma4 AITER QK-norm+RoPE+KVCache fusion + RoPE IR-op migration (ROCm)
- [#49752](https://github.com/vllm-project/vllm/issues/49752) [RFC]: vLLM Agentic Coding Readiness Survey
- [#49972](https://github.com/vllm-project/vllm/issues/49972) [Bug]: FT recovery reads residual responses from unconsumed response_mqs after worker failure
- [#50215](https://github.com/vllm-project/vllm/issues/50215) [Installation]: VLLM_PRECOMPILED_WHEEL_COMMIT=nightly is rejected
- [#50217](https://github.com/vllm-project/vllm/issues/50217) [Cleanup] Orphaned SamplingParams.output_text_buffer_length and stale spec-decode startup warning after V0 removal
- [#50245](https://github.com/vllm-project/vllm/issues/50245) [Feature]: Add DFly speculative decoding and D-Cut support
- [#50309](https://github.com/vllm-project/vllm/issues/50309) [Installation]: Regarding unsafe use of pickle
- [#50442](https://github.com/vllm-project/vllm/issues/50442) [Feature]: k3 kvcache-dtype fp8 support on hopper
- [#50509](https://github.com/vllm-project/vllm/issues/50509) [Feature]: Allow an explicit expert override of the startup KV capacity check
- [#50708](https://github.com/vllm-project/vllm/issues/50708) [Bug] Speculative decoding with a large num_speculative_tokens fails with a bare negative max_num_scheduled_tokens instead of naming the flags that fix it
- [#50714](https://github.com/vllm-project/vllm/issues/50714) [Bug]: NixlConnector rejects packed hybrid KV cache after HMA rewrites block size
- [#50860](https://github.com/vllm-project/vllm/issues/50860) [Bug]: Resumable (realtime) sessions retain raw mm_feature.data for every committed frame → unbounded engine-core host memory
- [#50881](https://github.com/vllm-project/vllm/issues/50881) [Bug]: MiniMax-M3 fp8 KV cache on SM80 (A100/A800): coherent with --enforce-eager, garbage under CUDA graphs — root cause + working fix
- [#50968](https://github.com/vllm-project/vllm/issues/50968) [Bug]: Kimi-K2.6 TP=4 segfaults in gptq_marlin_repack on GB200 ARM64 with vLLM 0.26.0
- [#51028](https://github.com/vllm-project/vllm/issues/51028) [Bug]: `SWIGLUOAI_UNINTERLEAVE requires clamp_limit` crash for compressed-tensors W4A4 MXFP4 MoE (blocks MiniMax-M3 MXFP4)
- [#51188](https://github.com/vllm-project/vllm/issues/51188) [Bug]: compressed-tensors models with format: dense sparsity_config fail to load
- [#51211](https://github.com/vllm-project/vllm/issues/51211) Question: content-based LoRA adapter selection (routing from the query, not the request naming the adapter)
- [#71658](https://github.com/vllm-project/vllm/issues/71658) [Feature]: Support language-backbone LoRA for LFM3-VL
- [#69388](https://github.com/vllm-project/vllm/issues/69388) [Bug]: FBGEMM & ModelOpt per-channel FP8 emit kFp8StaticTokenSym, bypassing ROCm AITER linear kernels
- [#69010](https://github.com/vllm-project/vllm/issues/69010) [Feature]: Use Ruff banned-api to block torch.cuda calls

### SGLang (`sgl-project/sglang`)

**Stars:** 39,384 · **Open issues:** 7,884 · **Last push:** <1h ago

There were no new releases for SGLang today, but several important pull requests were merged, enhancing performance and fixing bugs. Notably, performance improvements included tuning the intranode dispatch in deepep and overlapping CUDA-graph memory for the dsv41-flash decode-path projections. Additionally, there were key fixes to relax numerical tolerance for the combined all-reduce push and to match the official sampling schedule for diffusion/ming. On the issue front, a significant bug was reported regarding CUDA initialization at import, causing idle GPUs to remain at boost clocks, which has sparked concern among users.

#### ✅ Merged PRs
- [#51636](https://github.com/sgl-project/sglang/pull/51636) [Perf] dsv41-flash: overlap decode-path projections and cut CUDA-graph memory
- [#54332](https://github.com/sgl-project/sglang/pull/54332) [Fix] comm: Relax numerical tolerance in test_fused_all_reduce_push
- [#51126](https://github.com/sgl-project/sglang/pull/51126) [Perf] [AMD] GLM-5.3-Flash: One FlyDSL kernel for KDA MTP verify on gfx950
- [#49036](https://github.com/sgl-project/sglang/pull/49036) [Perf] [AMD] GLM5.3: Run KDA decode and HIP prefill on a BF16 state pool on gfx950
- [#53026](https://github.com/sgl-project/sglang/pull/53026) [CI] docker: Bump nltk and keep the Cargo cache out of the image
- [#44417](https://github.com/sgl-project/sglang/pull/44417) [Perf] [AMD] GLM-5.3-Flash: Fewer DSA k-pool indexer launches in MTP verify
- [#52236](https://github.com/sgl-project/sglang/pull/52236) [Perf] deepep: tune intranode dispatch and combine SMs on single-node SM100
- [#55211](https://github.com/sgl-project/sglang/pull/55211) [Fix] cookbook: Fix the Qwen4-35B-A3B cookbook checks on main after #55185
- [#55302](https://github.com/sgl-project/sglang/pull/55302) [Doc] cookbook: Add the day-0 exempt list step to the add-model skill
- [#55085](https://github.com/sgl-project/sglang/pull/55085) [Chore] [AMD] aiter: Bump the gfx942/gfx950 pin to 09497204
- [#55283](https://github.com/sgl-project/sglang/pull/55283) [CI] pr-test: Run only the CPU stage for Cookbook command JSON changes
- [#55245](https://github.com/sgl-project/sglang/pull/55245) [Fix] sgl-router: Merge prefill routed experts into the chat choice meta_info under PD
- [#49863](https://github.com/sgl-project/sglang/pull/49863) [Refactor] scheduler: Give the PD queues and preemption the retirer explicitly, and read the PD role from config
- [#53198](https://github.com/sgl-project/sglang/pull/53198) [Feat] mem_cache: Let out-of-tree platforms opt in to --prefill-only-disable-kv-cache
- [#54029](https://github.com/sgl-project/sglang/pull/54029) [Feat] [MLU] runtime: Add graph execution and profiling
- [#54994](https://github.com/sgl-project/sglang/pull/54994) [Fix] diffusion/ming: Match the official sampling schedule and HTTP noise
- [#53521](https://github.com/sgl-project/sglang/pull/53521) [Perf] [NVIDIA] marlin: Compile only the caller's weight type in the Marlin MoE JIT module
- [#52346](https://github.com/sgl-project/sglang/pull/52346) [Fix] diffusion: Gate TP peer partials on a delivered peer write, not the peer-access bit
- [#51843](https://github.com/sgl-project/sglang/pull/51843) [Fix] attn-tp: Run prefill-graph replays unscattered
- [#49963](https://github.com/sgl-project/sglang/pull/49963) [Fix] [AMD] compat: Repair fixture and Torch fallback compatibility
- [#55106](https://github.com/sgl-project/sglang/pull/55106) [Perf] Diffusion: Tile full-context FLUX.2 VAE attention at 2048px on SM103
- [#55097](https://github.com/sgl-project/sglang/pull/55097) [Perf] Diffusion: Fuse resident Anima gated residual normalization on SM103
- [#55112](https://github.com/sgl-project/sglang/pull/55112) [Perf] Diffusion: Fuse the SANA-WM spatial depthwise convolution and rounded GLU on SM100
- [#55096](https://github.com/sgl-project/sglang/pull/55096) [Perf] Diffusion: Fuse the SANA-WM RMSNorm weight epilogue
- [#51596](https://github.com/sgl-project/sglang/pull/51596) [Perf] [NVIDIA] minimax-m3.1: Overlap the routed-input NVFP4 quant with the router GEMM
- [#55172](https://github.com/sgl-project/sglang/pull/55172) [Fix] sgl-router: Merge prefill routed experts into buffered PD OpenAI responses
- [#55206](https://github.com/sgl-project/sglang/pull/55206) [Doc] cookbook: Fix Qwen4 source installation
- [#55119](https://github.com/sgl-project/sglang/pull/55119) [Fix] tests: Give the DSV4 attention mock runner a model scope
- [#55188](https://github.com/sgl-project/sglang/pull/55188) [Doc] cookbook: Verify Qwen4 FP8 on M890 and disable it on 810E
- [#55247](https://github.com/sgl-project/sglang/pull/55247) [CI] permissions: Grant CI access to chunxiaozheng

#### 🐛 New Issues
- [#55056](https://github.com/sgl-project/sglang/issues/55056) [Bug] Main server process initializes CUDA at import, so idle GPUs stay at boost clocks and CUDA_DISABLE_PERF_BOOST can't be set by a flag 💬8
- [#55240](https://github.com/sgl-project/sglang/issues/55240) AMD Qwen4 Day-0 💬1
- [#55298](https://github.com/sgl-project/sglang/issues/55298) [NPU] [Roadmap] Qwen4-35B-A3B Day-0 Support & Optimization on Ascend 950 (arch35) 💬1
- [#55291](https://github.com/sgl-project/sglang/issues/55291) [Bug] Anthropic Messages streaming omits `delta.stop_sequence` when generation reaches `max_tokens` 💬1
- [#55148](https://github.com/sgl-project/sglang/issues/55148) [Bug] mamba state cache: extra_buffer_lazy caps by 4 slots/request while admission spends 5, so requests queue with no warning 💬1
- [#55340](https://github.com/sgl-project/sglang/issues/55340) [Roadmap] Simulation-Accelerated Framework for Closed-Loop Auto-Optimization of LLM Inference
- [#55337](https://github.com/sgl-project/sglang/issues/55337) [Roadmap] Live code update: swap edits into a running engine
- [#55312](https://github.com/sgl-project/sglang/issues/55312) [Roadmap] HiCache: Mooncake placement affinity keeps L3 prefixes readable after losing a segment `roadmap`
- [#55267](https://github.com/sgl-project/sglang/issues/55267) [Bug] Multimodal preprocessing blocks TokenizerManager event loop when mm_processor_worker_num=1
- [#55262](https://github.com/sgl-project/sglang/issues/55262) [Bug] metrics: token_usage on hybrid SSM models tracks the Mamba pool, but its description does not say so
- [#55253](https://github.com/sgl-project/sglang/issues/55253) [Feature] Add native MLX support for /update_weights_from_disk
- [#55167](https://github.com/sgl-project/sglang/issues/55167) [Tracking] Upstream sglang-miles v1.0.0 to main
- [#55207](https://github.com/sgl-project/sglang/issues/55207) [CI] test_serve_backends.py and Lint docs links fail on main: Qwen4-35B-A3B cookbook commands (after #55185)
- [#55196](https://github.com/sgl-project/sglang/issues/55196) [Feature][NPU][DSpark] Follow-up for #52849: Eliminate remaining compact-verify D2H syncs and refactor replay metadata logic
- [#55169](https://github.com/sgl-project/sglang/issues/55169) [Tracking] Remove sglang-mm: one Rust image library, dynamo-multimodal
- [#55113](https://github.com/sgl-project/sglang/issues/55113) [Bug] minimax-m3 tool parser: Optional[int] arguments come back as strings, and non-streaming strips trailing newlines from string values
- [#55108](https://github.com/sgl-project/sglang/issues/55108) [Feature] Serve Amazon Ergo on Hopper (SM90) via W4AFP8 (INT4 experts + FP8 activations)
- [#55090](https://github.com/sgl-project/sglang/issues/55090) [Bug] Llama 3.2 tool-call parser drops the first character of trailing text
- [#55055](https://github.com/sgl-project/sglang/issues/55055) [RFC] Share the API server and make routing policies optional

#### 🔒 Closed Issues
- [#40921](https://github.com/sgl-project/sglang/issues/40921) [Bug] trtllm_mha for both prefill and decode on H200 (SM90) is accepted in v0.5.20 and returns wrong completions (gpt-oss-120b); v0.5.17 refused it; either half alone is correct
- [#31118](https://github.com/sgl-project/sglang/issues/31118) Fix infinite thinking loop caused by cross-chunk tag truncation in Qwen3 streaming
- [#35582](https://github.com/sgl-project/sglang/issues/35582) Qwen-VL: literal vision marker in text is parsed as extra image when request contains an image
- [#53341](https://github.com/sgl-project/sglang/issues/53341) [CI] Nightly Docker images not published since 2026-11-22: build runners moirai-a10-runner-0 and labubu stopped picking up jobs
- [#53149](https://github.com/sgl-project/sglang/issues/53149) Hybrid SWA + state radix cache: windows on state-less nodes outlive prompt-end checkpoint windows, causing full prefix misses in multi-turn workloads
- [#42144](https://github.com/sgl-project/sglang/issues/42144) [Bug] XGrammarGrammarBackend._sanitize_structural_format` skips `optional`, `star`, `plus`, `repeat`, `dispatch`, `token_dispatch` and `token_triggered_tags`, so a `null` `json_schema` inside them is rejected
- [#53738](https://github.com/sgl-project/sglang/issues/53738) [Doc] benchmark_and_profiling.mdx documents --batch for sglang.benchmark.one_batch, but argparse rejects it as ambiguous
- [#42361](https://github.com/sgl-project/sglang/issues/42361) [Bug] DeepSeek V4 Pro loading on Lustre takes 95 minutes despite prefetch; limiting tensor-copy workers reduces it to 3.3 minutes
- [#55026](https://github.com/sgl-project/sglang/issues/55026) [CI] test_tree_attention.py fails on main: FlashAttentionBackend has no attribute device_capability
- [#46293](https://github.com/sgl-project/sglang/issues/46293) [Bug] minimax-m2 streaming: next invoke's parameters overwrite the current call's arguments when one delta spans </invoke>
- [#42459](https://github.com/sgl-project/sglang/issues/42459) [Feature] Upgrade Nsight Compute bundled by the CUDA devel base image
- [#54338](https://github.com/sgl-project/sglang/issues/54338) [Bug] diffusion: MiniMax-H3 with a LoRA fails every request at TP 1 since #52480 ('RowParallelLinearWithLoRA' object has no attribute 'tp_size')
- [#51866](https://github.com/sgl-project/sglang/issues/51866) [Feature] muse-spark: Cap Marlin M blocks at 16 rows for small batches under EP
- [#51865](https://github.com/sgl-project/sglang/issues/51865) [Feature] muse-spark: trtllm_mha is ~12% faster than the default fa3 on H200 (TP8/EP8, FP8 KV, DFLASH)
- [#54592](https://github.com/sgl-project/sglang/issues/54592) [Bug] multimodal: Per-request media cache_salt (#47120) wipes KV prefix cache on every multi-turn image append (fixed by #54426)
- [#55207](https://github.com/sgl-project/sglang/issues/55207) [CI] test_serve_backends.py and Lint docs links fail on main: Qwen4-35B-A3B cookbook commands (after #55185)
- [#53179](https://github.com/sgl-project/sglang/issues/53179) [Bug] Nemotron VL: a text prompt with several images puts every image at the first placeholder
- [#53178](https://github.com/sgl-project/sglang/issues/53178) [Bug] Nemotron 3.5 Super VL: video frames are resized to a 224 px square instead of the checkpoint's aspect-preserving size
- [#53177](https://github.com/sgl-project/sglang/issues/53177) [Bug] Nemotron VL: every video request returns HTTP 500 on the default GPU video decode

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 137,231 · **Open issues:** 2,785 · **Last push:** <1h ago

On December 4, 2026, the llama.cpp library released version 1.1.1, introducing notable features such as support for the Qwen4-35B-A3B model, Amazon-FMR/Ergo (1.1T MoE), and enhancements including clef-omni text capabilities and a reworked decision-model batch API with background tasks in `llama-server`. Significant merged pull requests included optimizations for hexagon's CONV_2D/3D processing and improvements for the Vulkan and RPC subsystems, addressing issues like stale allocation size cache entries. A noteworthy new issue reported concerns illegal memory access with CUDA when using Qwen4-35B-A3B under certain conditions, indicating potential challenges for users migrating to this latest model.

#### 🚀 New Releases
- [v1.1.1](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1) v1.1.1
- [b12977](https://github.com/ggml-org/llama.cpp/releases/tag/b12977) b12977
- [b12974](https://github.com/ggml-org/llama.cpp/releases/tag/b12974) b12974
- [b12973](https://github.com/ggml-org/llama.cpp/releases/tag/b12973) b12973
- [b12972](https://github.com/ggml-org/llama.cpp/releases/tag/b12972) b12972
- [b12971](https://github.com/ggml-org/llama.cpp/releases/tag/b12971) b12971
- [b12969](https://github.com/ggml-org/llama.cpp/releases/tag/b12969) b12969
- [b12966](https://github.com/ggml-org/llama.cpp/releases/tag/b12966) b12966
- [b12963](https://github.com/ggml-org/llama.cpp/releases/tag/b12963) b12963
- [b12962](https://github.com/ggml-org/llama.cpp/releases/tag/b12962) b12962

#### ✅ Merged PRs
- [#29354](https://github.com/ggml-org/llama.cpp/pull/29354) opencl: split ggml-opencl.cpp
- [#33608](https://github.com/ggml-org/llama.cpp/pull/33608) metal : support bf16 K/V and fix the FA kv_rows partial chunks
- [#33463](https://github.com/ggml-org/llama.cpp/pull/33463) cuda : batch contiguous concat slices in one launch
- [#33672](https://github.com/ggml-org/llama.cpp/pull/33672) llama.cpp : bump version to 1.1.1
- [#33670](https://github.com/ggml-org/llama.cpp/pull/33670) sync : ggml
- [#32989](https://github.com/ggml-org/llama.cpp/pull/32989) hexagon: CONV_2D/3D Cin chunking and cost-based tile solver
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

#### 🐛 New Issues
- [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) Misc. bug: CUDA illegal memory access with draft-mtp depth >= 2 on Qwen4-35B-A3B (qwen4exp), MTP replay path 💬3
- [#33631](https://github.com/ggml-org/llama.cpp/issues/33631) Feature Request: show input-layer weights (token_embd, per_layer_token_embd) apart in the memory breakdown 💬2
- [#33662](https://github.com/ggml-org/llama.cpp/issues/33662) Eval bug: fit-params does not accommodate lazy-mode off for UMA devices `bug-unconfirmed` 💬1
- [#33663](https://github.com/ggml-org/llama.cpp/issues/33663) Misc. bug: convert_hf_to_gguf.py: EXAONE 3.x GGUF fails to load (missing attention.layer_norm_rms_epsilon) `bug-unconfirmed`
- [#33680](https://github.com/ggml-org/llama.cpp/issues/33680) Eval bug: CUDA: VMM pool aborts on transient CUDA_ERROR_NOT_READY from cuMemSetAccess `bug-unconfirmed`
- [#33681](https://github.com/ggml-org/llama.cpp/issues/33681) Eval bug: CUDA: VMM pool aborts on transient CUDA_ERROR_NOT_READY from cuMemSetAccess `bug-unconfirmed`
- [#33675](https://github.com/ggml-org/llama.cpp/issues/33675) Misc. bug: load_model pushing an event with legacy progress payload when mmproj_model file starts loading `bug-unconfirmed`
- [#33666](https://github.com/ggml-org/llama.cpp/issues/33666) Feature Request: llama-batched-bench: mixed step test (decode tokens + prompt chunk in same batch) `enhancement`
- [#33667](https://github.com/ggml-org/llama.cpp/issues/33667) Eval bug: Inkling 2 Mini ignores tool_choice "required" (loops until max_tokens) and returns empty content with tool_choice "none" `bug-unconfirmed`
- [#33661](https://github.com/ggml-org/llama.cpp/issues/33661) Misc. bug: convert_hf_to_gguf.py: EXAONE 3.x GGUF fails to load (missing attention.layer_norm_rms_epsilon) `bug-unconfirmed`
- [#33660](https://github.com/ggml-org/llama.cpp/issues/33660) Feature Request: load only a range of layers of a model
- [#33655](https://github.com/ggml-org/llama.cpp/issues/33655) ggml-cpu AMX: buffer freed with free() but allocated with ggml_aligned_malloc (heap corruption on Windows)
- [#33654](https://github.com/ggml-org/llama.cpp/issues/33654) Eval bug: llama4 ignores no_rope_layers and attention_chunk_size; Llama-Guard-4-12B runs 12 of 48 layers without RoPE
- [#33649](https://github.com/ggml-org/llama.cpp/issues/33649) Eval bug: ERNIE-4.5-MoE ignores moe_norm_min (router weight normalization)
- [#33648](https://github.com/ggml-org/llama.cpp/issues/33648) Eval bug: convert_hf_to_gguf.py fails on openai-community/gpt2 and on StableLM with qk_layernorm (both since #18866)
- [#33643](https://github.com/ggml-org/llama.cpp/issues/33643) Misc. bug: control vectors are silently ignored on hy_v4 and hy_v4_flash `bug-unconfirmed`
- [#33637](https://github.com/ggml-org/llama.cpp/issues/33637) Eval bug: HIP tensor split deadlocks in internal AllReduce copy-engine path during long prefill (2x RX 6900 XT, gfx1030)
- [#33635](https://github.com/ggml-org/llama.cpp/issues/33635) Misc. bug: CUDA: flash attention over K/V rows (#29510) is disabled on Volta, so --kv-unified keeps the multi-sequence penalty `bug-unconfirmed`
- [#33634](https://github.com/ggml-org/llama.cpp/issues/33634) Misc. bug: SYCL LIGHTNING_INDEXER returns NaN/inf for q4_0/q4_1/q5_1 K with one oneAPI image only `bug-unconfirmed`
- [#33633](https://github.com/ggml-org/llama.cpp/issues/33633) Misc. bug: SYCL GROUP_NORM ignores ne[3] (test-backend-ops GROUP_NORM ne=[3,1,1,65537] fails) `bug-unconfirmed`
- [#33632](https://github.com/ggml-org/llama.cpp/issues/33632) Eval bug: SYCL tg regression (~18%) on Qwen3.5/3.6 (qwen35, qwen35moe) on Arrow Lake iGPU between 07ba74b and b9fcf77 `bug-unconfirmed`
- [#33630](https://github.com/ggml-org/llama.cpp/issues/33630) Metal: run every kernel at any SIMD-group width (Intel 8/16/32, AMD 64) through a virtual 32-lane simdgroup
- [#33627](https://github.com/ggml-org/llama.cpp/issues/33627) Misc. bug: [UI] Conversation navigation shortcuts conflict with standard macOS text editing shortcuts `bug-unconfirmed`
- [#33625](https://github.com/ggml-org/llama.cpp/issues/33625) Vulkan: pp regression on Radeon 780M (RDNA3 iGPU, RADV) since #32528
- [#33623](https://github.com/ggml-org/llama.cpp/issues/33623) Feature Request: gguf-new-metadata: set or add any scalar metadata key
- [#33616](https://github.com/ggml-org/llama.cpp/issues/33616) Eval bug: Ergo + draft-dspark on Metal: missing t_layer_inp, FP16 overflow NaN in prefill and in draft flash attention

#### 🔒 Closed Issues
- [#30794](https://github.com/ggml-org/llama.cpp/issues/30794) RPC: DeepSeek V4 output degenerates to a repeated token with two RPC workers after a long prompt, and the slot stays corrupted
- [#28814](https://github.com/ggml-org/llama.cpp/issues/28814) Compile bug: Linker error for bin/ggml-rpc-server, LLVM 23 and HIP
- [#28230](https://github.com/ggml-org/llama.cpp/issues/28230) Eval bug: mtmd_helper_bitmap_init_from_buf: failed to decode webp buffer
- [#30759](https://github.com/ggml-org/llama.cpp/issues/30759) Eval bug: Gemma 4 thinking control not working via OpenAI API
- [#32603](https://github.com/ggml-org/llama.cpp/issues/32603) Feature Request: Vulkan support for K/V rows in FLASH_ATTN_EXT
- [#28676](https://github.com/ggml-org/llama.cpp/issues/28676) Eval bug: HIP/ROCm multi-GPU on Windows 11 produces silently corrupted output (fluent gibberish) with gfx1100 + gfx1201 -- single-GPU HIP and dual-GPU Linux HIP are correct
- [#29880](https://github.com/ggml-org/llama.cpp/issues/29880) Eval bug: llama-bench - state_read_data: incompatible V transposition, failed to restore kv cache
- [#30258](https://github.com/ggml-org/llama.cpp/issues/30258) Misc. bug: Smart App Control blocks DLLs in official Windows Vulkan bundles (b11429 / b11535)
- [#30675](https://github.com/ggml-org/llama.cpp/issues/30675) Misc. bug: llama-server: a request can hang for tens of seconds with more keep-alive connections than --threads-http
- [#30841](https://github.com/ggml-org/llama.cpp/issues/30841) Misc. bug: Vulkan GPU device ordering affects PP performance
- [#30888](https://github.com/ggml-org/llama.cpp/issues/30888) Vulkan (AMD, Windows, no ReBAR): DEVICE_LOCAL|HOST_VISIBLE buffers are backed by system memory and exhaust the WDDM shared budget -> vkQueueSubmit returns ErrorOutOfDeviceMemory
- [#33325](https://github.com/ggml-org/llama.cpp/issues/33325) Eval bug: Vulkan: `GGML_ASSERT(tensors[i]->data != NULL && "tensor not allocated")` in `server_slot::prompt_save` on Vulkan when a second request reuses the cached slot (CPU backend works)
- [#30896](https://github.com/ggml-org/llama.cpp/issues/30896) Eval bug: Laguna repeats <assistant> on Metal for ubatches >= 32 tokens (ffn_moe_down input exceeds F16 range)
- [#33663](https://github.com/ggml-org/llama.cpp/issues/33663) Misc. bug: convert_hf_to_gguf.py: EXAONE 3.x GGUF fails to load (missing attention.layer_norm_rms_epsilon)
- [#33680](https://github.com/ggml-org/llama.cpp/issues/33680) Eval bug: CUDA: VMM pool aborts on transient CUDA_ERROR_NOT_READY from cuMemSetAccess
- [#33574](https://github.com/ggml-org/llama.cpp/issues/33574) Misc. bug: gguf_convert_endian.py rejects F64 and integer tensors
- [#33547](https://github.com/ggml-org/llama.cpp/issues/33547) Misc. bug: gguf-set-metadata cannot set a bool field to false

### Ollama (`ollama/ollama`)

**Stars:** 189,077 · **Open issues:** 4,940 · **Last push:** 1h ago

On December 4, 2026, Ollama released version 0.40.21, which included a significant version bump of llama.cpp to b12973 and added support for the sm120 CUDA WOA preset. Key merged features comprised enhancements for the new model and the addition of support for molmo3 grounding in the server architecture. Additionally, documentation updates clarified the licenses field in the show API, enhancing transparency for users. Notably, the new issue #20134 raised concerns about making YaRN optional on qwen3.5, suggesting the need for flexibility in user configurations. Overall, while the day's developments were mostly incremental, the advancements in model support and configuration options are noteworthy.

#### 🚀 New Releases
- [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21) v0.40.21

#### ✅ Merged PRs
- [#20145](https://github.com/ollama/ollama/pull/20145) llama.cpp: version bump b12973
- [#20144](https://github.com/ollama/ollama/pull/20144) New model
- [#20138](https://github.com/ollama/ollama/pull/20138) build: add sm120 to cuda woa preset
- [#20125](https://github.com/ollama/ollama/pull/20125) docs: document licenses field in show api
- [#20133](https://github.com/ollama/ollama/pull/20133) int: log thinking on failure
- [#20131](https://github.com/ollama/ollama/pull/20131) server: add molmo3 grounding support
- [#17058](https://github.com/ollama/ollama/pull/17058) launch: pass fixed local context to Claude Code
- [#20126](https://github.com/ollama/ollama/pull/20126) Add molmo3 model to MLX

#### 🐛 New Issues
- [#20134](https://github.com/ollama/ollama/issues/20134) Make YaRN optional on qwen3.5 / Download older model revisions `feature request` 💬4
- [#20161](https://github.com/ollama/ollama/issues/20161) Ollama Cloud: intermittent prompt cache drops with concurrent sessions `bug` 💬2
- [#20141](https://github.com/ollama/ollama/issues/20141) Qwen2.5-Coder 7B warm-up crashes with bundled CUDA 13 but passes with CUDA 12.8 on RTX 3080 Ti Laptop (WSL2, Ollama 0.40.19) `bug` 💬1
- [#20164](https://github.com/ollama/ollama/issues/20164) Add OMega (omega-harness) to `ollama launch` `feature request`
- [#20154](https://github.com/ollama/ollama/issues/20154) ollama ps under-reports CPU memory when llama-server logs several CPU_Mapped buffers
- [#20153](https://github.com/ollama/ollama/issues/20153) Runner heap grows without bound under short text-only /api/chat requests (qwen3.5:2b with mmproj, macOS, 0.40.19)
- [#20130](https://github.com/ollama/ollama/issues/20130) MLX runner stopped by the scheduler never exits; untracked process holds 99–145 GB until macOS kills it (0.40.19)
- [#20129](https://github.com/ollama/ollama/issues/20129) embeddinggemma fails to load on 0.40.19: wrong number of tensors; expected 316, got 314
- [#20121](https://github.com/ollama/ollama/issues/20121) `ollama launch chatgpt` leaves openai_base_url in ~/.codex/config.toml permanently; Codex app hangs on "Reconnecting… waiting for network" whenever Ollama is not running

#### 🔒 Closed Issues
- [#3839](https://github.com/ollama/ollama/issues/3839) Feature Request: Detect Truncation Due to Exceeding Context Size
- [#20134](https://github.com/ollama/ollama/issues/20134) Make YaRN optional on qwen3.5 / Download older model revisions
- [#5977](https://github.com/ollama/ollama/issues/5977) After changing settings with set, model crashes (sometimes 2/3 of time out of 3 sets of set commands)
- [#3534](https://github.com/ollama/ollama/issues/3534) When I ask a longer question, the output is arbitrary
- [#14964](https://github.com/ollama/ollama/issues/14964) Add capabilities field to /api/tags response
- [#18683](https://github.com/ollama/ollama/issues/18683) [CRITICAL BUG][Billing] Accounts stuck in automated Stripe loop with unresponsive support
- [#20119](https://github.com/ollama/ollama/issues/20119) macOS update not working
- [#13152](https://github.com/ollama/ollama/issues/13152) GPT-OSS: 120B doesnt share between CPU/GPU @ CTX over 8192
- [#10781](https://github.com/ollama/ollama/issues/10781) AMD GPU not being detected in docker ROCm windows 11 RX 7800 XT
- [#9329](https://github.com/ollama/ollama/issues/9329) MultiModality [500] Internal Server Error - {"error":"POST predict: Post \"http://127.0.0.1:54956/completion\": EOF"}
- [#19895](https://github.com/ollama/ollama/issues/19895) subscription roken
- [#20154](https://github.com/ollama/ollama/issues/20154) ollama ps under-reports CPU memory when llama-server logs several CPU_Mapped buffers

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,478 · **Open issues:** 5,888 · **Last push:** <1h ago

Today, LiteLLM released versions v1.114.0-dev.1 and v1.108.24 (LTS), with the latter intended to point users to the latest long-term support updates. Key changes in the merged pull requests included the addition of Lyceum as an OpenAI-compatible provider and a fix that enables custom-priced video generation, enhancing both feature set and usability. Notably, bugs related to JWT requests and cost mapping have been reported, including a critical issue in which concurrent requests for new teams fail with a 401 error. This combination of new features and emerging issues reflects ongoing improvement and user engagement in the LiteLLM ecosystem.

#### 🚀 New Releases
- [v1.114.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-dev.1) v1.114.0-dev.1
- [v1.108.24](https://github.com/BerriAI/litellm/releases/tag/v1.108.24) 1.108.24 (LTS)

#### ✅ Merged PRs
- [#56253](https://github.com/BerriAI/litellm/pull/56253) fix(videos): bill video generation at the custom price set in litellm_params
- [#54831](https://github.com/BerriAI/litellm/pull/54831) feat(mcp): carry named credentials on the server model
- [#53674](https://github.com/BerriAI/litellm/pull/53674) feat(mcp): read profile grants from the admitted caller
- [#56233](https://github.com/BerriAI/litellm/pull/56233) feat(gateway): serve /v1/messages under encrypted_content_affinity
- [#55796](https://github.com/BerriAI/litellm/pull/55796) feat(providers): add Lyceum as an OpenAI-compatible provider
- [#56196](https://github.com/BerriAI/litellm/pull/56196) fix(github-copilot)!: backport sending the GitHub token directly instead of exchanging it to lts/1.108.x
- [#56199](https://github.com/BerriAI/litellm/pull/56199) fix(cost-map): set Baseten GLM-5.4 cached input price to $0.18 per 1M
- [#55716](https://github.com/BerriAI/litellm/pull/55716) fix(otel): honor message redaction and the mask flags on Langfuse OTel v2 observations
- [#56107](https://github.com/BerriAI/litellm/pull/56107) feat(ui): show gateway Wrapped recap to proxy admins after upgrade
- [#56137](https://github.com/BerriAI/litellm/pull/56137) refactor(agents): rename _forget_bindings to _evict_cached_bindings
- [#55868](https://github.com/BerriAI/litellm/pull/55868) fix(otel): honour OTEL_METRIC_EXPORT_INTERVAL for the OTel metric readers
- [#56113](https://github.com/BerriAI/litellm/pull/56113) fix(alerts): route budget refusals through shared policies
- [#56181](https://github.com/BerriAI/litellm/pull/56181) fix(github_copilot): backport GHE.com host and custom GitHub client ID for per-user connections to lts/1.108.x (#47610, #50116)
- [#56165](https://github.com/BerriAI/litellm/pull/56165) ci: cap outside contributor PRs at 20 changed files
- [#56146](https://github.com/BerriAI/litellm/pull/56146) fix(responses): refuse by-id response calls for Azure AI Claude with a clear not supported error
- [#56078](https://github.com/BerriAI/litellm/pull/56078) fix(cost-map): add Databricks priority rates for 13 open rows, the Grok promotional price and long context rates, and the databricks-claude-sonnet-4-5 retirement date
- [#56130](https://github.com/BerriAI/litellm/pull/56130) ci: remove the issue classifier and duplicate issue check workflows
- [#56158](https://github.com/BerriAI/litellm/pull/56158) fix(cost-map): point gpt-sol-latest and gpt-astra-latest at GPT-6.2
- [#56135](https://github.com/BerriAI/litellm/pull/56135) test(integration): stop the batch poller from consuming scripted Bedrock job statuses
- [#56141](https://github.com/BerriAI/litellm/pull/56141) test(integration): stop the slow-input health check from failing the stream partition test on busy runners
- [#56139](https://github.com/BerriAI/litellm/pull/56139) test(integration): keep a background retry loop from spanning provider recovery in the batch output refresh test
- [#56117](https://github.com/BerriAI/litellm/pull/56117) fix(logging): account for every code interpreter model round
- [#56075](https://github.com/BerriAI/litellm/pull/56075) fix(proxy): copy a shared budget row when a project edits its budget limits
- [#56142](https://github.com/BerriAI/litellm/pull/56142) chore: bump versions on main
- [#56091](https://github.com/BerriAI/litellm/pull/56091) feat(cost-map): add 43 more fal 3D endpoints priced from fal's billable units header
- [#54171](https://github.com/BerriAI/litellm/pull/54171) fix(router): count least-busy calls under the deployment's group and free rejected pass-through calls
- [#55450](https://github.com/BerriAI/litellm/pull/55450) feat(router): count billed failures against router-core token limits
- [#53604](https://github.com/BerriAI/litellm/pull/53604) refactor(agents): scope cached bindings to their identity provider
- [#56082](https://github.com/BerriAI/litellm/pull/56082) build(docker): refresh the Wolfi base image for OpenSSL 4.0.4
- [#55855](https://github.com/BerriAI/litellm/pull/55855) fix(images): accept native b64_json on Gemini image edits, Bedrock and Azure AI FLUX image generation
- [#56129](https://github.com/BerriAI/litellm/pull/56129) fix(wandb): set DeepSeek V4.1-Flash output price to $0.59 per 1M
- [#56123](https://github.com/BerriAI/litellm/pull/56123) test(cost): expect whitespace-inclusive speech cost on the tts-next cost tracking cases
- [#56115](https://github.com/BerriAI/litellm/pull/56115) fix(deepinfra): bill token-priced rerank deployments for input tokens
- [#55339](https://github.com/BerriAI/litellm/pull/55339) fix(rate-limits): charge and enforce the team PTU share on Responses WebSocket turns
- [#56055](https://github.com/BerriAI/litellm/pull/56055) fix(proxy): retain model attribution in spend logs without router metadata
- [#55401](https://github.com/BerriAI/litellm/pull/55401) test(e2e): add three-turn prompt cache growth tests for GPT models on OpenAI, Azure and Bedrock
- [#55668](https://github.com/BerriAI/litellm/pull/55668) refactor(rust): share warn-once key tracking as FirstSeen in core-utils
- [#56110](https://github.com/BerriAI/litellm/pull/56110) fix(cost): set the SDK stream wrapper's response_cost once the stream ends (lts/1.108.x)
- [#55723](https://github.com/BerriAI/litellm/pull/55723) fix(cost): set the SDK stream wrapper's response_cost once the stream ends
- [#56090](https://github.com/BerriAI/litellm/pull/56090) fix(proxy): include the interaction cost in completed status responses
- [#56031](https://github.com/BerriAI/litellm/pull/56031) fix(proxy): preserve local TPM errors for dictionary fallbacks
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

#### 🐛 New Issues
- [#55999](https://github.com/BerriAI/litellm/issues/55999) [Bug]: vertex_ai deepseek-v4.1-flash(-1017)-maas cost map rows set max_output_tokens = full context window (1048576), every capped request returns 400 `bug` `llm translation` 💬2
- [#56241](https://github.com/BerriAI/litellm/issues/56241) [Bug]: POST /assemblyai/v2/upload with binary body returns 500 (UnicodeDecodeError in assemblyai_proxy_route) `llm translation` 💬1
- [#56003](https://github.com/BerriAI/litellm/issues/56003) [Bug]: prompt compression leaves single-line messages untruncated, so the request stays far over the compression target 💬1
- [#56215](https://github.com/BerriAI/litellm/issues/56215) [Bug]: /reload/model_cost_map says success while LITELLM_LOCAL_MODEL_COST_MAP=True makes it a no-op 💬1
- [#56174](https://github.com/BerriAI/litellm/issues/56174) [Bug]: Budget window unit test fails when the host timezone is not UTC 💬1
- [#56170](https://github.com/BerriAI/litellm/issues/56170) [Bug]: Unit tests that write sys.executable fail when the checkout path contains a space `llm translation` 💬1
- [#56119](https://github.com/BerriAI/litellm/issues/56119) [Bug]: streaming_end_of_stream_only guardrails rescan the whole stream on every chunk - blocks event loop `bug` `llm translation` 💬1
- [#56010](https://github.com/BerriAI/litellm/issues/56010) [Bug]: 1.112.0 native DB pool rejects Cloud SQL server certs (SAN ends in a dot), so every keyed request returns 503 no_db_connection 💬1
- [#56261](https://github.com/BerriAI/litellm/issues/56261) [Bug]: Concurrent first JWT requests for a new team fail with 401 under `team_id_upsert` `llm translation`
- [#56260](https://github.com/BerriAI/litellm/issues/56260) [Bug]: Native SQLx pool sends an empty `options` startup parameter, and the Supabase pooler (Supavisor) refuses the connection
- [#56251](https://github.com/BerriAI/litellm/issues/56251) [Bug]: /v1/videos cost is $0 for a custom OpenAI-compatible video model despite output_cost_per_second set on the deployment `llm translation`
- [#56252](https://github.com/BerriAI/litellm/issues/56252) [Bug]: image generation/edit fail when a deployment's timeout is a string ("300" or ""), as saved by the UI `llm translation`
- [#56237](https://github.com/BerriAI/litellm/issues/56237) [Bug]: Nova Sonic realtime returns 403 because LiteLLM drops the Origin header `llm translation`
- [#55988](https://github.com/BerriAI/litellm/issues/55988) [Feature]: Add native Gnani AI Evon v3.5 LLM support `llm translation`
- [#56219](https://github.com/BerriAI/litellm/issues/56219) [Feature]: Pi harness option to pass Pi's native --no-context-files
- [#56217](https://github.com/BerriAI/litellm/issues/56217) [Feature]: PATCH /model/{id}/update: a way to remove model_info keys (model_info_to_remove) `llm translation`
- [#56216](https://github.com/BerriAI/litellm/issues/56216) [Bug]: CostBreakdown.input_cost is documented as non-cached only but includes cache read/write cost `llm translation`
- [#56214](https://github.com/BerriAI/litellm/issues/56214) [Bug]: off_peak_pricing hours_utc "16:30-24:00" is accepted but silently never applies `llm translation`
- [#56212](https://github.com/BerriAI/litellm/issues/56212) [Bug]: Health check history `response_time_ms` is not the probe latency; no `model_id` filter `llm translation`
- [#56213](https://github.com/BerriAI/litellm/issues/56213) [Bug]: base_model from another provider's catalog gives a custom-priced deployment no cache rates `llm translation`
- [#56211](https://github.com/BerriAI/litellm/issues/56211) [Feature]: Give the "Model is blocked" refusal a stable error code, distinct from an upstream 403 `llm translation`
- [#56210](https://github.com/BerriAI/litellm/issues/56210) [Bug]: /model/info ignores litellm_params.custom_llm_provider when enriching a row from the cost map `llm translation`
- [#56208](https://github.com/BerriAI/litellm/issues/56208) [Bug]: `responses` health check probe drops the bounded `max_tokens`, sends no `max_output_tokens` `llm translation`
- [#56209](https://github.com/BerriAI/litellm/issues/56209) [Bug]: No way to turn off the DB response cache; Caching page save drops `mode`
- [#56207](https://github.com/BerriAI/litellm/issues/56207) [Bug]: tool_choice rejected for gpt-5/gpt-6 names missing from the cost map, model_info ignored `llm translation`
- [#56206](https://github.com/BerriAI/litellm/issues/56206) [Bug]: Bedrock Converse Claude: foreign thinking signature 400s, no strip-and-retry like invoke `llm translation`
- [#56205](https://github.com/BerriAI/litellm/issues/56205) [Bug]: Response cache key ignores call type: /v1/messages cache hit returns a chat.completion body `llm translation`
- [#56186](https://github.com/BerriAI/litellm/issues/56186) [Feature]: Official first-party Kling AI (Global) video/image provider & OAuth 2.1 MCP Gateway preset
- [#56132](https://github.com/BerriAI/litellm/issues/56132) [Bug]: Prompt injection detection silently allows requests through if an error happens
- [#56028](https://github.com/BerriAI/litellm/issues/56028) [Bug]: response_obj.model and standard_logging_object hand a CustomLogger the served model without streaming and the requested model with it `llm translation`
- [#56052](https://github.com/BerriAI/litellm/issues/56052) [Bug]: litellm-non_root image not published for any release after v1.110.4 (v1.111.x / v1.112.x missing)
- [#56051](https://github.com/BerriAI/litellm/issues/56051) [Feature]: Option to keep API-equivalent cost for Claude subscription OAuth requests (opt out of $0 allowance pricing from #52901) `llm translation` `claude code`
- [#56041](https://github.com/BerriAI/litellm/issues/56041) [Feature]: Admin UI: show deployment count and source (api_base) per model in the Models page `enhancement` `llm translation`
- [#56036](https://github.com/BerriAI/litellm/issues/56036) Team budgets can't be capped by working hours, so local models get overloaded
- [#56026](https://github.com/BerriAI/litellm/issues/56026) [Bug]: fallback_on_unsupported_params=false is not honored after the first failover hop `llm translation`
- [#56024](https://github.com/BerriAI/litellm/issues/56024) [Feature]: Support map-based envVars (or shared envVars) in componentized Helm chart
- [#56017](https://github.com/BerriAI/litellm/issues/56017) [Bug]: cancel_on_disconnect leaves a TLS upstream connection open for 30 s on non-streaming requests `bug` `llm translation`
- [#56014](https://github.com/BerriAI/litellm/issues/56014) [Bug]: MCP gateway never re-initializes a persistent upstream session after upstream returns 404 "Session not found" `bug`
- [#56001](https://github.com/BerriAI/litellm/issues/56001) [Bug]: Logs page reads every spend log row in its window, so busy proxies hit the 30s read limit `llm translation`
- [#55989](https://github.com/BerriAI/litellm/issues/55989) [Bug]: Azure Managed Redis Workload Identity fails in native Rust Redis stores `bug` `llm translation`

#### 🔒 Closed Issues
- [#29142](https://github.com/BerriAI/litellm/issues/29142) [Bug]: Cross-end-user budget leak: cached UserAPIKeyAuth retains per-request end_user_max_budget across requests sharing one virtual key
- [#54315](https://github.com/BerriAI/litellm/issues/54315) [Bug]: JSONDecodeError in litellm/llms/ollama/chat/transformation.py
- [#55999](https://github.com/BerriAI/litellm/issues/55999) [Bug]: vertex_ai deepseek-v4.1-flash(-1017)-maas cost map rows set max_output_tokens = full context window (1048576), every capped request returns 400
- [#38052](https://github.com/BerriAI/litellm/issues/38052) OTel v2: metric reader hardcodes a 5s export interval; with cumulative histograms (#35060) every series is re-shipped 12×/min regardless of traffic
- [#38629](https://github.com/BerriAI/litellm/issues/38629) [Bug]: team model access is enforced at request time but not at /key/generate, and /key/update validates the pre-update model list
- [#49369](https://github.com/BerriAI/litellm/issues/49369) [Bug]: SDK stream wrapper response_cost stays at 0.0 after exhaustion despite priceable usage
- [#38610](https://github.com/BerriAI/litellm/issues/38610) [Bug]: /v1/messages stream answers 200 with message_start and an SSE error chunk when the fallback also fails before content
- [#55919](https://github.com/BerriAI/litellm/issues/55919) [Bug]: Responses API refuses reasoning.effort once a Router registers the model
- [#54848](https://github.com/BerriAI/litellm/issues/54848) [Bug]: code_interpreter interception logs the follow-up usage on the outer call; responses double-counts it, chat drops the first model call (v1.109.0)
- [#55900](https://github.com/BerriAI/litellm/issues/55900) [Bug]: Spend logs drop known model or deployment attribution on calls without router metadata
- [#38635](https://github.com/BerriAI/litellm/issues/38635) [Bug]: gpt-live-transcribe is not accessible through lite llm
- [#55899](https://github.com/BerriAI/litellm/issues/55899) [Bug]: Completed Google Interactions status responses omit usage.cost
- [#56010](https://github.com/BerriAI/litellm/issues/56010) [Bug]: 1.112.0 native DB pool rejects Cloud SQL server certs (SAN ends in a dot), so every keyed request returns 503 no_db_connection
- [#55901](https://github.com/BerriAI/litellm/issues/55901) [Bug]: A scheduled budget reset can apply after the budget configuration changes
- [#55894](https://github.com/BerriAI/litellm/issues/55894) key_generation_settings.required_params is bypassed by explicitly sending team_id: null - the official dashboard sends exactly this
- [#55984](https://github.com/BerriAI/litellm/issues/55984) [Bug]: Missing Azure AI Data Zone prices for grok-4-1-fast-reasoning (azure_ai/us/, azure_ai/eu/)
- [#56251](https://github.com/BerriAI/litellm/issues/56251) [Bug]: /v1/videos cost is $0 for a custom OpenAI-compatible video model despite output_cost_per_second set on the deployment
- [#55837](https://github.com/BerriAI/litellm/issues/55837) [Bug]: Regression in v1.103.2 — GET/DELETE /v1/responses/{id} returns unclear error
- [#54912](https://github.com/BerriAI/litellm/issues/54912) [Bug]: DeepInfra rerank always costs $0 because its per-token billing is priced per search
- [#56028](https://github.com/BerriAI/litellm/issues/56028) [Bug]: response_obj.model and standard_logging_object hand a CustomLogger the served model without streaming and the requested model with it

### Unsloth (`unslothai/unsloth`)

**Stars:** 80,782 · **Open issues:** 708 · **Last push:** <1h ago

On December 4, 2026, Unsloth released v0.1.929-beta, featuring the highly anticipated Qwen4 35B-A3B model, which includes enhanced vision capabilities and a context length of 1 million tokens, all while utilizing just around 9.3 GB of RAM/VRAM for local running via Dynamic GGUFs. Key merged features included enhancements to model training and handling, like the update to load tokenizers more effectively and the new layout for the Studio settings that improves user experience. Significant bug fixes addressed issues with the OpenAI text-to-speech functionality and Studio chat settings persistence. Among the new issues reported, the bug regarding the silence of the training process due to bf16 tl.fma in the RoPE kernel on Intel LTS drivers has drawn particular attention.

#### 🚀 New Releases
- [v0.1.929-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) Qwen4 is here!
- [v0.1.928-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.928-beta) Qwen4
- [v0.1.927-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.927-beta) Qwen4

#### ✅ Merged PRs
- [#21239](https://github.com/unslothai/unsloth/pull/21239) Studio: expose pre-load Context Length in Run settings and OOM toast after failed model loads
- [#21365](https://github.com/unslothai/unsloth/pull/21365) Studio ROCm: widen weight-only int8 in one pass on Windows without Triton
- [#21330](https://github.com/unslothai/unsloth/pull/21330) Qwen4-35B-A3B: VLM processor and chat template without remote code, qwen4_moe packing and LoRA GGUF names
- [#21340](https://github.com/unslothai/unsloth/pull/21340) Qwen4-35B-A3B from its Hub id: load the tokenizer-compat tokenizer when the root one cannot be built
- [#21369](https://github.com/unslothai/unsloth/pull/21369) Keep Qwen4 MoE decoder layers out of block compile until checkpoint recompute matches
- [#21368](https://github.com/unslothai/unsloth/pull/21368) NVFP4 decode GEMV: cap the default rows at 4 on Triton < 3.3 (T4 torch 2.6 was 0.83x at 5-8 rows)
- [#21367](https://github.com/unslothai/unsloth/pull/21367) test_image_batch_any_card: wait for both verdict lookups instead of a fixed 0.3 s sleep
- [#21357](https://github.com/unslothai/unsloth/pull/21357) SR GPU tests: follow the multi-tensor route that #21228 added
- [#21370](https://github.com/unslothai/unsloth/pull/21370) Studio: make the llama.cpp engine settings findable in Settings search
- [#20939](https://github.com/unslothai/unsloth/pull/20939) Fix OpenAI text-to-speech in Studio
- [#21364](https://github.com/unslothai/unsloth/pull/21364) test_gguf_split_hub_shards: start each test from fresh hub options so an earlier local_files_only load cannot leak in
- [#20942](https://github.com/unslothai/unsloth/pull/20942) Studio: stop CPT runs that train turned-off projections
- [#21360](https://github.com/unslothai/unsloth/pull/21360) CI apt helper: test the mirror list with here-strings so pipefail cannot turn a match into a miss
- [#21356](https://github.com/unslothai/unsloth/pull/21356) Fix two tests red on main: tokenizer-compat revision check and an unencoded read_text
- [#20932](https://github.com/unslothai/unsloth/pull/20932) Studio: wait for the selected knowledge base to finish indexing
- [#21363](https://github.com/unslothai/unsloth/pull/21363) Studio: do not warn when the vision projector runs on the CPU
- [#21358](https://github.com/unslothai/unsloth/pull/21358) Fix test_optimized_precision_conflicts after #21326: carry stdlib-built globals into the extracted check
- [#21352](https://github.com/unslothai/unsloth/pull/21352) Tokenizer load tests: follow the tokenizer-compat fallback from #21340
- [#21359](https://github.com/unslothai/unsloth/pull/21359) README: refresh the Unsloth Desktop hero image
- [#21327](https://github.com/unslothai/unsloth/pull/21327) Studio video: load a bare GGUF repo's default denoiser; name a read-only or full disk when the LTX-2.5 sidecar cannot be built
- [#21333](https://github.com/unslothai/unsloth/pull/21333) Studio FP8: launch the fused Triton GEMM through an opaque op in compiled graphs
- [#21351](https://github.com/unslothai/unsloth/pull/21351) Library route tests: keep the real system-folder check on every OS
- [#21355](https://github.com/unslothai/unsloth/pull/21355) README: new Unsloth Desktop hero image with Qwen4
- [#21349](https://github.com/unslothai/unsloth/pull/21349) Bump installer pins to unsloth 2026.12.3 and unsloth-zoo 2026.12.2
- [#21344](https://github.com/unslothai/unsloth/pull/21344) Studio: size Windows discrete GPU loads to the free system commit
- [#21346](https://github.com/unslothai/unsloth/pull/21346) Studio: keep tool caches and compaction transcripts out of the Library
- [#21342](https://github.com/unslothai/unsloth/pull/21342) Studio: flat composer + button until hover, and drop the permission pill's extra padding
- [#21345](https://github.com/unslothai/unsloth/pull/21345) Studio: hide the transcript behind the composer's corners while a tool status shows
- [#21347](https://github.com/unslothai/unsloth/pull/21347) Studio: trim the Recent sort comments that missed #21334
- [#21343](https://github.com/unslothai/unsloth/pull/21343) Drop the duplicate _COMPUTE_BUFFER_ALLOC_FAILED_RE left by two merges
- [#21206](https://github.com/unslothai/unsloth/pull/21206) Native FSDP2: resume torchao 8-bit / 4-bit Adam state from its own optimizer.pt
- [#21339](https://github.com/unslothai/unsloth/pull/21339) Loader: name transformers 5.26.0 as the minimum for Qwen4 MoE (Qwen4-35B-A3B)
- [#21338](https://github.com/unslothai/unsloth/pull/21338) Count the partial expert-spill raise in the micro-batch re-derivation tripwire
- [#21329](https://github.com/unslothai/unsloth/pull/21329) Studio on Windows: warn before launch when GPU commit would exhaust the commit limit
- [#21335](https://github.com/unslothai/unsloth/pull/21335) fix(studio): convert mlx-lm Qwen4-MoE MLX checkpoints on mlx-vlm with native qwen4_moe
- [#21336](https://github.com/unslothai/unsloth/pull/21336) Studio: add a little left padding to the composer permission pill
- [#21337](https://github.com/unslothai/unsloth/pull/21337) Studio: keep the thread scrollbar's end visible below the composer
- [#21334](https://github.com/unslothai/unsloth/pull/21334) Studio: sort Recent models by the newer of last download and last load
- [#21331](https://github.com/unslothai/unsloth/pull/21331) Studio: an out-of-memory startup abort is not a flash-attention crash
- [#21332](https://github.com/unslothai/unsloth/pull/21332) Studio: keep vision tower keys out of the mlx-lm Qwen4 layout conversion
- [#21324](https://github.com/unslothai/unsloth/pull/21324) LoRA GGUF export: target the base GGUF's fused tensors (attn_qkv_gate, ssm_beta_alpha)
- [#21311](https://github.com/unslothai/unsloth/pull/21311) Studio: keep the spilled Auto context and the ubatch 2048 raise together
- [#21325](https://github.com/unslothai/unsloth/pull/21325) GGUF tokenizer: split qwen4 / qwen35 GGUFs like Qwen3.5's tokenizer.json
- [#21326](https://github.com/unslothai/unsloth/pull/21326) Split GGUF by repo id: fetch the other shards into the same Hub snapshot
- [#21322](https://github.com/unslothai/unsloth/pull/21322) Composer dock: find the tool status row by walking the form children
- [#21328](https://github.com/unslothai/unsloth/pull/21328) Studio: loop guard sampling for Qwen4 1-bit and IQ2_XXS quants
- [#21319](https://github.com/unslothai/unsloth/pull/21319) Studio: start Qwen4 at high reasoning effort with preserve thinking on
- [#21313](https://github.com/unslothai/unsloth/pull/21313) fix(studio): load mlx-lm-converted Qwen4-MoE MLX checkpoints through mlx-vlm
- [#21318](https://github.com/unslothai/unsloth/pull/21318) Keep live tool status above queued chat messages
- [#21315](https://github.com/unslothai/unsloth/pull/21315) Studio: keep the Engram Table row for On Device quants pinned to a cache snapshot
- [#21310](https://github.com/unslothai/unsloth/pull/21310) Studio: tell Qwen4 apart by the model's own name, not its folders
- [#21312](https://github.com/unslothai/unsloth/pull/21312) README: add Qwen4 and use it in the unsloth start example
- [#21309](https://github.com/unslothai/unsloth/pull/21309) Studio: a spilled Qwen4 keeps its MTP head only while half its experts stay on the GPU
- [#21303](https://github.com/unslothai/unsloth/pull/21303) Make the S3 parallel audio early-stop test independent of thread scheduling
- [#21282](https://github.com/unslothai/unsloth/pull/21282) Core zoo: run the unsloth_zoo suite as two file shards per combo, which neared its 65 minute cap
- [#21308](https://github.com/unslothai/unsloth/pull/21308) GGUF packed: share one compiled block graph above 4 type mixes
- [#21306](https://github.com/unslothai/unsloth/pull/21306) Studio: Qwen4 keeps its MTP head on fewer slots before it pays context
- [#21301](https://github.com/unslothai/unsloth/pull/21301) Make the FSDP2 sub-mesh bnb optimizer test bit-reproducible across pairs
- [#21305](https://github.com/unslothai/unsloth/pull/21305) Bump installer pins to unsloth 2026.12.1 and unsloth-zoo 2026.12.1
- [#21304](https://github.com/unslothai/unsloth/pull/21304) Studio: Auto context shrinks to keep the Qwen4 MTP head
- [#21302](https://github.com/unslothai/unsloth/pull/21302) Studio: keep the Qwen4 MTP head on when experts spill, and price it
- [#21298](https://github.com/unslothai/unsloth/pull/21298) Studio: keep </think> on plain text replies when it is a special token
- [#21293](https://github.com/unslothai/unsloth/pull/21293) Refuse network-share paths named by cached diffusion manifests, ModelScope adapter configs and audio metadata
- [#21289](https://github.com/unslothai/unsloth/pull/21289) Studio: managed tool processes cannot connect to the Blender MCP bridge port
- [#21291](https://github.com/unslothai/unsloth/pull/21291) scan_packages: read a .pth past a leading UTF-8 BOM, as Python 3.13+ does
- [#21269](https://github.com/unslothai/unsloth/pull/21269) Studio: count the qwen4exp indexer KV cache and compute buffer in the VRAM estimate
- [#21292](https://github.com/unslothai/unsloth/pull/21292) Studio: support Engram table swaps for single-file GGUF quants
- [#21297](https://github.com/unslothai/unsloth/pull/21297) Studio: size the Auto context of a spilling MoE, and drop an unused embedded Qwen4 MTP head from the fit
- [#21300](https://github.com/unslothai/unsloth/pull/21300) Studio: default MTP draft depth 2 for Qwen4
- [#21288](https://github.com/unslothai/unsloth/pull/21288) unsloth eval: refuse adapter_model.bin on torch < 2.6 with the hf backend
- [#21285](https://github.com/unslothai/unsloth/pull/21285) Studio: stop flagging GGUFs for offloading when only their lookup tables exceed VRAM
- [#21278](https://github.com/unslothai/unsloth/pull/21278) Studio frontend: bump node-forge to 1.4.4 and DOMPurify to 3.4.18
- [#21281](https://github.com/unslothai/unsloth/pull/21281) Add Qwen4 MoE support for Mac via mlx-lm / mlx-vlm patch
- [#21286](https://github.com/unslothai/unsloth/pull/21286) Studio: default Qwen4 to Qwen's recommended thinking-mode sampling
- [#21274](https://github.com/unslothai/unsloth/pull/21274) adam8bit_blockwise: comment the DTYPE constexpr of _write_weight
- [#21276](https://github.com/unslothai/unsloth/pull/21276) Fit browser tool results to the remaining chat context
- [#21256](https://github.com/unslothai/unsloth/pull/21256) GGUF LoRA: from_pretrained(adapter_dir) reloads the GGUF the adapter was trained on (Qwen3.8-Flash-Next)
- [#21284](https://github.com/unslothai/unsloth/pull/21284) Studio: move Inference engine into Advanced settings
- [#21273](https://github.com/unslothai/unsloth/pull/21273) Bump the cargo-tauri group in /studio/src-tauri with 4 updates
- [#21272](https://github.com/unslothai/unsloth/pull/21272) Backend CI: move a third of the rest shard into rest-3, which ran into its 2100 s timeout
- [#21275](https://github.com/unslothai/unsloth/pull/21275) CI apt helper: finish an interrupted dpkg at the start of each retry, once the orphaned attempt let go of the lock
- [#21270](https://github.com/unslothai/unsloth/pull/21270) Studio FP8 per-row quant: answer is_compiling per thread, so a background compile keeps renders on the fast path
- [#20451](https://github.com/unslothai/unsloth/pull/20451) fix(studio): skip futile flash-attn retry on heap corruption, keep PAL defaults out of llama-server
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

#### 🐛 New Issues
- [#21204](https://github.com/unslothai/unsloth/issues/21204) Auto selects DSpark and slows down Inkling 2 Mini decode on a 12 GB RTX 4070 💬1
- [#21372](https://github.com/unslothai/unsloth/issues/21372) [Bug] Some Gemini 3 models: Penalty is not enabled for this model (INVALID_ARGUMENT) `feature request` `bug` 💬1
- [#21244](https://github.com/unslothai/unsloth/issues/21244) [Bug] XPU: bf16 tl.fma in RoPE kernel kills the training process silently (exit code 8) on Intel LTS drivers `feature request` `bug` 💬1
- [#21189](https://github.com/unslothai/unsloth/issues/21189) [Feature][Feature] Hide Delete chat by default (favor Archive) & auto-delete archived chats after 30 days `feature request` 💬1
- [#21375](https://github.com/unslothai/unsloth/issues/21375) Studio (macOS): Kokoro 82M from `audio-cpp/audio.cpp-gguf` disappears after download — `resolve()` returns None for umbrella model id
- [#21316](https://github.com/unslothai/unsloth/issues/21316) [Bug] Studio read_skill returns the wrong file when a resource name starts with a space
- [#21290](https://github.com/unslothai/unsloth/issues/21290) [Feature]: Add an adblocker such as Ublock Origin to the Unsloth Browser `feature request`
- [#21283](https://github.com/unslothai/unsloth/issues/21283) [Bug] Chat settings are not persisted when switching chats in Desktop app
- [#21280](https://github.com/unslothai/unsloth/issues/21280) [Bug] Download of sandbox-created files fails in non-Full-access chats
- [#21279](https://github.com/unslothai/unsloth/issues/21279) DecisionTrainer gives the ordinal loss less weight when score questions share a microbatch
- [#21277](https://github.com/unslothai/unsloth/issues/21277) [Bug] Failed to continue krea 2 training with path escapes root message `feature request` `bug`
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

#### 🔒 Closed Issues
- [#20394](https://github.com/unslothai/unsloth/issues/20394) generate_image tool from chat should have lora options unsloth studio
- [#20490](https://github.com/unslothai/unsloth/issues/20490) [Bug] Connection error of MCP server when an argument has a Leading space
- [#21171](https://github.com/unslothai/unsloth/issues/21171) [Bug] Context length hidden before model load, blocking OOM recovery (plus auto-clamp fallback)
- [#21189](https://github.com/unslothai/unsloth/issues/21189) [Feature][Feature] Hide Delete chat by default (favor Archive) & auto-delete archived chats after 30 days
- [#21175](https://github.com/unslothai/unsloth/issues/21175) [UI/UX] Enforce single-open accordion behavior for collapsible sections in Run settings panel
- [#20879](https://github.com/unslothai/unsloth/issues/20879) [Bug] `gpt-4o-mini-tts`, `tts-1` and `tts-1-hd` stop working on January 6, 2027

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,228 · **Open issues:** 449 · **Last push:** 8h ago

On December 4, 2026, AIBrix saw the merging of significant pull requests, including feature additions for autoscaling sources related to model-serving signals (PR #3714) and support for scorer lists in the gateway/pd module (PR #3724). Additionally, documentation was updated to correctly direct users to existing tests in the KV event sync guide (PR #3737). New issues were raised, with a key RFC (issue #3740) proposing the elimination of redundant BodyMutation echoes, which stands out as a potential enhancement for performance. Other notable bugs reported include an issue with RayClusterFleet's revision annotation handling (issue #3736) and a problem with LoRA requests failing token discovery in the TokenizerPool (issue #3738). Overall, it was a day of fruitful contributions without any new releases.

#### ✅ Merged PRs
- [#3714](https://github.com/vllm-project/aibrix/pull/3714) [Feat] Add model-serving-signals autoscaling sources for KPA and APA
- [#3737](https://github.com/vllm-project/aibrix/pull/3737) [Docs] Point the KV event sync test guide at tests and targets that exist
- [#3724](https://github.com/vllm-project/aibrix/pull/3724) [Feat] gateway/pd: support scorer lists for prefill and decode score policies

#### 🐛 New Issues
- [#3740](https://github.com/vllm-project/aibrix/issues/3740) [RFC]: Eliminate redundant ext_proc BodyMutation echoes and per-chunk SSE streaming allocations `area/gateway` `kind/feature` 💬3
- [#3736](https://github.com/vllm-project/aibrix/issues/3736) [Bug] RayClusterFleet writes its revision annotation through the status subresource, so it is never saved `kind/bug` `area/testing` `area/orchestration` 💬2
- [#3738](https://github.com/vllm-project/aibrix/issues/3738) [Bug] LoRA requests fail remote vLLM tokenizer discovery in TokenizerPool and silently fall back to character tokenizer `kind/bug` `area/gateway` `area/testing` `area/orchestration` 💬1

#### 🔒 Closed Issues
- [#3651](https://github.com/vllm-project/aibrix/issues/3651) [RFC]: Eliminate PrefixHashTable Global Lock Serialization and O(N) LRU Eviction Stalls

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,625 · **Open issues:** 721 · **Last push:** <1h ago

On December 4, 2026, there were no new releases for Semantic Router. A key update was the merged pull request #8027, which fixed the RISC-V GLIDE source build for version 2.6.1, enhancing the project’s build stability. Among the newly reported issues, the feature request #7967 stands out, seeking the implementation of exact fused kernels on RDNA4 (gfx1201), which could have implications for model runtime efficiency and performance. Additionally, several bugs were reported, with #7987 highlighting a critical error where a Box or track question fails the entire request on specific versions of Vela. Overall, the day reflected a mix of ongoing improvements and challenges within the codebase.

#### ✅ Merged PRs
- [#8027](https://github.com/vllm-project/semantic-router/pull/8027) [CI/Build] Fix the RISC-V GLIDE source build for v2.6.1

#### 🐛 New Issues
- [#7967](https://github.com/vllm-project/semantic-router/issues/7967) [Feature] Model runtime: exact fused kernels on RDNA4 (gfx1201) `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬6
- [#8036](https://github.com/vllm-project/semantic-router/issues/8036) [Bug] Recipe learning changes the default recipe for replay evidence from another recipe `bug` `accepted` `in-progress` `wg/mom-routing` 💬3
- [#7987](https://github.com/vllm-project/semantic-router/issues/7987) [Bug] Model runtime: a Box or track question next to answerable ones fails the whole request with 500 on vela2, vela3 and vela3.1-pico `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#8042](https://github.com/vllm-project/semantic-router/issues/8042) [Bug] vllm-srun silently ignores device, engine and family flags with --models `bug` `accepted` `ready-for-dev` `wg/router-models-inference-runtime` 💬2
- [#8024](https://github.com/vllm-project/semantic-router/issues/8024) [CI/Build] Show when main moved under a green PR Gate `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#7973](https://github.com/vllm-project/semantic-router/issues/7973) [Bug] Helm ext_proc upgrades can point Services and probes at a port the Router does not listen on `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬2
- [#7989](https://github.com/vllm-project/semantic-router/issues/7989) [Feature] Add an SR-only adapter for unmodified vLLM Router with execution evidence and switch-aware decisions `enhancement` `needs-acceptance` 💬2
- [#8019](https://github.com/vllm-project/semantic-router/issues/8019) [Bug] modelservice does not close attached HTTP clients after reload `needs-acceptance` 💬2
- [#7965](https://github.com/vllm-project/semantic-router/issues/7965) [Bug] Model runtime: vllm-srun cannot start on Windows because cli.py imports pwd `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8044](https://github.com/vllm-project/semantic-router/issues/8044) [Bug] Responses API stays unavailable after Redis comes up `bug` `accepted` `ready-for-dev` `wg/data-plane-networking` 💬1
- [#8043](https://github.com/vllm-project/semantic-router/issues/8043) [Bug] Operator drops the Deployment progress deadline when no Router replica is ready `bug` `accepted` `ready-for-dev` `wg/enterprise-environment` 💬1
- [#8041](https://github.com/vllm-project/semantic-router/issues/8041) [Bug] Local config apply --mode merge cannot stage restart-required changes `bug` `accepted` `ready-for-dev` `wg/developer-experience-ecosystem` 💬1
- [#8001](https://github.com/vllm-project/semantic-router/issues/8001) [Feature] Run the Dashboard behind a proxy, read-only, against a configuration of hundreds of recipes `enhancement` `accepted` `wg/developer-experience-ecosystem` 💬1
- [#8037](https://github.com/vllm-project/semantic-router/issues/8037) [Bug] benchmark run rejects large dataset-backed plans exported by benchmark plan `bug` `accepted` `ready-for-dev` `wg/evaluation-quality` 💬1
- [#8033](https://github.com/vllm-project/semantic-router/issues/8033) [Bug] Dashboard Re-run drops saved session context and sampling seed from dry runs `bug` `accepted` `ready-for-dev` `wg/evaluation-quality` 💬1
- [#7971](https://github.com/vllm-project/semantic-router/issues/7971) [Bug] Helm removes the model and Router data PVCs during same-name existingClaim upgrades `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬1
- [#7975](https://github.com/vllm-project/semantic-router/issues/7975) [Bug] Helm deletes the Dashboard management Secret when existingSecret reuses its name `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬1
- [#7976](https://github.com/vllm-project/semantic-router/issues/7976) [Bug] Kubernetes CLI cannot deploy the Dashboard with an operator-supplied management token `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬1
- [#7978](https://github.com/vllm-project/semantic-router/issues/7978) [Bug] Kubernetes auto selects CUDA when the only GPU node has an untolerated taint `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬1

#### 🔒 Closed Issues
- [#7704](https://github.com/vllm-project/semantic-router/issues/7704) [Bug] Helm Dashboard image ignores `global.imageRegistry`
- [#4410](https://github.com/vllm-project/semantic-router/issues/4410) [Bug] Saving a Builder route drops route settings the route form does not show
- [#4342](https://github.com/vllm-project/semantic-router/issues/4342) [Feature] helm chart for the operator
- [#5358](https://github.com/vllm-project/semantic-router/issues/5358) [Research] How much agent load a CPU KV tier and session-aware replica placement add
- [#6410](https://github.com/vllm-project/semantic-router/issues/6410) [Bug] The routing log reports a reasoning effort for a model without a reasoning family
- [#6601](https://github.com/vllm-project/semantic-router/issues/6601) [CI/Build] Drop the fixed wait after each E2E port-forward
- [#6598](https://github.com/vllm-project/semantic-router/issues/6598) [CI/Build] Run the Dashboard browser acceptance suite on two Playwright workers
- [#7809](https://github.com/vllm-project/semantic-router/issues/7809) [Bug] Kubernetes CLI can abort a cold install at its fixed 10-minute Helm timeout
- [#7932](https://github.com/vllm-project/semantic-router/issues/7932) [Bug] CLI: first serve fails on WSL without systemd and picks ROCm for unserved AMD GPUs
- [#7813](https://github.com/vllm-project/semantic-router/issues/7813) [Bug] Operator reports Running for a rollout with zero updated replicas
- [#7806](https://github.com/vllm-project/semantic-router/issues/7806) [Bug] The Model filter changes request totals but leaves the Sessions list unfiltered
- [#7799](https://github.com/vllm-project/semantic-router/issues/7799) [Bug] Operator deletes an independently managed model PVC during SemanticRouter finalization
- [#7768](https://github.com/vllm-project/semantic-router/issues/7768) [Bug] Looper hops and context recovery follow-ups drop the reasoning budget
- [#7793](https://github.com/vllm-project/semantic-router/issues/7793) [Bug] Operator rollouts stall with a single-replica Router on a ReadWriteOncePod claim
- [#6312](https://github.com/vllm-project/semantic-router/issues/6312) [Maintenance] Bug-fix PR and bug issue cleanup (status 2026-11-12)

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*