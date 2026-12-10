# 📡 AI Ecosystem Digest — 2026-12-10

> Generated 2026-12-10 11:06 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 158,762 | 8 | 33 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 137,841 | 23 | 2 | 49 | 7 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,859 | 0 | 0 | 5 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,555 | 8 | 10 | 0 | 3 |
| [OpenCode](https://github.com/anomalyco/opencode) | 232,186 | 14 | 36 | 15 | 3 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,265 | 22 | 15 | 1 | 3 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 395,951 | 248 | 96 | 124 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 269,839 | 31 | 3 | 2 | 2 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,590 | 45 | 31 | 38 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,651 | 27 | 17 | 27 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 138,535 | 26 | 6 | 34 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 189,812 | 6 | 3 | 14 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,888 | 28 | 32 | 87 | 4 |
| [Unsloth](https://github.com/unslothai/unsloth) | 83,084 | 23 | 22 | 169 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,242 | 7 | 6 | 15 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,676 | 15 | 12 | 6 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** released several updates, including version rust-v0.177.0-alpha.7.
- **Gemini CLI** launched release v0.75.0-nightly.20261210.g35ffa2f5c.
- **Claude Code** addressed user concerns with the newly released version by listing new issues, notably [#116080](https://github.com/anthropics/claude-code/issues/116080) regarding multi-session integration.
- **AIBrix** introduced a feature to integrate metadata loop lag into metrics telemetry with merged PR [#3781](https://github.com/vllm-project/aibrix/pull/3781).
- **OpenClaw** saw significant engagement with the issue [#217189](https://github.com/openclaw/openclaw/issues/217189) about model catalog configuration, accumulating 11 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 158,762 · **Open issues:** 13,446 · **Last push:** 5h ago

On December 10, 2026, Claude Code released version 2.1.341, which added a `customHeadersHelper` feature to facilitate adding HTTP headers for gateways requiring short-lived tokens. This update also resolved issues with sessions erroneously starting in auto mode when specified settings indicated otherwise and addressed a syncing problem with plugins and skills from user accounts when a specific environment variable was disabled. While there were no new merged pull requests, the community raised several concerns, with the most notable issue being #116080, which highlights shortcomings in long-running multi-session integrations where agents report progress inconsistently and lack durable task continuity. Additionally, users reported various bugs indicating potential areas for further performance enhancement, reflecting ongoing engagement in polishing the user experience.

#### 🚀 New Releases
- [v2.1.341](https://github.com/anthropics/claude-code/releases/tag/v2.1.341) v2.1.341

#### 🐛 New Issues
- [#116080](https://github.com/anthropics/claude-code/issues/116080) [MODEL] Long-running multi-session integration: agent reports progress from inventories instead of verified runtime integration; no durable task continuity across sessions `bug` `platform:windows` `area:model` `area:hooks` 💬1
- [#116074](https://github.com/anthropics/claude-code/issues/116074) [BUG] Projects: the coordinator does not know its own capabilities and repeatedly tells the user to do things it could do itself by starting a thread `bug` `platform:windows` `area:agents` `area:desktop` 💬1
- [#116079](https://github.com/anthropics/claude-code/issues/116079) This new version is not convenience with my work. I need to bring back the orig… `enhancement`
- [#116078](https://github.com/anthropics/claude-code/issues/116078) # Bug report: Opus 5.5 in Claude Code hits the 182-second first-byte timeout at… `bug` `platform:linux` `area:model` `area:api`
- [#116077](https://github.com/anthropics/claude-code/issues/116077) Claude on a very regular basis fails to follow basic instructions concerning cr… `bug` `area:model`
- [#116076](https://github.com/anthropics/claude-code/issues/116076) I faced these two issues after moving my project to coordinator. Affects negati… `bug` `area:chrome`
- [#116065](https://github.com/anthropics/claude-code/issues/116065) [BUG] Remote Control: AI-generated title still replaces the explicit --remote-control / --name session name (2.1.341) `bug` `platform:linux` `area:core`
- [#116075](https://github.com/anthropics/claude-code/issues/116075) [GitHub integration] owner/repo `bug` `needs-info` `github-integration`

#### 🔒 Closed Issues
- [#87424](https://github.com/anthropics/claude-code/issues/87424) [BUG] Intermittent ECONNRESET on both desktop app and standalone CLI, no VPN/proxy
- [#93603](https://github.com/anthropics/claude-code/issues/93603) Claude Desktop: mouse cursor disappears when the folder access permission dialog opens
- [#94798](https://github.com/anthropics/claude-code/issues/94798) [BUG] Merged Home: chat threads and Cowork sessions coexist in one project with different capabilities and no visible mode indicator
- [#93442](https://github.com/anthropics/claude-code/issues/93442) [BUG] Windows Cowork: device_bash permanently dead — "no Plan9 drive shares mounted", survives app restart and full OS reboot
- [#100535](https://github.com/anthropics/claude-code/issues/100535) [BUG] microphone input missing from non-empty dialog box
- [#99303](https://github.com/anthropics/claude-code/issues/99303) [FEATURE] Cowork (Windows): allow connecting folders that live in WSL
- [#97255](https://github.com/anthropics/claude-code/issues/97255) [BUG] macOS desktop 2.9939.2: computer:// links to files/folders in a connected folder render as plain text (or get disabled after ~1s) — Finder can no longer be opened from the transcript
- [#106521](https://github.com/anthropics/claude-code/issues/106521) [FEATURE] Let the owner in a Claude Code Cloud Session be able to SSH or interact with the env. VM
- [#101459](https://github.com/anthropics/claude-code/issues/101459) [BUG] pptx/docx/xlsx skills fail with raw mcp__workspace__bash permission denial in Chat tab instead of a clear message (works fine in Cowork)
- [#94618](https://github.com/anthropics/claude-code/issues/94618) [BUG] Cowork: Projects' project_memory_* unreachable in every session tested — "runs through the remote-session bridge, which has no memory access"
- [#106533](https://github.com/anthropics/claude-code/issues/106533) [Bug] Sonnet 5.5 refuses to obfuscate user's own code
- [#95910](https://github.com/anthropics/claude-code/issues/95910) [BUG] Cowork Plan9 mount fails (errno=22) on Release Preview 26300.9539 — despite KB5129195 fix already present in the build
- [#95646](https://github.com/anthropics/claude-code/issues/95646) [BUG] Cowork Windows: sandbox VM disk (rootfs.vhdx) hits a hard 10 GiB cap every 1–2 weeks and kills bash with "No space left on device"; recovery service doesn't restart itself after a crash
- [#95536](https://github.com/anthropics/claude-code/issues/95536) [BUG] Cowork: legacy multi-folder projects disappeared from the account (desktop 2.2553.1) — conversations survive but are ungrouped
- [#105954](https://github.com/anthropics/claude-code/issues/105954) [BUG] Cowork: device_request_folder_access refuses plain-ASCII Windows paths ("can't display faithfully") – folders inside a business OneDrive can't be granted remotely
- [#105486](https://github.com/anthropics/claude-code/issues/105486) [FEATURE] Feature request: allow Pro users to disable the built-in mcp__widgets__* tools (~67K chars of schemas loaded into every turn)
- [#104607](https://github.com/anthropics/claude-code/issues/104607) [BUG] Cowork tab not showing on Windows 11 Pro — Pro plan, VM bundle never downloads
- [#102865](https://github.com/anthropics/claude-code/issues/102865) [BUG] Cowork desktop: assistant text sent before an AskUserQuestion form stays hidden until the form is answered
- [#102330](https://github.com/anthropics/claude-code/issues/102330) [BUG] Desktop/Cowork: choosing "How does this work?" in the "Enable hot reloading for this session?" question just shows the same question again
- [#101021](https://github.com/anthropics/claude-code/issues/101021) [GitHub integration]
- [#100400](https://github.com/anthropics/claude-code/issues/100400) [Desktop/Cowork] Sidebar session for a scheduled task shows an emoji prefix that is not in the task name
- [#99374](https://github.com/anthropics/claude-code/issues/99374) [FEATURE] Cowork: type a filesystem path into the "Project or folder" picker
- [#98393](https://github.com/anthropics/claude-code/issues/98393) [BUG] Desktop: chat started on mobile takes minutes to appear in Recents
- [#98459](https://github.com/anthropics/claude-code/issues/98459) [BUG] Cowork (Windows, cloud session): mapped network drive attached via folder picker works with file tools but is never mounted into the sandbox shell — breaks NAS workflows before Oct 6 removal of local-only mode
- [#97822](https://github.com/anthropics/claude-code/issues/97822) [BUG] Cowork (Desktop, cloud session): model picker change is ignored while a turn is processing, and the picker display reverts to the default model while a different model is being served
- [#97524](https://github.com/anthropics/claude-code/issues/97524) [FEATURE] Local control interface for Claude Desktop Chat (model/effort, stop, open chat) for hardware controllers
- [#97329](https://github.com/anthropics/claude-code/issues/97329) [BUG] Cowork (macOS): session start hangs forever at "Preparing session…" on a long-lived VM — coworkd silent since boot, no timeout or error
- [#96773](https://github.com/anthropics/claude-code/issues/96773) [GitHub integration]
- [#96393](https://github.com/anthropics/claude-code/issues/96393) [BUG] Dispatch — "Session couldn't be created" persists after reinstall, WSL2 update, Docker closed, VM Platform + virtualization confirmed enabled
- [#96303](https://github.com/anthropics/claude-code/issues/96303) [BUG] [Claude Desktop / macOS / Cowork] File card "Open in" label shows Microsoft Word for .md, although the OS default (and the actual open) is Cursor
- [#95798](https://github.com/anthropics/claude-code/issues/95798) [BUG] Cowork composer draft is shared across projects and clearing one draft clears others
- [#95661](https://github.com/anthropics/claude-code/issues/95661) [BUG] Claude Desktop (Windows): Browser pane tools stopped working mid-session - calls routed to /mcp/servers/Claude%20Browser/ and rejected with 400 "server_uuid: Input should be a valid UUID"
- [#94848](https://github.com/anthropics/claude-code/issues/94848) [BUG] skillCreationEnabled not being enforced in the Desktop App

### OpenAI Codex (`openai/codex`)

**Stars:** 137,841 · **Open issues:** 30,060 · **Last push:** <1h ago

On December 10, 2026, several new alpha versions of Rust were released, with the latest being rust-v0.177.0-alpha.7. In terms of merged pull requests, notable updates include features that enhance user interaction, such as immediate thread renaming in the TUI (#66831) and support for uploaded skill mentions within Cloud TUI threads (#66826). Additionally, a fix was implemented for JSON-RPC response matching in app-server tests (#66830). A particularly concerning new issue emerged regarding thread operations failing with a specific error code on macOS (#66659), indicating potential disruptions for users on that platform.

#### 🚀 New Releases
- [rust-v0.177.0-alpha.7](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.7) 0.177.0-alpha.7
- [rust-v0.177.0-alpha.6](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.6) 0.177.0-alpha.6
- [rust-v0.177.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.5) 0.177.0-alpha.5
- [rust-v0.177.0-alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.4) 0.177.0-alpha.4
- [rust-v0.177.0-alpha.2.1](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.2.1) 0.177.0-alpha.2.1
- [rust-v0.177.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.3) 0.177.0-alpha.3
- [rust-v0.177.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.2) 0.177.0-alpha.2

#### ✅ Merged PRs
- [#66839](https://github.com/openai/codex/pull/66839) Suppress completion reports for standalone subagent compaction
- [#66831](https://github.com/openai/codex/pull/66831) Show thread renames immediately in the TUI
- [#66830](https://github.com/openai/codex/pull/66830) Fix JSON-RPC response matching in app-server tests
- [#66826](https://github.com/openai/codex/pull/66826) Support uploaded skill mentions in Cloud TUI threads
- [#66818](https://github.com/openai/codex/pull/66818) Let hosts disable app tool preapprovals
- [#66812](https://github.com/openai/codex/pull/66812) Expose MCP tool calls in app-server turn metadata
- [#66798](https://github.com/openai/codex/pull/66798) Expose thread item revisions for cache reuse across resume
- [#66796](https://github.com/openai/codex/pull/66796) Preserve Cloud plugin and connector mentions in the TUI
- [#66794](https://github.com/openai/codex/pull/66794) Add `g` and `G` navigation to the Agent Command Center
- [#66793](https://github.com/openai/codex/pull/66793) Fix PID file publication on Windows daemon startup
- [#66792](https://github.com/openai/codex/pull/66792) Reuse the first history batch across Agents Overview search edits
- [#66789](https://github.com/openai/codex/pull/66789) Preserve subagent and side-chat views across TUI thread switches
- [#66785](https://github.com/openai/codex/pull/66785) Defer inline images in app-server thread history lists
- [#66784](https://github.com/openai/codex/pull/66784) Honor configured read roots in Windows sandbox setup
- [#66783](https://github.com/openai/codex/pull/66783) Read usage and spend limits from managed gateways
- [#66782](https://github.com/openai/codex/pull/66782) Skip MCP startup notifications for ChatGPT mobile remote control
- [#66779](https://github.com/openai/codex/pull/66779) Clean up local stdio MCP descendants on Unix
- [#66775](https://github.com/openai/codex/pull/66775) Improve context token estimates for inline audio
- [#66774](https://github.com/openai/codex/pull/66774) Enable custom MCP status line providers by default
- [#66773](https://github.com/openai/codex/pull/66773) Version the TUI rendering contract for UI extensions
- [#66772](https://github.com/openai/codex/pull/66772) Warn about approaching monthly provider spend limits in the TUI
- [#66771](https://github.com/openai/codex/pull/66771) Attribute engine timing to sampling on the turn critical path
- [#66770](https://github.com/openai/codex/pull/66770) Trim tool completion payloads when parsing model context
- [#66766](https://github.com/openai/codex/pull/66766) Skip filesystem normalization for exact thread cwd matches
- [#66763](https://github.com/openai/codex/pull/66763) Share resolved TUI keymaps across the composer and editor
- [#66762](https://github.com/openai/codex/pull/66762) Hand off realtime voice between Codex terminals
- [#66761](https://github.com/openai/codex/pull/66761) Name Cloud threads from their first saved prompt
- [#66758](https://github.com/openai/codex/pull/66758) Expose file edits in app-server turn metadata
- [#66752](https://github.com/openai/codex/pull/66752) Show custom provider monthly spend in the TUI
- [#66753](https://github.com/openai/codex/pull/66753) Resolve image edit paths in the selected environment
- [#66750](https://github.com/openai/codex/pull/66750) Reuse executor config reads for HTTP MCP discovery
- [#66749](https://github.com/openai/codex/pull/66749) Enforce sandbox mode allowlists for root-write profiles
- [#66744](https://github.com/openai/codex/pull/66744) Discover Search MCP tools for the active model
- [#66743](https://github.com/openai/codex/pull/66743) Reduce filesystem work during skill discovery
- [#66742](https://github.com/openai/codex/pull/66742) Revalidate plugin recommendations after initial inventory sync
- [#66740](https://github.com/openai/codex/pull/66740) Add model catalog time budgets for root Persistent turns
- [#66738](https://github.com/openai/codex/pull/66738) Honor app-server policy for custom TUI status lines
- [#66737](https://github.com/openai/codex/pull/66737) Use the built-in status line in native Cloud sessions
- [#66736](https://github.com/openai/codex/pull/66736) Preserve native scrollback over SSH with VTE 0.76.0
- [#66735](https://github.com/openai/codex/pull/66735) Add a test-only credential file masker to the network proxy
- [#66734](https://github.com/openai/codex/pull/66734) Keep filesystem watch cleanup from delaying `SessionEnd` hooks
- [#66733](https://github.com/openai/codex/pull/66733) Harden sandbox write protections for workspace metadata
- [#66732](https://github.com/openai/codex/pull/66732) Pass turn and tool call IDs to the time provider
- [#66731](https://github.com/openai/codex/pull/66731) Cancel one-shot fuzzy file searches on client disconnect
- [#66725](https://github.com/openai/codex/pull/66725) Add opt-in workspace roots to hook inputs
- [#66724](https://github.com/openai/codex/pull/66724) Extract request preparation helpers and add prewarm test controls
- [#66723](https://github.com/openai/codex/pull/66723) Scope `command/exec` workspace writes to the selected project
- [#66721](https://github.com/openai/codex/pull/66721) Support Daybreak with command-authenticated model providers
- [#66714](https://github.com/openai/codex/pull/66714) Dismiss TUI getting-started tips after the first submission

#### 🐛 New Issues
- [#66659](https://github.com/openai/codex/issues/66659) [macOS][Dots] Local Codex project and thread operations fail with MCP -32000 `bug` `mcp` `app` `app-server` 💬12
- [#66662](https://github.com/openai/codex/issues/66662) Weekly Codex and Work usage reset unexpectedly postponed by almost 5 days `bug` `rate-limits` `app` 💬3
- [#66833](https://github.com/openai/codex/issues/66833) Selected model is at capacity. Please try a different model. `bug` `rate-limits` `app` 💬3
- [#66808](https://github.com/openai/codex/issues/66808) Guardian auto-review prewarm opens Responses WebSockets even when the provider sets supports_websockets = false `bug` `custom-model` `app` `connectivity` 💬3
- [#66825](https://github.com/openai/codex/issues/66825) This is not a cybersecurity request, but i am getting "This content cannot be shown" warning `bug` `CLI` `safety-check` 💬1
- [#66843](https://github.com/openai/codex/issues/66843) Show native Word review comments in the Codex DOCX preview `enhancement` `app` 💬1
- [#66842](https://github.com/openai/codex/issues/66842) Windows: `app-server daemon update` fails when ~/.codex is a symlink ("too many symbolic link levels") `bug` `windows-os` `CLI` `app-server` 💬1
- [#66642](https://github.com/openai/codex/issues/66642) Paginated history: lineage walk never read-repairs state DB for fork ancestors, so turns/list re-scans the sessions tree once per turn `bug` `CLI` `app-server` `performance` 💬1
- [#66838](https://github.com/openai/codex/issues/66838) Windows desktop: thread creation and Stop stall during sandbox setup bursts `bug` `windows-os` `sandbox` `app` 💬1
- [#66836](https://github.com/openai/codex/issues/66836) [Windows] Chrome/Browser control unavailable – bundled marketplace.json missing (Store install on non-C: drive) `bug` `windows-os` `app` `skills` 💬1
- [#66832](https://github.com/openai/codex/issues/66832) [ChatGPT web] A long-running chat stops applying a recently confirmed workflow `bug` `model-behavior` `context` 💬1
- [#66829](https://github.com/openai/codex/issues/66829) [macOS] Ignored dependency and build folders stall automatic worktree cleanup `bug` `app` `session` 💬1
- [#66827](https://github.com/openai/codex/issues/66827) macOS CLI: @Browser access host unavailable while desktop browser works `bug` `CLI` `browser` 💬1
- [#66822](https://github.com/openai/codex/issues/66822) Windows: stale daemon PID reused by svchost blocks startup with Access denied on 0.175.0 `bug` `windows-os` `CLI` `app-server` 💬1
- [#66823](https://github.com/openai/codex/issues/66823) Windows Codex and Work Stuck on Thinking — Local Work Executor Exited (Code 1) and Responses Not Delivered `bug` `windows-os` `app` `connectivity` 💬1
- [#66844](https://github.com/openai/codex/issues/66844) [Windows Desktop] Codex exits with 0xE0000008 during localhost in-app browser testing `bug` `windows-os` `app` `browser`
- [#66841](https://github.com/openai/codex/issues/66841) Independent sidebar expand/collapse state for ChatGPT and Codex modes `enhancement` `windows-os` `app`
- [#66840](https://github.com/openai/codex/issues/66840) Cannot add credits `bug` `app`
- [#66837](https://github.com/openai/codex/issues/66837) Codex desktop: Connected plugin MCP server has no Disconnect or Switch account action in Settings `enhancement` `auth` `mcp` `app`
- [#66835](https://github.com/openai/codex/issues/66835) Codex Desktop MCP discovery rejects identical protocol versions; direct server/discover and tools/list succeed `bug` `mcp` `app`
- [#66834](https://github.com/openai/codex/issues/66834) [macOS][zh-CN] Codex profile menu usage details briefly revert to English after refresh `bug` `rate-limits` `app`
- [#66828](https://github.com/openai/codex/issues/66828) [Codex App] Cold start before proxy/network is ready locks into legacy UI (codex-app-octane-shell fallback) and requires restart `bug` `windows-os` `app` `connectivity`
- [#66824](https://github.com/openai/codex/issues/66824) VS Code on Windows: Codex reported blank output for a query with two recorded rows `bug` `model-behavior` `windows-os` `extension`

#### 🔒 Closed Issues
- [#63813](https://github.com/openai/codex/issues/63813) macOS: saving a local project appears to add an extra ChatGPT directory level, leaving its original sidebar path unusable
- [#66822](https://github.com/openai/codex/issues/66822) Windows: stale daemon PID reused by svchost blocks startup with Access denied on 0.175.0

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,859 · **Open issues:** 820 · **Last push:** 9h ago

On December 10, 2026, Gemini CLI saw the release of version v0.75.0-nightly.20261210.g35ffa2f5c, which included updates such as the version bump to v0.75.0-nightly.20261208.g47337ee16 and new changelogs for v0.73.0 and v0.74.0-preview.0. Significant merged pull requests included fixes for the GoogleCredentialProvider to enforce HTTPS and the addition of warnings for unsupported SessionStart compact matchers during migration. Notably, no new issues were reported in the last 24 hours, indicating a stable day for the project.

#### 🚀 New Releases
- [v0.75.0-nightly.20261210.g35ffa2f5c](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-nightly.20261210.g35ffa2f5c) Release v0.75.0-nightly.20261210.g35ffa2f5c

#### ✅ Merged PRs
- [#30711](https://github.com/google-gemini/gemini-cli/pull/30711) fix(core,cli): require HTTPS in GoogleCredentialProvider and exclude proxy/TLS env vars from workspace .env loading
- [#30713](https://github.com/google-gemini/gemini-cli/pull/30713) fix(cli): warn on unsupported SessionStart compact matcher in migrate
- [#30694](https://github.com/google-gemini/gemini-cli/pull/30694) Changelog for v0.73.0
- [#30693](https://github.com/google-gemini/gemini-cli/pull/30693) Changelog for v0.74.0-preview.0
- [#30695](https://github.com/google-gemini/gemini-cli/pull/30695) chore(release): bump version to 0.75.0-nightly.20261208.g47337ee16

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,555 · **Open issues:** 2,205 · **Last push:** 6h ago

On December 10, 2026, GitHub Copilot CLI released version 1.0.125-1, introducing the `copilot sessions list` command for easier session management and enhanced filesystem options for user-level rules in the `/sandbox` directory. The previous version, 1.0.125-0, improved user interaction by allowing inline feedback questions when switching from Copilot Fusion and provided insights into sandbox configurations per operating system. Notably, several new issues were reported, including #5721, which addresses problems with plugins from a user marketplace not updating at session start, and #5718, concerning a failure of `protoc.exe` to launch on Windows due to an "Illegal System DLL Relocation." Overall, today's updates and issues highlight ongoing improvements in usability and escalating user concerns with platform-specific functionality.

#### 🚀 New Releases
- [v1.0.125-1](https://github.com/github/copilot-cli/releases/tag/v1.0.125-1) 1.0.125-1
- [v1.0.125-0](https://github.com/github/copilot-cli/releases/tag/v1.0.125-0) 1.0.125-0
- [v1.0.124](https://github.com/github/copilot-cli/releases/tag/v1.0.124) 1.0.124

#### 🐛 New Issues
- [#5721](https://github.com/github/copilot-cli/issues/5721) Plugins from a user marketplace with autoUpdate: true are never updated at session start `area:plugins` 💬1
- [#5718](https://github.com/github/copilot-cli/issues/5718) Windows sandbox: protoc.exe fails to start with “Illegal System DLL Relocation” `area:permissions` `area:platform-windows` 💬3
- [#5724](https://github.com/github/copilot-cli/issues/5724) Windows: every launch of pwsh.exe fails with os error 1223 after ~20 s (hooks and shell tool), while git.exe and gh.exe launch fine `triage` 💬1
- [#5723](https://github.com/github/copilot-cli/issues/5723) blacked yes selections for given user approval to run codes. `triage`
- [#5722](https://github.com/github/copilot-cli/issues/5722) Output token reservation 4194304 leaves no room in the 4194304-token context window `triage`
- [#5720](https://github.com/github/copilot-cli/issues/5720) [macOS] Sync bash commands stay "running" after the process exits, stalling every step until stop_bash `area:tools`
- [#5719](https://github.com/github/copilot-cli/issues/5719) Telemetry batches are dropped (not retried) on transient upload failures, losing blocks of session events `area:networking`
- [#5717](https://github.com/github/copilot-cli/issues/5717) Windows: WorkIQ MCP sign-in hangs in Copilot app and CLI (OneAuth Code 2001 'The resource is forbidden', no PRT device) `area:platform-windows` `area:mcp`

#### 🔒 Closed Issues
- [#4203](https://github.com/github/copilot-cli/issues/4203) Remote MCP (OAuth): expired access token forces interactive re-auth instead of silent refresh_token grant
- [#4374](https://github.com/github/copilot-cli/issues/4374) /mcp search fails with 400 Bad Request in every repo with a non-GitHub (Azure DevOps) git remote
- [#5155](https://github.com/github/copilot-cli/issues/5155) Cloud agent: "Registry only" MCP policy blocks all repo-configured MCP servers — proxy-bridged configs can't be fingerprinted ("unable to compute fingerprint from local configuration")
- [#5637](https://github.com/github/copilot-cli/issues/5637) Support the Program Resume Protocol (OSC 7577) so terminals can restore conversations after a restart
- [#4999](https://github.com/github/copilot-cli/issues/4999) Cannot search enterprise MCP registry, shows only public catalog results
- [#5677](https://github.com/github/copilot-cli/issues/5677) Azure BYOK: Chat Completions sends unsupported max_tokens for GPT-5.1, Sol 6.1; Responses works (1.0.105, 1.0.120)
- [#5663](https://github.com/github/copilot-cli/issues/5663) Copying text removes spaces at the beginning of lines
- [#5649](https://github.com/github/copilot-cli/issues/5649) Let plugin hook progress messages keep terminal colors (opt-in, SGR only)
- [#5635](https://github.com/github/copilot-cli/issues/5635) Allow approving a user extension's launch for all directories
- [#5647](https://github.com/github/copilot-cli/issues/5647) Gemini 4 Neon: `/chat/completions` drops assistant `content` whenever `tool_calls` is present

### OpenCode (`anomalyco/opencode`)

**Stars:** 232,186 · **Open issues:** 4,267 · **Last push:** <1h ago

On December 10, 2026, OpenCode released version cli-rs-v0.1.0-preview.5, a new terminal client written in Rust that is currently available as a preview for Linux x64, featuring the same functionality as the existing TUI. Additionally, version v2.5.1 introduced a faster desktop tab strip, allowing windows with many open tabs to remain responsive, and model pickers that now sync with changes made in other clients. Among the merged pull requests, significant updates include features like showing Go next steps and enhancements to user interface dialogs for better visibility in Firefox. Notably, a new issue was raised regarding the inability to log into OpenCode via the Go web interface, marked as a hot topic among users.

#### 🚀 New Releases
- [cli-rs-v0.1.0-preview.5](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.5) opencode-native 0.1.0-preview.5
- [v2.5.1](https://github.com/anomalyco/opencode/releases/tag/v2.5.1) v2.5.1
- [cli-rs-v0.1.0-preview.4](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.4) opencode-native 0.1.0-preview.4

#### ✅ Merged PRs
- [#69635](https://github.com/anomalyco/opencode/pull/69635) feat(cli-rs): name Go Plus in Go notices
- [#69639](https://github.com/anomalyco/opencode/pull/69639) fix(ui): keep dialogs visible on hover in Firefox
- [#69633](https://github.com/anomalyco/opencode/pull/69633) docs(console): add Nano Banana 3
- [#69630](https://github.com/anomalyco/opencode/pull/69630) feat(cli-rs): show Go refusal notices
- [#69629](https://github.com/anomalyco/opencode/pull/69629) fix(app): name Go Plus in Go notices
- [#69626](https://github.com/anomalyco/opencode/pull/69626) fix(app): show Go's empty balance notice in the timeline
- [#69623](https://github.com/anomalyco/opencode/pull/69623) fix(core): drop LiteLLM models after signing out
- [#69619](https://github.com/anomalyco/opencode/pull/69619) feat(app): ship Go notices
- [#69617](https://github.com/anomalyco/opencode/pull/69617) fix(core): don't tell the model it left an agent that is still selected
- [#69590](https://github.com/anomalyco/opencode/pull/69590) fix(app): align Go limit notice actions and title
- [#68523](https://github.com/anomalyco/opencode/pull/68523) feat(tui): show Go next steps
- [#69530](https://github.com/anomalyco/opencode/pull/69530) fix(process-daemon): free the pipes and threads of exited pipe commands
- [#69455](https://github.com/anomalyco/opencode/pull/69455) fix(core): don't snapshot a home or root folder that is a Git worktree
- [#69569](https://github.com/anomalyco/opencode/pull/69569) feat(core): upgrade project icon discovery and composer output
- [#68471](https://github.com/anomalyco/opencode/pull/68471) fix(core): let a stuck automation run block only its own automation

#### 🐛 New Issues
- [#69612](https://github.com/anomalyco/opencode/issues/69612) opencode go网页登陆不了 `pending close` `triaging` `type/support` `area/auth` 💬5
- [#69566](https://github.com/anomalyco/opencode/issues/69566) No language-following: replies drift to English / mix languages despite explicit language rules in AGENTS.md (local quantized models) `pending close` `triaging` `type/feature` `area/model-behavior` 💬5
- [#69641](https://github.com/anomalyco/opencode/issues/69641) Nix flake x86_64-linux node_modules hash is stale `reproduced` `type/bug` `area/install-upgrade` `version/v2` 💬4
- [#69620](https://github.com/anomalyco/opencode/issues/69620) Issue where a model is automatically selected even though it was set to disabled, despite no manual change of the model. `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬4
- [#69605](https://github.com/anomalyco/opencode/issues/69605) mcp: Samokat OAuth refresh fails when OpenCode sends scope `type/bug` `status/repro-simulated` `area/mcp` `version/v2` 💬3
- [#69637](https://github.com/anomalyco/opencode/issues/69637) tui: h/j/k/l type into "Type your own answer" instead of navigating in question dialog `type/bug` `status/repro-simulated` `area/tui` `version/v2` 💬2
- [#69622](https://github.com/anomalyco/opencode/issues/69622) litellm: discovered models stay listed after signing out of the provider's identity `status/repro-simulated` 💬2
- [#69644](https://github.com/anomalyco/opencode/issues/69644) [Bug] ChatGPT OAuth: Luna/Terra titles fail with unsupported temperature `type/bug` `area/providers` `version/v1` `platform/windows` 💬1
- [#69642](https://github.com/anomalyco/opencode/issues/69642) Nix flake: v2.5.1 x86_64-linux node_modules hash mismatch `type/bug` `area/install-upgrade` `version/v2` `platform/linux` 💬1
- [#69638](https://github.com/anomalyco/opencode/issues/69638) [FEATURE]: Filter for free models across all connected providers and sort models by characteristics/ranks `type/feature` `area/providers` `version/v2` 💬1
- [#69634](https://github.com/anomalyco/opencode/issues/69634) compaction: "Nothing to compact yet" hard-aborts the turn and livelocks the session when the input limit is close to the compaction buffer `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬1
- [#69628](https://github.com/anomalyco/opencode/issues/69628) Go Plus refusals and limits read as "OpenCode Go" in Desktop and the TUI 💬1
- [#69625](https://github.com/anomalyco/opencode/issues/69625) desktop: Go empty-balance refusal (402) shows a red error instead of the Go notice `status/repro-simulated` 💬1
- [#69631](https://github.com/anomalyco/opencode/issues/69631) [Desktop / Windows] Regression in v2.5.1: setting shell to wsl.exe fails with "Invalid command line argument: -c" `type/feature` `area/core` `version/v2` `platform/windows` 💬1

#### 🔒 Closed Issues
- [#63156](https://github.com/anomalyco/opencode/issues/63156) WEB: Unable to focus on any modal in Firefox Zen browser
- [#69315](https://github.com/anomalyco/opencode/issues/69315) cli: pair --remote fails with OpenTunnel "storage unavailable" (2026-12-09, Europe)
- [#68022](https://github.com/anomalyco/opencode/issues/68022) [FEATURE]: Agent dock — persistent bot list in Desktop/Web (avatars, per-agent memory, multi-agent channels)
- [#63484](https://github.com/anomalyco/opencode/issues/63484) feat: add self-hosted relay for remote device sharing
- [#65538](https://github.com/anomalyco/opencode/issues/65538) [FEATURE]: Stable short anchors for questions and answers in sessions
- [#69612](https://github.com/anomalyco/opencode/issues/69612) opencode go网页登陆不了
- [#69566](https://github.com/anomalyco/opencode/issues/69566) No language-following: replies drift to English / mix languages despite explicit language rules in AGENTS.md (local quantized models)
- [#65977](https://github.com/anomalyco/opencode/issues/65977) [FEATURE]: desktop: an IDE-grade project tree, worktree manager and git history — modelled on IntelliJ Community
- [#63906](https://github.com/anomalyco/opencode/issues/63906) [FEATURE]: Integrate SparseRead by default
- [#60762](https://github.com/anomalyco/opencode/issues/60762) [FEATURE]:Proposal for an Android version of opencode — via a lightweight Linux terminal wrapper
- [#53664](https://github.com/anomalyco/opencode/issues/53664) [FEATURE]: Follow Android system dark/light mode on Termux (system theme ignores OS day/night)
- [#67001](https://github.com/anomalyco/opencode/issues/67001) Add an option to permanently disable "Control your browser" popup
- [#63557](https://github.com/anomalyco/opencode/issues/63557) [FEATURE]: Built-in /simplify command (review diff for reuse, complexity, efficiency, altitude, tests)
- [#64198](https://github.com/anomalyco/opencode/issues/64198) [qol] something equivalent to ultrathink
- [#64252](https://github.com/anomalyco/opencode/issues/64252) [FEATURE]: Give subagents access to a (headless) browser
- [#64327](https://github.com/anomalyco/opencode/issues/64327) [FEATURE]: Add: Notebook/Scratchpad to hold parts of prompts and agent outputs
- [#65482](https://github.com/anomalyco/opencode/issues/65482) [FEATURE]: Search external coding-agent transcript sources
- [#65485](https://github.com/anomalyco/opencode/issues/65485) [FEATURE]: Managed skill installation receipts, pins and rollback
- [#57029](https://github.com/anomalyco/opencode/issues/57029) acp: Xcode elicitation form hangs the client on Send
- [#46241](https://github.com/anomalyco/opencode/issues/46241) [FEATURE]: Support project-scope agent-agnostic MCP configuration at `.agents/mcp/servers.json`
- [#63552](https://github.com/anomalyco/opencode/issues/63552) [FEATURE]: Generic read-verb rules cannot cover program-prefixed commands
- [#64257](https://github.com/anomalyco/opencode/issues/64257) [FEATURE]: More browser tool tools
- [#64282](https://github.com/anomalyco/opencode/issues/64282) sessions: no migration or warning when the effective data directory changes
- [#65479](https://github.com/anomalyco/opencode/issues/65479) [FEATURE]: View server-rendered browser tabs remotely
- [#65484](https://github.com/anomalyco/opencode/issues/65484) [FEATURE]: Carry reviewed changes through commit and PR checks
- [#66086](https://github.com/anomalyco/opencode/issues/66086) [FEATURE]: translate pages opened in the built-in browser pane
- [#68365](https://github.com/anomalyco/opencode/issues/68365) [FEATURE]: Host-owned private operations on a captured managed MCP connection
- [#69145](https://github.com/anomalyco/opencode/issues/69145) [FEATURE]: Register each machine once, and keep its sessions on that machine
- [#69622](https://github.com/anomalyco/opencode/issues/69622) litellm: discovered models stay listed after signing out of the provider's identity
- [#67266](https://github.com/anomalyco/opencode/issues/67266) desktop: move Settings button to bottom-right, under the sidebar menu
- [#66079](https://github.com/anomalyco/opencode/issues/66079) desktop: app-version.v1 in drafts.sqlite is never refreshed — reports 1.19.4 while running 2.3.2
- [#65125](https://github.com/anomalyco/opencode/issues/65125) 项目与任务的显示
- [#69644](https://github.com/anomalyco/opencode/issues/69644) [Bug] ChatGPT OAuth: Luna/Terra titles fail with unsupported temperature
- [#69642](https://github.com/anomalyco/opencode/issues/69642) Nix flake: v2.5.1 x86_64-linux node_modules hash mismatch
- [#69628](https://github.com/anomalyco/opencode/issues/69628) Go Plus refusals and limits read as "OpenCode Go" in Desktop and the TUI
- [#69625](https://github.com/anomalyco/opencode/issues/69625) desktop: Go empty-balance refusal (402) shows a red error instead of the Go notice

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,265 · **Open issues:** 2,637 · **Last push:** <1h ago

On December 10, 2026, Qwen Code released version 0.29.8, introducing key enhancements such as showing unresolved review thread counts and merge readiness directly in web shell PR badges, and implementing performance improvements like failure backoff and cross-workspace deduplication for PR watch views. Additionally, version 0.29.7-nightly brought various fixes and optimizations, including hardening catalog sidecar retries and reducing external Shell round-trip times. Merged contributions included a performance enhancement to keep the journal JSON walk free of named closures. Among the newly reported issues, a notable proposal (#19734) aims to minimize CPU usage on the Hosted Harness while streaming model outputs, reflecting ongoing efforts to improve efficiency in resource management.

#### 🚀 New Releases
- [v0.29.8](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.8) Release v0.29.8
- [v0.29.7-nightly.20261209.76d8fe5d](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.7-nightly.20261209.76d8fe5d) Release v0.29.7-nightly.20261209.76d8fe5d
- [sdk-typescript-v0.1.49](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.49) SDK TypeScript Release v0.1.49

#### ✅ Merged PRs
- [#19821](https://github.com/QwenLM/qwen-code/pull/19821) perf(core): keep the journal JSON walk free of named closures

#### 🐛 New Issues
- [#19734](https://github.com/QwenLM/qwen-code/issues/19734) proposal(serve): cut Hosted Harness main-thread CPU while streaming model output `priority/P2` `type/feature-request` `category/performance` `scope/latency` 💬6
- [#19733](https://github.com/QwenLM/qwen-code/issues/19733) proposal(managed-agent): cut MySQL and Java CPU per resident Hosted Turn `priority/P2` `type/feature-request` `category/performance` `scope/latency` 💬6
- [#19793](https://github.com/QwenLM/qwen-code/issues/19793) bug(web-shell): the Workflow mode switch can stay "Syncing" after going back to a session on the event-bus kernel `type/bug` `category/ui` `scope/web-shell` 💬3
- [#19732](https://github.com/QwenLM/qwen-code/issues/19732) proposal(serve): sustain 4 cold Hosted Turns/s on one Harness `status/in-progress` `priority/P2` `type/feature-request` `category/performance` 💬3
- [#19765](https://github.com/QwenLM/qwen-code/issues/19765) deflake: packages/web-shell/client/e2e/web-shell.session-overview.spec.ts › sorting during rename › sorting during rename preserves keyboard navigation with 11 sessions `category/development` `scope/testing` `status/ready-for-agent` `autofix/skip` 💬3
- [#19716](https://github.com/QwenLM/qwen-code/issues/19716) follow-up: three remaining prototype-key reads in Harness AskUserDialog (model-supplied question text) `priority/P3` `type/bug` `category/security` 💬3
- [#19819](https://github.com/QwenLM/qwen-code/issues/19819) feat(managed-agent): add first-class deliverable artifacts, turn-scoped tool context injection, and input resource_link `type/feature-request` `category/core` `scope/mcp` `need-discussion` 💬2
- [#19828](https://github.com/QwenLM/qwen-code/issues/19828) perf(cli,mcp): share one pooled bundled generated-ui server across worktree sessions `type/feature-request` `category/performance` `scope/mcp` `scope/memory-usage` 💬2
- [#19829](https://github.com/QwenLM/qwen-code/issues/19829) perf(core): accelerate GlobTool with native file walking to eliminate main-thread stalls `priority/P2` `type/feature-request` `category/tools` `category/performance` 💬2
- [#19823](https://github.com/QwenLM/qwen-code/issues/19823) fix(runtime-broker): include capture=null in external-workspace v3 not_started refusal `priority/P3` `type/bug` `managed-agent-server` 💬2
- [#19805](https://github.com/QwenLM/qwen-code/issues/19805) bug(runtime-broker): SharedDispatchWait omits capture=null on deferred_v3 not_started results, trapping Hosted Harness in recovery_blocked `priority/P1` `type/bug` `category/core` `scope/core` 💬2
- [#19809](https://github.com/QwenLM/qwen-code/issues/19809) Nested .gitignore files saved with a UTF-8 BOM lose their first rule in file discovery `priority/P2` `type/bug` `category/core` `scope/file-operations` 💬2
- [#19751](https://github.com/QwenLM/qwen-code/issues/19751) perf(core): accelerate prompt-time incremental prefix verification with parallel chunk-root digest `priority/P2` `type/feature-request` `category/performance` `scope/latency` 💬2
- [#19755](https://github.com/QwenLM/qwen-code/issues/19755) perf(serve,acp-bridge): retain recently detached sessions briefly to avoid repeated 1.3-3.9s cold reloads on session switching `priority/P2` `type/feature-request` `category/performance` `scope/session-management` 💬2
- [#19756](https://github.com/QwenLM/qwen-code/issues/19756) bug(channels,serve): channel worker (pr-verify) exhausts restart budget after 45s heartbeat timeouts while emitting continuous group_not_allowlisted preflight rejections `priority/P1` `type/bug` `category/cli` `daemon` 💬2
- [#19771](https://github.com/QwenLM/qwen-code/issues/19771) feat(web-shell): support defaulting the mobile touch composer to collapsed on populated sessions `priority/P3` `type/feature-request` `category/ui` `scope/web-shell` 💬2
- [#19752](https://github.com/QwenLM/qwen-code/issues/19752) bug(core,serve): reading session sources parses the entire transcript JSONL in the ACP child, causing 3-6s stalls, 503 errors, and heavy GC `priority/P2` `type/bug` `category/core` `category/performance` 💬2
- [#19750](https://github.com/QwenLM/qwen-code/issues/19750) perf(web-shell,sdk): batch RecentSessions polling via /sessions/catalog and enable client ETag/304 reuse `type/feature-request` `category/performance` `status/ready-for-agent` `scope/web-shell` 💬2
- [#19754](https://github.com/QwenLM/qwen-code/issues/19754) perf(serve): extend autofix-pr watches cache TTL beyond the 60s poll cadence and avoid per-poll all-worktree stat fan-out `priority/P2` `type/feature-request` `category/performance` `type/enhancement` 💬2
- [#19745](https://github.com/QwenLM/qwen-code/issues/19745) Main CI failed: Qwen Code CI — scripts/tests/verify-pr-bwrap-host.test.js > … > builds a deterministic minimal-tmpfs launch plan and refuses… (+1 more) `status/needs-triage` `type/bug` 💬1
- [#19717](https://github.com/QwenLM/qwen-code/issues/19717) daemon status: name the real cause when the native session-scan helper is unavailable `bug`
- [#19718](https://github.com/QwenLM/qwen-code/issues/19718) test(core): make prompt-time scanner's native-parity skip loud instead of silently green (S6 from #19623) `type/bug`

#### 🔒 Closed Issues
- [#19684](https://github.com/QwenLM/qwen-code/issues/19684) Main CI failed: E2E Tests — interactive/tui-checkpoint-restore.test.ts > H11a real model edit creates, hot-restores and cold-resumes its … (+1 more)
- [#17734](https://github.com/QwenLM/qwen-code/issues/17734) Main CI failed: Managed Agent loop verification — no test identified (latest: 2026-12-10)
- [#16046](https://github.com/QwenLM/qwen-code/issues/16046) Main CI failed: E2E Tests — interactive/tui-foreground-shell.test.ts > promotes a live foreground shell and exposes its real task lifetime
- [#14957](https://github.com/QwenLM/qwen-code/issues/14957) Main CI failed: E2E Tests — no test identified (latest: 2026-12-10)
- [#19680](https://github.com/QwenLM/qwen-code/issues/19680) Main CI failed: E2E Tests — interactive/mods-band-claude-332.test.ts > A Claude Code 2.1.332 Mod in the ink terminal (+2 more)
- [#19658](https://github.com/QwenLM/qwen-code/issues/19658) qwen serve: Persist creation source for workspace sub-sessions
- [#19716](https://github.com/QwenLM/qwen-code/issues/19716) follow-up: three remaining prototype-key reads in Harness AskUserDialog (model-supplied question text)
- [#19549](https://github.com/QwenLM/qwen-code/issues/19549) feat(managed-agent): support user-initiated shell command (!cmd) in Managed sessions
- [#19805](https://github.com/QwenLM/qwen-code/issues/19805) bug(runtime-broker): SharedDispatchWait omits capture=null on deferred_v3 not_started results, trapping Hosted Harness in recovery_blocked
- [#19751](https://github.com/QwenLM/qwen-code/issues/19751) perf(core): accelerate prompt-time incremental prefix verification with parallel chunk-root digest
- [#19756](https://github.com/QwenLM/qwen-code/issues/19756) bug(channels,serve): channel worker (pr-verify) exhausts restart budget after 45s heartbeat timeouts while emitting continuous group_not_allowlisted preflight rejections
- [#19752](https://github.com/QwenLM/qwen-code/issues/19752) bug(core,serve): reading session sources parses the entire transcript JSONL in the ACP child, causing 3-6s stalls, 503 errors, and heavy GC
- [#19534](https://github.com/QwenLM/qwen-code/issues/19534) Add session recency timestamps and stable recent-session sorting
- [#19745](https://github.com/QwenLM/qwen-code/issues/19745) Main CI failed: Qwen Code CI — scripts/tests/verify-pr-bwrap-host.test.js > … > builds a deterministic minimal-tmpfs launch plan and refuses… (+1 more)
- [#19718](https://github.com/QwenLM/qwen-code/issues/19718) test(core): make prompt-time scanner's native-parity skip loud instead of silently green (S6 from #19623)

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

**Stars:** 395,951 · **Open issues:** 10,329 · **Last push:** <1h ago

On December 10, 2026, OpenClaw released version v2026.12.9-beta.2, which introduced significant improvements including ensuring that unpushed commits are retained during Git reinstalls, restoring previous package versions if a new Gateway fails to start, and preserving backups of committed Codex states along with their thread histories. Notable merged pull requests included a fix allowing users to retry failed dashboard gallery reads and enhancements for managing model reordering within providers. Additionally, a hot new issue was raised regarding the configuration and preview of model catalogs by role or person, indicating ongoing interest in role-based personalization features. These updates collectively highlight OpenClaw's commitment to improving user experience and functionality within its ecosystem.

#### 🚀 New Releases
- [v2026.12.9-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.9-beta.2) openclaw 2026.12.9-beta.2
- [v2026.12.7](https://github.com/openclaw/openclaw/releases/tag/v2026.12.7) openclaw 2026.12.7

#### ✅ Merged PRs
- [#216727](https://github.com/openclaw/openclaw/pull/216727) fix: let users retry a failed dashboard gallery read
- [#217537](https://github.com/openclaw/openclaw/pull/217537) fix(google): recover plan auth and temporary request failures
- [#217581](https://github.com/openclaw/openclaw/pull/217581) fix(ai): release OpenAI continuation comparison copies
- [#217086](https://github.com/openclaw/openclaw/pull/217086) feat: let users reorder models within each provider
- [#215077](https://github.com/openclaw/openclaw/pull/215077) fix(ui): stop polling progress cards after a rejected read
- [#216916](https://github.com/openclaw/openclaw/pull/216916) fix: let readers retry a failed Changes read in Chat
- [#217536](https://github.com/openclaw/openclaw/pull/217536) fix(claude-cli): keep native WebSearch when a credential would auto-detect a search provider
- [#217514](https://github.com/openclaw/openclaw/pull/217514) perf(sessions): skip unused byte counts during cold cleanup
- [#217529](https://github.com/openclaw/openclaw/pull/217529) fix(ai): replay Chat Completions reasoning_opaque so Copilot Gemini keeps its thought state
- [#217526](https://github.com/openclaw/openclaw/pull/217526) feat(agents): accept bounded provider retry schedules
- [#217520](https://github.com/openclaw/openclaw/pull/217520) fix(media): don't resend generated media the message tool already delivered
- [#217494](https://github.com/openclaw/openclaw/pull/217494) fix(google): distinguish Ultra plan refusals from spent allowance
- [#217512](https://github.com/openclaw/openclaw/pull/217512) fix(auth): live Gateway auth reads, profile-id API-key updates, and 401 provenance
- [#217532](https://github.com/openclaw/openclaw/pull/217532) fix: show compact model names in Control UI proof fixtures
- [#217517](https://github.com/openclaw/openclaw/pull/217517) fix: resume sandboxed worktrees after child completion
- [#217329](https://github.com/openclaw/openclaw/pull/217329) fix(ui): keep the chat reading position still with one owner
- [#217533](https://github.com/openclaw/openclaw/pull/217533) fix(exec): stop parsing sqlite3 targets in gateway exec
- [#216959](https://github.com/openclaw/openclaw/pull/216959) fix(usage): keep the usage tables current and read the overview from them
- [#216889](https://github.com/openclaw/openclaw/pull/216889) fix: keep Agent Files actions aligned when a file path wraps
- [#217217](https://github.com/openclaw/openclaw/pull/217217) fix(ios): keep sessions visible when returning to a Gateway
- [#217486](https://github.com/openclaw/openclaw/pull/217486) improve: start replies faster in long compacted sessions
- [#217275](https://github.com/openclaw/openclaw/pull/217275) fix(ios): keep your place when a chat photo loads
- [#217234](https://github.com/openclaw/openclaw/pull/217234) fix: keep incoming photos from moving the chat as they load
- [#216929](https://github.com/openclaw/openclaw/pull/216929) fix: keep keyboard focus on Retry after a Settings save fails
- [#217421](https://github.com/openclaw/openclaw/pull/217421) fix: keep Control UI release CSS within its fixed budget
- [#217511](https://github.com/openclaw/openclaw/pull/217511) refactor: consolidate request-scoped session readiness
- [#217250](https://github.com/openclaw/openclaw/pull/217250) chore(ui): stabilize mobile Chat Stop confirmation tests
- [#217496](https://github.com/openclaw/openclaw/pull/217496) fix: collect health samples in Docker smoke checks
- [#217483](https://github.com/openclaw/openclaw/pull/217483) fix: stop counting skipped Advisor reviews as queue failures
- [#217509](https://github.com/openclaw/openclaw/pull/217509) fix(google): use API keys for memory and audio/video understanding
- [#217499](https://github.com/openclaw/openclaw/pull/217499) fix: let Docker live model tests start from clean source
- [#216919](https://github.com/openclaw/openclaw/pull/216919) fix: keep keyboard recovery on the intended Agent Files action
- [#217435](https://github.com/openclaw/openclaw/pull/217435) fix: return a nested worker's answer when it resumes after its parent turn
- [#217487](https://github.com/openclaw/openclaw/pull/217487) fix(agents): clamp embedded thinking to the route's supported level on every run
- [#217497](https://github.com/openclaw/openclaw/pull/217497) fix(google): use Flash-Lite for titles and summaries
- [#216752](https://github.com/openclaw/openclaw/pull/216752) fix: prevent duplicate Manual RPC calls in Debug
- [#216886](https://github.com/openclaw/openclaw/pull/216886) fix: reach the last pull request check in Chat Details
- [#217440](https://github.com/openclaw/openclaw/pull/217440) fix(plugins): keep reload recovery links as junctions on Windows
- [#217485](https://github.com/openclaw/openclaw/pull/217485) fix: keep the Sessions sidebar responsive during unrelated storage waits
- [#217444](https://github.com/openclaw/openclaw/pull/217444) fix: trim 427 obsolete published updater aliases
- [#216883](https://github.com/openclaw/openclaw/pull/216883) fix(cron): fence pre-edit catch-up when a cron condition script changes
- [#217480](https://github.com/openclaw/openclaw/pull/217480) fix: test ACP approval with an explicit ask policy
- [#217437](https://github.com/openclaw/openclaw/pull/217437) test: drop the obsolete plugin cohort rollback scenario
- [#217431](https://github.com/openclaw/openclaw/pull/217431) fix: apply session limits to MCP App actions
- [#216773](https://github.com/openclaw/openclaw/pull/216773) fix: keep closed portal notices readable with long titles
- [#217452](https://github.com/openclaw/openclaw/pull/217452) fix: test the rendered Code Mode middleware output
- [#216719](https://github.com/openclaw/openclaw/pull/216719) fix: stop scheduled commands when the Linux Gateway dies
- [#217445](https://github.com/openclaw/openclaw/pull/217445) fix: keep Teams files waiting for Allow for 7 days and across restarts
- [#216811](https://github.com/openclaw/openclaw/pull/216811) fix(ui): keep one manual update check in flight
- [#217434](https://github.com/openclaw/openclaw/pull/217434) fix(gateway): record startup restart-resume outcomes
- [#217397](https://github.com/openclaw/openclaw/pull/217397) fix(ios): keep recent chats visible when opening a family
- [#217104](https://github.com/openclaw/openclaw/pull/217104) fix: wait for Linux Gateway readiness during installer verification
- [#216973](https://github.com/openclaw/openclaw/pull/216973) fix: finish Windows Gateway restart when the supervisor exits
- [#217053](https://github.com/openclaw/openclaw/pull/217053) fix: keep Rebuild focused during cloud inventory refresh
- [#217379](https://github.com/openclaw/openclaw/pull/217379) fix(state): record the migrating build as the state database writer
- [#217378](https://github.com/openclaw/openclaw/pull/217378) fix(state): name the agent database when its upgrade migration fails
- [#217377](https://github.com/openclaw/openclaw/pull/217377) fix(update): remap every recorded device when repair restores plugin cohort config
- [#216757](https://github.com/openclaw/openclaw/pull/216757) fix: align mobile Portal names with their origin
- [#217294](https://github.com/openclaw/openclaw/pull/217294) chore(release): close out 2026.12.7 on main
- [#214306](https://github.com/openclaw/openclaw/pull/214306) fix(gateway): strengthen newly generated TLS certificates
- [#217152](https://github.com/openclaw/openclaw/pull/217152) fix: return keyboard focus after leaving Changes in Chat
- [#214120](https://github.com/openclaw/openclaw/pull/214120) fix(acpx): skip harness permission prompts under Full access
- [#216791](https://github.com/openclaw/openclaw/pull/216791) fix: keep grouped Sessions rows steady while loading
- [#217145](https://github.com/openclaw/openclaw/pull/217145) fix: discard rejected text when reopening a custom model field
- [#216867](https://github.com/openclaw/openclaw/pull/216867) fix: return focus to the same channel after closing its details
- [#216871](https://github.com/openclaw/openclaw/pull/216871) fix: keep Save focused when an automation edit needs a retry
- [#216894](https://github.com/openclaw/openclaw/pull/216894) fix: keep keyboard focus when testing embeddings in Memory Overview
- [#216910](https://github.com/openclaw/openclaw/pull/216910) fix: keep keyboard focus when saving personal instructions
- [#217393](https://github.com/openclaw/openclaw/pull/217393) fix: respect agent access for embedding requests
- [#217314](https://github.com/openclaw/openclaw/pull/217314) fix: require simplification evidence before PR preparation
- [#217376](https://github.com/openclaw/openclaw/pull/217376) fix: keep oMLX no-auth checks independent of UI builds
- [#215599](https://github.com/openclaw/openclaw/pull/215599) fix: show complete MCP tool arguments before approval
- [#217071](https://github.com/openclaw/openclaw/pull/217071) fix: keep keyboard focus when retrying a Settings read
- [#217348](https://github.com/openclaw/openclaw/pull/217348) fix: restore the Control UI CSS budget on main
- [#216726](https://github.com/openclaw/openclaw/pull/216726) fix(ui): keep keyboard focus after editing Gateway settings
- [#216741](https://github.com/openclaw/openclaw/pull/216741) fix: distinguish agent workspace choices
- [#217207](https://github.com/openclaw/openclaw/pull/217207) fix: let plugins follow resumed worker tasks
- [#217382](https://github.com/openclaw/openclaw/pull/217382) chore(release): update appcast for 2026.12.7
- [#217304](https://github.com/openclaw/openclaw/pull/217304) fix: offer Google image, video and music generation only when a Gemini API key can run it
- [#217239](https://github.com/openclaw/openclaw/pull/217239) fix(msteams): scope patched MSAL to the Teams credential consumer
- [#217237](https://github.com/openclaw/openclaw/pull/217237) fix(deps): use the corrected Nodemailer parser in mailauth
- [#217342](https://github.com/openclaw/openclaw/pull/217342) fix: make browser Doctor tests work for non-root users
- [#217341](https://github.com/openclaw/openclaw/pull/217341) fix(agents): accept thinking on visible sessions_spawn
- [#211094](https://github.com/openclaw/openclaw/pull/211094) fix(llama-cpp): tell users what to do when llama-server is unreachable
- [#216992](https://github.com/openclaw/openclaw/pull/216992) fix: keep Logbook questions and retries in context
- [#217335](https://github.com/openclaw/openclaw/pull/217335) feat: tell people why Discord refused a notification DM
- [#217333](https://github.com/openclaw/openclaw/pull/217333) fix(test): keep cloud authority checks on the fake Crabbox
- [#217343](https://github.com/openclaw/openclaw/pull/217343) fix(codex): release completed harness host tool metadata
- [#217345](https://github.com/openclaw/openclaw/pull/217345) fix(ui): stop false IME failures in the fallback picker test
- [#217305](https://github.com/openclaw/openclaw/pull/217305) docs(google): fix swapped Gemini 4 model descriptions in Ultra plan guide
- [#216915](https://github.com/openclaw/openclaw/pull/216915) fix: keep keyboard focus inside Desktop when switching sources
- [#216506](https://github.com/openclaw/openclaw/pull/216506) fix: continue Codex chats after requesting a project move
- [#216951](https://github.com/openclaw/openclaw/pull/216951) fix: keep keyboard focus when retrying a storage check
- [#217325](https://github.com/openclaw/openclaw/pull/217325) fix: align Code Mode recovery checks with plain-text results
- [#216758](https://github.com/openclaw/openclaw/pull/216758) fix(ui): keep startup and recovery headings aligned
- [#217316](https://github.com/openclaw/openclaw/pull/217316) fix(gateway): keep warm PR subscriptions responsive
- [#217282](https://github.com/openclaw/openclaw/pull/217282) refactor: simplify recovery of prepared compaction summaries
- [#216759](https://github.com/openclaw/openclaw/pull/216759) fix(nostr): keep focus and actions usable when editing a profile
- [#216779](https://github.com/openclaw/openclaw/pull/216779) fix: send a pending Usage filter query only once
- [#216996](https://github.com/openclaw/openclaw/pull/216996) fix: keep keyboard focus on Refresh after X replies fail to load
- [#216799](https://github.com/openclaw/openclaw/pull/216799) fix: serve the installed Bun build after a macOS Gateway reinstall
- [#216957](https://github.com/openclaw/openclaw/pull/216957) fix: keep keyboard focus in the finished subagent list after Retry
- [#217302](https://github.com/openclaw/openclaw/pull/217302) fix: keep Control UI CSS within its fixed budget
- [#216960](https://github.com/openclaw/openclaw/pull/216960) fix: keep keyboard focus when editing MCP stdio settings
- [#216968](https://github.com/openclaw/openclaw/pull/216968) fix: keep focus when reviewing another pending approval
- [#217290](https://github.com/openclaw/openclaw/pull/217290) chore(i18n): refresh native locales
- [#216753](https://github.com/openclaw/openclaw/pull/216753) fix: keep keyboard focus when revoking a connected app fails
- [#216966](https://github.com/openclaw/openclaw/pull/216966) fix(whatsapp): keep whatsapp_login listed for non-owners and refuse at execution
- [#217044](https://github.com/openclaw/openclaw/pull/217044) fix: keep keyboard focus in Chat Processes after Retry and Back
- [#217011](https://github.com/openclaw/openclaw/pull/217011) fix: keep your place when returning in Team Reports
- [#217306](https://github.com/openclaw/openclaw/pull/217306) fix(code-mode): render nested tool values as their own text
- [#216807](https://github.com/openclaw/openclaw/pull/216807) fix: wrap long plugin settings field labels
- [#217296](https://github.com/openclaw/openclaw/pull/217296) fix: keep Gateway health and warm session descriptions responsive
- [#216873](https://github.com/openclaw/openclaw/pull/216873) fix: wrap long hostnames in the Gateway switch warning
- [#217026](https://github.com/openclaw/openclaw/pull/217026) docs(release): add v2026.12.7 patch release notes
- [#216846](https://github.com/openclaw/openclaw/pull/216846) fix: keep keyboard focus in chat after history retry
- [#216792](https://github.com/openclaw/openclaw/pull/216792) fix: show when Logbook is returning to today
- [#216782](https://github.com/openclaw/openclaw/pull/216782) fix: prevent duplicate plugin UI catalog retries
- [#217297](https://github.com/openclaw/openclaw/pull/217297) chore(ui): refresh control ui locales
- [#216748](https://github.com/openclaw/openclaw/pull/216748) fix(ui): clear the selected automation link after deletion
- [#216715](https://github.com/openclaw/openclaw/pull/216715) fix: keep long Custodian choices readable inside their buttons
- [#217220](https://github.com/openclaw/openclaw/pull/217220) fix: explain when Mac onboarding cannot find Codex on the Gateway
- [#216849](https://github.com/openclaw/openclaw/pull/216849) fix: wrap long repository names in mobile PR details
- [#216864](https://github.com/openclaw/openclaw/pull/216864) fix: keep long node invitation labels inside their rows

#### 🐛 New Issues
- [#217189](https://github.com/openclaw/openclaw/issues/217189) [Feature]: Configure and preview model catalogs by role or person `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬11
- [#216852](https://github.com/openclaw/openclaw/issues/216852) Memory provenance: per-agent trusted senders for USER.md / MEMORY.md (non-owner users of a dedicated agent lose USER.md permanently) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬3
- [#217010](https://github.com/openclaw/openclaw/issues/217010) [Feature]: Telegram message cache: configurable retention and per-chat purge `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬4
- [#217453](https://github.com/openclaw/openclaw/issues/217453) [Feature]: Let an operator turn memory provenance off for one agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬3
- [#217439](https://github.com/openclaw/openclaw/issues/217439) Control UI suppresses chat media (mediaReadAllowed gate / failing availability probe) while text and avatars render; gateway serves identical bytes successfully `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:auth-provider` 💬3
- [#217338](https://github.com/openclaw/openclaw/issues/217338) [Bug]: 2026.12.6 and 2026.12.7 updates roll back (exit 78): PostgreSQL port verification rejects agent schemas missing memory_index_chunks_vec `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#217171](https://github.com/openclaw/openclaw/issues/217171) active-memory: recall subagent does not propagate senderId, causing toolsBySender['*'] to block memory_search/memory_get `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬3
- [#217083](https://github.com/openclaw/openclaw/issues/217083) Control UI: Gateway Logs computes too few rows when a filter shrinks a deeply scrolled list `P3` `issue-rating: 🦪 silver shellfish` 💬3
- [#217068](https://github.com/openclaw/openclaw/issues/217068) `/usage cost` chat command gives up on a partial first result while the Usage page auto-retries `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬3
- [#217549](https://github.com/openclaw/openclaw/issues/217549) [Feature]: Let the agent send push notifications to the iOS app (a supported version of `nodes push`) `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬2
- [#217540](https://github.com/openclaw/openclaw/issues/217540) [Bug]: Claude CLI pre-tool note is saved to chat history as a finished reply (stopReason stop) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#217025](https://github.com/openclaw/openclaw/issues/217025) [Bug]: WhatsApp photos move the iOS chat when they load `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬2
- [#217381](https://github.com/openclaw/openclaw/issues/217381) [Feature]: Let Antigravity chats use OpenClaw's tools, like Codex chats `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#217476](https://github.com/openclaw/openclaw/issues/217476) [Bug]: Docker build fails in v2026.12.7 due to INEFFECTIVE_DYNAMIC_IMPORT in WhatsApp approval-auth.ts `bug` `no-stale` `regression` `P2` 💬2
- [#217124](https://github.com/openclaw/openclaw/issues/217124) [Feature]: Let authenticated users approve their own native devices `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#217370](https://github.com/openclaw/openclaw/issues/217370) [Bug]: Control UI rename gives no way to find the archived session that owns a label `bug` `no-stale` `bug:behavior` `P2` 💬2
- [#217399](https://github.com/openclaw/openclaw/issues/217399) Knowledge prompt hooks hit three 15-second deadlines before one native handoff `bug` `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬2
- [#217326](https://github.com/openclaw/openclaw/issues/217326) [Bug]: Gateway fails to start when the temp directory path is long and `/tmp` is not writable: the socket fallback to `/tmp` is not checked `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#217274](https://github.com/openclaw/openclaw/issues/217274) [Bug]: Gateway startup ownership check rejects its own SQLite maintenance lock on macOS `bug` `regression` `P1` `clawsweeper:no-new-fix-pr` 💬2
- [#217324](https://github.com/openclaw/openclaw/issues/217324) Update failure: requested (2026.12.1) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬2
- [#217226](https://github.com/openclaw/openclaw/issues/217226) [Bug]: Codex cron run that ends with NO_REPLY fails when a nested native tool call has no result `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#217268](https://github.com/openclaw/openclaw/issues/217268) cold-maintain pass holds an agent store for 15-213 s while archiving nothing; send RPCs that mirror into that agent's transcripts wait behind it and time out `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#217295](https://github.com/openclaw/openclaw/issues/217295) Give the model elapsed time against the turn budget `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#217270](https://github.com/openclaw/openclaw/issues/217270) [Bug]: iOS New Chat defaults to an agent outside the user’s role and the sidebar hides the agent switcher `bug` `no-stale` `bug:behavior` `P2` 💬2
- [#217061](https://github.com/openclaw/openclaw/issues/217061) Control UI command palette: hover after keyboard scroll overrides the keyboard selection `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#216901](https://github.com/openclaw/openclaw/issues/216901) Knowledge: Markdown parser splits an underlined heading and adds a paragraph inside a tight list `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#217269](https://github.com/openclaw/openclaw/issues/217269) A full-page browser screenshot above 25 MP is saved unsanitized as the "sanitized outbound copy"; any reply that attaches it is lost whole (text included) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#217185](https://github.com/openclaw/openclaw/issues/217185) [Bug]: iOS Permissions shows a tool-load error in unsent chats `bug` `no-stale` `bug:behavior` `P2` 💬2
- [#217065](https://github.com/openclaw/openclaw/issues/217065) Windows field report: gateway startup 143s to 40s on 2026.12.5 - six measured contributors and local mitigations `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#217177](https://github.com/openclaw/openclaw/issues/217177) [Bug]: chat.send run as follow-up after an abort ends with a chat 'final' event that has no message `P2` `impact:ux-friction` 💬2
- [#216930](https://github.com/openclaw/openclaw/issues/216930) Android: Gateway Settings recommends pairing again even when the profile role rules out admin access `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬2
- [#216878](https://github.com/openclaw/openclaw/issues/216878) [Bug]: Codex runtime returns both the draft and the revision when before_agent_finalize asks to revise `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#217018](https://github.com/openclaw/openclaw/issues/217018) Bind an existing scheduled run to one authenticated host action `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#217085](https://github.com/openclaw/openclaw/issues/217085) Managed Tailscale Serve: make scripted widgets work without a manual sandbox route `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#216984](https://github.com/openclaw/openclaw/issues/216984) [Bug]: 2026.12.3 → 2026.12.6 release trial rolls back: "SQLite read-only worker file is not a database (errcode 26)" at admission.state-snapshot (exit 78) `P2` `clawsweeper:source-repro` `impact:data-loss` `issue-rating: 🦞 diamond lobster` 💬2
- [#217600](https://github.com/openclaw/openclaw/issues/217600) Model picker Favorites stay unchanged while a change saves `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217604](https://github.com/openclaw/openclaw/issues/217604) Image resize notice appears as text in assistant replies `clawsweeper:intake:bug` 💬1
- [#217603](https://github.com/openclaw/openclaw/issues/217603) Sessions: Delete all archived sends duplicate list requests before confirmation `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` 💬1
- [#217597](https://github.com/openclaw/openclaw/issues/217597) [Bug]: Owner cannot compact an Antigravity chat when the agent has a tool list `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#217593](https://github.com/openclaw/openclaw/issues/217593) [Feature]: Discover plugins in the chat composer `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#217598](https://github.com/openclaw/openclaw/issues/217598) [Feature]: Let ACP sessions call read-only plugin tools under approve-reads `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#217589](https://github.com/openclaw/openclaw/issues/217589) [Bug]: Learn from conversations cannot save incremental progress in very long conversations `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217595](https://github.com/openclaw/openclaw/issues/217595) Models usage bar keeps the old account name while Rename saves `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217594](https://github.com/openclaw/openclaw/issues/217594) [Feature]: Mention agents in Control UI chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217591](https://github.com/openclaw/openclaw/issues/217591) Linked chat app settings stay unchanged while a toggle saves `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217590](https://github.com/openclaw/openclaw/issues/217590) [Bug]: acpx native runtimes reject every turn when the tool policy blocks one declared native tool (coding profile breaks Antigravity, Copilot, Kilo Code, Grok Build) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#217587](https://github.com/openclaw/openclaw/issues/217587) Cloud Worker snapshot menu keeps the old pin action while a save is pending `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217582](https://github.com/openclaw/openclaw/issues/217582) [Bug]: Learn from conversations stops on a complete but empty history `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217583](https://github.com/openclaw/openclaw/issues/217583) Cross-agent scheduled agentTurn fails admission: SQLite session store belongs to execution agent, requested agent is creator `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:not-repro-on-main` 💬1
- [#217580](https://github.com/openclaw/openclaw/issues/217580) [Bug]: Subagent result lost: direct completion announce times out once, then restart cancels the queued completion ("no current human principal") `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#217584](https://github.com/openclaw/openclaw/issues/217584) Skills Library: the editor title lags after saving a new skill name `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217571](https://github.com/openclaw/openclaw/issues/217571) [Bug]: Agent picker misses unread Home replies after switching agents in Control UI `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#217569](https://github.com/openclaw/openclaw/issues/217569) [Bug]: Learn from conversations stops saving when its checkpoint note fills up `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217566](https://github.com/openclaw/openclaw/issues/217566) [Bug]: /compact refuses native Antigravity (ACP) chats: "does not support compaction" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217568](https://github.com/openclaw/openclaw/issues/217568) [Bug]: Configured Gateway owner cannot edit an existing automation from Discord DM, guild chat, or Control UI chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-info` 💬1
- [#217575](https://github.com/openclaw/openclaw/issues/217575) Remote access cuts off long role names for linked members `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217577](https://github.com/openclaw/openclaw/issues/217577) Archived session stays in the list after clicking Restore `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217513](https://github.com/openclaw/openclaw/issues/217513) Managed worktree restore can leave finished chat turns marked as failed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#217564](https://github.com/openclaw/openclaw/issues/217564) Meetings Refresh repeats pending summary and transcript requests `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217553](https://github.com/openclaw/openclaw/issues/217553) Control UI release build exceeds the fixed CSS gzip budget `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#217550](https://github.com/openclaw/openclaw/issues/217550) Shared Browser Go can open duplicate tabs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217543](https://github.com/openclaw/openclaw/issues/217543) Control UI: sidebar panel headers have no primary action and drift from the list columns in the macOS app `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#217545](https://github.com/openclaw/openclaw/issues/217545) [Bug]: iPhone Safari still offers "AutoFill Contact" in the Control UI chat composer after #199090 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#217353](https://github.com/openclaw/openclaw/issues/217353) Sandboxed managed worktree resumes with a stale projected directory after child completion `bug` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#217214](https://github.com/openclaw/openclaw/issues/217214) iOS sidebar briefly hides sessions when returning to a Gateway `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217187](https://github.com/openclaw/openclaw/issues/217187) Parallel subagents can fail to start from a managed worktree `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217525](https://github.com/openclaw/openclaw/issues/217525) Chat Find stops matching a displayed session-link title after five minutes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217413](https://github.com/openclaw/openclaw/issues/217413) [Bug]: Subagent list counts a session as its own waiting child `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217451](https://github.com/openclaw/openclaw/issues/217451) Code Mode middleware integration test expects completion status in rendered tool text `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217522](https://github.com/openclaw/openclaw/issues/217522) Antigravity Gemini 4 chats fall back to a 200k context window when ACP metadata is missing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217521](https://github.com/openclaw/openclaw/issues/217521) Bug Report: Skills discovery singleton worker hangs for hours after network adapter switch, cascading into message dispatch failures `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#217484](https://github.com/openclaw/openclaw/issues/217484) Scheduled Telegram edits can reject a live registration when a prepared turn borrows the Gateway plugin `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217508](https://github.com/openclaw/openclaw/issues/217508) [Bug]: gateway tool `update.run` executes from an inter-session (`sessions_send`, isUser=false) turn with no owner request `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#217474](https://github.com/openclaw/openclaw/issues/217474) ACP session pins and overrides can reach incompatible native dispatch candidates `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217432](https://github.com/openclaw/openclaw/issues/217432) Nested worker result is lost when it resumes after its orchestrator's turn ends `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217502](https://github.com/openclaw/openclaw/issues/217502) openclaw agent --deliver --json: deliveryStatus says "sent" but drops the channel message IDs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217504](https://github.com/openclaw/openclaw/issues/217504) Silent cron runs: distinguish a checkpointed partial search timeout from a missing input `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217459](https://github.com/openclaw/openclaw/issues/217459) [Tracking]: Antigravity as a first-class engine, on par with Codex `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#217493](https://github.com/openclaw/openclaw/issues/217493) feat(mcp-relay): define per-turn agent guidance for message.send `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217491](https://github.com/openclaw/openclaw/issues/217491) codex extension: configured appServer.args is silently ignored by the app-server launcher `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` 💬1
- [#217307](https://github.com/openclaw/openclaw/issues/217307) Podman sandbox accepts `ns:` and `slirp4netns:allow_host_loopback` network modes that bypass the "host network is blocked" guard, with no audit finding `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#217385](https://github.com/openclaw/openclaw/issues/217385) [Feature]: Read-only CLI commands pay ~5 s CPU startup: openclaw sessions --limit 5 loads ~309 modules and boots 4 state-read workers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#216859](https://github.com/openclaw/openclaw/issues/216859) [Bug]: Editing a cron condition trigger clears `lastTriggerEvalAtMs`, so the next catch-up replays every slot since the last real run at an arbitrary hour `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217479](https://github.com/openclaw/openclaw/issues/217479) ACP approval fixture does not request an approval under Full access `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217473](https://github.com/openclaw/openclaw/issues/217473) [Bug]: Managed GitHub identity stuck at configured_unavailable / refreshState=failed for 2+ days — github_publish and gh unusable, failure not surfaced proactively `P2` `clawsweeper:needs-live-repro` `impact:auth-provider` `issue-rating: 🐚 platinum hermit` 💬1
- [#217475](https://github.com/openclaw/openclaw/issues/217475) Preserve actionable model-auth warnings when short-lived OAuth tokens can refresh `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217472](https://github.com/openclaw/openclaw/issues/217472) [Bug] (Android/mobile_ui): snapshot freshness gate reports target_stale although visible content is byte-identical for 5 minutes, blocking coordinate actions 0/7; app.launch missing from the Android allowlist `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217477](https://github.com/openclaw/openclaw/issues/217477) [Feature]: Opt out of auto-parenting new chats (Control UI +/new nests under the currently open session on phones/tablets) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217463](https://github.com/openclaw/openclaw/issues/217463) [Bug]: FsSafeError — one non-UTF-8 file name inside a directory fails the entire directory listing (sessions.files.* → UNAVAILABLE) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217465](https://github.com/openclaw/openclaw/issues/217465) [Bug]: plugins.install/reload drain aborts after 60s while an agent turn holds the plugin; previous generation stays active and its tools fail with PluginInstanceUnavailableError `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#217411](https://github.com/openclaw/openclaw/issues/217411) [Bug]: prepareAgentRuntimeAuth throws plain "not configured" Error instead of FailoverError for failed-refresh/expired locked OAuth profiles `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217464](https://github.com/openclaw/openclaw/issues/217464) [Bug]: "worker task capacity reached" (sessionTranscript pool 128/128) fails chat.metadata/chat.startup during runtime under multi-agent load `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#217468](https://github.com/openclaw/openclaw/issues/217468) [Bug]: update / update.run reports "no-target" on a sealed-release + npm hybrid install when ~/.openclaw is also a git repo `P2` `maturity:stable` `impact:ux-friction` 💬1
- [#217467](https://github.com/openclaw/openclaw/issues/217467) [Bug]: Control UI Template Add can leave initializationPending/templateInitialization stuck — every message fails with SessionWorkStartError and UI Retry cannot recover (manual sqlite edit required) `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `impact:session-state` 💬1
- [#217469](https://github.com/openclaw/openclaw/issues/217469) [Bug]: Provider auth cache not invalidated when an API key is written while the Gateway is running → 401 missing-provider-auth until restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#217466](https://github.com/openclaw/openclaw/issues/217466) [Bug]: SESSION_CANONICAL_KEY_MIGRATION_REQUIRED — one invalid persisted session row fails models.list, chat.startup, artifacts.list and sessions.companion.state until Gateway stop + doctor --fix `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217471](https://github.com/openclaw/openclaw/issues/217471) [Bug]: SessionWorkStartChangedError "Persisted user turn changed before replay admission. Retry the turn." recurs on subagent lanes — 29+ times in 4.5 h during a sessions_spawn burst `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬1
- [#217470](https://github.com/openclaw/openclaw/issues/217470) [Bug]: "Client credentials" SQLite DB ends up "database disk image is malformed" — integrity_check fails and credential-backed requests return INVALID_REQUEST/UNAVAILABLE `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217456](https://github.com/openclaw/openclaw/issues/217456) [Bug]: config set and models set refuse Antigravity models as "Unknown model" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217457](https://github.com/openclaw/openclaw/issues/217457) [Feature]: Show skill pills for leading /skill commands in chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217449](https://github.com/openclaw/openclaw/issues/217449) Keep warm ACP models in models.list during a model-alias hot reload `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217448](https://github.com/openclaw/openclaw/issues/217448) Keep the selected Linux Gateway runtime first when regenerating an existing service PATH `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217392](https://github.com/openclaw/openclaw/issues/217392) iOS sidebar hides recent chats when a family opens at the 15-chat limit `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#217436](https://github.com/openclaw/openclaw/issues/217436) Slack DM thread replies repeat already-answered messages in model context `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#217400](https://github.com/openclaw/openclaw/issues/217400) Chat copying drops link URLs when the selection includes an equation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217433](https://github.com/openclaw/openclaw/issues/217433) [Bug]: doctor session-entry-state repair always refuses on PostgreSQL state (stateFamilyBackedUp not passed) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217395](https://github.com/openclaw/openclaw/issues/217395) Visible spawned sessions stop running commands when the first turn ends `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217403](https://github.com/openclaw/openclaw/issues/217403) [Feature]: Android node: bluetooth command to list paired/connected Bluetooth devices `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217365](https://github.com/openclaw/openclaw/issues/217365) Bug: third-party plugins cannot observe cancelled queued inputs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#217384](https://github.com/openclaw/openclaw/issues/217384) Podman sandbox setup reports a mount-table deadline as “Aborted” and delays the failed chat during cleanup `bug` `P1` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#217396](https://github.com/openclaw/openclaw/issues/217396) Skill Workshop autonomous background review fails under Code Mode (native-tool prompt vs Code Mode callable mismatch) `bug` `regression` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#217391](https://github.com/openclaw/openclaw/issues/217391) [Bug]: Reauthorizing an inherited-model agentTurn requires pinning payload.model 💬1
- [#217346](https://github.com/openclaw/openclaw/issues/217346) Control UI release CSS exceeds the fixed budgets on main `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#217159](https://github.com/openclaw/openclaw/issues/217159) [Bug]: Mixed ACP replies glue sentences together or expose NO_REPLY in chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216898](https://github.com/openclaw/openclaw/issues/216898) Long plugin Settings group links spill across the desktop form `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217386](https://github.com/openclaw/openclaw/issues/217386) [Bug]: After the state disk fills up, recurring automations stay "running" until a Gateway restart, even once space returns `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217359](https://github.com/openclaw/openclaw/issues/217359) `secrets audit` and doctor miss plaintext SSH sandbox keys in `sandbox.ssh.identityData` (and certificateData/knownHostsData) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#217360](https://github.com/openclaw/openclaw/issues/217360) `secrets audit` misses plaintext `cf-aig-authorization` provider headers: `authorization` is matched only as an exact header name, not a fragment as documented `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#217195](https://github.com/openclaw/openclaw/issues/217195) Telegram reactions hide a missing topic binding behind “Do not retry” `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217347](https://github.com/openclaw/openclaw/issues/217347) `secrets apply` leaves the old plaintext key in `openclaw.json.bak`, though the docs say it writes no plaintext backups, and `secrets audit` reports clean `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#217303](https://github.com/openclaw/openclaw/issues/217303) [Bug]: Google image, music and video tools are offered on an AI Ultra plan-only sign-in, where Google refuses every request `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217373](https://github.com/openclaw/openclaw/issues/217373) [Bug]: Docked Browser panel repeatedly scales the page with no window resize `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#217371](https://github.com/openclaw/openclaw/issues/217371) Knowledge: suggest scribes for installed plugins and skills `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#217364](https://github.com/openclaw/openclaw/issues/217364) [Bug]: Managed worktree startup fails on Git ownership and retries hit an existing branch `bug` `no-stale` `bug:behavior` `clawsweeper:fix-shape-clear` 💬1
- [#217157](https://github.com/openclaw/openclaw/issues/217157) Expose time from a human message to the first visible channel reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#217357](https://github.com/openclaw/openclaw/issues/217357) [Bug] context_engine_turn_outbox row for a live session retries forever after a backend outage at its first capture (no cap, no terminal state; 2026.12.6) `P2` `impact:session-state` 💬1
- [#217356](https://github.com/openclaw/openclaw/issues/217356) [Feature]: Control UI — forward a message into another session with provenance `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217355](https://github.com/openclaw/openclaw/issues/217355) [Feature]: Control UI — "Remind me" action that schedules a reminder from a message `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217354](https://github.com/openclaw/openclaw/issues/217354) [Feature]: Control UI — bookmark messages and review them across sessions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217344](https://github.com/openclaw/openclaw/issues/217344) [Bug]: MultiSelect IME browser test fails intermittently on cold starts `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217350](https://github.com/openclaw/openclaw/issues/217350) Host thaw: deferred channel restart can wait forever on stuck "active work"; preparation worker never rebuilt; channel gives up permanently after restart exhaustion `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217070](https://github.com/openclaw/openclaw/issues/217070) [Feature]: Learn from GBrain in Knowledge Scribes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#216868](https://github.com/openclaw/openclaw/issues/216868) Search Health Test provider button overflows with long provider names `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217339](https://github.com/openclaw/openclaw/issues/217339) xAI batch transcription returns HTTP 404 with the Grok OAuth preset configured `bug` `P2` `impact:auth-provider` `issue-rating: 🦪 silver shellfish` 💬1
- [#217334](https://github.com/openclaw/openclaw/issues/217334) [Feature]: Add Malibu model provider plugin (@openclaw/malibu-provider) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#217291](https://github.com/openclaw/openclaw/issues/217291) Diffs: C++ module files (.cppm) render as plain text `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217165](https://github.com/openclaw/openclaw/issues/217165) Gateway restarts can turn interrupted ACP tools into failed-tool replies `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217327](https://github.com/openclaw/openclaw/issues/217327) Exa web_search: expose `category` (people/company search) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217161](https://github.com/openclaw/openclaw/issues/217161) Telegram rich messages show literal inline HTML tags when formatting crosses Markdown blocks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217328](https://github.com/openclaw/openclaw/issues/217328) [Feature]: `openclaw sessions search` — search stored session transcripts from the CLI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217309](https://github.com/openclaw/openclaw/issues/217309) `security audit` warns `hooks.default_session_key_unset` for the safe isolated default; following it only serializes hook runs `security` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#217317](https://github.com/openclaw/openclaw/issues/217317) [Bug]: Empty "stop" answer after the empty-response retry shows "Agent couldn't generate a response" without trying model.fallbacks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217318](https://github.com/openclaw/openclaw/issues/217318) [Bug] Automations: delivery.target=owner sends the internal profile id gateway-owner as a Feishu recipient — notifications fail with feishu code 99992360 `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217322](https://github.com/openclaw/openclaw/issues/217322) show_widget: board-only update mode for already-pinned HTML widgets `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217311](https://github.com/openclaw/openclaw/issues/217311) [Bug]: web_fetch returns JavaScript placeholders ("Loading…") as success and skips the fetch provider `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#217312](https://github.com/openclaw/openclaw/issues/217312) [Bug]: Cold transcript maintenance reports a failed pass when SQLite page reclamation is unavailable `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#216887](https://github.com/openclaw/openclaw/issues/216887) [Bug]: claude-cli session resets (`prompt-tools`) whenever a group alternates between owner and non-owner senders, because an owner-only plugin tool is dropped from the catalog `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217310](https://github.com/openclaw/openclaw/issues/217310) [Bug]: Event automation with an unknown source or unreadable mcp-events options saves without error and never subscribes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217134](https://github.com/openclaw/openclaw/issues/217134) [Feature]: Let a cron job pause after repeated authentication failures `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#217133](https://github.com/openclaw/openclaw/issues/217133) Reject explicit cron agent timeouts that can expire during startup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216902](https://github.com/openclaw/openclaw/issues/216902) [Bug]: Long custom roles clip member and invitation rows in Remote access `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217135](https://github.com/openclaw/openclaw/issues/217135) Give external pollers one exit code for Gateway readiness during maintenance and updates `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#216872](https://github.com/openclaw/openclaw/issues/216872) Long hostnames clip the Gateway switch warning `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217276](https://github.com/openclaw/openclaw/issues/217276) `security audit` `models.small_params` resolves bare model ids to `openai/`, so its own remediation key clears the finding while web tools stay enabled `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#217300](https://github.com/openclaw/openclaw/issues/217300) [Bug]: Backups scan and archive the managed browser's Chromium disk caches `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217293](https://github.com/openclaw/openclaw/issues/217293) [Feature]: Show favicons next to inline links in native iOS chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217284](https://github.com/openclaw/openclaw/issues/217284) `security audit` warns about mutable `name:`/`username:` keys only in channel `toolsBySender`, not in global or per-agent `toolsBySender` `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#217292](https://github.com/openclaw/openclaw/issues/217292) [Bug]: iOS chat looks idle after a project move while work continues `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216967](https://github.com/openclaw/openclaw/issues/216967) Durable processes lose their names after a Gateway restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217066](https://github.com/openclaw/openclaw/issues/217066) `openclaw doctor` recommends Tailscale Funnel as "safer remote access", though the audit flags Funnel critical and the Gateway refuses it with token auth `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#216863](https://github.com/openclaw/openclaw/issues/216863) Long node invitation labels widen the Remote access page `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217273](https://github.com/openclaw/openclaw/issues/217273) iOS: older chat text moves when a photo without dimensions loads `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#217267](https://github.com/openclaw/openclaw/issues/217267) [Feature]: web_fetch option to skip Readability and return the whole page `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217265](https://github.com/openclaw/openclaw/issues/217265) [Feature]: offer reuse of current gateway in Android manual setup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217252](https://github.com/openclaw/openclaw/issues/217252) [Bug]: Gateway aborts (SIGABRT in LaunchServices via process.title) on first start after boot when run as a macOS LaunchDaemon `bug` `bug:crash` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#217258](https://github.com/openclaw/openclaw/issues/217258) [Bug]: Antigravity replies "⚠ Verification Required" and fallback models never run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:auth-provider` 💬1
- [#217257](https://github.com/openclaw/openclaw/issues/217257) [Bug]: doctor --fix deletes a working Antigravity model from the config `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217248](https://github.com/openclaw/openclaw/issues/217248) [Bug]: Queued follow-up turn typing: none during admission/compaction, outlives a force-cleared turn, stays on when settlement throws `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217198](https://github.com/openclaw/openclaw/issues/217198) iOS: chat questions and approvals should share one decision card with a readable review `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217194](https://github.com/openclaw/openclaw/issues/217194) iOS: reading cells in sheets are drawn differently on each screen `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217169](https://github.com/openclaw/openclaw/issues/217169) iOS: floating sheet actions use different button styles `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217241](https://github.com/openclaw/openclaw/issues/217241) [Feature]: Native iOS push notifications when an agent finishes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217170](https://github.com/openclaw/openclaw/issues/217170) iOS chat: Gateway problems show as a top card or a dead-end strip instead of one status strip action `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217067](https://github.com/openclaw/openclaw/issues/217067) iOS redownloads chat images when the viewer reopens `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217244](https://github.com/openclaw/openclaw/issues/217244) iOS chat: reply text styles are inconsistent at the transcript scale `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217240](https://github.com/openclaw/openclaw/issues/217240) [Feature]: Send a selection comment directly with Cmd+Enter in the Control UI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217243](https://github.com/openclaw/openclaw/issues/217243) [Bug]: iOS chat leaves tool rows ungrouped after a project move `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#217190](https://github.com/openclaw/openclaw/issues/217190) iOS waits for the Gateway when reopening previously loaded chat history `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217221](https://github.com/openclaw/openclaw/issues/217221) Live runtime QA cost verdict changes with independent provider cache state `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🦪 silver shellfish` 💬1
- [#217222](https://github.com/openclaw/openclaw/issues/217222) iOS chat: code blocks, tables and diagrams draw different boxes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217225](https://github.com/openclaw/openclaw/issues/217225) iOS chat: agent file and audio attachments use mismatched cards `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217228](https://github.com/openclaw/openclaw/issues/217228) feat(google): support `stream_function_call_arguments` on Google AI Ultra (Interactions API) provider `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#217058](https://github.com/openclaw/openclaw/issues/217058) [Bug]: iOS chat gallery can display a photo under the wrong filename `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217080](https://github.com/openclaw/openclaw/issues/217080) Let each scheduled agent job choose whether to retry once after a Gateway restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217199](https://github.com/openclaw/openclaw/issues/217199) [Bug]: Screenshots are offloaded in regular chats using vision-capable ACP models `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#217079](https://github.com/openclaw/openclaw/issues/217079) [Feature]: Add idle and hard lifetime limits for OpenClaw-managed browser processes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217155](https://github.com/openclaw/openclaw/issues/217155) Native Apple chat cache loses valid rows when one row is malformed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217127](https://github.com/openclaw/openclaw/issues/217127) [Bug]: A parent can lose an interrupted subagent's result because its completion turn has no receipt `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217186](https://github.com/openclaw/openclaw/issues/217186) Talk: task cancellation intent recognition fails for Russian commands `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217020](https://github.com/openclaw/openclaw/issues/217020) iOS shows the Anthropic icon for models selected through ClawRouter `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217022](https://github.com/openclaw/openclaw/issues/217022) iOS asks for camera access before choosing how to pair a Gateway `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217032](https://github.com/openclaw/openclaw/issues/217032) iOS sidebar expands session families without a tap `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217179](https://github.com/openclaw/openclaw/issues/217179) Control UI: agent badge on Sessions rows cuts a notch into the owner avatar `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217051](https://github.com/openclaw/openclaw/issues/217051) iOS: completed photo albums show a load error for valid JPEG previews `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217007](https://github.com/openclaw/openclaw/issues/217007) Control UI: Escape loses keyboard focus if the approval queue shrinks while its dialog is open `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216979](https://github.com/openclaw/openclaw/issues/216979) docs: ask users to review status --all output before sharing it publicly `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#216977](https://github.com/openclaw/openclaw/issues/216977) iOS chat combines streaming text and Working into one row `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217163](https://github.com/openclaw/openclaw/issues/217163) [Bug]: iOS keyboard dismissal starts at the keyboard’s top edge instead of the composer’s `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#217154](https://github.com/openclaw/openclaw/issues/217154) Carry the invited email through OpenClaw ID sign-in `clawsweeper:needs-live-repro` `impact:auth-provider` `P0` `issue-rating: 🐚 platinum hermit` 💬1
- [#217153](https://github.com/openclaw/openclaw/issues/217153) Cache-affinity coverage gap for same-origin 307 redirects on custom Responses endpoints `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🦪 silver shellfish` 💬1
- [#217151](https://github.com/openclaw/openclaw/issues/217151) [Feature]: Deliver detached automation results only to the creating WebChat conversation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217114](https://github.com/openclaw/openclaw/issues/217114) [Feature]: Allow agents to install Templates from user-chosen sources `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#217142](https://github.com/openclaw/openclaw/issues/217142) Wiki metadata edits remove the indentation of the first code line `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217139](https://github.com/openclaw/openclaw/issues/217139) macOS Talk: "Shift to stop" setting actually listens for Right Option, not Shift `P3` `impact:ux-friction` 💬1
- [#217132](https://github.com/openclaw/openclaw/issues/217132) [Feature]: Allow destination-scoped conversation discovery for an isolated automation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#217129](https://github.com/openclaw/openclaw/issues/217129) [Feature]: per-account (and channel) `ackReactionScope` for Telegram `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217130](https://github.com/openclaw/openclaw/issues/217130) Knowledge: let other plugins offer scribes on the Scribes tab `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#217125](https://github.com/openclaw/openclaw/issues/217125) [Bug]: OpenAI model discovery uses an audio-only API-key profile for a custom transcription endpoint and reports it as rejected `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#217120](https://github.com/openclaw/openclaw/issues/217120) [Bug]: Update fails at validating with SERVICE_DEFINITION_UNKNOWN on a hand-added IOAccounting=yes in the managed systemd user unit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217017](https://github.com/openclaw/openclaw/issues/217017) Slack first-reply finals remain threaded after an acknowledgement in queued DMs and compact progress `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217105](https://github.com/openclaw/openclaw/issues/217105) [Feature]: Read aloud should speak a short first piece right away and synthesize one clip ahead, as browser Talk now does `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217103](https://github.com/openclaw/openclaw/issues/217103) [Feature]: Knowledge: Learn from Mail reads Gmail only through Composio; accept any reader of Gmail-shaped threads `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217106](https://github.com/openclaw/openclaw/issues/217106) [Feature]: tts-local-cli should keep a command's native Opus output instead of always re-encoding it at 64k `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217110](https://github.com/openclaw/openclaw/issues/217110) [Bug]: Editing a queued Control UI message moves it behind a tied arrival `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217111](https://github.com/openclaw/openclaw/issues/217111) [Bug]: acpx skill prompt <location> flips between plugin-skills symlink and npm path when ACP availability is false at publish, busting prompt cache `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#217097](https://github.com/openclaw/openclaw/issues/217097) Session fork can be rejected as "source session changed" when a transcript append lands during fork initialization `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217099](https://github.com/openclaw/openclaw/issues/217099) [Bug]: Control UI Home still displays a pre-reset message `bug` `regression` `P2` `clawsweeper:needs-info` 💬1
- [#217096](https://github.com/openclaw/openclaw/issues/217096) [Feature]: Show OpenAI hosted web searches in chat activity on the OpenClaw runtime `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217092](https://github.com/openclaw/openclaw/issues/217092) [Bug]: Restart resume with operator-only command owner stages commandOwnerReference: null, permanently failing delivery-queue recovery `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#217090](https://github.com/openclaw/openclaw/issues/217090) [Bug]: Git updater reports npm warnings when Cargo is missing from the Iroh build PATH `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217088](https://github.com/openclaw/openclaw/issues/217088) [Feature]: Voice Call default language for calls whose brief names none `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#216983](https://github.com/openclaw/openclaw/issues/216983) scripts/install.sh --version main fails in a shallow release-tag clone `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217084](https://github.com/openclaw/openclaw/issues/217084) Update failure: reconcile:abandoned (2026.12.6) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#217074](https://github.com/openclaw/openclaw/issues/217074) [Bug]: Apple Watch voice ignores AirPods and plays only from the Watch speaker `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#217076](https://github.com/openclaw/openclaw/issues/217076) [Feature]: Quiet closeout for the current private Telegram topic `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217003](https://github.com/openclaw/openclaw/issues/217003) TUI reports “agent is busy” after reconnecting to a chat recreated under the same key `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#217072](https://github.com/openclaw/openclaw/issues/217072) Update failure: gateway-recovery-verification (2026.12.6) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#217012](https://github.com/openclaw/openclaw/issues/217012) Gateway restart delivers expired main-session reminders more than three hours late `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#217045](https://github.com/openclaw/openclaw/issues/217045) [Feature]: let plugin hooks see which message, webhook request or cron occurrence started a run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#217052](https://github.com/openclaw/openclaw/issues/217052) [Feature]: Workboard: set model and thinking level per card for the assigned agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217050](https://github.com/openclaw/openclaw/issues/217050) [Feature]: Workboard: open card sessions in a new tab and remember my default view `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#216955](https://github.com/openclaw/openclaw/issues/216955) macOS Git reinstall starts a stopped Gateway after a release update `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#217021](https://github.com/openclaw/openclaw/issues/217021) Worktree owner navigation E2E times out before opening the session `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#217031](https://github.com/openclaw/openclaw/issues/217031) `security audit` advice for exec host=sandbox suggests sandbox mode "non-main", which clears the warning but leaves main-session exec failing `security` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#217027](https://github.com/openclaw/openclaw/issues/217027) [Bug]: Stdio MCP servers spawned for automation (cron) runs are never closed and accumulate `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#217019](https://github.com/openclaw/openclaw/issues/217019) `security audit` misses `gateway.tools.allow` aliases (`cron`, `bash`) that re-enable dangerous tools on `/tools/invoke`, though the canonical names are flagged critical `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#217015](https://github.com/openclaw/openclaw/issues/217015) [Bug]: Sending a code quote from Home drops Python indentation `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#216989](https://github.com/openclaw/openclaw/issues/216989) Update failure: package-update (2026.11.2) `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#216986](https://github.com/openclaw/openclaw/issues/216986) Update failure: package-update (2026.11.2) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#216993](https://github.com/openclaw/openclaw/issues/216993) [Bug]: Claude CLI models allowed only via `anthropic/*` stay unavailable after Claude Code signs in again until `models list --refresh` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216981](https://github.com/openclaw/openclaw/issues/216981) Changed legacy Watch text can block new sends after the saved message is gone `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` `impact:message-loss` 💬1
- [#216938](https://github.com/openclaw/openclaw/issues/216938) Deepgram Flux sends the shared auto language setting as an unsupported hint `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216974](https://github.com/openclaw/openclaw/issues/216974) [Feature]: Add Slovenian to Control UI locales `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#216921](https://github.com/openclaw/openclaw/issues/216921) [Bug]: Linux saved Gateways ignore an explicit SSH port 22 `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#216962](https://github.com/openclaw/openclaw/issues/216962) docs: distinguish Control UI Markdown downloads from server-side /export-session `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#217608](https://github.com/openclaw/openclaw/issues/217608) [Bug]: Codex scribe checkpoints omit listing activity and requeue fully reviewed conversations
- [#217409](https://github.com/openclaw/openclaw/issues/217409) [Bug]: Deepgram batch transcription sends the shared "auto" language as a language code `clawsweeper:intake:bug`
- [#217043](https://github.com/openclaw/openclaw/issues/217043) Pinning the default video model drops the selected Google account and returns 401 `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment`

#### 🔒 Closed Issues
- [#168955](https://github.com/openclaw/openclaw/issues/168955) [Bug]: Startup regression in 2026.10.1: ready ~1030s vs ~410s on 2026.9.9 (Windows); sidecars.control-ui-assets blocks 477s
- [#210913](https://github.com/openclaw/openclaw/issues/210913) [Bug]: Google AI Ultra plan OAuth sign-in blocked by Google with Error 403: access_denied (app unverified / Testing mode)
- [#165903](https://github.com/openclaw/openclaw/issues/165903) [Bug]: Manual heartbeat run transcript is unavailable in Automations viewer
- [#206845](https://github.com/openclaw/openclaw/issues/206845) [Feature]: Knowledge: add a Learn from Notion scribe
- [#201588](https://github.com/openclaw/openclaw/issues/201588) 2026.11.5: Gateway keeps unlinked read-only SQLite snapshots open (database.sqlite + owner.sqlite, deleted); 23 GB pinned after 35 h, invisible to du
- [#216852](https://github.com/openclaw/openclaw/issues/216852) Memory provenance: per-agent trusted senders for USER.md / MEMORY.md (non-owner users of a dedicated agent lose USER.md permanently)
- [#209728](https://github.com/openclaw/openclaw/issues/209728) [Bug]: Saving a Gemini API key after a Google AI Ultra plan sign-in writes a key-first auth order, and plan models then bill the key with no notice
- [#203329](https://github.com/openclaw/openclaw/issues/203329) [Bug]: System events sent to an iMessage-backed session are never delivered: the event's own id becomes an implicit reply reference ("iMessage message reference does not belong to the selected conversation")
- [#203437](https://github.com/openclaw/openclaw/issues/203437) [Feature]: Keep native WebSearch on claude-cli when a model-provider key auto-selects a managed web_search provider
- [#210666](https://github.com/openclaw/openclaw/issues/210666) Google: gemini-4-neon and gemini-4-carbon rejected on the Gemini API key route in 2026.12.1, although the API key serves them
- [#211049](https://github.com/openclaw/openclaw/issues/211049) [Bug]: Automations in older chats restart blank on every run
- [#209589](https://github.com/openclaw/openclaw/issues/209589) [Bug]: Signing in again to the same account stops every automation that uses it
- [#209581](https://github.com/openclaw/openclaw/issues/209581) [Bug]: An automation whose account is refused runs on a fallback model and reports success, with no alert
- [#209580](https://github.com/openclaw/openclaw/issues/209580) [Bug]: Moving OpenClaw's data folder makes every automation refuse its account as "signed in again or replaced"
- [#217540](https://github.com/openclaw/openclaw/issues/217540) [Bug]: Claude CLI pre-tool note is saved to chat history as a finished reply (stopReason stop)
- [#217025](https://github.com/openclaw/openclaw/issues/217025) [Bug]: WhatsApp photos move the iOS chat when they load
- [#216098](https://github.com/openclaw/openclaw/issues/216098) [Bug]: `openclaw --version` crashes with a raw SyntaxError on Node 14 instead of showing upgrade guidance
- [#214417](https://github.com/openclaw/openclaw/issues/214417) [Bug]: Control UI retries cron.acknowledgeFailure for a deleted automation on every connection, forever
- [#216817](https://github.com/openclaw/openclaw/issues/216817) Long project names push other columns out of view
- [#216484](https://github.com/openclaw/openclaw/issues/216484) [Bug]: Windows Startup-folder Gateway update requires a missing Scheduled Task definition
- [#216482](https://github.com/openclaw/openclaw/issues/216482) `approvals allowlist add` accepts a pattern with arguments that can never match, and marks new entries "used just now"
- [#217353](https://github.com/openclaw/openclaw/issues/217353) Sandboxed managed worktree resumes with a stale projected directory after child completion
- [#216588](https://github.com/openclaw/openclaw/issues/216588) [Bug]: Safari chat jumps 465 px when a delayed diagram appears above the text being read
- [#217214](https://github.com/openclaw/openclaw/issues/217214) iOS sidebar briefly hides sessions when returning to a Gateway
- [#217451](https://github.com/openclaw/openclaw/issues/217451) Code Mode middleware integration test expects completion status in rendered tool text
- [#217432](https://github.com/openclaw/openclaw/issues/217432) Nested worker result is lost when it resumes after its orchestrator's turn ends
- [#216750](https://github.com/openclaw/openclaw/issues/216750) [Bug]: Debug Manual RPC sends duplicate requests while Call is pending
- [#216859](https://github.com/openclaw/openclaw/issues/216859) [Bug]: Editing a cron condition trigger clears `lastTriggerEvalAtMs`, so the next catch-up replays every slot since the last real run at an arbitrary hour
- [#217479](https://github.com/openclaw/openclaw/issues/217479) ACP approval fixture does not request an approval under Full access
- [#217468](https://github.com/openclaw/openclaw/issues/217468) [Bug]: update / update.run reports "no-target" on a sealed-release + npm hybrid install when ~/.openclaw is also a git repo
- [#216771](https://github.com/openclaw/openclaw/issues/216771) Closed portal notices clip long unbroken titles and mobile help text
- [#216625](https://github.com/openclaw/openclaw/issues/216625) [Bug]: Automation command processes survive a killed Gateway after their runs are marked interrupted
- [#216808](https://github.com/openclaw/openclaw/issues/216808) Settings → Updates can start the same check twice
- [#217392](https://github.com/openclaw/openclaw/issues/217392) iOS sidebar hides recent chats when a family opens at the 15-chat limit
- [#215525](https://github.com/openclaw/openclaw/issues/215525) [Bug]: State schema_meta.app_version is never refreshed after a release migration (the agent DB is), so newer-schema refusals name the wrong writer
- [#215750](https://github.com/openclaw/openclaw/issues/215750) [Bug]: Agent database schema migration failure at startup prints only "attempt to write a readonly database" — no path, no error code, no recovery step
- [#215977](https://github.com/openclaw/openclaw/issues/215977) [Bug]: update repair refuses forever after macOS st_dev change: plugin cohort config restore remaps only the filesystem-root device (included config target changed since last load)
- [#216787](https://github.com/openclaw/openclaw/issues/216787) Grouped Sessions rows jump down when the list first loads
- [#217391](https://github.com/openclaw/openclaw/issues/217391) [Bug]: Reauthorizing an inherited-model agentTurn requires pinning payload.model
- [#217346](https://github.com/openclaw/openclaw/issues/217346) Control UI release CSS exceeds the fixed budgets on main
- [#217303](https://github.com/openclaw/openclaw/issues/217303) [Bug]: Google image, music and video tools are offered on an AI Ultra plan-only sign-in, where Google refuses every request
- [#217357](https://github.com/openclaw/openclaw/issues/217357) [Bug] context_engine_turn_outbox row for a live session retries forever after a backend outage at its first capture (no cap, no terminal state; 2026.12.6)
- [#217344](https://github.com/openclaw/openclaw/issues/217344) [Bug]: MultiSelect IME browser test fails intermittently on cold starts
- [#216777](https://github.com/openclaw/openclaw/issues/216777) [Bug]: Usage filter can send the same query twice on double Enter
- [#216754](https://github.com/openclaw/openclaw/issues/216754) macOS Bun reinstall reports success while the Gateway serves the previous release
- [#216887](https://github.com/openclaw/openclaw/issues/216887) [Bug]: claude-cli session resets (`prompt-tools`) whenever a group alternates between owner and non-owner senders, because an owner-only plugin tool is dropped from the catalog
- [#216804](https://github.com/openclaw/openclaw/issues/216804) Long plugin settings field labels overlap inputs or get cut off
- [#216872](https://github.com/openclaw/openclaw/issues/216872) Long hostnames clip the Gateway switch warning
- [#216784](https://github.com/openclaw/openclaw/issues/216784) Logbook’s Today button stays clickable while returning from a past day
- [#216769](https://github.com/openclaw/openclaw/issues/216769) Control UI: Plugin catalog Retry can send two requests while pending
- [#216967](https://github.com/openclaw/openclaw/issues/216967) Durable processes lose their names after a Gateway restart
- [#216845](https://github.com/openclaw/openclaw/issues/216845) Long repository names cover the chevron in mobile PR Details
- [#216863](https://github.com/openclaw/openclaw/issues/216863) Long node invitation labels widen the Remote access page
- [#212313](https://github.com/openclaw/openclaw/issues/212313) Gemini: cleanSchemaForGemini strips additionalProperties, so dispatch_action args (every deferred tool) is uncallable on native Gemini
- [#217198](https://github.com/openclaw/openclaw/issues/217198) iOS: chat questions and approvals should share one decision card with a readable review
- [#217194](https://github.com/openclaw/openclaw/issues/217194) iOS: reading cells in sheets are drawn differently on each screen
- [#217169](https://github.com/openclaw/openclaw/issues/217169) iOS: floating sheet actions use different button styles
- [#217170](https://github.com/openclaw/openclaw/issues/217170) iOS chat: Gateway problems show as a top card or a dead-end strip instead of one status strip action
- [#217067](https://github.com/openclaw/openclaw/issues/217067) iOS redownloads chat images when the viewer reopens
- [#216676](https://github.com/openclaw/openclaw/issues/216676) [Feature]: Give messages more room in the Home sidebar
- [#217058](https://github.com/openclaw/openclaw/issues/217058) [Bug]: iOS chat gallery can display a photo under the wrong filename
- [#216376](https://github.com/openclaw/openclaw/issues/216376) [Bug]: Chat Find misses phrases crossing displayed session-link titles
- [#217155](https://github.com/openclaw/openclaw/issues/217155) Native Apple chat cache loses valid rows when one row is malformed
- [#206500](https://github.com/openclaw/openclaw/issues/206500) [Bug]: Queued follow-up turn is dropped for good on transient Codex preflight busy errors (no retry), 2026.11.10
- [#217020](https://github.com/openclaw/openclaw/issues/217020) iOS shows the Anthropic icon for models selected through ClawRouter
- [#217022](https://github.com/openclaw/openclaw/issues/217022) iOS asks for camera access before choosing how to pair a Gateway
- [#217032](https://github.com/openclaw/openclaw/issues/217032) iOS sidebar expands session families without a tap
- [#217051](https://github.com/openclaw/openclaw/issues/217051) iOS: completed photo albums show a load error for valid JPEG previews
- [#216977](https://github.com/openclaw/openclaw/issues/216977) iOS chat combines streaming text and Working into one row
- [#216820](https://github.com/openclaw/openclaw/issues/216820) [Bug]: Control UI gets stuck on Connect after reloading the owner tab with a Tailscale personal profile open
- [#216579](https://github.com/openclaw/openclaw/issues/216579) Android: Stop leaves a queued Swarm worker eligible to run
- [#217139](https://github.com/openclaw/openclaw/issues/217139) macOS Talk: "Shift to stop" setting actually listens for Right Option, not Shift
- [#215797](https://github.com/openclaw/openclaw/issues/215797) [Bug]: Existing-session uploads to remote Chrome report success without transferring file contents
- [#217017](https://github.com/openclaw/openclaw/issues/217017) Slack first-reply finals remain threaded after an acknowledgement in queued DMs and compact progress
- [#216983](https://github.com/openclaw/openclaw/issues/216983) scripts/install.sh --version main fails in a shallow release-tag clone
- [#217003](https://github.com/openclaw/openclaw/issues/217003) TUI reports “agent is busy” after reconnecting to a chat recreated under the same key
- [#207450](https://github.com/openclaw/openclaw/issues/207450) [Bug]: Control UI abandons an image send when the Gateway reconnects during attachment save
- [#217012](https://github.com/openclaw/openclaw/issues/217012) Gateway restart delivers expired main-session reminders more than three hours late
- [#216955](https://github.com/openclaw/openclaw/issues/216955) macOS Git reinstall starts a stopped Gateway after a release update
- [#217021](https://github.com/openclaw/openclaw/issues/217021) Worktree owner navigation E2E times out before opening the session
- [#213856](https://github.com/openclaw/openclaw/issues/213856) [Feature]: Context menu for automations in the sidebar
- [#216794](https://github.com/openclaw/openclaw/issues/216794) Knowledge Scribes start work even when the agent lacks required tools
- [#216828](https://github.com/openclaw/openclaw/issues/216828) Native child-settle resume loses the parent worker's assigned cwd
- [#216615](https://github.com/openclaw/openclaw/issues/216615) [Bug]: Failure alerts stay suppressed after an undelivered alert destination recovers
- [#214714](https://github.com/openclaw/openclaw/issues/214714) [Bug]: Latest assistant turn block renders without avatar or timestamp footer in Control UI
- [#216677](https://github.com/openclaw/openclaw/issues/216677) Add to Home agent does not stage a selection comment in the Home composer
- [#204138](https://github.com/openclaw/openclaw/issues/204138) [Feature]: Render native charts in Microsoft Teams messages
- [#216938](https://github.com/openclaw/openclaw/issues/216938) Deepgram Flux sends the shared auto language setting as an unsupported hint
- [#216077](https://github.com/openclaw/openclaw/issues/216077) Any HTTP path containing `/j/` (or ending in `/j`) is answered by the device-join route before hooks and plugin routes
- [#216793](https://github.com/openclaw/openclaw/issues/216793) Control UI: Worktrees tab does not match the Sessions hub list
- [#216682](https://github.com/openclaw/openclaw/issues/216682) Sessions: reaching the end of the list requires another click
- [#216685](https://github.com/openclaw/openclaw/issues/216685) Sessions shows unread activity for unrelated conversations
- [#215968](https://github.com/openclaw/openclaw/issues/215968) iOS repeats session metadata when loading large session lists
- [#216921](https://github.com/openclaw/openclaw/issues/216921) [Bug]: Linux saved Gateways ignore an explicit SSH port 22
- [#216037](https://github.com/openclaw/openclaw/issues/216037) Local Control UI asks to re-approve a paired browser after a platform change, but a new browser key on the same host pairs without asking
- [#217043](https://github.com/openclaw/openclaw/issues/217043) Pinning the default video model drops the selected Google account and returns 401

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 269,839 · **Open issues:** 55,094 · **Last push:** <1h ago

On December 10, 2026, Hermes Agent released two new canary versions: v1.0.0+canary.20261210T065530Z and v1.0.0+canary.20261210T022429Z, both supporting macOS on Apple Silicon. Significant merged features include a fix for the custom-root functionality, ensuring the HERMES_HOME directory is accurately identified, and an enhancement to the Cloud agent's Webapp that improves machine pass query transparency. Notably, a new issue was raised (#167188) regarding an agent's turn ending prematurely during a plan announcement, highlighting a potential oversight in tool-use enforcement and acknowledgment protocol. Additionally, several bugs were reported, including a recurring issue with the desktop version (#167381) that causes a local instance to run without an off switch.

#### 🚀 New Releases
- [canary.20261210T065530Z-v1.0.0](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261210T065530Z-v1.0.0) Hermes Agent canary canary.20261210T065530Z-v1.0.0
- [canary.20261210T022429Z-v1.0.0](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261210T022429Z-v1.0.0) Hermes Agent canary canary.20261210T022429Z-v1.0.0

#### ✅ Merged PRs
- [#167058](https://github.com/NousResearch/hermes-agent/pull/167058) fix(profiles): a custom-root HERMES_HOME spelled with .. finds its real root
- [#166506](https://github.com/NousResearch/hermes-agent/pull/166506) feat(cloud): a Cloud agent's Webapp tells the Portal who is asking for each machine pass

#### 🐛 New Issues
- [#167188](https://github.com/NousResearch/hermes-agent/issues/167188) Agent ends its turn on a plan announcement instead of acting (silent mid-task stall); ack guard doesn't fire once the turn has tool results; tool-use enforcement block not applied when model name is an alias `type/bug` `comp/agent` `area/config` `P2` 💬2
- [#167393](https://github.com/NousResearch/hermes-agent/issues/167393) [Bug]: api_server 401s every resolvable API_SERVER_KEY value on default and /p/<profile> routes — live gateway's expected key matches no documented source, even after fresh restart and fresh scope rebuild `type/bug` `comp/gateway` `area/auth` `area/config` 💬1
- [#167383](https://github.com/NousResearch/hermes-agent/issues/167383) Feature: /status should display the current reasoning effort level `type/feature` `comp/gateway` `platform/discord` `area/config` 💬1
- [#167381](https://github.com/NousResearch/hermes-agent/issues/167381) [Bug]: Desktop v1.0.0 always runs a local Hermes with no off switch, and lists it as a separate machine in the sidebar `type/bug` `area/config` `P2` `comp/desktop` 💬1
- [#167373](https://github.com/NousResearch/hermes-agent/issues/167373) [Bug]: Agent card chat count includes hidden sessions, promising "N chats" the list never shows `type/bug` `P2` `comp/desktop` `area/sessions` 💬1
- [#167369](https://github.com/NousResearch/hermes-agent/issues/167369) fix: rate-limit backoff counter reset every turn — exponential backoff never accumulates `type/bug` `comp/agent` `comp/gateway` `P2` 💬1
- [#167363](https://github.com/NousResearch/hermes-agent/issues/167363) [Feature]: Sync providers from default profile to existing profiles, and let users choose providers when creating a profile `type/feature` `comp/cli` `area/auth` `area/config` 💬1
- [#167358](https://github.com/NousResearch/hermes-agent/issues/167358) [Bug]: Desktop v1.0.0 — transcript messages keyed by position: partial replies, hidden interim answers, and useClientLookup → double-unmount renderer crashes `type/bug` `P1` `comp/desktop` `area/streaming` 💬1
- [#167394](https://github.com/NousResearch/hermes-agent/issues/167394) [Bug]: Website update caused Mixture of Agents's safety filter refused this request? `type/bug` `comp/agent` `P2`
- [#167395](https://github.com/NousResearch/hermes-agent/issues/167395) [Feature]: kanban — land completed worktree cards on a board trunk (done ≠ landed)
- [#167392](https://github.com/NousResearch/hermes-agent/issues/167392) [Bug]: Desktop onboarding provider list hides providers below the fold (no scrollbar or fade), so Google AI looks missing `type/bug` `P2` `comp/desktop` `desktop/settings`
- [#167390](https://github.com/NousResearch/hermes-agent/issues/167390) [Bug]: Desktop: images in a message with an @url/@file context block lose their thumbnails after reload `type/bug` `P2` `comp/desktop` `desktop/chat`
- [#167389](https://github.com/NousResearch/hermes-agent/issues/167389) [Bug]: Webapp (Android Chrome): tapping Send does nothing while the soft keyboard is open `type/bug` `P2` `comp/portal` `area/webapp`
- [#167387](https://github.com/NousResearch/hermes-agent/issues/167387) [Bug]: Windows MSIX: expose_cli fails on every Store update (ensure_install_launchers mkdirs <payload>/.hermes/bin in the read-only package), bin\hermes.exe goes stale `type/bug` `comp/cli` `P2` `area/install-update`
- [#167385](https://github.com/NousResearch/hermes-agent/issues/167385) Windows Desktop Market: Retry fails when external Python cannot launch bundled Git `type/bug` `P3` `comp/desktop` `os/windows`
- [#167382](https://github.com/NousResearch/hermes-agent/issues/167382) ACP sessions drop account-gated Codex models once the model cache passes its 1h TTL, so clients refuse the session's own model `type/bug` `comp/cli` `provider/openai` `P2`
- [#167379](https://github.com/NousResearch/hermes-agent/issues/167379) [Bug]: Desktop redesigned Connections page shows no MCP server connection status (classic shows a state dot per server) `type/bug` `tool/file` `tool/mcp` `P2`
- [#167378](https://github.com/NousResearch/hermes-agent/issues/167378) [Bug]: policy-only local receipts are a second dead zone — bare KeyError, no supported repair, and the manual fix is blocked for routed rows `type/bug` `comp/gateway` `P2` `area/sessions`
- [#167371](https://github.com/NousResearch/hermes-agent/issues/167371) [Bug]: google-workspace: with the docker backend, an expired token makes every call fail because saving the refreshed token raises `type/bug` `comp/tools` `backend/docker` `area/auth`
- [#167361](https://github.com/NousResearch/hermes-agent/issues/167361) copilot-acp: new agy session per model call, and compression.threshold not applied `type/perf` `comp/agent` `comp/acp` `area/config`
- [#167360](https://github.com/NousResearch/hermes-agent/issues/167360) Gateway: reset-aware fallback is skipped — the cached agent is evicted after a fallback turn, so every message retries a primary benched until a known reset `type/bug` `comp/gateway` `platform/telegram` `P2`
- [#167355](https://github.com/NousResearch/hermes-agent/issues/167355) [Bug]: ErrorBoundary misses useClientLookup Key-not-found fix from #164458 — persisted message ids still crash renderer `type/bug` `tool/file` `P2` `comp/desktop`
- [#167354](https://github.com/NousResearch/hermes-agent/issues/167354) Desktop sessions created under a profile namespace cannot be mutated on a host that launched that profile (503 storage_unavailable, receipt "route mismatch") `type/bug` `comp/gateway` `tool/file` `P2`
- [#167353](https://github.com/NousResearch/hermes-agent/issues/167353) [Bug]: Desktop "Worked for" fold hides a multi-paragraph mid-turn report `type/bug` `P2` `comp/desktop` `desktop/chat`
- [#167352](https://github.com/NousResearch/hermes-agent/issues/167352) [Bug]: Webapp shows Connected and Working after send, but no matching user turn is found in session history `type/bug` `comp/gateway` `P2` `area/sessions`
- [#167347](https://github.com/NousResearch/hermes-agent/issues/167347) [Feature]: Desktop: clear a chat's native notifications once that chat is opened `type/feature` `P3` `comp/desktop` `desktop/sessions`
- [#167345](https://github.com/NousResearch/hermes-agent/issues/167345) [Bug]: Desktop — /status output is a client-local system row that re-anchors to the bottom of the transcript as the chat grows, with no way to dismiss it `type/bug` `P2` `comp/desktop` `desktop/chat`
- [#167344](https://github.com/NousResearch/hermes-agent/issues/167344) [Bug][Desktop] New-session draft row renders outside its project, then jumps into it after the first message `type/bug` `P2` `comp/desktop` `area/sessions`
- [#167337](https://github.com/NousResearch/hermes-agent/issues/167337) Add a read-only reviewer preflight for the selected Desktop session `type/feature` `comp/gateway` `P3` `area/webapp`
- [#167335](https://github.com/NousResearch/hermes-agent/issues/167335) [Bug]: HF model browser lists imatrix calibration files and marks sub-4-bit builds "Fits your GPU" with no quality warning `type/bug` `comp/cli` `P2` `comp/desktop`
- [#167334](https://github.com/NousResearch/hermes-agent/issues/167334) Desktop (redesign): add a flat "Recent chats" view / Group by option to the sidebar `type/feature` `P3` `comp/desktop` `area/sessions`

#### 🔒 Closed Issues
- [#167383](https://github.com/NousResearch/hermes-agent/issues/167383) Feature: /status should display the current reasoning effort level
- [#167381](https://github.com/NousResearch/hermes-agent/issues/167381) [Bug]: Desktop v1.0.0 always runs a local Hermes with no off switch, and lists it as a separate machine in the sidebar
- [#167373](https://github.com/NousResearch/hermes-agent/issues/167373) [Bug]: Agent card chat count includes hidden sessions, promising "N chats" the list never shows

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,590 · **Open issues:** 12,179 · **Last push:** <1h ago

On December 10, 2026, vLLM did not have any new releases but saw significant activity with several merged pull requests. Noteworthy bug fixes include support for generic PyTorch streams in PyNccl and enhancements to the Rust frontend for tracking decision requests in server load. Additionally, improvements to KV Offload's latency measurement and fixes to prevent CoW hazards in BlockPool were implemented. Among the newly reported issues, a critical problem was identified where the NixlConnector maintains a dead prefill's GPU memory, resulting in startup failures for replacement engines, highlighting ongoing challenges with GPU memory management.

#### ✅ Merged PRs
- [#70504](https://github.com/vllm-project/vllm/pull/70504) [Bugfix][Distributed] Support generic PyTorch streams in PyNccl
- [#73067](https://github.com/vllm-project/vllm/pull/73067) [Bugfix][Rust Frontend] Track decision requests in server load
- [#73336](https://github.com/vllm-project/vllm/pull/73336) [Recipe] Drop `rust_frontend: unsupported` from Flint and ERNIE-5.5-Flash
- [#72608](https://github.com/vllm-project/vllm/pull/72608) [KV Offload] Default cpu hint lease ids to the request session id
- [#73152](https://github.com/vllm-project/vllm/pull/73152) [Bugfix][KV Offload] Measure tier store latency to completion, not to the next poll
- [#70473](https://github.com/vllm-project/vllm/pull/70473) [Bugfix][Inkling2] Defer same-step prefix hits on short-conv state
- [#68147](https://github.com/vllm-project/vllm/pull/68147) [MoE] Support llm-compressor MoNE checkpoints with compact expert execution
- [#69899](https://github.com/vllm-project/vllm/pull/69899) [Bugfix][Core] Track unmaterialized blocks in BlockPool to prevent same-step CoW hazards
- [#69266](https://github.com/vllm-project/vllm/pull/69266) [ROCm][Perf] QSA: run FP8 K/V sparse attention as FP8 MFMA on gfx942 and gfx950
- [#69037](https://github.com/vllm-project/vllm/pull/69037) [Bugfix][Muse] Keep MegaMoE expert storage across direct weight reloads
- [#71249](https://github.com/vllm-project/vllm/pull/71249) [ROCm][Bugfix] Keep the amd-kernels serving transient free without the extensible KV cache
- [#72604](https://github.com/vllm-project/vllm/pull/72604) [XPU] Make the torch.cuda.Event shim a class so Event annotations evaluate
- [#72649](https://github.com/vllm-project/vllm/pull/72649) [Perf][Model] Ergo: TRT-LLM MoE below 288 tokens, MegaMoE on the same MXFP4 weights above
- [#72963](https://github.com/vllm-project/vllm/pull/72963) [XPU][CI] Add retry for docker pull
- [#52962](https://github.com/vllm-project/vllm/pull/52962) [Mamba] Add INT8/FP8 Mamba2 SSM cache dtypes for FlashInfer ReplaySSM
- [#73234](https://github.com/vllm-project/vllm/pull/73234) [CI] Fix decode inputs in DCP routed-expert comparisons
- [#61733](https://github.com/vllm-project/vllm/pull/61733) [Bugfix] Reject prompts that cannot be scheduled without chunked prefill
- [#72237](https://github.com/vllm-project/vllm/pull/72237) [Bugfix][Multimodal] Validate per-item embedding sizes in chat merge
- [#72296](https://github.com/vllm-project/vllm/pull/72296) [KV Transfer] Connector-agnostic KV checksums for P/D disaggregation
- [#69655](https://github.com/vllm-project/vllm/pull/69655) [Perf][Batch Invariance] Optimize tiling and K-loop for batch-invariant BMM on CUDA
- [#71322](https://github.com/vllm-project/vllm/pull/71322) [EPD] Support Llama 4 image metadata-only inputs
- [#69091](https://github.com/vllm-project/vllm/pull/69091) [Recipes Tool][XPU] Enable Intel Arc Pro B70 with extensible hardware detection backends and sweep tuning
- [#73195](https://github.com/vllm-project/vllm/pull/73195) [Recipe] Add MiniMax M3.1 MI355X UMBP SSD preset
- [#69938](https://github.com/vllm-project/vllm/pull/69938) [CPU] Honour a per-group weight in rms_norm
- [#73273](https://github.com/vllm-project/vllm/pull/73273) [Recipe] Muse Spark Open: keep prefix caching on for AMD
- [#71444](https://github.com/vllm-project/vllm/pull/71444) [Build] Make SM107-only builds work on Rubin
- [#73057](https://github.com/vllm-project/vllm/pull/73057) [Perf][Qwen4Exp] Enable CuTe-DSL skinny GEMM on SM80 and add Qwen4-35B-A3B plans
- [#60911](https://github.com/vllm-project/vllm/pull/60911) [ROCm][Bugfix] Fix mixed-ROCm import crash while preserving GPU profiling
- [#72401](https://github.com/vllm-project/vllm/pull/72401) [Rust Frontend] Add `VLLM_USE_RUST_FRONTEND=auto` to choose the frontend per configuration
- [#72039](https://github.com/vllm-project/vllm/pull/72039) [Multimodal][CUDA Graph] Add encoder CUDA graph support for Llama-3.1-Nemotron-Nano-VL
- [#71660](https://github.com/vllm-project/vllm/pull/71660) [KV Offload] Drain a finished request's unstored tail
- [#73004](https://github.com/vllm-project/vllm/pull/73004) [XPU] Honor explicit ViT attention backend for float32
- [#72965](https://github.com/vllm-project/vllm/pull/72965) [Bugfix][Frontend] Stop reporting the internal sample of echo-only completions
- [#71152](https://github.com/vllm-project/vllm/pull/71152) [Perf][Startup] Warm up each MRV2 CUDA graph regime once
- [#72683](https://github.com/vllm-project/vllm/pull/72683) [Bugfix][EC] Drop the P2P keep-alive once engine shutdown is requested
- [#73043](https://github.com/vllm-project/vllm/pull/73043) [XPU][CI] Initialize checkpoint weights in the LiLiCorr loading test
- [#73193](https://github.com/vllm-project/vllm/pull/73193) [CI] Run DGX Spark smoke and GSM8K steps from repository root
- [#73162](https://github.com/vllm-project/vllm/pull/73162) [Qwen4][ROCm] Remove torch.compile

#### 🐛 New Issues
- [#73115](https://github.com/vllm-project/vllm/issues/73115) [Bug]: NixlConnector keeps a dead prefill's GPU memory mapped on MNNVL (cuda_ipc), so a replacement engine on the same GPUs fails to start `bug` 💬7
- [#73289](https://github.com/vllm-project/vllm/issues/73289) [Bug]: Ray Serve LLM, 2 replicas on a 2-GPU node: second replica fails with "CUDA driver error: invalid argument" (compile cache keyed by rank only, RayExecutorV2 runs it on cuda:1) 💬5
- [#73163](https://github.com/vllm-project/vllm/issues/73163) [RFC]: Reject invalid Chat Completions requests before rendering 💬4
- [#73184](https://github.com/vllm-project/vllm/issues/73184) [RFC]: Live engine reconfiguration: hot reload and planned warm restart `rocm` `RFC` `quantization` 💬4
- [#73267](https://github.com/vllm-project/vllm/issues/73267) [Bug]: Data parallel + --quantization fp8 on MoE: garbage output, then AssertionError 1 != N in all_gatherv (naive DP dispatch gathers the per-tensor scale) `quantization` 💬3
- [#73240](https://github.com/vllm-project/vllm/issues/73240) [Bug]: Rust frontend's default tiktoken backend (riptoken 0.3.0) gives different token ids for text pieces of 500+ bytes (Kimi-K3, Qwen4-35B-A3B) `qwen` `rust` `kimi` 💬3
- [#73166](https://github.com/vllm-project/vllm/issues/73166) [Bug][ROCm] QuickReduce's default BF16->FP16 cast collapses speculative-decoding acceptance (DSpark, 8x MI325X) `rocm` `quantization` 💬3
- [#73354](https://github.com/vllm-project/vllm/issues/73354) [Bug]: Mistral v11 tool calls with [CALL_ID] get the call ID glued onto the function name `tool-calling` `mistral` 💬2
- [#73337](https://github.com/vllm-project/vllm/issues/73337) [Bug]: vllm 0.35.0 not support tools call qwen4 `bug` `tool-calling` `qwen` 💬2
- [#73134](https://github.com/vllm-project/vllm/issues/73134) [Feature][ROCm]: Native MXFP6 W6A16 MoE experts on gfx950 (Quark OCP MX) `rocm` 💬2
- [#73114](https://github.com/vllm-project/vllm/issues/73114) [Bug]: Inkling 2 can't take weight updates: direct reload refuses it, layerwise reload fails `rl` `inkling` 💬2
- [#73116](https://github.com/vllm-project/vllm/issues/73116) [Bug]: Dense W4A8-FP8 (CutlassW4A8LinearKernel) on Hopper: weight shuffle crashes / reads out of bounds when the per-GPU K is not a multiple of 256 (e.g. TP=8) `quantization` 💬2
- [#73104](https://github.com/vllm-project/vllm/issues/73104) [Bug]: [XPU][Qwen4Exp]: Engram `cpu_offload` at TP=2 takes ~57 GiB of host RAM for a 19 GiB PLE table (3x) `bug` `intel-gpu` `qwen` 💬2
- [#73091](https://github.com/vllm-project/vllm/issues/73091) [Bug]: enable_weights_track exempts every linear-layer parameter on unquantized models `bug` `quantization` 💬2
- [#73326](https://github.com/vllm-project/vllm/issues/73326) [Bug]: `DeepseekV32Tokenizer.apply_chat_template()` prepends a duplicate empty `system` message when `tools` are passed alongside an existing `system` message, inverting system prompt and tool definitions `bug` `tool-calling` `deepseek` 💬1
- [#73328](https://github.com/vllm-project/vllm/issues/73328) [Bug]: `BaseThinkingReasoningParser` and `HYV4ReasoningExtractor` leak raw `<think>` start token into `delta.reasoning` in streaming mode on multi-token deltas `bug` `tool-calling` 💬1
- [#73151](https://github.com/vllm-project/vllm/issues/73151) [Bug][KV Offload]: Tiering back-pressure counts poll lag as fs store latency and drops stores on a healthy disk `rocm` 💬1
- [#73327](https://github.com/vllm-project/vllm/issues/73327) [Bug]: `granite_thinking_config()` inherits ChatML `turn_boundary_tokens` (`<|im_start|>`, `<|im_end|>`) from `nemotron_v3_config()` instead of Granite role boundary tokens, breaking prompt-closed and multi-turn reasoning detection `bug` `tool-calling` 💬1
- [#73317](https://github.com/vllm-project/vllm/issues/73317) [Bug]: [CPU Backend] OOM during Prompt Logprobs Triton JIT warmup due to excessive memory consumption `bug` `cpu` `quantization` 💬1
- [#73340](https://github.com/vllm-project/vllm/issues/73340) [Feature]: Native MXFP6 W6A16 MoE experts on gfx942 (MI300) `rocm` 💬1
- [#73245](https://github.com/vllm-project/vllm/issues/73245) [Feature]: Report the resolved KV cache block size on a /v1 endpoint 💬1
- [#73198](https://github.com/vllm-project/vllm/issues/73198) [Bug] The amazon-fmr-ergo image ships an LMCache version whose connector can't load, which turns off the hybrid KV cache manager `kv-connector` `kv-cache-manager` 💬1
- [#73219](https://github.com/vllm-project/vllm/issues/73219) [Bug]: Multi-node launch (`--nnodes > 1`) crashes with `ZeroDivisionError` instead of `ValidationError` when `tp=0`, `pp=0`, or `pcp=0` `bug` 💬1
- [#73159](https://github.com/vllm-project/vllm/issues/73159) [RFC]: Decouple Adaptive Verification from Linear and Tree Speculation 💬1
- [#73149](https://github.com/vllm-project/vllm/issues/73149) [Bug]: FlashInfer sampler and Triton top-k/top-p disagree on tied logits, so spec decoding and batch neighbors change the sampling distribution `bug` 💬1
- [#73173](https://github.com/vllm-project/vllm/issues/73173) [Feature]: Batch invariance for hybrid GDN models (Qwen3-Next / Qwen3.5 / Qwen4): the GDN chunked prefill is exact only on 64-token splits, and VLLM_BATCH_INVARIANT rejects GDN_ATTN `qwen` `batch-invariance` 💬1
- [#73129](https://github.com/vllm-project/vllm/issues/73129) [Bug]: --shutdown-timeout drain is per node for a multi-node DP/EP engine: ranks on the other node hang, and in-flight requests fail `bug` 💬1
- [#73150](https://github.com/vllm-project/vllm/issues/73150) [Bug][KV Offload]: Tiering back-pressure counts poll lag as fs store latency and drops stores on a healthy disk `rocm` 💬1
- [#73137](https://github.com/vllm-project/vllm/issues/73137) [Feature]: Native MXFP6 W6A16 linear on MI300 (gfx942) `rocm` 💬1
- [#73103](https://github.com/vllm-project/vllm/issues/73103) [Bug]: `Granite4ToolParser` fails to extract tool calls and leaks broken JSON/`</tool_call>` fragments in streaming when a string argument contains `</tool_call>` `bug` `tool-calling` 💬1
- [#73344](https://github.com/vllm-project/vllm/issues/73344) [RFC][Design Sharing]: Adapting MoonEP Load Balancing for Inference on vLLM Ascend `RFC` `quantization`
- [#73347](https://github.com/vllm-project/vllm/issues/73347) [Bug]: DeepSeek-V4.1-Flash deterministic full-vocab Logit NaNs (129280/129280) on DP rank 1 with TP4xDP2 + EP8 on SM120 (V2 ModelRunner + Sequence Parallel) `bug` `deepseek` `quantization`
- [#73279](https://github.com/vllm-project/vllm/issues/73279) [Bug]: DeepSeek V3/V3.1 streaming drops a tool call when the end tag shares a delta with the name or argument start `tool-calling` `deepseek`
- [#73262](https://github.com/vllm-project/vllm/issues/73262) [Bug]: `ImageProcessorItems.get_image_size()` misclassifies narrow PyTorch CHW image tensors (`width in {1, 3, 4}`) as HWC and returns corrupted dimensions `bug`
- [#73259](https://github.com/vllm-project/vllm/issues/73259) [Bug]: gpt-oss with --moe-backend triton crashes with an illegal memory access on Blackwell `gpt-oss`
- [#73130](https://github.com/vllm-project/vllm/issues/73130) [Feature][ROCm]: Migrate off torch.compile on Qwen4 `feature request` `rocm` `torch.compile` `qwen`
- [#73238](https://github.com/vllm-project/vllm/issues/73238) [Bug]: min_tokens + allowed_token_ids can emit token 0 outside the allowlist `bug`
- [#73155](https://github.com/vllm-project/vllm/issues/73155) [Bug]: FP8 MoE + `--enable-lora` + `--data-parallel-size 2`: start-up crash `AssertionError: Unsupported lhs dtype fp8e4nv` in the fused MoE LoRA shrink kernel (LoRA gets the FP8-quantized hidden states) `quantization`
- [#73220](https://github.com/vllm-project/vllm/issues/73220) [Bug]: `PEFTHelper.from_dict()` raises unhandled `TypeError` on non-numeric `lora_alpha` (e.g. `[]`), returning HTTP 500 on `/v1/load_lora_adapter` `bug`
- [#73207](https://github.com/vllm-project/vllm/issues/73207) [Bug]: [Spec Decode] HiSparse "row mapping exceeds staging capacity" with MTP speculative decoding on long prompts `bug` `speculative-decoding`
- [#73206](https://github.com/vllm-project/vllm/issues/73206) [Bug]: [KV Offload] HiSparse + OffloadingConnector refuses to start on non-MLA models: KV cache layout mismatch (BLHNC vs BLNHC) `bug`
- [#73201](https://github.com/vllm-project/vllm/issues/73201) [RFC]: Key reusable KV by weight version so replicas on different weights can share a KV tier
- [#73102](https://github.com/vllm-project/vllm/issues/73102) [Bug]: `DotsToolParser` fails on nested `</dots_function_call>` in arguments and silently strips/mutates tags in streaming mode `bug` `tool-calling`
- [#73093](https://github.com/vllm-project/vllm/issues/73093) [Bug]: Inkling 2 fails on Rubin (SM107) since FlashInfer 0.7.6: SM107 NVFP4/MXFP8 expert GEMMs missing from flashinfer-cubin `inkling`
- [#73088](https://github.com/vllm-project/vllm/issues/73088) RFC: quantized paged KV backend (INT4/INT2, prefix-sharing) — measured 4× KV capacity + 1.78× decode speedup on T4 (HL-HexCore) `quantization`

#### 🔒 Closed Issues
- [#42770](https://github.com/vllm-project/vllm/issues/42770) [RFC]: Changes in vLLM Model Development
- [#42363](https://github.com/vllm-project/vllm/issues/42363) [Bug]: EngineDeadError with Kimi-K2.6 model using vLLM 0.20.2
- [#39202](https://github.com/vllm-project/vllm/issues/39202) [Bug]: Crash on Transcription (size for tensor a must match the size of tensor b) with reproduce
- [#44081](https://github.com/vllm-project/vllm/issues/44081) [Bug]: v0.22.0 fails to load nvidia/Qwen3.6-35B-A3B-NVFP4: lm_head.input_scale not registered
- [#44335](https://github.com/vllm-project/vllm/issues/44335) [Installation]: libcudart.so.13 required when torch-backend=cu129 on vllm v0.22.0
- [#70043](https://github.com/vllm-project/vllm/issues/70043) [Bug]: Inkling 2: copies of a prompt in one batch differ run to run with prefix caching on
- [#42017](https://github.com/vllm-project/vllm/issues/42017) [Bug]: GPU memory not being freed after vLLM crash
- [#39451](https://github.com/vllm-project/vllm/issues/39451) [Feature]: Support sparse in-place weight updates in weight transfer API
- [#71494](https://github.com/vllm-project/vllm/issues/71494) [Bug]: FlashInfer metadata builder: paged_kv_indptr staging buffer can be overwritten by the next step while its async H2D copy is still in flight
- [#72984](https://github.com/vllm-project/vllm/issues/72984) [Bug]: `_get_lora_b_ptr` omits `offset_start` from `_LORA_B_PTR_DICT` cache key, and `_lora_expand_fp8` hardcodes `CAST_TYPE = False` on FP32 shrink inputs
- [#42632](https://github.com/vllm-project/vllm/issues/42632) [Feature]: Async cudaHostRegister in SimpleCPUOffloadConnector to unblock startup
- [#42109](https://github.com/vllm-project/vllm/issues/42109) [RFC]: Disaggregated Speculative Decoding with Standalone Parallel Draft Model
- [#42058](https://github.com/vllm-project/vllm/issues/42058) [Performance]: Quantized KV Cache Throughput/TTFT/TPOT slower?
- [#44250](https://github.com/vllm-project/vllm/issues/44250) LMCache MP external KV cache key omits LoRA identity, allowing cross-adapter KV hits
- [#42107](https://github.com/vllm-project/vllm/issues/42107) [Performance]: Remove duplicate cudagraph capture in elastic EP
- [#42063](https://github.com/vllm-project/vllm/issues/42063) [Bug]: Engine hangs indefinitely during model weight loading for nvidia/Qwen3.5-397B-A17B-NVFP4 on Blackwell GPUs (RTX PRO 6000) with TP=4
- [#40952](https://github.com/vllm-project/vllm/issues/40952) [Bug]: Running DeepSeek-V4 fails with CUDA error: unspecified launch failure in synchronize_input_prep
- [#42488](https://github.com/vllm-project/vllm/issues/42488) [Bug]: LoRA on AWQ-quantized Llama-3.1-8B / Llama-3.2-3B produces degenerate output (same LoRA infra works on AWQ Mistral and on FP8 / BF16 Llama)
- [#42371](https://github.com/vllm-project/vllm/issues/42371) [Bug]: SimpleCPUOffloadConnector: requests stuck in Waiting (Running=0) under sustained load / CPU offload
- [#42354](https://github.com/vllm-project/vllm/issues/42354) [Bug]: Distributed inference hanging on a 2 node DGX spark cluster with Mistral 3.5 Medium 128B with TP=2
- [#72062](https://github.com/vllm-project/vllm/issues/72062) [Doc]: Add clearer OOM troubleshooting guidance for --gpu-memory-utilization and --max-model-len
- [#73114](https://github.com/vllm-project/vllm/issues/73114) [Bug]: Inkling 2 can't take weight updates: direct reload refuses it, layerwise reload fails
- [#63615](https://github.com/vllm-project/vllm/issues/63615) allocate_kv_cache raises StopIteration when a PP rank owns none of a KV group's layers
- [#52715](https://github.com/vllm-project/vllm/issues/52715) [Bug]: GPTQ MoE with `group_size: -1` crashes in `MoeWNA16Method.create_weights` (reached via the ROCm Marlin fallback)
- [#73151](https://github.com/vllm-project/vllm/issues/73151) [Bug][KV Offload]: Tiering back-pressure counts poll lag as fs store latency and drops stores on a healthy disk
- [#70055](https://github.com/vllm-project/vllm/issues/70055) [Bug]: HiSparse completes a wasted host import after the request is aborted
- [#72478](https://github.com/vllm-project/vllm/issues/72478) [Bug][KV Offload][P2P] ClientRole asserts on shared kv_request_id state; ownership check from #69587 can be bypassed after session-admission failure
- [#71015](https://github.com/vllm-project/vllm/issues/71015) [Bug]: HYV3 tool parser crashes when tool properties are not a dict
- [#73150](https://github.com/vllm-project/vllm/issues/73150) [Bug][KV Offload]: Tiering back-pressure counts poll lag as fs store latency and drops stores on a healthy disk
- [#73130](https://github.com/vllm-project/vllm/issues/73130) [Feature][ROCm]: Migrate off torch.compile on Qwen4
- [#72247](https://github.com/vllm-project/vllm/issues/72247) [Bug]: `ErgoResidual.process_weights_after_loading` reallocates buffer tensors out of place, leaving captured CUDA graphs with dangling pointers after weight reload

### SGLang (`sgl-project/sglang`)

**Stars:** 39,651 · **Open issues:** 8,366 · **Last push:** <1h ago

On December 10, 2026, there were no new releases for SGLang. Significant merges included several performance improvements for AMD hardware, such as enabling native BF16 convolutions and optimizing memory usage for diffusion models under ROCm. Additionally, fixes were made for various components, like ensuring proper handling of vocab sizes in test fixtures and addressing issues with attention mechanisms. A noteworthy new issue emerged related to a CUDA illegal memory access in the Qwen3.6 model when specific parameters were used, prompting concerns about server stability during load.

#### ✅ Merged PRs
- [#56332](https://github.com/sgl-project/sglang/pull/56332) [Fix] checkpoint: Hold requests in the scheduler while the KV cache is released
- [#56955](https://github.com/sgl-project/sglang/pull/56955) [Test] [NPU] npu: Only retain accuracy tests for the deepseek-v4-pro model and remove disabled off-CP/off-DSpark variants
- [#53042](https://github.com/sgl-project/sglang/pull/53042) [Perf] [AMD] diffusion: Run ROCm Wan VAE Conv3d as native BF16 conv3d behind SGLANG_ROCM_VAE_NATIVE_CONV3D
- [#53047](https://github.com/sgl-project/sglang/pull/53047) [Perf] [AMD] diffusion: Route Wan BF16 head-dim-128 attention to MHA v4 on ROCm behind SGLANG_ROCM_MHA_V4
- [#53044](https://github.com/sgl-project/sglang/pull/53044) [Perf] [AMD] diffusion: Add opt-in FP32 Triton LayerNorm scale/shift for Wan on ROCm behind SGLANG_ROCM_TRITON_NORM_SCALE_SHIFT
- [#56964](https://github.com/sgl-project/sglang/pull/56964) [Fix] [MLX] tests: Set vocab size in runner fixtures
- [#47973](https://github.com/sgl-project/sglang/pull/47973) [Fix] attention: Use int64 token offsets in layernorm_gated and fused_qk_rmsnorm_rope_gate
- [#55629](https://github.com/sgl-project/sglang/pull/55629) [CI] [AMD] amd-ci: Print pip freeze in every job log
- [#56967](https://github.com/sgl-project/sglang/pull/56967) [Doc] [AMD] cookbook: Align DeepSeek-V4.1-Flash MI355X AgentX with InferenceX #5503
- [#50718](https://github.com/sgl-project/sglang/pull/50718) [Perf] [NVIDIA] moe: Reduce Marlin alignment launches for medium decode batches
- [#55826](https://github.com/sgl-project/sglang/pull/55826) [Fix] [NVIDIA] gemm: Call quack gemm(out=) instead of the removed gemm_out
- [#56419](https://github.com/sgl-project/sglang/pull/56419) [Fix] docker: Set SGLANG_RUST_BUILD_MODE=never in the cu134 runtime stage
- [#55127](https://github.com/sgl-project/sglang/pull/55127) [Fix] diffusion/loader: Load safetensors onto out-of-tree devices
- [#53536](https://github.com/sgl-project/sglang/pull/53536) [Fix] diffusion/cache: Propagate runtime CFG mode to Cache-DiT
- [#54062](https://github.com/sgl-project/sglang/pull/54062) [Fix] diffusion/ltx2: Stream the LTX-2 DiT in auto mode when it does not fit the GPU
- [#46648](https://github.com/sgl-project/sglang/pull/46648) [Perf] [AMD] DFlash: draft split-KV sliding-window verify kernel
- [#53607](https://github.com/sgl-project/sglang/pull/53607) [Fix] moe: Write the route-quant padded-rows flag only when it is set
- [#55410](https://github.com/sgl-project/sglang/pull/55410) [Fix] responses: Reject malformed tool arguments in caller-supplied input
- [#55733](https://github.com/sgl-project/sglang/pull/55733) [Refactor] pd: Parse NIXL legacy control messages into typed structs
- [#56984](https://github.com/sgl-project/sglang/pull/56984) [CI] npu: Add artifact relay for multimodal diffusion coverage data
- [#56835](https://github.com/sgl-project/sglang/pull/56835) [Feat] hicache: Fetch hinted SWA/Mamba state from KVCR peers
- [#48173](https://github.com/sgl-project/sglang/pull/48173) [Feat] [AMD] diffusion: Add MXFP6 and A6W4 online GEMM quantization
- [#47477](https://github.com/sgl-project/sglang/pull/47477) [Perf] [AMD] diffusion: Use the AITER one-sequence batch path on gfx942
- [#56893](https://github.com/sgl-project/sglang/pull/56893) [Fix] cli: Call the Guide's renamed default-mode helper in the nightly launch test
- [#54622](https://github.com/sgl-project/sglang/pull/54622) [Feat] super_node_sharing: add UnifiedCacheLinker peer-sharing hooks, prefetch dedup fix, and supernode metadata plumbing (2/N)
- [#56929](https://github.com/sgl-project/sglang/pull/56929) [Test] [NPU] glm5.3: add HiCache L3 Mooncake storage to DCP and PCP accuracy cases
- [#56937](https://github.com/sgl-project/sglang/pull/56937) [Fix] scheduler: Refuse a second chunked request on the `ignore_eos` admission path

#### 🐛 New Issues
- [#56751](https://github.com/sgl-project/sglang/issues/56751) [Bug] Qwen3.6-35B-A3B, TP2 + `--attn-dp-size 2` + `--ep-size 2` + NEXTN: CUDA illegal memory access in `causal_conv1d_fn` (GDN prefill, breakable prefill CUDA graph) kills the server under load, 4 of 18 launches 💬4
- [#56825](https://github.com/sgl-project/sglang/issues/56825) [Feature] Unified memory: a sliding-window DFLASH drafter is cached like full attention, and a second window falls off the Rust radix tree 💬1
- [#56968](https://github.com/sgl-project/sglang/issues/56968) [Bug] Qwen4-35B-A3B on A100 (SM80): QSA sparse attention falls into FlashAttention CuTe and fails with MLIR crd2idx error 💬1
- [#56940](https://github.com/sgl-project/sglang/issues/56940) [Bug] /v1/responses streaming returns an extra whitespace-only assistant message before tool calls 💬1
- [#56832](https://github.com/sgl-project/sglang/issues/56832) [Feature] observability: Offload high-frequency Prometheus /metrics scraping off the Python asyncio event loop 💬1
- [#56764](https://github.com/sgl-project/sglang/issues/56764) [Bug] `--enable-symm-mem` + `--enable-torch-compile` (TP2): decode CUDA graph capture fails at the first compiled batch size with `endAllocatePool: not currently recording to mempool_id` 💬1
- [#56747](https://github.com/sgl-project/sglang/issues/56747) [Bug] Qwen3.6-35B-A3B, TP4 + `--ep-size 4` + `--enable-torch-compile`: greedy answers turn to garbage after the first token whenever decode runs at batch size 1 💬1
- [#56708](https://github.com/sgl-project/sglang/issues/56708) [Feature] Support black-forest-labs/flung-8b (language flow model) 💬1
- [#56996](https://github.com/sgl-project/sglang/issues/56996) [Feature] mem_cache: Stable read-only PoolView bridge for KV cache consumers
- [#56990](https://github.com/sgl-project/sglang/issues/56990) [Bug] DSpark: a prefill that fits in free request slots can wait for the decode batch to drain
- [#56988](https://github.com/sgl-project/sglang/issues/56988) [Bug] dp: Server stops dispatching after a DP rank fails with --load-balance-method total_requests/total_tokens
- [#56971](https://github.com/sgl-project/sglang/issues/56971) [Feature] Honour an explicit speculative_use_rejection_sampling=False on HIP
- [#56946](https://github.com/sgl-project/sglang/issues/56946) [Feature] simulator: Model decode-side radix cache reuse in PD disaggregation
- [#56938](https://github.com/sgl-project/sglang/issues/56938) [Performance] v1.0.0: Humming indexed decode loses 33% throughput per GPU from EP4 to EP8 at fixed local batch on H20
- [#56902](https://github.com/sgl-project/sglang/issues/56902) [CI] test_fp32_lm_head and base-a-test-cpu broke on main: caused by #54346, #55191, #55193 (all fixed)
- [#56924](https://github.com/sgl-project/sglang/issues/56924) dgx spark CI in sglang
- [#56916](https://github.com/sgl-project/sglang/issues/56916) [Bug] Fix w13_scales size_k in AWQMoEKernel / CompressedTensorsWNA16MoE and add 128-tile padding for AWQ Marlin MoE
- [#56891](https://github.com/sgl-project/sglang/issues/56891) [Bug] Qwen4-35B-A3B EAGLE (NEXTN) verify crashes with "invalid resource handle" on SM89 (L20)
- [#56873](https://github.com/sgl-project/sglang/issues/56873) [Bug] [AMD] v1.0.0 MI300X image: routed-expert swiglu_limit not applied (bundled aiter 581579ab); fixed on main
- [#56860](https://github.com/sgl-project/sglang/issues/56860) [Bug] Successful /health probes produce error spans ("have unclosed span, auto closed") when tracing is enabled
- [#56830](https://github.com/sgl-project/sglang/issues/56830) [Feature] Fail closed after a partial online weight update and report the update state
- [#56820](https://github.com/sgl-project/sglang/issues/56820) [Bug] --prefill-decode-interval-min-bs checked per-rank under DP attention causes cluster-wide ITL collapse
- [#56819](https://github.com/sgl-project/sglang/issues/56819) [Bug] PrefillDelayer legacy mode delays peer DP ranks and local tail budget during mandatory mid-chunk extend passes
- [#56817](https://github.com/sgl-project/sglang/issues/56817) [Bug] [Perf] attention: Triton grouped decode stage 1 is up to 82% slower since #47410 (FP8 KV, GB200)
- [#56787](https://github.com/sgl-project/sglang/issues/56787) Validate tokenized Generate input IDs before GPU dispatch
- [#56760](https://github.com/sgl-project/sglang/issues/56760) [Feature] [NPU] Overlap full decode graph submission with the FIA KV-length update on Ascend
- [#56753](https://github.com/sgl-project/sglang/issues/56753) [Feature] [HiSim] Virtual-time cache-event propagation delay for native cache-aware routing

#### 🔒 Closed Issues
- [#11857](https://github.com/sgl-project/sglang/issues/11857) [Roadmap] Pipeline parallelism roadmap
- [#21703](https://github.com/sgl-project/sglang/issues/21703) [Roadmap] Prefill-Decode Disaggregation Roadmap (2026 Q2)
- [#51626](https://github.com/sgl-project/sglang/issues/51626) [Perf] Triton MoE is 5–8× slower than flashinfer_cutlass for Nemotron 3 Nano FP8 at TP8 on H100
- [#43413](https://github.com/sgl-project/sglang/issues/43413) [Bug] `--enable-deterministic-inference` does not make hybrid Mamba2 models (granite-4.0-h) batch-invariant
- [#42653](https://github.com/sgl-project/sglang/issues/42653) [Bug] `--enable-unified-memory` on a hybrid-SWA model kills the scheduler, `alloc_token_slots` raises "Out of memory"
- [#42917](https://github.com/sgl-project/sglang/issues/42917) [Bug] Qwen3.8-27B compressed-tensors W4A16 (int4, symmetric, group 128) serves with degraded quality on 0.5.19-0.5.21 (wikitext PPL 9.98 vs 6.05 on vLLM, same checkpoint)
- [#43402](https://github.com/sgl-project/sglang/issues/43402) [Bug] CUDA VMM multimodal transport slice leaks when a request is aborted while still queued
- [#43379](https://github.com/sgl-project/sglang/issues/43379) [Feature] [Diffusion] Support LingBot-VLA 2.0
- [#56042](https://github.com/sgl-project/sglang/issues/56042) [Bug] [CI] test_disaggregation_unified_memory_swa fails on H100 since gpt-oss moved to the Marlin MXFP4 MoE on SM90
- [#50131](https://github.com/sgl-project/sglang/issues/50131) [Bug] Responses: malformed tool arguments in supplied conversation history become {}
- [#46390](https://github.com/sgl-project/sglang/issues/46390) [Bug] multimodal_gen: cross-node pure-Ulysses H3 serve (1 GPU/node x 4 nodes) freezes at the first distributed generation - /health never binds with --warmup-mode off, 0% GPU on all ranks, zero errors
- [#43609](https://github.com/sgl-project/sglang/issues/43609) Opt-in request security middleware for the HTTP server (rate limiting, IP lists, payload screening)
- [#43588](https://github.com/sgl-project/sglang/issues/43588) [Bug] PP>1 (GLM-5.3/DSA): intermittent runtime crash in RotaryEmbedding.forward_cuda — query.view(positions.size(0), -1, head_size) with a shorter positions tensor
- [#56902](https://github.com/sgl-project/sglang/issues/56902) [CI] test_fp32_lm_head and base-a-test-cpu broke on main: caused by #54346, #55191, #55193 (all fixed)
- [#52823](https://github.com/sgl-project/sglang/issues/52823) [Feature] HiCache: choose between L3 fetch and prefill from estimated completion times
- [#52888](https://github.com/sgl-project/sglang/issues/52888) [Bug] HiCache: L3 reads run at half speed while the scheduler waits for them
- [#52821](https://github.com/sgl-project/sglang/issues/52821) [Bug] scheduler: after a KV-budget rejection the queue waits for a request to finish, though the budget grows on every decode step

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 138,535 · **Open issues:** 2,996 · **Last push:** <1h ago

On December 10, 2026, the llama.cpp project released several updates, including version b13141, which introduced a separate host weight copy for each split and addressed review findings related to this change. Other notable releases included b13132, which transpiled kernels to .loomb at build time, and b13129, which fused the Inkling 2 relative-position bias for improved performance. Merged pull requests featured optimizations such as a fix for AMD allreduce slowdown and enhanced support for bfloat16 in ROPE and FILL operations. A significant new issue arose regarding the Qwen4-35B-A3B model, which outputs only "/" for image requests, highlighting ongoing challenges in image processing with the Vulkan backend.

#### 🚀 New Releases
- [b13141](https://github.com/ggml-org/llama.cpp/releases/tag/b13141) b13141
- [b13132](https://github.com/ggml-org/llama.cpp/releases/tag/b13132) b13132
- [b13129](https://github.com/ggml-org/llama.cpp/releases/tag/b13129) b13129
- [b13122](https://github.com/ggml-org/llama.cpp/releases/tag/b13122) b13122
- [b13121](https://github.com/ggml-org/llama.cpp/releases/tag/b13121) b13121
- [b13120](https://github.com/ggml-org/llama.cpp/releases/tag/b13120) b13120
- [b13115](https://github.com/ggml-org/llama.cpp/releases/tag/b13115) b13115
- [b13111](https://github.com/ggml-org/llama.cpp/releases/tag/b13111) b13111
- [b13107](https://github.com/ggml-org/llama.cpp/releases/tag/b13107) b13107
- [b13105](https://github.com/ggml-org/llama.cpp/releases/tag/b13105) b13105

#### ✅ Merged PRs
- [#34295](https://github.com/ggml-org/llama.cpp/pull/34295) ci : move cpu-x64-high-perf to devlab strix-halo
- [#34176](https://github.com/ggml-org/llama.cpp/pull/34176) scripts : support --ple and --shard in moe-cache-tune.py
- [#34027](https://github.com/ggml-org/llama.cpp/pull/34027) vulkan: fix AMD allreduce slowdown, remove sync_fd path
- [#32706](https://github.com/ggml-org/llama.cpp/pull/32706) vulkan: enable coopmat on Intel Alchemist dGPU
- [#30738](https://github.com/ggml-org/llama.cpp/pull/30738) vulkan: add dequant+transpose fast path for Q4_0 KV cache in flash attention
- [#32585](https://github.com/ggml-org/llama.cpp/pull/32585) vulkan: balance sliding-window attention using round-robin split-K
- [#34028](https://github.com/ggml-org/llama.cpp/pull/34028) vulkan: add bfloat16 support to ROPE and FILL and some fusions
- [#34141](https://github.com/ggml-org/llama.cpp/pull/34141) vulkan: move the partial last tile row back to M in cm2 matmul
- [#30641](https://github.com/ggml-org/llama.cpp/pull/30641) vulkan: Let q8/q4 KV use fa kernel optimized for Intel Xe
- [#33451](https://github.com/ggml-org/llama.cpp/pull/33451) convert : write rope_freq_base for StableLM, Gemma, Gemma2 and Falcon
- [#33440](https://github.com/ggml-org/llama.cpp/pull/33440) ggml-cpu : add RVV dot products for F16 and F8_E4M3
- [#33696](https://github.com/ggml-org/llama.cpp/pull/33696) sycl : fix convert_unary_nc range overflow with large ne01
- [#34223](https://github.com/ggml-org/llama.cpp/pull/34223) labels: add moe-cache label
- [#34212](https://github.com/ggml-org/llama.cpp/pull/34212) CUDA: fix int warp_reduce_sum for width != 32
- [#33007](https://github.com/ggml-org/llama.cpp/pull/33007) qwen4exp : attend to the QSA selection through K/V row lists
- [#33323](https://github.com/ggml-org/llama.cpp/pull/33323) sycl : reject unsupported GQA ratios for DKQ=576/DV=512 flash attention
- [#34256](https://github.com/ggml-org/llama.cpp/pull/34256) vulkan: let the perf logger reuse an open compute context
- [#34164](https://github.com/ggml-org/llama.cpp/pull/34164) qwen4exp: use ggml_conv_2d_dw_direct for the PLE conv
- [#32784](https://github.com/ggml-org/llama.cpp/pull/32784) sycl + Inkling 2 Mini: support non-contiguous src0 in SCALE
- [#34209](https://github.com/ggml-org/llama.cpp/pull/34209) HIP: tune Q4_K and Q5_K MMVQ-to-MMQ crossover on RDNA2
- [#33694](https://github.com/ggml-org/llama.cpp/pull/33694) ggml-et : q8_scale_subnormals
- [#33578](https://github.com/ggml-org/llama.cpp/pull/33578) deepseek41: prompt processing optimization
- [#34148](https://github.com/ggml-org/llama.cpp/pull/34148) opencl: improve decomposed FA and bin FA selection
- [#26437](https://github.com/ggml-org/llama.cpp/pull/26437) opencl: keep the GPU driver's submission threads off the slow CPU cores
- [#33963](https://github.com/ggml-org/llama.cpp/pull/33963) moe-cache : look up and fill the cache within the graph
- [#34198](https://github.com/ggml-org/llama.cpp/pull/34198) agents: remove CLAUDE.md
- [#33651](https://github.com/ggml-org/llama.cpp/pull/33651) RADV: disable cm1 MMQ magic bias on RDNA3
- [#34062](https://github.com/ggml-org/llama.cpp/pull/34062) ggml : BF16 for the DSV4 hc_pre and hc_post ops (CPU, CUDA) and CUDA REPEAT
- [#34196](https://github.com/ggml-org/llama.cpp/pull/34196) ui: drop the agentic streaming perf harness
- [#34195](https://github.com/ggml-org/llama.cpp/pull/34195) ui: fix the import E2E test and the /cwd / test
- [#33256](https://github.com/ggml-org/llama.cpp/pull/33256) ggml : use a separate host weight copy for each split
- [#34192](https://github.com/ggml-org/llama.cpp/pull/34192) ui: give every divider the dialogs' muted colour
- [#34098](https://github.com/ggml-org/llama.cpp/pull/34098) CUDA: let the loop_ctrl fusion write into cur
- [#34193](https://github.com/ggml-org/llama.cpp/pull/34193) ui: make clear Hugging Face sharing only uploads what a user shares

#### 🐛 New Issues
- [#34251](https://github.com/ggml-org/llama.cpp/issues/34251) Eval bug: Qwen4-35B-A3B (qwen4exp) outputs only "/" for any request containing an image (Vulkan, RADV gfx1201) 💬2
- [#34266](https://github.com/ggml-org/llama.cpp/issues/34266) Eval bug: RPC SUPPORTS_OP prefetch is skipped for decode graphs, every new prompt length costs ~30 blocking round trips 💬2
- [#34297](https://github.com/ggml-org/llama.cpp/issues/34297) Eval bug: llama-server aborts during startup warmup when -b 1 -ub 1 is set (get_sub_batch: n = 2) `bug-unconfirmed` 💬1
- [#34272](https://github.com/ggml-org/llama.cpp/issues/34272) SYCL flash attention on Arc Pro B70 (BMG-G31): the MKL fallback aborts on a 14k prompt when GGML_SYCL_FA_ONEDNN_MAX_KV > 0 💬1
- [#34258](https://github.com/ggml-org/llama.cpp/issues/34258) Eval bug: Router mode: /v1/models reports top-level context_length as n_ctx_train (native max) instead of the allocated --ctx-size context `bug-unconfirmed` 💬1
- [#34232](https://github.com/ggml-org/llama.cpp/issues/34232) llama-speculative --spec-type draft-mtp crashes with access violation (0xC0000005) in llama_init_from_model — reproduces on two independent builds `bug-unconfirmed` 💬1
- [#34208](https://github.com/ggml-org/llama.cpp/issues/34208) draft-dflash2: prefill 28-30% slower on CUDA when the target layer-input device buffer falls back to host copies 💬1
- [#34299](https://github.com/ggml-org/llama.cpp/issues/34299) Eval bug: Qwen4 crashing with gfx906 GPUs (segfault in rocBLAS) `bug-unconfirmed`
- [#34285](https://github.com/ggml-org/llama.cpp/issues/34285) Feature Request: Make --fit adjust --moe-cache-mib, --cpu-moe, and --ubatch-size `enhancement`
- [#34274](https://github.com/ggml-org/llama.cpp/issues/34274) Misc. bug: Unbounded audio resampling and tokenization cause multi-GiB memory amplification `bug-unconfirmed`
- [#34273](https://github.com/ggml-org/llama.cpp/issues/34273) Misc. bug: Unbounded image decoding allocates uncontrolled RGB buffers before context checks `bug-unconfirmed`
- [#34271](https://github.com/ggml-org/llama.cpp/issues/34271) llama-server --list-devices has diffrent names that nvitop and basalt returning out of memory on emty card `bug-unconfirmed`
- [#34250](https://github.com/ggml-org/llama.cpp/issues/34250) Feature Request: server: allocate context checkpoints from pinned host memory (~38 ms per request on hybrid models) `enhancement`
- [#34242](https://github.com/ggml-org/llama.cpp/issues/34242) Feature Request: CUDA/HIP: wider MMVQ block for few-row mat-vec on RDNA3.5
- [#34230](https://github.com/ggml-org/llama.cpp/issues/34230) Misc. bug: Qwen4-35B-A3B: temperature, top_k and such do not have any effect `bug-unconfirmed`
- [#34240](https://github.com/ggml-org/llama.cpp/issues/34240) Misc. bug: ambiguous grammar makes llama-server spend minutes on one token and blocks all slots
- [#34225](https://github.com/ggml-org/llama.cpp/issues/34225) Eval bug: HSA_STATUS_ERROR_MEMORY_APERTURE_VIOLATION & HSA_STATUS_ERROR_MEMORY_FAULT while prompt processing / generating `bug-unconfirmed`
- [#34233](https://github.com/ggml-org/llama.cpp/issues/34233) moe-cache : prefetch the next layer's experts from its router during decode
- [#34222](https://github.com/ggml-org/llama.cpp/issues/34222) Eval bug: SYCL + `--spec-type draft-mtp` intermittently stalls mid-decode — server spins at ~1 core, freezes `/metrics`/`/slots`, ignores SIGTERM (Intel Arc Pro B70)
- [#34219](https://github.com/ggml-org/llama.cpp/issues/34219) Eval bug: 2.6x–3.4x Q8_0 prefill regression on 128-bit SVE2 ARM64 CPUs (Neoverse-N2 / Neoverse-V3) under -DGGML_NATIVE=ON `bug-unconfirmed`
- [#34214](https://github.com/ggml-org/llama.cpp/issues/34214) Eval bug: SYCL (Arc B580, Windows): ggml_sycl_op_mul_mat crashes on all MoE models starting at b13039 (XMX Compat layer #32728) Body: `bug-unconfirmed`
- [#34210](https://github.com/ggml-org/llama.cpp/issues/34210) Eval bug: draft-mtp output depends on whether the server already served a request (pending_h not reset)
- [#34204](https://github.com/ggml-org/llama.cpp/issues/34204) Research: int8 K.Q for the flash-attention tile kernel on Pascal (sm_61)
- [#34194](https://github.com/ggml-org/llama.cpp/issues/34194) Paged prefix-sharing KV engine (INT4/INT2) — T4 measurements & possible cross-pollination (HL-HexCore)
- [#34191](https://github.com/ggml-org/llama.cpp/issues/34191) [Model] Molmo3-4B: working port and GGUFs, guidance needed before a PR
- [#34189](https://github.com/ggml-org/llama.cpp/issues/34189) Misc. bug: Model badges are not consistently shown in the Web UI `bug-unconfirmed`

#### 🔒 Closed Issues
- [#32910](https://github.com/ggml-org/llama.cpp/issues/32910) Eval bug: Inkling-2-Mini: ~7.2-7.8 GB CUDA0 compute buffer requested regardless of -ngl, --fit off, even with -ngl 0
- [#33687](https://github.com/ggml-org/llama.cpp/issues/33687) Eval bug: CUDA 13.1 build of b12974: "invalid argument" in ggml_cuda_mul_mat_q (mmq.cu:344) on sm_86/sm_89, b12919 works
- [#31238](https://github.com/ggml-org/llama.cpp/issues/31238) Eval bug: OpenVINO NPU not working in Windows
- [#34251](https://github.com/ggml-org/llama.cpp/issues/34251) Eval bug: Qwen4-35B-A3B (qwen4exp) outputs only "/" for any request containing an image (Vulkan, RADV gfx1201)
- [#33720](https://github.com/ggml-org/llama.cpp/issues/33720) Eval bug: SYCL convert_unary_nc range overflow with ubatch >= 1024 when GGML_SYCL_DNN=OFF
- [#33447](https://github.com/ggml-org/llama.cpp/issues/33447) Eval bug: rope_theta is not written to GGUF for StableLM, Gemma, Gemma2 and Falcon (stable-code-3b runs with base 10000 instead of 1e6)

### Ollama (`ollama/ollama`)

**Stars:** 189,812 · **Open issues:** 5,054 · **Last push:** 6h ago

On December 10, 2026, Ollama did not release any new versions but saw significant activity in merged pull requests. Key updates included enhancements to the API for reporting incomplete chat and generating streams (#20109), as well as improvements to model performance with concurrent chat benchmarking fixes (#20158) and better handling of development messages in the DeepSeek framework (#20331). A notable new issue emerged regarding the Loader not verifying model blobs, which could result in corrupted outputs (#20349). Overall, while the day was primarily routine maintenance, the developments in model handling and API improvements stand out as beneficial for user experience.

#### ✅ Merged PRs
- [#20109](https://github.com/ollama/ollama/pull/20109) api: report incomplete chat and generate streams
- [#20338](https://github.com/ollama/ollama/pull/20338) mlxrunner: disable TF32 in gemma4embedding and lfm3audio tests
- [#20280](https://github.com/ollama/ollama/pull/20280) mlx: fall back when a Metal tensor-op kernel fails to build
- [#20331](https://github.com/ollama/ollama/pull/20331) mlx: handle DeepSeek developer messages and mmap pressure
- [#20146](https://github.com/ollama/ollama/pull/20146) docs: update api key explanation on web search page
- [#20330](https://github.com/ollama/ollama/pull/20330) api: preserve read errors for cut-off stream records
- [#20329](https://github.com/ollama/ollama/pull/20329) mlx, inkling2, dflash: decline kernels that have no fallback
- [#20328](https://github.com/ollama/ollama/pull/20328) build: add sm103 to windows cuda v13 build
- [#20158](https://github.com/ollama/ollama/pull/20158) bench: concurrent chat benchmarking; error past the prompt corpus
- [#20112](https://github.com/ollama/ollama/pull/20112) mlxrunner: report incomplete completion streams
- [#20333](https://github.com/ollama/ollama/pull/20333) mlxrunner: batched decode improvements
- [#20326](https://github.com/ollama/ollama/pull/20326) ci: add automated code review using Ollama cloud models
- [#20185](https://github.com/ollama/ollama/pull/20185) renderers: accept Qwen4's "off" reasoning effort
- [#20132](https://github.com/ollama/ollama/pull/20132) launch: use allocated context for automatic local Claude models

#### 🐛 New Issues
- [#20348](https://github.com/ollama/ollama/issues/20348) Document DRAFT Modelfile instruction and allow model references (e.g. hf.co/...) `feature request` 💬2
- [#20347](https://github.com/ollama/ollama/issues/20347) ollama timing out (context limit isnt hit), qwen3.8 `bug` 💬2
- [#20334](https://github.com/ollama/ollama/issues/20334) Scheduler over-predicts a second model and evicts a fitting resident model on Strix Halo (gfx1151), even though `system_limited=false` 💬1
- [#20349](https://github.com/ollama/ollama/issues/20349) [Bug] Loading a model never verifies its blobs: a corrupted blob serves wrong output silently `bug`
- [#20322](https://github.com/ollama/ollama/issues/20322) app/tools & auth: add behavioral unit tests for web fetch, web search, and auth paths
- [#20319](https://github.com/ollama/ollama/issues/20319) Qwen tool call parsing fails on NUL (U+0000) in arguments — entire response rejected `bug`

#### 🔒 Closed Issues
- [#19900](https://github.com/ollama/ollama/issues/19900) MLX: inkling-2-mini panics on M2 Pro (macOS 26.1) — Unable to load kernel custom_kernel_relative_attention_bf16_probabilities
- [#20311](https://github.com/ollama/ollama/issues/20311) Preamble is re-read on every question in the same conversation
- [#20173](https://github.com/ollama/ollama/issues/20173) MLX runner: qwen4 crashes on M2 (macOS 26.1) once context passes indexer_budget; Metal compiler aborts on indexed_block_attention_mma

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,888 · **Open issues:** 6,220 · **Last push:** <1h ago

On December 10, 2026, LiteLLM released several updates, including version v1.112.4, which introduced improvements from three pull requests with no actions required for users to upgrade. Additionally, the release candidate v1.114.0-rc.1 saw extensive changes with 614 pull requests, contributing 83 new features, 247 fixes, and 35 modifications, marking a significant advancement in the software. Notable merged pull requests included enhancements to the MCP and the introduction of new features related to skills and rust operations. However, the day also saw a notable influx of new issues, with #57689 highlighting a bug that affects the synchronization of completion retries, which inaccurately replaces real API errors, indicating areas for further improvement in the upcoming fixes.

#### 🚀 New Releases
- [v1.112.4](https://github.com/BerriAI/litellm/releases/tag/v1.112.4) v1.112.4
- [v1.114.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-rc.1) v1.114.0-rc.1
- [v1.113.1](https://github.com/BerriAI/litellm/releases/tag/v1.113.1) v1.113.1
- [v1.108.29](https://github.com/BerriAI/litellm/releases/tag/v1.108.29) 1.108.29 (LTS)

#### ✅ Merged PRs
- [#57740](https://github.com/BerriAI/litellm/pull/57740) feat(skills): scan a skill before publishing
- [#57761](https://github.com/BerriAI/litellm/pull/57761) ci: remove temporary OpenAPI baseline repair
- [#57746](https://github.com/BerriAI/litellm/pull/57746) ci(issue-labels): consolidate the issue domains into 13
- [#57750](https://github.com/BerriAI/litellm/pull/57750) fix(mcp): import strict_cache_refill from litellm.repositories
- [#57757](https://github.com/BerriAI/litellm/pull/57757) fix(mcp): restore proxy startup and OpenAPI baseline checks
- [#56834](https://github.com/BerriAI/litellm/pull/56834) feat(rust): serve a key first presented during a database outage
- [#56805](https://github.com/BerriAI/litellm/pull/56805) feat(rust): support allow_requests_on_db_unavailable
- [#56840](https://github.com/BerriAI/litellm/pull/56840) fix(gateway): send callers to Python while customer apps are defined
- [#56061](https://github.com/BerriAI/litellm/pull/56061) fix(mcp): keep oauth state under cookie limit and store oversized state in redis
- [#57737](https://github.com/BerriAI/litellm/pull/57737) fix(vertex_ai): forward request labels on Gemini image generation
- [#50075](https://github.com/BerriAI/litellm/pull/50075) fix(mcp): read policy through the cache while a caller's policy hash is unchanged
- [#57539](https://github.com/BerriAI/litellm/pull/57539) fix(mcp): isolate single-server continuation failures in aggregate listings
- [#57202](https://github.com/BerriAI/litellm/pull/57202) fix(proxy): require proxy admin or admin viewer role on /audit endpoints
- [#57446](https://github.com/BerriAI/litellm/pull/57446) fix(proxy): enforce project vector store allowlists on RAG queries
- [#57187](https://github.com/BerriAI/litellm/pull/57187) fix(proxy): bind gateway authorization codes to their purpose prefix
- [#57158](https://github.com/BerriAI/litellm/pull/57158) fix(proxy): restrict adding opted_out_global_guardrails to proxy admins
- [#57668](https://github.com/BerriAI/litellm/pull/57668) fix(anthropic): surface recovered provider 400s in /v1/messages retries
- [#57683](https://github.com/BerriAI/litellm/pull/57683) revert(proxy): stop loading DB guardrails and policies when store_model_in_db is off
- [#57697](https://github.com/BerriAI/litellm/pull/57697) fix(proxy): keep the budget reset job running past a budget with no next reset time
- [#57084](https://github.com/BerriAI/litellm/pull/57084) feat(vertex_ai): send operator-listed requester_metadata keys as Vertex Claude billing labels
- [#57642](https://github.com/BerriAI/litellm/pull/57642) feat(fireworks_ai): record usage.cost and x-firerouter-served-model in SpendLogs
- [#57692](https://github.com/BerriAI/litellm/pull/57692) fix(router): keep session affinity working when blake2b takes no digest_size under FIPS
- [#57680](https://github.com/BerriAI/litellm/pull/57680) fix(sdk): keep the base SDK importable without fastapi
- [#57711](https://github.com/BerriAI/litellm/pull/57711) fix(proxy): keep the missing-user DB suppression for JWT auth
- [#57696](https://github.com/BerriAI/litellm/pull/57696) test(prometheus): expect the key's project on a failed project key request
- [#57695](https://github.com/BerriAI/litellm/pull/57695) fix(router): stop importing the router from importing the proxy
- [#57698](https://github.com/BerriAI/litellm/pull/57698) fix(backend): serve dashboard artifact routes in split deployments
- [#56816](https://github.com/BerriAI/litellm/pull/56816) feat(gateway): honor Prometheus exclusions for supervised Messages
- [#57702](https://github.com/BerriAI/litellm/pull/57702) fix(vertex_ai): stop a Vertex batch upload from downloading a Claude row's media after a refused line
- [#57649](https://github.com/BerriAI/litellm/pull/57649) test(lens): configure collection for spend privacy tests
- [#56961](https://github.com/BerriAI/litellm/pull/56961) fix(bedrock): honor deployment tools-with-reasoning routing
- [#57647](https://github.com/BerriAI/litellm/pull/57647) test(budgets): match the partial update response schema
- [#57657](https://github.com/BerriAI/litellm/pull/57657) fix(proxy): complete server-initiated websocket closes
- [#56250](https://github.com/BerriAI/litellm/pull/56250) fix(mcp): hold oversized oauth flow state in redis when configured
- [#57663](https://github.com/BerriAI/litellm/pull/57663) fix(ci): include FastAPI in benchmark dependencies
- [#57679](https://github.com/BerriAI/litellm/pull/57679) fix(messages): treat positional anthropic_messages arguments like their keyword twins
- [#57661](https://github.com/BerriAI/litellm/pull/57661) feat(prometheus): add service_tier label to litellm_proxy_failed_requests_metric
- [#54966](https://github.com/BerriAI/litellm/pull/54966) feat(gateway): place cache_control_injection_points natively on /v1/messages and credit their savings
- [#55728](https://github.com/BerriAI/litellm/pull/55728) feat(llms): plan prompt cache breakpoints per request format and provider rules
- [#57664](https://github.com/BerriAI/litellm/pull/57664) fix(proxy): stop batch creates with a team key failing on a team creation time with no timezone
- [#57681](https://github.com/BerriAI/litellm/pull/57681) test(e2e): move Anthropic computer tool and tool search tests off retired claude-sonnet-4-5 (backport #55409 to stable/1.112.x)
- [#57660](https://github.com/BerriAI/litellm/pull/57660) feat(cost-map): add 15 Fireworks Spot router rows from the serverless models API
- [#57597](https://github.com/BerriAI/litellm/pull/57597) test(router): check on every PR that closing an unread sync Router stream releases the provider stream
- [#57659](https://github.com/BerriAI/litellm/pull/57659) fix(cost-map): lower together_ai/zai-org/GLM-5.3 to Together's new published price
- [#57658](https://github.com/BerriAI/litellm/pull/57658) fix(cost-map): add retirement dates to wandb DeepSeek-V3.1 and Nemotron-3-Ultra
- [#57671](https://github.com/BerriAI/litellm/pull/57671) feat(cost-map): add Fal Happy Wan Prime US video rows and Recraft Remove Background
- [#57337](https://github.com/BerriAI/litellm/pull/57337) feat(proxy): add gateway-hosted artifacts published through MCP tools
- [#57348](https://github.com/BerriAI/litellm/pull/57348) refactor(auth): add a strict cache refill flag that reads the writer and fails closed
- [#57656](https://github.com/BerriAI/litellm/pull/57656) refactor(proxy): remove unreachable ValueError in apply_policies_endpoint
- [#57655](https://github.com/BerriAI/litellm/pull/57655) refactor(proxy): unwrap always-true IP tracking branch in pre-call utils
- [#57654](https://github.com/BerriAI/litellm/pull/57654) refactor(proxy): remove unused _team_key_deletion_check helper
- [#57653](https://github.com/BerriAI/litellm/pull/57653) refactor(anthropic): remove unused _inject_max_uses_error helper
- [#57651](https://github.com/BerriAI/litellm/pull/57651) refactor(caching): remove unused _internal_lru_cache module
- [#57523](https://github.com/BerriAI/litellm/pull/57523) fix(docker): bump the Prisma OpenSSL build to 3.5.10
- [#57516](https://github.com/BerriAI/litellm/pull/57516) fix(bedrock): send Bedrock API keys as bearer tokens for audio transcription
- [#57650](https://github.com/BerriAI/litellm/pull/57650) fix(proxy): set budget_reset_at when /project/update adds or changes a budget duration
- [#57144](https://github.com/BerriAI/litellm/pull/57144) fix(proxy): enforce key model allowlist when custom_auth_run_common_checks is enabled
- [#57634](https://github.com/BerriAI/litellm/pull/57634) refactor(bedrock)!: remove the retired Amazon Nova Canvas image translators
- [#57340](https://github.com/BerriAI/litellm/pull/57340) feat(proxy): support identity-aware proxy JWT sign-in across the proxy
- [#57617](https://github.com/BerriAI/litellm/pull/57617) fix(proxy): keep prefix block hashes when provider token counts differ
- [#57410](https://github.com/BerriAI/litellm/pull/57410) feat(cost-map): add Fal Flux 3.1 Video, Magi 2, and Nano Banana 3 rows, remove H3 Max Recast, move Vidu Q4 to regular rates
- [#57635](https://github.com/BerriAI/litellm/pull/57635) fix(prometheus): label failure and fallback metrics with the key's project
- [#57645](https://github.com/BerriAI/litellm/pull/57645) chore: bump versions on stable/1.112.x
- [#57632](https://github.com/BerriAI/litellm/pull/57632) fix(proxy): preserve websocket client in responses first-frame auth
- [#57598](https://github.com/BerriAI/litellm/pull/57598) fix(cost-map): add model card fields to nvidia_nim/thinkingmachines/inkling-2-mini
- [#57639](https://github.com/BerriAI/litellm/pull/57639) fix(ui): remove Lens link from dashboard top bar
- [#57599](https://github.com/BerriAI/litellm/pull/57599) feat(cost-map): add Fireworks Ember-1 Spot and Kimi K3.1 Pro US Spot router rows
- [#57549](https://github.com/BerriAI/litellm/pull/57549) perf(mcp): backport tool listing improvements to stable/1.112.x
- [#55623](https://github.com/BerriAI/litellm/pull/55623) feat(helm): add native global control plane component
- [#57622](https://github.com/BerriAI/litellm/pull/57622) fix(proxy): set budget_reset_at when /project/new creates a budget with a duration
- [#57640](https://github.com/BerriAI/litellm/pull/57640) fix(bedrock): forward non-ASCII x-pass- header values on pass-through as UTF-8
- [#57626](https://github.com/BerriAI/litellm/pull/57626) docs: require live translation QA before review
- [#57323](https://github.com/BerriAI/litellm/pull/57323) feat(chat): persistent Gateway Chat with litellm.chat SDK, AI SDK endpoints and standalone dashboard UI
- [#57518](https://github.com/BerriAI/litellm/pull/57518) fix(logging): reuse the registered dynamic_rate_limiter_v3 when a lookup passes no cache
- [#57627](https://github.com/BerriAI/litellm/pull/57627) fix(proxy): let keys with an empty user_id read back their own response ids
- [#57595](https://github.com/BerriAI/litellm/pull/57595) feat(gateway): state the user's email and name in the gateway sign-in token response
- [#57623](https://github.com/BerriAI/litellm/pull/57623) fix(proxy): reject client metadata tags sent as a JSON string when baggage maps tags (backport #56945 to rc/1.114.0)
- [#57620](https://github.com/BerriAI/litellm/pull/57620) fix(lens): refuse null metadata that wipes a key, keep the Lens switch on team updates, and honor capture-off without a database
- [#57543](https://github.com/BerriAI/litellm/pull/57543) feat(proxy): add per-key IP allowlist for virtual keys
- [#57356](https://github.com/BerriAI/litellm/pull/57356) fix(router): stop pre-call checks from repeating model info reads and tokenizer lookups
- [#57593](https://github.com/BerriAI/litellm/pull/57593) fix(proxy): set budget_reset_at when a tag or access group budget is created with a duration
- [#51768](https://github.com/BerriAI/litellm/pull/51768) fix(proxy): cancel a stream the client abandoned before its first chunk
- [#57618](https://github.com/BerriAI/litellm/pull/57618) chore: bump versions on stable/1.113.x
- [#57412](https://github.com/BerriAI/litellm/pull/57412) fix(proxy)!: keep stored litellm_params that POST /model/update does not send
- [#57596](https://github.com/BerriAI/litellm/pull/57596) feat(ui): add CrowdStrike AIDR to the Guardrail Garden with its logo
- [#57605](https://github.com/BerriAI/litellm/pull/57605) fix(lens): preserve client tool calls and results in gateway traces
- [#57614](https://github.com/BerriAI/litellm/pull/57614) fix(docker): backport precompiled Python bytecode to rc/1.114.0 (#57608)

#### 🐛 New Issues
- [#57689](https://github.com/BerriAI/litellm/issues/57689) [Bug]: sync completion(num_retries=N) replaces the real API error with "tenacity import failed" because tenacity is not a dependency of any install extra `bug` `llm translation` 💬3
- [#57752](https://github.com/BerriAI/litellm/issues/57752) [Bug]: `lite autoroute stop` signals only the master PID (`os.kill`), leaving child worker processes alive and still serving the port `bug` 💬2
- [#57503](https://github.com/BerriAI/litellm/issues/57503) [Feature]: Per-team managed settings for the Claude Code Gateway `enhancement` `llm translation` `claude code` 💬2
- [#57755](https://github.com/BerriAI/litellm/issues/57755) Chat completions route drops `require_approval` during MCP tool parsing — auto-execution never fires (documented feature) `llm translation` 💬1
- [#57753](https://github.com/BerriAI/litellm/issues/57753) [Bug]: Responses guardrail write-back drops Codex `additional_tools` input item, so the model loses its tools after the first action `llm translation` 💬1
- [#57728](https://github.com/BerriAI/litellm/issues/57728) [Bug]: thinking_always_on is ignored on /v1/messages passthrough when the deployment model has a provider prefix `bug` `llm translation` 💬1
- [#57725](https://github.com/BerriAI/litellm/issues/57725) [Bug]: Hyperbolic drops stream_options (no usage on streams) and rejects max_completion_tokens `llm translation` 💬1
- [#57693](https://github.com/BerriAI/litellm/issues/57693) [Feature]: Allow a model to belong to more than one routing group `enhancement` `llm translation` 💬1
- [#57722](https://github.com/BerriAI/litellm/issues/57722) [Bug]: Snowflake Cortex OpenAI models reject response_format, stop, reasoning_effort and other params Cortex supports `llm translation` 💬1
- [#57573](https://github.com/BerriAI/litellm/issues/57573) [Bug]: Proxy Admin UI - Admin Settings does not allow Organizations page to be enabled in Configure Page Visibility `bug` 💬1
- [#57510](https://github.com/BerriAI/litellm/issues/57510) [Bug]: GHSA-mpqq-3cc5-fgh2: two of its three affected-version ranges look wrong (one is empty, one has no upper bound) `bug` 💬1
- [#57489](https://github.com/BerriAI/litellm/issues/57489) [Bug]: Bedrock audio transcription ignores Bedrock API keys (AWS_BEARER_TOKEN_BEDROCK), always signs with SigV4 `llm translation` 💬1
- [#57508](https://github.com/BerriAI/litellm/issues/57508) [Bug]: Chat Completions with reasoning_effort="max" is not bridged to Responses on Azure/OpenAI GPT-6 models, returning HTTP 400 `llm translation` 💬1
- [#57456](https://github.com/BerriAI/litellm/issues/57456) [Bug]: Responses and Messages can skip configured silent_model mirroring `llm translation` 💬1
- [#57462](https://github.com/BerriAI/litellm/issues/57462) dynamic_rate_limiter(_v3) callbacks raise 'Cache cannot be empty - internal_usage_cache=None' on every request (log spam) 💬1
- [#57493](https://github.com/BerriAI/litellm/issues/57493) [Bug]: "Providing LiteLLM config.yaml file as a s3" not working `bug` `llm translation` 💬1
- [#57767](https://github.com/BerriAI/litellm/issues/57767) sdist declares console scripts for a `litellm_cli` package only the wheel contains
- [#57637](https://github.com/BerriAI/litellm/issues/57637) [Bug]: /v1/messages in-handler retries hide provider 400s — logged only at DEBUG, no failure callback, logged request overwritten `llm translation` `claude code`
- [#57579](https://github.com/BerriAI/litellm/issues/57579) [Bug]: managed batch cancelled or failed mid-run is never billed, the cost poller's primary query excludes it
- [#57485](https://github.com/BerriAI/litellm/issues/57485) [Feature]: Support Workers AI text-to-speech and transcription on the cloudflare provider `enhancement` `llm translation`
- [#57486](https://github.com/BerriAI/litellm/issues/57486) [Feature]: Support NVIDIA NIM decision models (pplx-decider-v1.3) on the Decisions API `enhancement` `llm translation`
- [#57484](https://github.com/BerriAI/litellm/issues/57484) [Feature]: Support text-to-speech and transcription on the vercel_ai_gateway provider `enhancement` `llm translation`
- [#57483](https://github.com/BerriAI/litellm/issues/57483) [Feature]: Support rerank (/v1/rerank) for the vercel_ai_gateway provider `enhancement` `llm translation`
- [#57481](https://github.com/BerriAI/litellm/issues/57481) [Feature]: Show a virtual key's budget on the key Info page and key list, and let admins change it in the Edit Key form `enhancement`
- [#57475](https://github.com/BerriAI/litellm/issues/57475) [Bug]: Exception in litellm/proxy/guardrails/guardrail_hooks/bedrock_guardrails.py `bug` `llm translation`
- [#57474](https://github.com/BerriAI/litellm/issues/57474) [Bug]: `partial_images` is silently dropped on `/v1/images/generations` and `/v1/images/edits`, so streamed image requests never return partial images `bug` `llm translation`
- [#57460](https://github.com/BerriAI/litellm/issues/57460) MCP: per-key tool permission check fails open on unexpected errors
- [#57455](https://github.com/BerriAI/litellm/issues/57455) Follow-up on Complexity Router tier prompts for the Responses API `llm translation`

#### 🔒 Closed Issues
- [#25323](https://github.com/BerriAI/litellm/issues/25323) [Bug]: There is a bug in least_busy.py that causes traffic to some interfaces to be suppressed to zero.
- [#48407](https://github.com/BerriAI/litellm/issues/48407) [Bug]: legacy POST /model/update drops stored litellm_params keys that are not declared on the request model (e.g. guardrails)
- [#56949](https://github.com/BerriAI/litellm/issues/56949) [Bug]: Responses→Chat streaming bridge emits final chunk without role when no content was streamed
- [#56174](https://github.com/BerriAI/litellm/issues/56174) [Bug]: Budget window unit test fails when the host timezone is not UTC
- [#57415](https://github.com/BerriAI/litellm/issues/57415) [Bug]: Docker image builds OpenSSL 3.5.9 from source; 3.5.10, a security patch release, is out
- [#37711](https://github.com/BerriAI/litellm/issues/37711) [Bug]: `content: null` is stripped from assistant messages with `tool_calls` before the provider call
- [#40277](https://github.com/BerriAI/litellm/issues/40277) [Bug]: cached_tokens can exceed input_tokens on the Responses API bridge (Bedrock cache-token basis mismatch)
- [#57343](https://github.com/BerriAI/litellm/issues/57343) [Bug]: litellm_overhead_latency_metric should exclude the guardrails
- [#50885](https://github.com/BerriAI/litellm/issues/50885) Client-disconnect cleanup skips the legacy parallel-request limiter and leaks its `max_parallel_requests` slot
- [#51393](https://github.com/BerriAI/litellm/issues/51393) [Bug]: Streaming request is no longer cancelled when the client disconnects before the first chunk (regression in 1.107.0)
- [#52535](https://github.com/BerriAI/litellm/issues/52535) [Bug]: Bedrock Nova Canvas image edit raises a bare ValueError instead of a 400 when no image is given
- [#57390](https://github.com/BerriAI/litellm/issues/57390) [Bug]: watsonx chat rejects the documented max_completion_tokens and logit_bias
- [#56738](https://github.com/BerriAI/litellm/issues/56738) [Bug]: Recraft image edit always sends strength 0.2 and drops negative_prompt / style_id
- [#56717](https://github.com/BerriAI/litellm/issues/56717) [Bug]: Stability sd3.5-medium and sd3.5-large-turbo always render (and bill) as sd3.5-large
- [#57193](https://github.com/BerriAI/litellm/issues/57193) [Bug]: a2a/<agent> chat completion streams time out at 600 s instead of DEFAULT_A2A_AGENT_TIMEOUT
- [#57433](https://github.com/BerriAI/litellm/issues/57433) [Bug]: `model_group` is empty (`""`) in failure logs on `ProxyRateLimitError` for multi-deployment models
- [#57007](https://github.com/BerriAI/litellm/issues/57007) Vertex AI Claude ignores metadata.requester_metadata for billing labels, unlike Gemini on Vertex
- [#57489](https://github.com/BerriAI/litellm/issues/57489) [Bug]: Bedrock audio transcription ignores Bedrock API keys (AWS_BEARER_TOKEN_BEDROCK), always signs with SigV4
- [#56508](https://github.com/BerriAI/litellm/issues/56508) [Bug]: DeepInfra rerank ignores top_n and returns results in input order
- [#57508](https://github.com/BerriAI/litellm/issues/57508) [Bug]: Chat Completions with reasoning_effort="max" is not bridged to Responses on Azure/OpenAI GPT-6 models, returning HTTP 400
- [#57282](https://github.com/BerriAI/litellm/issues/57282) [Bug]: Chat to Responses bridge sends an unsigned thinking part in assistant content as stringified output_text
- [#57288](https://github.com/BerriAI/litellm/issues/57288) [Bug]: Router core (1.110+): a custom routing strategy no longer receives `_retry_skipped_deployment_ids`, so a retry goes back to the deployment that refused
- [#57456](https://github.com/BerriAI/litellm/issues/57456) [Bug]: Responses and Messages can skip configured silent_model mirroring
- [#57442](https://github.com/BerriAI/litellm/issues/57442) [Bug]: MCP aggregate /mcp: oauth2 server with no stored per-user token → tools/call returns "Tool '<unprefixed>' not found" instead of an auth-required error
- [#57230](https://github.com/BerriAI/litellm/issues/57230) [Bug]: `PgBouncerProcess._restart_after_delay()` and `start()` leak the spawned pgbouncer child and kill supervision when `_wait_ready()` raises
- [#57462](https://github.com/BerriAI/litellm/issues/57462) dynamic_rate_limiter(_v3) callbacks raise 'Cache cannot be empty - internal_usage_cache=None' on every request (log spam)
- [#56808](https://github.com/BerriAI/litellm/issues/56808) [Bug]: response.cancel is silently ignored on Gemini Live /v1/realtime, model keeps talking
- [#57309](https://github.com/BerriAI/litellm/issues/57309) [Bug]: close() on a sync Router stream that was never read leaves the provider connection open
- [#57637](https://github.com/BerriAI/litellm/issues/57637) [Bug]: /v1/messages in-handler retries hide provider 400s — logged only at DEBUG, no failure callback, logged request overwritten
- [#50113](https://github.com/BerriAI/litellm/issues/50113) [Feature]: add service_tier label to litellm_proxy_failed_requests_metric
- [#56857](https://github.com/BerriAI/litellm/issues/56857) [Bug]: Streaming /v1/messages to Anthropic drops the served service_tier from usage and spend logs
- [#52636](https://github.com/BerriAI/litellm/issues/52636) triton and databricks embedding configs reject the OpenAI SDK's default encoding_format='float'

### Unsloth (`unslothai/unsloth`)

**Stars:** 83,084 · **Open issues:** 727 · **Last push:** <1h ago

On December 10, 2026, Unsloth did not release any new versions but saw significant activity with multiple merged pull requests. Notable updates include a fix for the `qwen3-instruct` chat template to align with the official handling, and enhancements in the Studio for managing host-path calls and improving memory efficiency during training with ROCm. In addition, a bug fix was merged to preserve literal tags inside XML tool parameter values, which improves data integrity. On the issue front, a critical bug was reported regarding merged or LoRA exports not appearing in the Chat or Library when saved under a one-level folder name, drawing attention from users facing export challenges.

#### ✅ Merged PRs
- [#22553](https://github.com/unslothai/unsloth/pull/22553) Studio: keep approved host-path calls in the OS sandbox for projects that keep the sandbox
- [#22429](https://github.com/unslothai/unsloth/pull/22429) Normalize Windows line endings in eval answers
- [#22562](https://github.com/unslothai/unsloth/pull/22562) Studio: on ROCm, read mapped host weights through a shared read-only mapping so copies to the card do not grow anonymous memory
- [#22240](https://github.com/unslothai/unsloth/pull/22240) [BUGFIX] qwen3-instruct chat template: drop stale think handling to match official 2507
- [#22546](https://github.com/unslothai/unsloth/pull/22546) MLX inference stub: answer _on_stream, which zoo's generate.py now imports
- [#22185](https://github.com/unslothai/unsloth/pull/22185) Studio: preserve literal </tool_call> and <parameter=...> tags inside XML tool parameter values
- [#14039](https://github.com/unslothai/unsloth/pull/14039) Unsloth Studio (AMD): leave an iGPU out of the Train page VRAM total and the default GPU pick (blocks dual R9700 testing)
- [#21882](https://github.com/unslothai/unsloth/pull/21882) Bump the pip group across 2 directories with 1 update
- [#22558](https://github.com/unslothai/unsloth/pull/22558) Muon: fixes from the FSDP2 overlap (#22524) and 8-bit momentum (#22535) recheck
- [#21997](https://github.com/unslothai/unsloth/pull/21997) Keep Qwen3.5+ tokenizer.json pre-tokenizer when transformers 5.x loads Qwen2Tokenizer
- [#22540](https://github.com/unslothai/unsloth/pull/22540) GGUF export: merge a LoRA on a packed GGUF base GGUF to GGUF, without a 16-bit copy
- [#21880](https://github.com/unslothai/unsloth/pull/21880) Bump the npm_and_yarn group across 1 directory with 2 updates
- [#22552](https://github.com/unslothai/unsloth/pull/22552) int8 LoRA base: stay off automatically when block swap packed per block
- [#22454](https://github.com/unslothai/unsloth/pull/22454) Studio: list one-level merged and LoRA exports in scan_exported_models
- [#22375](https://github.com/unslothai/unsloth/pull/22375) Tests: run the context-parallel compose cells on XPU ranks
- [#20493](https://github.com/unslothai/unsloth/pull/20493) Layer-major DDP: fix the first step with gradient accumulation > 1 on XPU
- [#22547](https://github.com/unslothai/unsloth/pull/22547) Studio: defer annotations in the hosted editor preview modules
- [#22424](https://github.com/unslothai/unsloth/pull/22424) unsloth export: check --quantization before loading, accept several quants
- [#22549](https://github.com/unslothai/unsloth/pull/22549) Studio: let offload_layers layer-major windows run after the first training step
- [#22398](https://github.com/unslothai/unsloth/pull/22398) CLI: list models trained with the shipped example configs
- [#22470](https://github.com/unslothai/unsloth/pull/22470) Studio: Multiple models keeps both models when a request names another
- [#22548](https://github.com/unslothai/unsloth/pull/22548) Tests: drop the +rocm version tag too when faking a CUDA torch on ROCm
- [#22401](https://github.com/unslothai/unsloth/pull/22401) Studio: recognize a text corpus that has a blank document
- [#22543](https://github.com/unslothai/unsloth/pull/22543) Studio: stop listing tokenizer/config-only HF caches as interrupted downloads
- [#19544](https://github.com/unslothai/unsloth/pull/19544) Let Vulkan Auto use an integrated GPU when GGUF weights exceed discrete memory
- [#22538](https://github.com/unslothai/unsloth/pull/22538) Studio: keep the async console a text stream so click output after startup is not lost
- [#22539](https://github.com/unslothai/unsloth/pull/22539) Tests: chat title checks follow generateTitle into the helper that picks the title
- [#22545](https://github.com/unslothai/unsloth/pull/22545) Studio: let Automatic placement use both cards on ROCm two-card hosts (image replica per card)
- [#22465](https://github.com/unslothai/unsloth/pull/22465) perf(dora): cache frozen base row norms across optimizer steps
- [#22541](https://github.com/unslothai/unsloth/pull/22541) Studio: cut the Wan 2.2 5B load host-RAM peak on 16 GB cards (heap trim after first pin, RAM-sized compile pool)
- [#22423](https://github.com/unslothai/unsloth/pull/22423) Raw text: chunk each JSON/JSONL/CSV record as its own document
- [#22385](https://github.com/unslothai/unsloth/pull/22385) CLI chat: read /image paths a terminal escaped with backslashes
- [#22440](https://github.com/unslothai/unsloth/pull/22440) Studio: Add live 3D editor previews to chat
- [#22508](https://github.com/unslothai/unsloth/pull/22508) Studio: keep a scheduled run's web searches and tool calls in its chat
- [#20465](https://github.com/unslothai/unsloth/pull/20465) Unsloth Studio: audio.cpp's Vulkan build runs voice on the AMD card on an NVIDIA + AMD host
- [#22535](https://github.com/unslothai/unsloth/pull/22535) Muon FSDP2: 8-bit momentum for row-sharded weights
- [#22244](https://github.com/unslothai/unsloth/pull/22244) Studio: keep trailing newlines in XML tool-call parameter values
- [#22512](https://github.com/unslothai/unsloth/pull/22512) Studio: opening a Translate History entry brings back its settings
- [#22507](https://github.com/unslothai/unsloth/pull/22507) Studio: find words with vowel signs and accents in earlier turns
- [#22536](https://github.com/unslothai/unsloth/pull/22536) Studio: faster MiniMax-H3-Image on ROCm (row-mod kernel and heads-major k/v copy)
- [#22436](https://github.com/unslothai/unsloth/pull/22436) Studio: show the saved loss for MLX Stop and Save checkpoints
- [#22489](https://github.com/unslothai/unsloth/pull/22489) Keep model thinking in unsloth start openclaw
- [#22503](https://github.com/unslothai/unsloth/pull/22503) Studio: show every model a load or idle unload frees in the API Monitor
- [#22462](https://github.com/unslothai/unsloth/pull/22462) Show export and data-recipe failures in Settings → Logs
- [#22476](https://github.com/unslothai/unsloth/pull/22476) Studio: honor an f16 KV Cache Dtype pick instead of stepping it to q8_0
- [#22502](https://github.com/unslothai/unsloth/pull/22502) Studio: stop an older window undoing settings saved on another device
- [#22504](https://github.com/unslothai/unsloth/pull/22504) Studio: cover every file when comparing a small knowledge base
- [#22469](https://github.com/unslothai/unsloth/pull/22469) Studio: fix Regenerate title pasting a phrase from the chat
- [#22482](https://github.com/unslothai/unsloth/pull/22482) Studio: keep a saved temporary chat's document originals on the next autosave
- [#22386](https://github.com/unslothai/unsloth/pull/22386) Studio: keep later tool results whole after a deferred rescue
- [#22471](https://github.com/unslothai/unsloth/pull/22471) Studio: let chat read past the first 16,000 chars of a web page or PDF
- [#22487](https://github.com/unslothai/unsloth/pull/22487) Studio: say when Compare cannot attach a dropped file
- [#22491](https://github.com/unslothai/unsloth/pull/22491) Studio: scheduled tasks that reply in a chat follow that chat's System prompt and sampling
- [#17408](https://github.com/unslothai/unsloth/pull/17408) Unsloth Studio: reward editor, score explanations and a guided Train setup
- [#22483](https://github.com/unslothai/unsloth/pull/22483) Keep the composer attachment tooltip visible in narrow windows
- [#22509](https://github.com/unslothai/unsloth/pull/22509) Studio: say tool calls are paused while Cloudflare HTTPS is on
- [#22461](https://github.com/unslothai/unsloth/pull/22461) Show training and diffusion failures in Settings → Logs
- [#22473](https://github.com/unslothai/unsloth/pull/22473) Studio: keep a Compare started from a project chat in that project
- [#22488](https://github.com/unslothai/unsloth/pull/22488) Studio: warn when a forked chat starts without the parent's files
- [#22472](https://github.com/unslothai/unsloth/pull/22472) Studio: recommend the largest GGUF quant that still runs
- [#22506](https://github.com/unslothai/unsloth/pull/22506) Studio: let browser use read and tick styled checkboxes and radios
- [#22532](https://github.com/unslothai/unsloth/pull/22532) offload_layers: stop layer-major windows that roll back to compile on every step
- [#22468](https://github.com/unslothai/unsloth/pull/22468) Studio: auto-title chats with files
- [#22524](https://github.com/unslothai/unsloth/pull/22524) Muon FSDP2: step local expert stacks while the last owner reply all_to_all is in flight
- [#22490](https://github.com/unslothai/unsloth/pull/22490) Studio: keep Memory off in a chat forked from a chat with Memory off
- [#22505](https://github.com/unslothai/unsloth/pull/22505) Studio: keep MiniMax-H3-Image at its 2048x2048 default size
- [#22527](https://github.com/unslothai/unsloth/pull/22527) Decode graphs: load nvcuda.dll for the VMM KV cache sleep/wake on Windows
- [#22499](https://github.com/unslothai/unsloth/pull/22499) Docker: update llama.cpp from unsloth-studio-update
- [#22534](https://github.com/unslothai/unsloth/pull/22534) Studio: characters, personas and group chats, with character card import
- [#22533](https://github.com/unslothai/unsloth/pull/22533) Revert "Studio: characters, personas and group chats, with character card import (#16729)"
- [#22432](https://github.com/unslothai/unsloth/pull/22432) Studio: stop Deep Research using pages missing from its Sources list
- [#22529](https://github.com/unslothai/unsloth/pull/22529) RMSNorm: cap the narrow-row kernel at 16 rows per program on gfx1152 at head_dim 128
- [#16729](https://github.com/unslothai/unsloth/pull/16729) Studio: characters, personas and group chats, with character card import
- [#22526](https://github.com/unslothai/unsloth/pull/22526) Version compat: expect padding-free off for plain Llama on transformers < 4.53
- [#22451](https://github.com/unslothai/unsloth/pull/22451) Studio: report failure when a title refresh's model returns nothing
- [#22193](https://github.com/unslothai/unsloth/pull/22193) Studio: stop reloading a Strata-served GGUF on every OpenAI API request
- [#22528](https://github.com/unslothai/unsloth/pull/22528) Studio: release cached Metal memory after a failed VAE decode on Apple Silicon
- [#22520](https://github.com/unslothai/unsloth/pull/22520) Post GitHub releases to Discord as a rich embed
- [#22522](https://github.com/unslothai/unsloth/pull/22522) Studio: default the MoE cache CPU share only on PCIe 3 links, and read the link's current width
- [#22243](https://github.com/unslothai/unsloth/pull/22243) [BUGFIX] get_chat_template: keep the healed pad token when remapping EOS
- [#22105](https://github.com/unslothai/unsloth/pull/22105) Studio: show Engram / lookup-table size breakdown in GGUF pickers
- [#21408](https://github.com/unslothai/unsloth/pull/21408) Studio: say llama.cpp needs updating when it refuses a GGUF's tokenizer (Qwen4 on b12858)
- [#12302](https://github.com/unslothai/unsloth/pull/12302) Set pad_token_id and the cache pins on a copy of the caller's generation_config instead of raw kwargs, so TRL rollouts stop warning
- [#22372](https://github.com/unslothai/unsloth/pull/22372) Studio: keep search_conversation on Tools-off connection chats that used tools earlier
- [#22260](https://github.com/unslothai/unsloth/pull/22260) Raw text: skip an empty JSON text field instead of dropping the row
- [#22246](https://github.com/unslothai/unsloth/pull/22246) [BUGFIX] Keep the trained MTP head beside a named adapter on save_method="lora"
- [#13283](https://github.com/unslothai/unsloth/pull/13283) Studio: report linked-folder cancellation without an indexing error
- [#11793](https://github.com/unslothai/unsloth/pull/11793) Studio: size chat-inference images by the loaded model's own image size
- [#21625](https://github.com/unslothai/unsloth/pull/21625) Studio: honor MiniMax M4 reasoning efforts and output limit
- [#22521](https://github.com/unslothai/unsloth/pull/22521) Studio: count a block swap Core attached on its own in the fork veto
- [#22517](https://github.com/unslothai/unsloth/pull/22517) docs: add Simplified Chinese translation (README.zh.md) (from #10065)
- [#22513](https://github.com/unslothai/unsloth/pull/22513) Studio: image card replicas name utf-8 for their store and consult the shutdown latch around the spawn
- [#22510](https://github.com/unslothai/unsloth/pull/22510) Studio: Qwen4 DFlash2 drafts 5 on resident CUDA only with adaptive draft length, else 3
- [#22511](https://github.com/unslothai/unsloth/pull/22511) Studio: respect container memory limits in the unified-memory fit check and the safetensors reader
- [#22278](https://github.com/unslothai/unsloth/pull/22278) Studio: keep API keys and passwords out of chat web search queries
- [#22501](https://github.com/unslothai/unsloth/pull/22501) Tests: routing invariance closes pooled auth.db readers so the auth lookup is measured again
- [#22493](https://github.com/unslothai/unsloth/pull/22493) Tests: the off-disk health check bounds the request at half a slow write, not 0.1 s
- [#22479](https://github.com/unslothai/unsloth/pull/22479) Studio: one image pipeline per card on two-card hosts when the model fits one card (2x images per minute with concurrent requests)
- [#22494](https://github.com/unslothai/unsloth/pull/22494) Studio: MiniMax-H3 video INT8 on gfx1151 runs the native RDNA W8A8 route (about 2x faster than GGUF, Auto included)
- [#22492](https://github.com/unslothai/unsloth/pull/22492) Studio INT8 on gfx1151: ship pre-raced klein tiles and start the RDNA parity probe early (first image 4.8 s faster on Linux, pixels identical)
- [#22498](https://github.com/unslothai/unsloth/pull/22498) Studio ROCm: keep short text attention on one backend when flash cannot pay off, so a seed replays the same image on gfx1151
- [#22480](https://github.com/unslothai/unsloth/pull/22480) offload_layers auto: give spare GPU memory to disk-tier layers when the adapter re-plan cannot run
- [#22484](https://github.com/unslothai/unsloth/pull/22484) Studio RAG: hold the periodic folder scan while a download saturates the disk so the server does not freeze
- [#22477](https://github.com/unslothai/unsloth/pull/22477) Studio: fix the VAE Winograd routing for the life of a load so a seed replays the same frames
- [#22474](https://github.com/unslothai/unsloth/pull/22474) Own 8-bit Adam: keep embedding optimizer state 8-bit, with a floored second moment
- [#22475](https://github.com/unslothai/unsloth/pull/22475) Studio video: copy large strided K/V before attention on gfx1201 (LTX-2.5 1280x704 denoise 1.40x, byte-identical)
- [#22463](https://github.com/unslothai/unsloth/pull/22463) Studio: keep log writes and SQLite setup off the event loop so the server stays responsive while a download saturates the disk
- [#22457](https://github.com/unslothai/unsloth/pull/22457) Tests: the narrowing-rung check counts the probe calls, not every child_env keyword
- [#22456](https://github.com/unslothai/unsloth/pull/22456) Raise the TRL ceiling to 1.20.0 and follow its GRPO / AsyncGRPO changes
- [#22455](https://github.com/unslothai/unsloth/pull/22455) GGUF: default oversized packed loads to offload_layers auto on discrete ROCm cards
- [#22453](https://github.com/unslothai/unsloth/pull/22453) Tests: count only the NVFP4 cache's step hooks in the fullgraph recompile check
- [#22452](https://github.com/unslothai/unsloth/pull/22452) Studio CI: run the GGUF token preview worker tests where unsloth_zoo is installed
- [#22450](https://github.com/unslothai/unsloth/pull/22450) Studio batched training: install the packed mask position_ids hook before the packing probe
- [#22448](https://github.com/unslothai/unsloth/pull/22448) Studio diffusion: say why Automatic placement runs on one card when the mask hides the other cards
- [#22445](https://github.com/unslothai/unsloth/pull/22445) Tests: the K-tail no-graph-break check runs where the fused LoRA Functions are traced
- [#22114](https://github.com/unslothai/unsloth/pull/22114) Studio: move long Python and Terminal calls to the background instead of stopping them
- [#22443](https://github.com/unslothai/unsloth/pull/22443) Kernels: comment the IDX64 and BF16_FMA_FP32 constexprs; the K-tail probe uses is_rocm_torch
- [#22444](https://github.com/unslothai/unsloth/pull/22444) Studio INT8: pre-raced CUTLASS tables for RTX 3090 and RTX 6000 Ada (first session matches a returning one)
- [#22431](https://github.com/unslothai/unsloth/pull/22431) Tests: Turing int8 stubs accept exactly the real functions' calls
- [#22428](https://github.com/unslothai/unsloth/pull/22428) Tests: MoE LoRA dropout round trip names the CPU device for the plain PEFT reload
- [#22434](https://github.com/unslothai/unsloth/pull/22434) GRPO packing: install the packed mask position_ids hook before the leak probe
- [#22425](https://github.com/unslothai/unsloth/pull/22425) Studio ROCm RDNA int8: faster activation rotate + quantise on gfx1151, bit-identical (Linux -1.5 to -2% per step)
- [#22413](https://github.com/unslothai/unsloth/pull/22413) Tests: bound TP vocab-parallel gradient checks by float32 vocab-reduction rounding
- [#22427](https://github.com/unslothai/unsloth/pull/22427) Tests: Qwen-Image int8 placement scope check reads the with statements, not their text
- [#22402](https://github.com/unslothai/unsloth/pull/22402) Studio: find the DFlash sidecar under MTP/ as well as the repo root
- [#22415](https://github.com/unslothai/unsloth/pull/22415) whisper.cpp: skip the macOS release walk when llama.cpp is a newer re-mix of the same build
- [#22407](https://github.com/unslothai/unsloth/pull/22407) Studio video: render Wan 2.2 5B on 8 GB fp16 cards without OOM (RTX 2070)
- [#22422](https://github.com/unslothai/unsloth/pull/22422) LoRA GGUF export: read Gemma 4 router.per_expert_scale with an offloaded layer fetched back
- [#22406](https://github.com/unslothai/unsloth/pull/22406) Tests: fix two order-dependent NVFP4 amax-cache failures in the CPU shard
- [#22409](https://github.com/unslothai/unsloth/pull/22409) Packed rows: hand position_ids to causal mask builders that drop them (AFMoE, OPT, XGLM, BioGPT)
- [#22414](https://github.com/unslothai/unsloth/pull/22414) Studio ROCm RDNA int8: fix FLUX.3 klein edit NameError on gfx1151 (W8A8 ops take the activation as it is)
- [#22390](https://github.com/unslothai/unsloth/pull/22390) Studio: keep the fused VAE attention working when fp16 accumulation is on (no silent fallback)
- [#22416](https://github.com/unslothai/unsloth/pull/22416) GRPO / RLOO: realign the generation buffer when resuming from a checkpoint
- [#22029](https://github.com/unslothai/unsloth/pull/22029) Studio: add Sleep to hide a chat until a set time
- [#22404](https://github.com/unslothai/unsloth/pull/22404) Studio: compute decode MoE cache misses on the CPU on spilled NVIDIA launches
- [#22268](https://github.com/unslothai/unsloth/pull/22268) Avoid downloading cached Qwen4 weights again with Strata
- [#22377](https://github.com/unslothai/unsloth/pull/22377) Fix four checks red on main: two text reads without utf-8, catalog snapshot on Python 3.9, parity filter waiver
- [#22393](https://github.com/unslothai/unsloth/pull/22393) Studio: DFlash2 drafts 5 tokens on resident discrete CUDA
- [#22412](https://github.com/unslothai/unsloth/pull/22412) Studio: T4 / RTX 20 Auto runs Qwen-Image-2.1-Turbo in int8, built on the card (1.29-1.34x)
- [#22411](https://github.com/unslothai/unsloth/pull/22411) Studio: time the training ETA and steps/s from the end of the first step
- [#22403](https://github.com/unslothai/unsloth/pull/22403) Studio tests: RDNA explicit W8A8 table now includes Krea-2 and Z-Image
- [#22366](https://github.com/unslothai/unsloth/pull/22366) Studio: warn when a Windows multi-GPU split decodes with GPUs stuck in P8
- [#22368](https://github.com/unslothai/unsloth/pull/22368) Studio: plan an Auto context the batch fits for mean and CLS pooled embedding GGUFs
- [#22405](https://github.com/unslothai/unsloth/pull/22405) MoE expert LoRA: train with lora_dropout = 0 instead of failing in get_peft_model
- [#22382](https://github.com/unslothai/unsloth/pull/22382) Studio: Qwen4 on MLX reads tokenizer-compat when the root tokenizer needs remote code
- [#22392](https://github.com/unslothai/unsloth/pull/22392) Tests: precision-conflict loader fixture stubs the packed GGUF offload default from #22330
- [#22299](https://github.com/unslothai/unsloth/pull/22299) Inkling 2: checkpoint the Mini message residual under FlexAttention too
- [#22387](https://github.com/unslothai/unsloth/pull/22387) Studio on Apple Silicon: recommend Repair when an MPS home has torch older than 2.13
- [#22395](https://github.com/unslothai/unsloth/pull/22395) Studio: default LoRA dropout to 0
- [#22047](https://github.com/unslothai/unsloth/pull/22047) Studio: enable VibeVoice voice cloning via voice_samples
- [#22376](https://github.com/unslothai/unsloth/pull/22376) Fix three checks red on main: Strata hint branding, effort clamp parity test, geteuid skip guard
- [#22309](https://github.com/unslothai/unsloth/pull/22309) Studio: keep the project name in MLX training run folders
- [#22384](https://github.com/unslothai/unsloth/pull/22384) FLA autotuner fast path: publish the latched kwargs before the config
- [#22383](https://github.com/unslothai/unsloth/pull/22383) RoPE: split the chained constexpr `and` so the kernel compiles on Triton < 3.4 (torch 2.6 / 2.7)
- [#21970](https://github.com/unslothai/unsloth/pull/21970) Tokenizer load: forward local_files_only on the non-GGUF path
- [#22379](https://github.com/unslothai/unsloth/pull/22379) Studio Mac: run large MPS DiT attention as chunked fp16 matmul below torch 2.13 (1.5-1.7x per image)
- [#13952](https://github.com/unslothai/unsloth/pull/13952) Studio: post-export hooks (run an admin-configured command on a finished export)
- [#22389](https://github.com/unslothai/unsloth/pull/22389) Studio: decorative mascot preference proposal (#12401)
- [#22182](https://github.com/unslothai/unsloth/pull/22182) Studio: drop empty stop sequences on the Anthropic /v1/messages API
- [#22245](https://github.com/unslothai/unsloth/pull/22245) Studio: round percent and scientific spreadsheet numbers like Excel in RAG
- [#22371](https://github.com/unslothai/unsloth/pull/22371) Installer: retry uv venv with Studio's own Python dir when uv's is not writable
- [#22341](https://github.com/unslothai/unsloth/pull/22341) int8 LoRA auto settle: respect the memory cap, restore all-or-nothing, size step-1 headroom
- [#13294](https://github.com/unslothai/unsloth/pull/13294) ci: run an OpenCode file-edit smoke check on relevant PRs
- [#13414](https://github.com/unslothai/unsloth/pull/13414) Studio: document the video generation API
- [#14001](https://github.com/unslothai/unsloth/pull/14001) Studio: Virtualize long chat histories for substantially lower memory use
- [#22355](https://github.com/unslothai/unsloth/pull/22355) Tests: NVFP4 amax-cache CUDA graph tests gate on a real CUDA device
- [#8447](https://github.com/unslothai/unsloth/pull/8447) Add Cua Driver MCP preset to Unsloth Desktop
- [#22357](https://github.com/unslothai/unsloth/pull/22357) Studio: Auto uses Qwen4's DFlash2 drafter only on llama.cpp builds with the tap fix
- [#21341](https://github.com/unslothai/unsloth/pull/21341) studio: keep the ROCm arch off-PATH and pick the larger card

#### 🐛 New Issues
- [#22426](https://github.com/unslothai/unsloth/issues/22426) [Bug] Studio: a merged or LoRA export saved under a one-level folder name doesn't appear in Chat or the Library 💬6
- [#22460](https://github.com/unslothai/unsloth/issues/22460) [Bug] Third-party GGUF repo with standalone ngram/ table shows "Partial" and no Engram Table selector (ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) `feature request` `bug` 💬4
- [#22421](https://github.com/unslothai/unsloth/issues/22421) [Bug] unsloth export --format gguf validates --quantization only after loading the model, and allows one quant per run 💬3
- [#22435](https://github.com/unslothai/unsloth/issues/22435) [Bug] Studio: a checkpoint saved by Stop and Save shows no loss on Export or in `unsloth list-checkpoints` 💬3
- [#22397](https://github.com/unslothai/unsloth/issues/22397) [Bug] `unsloth list-checkpoints` doesn't find models trained with the shipped example configs 💬2
- [#22400](https://github.com/unslothai/unsloth/issues/22400) [Bug] Studio: one empty document makes a single-column text dataset "unknown format" 💬2
- [#22394](https://github.com/unslothai/unsloth/issues/22394) [Bug] Unsloth Studio / Desktop: config/tokenizer-only cache stubs show as Partial and offer a whole-repo Continue sized for the full weights 💬2
- [#22420](https://github.com/unslothai/unsloth/issues/22420) [Bug] RawTextDataLoader joins JSONL/CSV records into one stream, so windows span documents and only one EOS is added 💬2
- [#22391](https://github.com/unslothai/unsloth/issues/22391) [Bug] Chat: `Regenerate title` just copy a piece of my last message (2nd time) `feature request` `bug` 💬2
- [#22464](https://github.com/unslothai/unsloth/issues/22464) [Feature] Add Support for Users to GSQ-RCO models they have fine-tuned, made from scratch, or installed `feature request` 💬2
- [#22446](https://github.com/unslothai/unsloth/issues/22446) [Bug] Reloading a GGUF model with Engram precision after ejecting fails immediately with 409 "Model load cancelled `feature request` `bug` 💬2
- [#22419](https://github.com/unslothai/unsloth/issues/22419) [Feature] Real-time conversational voice mode `feature request` 💬1
- [#22550](https://github.com/unslothai/unsloth/issues/22550) [Feature] Report minimum moe layer size for "--moe-cache-mib" in extra arguments info `feature request` 💬1
- [#22537](https://github.com/unslothai/unsloth/issues/22537) [Bug] Intermittent desktop startup crash loop on Apple M1 during MPS BF16 capability detection `feature request` `bug` 💬1
- [#22396](https://github.com/unslothai/unsloth/issues/22396) [Bug] New chat auto-renaming doesn't work when RAG is used `feature request` `bug` 💬1
- [#22459](https://github.com/unslothai/unsloth/issues/22459) [Feature] Set Unsloth Studio spell checker langauge (to English) `feature request` 💬1
- [#22516](https://github.com/unslothai/unsloth/issues/22516) Qwen4 (qwen4_exp) training: the transformers<=5.18 pin keeps a per-query Python loop in Qwen4ExpTextQSAIndexer; 5.27 batched version is ~12x faster 💬1
- [#22449](https://github.com/unslothai/unsloth/issues/22449) [Feature] Support Nanbeige4.3-3B (dense) `feature request`
- [#22554](https://github.com/unslothai/unsloth/issues/22554) Media auto-switch (media_api_auto_switch_model) 409s fully-downloaded models: locality planner ignores the loader's scoped download; negative verdict is sticky
- [#22555](https://github.com/unslothai/unsloth/issues/22555) Feature: OpenAI-compatible POST /v1/images/edits (multipart) to serve instruction-editing pipelines (FLUX.1-Kontext, Qwen-Image-Edit) to external clients
- [#22399](https://github.com/unslothai/unsloth/issues/22399) [Bug] Windows AMD: Managed Strata exits with CP932 encoding error after successfully loading Qwen4-35B-A3B `feature request` `bug`
- [#22388](https://github.com/unslothai/unsloth/issues/22388) [Bug] Unsloth Desktop cannot discover or load .strata model files for built-in Strata engine (Qwen4-35B-A3B-Strata) `feature request` `bug`
- [#22417](https://github.com/unslothai/unsloth/issues/22417) [Feature] Bumped Several Feature Requests and PRs per Dan's Request for December 2026 `feature request`

#### 🔒 Closed Issues
- [#21397](https://github.com/unslothai/unsloth/issues/21397) [Bug] qwen 4 not launching
- [#22426](https://github.com/unslothai/unsloth/issues/22426) [Bug] Studio: a merged or LoRA export saved under a one-level folder name doesn't appear in Chat or the Library
- [#22460](https://github.com/unslothai/unsloth/issues/22460) [Bug] Third-party GGUF repo with standalone ngram/ table shows "Partial" and no Engram Table selector (ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)
- [#22421](https://github.com/unslothai/unsloth/issues/22421) [Bug] unsloth export --format gguf validates --quantization only after loading the model, and allows one quant per run
- [#22380](https://github.com/unslothai/unsloth/issues/22380) [Bug] `unsloth chat`: `/image` can't read a file dragged into the terminal when the name has spaces
- [#22435](https://github.com/unslothai/unsloth/issues/22435) [Bug] Studio: a checkpoint saved by Stop and Save shows no loss on Export or in `unsloth list-checkpoints`
- [#22308](https://github.com/unslothai/unsloth/issues/22308) [Bug] Studio on Apple Silicon: training run folders leave out the project name (and the fine-tuning `suffix`)
- [#21969](https://github.com/unslothai/unsloth/issues/21969) `load_correct_tokenizer(local_files_only=True)` still queries the Hub on the non-GGUF path
- [#22397](https://github.com/unslothai/unsloth/issues/22397) [Bug] `unsloth list-checkpoints` doesn't find models trained with the shipped example configs
- [#22400](https://github.com/unslothai/unsloth/issues/22400) [Bug] Studio: one empty document makes a single-column text dataset "unknown format"
- [#22420](https://github.com/unslothai/unsloth/issues/22420) [Bug] RawTextDataLoader joins JSONL/CSV records into one stream, so windows span documents and only one EOS is added
- [#22104](https://github.com/unslothai/unsloth/issues/22104) [Bug] Studio: first turn after a multi-tool-call assistant message re-processes ~80% of the prompt — reconstructed history diverges at the assistant-message boundary
- [#22464](https://github.com/unslothai/unsloth/issues/22464) [Feature] Add Support for Users to GSQ-RCO models they have fine-tuned, made from scratch, or installed
- [#22446](https://github.com/unslothai/unsloth/issues/22446) [Bug] Reloading a GGUF model with Engram precision after ejecting fails immediately with 409 "Model load cancelled
- [#22181](https://github.com/unslothai/unsloth/issues/22181) [Bug] Studio: /v1/messages sends an empty stop sequence to llama-server, which ends the reply with no text on older builds
- [#22550](https://github.com/unslothai/unsloth/issues/22550) [Feature] Report minimum moe layer size for "--moe-cache-mib" in extra arguments info
- [#22516](https://github.com/unslothai/unsloth/issues/22516) Qwen4 (qwen4_exp) training: the transformers<=5.18 pin keeps a per-query Python loop in Qwen4ExpTextQSAIndexer; 5.27 batched version is ~12x faster
- [#22179](https://github.com/unslothai/unsloth/issues/22179) [Bug] `_grouped_gemm_dW_kernel` TMA `dY_desc` reads across expert boundaries (`NaN` contamination) and non-TMA loads omit `other=0.0`
- [#19768](https://github.com/unslothai/unsloth/issues/19768) [Bug] Windows Strix Halo: GPU available memory is underestimated when BIOS UMA reservation reduces Windows-visible RAM
- [#22248](https://github.com/unslothai/unsloth/issues/22248) [Bug] Inkling 2 Mini: message-residual checkpoint is skipped when FlexAttention is on
- [#22184](https://github.com/unslothai/unsloth/issues/22184) [Bug] Studio: XML <function=...> tool calls truncate or split arguments when parameter values contain literal </tool_call> or <parameter=...>
- [#22378](https://github.com/unslothai/unsloth/issues/22378) [Bug] Studio MLX: Qwen4 repos with a remote-code root tokenizer load Qwen3VLVideoProcessor as the processor, every chat fails ('no attribute apply_chat_template')

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,242 · **Open issues:** 436 · **Last push:** 3h ago

On December 10, 2026, AIBrix did not release any new versions, but several significant updates were merged into the repository. Notable highlights include the integration of metadata loop lag into metrics telemetry in PR #3781, which enhances batch dispatch observability, and the resolution of critical bugs affecting batch runtimes and metadata service operations in PRs #3760 and #3801. Additionally, performance improvements were made, such as batching metastore index writes in PR #3811. The community discussions are heating up around new feature proposals, particularly with issue #3820, which suggests implementing automatic role-scoped services and gateway routes for StormService.

#### ✅ Merged PRs
- [#3761](https://github.com/vllm-project/aibrix/pull/3761) [Bug] Allocate unique RoleSet indices across StormService scale-out and rollouts
- [#3760](https://github.com/vllm-project/aibrix/pull/3760) [Bug] Batch: keep job runtimes alive across graceful metadata service shutdown
- [#3781](https://github.com/vllm-project/aibrix/pull/3781) [Feat] Integrate metadata loop lag into metrics telemetry and extend batch dispatch observability
- [#3819](https://github.com/vllm-project/aibrix/pull/3819) [CI] Build the Helm and smoke test images in one cached step
- [#3807](https://github.com/vllm-project/aibrix/pull/3807) [Bug] Batch: expire the per-request completion marker
- [#3811](https://github.com/vllm-project/aibrix/pull/3811) [Perf] Batch: batch the metastore index writes and bound finalize's fan-out
- [#3804](https://github.com/vllm-project/aibrix/pull/3804) [Misc] Flush token counters per batch and skip rendering suppressed log lines
- [#3808](https://github.com/vllm-project/aibrix/pull/3808) [Docs] Add a vLLM-Omni StormService serving sample
- [#3814](https://github.com/vllm-project/aibrix/pull/3814) [CI] Speed up lint and integration jobs and report e2e timings
- [#3813](https://github.com/vllm-project/aibrix/pull/3813) [CI] Build arm64 images on native ARM runners
- [#3812](https://github.com/vllm-project/aibrix/pull/3812) [CI] Speed up installation tests
- [#3799](https://github.com/vllm-project/aibrix/pull/3799) [Bug] Grant the metadata service get on jobs/status for K8sJobRuntime
- [#3801](https://github.com/vllm-project/aibrix/pull/3801) [Bug] Initialize batch storage and metastore in the batch worker
- [#3788](https://github.com/vllm-project/aibrix/pull/3788) [Feat] KV event sync: tokenization, offload tiers, restart detection
- [#3787](https://github.com/vllm-project/aibrix/pull/3787) [Bug] Scope autoscaling benchmark cleanup to its own PodAutoscalers

#### 🐛 New Issues
- [#3820](https://github.com/vllm-project/aibrix/issues/3820) [Feature] Automatic role-scoped Services and Gateway routes for StormService `area/gateway` `triage/accepted` `kind/feature` `area/orchestration` 💬5
- [#3818](https://github.com/vllm-project/aibrix/issues/3818) [RFC]: Eliminate repeated bucket parsing, label rebuilds and re-parsing of unchanged families in pod metric scrapes `area/gateway` `triage/accepted` `kind/feature` `RFC` 💬4
- [#3806](https://github.com/vllm-project/aibrix/issues/3806) [Bug] ModelWarmup Jobs may continue after namespace-to-node authorization is revoked `kind/bug` `triage/accepted` `bug` `triage` 💬4
- [#3822](https://github.com/vllm-project/aibrix/issues/3822) Explore ways to shorten the slowest integration tests `help wanted` `area/gateway` `triage/accepted` `kind/misc` 💬2
- [#3821](https://github.com/vllm-project/aibrix/issues/3821) Explore ways to shorten the slowest e2e tests `area/gateway` `area/testing` `kind/misc` `area/orchestration` 💬2
- [#3809](https://github.com/vllm-project/aibrix/issues/3809) [Bug] PodAutoscaler ignores the configured metrics path for Pod sources `kind/bug` `help wanted` `triage/accepted` `area/orchestration` 💬2
- [#3825](https://github.com/vllm-project/aibrix/issues/3825) [Feature] Weight encoder selection by image size `area/gateway` `kind/feature` 💬1

#### 🔒 Closed Issues
- [#3765](https://github.com/vllm-project/aibrix/issues/3765) [Bug] Metadata service RBAC lacks `jobs/status`, so every Kubernetes-Job batch fails
- [#3777](https://github.com/vllm-project/aibrix/issues/3777) [Bug] Responses custom_tool_call, summary-only reasoning and function_call namespace are left out of the prefix-match text
- [#3778](https://github.com/vllm-project/aibrix/issues/3778) [Bug] Batch: `aibrix_batch_worker` never initializes batch storage, so every KubernetesJob worker crashes on its first read
- [#3746](https://github.com/vllm-project/aibrix/issues/3746) [Bug] ModelAdapter controller ignores model.aibrix.ai/port and always dials the engine on 8000
- [#3784](https://github.com/vllm-project/aibrix/issues/3784) [Bug] Autoscaling benchmark cleanup deletes every PodAutoscaler and HPA in the cluster
- [#3744](https://github.com/vllm-project/aibrix/issues/3744) Support SGLang-Omni serving and autoscaling with single- and dual-GPU examples

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,676 · **Open issues:** 707 · **Last push:** <1h ago

On December 10, 2026, Semantic Router experienced a routine maintenance day with no new releases. Significant merged features include the implementation of the OpenID Connect sign-in for the Dashboard (PR #8402) and enhancements to response handling for authenticated users (PR #8443). Bug fixes addressed stalled streams and stream failure reporting (PR #8091), while a new testing suite for the Envoy AI Gateway focused on end-to-end functionality for Fusion Chat (PR #7577) was also merged. Notably, a critical bug was reported regarding the in-memory cache not freeing empty frequency buckets (issue #8418), which could affect overall performance.

#### ✅ Merged PRs
- [#8443](https://github.com/vllm-project/semantic-router/pull/8443) [Feature] Keep a stored response to the authenticated user that stored it
- [#8402](https://github.com/vllm-project/semantic-router/pull/8402) [Feature] Sign in to the Dashboard with OpenID Connect
- [#7577](https://github.com/vllm-project/semantic-router/pull/7577) [Test] Add live Envoy AI Gateway E2E suite for Fusion Chat native streaming
- [#7384](https://github.com/vllm-project/semantic-router/pull/7384) [Feature] recipe-lab sub 9: plan and run evidence-guided recipe optimization
- [#8091](https://github.com/vllm-project/semantic-router/pull/8091) [Bug] Fail over stalled streams, held tool turns and escalations, and name what failed
- [#8004](https://github.com/vllm-project/semantic-router/pull/8004) [Feature] Report a deployment without Envoy as healthy, count uptime over observed time, and redact request text from logs

#### 🐛 New Issues
- [#8418](https://github.com/vllm-project/semantic-router/issues/8418) [Bug] In-memory cache LFU policy never frees empty frequency buckets `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬5
- [#8412](https://github.com/vllm-project/semantic-router/issues/8412) [Bug] SplitEndpoint loses escaped slashes in deployment URLs `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#8414](https://github.com/vllm-project/semantic-router/issues/8414) [Bug] Appending /embeddings turns an encoded slash into a path separator `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#8425](https://github.com/vllm-project/semantic-router/issues/8425) [Bug] Escalate confidence on full answers stays above 0.8, so the documented `gte: 0.72` never escalates `bug` `accepted` `in-progress` `wg/mom-routing` 💬3
- [#8434](https://github.com/vllm-project/semantic-router/issues/8434) [Bug] Config load accepts malformed rate-limit providers `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#8391](https://github.com/vllm-project/semantic-router/issues/8391) [Bug] Model runtime: on vela3 and vela3_pico, a require_full_input question that cannot be covered fails every question in its row `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8392](https://github.com/vllm-project/semantic-router/issues/8392) [Bug] Model runtime: state-once Decision 3.0 omits input_coverage complete on require_full_input answers in requests with assets or a Box question `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8424](https://github.com/vllm-project/semantic-router/issues/8424) [Bug] Vector-store ingestion embeds and stores a redundant trailing chunk when a window already covers the end of the text `accepted` `wg/data-plane-networking` 💬2
- [#8400](https://github.com/vllm-project/semantic-router/issues/8400) [Feature] Sign in to the Dashboard with OpenID Connect `enhancement` `accepted` `wg/developer-experience-ecosystem` 💬1
- [#8450](https://github.com/vllm-project/semantic-router/issues/8450) [Epic] Track built-in model runtime latency follow-ups `accepted` `wg/router-models-inference-runtime` `epic` 💬1
- [#8448](https://github.com/vllm-project/semantic-router/issues/8448) [Bug] Static vector-store chunking ignores an explicit zero overlap `needs-acceptance` 💬1
- [#8395](https://github.com/vllm-project/semantic-router/issues/8395) [Bug] Router Contracts restores the Go module cache twice `bug` `accepted` `wg/evaluation-quality` 💬1
- [#8428](https://github.com/vllm-project/semantic-router/issues/8428) Proposal:vLLM-sr RSI Control Plane `needs-acceptance` 💬1
- [#8455](https://github.com/vllm-project/semantic-router/issues/8455) [Feature] Activate Kubernetes ConfigMap config writes without a Router restart `needs-acceptance` `wg/enterprise-environment`
- [#8449](https://github.com/vllm-project/semantic-router/issues/8449) [Feature] Helm: opt-in ConfigMap directory mount so saved config activates without a rollout `needs-acceptance` `wg/enterprise-environment`

#### 🔒 Closed Issues
- [#8269](https://github.com/vllm-project/semantic-router/issues/8269) [Bug] A not-ready replica keeps receiving bundled work until the next readiness poll
- [#4674](https://github.com/vllm-project/semantic-router/issues/4674) [Feature] Write up backbone-correlation research methodology and results
- [#8083](https://github.com/vllm-project/semantic-router/issues/8083) [Feature] Route agent sessions once per instruction, and move them along a ladder of models
- [#7278](https://github.com/vllm-project/semantic-router/issues/7278) [Feature] recipe-lab sub-issue 9: plan and run evidence-guided recipe optimization
- [#7576](https://github.com/vllm-project/semantic-router/issues/7576) [Feature] Add live E2E streaming harness and baseline cases for Fusion + OpenAI Chat
- [#8255](https://github.com/vllm-project/semantic-router/issues/8255) [Docs] Document and verify Admit + estimates/utility compose for multi_factor
- [#8094](https://github.com/vllm-project/semantic-router/issues/8094) [Feature] Self-service sign-up for view-only Dashboard accounts
- [#8092](https://github.com/vllm-project/semantic-router/issues/8092) [Feature] Keep request content from Dashboard users without the right to see it
- [#8087](https://github.com/vllm-project/semantic-router/issues/8087) [Feature] Billed cost, a bindable metrics listener, early route hints and a config lock that frees itself
- [#8400](https://github.com/vllm-project/semantic-router/issues/8400) [Feature] Sign in to the Dashboard with OpenID Connect
- [#8085](https://github.com/vllm-project/semantic-router/issues/8085) [Bug] Failover misses stalled streams, held tool turns and escalations, and hides what failed
- [#8395](https://github.com/vllm-project/semantic-router/issues/8395) [Bug] Router Contracts restores the Go module cache twice

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*