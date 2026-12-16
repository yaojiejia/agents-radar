# 📡 AI Ecosystem Digest — 2026-12-16

> Generated 2026-12-16 10:05 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 159,442 | 29 | 3 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 138,751 | 23 | 0 | 50 | 4 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,023 | 1 | 0 | 4 | 3 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,581 | 6 | 1 | 0 | 4 |
| [OpenCode](https://github.com/anomalyco/opencode) | 233,448 | 37 | 18 | 17 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,410 | 25 | 19 | 12 | 7 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,288 | 253 | 233 | 222 | 4 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 273,310 | 28 | 5 | 1 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,936 | 57 | 30 | 36 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,901 | 26 | 19 | 21 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 139,366 | 20 | 15 | 30 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 190,346 | 10 | 0 | 8 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,130 | 32 | 60 | 14 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 84,301 | 25 | 17 | 182 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,256 | 4 | 4 | 8 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,725 | 28 | 21 | 6 | 0 |

---

## ✨ Highlights

- **Gemini CLI** released versions [v0.76.0-nightly.20261216.g92fd5619b](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261216.g92fd5619b) and [v0.75.0-preview.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-preview.0).
- **OpenAI Codex** merged PR [#68499](https://github.com/openai/codex/pull/68499) for attributes related to local image and audio wrappers.
- **OpenClaw** merged PR [#224498](https://github.com/openclaw/openclaw/pull/224498) to improve handling of Git receipt reads on installs.
- **Qwen Code** faces a significant issue with [Main CI failed](https://github.com/QwenLM/qwen-code/issues/20878) that has gained traction with 18 comments.
- **vLLM** reported an important bug in [PP=4 + `VLLM_PP_TRANSPORT=nccl`](https://github.com/vllm-project/vllm/issues/74711) which is causing engine failures, receiving 4 comments so far.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 159,442 · **Open issues:** 12,356 · **Last push:** 10h ago

On December 16, 2026, Claude Code released version 2.1.348, which introduced several enhancements including the addition of `attachments` to the `UserPromptSubmit` hooks, enabling users to send images and documents with prompts, and new shortcuts for text selection and fullscreen link opening. A new configuration option, `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`, was also added to improve recovery processes. While there were no merged pull requests, the day saw the emergence of several notable issues, particularly issue #117578, where users reported inconsistent alignment of Claude's threads during a working session, highlighting usability concerns. Other issues include a bug with the content filter blocking drafting of safety data sheets (#117461) and an alarming case where a user faced account suspension without support after a paid month (#117802).

#### 🚀 New Releases
- [v2.1.348](https://github.com/anthropics/claude-code/releases/tag/v2.1.348) v2.1.348

#### 🐛 New Issues
- [#117578](https://github.com/anthropics/claude-code/issues/117578) In one working session, Claude threads repeatedly acted inconsistently aligned `bug` `area:model` `area:agents` 💬3
- [#117461](https://github.com/anthropics/claude-code/issues/117461) [Bug] Content filter blocks drafting of safety data sheets (SDS) `bug` `platform:macos` `area:model` 💬2
- [#117570](https://github.com/anthropics/claude-code/issues/117570) [Bug] Remote Control: /restart creates duplicate archived session under same name `bug` `platform:macos` `area:core` 💬2
- [#117802](https://github.com/anthropics/claude-code/issues/117802) [Support] Max account suspended after 7 days of paid month — no human support path, refund refused by Fin bot `invalid` 💬1
- [#117642](https://github.com/anthropics/claude-code/issues/117642) [BUG] --resume pins session model to turn 1's dated snapshot ID from message_start instead of the configured alias `bug` `has repro` `platform:windows` `area:model` 💬1
- [#117775](https://github.com/anthropics/claude-code/issues/117775) Project coordinator loses its working state and credentials after an idle night `invalid` 💬1
- [#117796](https://github.com/anthropics/claude-code/issues/117796) [FEATURE] Fixed Weekly Usage Budget & Absolute Usage Transparency (Dynamic 5-Hour Window) `enhancement` `area:cost`
- [#117538](https://github.com/anthropics/claude-code/issues/117538) [FEATURE] Four gaps in auto memory, measured on a 449-entry store: no recall layer, no invalidation, silent index truncation, compliance only fixable by hacks `enhancement` `memory` `platform:wsl` `area:docs` 💬1
- [#117812](https://github.com/anthropics/claude-code/issues/117812) VS Code extension in Cursor: clicking a session in the Sessions view replaces the open editor tab instead of opening a new one `bug` `platform:macos` `area:ide` `platform:vscode`
- [#117811](https://github.com/anthropics/claude-code/issues/117811) [FEATURE] Mods: let a mod attach an image to the person's prompt `enhancement` `platform:macos` `area:tui` `area:plugins`
- [#117807](https://github.com/anthropics/claude-code/issues/117807) [BUG] easel: chart call refuses jq's default output (a stream of pretty-printed records) `bug` `has repro` `platform:linux`
- [#117810](https://github.com/anthropics/claude-code/issues/117810) why should i use this bot, if it does not what it should... `bug` `platform:windows` `needs-info`
- [#117809](https://github.com/anthropics/claude-code/issues/117809) Agent's zsh-incompatible script ran `git init` in `$HOME`; error output ignored, home dir became a 16 GB repo `bug` `platform:macos` `area:model` `area:bash`
- [#117804](https://github.com/anthropics/claude-code/issues/117804) [FEATURE] Share cloud environments with specific users or groups, not only the whole organization `enhancement` `area:claude-code-web` `area:permissions`
- [#117808](https://github.com/anthropics/claude-code/issues/117808) [Bug] Context usage increased from ~12k to ~24.7k tokens for system tools in new version `bug` `platform:macos` `area:cost` `area:tools`
- [#117806](https://github.com/anthropics/claude-code/issues/117806) In a Claude project, the coordinator starts a new thread for each work session.… `bug`
- [#117805](https://github.com/anthropics/claude-code/issues/117805) [BUG] Linux X11 clipboard: text/plain;charset=utf-8 advertised but not served, so copied text pastes nothing in Brave (GNOME Wayland) `bug` `platform:linux` `area:tui`
- [#117803](https://github.com/anthropics/claude-code/issues/117803) [Bug] Cannot copy selected text with Cmd+C in VS Code terminal on macOS (fullscreen mode) `bug` `platform:macos` `area:tui` `platform:vscode`
- [#117800](https://github.com/anthropics/claude-code/issues/117800) Guys, I don't know if I would ever do this agentic thing without projects. This… `enhancement`
- [#117801](https://github.com/anthropics/claude-code/issues/117801) I find it confusing how different projects work, I want to have the chats neste… `enhancement`
- [#117799](https://github.com/anthropics/claude-code/issues/117799) [FEATURE] Setting to display raw Markdown instead of rendering it in the terminal `enhancement` `area:tui` `area:a11y`
- [#117798](https://github.com/anthropics/claude-code/issues/117798) [Claude keeps claiming "can't" and "done" without checking, ignores saved rules, repeats the same mistakes since Dec 1 `bug` `area:model` `model`
- [#117648](https://github.com/anthropics/claude-code/issues/117648) "Birden fazla mesaja toplu yanıt verirken (alıntılı yanıt kutusu), gönderdikten… `bug`
- [#117797](https://github.com/anthropics/claude-code/issues/117797) [FEATURE] Expose Bedrock guardrail interventions in stream-json / SDK output `enhancement` `api:bedrock` `area:agent-sdk`
- [#117795](https://github.com/anthropics/claude-code/issues/117795) Billing vs Capacity `enhancement` `area:cost`
- [#117794](https://github.com/anthropics/claude-code/issues/117794) [BUG] Claude in Chrome connected to the wrong device `bug` `platform:windows` `area:chrome`
- [#117660](https://github.com/anthropics/claude-code/issues/117660) [BUG] OTel skill.name is not set on a subagent's requests when the subagent itself invokes the Skill tool `bug` `platform:macos` `area:agents`
- [#117793](https://github.com/anthropics/claude-code/issues/117793) Problem report `bug`
- [#117792](https://github.com/anthropics/claude-code/issues/117792) No option is available to start a new thread in the project in my Max plan of C… `invalid`

#### 🔒 Closed Issues
- [#116637](https://github.com/anthropics/claude-code/issues/116637) [GitHub integration]
- [#116720](https://github.com/anthropics/claude-code/issues/116720) Bonjour, dans Claude Code (application Windows), Claude refuse d'ouvrir [url] a…
- [#116755](https://github.com/anthropics/claude-code/issues/116755) WHERE THE FUCK IS BYPASS PERMISSIONS.

### OpenAI Codex (`openai/codex`)

**Stars:** 138,751 · **Open issues:** 31,164 · **Last push:** <1h ago

On December 16, 2026, several significant updates were released, including rust-v0.180.0-alpha.2 and rust-v0.178.0, the latter introducing key features such as defaulting new chats to GPT-6.3 Astra and the ability to use commands like `/goal` and `/persistent` to streamline tasks in supported chats. Merged pull requests included enhancements like local image and audio wrapper attribution (#68499), improved model management features such as enforcing host feature policies (#68431), and optimizations for terminal checks (#68425). However, users are encountering critical capacity issues, particularly with the error "Selected model is at capacity," affecting performance under Pro subscriptions (#68463), highlighting ongoing challenges with resource allocation as demand rises.

#### 🚀 New Releases
- [rust-v0.180.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.2) 0.180.0-alpha.2
- [rust-v0.179.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.5) 0.179.0-alpha.5
- [rust-v0.178.0](https://github.com/openai/codex/releases/tag/rust-v0.178.0) 0.178.0
- [rust-v0.179.0-alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.4) 0.179.0-alpha.4

#### ✅ Merged PRs
- [#68499](https://github.com/openai/codex/pull/68499) Attribute local image and audio wrappers to the harness
- [#68467](https://github.com/openai/codex/pull/68467) Add name filtering and compact responses to `experimentalFeature/list`
- [#68460](https://github.com/openai/codex/pull/68460) Let `config/read` clients opt out of origin metadata
- [#68448](https://github.com/openai/codex/pull/68448) Gate Windows sandbox profile listing on read access
- [#68439](https://github.com/openai/codex/pull/68439) Avoid sharing violations during Windows sandbox profile ACL updates
- [#68436](https://github.com/openai/codex/pull/68436) Respect feature policy in the CLI and in-process app server
- [#68431](https://github.com/openai/codex/pull/68431) Enforce host feature policy before merging config layers
- [#68425](https://github.com/openai/codex/pull/68425) Fix background terminal checks for `/cd` and managed worktree creation
- [#68422](https://github.com/openai/codex/pull/68422) Enforce host feature policy in managed settings and feature lists
- [#68404](https://github.com/openai/codex/pull/68404) Separate host permissions from feature release stages
- [#68399](https://github.com/openai/codex/pull/68399) Honor saved Daybreak choices for goal turns after an account switch
- [#68396](https://github.com/openai/codex/pull/68396) Count image edit calls by reference source
- [#68393](https://github.com/openai/codex/pull/68393) Use structured warnings for analytics delivery failures and queue drops
- [#68392](https://github.com/openai/codex/pull/68392) Add opt-in support for mixed output from direct MCP tool calls
- [#68391](https://github.com/openai/codex/pull/68391) Split image detail budget and Top Chats tests into named cases
- [#68387](https://github.com/openai/codex/pull/68387) Honor saved Daybreak preferences when model metadata is incomplete
- [#68384](https://github.com/openai/codex/pull/68384) Review HTTPS requests individually on intercepted CONNECT tunnels
- [#68378](https://github.com/openai/codex/pull/68378) Add `--reasoning-summary` to local `exec` and `review`
- [#68374](https://github.com/openai/codex/pull/68374) Add `--verbosity` to local `codex exec` and `codex review`
- [#68372](https://github.com/openai/codex/pull/68372) Support MCP tool calls that return tasks
- [#68370](https://github.com/openai/codex/pull/68370) Add `--effort` to `codex exec` and `codex review`
- [#68367](https://github.com/openai/codex/pull/68367) Extract JSON equivalence checking into `codex-utils-json-equality`
- [#68365](https://github.com/openai/codex/pull/68365) Add subagent flags for new local `codex exec` threads
- [#68359](https://github.com/openai/codex/pull/68359) Pass prepared image metadata to attachment stores
- [#68357](https://github.com/openai/codex/pull/68357) Update the managed background server with `codex update`
- [#68356](https://github.com/openai/codex/pull/68356) Allow one-time HTTP request approval through the proxy policy socket
- [#68355](https://github.com/openai/codex/pull/68355) Archive tasks in the background in Agent Command Center
- [#68354](https://github.com/openai/codex/pull/68354) Hide redundant authority labels in the grouped skill catalog
- [#68348](https://github.com/openai/codex/pull/68348) List skills across enabled authorities by default
- [#68347](https://github.com/openai/codex/pull/68347) Warn once per TUI launch about deprecated `-c` overrides
- [#68346](https://github.com/openai/codex/pull/68346) Honor loopback IPs and explicit ports in MCP OAuth callbacks
- [#68345](https://github.com/openai/codex/pull/68345) Enforce offline Windows sandbox loopback restrictions with WFP
- [#68341](https://github.com/openai/codex/pull/68341) Allow custom titles and dismiss button labels for workspace announcements
- [#68337](https://github.com/openai/codex/pull/68337) Enable local Windows text previews in TUI sidebar tabs
- [#68336](https://github.com/openai/codex/pull/68336) Pass per-call host data to thread reattach hooks
- [#68335](https://github.com/openai/codex/pull/68335) Handle oversized and malformed MCP responses with `rmcp` 3.14.0
- [#68327](https://github.com/openai/codex/pull/68327) Defer inline visualization permission checks during TUI history replay
- [#68326](https://github.com/openai/codex/pull/68326) Refresh the automatic TUI theme after color detection on Windows
- [#68325](https://github.com/openai/codex/pull/68325) Request a background update check for older local daemons on TUI startup
- [#68324](https://github.com/openai/codex/pull/68324) Add native Rex file links to the visible TUI transcript
- [#68319](https://github.com/openai/codex/pull/68319) Let models frame messages retained after async compaction
- [#68315](https://github.com/openai/codex/pull/68315) Exclude reasoning from the suffix retained after async compaction
- [#68311](https://github.com/openai/codex/pull/68311) Expose managed workspace announcements in `configRequirements/read`
- [#68308](https://github.com/openai/codex/pull/68308) Export OTLP exponential histograms alongside fixed-bucket histograms
- [#68307](https://github.com/openai/codex/pull/68307) Avoid serializing the tool inventory twice for WebSocket requests
- [#68306](https://github.com/openai/codex/pull/68306) Gate requests by path in the runtime auth test proxy
- [#68303](https://github.com/openai/codex/pull/68303) Preserve custom model slugs in configured Vertex AI catalogs
- [#68297](https://github.com/openai/codex/pull/68297) Tag local compaction prompts as harness-generated content
- [#68294](https://github.com/openai/codex/pull/68294) Enable sidebar file actions on Linux desktops
- [#68292](https://github.com/openai/codex/pull/68292) Let the app server resolve permissions for new TUI sessions

#### 🐛 New Issues
- [#68440](https://github.com/openai/codex/issues/68440) Selected model is at capacity. Please try a different model. `bug` `windows-os` `rate-limits` `CLI` 💬4
- [#68463](https://github.com/openai/codex/issues/68463) Persistent "Selected model is at capacity" (server_overloaded, 300-370s delay) across all models on Pro subscription `bug` `app` `connectivity` 💬2
- [#68465](https://github.com/openai/codex/issues/68465) CLI model picker mixes spaces and hyphens in GPT display names `bug` `TUI` `CLI` `aws-bedrock` 💬4
- [#68487](https://github.com/openai/codex/issues/68487) Repeated cybersecurity false positives during legitimate open-source C++ maintenance `bug` `CLI` `safety-check` 💬3
- [#68464](https://github.com/openai/codex/issues/68464) pro200-Selected model is at capacity. Please try a different model. `bug` `rate-limits` `app` `connectivity` 💬2
- [#68301](https://github.com/openai/codex/issues/68301) [Windows] hooks/list returns different trustStatus for the same project when only the drive letter case changes `bug` `windows-os` `CLI` `hooks` 💬3
- [#68491](https://github.com/openai/codex/issues/68491) Codex desktop stuck on server busy / reconnecting despite full quota and green status page `bug` `app` `connectivity` 💬2
- [#68284](https://github.com/openai/codex/issues/68284) Daybreak notice interrupts an Agda type-checker regression investigation `bug` `safety-check` 💬2
- [#68494](https://github.com/openai/codex/issues/68494) [Windows][Pro][GPT-6.3 Astra] Weekly usage rose 24 vs 17 points across comparable runs; next reset moved unexpectedly `bug` `rate-limits` `app` 💬1
- [#68497](https://github.com/openai/codex/issues/68497) Possible cyber_policy false positive during Linux package ownership tests after a suggested rewrite `bug` `CLI` `safety-check` 💬1
- [#68496](https://github.com/openai/codex/issues/68496) GPT-6.3 Astra’s advertised 3× usage appears to have regressed after the Chat/Work merge (Pro, zero Chat usage) `bug` `rate-limits` 💬1
- [#68492](https://github.com/openai/codex/issues/68492) Repeated cybersecurity false positives during legitimate functional regression testing `bug` `CLI` `safety-check` 💬1
- [#68160](https://github.com/openai/codex/issues/68160) Feature request: Let Codex sync ideas from ChatGPT into a user-owned local folder `enhancement` `app` `memory` 💬1
- [#68488](https://github.com/openai/codex/issues/68488) [Dots][Windows] Active implementation stops after orientation; user has to restart it `bug` `model-behavior` `windows-os` `dots` 💬1
- [#68350](https://github.com/openai/codex/issues/68350) Connect Skydive to shared second-brain memory and task board `enhancement` `memory` 💬1
- [#68454](https://github.com/openai/codex/issues/68454) Severe GPT-6.3 Astra capability regression after updating to 0.178.0-alpha.5 `bug` `model-behavior` `app` 💬1
- [#68500](https://github.com/openai/codex/issues/68500) Codex desktop: New Chat and Ctrl+N reopen the last project instead of creating a chat `bug` `windows-os` `app` `session`
- [#68498](https://github.com/openai/codex/issues/68498) [Windows] Custom pet migration keeps retrying after local and cloud pets are removed, until app restart `bug` `windows-os` `app` `pets`
- [#68495](https://github.com/openai/codex/issues/68495) Windows installation failure – OpenAI.Codex 0x80073CF9 / 0x80070002 `bug` `windows-os` `app`
- [#68493](https://github.com/openai/codex/issues/68493) conversation interrupted `bug` `windows-os` `CLI` `connectivity`
- [#68475](https://github.com/openai/codex/issues/68475) Ship default UI design skills for desktop and web, and activate them on ordinary coding requests `enhancement` `CLI` `skills`
- [#68489](https://github.com/openai/codex/issues/68489) Goal command is not working `bug` `CLI` `agent`
- [#68490](https://github.com/openai/codex/issues/68490) MCP Apps on macOS: WebMCP audio.play() returns a generic OperationError while seek and pause succeed `bug` `mcp` `tool-calls` `computer-use`

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 110,023 · **Open issues:** 849 · **Last push:** 4h ago

On December 16, 2026, Gemini CLI released v0.76.0-nightly.20261216.g92fd5619b, which includes changelogs for both v0.75.0-preview.0 and v0.74.0, alongside a version bump in preparation for future updates. Additionally, v0.75.0-preview.0 was launched, detailing changes from previous releases. Key merged PRs include a fix for making older tool response collapsing idempotent (PR #30597) and various updates to the changelogs for recent versions. Notably, a new issue was raised (issue #30849) regarding the retention of source labels in experimental tool-output summaries, highlighting ongoing user concerns about output consistency.

#### 🚀 New Releases
- [v0.76.0-nightly.20261216.g92fd5619b](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261216.g92fd5619b) Release v0.76.0-nightly.20261216.g92fd5619b
- [v0.75.0-preview.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-preview.0) Release v0.75.0-preview.0
- [v0.74.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.0) Release v0.74.0

#### ✅ Merged PRs
- [#30597](https://github.com/google-gemini/gemini-cli/pull/30597) fix(core): make older tool response collapsing idempotent and batch-gated
- [#30854](https://github.com/google-gemini/gemini-cli/pull/30854) chore(release): bump version to 0.76.0-nightly.20261215.ga637190d5
- [#30853](https://github.com/google-gemini/gemini-cli/pull/30853) Changelog for v0.74.0
- [#30852](https://github.com/google-gemini/gemini-cli/pull/30852) Changelog for v0.75.0-preview.0

#### 🐛 New Issues
- [#30849](https://github.com/google-gemini/gemini-cli/issues/30849) Retain source labels in experimental tool-output summaries `status/need-triage` 💬7

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,581 · **Open issues:** 2,232 · **Last push:** 8h ago

On December 16, 2026, GitHub Copilot CLI released version 1.0.128-2, which introduced support for Agent Plugins 1.1, including portable hooks and skills, as well as MCP profiles and extensions. Notably, users can now attach audio recordings in various formats to prompts when using GPT-6.3 Astra. Improvements in this release optimized the alternate screen entry after device policy settings load, while the previous version, 1.0.128-1, fixed issues with model switches and approval prompts in Assisted Permissions. Among the new issues reported, #5771 highlights a bug where Windows Entra login fails with an AADSTS65002 error when requesting a Microsoft Graph token.

#### 🚀 New Releases
- [v1.0.128-2](https://github.com/github/copilot-cli/releases/tag/v1.0.128-2) 1.0.128-2
- [v1.0.128-1](https://github.com/github/copilot-cli/releases/tag/v1.0.128-1) 1.0.128-1
- [v1.0.128-0](https://github.com/github/copilot-cli/releases/tag/v1.0.128-0) 1.0.128-0
- [v1.0.127](https://github.com/github/copilot-cli/releases/tag/v1.0.127) 1.0.127

#### 🐛 New Issues
- [#5771](https://github.com/github/copilot-cli/issues/5771) [Bug] Windows Entra login fails with AADSTS65002 requesting Microsoft Graph token (Copilot CLI 1.0.127) `area:authentication` `area:platform-windows` 💬1
- [#5769](https://github.com/github/copilot-cli/issues/5769) Agent Merge does not merge a PR after approval and checks pass `triage:needs-human` 💬1
- [#5770](https://github.com/github/copilot-cli/issues/5770) GitHub Mobile queues CLI prompts; reopening the chat shows the feed but disables steering `area:sessions`
- [#5768](https://github.com/github/copilot-cli/issues/5768) Output language is not reliably fixed to Korean despite persistent language instructions `area:configuration`
- [#5767](https://github.com/github/copilot-cli/issues/5767) 400 with deepseek-flash-v4.1-1214 `area:models` `area:tools`
- [#5766](https://github.com/github/copilot-cli/issues/5766) New sessions on auto/Fusion fail first prompt: falls back to retired "gpt-5.5" ("Model \"gpt-5.5\" is not available") `area:models`

#### 🔒 Closed Issues
- [#5711](https://github.com/github/copilot-cli/issues/5711) Ctrl+V does not paste text into ask_user free-text answers

### OpenCode (`anomalyco/opencode`)

**Stars:** 233,448 · **Open issues:** 4,544 · **Last push:** <1h ago

On December 16, 2026, OpenCode saw significant developments despite no releases. Among the 12 merged pull requests, notable features included the addition of a new "/pair" slash command (#71601), enhancements to log redaction for sensitive information (#71635), and a robust update to exit timestamp recording (#71636). Several fixes improved system stability, with bug corrections related to the updater plugin localization (#71610) and key sidebar layout issues (#71578). Meanwhile, a new issue was raised regarding performance concerns, specifically that the OpenCode Dev dev-1467 feels laggy on Windows in comparison to another version (#71549), indicating areas for future optimization.

#### ✅ Merged PRs
- [#71642](https://github.com/anomalyco/opencode/pull/71642) feat(desktop): bundle anonymized updater state and apply logs in debug exports
- [#71641](https://github.com/anomalyco/opencode/pull/71641) fix(desktop): isolate main-thread panic log budget from worker panics
- [#71635](https://github.com/anomalyco/opencode/pull/71635) feat(desktop): harden log redaction for spaced paths, shell args, and engine versions
- [#71636](https://github.com/anomalyco/opencode/pull/71636) feat(desktop): record exit timestamps in last-exit.bin and fault provenance in crash.json
- [#71633](https://github.com/anomalyco/opencode/pull/71633) refactor(desktop): bump rune pin to b4f6cdb66d
- [#71632](https://github.com/anomalyco/opencode/pull/71632) feat(desktop): enforce 24-hour line filtering and retain last-fault.txt across exports
- [#71631](https://github.com/anomalyco/opencode/pull/71631) feat(desktop): add RVA stack frames and safe panic metadata to last-fault.txt
- [#71625](https://github.com/anomalyco/opencode/pull/71625) fix(desktop): finish non-panicking stderr sweep and clear handles before FreeConsole
- [#71622](https://github.com/anomalyco/opencode/pull/71622) fix(desktop): ignore manifest.json in opencode-i18n build script
- [#71616](https://github.com/anomalyco/opencode/pull/71616) fix(desktop): install clipboard and passkey bridges after conditional features
- [#71615](https://github.com/anomalyco/opencode/pull/71615) refactor(desktop): bump rune pin to 3a1fcff126
- [#71610](https://github.com/anomalyco/opencode/pull/71610) fix(desktop): complete updater plugin localization and add plugin-locale guardrail
- [#71601](https://github.com/anomalyco/opencode/pull/71601) feat(desktop): add /pair slash command
- [#71532](https://github.com/anomalyco/opencode/pull/71532) docs(console): add Muse Ember 1.1 on Go
- [#71595](https://github.com/anomalyco/opencode/pull/71595) fix(desktop): fix Intel DX12 invisible text and Windows 26300 updater/setup InPlace swap
- [#71584](https://github.com/anomalyco/opencode/pull/71584) fix(core): distinguish user stops from goal review instructions
- [#71578](https://github.com/anomalyco/opencode/pull/71578) fix(desktop): prevent sidebar draft badge key from colliding with New Session layout

#### 🐛 New Issues
- [#71549](https://github.com/anomalyco/opencode/issues/71549) desktop: OpenCode Dev dev-1467 feels laggy on Windows compared with Rune dev-611 on the same state `type/bug` `area/desktop` `version/v2` `platform/windows` 💬6
- [#71600](https://github.com/anomalyco/opencode/issues/71600) Diff sometimes has no color syntax `type/feature` `area/desktop` `version/v2` `platform/macos` 💬5
- [#71591](https://github.com/anomalyco/opencode/issues/71591) The provider response ended with an unknown finish reason.报错 `severity:high` `type/bug` `area/providers` `inference/go` 💬5
- [#71524](https://github.com/anomalyco/opencode/issues/71524) tui: new session materializes catalog "max" variant, overriding agent model and reasoningEffort `pending close` `triaging` `type/bug` `area/tui` 💬4
- [#71585](https://github.com/anomalyco/opencode/issues/71585) Azure provider: gpt-6.3-astra fails with tools + reasoning_effort (chat/completions), no way to use Responses API `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬4
- [#71603](https://github.com/anomalyco/opencode/issues/71603) desktop: Chinese punctuation immediately after Latin letters renders as a missing-glyph box (Windows, dev-1467) `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬3
- [#71587](https://github.com/anomalyco/opencode/issues/71587) [FEATURE]: Take Desktop off the public website listings until it works reliably `type/feature` `area/desktop` `version/v2` 💬3
- [#71626](https://github.com/anomalyco/opencode/issues/71626) core: deterministic AI SDK errors are retried as unknown provider errors `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬2
- [#71618](https://github.com/anomalyco/opencode/issues/71618) Compaction checkpoints do not escape closing </summary> / </recent-context> / </conversation-checkpoint> tags `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#71609](https://github.com/anomalyco/opencode/issues/71609) minimax.io deepseek flash v4.1 has no way to set reasoning effort `reproduced` `type/bug` `area/providers` `version/v2` 💬2
- [#71522](https://github.com/anomalyco/opencode/issues/71522) desktop: renderer livelocks in session header layout loop when a `session.header` slot changes width `type/bug` `area/desktop` `version/v2` `platform/macos` 💬2
- [#71596](https://github.com/anomalyco/opencode/issues/71596) Empty stop (finish=stop, no content, no tool call) is treated as a clean succeeded completion `type/bug` `area/core` `version/v2` `platform/macos` 💬2
- [#71489](https://github.com/anomalyco/opencode/issues/71489) core: Console watch pause notice overclaims and held updates still arrive later `status/repro-plausible` 💬2
- [#71649](https://github.com/anomalyco/opencode/issues/71649) 그냥 아예 말은안듣네요? `type/bug` `area/model-behavior` 💬1
- [#71645](https://github.com/anomalyco/opencode/issues/71645) desktop: new sessions start at Standard speed, not the speed last picked for the model `type/bug` `status/repro-plausible` `area/desktop` `version/v2` 💬1
- [#71646](https://github.com/anomalyco/opencode/issues/71646) server: standalone restart recovery cancels running video jobs with false missing project folder error `status/repro-plausible` 💬1
- [#71644](https://github.com/anomalyco/opencode/issues/71644) opencode-go: deepseek-v4.1-flash-fast fails with HTTP 400 ("Failed to parse the request body as JSON", EOF at 16 KiB boundary) on requests over ~48 KiB `type/bug` `area/providers` `inference/go` `platform/linux` 💬1
- [#71643](https://github.com/anomalyco/opencode/issues/71643) [Bug]: DeepSeek Go models succeed while "Allow models hosted in China" is off `type/bug` `area/providers` `inference/go` 💬1
- [#71640](https://github.com/anomalyco/opencode/issues/71640) ClientError: Transport: Failed to fetch `triaging` `type/bug` `area/web` `version/v2` 💬1
- [#71637](https://github.com/anomalyco/opencode/issues/71637) broken PNG, blocks the rest of the session `triaging` `type/bug` `area/sessions-storage` `version/v2` 💬1
- [#71638](https://github.com/anomalyco/opencode/issues/71638) error code `type/bug` `area/auth` 💬1
- [#71634](https://github.com/anomalyco/opencode/issues/71634) mcp: stale cached server instructions are injected into new sessions while server is unreachable `type/feature` `area/mcp` `version/v2` `platform/windows` 💬1
- [#71573](https://github.com/anomalyco/opencode/issues/71573) [FEATURE]: Let Rune UI plugins draw custom WGSL fragment shaders in native panels `type/feature` `area/plugins` `version/v2` 💬1
- [#71629](https://github.com/anomalyco/opencode/issues/71629) Upgrade failed `type/bug` `area/install-upgrade` `version/v1` `platform/macos` 💬1
- [#71608](https://github.com/anomalyco/opencode/issues/71608) desktop: #70911 writeText() bridge never installs (Clipboard is undefined during OnContextCreated) `type/bug` `area/desktop` `version/v2` `platform/linux` 💬1
- [#71605](https://github.com/anomalyco/opencode/issues/71605) zh-CN: Settings Updates rows render in English (updater plugin zh locale missing autoCheck/installOnQuit keys) `type/bug` `area/desktop` `version/v2` `platform/windows` 💬1
- [#71614](https://github.com/anomalyco/opencode/issues/71614) [FEATURE]: Support multiple LiteLLM gateways with separate browser sign-ins `type/feature` `area/providers` `version/v2` 💬1
- [#71613](https://github.com/anomalyco/opencode/issues/71613) [FEATURE]: Desktop: apply updates in the background / restart only the backend at a safe boundary, without closing the whole app `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#71612](https://github.com/anomalyco/opencode/issues/71612) [FEATURE]: Add AnySearch as an opt-in websearch provider `type/feature` `area/plugins` `version/v2` 💬1
- [#71611](https://github.com/anomalyco/opencode/issues/71611) [FEATURE]: desktop: make it clear that a bare /rename generates a new session title `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#71580](https://github.com/anomalyco/opencode/issues/71580) desktop (Windows): updater cannot publish a downloaded build - TxF is gone on 26300, plain rename of the install root is refused, and the error names nothing actionable `type/bug` `area/desktop` `version/v2` `platform/windows` 💬1
- [#71568](https://github.com/anomalyco/opencode/issues/71568) desktop: all text disappears within 1-2 seconds of launch on Windows GPU renderer (still on dev-1467, includes #71044) `type/bug` `area/desktop` `version/v2` `platform/windows` 💬1
- [#71606](https://github.com/anomalyco/opencode/issues/71606) codemode: CPU-bound REPL cell starves queued sibling cells `status/repro-simulated` 💬1
- [#71597](https://github.com/anomalyco/opencode/issues/71597) Free Message Reset Time Keeps Getting Delayed When Sending Messages After Reaching the Usage Limit `type/bug` `area/service` `inference/free-tier` 💬1
- [#71593](https://github.com/anomalyco/opencode/issues/71593) ошибка с подсчётом лимитов `type/bug` 💬1
- [#71590](https://github.com/anomalyco/opencode/issues/71590) Error: OpenCode crashes suddenly. `triaging` `type/bug` `area/service` `version/v2` 💬1
- [#71588](https://github.com/anomalyco/opencode/issues/71588) v2.2.5 CLI: third-party notices and relinking materials `type/feature` `area/cli` `version/v2` `platform/windows` 💬1

#### 🔒 Closed Issues
- [#71549](https://github.com/anomalyco/opencode/issues/71549) desktop: OpenCode Dev dev-1467 feels laggy on Windows compared with Rune dev-611 on the same state
- [#71524](https://github.com/anomalyco/opencode/issues/71524) tui: new session materializes catalog "max" variant, overriding agent model and reasoningEffort
- [#67948](https://github.com/anomalyco/opencode/issues/67948) core: interrupted subagent dispatch loses the child session ID
- [#71254](https://github.com/anomalyco/opencode/issues/71254) desktop: returning from a subagent session resets main chat scroll position to the bottom
- [#66949](https://github.com/anomalyco/opencode/issues/66949) Goal reviewer misinterprets its own review prompt as a user request to pause
- [#71522](https://github.com/anomalyco/opencode/issues/71522) desktop: renderer livelocks in session header layout loop when a `session.header` slot changes width
- [#71596](https://github.com/anomalyco/opencode/issues/71596) Empty stop (finish=stop, no content, no tool call) is treated as a clean succeeded completion
- [#71649](https://github.com/anomalyco/opencode/issues/71649) 그냥 아예 말은안듣네요?
- [#71638](https://github.com/anomalyco/opencode/issues/71638) error code
- [#71629](https://github.com/anomalyco/opencode/issues/71629) Upgrade failed
- [#71608](https://github.com/anomalyco/opencode/issues/71608) desktop: #70911 writeText() bridge never installs (Clipboard is undefined during OnContextCreated)
- [#71605](https://github.com/anomalyco/opencode/issues/71605) zh-CN: Settings Updates rows render in English (updater plugin zh locale missing autoCheck/installOnQuit keys)
- [#71612](https://github.com/anomalyco/opencode/issues/71612) [FEATURE]: Add AnySearch as an opt-in websearch provider
- [#71580](https://github.com/anomalyco/opencode/issues/71580) desktop (Windows): updater cannot publish a downloaded build - TxF is gone on 26300, plain rename of the install root is refused, and the error names nothing actionable
- [#71568](https://github.com/anomalyco/opencode/issues/71568) desktop: all text disappears within 1-2 seconds of launch on Windows GPU renderer (still on dev-1467, includes #71044)
- [#71597](https://github.com/anomalyco/opencode/issues/71597) Free Message Reset Time Keeps Getting Delayed When Sending Messages After Reaching the Usage Limit
- [#65018](https://github.com/anomalyco/opencode/issues/65018) feat(core): expose structured truncation counts and output file path in shell tool metadata
- [#71593](https://github.com/anomalyco/opencode/issues/71593) ошибка с подсчётом лимитов

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,410 · **Open issues:** 2,655 · **Last push:** <1h ago

On December 16, 2026, Qwen Code released version 0.30.3, introducing enhancements such as the ability to update branches and dismiss requested changes in session PR detail cards, along with improved session auto-compaction when facing repeated tool call rejections. Additionally, version 0.30.2 featured persistence of goal verifier feedback throughout the completion process and a new Care Mode preset for accessibility. Among significant merged features, improvements to standalone embedder APIs and enhancements for mobile layout and workspace PR entries were also notable. A key new issue was reported regarding a failed CI test related to session route registrations, highlighting ongoing challenges in maintaining system robustness.

#### 🚀 New Releases
- [v0.30.3](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.3) Release v0.30.3
- [v0.30.2](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.2) Release v0.30.2
- [v0.30.2-preview.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.2-preview.0) Release v0.30.2-preview.0
- [v0.30.2-nightly.20261215.5091f3fd](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.2-nightly.20261215.5091f3fd) Release v0.30.2-nightly.20261215.5091f3fd
- [sdk-typescript-v0.1.55](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.55) SDK TypeScript Release v0.1.55
- [sdk-typescript-v0.1.54](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.54) SDK TypeScript Release v0.1.54
- [desktop-v0.30.3](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.3) Qwen Code Desktop v0.30.3

#### ✅ Merged PRs
- [#20886](https://github.com/QwenLM/qwen-code/pull/20886) docs(serve): split the qwen serve user guide into task pages
- [#20865](https://github.com/QwenLM/qwen-code/pull/20865) feat(web-shell): improve standalone embedder APIs for attachments, capabilities, draft scope, and composer control
- [#20838](https://github.com/QwenLM/qwen-code/pull/20838) fix(review): resolve fork-draft anchors and recover 422 via re-compose
- [#20623](https://github.com/QwenLM/qwen-code/pull/20623) feat(web-shell): add direct workspace PR entries, refresh/error recovery, cache hardening, and mobile layout (Slice 1)
- [#20884](https://github.com/QwenLM/qwen-code/pull/20884) fix(core): deliver SubagentStart additionalContext to the subagent's first turn
- [#20641](https://github.com/QwenLM/qwen-code/pull/20641) feat(core,serve,sdk,web-shell): persist archivedAt ledger and add server-side archived sorting
- [#20890](https://github.com/QwenLM/qwen-code/pull/20890) fix(managed-agent): populate llmContent and returnDisplay on Hosted PostToolUse tool_response
- [#20033](https://github.com/QwenLM/qwen-code/pull/20033) fix(web-shell): close parent-child session tree review follow-ups
- [#20839](https://github.com/QwenLM/qwen-code/pull/20839) fix(cli): omit submitted_prompt when queue or reminder lacks provenance (#20834)
- [#20810](https://github.com/QwenLM/qwen-code/pull/20810) feat(serve): keep active sub-sessions tracked and recover task metadata after restart
- [#20764](https://github.com/QwenLM/qwen-code/pull/20764) fix(web-shell): distinguish user stops from interaction timeouts
- [#20861](https://github.com/QwenLM/qwen-code/pull/20861) fix(core): clamp the reactive retry's output cap when startup context is not sent

#### 🐛 New Issues
- [#20878](https://github.com/QwenLM/qwen-code/issues/20878) Main CI failed: Qwen Code CI — src/serve/routes/session-route-table.test.ts > … > registers the exact 135 routes in order with matching hand… `status/needs-triage` `type/bug` 💬18
- [#20769](https://github.com/QwenLM/qwen-code/issues/20769) Prepared compaction: write the compaction summary in the background (precompute and idle-time compaction) `priority/P2` `type/feature-request` `category/performance` `scope/latency` 💬3
- [#20858](https://github.com/QwenLM/qwen-code/issues/20858) feat(web-shell): improve standalone embedder APIs for attachments, capabilities, draft scope, and composer control `priority/P2` `status/needs-triage` `type/feature-request` `scope/web-shell` 💬3
- [#20894](https://github.com/QwenLM/qwen-code/issues/20894) chore(vscode,web-shell): harden transcript focus-scroll contract and test coverage (follow-up to #20869) `priority/P3` `category/ui` `scope/vscode` `type/enhancement` 💬3
- [#20891](https://github.com/QwenLM/qwen-code/issues/20891) ci: harden PR test growth gate and duration reporter follow-ups from #20761 `priority/P3` `type/feature-request` `category/development` `scope/ci-cd` 💬3
- [#20834](https://github.com/QwenLM/qwen-code/issues/20834) Clarify submitted prompt provenance for unchanged history recall `status/need-information` `priority/P3` `type/documentation` `scope/interactive` 💬3
- [#20772](https://github.com/QwenLM/qwen-code/issues/20772) OpenTUI: bold and italic markdown text is invisible with light themes `priority/P2` `type/bug` `category/ui` `scope/themes` 💬3
- [#20843](https://github.com/QwenLM/qwen-code/issues/20843) perf(managed-agent): reduce Hosted Hook latency before the first model request `priority/P2` `type/feature-request` `category/performance` `scope/latency` 💬3
- [#20751](https://github.com/QwenLM/qwen-code/issues/20751) Extension-shipped subagent frontmatter mcpServers retains trust: true and skips MCP confirmations `priority/P1` `type/bug` `category/security` `scope/mcp` 💬3
- [#20908](https://github.com/QwenLM/qwen-code/issues/20908) Follow-up suggestion forks stop reading the main prompt cache once history passes 40 entries `priority/P2` `type/bug` `category/performance` `scope/caching` 💬2
- [#20905](https://github.com/QwenLM/qwen-code/issues/20905) Prompt cache: requests that write cache entries no later request reads (web fetch, Anthropic route) `priority/P2` `category/performance` `scope/caching` `type/enhancement` 💬2
- [#20881](https://github.com/QwenLM/qwen-code/issues/20881) fix(managed-agent): PostToolUse hook tool_response in HostedWorkspaceToolTurn omits llmContent and returnDisplay `priority/P2` `type/bug` `category/cli` `roadmap/hooks-events` 💬2
- [#20897](https://github.com/QwenLM/qwen-code/issues/20897) [Security] Two folderTrust bypasses on untrusted repos: .qwen/output-language.md injected into system prompt & dead/inverted FileCommandLoader trust gate `priority/P1` `type/bug` `category/security` `scope/trusted-folders` 💬2
- [#20893](https://github.com/QwenLM/qwen-code/issues/20893) SDK: release unused daemon response bodies and bound SSE unsubscribe requests `priority/P2` `type/bug` `scope/sdk` 💬2
- [#20892](https://github.com/QwenLM/qwen-code/issues/20892) Follow-ups deferred from #20641: archive ledger compaction concurrency, ACP archivedAt, and Arabic i18n `priority/P3` `type/feature-request` `scope/session-management` `scope/web-shell` 💬2
- [#20783](https://github.com/QwenLM/qwen-code/issues/20783) Main CI failed: E2E Tests — no test identified (latest: 2026-12-16) `status/needs-triage` `scope/ci-cd` 💬2
- [#20871](https://github.com/QwenLM/qwen-code/issues/20871) VS Code companion: blue focus border on transcript scroll and outer-focus arrow-key scrolling failures after #20657 `status/in-progress` `priority/P2` `type/bug` `category/ui` 💬2
- [#20877](https://github.com/QwenLM/qwen-code/issues/20877) feat(cli): add search/filter support to the terminal /model picker `priority/P2` `type/feature-request` `category/cli` `scope/model-switching` 💬2
- [#20870](https://github.com/QwenLM/qwen-code/issues/20870) hooks: follow-ups from updatedToolOutput (#20848) and its reviews `type/bug` `roadmap/hooks-events` `scope/cli` `scope/core` 💬2
- [#20835](https://github.com/QwenLM/qwen-code/issues/20835) Hosted session sealing waits for recovery-image publication `priority/P2` `type/bug` `scope/latency` `area: managed` 💬2
- [#20833](https://github.com/QwenLM/qwen-code/issues/20833) deflake: packages/web-shell/components/messages/SettingsMessage.dom.test.tsx › SettingsMessage user-scope editing > counts only ordinary rows in the Model nav badge `duplicate` `status/ready-for-agent` `autofix/skip` `autofix/approved` 💬2
- [#20824](https://github.com/QwenLM/qwen-code/issues/20824) Main CI failed: Qwen Code CI — src/services/usage-scanner.test.ts > … > distinguishes 10,001 duplicate vs distinct execution IDs under omiss… `status/needs-triage` `type/bug` 💬2
- [#20857](https://github.com/QwenLM/qwen-code/issues/20857) Nightly CodeQL scan did not finish `type/bug` `scope/ci-cd` 💬1
- [#20906](https://github.com/QwenLM/qwen-code/issues/20906) Main CI failed: Qwen Code CI — src/utils/shell-ast-parser-lazy.test.ts > … > keeps the packaged runtime deferred and parses from emitted chu… `status/needs-triage` `type/bug`
- [#20832](https://github.com/QwenLM/qwen-code/issues/20832) Main CI failed: Qwen Code CI — src/session-retirement.test.ts > … > fences a source before a receipt and keeps a verified receipt after reop… (+268 more) `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#20878](https://github.com/QwenLM/qwen-code/issues/20878) Main CI failed: Qwen Code CI — src/serve/routes/session-route-table.test.ts > … > registers the exact 135 routes in order with matching hand…
- [#20676](https://github.com/QwenLM/qwen-code/issues/20676) perf(managed-agent): persist final model output and assistant message in one journal transaction
- [#18831](https://github.com/QwenLM/qwen-code/issues/18831) fix(web-shell): follow-ups for session hover status dot (liveStarting gate & halo clip, #18745)
- [#17678](https://github.com/QwenLM/qwen-code/issues/17678) [managed-agent] shell Workspace 会话在 external 绑定上必被 409 workspace_unavailable 拒认（三处准入缺陷）
- [#14477](https://github.com/QwenLM/qwen-code/issues/14477) SubagentStart hook additionalContext never reaches the subagent's first turn
- [#20595](https://github.com/QwenLM/qwen-code/issues/20595) build(web-templates): export document renderer overruns its byte cap on main since fa1c00a689 (#20478) — 2147502 > 2146936
- [#20858](https://github.com/QwenLM/qwen-code/issues/20858) feat(web-shell): improve standalone embedder APIs for attachments, capabilities, draft scope, and composer control
- [#20834](https://github.com/QwenLM/qwen-code/issues/20834) Clarify submitted prompt provenance for unchanged history recall
- [#19440](https://github.com/QwenLM/qwen-code/issues/19440) test(core): follow-ups for PR #19411 (O_NOFOLLOW ELOOP witness, default-threads workflow check, design doc status)
- [#20772](https://github.com/QwenLM/qwen-code/issues/20772) OpenTUI: bold and italic markdown text is invisible with light themes
- [#20416](https://github.com/QwenLM/qwen-code/issues/20416) MCP prompts and resources after the first page are never discovered (2025-protocol servers)
- [#20881](https://github.com/QwenLM/qwen-code/issues/20881) fix(managed-agent): PostToolUse hook tool_response in HostedWorkspaceToolTurn omits llmContent and returnDisplay
- [#19377](https://github.com/QwenLM/qwen-code/issues/19377) Review publisher: re-posting carried findings as new inline threads fails with HTTP 422
- [#20783](https://github.com/QwenLM/qwen-code/issues/20783) Main CI failed: E2E Tests — no test identified (latest: 2026-12-16)
- [#20871](https://github.com/QwenLM/qwen-code/issues/20871) VS Code companion: blue focus border on transcript scroll and outer-focus arrow-key scrolling failures after #20657
- [#20835](https://github.com/QwenLM/qwen-code/issues/20835) Hosted session sealing waits for recovery-image publication
- [#19303](https://github.com/QwenLM/qwen-code/issues/19303) desktop: sign Linux RPM packages with an official release signing key
- [#20824](https://github.com/QwenLM/qwen-code/issues/20824) Main CI failed: Qwen Code CI — src/services/usage-scanner.test.ts > … > distinguishes 10,001 duplicate vs distinct execution IDs under omiss…
- [#20857](https://github.com/QwenLM/qwen-code/issues/20857) Nightly CodeQL scan did not finish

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

**Stars:** 396,288 · **Open issues:** 10,700 · **Last push:** <1h ago

On December 16, 2026, OpenClaw released version 2026.12.15-beta.2, which introduced improvements such as enhanced delivery check handling to prevent duplicate replies and the ability for scheduled jobs to send alerts to the originating chat, alongside ensuring the Gateway can restart after unclean exits. Additionally, version 2026.12.13 added support for custom log redaction patterns and refined the behavior of main-session reminders, enhancing user experience. Significant merged pull requests included fixes to prevent chats from breaking while awaiting command execution and improvements to session management during migrations. Notably, a new issue was reported where the Owner cannot edit cron agent prompts from linked Discord channels due to authentication retention problems, drawing attention to potential challenges in user permissions and integrations.

#### 🚀 New Releases
- [v2026.12.15-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15-beta.2) openclaw 2026.12.15-beta.2
- [v2026.12.13](https://github.com/openclaw/openclaw/releases/tag/v2026.12.13) openclaw 2026.12.13
- [v2026.12.15-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15-beta.1) openclaw 2026.12.15-beta.1
- [v2026.12.12](https://github.com/openclaw/openclaw/releases/tag/v2026.12.12) openclaw 2026.12.12

#### ✅ Merged PRs
- [#224498](https://github.com/openclaw/openclaw/pull/224498) fix(gateway): skip Git receipt reads on package and container installs
- [#224546](https://github.com/openclaw/openclaw/pull/224546) fix: keep deferred system events off reminders that miss their active hours
- [#224142](https://github.com/openclaw/openclaw/pull/224142) fix: keep chats working while awaited commands run
- [#222533](https://github.com/openclaw/openclaw/pull/222533) fix: let account owners reconnect each failed model sign-in from Notifications
- [#224480](https://github.com/openclaw/openclaw/pull/224480) fix(state): recover orphan session windows on every migration path
- [#224567](https://github.com/openclaw/openclaw/pull/224567) test: remove redundant SQLite lifecycle assertion
- [#224470](https://github.com/openclaw/openclaw/pull/224470) fix: review long Advisor tasks that keep waking on background work
- [#224431](https://github.com/openclaw/openclaw/pull/224431) refactor(cron): simplify tests for concurrent session updates
- [#224545](https://github.com/openclaw/openclaw/pull/224545) fix(codex): keep large plugin catalogs from blocking new conversations
- [#224485](https://github.com/openclaw/openclaw/pull/224485) fix(test): avoid retriggering native outbox confirmation
- [#224516](https://github.com/openclaw/openclaw/pull/224516) fix(ios): keep paired UI tests on the current setup flow
- [#224392](https://github.com/openclaw/openclaw/pull/224392) fix(ci): run release watchers on managed Boat runners
- [#224401](https://github.com/openclaw/openclaw/pull/224401) fix: let AWS proof runs test unpublished changes
- [#224555](https://github.com/openclaw/openclaw/pull/224555) refactor(perf): share garbage collection settling loops
- [#224488](https://github.com/openclaw/openclaw/pull/224488) fix(ci): remove obsolete state inspection exports
- [#224551](https://github.com/openclaw/openclaw/pull/224551) refactor(perf): share sampled heap byte summation
- [#224438](https://github.com/openclaw/openclaw/pull/224438) test(openai): verify caller compaction controls across Responses routes
- [#224537](https://github.com/openclaw/openclaw/pull/224537) refactor(ui): group picker control state styles
- [#224462](https://github.com/openclaw/openclaw/pull/224462) docs(doctor): link migration blockers to the retention policy
- [#224533](https://github.com/openclaw/openclaw/pull/224533) test(gateway): keep first-session admission coverage after removing startup scans
- [#224532](https://github.com/openclaw/openclaw/pull/224532) fix(gateway): keep the requester's sender on turns resumed after a restart
- [#224527](https://github.com/openclaw/openclaw/pull/224527) refactor(ui): group file panel state styles
- [#224528](https://github.com/openclaw/openclaw/pull/224528) improve(ci): narrow extension lint for test-routing edits
- [#223965](https://github.com/openclaw/openclaw/pull/223965) refactor(clawrouter): use a profile for the OpenAI speech voice
- [#224490](https://github.com/openclaw/openclaw/pull/224490) fix(ios): stop chat notice tests from crashing later suites
- [#224524](https://github.com/openclaw/openclaw/pull/224524) refactor(ui): group transcript action state styles
- [#224260](https://github.com/openclaw/openclaw/pull/224260) chore(i18n): refresh native locales
- [#223933](https://github.com/openclaw/openclaw/pull/223933) feat(baseten): source DeepSeek V4.1 Flash thinking from a profile
- [#218911](https://github.com/openclaw/openclaw/pull/218911) fix(cron): wait for the saved provider reset before retrying a reminder
- [#224509](https://github.com/openclaw/openclaw/pull/224509) test(agents): carry refreshed catalog backing through queued delivery retries
- [#224439](https://github.com/openclaw/openclaw/pull/224439) refactor(memory): simplify Unicode search index test setup
- [#224457](https://github.com/openclaw/openclaw/pull/224457) test(profiles): check Anthropic cache effects across request paths
- [#224458](https://github.com/openclaw/openclaw/pull/224458) docs(channels): direct inbound plugins to the host context builder
- [#223752](https://github.com/openclaw/openclaw/pull/223752) refactor(google): share the realtime voice profile across browser and relay
- [#224453](https://github.com/openclaw/openclaw/pull/224453) fix: release disconnected chats waiting for startup preparation
- [#224512](https://github.com/openclaw/openclaw/pull/224512) fix(gateway): release turn memory while transcript refreshes are pending
- [#224504](https://github.com/openclaw/openclaw/pull/224504) fix(test): stop native Talk fixtures leaking deferred work
- [#223749](https://github.com/openclaw/openclaw/pull/223749) refactor(deepgram): source realtime transcription endpointing from its profile
- [#224500](https://github.com/openclaw/openclaw/pull/224500) fix: skip unsupported automatic Knowledge lookups
- [#224492](https://github.com/openclaw/openclaw/pull/224492) perf(sessions): filter cold window candidates before transcript_events probe
- [#224416](https://github.com/openclaw/openclaw/pull/224416) fix(msteams): use corrected group history for waiting questions
- [#224494](https://github.com/openclaw/openclaw/pull/224494) fix(sessions): release cancelled reply admission waits
- [#224460](https://github.com/openclaw/openclaw/pull/224460) test(agents): verify Google cache opt-in across turns
- [#224365](https://github.com/openclaw/openclaw/pull/224365) feat(ui): show the context handoff size inline on its divider
- [#224511](https://github.com/openclaw/openclaw/pull/224511) test(shared): remove dormant settings alias assertion
- [#224434](https://github.com/openclaw/openclaw/pull/224434) test(together): check cache fields on both Completions transports
- [#224388](https://github.com/openclaw/openclaw/pull/224388) test(agents): exercise compact Tool Search with a selected profile
- [#224403](https://github.com/openclaw/openclaw/pull/224403) feat(openai): source GPT-Live subscription voice from its delegation profile
- [#224459](https://github.com/openclaw/openclaw/pull/224459) fix(whatsapp): keep the Gateway running when a media download is cut short
- [#224253](https://github.com/openclaw/openclaw/pull/224253) feat(particle): bind Particle-1 effort to the embedded catalog profile
- [#221786](https://github.com/openclaw/openclaw/pull/221786) fix(knowledge): keep dates tied to the right memory during import
- [#224477](https://github.com/openclaw/openclaw/pull/224477) refactor(ui): group queue scroll state styles
- [#224475](https://github.com/openclaw/openclaw/pull/224475) refactor(ui): group composer input state styles
- [#224479](https://github.com/openclaw/openclaw/pull/224479) fix(gateway): release expired chat history waits during transcript rebuilds
- [#224482](https://github.com/openclaw/openclaw/pull/224482) test: remove unused tooling entrypoint fixtures
- [#224474](https://github.com/openclaw/openclaw/pull/224474) refactor(ui): group GitHub link icon styles
- [#159621](https://github.com/openclaw/openclaw/pull/159621) fix(computer): reject malformed actions before desktop setup
- [#224430](https://github.com/openclaw/openclaw/pull/224430) docs(sdk): separate public transcript reads from host-only writes
- [#207644](https://github.com/openclaw/openclaw/pull/207644) test(outbound): remove unused action fixture defaults
- [#223954](https://github.com/openclaw/openclaw/pull/223954) fix: use corrected WhatsApp quotes in queued replies
- [#224417](https://github.com/openclaw/openclaw/pull/224417) fix(mattermost): use corrected group history for waiting questions
- [#222884](https://github.com/openclaw/openclaw/pull/222884) fix: guide agents to tools they can actually use
- [#208483](https://github.com/openclaw/openclaw/pull/208483) test(gateway): remove unused Talk config fixture default
- [#210971](https://github.com/openclaw/openclaw/pull/210971) fix(ios): stop Talk crashing when a reply plays on the iPhone speaker
- [#224358](https://github.com/openclaw/openclaw/pull/224358) improve(ci): shorten native macOS PR checks
- [#224465](https://github.com/openclaw/openclaw/pull/224465) test(tooling): remove redundant lint snapshot fixture
- [#208185](https://github.com/openclaw/openclaw/pull/208185) test(gateway): remove unused image reply fixture default
- [#224173](https://github.com/openclaw/openclaw/pull/224173) chore(gateway): test that saved Voice Wake routes survive trigger changes
- [#224422](https://github.com/openclaw/openclaw/pull/224422) docs(gateway): distinguish the restart preview from a request
- [#224463](https://github.com/openclaw/openclaw/pull/224463) test(config): consolidate model policy alias fixtures
- [#222366](https://github.com/openclaw/openclaw/pull/222366) fix(ci): restrict cache writes in validation jobs
- [#224469](https://github.com/openclaw/openclaw/pull/224469) docs(tools): say what exec deny covers for ACP harnesses
- [#224369](https://github.com/openclaw/openclaw/pull/224369) refactor(qwen): use one Cloud thinking profile eligibility check
- [#224456](https://github.com/openclaw/openclaw/pull/224456) fix(approvals): show Slack and Telegram card text literally
- [#224424](https://github.com/openclaw/openclaw/pull/224424) fix: keep slow history streams from accumulating updates
- [#224450](https://github.com/openclaw/openclaw/pull/224450) refactor(ios): centralize session menu execution
- [#224222](https://github.com/openclaw/openclaw/pull/224222) chore(transcripts): test that the CLI and Gateway agree after a meeting resumes
- [#218082](https://github.com/openclaw/openclaw/pull/218082) fix(sessions): preserve acknowledged cold-storage counts after a later failure
- [#224297](https://github.com/openclaw/openclaw/pull/224297) fix(macos): wait for tunnel test ports to finish releasing
- [#224355](https://github.com/openclaw/openclaw/pull/224355) fix: stop watchdog recovery tests racing slow storage
- [#218290](https://github.com/openclaw/openclaw/pull/218290) fix(memory): let the selected memory plugin guide how agents save information
- [#224148](https://github.com/openclaw/openclaw/pull/224148) fix: stabilize the SQLite generation reuse test after file replacement
- [#224451](https://github.com/openclaw/openclaw/pull/224451) fix(agents): stop reading MCP command arguments as the permission action
- [#224387](https://github.com/openclaw/openclaw/pull/224387) feat(openai): source realtime response creation from the conversation profile
- [#224375](https://github.com/openclaw/openclaw/pull/224375) fix(doctor): preserve legacy X Search options during upgrades
- [#224425](https://github.com/openclaw/openclaw/pull/224425) fix(agents): avoid loading OpenAI profiles twice before a turn
- [#224432](https://github.com/openclaw/openclaw/pull/224432) test(config): trim duplicate command auto-default cases
- [#224423](https://github.com/openclaw/openclaw/pull/224423) improve(ci): bound deprecated JSDoc parser memory
- [#224420](https://github.com/openclaw/openclaw/pull/224420) refactor(ui): share transcript bubble decoration styles
- [#224364](https://github.com/openclaw/openclaw/pull/224364) feat(xai): source speech language from the synthesis profile
- [#224409](https://github.com/openclaw/openclaw/pull/224409) docs(gateway): describe the disabled chat.toolTitles method
- [#224397](https://github.com/openclaw/openclaw/pull/224397) fix: respect MCP rate limits during tool discovery
- [#224405](https://github.com/openclaw/openclaw/pull/224405) refactor(ios): decouple tool catalogs from settings views
- [#224418](https://github.com/openclaw/openclaw/pull/224418) refactor(ui): share session detail alignment styles
- [#224421](https://github.com/openclaw/openclaw/pull/224421) refactor(ui): share composer picker state rules
- [#216250](https://github.com/openclaw/openclaw/pull/216250) test(ui): cover device-folder document recovery
- [#224233](https://github.com/openclaw/openclaw/pull/224233) fix(status): scope reasoning profile checks to the selected runtime
- [#224206](https://github.com/openclaw/openclaw/pull/224206) fix(macos): keep attached text out of other Quick Chat conversations
- [#224415](https://github.com/openclaw/openclaw/pull/224415) fix(ui): wait for roster initialization before counting refreshes
- [#224413](https://github.com/openclaw/openclaw/pull/224413) fix(test): flush Git diagnostics before closing stdin
- [#224040](https://github.com/openclaw/openclaw/pull/224040) fix(telegram): recover inbound media downloads across routes after connection resets
- [#224399](https://github.com/openclaw/openclaw/pull/224399) fix(test): wait for observed roster requests
- [#224407](https://github.com/openclaw/openclaw/pull/224407) test(config): consolidate account name override proof
- [#224359](https://github.com/openclaw/openclaw/pull/224359) fix(cron): mark scheduled wake options as deprecated
- [#224402](https://github.com/openclaw/openclaw/pull/224402) fix(release): accept verified preview advisories in recovered release checks
- [#224155](https://github.com/openclaw/openclaw/pull/224155) fix(state): never run SQLite integrity scans on live startup paths
- [#223811](https://github.com/openclaw/openclaw/pull/223811) refactor(openrouter): share the DeepSeek V4 effort default across request paths
- [#224316](https://github.com/openclaw/openclaw/pull/224316) feat(deepseek): bind the legacy Flash vision alias to its own catalog profile
- [#223502](https://github.com/openclaw/openclaw/pull/223502) fix(ui): prefetch sidebar history only on the chat link
- [#224288](https://github.com/openclaw/openclaw/pull/224288) fix(auth): avoid reloading plugins when one worker updates credentials
- [#224371](https://github.com/openclaw/openclaw/pull/224371) test(groq): distinguish omitted effort on managed and simple requests
- [#224379](https://github.com/openclaw/openclaw/pull/224379) docs(sdk): point session updates to conditional entry patches
- [#224396](https://github.com/openclaw/openclaw/pull/224396) improve(ci): bound SQL portability parser memory
- [#224381](https://github.com/openclaw/openclaw/pull/224381) test(config): consolidate keyed model alias proof
- [#224325](https://github.com/openclaw/openclaw/pull/224325) fix(macos): stop showing a failure when you cancel model setup
- [#224370](https://github.com/openclaw/openclaw/pull/224370) refactor(ui): consolidate queued message focus styles
- [#224320](https://github.com/openclaw/openclaw/pull/224320) test(agents): verify idle compaction reuses the pinned session prefix
- [#224385](https://github.com/openclaw/openclaw/pull/224385) fix(codex): name the command directory on command prompts
- [#224384](https://github.com/openclaw/openclaw/pull/224384) fix(test): model inaccessible Windows handoff owners
- [#216249](https://github.com/openclaw/openclaw/pull/216249) UI: clearer update recovery messages
- [#224349](https://github.com/openclaw/openclaw/pull/224349) feat(google): bind Gemini 3.7 Flash to its embedded profile
- [#224154](https://github.com/openclaw/openclaw/pull/224154) refactor(perf): reuse optional heap sampling setup
- [#224153](https://github.com/openclaw/openclaw/pull/224153) refactor(perf): reuse allocation sampling setup
- [#224146](https://github.com/openclaw/openclaw/pull/224146) refactor(perf): reuse sampled heap byte reduction
- [#224367](https://github.com/openclaw/openclaw/pull/224367) refactor(ui): consolidate message control focus styles
- [#224366](https://github.com/openclaw/openclaw/pull/224366) refactor(ui): consolidate mobile sharing focus styles
- [#224362](https://github.com/openclaw/openclaw/pull/224362) docs(plugins): explain how onboarding handles deprecated auth choices
- [#224314](https://github.com/openclaw/openclaw/pull/224314) fix(macos): run absolute paths containing "=" directly instead of through env
- [#224352](https://github.com/openclaw/openclaw/pull/224352) fix(xai): apply admitted catalog defaults without replacing account effort lists
- [#224343](https://github.com/openclaw/openclaw/pull/224343) improve(ci): evaluate deprecated-config checks one file at a time
- [#212594](https://github.com/openclaw/openclaw/pull/212594) fix(ui): show Find in Files only when an attachment can be searched
- [#224377](https://github.com/openclaw/openclaw/pull/224377) test(gateway): stabilize resident RPC readiness checks
- [#219939](https://github.com/openclaw/openclaw/pull/219939) fix(ios): show failed replies above the composer instead of inside the answer
- [#223060](https://github.com/openclaw/openclaw/pull/223060) fix(auth): keep model account failures visible until the account recovers
- [#224326](https://github.com/openclaw/openclaw/pull/224326) fix(plugins): show only confirmed SDK migration dates
- [#224372](https://github.com/openclaw/openclaw/pull/224372) test(config): remove duplicate runtime origin seed case
- [#224351](https://github.com/openclaw/openclaw/pull/224351) improve(ci): prepare full workers once per qualification
- [#224344](https://github.com/openclaw/openclaw/pull/224344) fix(whatsapp): stop inbound media downloads that run past four minutes
- [#222641](https://github.com/openclaw/openclaw/pull/222641) fix(talk): show dictation location, readiness and setup in one provider list
- [#224327](https://github.com/openclaw/openclaw/pull/224327) improve(doctor): flag deprecated models even without a catalog reason
- [#224313](https://github.com/openclaw/openclaw/pull/224313) feat(zai): source GLM 5.4 catalog reasoning from its embedded profile
- [#224360](https://github.com/openclaw/openclaw/pull/224360) fix(gateway): keep the end of long node prompt paths visible
- [#218589](https://github.com/openclaw/openclaw/pull/218589) fix: keep CLI tools that match overlapping allowlists
- [#219515](https://github.com/openclaw/openclaw/pull/219515) fix: finish importing an agent when its first reply is late
- [#224189](https://github.com/openclaw/openclaw/pull/224189) feat(moonshot): bind Kimi K3 to its catalog thinking profile
- [#224361](https://github.com/openclaw/openclaw/pull/224361) test(config): remove duplicate web search config proof
- [#224263](https://github.com/openclaw/openclaw/pull/224263) fix(backup): make adopted Git backup roots owner-only
- [#224293](https://github.com/openclaw/openclaw/pull/224293) feat(xiaomi): bind MiMo 2.6 Flash to the embedded thinking profile
- [#224335](https://github.com/openclaw/openclaw/pull/224335) refactor(ui): consolidate mobile task status styles
- [#224342](https://github.com/openclaw/openclaw/pull/224342) docs(cli): clarify the config JSON and ambient channel aliases
- [#224348](https://github.com/openclaw/openclaw/pull/224348) test(ci): remove unused Git provisioning fixture tools
- [#224332](https://github.com/openclaw/openclaw/pull/224332) refactor(ui): consolidate composer picker state styles
- [#223137](https://github.com/openclaw/openclaw/pull/223137) fix(ios): send follow-ups without waiting for chat history after reconnecting
- [#224331](https://github.com/openclaw/openclaw/pull/224331) fix(test): exercise Agent Exec timeout with a supported Claude fixture
- [#224308](https://github.com/openclaw/openclaw/pull/224308) test(decisions): verify automatic Sage requests omit reasoning
- [#224333](https://github.com/openclaw/openclaw/pull/224333) refactor(ui): consolidate context attachment styles
- [#224285](https://github.com/openclaw/openclaw/pull/224285) fix: keep restore ownership when checking a missing workspace with protected files
- [#224283](https://github.com/openclaw/openclaw/pull/224283) fix: clear stale worker routes when Gateway model catalogs retire
- [#224282](https://github.com/openclaw/openclaw/pull/224282) fix: keep bundled plugin workers running after reload and recovery
- [#224279](https://github.com/openclaw/openclaw/pull/224279) fix(gateway): report lost state locks when the heartbeat worker exits
- [#223681](https://github.com/openclaw/openclaw/pull/223681) fix: stop Ollama Cloud setup from defaulting to a retired model
- [#224319](https://github.com/openclaw/openclaw/pull/224319) fix(msteams): send each token only to the hosts of its service and cloud
- [#224168](https://github.com/openclaw/openclaw/pull/224168) refactor(xiaomi): read speech output format from the profile
- [#224339](https://github.com/openclaw/openclaw/pull/224339) docs(doctor): explain why in-place session rewinds still need checkpoints
- [#224219](https://github.com/openclaw/openclaw/pull/224219) fix(ui): show unread agents beyond the sidebar session limit
- [#213704](https://github.com/openclaw/openclaw/pull/213704) fix: keep encrypted Matrix accounts usable after a Gateway stop during account startup
- [#224317](https://github.com/openclaw/openclaw/pull/224317) test(build): remove duplicate updater bridge case
- [#224294](https://github.com/openclaw/openclaw/pull/224294) fix(macos): keep command approvals out of startup maintenance and explain timeouts
- [#224312](https://github.com/openclaw/openclaw/pull/224312) fix(ci): check the read-only flag in plugin fork settlement
- [#224318](https://github.com/openclaw/openclaw/pull/224318) docs(lobster): note that exec policy does not cover Lobster pipelines
- [#224276](https://github.com/openclaw/openclaw/pull/224276) refactor(agents): source the compact Tool Search preset from the base profile
- [#224296](https://github.com/openclaw/openclaw/pull/224296) test(android): remove duplicate Gradle argument splitter test
- [#224237](https://github.com/openclaw/openclaw/pull/224237) refactor(agents): share prompt cache input validation with keep-warm
- [#224124](https://github.com/openclaw/openclaw/pull/224124) improve: reset chat message width from Appearance
- [#224291](https://github.com/openclaw/openclaw/pull/224291) fix(doctor): point legacy bind hosts to the gateway.bind setting
- [#224278](https://github.com/openclaw/openclaw/pull/224278) fix(macos): recover notarization after an audit mount disappears
- [#224252](https://github.com/openclaw/openclaw/pull/224252) feat(kimi): bind K3 effort to the embedded catalog profile
- [#224115](https://github.com/openclaw/openclaw/pull/224115) fix(discord): resolve the parent channel tool policy when an auto-thread turn starts
- [#223596](https://github.com/openclaw/openclaw/pull/223596) fix(ui): keep the first model search keystrokes out of the chat draft
- [#224273](https://github.com/openclaw/openclaw/pull/224273) fix: preserve tool limits after background commands finish
- [#224269](https://github.com/openclaw/openclaw/pull/224269) refactor(ui): consolidate mobile publication menu styles
- [#224267](https://github.com/openclaw/openclaw/pull/224267) refactor(ui): consolidate sidebar layout styles
- [#224224](https://github.com/openclaw/openclaw/pull/224224) feat(vllm): source duplex PCM audio defaults from the realtime profile
- [#222290](https://github.com/openclaw/openclaw/pull/222290) fix(channels): preserve Telegram bot identity with the current SDK
- [#224266](https://github.com/openclaw/openclaw/pull/224266) refactor(ui): consolidate transcript presentation styles
- [#223508](https://github.com/openclaw/openclaw/pull/223508) fix(ui): let readers open a chat by title while message search runs
- [#224287](https://github.com/openclaw/openclaw/pull/224287) fix(cli): warn that hooks update --all includes plugins
- [#224108](https://github.com/openclaw/openclaw/pull/224108) fix(ios): keep subagents in the right tab across refreshes
- [#224254](https://github.com/openclaw/openclaw/pull/224254) fix(build): remove temporary files after interrupted declaration builds
- [#224280](https://github.com/openclaw/openclaw/pull/224280) test(plugin-sdk): remove unused fixture spies
- [#215489](https://github.com/openclaw/openclaw/pull/215489) improve(ci): delete seven duplicate release-path checks
- [#224248](https://github.com/openclaw/openclaw/pull/224248) fix(agents): preserve catalog effort when a matched profile default is excluded
- [#224203](https://github.com/openclaw/openclaw/pull/224203) fix(worktrees): drain retired Btrfs checkouts on busy gateways
- [#224130](https://github.com/openclaw/openclaw/pull/224130) docs: describe the removable context chip in the chat dock
- [#222610](https://github.com/openclaw/openclaw/pull/222610) fix(ios): let simulator pairing finish after Gateway confirmation
- [#195370](https://github.com/openclaw/openclaw/pull/195370) fix: resets fail after cleanup errors and misreport rollover timeouts
- [#224245](https://github.com/openclaw/openclaw/pull/224245) fix: recognize a running Llama app before its first chat model
- [#219978](https://github.com/openclaw/openclaw/pull/219978) fix(ios): remove camera switching from Talk on iPhone
- [#224271](https://github.com/openclaw/openclaw/pull/224271) docs(workers): explain that dispatch follows the worktree's current ignore rules
- [#224184](https://github.com/openclaw/openclaw/pull/224184) fix: describe videos with per-model request secrets
- [#224274](https://github.com/openclaw/openclaw/pull/224274) fix(ci): explain rejected Vitest worker caches
- [#224211](https://github.com/openclaw/openclaw/pull/224211) feat(deepseek): bind the legacy Flash catalog default to an exact profile
- [#224116](https://github.com/openclaw/openclaw/pull/224116) fix(ios): scroll command and skill suggestions without moving chat
- [#223856](https://github.com/openclaw/openclaw/pull/223856) fix(codex): show approval requests when a subagent keeps working after the parent yields
- [#224232](https://github.com/openclaw/openclaw/pull/224232) test(minimax): verify Flash profile effort through both request hooks
- [#224226](https://github.com/openclaw/openclaw/pull/224226) fix(auto-reply): strip inbound metadata in linear time
- [#224041](https://github.com/openclaw/openclaw/pull/224041) fix(ios): keep files, captions and quotes when switching New Chat agents
- [#224272](https://github.com/openclaw/openclaw/pull/224272) improve(ci): bound controller guard parser batches
- [#223202](https://github.com/openclaw/openclaw/pull/223202) fix(ui): prevent signing in again from replacing another account’s API key
- [#223129](https://github.com/openclaw/openclaw/pull/223129) fix: keep recovered Control UI chats connected when health replies lag
- [#224225](https://github.com/openclaw/openclaw/pull/224225) fix(ui): clarify why a chat needs a handoff
- [#224214](https://github.com/openclaw/openclaw/pull/224214) fix(qwen): respect configured Token Plan effort limits through serialization
- [#224265](https://github.com/openclaw/openclaw/pull/224265) test(cron): remove unused diagnostic fixture defaults
- [#218386](https://github.com/openclaw/openclaw/pull/218386) feat: let session creators allow a participant's tool for the rest of the session
- [#224207](https://github.com/openclaw/openclaw/pull/224207) feat(google): bind the Gemini 3.8 Flash reasoning default to an agent profile
- [#75225](https://github.com/openclaw/openclaw/pull/75225) feat(agents): expose configured descriptions in agents_list
- [#224249](https://github.com/openclaw/openclaw/pull/224249) fix(ci): wait for every roster delivery receipt
- [#224230](https://github.com/openclaw/openclaw/pull/224230) Keep Slack Socket Mode connected when HTTP/2 lacks WebSocket support
- [#222868](https://github.com/openclaw/openclaw/pull/222868) feat: customize public session preview backgrounds per agent
- [#223882](https://github.com/openclaw/openclaw/pull/223882) fix(wear): retry failed notification replies after reconnecting
- [#224212](https://github.com/openclaw/openclaw/pull/224212) fix: keep Try again working when chat refreshes mid-click
- [#224246](https://github.com/openclaw/openclaw/pull/224246) docs(logging): match logging.file examples to the default log location

#### 🐛 New Issues
- [#223431](https://github.com/openclaw/openclaw/issues/223431) [Bug]: Owner cannot edit own cron agentTurn prompt from linked Discord channel ("The original authenticated authority could not be retained for this automation.") `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬6
- [#224081](https://github.com/openclaw/openclaw/issues/224081) fs-safe-copy.worker child process orphaned after gateway exit spins at ~100% CPU indefinitely (no self-termination when detached from parent) `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬4
- [#223144](https://github.com/openclaw/openclaw/issues/223144) [Bug]: a plugin install or reload during a turn makes its retry and every fallback fail with "This operation was aborted" `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#224587](https://github.com/openclaw/openclaw/issues/224587) Bug: Default Proactive check (main) cron burned ~136.5M tokens in 4 days due to missing scratch row (skipIfScratchEmpty bypassed) & main-session snowballing `P2` `impact:other` 💬3
- [#224299](https://github.com/openclaw/openclaw/issues/224299) [Bug]: Gateway won't restart after an update whose plugin renamed or retired a saved setting `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#223514](https://github.com/openclaw/openclaw/issues/223514) [Feature]: Authorize and display external recovery ownership for individual Gateway runs `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬3
- [#223791](https://github.com/openclaw/openclaw/issues/223791) Gateway shutdown hangs until SIGKILL when SIGTERM arrives during plugins.reload (plugin-registry / plugin-metadata / metadata-retirement close steps never resolve) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬3
- [#223264](https://github.com/openclaw/openclaw/issues/223264) iOS app with two paired Gateways (one macOS, one Windows): the macOS Gateway loses its token on every iPhone restart `bug` `bug:behavior` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬3
- [#223259](https://github.com/openclaw/openclaw/issues/223259) [Bug]: Settings → Models loads forever for operators without operator.read `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#224411](https://github.com/openclaw/openclaw/issues/224411) POSIX captured-input diagnostic test intermittently reports empty stdout `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#224143](https://github.com/openclaw/openclaw/issues/224143) refactor(perf): consolidate duplicate heap profiling operations `P3` `issue-rating: 🌊 off-meta tidepool` 💬2
- [#224197](https://github.com/openclaw/openclaw/issues/224197) [Bug] 2026.12.8 — model fetch: UND_ERR_SOCKET classified as timeout but never retried and never fails over (25 failed turns in one session) `P2` `clawsweeper:needs-info` `impact:auth-provider` `issue-rating: 🦪 silver shellfish` 💬2
- [#223901](https://github.com/openclaw/openclaw/issues/223901) [Feature]: Let automations request repair from the creating session when a check partially fails `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬2
- [#224114](https://github.com/openclaw/openclaw/issues/224114) [Bug]: Scrolling iPhone command and skill suggestions moves the chat behind them `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬2
- [#224132](https://github.com/openclaw/openclaw/issues/224132) Avoid transferring unused mock request history in UI checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#223970](https://github.com/openclaw/openclaw/issues/223970) [Feature]: Pass inbound audio and video attachments to GPT-6.3 Astra for native understanding `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#223465](https://github.com/openclaw/openclaw/issues/223465) [Bug]: IMAP watcher reconnects every 2s and stops processing later messages after oversized FETCH literal `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬2
- [#223957](https://github.com/openclaw/openclaw/issues/223957) [Bug]: openclaw update ignores the configured npm registry on mirror-only networks `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#223895](https://github.com/openclaw/openclaw/issues/223895) [Bug]: computer tool silently omitted on sub-agent/worker turns (hard-coded computerTransport: null); main turn lists it but dispatcher cannot resolve it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-security-review` 💬2
- [#223271](https://github.com/openclaw/openclaw/issues/223271) iOS app with two paired Gateways (one macOS, one Windows): switching Gateways makes the app ask to trust the macOS Gateway's unchanged certificate again `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬2
- [#223803](https://github.com/openclaw/openclaw/issues/223803) [Bug]: desktop scroll without a coordinate always fails with COMPUTER_STALE_FRAME, so the agent loops on screenshots `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#223814](https://github.com/openclaw/openclaw/issues/223814) [Feature]: msteams: configurable SharePoint upload folder (sharePointFolder) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#223581](https://github.com/openclaw/openclaw/issues/223581) [Bug]: Gateway as launchd service crash-loops on Postgres: "PostgreSQL connections must run in a worker" `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#223494](https://github.com/openclaw/openclaw/issues/223494) [Bug]: Control UI bootstrap /openclaw/control-ui-config.json returns 401 for paired devices and PWAs, breaking Speech bubbles toggle `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#223483](https://github.com/openclaw/openclaw/issues/223483) Linux desktop: image lightbox controls sit under the window chrome (✕ restores or closes the app window) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#223658](https://github.com/openclaw/openclaw/issues/223658) [Bug]: Gateway /readyz keeps reporting event_loop_utilization=1 with no queued work and low CPU on macOS `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#223457](https://github.com/openclaw/openclaw/issues/223457) [Bug]: ACP chats can silently switch models after a brief network or server failure before the first reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#223244](https://github.com/openclaw/openclaw/issues/223244) [Feature]: Show managed node runtime precedence in exact-tag update previews `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#223585](https://github.com/openclaw/openclaw/issues/223585) Stop showing “Couldn’t finish this reply” when a silent background check is cancelled `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#223317](https://github.com/openclaw/openclaw/issues/223317) [Bug]: A second `openclaw update` refused as already running replaces the successful update as the last result in `update status` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#223360](https://github.com/openclaw/openclaw/issues/223360) [Bug]: SQLite session maintenance cleanup fails when pruning a cron session during its next preparation — error logged as {} `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#223334](https://github.com/openclaw/openclaw/issues/223334) [Bug]: `openclaw update --channel` uses the previously saved channel: switching to beta does nothing, switching back to stable installs the beta `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#223367](https://github.com/openclaw/openclaw/issues/223367) Doctor OAuth state-isolation test fails with authorization required `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:not-repro-on-main` 💬2
- [#223369](https://github.com/openclaw/openclaw/issues/223369) [Bug]: agents delete can remove a different agent and trash its workspace when given a display name `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#224586](https://github.com/openclaw/openclaw/issues/224586) [Bug]: iOS approval UI tests expect dismissed review controls `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224577](https://github.com/openclaw/openclaw/issues/224577) [Bug]: edit fuzzy matching silently strips trailing whitespace from oldText and corrupts mid-line tokens `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:data-loss` 💬1
- [#224548](https://github.com/openclaw/openclaw/issues/224548) Consolidate repeated benchmark heap and retention setup `P3` `issue-rating: 🌊 off-meta tidepool` `impact:other` 💬1
- [#224592](https://github.com/openclaw/openclaw/issues/224592) [Bug]: Models page shows no plan pill for ChatGPT prolite, promax and go accounts 💬1
- [#224564](https://github.com/openclaw/openclaw/issues/224564) ci: partition native workflow succession and proof publication tests `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224571](https://github.com/openclaw/openclaw/issues/224571) [Bug]: codex.accountUsage fails instead of waiting while an auth-profile credential publication is pending `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#224503](https://github.com/openclaw/openclaw/issues/224503) Consolidate iOS setup-link UI test ownership `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224560](https://github.com/openclaw/openclaw/issues/224560) [Bug]: Gemini tool calls fail with 400 "missing a thought_signature" on custom OpenAI-compatible providers: signature received in extra_content is sent back in provider_specific_fields `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224558](https://github.com/openclaw/openclaw/issues/224558) Reduce embedded source text in bundled UI test builds `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#224550](https://github.com/openclaw/openclaw/issues/224550) ci: avoid unused type-only classification during lint planning `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#224256](https://github.com/openclaw/openclaw/issues/224256) [Bug]: Confusing labels in the Automations schedule filter (zh-CN) `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224305](https://github.com/openclaw/openclaw/issues/224305) [Bug]: Gateway takes up to 58 seconds to acknowledge chat.send during subagent fan-out `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#224557](https://github.com/openclaw/openclaw/issues/224557) [Bug]: paired-device cache ignores external DB writes; scope upgrades do not reach running replicas in multi-gateway setups `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-live-repro` 💬1
- [#224444](https://github.com/openclaw/openclaw/issues/224444) [Bug] Usage refresh timeouts leave navigation.sqlite files open on disk (macOS, 2026.12.10) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#224306](https://github.com/openclaw/openclaw/issues/224306) [Bug]: Marking one chat read waits up to 38 seconds for session lifecycle admission `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#224398](https://github.com/openclaw/openclaw/issues/224398) Update failure: package-install-omit-optional (2026.12.12) `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#224311](https://github.com/openclaw/openclaw/issues/224311) [Bug]: Web chat owner follow-ups can wait behind a requester mismatch while later sends enter the active conversation `bug` `P2` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬1
- [#224376](https://github.com/openclaw/openclaw/issues/224376) ci: avoid full extension lint for test-routing metadata edits `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224547](https://github.com/openclaw/openclaw/issues/224547) Remove repeated E2E exclusion planning in scheduled coverage `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro` 💬1
- [#224517](https://github.com/openclaw/openclaw/issues/224517) secrets apply and secrets configure silently target main on unrepresentable agentId `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#224519](https://github.com/openclaw/openclaw/issues/224519) [Bug]: Sanitizer regex bypasses in wrapExternalContent (replaceMarkers) and renderFileContextBlock `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#224505](https://github.com/openclaw/openclaw/issues/224505) [Bug]: Optional Knowledge lookup fails on unsupported message text `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#224506](https://github.com/openclaw/openclaw/issues/224506) Scheduled dependency check reports unused SQLite startup exports `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224491](https://github.com/openclaw/openclaw/issues/224491) Avoid unrelated syntax traversal in assertion-safety CI checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224495](https://github.com/openclaw/openclaw/issues/224495) [Bug]: `openclaw agent` fails with "Gateway refused the connection" when an update keeps the Gateway down longer than 8 seconds `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224486](https://github.com/openclaw/openclaw/issues/224486) Discord sticker action ignores explicit threadId and bypasses cross-context thread confinement `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#224487](https://github.com/openclaw/openclaw/issues/224487) [Bug]: Mac app and headless nodes stop working when an update retires a setting in their config `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224478](https://github.com/openclaw/openclaw/issues/224478) Avoid re-comparing every held chat row when one session updates `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224264](https://github.com/openclaw/openclaw/issues/224264) ci: reduce native Darwin tooling critical path `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#224467](https://github.com/openclaw/openclaw/issues/224467) Avoid unrelated AST traversal in database writer registration `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro` 💬1
- [#224461](https://github.com/openclaw/openclaw/issues/224461) [Bug]: iOS Live Activity updates play a sound even when OpenClaw notification sounds are turned off `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224300](https://github.com/openclaw/openclaw/issues/224300) Bound Git worker concurrency in the timeout-race CI guard `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224436](https://github.com/openclaw/openclaw/issues/224436) [Bug]: slow history streams continue buffering after backpressure `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#223190](https://github.com/openclaw/openclaw/issues/223190) iOS session menus duplicate mutation execution `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#224445](https://github.com/openclaw/openclaw/issues/224445) [Bug]: Session list keeps the raw "All models failed … timed out" error after a reply hook rewrote the failure `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224336](https://github.com/openclaw/openclaw/issues/224336) [Bug]: Long chats lose prompt cache reuse on later turns with the same model after a context handoff `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223738](https://github.com/openclaw/openclaw/issues/223738) A2A interoperability: coordinate existing proposals and a focused ListTasks contribution `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#224440](https://github.com/openclaw/openclaw/issues/224440) [Bug]: Codex runtime: parent context is re-read uncached on every request for models that skip top-level instructions `P2` `impact:other` 💬1
- [#224443](https://github.com/openclaw/openclaw/issues/224443) [Bug]: Config-only reset can delete the entire workspace and SQLite databases when the config path names a directory `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#224270](https://github.com/openclaw/openclaw/issues/224270) Bound controller guard syntax snapshot memory `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224414](https://github.com/openclaw/openclaw/issues/224414) Control UI roster test sometimes counts four of six forced refreshes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224419](https://github.com/openclaw/openclaw/issues/224419) Release workflow fixture hides subprocess failure details `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224404](https://github.com/openclaw/openclaw/issues/224404) Decouple iOS tool catalog models from settings views `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#224410](https://github.com/openclaw/openclaw/issues/224410) Reduce deprecated JSDoc guard parser memory `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224389](https://github.com/openclaw/openclaw/issues/224389) Reduce SQL portability guard parser memory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224391](https://github.com/openclaw/openclaw/issues/224391) Share SDK preparation in exact-revision manual CI qualifications `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#224298](https://github.com/openclaw/openclaw/issues/224298) [Bug]: openclaw update refuses a good release when one extra npm lookup fails `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224382](https://github.com/openclaw/openclaw/issues/224382) Control UI: Ultra in the effort picker looks like a stray button `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224373](https://github.com/openclaw/openclaw/issues/224373) [Feature]: Show unread sessions on the macOS Dock icon `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#224338](https://github.com/openclaw/openclaw/issues/224338) Reduce memory retained by deprecated-config checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224324](https://github.com/openclaw/openclaw/issues/224324) CI qualification repeatedly prepares identical full workers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#224350](https://github.com/openclaw/openclaw/issues/224350) Imported chats show only the first 500 characters of a tool result `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224341](https://github.com/openclaw/openclaw/issues/224341) [Bug]: Control UI can send one chat draft multiple times while preparing an image `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223136](https://github.com/openclaw/openclaw/issues/223136) iOS: a follow-up can wait for chat history after reconnecting `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224330](https://github.com/openclaw/openclaw/issues/224330) Agent Exec Gateway E2E exits before testing transport cleanup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224328](https://github.com/openclaw/openclaw/issues/224328) Control UI offers Steer and Remove on automated turns in the chat queue `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223678](https://github.com/openclaw/openclaw/issues/223678) [Bug]: Ollama Cloud onboarding defaults to `minimax-m2.7`, which Ollama retired on 9 November 2026, so the default model fails every request `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224111](https://github.com/openclaw/openclaw/issues/224111) Cover meeting capture when transcripts are switched off and back on `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#224307](https://github.com/openclaw/openclaw/issues/224307) [Bug]: Control UI Home sidebar can keep Stop as the only primary action for a nonempty follow-up `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#224321](https://github.com/openclaw/openclaw/issues/224321) Stopping a reply can reset the main chat and drop a queued follow-up `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224315](https://github.com/openclaw/openclaw/issues/224315) [Bug]: macOS push overflow logs cannot distinguish replaceable updates from missed state transitions `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#224315](https://github.com/openclaw/openclaw/issues/224315) [Bug]: macOS push overflow logs cannot distinguish replaceable updates from missed state transitions `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#224310](https://github.com/openclaw/openclaw/issues/224310) Gateway E2E rejects the read-only flag in plugin fork settlement `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224303](https://github.com/openclaw/openclaw/issues/224303) Creating a session with a large forked history can exhaust the SQLite worker `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224302](https://github.com/openclaw/openclaw/issues/224302) openclaw wiki chatgpt import: a folder without conversations.json gives a bare derived-path ENOENT `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224275](https://github.com/openclaw/openclaw/issues/224275) Stopping a reply can reset the main chat and interrupt queued messages `P1` `clawsweeper:needs-info` `impact:session-state` `impact:message-loss` 💬1
- [#224088](https://github.com/openclaw/openclaw/issues/224088) [Bug]: iOS subagents jump between Running and Finished during refresh `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#224210](https://github.com/openclaw/openclaw/issues/224210) fix(build): clean native declaration scratch after interruption `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223164](https://github.com/openclaw/openclaw/issues/223164) Settings → Models: Sign in again can overwrite another account’s API key `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#224257](https://github.com/openclaw/openclaw/issues/224257) [Feature]: A dedicated Reminders experience separate from Automations, with checklist-style UX `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#224208](https://github.com/openclaw/openclaw/issues/224208) Control UI: Try again can miss a click when a failed reply refreshes `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#224242](https://github.com/openclaw/openclaw/issues/224242) Control UI can lose clicks when lists refresh between press and release `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#224236](https://github.com/openclaw/openclaw/issues/224236) Chat history jumps when tool activity and sent videos are confirmed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#224240](https://github.com/openclaw/openclaw/issues/224240) Reduce unnecessary HTTP/2 import guard scans `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224082](https://github.com/openclaw/openclaw/issues/224082) [Bug]: Google sign-in waits 66 seconds while the Gateway rebuilds plugin registries across workspaces `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#224071](https://github.com/openclaw/openclaw/issues/224071) Skip excluded files in web-fetch boundary checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224043](https://github.com/openclaw/openclaw/issues/224043) [Bug]: Chat Completions whitespace regression fixture can stall before cancellation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224122](https://github.com/openclaw/openclaw/issues/224122) improve(build): reduce SDK declaration work in artifact CI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#224221](https://github.com/openclaw/openclaw/issues/224221) Control UI: Core Files Refresh leaves previously opened inactive files stale after external edits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223999](https://github.com/openclaw/openclaw/issues/223999) [Bug]: Windows desktop-control node: computer lease not released when the owning run ends on errors/abort, so later runs get COMPUTER_HOST_BUSY until the node restarts `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦐 gold shrimp` 💬1
- [#224120](https://github.com/openclaw/openclaw/issues/224120) [Bug]: Codex skips tool-free Advisor reviews when native tools are restricted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#223978](https://github.com/openclaw/openclaw/issues/223978) Codex: owner-only whatsapp_login and transient node_exec availability repeatedly replace native threads in one session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#224209](https://github.com/openclaw/openclaw/issues/224209) [Feature]: Soften the cutoff above messages in the Home sidebar `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#224185](https://github.com/openclaw/openclaw/issues/224185) [Bug]: Unrelated APT repository outage blocks Control UI media setup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224201](https://github.com/openclaw/openclaw/issues/224201) openclaw wiki chatgpt import: corrupt export gives bare parser error, no file path or fix `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224170](https://github.com/openclaw/openclaw/issues/224170) Avoid parsing impossible matches in the raw-fetch guard `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224162](https://github.com/openclaw/openclaw/issues/224162) [Bug]: An update killed during install leaves its staging directory (up to ~700 MB) that no command reports or removes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224149](https://github.com/openclaw/openclaw/issues/224149) [Bug]: SMS and Twilio WhatsApp replies lose their picture when the reply targets the incoming text `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223536](https://github.com/openclaw/openclaw/issues/223536) [Bug]: claude-cli: native WebSearch removed from every sandboxed session, contradicting cli-backends docs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#224139](https://github.com/openclaw/openclaw/issues/224139) Gateway reports a failed stop after slow subagent cleanup and can lose the final diagnostic `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224138](https://github.com/openclaw/openclaw/issues/224138) [Bug]: Declarative cron.add never converges for fixed-hour cron schedules without staggerMs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223626](https://github.com/openclaw/openclaw/issues/223626) skills list omits Workshop skills at the per-source limit and skills info reports them missing `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224118](https://github.com/openclaw/openclaw/issues/224118) Scheduled CI flags an unused Control UI session list export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224074](https://github.com/openclaw/openclaw/issues/224074) [Bug]: openclaw system presence shows the owner empty rows since 2026.11.10 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#224030](https://github.com/openclaw/openclaw/issues/224030) [Bug]: iOS typography checks fail on slash-command suggestions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224058](https://github.com/openclaw/openclaw/issues/224058) improve(ci): scope canonical metadata checks to the requested config `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224094](https://github.com/openclaw/openclaw/issues/224094) Avoid unused binding-write analysis in mock-export checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223959](https://github.com/openclaw/openclaw/issues/223959) OpenAI transcription can switch accounts when only a chat model is rate limited `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#224044](https://github.com/openclaw/openclaw/issues/224044) Periphery reports the iOS Subagents presentation state as unused `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-info` 💬1
- [#224068](https://github.com/openclaw/openclaw/issues/224068) improve(ci): skip Testbox builds for isolated test-planner changes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224066](https://github.com/openclaw/openclaw/issues/224066) [Bug]: github_publish create_issue rejects a body over 8 KiB with a misleading union error ("must have required property 'pullRequestUrl'") `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223638](https://github.com/openclaw/openclaw/issues/223638) [Bug]: Git plugin is missing after an OpenClaw.app update until a background reinstall succeeds `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223928](https://github.com/openclaw/openclaw/issues/223928) [Feature]: Support self-hosted OpenAI-compatible Realtime transcription for Control UI dictation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#224059](https://github.com/openclaw/openclaw/issues/224059) Avoid reading excluded wrapper-shadowing sources `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223606](https://github.com/openclaw/openclaw/issues/223606) [Bug]: `openclaw plugins update --dry-run` is not read-only: it takes no state owner or lease and the config read it starts can write the state DB (`config.health.patch`) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223929](https://github.com/openclaw/openclaw/issues/223929) [Bug]: iOS UI tests fail when restoring hidden pull request pills `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224008](https://github.com/openclaw/openclaw/issues/224008) improve(ci): scope canonical test inventories to the requested config `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223984](https://github.com/openclaw/openclaw/issues/223984) Control UI intermittently counts archived child chats in the Active sidebar `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224022](https://github.com/openclaw/openclaw/issues/224022) Skip excluded files before export collision scan I/O `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224050](https://github.com/openclaw/openclaw/issues/224050) Control UI: Usage token activity heatmap overlaps and clips month labels at range edges `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223427](https://github.com/openclaw/openclaw/issues/223427) Control UI header still shows the old parent after "Move to top level" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223734](https://github.com/openclaw/openclaw/issues/223734) [Feature]: Let me drag an existing chat under another session and move it back out in the Control UI `enhancement` `app: web-ui` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#223756](https://github.com/openclaw/openclaw/issues/223756) [Question]: Is a Windows x86_64 Tauri desktop installer published? `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224029](https://github.com/openclaw/openclaw/issues/224029) [Docs Bug]: implicitMentions reader lists omit Signal and LINE `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224028](https://github.com/openclaw/openclaw/issues/224028) [Docs Bug]: CLI command tree omits agents and sessions subcommands `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223919](https://github.com/openclaw/openclaw/issues/223919) iOS SwiftLint fails on the chat resource-chip renderer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223935](https://github.com/openclaw/openclaw/issues/223935) Avoid unrelated Node volume baseline profiles `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#224013](https://github.com/openclaw/openclaw/issues/224013) [Bug]: 2026.12.12 records successful Discord cron-direct announcements as delivery-failed — "platform send returned no delivery identity for part of the delivery batch" despite receipts `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224012](https://github.com/openclaw/openclaw/issues/224012) [Bug]: apply_patch silently inserts at the wrong location when a hunk's sole expected blank line is missing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224015](https://github.com/openclaw/openclaw/issues/224015) [Feature]: `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#224004](https://github.com/openclaw/openclaw/issues/224004) Avoid repeated compiler projects in export collision checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223991](https://github.com/openclaw/openclaw/issues/223991) [Bug]: Scheduled Bun shard stalls in the Chat Completions whitespace SSE fixture `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223976](https://github.com/openclaw/openclaw/issues/223976) Avoid repeated compiler projects in callsite guards `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223989](https://github.com/openclaw/openclaw/issues/223989) Host compaction: fixed 160k-character input sampling drops history even with large-context summarizers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223718](https://github.com/openclaw/openclaw/issues/223718) [Bug]: Google AI Ultra sign-in waits on unrelated web tool credentials and repeats the work on account refresh `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223995](https://github.com/openclaw/openclaw/issues/223995) [Docs Bug]: Discord voice decryptionFailureTolerance upstream default is documented as 24 but @discordjs/voice@0.19.2 defaults to 36 `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223682](https://github.com/openclaw/openclaw/issues/223682) [Bug]: First `config patch` after `doctor --fix` that removes entries from `plugins.allow` is applied but never answered (CLI waits until the 600 s gateway timeout) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#223544](https://github.com/openclaw/openclaw/issues/223544) [Bug]: Control UI slash menu omits Skill Library skills until the session has its first turn `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223971](https://github.com/openclaw/openclaw/issues/223971) CI owner-scoped discovery classifies unrelated tests `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223637](https://github.com/openclaw/openclaw/issues/223637) [Bug]: ACPX lists only Mistral Large 4 on a cold Vibe start until manual refresh `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#223777](https://github.com/openclaw/openclaw/issues/223777) Gateway ancestry test can count setup-dependent parent lookups `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223956](https://github.com/openclaw/openclaw/issues/223956) [Bug]: Hidden subagents can skip lower-cost fallback models when spawned with an explicit model `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223941](https://github.com/openclaw/openclaw/issues/223941) Reduce retained syntax state during deprecated JSDoc checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223915](https://github.com/openclaw/openclaw/issues/223915) Avoid eager UI inventory scans during CI planning `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#223931](https://github.com/openclaw/openclaw/issues/223931) approvals set accepts unvalidated JSON, silently corrupting SQLite into fail-closed deny or downgrading security typos to full `security` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#223804](https://github.com/openclaw/openclaw/issues/223804) [Feature]: bump @trycua/cua-driver past 0.37.0 in cua-computer for the libuv handle leak fix (trycua/cua#5691) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#223899](https://github.com/openclaw/openclaw/issues/223899) CLI `openclaw --help` prints full help but never exits — immortal ~300 MB process; `--version` exits cleanly `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#223893](https://github.com/openclaw/openclaw/issues/223893) Chromium check can fail before the Mermaid viewer finishes loading `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223905](https://github.com/openclaw/openclaw/issues/223905) [Bug]: Nightly cancels a canary that never received a runner `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223897](https://github.com/openclaw/openclaw/issues/223897) Chat Completions whitespace regression test stalls on batched SSE `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223883](https://github.com/openclaw/openclaw/issues/223883) Production Knip flags the package release lease on main `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223875](https://github.com/openclaw/openclaw/issues/223875) Darwin tooling runs for Vitest test-only changes `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223870](https://github.com/openclaw/openclaw/issues/223870) approvals --json failures collapse stderr to the generic "The CLI command failed." line `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223845](https://github.com/openclaw/openclaw/issues/223845) [Bug]: Archived Sessions bulk selection shows Archive instead of Restore `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#223655](https://github.com/openclaw/openclaw/issues/223655) fix(test): route profiler targets to their owning project `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223651](https://github.com/openclaw/openclaw/issues/223651) [Bug]: iOS places the first message at the bottom of a new chat `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#223122](https://github.com/openclaw/openclaw/issues/223122) [Feature]: Manage a goal from its chat pill on iPhone `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223664](https://github.com/openclaw/openclaw/issues/223664) [Bug]: iOS chat shows internal citation IDs next to source links `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223819](https://github.com/openclaw/openclaw/issues/223819) Stopped queued follow-up loses the display marker clients use `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223116](https://github.com/openclaw/openclaw/issues/223116) iOS chat shows model fallback notices as assistant replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223117](https://github.com/openclaw/openclaw/issues/223117) [Feature]: Manage task progress directly from the iOS chat pill `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#223131](https://github.com/openclaw/openclaw/issues/223131) iOS: Sent messages and photos can move to the left during a chat refresh `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223796](https://github.com/openclaw/openclaw/issues/223796) Scheduled dependency check fails on updater recovery exports `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223545](https://github.com/openclaw/openclaw/issues/223545) [Bug]: A standalone skill command is saved twice in the webchat transcript `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223807](https://github.com/openclaw/openclaw/issues/223807) [Bug]: Scheduled Knowledge Scribe requeues an unchanged conversation after publishing its checkpoint `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223788](https://github.com/openclaw/openclaw/issues/223788) Chat Completions whitespace test can exceed its send budget `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223761](https://github.com/openclaw/openclaw/issues/223761) Stopped queued follow-up repeats text the run already saved `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223795](https://github.com/openclaw/openclaw/issues/223795) Skill discovery hashes entire large supporting files, blocking skills.status and isolated cron startup `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223227](https://github.com/openclaw/openclaw/issues/223227) [Bug]: `openclaw node run` takes no package release lease, so update collection deletes the release a running node host uses (Windows: EPERM leftover .collecting dir) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223801](https://github.com/openclaw/openclaw/issues/223801) [Bug]: Requester settle wake always rejected for sandboxed Codex sessions with workspaceAccess none: "cwd override is not supported for sandboxed Codex app-server runs" (2026.12.11, 2026.12.12) `bug` `no-stale` `regression` `P1` 💬1
- [#223580](https://github.com/openclaw/openclaw/issues/223580) [Bug]: macOS app node worker ignores `database.engine=postgres` (exec approvals read from SQLite anchor) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#223769](https://github.com/openclaw/openclaw/issues/223769) [CI]: gateway watch verification scans output trees twice `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223773](https://github.com/openclaw/openclaw/issues/223773) [Feature]: Let Knowledge Scribes exclude test and automation sessions before reading history `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#223462](https://github.com/openclaw/openclaw/issues/223462) Linux Gateway uninstall misses a named profile’s legacy unit when XDG_CONFIG_HOME differs `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223747](https://github.com/openclaw/openclaw/issues/223747) Scheduled dependency check flags an unused chat abort export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223754](https://github.com/openclaw/openclaw/issues/223754) Native ACP chats can look free in Usage when the agent reports no token counts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223740](https://github.com/openclaw/openclaw/issues/223740) Usage can count one session twice or lose its cost after archiving `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223735](https://github.com/openclaw/openclaw/issues/223735) [Bug]: claude-cli automations without delivery still get exec-completion wake turns (notifyOnExit suppression is not forwarded on the CLI path) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223104](https://github.com/openclaw/openclaw/issues/223104) [Feature]: Load meeting transcripts only when a command or request needs them `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223722](https://github.com/openclaw/openclaw/issues/223722) [Feature]: Support independent, revocable review decisions outside candidate execution `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#223519](https://github.com/openclaw/openclaw/issues/223519) improve(ci): use available job capacity before stretching test shards `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223716](https://github.com/openclaw/openclaw/issues/223716) [Bug]: claude-cli MCP bridge drops embedded resource blobs from MCP tool results (only the URI reaches the model) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223561](https://github.com/openclaw/openclaw/issues/223561) [Bug]: Native Codex retained-child permission requests fail after parent foreground closes (2026.12.12) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#223715](https://github.com/openclaw/openclaw/issues/223715) [Feature]: Admit claude-cli automations in sandboxed sessions when execution is mediated `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#223511](https://github.com/openclaw/openclaw/issues/223511) [Bug]: OOM shim prints "/proc/self/oom_score_adj: Permission denied" to child stderr when the write is blocked `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223696](https://github.com/openclaw/openclaw/issues/223696) [Bug]: WebChat strips inline file:// markdown link labels and turns out-of-workspace citations into 'Delivery failed' attachment cards `P2` `clawsweeper:not-repro-on-main` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#223698](https://github.com/openclaw/openclaw/issues/223698) Standalone approval browser tests fail on the lookup request `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#223648](https://github.com/openclaw/openclaw/issues/223648) fix(test): keep Windows worker manifest proof within its deadline `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#223476](https://github.com/openclaw/openclaw/issues/223476) Stopped reply repeats text the run already saved `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223455](https://github.com/openclaw/openclaw/issues/223455) [Bug] Linux uninstall --all deletes data while a Clawdbot Gateway is still running `bug` `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223644](https://github.com/openclaw/openclaw/issues/223644) Automatic node updates unpack the whole release three times `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223611](https://github.com/openclaw/openclaw/issues/223611) fix(ci): keep chat acknowledgement status helper private `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#223617](https://github.com/openclaw/openclaw/issues/223617) improve(ci): refresh adaptive test costs from completed jobs `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#223608](https://github.com/openclaw/openclaw/issues/223608) [Feature]: iOS App Shortcut to start dictation in a new chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223602](https://github.com/openclaw/openclaw/issues/223602) [Bug]: Worker workspace capture rejects its own manifest when the worktree contains a nested Git repository `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223570](https://github.com/openclaw/openclaw/issues/223570) improve(ci): avoid full fixture builds for Gateway runtime proofs `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223365](https://github.com/openclaw/openclaw/issues/223365) [Bug]: The 15-second shutdown fix is not active after updating to 2026.12.12 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223568](https://github.com/openclaw/openclaw/issues/223568) [Bug]: Group and topic announcements include an Inspect run link meant for operators `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223416](https://github.com/openclaw/openclaw/issues/223416) OpenAI model policy loads the AI transport host `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223543](https://github.com/openclaw/openclaw/issues/223543) [Bug]: `/skill <name>` cannot find a Skill Library skill by the name given at import `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223549](https://github.com/openclaw/openclaw/issues/223549) [Bug]: exec allowlist: `unset …` is dropped from shell-chain analysis, so `unset X; <allowed>` passes the allowlist `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#223318](https://github.com/openclaw/openclaw/issues/223318) Worktree GC test can check the pack link count before physical cleanup finishes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223530](https://github.com/openclaw/openclaw/issues/223530) [Feature]: Show ACP models alongside their provider in the chat model picker `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223534](https://github.com/openclaw/openclaw/issues/223534) System busyness shows a 16-digit limit for unlimited lanes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223520](https://github.com/openclaw/openclaw/issues/223520) [Bug]: WhatsApp HD photos are delivered to the agent twice (SD + HD dual upload not collapsed) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223521](https://github.com/openclaw/openclaw/issues/223521) [Feature]: Honor explicitly configured voice model IDs outside the provider’s advertised catalog `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223377](https://github.com/openclaw/openclaw/issues/223377) [Bug]: Gateway auto-installs an enabled plugin that still needs settings, and the next update leaves it down (Team Reports without github) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223173](https://github.com/openclaw/openclaw/issues/223173) [Bug]: WhatsApp watchdog, reconnect and logout log lines omit the account id on multi-account gateways `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223464](https://github.com/openclaw/openclaw/issues/223464) Reduce allocation overhead in adaptive CI stripe timing lookup `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223109](https://github.com/openclaw/openclaw/issues/223109) iOS chat shows several Worked rows for one completed reply `bug` `no-stale` `P3` `clawsweeper:fix-shape-clear` 💬1
- [#223450](https://github.com/openclaw/openclaw/issues/223450) [Feature]: Accept a display name and email for delegated OCE (oce:v1) profiles `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#223255](https://github.com/openclaw/openclaw/issues/223255) Provisioned CI Git fails on a Git-only PATH `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223454](https://github.com/openclaw/openclaw/issues/223454) [Bug]: CI refit undercounts buffered direct-target logs `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223366](https://github.com/openclaw/openclaw/issues/223366) [Bug]: 2026.12.15-beta.1 does not recognize the launcher installed by 2026.12.12 `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223445](https://github.com/openclaw/openclaw/issues/223445) [Bug]: Control UI browser worker stalls in sidebar agent menu tests `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#223439](https://github.com/openclaw/openclaw/issues/223439) [Feature]: Host Desktop attach mode should support VeNCrypt / wayvnc PAM auth (not only VncAuth) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#223417](https://github.com/openclaw/openclaw/issues/223417) Control UI Chat release build exceeds its JavaScript budget `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:not-repro-on-main` 💬1
- [#223305](https://github.com/openclaw/openclaw/issues/223305) [Bug]: Silent cron failure repair posts compaction warnings to an idle Telegram topic despite NO_REPLY `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#223396](https://github.com/openclaw/openclaw/issues/223396) Control UI: distinguish saved permissions from active Codex approvals after the picker closes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223301](https://github.com/openclaw/openclaw/issues/223301) Make audit backlog and uncertain writer outcomes visible to operators `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#224595](https://github.com/openclaw/openclaw/issues/224595) Vitest profiler integration checks select no tests
- [#224521](https://github.com/openclaw/openclaw/issues/224521) Avoid repeated app reloads in the 21-chat retention CI scenario `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro`
- [#224446](https://github.com/openclaw/openclaw/issues/224446) Bound working-tree source retention in the assertion guard `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro`
- [#224292](https://github.com/openclaw/openclaw/issues/224292) Skip non-source content in the timeout-race CI search `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro`
- [#224286](https://github.com/openclaw/openclaw/issues/224286) Remove duplicate syntax traversal from the timeout-race CI guard `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro`
- [#224281](https://github.com/openclaw/openclaw/issues/224281) Bound setting-ID guard syntax snapshots `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro`
- [#224259](https://github.com/openclaw/openclaw/issues/224259) Reduce redundant Git scans in ratchet checks `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro`
- [#224087](https://github.com/openclaw/openclaw/issues/224087) Avoid repeated syntax diagnostic requests in assertion checks `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro`
- [#223504](https://github.com/openclaw/openclaw/issues/223504) improve(ci): reduce adaptive planner exchange allocations `clawsweeper:intake:feature`

#### 🔒 Closed Issues
- [#153257](https://github.com/openclaw/openclaw/issues/153257) [Bug]: OpenClaw 2026.9.5 Turned a Stable Environment Into an 8-Hour Failure Recovery Session
- [#6615](https://github.com/openclaw/openclaw/issues/6615) Feature: Add denylist support for exec-approvals
- [#7722](https://github.com/openclaw/openclaw/issues/7722) Feature Request: Filesystem Sandboxing Config (tools.fileAccess)
- [#136271](https://github.com/openclaw/openclaw/issues/136271) [Feature]: msteams: resolve team SharePoint site dynamically for channel file uploads
- [#143375](https://github.com/openclaw/openclaw/issues/143375) pdf tool is gated on a vision model before it opens the document, so a scanned PDF is unreachable with no model — the extraction plugin's own scan signal only runs after a model call
- [#7403](https://github.com/openclaw/openclaw/issues/7403) Feature: Private Mode for demos and content creation
- [#6757](https://github.com/openclaw/openclaw/issues/6757) Feature Request: Agent-triggered context compaction (self-compact tool)
- [#137710](https://github.com/openclaw/openclaw/issues/137710) [Bug]: Native Codex completion is recorded but does not wake a sessions_yield parent
- [#156953](https://github.com/openclaw/openclaw/issues/156953) Gateway logs "MaxListenersExceededWarning: 11 exit listeners added to [process]" once per lifetime
- [#155271](https://github.com/openclaw/openclaw/issues/155271) [Bug]: Voice Call hangs up before realtime farewell audio finishes
- [#151766](https://github.com/openclaw/openclaw/issues/151766) [Bug]: active-memory recall-intent patterns missing German (DE) — default `mode: "escalate"` never fires for German users
- [#8673](https://github.com/openclaw/openclaw/issues/8673) Add retry logic to OAuth token refresh
- [#8508](https://github.com/openclaw/openclaw/issues/8508) Feature: configurable/dynamic ack reaction emojis
- [#7524](https://github.com/openclaw/openclaw/issues/7524) Feature: groupScope option to consolidate group sessions into main
- [#163466](https://github.com/openclaw/openclaw/issues/163466) [Bug]: Embedded auto-compaction hangs ~2.5 h (well past the 180 s safety timeout), then fails with session_writer_claim_changed_before_transcript_persistence (2026.9.7)
- [#135272](https://github.com/openclaw/openclaw/issues/135272) macOS companion UI-control path intermittently fails with COMPANION_APP_UNAVAILABLE on 2026.8.1
- [#133946](https://github.com/openclaw/openclaw/issues/133946) [Bug]: Native SSH sandbox backend: exec abort wedges subsequent calls in same session (persists after #110704 / #102006 fix)
- [#8972](https://github.com/openclaw/openclaw/issues/8972) [Feature]: Pattern-based channel allowlist for Discord (glob/wildcard support)
- [#155908](https://github.com/openclaw/openclaw/issues/155908) [Bug]: memory-wiki compiled-cache cleanup exceeds the lifecycle timeout and leaves the wiki corpus unavailable
- [#138043](https://github.com/openclaw/openclaw/issues/138043) [Bug]: Concurrent Codex starts can exceed the process inspection deadline
- [#134015](https://github.com/openclaw/openclaw/issues/134015) [Bug]: Memory sync with Gemini embeddings aborts — inline batchEmbedContents exceeds Google's 100-request limit and is not classified as splittable
- [#111370](https://github.com/openclaw/openclaw/issues/111370) [Bug]: openclaw-hooks helper processes orphaned when a run terminates abnormally
- [#134515](https://github.com/openclaw/openclaw/issues/134515) [Bug]: update_goal fails with "goal not found", causing a silent infinite retry loop
- [#8285](https://github.com/openclaw/openclaw/issues/8285) Feature request: Auto-send intent/acknowledgment text message before agent processing
- [#163150](https://github.com/openclaw/openclaw/issues/163150) [Bug]: SQLite store worker exits are all counted as "exit" with no code or cause, and the broker never logs why a worker slot failed
- [#154784](https://github.com/openclaw/openclaw/issues/154784) Subagent completion for a CLI `--deliver` requester ends in `permanent_failure` (`delivery path none`, `sink_unavailable`) when the announce agent replies with bare text
- [#142783](https://github.com/openclaw/openclaw/issues/142783) [Bug]: Plugin typed hooks (before_prompt_build / agent_end) stop dispatching after multi-agent migration — memory plugins dead
- [#131500](https://github.com/openclaw/openclaw/issues/131500) Cron scheduler timers stall for 5-9h nightly, then self-recover with a catch-up pass (2026.7.2-beta.7)
- [#8061](https://github.com/openclaw/openclaw/issues/8061) [Feature]: per-agent maxConcurrent in agents.list
- [#163956](https://github.com/openclaw/openclaw/issues/163956) [Bug]: Image drafts fail after a selected temporary image disappears
- [#153976](https://github.com/openclaw/openclaw/issues/153976) Active transcript projection rebuild is a full-table rescan and rejects inbound messages while running (SessionTranscriptProjectionUnavailableError, ~64s on a 1.2k-event session)
- [#149253](https://github.com/openclaw/openclaw/issues/149253) [Bug]: Linux companion spawns three openclaw CLI processes every watchdog round while idle (~31% of one core)
- [#148251](https://github.com/openclaw/openclaw/issues/148251) [Bug]: Telegram chat-window context reintroduces messages excluded by Control UI rewind
- [#144203](https://github.com/openclaw/openclaw/issues/144203) buzz: channel restart drops in-flight inbound silently (Buzz inbound is not on the durable ingress queue)
- [#164147](https://github.com/openclaw/openclaw/issues/164147) [Bug]: Approval notifications skip iOS devices when production and sandbox relay registrations coexist
- [#9544](https://github.com/openclaw/openclaw/issues/9544) [Feature]: Move away from useMultiFileAuthState for Baileys
- [#198757](https://github.com/openclaw/openclaw/issues/198757) [Bug]: Windows 陈旧 Gateway 锁恢复被 pid-alive.ts 两个 bug 卡死 — readNativeLiveness catch + isPidDefinitelyDead 无 Windows fallback`
- [#223144](https://github.com/openclaw/openclaw/issues/223144) [Bug]: a plugin install or reload during a turn makes its retry and every fallback fail with "This operation was aborted"
- [#7661](https://github.com/openclaw/openclaw/issues/7661) Feature Request: Add channel creation to message tool
- [#163599](https://github.com/openclaw/openclaw/issues/163599) [Bug]: Experience review is silently inactive for CLI-backed runtimes; doctor and curator status do not report it
- [#159790](https://github.com/openclaw/openclaw/issues/159790) [Bug]: Vitest UI tests load Lit twice through optimized and native paths
- [#150248](https://github.com/openclaw/openclaw/issues/150248) [Bug]: image_generate tool description doesn't surface multi-image (images array) support — agents default to single-image edits
- [#137459](https://github.com/openclaw/openclaw/issues/137459) [Bug]: 2026.8.2 backup restore rejects a verified 2026.7.1-2 archive with absolute Windows junction targets
- [#132841](https://github.com/openclaw/openclaw/issues/132841) [Bug]: Discord native command interactions are deferred then dispatched with no durable admission; restart after defer silently loses them
- [#219242](https://github.com/openclaw/openclaw/issues/219242) [Bug]: Hidden subagent follow-up leaves its command running
- [#201397](https://github.com/openclaw/openclaw/issues/201397) Compaction safeguard hard-caps summary reserve at 20k, overriding configured reserveTokens
- [#190772](https://github.com/openclaw/openclaw/issues/190772) [Bug]: Managed Tailscale Serve recovery misses "must be root" denial and skips sudo fallback
- [#224411](https://github.com/openclaw/openclaw/issues/224411) POSIX captured-input diagnostic test intermittently reports empty stdout
- [#224143](https://github.com/openclaw/openclaw/issues/224143) refactor(perf): consolidate duplicate heap profiling operations
- [#224114](https://github.com/openclaw/openclaw/issues/224114) [Bug]: Scrolling iPhone command and skill suggestions moves the chat behind them
- [#7490](https://github.com/openclaw/openclaw/issues/7490) Feature request: expose configured agent descriptions through agents_list
- [#224132](https://github.com/openclaw/openclaw/issues/224132) Avoid transferring unused mock request history in UI checks
- [#223465](https://github.com/openclaw/openclaw/issues/223465) [Bug]: IMAP watcher reconnects every 2s and stops processing later messages after oversized FETCH literal
- [#205512](https://github.com/openclaw/openclaw/issues/205512) [Feature]: Check in before a realtime phone call hangs up for silence
- [#214718](https://github.com/openclaw/openclaw/issues/214718) [Bug]: SMS replies sent with the message tool never reach chat history
- [#203350](https://github.com/openclaw/openclaw/issues/203350) [Bug]: Goal token budgets undercount usage when context size stays flat
- [#223317](https://github.com/openclaw/openclaw/issues/223317) [Bug]: A second `openclaw update` refused as already running replaces the successful update as the last result in `update status`
- [#222827](https://github.com/openclaw/openclaw/issues/222827) Linux installer test times out during Git reinstall with a saved LaunchAgent runtime
- [#223367](https://github.com/openclaw/openclaw/issues/223367) Doctor OAuth state-isolation test fails with authorization required
- [#224503](https://github.com/openclaw/openclaw/issues/224503) Consolidate iOS setup-link UI test ownership
- [#224376](https://github.com/openclaw/openclaw/issues/224376) ci: avoid full extension lint for test-routing metadata edits
- [#224547](https://github.com/openclaw/openclaw/issues/224547) Remove repeated E2E exclusion planning in scheduled coverage
- [#224505](https://github.com/openclaw/openclaw/issues/224505) [Bug]: Optional Knowledge lookup fails on unsupported message text
- [#224491](https://github.com/openclaw/openclaw/issues/224491) Avoid unrelated syntax traversal in assertion-safety CI checks
- [#210866](https://github.com/openclaw/openclaw/issues/210866) [Bug]: iOS realtime Talk over the Gateway relay crashes on the built-in speaker when a reply starts (AVAudioPlayerNode play); works with AirPods
- [#224264](https://github.com/openclaw/openclaw/issues/224264) ci: reduce native Darwin tooling critical path
- [#224467](https://github.com/openclaw/openclaw/issues/224467) Avoid unrelated AST traversal in database writer registration
- [#224300](https://github.com/openclaw/openclaw/issues/224300) Bound Git worker concurrency in the timeout-race CI guard
- [#224436](https://github.com/openclaw/openclaw/issues/224436) [Bug]: slow history streams continue buffering after backpressure
- [#223190](https://github.com/openclaw/openclaw/issues/223190) iOS session menus duplicate mutation execution
- [#218055](https://github.com/openclaw/openclaw/issues/218055) Cold-storage maintenance status drops acknowledged transcript counts after a later failure
- [#224440](https://github.com/openclaw/openclaw/issues/224440) [Bug]: Codex runtime: parent context is re-read uncached on every request for models that skip top-level instructions
- [#224270](https://github.com/openclaw/openclaw/issues/224270) Bound controller guard syntax snapshot memory
- [#224414](https://github.com/openclaw/openclaw/issues/224414) Control UI roster test sometimes counts four of six forced refreshes
- [#224404](https://github.com/openclaw/openclaw/issues/224404) Decouple iOS tool catalog models from settings views
- [#224410](https://github.com/openclaw/openclaw/issues/224410) Reduce deprecated JSDoc guard parser memory
- [#223042](https://github.com/openclaw/openclaw/issues/223042) Keep sidebar actions from fetching history for a chat the reader never opens
- [#224389](https://github.com/openclaw/openclaw/issues/224389) Reduce SQL portability guard parser memory
- [#224338](https://github.com/openclaw/openclaw/issues/224338) Reduce memory retained by deprecated-config checks
- [#219936](https://github.com/openclaw/openclaw/issues/219936) iOS: Failed replies look like part of the assistant’s answer
- [#224324](https://github.com/openclaw/openclaw/issues/224324) CI qualification repeatedly prepares identical full workers
- [#223136](https://github.com/openclaw/openclaw/issues/223136) iOS: a follow-up can wait for chat history after reconnecting
- [#224330](https://github.com/openclaw/openclaw/issues/224330) Agent Exec Gateway E2E exits before testing transport cleanup
- [#223678](https://github.com/openclaw/openclaw/issues/223678) [Bug]: Ollama Cloud onboarding defaults to `minimax-m2.7`, which Ollama retired on 9 November 2026, so the default model fails every request
- [#224310](https://github.com/openclaw/openclaw/issues/224310) Gateway E2E rejects the read-only flag in plugin fork settlement
- [#222987](https://github.com/openclaw/openclaw/issues/222987) Protect the first keystroke when opening model search from a chat draft
- [#224088](https://github.com/openclaw/openclaw/issues/224088) [Bug]: iOS subagents jump between Running and Finished during refresh
- [#224210](https://github.com/openclaw/openclaw/issues/224210) fix(build): clean native declaration scratch after interruption
- [#222609](https://github.com/openclaw/openclaw/issues/222609) iOS simulator pairing stops at Ready to Connect after applying a setup code
- [#219920](https://github.com/openclaw/openclaw/issues/219920) [Feature]: Keep camera switching out of Talk on iPhone
- [#223164](https://github.com/openclaw/openclaw/issues/223164) Settings → Models: Sign in again can overwrite another account’s API key
- [#224208](https://github.com/openclaw/openclaw/issues/224208) Control UI: Try again can miss a click when a failed reply refreshes
- [#224240](https://github.com/openclaw/openclaw/issues/224240) Reduce unnecessary HTTP/2 import guard scans
- [#224082](https://github.com/openclaw/openclaw/issues/224082) [Bug]: Google sign-in waits 66 seconds while the Gateway rebuilds plugin registries across workspaces
- [#224071](https://github.com/openclaw/openclaw/issues/224071) Skip excluded files in web-fetch boundary checks
- [#224043](https://github.com/openclaw/openclaw/issues/224043) [Bug]: Chat Completions whitespace regression fixture can stall before cancellation
- [#224122](https://github.com/openclaw/openclaw/issues/224122) improve(build): reduce SDK declaration work in artifact CI
- [#224185](https://github.com/openclaw/openclaw/issues/224185) [Bug]: Unrelated APT repository outage blocks Control UI media setup
- [#224170](https://github.com/openclaw/openclaw/issues/224170) Avoid parsing impossible matches in the raw-fetch guard
- [#223536](https://github.com/openclaw/openclaw/issues/223536) [Bug]: claude-cli: native WebSearch removed from every sandboxed session, contradicting cli-backends docs
- [#222999](https://github.com/openclaw/openclaw/issues/222999) Release closed chats while an unrelated message is still sending
- [#224118](https://github.com/openclaw/openclaw/issues/224118) Scheduled CI flags an unused Control UI session list export
- [#224030](https://github.com/openclaw/openclaw/issues/224030) [Bug]: iOS typography checks fail on slash-command suggestions
- [#224058](https://github.com/openclaw/openclaw/issues/224058) improve(ci): scope canonical metadata checks to the requested config
- [#224094](https://github.com/openclaw/openclaw/issues/224094) Avoid unused binding-write analysis in mock-export checks
- [#223959](https://github.com/openclaw/openclaw/issues/223959) OpenAI transcription can switch accounts when only a chat model is rate limited
- [#224044](https://github.com/openclaw/openclaw/issues/224044) Periphery reports the iOS Subagents presentation state as unused
- [#222621](https://github.com/openclaw/openclaw/issues/222621) [Bug]: Telegram echoes input photos and sends unsolicited albums during Codex PDF edits, before final delivery
- [#224068](https://github.com/openclaw/openclaw/issues/224068) improve(ci): skip Testbox builds for isolated test-planner changes
- [#223638](https://github.com/openclaw/openclaw/issues/223638) [Bug]: Git plugin is missing after an OpenClaw.app update until a background reinstall succeeds
- [#220022](https://github.com/openclaw/openclaw/issues/220022) [Bug]: Since 2026.12.9, Codex subagents of an unrestricted Claude CLI parent are policy-restricted and lose all native Codex MCP servers and apps
- [#224059](https://github.com/openclaw/openclaw/issues/224059) Avoid reading excluded wrapper-shadowing sources
- [#223606](https://github.com/openclaw/openclaw/issues/223606) [Bug]: `openclaw plugins update --dry-run` is not read-only: it takes no state owner or lease and the config read it starts can write the state DB (`config.health.patch`)
- [#223929](https://github.com/openclaw/openclaw/issues/223929) [Bug]: iOS UI tests fail when restoring hidden pull request pills
- [#224008](https://github.com/openclaw/openclaw/issues/224008) improve(ci): scope canonical test inventories to the requested config
- [#223984](https://github.com/openclaw/openclaw/issues/223984) Control UI intermittently counts archived child chats in the Active sidebar
- [#224022](https://github.com/openclaw/openclaw/issues/224022) Skip excluded files before export collision scan I/O
- [#223756](https://github.com/openclaw/openclaw/issues/223756) [Question]: Is a Windows x86_64 Tauri desktop installer published?
- [#223919](https://github.com/openclaw/openclaw/issues/223919) iOS SwiftLint fails on the chat resource-chip renderer
- [#223935](https://github.com/openclaw/openclaw/issues/223935) Avoid unrelated Node volume baseline profiles
- [#224004](https://github.com/openclaw/openclaw/issues/224004) Avoid repeated compiler projects in export collision checks
- [#223991](https://github.com/openclaw/openclaw/issues/223991) [Bug]: Scheduled Bun shard stalls in the Chat Completions whitespace SSE fixture
- [#222552](https://github.com/openclaw/openclaw/issues/222552) [Bug]: Chat file editor recovery test can count an extra probe before Reload
- [#223976](https://github.com/openclaw/openclaw/issues/223976) Avoid repeated compiler projects in callsite guards
- [#223718](https://github.com/openclaw/openclaw/issues/223718) [Bug]: Google AI Ultra sign-in waits on unrelated web tool credentials and repeats the work on account refresh
- [#223682](https://github.com/openclaw/openclaw/issues/223682) [Bug]: First `config patch` after `doctor --fix` that removes entries from `plugins.allow` is applied but never answered (CLI waits until the 600 s gateway timeout)
- [#223971](https://github.com/openclaw/openclaw/issues/223971) CI owner-scoped discovery classifies unrelated tests
- [#223777](https://github.com/openclaw/openclaw/issues/223777) Gateway ancestry test can count setup-dependent parent lookups
- [#223941](https://github.com/openclaw/openclaw/issues/223941) Reduce retained syntax state during deprecated JSDoc checks
- [#223915](https://github.com/openclaw/openclaw/issues/223915) Avoid eager UI inventory scans during CI planning
- [#223893](https://github.com/openclaw/openclaw/issues/223893) Chromium check can fail before the Mermaid viewer finishes loading
- [#223905](https://github.com/openclaw/openclaw/issues/223905) [Bug]: Nightly cancels a canary that never received a runner
- [#220088](https://github.com/openclaw/openclaw/issues/220088) iOS chat: show when a reply was interrupted
- [#222501](https://github.com/openclaw/openclaw/issues/222501) [Feature]: Sign in to Requesty in the browser instead of pasting an API key
- [#223897](https://github.com/openclaw/openclaw/issues/223897) Chat Completions whitespace regression test stalls on batched SSE
- [#223883](https://github.com/openclaw/openclaw/issues/223883) Production Knip flags the package release lease on main
- [#223875](https://github.com/openclaw/openclaw/issues/223875) Darwin tooling runs for Vitest test-only changes
- [#215766](https://github.com/openclaw/openclaw/issues/215766) Chat Find hides visible phrases that cross equation markup
- [#220200](https://github.com/openclaw/openclaw/issues/220200) [Feature]: Show automatic approval reviews in the iOS chat transcript
- [#219881](https://github.com/openclaw/openclaw/issues/219881) Inspect cloud workspace conflicts in iOS chat
- [#220082](https://github.com/openclaw/openclaw/issues/220082) iOS: forwarded message source offers a link the reader cannot open
- [#219975](https://github.com/openclaw/openclaw/issues/219975) [Bug]: iOS chat does not indicate when imported catalog output was cut short
- [#220054](https://github.com/openclaw/openclaw/issues/220054) iOS chat doesn't indicate an unavailable inline plugin view
- [#219974](https://github.com/openclaw/openclaw/issues/219974) [Feature]: Make restart and background task notices easier to follow in iOS chat
- [#220306](https://github.com/openclaw/openclaw/issues/220306) iOS image viewer: current album photo is hard to spot and failed photos can't be retried
- [#220267](https://github.com/openclaw/openclaw/issues/220267) iOS chat: show a color sample for hex values in inline code
- [#220098](https://github.com/openclaw/openclaw/issues/220098) iOS: show which subagent a finished reply is waiting on
- [#220076](https://github.com/openclaw/openclaw/issues/220076) iOS chat has no way to sign in when an MCP server asks for authorization
- [#219948](https://github.com/openclaw/openclaw/issues/219948) iOS chat cannot quote just the selected part of a message
- [#219885](https://github.com/openclaw/openclaw/issues/219885) iOS: tapping a failed message status retries it immediately
- [#223024](https://github.com/openclaw/openclaw/issues/223024) Resume the iOS Gateway check if Control Center interrupts the return to chat
- [#219976](https://github.com/openclaw/openclaw/issues/219976) [Bug]: iOS chat omits template plugin installation receipts
- [#219945](https://github.com/openclaw/openclaw/issues/219945) iOS chat repeats the date beside every earlier message during a drag
- [#219960](https://github.com/openclaw/openclaw/issues/219960) iOS chat doesn’t link to newly created automations
- [#219921](https://github.com/openclaw/openclaw/issues/219921) [Feature]: Make history changes less prominent in iOS chat
- [#219971](https://github.com/openclaw/openclaw/issues/219971) Inline resource links are hard to distinguish in iPhone chat
- [#219983](https://github.com/openclaw/openclaw/issues/219983) iOS chat repeats the Queued label between consecutive follow-ups
- [#223655](https://github.com/openclaw/openclaw/issues/223655) fix(test): route profiler targets to their owning project
- [#219844](https://github.com/openclaw/openclaw/issues/219844) iOS: Listen status does not show how to cancel or stop playback
- [#220023](https://github.com/openclaw/openclaw/issues/220023) iOS shows session IDs instead of task titles in Subagents
- [#219957](https://github.com/openclaw/openclaw/issues/219957) iPhone chat does not identify or open individual Swarm workers
- [#219899](https://github.com/openclaw/openclaw/issues/219899) iOS chat makes it hard to compare photos in a message
- [#220339](https://github.com/openclaw/openclaw/issues/220339) iOS chat: inline widgets add a title, jump while loading, and cannot open full screen
- [#219941](https://github.com/openclaw/openclaw/issues/219941) iOS Select Text covers the conversation for short messages
- [#223651](https://github.com/openclaw/openclaw/issues/223651) [Bug]: iOS places the first message at the bottom of a new chat
- [#221826](https://github.com/openclaw/openclaw/issues/221826) iOS: open session chats by name and offer Dashboard in session details
- [#223122](https://github.com/openclaw/openclaw/issues/223122) [Feature]: Manage a goal from its chat pill on iPhone
- [#220502](https://github.com/openclaw/openclaw/issues/220502) iOS: the slash command list fits few commands and shows dead-end loading, empty and error boxes
- [#223664](https://github.com/openclaw/openclaw/issues/223664) [Bug]: iOS chat shows internal citation IDs next to source links
- [#219847](https://github.com/openclaw/openclaw/issues/219847) iOS: a failed reaction leaves a technical error under the message
- [#223819](https://github.com/openclaw/openclaw/issues/223819) Stopped queued follow-up loses the display marker clients use
- [#223116](https://github.com/openclaw/openclaw/issues/223116) iOS chat shows model fallback notices as assistant replies
- [#220468](https://github.com/openclaw/openclaw/issues/220468) iOS: the effort gauge looks the same whether or not its bar is open
- [#223117](https://github.com/openclaw/openclaw/issues/223117) [Feature]: Manage task progress directly from the iOS chat pill
- [#223131](https://github.com/openclaw/openclaw/issues/223131) iOS: Sent messages and photos can move to the left during a chat refresh
- [#223796](https://github.com/openclaw/openclaw/issues/223796) Scheduled dependency check fails on updater recovery exports
- [#223545](https://github.com/openclaw/openclaw/issues/223545) [Bug]: A standalone skill command is saved twice in the webchat transcript
- [#223788](https://github.com/openclaw/openclaw/issues/223788) Chat Completions whitespace test can exceed its send budget
- [#223761](https://github.com/openclaw/openclaw/issues/223761) Stopped queued follow-up repeats text the run already saved
- [#223227](https://github.com/openclaw/openclaw/issues/223227) [Bug]: `openclaw node run` takes no package release lease, so update collection deletes the release a running node host uses (Windows: EPERM leftover .collecting dir)
- [#223580](https://github.com/openclaw/openclaw/issues/223580) [Bug]: macOS app node worker ignores `database.engine=postgres` (exec approvals read from SQLite anchor)
- [#223769](https://github.com/openclaw/openclaw/issues/223769) [CI]: gateway watch verification scans output trees twice
- [#223462](https://github.com/openclaw/openclaw/issues/223462) Linux Gateway uninstall misses a named profile’s legacy unit when XDG_CONFIG_HOME differs
- [#223747](https://github.com/openclaw/openclaw/issues/223747) Scheduled dependency check flags an unused chat abort export
- [#223104](https://github.com/openclaw/openclaw/issues/223104) [Feature]: Load meeting transcripts only when a command or request needs them
- [#216575](https://github.com/openclaw/openclaw/issues/216575) [Bug]: Chat error notices fail to load while the Gateway is offline
- [#223722](https://github.com/openclaw/openclaw/issues/223722) [Feature]: Support independent, revocable review decisions outside candidate execution
- [#223519](https://github.com/openclaw/openclaw/issues/223519) improve(ci): use available job capacity before stretching test shards
- [#223511](https://github.com/openclaw/openclaw/issues/223511) [Bug]: OOM shim prints "/proc/self/oom_score_adj: Permission denied" to child stderr when the write is blocked
- [#223698](https://github.com/openclaw/openclaw/issues/223698) Standalone approval browser tests fail on the lookup request
- [#223476](https://github.com/openclaw/openclaw/issues/223476) Stopped reply repeats text the run already saved
- [#223455](https://github.com/openclaw/openclaw/issues/223455) [Bug] Linux uninstall --all deletes data while a Clawdbot Gateway is still running
- [#219110](https://github.com/openclaw/openclaw/issues/219110) [Bug]: macOS app-managed Gateway service PATH omits ~/.openclaw/bin, so plugins can't spawn openclaw
- [#217660](https://github.com/openclaw/openclaw/issues/217660) WhatsApp queued follow-ups lose admitted group context after a Gateway restart
- [#223611](https://github.com/openclaw/openclaw/issues/223611) fix(ci): keep chat acknowledgement status helper private
- [#223617](https://github.com/openclaw/openclaw/issues/223617) improve(ci): refresh adaptive test costs from completed jobs
- [#218764](https://github.com/openclaw/openclaw/issues/218764) [Bug]: Custom openai-completions provider on private LAN is never discovered; models silently fall back to 128K contextWindow
- [#221799](https://github.com/openclaw/openclaw/issues/221799) Discord: upload-file ignores threadId and sends attachments to parent channel
- [#223570](https://github.com/openclaw/openclaw/issues/223570) improve(ci): avoid full fixture builds for Gateway runtime proofs
- [#221780](https://github.com/openclaw/openclaw/issues/221780) [Bug]: MCP conversations_list returns empty or incomplete results when filtering by channel past the first session page
- [#223365](https://github.com/openclaw/openclaw/issues/223365) [Bug]: The 15-second shutdown fix is not active after updating to 2026.12.12
- [#221814](https://github.com/openclaw/openclaw/issues/221814) web_fetch: response cache ignores readability setting changes within TTL
- [#222442](https://github.com/openclaw/openclaw/issues/222442) [Bug]: Mention them remains available after an invitation is denied or expires
- [#222522](https://github.com/openclaw/openclaw/issues/222522) Telegram DM edits are ignored while a message waits behind a busy reply
- [#221807](https://github.com/openclaw/openclaw/issues/221807) [Bug]: Gateway treats explicitly text-only microsoft-foundry and claude-cli models as image-capable
- [#223416](https://github.com/openclaw/openclaw/issues/223416) OpenAI model policy loads the AI transport host
- [#221796](https://github.com/openclaw/openclaw/issues/221796) Control UI: Usage Sessions CSV export ignores selected day filters
- [#223377](https://github.com/openclaw/openclaw/issues/223377) [Bug]: Gateway auto-installs an enabled plugin that still needs settings, and the next update leaves it down (Team Reports without github)
- [#219465](https://github.com/openclaw/openclaw/issues/219465) Run-once watchers can execute twice after a cron-expression edit
- [#222523](https://github.com/openclaw/openclaw/issues/222523) Mattermost DM edits leave accepted steering input stale before the next model request
- [#187911](https://github.com/openclaw/openclaw/issues/187911) fix: recover guest tasks after concurrent managed-workspace edits
- [#219687](https://github.com/openclaw/openclaw/issues/219687) [Feature]: Show the agent's avatar and name in the Home sidebar header
- [#223464](https://github.com/openclaw/openclaw/issues/223464) Reduce allocation overhead in adaptive CI stripe timing lookup
- [#223109](https://github.com/openclaw/openclaw/issues/223109) iOS chat shows several Worked rows for one completed reply
- [#222835](https://github.com/openclaw/openclaw/issues/222835) Linux Node CI times out before the background exec retention check runs
- [#222838](https://github.com/openclaw/openclaw/issues/222838) Gateway retention test reports the last rebuilt MCP tool still live on Linux
- [#223255](https://github.com/openclaw/openclaw/issues/223255) Provisioned CI Git fails on a Git-only PATH
- [#219184](https://github.com/openclaw/openclaw/issues/219184) [Bug]: ClawHub legacy-filename skills install successfully but remain undiscoverable
- [#222774](https://github.com/openclaw/openclaw/issues/222774) Doctor output repeats when update repair times out
- [#223454](https://github.com/openclaw/openclaw/issues/223454) [Bug]: CI refit undercounts buffered direct-target logs
- [#223366](https://github.com/openclaw/openclaw/issues/223366) [Bug]: 2026.12.15-beta.1 does not recognize the launcher installed by 2026.12.12
- [#222878](https://github.com/openclaw/openclaw/issues/222878) [Bug]: WhatsApp media upload failure is recorded as delivery unknown, so cron failure alerts never fire
- [#219238](https://github.com/openclaw/openclaw/issues/219238) [Bug]: Linux uninstall leaves clawdbot-gateway.service enabled and running
- [#223305](https://github.com/openclaw/openclaw/issues/223305) [Bug]: Silent cron failure repair posts compaction warnings to an idle Telegram topic despite NO_REPLY
- [#222456](https://github.com/openclaw/openclaw/issues/222456) Activity profile usage can wait on another person’s sessions
- [#224521](https://github.com/openclaw/openclaw/issues/224521) Avoid repeated app reloads in the 21-chat retention CI scenario
- [#224446](https://github.com/openclaw/openclaw/issues/224446) Bound working-tree source retention in the assertion guard
- [#224292](https://github.com/openclaw/openclaw/issues/224292) Skip non-source content in the timeout-race CI search
- [#224286](https://github.com/openclaw/openclaw/issues/224286) Remove duplicate syntax traversal from the timeout-race CI guard
- [#224281](https://github.com/openclaw/openclaw/issues/224281) Bound setting-ID guard syntax snapshots
- [#224259](https://github.com/openclaw/openclaw/issues/224259) Reduce redundant Git scans in ratchet checks
- [#224087](https://github.com/openclaw/openclaw/issues/224087) Avoid repeated syntax diagnostic requests in assertion checks
- [#223504](https://github.com/openclaw/openclaw/issues/223504) improve(ci): reduce adaptive planner exchange allocations

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 273,310 · **Open issues:** 56,556 · **Last push:** <1h ago

On December 16, 2026, Hermes Agent released the canary version v1.0.4, enhancing its functionality. A notable merged pull request added a first-week walkthrough and a plain-English memory guide to the documentation, making it more accessible for new users. Among the new issues, a significant bug was reported regarding signed webhooks that lack a delivery-id header, causing payloads to be incorrectly deduplicated, which may affect overall performance and reliability. Other critical bugs include problems with voice input updates in desktop chats and issues related to plugin discovery at startup, indicating ongoing challenges in ensuring seamless user interactions.

#### 🚀 New Releases
- [canary.20261216T064443Z-v1.0.4](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261216T064443Z-v1.0.4) Hermes Agent canary canary.20261216T064443Z-v1.0.4

#### ✅ Merged PRs
- [#170972](https://github.com/NousResearch/hermes-agent/pull/170972) docs(getting-started): add a first-week walkthrough and a plain-English memory guide

#### 🐛 New Issues
- [#170925](https://github.com/NousResearch/hermes-agent/issues/170925) [Bug]: Signed webhooks without a delivery-id header dedupe on body hash forever — identical payloads (e.g. Agent Tincan wakes) are dropped as 'duplicate' `type/bug` `comp/gateway` `platform/webhook` `P2` 💬2
- [#170929](https://github.com/NousResearch/hermes-agent/issues/170929) [Bug]: Desktop voice input updates multiple previously listening chats after switching conversations `type/bug` `tool/tts` `P2` `comp/desktop` 💬2
- [#170590](https://github.com/NousResearch/hermes-agent/issues/170590) [Bug]: Discord platform reconcile tears down the adapter mid-turn after the drain timeout; the turn's final response is silently dropped `type/bug` `comp/gateway` `platform/discord` `P2` 💬1
- [#170952](https://github.com/NousResearch/hermes-agent/issues/170952) [Bug]: skill_view re-parses every SKILL.md when more than 2,048 skills are installed `type/perf` `comp/tools` `tool/skills` `P2` 💬1
- [#170923](https://github.com/NousResearch/hermes-agent/issues/170923) Shell context menu "New session" is a silent no-op over a plugin workspace tab (desktop) `type/bug` `P2` `comp/desktop` `area/sessions` 💬1
- [#170924](https://github.com/NousResearch/hermes-agent/issues/170924) [Bug]: Webapp (Chrome Android): auto-TTS reply is not spoken until the next tap; TTS only requested on mic press (autoplay policy) `type/bug` `tool/tts` `P2` `comp/dashboard` 💬1
- [#170826](https://github.com/NousResearch/hermes-agent/issues/170826) [Bug]: Gateway fails to discover plugins at startup — _start_impl() not invoked `type/bug` `comp/gateway` `P2` 💬1
- [#170920](https://github.com/NousResearch/hermes-agent/issues/170920) docs: memory is refreshed at compaction prompt rebuilds, not only "in the next session" `type/docs` `tool/memory` `P3` `area/compression` 💬1
- [#170982](https://github.com/NousResearch/hermes-agent/issues/170982) [Bug]: Desktop - title-slug @-mention tags for remote bots vanish after restart; remote agents duplicated under This device `type/bug` `P2` `comp/desktop` `area/profiles`
- [#170978](https://github.com/NousResearch/hermes-agent/issues/170978) Desktop: workspace folder persists across sessions despite documentation stating it shouldn't `type/bug` `P2` `comp/desktop` `area/sessions`
- [#170976](https://github.com/NousResearch/hermes-agent/issues/170976) Opt-in chat deep links (open chat / prefill prompt) with a confirmation step, like MCP and plugin installs `type/security` `tool/mcp` `area/config` `P3`
- [#170975](https://github.com/NousResearch/hermes-agent/issues/170975) [Bug]: prepare_ahead (default on since f0c5acbde9) splices undersized summaries, so compression reclaims ~1-5% and hits attempts_exhausted:3 `type/perf` `comp/agent` `area/config` `P2`
- [#170973](https://github.com/NousResearch/hermes-agent/issues/170973) [Feature]: Daily spend cap with timezone-aware reset and automatic switch to fallback_providers `type/feature` `comp/agent` `area/config` `P2`
- [#170968](https://github.com/NousResearch/hermes-agent/issues/170968) [Bug][Desktop]: Secondary sharedRemote requestProfile omits profile on sessionless RPCs (session.active_list) and /api/ws ignores ?profile= `type/bug` `P2` `comp/desktop` `area/sessions`
- [#170971](https://github.com/NousResearch/hermes-agent/issues/170971) [Feature]: Desktop plugin layouts: preserve dismissed tools on sidebar restore and support a locked column width `type/feature` `P3` `comp/desktop` `desktop/shell`
- [#170970](https://github.com/NousResearch/hermes-agent/issues/170970) [Bug]: vision_analyze native fast path only returns "Image attached natively" text on custom provider lightvela-deepseek/deepseek-flash — image never reaches a vision-capable model `type/bug` `comp/agent` `comp/gateway` `comp/tools`
- [#170966](https://github.com/NousResearch/hermes-agent/issues/170966) Desktop Settings model picker truncates provider model list and lacks Refresh models `type/bug` `P2` `comp/desktop` `desktop/settings`
- [#170964](https://github.com/NousResearch/hermes-agent/issues/170964) skills hub: a SKILL.md link to a plain directory is rejected as a "non-regular" (symlink) entry, so the bundle is dropped `type/bug` `comp/tools` `tool/skills` `P2`
- [#170959](https://github.com/NousResearch/hermes-agent/issues/170959) [Feature]: Make the Webapp voice acknowledgement ("One moment.") configurable: delay, phrases, on/off `type/feature` `tool/tts` `area/config` `P3`
- [#170957](https://github.com/NousResearch/hermes-agent/issues/170957) Windows Store (MSIX) install cannot load channel plugin SDK dependencies after v1.0 `type/bug` `comp/cli` `platform/dingtalk` `P2`
- [#170949](https://github.com/NousResearch/hermes-agent/issues/170949) [Setup]: How to use api keys providers in Hermes agent new webapp after saving env or inputting key to settings? `type/docs` `comp/plugins` `provider/gemini` `area/auth`
- [#170947](https://github.com/NousResearch/hermes-agent/issues/170947) [Security]: sessions export --redact misses labelled Vault unseal keys in prose `type/security` `comp/agent` `area/auth` `P3`
- [#170946](https://github.com/NousResearch/hermes-agent/issues/170946) [Bug]: computer_use pixel clicks refused on apps without AXWindow (After Effects): default capture is degraded and registers no screenshot `type/bug` `comp/tools` `P2` `os/macos`
- [#170943](https://github.com/NousResearch/hermes-agent/issues/170943) Canary release canary.20261216T064443Z-v1.0.4 is red (5 jobs) `type/bug` `P3` `comp/desktop` `install-e2e-red`
- [#170942](https://github.com/NousResearch/hermes-agent/issues/170942) [Feature]: Edit a suggested clarify answer in the Other field on Desktop `type/feature` `P3` `comp/desktop`
- [#170930](https://github.com/NousResearch/hermes-agent/issues/170930) [Feature]: Desktop: show a plugin server's own logo in Connections > Apps instead of a letter `type/feature` `tool/mcp` `P3` `comp/desktop`
- [#170703](https://github.com/NousResearch/hermes-agent/issues/170703) [Bug]: Parked secondary profile breaks shared gateway connectivity in Desktop `type/bug` `comp/gateway` `P3` `comp/desktop`
- [#170664](https://github.com/NousResearch/hermes-agent/issues/170664) Desktop: dictation refused with "Speech-to-text is disabled in settings" when the chat's own agent has STT enabled — the mic gate reads the active gateway profile `type/bug` `tool/tts` `P2` `comp/desktop`

#### 🔒 Closed Issues
- [#147756](https://github.com/NousResearch/hermes-agent/issues/147756) [Bug]: Desktop Bot relay strands settled replies without a new outbox push; restart does not recover claims
- [#167531](https://github.com/NousResearch/hermes-agent/issues/167531) Desktop Bot Mode: recipient settles a cross-gateway request, sender receives only a timeout
- [#170703](https://github.com/NousResearch/hermes-agent/issues/170703) [Bug]: Parked secondary profile breaks shared gateway connectivity in Desktop
- [#170664](https://github.com/NousResearch/hermes-agent/issues/170664) Desktop: dictation refused with "Speech-to-text is disabled in settings" when the chat's own agent has STT enabled — the mic gate reads the active gateway profile
- [#169668](https://github.com/NousResearch/hermes-agent/issues/169668) Desktop composer shows dots instead of model and effort for gateway-run chats (OcuClaw plugin)

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,936 · **Open issues:** 12,755 · **Last push:** <1h ago

On December 16, 2026, there were no new releases for vLLM; however, several important bug fixes and features were merged into the codebase. Notable changes included fixes for various components, such as a bug in the MNNVL reduce-scatter test and improvements to the Qwen4Exp model with a guard against LoRA-wrapped linear paths. The Rust frontend also saw the export of metrics related to memory caching and key-value offloading. Meanwhile, a significant new issue was raised concerning engine failures when using PP=4 and the VLLM_PP_TRANSPORT set to nccl, indicating a timeout during token generation. This suggests ongoing refinement is needed in handling complex concurrent batch operations.

#### ✅ Merged PRs
- [#74912](https://github.com/vllm-project/vllm/pull/74912) [Bugfix][CI] Give the MNNVL reduce-scatter test fixtures the symm_mem_group attribute
- [#71918](https://github.com/vllm-project/vllm/pull/71918) [Bugfix][Qwen4Exp][LoRA] Guard fused hc_down_silu path against LoRA-wrapped linear
- [#73080](https://github.com/vllm-project/vllm/pull/73080) [Bugfix][XPU][MoE] Fix missing GROUP_SIZE_M and re-tune Intel Arc Pro B60/B70 fused-MoE configs
- [#74264](https://github.com/vllm-project/vllm/pull/74264) [Rust Frontend] Export `vllm:mm_cache_queries` and `vllm:mm_cache_hits`
- [#74382](https://github.com/vllm-project/vllm/pull/74382) [KV Offload] Refresh deferred P2P lookups off the scheduler step
- [#74263](https://github.com/vllm-project/vllm/pull/74263) [Rust Frontend] Export `vllm:kv_offload_hint_actions`
- [#74537](https://github.com/vllm-project/vllm/pull/74537) [Core] Remove evict_first and reuse BlockPool.deprioritize_blocks
- [#74658](https://github.com/vllm-project/vllm/pull/74658) [Model][DSv4.1] Restore the stock path on SM90
- [#74797](https://github.com/vllm-project/vllm/pull/74797) [Recipe][ROCm] DeepSeek-V4.1-Flash: MI355X AgentX presets on the main nightly (InferenceX #5603)
- [#72717](https://github.com/vllm-project/vllm/pull/72717) [MM] Support mm_device_do_normalize for DeepSeek-VL2
- [#74540](https://github.com/vllm-project/vllm/pull/74540) [Bugfix][EC] Preserve republished filesystem entries after a read miss
- [#73383](https://github.com/vllm-project/vllm/pull/73383) [MM] Support mm_device_do_normalize for Step-VL family
- [#74864](https://github.com/vllm-project/vllm/pull/74864) [Rust Frontend][gRPC] Wrap SubscribeKvEvents batches in a response message
- [#73560](https://github.com/vllm-project/vllm/pull/73560) [CI][XPU] Spawn the CUDA Event shim test process
- [#74265](https://github.com/vllm-project/vllm/pull/74265) [CI][XPU] Run EC filesystem tiering with Qwen3-VL-2B
- [#74478](https://github.com/vllm-project/vllm/pull/74478) [Feature][DSv4.1] Enable PCP with Mooncake P/D on CUDA
- [#74450](https://github.com/vllm-project/vllm/pull/74450) [ROCm][Ergo] amd_kernels routes for the Ergo TP8/EP8 serving path (draft)
- [#74259](https://github.com/vllm-project/vllm/pull/74259) [Perf][EPLB] Build the EPLB group's device communicator only for the pynccl EPLB communicator
- [#74672](https://github.com/vllm-project/vllm/pull/74672) [Bugfix][KV Offload] Allow sparse Mamba decode checkpoint offload with speculative decoding
- [#55907](https://github.com/vllm-project/vllm/pull/55907) [Bugfix][KV Offload] Prevent cache reuse across KV cache layouts
- [#68819](https://github.com/vllm-project/vllm/pull/68819) [Perf][Quantization] Skip GPTQ MoE layout copies before Marlin repack
- [#72499](https://github.com/vllm-project/vllm/pull/72499) [Rust Frontend] Test how GrpcLlm maps worker errors to HTTP
- [#74416](https://github.com/vllm-project/vllm/pull/74416) [Perf][Qwen4Exp] Enable Blackwell FP8 QSA sparse attention and tune Split-K on SM121
- [#74254](https://github.com/vllm-project/vllm/pull/74254) [Perf][EPLB] Add an lpt-2d policy: decode/prefill two-objective placement with incremental moves
- [#71766](https://github.com/vllm-project/vllm/pull/71766) [Rust Frontend][Perf] Decode byte-level tokens from a per-ID byte table
- [#74520](https://github.com/vllm-project/vllm/pull/74520) [Rust Frontend][Perf] Pass a single choice's chunk stream through unmerged
- [#68855](https://github.com/vllm-project/vllm/pull/68855) [fix] fix GLM5Next KV-scale name remapping for checkpoint compatibility
- [#74667](https://github.com/vllm-project/vllm/pull/74667) [Rust Frontend] Send data_parallel_rank from GrpcLlm as gRPC metadata
- [#71961](https://github.com/vllm-project/vllm/pull/71961) [Rust Frontend] Forward extra_args over gRPC
- [#74768](https://github.com/vllm-project/vllm/pull/74768) [Recipe] Ergo: add GB300 AgentX TP8/EP8 c1 and Dynamo PD presets
- [#74438](https://github.com/vllm-project/vllm/pull/74438) [CI] Increase default VLLM_IMAGE_FETCH_TIMEOUT for offline examples
- [#74089](https://github.com/vllm-project/vllm/pull/74089) [Bugfix][Kimi-K3] Drop None fields from tools before the checkpoint encoder
- [#74521](https://github.com/vllm-project/vllm/pull/74521) [Rust Frontend] Drop file_serial locks from HF-backed tests
- [#69270](https://github.com/vllm-project/vllm/pull/69270) [Security] Handle invalid strftime formats in Rust chat templates
- [#72393](https://github.com/vllm-project/vllm/pull/72393) [Perf][Attention] Use native small-head FlashMLA on H20, H100 and H200
- [#74769](https://github.com/vllm-project/vllm/pull/74769) [Bugfix][Kimi K3] Allocate all 12 mbarrier slots in warp-specialized KDA

#### 🐛 New Issues
- [#74711](https://github.com/vllm-project/vllm/issues/74711) [Bug]: PP=4 + `VLLM_PP_TRANSPORT=nccl` + ngram speculative decoding: engine stops producing tokens, then `RPC call to take_draft_token_ids timed out` `speculative-decoding` 💬4
- [#74656](https://github.com/vllm-project/vllm/issues/74656) [RFC][Frontend] Separate client requests from trusted service operations `RFC` `frontend` 💬4
- [#74841](https://github.com/vllm-project/vllm/issues/74841) [Bug]: `RotaryEmbedding.forward_cuda()` / `_C.rotary_embedding` terminates the worker process with fatal `SIGFPE` (integer divide-by-zero) on empty (`num_tokens == 0`) batches `bug` 💬3
- [#74664](https://github.com/vllm-project/vllm/issues/74664) [Bug]: TP2 × PP4 + `--decode-context-parallel-size 2` + `--kv-cache-dtype fp8` (FlashMLA) crashes at start-up with an illegal memory access in the dense fp8 decode kernel, on DCP rank 1 only 💬3
- [#74904](https://github.com/vllm-project/vllm/issues/74904) [Bug][ROCm][gfx1201]: TP=2 shm_broadcast deadlock under --async-scheduling with PCIe P2P enabled on >4K-token concurrent batches `rocm` 💬2
- [#74865](https://github.com/vllm-project/vllm/issues/74865) [Performance]: Mixed-length Qwen4 prefills on 2× RTX 4090 — short TTFT versus long-request tail latency `qwen` 💬2
- [#74843](https://github.com/vllm-project/vllm/issues/74843) [Bug]: OpenAI `CompletionRequest` and `ChatCompletionRequest` silently coerce JSON booleans (`false`/`true`) to integers (`0`/`1`) on `max_tokens`, `max_completion_tokens`, `min_tokens`, `n`, and `seed` `bug` 💬2
- [#74764](https://github.com/vllm-project/vllm/issues/74764) [Feature]: AMD Inkling 2 support on Strix Halo (gfx1151) `rocm` `inkling` 💬2
- [#74906](https://github.com/vllm-project/vllm/issues/74906) [Bug]: compile_sizes breaks batch invariance (VLLM_BATCH_INVARIANT=1) — static-shape graph vs dynamic-shape graph give different results `bug` `batch-invariance` 💬1
- [#74917](https://github.com/vllm-project/vllm/issues/74917) [Feature]: Stream array-typed tool arguments element by element in the parser engine `rocm` `tool-calling` 💬1
- [#74863](https://github.com/vllm-project/vllm/issues/74863) [Bug]: Default prefix-cache retention fills the KV cache on hybrid Mamba models and causes preemptions (since #67053) 💬1
- [#74612](https://github.com/vllm-project/vllm/issues/74612) [Bug]: Mamba checkpoint missing from CPU cache after async MTP decode 💬1
- [#74846](https://github.com/vllm-project/vllm/issues/74846) [Bug]: Sharded weight loaders silently truncate an oversized tensor (no warning, unlike the undersized case) `bug` 💬1
- [#74848](https://github.com/vllm-project/vllm/issues/74848) [Bug]: Circular import in the FlashInfer MoE utility module: direct import fails, succeeds after preloading the MoE layer `bug` `quantization` 💬1
- [#74759](https://github.com/vllm-project/vllm/issues/74759) [RFC]: CUDA graph persistence for Model Runner V2 (Fast Start), with Foundry as an optional backend
- [#74758](https://github.com/vllm-project/vllm/issues/74758) [CI][ROCm] Node-local volume for compile and JIT caches on AMD test pods `rocm` 💬1
- [#74791](https://github.com/vllm-project/vllm/issues/74791) [Bug]: Ergo: a named tool_choice allows unlimited tool calls (structural tag has no stop_after_first), so the model repeats the forced call up to max_tokens `bug` `structured-output` `tool-calling` 💬1
- [#74730](https://github.com/vllm-project/vllm/issues/74730) [Bug]: ECCPUConnector charges an aborted reader's failure to the next EPD request `rocm` 💬1
- [#74718](https://github.com/vllm-project/vllm/issues/74718) [Bug]: LoRARequest accepts an empty lora_path under python -O 💬1
- [#74596](https://github.com/vllm-project/vllm/issues/74596) [Bug]: causal_conv1d_fn() calls .resize_() on caller metadata.batch_ptr inside Triton grid(META) `bug` 💬1
- [#74630](https://github.com/vllm-project/vllm/issues/74630) [Bug]: CompressedTensorsWNA8O8Int._take_act_scale() breaks CUDA Graph pointer stability on reload_weights() `bug` `quantization` 💬1
- [#74690](https://github.com/vllm-project/vllm/issues/74690) [Bug]: vllm 0.35.0 does not work with DCP and the glm-5.3 model `bug` `glm` 💬1
- [#74659](https://github.com/vllm-project/vllm/issues/74659) [Bug]: Device memory outside the KV pool ratchets up in multi-GB steps on a hybrid Qwen3.5 embedding server (v0.33.0); only a restart reclaims it `qwen` 💬1
- [#74918](https://github.com/vllm-project/vllm/issues/74918) [RFC]: Opt-in SM90 MegaMoE across two NVLink domains over InfiniBand (EP16) `RFC`
- [#74919](https://github.com/vllm-project/vllm/issues/74919) [RFC]: Reuse a PR's passed CI steps on its next /ci run
- [#74727](https://github.com/vllm-project/vllm/issues/74727) [RFC]: Prefix snapshots: resumable prefixes as the unit of prefix-cache reuse, eviction and routing `quantization`
- [#74900](https://github.com/vllm-project/vllm/issues/74900) [Bug]: Qwen3.5 classification and embedding checkpoints fail to load (architecture resolution and weight mapping) `bug` `qwen`
- [#74868](https://github.com/vllm-project/vllm/issues/74868) [RFC]: Report busy-loop hangs to fault tolerance by extending the watchdog
- [#74787](https://github.com/vllm-project/vllm/issues/74787) [Bug]: Importing `vllm.LLM` disables cuDNN SDPA for the whole process, which changes a colocated trainer's attention kernel
- [#74858](https://github.com/vllm-project/vllm/issues/74858) [Bug]: Native B12X NVFP4 can use checkpoint-order W13 after weight reload `bug` `quantization`
- [#74851](https://github.com/vllm-project/vllm/issues/74851) [Performance]: GDN prefill cutoff from #64621 slows 4–8k-token prefills (Qwen3.6 TTFT +4 ms at 8k tokens) `qwen`
- [#74837](https://github.com/vllm-project/vllm/issues/74837) [Bug]: Native B12X NVFP4 replaces derived activation-scale storage on expert reconstruction `bug`
- [#74839](https://github.com/vllm-project/vllm/issues/74839) [Bug]: bench sweep serve_workload ignores --continue-on-error when a server fails to start
- [#74844](https://github.com/vllm-project/vllm/issues/74844) [Bug]: `ParserEngine._single_pass_parse()` never flushes `_deferred_content` when `finished=True`, silently dropping all inter-tool and post-tool assistant content in non-streaming mode `bug` `tool-calling`
- [#74802](https://github.com/vllm-project/vllm/issues/74802) [Bug][Parser] Qwen4 splits a literal inline <parameter=...> in a string into an extra tool argument `tool-calling` `qwen`
- [#74806](https://github.com/vllm-project/vllm/issues/74806) [Bug]: /generative_scoring accepts unbounded items, single request exhausts frontend memory and stalls the server
- [#74794](https://github.com/vllm-project/vllm/issues/74794) human_readable_int loses precision for large decimal-suffixed values
- [#74789](https://github.com/vllm-project/vllm/issues/74789) [Bug]: CUDA illegal memory access (Xid 13 / 43) on all TP ranks with Qwen4-35B-A3B-FP8 + nvfp4 KV + MTP + SimpleCPUOffloadConnector `bug` `qwen`
- [#74761](https://github.com/vllm-project/vllm/issues/74761) [Bug]: Transformers backend hides AttributeErrors from the model's code behind "no attribute '_pre_trained_model_classes'"
- [#74757](https://github.com/vllm-project/vllm/issues/74757) [Perf][Qwen3Next] Support load-time de-interleaving of gated qkv_proj [q, gate] weights into contiguous [q, gate] layout `feature request` `qwen`
- [#74610](https://github.com/vllm-project/vllm/issues/74610) [Bug]: [CPU Backend] ARM auto binding assumes no SMT and shares reserved physical cores with workers `cpu`
- [#74673](https://github.com/vllm-project/vllm/issues/74673) [Bug]: `ZayaCCA.process_weights_after_loading()` reallocates derived weights out-of-place and never invalidates `_weight_args`, breaking weight reloads in both eager and CUDA Graph modes `bug`
- [#74719](https://github.com/vllm-project/vllm/issues/74719) [Feature]: Reuse earlier turns' token ids when tokenizing multi-turn chat prompts (or a renderer hook for it)
- [#74709](https://github.com/vllm-project/vllm/issues/74709) [Bug]: Qwen4Exp split-K QSA workspace is sized by the batch, so reserved GPU memory keeps growing `qwen`
- [#74704](https://github.com/vllm-project/vllm/issues/74704) [Doc]: NIXL lease docs omit engine_ttl (kv_connector_extra_config) `kv-connector`
- [#74698](https://github.com/vllm-project/vllm/issues/74698) [Feature]: A start-up hook for platform plugins, called once the engine client is ready
- [#74696](https://github.com/vllm-project/vllm/issues/74696) [Bug]: Tool-call text is silently dropped when tool calls are not returned (tool_choice "none", or null without tools) with engine-based parsers `tool-calling`
- [#74687](https://github.com/vllm-project/vllm/issues/74687) [Bug]: ERNIE-4.5 reasoning parser drops a tool call that follows </response> (non-streaming) `tool-calling`
- [#74686](https://github.com/vllm-project/vllm/issues/74686) [Bug]: FlashAttentionMetadataBuilder.mm_prefix_query_ranges_cpu persistent pinned buffer can be overwritten before async H2D copy completes
- [#74641](https://github.com/vllm-project/vllm/issues/74641) [Performance]: Qwen3-VL text backbone class hook, so a platform can wrap its forward `qwen`
- [#74642](https://github.com/vllm-project/vllm/issues/74642) [Performance]: Qwen3-VL vision tower class hook, so a platform can wrap its forward `qwen`
- [#74634](https://github.com/vllm-project/vllm/issues/74634) [Bug]: Qwen4Exp MTP drafter reads every checkpoint shard (target experts included) at load time `bug` `qwen`
- [#74632](https://github.com/vllm-project/vllm/issues/74632) [Bug][XPU]: pipeline parallelism hangs during engine start-up in the default graphs mode `intel-gpu`
- [#74635](https://github.com/vllm-project/vllm/issues/74635) [Bug]: /v1/realtime silently drops an utterance sent while the previous one is still decoding `bug`
- [#74618](https://github.com/vllm-project/vllm/issues/74618) Follow-up to #70767: structured output and BOS-sensitivity — regression and opt-in mitigation `structured-output`
- [#74605](https://github.com/vllm-project/vllm/issues/74605) [Bug]: CPU offload can miss a Mamba checkpoint produced during async MTP decode
- [#74604](https://github.com/vllm-project/vllm/issues/74604) [RFC]: Add Heterogeneous runner to vllm-ci `RFC`

#### 🔒 Closed Issues
- [#39583](https://github.com/vllm-project/vllm/issues/39583) [RFC]: Migrate bitsandbytes and GGUF quantization support to OOT plugin
- [#20323](https://github.com/vllm-project/vllm/issues/20323) [RFC]: Elastic Expert Parallelism
- [#38587](https://github.com/vllm-project/vllm/issues/38587) [Bug]: RCCL RDNA3 gfx1100 Tp2 ROCM at startup
- [#41331](https://github.com/vllm-project/vllm/issues/41331) [Bug]: Garbled Output in DeepSeek-V4 with CUDA Graph Enabled Under Concurrent Identical Input Requests
- [#72840](https://github.com/vllm-project/vllm/issues/72840) [Bug]: [ROCm][RDNA4] Cold long-context prefill is ~18x slower than warm (prefix-cached) prefill on Qwen3.8-27B (GDN) — gfx1201, ~400 tok/s effective
- [#59840](https://github.com/vllm-project/vllm/issues/59840) [Feature]: Support trainer-side pipeline parallelism with NCCL M2N weight transfer
- [#72367](https://github.com/vllm-project/vllm/issues/72367) [Bug]: split_zmq_path rejects tcp://host:0 with urllib3 1.26, multi-node DP fails at startup
- [#42932](https://github.com/vllm-project/vllm/issues/42932) [Bug]: vLLM wheel version mismatch
- [#42348](https://github.com/vllm-project/vllm/issues/42348) [Bug]: Gemma 4 KVCache CPU offloading broken
- [#42273](https://github.com/vllm-project/vllm/issues/42273) [Bug]: SWA eviction leaves stale block table entries
- [#42229](https://github.com/vllm-project/vllm/issues/42229) [Bug]: ValueError: GGUF model with architecture deepseek2 is not supported yet.
- [#38976](https://github.com/vllm-project/vllm/issues/38976) [Bug]:TimeoutError: RPC call to sample_tokens timed out. when pp is on under xpu env
- [#38515](https://github.com/vllm-project/vllm/issues/38515) [Bug]: vLLM crashed when working with CPU offloading
- [#72482](https://github.com/vllm-project/vllm/issues/72482) [Bug]: NixlConnector over UCX TCP: engine host memory grows with large KV transfers and is not released; prefill engines OOMKilled after a peer is killed
- [#57961](https://github.com/vllm-project/vllm/issues/57961) [RFC]: Add native AliceAI model support
- [#55904](https://github.com/vllm-project/vllm/issues/55904) [Bug]: Persistent KV offload cache is not namespaced by KV cache layout
- [#63465](https://github.com/vllm-project/vllm/issues/63465) [Bug]: Mooncake Store split-load failures omit unattempted KV blocks from invalidation
- [#59242](https://github.com/vllm-project/vllm/issues/59242) [Bug] DeepEP v2 IMA due to GDAKI context ABI mismatch when using the cu134-nightly image
- [#59057](https://github.com/vllm-project/vllm/issues/59057) [Bug]: vllm/vllm-openai:v0.30.0-cu129 crashes on import: operator torchvision::nms does not exist
- [#63310](https://github.com/vllm-project/vllm/issues/63310) [Bug]: Responses API rejects assistant input items without "type" (output_text content)
- [#66144](https://github.com/vllm-project/vllm/issues/66144) [Bug]: With --enable-fault-tolerance, an async EPLB worker exception stalls EPLB silently instead of making the engine UNHEALTHY
- [#74612](https://github.com/vllm-project/vllm/issues/74612) [Bug]: Mamba checkpoint missing from CPU cache after async MTP decode
- [#74260](https://github.com/vllm-project/vllm/issues/74260) [Bug]: GLM-5.3-Flash: the engine's per-item video budget disagrees with vllm-rs (scoped kwargs ignored, some frame counts exceed it)
- [#74690](https://github.com/vllm-project/vllm/issues/74690) [Bug]: vllm 0.35.0 does not work with DCP and the glm-5.3 model
- [#73456](https://github.com/vllm-project/vllm/issues/73456) [Feature]: Support Mistral Multimodal Embed 1B (Clipstral) for text and image embeddings
- [#67170](https://github.com/vllm-project/vllm/issues/67170) [Feature]:
- [#74539](https://github.com/vllm-project/vllm/issues/74539) [Bug]: A late filesystem encoder-cache read miss deletes a peer's newly published entry
- [#68687](https://github.com/vllm-project/vllm/issues/68687) [Feature]: dual_key_gumbel watermarking for DFlash2 drafters
- [#73600](https://github.com/vllm-project/vllm/issues/73600) [Bug]: HiSparse + ShardQ: decode tokens read another request's KV in follower layers of a shared indexer group
- [#74605](https://github.com/vllm-project/vllm/issues/74605) [Bug]: CPU offload can miss a Mamba checkpoint produced during async MTP decode

### SGLang (`sgl-project/sglang`)

**Stars:** 39,901 · **Open issues:** 8,930 · **Last push:** <1h ago

There were no new releases for SGLang on December 16, 2026. Notable merged pull requests included feature enhancements like hybrid DSA KV pool support in PD serving (#43533) and improvements to the render request methods (#58660). Significant performance optimizations were made with the fusing of expert RMSNorm and weighted top-k functionalities (#58696, #58633). However, a critical issue arose concerning the `hisparse KV-cache kernel`, which incorrectly assumes wave64 on all ROCm targets, causing device-buffer slot conflicts on RDNA (#58514). This bug highlights ongoing challenges in ensuring compatibility across hardware architectures.

#### ✅ Merged PRs
- [#43533](https://github.com/sgl-project/sglang/pull/43533) [Feat] PD/HiSparse: Support hybrid DSA KV pools in PD serving
- [#58660](https://github.com/sgl-project/sglang/pull/58660) [Refactor] sglang-processor: Generalize render_request_with_images to render_request_with_media
- [#58696](https://github.com/sgl-project/sglang/pull/58696) [Perf] [AMD] ergo: Fuse routed expert RMSNorm and weighted top-k sum
- [#58633](https://github.com/sgl-project/sglang/pull/58633) [Perf] [AMD] ergo: Fuse shared expert rmsnorm and routed output addition
- [#53667](https://github.com/sgl-project/sglang/pull/53667) [Test] [NPU] weight-versions: Add e2e test on npu
- [#58076](https://github.com/sgl-project/sglang/pull/58076) [Fix] [AMD] qsa: Run the prefill indexer kernels with one pipeline stage on ROCm
- [#57271](https://github.com/sgl-project/sglang/pull/57271) [Test] [NPU] glm5.3: update the GLM-5.3 and GLM-5.3-Flash NPU test cases
- [#58680](https://github.com/sgl-project/sglang/pull/58680) [Test] [NPU] glm5.3: align the 32P 128k perf case with ascend_ops and mooncake
- [#50330](https://github.com/sgl-project/sglang/pull/50330) [CI] [NPU] diffusion: Install MindIE-SD and switch the MiniMax-H3 T2VA test to RainFusion
- [#52095](https://github.com/sgl-project/sglang/pull/52095) [Perf] kernels: Vectorize CuTe DSL GDN decode kernel and support BF16/FP16 state pools
- [#33381](https://github.com/sgl-project/sglang/pull/33381) [CI] diffusion: update codeowners
- [#58453](https://github.com/sgl-project/sglang/pull/58453) [Refactor] kernels: Share lazy registration, staged MoE dispatch and test helpers
- [#58642](https://github.com/sgl-project/sglang/pull/58642) [Fix] sgl-router: Make the prefill load comparator a total order
- [#47502](https://github.com/sgl-project/sglang/pull/47502) [Fix] moe: Keep FP8 TRT-LLM in-kernel routing for padding-only TopK bounds
- [#58623](https://github.com/sgl-project/sglang/pull/58623) [Fix] simulator: Support PP>1 BLOCKING PD and CP/DCP folding with attention-DP
- [#56534](https://github.com/sgl-project/sglang/pull/56534) [Fix] gemma4: Preserve tool strings with a missing opening delimiter
- [#54314](https://github.com/sgl-project/sglang/pull/54314) [Feat] scheduler: Support priority scheduling with the uniboost policy
- [#50647](https://github.com/sgl-project/sglang/pull/50647) [Feat] rust-server: Honor --tokenizer-backend fastokens
- [#56632](https://github.com/sgl-project/sglang/pull/56632) [Perf] [NVIDIA] mhc: Add SM103a early-PDL post-combine-norm decode kernel
- [#56065](https://github.com/sgl-project/sglang/pull/56065) [CI] diffusion: Run the diffusion lanes when an srt model they import changes
- [#57854](https://github.com/sgl-project/sglang/pull/57854) [Chore] [AMD] aiter: bump gfx1250 pin to e279372e

#### 🐛 New Issues
- [#58514](https://github.com/sgl-project/sglang/issues/58514) [Bug] [AMD] hisparse KV-cache kernel assumes wave64 on every ROCm target, so it hands two tokens the same device-buffer slot on RDNA 💬6
- [#58699](https://github.com/sgl-project/sglang/issues/58699) [Roadmap][PD Disaggregation] Deferred Decode KV Allocation & Late Decode DP Placement (prefill_start + Router-Level Handoff) 💬2
- [#58652](https://github.com/sgl-project/sglang/issues/58652) [Bug] `Qwen25Detector` and `TrinityDetector` silently drop tool calls (`("", [])`) in non-streaming when `\n` before `</tool_call>` is omitted, and strip `</tool_call>` from plain assistant text in streaming 💬2
- [#58599](https://github.com/sgl-project/sglang/issues/58599) [Bug] Retraction and eviction counters are missing from /metrics until the first event 💬2
- [#58646](https://github.com/sgl-project/sglang/issues/58646) [Bug] Default breakable prefill CUDA graph silently captures `FalconH1ForCausalLM` Mamba2 layers without `@eager_on_graph`, corrupting 100% of outputs and producing `NaN` logprobs at step 0 💬2
- [#58650](https://github.com/sgl-project/sglang/issues/58650) [Bug] `Llama32Detector.parse_streaming_increment()` silently drops 100% of tool-call arguments (`parameters=""`) on Python-dict tool calls containing `True`/`False`/`None` or single-quoted lists 💬1
- [#58566](https://github.com/sgl-project/sglang/issues/58566) [Bug] FlashInfer MegaMoE with pipeline parallelism fails startup autotuning (full WORLD process group check) 💬1
- [#58443](https://github.com/sgl-project/sglang/issues/58443) [Bug] get_scheduler_metadata silently accepts negative cache_seqlens at plan time 💬1
- [#58473](https://github.com/sgl-project/sglang/issues/58473) [Bug]: `torch.ops.sglang.magi2_mhc_mix_output` fake implementation omits `memory_format=torch.contiguous_format`, failing `torch.library.opcheck` on non-contiguous `streams` 💬1
- [#58727](https://github.com/sgl-project/sglang/issues/58727) [Feature / Bug] Opt-in Rank-0 MoE Top-K Broadcast for TP Ranks (`SGLANG_TP_BROADCAST_TOPK`) to Prevent Mixed-Expert Shard Summation on Heterogeneous GPUs
- [#58726](https://github.com/sgl-project/sglang/issues/58726) [Bug] GDN packed decode vs. Triton target-verify diverge under FP32 state due to BF16 `sigmoid(beta)` round-trip (conflicts between #38977 and #57285)
- [#58653](https://github.com/sgl-project/sglang/issues/58653) [Bug] `RotaryEmbedding.forward_cuda` and `forward_native` crash with `RuntimeError` on empty (`0`-token) batches due to ambiguous `view(0, -1, head_size)`
- [#58649](https://github.com/sgl-project/sglang/issues/58649) [Bug] `HermesDetector` and `Xing4_0Detector` silently drop intervening and post-tool assistant text in non-streaming `detect_and_parse` (diverging from streaming)
- [#58647](https://github.com/sgl-project/sglang/issues/58647) [Bug] `FlashAttentionBackend` (FA3) decode CUDA graph capture crashes at startup with `RuntimeError: scheduler_metadata must have shape (metadata_size)` on `head_dim=64` models (e.g. `LGAI-EXAONE/EXAONE-4.0-1.2B`)
- [#58597](https://github.com/sgl-project/sglang/issues/58597) Boolean input_ids are silently converted to token IDs
- [#58594](https://github.com/sgl-project/sglang/issues/58594) [RFC] [NPU] Enable Ascend kernel evaluation with SGLang's RSI forward hot reload plugin
- [#58576](https://github.com/sgl-project/sglang/issues/58576) [Bug] [Spec] DFLASH --speculative-draft-window-size disables DFlashDraftKVRing and allocates a full target-sized draft KV pool
- [#58539](https://github.com/sgl-project/sglang/issues/58539) [Feature] decisions: Qwen4 opens many answers with a bold marker, so first-token label scoring loses that mass (yes/no, choice); plus measured cold / cache-hit / batched variance
- [#58537](https://github.com/sgl-project/sglang/issues/58537) [Bug] /v1/decisions and /v1/systemone refuse every Qwen4-35B-A3B request since #55683
- [#58511](https://github.com/sgl-project/sglang/issues/58511) [Bug]: FlashInferMLAAttnBackend persistent pinned fast_plan_*_cpu buffers can be overwritten before async H2D copies complete
- [#58477](https://github.com/sgl-project/sglang/issues/58477) [Bug]: `SmallFieldCopyPlan.__call__` fast path omits `src.is_pinned()` (passing pageable CPU pointers to CUDA kernel) and `cached_small_field_copy` omits `dst` device/flag guards
- [#58472](https://github.com/sgl-project/sglang/issues/58472) [Bug]: `ViduS3VideoCodec._graphed_encode_tile()` omits weight-pointer and offload guards enforced by sibling `TileEncodeGraphs`, silently reading dangling GPU pointers after CPU offload/reload
- [#58463](https://github.com/sgl-project/sglang/issues/58463) [Bug] A completed stream can abort the next request that reuses its RID
- [#58451](https://github.com/sgl-project/sglang/issues/58451) [Bug] replace_parameter() skips in-place updates for Parameter-to-Tensor reloads, risking stale CUDA Graph pointers
- [#58450](https://github.com/sgl-project/sglang/issues/58450) [Bug] UnifiedRadixCache.release_host_resources() destroys host pools without waiting for _fenced_write_acks
- [#58440](https://github.com/sgl-project/sglang/issues/58440) DeepSeek-V4.1-Flash-1214: BOS-sensitive short-context collapse — regression and opt-in mitigation

#### 🔒 Closed Issues
- [#43949](https://github.com/sgl-project/sglang/issues/43949) [RFC] Monokernel framework for SGLang
- [#43708](https://github.com/sgl-project/sglang/issues/43708) [Bug] Decoded audio duration and sample count are unbounded during multimodal preprocessing
- [#44369](https://github.com/sgl-project/sglang/issues/44369) [Bug] NIXL PD abort can leave all default transfer workers waiting on healthy non-terminal handles
- [#44656](https://github.com/sgl-project/sglang/issues/44656) [Perf] HiCache Throughput Loss Analysis in Long-Context MLA Workloads
- [#44641](https://github.com/sgl-project/sglang/issues/44641) [Bug] Client-declared mm_hashes controls multimodal prefix-cache identity: wrong-image KV reuse and cross-tenant image disclosure
- [#44789](https://github.com/sgl-project/sglang/issues/44789) [Bug] MiMo-V2.6: MiMoV2Processor hard-codes CLIP mean/std, checkpoint preprocessor_config specifies ImageNet
- [#44758](https://github.com/sgl-project/sglang/issues/44758) [Bug] Kimi-K3: `nvidia_kda` prefill produces NaN after ~1,800 tokens (Triton is correct)
- [#38871](https://github.com/sgl-project/sglang/issues/38871) [Bug] VisionFlash4Attention drops MiMo-style window attention and sinks
- [#44748](https://github.com/sgl-project/sglang/issues/44748) [Bug] Grayscale JPEG's processing failes on normalization step
- [#44474](https://github.com/sgl-project/sglang/issues/44474) [Bug] Chat returns tool_choice=required calls as plain content when no --tool-call-parser is set
- [#43522](https://github.com/sgl-project/sglang/issues/43522) [Feature] π0.5 completion-boundary batching for heterogeneous denoising budgets
- [#57310](https://github.com/sgl-project/sglang/issues/57310) [Bug] Core KV-cache Triton kernels (`cache_move.py` and `mla_buffer.py:set_mla_kv_scale_buffer_kernel`) overflow signed int32 offsets on >2 GiB per-layer KV pools and crash with CUDA illegal memory access
- [#44786](https://github.com/sgl-project/sglang/issues/44786) [RFC / Feature] SPICY-KV: 28.6x–50x Pre-RoPE Algebraic Multigrid KV Compression for RadixAttention & Long-CoT (91.7%–100% RULER Recall & 100% Shared-Prefix Multi-Query Reuse)
- [#44754](https://github.com/sgl-project/sglang/issues/44754) Quick survey: your experience as a PyTorch Ecosystem maintainer
- [#44745](https://github.com/sgl-project/sglang/issues/44745) [Bug] When client disconnect with `pause_generation(mode="abort")` and `release_memory_occupation` kills the scheduler
- [#44744](https://github.com/sgl-project/sglang/issues/44744) [Bug] `pause_generation(mode="retract")` while a request's grammar is compiling, then `release_memory_occupation` with an AssertionError kills the scheduler
- [#44191](https://github.com/sgl-project/sglang/issues/44191) [Bug] Ordinary API key can clear persistent HiCache storage
- [#47501](https://github.com/sgl-project/sglang/issues/47501) [Bug] Qwen3.8-Flash-Next-FP8 TP4/EP4 decode ~5% slower on GB200 since #45917 (FP8 TRT-LLM MoE leaves in-kernel routing under EP)
- [#48482](https://github.com/sgl-project/sglang/issues/48482) Feature request: per-request time stats in scheduler outputs without enable_metrics

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 139,366 · **Open issues:** 3,167 · **Last push:** <1h ago

Today, llama.cpp released several updates: version b13363 added BF16 support for im2col in Metal, while b13362 introduced BF16 functionality for SSM_CONV and the q, k, v components of GATED_DELTA_NET on CPU and CUDA. Additionally, b13361 fused a BF16 residual into the MMVQ/MMVF CUDA operations. Significant merged features include improved shared memory staging for scalar flash attention on Honeykrisp and enhancements in the UI with a roomier sidebar layout. Among the newly identified issues, #34857 highlights a critical performance regression on Vulkan where logits host read runs at uncached speeds, potentially impacting generation times.

#### 🚀 New Releases
- [b13363](https://github.com/ggml-org/llama.cpp/releases/tag/b13363) b13363
- [b13362](https://github.com/ggml-org/llama.cpp/releases/tag/b13362) b13362
- [b13361](https://github.com/ggml-org/llama.cpp/releases/tag/b13361) b13361
- [b13360](https://github.com/ggml-org/llama.cpp/releases/tag/b13360) b13360
- [b13359](https://github.com/ggml-org/llama.cpp/releases/tag/b13359) b13359
- [b13358](https://github.com/ggml-org/llama.cpp/releases/tag/b13358) b13358
- [b13357](https://github.com/ggml-org/llama.cpp/releases/tag/b13357) b13357
- [b13356](https://github.com/ggml-org/llama.cpp/releases/tag/b13356) b13356
- [b13355](https://github.com/ggml-org/llama.cpp/releases/tag/b13355) b13355
- [b13350](https://github.com/ggml-org/llama.cpp/releases/tag/b13350) b13350

#### ✅ Merged PRs
- [#34892](https://github.com/ggml-org/llama.cpp/pull/34892) sync : ggml
- [#34881](https://github.com/ggml-org/llama.cpp/pull/34881) ui: roomier sidebar with rows, groups and rail keys on one set of sizes
- [#34428](https://github.com/ggml-org/llama.cpp/pull/34428) vulkan : stage K/V in shared memory for scalar flash attention on Honeykrisp
- [#34283](https://github.com/ggml-org/llama.cpp/pull/34283) metal : support BF16 dst_type for im2col
- [#34215](https://github.com/ggml-org/llama.cpp/pull/34215) ggml : BF16 for SSM_CONV and the q, k, v of GATED_DELTA_NET (CPU, CUDA)
- [#33381](https://github.com/ggml-org/llama.cpp/pull/33381) cuda : fuse a BF16 residual into MMVQ/MMVF
- [#32733](https://github.com/ggml-org/llama.cpp/pull/32733) [sycl] XMX enablement 3/4 - grouped_gemm_core: Sharing core
- [#34435](https://github.com/ggml-org/llama.cpp/pull/34435) sycl: report per-tile memory on multi-tile PVC and refuse buffers that exceed VRAM
- [#34202](https://github.com/ggml-org/llama.cpp/pull/34202) llama : share the compute buffers of a draft context with its target
- [#34737](https://github.com/ggml-org/llama.cpp/pull/34737) mtmd : cast F32 K/V to F16 before attention permutation
- [#34805](https://github.com/ggml-org/llama.cpp/pull/34805) cuda : keep MUL_MAT_ID tiles contiguous per expert
- [#34763](https://github.com/ggml-org/llama.cpp/pull/34763) ci : split SpacemiT cross-build workflow and enable PR triggers
- [#33664](https://github.com/ggml-org/llama.cpp/pull/33664) ggml-cpu : support quantized and asymmetric KV in tiled flash attention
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
- [#34282](https://github.com/ggml-org/llama.cpp/pull/34282) AGENTS.md: no unsolicited third-party PR reviews

#### 🐛 New Issues
- [#34857](https://github.com/ggml-org/llama.cpp/issues/34857) [Vulkan] logits host read runs at uncached speed on Zen2+gfx1013 APUs (26 MB/s, 19.45 ms of a 24.3 ms token): HOST_CACHED allocation or backend sampling closes a ~4x generation gap 💬3
- [#34833](https://github.com/ggml-org/llama.cpp/issues/34833) Adreno 740 (Vulkan driver 1.3.128): pipeline creation fails for ALL quantized ggml shader families (ErrorUnknown, sometimes driver SIGSEGV) — unquantized F16 path works `bug-unconfirmed` 💬3
- [#34856](https://github.com/ggml-org/llama.cpp/issues/34856) GGUF metadata poison-table: geometry KVs are well-guarded, but hyperparameter KVs like layer_norm_rms_epsilon are trusted blindly and silently corrupt output 💬2
- [#34794](https://github.com/ggml-org/llama.cpp/issues/34794) Misc. bug: common_log_flush() can hang when the log queue is full `bug-unconfirmed` 💬2
- [#34800](https://github.com/ggml-org/llama.cpp/issues/34800) Eval bug: OpenCL flash attention with f16/q8_0/q4_0 KV is disabled on Adreno A7x; the E031 compiler crash comes from one loop in q1_vec 💬2
- [#34862](https://github.com/ggml-org/llama.cpp/issues/34862) [RFC] ggml-cpu: faster flash-attention decode for quantized KV, multiple sequences and GQA 💬1
- [#34887](https://github.com/ggml-org/llama.cpp/issues/34887) Misc. bug: server /v1/embeddings and /v1/rerank still use global get_media_marker() leaked by GET /props
- [#34885](https://github.com/ggml-org/llama.cpp/issues/34885) llama_memory_seq_add on a seq_cp copy also shifts the source sequence when kv_unified = true
- [#34876](https://github.com/ggml-org/llama.cpp/issues/34876) Misc. bug: GGUF reader hangs on a 49-byte malformed file (patch ready) `bug-unconfirmed`
- [#34872](https://github.com/ggml-org/llama.cpp/issues/34872) Misc. bug: llama-server prompt cache removes the state it is about to restore
- [#34831](https://github.com/ggml-org/llama.cpp/issues/34831) Misc. bug: Performance regression with shared compute buffers (#34202) – MTP + multi-GPU tensor split ROCm 10.2 `bug-unconfirmed`
- [#34859](https://github.com/ggml-org/llama.cpp/issues/34859) Misc. bug: Anthropic /v1/messages streaming omits `input` in `tool_use` content_block_start
- [#34850](https://github.com/ggml-org/llama.cpp/issues/34850) Misc. bug: server: unguarded common_get_gguf_info(params.model.path) logs "failed to open GGUF file ''" when using --hf-repo and --parallel != 1 `bug-unconfirmed`
- [#34848](https://github.com/ggml-org/llama.cpp/issues/34848) Misc. bug: draft model with -devd none and -sm tensor fails to load ("LLAMA_SPLIT_MODE_TENSOR needs >= 1 devices") `bug-unconfirmed`
- [#34846](https://github.com/ggml-org/llama.cpp/issues/34846) Eval bug: --split-mode tensor with heterogeneous devices: MoE router is MIRRORED, devices pick different experts on near-ties → corrupted output `bug-unconfirmed`
- [#34838](https://github.com/ggml-org/llama.cpp/issues/34838) Misc. bug: `bug-unconfirmed`
- [#34834](https://github.com/ggml-org/llama.cpp/issues/34834) ggml-quants: Q2_0 quantization ignores imatrix and never emits q = 3 or negative scales
- [#34801](https://github.com/ggml-org/llama.cpp/issues/34801) Refactor: move quantize logic out of libllama
- [#34797](https://github.com/ggml-org/llama.cpp/issues/34797) Misc. bug: GGUF writer checks an uninitialized tensor buffer when writing a context read from a file `bug-unconfirmed`
- [#34796](https://github.com/ggml-org/llama.cpp/issues/34796) Eval bug: HIP Flash Attention output changes when a fully masked V row is negative on gfx1103 `bug-unconfirmed`

#### 🔒 Closed Issues
- [#24473](https://github.com/ggml-org/llama.cpp/issues/24473) Feature: Compact Conversation Action
- [#31195](https://github.com/ggml-org/llama.cpp/issues/31195) Feature Request: [SYCL][Xe2/Battlemage] Improve IQ quantization performance with optimized codebook decoding and XMX kernels
- [#34434](https://github.com/ggml-org/llama.cpp/issues/34434) Bug: SYCL: each tile of a multi-tile PVC card reports the memory of the whole card, so an oversized load aborts instead of being fitted or refused
- [#34308](https://github.com/ggml-org/llama.cpp/issues/34308) Eval bug: CUDA compute buffer +64 MiB with q8_0 KV cache since #34030 (Qwen4-35B-A3B), OOM on 6 GB
- [#26850](https://github.com/ggml-org/llama.cpp/issues/26850) Feature Request: Add dependency cooldown for pip packages
- [#31369](https://github.com/ggml-org/llama.cpp/issues/31369) Eval bug: SYCL server-intel image crashes (SIGSEGV) in oneAPI 2026.1 persistent device code cache
- [#31457](https://github.com/ggml-org/llama.cpp/issues/31457) iSWA: llama_memory_seq_rm returns true after a cut into overwritten SWA rows (swa_full=false), next decode silently wrong
- [#34698](https://github.com/ggml-org/llama.cpp/issues/34698) Eval bug: qwen4exp: wrong exact recall on a 406K-token prompt since b13159 (CUDA), b13146 is fine
- [#34856](https://github.com/ggml-org/llama.cpp/issues/34856) GGUF metadata poison-table: geometry KVs are well-guarded, but hyperparameter KVs like layer_norm_rms_epsilon are trusted blindly and silently corrupt output
- [#31461](https://github.com/ggml-org/llama.cpp/issues/31461) Feature Request: one-token FLASH_ATTN_EXT path for GQA
- [#31476](https://github.com/ggml-org/llama.cpp/issues/31476) Misc. bug: Hexagon: test-backend-ops GET_ROWS fails for q4_K and q5_K on HTP0 (v81)
- [#31477](https://github.com/ggml-org/llama.cpp/issues/31477) Eval bug: draft-mtp token generation ~35% slower with -np 1 than with -np 2/4 (Vulkan, single request)
- [#31482](https://github.com/ggml-org/llama.cpp/issues/31482) [Bug] llama-server aborts at startup: GGML_ASSERT(ubatch->embd_state) in common_context_can_seq_rm() probe decode when MTP draft + --kv-unified are used together (Gemma 4 E4B)
- [#34689](https://github.com/ggml-org/llama.cpp/issues/34689) Misc. bug: zaya1 converter leaves added tokens as NORMAL, tool tags get split into 9 tokens
- [#34675](https://github.com/ggml-org/llama.cpp/issues/34675) Feature Request: zero-copy mmap weight import for read-only CUDA UMA iGPUs (Jetson Orin)

### Ollama (`ollama/ollama`)

**Stars:** 190,346 · **Open issues:** 5,203 · **Last push:** 1h ago

On December 16, 2026, Ollama did not release any new versions, but several important updates were merged into the codebase. Notable enhancements include support for Nemotron 3.5 Decision 8B, and the addition of Cloudflare Clef 2 in the mlxrunner. Additionally, the team improved compatibility by ensuring DeepSeek V4.1 context lengths were honored and preserved quoted tool closing tags in model parsers. Among new issues, a significant concern emerged regarding the combining of response_format with tools, which is causing tool calls to fail and produce only final answers.

#### ✅ Merged PRs
- [#20556](https://github.com/ollama/ollama/pull/20556) anthropic: honor supported effort with thinking enabled
- [#20565](https://github.com/ollama/ollama/pull/20565) ci: install Windows dependencies from the runner temp dir
- [#20553](https://github.com/ollama/ollama/pull/20553) mlx: add Nemotron 3.5 Decision 8B support
- [#20559](https://github.com/ollama/ollama/pull/20559) mlxrunner: honor the configured DeepSeek V4.1 context length
- [#20500](https://github.com/ollama/ollama/pull/20500) model/parsers: preserve quoted lfm2 tool closing tags
- [#20493](https://github.com/ollama/ollama/pull/20493) model/renderers: align DeepSeek V4.1 publisher templates
- [#20436](https://github.com/ollama/ollama/pull/20436) mlxrunner: add Cloudflare Clef 2 support
- [#20507](https://github.com/ollama/ollama/pull/20507) gemma4: preserve tool parameters named after schema keywords

#### 🐛 New Issues
- [#20531](https://github.com/ollama/ollama/issues/20531) Combining response_format with tools prevents tool calls and forces a final answer `bug` 💬3
- [#20555](https://github.com/ollama/ollama/issues/20555) app: switching model during a chat leaves empty replies, hides the first message, and doesn't show which model answered 💬1
- [#20554](https://github.com/ollama/ollama/issues/20554) app: "A newer version of <model> is available" keeps showing although the model matches the registry 💬1
- [#20532](https://github.com/ollama/ollama/issues/20532) Answer Claude Code's auto-mode safety check (safeguards / safeguard_results) with a local model 💬1
- [#20535](https://github.com/ollama/ollama/issues/20535) Objective-C .m and .mm and C++ .cxx files rejected when uploading files `bug` 💬1
- [#20549](https://github.com/ollama/ollama/issues/20549) ollama.com and app: favorites / saved models
- [#20548](https://github.com/ollama/ollama/issues/20548) ollama.com: signing in from the app lands on /download instead of a confirmation or account page
- [#20538](https://github.com/ollama/ollama/issues/20538) launch: OpenCode V1 fails with a V2 session database `bug`
- [#20541](https://github.com/ollama/ollama/issues/20541) ollama launch shows a raw HEAD EOF when the local connection drops at startup `bug`
- [#20529](https://github.com/ollama/ollama/issues/20529) Claude Desktop: Connect never succeeds when cloud models are off, so the model picker never appears

### LiteLLM (`BerriAI/litellm`)

**Stars:** 65,130 · **Open issues:** 6,429 · **Last push:** <1h ago

On December 16, 2026, there were no new releases for LiteLLM; however, several important merged pull requests included enhancements and fixes for various features. Notable updates were made to the Bedrock integration, including fixes for reading AWS event streams on converse_like streaming calls and preserving search results during tool neutralization. In addition, a feature was added to accept JSON image_url references for image edits, showcasing ongoing improvements in compatibility with image data. Among new issues, the bug report #59059 highlighted a critical problem where CheckBatchCost fails to record costs for pass-through managed batches, drawing attention to potential financial implications for users.

#### ✅ Merged PRs
- [#58750](https://github.com/BerriAI/litellm/pull/58750) feat(mcp): serve client-specific resource metadata for delegated OAuth
- [#51737](https://github.com/BerriAI/litellm/pull/51737) fix(messages): forward configured provider_affinity_header on native /v1/messages
- [#58891](https://github.com/BerriAI/litellm/pull/58891) fix(anthropic): stop asking non-reasoning models for encrypted reasoning on /v1/messages
- [#59067](https://github.com/BerriAI/litellm/pull/59067) fix(proxy): reject an unparseable grace_period on /key/regenerate instead of revoking the old key
- [#58411](https://github.com/BerriAI/litellm/pull/58411) fix(bedrock): read the AWS event stream on converse_like streaming calls
- [#58398](https://github.com/BerriAI/litellm/pull/58398) fix(bedrock): honor supports_sampling_params on the converse_like route
- [#57436](https://github.com/BerriAI/litellm/pull/57436) refactor: reuse typed optional reads and shared fleet and Redis helpers
- [#59068](https://github.com/BerriAI/litellm/pull/59068) fix(accounting): apply charges an earlier release left pending when use_spend_logs_ledger is unset
- [#59066](https://github.com/BerriAI/litellm/pull/59066) fix(responses): keep a guarded Responses stream alive on malformed usage and bill its reported cost on rejection
- [#59005](https://github.com/BerriAI/litellm/pull/59005) fix(responses): keep a guarded Responses stream alive when its usage is malformed
- [#58349](https://github.com/BerriAI/litellm/pull/58349) fix(bedrock): keep Converse cited text in content and span annotations over it
- [#58348](https://github.com/BerriAI/litellm/pull/58348) fix(bedrock): preserve search_results without tools during orphaned tool neutralization
- [#59062](https://github.com/BerriAI/litellm/pull/59062) feat(gemini,vertex_ai): accept JSON image_url references in image edits
- [#59041](https://github.com/BerriAI/litellm/pull/59041) fix(proxy): keep the old key usable when two /key/regenerate calls race with a grace period

#### 🐛 New Issues
- [#59059](https://github.com/BerriAI/litellm/issues/59059) [Bug]: CheckBatchCost retires pass-through managed batches without recording their cost `llm translation` `priority:p2` `domain:spend-budgets` 💬3
- [#59052](https://github.com/BerriAI/litellm/issues/59052) [Bug]: Bedrock request ID missing from non-streaming /v1/messages responses (v1.110.2) `llm translation` `domain:llm-translation` `provider:bedrock` `priority:p2` 💬2
- [#58874](https://github.com/BerriAI/litellm/issues/58874) [Bug]: OTel v2 writes gen_ai.input.messages / gen_ai.output.messages in OpenAI message shape, not the GenAI semconv parts schema `llm translation` `priority:p2` `domain:observability` 💬2
- [#58775](https://github.com/BerriAI/litellm/issues/58775) [Feature]: Option to restrict redirect_uris for gateway dynamic client registration (root /register and /authorize) `priority:p3` `domain:mcp-gateway` 💬1
- [#58805](https://github.com/BerriAI/litellm/issues/58805) [Bug]: 2,284 unit tests run in two Python 3.12 shards `domain:unknown` `priority:p3` 💬2
- [#58826](https://github.com/BerriAI/litellm/issues/58826) [Bug]: tencent chat ignores the reasoning_effort level, every value thinks at the default depth `domain:llm-translation` `priority:p2`
- [#58784](https://github.com/BerriAI/litellm/issues/58784) [Bug]: ChatGPT subscription provider ignores usage limit reset timestamps when calculating deployment cooldowns `bug` `llm translation` `domain:routing` `priority:p2` 💬2
- [#59057](https://github.com/BerriAI/litellm/issues/59057) [Bug]: Pass-through POST /v1/responses/{id}/cancel returns the raw resp_ id instead of the managed id `llm translation` `domain:llm-translation` `priority:p2` 💬1
- [#59079](https://github.com/BerriAI/litellm/issues/59079) [Bug]: Response cache key has no separators between fields, so different requests can share a cache entry `bug` `priority:p2` `domain:platform` 💬1
- [#58967](https://github.com/BerriAI/litellm/issues/58967) [Feature]: Support Vertex AI (vertex_ai/gemini-decision-2) on /v1/decisions and /v1/systemone `llm translation` `provider:vertex_ai` `priority:p3` `domain:non-chat-apis` 💬1
- [#58809](https://github.com/BerriAI/litellm/issues/58809) [Bug]: Azure Responses sampling checks ignore the base model of a deployment alias `llm translation` `provider:azure` 💬1
- [#58947](https://github.com/BerriAI/litellm/issues/58947) [Bug]: increased CPU usage with 1.113.1 onwards `bug` `priority:p1` `domain:spend-budgets`
- [#58838](https://github.com/BerriAI/litellm/issues/58838) [Bug]: hide-secrets pre-call guardrail can stall the LiteLLM proxy and trigger Kubernetes restarts `bug` `domain:guardrails` `priority:p1` 💬1
- [#58791](https://github.com/BerriAI/litellm/issues/58791) [Bug]: Client headers are not forwarded on /v1/audio/speech for OpenAI-compatible TTS models `llm translation` `priority:p2` `domain:non-chat-apis` 💬1
- [#58787](https://github.com/BerriAI/litellm/issues/58787) [Bug]: volcengine chat ignores ARK_API_KEY, so validate_environment passes and completion fails with AuthenticationError `domain:llm-translation` `priority:p2` 💬1
- [#58796](https://github.com/BerriAI/litellm/issues/58796) [Bug]: litellm.encode and litellm.decode use cl100k_base for gpt-4o and later OpenAI models, so they disagree with token_counter `llm translation` 💬1
- [#58785](https://github.com/BerriAI/litellm/issues/58785) [Bug]: validate_environment reports OR_API_KEY and VOYAGE_AI_API_KEY as missing keys even though the providers authenticate with them `llm translation` `domain:sdk` `priority:p2` 💬1
- [#58799](https://github.com/BerriAI/litellm/issues/58799) [Bug]: Cursor CLI relay returns 403 when any guardrail or policy exists, even one that would not run on the request 💬1
- [#59056](https://github.com/BerriAI/litellm/issues/59056) [Feature]: Strict mode for pass-through managed IDs that refuses raw file and batch IDs with no ownership row `llm translation` `domain:llm-translation` `priority:p3`
- [#59058](https://github.com/BerriAI/litellm/issues/59058) [Feature]: Support OpenAI stored chat completions (store: true) in passthrough_managed_object_ids `llm translation` `domain:llm-translation` `provider:openai` `priority:p3`
- [#59064](https://github.com/BerriAI/litellm/issues/59064) [Bug]: POST /v1/messages returns 500 for an empty messages array on the Chat Completions bridge `llm translation` `domain:llm-translation` `priority:p2`
- [#59070](https://github.com/BerriAI/litellm/issues/59070) [Bug]: Cached /v1/responses returns a different response ID after security wrapping `llm translation` `priority:p3` `domain:auth`
- [#59092](https://github.com/BerriAI/litellm/issues/59092) [Feature]: Response caching for decision-model endpoints `enhancement` `priority:p3` `domain:platform`
- [#58988](https://github.com/BerriAI/litellm/issues/58988) [Feature]: Add Vertex AI support for gemini-4-live-translate `llm translation` `provider:vertex_ai` `priority:p3` `domain:non-chat-apis`
- [#58962](https://github.com/BerriAI/litellm/issues/58962) [Feature]: Add Maple Proxy as an OpenAI-compatible provider `llm translation` `domain:llm-translation` `priority:p3`
- [#59015](https://github.com/BerriAI/litellm/issues/59015) [Bug]: Form-encoded JSON bodies cause 500 Stream consumed on multiple proxy endpoints `llm translation` `priority:p2` `domain:non-chat-apis`
- [#58921](https://github.com/BerriAI/litellm/issues/58921) [Bug]: /v1beta/interactions streaming never reports response cost (usage.cost missing from interaction.completed) `llm translation`
- [#58795](https://github.com/BerriAI/litellm/issues/58795) [Feature]: Add TensorX as an OpenAI-compatible provider with cost map rows `llm translation` `domain:llm-translation` `priority:p3`
- [#58808](https://github.com/BerriAI/litellm/issues/58808) [Feature]: GitHub Copilot decision models `llm translation` `priority:p3` `domain:non-chat-apis`
- [#58901](https://github.com/BerriAI/litellm/issues/58901) [Feature]: Support native Gemini embedContent and batchEmbedContents routes on the proxy `llm translation` `priority:p3` `domain:non-chat-apis`
- [#58911](https://github.com/BerriAI/litellm/issues/58911) [Bug]: Responses WebSocket drops the input of a `generate:false` prewarm, so Codex loses its base instructions `llm translation` `domain:llm-translation` `priority:p2`
- [#58782](https://github.com/BerriAI/litellm/issues/58782) [Bug]: Presidio output_parse_pii buffers the whole /v1/chat/completions stream into one chunk `llm translation` `domain:guardrails` `priority:p2`

#### 🔒 Closed Issues
- [#49479](https://github.com/BerriAI/litellm/issues/49479) pass_through_endpoints strips `id` from JSON-RPC request bodies (breaks JSON-RPC 2.0, name collision with internal param list)
- [#41431](https://github.com/BerriAI/litellm/issues/41431) [Bug] Key-level `opted_out_global_guardrails` is ignored when the key belongs to a team
- [#41855](https://github.com/BerriAI/litellm/issues/41855) [Bug]: Windows wheel ships its tiktoken caches with CRLF line endings, so `import litellm` needs the network
- [#40096](https://github.com/BerriAI/litellm/issues/40096) [Feature]: Unified start_date/end_date parameters for /search endpoint
- [#44535](https://github.com/BerriAI/litellm/issues/44535) [Bug]: Anthropic response without a usage object leads to a retry and HTTP 500 on /chat/completions
- [#32474](https://github.com/BerriAI/litellm/issues/32474) [Bug]: Unable to reset user max budget to unlimited
- [#40979](https://github.com/BerriAI/litellm/issues/40979) [Bug]: case-insensitive User-Agent header lookup in _get_user_agent_tags
- [#53478](https://github.com/BerriAI/litellm/issues/53478) [Bug]: Vertex Claude Haiku 5.5 missing native structured-output flag silently falls back to an unforced JSON tool
- [#41732](https://github.com/BerriAI/litellm/issues/41732) [Bug]: UI /key/generate no "send_invite_email": true
- [#47320](https://github.com/BerriAI/litellm/issues/47320) [Bug]: generic_api logger drops a full-queue batch when the logging worker times it out
- [#40046](https://github.com/BerriAI/litellm/issues/40046) [Bug]: Five tests fail on Windows: symlink privilege, hardcoded POSIX quoting, and a POSIX-only file mode
- [#36537](https://github.com/BerriAI/litellm/issues/36537) [Bug]: langfuse_otel never sets observation output for /v1/rerank (legacy langfuse callback does)
- [#35758](https://github.com/BerriAI/litellm/issues/35758) [Bug]: `vertex_ai/claude-sonnet-5` logs $0 cost while `vertex_ai/claude-sonnet-5@default` works correctly (v1.93.0)
- [#58615](https://github.com/BerriAI/litellm/issues/58615) [Bug]: safeguards_classifier_model is bypassed on native Anthropic Messages routes when the backend returns an unsupported verdict
- [#47005](https://github.com/BerriAI/litellm/issues/47005) [Bug]: /tag/new writes the tag before tagging its models, so a failed create leaves the tag behind and every retry fails "Tag … already exists"
- [#54893](https://github.com/BerriAI/litellm/issues/54893) [Bug]: Clearing a team's Default Key Duration in the UI saves "" and breaks member key creation
- [#37292](https://github.com/BerriAI/litellm/issues/37292) [Bug]: prometheus_initialize_budget_metrics emits no key budget metrics for keys with team_id = NULL
- [#45563](https://github.com/BerriAI/litellm/issues/45563) [Bug]: Responses API bridge returns `response.reasoning` without the `summary` key
- [#58766](https://github.com/BerriAI/litellm/issues/58766) [Bug]: `/v1/messages` → Responses bridge reports a truncated stream as `end_turn` with usage 0/0 when `incomplete_details.reason` is not in the OpenAI SDK's literal
- [#51993](https://github.com/BerriAI/litellm/issues/51993) [Bug]: Virtual Keys table rounds key budgets to whole dollars ($0.01 shows as "$0", $1.50 as "$2")
- [#53521](https://github.com/BerriAI/litellm/issues/53521) [Bug]: Vertex Claude Sonnet 5.5 and Fable 5 fall back to a tool for strict JSON Schema output
- [#36262](https://github.com/BerriAI/litellm/issues/36262) [Bug]: Anthropic streaming tool_use is lost before internal tool-call chunks on v1.95.0
- [#40131](https://github.com/BerriAI/litellm/issues/40131) [Bug]: Bedrock passthrough returns HTTP 200 with empty body — non-streaming /converse only; /converse-stream works
- [#40292](https://github.com/BerriAI/litellm/issues/40292) model_id is empty in streaming callbacks — TPM counter never incremented for rate limiting
- [#49827](https://github.com/BerriAI/litellm/issues/49827) [Bug]: FileNotFoundError in litellm/litellm_core_utils/default_encoding.py
- [#58805](https://github.com/BerriAI/litellm/issues/58805) [Bug]: 2,284 unit tests run in two Python 3.12 shards
- [#46033](https://github.com/BerriAI/litellm/issues/46033) [Bug]: "Not all views exist in db" warning at startup although all 8 views exist in the `litellm` schema
- [#40563](https://github.com/BerriAI/litellm/issues/40563) [Bug]: Vertex AI Realtime (`gemini-3.5-transcribe-live-preview`) hardcodes `pcm16` sample rate to 24000, corrupting transcription quality
- [#52522](https://github.com/BerriAI/litellm/issues/52522) [Bug]: Team budget is not removed from Team's metadata when deleting a Budget
- [#46189](https://github.com/BerriAI/litellm/issues/46189) [Bug]: Usage "Last 7 days" preset selects eight inclusive calendar days
- [#41774](https://github.com/BerriAI/litellm/issues/41774) [Bug]: Alerting Settings UI displays negative placeholder values for "In Config" fields
- [#52716](https://github.com/BerriAI/litellm/issues/52716) [Bug]: Unhandled ValueError in file endpoints when custom_llm_provider is not in LlmProviders enum
- [#42739](https://github.com/BerriAI/litellm/issues/42739) [Bug]: Azure AI Anthropic replays OpenAI tool arguments as string instead of tool_use.input object
- [#48388](https://github.com/BerriAI/litellm/issues/48388) [Bug]: JSONDecodeError in litellm/llms/ollama/completion/handler.py - Langfuse and/or Sematic Processing of ollama embeddings Response Failure
- [#34969](https://github.com/BerriAI/litellm/issues/34969) [Bug]: Noma v2 guardrail serializes a live model_call_details, raising 'dictionary changed size during iteration'
- [#52667](https://github.com/BerriAI/litellm/issues/52667) [Bug]: Files/Batches API error messages list wrong/inconsistent supported providers
- [#54967](https://github.com/BerriAI/litellm/issues/54967) [Bug]: nvidia_nim drops max_retries, so a failed call is sent three times
- [#41411](https://github.com/BerriAI/litellm/issues/41411) [Bug]: `websearch_interception` with `stream=true` crashes: `ModelResponse` is not async iterable
- [#41713](https://github.com/BerriAI/litellm/issues/41713) [Bug]: POST /auto_router/test_routing with classifier_type jev and no TypeSafe key returns a bare 500 while validate says valid
- [#58729](https://github.com/BerriAI/litellm/issues/58729) [Bug]: image_generation fails with int_type validation error when provider returns input_tokens_details: {} (empty object)
- [#58809](https://github.com/BerriAI/litellm/issues/58809) [Bug]: Azure Responses sampling checks ignore the base model of a deployment alias
- [#58947](https://github.com/BerriAI/litellm/issues/58947) [Bug]: increased CPU usage with 1.113.1 onwards
- [#40339](https://github.com/BerriAI/litellm/issues/40339) [Feature]: per-hook, per-callback request filters for guardrails and logging callbacks
- [#40364](https://github.com/BerriAI/litellm/issues/40364) [Bug]: `encrypted_content_affinity` does not cover the Chat Completions → Responses bridge, so multi-turn requests carrying `reasoning_items` are routed to the wrong deployment (400 `invalid_encrypted_content`)
- [#40397](https://github.com/BerriAI/litellm/issues/40397) [Feature]: Get OpenID-Connect setting from well-known
- [#40406](https://github.com/BerriAI/litellm/issues/40406) [Design]: should a `content_policy_violation` 400 trigger the generic `fallbacks` list when `content_policy_fallbacks` is not set?
- [#40470](https://github.com/BerriAI/litellm/issues/40470) [Bug]: reasoning_effort silently dropped for gpt-4.1 / gpt-4o on openai and azure, hiding a provider 400
- [#42681](https://github.com/BerriAI/litellm/issues/42681) [Bug]: Content filter lacks word boundary matching, causing false positives on SQL injection keywords
- [#42730](https://github.com/BerriAI/litellm/issues/42730) [Bug]: Team member "Allowed Models" dropdown ignores models granted via access groups (`access_group_ids`)
- [#39368](https://github.com/BerriAI/litellm/issues/39368) [Bug]: Team/user/key budget reset job silently defaults an unparseable budget_duration (e.g. "") to a daily reset
- [#52863](https://github.com/BerriAI/litellm/issues/52863) [Bug]: Fine-tuning endpoints report operation as 'create_batch' and set dummy HTTP method to 'create_thread'
- [#58791](https://github.com/BerriAI/litellm/issues/58791) [Bug]: Client headers are not forwarded on /v1/audio/speech for OpenAI-compatible TTS models
- [#58787](https://github.com/BerriAI/litellm/issues/58787) [Bug]: volcengine chat ignores ARK_API_KEY, so validate_environment passes and completion fails with AuthenticationError
- [#36851](https://github.com/BerriAI/litellm/issues/36851) [Bug]: Prometheus callback raises naive/aware datetime TypeError during guardrail logging
- [#58796](https://github.com/BerriAI/litellm/issues/58796) [Bug]: litellm.encode and litellm.decode use cl100k_base for gpt-4o and later OpenAI models, so they disagree with token_counter
- [#58785](https://github.com/BerriAI/litellm/issues/58785) [Bug]: validate_environment reports OR_API_KEY and VOYAGE_AI_API_KEY as missing keys even though the providers authenticate with them
- [#58799](https://github.com/BerriAI/litellm/issues/58799) [Bug]: Cursor CLI relay returns 403 when any guardrail or policy exists, even one that would not run on the request
- [#58921](https://github.com/BerriAI/litellm/issues/58921) [Bug]: /v1beta/interactions streaming never reports response cost (usage.cost missing from interaction.completed)
- [#42566](https://github.com/BerriAI/litellm/issues/42566) [Bug]: Two proxies on one host share the auto-created PROMETHEUS_MULTIPROC_DIR and the second boot wipes the first proxy's counters
- [#52865](https://github.com/BerriAI/litellm/issues/52865) [Bug]: list_batches error handler sets dummy HTTP method to 'create_thread' and uses singular 'list_batch'

### Unsloth (`unslothai/unsloth`)

**Stars:** 84,301 · **Open issues:** 933 · **Last push:** <1h ago

On December 16, 2026, Unsloth released v0.1.935-beta, introducing support for DeepSeek-V4.1-Flash-1214, which boasts fast inference capabilities with automatic MoE and engram offloading, along with a redesigned composer menu that enhances user experience with features like search and in-chat image generation. Significant merged pull requests included improvements to audio-input follow-ups and the expansion of nested character card macros, while notable bug fixes addressed issues like CPU saturation after stopping generation and rendering glitches with custom-provider connections. However, the day was marked by a new bug report (#23685) about the qwen4exp LIGHTNING_INDEXER aborting with an "illegal instruction" error on certain systems, indicating ongoing challenges with specific configurations.

#### 🚀 New Releases
- [v0.1.935-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.935-beta) DeepSeek-V4.1-Flash-1214 + New Menu

#### ✅ Merged PRs
- [#23722](https://github.com/unslothai/unsloth/pull/23722) Studio: search large MCP catalogs on external connections
- [#23865](https://github.com/unslothai/unsloth/pull/23865) CPU: honour Muon / AdamW 4-bit in Reward, Distillation, CPO, ORPO, GKD and Online DPO configs
- [#23759](https://github.com/unslothai/unsloth/pull/23759) Studio: show HTML tag names in replies as text
- [#23766](https://github.com/unslothai/unsloth/pull/23766) Studio: read keycap emoji digits aloud
- [#23769](https://github.com/unslothai/unsloth/pull/23769) Studio: read check mark icons in web search comparison tables
- [#23770](https://github.com/unslothai/unsloth/pull/23770) Studio: do not nudge a tool turn that waits for the user's reply
- [#23768](https://github.com/unslothai/unsloth/pull/23768) Studio: expand character card macros nested inside other macros
- [#23823](https://github.com/unslothai/unsloth/pull/23823) Studio: audio-input follow-ups: a clip with no user turn, LFM3-Audio thought replay, stream tests
- [#23784](https://github.com/unslothai/unsloth/pull/23784) Studio: keep the page headline and byline in web search pages
- [#23771](https://github.com/unslothai/unsloth/pull/23771) Studio: read math aloud as words instead of LaTeX
- [#23319](https://github.com/unslothai/unsloth/pull/23319) Studio: don't cancel UI legacy chat streams on tab backgrounding
- [#23853](https://github.com/unslothai/unsloth/pull/23853) Studio: filled pin icon for pinned items
- [#23875](https://github.com/unslothai/unsloth/pull/23875) Studio: composer look settings move to Appearance
- [#23877](https://github.com/unslothai/unsloth/pull/23877) Studio: character portraits stay inside the sidebar padding
- [#23869](https://github.com/unslothai/unsloth/pull/23869) Install torch 2.14 on new Linux arm and Windows x64 CUDA 13.0 homes
- [#16327](https://github.com/unslothai/unsloth/pull/16327) Studio: emit a single merged --chat-template-kwargs on llama-server launch
- [#14328](https://github.com/unslothai/unsloth/pull/14328) Do not reset LoRA init RNG unless random_state is set
- [#23849](https://github.com/unslothai/unsloth/pull/23849) fix(studio): keep the MLX warm-up from teaching the drafter's tree budget
- [#23214](https://github.com/unslothai/unsloth/pull/23214) Use in-process Windows performance counters for NPU utilization
- [#18422](https://github.com/unslothai/unsloth/pull/18422) ROCm gfx1200: stabilize packed and decode GQA dispatch
- [#23506](https://github.com/unslothai/unsloth/pull/23506) Studio: Qwen3 Instruct-2507 no longer shows Thinking locked on
- [#23866](https://github.com/unslothai/unsloth/pull/23866) CPU: honour UNSLOTH_GC_KEEP_LAYERS when checkpoint_skip_layers is not passed
- [#23864](https://github.com/unslothai/unsloth/pull/23864) Tests: packed GGUF merged export of a standalone TrainableTokensConfig head
- [#23867](https://github.com/unslothai/unsloth/pull/23867) CPU: install the TRL trainer defaults after the TRL import fixes
- [#23847](https://github.com/unslothai/unsloth/pull/23847) Merged save: move an earlier LoRA adapter out of the destination folder
- [#23852](https://github.com/unslothai/unsloth/pull/23852) Studio: simpler Skills toolbar
- [#23839](https://github.com/unslothai/unsloth/pull/23839) Non-finite tracker: let compiled regions run with the hooks attached
- [#23846](https://github.com/unslothai/unsloth/pull/23846) GGUF stream merge: name the device of its CPU index and RoPE tensors
- [#23785](https://github.com/unslothai/unsloth/pull/23785) Studio: keep both posts of a two-post thread page
- [#23838](https://github.com/unslothai/unsloth/pull/23838) Portable resume: record the AdEMAMix 8-bit absmax1 layout at save time
- [#23851](https://github.com/unslothai/unsloth/pull/23851) Studio: simpler Character Chat picker
- [#23836](https://github.com/unslothai/unsloth/pull/23836) Multi-LoRA: compiled training on the PyTorch path through inference-tensor bases
- [#23848](https://github.com/unslothai/unsloth/pull/23848) GGUF densify: keep the FSDP2 sharded-load row tag on the decoded weight
- [#23815](https://github.com/unslothai/unsloth/pull/23815) Studio: multi-seed Transform and Inpaint replay each seed for Qwen-Image, FLUX.1 and Z-Image
- [#23813](https://github.com/unslothai/unsloth/pull/23813) Studio diffusion: credit only releasable expandable pages before the VAE decode, and keep only repeatedly recalled groups streamed
- [#23840](https://github.com/unslothai/unsloth/pull/23840) Tests: restore the Mamba mixer classes after the raw-read LoRA test
- [#23834](https://github.com/unslothai/unsloth/pull/23834) Optimizer state offload: let the embedding_learning_rate / LoRA+ resume wrapper forward move_to_device
- [#23783](https://github.com/unslothai/unsloth/pull/23783) Studio: fix Colab image renders failing on a stale packaging import
- [#23837](https://github.com/unslothai/unsloth/pull/23837) Decode promotion: read Gemma 4 per-layer head_dim and keep promotions under the VRAM cap
- [#23835](https://github.com/unslothai/unsloth/pull/23835) FSDP2: refuse float8 weights before the trainable dtype pass installs a 16-bit gather policy
- [#23841](https://github.com/unslothai/unsloth/pull/23841) Tests: build the 32-bit AdEMAMix through AdEMAMix(optim_bits=32)
- [#23843](https://github.com/unslothai/unsloth/pull/23843) Studio: sticker logo for Remote Unsloth, standard layout for Browser access
- [#23826](https://github.com/unslothai/unsloth/pull/23826) Studio: image model picker polish
- [#23817](https://github.com/unslothai/unsloth/pull/23817) Studio: @ opens the + menu, skills included
- [#23824](https://github.com/unslothai/unsloth/pull/23824) CPU route: reopen a Llama 3 GGUF adapter with its base's native RoPE
- [#23810](https://github.com/unslothai/unsloth/pull/23810) Studio: offline Qwen-Image-2.1 and Krea-2 Turbo loads find their files after a cache folder change
- [#23782](https://github.com/unslothai/unsloth/pull/23782) Studio: make Create image one switch that is never forced
- [#23798](https://github.com/unslothai/unsloth/pull/23798) Studio: keep INT8 and FP8 encoder scales when a local encoder file is a symlink to a cache blob
- [#23816](https://github.com/unslothai/unsloth/pull/23816) Studio: smoother + menu headings, steadier panel when zoomed, forgiving search
- [#23825](https://github.com/unslothai/unsloth/pull/23825) GGUF: merged_16bit export of a dense GGUF load merges onto its loaded weights
- [#23805](https://github.com/unslothai/unsloth/pull/23805) Studio diffusion: a background compile that ran eagerly is no longer reported as compiled
- [#23799](https://github.com/unslothai/unsloth/pull/23799) Studio: local load checks for LTX-2.5 packs, LTX-2.5 start images and staged image bases
- [#23797](https://github.com/unslothai/unsloth/pull/23797) Studio H3 Ref2VA: keep valid 4:1 reference images inside the limit after snapping to the 32 px grid
- [#23821](https://github.com/unslothai/unsloth/pull/23821) Optimizer state offload: charge pinned buffers at the rounding policy in effect
- [#23804](https://github.com/unslothai/unsloth/pull/23804) Studio FLUX.3 RoPE: treat HIP allocation refusals as out of memory and reset a half-loaded kernel
- [#23822](https://github.com/unslothai/unsloth/pull/23822) Tests: run the GGUF Llama 3 RoPE GPU route in a child process so its patches do not leak
- [#23796](https://github.com/unslothai/unsloth/pull/23796) Studio diffusion: free the replaced pipeline when a load switches models without an unload
- [#23806](https://github.com/unslothai/unsloth/pull/23806) Studio H3 video VAE: fuse SwiGLU into the int8 ConvRot activation quant in the decoder blocks
- [#23814](https://github.com/unslothai/unsloth/pull/23814) Studio API page: right chevron for the Load multiple models expander
- [#23809](https://github.com/unslothai/unsloth/pull/23809) Studio MLX: reload cached GGUF models offline from commit-only companion snapshots and ignore AppleDouble files
- [#23808](https://github.com/unslothai/unsloth/pull/23808) Studio: H3 INT8 race cache keyed by kernel layout, restore stock processors on a failed exact start, and three test fixes
- [#23812](https://github.com/unslothai/unsloth/pull/23812) CPU UnslothTrainer: honour loraplus_lr_ratio like the GPU trainer
- [#23777](https://github.com/unslothai/unsloth/pull/23777) Studio H3-Image: keep edit uploads upright through the VAE, vision and caption inputs
- [#23739](https://github.com/unslothai/unsloth/pull/23739) Studio: keep hidden + menu items hidden after a reload
- [#23795](https://github.com/unslothai/unsloth/pull/23795) Forward vllm_sampling_params to VLLMGeneration for every RL trainer, not only GRPO
- [#23792](https://github.com/unslothai/unsloth/pull/23792) Studio MLX tests: answer zoo _function_from_ast in the mlx.inference stub
- [#23801](https://github.com/unslothai/unsloth/pull/23801) Raise the transformers ceiling to 5.27.1
- [#23807](https://github.com/unslothai/unsloth/pull/23807) GRPO: score quantized and QAT lm_heads through their own forward
- [#23787](https://github.com/unslothai/unsloth/pull/23787) Packed INT4 / MXFP4 / NVFP4 / FP8: densify before modules_to_save wraps them
- [#23786](https://github.com/unslothai/unsloth/pull/23786) Studio: one layer-major MoE prompt group per 8K tokens for spilled Gemma-4
- [#23802](https://github.com/unslothai/unsloth/pull/23802) Tests: skip the gemma3 VLM yarn and DBRX forward cases where transformers itself cannot build them
- [#23803](https://github.com/unslothai/unsloth/pull/23803) check_tokenizer: keep the tokenizer when the slow reload hands back a non-tokenizer (transformers 4.52)
- [#23789](https://github.com/unslothai/unsloth/pull/23789) CPU optimizer step: keep a NaN clip coefficient in the accumulated and 4-bit paths
- [#23788](https://github.com/unslothai/unsloth/pull/23788) CPU: honour get_peft_model(checkpoint_skip_layers) instead of passing it to LoraConfig
- [#23791](https://github.com/unslothai/unsloth/pull/23791) FSDP2: keep AdamW4bit first-moment scales in the full optimizer.pt so resume is exact
- [#23781](https://github.com/unslothai/unsloth/pull/23781) Make the int4 GEMV decode path traceable under torch.compile
- [#23762](https://github.com/unslothai/unsloth/pull/23762) Studio diffusion: release the CFG batch router on image and video unload
- [#23780](https://github.com/unslothai/unsloth/pull/23780) Resume: floor the second moment when 32-bit embedding moments are converted to 8-bit state
- [#23741](https://github.com/unslothai/unsloth/pull/23741) Studio diffusion: keep one card over a lopsided two-card layer split when the stream is hidden
- [#23755](https://github.com/unslothai/unsloth/pull/23755) Studio: prompt cache splits batched Krea 2 encodes per row
- [#23754](https://github.com/unslothai/unsloth/pull/23754) Studio Hub tests: make the suite green and run it in backend CI
- [#23773](https://github.com/unslothai/unsloth/pull/23773) GGUF: keep native Llama 3 RoPE when max_seq_length extends past the window
- [#23757](https://github.com/unslothai/unsloth/pull/23757) Studio area matrix: measure Reduce motion on its own and stop charging stray Escape redraws
- [#23763](https://github.com/unslothai/unsloth/pull/23763) Tests: run test_muon_split_fused_8bit on the GPU when one is present
- [#23765](https://github.com/unslothai/unsloth/pull/23765) Tests: load loader.py helpers from standard-library-only siblings in the precision fixture
- [#23680](https://github.com/unslothai/unsloth/pull/23680) Studio: even out the left and right padding in the image model picker
- [#23747](https://github.com/unslothai/unsloth/pull/23747) Studio diffusion: load the zoo patch helpers without importing unsloth
- [#23751](https://github.com/unslothai/unsloth/pull/23751) FSDP2 DCP: keep AdamW4bit codes for fused experts and narrow LoRA B
- [#23742](https://github.com/unslothai/unsloth/pull/23742) Studio: crop extreme-aspect LTX-2.5 start images to the canvas aspect before the CRF
- [#23756](https://github.com/unslothai/unsloth/pull/23756) Tests and Studio env comments: real-GPU checks, tolerant cross-model compares, CI flake hardening
- [#23736](https://github.com/unslothai/unsloth/pull/23736) Muon + optimizer state offload: skip the per-chunk half-Gram agreement when RESIDENT=auto chunks DDP ranks differently
- [#23752](https://github.com/unslothai/unsloth/pull/23752) CPU route: keep the rotary layout of a caller's rope_scaling and read rope_parameters
- [#23738](https://github.com/unslothai/unsloth/pull/23738) Studio: align the FLUX.2 Klein inpaint mask with the 1 MP canvas for Only masked
- [#23748](https://github.com/unslothai/unsloth/pull/23748) fp8 -> 4bit: read DeepSeek-V4's expert_dtype from the root config too
- [#23745](https://github.com/unslothai/unsloth/pull/23745) RL codegen: keep '#' inside string literals out of the comment rewrites in patch_functions
- [#23740](https://github.com/unslothai/unsloth/pull/23740) Expert parallel portable resume: keep Llama 4 swapped expert LoRA and its Adam moments in layout
- [#23709](https://github.com/unslothai/unsloth/pull/23709) Studio diffusion: stop re-pinning a decode lend that every planned-size decode calls back
- [#23737](https://github.com/unslothai/unsloth/pull/23737) TP resume: keep AdamW4bit 4-bit codes in the rank checkpoint
- [#23726](https://github.com/unslothai/unsloth/pull/23726) Studio: fit only the MiniMax-H3 Ref2VA reference frames the model consumes
- [#23734](https://github.com/unslothai/unsloth/pull/23734) Keep Mamba dt_proj / x_proj LoRA when the mixer has no fused kernel call
- [#23733](https://github.com/unslothai/unsloth/pull/23733) Muon: opt-in split for packed QKV (MPT, DBRX, GPTBigCode MQA, GPT-2) and DBRX flat experts
- [#23725](https://github.com/unslothai/unsloth/pull/23725) Studio tests: hold the fake FLUX.3 pair call until the left-out members rejoin
- [#23731](https://github.com/unslothai/unsloth/pull/23731) CPU route: apply the GPU loader's RoPE scaling (legacy type, rope_theta, automatic scaling)
- [#23732](https://github.com/unslothai/unsloth/pull/23732) Studio: 48K Auto context with a 30K resident KV window for Qwen4-35B-A3B Q4 on 12 GB CUDA cards
- [#23660](https://github.com/unslothai/unsloth/pull/23660) Studio: make MLX audio-input chat replies behave as GGUF ones
- [#23724](https://github.com/unslothai/unsloth/pull/23724) GRPO/RLOO: recognise TRL main multi-line ref-adapter condition
- [#23550](https://github.com/unslothai/unsloth/pull/23550) Studio: validate ImageInput gallery_id and reject dot segments before MCP forwarding
- [#23718](https://github.com/unslothai/unsloth/pull/23718) FSDP2: resume a sharded optimizer checkpoint on one process or DDP
- [#23716](https://github.com/unslothai/unsloth/pull/23716) RL references: keep the policy's load-time RoPE scaling in implicit DPO / KTO / GRPO / RLOO references
- [#23723](https://github.com/unslothai/unsloth/pull/23723) FSDP2: refuse float8 weights under accelerate's wrap instead of dropping their scales
- [#23720](https://github.com/unslothai/unsloth/pull/23720) GRPO / RLOO: mask vLLM rollouts truncated by generation_kwargs max_tokens
- [#23691](https://github.com/unslothai/unsloth/pull/23691) Studio: free the image model at unload after an img2img or inpaint render
- [#23700](https://github.com/unslothai/unsloth/pull/23700) Comment V_FLOOR and gate the V_FLOOR CUDA test on a real GPU
- [#23719](https://github.com/unslothai/unsloth/pull/23719) Pipeline parallel: refuse active QAT distillation instead of silently training plain NLL
- [#23717](https://github.com/unslothai/unsloth/pull/23717) Muon: honor split_fused for fused Q/K/V and gate/up weights with 8-bit momentum
- [#23714](https://github.com/unslothai/unsloth/pull/23714) Tests: run test_muon_gdn_split on the GPU when one is present
- [#23706](https://github.com/unslothai/unsloth/pull/23706) Packed GGUF: densify linears and expert stacks before modules_to_save / TrainableTokens wrap them
- [#23702](https://github.com/unslothai/unsloth/pull/23702) Multi-LoRA: keep the dequant clone check out of compiled code
- [#23704](https://github.com/unslothai/unsloth/pull/23704) Muon: orthogonalize fused Q/K/V, gate/up and expert blocks separately on FSDP2 / TP DTensor shards
- [#23707](https://github.com/unslothai/unsloth/pull/23707) CPU LoRA: honor layer selection and fused expert ranks during PEFT conversion
- [#23683](https://github.com/unslothai/unsloth/pull/23683) Studio: pair concurrent FLUX.3 Klein requests one per card on two GPUs
- [#23676](https://github.com/unslothai/unsloth/pull/23676) Studio: convert resident bf16 manual-cast weights to fp16 once on fp16-only GPUs
- [#23699](https://github.com/unslothai/unsloth/pull/23699) Resume: honor bitsandbytes precision for Lion / AdEMAMix / RMSprop and all-dense AdamW4bit LoRA; GRPO/RLOO truncation honors max_new_tokens
- [#23689](https://github.com/unslothai/unsloth/pull/23689) Studio: keep one audio token for one-frame LTX-2 renders on both diffusers pins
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

#### 🐛 New Issues
- [#23685](https://github.com/unslothai/unsloth/issues/23685) Misc. bug: qwen4exp LIGHTNING_INDEXER aborts with "illegal instruction" on sm_86 (Windows, CUDA 12 and 13, b13146) `feature request` `bug` 💬3
- [#23874](https://github.com/unslothai/unsloth/issues/23874) [Bug] Custom-provider connections are excluded from continue_final_message auto-continue, so a reply cut off at the token cap just stops `feature request` `bug` 💬1
- [#23842](https://github.com/unslothai/unsloth/issues/23842) [Bug] Can't set download location for models; app crash/unresponsive on system drive `feature request` `bug` 💬1
- [#23861](https://github.com/unslothai/unsloth/issues/23861) [Studio] CPU saturation (~85%) and heat after stopping generation: renderer stuck in retry loop on failed tool call; watchdog restarts HF download worker every ~10s
- [#23749](https://github.com/unslothai/unsloth/issues/23749) [Bug] Strix Halo - Unable to load a modell into the npu beside a loaded chat-modell on the gpu `feature request` `bug`
- [#23881](https://github.com/unslothai/unsloth/issues/23881) [Feature] Let Studio accept live video frames during an active generation
- [#23873](https://github.com/unslothai/unsloth/issues/23873) [Bug] Custom-provider (OpenAI-compatible) connections never surface prefill progress, even when the backend serves it `feature request` `bug`
- [#23857](https://github.com/unslothai/unsloth/issues/23857) [Bug] `unsloth train --config`: a dataset flag is ignored when the config names the other kind of source
- [#23830](https://github.com/unslothai/unsloth/issues/23830) [Bug] Unsloth Desktop sends text_conditioning_mode to Qwen3-TTS CustomVoice GGUF, blocking speech generation
- [#23827](https://github.com/unslothai/unsloth/issues/23827) [Feature] Add Settings toggle for Celsius and Fahrenheit `feature request`
- [#23811](https://github.com/unslothai/unsloth/issues/23811) [Feature] Expose HTTP port setting in Unsloth Desktop UI `feature request`
- [#23779](https://github.com/unslothai/unsloth/issues/23779) [Bug] Unsloth Blender integration is not working despite a successful MCP setup `feature request` `bug`
- [#23705](https://github.com/unslothai/unsloth/issues/23705) [Bug] Regression since v0.1.932-beta: RAG linked-folder PDF OCR loop blocks backend and breaks model loading `feature request` `bug`
- [#23703](https://github.com/unslothai/unsloth/issues/23703) [Bug] Scheduled tasks don't use the MCP tools selected if they have been unchecked in the "main" UI `feature request` `bug`
- [#23860](https://github.com/unslothai/unsloth/issues/23860) [Bug] --override-tensor per_layer_token_embd.weight=CPU doesn't work when fit=on `feature request` `bug`
- [#23735](https://github.com/unslothai/unsloth/issues/23735) [Bug] Qwen4-35B-A3B prompt processing -18-22% regression on RX 7900 XT/XTX (gfx1100) since b13121-mix-3cb2ae4 — cliff isolated to libllama x CUDA-pin interaction
- [#23729](https://github.com/unslothai/unsloth/issues/23729) [Bug] RDNA3 (gfx1100): shared-expert stream plan + GDN-conv alloc-deps cost 27%/12% long-prefill on HIP — two targeted fixes
- [#23697](https://github.com/unslothai/unsloth/issues/23697) [Bug]: `fast_gemv(..., out=...)` and `dequantize_nf4(..., out=...)` omit `out.is_contiguous()` validation, silently corrupting non-contiguous `out` and overwriting adjacent GPU memory `feature request` `bug`
- [#23696](https://github.com/unslothai/unsloth/issues/23696) [Bug]: Exported `swiglu_*` and `geglu_*` Triton kernels omit contiguity checks, silently corrupting non-contiguous views (e.g. `gate_up.chunk(2, dim=-1)`) and overwriting adjacent memory slices in backward `feature request` `bug`
- [#23695](https://github.com/unslothai/unsloth/issues/23695) [Bug]: `int4_packed` `_launch_args`/`_fast_args` cache omits `scale`/`zero_point`/`g_idx` (serving stale weights on update/reload) and `int4_dequantize` silently corrupts non-contiguous `out`/`packed` `feature request` `bug`
- [#23832](https://github.com/unslothai/unsloth/issues/23832) [Feature] Implement Basalt Tech `feature request`
- [#23772](https://github.com/unslothai/unsloth/issues/23772) [Feature] Use models built in Speech understanding `feature request`
- [#23767](https://github.com/unslothai/unsloth/issues/23767) [Feature]One activity order for the whole chat sidebar: sections, projects and chats by last activity `feature request`
- [#23750](https://github.com/unslothai/unsloth/issues/23750) [Feature] Multi-day token usage statistics exposed to users (monitor tab / MCP), starting with persisting cached tokens `feature request`
- [#23730](https://github.com/unslothai/unsloth/issues/23730) [Bug] Studio (macOS/MPS): images with a side > 1024 px come out corrupted - whole-map strip VAE decode only gets the first strip right `feature request` `bug`

#### 🔒 Closed Issues
- [#22937](https://github.com/unslothai/unsloth/issues/22937) [Bug] Severe speed regression after installing update 11/12/2025 from 70t/s to 20. RTX3060
- [#23522](https://github.com/unslothai/unsloth/issues/23522) [Bug] Mistral v0.3 ChatML notebook: training starts with <s>, chat inference does not
- [#23596](https://github.com/unslothai/unsloth/issues/23596) [Bug] Studio /v1/models omits context_length for unloaded models, so OpenAI clients size the window wrong on a cold start
- [#23350](https://github.com/unslothai/unsloth/issues/23350) [Bug] No GGUF quantizations found in this repository.
- [#16980](https://github.com/unslothai/unsloth/issues/16980) [Feature] Add a "Keep all checkpoints" option for when an Image LoRA completes
- [#22817](https://github.com/unslothai/unsloth/issues/22817) [Bug] Conversation recall block moves to the newest user message, so every new message invalidates the prompt-prefix cache on Connections
- [#23505](https://github.com/unslothai/unsloth/issues/23505) [Bug] Studio: Qwen3 Instruct-2507 shows Thinking locked on, though it never thinks
- [#22852](https://github.com/unslothai/unsloth/issues/22852) [Feature] More cloud model provider or enhance "custom" in connection.
- [#18234](https://github.com/unslothai/unsloth/issues/18234) [Feature] Support for Zonos3-Mini
- [#23525](https://github.com/unslothai/unsloth/issues/23525) [Bug] AMD: an empty ROCm GPU probe on Windows makes Auto size the context to host RAM (1M -> 8K on 2x R9700) since #22012
- [#23644](https://github.com/unslothai/unsloth/issues/23644) [Bug] Wont save to project folder when using a custom endpoint
- [#23874](https://github.com/unslothai/unsloth/issues/23874) [Bug] Custom-provider connections are excluded from continue_final_message auto-continue, so a reply cut off at the token cap just stops
- [#23842](https://github.com/unslothai/unsloth/issues/23842) [Bug] Can't set download location for models; app crash/unresponsive on system drive
- [#22285](https://github.com/unslothai/unsloth/issues/22285) Use BF16 as the default embeddinggemma-2-GGUF
- [#23567](https://github.com/unslothai/unsloth/issues/23567) Gemini provider intermittently returns HTTP 503 and can experience very long first-token waits
- [#23603](https://github.com/unslothai/unsloth/issues/23603) [Bug] unsloth start claude rejects a loaded GGUF model by strata engine
- [#10248](https://github.com/unslothai/unsloth/issues/10248) Feature Request: ChatGPT-style prompt navigator for long conversations

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,256 · **Open issues:** 446 · **Last push:** 3h ago

On December 16, 2026, there were no new releases for AIBrix; however, several significant updates were made with the merging of pull requests. Notably, the addition of an opt-in Phase 0 performance telemetry collector alongside base Prometheus metrics (PR #3871) aims to enhance monitoring capabilities. Furthermore, a bug fix (PR #3484) addressed the issue of ModelClaims sharing an engine under a single model name, while improvements to documentation included adjustments to the vLLM-Omni StormService sample link (PR #3894). Additionally, the introduction of new issues highlighted concerns, including the report of 28 reachable vulnerabilities in Go dependencies (#3896) that warrants attention from the development team.

#### ✅ Merged PRs
- [#3484](https://github.com/vllm-project/aibrix/pull/3484) [Bug] Keep two ModelClaims from sharing an engine under one model name
- [#3893](https://github.com/vllm-project/aibrix/pull/3893) [Misc] Merge one-engine metric series without copying their values
- [#3894](https://github.com/vllm-project/aibrix/pull/3894) [Docs] Fix the vLLM-Omni StormService sample link on the Integrations page
- [#3851](https://github.com/vllm-project/aibrix/pull/3851) [Bug] Scope the controller-manager ServiceMonitor selector to the release
- [#3871](https://github.com/vllm-project/aibrix/pull/3871) [Feat] Add opt-in Phase 0 performance telemetry collector and base Prometheus metrics
- [#3890](https://github.com/vllm-project/aibrix/pull/3890) [Misc] Retry the canary e2e scale on update conflict
- [#3882](https://github.com/vllm-project/aibrix/pull/3882) [Misc] Cut waiting time from the PD and routing gateway e2e tests
- [#3872](https://github.com/vllm-project/aibrix/pull/3872) [Docs] Add a Hygon HCU (HAMi) vLLM sample with a prefix-cache routing benchmark

#### 🐛 New Issues
- [#3896](https://github.com/vllm-project/aibrix/issues/3896) govulncheck reports 28 reachable vulnerabilities in Go dependencies `kind/bug` `area/website` 💬1
- [#3895](https://github.com/vllm-project/aibrix/issues/3895) [Bug]: SyncPrefixHashTable.AddPrefixWithMedium drops updates to existing prefixes once maxPrefixesPerContext is reached `kind/bug` `area/kv-cache` 💬1
- [#3889](https://github.com/vllm-project/aibrix/issues/3889) [RFC]: Reduce gateway-added latency for multi-turn and agentic workloads `area/gateway` `kind/feature` `RFC` 💬1
- [#3885](https://github.com/vllm-project/aibrix/issues/3885) [Bug] trace_profiler cannot read the generator's own jsonl output that its README lists as supported `kind/bug` 💬1

#### 🔒 Closed Issues
- [#3188](https://github.com/vllm-project/aibrix/issues/3188) [RFC]: Don’t Rank the Entire Fleet for Every Request
- [#3645](https://github.com/vllm-project/aibrix/issues/3645) [Bug] RayClusterFleet rollout status misses deadlines when scale-up or Recreate writes fail
- [#3858](https://github.com/vllm-project/aibrix/issues/3858) Add a vLLM-GR integration example for OneRec HTTP serving
- [#3789](https://github.com/vllm-project/aibrix/issues/3789) [Docs] Add an AIBrix deployment and prefix-cache routing example for Hygon HCU with HAMi

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,725 · **Open issues:** 750 · **Last push:** <1h ago

On December 16, 2026, there were no new releases for Semantic Router, but several key bug fixes were merged including #9016, which improves fallback layer behavior by inheriting circuit breaker settings, and #9116, which addresses configuration subtrees' compatibility with model paths. Additionally, #9128 resolved an issue where Router configuration was unnecessarily parsed multiple times, and #9118 ensured that decision orders are preserved when carrying hosted tools. A notable new issue emerged (#9013), where the Dashboard Builder drops important model references when saving routes, highlighting a potential usability problem in the system. Overall, the day focused on addressing bugs and enhancing the robustness of existing features.

#### ✅ Merged PRs
- [#9016](https://github.com/vllm-project/semantic-router/pull/9016) [Bug] Inherit circuit_breaker.min_distinct_sessions in fallback layers
- [#9014](https://github.com/vllm-project/semantic-router/pull/9014) [Bug] Refuse a global.router.config_source other than file or kubernetes
- [#9128](https://github.com/vllm-project/semantic-router/pull/9128) [Bug] A pushed Router config is parsed once, not three times
- [#9123](https://github.com/vllm-project/semantic-router/pull/9123) [Bug] Answer a web search call no model can run with the search's failure, not an error
- [#9116](https://github.com/vllm-project/semantic-router/pull/9116) [Bug] Model artifact walks skip config subtrees that cannot hold a model path
- [#9118](https://github.com/vllm-project/semantic-router/pull/9118) [Bug] Keep the decision's order for a turn that merely carries a hosted tool

#### 🐛 New Issues
- [#9013](https://github.com/vllm-project/semantic-router/issues/9013) [Bug] Dashboard Builder drops modelRef reasoning_description and rung when saving routes `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬7
- [#9071](https://github.com/vllm-project/semantic-router/issues/9071) [Bug] Dashboard account and invitation mutations commit before their best-effort audit write `accepted` `in-progress` `wg/enterprise-environment` 💬3
- [#9072](https://github.com/vllm-project/semantic-router/issues/9072) [Bug] Disabling a dashboard user leaves their sessions valid after re-enable `accepted` `in-progress` `wg/enterprise-environment` 💬3
- [#9043](https://github.com/vllm-project/semantic-router/issues/9043) [Bug] Router Memory compounds recency decay when retrieval results are reused `accepted` `in-progress` `wg/agentic-context` 💬3
- [#9057](https://github.com/vllm-project/semantic-router/issues/9057) [Bug] Memory retrieval skips the original query when a rewrite is empty after cleanup `accepted` `in-progress` `wg/agentic-context` 💬3
- [#9069](https://github.com/vllm-project/semantic-router/issues/9069) [Bug] Helm: dependencies.observability.grafana.adminUser/adminPassword are documented but ignored `accepted` `wg/enterprise-environment` 💬2
- [#9103](https://github.com/vllm-project/semantic-router/issues/9103) [Feature] Run the vllm pooling engine on AMD Instinct MI300X `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9102](https://github.com/vllm-project/semantic-router/issues/9102) [Feature] Enable batch-invariant RMSNorm on ROCm `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9101](https://github.com/vllm-project/semantic-router/issues/9101) [Feature] Record Vela 3 Fast and Pico golden answers on ROCm `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9097](https://github.com/vllm-project/semantic-router/issues/9097) [Feature] Record d3.1-nano golden answers on ROCm `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9067](https://github.com/vllm-project/semantic-router/issues/9067) [Bug] CLI: vllm-sr serve --target kubernetes --profile prod turns Jaeger back on `accepted` `wg/enterprise-environment` 💬2
- [#9114](https://github.com/vllm-project/semantic-router/issues/9114) [Bug] Align Looper streaming prepare failure mapping and credential refusal gates with buffered execution `bug` `needs-acceptance` `wg/data-plane-networking` 💬1
- [#9110](https://github.com/vllm-project/semantic-router/issues/9110) [Bug] With tools.web_search accepted, a candidate that can't search drops the tool, so selection never reaches a model that runs it, and Claude Code's WebSearch can be answered without searching `bug` `accepted` `wg/data-plane-networking` 💬1
- [#9091](https://github.com/vllm-project/semantic-router/issues/9091) [Bug] The Router's 256-tool limit can't be configured and ignores each model's own limit `bug` `accepted` `wg/data-plane-networking` 💬1
- [#9088](https://github.com/vllm-project/semantic-router/issues/9088) [Bug] Memory counts subagent and compaction calls as turns, and "Started a subagent" shows on every later call `bug` `accepted` `wg/agentic-context` 💬1
- [#9077](https://github.com/vllm-project/semantic-router/issues/9077) [Feature] Shared teacher-KL function for classifier training `enhancement` `needs-acceptance` `wg/router-models-inference-runtime` 💬1
- [#9139](https://github.com/vllm-project/semantic-router/issues/9139) [Feature] Let `request_params` set `service_tier` and vLLM `priority`, sent only to models that declare support
- [#9138](https://github.com/vllm-project/semantic-router/issues/9138) [Feature] Add Public AI as a built-in provider (Swiss AI Apertus)
- [#9136](https://github.com/vllm-project/semantic-router/issues/9136) [Bug] A fallback chain that fails hides its attempts, one session opens every session's breaker, and unsigned reasoning makes Messages backends fail `bug` `accepted` `wg/data-plane-networking`
- [#9127](https://github.com/vllm-project/semantic-router/issues/9127) [Bug] A config push parses the same document three times
- [#9125](https://github.com/vllm-project/semantic-router/issues/9125) [Feature] Restructure the vSR OpenCode plugin after #6688 `enhancement` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#9122](https://github.com/vllm-project/semantic-router/issues/9122) [Bug] A web search call on a route with no model that searches gets a 400 instead of a failed search `bug` `accepted` `wg/data-plane-networking`
- [#9115](https://github.com/vllm-project/semantic-router/issues/9115) [Bug] Config reloads spend seconds walking the whole config for model artifact paths `bug`
- [#9117](https://github.com/vllm-project/semantic-router/issues/9117) [Bug] A hosted tool a turn merely carries chooses the model: with Codex's search on, #9112 overrides the decision's order on every turn `bug` `accepted` `wg/data-plane-networking`
- [#9104](https://github.com/vllm-project/semantic-router/issues/9104) [Bug] Codex and Claude Code can't search the web on the other vendor's models: web search, its results and citations don't cross between the Responses and Messages APIs `bug` `accepted` `wg/data-plane-networking`
- [#9095](https://github.com/vllm-project/semantic-router/issues/9095) [Bug] Codex can't search the web through the Router even on a backend that runs OpenAI's hosted web_search: the tool, its items and its events are refused `bug` `accepted` `wg/data-plane-networking`
- [#9090](https://github.com/vllm-project/semantic-router/issues/9090) [Bug] Codex with web search on gets 400 on every call: the Router refuses OpenAI's hosted web_search tool, and no setting accepts the loss `bug` `accepted` `wg/data-plane-networking`
- [#9081](https://github.com/vllm-project/semantic-router/issues/9081) [Bug] A stream that ends content_filter after only its reasoning reaches the client empty: the empty-stream hold counts reasoning as content `bug` `accepted` `wg/data-plane-networking`

#### 🔒 Closed Issues
- [#7421](https://github.com/vllm-project/semantic-router/issues/7421) [Bug] vllm-sr serve --target k8s leaves a stale provider credential reference after upgrade
- [#8245](https://github.com/vllm-project/semantic-router/issues/8245) [Bug] A late success closes an open fallback circuit breaker
- [#8957](https://github.com/vllm-project/semantic-router/issues/8957) [Bug] A recipe with its own fallback block does not inherit the global circuit_breaker.min_distinct_sessions
- [#8956](https://github.com/vllm-project/semantic-router/issues/8956) [Bug] Config load accepts a global.router.config_source that is neither file nor kubernetes
- [#8926](https://github.com/vllm-project/semantic-router/issues/8926) [Bug] Connector recovery test intermittently probes before the breaker jitter expires
- [#8317](https://github.com/vllm-project/semantic-router/issues/8317) [Bug] In-memory exact response cache never frees expired entries and evicts live answers at random
- [#8980](https://github.com/vllm-project/semantic-router/issues/8980) [Bug] Request graph voting lets empty answers outvote a usable answer
- [#8773](https://github.com/vllm-project/semantic-router/issues/8773) [Bug] JSON ingestion changes large integer values in vector store chunks
- [#8811](https://github.com/vllm-project/semantic-router/issues/8811) [Bug] Operator rewrites Ingress pathType ImplementationSpecific to Prefix
- [#8391](https://github.com/vllm-project/semantic-router/issues/8391) [Bug] Model runtime: on vela3 and vela3_pico, a require_full_input question that cannot be covered fails every question in its row
- [#9110](https://github.com/vllm-project/semantic-router/issues/9110) [Bug] With tools.web_search accepted, a candidate that can't search drops the tool, so selection never reaches a model that runs it, and Claude Code's WebSearch can be answered without searching
- [#9091](https://github.com/vllm-project/semantic-router/issues/9091) [Bug] The Router's 256-tool limit can't be configured and ignores each model's own limit
- [#9088](https://github.com/vllm-project/semantic-router/issues/9088) [Bug] Memory counts subagent and compaction calls as turns, and "Started a subagent" shows on every later call
- [#9127](https://github.com/vllm-project/semantic-router/issues/9127) [Bug] A config push parses the same document three times
- [#9122](https://github.com/vllm-project/semantic-router/issues/9122) [Bug] A web search call on a route with no model that searches gets a 400 instead of a failed search
- [#9115](https://github.com/vllm-project/semantic-router/issues/9115) [Bug] Config reloads spend seconds walking the whole config for model artifact paths
- [#9117](https://github.com/vllm-project/semantic-router/issues/9117) [Bug] A hosted tool a turn merely carries chooses the model: with Codex's search on, #9112 overrides the decision's order on every turn
- [#9104](https://github.com/vllm-project/semantic-router/issues/9104) [Bug] Codex and Claude Code can't search the web on the other vendor's models: web search, its results and citations don't cross between the Responses and Messages APIs
- [#9095](https://github.com/vllm-project/semantic-router/issues/9095) [Bug] Codex can't search the web through the Router even on a backend that runs OpenAI's hosted web_search: the tool, its items and its events are refused
- [#9090](https://github.com/vllm-project/semantic-router/issues/9090) [Bug] Codex with web search on gets 400 on every call: the Router refuses OpenAI's hosted web_search tool, and no setting accepts the loss
- [#9081](https://github.com/vllm-project/semantic-router/issues/9081) [Bug] A stream that ends content_filter after only its reasoning reaches the client empty: the empty-stream hold counts reasoning as content

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*