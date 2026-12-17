# 📡 AI Ecosystem Digest — 2026-12-17

> Generated 2026-12-17 03:03 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 159,471 | 29 | 2 | 0 | 3 |
| [OpenAI Codex](https://github.com/openai/codex) | 138,818 | 29 | 0 | 49 | 2 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,022 | 0 | 0 | 4 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,587 | 15 | 5 | 0 | 4 |
| [OpenCode](https://github.com/anomalyco/opencode) | 233,609 | 28 | 15 | 31 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,424 | 14 | 24 | 4 | 2 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,328 | 238 | 241 | 204 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 273,582 | 31 | 1 | 6 | 4 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,971 | 48 | 25 | 44 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,921 | 24 | 12 | 33 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 139,454 | 28 | 18 | 48 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 190,406 | 9 | 2 | 11 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,162 | 31 | 51 | 70 | 4 |
| [Unsloth](https://github.com/unslothai/unsloth) | 84,394 | 27 | 14 | 232 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,258 | 5 | 4 | 10 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,727 | 29 | 15 | 6 | 0 |

---

## ✨ Highlights

- **Claude Code** released versions v2.1.351, v2.1.350, and v2.1.349.  
- **OpenAI Codex** released versions rust-v0.179.0-alpha.5.1 and rust-v0.180.0-alpha.2.  
- **Gemini CLI** launched release v0.76.0-nightly.20261217.g34a994f4e.  
- **OpenClaw** faced a significant new issue, [Bug]: macOS app crashes (EXC_BAD_ACCESS) in WKFullScreenWindowController, which garnered 7 comments.  
- **Qwen Code** opened a noteworthy issue regarding Main CI failure with 7 comments regarding `E2E Tests — interactive/submitted-prompt-provenance.test.ts`.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 159,471 · **Open issues:** 12,429 · **Last push:** 2h ago

On December 17, 2026, Claude Code released versions v2.1.351 and v2.1.350, both focused on bug fixes and reliability improvements, while v2.1.349 introduced several notable features, including event subscription from MCP servers in an opt-in beta for Pro, Max, and Ultra users, as well as the new Claude Platform plugin that aids in searching the Claude API docs during interactive terminal sessions. No new pull requests were merged today, but several new issues were reported, with the most significant being #118022, which addresses a recurring safety classifier problem that halts benign genealogy sessions unexpectedly.

#### 🚀 New Releases
- [v2.1.351](https://github.com/anthropics/claude-code/releases/tag/v2.1.351) v2.1.351
- [v2.1.350](https://github.com/anthropics/claude-code/releases/tag/v2.1.350) v2.1.350
- [v2.1.349](https://github.com/anthropics/claude-code/releases/tag/v2.1.349) v2.1.349

#### 🐛 New Issues
- [#117986](https://github.com/anthropics/claude-code/issues/117986) Claude in Chrome: “Browser extension is not connected” for ~30 minutes after a network failure at startup `bug` `has repro` `platform:windows` `area:chrome` 💬1
- [#118035](https://github.com/anthropics/claude-code/issues/118035) [Bug] Default model silently changed from Opus to Fable 5.2 without user selection `bug` `platform:windows` `area:model` 💬1
- [#118032](https://github.com/anthropics/claude-code/issues/118032) deroulina navigateur hnaya fel projects `bug` `needs-info` 💬1
- [#118022](https://github.com/anthropics/claude-code/issues/118022) Safety classifier repeatedly halts a benign genealogy session; model silently fell back mid-session `bug` `platform:windows` `area:model` 💬1
- [#118049](https://github.com/anthropics/claude-code/issues/118049) [Bug] Incorrect "Bio" flag for Hydrolysis machine `bug` `platform:windows` `needs-info`
- [#118048](https://github.com/anthropics/claude-code/issues/118048) [BUG] Desktop (Windows): Chrome "Save As" dialog becomes extremely slow while Claude Desktop and Claude in Chrome are both running `bug` `platform:windows` `area:desktop` `area:chrome`
- [#118047](https://github.com/anthropics/claude-code/issues/118047) [BUG] CLI: EnterPlanMode refused with 'Plans open in a sidebar' in terminal, plan never reaches the user `bug` `has repro` `area:tools`
- [#118042](https://github.com/anthropics/claude-code/issues/118042) Closed - please delete `enhancement` `platform:macos` `area:desktop`
- [#118046](https://github.com/anthropics/claude-code/issues/118046) VS Code: sessions refuse to continue after switching to another seat in the same Team org (stored_login_refused); /feedback disabled despite admin setting On `bug` `platform:windows` `area:auth` `platform:vscode`
- [#118045](https://github.com/anthropics/claude-code/issues/118045) in the Output File section in Activity Panel right sidebar `enhancement` `area:desktop`
- [#118044](https://github.com/anthropics/claude-code/issues/118044) 5 hour usage limit consumed while the machine is idle (overnight), reproduced on two separate accounts `bug` `platform:macos` `area:cost` `area:desktop`
- [#118043](https://github.com/anthropics/claude-code/issues/118043) I can't use voice chat in projects `bug`
- [#118041](https://github.com/anthropics/claude-code/issues/118041) I accidentally bought 100 USD usage credits on Dec 16, 2026 instead of upgradin… `invalid`
- [#118040](https://github.com/anthropics/claude-code/issues/118040) [GitHub integration] `bug` `github-integration`
- [#118039](https://github.com/anthropics/claude-code/issues/118039) [BUG] Desktop Code tab: Terminal/Browser pane buttons disappear after closing the panes `bug` `platform:macos` `regression` `area:desktop`
- [#118038](https://github.com/anthropics/claude-code/issues/118038) Cluade has been repeatingly doing wrong for my html file and consuimg a lot of … `bug` `area:cost` `needs-info`
- [#118037](https://github.com/anthropics/claude-code/issues/118037) [BUG] Desktop app session becomes Remote Control-only ("can't connect to your computer") after resuming it with claude --continue in a terminal `bug` `platform:windows` `area:desktop`
- [#118036](https://github.com/anthropics/claude-code/issues/118036) [GitHub integration] `bug` `area:claude-code-web` `platform:web` `github-integration`
- [#118034](https://github.com/anthropics/claude-code/issues/118034) [BUG] Desktop app main process grows ~1.5 GB in seconds and the app is killed (no crash report) with ~25 local Code sessions `bug` `platform:macos` `perf:memory` `area:desktop`
- [#118033](https://github.com/anthropics/claude-code/issues/118033) [Windows] PowerShell tool runs in an isolated file layer: its writes never reach disk, and new files fail GetFileInformationByName (breaks Node 22.12+ / wrangler) `bug` `has repro` `platform:windows` `area:tools`
- [#118031](https://github.com/anthropics/claude-code/issues/118031) WebFetch refuses RSS/Atom feeds due to robots.txt, breaking feed summaries in cloud scheduled tasks `enhancement` `area:tools` `area:routines`
- [#118030](https://github.com/anthropics/claude-code/issues/118030) [BUG] False positive safeguards_refusal (biology) on retrospective clinical EEG ML project `bug` `platform:macos` `area:model` `regression`
- [#118029](https://github.com/anthropics/claude-code/issues/118029) [FEATURE] VS Code extension: let claude-vscode.toggleDictation send the prompt when it stops dictation `enhancement` `platform:linux` `area:ide` `platform:vscode`
- [#118028](https://github.com/anthropics/claude-code/issues/118028) achei desorganizado ter uma conversa com subconversas, prefiro conversas separa… `enhancement` `area:ui`
- [#118021](https://github.com/anthropics/claude-code/issues/118021) [MODEL] Sabotaged an explicit "no results before the form" gating rule, then refused a direct request to post an issue `bug` `platform:macos` `area:model`
- [#118027](https://github.com/anthropics/claude-code/issues/118027) [GitHub integration] `bug` `github-integration`
- [#118026](https://github.com/anthropics/claude-code/issues/118026) Projects (beta) feedback: access to the diff wnated `enhancement`
- [#118025](https://github.com/anthropics/claude-code/issues/118025) As tasks que o agente cria ao longo de um prompt, em varias vezes recentemente … `bug` `area:ui` `area:desktop`
- [#118024](https://github.com/anthropics/claude-code/issues/118024) Bug: La app se congela al trabajar en un chat de proyecto `bug` `platform:windows` `area:desktop`

#### 🔒 Closed Issues
- [#116198](https://github.com/anthropics/claude-code/issues/116198) [BUG] Desktop Background tasks panel hides one-shot CronCreate jobs and shows the un-jittered next-run time
- [#118042](https://github.com/anthropics/claude-code/issues/118042) Closed - please delete

### OpenAI Codex (`openai/codex`)

**Stars:** 138,818 · **Open issues:** 31,297 · **Last push:** <1h ago

On December 17, 2026, OpenAI Codex released two new alpha versions: rust-v0.179.0-alpha.5.1 and rust-v0.180.0-alpha.2. Key merged features included enhancements to tool management, such as caching top-level tool declarations (#68728) and skipping unnecessary instructions in incremental tool windows (#68727). Other significant updates involved the integration of an opt-in image blob storage for local rollouts (#68704) and improvements to the persistent Guardian v3 shadow reviews (#68695). Among the new issues, users reported a significant quota regression with ChatGPT Plus, noting that 40% of the daily allowance was consumed in just four minutes (#68537).

#### 🚀 New Releases
- [rust-v0.179.0-alpha.5.1](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.5.1) 0.179.0-alpha.5.1
- [rust-v0.180.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.2) 0.180.0-alpha.2

#### ✅ Merged PRs
- [#68728](https://github.com/openai/codex/pull/68728) Cache top-level tool declarations and hashes within a turn
- [#68727](https://github.com/openai/codex/pull/68727) Skip rendering top-level instructions for incremental tool windows
- [#68719](https://github.com/openai/codex/pull/68719) Distinguish delegations and automation prompts from tool results
- [#68714](https://github.com/openai/codex/pull/68714) Use `incremental_tools` for regular GCP Responses
- [#68704](https://github.com/openai/codex/pull/68704) Add opt-in image blob storage for local rollouts
- [#68702](https://github.com/openai/codex/pull/68702) Hide redundant `skills.read` handles in the host skill catalog
- [#68701](https://github.com/openai/codex/pull/68701) Align partial TUI transcripts above the composer
- [#68699](https://github.com/openai/codex/pull/68699) Support sharing model requests and responses with CLI bug reports
- [#68698](https://github.com/openai/codex/pull/68698) Keep the persistent goal timer aligned when paging in the TUI
- [#68696](https://github.com/openai/codex/pull/68696) Add `--forced-login-method` to `codex app-server`
- [#68695](https://github.com/openai/codex/pull/68695) Support persistent Guardian v3 shadow reviews
- [#68693](https://github.com/openai/codex/pull/68693) Queue subscribed posts for persistent Guardian reviewers
- [#68692](https://github.com/openai/codex/pull/68692) Share one Guardian v3 thread across persistent shadow reviews
- [#68691](https://github.com/openai/codex/pull/68691) Add a mailbox interface for persistent Guardian shadow reviews
- [#68690](https://github.com/openai/codex/pull/68690) Prefer `--effort` in the TypeScript SDK when the CLI supports it
- [#68687](https://github.com/openai/codex/pull/68687) Preserve native filenames when joining paths in `PathUri`
- [#68685](https://github.com/openai/codex/pull/68685) Support storing paginated rollout images by content hash
- [#68684](https://github.com/openai/codex/pull/68684) Include slow and failed hook timings in logs for the reported thread
- [#68680](https://github.com/openai/codex/pull/68680) Honor credential file masking in Linux sandbox profiles
- [#68677](https://github.com/openai/codex/pull/68677) Report where and why secure Codex credential saves fail
- [#68676](https://github.com/openai/codex/pull/68676) Fix Show in Finder for macOS TUI sidebar previews
- [#68674](https://github.com/openai/codex/pull/68674) Add a deduplicating SQLite store for rollout images
- [#68671](https://github.com/openai/codex/pull/68671) Add `env://` URIs for files in registered environments
- [#68666](https://github.com/openai/codex/pull/68666) Add a one-shot broker exchange for workload identity grants
- [#68665](https://github.com/openai/codex/pull/68665) Enable `incremental_exec_tools` by default
- [#68664](https://github.com/openai/codex/pull/68664) Report Windows MXC launch failures with distinct exit codes
- [#68663](https://github.com/openai/codex/pull/68663) Keep async question text literal when resolving mentions
- [#68662](https://github.com/openai/codex/pull/68662) Avoid redundant reasoning effort updates in forked agents
- [#68659](https://github.com/openai/codex/pull/68659) Show elapsed time in the TUI hook status after five seconds
- [#68658](https://github.com/openai/codex/pull/68658) Bump `mxc-sdk` from 1.1.0 to 1.2.0
- [#68656](https://github.com/openai/codex/pull/68656) Enable Statsig gates by default in builds with a bundled client key
- [#68655](https://github.com/openai/codex/pull/68655) Use “press” instead of “type” in the `Esc Esc` tooltip
- [#68654](https://github.com/openai/codex/pull/68654) Use bundled defaults for unknown ChatGPT models
- [#68651](https://github.com/openai/codex/pull/68651) Preserve TUI message text when terminals render `•` as two columns
- [#68650](https://github.com/openai/codex/pull/68650) Require JSON objects for workload identity token exchange responses
- [#68649](https://github.com/openai/codex/pull/68649) Preload Cloud tasks across the filtered Command Center list
- [#68646](https://github.com/openai/codex/pull/68646) Preserve the Daybreak choice for each queued message
- [#68643](https://github.com/openai/codex/pull/68643) Scope resume picker directory filters to the owning backend
- [#68642](https://github.com/openai/codex/pull/68642) Fix Enter and Backspace in external editors on Windows
- [#68641](https://github.com/openai/codex/pull/68641) Use bundled settings for models omitted from the OpenAI catalog
- [#68637](https://github.com/openai/codex/pull/68637) Treat `workload_grants` as a single managed requirement
- [#68636](https://github.com/openai/codex/pull/68636) Recheck host policy for each MITM request after `CONNECT`
- [#68635](https://github.com/openai/codex/pull/68635) Apply Daybreak program propagation to resumed threads
- [#68630](https://github.com/openai/codex/pull/68630) Remove the redundant `Sandboxable` trait from tool runtimes
- [#68629](https://github.com/openai/codex/pull/68629) Let the embedded app server own SQLite startup and recovery
- [#68621](https://github.com/openai/codex/pull/68621) Add reusable SQLite storage for embedded app servers
- [#68619](https://github.com/openai/codex/pull/68619) Write rotating diagnostic logs for each TUI launch by default
- [#68620](https://github.com/openai/codex/pull/68620) Attach recent TUI session logs to diagnostic reports
- [#68618](https://github.com/openai/codex/pull/68618) Account for pending user text in pre-turn auto-compaction

#### 🐛 New Issues
- [#68580](https://github.com/openai/codex/issues/68580) [ChatGPT Projects][Windows + Web] Existing project stuck on GPT-6.2 Sol Instant; higher effort locked `bug` `windows-os` 💬5
- [#68537](https://github.com/openai/codex/issues/68537) ChatGPT Plus shared quota regression report: 40% of 5-hour allowance in ~4 minutes; missing current-day attribution `bug` `rate-limits` 💬4
- [#68518](https://github.com/openai/codex/issues/68518) Skydive: every task fails with "Couldn't connect to Skydive" on macOS (TimeoutError Code 23) `bug` `app` `connectivity` `computer-use` 💬5
- [#68583](https://github.com/openai/codex/issues/68583) Shared ChatGPT/Codex weekly allowance decreases overnight with no active usage (Plus) `bug` `rate-limits` 💬3
- [#68614](https://github.com/openai/codex/issues/68614) [Windows][Codex Desktop] Repeated capacity errors after successful tool calls despite available quota, including direct ChatGPT login `bug` `windows-os` `app` `connectivity` 💬3
- [#68724](https://github.com/openai/codex/issues/68724) Open AI MERGED Codex/ChatGBT USAGE togather so now you use 50x more usage when doing stuff, might as well go back to Claude AI `enhancement` `rate-limits` `app` 💬2
- [#68587](https://github.com/openai/codex/issues/68587) codex exec --output-schema can silently run a second goal turn and exit 0 when it fails `bug` `exec` `CLI` 💬2
- [#68715](https://github.com/openai/codex/issues/68715) Codex Desktop sign-in fails with "duplicate workspace in routing discovery" – Duplicate Personal workspaces and HTTP 432 `bug` `auth` `app` 💬2
- [#68675](https://github.com/openai/codex/issues/68675) Codex CLI usage limit does not reset after the displayed reset time on ChatGPT Plus `bug` `rate-limits` `CLI` 💬2
- [#68454](https://github.com/openai/codex/issues/68454) Severe GPT-6.3 Astra capability regression after updating to 0.178.0-alpha.5 `bug` `model-behavior` `app` 💬2
- [#68722](https://github.com/openai/codex/issues/68722) Cyber blocks for game engine work `bug` `app` `safety-check` 💬1
- [#68720](https://github.com/openai/codex/issues/68720) Conversations under the Cloud Default Environment cannot be deleted, which affects normal use. Please fix this issue. `bug` `app` `session` 💬1
- [#68713](https://github.com/openai/codex/issues/68713) Standalone takeover hits cyber_policy on its first turn and loses two reviewers `bug` `app` `safety-check` `subagent` 💬1
- [#68712](https://github.com/openai/codex/issues/68712) Nine consecutive cyber_policy failures during implementation follow-up `bug` `app` `safety-check` 💬1
- [#68711](https://github.com/openai/codex/issues/68711) Fresh standalone chat hits cyber_policy while reconstructing a prior review `bug` `app` `safety-check` 💬1
- [#68708](https://github.com/openai/codex/issues/68708) Code review hits cyber_policy again when submitting existing findings `bug` `code-review` `app` `safety-check` 💬1
- [#68710](https://github.com/openai/codex/issues/68710) One reviewer hits cyber_policy twice, then the parent fails on review-history questions `bug` `app` `safety-check` `subagent` 💬1
- [#68709](https://github.com/openai/codex/issues/68709) Attached recovery chat hits cyber_policy twice on ordinary follow-up questions `bug` `app` `safety-check` 💬1
- [#68726](https://github.com/openai/codex/issues/68726) [macOS] Full-screen Codex intermittently stalls while typing Pinyin, main thread waiting in SLSWindowServerClientSpaceCopyOwners `bug` `app` `performance`
- [#68725](https://github.com/openai/codex/issues/68725) [ChatGPT macOS + web] Replies to selected-text comments stop at the first :codex-annotation marker, hiding the rest of the answer `bug`
- [#68723](https://github.com/openai/codex/issues/68723) [iOS Remote Control][Windows/WSL] Explicit hostId deep links silently open stale Windows history instead of active Ubuntu conversation `bug` `windows-os` `iOS` `session`
- [#68721](https://github.com/openai/codex/issues/68721) [macOS][Skydive] Complete system freeze after rapid keyboard input `bug` `app` `performance`
- [#68718](https://github.com/openai/codex/issues/68718) YouTrack connector reconnect fails with HTTP 400 at OAuth callback on macOS `bug` `auth` `mcp`
- [#68717](https://github.com/openai/codex/issues/68717) [macOS Intel] Live Voice button disappears when a local project folder is attached `bug` `app`
- [#68716](https://github.com/openai/codex/issues/68716) [Windows] Dictation stops mid-answer when an already visible Plan mode question flickers `bug` `windows-os` `app` `plan`
- [#68707](https://github.com/openai/codex/issues/68707) [macOS] Local desktop executors become unavailable when two same-account Macs run ChatGPT; restarting one restores access `bug` `connectivity` `computer-use`
- [#68706](https://github.com/openai/codex/issues/68706) Codex App: Project tags as selectors for cross-project agent tasks `enhancement` `agent` `app`
- [#68705](https://github.com/openai/codex/issues/68705) Allow disabling WebSocket transport without losing native Codex features such as Composer Predictions `enhancement` `app` `connectivity` `config`
- [#68703](https://github.com/openai/codex/issues/68703) Codex Desktop: parent cannot reconcile subagent cleanup after wait_agent returns not_found `bug` `app` `subagent`

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 110,022 · **Open issues:** 846 · **Last push:** 1h ago

On December 17, 2026, Gemini CLI released version v0.76.0-nightly.20261217.g34a994f4e, which includes important fixes such as making older tool response collapsing idempotent and batch-gated, and ensuring that unclosed untrusted_context tags fail closed while preserving delimiters during truncation. Significant merged pull requests addressed improvements in directory content signatures and linter cache scoping based on runtime, along with applying similar fixes related to untrusted_context tags. Notably, no new issues were reported in the last 24 hours, indicating a stable period for the project.

#### 🚀 New Releases
- [v0.76.0-nightly.20261217.g34a994f4e](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261217.g34a994f4e) Release v0.76.0-nightly.20261217.g34a994f4e

#### ✅ Merged PRs
- [#30864](https://github.com/google-gemini/gemini-cli/pull/30864) fix(core,cli): add directory content signatures and filter CLI-managed files during extension copy
- [#30870](https://github.com/google-gemini/gemini-cli/pull/30870) fix(core): fail closed on unclosed untrusted_context tags and preserve delimiters on truncation
- [#30871](https://github.com/google-gemini/gemini-cli/pull/30871) fix(ci): scope linter cache by runtime and ignore .gemini-linters
- [#30597](https://github.com/google-gemini/gemini-cli/pull/30597) fix(core): make older tool response collapsing idempotent and batch-gated

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,587 · **Open issues:** 2,243 · **Last push:** <1h ago

On December 17, 2026, GitHub Copilot CLI released versions v1.0.129-2, v1.0.129-1, and v1.0.129-0, introducing important fixes such as resolving macOS sandboxing issues and allowing Deno commands on Windows to download remote modules without predefined directories. Noteworthy additions include the ability to load project skills from `.copilot/skills/` and enhancements for automated session recovery after policy refresh interruptions. The day also saw the emergence of several critical issues, with the most significant being issue #5774, which highlights a regression in version 1.0.128 where plugin skills fail to load correctly when using specific VS Code-documented fields.

#### 🚀 New Releases
- [v1.0.129-2](https://github.com/github/copilot-cli/releases/tag/v1.0.129-2) 1.0.129-2
- [v1.0.129-1](https://github.com/github/copilot-cli/releases/tag/v1.0.129-1) 1.0.129-1
- [v1.0.129-0](https://github.com/github/copilot-cli/releases/tag/v1.0.129-0) 1.0.129-0
- [v1.0.128](https://github.com/github/copilot-cli/releases/tag/v1.0.128) 1.0.128

#### 🐛 New Issues
- [#5774](https://github.com/github/copilot-cli/issues/5774) Regression in 1.0.128: Plugin skills fail to load when SKILL.md frontmatter uses VS Code-documented fields (`user-invocable`, `argument-hint`) `triage` 💬1
- [#5777](https://github.com/github/copilot-cli/issues/5777) Show when ! shell commands run outside the sandbox `triage` 💬1
- [#5788](https://github.com/github/copilot-cli/issues/5788) Support native video input and audiovisual understanding with GPT-6.3 Astra `triage`
- [#5787](https://github.com/github/copilot-cli/issues/5787) Windows: orphaned shared tgrep.exe after VS Code update causes owners.reap receipt-expired loop and blocks new session creation for up to 3 hours `triage`
- [#5786](https://github.com/github/copilot-cli/issues/5786) Windows: Remote Control fails to persist captured tool output (os error 5) `triage`
- [#5785](https://github.com/github/copilot-cli/issues/5785) Allow dismissing repeated administrator-managed model notice `triage`
- [#5783](https://github.com/github/copilot-cli/issues/5783) Assisted Permissions in autopilot denies actions that are pre-approved or that the user approved in chat, with no way to approve them `triage`
- [#5782](https://github.com/github/copilot-cli/issues/5782) Copilot CLI 1.0.128 fails to start with Intel Mac binary `triage`
- [#5781](https://github.com/github/copilot-cli/issues/5781) Linux/NFSv4: every MCP config read fails with "Shared writer storage I/O failed (os_error=9)" because .mcp-writer.lock is flock(LOCK_EX)ed through an O_RDONLY fd `triage`
- [#5779](https://github.com/github/copilot-cli/issues/5779) Windows: Roslyn LSP watcher snapshot takes 19 seconds `triage`
- [#5780](https://github.com/github/copilot-cli/issues/5780) Raw transcript view (Ctrl+X, R) resets every session; no setting to make it the default `triage`
- [#5778](https://github.com/github/copilot-cli/issues/5778) Display full reasoning live `triage`
- [#5776](https://github.com/github/copilot-cli/issues/5776) BYOK: Changing reasoning effort via /model updates the UI but sends stale reasoning.effort to the provider (v1.0.128-2) `triage`
- [#5775](https://github.com/github/copilot-cli/issues/5775) AVOID $10 SUMMARIES — configurable compaction model `triage`
- [#5773](https://github.com/github/copilot-cli/issues/5773) Windows: C# language server leaked 12.2M handles / 15 GB and hung during termination `triage`

#### 🔒 Closed Issues
- [#4764](https://github.com/github/copilot-cli/issues/4764) Auto approval stops working after ~1 hour
- [#3976](https://github.com/github/copilot-cli/issues/3976) native `tgrep` indexer OOM-kills the host on large monorepos (no upper bound / memory cap)
- [#5366](https://github.com/github/copilot-cli/issues/5366) Remote MCP OAuth (Microsoft Entra): calls fail after the access token expires while mcp.list still says connected; only restartServer recovers
- [#5623](https://github.com/github/copilot-cli/issues/5623) Windows: shell tool and git fail with "Access is denied. (os error 5)" when the CLI runs inside an AppContainer (named pipes in the global namespace)
- [#5711](https://github.com/github/copilot-cli/issues/5711) Ctrl+V does not paste text into ask_user free-text answers

### OpenCode (`anomalyco/opencode`)

**Stars:** 233,609 · **Open issues:** 4,562 · **Last push:** <1h ago

On December 17, 2026, OpenCode marked a routine day with no new releases, but several important changes were merged into the codebase. Notable features included enhancements to the desktop experience, such as opening links in the default browser (#71939), a rework of the navigation layout and sidebar (#71934), and more compact permission prompts (#71526). Key fixes were also addressed, including server-scoping for catalog lookups (#71931) and improvements to session management across servers (#71910, #71904). Among the notable new issues, a bug related to the chat composer on mobile (#71893) received attention as it prevents users from editing text effectively.

#### ✅ Merged PRs
- [#71939](https://github.com/anomalyco/opencode/pull/71939) feat(desktop): open links in the default browser with a link menu
- [#71938](https://github.com/anomalyco/opencode/pull/71938) feat(desktop): drop the provider logo from the model picker button
- [#71934](https://github.com/anomalyco/opencode/pull/71934) feat(desktop): make navigation the only layout and rework the sidebar
- [#71526](https://github.com/anomalyco/opencode/pull/71526) feat(desktop): make permission prompts more compact
- [#71933](https://github.com/anomalyco/opencode/pull/71933) perf(desktop): skip idle chip preview bumps, gate polls, and harden guards
- [#71931](https://github.com/anomalyco/opencode/pull/71931) fix(desktop,mentions): scope catalogs, searches, and session-ref lookups per server
- [#71932](https://github.com/anomalyco/opencode/pull/71932) chore(desktop): bump rune pin to 2ab4a768c4 (24 commits)
- [#71907](https://github.com/anomalyco/opencode/pull/71907) fix(desktop): isolate queue drafts, undo, and in-flight quotes across servers
- [#71924](https://github.com/anomalyco/opencode/pull/71924) chore(desktop): bump rune pin to 1c573edf34 (13 commits)
- [#71906](https://github.com/anomalyco/opencode/pull/71906) fix(desktop): guard files UTF-8 links, worker unwinds, find queue, and server switches
- [#71911](https://github.com/anomalyco/opencode/pull/71911) fix(desktop,restore): server-scope offline copies and preview state
- [#71905](https://github.com/anomalyco/opencode/pull/71905) fix(desktop,notifications): server-scope toast IDs/actions and pace retries
- [#71915](https://github.com/anomalyco/opencode/pull/71915) fix(desktop,subagents): server-scope shells, followers, activity, and wire replies
- [#71918](https://github.com/anomalyco/opencode/pull/71918) fix(desktop): guard open-in clock/allowlist and office sheet/open cleanup
- [#71916](https://github.com/anomalyco/opencode/pull/71916) fix(desktop): scope fulltext search, agent rows, and todos per server
- [#71922](https://github.com/anomalyco/opencode/pull/71922) docs(console): document Go Teams mid-period seat prorating
- [#71917](https://github.com/anomalyco/opencode/pull/71917) chore(desktop): bump rune pin to f7d0a56ce4 (61 commits)
- [#67536](https://github.com/anomalyco/opencode/pull/67536) fix(desktop): keep sessions with running background scripts or shells under Working
- [#71921](https://github.com/anomalyco/opencode/pull/71921) refactor(desktop,narrow): drop pending_wake cell and read View::Pending in poll
- [#71904](https://github.com/anomalyco/opencode/pull/71904) fix(desktop,connect): scope connect jobs, replies, and dialog catalogs by ServerKey
- [#71914](https://github.com/anomalyco/opencode/pull/71914) refactor(desktop): register Automations scenes outside the feature module
- [#71910](https://github.com/anomalyco/opencode/pull/71910) fix(desktop,narrow): server-scope narrow views, routes, memos, and pending wakes
- [#71899](https://github.com/anomalyco/opencode/pull/71899) chore(desktop): bump rune pin to c0afcc3f66 (68 commits)
- [#71895](https://github.com/anomalyco/opencode/pull/71895) fix(desktop,composer): server-scope failed exec restore and guard type-to-compose
- [#71854](https://github.com/anomalyco/opencode/pull/71854) fix(desktop,review): fetch session-local expanded text, guard cross-server reads, and preserve view state
- [#71894](https://github.com/anomalyco/opencode/pull/71894) fix(desktop,switcher): scope archived-session restore and row marks per server
- [#71891](https://github.com/anomalyco/opencode/pull/71891) chore(desktop): bump rune pin to 3988e6241f (72 commits)
- [#71890](https://github.com/anomalyco/opencode/pull/71890) docs: update GUI plugin docs for plugin.toml plugins
- [#71855](https://github.com/anomalyco/opencode/pull/71855) perf(desktop,find): route Find retire drops through drop_off_ui and skip empty-query rebuilds
- [#71888](https://github.com/anomalyco/opencode/pull/71888) fix(desktop): raise full-release web wasm budget
- [#71876](https://github.com/anomalyco/opencode/pull/71876) chore(desktop): bump rune pin to dd9651244e

#### 🐛 New Issues
- [#71935](https://github.com/anomalyco/opencode/issues/71935) [FEATURE]: Compare price of models table with filter tabs `type/feature` `inference/zen` 💬4
- [#71837](https://github.com/anomalyco/opencode/issues/71837) Tool-call parameter loss: fields silently dropped between intent and wire (intermittent, multi-server) `triaging` `type/bug` `area/mcp` `platform/macos` 💬4
- [#71892](https://github.com/anomalyco/opencode/issues/71892) mobile: RTL text with embedded Latin words/numbers is reordered and unreadable `type/bug` `version/v2` `area/mobile` `platform/android` 💬4
- [#71886](https://github.com/anomalyco/opencode/issues/71886) Text rendering issue in Opencode Dev – characters partially missing `type/bug` `area/desktop` `version/v2` `platform/windows` 💬4
- [#71893](https://github.com/anomalyco/opencode/issues/71893) mobile: tapping inside the chat composer does not keep the caret, so text cannot be edited `type/bug` `version/v2` `area/mobile` `platform/android` 💬3
- [#71882](https://github.com/anomalyco/opencode/issues/71882) [FEATURE]: read assistant replies aloud (TTS) - local voice plugin prototype available `type/feature` `area/plugins` `version/v2` `platform/windows` 💬3
- [#71843](https://github.com/anomalyco/opencode/issues/71843) buggy opencode Dev UI `triaging` `type/bug` `area/desktop` `version/v2` 💬2
- [#71928](https://github.com/anomalyco/opencode/issues/71928) plugins: session http.response hook mutations ignored by provider in 2.5.1 `type/bug` `area/plugins` `inference/go` `version/v2` 💬2
- [#71830](https://github.com/anomalyco/opencode/issues/71830) desktop: "Toggle Sidebar" is a silent no-op in Top interface mode `type/bug` `area/desktop` `version/v2` `platform/windows` 💬2
- [#71902](https://github.com/anomalyco/opencode/issues/71902) mcp: session teardown can rotate and lose a refresh token `type/bug` `status/repro-simulated` `area/mcp` `version/v2` 💬2
- [#71896](https://github.com/anomalyco/opencode/issues/71896) /redo in a forked session starts a model turn nobody asked for `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#71643](https://github.com/anomalyco/opencode/issues/71643) [Bug]: DeepSeek Go models succeed while "Allow models hosted in China" is off `type/bug` `area/providers` `inference/go` 💬2
- [#71782](https://github.com/anomalyco/opencode/issues/71782) permissions: ask escalations (evaluate-hook and configured rules) silently allow - action executes without prompt; deny works `triaging` `type/bug` `area/core` `version/v2` 💬2
- [#71878](https://github.com/anomalyco/opencode/issues/71878) build web fails on dev: web-icons.mjs cannot parse static_body! icon bodies `reproduced` 💬2
- [#71883](https://github.com/anomalyco/opencode/issues/71883) Fork "Full session" after /undo copies the undone messages back `type/bug` `status/repro-simulated` `area/sessions-storage` `version/v2` 💬2
- [#71872](https://github.com/anomalyco/opencode/issues/71872) i18n (pl): wrong plural form for subagent count — "3 podagenty" instead of "3 podagentów" `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#71865](https://github.com/anomalyco/opencode/issues/71865) core: pre-promote turn failure orphans admitted user prompt in session_inbox across restart `status/repro-simulated` 💬2
- [#71929](https://github.com/anomalyco/opencode/issues/71929) Agent steps limit: last step still sends tools, turn can end with no reply `type/feature` `area/core` `version/v2` `platform/linux` 💬1
- [#71927](https://github.com/anomalyco/opencode/issues/71927) Error: Desktop IPC handler failed `type/bug` `area/service` `version/v2` `platform/windows` 💬1
- [#71926](https://github.com/anomalyco/opencode/issues/71926) bug `type/bug` `area/desktop` `version/v2` 💬1
- [#71925](https://github.com/anomalyco/opencode/issues/71925) Agent still believes it is in Plan mode after switching to Build, causing an endless refusal loop `type/bug` `area/providers` `version/v2` `platform/linux` 💬1
- [#71923](https://github.com/anomalyco/opencode/issues/71923) [FEATURE]: Expose composer editing and keyboard APIs for modal editing plugins in Desktop Rune `type/feature` `area/plugins` `version/v2` 💬1
- [#71913](https://github.com/anomalyco/opencode/issues/71913) [FEATURE]: "Nearby agents" setting to auto-discover and connect OpenCode agents on the same network `type/feature` `area/core` `version/v2` 💬1
- [#71900](https://github.com/anomalyco/opencode/issues/71900) MCP: start a session from a server's known tool list, and connect it in the background `type/feature` `area/mcp` `version/v2` 💬1
- [#71898](https://github.com/anomalyco/opencode/issues/71898) billing: parallel subagents charged $11.23 to balance (not Go plan), no cost confirmation `type/support` `area/providers` `inference/zen` `inference/go` 💬1
- [#71887](https://github.com/anomalyco/opencode/issues/71887) build web fails the full-release wasm size budget on dev 💬1
- [#71884](https://github.com/anomalyco/opencode/issues/71884) False positive time manipulation detection blocking AI usage `type/bug` 💬1
- [#71940](https://github.com/anomalyco/opencode/issues/71940) macOS: opencode-cli exceeds the 24.86 KB/s disk-write limit (SQLite commits during agent turns) `type/bug` `area/sessions-storage` `version/v2` `platform/macos`

#### 🔒 Closed Issues
- [#66602](https://github.com/anomalyco/opencode/issues/66602) compaction: context-overflow error returned as HTTP 200 is not classified, so the summary request is never shrunk
- [#71837](https://github.com/anomalyco/opencode/issues/71837) Tool-call parameter loss: fields silently dropped between intent and wire (intermittent, multi-server)
- [#71882](https://github.com/anomalyco/opencode/issues/71882) [FEATURE]: read assistant replies aloud (TTS) - local voice plugin prototype available
- [#71843](https://github.com/anomalyco/opencode/issues/71843) buggy opencode Dev UI
- [#71928](https://github.com/anomalyco/opencode/issues/71928) plugins: session http.response hook mutations ignored by provider in 2.5.1
- [#71830](https://github.com/anomalyco/opencode/issues/71830) desktop: "Toggle Sidebar" is a silent no-op in Top interface mode
- [#71782](https://github.com/anomalyco/opencode/issues/71782) permissions: ask escalations (evaluate-hook and configured rules) silently allow - action executes without prompt; deny works
- [#71878](https://github.com/anomalyco/opencode/issues/71878) build web fails on dev: web-icons.mjs cannot parse static_body! icon bodies
- [#71927](https://github.com/anomalyco/opencode/issues/71927) Error: Desktop IPC handler failed
- [#71926](https://github.com/anomalyco/opencode/issues/71926) bug
- [#71925](https://github.com/anomalyco/opencode/issues/71925) Agent still believes it is in Plan mode after switching to Build, causing an endless refusal loop
- [#71898](https://github.com/anomalyco/opencode/issues/71898) billing: parallel subagents charged $11.23 to balance (not Go plan), no cost confirmation
- [#71887](https://github.com/anomalyco/opencode/issues/71887) build web fails the full-release wasm size budget on dev
- [#71884](https://github.com/anomalyco/opencode/issues/71884) False positive time manipulation detection blocking AI usage
- [#70360](https://github.com/anomalyco/opencode/issues/70360) desktop: embedded browser tab crashes when switching views on macOS (renderer exit code 5)

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,424 · **Open issues:** 2,652 · **Last push:** <1h ago

On December 17, 2026, Qwen Code released version v0.30.5, introducing a Web Shell feature that allows users to open pull requests within an in-app detail view showcasing changed files and CI status, along with support for Merge, Auto-merge, and Draft PRs. Additionally, the SDK TypeScript saw its own release at v0.1.56. Key improvements in merged pull requests included a fix to prevent read-only teammate task lists from entering infinite spin loops and enhancements to the web shell for monitoring hourly usage and model shares. Among new issues, a significant problem was reported regarding the main CI failing on E2E tests related to unchanged prompts being omitted, highlighting ongoing challenges in testing workflows.

#### 🚀 New Releases
- [v0.30.5](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.5) Release v0.30.5
- [sdk-typescript-v0.1.56](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.56) SDK TypeScript Release v0.1.56

#### ✅ Merged PRs
- [#20996](https://github.com/QwenLM/qwen-code/pull/20996) test(web-shell): guard composer shadows and browser colors across themes
- [#20993](https://github.com/QwenLM/qwen-code/pull/20993) fix(core): prevent read-only teammate task_list spin loops and interrupt busy shutdowns
- [#20987](https://github.com/QwenLM/qwen-code/pull/20987) feat(web-shell): inspect hourly usage and model shares in Daemon Status
- [#20936](https://github.com/QwenLM/qwen-code/pull/20936) fix(cli): fail fast on duplicate/nested managed --workspace and mark front-door design implemented

#### 🐛 New Issues
- [#20912](https://github.com/QwenLM/qwen-code/issues/20912) Main CI failed: E2E Tests — interactive/submitted-prompt-provenance.test.ts > … > omits submitted_prompt when an unchanged prompt is reca… `status/needs-triage` `type/bug` 💬7
- [#20962](https://github.com/QwenLM/qwen-code/issues/20962) proposal(managed-agent): load-test per-Turn Session locks and narrow the remaining root and tenant locks `type/feature-request` `category/performance` `area: managed` `managed-agent-server` 💬4
- [#20991](https://github.com/QwenLM/qwen-code/issues/20991) Agent Team: read-only teammates spin forever on `task_list` against an empty task list — no turn/time budget, and shutdown requests are never read `priority/P1` `type/bug` `category/core` `roadmap/multi-agent` 💬3
- [#20975](https://github.com/QwenLM/qwen-code/issues/20975) Release Failed for v0.30.4 on 2026-12-16 `type/bug` `status/ready-for-agent` `autofix/skip` 💬3
- [#20892](https://github.com/QwenLM/qwen-code/issues/20892) Follow-ups deferred from #20641: archive ledger compaction concurrency, ACP archivedAt, and Arabic i18n `priority/P3` `type/feature-request` `scope/session-management` `scope/web-shell` 💬3
- [#20915](https://github.com/QwenLM/qwen-code/issues/20915) Qwen Code Desktop: smooth scrolling and UI animations ignore prefers-reduced-motion; no way to disable them `priority/P2` `type/bug` `category/ui` `scope/web-shell` 💬3
- [#20921](https://github.com/QwenLM/qwen-code/issues/20921) test(integration): ENOENT race scanning *.archive-generation.lock in tui-checkpoint-restore.test.ts `priority/P2` `type/bug` `scope/testing` 💬3
- [#21013](https://github.com/QwenLM/qwen-code/issues/21013) The tool scheduler records an error thrown by a confirmation callback as an unhandled exception `priority/P2` `type/bug` `category/tools` `scope/core` 💬2
- [#20931](https://github.com/QwenLM/qwen-code/issues/20931) perf(managed-agent): avoid Harness status requests for session reads that only need metadata `priority/P2` `type/feature-request` `category/performance` `scope/latency` 💬2
- [#20978](https://github.com/QwenLM/qwen-code/issues/20978) Release Failed for v0.30.3-nightly.20261216.7ee86c37 on 2026-12-16 `type/bug` `status/ready-for-agent` `autofix/skip` 💬2
- [#20977](https://github.com/QwenLM/qwen-code/issues/20977) can't see full thought/token output is overly limited `status/need-information` `priority/P3` `type/bug` `category/ui` 💬2
- [#20952](https://github.com/QwenLM/qwen-code/issues/20952) perf(managed-agent): avoid unnecessary transactions and locks in side-query and client-files stores `priority/P3` `type/feature-request` `category/performance` `area: managed` 💬2
- [#20918](https://github.com/QwenLM/qwen-code/issues/20918) ACP on the shared agent loop does not recheck a revision-bound plan exit after the invocation guard `priority/P2` `type/bug` `category/integration` `scope/session-management` 💬2
- [#20990](https://github.com/QwenLM/qwen-code/issues/20990) Main CI failed: Managed Agent gate — ManagedArtifactReadIntegrationTest.midstreamRevocationOrDeletionStopsAfterTheFirstByte(boolean)[2] `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-17)
- [#20334](https://github.com/QwenLM/qwen-code/issues/20334) Main CI failed: Qwen Code CI — src/serve/server-default-bridge-wiring.test.ts > … > uses the injected monitor factory and wires its verdict …
- [#14918](https://github.com/QwenLM/qwen-code/issues/14918) bug(web-shell): a failed Managed Agent request becomes raw text at the top of the pane, with no context or request id
- [#20676](https://github.com/QwenLM/qwen-code/issues/20676) perf(managed-agent): persist final model output and assistant message in one journal transaction
- [#16521](https://github.com/QwenLM/qwen-code/issues/16521) Main CI failed: SDK Java — HostedWorkspaceToolTurnIT.recordsLatencyWithDelayedRuntimeProvisioning (+2 more)
- [#20912](https://github.com/QwenLM/qwen-code/issues/20912) Main CI failed: E2E Tests — interactive/submitted-prompt-provenance.test.ts > … > omits submitted_prompt when an unchanged prompt is reca…
- [#17772](https://github.com/QwenLM/qwen-code/issues/17772) Web Shell: Archived conversations panel has no search, no workspace filter, no sorting, and no archive time
- [#19402](https://github.com/QwenLM/qwen-code/issues/19402) perf(core): eliminate large-transcript usage fallbacks (39 files = 74% of 35d cold replay / +808 MB RSS) and make Phase 1 discovery async
- [#16782](https://github.com/QwenLM/qwen-code/issues/16782) chore(core): remove the deprecated session-commit registry now that the amend guard no longer reads it
- [#20835](https://github.com/QwenLM/qwen-code/issues/20835) Hosted session sealing waits for recovery-image publication
- [#20092](https://github.com/QwenLM/qwen-code/issues/20092) deflake: scripts/tests/release-workflow.test.js › release workflow › clamps a malformed label-release-prs concurrency knob instead of disabling the throttle
- [#17570](https://github.com/QwenLM/qwen-code/issues/17570) Web Shell can apply a pending prompt's reasoning effort to a different session after navigation
- [#20991](https://github.com/QwenLM/qwen-code/issues/20991) Agent Team: read-only teammates spin forever on `task_list` against an empty task list — no turn/time budget, and shutdown requests are never read
- [#20975](https://github.com/QwenLM/qwen-code/issues/20975) Release Failed for v0.30.4 on 2026-12-16
- [#17387](https://github.com/QwenLM/qwen-code/issues/17387) Main CI failed: tui-parity — installed/npm-distribution.test.ts > global-ignore-scripts native uses actual installed entry and exits natur…
- [#20892](https://github.com/QwenLM/qwen-code/issues/20892) Follow-ups deferred from #20641: archive ledger compaction concurrency, ACP archivedAt, and Arabic i18n
- [#20915](https://github.com/QwenLM/qwen-code/issues/20915) Qwen Code Desktop: smooth scrolling and UI animations ignore prefers-reduced-motion; no way to disable them
- [#20921](https://github.com/QwenLM/qwen-code/issues/20921) test(integration): ENOENT race scanning *.archive-generation.lock in tui-checkpoint-restore.test.ts
- [#20032](https://github.com/QwenLM/qwen-code/issues/20032) Main CI failed: Qwen Code CI — src/ui/hooks/use-llm-stream.test.tsx > … > does not run host review-worktree cleanup in the tool sandbox
- [#20931](https://github.com/QwenLM/qwen-code/issues/20931) perf(managed-agent): avoid Harness status requests for session reads that only need metadata
- [#20807](https://github.com/QwenLM/qwen-code/issues/20807) Background task notification XML leaks into streamed assistant text after ordinary prose
- [#20952](https://github.com/QwenLM/qwen-code/issues/20952) perf(managed-agent): avoid unnecessary transactions and locks in side-query and client-files stores
- [#19771](https://github.com/QwenLM/qwen-code/issues/19771) feat(web-shell): support defaulting the mobile touch composer to collapsed on populated sessions
- [#20918](https://github.com/QwenLM/qwen-code/issues/20918) ACP on the shared agent loop does not recheck a revision-bound plan exit after the invocation guard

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

**Stars:** 396,328 · **Open issues:** 10,692 · **Last push:** <1h ago

On December 17, 2026, OpenClaw released version 2026.12.15-beta.2, which introduced key enhancements such as improved delivery check handling that prevents duplicate replies during retries and notification of scheduled job results back to the originating chat. Alongside this, several important merged pull requests addressed functionality, including allowing scheduled automations to publish checkouts within the same turn and permitting non-admin owners to run and edit automations. Notably, a new issue was reported regarding macOS app crashes due to an EXC_BAD_ACCESS error when exiting fullscreen mode, highlighting ongoing challenges in stability for that platform. Overall, it was a productive day for OpenClaw, emphasizing continuous improvements and responsiveness to user feedback.

#### 🚀 New Releases
- [v2026.12.15-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15-beta.2) openclaw 2026.12.15-beta.2
- [v2026.12.13](https://github.com/openclaw/openclaw/releases/tag/v2026.12.13) openclaw 2026.12.13

#### ✅ Merged PRs
- [#225377](https://github.com/openclaw/openclaw/pull/225377) fix: let scheduled automations publish a checkout and get the result in the same turn
- [#225267](https://github.com/openclaw/openclaw/pull/225267) fix(cli): let owners run and edit automations without admin
- [#207509](https://github.com/openclaw/openclaw/pull/207509) test: remove unused admission and token fixture inputs
- [#225498](https://github.com/openclaw/openclaw/pull/225498) fix(agents): keep CLI prompt hooks when optional context fails
- [#207516](https://github.com/openclaw/openclaw/pull/207516) test: simplify unused model and shutdown fixtures
- [#223373](https://github.com/openclaw/openclaw/pull/223373) fix(update): preserve historical bridges when recording new releases
- [#225471](https://github.com/openclaw/openclaw/pull/225471) refactor(codex): consolidate native run test fixtures
- [#223425](https://github.com/openclaw/openclaw/pull/223425) fix: show what triggered a Gateway shutdown when cleanup fails
- [#225474](https://github.com/openclaw/openclaw/pull/225474) improve(ui): skip unnecessary ranking work on live session list updates
- [#225494](https://github.com/openclaw/openclaw/pull/225494) fix(video): scope listed input limits and options to each model mode
- [#225502](https://github.com/openclaw/openclaw/pull/225502) improve(ci): speed up timing metadata collection
- [#225497](https://github.com/openclaw/openclaw/pull/225497) refactor(agents): simplify CLI run preparation tests
- [#225467](https://github.com/openclaw/openclaw/pull/225467) refactor(codex): reuse thread lifecycle test setup
- [#223426](https://github.com/openclaw/openclaw/pull/223426) fix(release): skip unused validator assets on build-only releases
- [#223378](https://github.com/openclaw/openclaw/pull/223378) fix(release): honor quota resets on pinned FRV evidence reads
- [#223376](https://github.com/openclaw/openclaw/pull/223376) fix: warn before retrying Code Mode calls that returned no result
- [#223394](https://github.com/openclaw/openclaw/pull/223394) fix(release): show fast-track expiry before human review
- [#223375](https://github.com/openclaw/openclaw/pull/223375) fix(release): withhold publisher dispatch until the signed tag is verified
- [#223411](https://github.com/openclaw/openclaw/pull/223411) fix(release): reconcile failed npm writes before rerun decisions
- [#223414](https://github.com/openclaw/openclaw/pull/223414) fix(android): identify failed Gradle download stages in release evidence
- [#223401](https://github.com/openclaw/openclaw/pull/223401) fix(release): flag adapter changes and compile the legacy WebSocket consumer
- [#223388](https://github.com/openclaw/openclaw/pull/223388) fix(release): wait for the exact npm tarball before install verification
- [#223395](https://github.com/openclaw/openclaw/pull/223395) fix(macos): retry an exhausted MLX submodule checkout before compilation
- [#223383](https://github.com/openclaw/openclaw/pull/223383) fix(release): wait for current-attempt predecessors before sealing child evidence
- [#225472](https://github.com/openclaw/openclaw/pull/225472) refactor(auto-reply): share native plugin command test fixtures
- [#225485](https://github.com/openclaw/openclaw/pull/225485) fix(code-mode): bound inline MCP server names in catalog prompts
- [#225477](https://github.com/openclaw/openclaw/pull/225477) fix: run local-agent process checks in their serial test lane
- [#225464](https://github.com/openclaw/openclaw/pull/225464) fix: give the first turn time before plugin updates on lean Gateways
- [#225490](https://github.com/openclaw/openclaw/pull/225490) test: remove unused fixture defaults and teardown
- [#224501](https://github.com/openclaw/openclaw/pull/224501) fix(reset): keep config-only reset from deleting workspace files and databases
- [#225476](https://github.com/openclaw/openclaw/pull/225476) fix(talk): preserve explicit transcription models across provider settings
- [#225473](https://github.com/openclaw/openclaw/pull/225473) improve(ci): speed up hourly test planning
- [#221329](https://github.com/openclaw/openclaw/pull/221329) fix: stop repeated compaction when a short chat still fits with its tools
- [#225481](https://github.com/openclaw/openclaw/pull/225481) fix: align reply admission test with completed operations
- [#223912](https://github.com/openclaw/openclaw/pull/223912) feat(memory): switch to Knowledge and import memories for every agent
- [#207306](https://github.com/openclaw/openclaw/pull/207306) test: trim unused lifecycle fixture data
- [#225479](https://github.com/openclaw/openclaw/pull/225479) test(agents): prune unused provider fixture setup
- [#225468](https://github.com/openclaw/openclaw/pull/225468) fix(agents): bound checkpoint history by the active model window
- [#225469](https://github.com/openclaw/openclaw/pull/225469) refactor(infra): share state migration test fixtures
- [#225475](https://github.com/openclaw/openclaw/pull/225475) fix: match quoted config values in chat tests
- [#225470](https://github.com/openclaw/openclaw/pull/225470) refactor(agents): simplify native hook relay test setup
- [#208282](https://github.com/openclaw/openclaw/pull/208282) test(skills): simplify publisher identity fixture
- [#225444](https://github.com/openclaw/openclaw/pull/225444) fix(agents): retire incompatible tool pins when model support changes
- [#225465](https://github.com/openclaw/openclaw/pull/225465) fix: align chat notice tests with visible content
- [#208323](https://github.com/openclaw/openclaw/pull/208323) fix(plugins): keep run-scoped capture receipts out of the shared installed index
- [#225455](https://github.com/openclaw/openclaw/pull/225455) fix(meta): accept native off defaults when Muse offers minimal effort
- [#225451](https://github.com/openclaw/openclaw/pull/225451) fix(voyage): apply configured embedding dimensions to queries and batches
- [#225457](https://github.com/openclaw/openclaw/pull/225457) fix: keep command-binding messages private
- [#225446](https://github.com/openclaw/openclaw/pull/225446) test(lmstudio): prove context-aware instance routing across transports
- [#210356](https://github.com/openclaw/openclaw/pull/210356) fix: keep Gateway cleanup from deleting a retiring plugin capture
- [#208429](https://github.com/openclaw/openclaw/pull/208429) test(gateway): simplify session-create fixtures
- [#225440](https://github.com/openclaw/openclaw/pull/225440) fix: bring back proactive follow-up cards for unrelated work
- [#224231](https://github.com/openclaw/openclaw/pull/224231) fix: keep local agent startup within its module budget
- [#225449](https://github.com/openclaw/openclaw/pull/225449) improve(ci): refresh adaptive test timing estimates
- [#225136](https://github.com/openclaw/openclaw/pull/225136) fix: reject unsupported video frame roles before generation
- [#225443](https://github.com/openclaw/openclaw/pull/225443) fix: include subagent cleanup runtime in compiled test workers
- [#225415](https://github.com/openclaw/openclaw/pull/225415) fix(ci): keep timing refresh failures visible and recoverable
- [#225439](https://github.com/openclaw/openclaw/pull/225439) fix(agents): respect model size withdrawal after a live refresh
- [#225447](https://github.com/openclaw/openclaw/pull/225447) fix(ci): keep declaration benchmarks on the selected revision
- [#225427](https://github.com/openclaw/openclaw/pull/225427) fix(providers): keep local model facts on the eligible chat row
- [#223260](https://github.com/openclaw/openclaw/pull/223260) fix: stop skills with API keys from crashing the Gateway through its environment
- [#215283](https://github.com/openclaw/openclaw/pull/215283) fix: stop admin agent conversations from freezing the Gateway while loading unrelated plugins
- [#225433](https://github.com/openclaw/openclaw/pull/225433) fix(code-mode): check for swarm declarations before reading them
- [#225359](https://github.com/openclaw/openclaw/pull/225359) improve: explain guest Code Mode in plain language on Remote access
- [#225423](https://github.com/openclaw/openclaw/pull/225423) fix: let MCP sign-in finish when the browser disconnects
- [#225428](https://github.com/openclaw/openclaw/pull/225428) fix(clawrouter): keep speech selections across blank Talk overrides
- [#207638](https://github.com/openclaw/openclaw/pull/207638) test(infra): prune unused fixture state and defaults
- [#225431](https://github.com/openclaw/openclaw/pull/225431) improve: stop building a new worktree template every time main moves
- [#225421](https://github.com/openclaw/openclaw/pull/225421) fix: show approval prompts for allowlisted Windows node commands
- [#225430](https://github.com/openclaw/openclaw/pull/225430) improve(ci): speed up cold protocol validator generation
- [#225422](https://github.com/openclaw/openclaw/pull/225422) fix: report interrupted chat runs as cancelled instead of timed out
- [#208437](https://github.com/openclaw/openclaw/pull/208437) test(gateway): simplify workspace-policy fixtures
- [#225410](https://github.com/openclaw/openclaw/pull/225410) fix(agents): preserve hook instructions during overflow recovery
- [#215765](https://github.com/openclaw/openclaw/pull/215765) fix: bind memory provenance to actual workspace resources
- [#208445](https://github.com/openclaw/openclaw/pull/208445) test(gateway): remove unused session fixture defaults
- [#225414](https://github.com/openclaw/openclaw/pull/225414) fix(ios): show long assistant replies in full without opening a menu
- [#225405](https://github.com/openclaw/openclaw/pull/225405) fix(agents): let participant turns request tools instead of refusing
- [#225413](https://github.com/openclaw/openclaw/pull/225413) fix: preserve code comparisons in diagnostic exports
- [#225402](https://github.com/openclaw/openclaw/pull/225402) fix(trajectory): let finished turns release memory during background cleanup
- [#225419](https://github.com/openclaw/openclaw/pull/225419) test(infra): prune unused outbound fixtures
- [#225406](https://github.com/openclaw/openclaw/pull/225406) test(ui): drop assertions on selectors removed from the Control UI
- [#225409](https://github.com/openclaw/openclaw/pull/225409) fix(copilot): share SDK client option construction
- [#213888](https://github.com/openclaw/openclaw/pull/213888) fix: reduce memory use for local auto-reply tests on Bun
- [#225407](https://github.com/openclaw/openclaw/pull/225407) fix(microsoft-foundry): preserve explicit backing models across selection
- [#225384](https://github.com/openclaw/openclaw/pull/225384) fix: keep Telegram report history in the selected topic
- [#225401](https://github.com/openclaw/openclaw/pull/225401) fix: release completed replies after settlement waits time out
- [#225385](https://github.com/openclaw/openclaw/pull/225385) fix: speed up local-agent process tests on Bun
- [#225403](https://github.com/openclaw/openclaw/pull/225403) fix(models): keep discovery metadata out of provider setup config
- [#225087](https://github.com/openclaw/openclaw/pull/225087) fix: keep Claude web search with workspace-only files
- [#225074](https://github.com/openclaw/openclaw/pull/225074) fix: keep Talk working after switching speech providers
- [#225404](https://github.com/openclaw/openclaw/pull/225404) improve(ui): avoid parsing live session updates twice per list check
- [#225399](https://github.com/openclaw/openclaw/pull/225399) fix: release completed WebChat runs while follow-ups are queued
- [#225379](https://github.com/openclaw/openclaw/pull/225379) fix(agents): release completed embedded turn messages
- [#225217](https://github.com/openclaw/openclaw/pull/225217) fix(cron): release the worker when the enabled scheduler is empty
- [#225389](https://github.com/openclaw/openclaw/pull/225389) fix(models): refresh custom chat size independently of context limits
- [#225391](https://github.com/openclaw/openclaw/pull/225391) refactor(minimax): derive Flash effort fallbacks from the model profile
- [#225208](https://github.com/openclaw/openclaw/pull/225208) fix(sessions): run requests from restricted sessions within the sender's mode
- [#225394](https://github.com/openclaw/openclaw/pull/225394) improve: avoid repeated worker archive extraction in CI
- [#225400](https://github.com/openclaw/openclaw/pull/225400) test: prune unused fixture arguments and state
- [#225367](https://github.com/openclaw/openclaw/pull/225367) improve(ci): shorten compiler graph discovery
- [#225370](https://github.com/openclaw/openclaw/pull/225370) improve: skip unrelated plugin manifests during startup maintenance
- [#215688](https://github.com/openclaw/openclaw/pull/215688) fix: make delegated configuration approvals reviewable
- [#225376](https://github.com/openclaw/openclaw/pull/225376) fix(kilocode): apply gateway payload policy to utility completions
- [#225353](https://github.com/openclaw/openclaw/pull/225353) fix(agents): release completed reply context from native hook relays
- [#225244](https://github.com/openclaw/openclaw/pull/225244) fix: show chat failures clearly and move helper progress into activity
- [#225150](https://github.com/openclaw/openclaw/pull/225150) test(doctor): protect linked plugins during bundled path repair
- [#225371](https://github.com/openclaw/openclaw/pull/225371) fix(llama-cpp): resolve managed chat size from pinned recipes
- [#224340](https://github.com/openclaw/openclaw/pull/224340) docs: move PR tooling script reference off the public docs site
- [#225380](https://github.com/openclaw/openclaw/pull/225380) test(agents): remove unused private fixture state
- [#225343](https://github.com/openclaw/openclaw/pull/225343) fix(tts): report speech-eligible voice fallbacks in synthesis order
- [#225358](https://github.com/openclaw/openclaw/pull/225358) test(ollama): check size and thinking refresh on digest changes
- [#225354](https://github.com/openclaw/openclaw/pull/225354) improve(ui): skip unused session detail work during live updates
- [#225357](https://github.com/openclaw/openclaw/pull/225357) refactor(agents): share idle compaction eligibility with cache warming
- [#225360](https://github.com/openclaw/openclaw/pull/225360) test(agents): prune unused fixtures and redundant checks
- [#225341](https://github.com/openclaw/openclaw/pull/225341) fix(test): stop Gateway settings leaking between test files
- [#225329](https://github.com/openclaw/openclaw/pull/225329) refactor(ui): share e2e gateway pairing step
- [#225344](https://github.com/openclaw/openclaw/pull/225344) fix(ollama): keep native reasoning separate across model switches
- [#225148](https://github.com/openclaw/openclaw/pull/225148) refactor(agents): select the CLI backend transport once
- [#225349](https://github.com/openclaw/openclaw/pull/225349) fix(nvidia): send Nemotron Ultra template defaults on chat requests
- [#225339](https://github.com/openclaw/openclaw/pull/225339) fix(ci): avoid rereading unchanged ratchet sources
- [#225342](https://github.com/openclaw/openclaw/pull/225342) test(agents): exercise permission refresh with Code Mode and Tool Search
- [#225292](https://github.com/openclaw/openclaw/pull/225292) fix(node): skip unused setup before connecting to the Gateway
- [#225338](https://github.com/openclaw/openclaw/pull/225338) feat(anthropic): bind embedded Mythos 5 reasoning to its model profile
- [#225348](https://github.com/openclaw/openclaw/pull/225348) fix(state): reuse verified databases after a clean volume move
- [#225335](https://github.com/openclaw/openclaw/pull/225335) test(agents): check GPT personality across warm turns and cold replay
- [#225165](https://github.com/openclaw/openclaw/pull/225165) fix: keep /btw on the compacted conversation
- [#225333](https://github.com/openclaw/openclaw/pull/225333) test(vercel): check effort and cached prefix across Messages routes
- [#225331](https://github.com/openclaw/openclaw/pull/225331) test(agents): follow Gemini profile instructions through CLI fallback
- [#208669](https://github.com/openclaw/openclaw/pull/208669) test(gateway): remove unused Talk fixture defaults
- [#225317](https://github.com/openclaw/openclaw/pull/225317) fix: avoid false command-output retention failures in CI
- [#225326](https://github.com/openclaw/openclaw/pull/225326) test(acpx): verify model effort across native fallback and compaction
- [#218167](https://github.com/openclaw/openclaw/pull/218167) fix: show on the watch that the agent is still working until the reply starts
- [#225336](https://github.com/openclaw/openclaw/pull/225336) fix: keep mention-policy lint checks passing
- [#225315](https://github.com/openclaw/openclaw/pull/225315) fix(ci): restore PostgreSQL conformance image pulls
- [#225272](https://github.com/openclaw/openclaw/pull/225272) fix(test): validate randomized prompt refreshes
- [#225063](https://github.com/openclaw/openclaw/pull/225063) refactor(copilot): migrate the harness to Copilot SDK v2
- [#225307](https://github.com/openclaw/openclaw/pull/225307) fix(runway): advertise an 8-second maximum for Veo videos
- [#225205](https://github.com/openclaw/openclaw/pull/225205) fix(agents): report the published system prompt after hooks and session pins
- [#225309](https://github.com/openclaw/openclaw/pull/225309) fix: let Windows port-reservation tests finish port discovery
- [#222310](https://github.com/openclaw/openclaw/pull/222310) feat: tell admins when invited guests lose Code Mode and offer QuickJS
- [#225318](https://github.com/openclaw/openclaw/pull/225318) fix(media): distinguish explicit aspect ratios from discarded sizes
- [#225314](https://github.com/openclaw/openclaw/pull/225314) fix(ai): bind simple completion streams to each prepared model
- [#225140](https://github.com/openclaw/openclaw/pull/225140) fix: keep other chats responsive while subagents start
- [#218987](https://github.com/openclaw/openclaw/pull/218987) feat(agents): honor literal tool grants in Codex and Copilot
- [#225287](https://github.com/openclaw/openclaw/pull/225287) feat(anthropic): bind medium reasoning for embedded Fable 5 and 5.1
- [#224978](https://github.com/openclaw/openclaw/pull/224978) docs(sdk): align inbound reply dispatch with the published removal window
- [#225295](https://github.com/openclaw/openclaw/pull/225295) fix(tui): keep path prompts while a new chat opens
- [#225320](https://github.com/openclaw/openclaw/pull/225320) test(auto-reply): remove redundant dedupe cases and unused fixtures
- [#225293](https://github.com/openclaw/openclaw/pull/225293) fix: keep parallel tooling tests from blocking dependency-cache checks
- [#225220](https://github.com/openclaw/openclaw/pull/225220) improve(plugins): skip the manifest digest when a model catalog has no plugins to inspect
- [#225304](https://github.com/openclaw/openclaw/pull/225304) improve(ui): check child session membership in one pass
- [#225289](https://github.com/openclaw/openclaw/pull/225289) fix(fal): name untyped images from the returned bytes
- [#225313](https://github.com/openclaw/openclaw/pull/225313) fix(ci): retry stalled ripgrep downloads sooner
- [#225279](https://github.com/openclaw/openclaw/pull/225279) feat: show outstanding agent cleanup and transcript release waits in Prometheus
- [#225291](https://github.com/openclaw/openclaw/pull/225291) fix(google): preserve document tasks across Gemini indexing paths
- [#225319](https://github.com/openclaw/openclaw/pull/225319) fix(codex): let users schedule automations with large app catalogs (October backport)
- [#225284](https://github.com/openclaw/openclaw/pull/225284) fix(agents): refresh tool guidance after prompt restrictions
- [#225288](https://github.com/openclaw/openclaw/pull/225288) fix(music): name unlabeled tracks from the returned audio
- [#225305](https://github.com/openclaw/openclaw/pull/225305) fix: keep the Doctor plugin-index CI check reliable
- [#225286](https://github.com/openclaw/openclaw/pull/225286) test(agents): cover retry profile ownership and idle output limits
- [#225283](https://github.com/openclaw/openclaw/pull/225283) fix(agents): respect request body aliases across model overrides
- [#225027](https://github.com/openclaw/openclaw/pull/225027) docs(sdk): distinguish harness type aliases from entry points
- [#225285](https://github.com/openclaw/openclaw/pull/225285) fix(microsoft-foundry): select GPT-5 prompts by backing model
- [#225259](https://github.com/openclaw/openclaw/pull/225259) fix(gateway): hide multiline cron alert errors in webhooks when details are off
- [#225214](https://github.com/openclaw/openclaw/pull/225214) fix(gateway): avoid overlapping plugin updates on a readiness retry
- [#225277](https://github.com/openclaw/openclaw/pull/225277) fix(agents): release memory held by unowned cleanup callbacks after timeout
- [#208683](https://github.com/openclaw/openclaw/pull/208683) test(gateway): remove unused tool resolution fixture defaults
- [#225251](https://github.com/openclaw/openclaw/pull/225251) fix: keep explicit Git checkout worker settings for managed worktrees
- [#218986](https://github.com/openclaw/openclaw/pull/218986) feat(agents): match literal tool names when selecting a catalog
- [#225236](https://github.com/openclaw/openclaw/pull/225236) test(codex): track cache inputs through native profile switches
- [#225281](https://github.com/openclaw/openclaw/pull/225281) fix(ci): avoid full lint for qualification hash refreshes
- [#225262](https://github.com/openclaw/openclaw/pull/225262) fix: skip invitations when mentioning session creators and existing members
- [#224014](https://github.com/openclaw/openclaw/pull/224014) fix(apply_patch): reject missing blank-line hunks instead of silently inserting
- [#225216](https://github.com/openclaw/openclaw/pull/225216) fix: keep background commands from restarting a stopped chat
- [#225210](https://github.com/openclaw/openclaw/pull/225210) fix: preserve speech API compatibility in shared Swift dead-code checks
- [#208529](https://github.com/openclaw/openclaw/pull/208529) test(gateway): remove unused session fixture defaults
- [#224824](https://github.com/openclaw/openclaw/pull/224824) fix(plugins): include recipient validation in Mention Inbox guidance
- [#225257](https://github.com/openclaw/openclaw/pull/225257) refactor(update): share read-only Git calls during release preparation
- [#225273](https://github.com/openclaw/openclaw/pull/225273) fix(ci): skip unrelated PostgreSQL checks for reload fixtures
- [#225274](https://github.com/openclaw/openclaw/pull/225274) fix: keep the template export audit passing
- [#225252](https://github.com/openclaw/openclaw/pull/225252) fix(voice-call): preserve TTS speakers during Doctor upgrades
- [#225008](https://github.com/openclaw/openclaw/pull/225008) docs(sdk): name the OAuth state and callback replacements
- [#225268](https://github.com/openclaw/openclaw/pull/225268) fix: keep provider retries within budget across runtime refreshes
- [#225005](https://github.com/openclaw/openclaw/pull/225005) test(channels): cover cancellation through the send signal alias
- [#225234](https://github.com/openclaw/openclaw/pull/225234) test(media): preserve original options across model fallback
- [#208492](https://github.com/openclaw/openclaw/pull/208492) test(gateway): remove unused hook wake fixture defaults
- [#225263](https://github.com/openclaw/openclaw/pull/225263) fix: preserve refusal warnings after tool output
- [#225270](https://github.com/openclaw/openclaw/pull/225270) fix(ci): limit qualification updates to consuming type checks
- [#224752](https://github.com/openclaw/openclaw/pull/224752) chore(sdk): compare runtime exports in packed JavaScript
- [#225249](https://github.com/openclaw/openclaw/pull/225249) fix(llama-cpp): carry server grammar through final tool serialization
- [#225200](https://github.com/openclaw/openclaw/pull/225200) fix(gateway): keep restart readiness busy while a usage read past its budget runs
- [#224892](https://github.com/openclaw/openclaw/pull/224892) docs: point Firecrawl users to provider data through Firecrawl Alexandria
- [#225247](https://github.com/openclaw/openclaw/pull/225247) test(llama-cpp): verify Llama app size after model refresh
- [#225256](https://github.com/openclaw/openclaw/pull/225256) fix: keep bootstrap dependency checks passing
- [#224744](https://github.com/openclaw/openclaw/pull/224744) docs(doctor): explain the sender policy key migration
- [#224741](https://github.com/openclaw/openclaw/pull/224741) docs(doctor): describe how legacy audio commands are preserved
- [#225260](https://github.com/openclaw/openclaw/pull/225260) chore(i18n): refresh native locales
- [#225254](https://github.com/openclaw/openclaw/pull/225254) test(gateway): flatten constant fixture variants
- [#225253](https://github.com/openclaw/openclaw/pull/225253) fix(ci): renew the remaining native Bun qualifications
- [#225233](https://github.com/openclaw/openclaw/pull/225233) fix(ci): keep adaptive test counts tied to scheduled jobs
- [#225193](https://github.com/openclaw/openclaw/pull/225193) fix(sdk): clarify when legacy session cleanup can roll back
- [#225248](https://github.com/openclaw/openclaw/pull/225248) test(gateway): simplify unused fixture branches
- [#225109](https://github.com/openclaw/openclaw/pull/225109) refactor(ui): group chat composer action styles
- [#225242](https://github.com/openclaw/openclaw/pull/225242) test(agents): verify cache keys and retention across model switches

#### 🐛 New Issues
- [#225398](https://github.com/openclaw/openclaw/issues/225398) Avoid duplicate compiler alias resolution in SQLite CI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬7
- [#224987](https://github.com/openclaw/openclaw/issues/224987) [Bug]: macOS app crashes (EXC_BAD_ACCESS) in WKFullScreenWindowController while a web view leaves fullscreen `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:crash-loop` 💬7
- [#224592](https://github.com/openclaw/openclaw/issues/224592) [Bug]: Models page shows no plan pill for ChatGPT prolite, promax and go accounts `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬7
- [#224444](https://github.com/openclaw/openclaw/issues/224444) [Bug] Usage refresh timeouts leave navigation.sqlite files open on disk (macOS, 2026.12.10) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬5
- [#224812](https://github.com/openclaw/openclaw/issues/224812) [Bug]: Google Interactions malformed_response: run resubmits on same model (failoverReason=unknown), 300 s limit ends run before any fallback `bug` `no-stale` `bug:behavior` `P1` 💬4
- [#225101](https://github.com/openclaw/openclaw/issues/225101) [Bug]: Claude CLI saves pre-tool notes as answers, so Keep commentary can't hide them `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#224081](https://github.com/openclaw/openclaw/issues/224081) fs-safe-copy.worker child process orphaned after gateway exit spins at ~100% CPU indefinitely (no self-termination when detached from parent) `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬4
- [#225282](https://github.com/openclaw/openclaw/issues/225282) [Bug]: Windows Companion setup fails: unknown option --background `bug` `bug:behavior` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬3
- [#225107](https://github.com/openclaw/openclaw/issues/225107) [Feature]: Expose the startup/reload budgets that decide whether a slow host boots — seven constants, one config section `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#225171](https://github.com/openclaw/openclaw/issues/225171) [Bug]: A saved cron stream is stopped for good when the Gateway restarts before its context is ready `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬3
- [#225172](https://github.com/openclaw/openclaw/issues/225172) [Bug]: Safe and update restarts report no blockers while an over-budget sessions.usage read runs, then refuse connections for minutes `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#224711](https://github.com/openclaw/openclaw/issues/224711) [Bug]: Session watchdog aborts healthy long generations on slow local models at 6 minutes `bug` `bug:behavior` `P2` `clawsweeper:needs-info` 💬3
- [#224299](https://github.com/openclaw/openclaw/issues/224299) [Bug]: Gateway won't restart after an update whose plugin renamed or retired a saved setting `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#225346](https://github.com/openclaw/openclaw/issues/225346) [Feature]: Optional shorter wait for a provider that never starts answering `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬2
- [#225383](https://github.com/openclaw/openclaw/issues/225383) Reduce repeated compiler work in cold database-worker comparisons `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬2
- [#225368](https://github.com/openclaw/openclaw/issues/225368) CI inventory resolves dynamic-import modules one at a time `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬2
- [#225412](https://github.com/openclaw/openclaw/issues/225412) Keep transient API responses and stale inputs from hiding failed CI timing refits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#225238](https://github.com/openclaw/openclaw/issues/225238) Provider refusal guidance can disappear after tool output `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬2
- [#225178](https://github.com/openclaw/openclaw/issues/225178) Update failure: database-migration-owner-live (2026.10.4) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#225196](https://github.com/openclaw/openclaw/issues/225196) [Feature]: Mark a chat as unread from its menu on iPhone and go back to the chat list `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬2
- [#225190](https://github.com/openclaw/openclaw/issues/225190) [Bug]: Ask OpenClaw always fails with "requires working inference" when cloudWorkers.requiredProfile is set `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬2
- [#224917](https://github.com/openclaw/openclaw/issues/224917) Memory search: per-agent hybrid knobs regressed — agents.*.memorySearch surface from #64725 absent in 2026.12.12 (docs say fixed, dist hardcoded) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#225099](https://github.com/openclaw/openclaw/issues/225099) Agent sessions tool can't promote a branched chat, so the agent can't pin it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#225083](https://github.com/openclaw/openclaw/issues/225083) Automation reviews: follow-ups `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#225073](https://github.com/openclaw/openclaw/issues/225073) bug(config): `openclaw config schema` emits $ref to #/$defs/* but never includes a $defs object `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#224306](https://github.com/openclaw/openclaw/issues/224306) [Bug]: Marking one chat read waits up to 38 seconds for session lifecycle admission `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬2
- [#224954](https://github.com/openclaw/openclaw/issues/224954) openclaw update rolls back: activation-phase doctor throws PluginSetupPreparationRequiredError ("Doctor source must be prepared before loading") for a managed non-bundled plugin `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#224944](https://github.com/openclaw/openclaw/issues/224944) [Bug]: After a failed update trial rolls back, `openclaw doctor` refuses the restored release's own state and says to restore a backup `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#224905](https://github.com/openclaw/openclaw/issues/224905) [Bug]: `openclaw update` keeps updating and restarts the Gateway after Ctrl-C when a Gateway service is running `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#224627](https://github.com/openclaw/openclaw/issues/224627) [Bug]: Long interactive turns fail with PREPARED_MODEL_RUNTIME_PUBLICATION_SUPERSEDED when the scheduled remote model catalog refresh lands mid-turn (after auto-compaction, saved OpenAI account profile) `bug` `bug:behavior` `P1` `clawsweeper:no-new-fix-pr` 💬2
- [#224587](https://github.com/openclaw/openclaw/issues/224587) Bug: Default Proactive check (main) cron burned ~136.5M tokens in 4 days due to missing scratch row (skipIfScratchEmpty bypassed) & main-session snowballing `P2` `impact:other` 💬2
- [#224411](https://github.com/openclaw/openclaw/issues/224411) POSIX captured-input diagnostic test intermittently reports empty stdout `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#224143](https://github.com/openclaw/openclaw/issues/224143) refactor(perf): consolidate duplicate heap profiling operations `P3` `issue-rating: 🌊 off-meta tidepool` 💬2
- [#224197](https://github.com/openclaw/openclaw/issues/224197) [Bug] 2026.12.8 — model fetch: UND_ERR_SOCKET classified as timeout but never retried and never fails over (25 failed turns in one session) `P2` `clawsweeper:needs-info` `impact:auth-provider` `issue-rating: 🦪 silver shellfish` 💬2
- [#224373](https://github.com/openclaw/openclaw/issues/224373) [Feature]: Show unread sessions on the macOS Dock icon `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#225507](https://github.com/openclaw/openclaw/issues/225507) [Bug]: backup git restore/verify --store injects OpenClaw agent schema into generic SQLite stores `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225514](https://github.com/openclaw/openclaw/issues/225514) Group mention followed by ! is misrouted to Bash `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225520](https://github.com/openclaw/openclaw/issues/225520) Reduce repeated compact-job checks in CI planning `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#225515](https://github.com/openclaw/openclaw/issues/225515) [Bug]: Mattermost outbound text sends without uploaded files skip chunking and fail over 16,383 chars `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225500](https://github.com/openclaw/openclaw/issues/225500) Background commands wait up to 5 seconds after exiting before waking the conversation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225496](https://github.com/openclaw/openclaw/issues/225496) Remote worker skill uploads repeatedly re-serialize each pending batch on the Gateway main thread `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225493](https://github.com/openclaw/openclaw/issues/225493) Overlap multi-page metadata reads in CI timing collection `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225486](https://github.com/openclaw/openclaw/issues/225486) [Bug]: Bedrock Mantle Claude Opus 5.5 and Sonnet 5.5 rows report Claude 5.0 prices `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224443](https://github.com/openclaw/openclaw/issues/224443) [Bug]: Config-only reset can delete the entire workspace and SQLite databases when the config path names a directory `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#225453](https://github.com/openclaw/openclaw/issues/225453) Reduce hybrid hourly planner work after the timing refresh `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#225458](https://github.com/openclaw/openclaw/issues/225458) improve(ci): bound inventory snapshot serialization memory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#225462](https://github.com/openclaw/openclaw/issues/225462) [Feature]: Separate reasoning visibility in OpenClaw apps from what gets sent to messaging channels `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#225466](https://github.com/openclaw/openclaw/issues/225466) [Feature]: Code-paired remote Chrome extension access without public Gateway ingress `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#225460](https://github.com/openclaw/openclaw/issues/225460) [Feature]: Turn off existing Proactive checks on upgrade and let owners opt back in `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#225452](https://github.com/openclaw/openclaw/issues/225452) [Bug]: openclaw update refuses non-root launcher conversion when an unrelated system systemd unit runs as another account `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#225442](https://github.com/openclaw/openclaw/issues/225442) [Feature]: Name new chats as soon as Claw knows what the task is `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#225411](https://github.com/openclaw/openclaw/issues/225411) Refresh adaptive CI estimates from recent successful shards `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#224934](https://github.com/openclaw/openclaw/issues/224934) [Bug]: Runway uses a requested last-frame image as the first frame `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225445](https://github.com/openclaw/openclaw/issues/225445) fix(ci): keep declaration comparisons on the selected revision `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225438](https://github.com/openclaw/openclaw/issues/225438) improve(ci): avoid duplicate declaration path admission `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#225437](https://github.com/openclaw/openclaw/issues/225437) [Bug]: preflight compaction rewriting the transcript cancels in-flight image_generate follow-ups (cause=source-changed) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#225159](https://github.com/openclaw/openclaw/issues/225159) [Bug]: infer image edit silently overwrites its input file when --output is adjusted `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:data-loss` 💬1
- [#225434](https://github.com/openclaw/openclaw/issues/225434) [Bug]: apply_patch silently strips a trailing blank line from unmatched hunks and corrupts mid-file or non-matching targets `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224695](https://github.com/openclaw/openclaw/issues/224695) Retained permission notice is not re-checked after an idle permission mode change `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-info` 💬1
- [#225426](https://github.com/openclaw/openclaw/issues/225426) improve(ci): reduce cold Gateway validator generation work `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#224733](https://github.com/openclaw/openclaw/issues/224733) [Bug]: claude-cli: native WebSearch removed on every tools.fs.workspaceOnly turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#225355](https://github.com/openclaw/openclaw/issues/225355) [Feature]: "Send later" in the Control UI composer with "after my limit resets" presets `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#225395](https://github.com/openclaw/openclaw/issues/225395) [Feature]: Knowledge keyword search misses Russian case forms in `knowledge_grep` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#225345](https://github.com/openclaw/openclaw/issues/225345) CI: shorten compiler graph discovery without omitting queries `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#225387](https://github.com/openclaw/openclaw/issues/225387) [Bug]: a MEDIA path named .CONSTRUCTOR blanks the whole chat view instead of showing the file `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225381](https://github.com/openclaw/openclaw/issues/225381) [Bug]: Mobile Control UI cannot upload an Android camera JPEG over 6 MiB `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#224713](https://github.com/openclaw/openclaw/issues/224713) [Bug]: deep_research web research fails on claude-cli sessions with the default search setup, contrary to the Deep Research guide `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#225372](https://github.com/openclaw/openclaw/issues/225372) Transient GitHub API errors reported as permanent project access refusal `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225369](https://github.com/openclaw/openclaw/issues/225369) [Bug]: Watchdog-aborted turn is auto-retried after its tools already ran, and the aborted tool's process keeps running `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-live-repro` 💬1
- [#225352](https://github.com/openclaw/openclaw/issues/225352) web_search: Brave llm-context results lose all but the first snippet in normalizeWebSearchOutput `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225356](https://github.com/openclaw/openclaw/issues/225356) Subagent run timeout does not stop the child: a model-fallback attempt outlives the deadline, keeps acting, and its result is dropped `P1` `impact:session-state` 💬1
- [#225332](https://github.com/openclaw/openclaw/issues/225332) Database-worker ratchet rereads unchanged Git blobs `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#225340](https://github.com/openclaw/openclaw/issues/225340) [Bug]: `openclaw status` and `update status` show `deps unknown` on every healthy npm global install `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225337](https://github.com/openclaw/openclaw/issues/225337) [Docs]: Schema history pages label agent schemas 25–48 and state schemas 21–42 as "Unreleased" though they shipped in tagged releases `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225327](https://github.com/openclaw/openclaw/issues/225327) /reset in a long-lived session can freeze the whole Gateway for tens of seconds `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225321](https://github.com/openclaw/openclaw/issues/225321) [Bug]: Current-request attachments become unreadable after moving a chat into a project `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225325](https://github.com/openclaw/openclaw/issues/225325) [Bug]: A refused `openclaw update --dry-run` is saved as a failed update and replaces the last real update in `openclaw status` and `update status` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225297](https://github.com/openclaw/openclaw/issues/225297) CI ripgrep setup waits two minutes before retrying a stalled transfer `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225308](https://github.com/openclaw/openclaw/issues/225308) [Bug]: Updating from extended-stable with a foreground Gateway refuses `database-migration-owner-live` only after ~2 minutes of download and staging; the dry-run gives no warning `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#225312](https://github.com/openclaw/openclaw/issues/225312) [Feature]: Let isolated subagents opt out of the parent’s Knowledge Index and private memory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#225298](https://github.com/openclaw/openclaw/issues/225298) [Bug]: Slack DM announcements arrive but automation delivery shows Unknown `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225294](https://github.com/openclaw/openclaw/issues/225294) [Feature]: Support Gemini Decision 2 in the Decision picker `enhancement` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#225299](https://github.com/openclaw/openclaw/issues/225299) voice-call: pass call metadata (callId, direction, from, to) into realtime provider createBridge() `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#225278](https://github.com/openclaw/openclaw/issues/225278) Avoid full script lint for qualification hash refreshes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225261](https://github.com/openclaw/openclaw/issues/225261) [Feature]: Allow named subagent delegation within a restrictive global tools.allow `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#225265](https://github.com/openclaw/openclaw/issues/225265) [Bug]: models status --probe checks every profile when --probe-profile or --probe-provider is empty `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225224](https://github.com/openclaw/openclaw/issues/225224) [Feature]: iOS: show long assistant replies inline without requiring Open Full Message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#225235](https://github.com/openclaw/openclaw/issues/225235) [Bug]: Codex drops a retained command receipt after a confirmed final tool reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225239](https://github.com/openclaw/openclaw/issues/225239) Compaction drops earlier user requests when tool arguments dominate the history budget `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225207](https://github.com/openclaw/openclaw/issues/225207) [Bug]: Trajectory export redacts prose differently in JSON and JSONL `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#225198](https://github.com/openclaw/openclaw/issues/225198) [Bug]: macOS "Keep OpenClaw running" switch is disabled after the app updates the Gateway `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225222](https://github.com/openclaw/openclaw/issues/225222) [Bug]: WhatsApp inbound media intermittently fails with TypeError at stage=direct (audio + images), attachment dropped `bug` `regression` `P1` `impact:message-loss` 💬1
- [#225213](https://github.com/openclaw/openclaw/issues/225213) Successful update repair leaves protected recovery artifacts without a supported reconciliation path `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#225142](https://github.com/openclaw/openclaw/issues/225142) Mac app Gateway update cannot be retried after an interruption `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `P0` 💬1
- [#225186](https://github.com/openclaw/openclaw/issues/225186) [Bug]: A concurrent session update looks like an unexpected failure in sessions.patch `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224139](https://github.com/openclaw/openclaw/issues/224139) Gateway reports a failed stop after slow subagent cleanup and can lose the final diagnostic `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225170](https://github.com/openclaw/openclaw/issues/225170) [Bug]: Automations add saves non-command jobs while silently dropping command options `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224461](https://github.com/openclaw/openclaw/issues/224461) [Bug]: iOS Live Activity updates play a sound even when OpenClaw notification sounds are turned off `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224256](https://github.com/openclaw/openclaw/issues/224256) [Bug]: Confusing labels in the Automations schedule filter (zh-CN) `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225155](https://github.com/openclaw/openclaw/issues/225155) [Bug]: Owner on a second channel can't steer their own running turn on a single-owner gateway (collaborative_steering_disabled) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#224138](https://github.com/openclaw/openclaw/issues/224138) [Bug]: Declarative cron.add never converges for fixed-hour cron schedules without staggerMs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225120](https://github.com/openclaw/openclaw/issues/225120) [Feature]: Format-preserving sentinels for the secret egress proxy `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#225138](https://github.com/openclaw/openclaw/issues/225138) [Bug]: ACP turns can switch models when a chat denies a tool only OpenClaw provides `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224209](https://github.com/openclaw/openclaw/issues/224209) [Feature]: Soften the cutoff above messages in the Home sidebar `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#225075](https://github.com/openclaw/openclaw/issues/225075) Finish native PR cleanup when the checkout is already absent `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225011](https://github.com/openclaw/openclaw/issues/225011) Feishu DM restart recovery always skipped with requester-source-unavailable on single-user token Gateway (no way to link channel identity to shared owner profile) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:security` 💬1
- [#225122](https://github.com/openclaw/openclaw/issues/225122) [Bug]: Private project checkout says “GitHub authentication is required” without explaining the nativeGitHubSearch opt-in `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#225127](https://github.com/openclaw/openclaw/issues/225127) [Feature]: Allow native GitHub checkout without enabling repository search `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#224577](https://github.com/openclaw/openclaw/issues/224577) [Bug]: edit fuzzy matching silently strips trailing whitespace from oldText and corrupts mid-line tokens `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:data-loss` 💬1
- [#225111](https://github.com/openclaw/openclaw/issues/225111) Update failure: snapshot-space-preflight (2026.11.3) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#224907](https://github.com/openclaw/openclaw/issues/224907) [Bug]: Linux installer rerun after `openclaw update` exits 1 and keeps the previous release serving `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225095](https://github.com/openclaw/openclaw/issues/225095) [Bug]: Control UI Browser panel: new tab disappears / jumps back to existing tab when adding Browser tab or opening target=_blank links `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#224120](https://github.com/openclaw/openclaw/issues/224120) [Bug]: Codex skips tool-free Advisor reviews when native tools are restricted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#225059](https://github.com/openclaw/openclaw/issues/225059) fitness agent: HR gate evaluation should use minute-by-minute splits, not lap averages 💬1
- [#225076](https://github.com/openclaw/openclaw/issues/225076) Long compacted sessions re-read the whole transcript when a cache checkpoint follows the last reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224738](https://github.com/openclaw/openclaw/issues/224738) plugins uninstall recursively deletes the entire extensions root directory when installPath equals extensionsDir `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224221](https://github.com/openclaw/openclaw/issues/224221) Control UI: Core Files Refresh leaves previously opened inactive files stale after external edits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224571](https://github.com/openclaw/openclaw/issues/224571) [Bug]: codex.accountUsage fails instead of waiting while an auth-profile credential publication is pending `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#225043](https://github.com/openclaw/openclaw/issues/225043) Reduce Control UI test startup dependency loading `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225044](https://github.com/openclaw/openclaw/issues/225044) [Bug]: Allowing deep_research in tools.gatewayPolicy breaks ordinary Codex chat turns before reply `P1` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#224074](https://github.com/openclaw/openclaw/issues/224074) [Bug]: openclaw system presence shows the owner empty rows since 2026.11.10 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#224486](https://github.com/openclaw/openclaw/issues/224486) Discord sticker action ignores explicit threadId and bypasses cross-context thread confinement `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#225009](https://github.com/openclaw/openclaw/issues/225009) infer audio transcribe / video describe exits 1 with UnresolvedSecretInputError: request.auth.value for header-mode SecretRef `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225002](https://github.com/openclaw/openclaw/issues/225002) Avoid compiler projects in built plugin control-plane verification `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225022](https://github.com/openclaw/openclaw/issues/225022) [Bug]: Android dictation fails with "On-device speech recognition is unavailable." when the device locale is English (Germany) `bug` `bug:behavior` `P2` `maturity:stable` 💬1
- [#224990](https://github.com/openclaw/openclaw/issues/224990) [Bug]: Feishu thread-reply silently drops attachment captions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224162](https://github.com/openclaw/openclaw/issues/224162) [Bug]: An update killed during install leaves its staging directory (up to ~700 MB) that no command reports or removes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224984](https://github.com/openclaw/openclaw/issues/224984) Release collection skips everything when the state directory is a symlink `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224694](https://github.com/openclaw/openclaw/issues/224694) Worker launch fitting can drop the only carrier of an unchanged runtime snapshot `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224550](https://github.com/openclaw/openclaw/issues/224550) ci: avoid unused type-only classification during lint planning `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#224564](https://github.com/openclaw/openclaw/issues/224564) ci: partition native workflow succession and proof publication tests `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224864](https://github.com/openclaw/openclaw/issues/224864) Check saved meetings after a fresh SQLite restore `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#224932](https://github.com/openclaw/openclaw/issues/224932) Avoid full extension lint for standalone import tools `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224487](https://github.com/openclaw/openclaw/issues/224487) [Bug]: Mac app and headless nodes stop working when an update retires a setting in their config `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224902](https://github.com/openclaw/openclaw/issues/224902) Avoid compiler projects for extension boundary syntax scans `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224887](https://github.com/openclaw/openclaw/issues/224887) Avoid repeated usage test fixture preparation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224865](https://github.com/openclaw/openclaw/issues/224865) Avoid boundary scheduling scans for fresh compiler receipts `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224866](https://github.com/openclaw/openclaw/issues/224866) Avoid unnecessary parsing in the messaging temp-directory CI guard `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224693](https://github.com/openclaw/openclaw/issues/224693) Doctor: clean legacy worker prompt updates from stored user rows `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#224707](https://github.com/openclaw/openclaw/issues/224707) Windows node exec: allowlist auto-execution never triggers — cmd.exe /d /s /c wrapper segment is not allowlistable, every command requires human approval `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#224673](https://github.com/openclaw/openclaw/issues/224673) Update failure: requested (2026.12.1) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#224828](https://github.com/openclaw/openclaw/issues/224828) Avoid loading channel runtime code in config-doc CI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224495](https://github.com/openclaw/openclaw/issues/224495) [Bug]: `openclaw agent` fails with "Gateway refused the connection" when an update keeps the Gateway down longer than 8 seconds `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224826](https://github.com/openclaw/openclaw/issues/224826) Avoid repeated reference scans in assertion boundary lint `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224766](https://github.com/openclaw/openclaw/issues/224766) refactor(perf): consolidate deferred sampling and source-loader operations `P3` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#224612](https://github.com/openclaw/openclaw/issues/224612) Cover a return to a voice room while transcript capture is still starting `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#224111](https://github.com/openclaw/openclaw/issues/224111) Cover meeting capture when transcripts are switched off and back on `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#224790](https://github.com/openclaw/openclaw/issues/224790) Reduce unnecessary parsing in the CI Kysely guard `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224799](https://github.com/openclaw/openclaw/issues/224799) JSON test report merging fails with asynchronous project plugins `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224795](https://github.com/openclaw/openclaw/issues/224795) [Docs Bug]: auto-qa live-proof-routing.md instructs inspecting agents.list instead of keyed agents.entries `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224794](https://github.com/openclaw/openclaw/issues/224794) [Docs Bug]: openclaw-parallels-smoke macos.md cites nonexistent route __openclaw/control-ui-config.json `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224754](https://github.com/openclaw/openclaw/issues/224754) refactor(test): share the settings HTTP fixture `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#224796](https://github.com/openclaw/openclaw/issues/224796) [Docs Bug]: src/cli/update-cli/AGENTS.md governs sibling src/infra/update-* directories outside its ancestor chain `P3` 💬1
- [#224774](https://github.com/openclaw/openclaw/issues/224774) [Feature]: Show version changes made outside the built-in updater in Settings → Updates history `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#224736](https://github.com/openclaw/openclaw/issues/224736) refactor(test): share the cancelled sidebar transport `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#224756](https://github.com/openclaw/openclaw/issues/224756) improve: avoid unrelated parsing in the pairing group-auth check `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224642](https://github.com/openclaw/openclaw/issues/224642) Share the native WebSocket fixture for Mac progress-card tests `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#224763](https://github.com/openclaw/openclaw/issues/224763) Allow remote Control UI owners to delegate explicitly named MCP tools to an automation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#224745](https://github.com/openclaw/openclaw/issues/224745) ci: separate native lint time from parity checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#224719](https://github.com/openclaw/openclaw/issues/224719) improve: avoid unrelated parsing in the pairing account-scope check `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224726](https://github.com/openclaw/openclaw/issues/224726) OpenCode Go live check fails before testing Gemini `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#224684](https://github.com/openclaw/openclaw/issues/224684) Share the empty chat transport used by native startup tests `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#224675](https://github.com/openclaw/openclaw/issues/224675) refactor(perf): reuse heap totals in stream, plugin, and copy benchmarks `P3` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#224715](https://github.com/openclaw/openclaw/issues/224715) [Feature]: Support running acpx agents on paired remote nodes (like codex.exec-server.stdio.v1) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#224671](https://github.com/openclaw/openclaw/issues/224671) CI: reuse checked packages in co-selected Docker seed runs `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#224696](https://github.com/openclaw/openclaw/issues/224696) improve: avoid unrelated parsing in the runtime-sidecar CI check `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224653](https://github.com/openclaw/openclaw/issues/224653) Retire unused internal iOS palette aliases `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#224649](https://github.com/openclaw/openclaw/issues/224649) improve: avoid irrelevant parsing in the session-accessor CI check `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224674](https://github.com/openclaw/openclaw/issues/224674) [Bug]: `automations` add rejects the `planId` + `position` binding and drops `position` silently `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224677](https://github.com/openclaw/openclaw/issues/224677) [Bug]: automation creation plan state is lost when the agent run restarts mid-turn, orphaning declared plans `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224676](https://github.com/openclaw/openclaw/issues/224676) [Bug]: ClickClack sends to the wrong workspace when a name collides with another workspace's slug `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#224298](https://github.com/openclaw/openclaw/issues/224298) [Bug]: openclaw update refuses a good release when one extra npm lookup fails `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224655](https://github.com/openclaw/openclaw/issues/224655) improve(gateway): explain slow chat starts and queued steering waits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224645](https://github.com/openclaw/openclaw/issues/224645) Control UI dependency check fails on main `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224631](https://github.com/openclaw/openclaw/issues/224631) [Bug]: Codex runtime omits the turn trigger from before_agent_finalize hook context `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224616](https://github.com/openclaw/openclaw/issues/224616) Automation bound to a conversation drops its cross-session communication limit `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#224620](https://github.com/openclaw/openclaw/issues/224620) Keep mobile composer test screenshots opt-in `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224586](https://github.com/openclaw/openclaw/issues/224586) [Bug]: iOS approval UI tests expect dismissed review controls `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224548](https://github.com/openclaw/openclaw/issues/224548) Consolidate repeated benchmark heap and retention setup `P3` `issue-rating: 🌊 off-meta tidepool` `impact:other` 💬1
- [#224419](https://github.com/openclaw/openclaw/issues/224419) Release workflow fixture hides subprocess failure details `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224606](https://github.com/openclaw/openclaw/issues/224606) Interrupted empty database test can miss the schema preparation pause `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224595](https://github.com/openclaw/openclaw/issues/224595) Vitest profiler integration checks select no tests `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224597](https://github.com/openclaw/openclaw/issues/224597) [Docs Bug]: Record tested CLI versions across 13 OpenClaw skills `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#224558](https://github.com/openclaw/openclaw/issues/224558) Reduce embedded source text in bundled UI test builds `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#224503](https://github.com/openclaw/openclaw/issues/224503) Consolidate iOS setup-link UI test ownership `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224560](https://github.com/openclaw/openclaw/issues/224560) [Bug]: Gemini tool calls fail with 400 "missing a thought_signature" on custom OpenAI-compatible providers: signature received in extra_content is sent back in provider_specific_fields `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224305](https://github.com/openclaw/openclaw/issues/224305) [Bug]: Gateway takes up to 58 seconds to acknowledge chat.send during subagent fan-out `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#224557](https://github.com/openclaw/openclaw/issues/224557) [Bug]: paired-device cache ignores external DB writes; scope upgrades do not reach running replicas in multi-gateway setups `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-live-repro` 💬1
- [#224398](https://github.com/openclaw/openclaw/issues/224398) Update failure: package-install-omit-optional (2026.12.12) `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#224311](https://github.com/openclaw/openclaw/issues/224311) [Bug]: Web chat owner follow-ups can wait behind a requester mismatch while later sends enter the active conversation `bug` `P2` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬1
- [#224376](https://github.com/openclaw/openclaw/issues/224376) ci: avoid full extension lint for test-routing metadata edits `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224547](https://github.com/openclaw/openclaw/issues/224547) Remove repeated E2E exclusion planning in scheduled coverage `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro` 💬1
- [#224517](https://github.com/openclaw/openclaw/issues/224517) secrets apply and secrets configure silently target main on unrepresentable agentId `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#224519](https://github.com/openclaw/openclaw/issues/224519) [Bug]: Sanitizer regex bypasses in wrapExternalContent (replaceMarkers) and renderFileContextBlock `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#224505](https://github.com/openclaw/openclaw/issues/224505) [Bug]: Optional Knowledge lookup fails on unsupported message text `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#224506](https://github.com/openclaw/openclaw/issues/224506) Scheduled dependency check reports unused SQLite startup exports `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224491](https://github.com/openclaw/openclaw/issues/224491) Avoid unrelated syntax traversal in assertion-safety CI checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224478](https://github.com/openclaw/openclaw/issues/224478) Avoid re-comparing every held chat row when one session updates `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224264](https://github.com/openclaw/openclaw/issues/224264) ci: reduce native Darwin tooling critical path `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#224467](https://github.com/openclaw/openclaw/issues/224467) Avoid unrelated AST traversal in database writer registration `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro` 💬1
- [#224300](https://github.com/openclaw/openclaw/issues/224300) Bound Git worker concurrency in the timeout-race CI guard `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224436](https://github.com/openclaw/openclaw/issues/224436) [Bug]: slow history streams continue buffering after backpressure `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#224445](https://github.com/openclaw/openclaw/issues/224445) [Bug]: Session list keeps the raw "All models failed … timed out" error after a reply hook rewrote the failure `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224336](https://github.com/openclaw/openclaw/issues/224336) [Bug]: Long chats lose prompt cache reuse on later turns with the same model after a context handoff `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224440](https://github.com/openclaw/openclaw/issues/224440) [Bug]: Codex runtime: parent context is re-read uncached on every request for models that skip top-level instructions `P2` `impact:other` 💬1
- [#224270](https://github.com/openclaw/openclaw/issues/224270) Bound controller guard syntax snapshot memory `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224414](https://github.com/openclaw/openclaw/issues/224414) Control UI roster test sometimes counts four of six forced refreshes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224404](https://github.com/openclaw/openclaw/issues/224404) Decouple iOS tool catalog models from settings views `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#224410](https://github.com/openclaw/openclaw/issues/224410) Reduce deprecated JSDoc guard parser memory `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224389](https://github.com/openclaw/openclaw/issues/224389) Reduce SQL portability guard parser memory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224391](https://github.com/openclaw/openclaw/issues/224391) Share SDK preparation in exact-revision manual CI qualifications `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#224382](https://github.com/openclaw/openclaw/issues/224382) Control UI: Ultra in the effort picker looks like a stray button `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224338](https://github.com/openclaw/openclaw/issues/224338) Reduce memory retained by deprecated-config checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224324](https://github.com/openclaw/openclaw/issues/224324) CI qualification repeatedly prepares identical full workers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#224350](https://github.com/openclaw/openclaw/issues/224350) Imported chats show only the first 500 characters of a tool result `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#224341](https://github.com/openclaw/openclaw/issues/224341) [Bug]: Control UI can send one chat draft multiple times while preparing an image `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#224330](https://github.com/openclaw/openclaw/issues/224330) Agent Exec Gateway E2E exits before testing transport cleanup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224328](https://github.com/openclaw/openclaw/issues/224328) Control UI offers Steer and Remove on automated turns in the chat queue `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224307](https://github.com/openclaw/openclaw/issues/224307) [Bug]: Control UI Home sidebar can keep Stop as the only primary action for a nonempty follow-up `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#224321](https://github.com/openclaw/openclaw/issues/224321) Stopping a reply can reset the main chat and drop a queued follow-up `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224315](https://github.com/openclaw/openclaw/issues/224315) [Bug]: macOS push overflow logs cannot distinguish replaceable updates from missed state transitions `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#224310](https://github.com/openclaw/openclaw/issues/224310) Gateway E2E rejects the read-only flag in plugin fork settlement `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224303](https://github.com/openclaw/openclaw/issues/224303) Creating a session with a large forked history can exhaust the SQLite worker `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224302](https://github.com/openclaw/openclaw/issues/224302) openclaw wiki chatgpt import: a folder without conversations.json gives a bare derived-path ENOENT `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#224275](https://github.com/openclaw/openclaw/issues/224275) Stopping a reply can reset the main chat and interrupt queued messages `P1` `clawsweeper:needs-info` `impact:session-state` `impact:message-loss` 💬1
- [#225518](https://github.com/openclaw/openclaw/issues/225518) Reduce allocation overhead in adaptive CI ranking
- [#225510](https://github.com/openclaw/openclaw/issues/225510) Avoid forcing Node in timing-test GitHub fixtures
- [#225408](https://github.com/openclaw/openclaw/issues/225408) Reduce repeated compiler startup during CI planning
- [#224915](https://github.com/openclaw/openclaw/issues/224915) Batch the archive retry fixture failure-row seed `clawsweeper:intake:feature`
- [#224897](https://github.com/openclaw/openclaw/issues/224897) Avoid collecting unused constants in the dependency ownership audit `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro`
- [#224885](https://github.com/openclaw/openclaw/issues/224885) Avoid unnecessary resolve scans in the dependency ownership CI audit `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro`
- [#224817](https://github.com/openclaw/openclaw/issues/224817) Bound source retention in the CI temp-path guard
- [#224780](https://github.com/openclaw/openclaw/issues/224780) improve: avoid duplicate parsing in the transaction-boundary CI check `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro`
- [#224664](https://github.com/openclaw/openclaw/issues/224664) refactor(perf): consolidate benchmark heap totals and loopback setup `clawsweeper:intake:feature`
- [#224636](https://github.com/openclaw/openclaw/issues/224636) improve: avoid irrelevant syntax walks in the session-accessor CI guard `clawsweeper:intake:feature`
- [#224605](https://github.com/openclaw/openclaw/issues/224605) Avoid loading the image codec for UI tests that do not capture images `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro`
- [#224521](https://github.com/openclaw/openclaw/issues/224521) Avoid repeated app reloads in the 21-chat retention CI scenario `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro`
- [#224446](https://github.com/openclaw/openclaw/issues/224446) Bound working-tree source retention in the assertion guard `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro`

#### 🔒 Closed Issues
- [#41201](https://github.com/openclaw/openclaw/issues/41201) [Bug]: Control UI Avatar not displaying (broken image)
- [#184803](https://github.com/openclaw/openclaw/issues/184803) [Feature]: Talk: an option to turn off or replace the spoken task receipt on agent-consult calls
- [#172031](https://github.com/openclaw/openclaw/issues/172031) [Bug]: Late modelPromptProjection invalidates custom context-engine admission after before_agent_run
- [#16670](https://github.com/openclaw/openclaw/issues/16670) Onboarding Wizard should include Memory/Embedding setup as a mandatory step
- [#173599](https://github.com/openclaw/openclaw/issues/173599) [Bug]: iMessage hides edit action for macOS 26 translation selector
- [#182467](https://github.com/openclaw/openclaw/issues/182467) [Bug]: Project-parent sessions_spawn fails model validation while models.list reports available models (2026.10.6)
- [#165615](https://github.com/openclaw/openclaw/issues/165615) Discord message edit cannot update Components V2 cards: editMessage requires content and drops components, Discord rejects content on IS_COMPONENTS_V2
- [#192496](https://github.com/openclaw/openclaw/issues/192496) [Bug]: Idle skills refresh still re-enters at 19-20 agents on 2026.10.10 (PR #170341 landed, symptom persists)
- [#189206](https://github.com/openclaw/openclaw/issues/189206) [Bug]: Stale CLI device token cannot be cleared — self-rotation returns withheld-cross-device, revoke/remove/doctor --fix all fail to break the loop
- [#168624](https://github.com/openclaw/openclaw/issues/168624) [Feature]: Explore safety-first Android Auto support for explicit-turn assistant messaging
- [#66944](https://github.com/openclaw/openclaw/issues/66944) [Feature]: Plugin UI Extension System — Allow Plugins to Contribute Native Pages to Control UI
- [#188377](https://github.com/openclaw/openclaw/issues/188377) [Bug]: Orphaned 'running' session window persists for weeks with 13k active transcript events; no supported command can end or archive it
- [#84865](https://github.com/openclaw/openclaw/issues/84865) user-switched model has no fallback chain, causing session deadlock on provider outage
- [#210520](https://github.com/openclaw/openclaw/issues/210520) Update failure: outcome (2026.12.1)
- [#8673](https://github.com/openclaw/openclaw/issues/8673) Add retry logic to OAuth token refresh
- [#187866](https://github.com/openclaw/openclaw/issues/187866) Control UI: collapsed session subagents show 0 running while Subagents panel shows Active 1
- [#187243](https://github.com/openclaw/openclaw/issues/187243) [Feature]: Optional silent (no-notification) delivery for audio transcript echo
- [#146232](https://github.com/openclaw/openclaw/issues/146232) [Feature]: configurable automatic triage agent allowlist / priority for recovery policy
- [#225398](https://github.com/openclaw/openclaw/issues/225398) Avoid duplicate compiler alias resolution in SQLite CI
- [#188475](https://github.com/openclaw/openclaw/issues/188475) [Feature]: Control UI image viewer: step through all chat images and show a thumbnail strip
- [#188469](https://github.com/openclaw/openclaw/issues/188469) [Bug]: Control UI model picker shows "All models (1)" instead of the single remaining model
- [#187898](https://github.com/openclaw/openclaw/issues/187898) [Bug]: Active Goal shows Pursuing with no continuation after required child quota failure
- [#187037](https://github.com/openclaw/openclaw/issues/187037) [Feature]: Supported session-only control to restore Automatic account selection
- [#186263](https://github.com/openclaw/openclaw/issues/186263) [Feature]: Configurable primary + fallback chain for realtime Talk voice providers and models
- [#183848](https://github.com/openclaw/openclaw/issues/183848) SQLite model-context navigation cache thrashes across alternating sessions on one connection
- [#224987](https://github.com/openclaw/openclaw/issues/224987) [Bug]: macOS app crashes (EXC_BAD_ACCESS) in WKFullScreenWindowController while a web view leaves fullscreen
- [#224592](https://github.com/openclaw/openclaw/issues/224592) [Bug]: Models page shows no plan pill for ChatGPT prolite, promax and go accounts
- [#167085](https://github.com/openclaw/openclaw/issues/167085) [Bug]: `message` tool unavailable in isolated cron runs on the claude-cli runtime, even when explicitly allowed
- [#133946](https://github.com/openclaw/openclaw/issues/133946) [Bug]: Native SSH sandbox backend: exec abort wedges subsequent calls in same session (persists after #110704 / #102006 fix)
- [#8972](https://github.com/openclaw/openclaw/issues/8972) [Feature]: Pattern-based channel allowlist for Discord (glob/wildcard support)
- [#192625](https://github.com/openclaw/openclaw/issues/192625) [Bug]: Codex Goal tools excluded in v2026.10.10, causing repeated continuation while awaiting human authorization
- [#192398](https://github.com/openclaw/openclaw/issues/192398) [Bug]: After a cron wake's run, the idle sessions.changed has no top-level hasActiveRun (2026.10.10)
- [#192177](https://github.com/openclaw/openclaw/issues/192177) [Feature]: Compact skill catalog omits descriptions entirely when descriptionMaxChars is 0
- [#191131](https://github.com/openclaw/openclaw/issues/191131) [Bug]: Partial native capture loss persists through reload/registry refresh; same-version reinstall recovers
- [#136786](https://github.com/openclaw/openclaw/issues/136786) [Bug]: 2026.8.2 archive symlink guard breaks previously-working backups with no exclude/dereference escape hatch
- [#113014](https://github.com/openclaw/openclaw/issues/113014) Webchat: raw MEDIA: directive leaks into visible reply text, shown as 'Outside allowed folders'
- [#176229](https://github.com/openclaw/openclaw/issues/176229) [Bug]: storage encryption "none" is redacted and breaks Control UI config saves
- [#134515](https://github.com/openclaw/openclaw/issues/134515) [Bug]: update_goal fails with "goal not found", causing a silent infinite retry loop
- [#192472](https://github.com/openclaw/openclaw/issues/192472) [Feature]: Google Chat: opt-in per-thread sessions for threaded replies
- [#191215](https://github.com/openclaw/openclaw/issues/191215) [Bug]: Runtime-injected model params (anthropic cacheRetention) read as legacy model allowlist on unmarked configs, so spawns fail 'model not allowed'
- [#191195](https://github.com/openclaw/openclaw/issues/191195) [Feature]: Persist unsent chat drafts and attachments across app relaunch on iOS and Android
- [#191128](https://github.com/openclaw/openclaw/issues/191128) [Bug]: exec-completion wake always runs in minimal prompt mode, so every wake rewrites the prompt cache
- [#128822](https://github.com/openclaw/openclaw/issues/128822) [Bug]: Regression: remote sessions force managed worktrees
- [#150766](https://github.com/openclaw/openclaw/issues/150766) cron broken on Android/Termux: platform check excludes android
- [#196532](https://github.com/openclaw/openclaw/issues/196532) [Bug]: Telegram posts fixed media-fetch warnings into group chats with no option to route them to the agent only
- [#198403](https://github.com/openclaw/openclaw/issues/198403) [Bug]: 2026.11.3 — memory_search in an existing session keeps a stale manager/config after memory.search hot reload ("Memory index manager is closed", then "index sources changed" after revert)
- [#171048](https://github.com/openclaw/openclaw/issues/171048) Workboard: claim-token redaction blocks worker self-release; promote lacks origin-status validation; heartbeat turn embeds stale hardcoded scratch
- [#170986](https://github.com/openclaw/openclaw/issues/170986) [Bug] 2026.10.2: slow session/state operations, SQLite lock contention and closed read scopes under cgroup memory pressure
- [#164341](https://github.com/openclaw/openclaw/issues/164341) [Bug]: forra provider tool calls fail deterministically - "Provider returned an incomplete or malformed tool call" (both azure-kimi-k3 and gpt-5.5, same error hash)
- [#192139](https://github.com/openclaw/openclaw/issues/192139) Message-tool replies aren't treated as the turn's reply: WhatsApp group history never clears, and TUI shows a repeated final reply
- [#190932](https://github.com/openclaw/openclaw/issues/190932) [Bug]: Codex first dashboard reply still hits claimed-work guard in installed 2026.10.9 (follow-up to #182598)
- [#187652](https://github.com/openclaw/openclaw/issues/187652) [2026.10.3][google-vertex] Runtime context becomes labeled user text; provenance loss may contribute to false attribution
- [#187543](https://github.com/openclaw/openclaw/issues/187543) [Bug]: Native PDF toolbar downloads lose the original filename
- [#185873](https://github.com/openclaw/openclaw/issues/185873) [Bug]: Cron webhook delivery truncates agent output to 2000 characters
- [#185765](https://github.com/openclaw/openclaw/issues/185765) [Bug]: OpenClaw MCP connector does not forward original PDF/DOCX attachment bytes to file-based MCP tools
- [#185298](https://github.com/openclaw/openclaw/issues/185298) [Bug]: media-bearing Control UI live replies re-parse the whole reply per delta (12.4 s at 128 KB)
- [#183805](https://github.com/openclaw/openclaw/issues/183805) [Bug]: foreign launchd job scan aborts above 64 ai.openclaw.* labels (doctor/status lose the check)
- [#128108](https://github.com/openclaw/openclaw/issues/128108) [Bug]: sessions_send to cross-agent always returns "denied by tools.agentToAgent.allow" despite correct config
- [#130094](https://github.com/openclaw/openclaw/issues/130094) [Bug]: exec blocked by voice confirmation gate in Browser Talk (WebRTC) — read-only commands should not require spoken confirmation
- [#23610](https://github.com/openclaw/openclaw/issues/23610) [Bug]: group:openclaw missing group:fs and group:runtime tools
- [#142200](https://github.com/openclaw/openclaw/issues/142200) Heartbeat lateness is used as an event-loop-health proxy, silently disabling stuck-session recovery on VMs
- [#197838](https://github.com/openclaw/openclaw/issues/197838) [Feature]: Per-group/room override for messages.groupChat.unmentionedInbound
- [#222853](https://github.com/openclaw/openclaw/issues/222853) [Bug]: 2026.12.10/12.11: Gateway exits at startup with "SQLite worker store capacity reached" on a 69-agent install (unbounded startup usage refresh), so the upgrade rolls back
- [#170457](https://github.com/openclaw/openclaw/issues/170457) [Bug] 2026.9.6: disabled codex plugin still spawns codex app-server; timed-out spawns are never reaped (orphan pile-up, state-lifecycle contention)
- [#164147](https://github.com/openclaw/openclaw/issues/164147) [Bug]: Approval notifications skip iOS devices when production and sandbox relay registrations coexist
- [#9544](https://github.com/openclaw/openclaw/issues/9544) [Feature]: Move away from useMultiFileAuthState for Baileys
- [#208287](https://github.com/openclaw/openclaw/issues/208287) [Bug]: `agent exec` leaves plugin capture paths in the shared installed-plugin index that point into its deleted temp dir
- [#191048](https://github.com/openclaw/openclaw/issues/191048) `accessGroup:` entries do not admit a direct message on Slack or Matrix, though Slack is listed as supported
- [#191043](https://github.com/openclaw/openclaw/issues/191043) [Bug]: Plugin registry resource release drops failed disposers and caches the rejected cleanup promise
- [#190959](https://github.com/openclaw/openclaw/issues/190959) [Bug]: read tool truncation notice misreports the binding budget (says 50KB byte cap when the weighted model budget truncated)
- [#189221](https://github.com/openclaw/openclaw/issues/189221) [Bug]: Review cannot open a known changed file omitted by the file limit
- [#188246](https://github.com/openclaw/openclaw/issues/188246) [Docs Bug]: Add JZSTOKEN OpenAI-compatible provider setup
- [#187485](https://github.com/openclaw/openclaw/issues/187485) [Bug]: macOS Gateways menu re-selects a signed-out Gateway by replacing its window, cancelling the sign-in in progress and starting another
- [#187484](https://github.com/openclaw/openclaw/issues/187484) [Bug]: macOS signed-out page shows raw "The operation couldn’t be completed. (Swift.CancellationError error 1.)" when a browser sign-in is superseded
- [#187483](https://github.com/openclaw/openclaw/issues/187483) [Bug]: macOS Canvas applies `canvas present` placement one present late (panel is positioned before `preferredPlacement` is set)
- [#186847](https://github.com/openclaw/openclaw/issues/186847) [Bug]: New agent flow placed workspace under ~/.openclaw/openclaw/ instead of ~/.openclaw/
- [#185427](https://github.com/openclaw/openclaw/issues/185427) fix: native guest helpers cannot read their inherited managed project
- [#185297](https://github.com/openclaw/openclaw/issues/185297) [Bug]: Reading client credentials on a freshly bootstrapped database now throws instead of returning no identity
- [#184738](https://github.com/openclaw/openclaw/issues/184738) [Bug]: State read consumption no longer re-asserts admission, so a reply can be handed back after the read scope was revoked
- [#184735](https://github.com/openclaw/openclaw/issues/184735) [Bug]: Replacing an embedded run detaches the previous attachment before registration validation, so a failed attach hides a still-running run from Stop and drains
- [#184620](https://github.com/openclaw/openclaw/issues/184620) [Bug]: Inbound debouncer buffers an unbounded number of messages per key
- [#183926](https://github.com/openclaw/openclaw/issues/183926) [Bug]: macOS dashboard shows stale Mac tab state after switching experience back
- [#225172](https://github.com/openclaw/openclaw/issues/225172) [Bug]: Safe and update restarts report no blockers while an over-budget sessions.usage read runs, then refuse connections for minutes
- [#138998](https://github.com/openclaw/openclaw/issues/138998) [Bug]: Silent plugin subagent cannot be attached to an owner-matched managed Task Flow (2026.8.1)
- [#205444](https://github.com/openclaw/openclaw/issues/205444) [Bug]: Linux service regeneration retains obsolete runtime PATH entries with no supported removal option
- [#205504](https://github.com/openclaw/openclaw/issues/205504) [Bug]: sqlite-header-probe.worker.js aborts entire update/backup capture on a single EACCES file inside $OPENCLAW_STATE_DIR/workspace
- [#120406](https://github.com/openclaw/openclaw/issues/120406) exec host routing ignores tools.exec.host: "gateway" for sandboxed sessions — host-path agentTurn cron jobs fail with no config warning
- [#119839](https://github.com/openclaw/openclaw/issues/119839) [Feature]: Memory-flush tool list is a hardcoded {read, write} set, so a deployment that denies the native fs tools runs the flush with zero tools
- [#182106](https://github.com/openclaw/openclaw/issues/182106) [Bug]: Workshop transcript-context refusal reason is lost across worker transport
- [#164456](https://github.com/openclaw/openclaw/issues/164456) Talk over WebRTC: no turn.ended, and transcript events carry no itemId or response id
- [#164393](https://github.com/openclaw/openclaw/issues/164393) `channels status --probe`: add a normalized "probe not supported" indication for channels/accounts without probeAccount
- [#209565](https://github.com/openclaw/openclaw/issues/209565) Red main: check-lint (test-ios-shell-gateway curly) and ui-chat test types
- [#203542](https://github.com/openclaw/openclaw/issues/203542) CI: server-cron-failure-repair.final-effect and cron.scheduled-policy-adoption tests fail on main
- [#224299](https://github.com/openclaw/openclaw/issues/224299) [Bug]: Gateway won't restart after an update whose plugin renamed or retired a saved setting
- [#225383](https://github.com/openclaw/openclaw/issues/225383) Reduce repeated compiler work in cold database-worker comparisons
- [#225368](https://github.com/openclaw/openclaw/issues/225368) CI inventory resolves dynamic-import modules one at a time
- [#225412](https://github.com/openclaw/openclaw/issues/225412) Keep transient API responses and stale inputs from hiding failed CI timing refits
- [#225238](https://github.com/openclaw/openclaw/issues/225238) Provider refusal guidance can disappear after tool output
- [#225178](https://github.com/openclaw/openclaw/issues/225178) Update failure: database-migration-owner-live (2026.10.4)
- [#138903](https://github.com/openclaw/openclaw/issues/138903) [Bug]: Per-agent tools.sandbox.tools.alsoAllow replaces the global alsoAllow list instead of extending it, silently dropping global tool grants
- [#142011](https://github.com/openclaw/openclaw/issues/142011) [Bug]: tools.deny ["secrets"] silently disables native Codex delegation (spawn_agent)
- [#128792](https://github.com/openclaw/openclaw/issues/128792) [Bug]: gateway call chat.send cannot invoke admin-scoped ACP lifecycle commands
- [#141157](https://github.com/openclaw/openclaw/issues/141157) Skill Workshop: agent tool cannot list/inspect/patch cross-workspace proposals or skills (tool layer is caller-scoped; Gateway API and CLI already support --agent targeting)
- [#126716](https://github.com/openclaw/openclaw/issues/126716) Memory-flush write guard blocks all workspace writes, not just memory paths
- [#215483](https://github.com/openclaw/openclaw/issues/215483) Code Mode worker defines `nodes` and `skills` globals even when those tools are not enabled for the agent
- [#213921](https://github.com/openclaw/openclaw/issues/213921) [Bug]: GatewayLockNamespaceError after live hostnamectl rename when Linux boot_id and pidNsInode match
- [#205919](https://github.com/openclaw/openclaw/issues/205919) Telegram: expose topic icon (iconCustomEmojiId) in message tool and add getForumTopicIconStickers action
- [#207271](https://github.com/openclaw/openclaw/issues/207271) [Feature]: let messages.ackReactionScope take a list (e.g. direct + group-mentions)
- [#213283](https://github.com/openclaw/openclaw/issues/213283) sessions.compact RPC / CLI: optional instructions (parity with /compact <instructions>)
- [#125622](https://github.com/openclaw/openclaw/issues/125622) [Feature]: Portals need an ingress-compatible stable proxy endpoint for reverse-proxy and Kubernetes deployments
- [#223957](https://github.com/openclaw/openclaw/issues/223957) [Bug]: openclaw update ignores the configured npm registry on mirror-only networks
- [#218533](https://github.com/openclaw/openclaw/issues/218533) cron: support target-session idle gating and minimum idle threshold for scheduled wakes
- [#195795](https://github.com/openclaw/openclaw/issues/195795) fix(macos): node screen snapshots encode on the main thread
- [#224917](https://github.com/openclaw/openclaw/issues/224917) Memory search: per-agent hybrid knobs regressed — agents.*.memorySearch surface from #64725 absent in 2026.12.12 (docs say fixed, dist hardcoded)
- [#223334](https://github.com/openclaw/openclaw/issues/223334) [Bug]: `openclaw update --channel` uses the previously saved channel: switching to beta does nothing, switching back to stable installs the beta
- [#222956](https://github.com/openclaw/openclaw/issues/222956) [Bug]: After the first update of a Bun global install, `update status` shows Install: unknown and `update --dry-run` refuses, though the update works
- [#224587](https://github.com/openclaw/openclaw/issues/224587) Bug: Default Proactive check (main) cron burned ~136.5M tokens in 4 days due to missing scratch row (skipIfScratchEmpty bypassed) & main-session snowballing
- [#224411](https://github.com/openclaw/openclaw/issues/224411) POSIX captured-input diagnostic test intermittently reports empty stdout
- [#224143](https://github.com/openclaw/openclaw/issues/224143) refactor(perf): consolidate duplicate heap profiling operations
- [#225493](https://github.com/openclaw/openclaw/issues/225493) Overlap multi-page metadata reads in CI timing collection
- [#224443](https://github.com/openclaw/openclaw/issues/224443) [Bug]: Config-only reset can delete the entire workspace and SQLite databases when the config path names a directory
- [#225453](https://github.com/openclaw/openclaw/issues/225453) Reduce hybrid hourly planner work after the timing refresh
- [#225411](https://github.com/openclaw/openclaw/issues/225411) Refresh adaptive CI estimates from recent successful shards
- [#224934](https://github.com/openclaw/openclaw/issues/224934) [Bug]: Runway uses a requested last-frame image as the first frame
- [#225445](https://github.com/openclaw/openclaw/issues/225445) fix(ci): keep declaration comparisons on the selected revision
- [#225438](https://github.com/openclaw/openclaw/issues/225438) improve(ci): avoid duplicate declaration path admission
- [#215278](https://github.com/openclaw/openclaw/issues/215278) [Bug]: Gateway freezes when an admin agent conversation starts: inference check loads every plugin
- [#225426](https://github.com/openclaw/openclaw/issues/225426) improve(ci): reduce cold Gateway validator generation work
- [#213546](https://github.com/openclaw/openclaw/issues/213546) [Bug]: Local pnpm test runs out of memory in the auto-reply tests on Bun
- [#224733](https://github.com/openclaw/openclaw/issues/224733) [Bug]: claude-cli: native WebSearch removed on every tools.fs.workspaceOnly turn
- [#225345](https://github.com/openclaw/openclaw/issues/225345) CI: shorten compiler graph discovery without omitting queries
- [#225356](https://github.com/openclaw/openclaw/issues/225356) Subagent run timeout does not stop the child: a model-fallback attempt outlives the deadline, keeps acting, and its result is dropped
- [#225332](https://github.com/openclaw/openclaw/issues/225332) Database-worker ratchet rereads unchanged Git blobs
- [#225297](https://github.com/openclaw/openclaw/issues/225297) CI ripgrep setup waits two minutes before retrying a stalled transfer
- [#225278](https://github.com/openclaw/openclaw/issues/225278) Avoid full script lint for qualification hash refreshes
- [#225207](https://github.com/openclaw/openclaw/issues/225207) [Bug]: Trajectory export redacts prose differently in JSON and JSONL
- [#224012](https://github.com/openclaw/openclaw/issues/224012) [Bug]: apply_patch silently inserts at the wrong location when a hunk's sole expected blank line is missing
- [#222016](https://github.com/openclaw/openclaw/issues/222016) openclaw update hangs until timeout and exits 0 after a rolled-back trial when Gateway stays unreachable
- [#225222](https://github.com/openclaw/openclaw/issues/225222) [Bug]: WhatsApp inbound media intermittently fails with TypeError at stage=direct (audio + images), attachment dropped
- [#225142](https://github.com/openclaw/openclaw/issues/225142) Mac app Gateway update cannot be retried after an interruption
- [#224461](https://github.com/openclaw/openclaw/issues/224461) [Bug]: iOS Live Activity updates play a sound even when OpenClaw notification sounds are turned off
- [#224138](https://github.com/openclaw/openclaw/issues/224138) [Bug]: Declarative cron.add never converges for fixed-hour cron schedules without staggerMs
- [#224209](https://github.com/openclaw/openclaw/issues/224209) [Feature]: Soften the cutoff above messages in the Home sidebar
- [#225075](https://github.com/openclaw/openclaw/issues/225075) Finish native PR cleanup when the checkout is already absent
- [#224577](https://github.com/openclaw/openclaw/issues/224577) [Bug]: edit fuzzy matching silently strips trailing whitespace from oldText and corrupts mid-line tokens
- [#222473](https://github.com/openclaw/openclaw/issues/222473) iOS: Full Message sheet says 'no longer available' for shortened replies
- [#223543](https://github.com/openclaw/openclaw/issues/223543) [Bug]: `/skill <name>` cannot find a Skill Library skill by the name given at import
- [#225059](https://github.com/openclaw/openclaw/issues/225059) fitness agent: HR gate evaluation should use minute-by-minute splits, not lap averages
- [#223267](https://github.com/openclaw/openclaw/issues/223267) [Bug]: openclaw update --help and update docs still describe pre-v2 in-place rebase and pre-restart plugin sync
- [#224738](https://github.com/openclaw/openclaw/issues/224738) plugins uninstall recursively deletes the entire extensions root directory when installPath equals extensionsDir
- [#224221](https://github.com/openclaw/openclaw/issues/224221) Control UI: Core Files Refresh leaves previously opened inactive files stale after external edits
- [#224571](https://github.com/openclaw/openclaw/issues/224571) [Bug]: codex.accountUsage fails instead of waiting while an auth-profile credential publication is pending
- [#225043](https://github.com/openclaw/openclaw/issues/225043) Reduce Control UI test startup dependency loading
- [#224074](https://github.com/openclaw/openclaw/issues/224074) [Bug]: openclaw system presence shows the owner empty rows since 2026.11.10
- [#224486](https://github.com/openclaw/openclaw/issues/224486) Discord sticker action ignores explicit threadId and bypasses cross-context thread confinement
- [#223644](https://github.com/openclaw/openclaw/issues/223644) Automatic node updates unpack the whole release three times
- [#222914](https://github.com/openclaw/openclaw/issues/222914) [Bug]: `openclaw update --tag` prints no progress for about 50 seconds while it prepares the update
- [#225002](https://github.com/openclaw/openclaw/issues/225002) Avoid compiler projects in built plugin control-plane verification
- [#225022](https://github.com/openclaw/openclaw/issues/225022) [Bug]: Android dictation fails with "On-device speech recognition is unavailable." when the device locale is English (Germany)
- [#224162](https://github.com/openclaw/openclaw/issues/224162) [Bug]: An update killed during install leaves its staging directory (up to ~700 MB) that no command reports or removes
- [#224694](https://github.com/openclaw/openclaw/issues/224694) Worker launch fitting can drop the only carrier of an unchanged runtime snapshot
- [#224550](https://github.com/openclaw/openclaw/issues/224550) ci: avoid unused type-only classification during lint planning
- [#222911](https://github.com/openclaw/openclaw/issues/222911) [Bug]: `openclaw update --dry-run` on a fresh npm install plans a package-manager update and Doctor run that the update does not do
- [#224564](https://github.com/openclaw/openclaw/issues/224564) ci: partition native workflow succession and proof publication tests
- [#224864](https://github.com/openclaw/openclaw/issues/224864) Check saved meetings after a fresh SQLite restore
- [#224487](https://github.com/openclaw/openclaw/issues/224487) [Bug]: Mac app and headless nodes stop working when an update retires a setting in their config
- [#224902](https://github.com/openclaw/openclaw/issues/224902) Avoid compiler projects for extension boundary syntax scans
- [#224887](https://github.com/openclaw/openclaw/issues/224887) Avoid repeated usage test fixture preparation
- [#224865](https://github.com/openclaw/openclaw/issues/224865) Avoid boundary scheduling scans for fresh compiler receipts
- [#224866](https://github.com/openclaw/openclaw/issues/224866) Avoid unnecessary parsing in the messaging temp-directory CI guard
- [#224828](https://github.com/openclaw/openclaw/issues/224828) Avoid loading channel runtime code in config-doc CI
- [#224495](https://github.com/openclaw/openclaw/issues/224495) [Bug]: `openclaw agent` fails with "Gateway refused the connection" when an update keeps the Gateway down longer than 8 seconds
- [#224826](https://github.com/openclaw/openclaw/issues/224826) Avoid repeated reference scans in assertion boundary lint
- [#224766](https://github.com/openclaw/openclaw/issues/224766) refactor(perf): consolidate deferred sampling and source-loader operations
- [#224612](https://github.com/openclaw/openclaw/issues/224612) Cover a return to a voice room while transcript capture is still starting
- [#224111](https://github.com/openclaw/openclaw/issues/224111) Cover meeting capture when transcripts are switched off and back on
- [#224790](https://github.com/openclaw/openclaw/issues/224790) Reduce unnecessary parsing in the CI Kysely guard
- [#224799](https://github.com/openclaw/openclaw/issues/224799) JSON test report merging fails with asynchronous project plugins
- [#224754](https://github.com/openclaw/openclaw/issues/224754) refactor(test): share the settings HTTP fixture
- [#224796](https://github.com/openclaw/openclaw/issues/224796) [Docs Bug]: src/cli/update-cli/AGENTS.md governs sibling src/infra/update-* directories outside its ancestor chain
- [#224736](https://github.com/openclaw/openclaw/issues/224736) refactor(test): share the cancelled sidebar transport
- [#224756](https://github.com/openclaw/openclaw/issues/224756) improve: avoid unrelated parsing in the pairing group-auth check
- [#224642](https://github.com/openclaw/openclaw/issues/224642) Share the native WebSocket fixture for Mac progress-card tests
- [#224745](https://github.com/openclaw/openclaw/issues/224745) ci: separate native lint time from parity checks
- [#224719](https://github.com/openclaw/openclaw/issues/224719) improve: avoid unrelated parsing in the pairing account-scope check
- [#218133](https://github.com/openclaw/openclaw/issues/218133) One-shot automation loses a queued webhook when the Gateway stops before notice processing
- [#224726](https://github.com/openclaw/openclaw/issues/224726) OpenCode Go live check fails before testing Gemini
- [#224684](https://github.com/openclaw/openclaw/issues/224684) Share the empty chat transport used by native startup tests
- [#224675](https://github.com/openclaw/openclaw/issues/224675) refactor(perf): reuse heap totals in stream, plugin, and copy benchmarks
- [#224671](https://github.com/openclaw/openclaw/issues/224671) CI: reuse checked packages in co-selected Docker seed runs
- [#224696](https://github.com/openclaw/openclaw/issues/224696) improve: avoid unrelated parsing in the runtime-sidecar CI check
- [#224653](https://github.com/openclaw/openclaw/issues/224653) Retire unused internal iOS palette aliases
- [#224649](https://github.com/openclaw/openclaw/issues/224649) improve: avoid irrelevant parsing in the session-accessor CI check
- [#224298](https://github.com/openclaw/openclaw/issues/224298) [Bug]: openclaw update refuses a good release when one extra npm lookup fails
- [#224645](https://github.com/openclaw/openclaw/issues/224645) Control UI dependency check fails on main
- [#224620](https://github.com/openclaw/openclaw/issues/224620) Keep mobile composer test screenshots opt-in
- [#224586](https://github.com/openclaw/openclaw/issues/224586) [Bug]: iOS approval UI tests expect dismissed review controls
- [#224548](https://github.com/openclaw/openclaw/issues/224548) Consolidate repeated benchmark heap and retention setup
- [#224419](https://github.com/openclaw/openclaw/issues/224419) Release workflow fixture hides subprocess failure details
- [#224606](https://github.com/openclaw/openclaw/issues/224606) Interrupted empty database test can miss the schema preparation pause
- [#224595](https://github.com/openclaw/openclaw/issues/224595) Vitest profiler integration checks select no tests
- [#224558](https://github.com/openclaw/openclaw/issues/224558) Reduce embedded source text in bundled UI test builds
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
- [#225518](https://github.com/openclaw/openclaw/issues/225518) Reduce allocation overhead in adaptive CI ranking
- [#225510](https://github.com/openclaw/openclaw/issues/225510) Avoid forcing Node in timing-test GitHub fixtures
- [#225408](https://github.com/openclaw/openclaw/issues/225408) Reduce repeated compiler startup during CI planning
- [#224915](https://github.com/openclaw/openclaw/issues/224915) Batch the archive retry fixture failure-row seed
- [#224897](https://github.com/openclaw/openclaw/issues/224897) Avoid collecting unused constants in the dependency ownership audit
- [#224885](https://github.com/openclaw/openclaw/issues/224885) Avoid unnecessary resolve scans in the dependency ownership CI audit
- [#224817](https://github.com/openclaw/openclaw/issues/224817) Bound source retention in the CI temp-path guard
- [#224780](https://github.com/openclaw/openclaw/issues/224780) improve: avoid duplicate parsing in the transaction-boundary CI check
- [#224664](https://github.com/openclaw/openclaw/issues/224664) refactor(perf): consolidate benchmark heap totals and loopback setup
- [#224636](https://github.com/openclaw/openclaw/issues/224636) improve: avoid irrelevant syntax walks in the session-accessor CI guard
- [#224605](https://github.com/openclaw/openclaw/issues/224605) Avoid loading the image codec for UI tests that do not capture images
- [#224521](https://github.com/openclaw/openclaw/issues/224521) Avoid repeated app reloads in the 21-chat retention CI scenario
- [#224446](https://github.com/openclaw/openclaw/issues/224446) Bound working-tree source retention in the assertion guard

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 273,582 · **Open issues:** 56,838 · **Last push:** <1h ago

On December 16, 2026, Hermes Agent released version 1.0.6, which improved mobile push notifications on Hermes Cloud Pairing by preserving outgoing notifications in relay mode even after a new gateway process begins. This update followed version 1.0.5, which bundled 358 merged pull requests and addressed various enhancements across the CLI, desktop apps, and Docker. Key fixes included the rejection of trailing newlines in profile IDs and the creation of refreshed token files privately. Among new issues, a notable bug was reported with the iOS App Store version, where push notifications were delivered twice after installing over the TestFlight beta. Other issues involved challenges in connection stability with self-hosted gateways and cross-client read-state sync errors.

#### 🚀 New Releases
- [v1.0.6](https://github.com/nousresearch/hermes-agent/releases/tag/v1.0.6) Hermes Agent v1.0.6
- [v1.0.5](https://github.com/nousresearch/hermes-agent/releases/tag/v1.0.5) Hermes Agent v1.0.5
- [canary.20261216T232433Z-v1.0.6](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261216T232433Z-v1.0.6) Hermes Agent canary canary.20261216T232433Z-v1.0.6
- [canary.20261216T064443Z-v1.0.4](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261216T064443Z-v1.0.4) Hermes Agent canary canary.20261216T064443Z-v1.0.4

#### ✅ Merged PRs
- [#171341](https://github.com/NousResearch/hermes-agent/pull/171341) fix(profiles): reject trailing newline in profile ids (CodeQL #2648)
- [#171425](https://github.com/NousResearch/hermes-agent/pull/171425) fix(dashboard): refuse a dangling symlink write outside the files root (CodeQL #2561)
- [#171350](https://github.com/NousResearch/hermes-agent/pull/171350) fix(desktop): preserve backslashes in blueprint deep-link values
- [#171370](https://github.com/NousResearch/hermes-agent/pull/171370) fix(mcp): create refreshed token files privately (CodeQL #2541)
- [#171392](https://github.com/NousResearch/hermes-agent/pull/171392) fix(ssl): omit provider URLs from the disabled TLS warning
- [#171377](https://github.com/NousResearch/hermes-agent/pull/171377) fix(dashboard): check CSS bundle containment before is_file

#### 🐛 New Issues
- [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) [Bug]: iOS GPT-Live with ChatGPT sign-in: audio works but no agent handoff; invalid value ses...ute `type/bug` `tool/delegate` `tool/tts` `P3` 💬7
- [#171454](https://github.com/NousResearch/hermes-agent/issues/171454) [Bug]: Kanban worktree cards never dispatch when <repo>/.worktrees is a symlink to another volume `type/bug` `comp/cli` `comp/cron` `P2` 💬2
- [#171171](https://github.com/NousResearch/hermes-agent/issues/171171) [Bug]: iOS App Store 1.0 installed over TestFlight beta: push notifications delivered twice `type/bug` `comp/gateway` `P2` 💬1
- [#171269](https://github.com/NousResearch/hermes-agent/issues/171269) [Bug]: Hermes Mobile (iOS) times out connecting to self-hosted gateway over Tailscale Serve (Browser and Token), while Safari on the same iPhone works `type/bug` `area/auth` `P2` 💬2
- [#171448](https://github.com/NousResearch/hermes-agent/issues/171448) [Bug]: Windows v1.0.6: Norton quarantines signed Hermes executable (IDP.Generic) after update, preventing Desktop and CLI from launching `type/bug` `comp/cli` `P2` `os/windows` 💬1
- [#171390](https://github.com/NousResearch/hermes-agent/issues/171390) [Bug]: Desktop chat stops auto-following the newest reply — reader-hold latches on layout rounding and composer growth (regression a04d75b4a2; partial fix 4596a3ebbf insufficient) `type/bug` `P2` `comp/desktop` `area/streaming` 💬1
- [#171458](https://github.com/NousResearch/hermes-agent/issues/171458) [Feature]: Hermes Mobile — usage board with token counts by provider over 24h/7d/30d windows `type/feature` `P3` `area/billing` `comp/tui-gateway` 💬1
- [#171419](https://github.com/NousResearch/hermes-agent/issues/171419) MiniMax M4 (Anthropic-compatible): adaptive thinking output_config.effort never sent + model absent from vision metadata cache `type/bug` `comp/agent` `tool/file` `tool/vision` 💬1
- [#171284](https://github.com/NousResearch/hermes-agent/issues/171284) Bot relay: reply from a cloud agent never returns to the sender's gateway `type/bug` `tool/file` `P2` `comp/desktop` 💬1
- [#170964](https://github.com/NousResearch/hermes-agent/issues/170964) skills hub: a SKILL.md link to a plain directory is rejected as a "non-regular" (symlink) entry, so the bundle is dropped `type/bug` `comp/tools` `tool/skills` `P2` 💬1
- [#171430](https://github.com/NousResearch/hermes-agent/issues/171430) [Bug]: Mobile (Android) shows every presented conversation unread on first open and leaves 5-10 older ones unread `type/bug` `P2` `area/sessions` 💬1
- [#171468](https://github.com/NousResearch/hermes-agent/issues/171468) [Bug] Localized gateway lifecycle pushes create standalone push_delivery sessions `type/bug` `comp/gateway` `P2` `area/sessions`
- [#171466](https://github.com/NousResearch/hermes-agent/issues/171466) [Bug]: Cross-client read-state sync broken between Desktop and Mobile (iOS) - sessions read on Desktop stay unread on Mobile `type/bug` `comp/gateway` `P2` `comp/desktop`
- [#171467](https://github.com/NousResearch/hermes-agent/issues/171467) [Feature]: Unify session status indicator colors and meanings across Desktop, Webapp, and Mobile `type/feature` `P3` `comp/desktop`
- [#171465](https://github.com/NousResearch/hermes-agent/issues/171465) hermes update regenerates installs env venv with stale mcp==1.30.0 (code needs 2.3.0) - all remote MCP servers fail with TypeError and park `type/bug` `comp/cli` `tool/mcp` `P2`
- [#171462](https://github.com/NousResearch/hermes-agent/issues/171462) PM update fails on Windows with 'Access denied' when tool is in use by running process `type/bug` `comp/cli` `P2` `area/install-update`
- [#171460](https://github.com/NousResearch/hermes-agent/issues/171460) [Feature]: Android push in mainland China — FCM needs a reachable Google; add vendor push channels `type/feature` `comp/gateway` `P3`
- [#171459](https://github.com/NousResearch/hermes-agent/issues/171459) [Feature]: Hermes Mobile — pinch-to-scale chat text size (live, Google Messages style) `type/feature` `P3`
- [#171451](https://github.com/NousResearch/hermes-agent/issues/171451) [Bug]: Windows Desktop app connection issues in India (Browser only) `type/bug` `comp/gateway` `P3` `area/install-update`
- [#171450](https://github.com/NousResearch/hermes-agent/issues/171450) [Bug]: Re-running `hermes update` after an interrupted update cannot finish the owed tail when the stable-channel probe times out — and force-stops the gateway first `type/bug` `comp/cli` `P2` `area/install-update`
- [#171449](https://github.com/NousResearch/hermes-agent/issues/171449) [Bug]: a zero-target `deliver: origin` failure stamps cron_incidents.alerted_at without sending anything, and the 6h repeat cooldown then books the failures as suppressed_acked `type/bug` `comp/cron` `P2`
- [#171445](https://github.com/NousResearch/hermes-agent/issues/171445) [Bug]: auxiliary.compression with provider: auto inherits a fallback model without its endpoint - summarizer 404/413, then a failed split blanks the Desktop chat `type/bug` `area/config` `P2` `area/sessions`
- [#171444](https://github.com/NousResearch/hermes-agent/issues/171444) WebUI on iPhone: bottom of chat composer and action button are clipped `type/bug` `P2` `comp/dashboard` `area/webapp`
- [#171442](https://github.com/NousResearch/hermes-agent/issues/171442) [Feature]: Desktop chat: model selector unavailable when the right sidebar is hidden `type/feature` `P3` `comp/desktop` `desktop/chat`
- [#171439](https://github.com/NousResearch/hermes-agent/issues/171439) profile rename / delete act on a profile marked profiles_run_elsewhere, and the profile list does not say it runs elsewhere `type/security` `comp/cli` `P3` `area/profiles`
- [#171431](https://github.com/NousResearch/hermes-agent/issues/171431) [Feature]: Fallback address on a Desktop connection, so it switches networks on its own `type/feature` `area/config` `P3` `comp/desktop`
- [#171438](https://github.com/NousResearch/hermes-agent/issues/171438) [Feature]: Mobile voice settings: make Live vs Not live one clear choice `type/feature` `tool/tts` `area/config` `P3`
- [#171433](https://github.com/NousResearch/hermes-agent/issues/171433) Mobile app: show raw ::nextsteps-style plugin directives as text; allow clients to declare renderable directives `type/feature` `P3`
- [#171429](https://github.com/NousResearch/hermes-agent/issues/171429) [Bug]: Mobile (Android) Settings opens inside the sidebar; expanded shows Settings, collapsed shows the conversation rail `type/bug` `P2`
- [#171428](https://github.com/NousResearch/hermes-agent/issues/171428) [Bug]: Mobile (Android) collapsed sidebar shows identical conversation icons under an agent `type/bug` `P2` `area/sessions`
- [#171426](https://github.com/NousResearch/hermes-agent/issues/171426) [Feature]: New session should default to the current agent, not prompt for an agent `type/feature` `P3` `area/sessions`

#### 🔒 Closed Issues
- [#170703](https://github.com/NousResearch/hermes-agent/issues/170703) [Bug]: Parked secondary profile breaks shared gateway connectivity in Desktop

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,971 · **Open issues:** 12,800 · **Last push:** <1h ago

On December 17, 2026, there were no new releases for vLLM. Significant contributions included the merging of PRs such as the addition of a FIELD_BINDERS registry and improvements to the XPU kernel, enabling RowWiseTorchFp8LinearKernel, alongside several critical bug fixes related to the KV Connector and performance enhancements in shared-memory operations. Notably, a new issue was raised regarding `RotaryEmbedding.forward_cuda()`, which terminates the worker process with a fatal `SIGFPE` on empty batches, highlighting a critical bug needing urgent attention. Overall, the day's developments reflect ongoing refinements to enhance performance and address user-reported concerns.

#### ✅ Merged PRs
- [#74428](https://github.com/vllm-project/vllm/pull/74428) [Frontend] return 422 for bad image url inputs
- [#73414](https://github.com/vllm-project/vllm/pull/73414) [RL][AuxOutput] Add FIELD_BINDERS registry and hidden_states object delivery
- [#69574](https://github.com/vllm-project/vllm/pull/69574) [Quantization][Online] Add `quantization_config.lm_head` and `draft_lm_head`
- [#74834](https://github.com/vllm-project/vllm/pull/74834) [Build] Bump humming-kernels to 0.1.21.post1
- [#73203](https://github.com/vllm-project/vllm/pull/73203) [Refactor][KV Connector] Use KV cache placement and registration ranges from core
- [#70461](https://github.com/vllm-project/vllm/pull/70461) [Bugfix][Perf][KV Connector][Mooncake] Unblock ready KV sends from sender worker HoL
- [#74753](https://github.com/vllm-project/vllm/pull/74753) [Bugfix][EC] Scope ECCPUConnector tombstones to active in-flight readers
- [#74099](https://github.com/vllm-project/vllm/pull/74099) [Bugfix] Do not initialize CUDA when importing Qwen3.5 models
- [#74202](https://github.com/vllm-project/vllm/pull/74202) [XPU][Kernel] Enable RowWiseTorchFp8LinearKernel on XPU
- [#74376](https://github.com/vllm-project/vllm/pull/74376) [Perf] Hierarchical shared-memory + Gloo P2P CPU all-reduce with futex waits
- [#75094](https://github.com/vllm-project/vllm/pull/75094) [Bugfix][KV Connector] Transfer the sliding-window blocks that MTP retains
- [#70117](https://github.com/vllm-project/vllm/pull/70117) [Bugfix][KV Offload] Cover the MTP-retained tail in sliding-window hits and retention
- [#74462](https://github.com/vllm-project/vllm/pull/74462) [XPU] Remove UVA view workaround for empty/non-pinned tensors
- [#74660](https://github.com/vllm-project/vllm/pull/74660) [Frontend] Keep platform plugins on the Python frontend under auto
- [#74575](https://github.com/vllm-project/vllm/pull/74575) [XPU] Integrate optional DeepKLOX op bindings for mHC, sparse MLA, and MXFP4 indexer
- [#70148](https://github.com/vllm-project/vllm/pull/70148) [ROCm][Kernel] Run W4A16 linear layers on hipBLASLt through AITER
- [#73413](https://github.com/vllm-project/vllm/pull/73413) [RL][AuxOutput] Modularize object store with RDMA MR pipeline, row verification, CP range reads, and metrics
- [#72943](https://github.com/vllm-project/vllm/pull/72943) [Bugfix][Core] Clear prefill-hold work flag for full prefix hits
- [#72823](https://github.com/vllm-project/vllm/pull/72823) [Bugfix][Core] Drain scheduler-side KVConnector completions on 0-token steps
- [#72465](https://github.com/vllm-project/vllm/pull/72465) [RL] Sharded weight transfer: a shared engine and a NIXL transport (`sharded_nixl`)
- [#74339](https://github.com/vllm-project/vllm/pull/74339) [Misc] Record startup phases with kernel compile and autotune time
- [#74715](https://github.com/vllm-project/vllm/pull/74715) [Metrics] Summarize CUDA graph coverage per logging interval
- [#69760](https://github.com/vllm-project/vllm/pull/69760) [2/6][-178M/11G CI test image][CI/Build][Docker] Extract KV connector, EFA, and CUDA uv install scripts
- [#74864](https://github.com/vllm-project/vllm/pull/74864) [Rust Frontend][gRPC] Wrap SubscribeKvEvents batches in a response message
- [#71961](https://github.com/vllm-project/vllm/pull/71961) [Rust Frontend] Forward extra_args over gRPC
- [#75060](https://github.com/vllm-project/vllm/pull/75060) [Recipe] Kimi-K3.1-Pro: add B300 AgentX 1P5D points and aggregated Mooncake preset
- [#62043](https://github.com/vllm-project/vllm/pull/62043) [Bugfix][Qwen3-Omni] Pass prefix to thinker lm_head so quant configs match it
- [#67610](https://github.com/vllm-project/vllm/pull/67610) [Spec Decode] Per-position acceptance rate over the drafts that reached each position
- [#74398](https://github.com/vllm-project/vllm/pull/74398) [Bugfix][Batch Invariance] Drop redundant sampler FP32 copy and tighten logprob docs and tests
- [#72524](https://github.com/vllm-project/vllm/pull/72524) [Build] Warn about missing FlashInfer kernels on Ampere and Ada, and list them in collect_env
- [#74733](https://github.com/vllm-project/vllm/pull/74733) [ROCm][Build] Compress the octave_rdna4 offload bundles so the release arch check sees every arch
- [#73183](https://github.com/vllm-project/vllm/pull/73183) [ROCm][gfx1250] Pass --python-version to RIXL build-wheel.sh
- [#71501](https://github.com/vllm-project/vllm/pull/71501) [Frontend] Replace `VLLM_SKIP_MODEL_NAME_VALIDATION` with `--skip-model-name-validation`
- [#74298](https://github.com/vllm-project/vllm/pull/74298) [Model] Nemotron Shortcut: support LoRA with BF16 experts (language model only)
- [#67366](https://github.com/vllm-project/vllm/pull/67366) [ROCm][Perf][DSv4.1] Fold the consumer remap into top-512
- [#73132](https://github.com/vllm-project/vllm/pull/73132) [ROCm][Perf][DSv4.1] Mono: merge K2(l) + K1(l+1) at TP2
- [#74055](https://github.com/vllm-project/vllm/pull/74055) [Bugfix][KV Offload] Address every layer's blocks by its tensor stride
- [#72093](https://github.com/vllm-project/vllm/pull/72093) [Bugfix][SleepMode] Lock CPU backups where the GPU uses host page tables
- [#74888](https://github.com/vllm-project/vllm/pull/74888) [CI] Raise H200 LM Eval Watermarking timeout to 30 min
- [#72438](https://github.com/vllm-project/vllm/pull/72438) [Frontend][Rust Frontend] No default engine startup deadline
- [#73405](https://github.com/vllm-project/vllm/pull/73405) [Bugfix][Core] Evict uncomputed cached blocks on same-step priority preemption
- [#75014](https://github.com/vllm-project/vllm/pull/75014) [Bugfix][Multimodal] Disable device normalization for Clipstral
- [#74954](https://github.com/vllm-project/vllm/pull/74954) [Bugfix][Rust Frontend] Enable native Harmony parsing for GPT-OSS
- [#74448](https://github.com/vllm-project/vllm/pull/74448) [Bugfix][Multimodal] Restore video metadata on processor cache misses

#### 🐛 New Issues
- [#74841](https://github.com/vllm-project/vllm/issues/74841) [Bug]: `RotaryEmbedding.forward_cuda()` / `_C.rotary_embedding` terminates the worker process with fatal `SIGFPE` (integer divide-by-zero) on empty (`num_tokens == 0`) batches `bug` 💬3
- [#74863](https://github.com/vllm-project/vllm/issues/74863) [Bug]: Default prefix-cache retention fills the KV cache on hybrid Mamba models and causes preemptions (since #67053) 💬2
- [#75063](https://github.com/vllm-project/vllm/issues/75063) [Bug]: Run:ai Model Streamer skips Sentence Transformers Dense weights on S3 💬2
- [#74904](https://github.com/vllm-project/vllm/issues/74904) [Bug][ROCm][gfx1201]: TP=2 shm_broadcast deadlock under --async-scheduling with PCIe P2P enabled on >4K-token concurrent batches `rocm` 💬2
- [#75004](https://github.com/vllm-project/vllm/issues/75004) [Bug]: A sliding_window that covers max_model_len still takes the sliding-window path, so offloaded KV events are placeholders (Phi-3 / Phi-3.5 / Phi-4-mini, Starcoder2, Gemma-2) `bug` `nvidia` 💬2
- [#74928](https://github.com/vllm-project/vllm/issues/74928) [Bug]: Hybrid and token-only ALL-pooling models enable prefix caching by default for 0 hits and waste KV/Mamba cache `bug` `kv-cache-manager` `pooling` 💬2
- [#74930](https://github.com/vllm-project/vllm/issues/74930) [Feature]: Support per-GPU RDMA device_name mapping (JSON/dict/file) in MooncakeConnector and MooncakeStore 💬1
- [#74865](https://github.com/vllm-project/vllm/issues/74865) [Performance]: Mixed-length Qwen4 prefills on 2× RTX 4090 — short TTFT versus long-request tail latency `qwen` 💬2
- [#74843](https://github.com/vllm-project/vllm/issues/74843) [Bug]: OpenAI `CompletionRequest` and `ChatCompletionRequest` silently coerce JSON booleans (`false`/`true`) to integers (`0`/`1`) on `max_tokens`, `max_completion_tokens`, `min_tokens`, `n`, and `seed` `bug` 💬2
- [#75009](https://github.com/vllm-project/vllm/issues/75009) [Bug]: Startup crash with use_inductor_graph_partition + LoRA: `_C::weak_ref_tensor` called on a CPU tensor during CUDA graph capture 💬1
- [#75020](https://github.com/vllm-project/vllm/issues/75020) [Bug]: Streamed `reasoning_tokens` undercounts when a character is split across tokens `bug` 💬1
- [#75036](https://github.com/vllm-project/vllm/issues/75036) [Bug]: MiniCPM-V: Resampler pos-embed cache grows to max_h x max_w x embed_dim across requests; one wide + one tall image OOM-kills the engine 💬1
- [#75005](https://github.com/vllm-project/vllm/issues/75005) [Bug]: Streaming parser emits post-tool text out of order when text is split across chunks `tool-calling` 💬1
- [#74958](https://github.com/vllm-project/vllm/issues/74958) [Bug]: [InferHunt] `GigaChat3ToolParser.extract_tool_calls_streaming` leaks split `<|function_call|>` delimiter and tool JSON into `content` and silently drops `tool_calls` `tool-calling` 💬1
- [#74938](https://github.com/vllm-project/vllm/issues/74938) [Bug]: kv cache assertion for Kimi-K3.1-Pro in v0.35.0 `bug` `kimi` 💬1
- [#74945](https://github.com/vllm-project/vllm/issues/74945) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM) `rocm` `minimax` 💬1
- [#74906](https://github.com/vllm-project/vllm/issues/74906) [Bug]: compile_sizes breaks batch invariance (VLLM_BATCH_INVARIANT=1) — static-shape graph vs dynamic-shape graph give different results `bug` `batch-invariance` 💬1
- [#74917](https://github.com/vllm-project/vllm/issues/74917) [Feature]: Stream array-typed tool arguments element by element in the parser engine `rocm` `tool-calling` 💬1
- [#74846](https://github.com/vllm-project/vllm/issues/74846) [Bug]: Sharded weight loaders silently truncate an oversized tensor (no warning, unlike the undersized case) `bug` 💬1
- [#74848](https://github.com/vllm-project/vllm/issues/74848) [Bug]: Circular import in the FlashInfer MoE utility module: direct import fails, succeeds after preloading the MoE layer `bug` `quantization` 💬1
- [#75110](https://github.com/vllm-project/vllm/issues/75110) [Bug]: FLASHINFER_TS multiplies the layer `q_scale` into `softmax_scale` when the KV cache is not FP8 and the query is not quantized `bug` `quantization`
- [#75108](https://github.com/vllm-project/vllm/issues/75108) [Usage]: Qwen4-35B-A3B-FP8 tool argument fidelity under serial and concurrent serving on RTX 4090 and 5090 `tool-calling` `qwen`
- [#75106](https://github.com/vllm-project/vllm/issues/75106) [Bug]: top_k_per_row_decode / top_k_per_row_prefill write past the end of the indices tensor whenever numRows/topK disagree with its shape (no consistency validation) `bug`
- [#75097](https://github.com/vllm-project/vllm/issues/75097) [Bug]: VLLM_BATCH_INVARIANT causes Qwen3-VL-8B-Instruct to fail on the 2nd identical API request `bug` `qwen` `batch-invariance`
- [#75092](https://github.com/vllm-project/vllm/issues/75092) [Bug]: MooncakeConnector P/D silently uses KV from a different checkpoint `bug`
- [#75091](https://github.com/vllm-project/vllm/issues/75091) [Feature]: NixlConnector: authenticated side-channel handshake and peer-bound notifications as a second guard beside network isolation
- [#75076](https://github.com/vllm-project/vllm/issues/75076) [RFC]: Version and publish vllm-proto with every schema change and every vLLM release
- [#74947](https://github.com/vllm-project/vllm/issues/74947) [Feature]: Process-checkpoint lifecycle endpoints for pooling engines `pooling`
- [#74966](https://github.com/vllm-project/vllm/issues/74966) [Bug]: Clef image retries fail and Flash ignores video limits and SSM cache dtype `bug` `qwen`
- [#75059](https://github.com/vllm-project/vllm/issues/75059) [Bug]: P2P KV offload: a peer's unbounded `ConnectMsg.num_blocks` can OOM-kill the engine
- [#75012](https://github.com/vllm-project/vllm/issues/75012) [Bug] DeepSeek-V4.1 KV layouts (ue8m0_g32/NVFP4/FP4-indexer) gated to SM100 on SM120 — bundled FlashInfer ships the sm120 DSV4_1 kernels and the TRTLLM entry point accepts the formats vLLM never passes `deepseek`
- [#74993](https://github.com/vllm-project/vllm/issues/74993) [Bug]: hf_overrides for indexer_budget never reach the MTP draft, so Qwen4 dies at startup with "QSA selection output has an invalid shape" `qwen`
- [#74991](https://github.com/vllm-project/vllm/issues/74991) [Bug]: Since #60612, a video_url in an unguarded offline script re-runs the script in the decode worker and fails with "OpenCV video decoder terminated unexpectedly"
- [#74985](https://github.com/vllm-project/vllm/issues/74985) [Bug]: MLPerf benchmark prompts get templated twice on chat backends `bug`
- [#74980](https://github.com/vllm-project/vllm/issues/74980) [RFC]: Cross-request option embedding cache for Structured Decisions `RFC`
- [#74964](https://github.com/vllm-project/vllm/issues/74964) [Bug]: Qwen4 video prompts drop outer `<|vision_start|>`/`<|vision_end|>` markers on Transformers >= 5.25 and crash EVS pruning at token 0 `bug` `qwen`
- [#74933](https://github.com/vllm-project/vllm/issues/74933) [Performance]: DeepGEMM JIT warmup does not get faster with more GPUs on multi-GPU cold start
- [#74918](https://github.com/vllm-project/vllm/issues/74918) [RFC]: Opt-in SM90 MegaMoE across two NVLink domains over InfiniBand (EP16) `RFC`
- [#74919](https://github.com/vllm-project/vllm/issues/74919) [RFC]: Reuse a PR's passed CI steps on its next /ci run
- [#74900](https://github.com/vllm-project/vllm/issues/74900) [Bug]: Qwen3.5 classification and embedding checkpoints fail to load (architecture resolution and weight mapping) `bug` `qwen`
- [#74868](https://github.com/vllm-project/vllm/issues/74868) [RFC]: Report busy-loop hangs to fault tolerance by extending the watchdog
- [#74858](https://github.com/vllm-project/vllm/issues/74858) [Bug]: Native B12X NVFP4 can use checkpoint-order W13 after weight reload `bug` `quantization`
- [#74851](https://github.com/vllm-project/vllm/issues/74851) [Performance]: GDN prefill cutoff from #64621 slows 4–8k-token prefills (Qwen3.6 TTFT +4 ms at 8k tokens) `qwen`
- [#74837](https://github.com/vllm-project/vllm/issues/74837) [Bug]: Native B12X NVFP4 replaces derived activation-scale storage on expert reconstruction `bug`
- [#74839](https://github.com/vllm-project/vllm/issues/74839) [Bug]: bench sweep serve_workload ignores --continue-on-error when a server fails to start
- [#74844](https://github.com/vllm-project/vllm/issues/74844) [Bug]: `ParserEngine._single_pass_parse()` never flushes `_deferred_content` when `finished=True`, silently dropping all inter-tool and post-tool assistant content in non-streaming mode `bug` `tool-calling`
- [#74802](https://github.com/vllm-project/vllm/issues/74802) [Bug][Parser] Qwen4 splits a literal inline <parameter=...> in a string into an extra tool argument `tool-calling` `qwen`
- [#74806](https://github.com/vllm-project/vllm/issues/74806) [Bug]: /generative_scoring accepts unbounded items, single request exhausts frontend memory and stalls the server

#### 🔒 Closed Issues
- [#43416](https://github.com/vllm-project/vllm/issues/43416) [Bug]: DeepSeek V4 Flash Model Output is Garbled
- [#67653](https://github.com/vllm-project/vllm/issues/67653) [Feature]: vllm.Inference: check the render fingerprint of the caller
- [#44842](https://github.com/vllm-project/vllm/issues/44842) [Bug]: Setting prompt_embeds does not work for vision-language models
- [#44740](https://github.com/vllm-project/vllm/issues/44740) [Bug]: Negative CUDA graph memory estimation (-35 GiB) with MTP speculative decoding leads to severe KV cache over-allocation and OOM
- [#44223](https://github.com/vllm-project/vllm/issues/44223) [RFC]: Semantic KV Cache Reuse Interface
- [#43507](https://github.com/vllm-project/vllm/issues/43507) [Bug] CUTLASS MoE backend unavailable on SM_120/SM_121 (consumer Blackwell / DGX Spark) for tensor/token-scaled FP8 models
- [#41390](https://github.com/vllm-project/vllm/issues/41390) [Performance]: Llama-Nemotron embedding is slower than Transformers for offline batch-32 pooling after compile-cache warmup
- [#72367](https://github.com/vllm-project/vllm/issues/72367) [Bug]: split_zmq_path rejects tcp://host:0 with urllib3 1.26, multi-node DP fails at startup
- [#73556](https://github.com/vllm-project/vllm/issues/73556) [Bug]: ROCm vllm/vllm-openai-rocm:amazon-fmr-ergo image can't be pulled by enroot/pyxis (zstd layers labeled as gzip)
- [#61055](https://github.com/vllm-project/vllm/issues/61055) [Bug][ROCm]: `ENV HSA_ENABLE_IPC_MODE_LEGACY=1` in the ROCm Dockerfiles makes `hipIpcGetMemHandle` fail on in-tree amdgpu kernels
- [#54067](https://github.com/vllm-project/vllm/issues/54067) [Bug]: benchmark_moe.py quantizes weights with current_platform.fp8_dtype() but builds the quant config with a hardcoded float8_e4m3fn
- [#57961](https://github.com/vllm-project/vllm/issues/57961) [RFC]: Add native AliceAI model support
- [#55904](https://github.com/vllm-project/vllm/issues/55904) [Bug]: Persistent KV offload cache is not namespaced by KV cache layout
- [#63465](https://github.com/vllm-project/vllm/issues/63465) [Bug]: Mooncake Store split-load failures omit unattempted KV blocks from invalidation
- [#74718](https://github.com/vllm-project/vllm/issues/74718) [Bug]: LoRARequest accepts an empty lora_path under python -O
- [#74730](https://github.com/vllm-project/vllm/issues/74730) [Bug]: ECCPUConnector charges an aborted reader's failure to the next EPD request
- [#68876](https://github.com/vllm-project/vllm/issues/68876) [RFC]: Embedding-similarity ReadStrategy for /v1/systemone (kakaocorp/kanana-2-v-decide-3b-2611)
- [#74569](https://github.com/vllm-project/vllm/issues/74569) [Performance]: Every intra-node worker recompiles the same Triton JIT warmup keys during multi-GPU cold start
- [#74612](https://github.com/vllm-project/vllm/issues/74612) [Bug]: Mamba checkpoint missing from CPU cache after async MTP decode
- [#70675](https://github.com/vllm-project/vllm/issues/70675) [Bug]: NIXL compatibility hash omits the model revision, so P/D silently transfers KV between different checkpoints of the same model ID
- [#70222](https://github.com/vllm-project/vllm/issues/70222) [Feature][ROCm]: ShardQ with ROCM_AITER_MLA_SPARSE
- [#74584](https://github.com/vllm-project/vllm/issues/74584) [Bug]: LoRARequest(load_inplace=True) in LLM.generate / AsyncLLM.generate reloads the adapter from disk on every engine step
- [#73800](https://github.com/vllm-project/vllm/issues/73800) [Bug]: Non-streaming chat and completion `/derender` drop `ec_transfer_params`
- [#63990](https://github.com/vllm-project/vllm/issues/63990) [Bug]: INC ignores per-layer datatype and packing-format overrides
- [#74539](https://github.com/vllm-project/vllm/issues/74539) [Bug]: A late filesystem encoder-cache read miss deletes a peer's newly published entry

### SGLang (`sgl-project/sglang`)

**Stars:** 39,921 · **Open issues:** 8,976 · **Last push:** <1h ago

On December 17, 2026, there were no new releases for SGLang, but several notable pull requests were merged, including a significant refactor of the DSA and MoE dispatch systems that simplifies testing frameworks (#58813) and a fix to ensure that async lookup misses are excluded from failed prefetch reads (#58558). Performance improvements were also implemented, such as reusing buffer space in the GDN/KDA chunk forward processing (#56758) and enhancing the efficiency of the AMD muse-spark prefill GEMMs (#56306). Among the newly reported issues, a critical bug was identified related to the PD decode process, where less of the KV cache is reused following a window hole (#58834), indicating potential challenges in memory efficiency that developers will need to address.

#### ✅ Merged PRs
- [#58813](https://github.com/sgl-project/sglang/pull/58813) [Refactor] kernels: Simplify DSA and MoE dispatch and share test fixtures
- [#58558](https://github.com/sgl-project/sglang/pull/58558) [Fix] linker: Exclude async lookup misses from failed prefetch reads
- [#58575](https://github.com/sgl-project/sglang/pull/58575) [CI] [Intel] xeon: Load cached models offline while keeping datasets online
- [#56758](https://github.com/sgl-project/sglang/pull/56758) [Perf] fla: Reuse u in-place for v_new and free intermediates early in GDN/KDA chunk forward
- [#51735](https://github.com/sgl-project/sglang/pull/51735) [CI] [MUSA] release-whl-kernel: Support musa52 release and stack checks
- [#55808](https://github.com/sgl-project/sglang/pull/55808) [Fix] diffusion/registry: Infer video task type for diffusers fallback pipelines
- [#55786](https://github.com/sgl-project/sglang/pull/55786) [CI] auto-bisect: Find culprit commits from the last pass and stop blaming infra failures
- [#58526](https://github.com/sgl-project/sglang/pull/58526) [Feat] fa4: Add a frozen copy of the vendored FA4 CuTe directory and wrapper
- [#53796](https://github.com/sgl-project/sglang/pull/53796) [Perf] diffusion/pi05: Keep 16 action graphs and recapture instead of running eager
- [#58875](https://github.com/sgl-project/sglang/pull/58875) [Doc] cookbook: Polish configurators, HIG craft, and interactive states
- [#54689](https://github.com/sgl-project/sglang/pull/54689) [Fix] [XPU] graph: Complete prefill full/breakable graph and context-aware decode graph support on XPU
- [#58895](https://github.com/sgl-project/sglang/pull/58895) [Doc] sgl-router: An unparsed chat body skips image prefetch, not 400
- [#58877](https://github.com/sgl-project/sglang/pull/58877) [Perf] disaggregation: Read the Mooncake room-queue-sharding switch at startup
- [#56306](https://github.com/sgl-project/sglang/pull/56306) [Perf] [AMD] muse-spark: Run the prefill FP8 GEMMs at the recipe's widths on hipBLASLt
- [#56624](https://github.com/sgl-project/sglang/pull/56624) [Perf] pd/pp: Copy prefill results to the host on the copy stream
- [#58109](https://github.com/sgl-project/sglang/pull/58109) [Fix] disaggregation: Pin a Mooncake decode's rooms to one transfer queue by default
- [#58873](https://github.com/sgl-project/sglang/pull/58873) [CI] [NVIDIA] pr-test: Temporarily deprecate run-ci-nv-extra on PRs
- [#58373](https://github.com/sgl-project/sglang/pull/58373) [Fix] mem-cache: Leave a finished request's forwarded last token to the next turn's prefill
- [#58410](https://github.com/sgl-project/sglang/pull/58410) [Feat] rust-server: Opt-in family-consistent admission at the multimodal queue
- [#58515](https://github.com/sgl-project/sglang/pull/58515) [Feat] model-runner: Add a pluggable graph-pool borrow backend and dummy-run buffer opt-outs
- [#58156](https://github.com/sgl-project/sglang/pull/58156) [Fix] multimodal: Keep shared-memory feature transport under the Rust frontend when each attention-DP group fits on one node
- [#55140](https://github.com/sgl-project/sglang/pull/55140) [Perf] [AMD] muse-spark: Project the DFlash context before the sequence-parallel gather
- [#58416](https://github.com/sgl-project/sglang/pull/58416) [Feat] sgl-router: Prefetch chat images in the router
- [#37390](https://github.com/sgl-project/sglang/pull/37390) [Feat] hicache: Add Mooncake replica placement and read buffer controls
- [#55137](https://github.com/sgl-project/sglang/pull/55137) [Perf] [AMD] muse-spark: Fold the unpooler split-K sum into the residual boundary
- [#55132](https://github.com/sgl-project/sglang/pull/55132) [Fix] [AMD] muse-spark: Make the DFlash draft QKV GEMM deterministic at 1-16 rows
- [#55138](https://github.com/sgl-project/sglang/pull/55138) [Perf] [AMD] muse-spark: Fuse the Ulysses norm-gate with its FP8 row quant
- [#58547](https://github.com/sgl-project/sglang/pull/58547) [Fix] diffusion/vidu_s3: Offload the folded text encoder in memory mode when its shard does not fit
- [#56458](https://github.com/sgl-project/sglang/pull/56458) [Fix] weight-sync: [sglang-miles] Re-seed the host-local checkpoint when /pull_weights names a different stream
- [#56464](https://github.com/sgl-project/sglang/pull/56464) [Feat] weight-checker: [sglang-miles] Add a kernel_state_checksum action covering tensors held as module attributes
- [#58850](https://github.com/sgl-project/sglang/pull/58850) [Chore] lint: [sglang-miles] Format the files the Ergo cherry-pick left unformatted
- [#58688](https://github.com/sgl-project/sglang/pull/58688) [Test] ci: Move EAGLE tests to extra tier
- [#56410](https://github.com/sgl-project/sglang/pull/56410) [Fix] [AMD] qwen3_5: Apply online MXFP4 GDN only to quantized checkpoints

#### 🐛 New Issues
- [#58834](https://github.com/sgl-project/sglang/issues/58834) [Bug] PD decode reuses less of the KV cache after a window hole 💬3
- [#58652](https://github.com/sgl-project/sglang/issues/58652) [Bug] `Qwen25Detector` and `TrinityDetector` silently drop tool calls (`("", [])`) in non-streaming when `\n` before `</tool_call>` is omitted, and strip `</tool_call>` from plain assistant text in streaming 💬3
- [#58699](https://github.com/sgl-project/sglang/issues/58699) [Roadmap][PD Disaggregation] Deferred Decode KV Allocation & Late Decode DP Placement (prefill_start + Router-Level Handoff) 💬2
- [#58646](https://github.com/sgl-project/sglang/issues/58646) [Bug] Default breakable prefill CUDA graph silently captures `FalconH1ForCausalLM` Mamba2 layers without `@eager_on_graph`, corrupting 100% of outputs and producing `NaN` logprobs at step 0 💬2
- [#58886](https://github.com/sgl-project/sglang/issues/58886) [Bug] HiCache write_back misses stored KV when a sliding-window match is under-reported 💬1
- [#58765](https://github.com/sgl-project/sglang/issues/58765) [Bug] [InferHunt] `FanOutCommunicator.queueing_call` lets late replies from a cancelled call complete the next queued control-plane RPC with stale results 💬1
- [#58650](https://github.com/sgl-project/sglang/issues/58650) [Bug] `Llama32Detector.parse_streaming_increment()` silently drops 100% of tool-call arguments (`parameters=""`) on Python-dict tool calls containing `True`/`False`/`None` or single-quoted lists 💬1
- [#58901](https://github.com/sgl-project/sglang/issues/58901) [Feature] Return output_token_logprobs as flat base64 arrays on request
- [#58900](https://github.com/sgl-project/sglang/issues/58900) [Feature] Upstream native Nemotron-Labs-Sigma inference support
- [#58823](https://github.com/sgl-project/sglang/issues/58823) [Bug] MiniCPM-V/o: the Resampler's 2D pos-embed cache grows to max_h x max_w x embed_dim across requests; a wide image followed by a tall one needs ~29 GiB and OOM-kills the process
- [#58803](https://github.com/sgl-project/sglang/issues/58803) [Bug] sgl-router drops input_top_logprobs in buffered PD /generate responses
- [#58802](https://github.com/sgl-project/sglang/issues/58802) [Bug] [AMD] test_glm_fp32_weights_bit_exact_on_rocm: bit-exactness does not hold beyond small batches on gfx1200
- [#58771](https://github.com/sgl-project/sglang/issues/58771) [Bug] [InferHunt] `PythonicDetector._find_matching_bracket` ignores string literals and escapes, truncating or stalling streaming tool calls with `[` or `]` inside string arguments
- [#58770](https://github.com/sgl-project/sglang/issues/58770) [Bug] [InferHunt] `chat_parsing/response_parser._coerce` silently rounds >2^53 whole-number decimals (e.g. `9007199254740993.0` -> `9007199254740992`) for `integer` schemas
- [#58769](https://github.com/sgl-project/sglang/issues/58769) [Bug] [InferHunt] `BaseFormatDetector.parse_streaming_increment` permanently wedges on zero-argument tool calls omitting `arguments`, dropping subsequent parallel calls
- [#58768](https://github.com/sgl-project/sglang/issues/58768) [Bug] [InferHunt] `tool_server.trim_schema` raises `KeyError('type')` on optional nested Pydantic models (`anyOf` containing `$ref`), crashing MCP server startup
- [#58767](https://github.com/sgl-project/sglang/issues/58767) [Bug] [InferHunt] `encoding_dsv32.py` ignores `tool_call_id` and pairs parallel tool results purely by message position, silently misattributing out-of-order results
- [#58766](https://github.com/sgl-project/sglang/issues/58766) [Bug] [InferHunt] `Req._check_str_based_finish` picks stop strings by config order rather than earliest position during multi-token speculative decoding steps
- [#58762](https://github.com/sgl-project/sglang/issues/58762) [Bug] disaggregation: MLATokenToKVPoolFP4 registers 2x KV stride, omits kv_scale_buffer, and bypasses reject_untransferred_kv_scales (follow-up to #55381)
- [#58727](https://github.com/sgl-project/sglang/issues/58727) [Feature / Bug] Opt-in Rank-0 MoE Top-K Broadcast for TP Ranks (`SGLANG_TP_BROADCAST_TOPK`) to Prevent Mixed-Expert Shard Summation on Heterogeneous GPUs
- [#58726](https://github.com/sgl-project/sglang/issues/58726) [Bug] GDN packed decode vs. Triton target-verify diverge under FP32 state due to BF16 `sigmoid(beta)` round-trip (conflicts between #38977 and #57285)
- [#58653](https://github.com/sgl-project/sglang/issues/58653) [Bug] `RotaryEmbedding.forward_cuda` and `forward_native` crash with `RuntimeError` on empty (`0`-token) batches due to ambiguous `view(0, -1, head_size)`
- [#58649](https://github.com/sgl-project/sglang/issues/58649) [Bug] `HermesDetector` and `Xing4_0Detector` silently drop intervening and post-tool assistant text in non-streaming `detect_and_parse` (diverging from streaming)
- [#58647](https://github.com/sgl-project/sglang/issues/58647) [Bug] `FlashAttentionBackend` (FA3) decode CUDA graph capture crashes at startup with `RuntimeError: scheduler_metadata must have shape (metadata_size)` on `head_dim=64` models (e.g. `LGAI-EXAONE/EXAONE-4.0-1.2B`)

#### 🔒 Closed Issues
- [#40877](https://github.com/sgl-project/sglang/issues/40877) [SM120] Field report: DeepSeek-V4.1-Flash in production on 8x RTX PRO 6000 (PCIe, no NVLink) - working config, measured throughput, rejected topologies
- [#44897](https://github.com/sgl-project/sglang/issues/44897) [Bug] [AMD] --ep-dispatch-algorithm fake routes with the real correction bias on the aiter path
- [#44895](https://github.com/sgl-project/sglang/issues/44895) [Bug] Gemma4 input_embeds request crashes target prefill with input_ids/inputs_embeds exclusivity error
- [#51315](https://github.com/sgl-project/sglang/issues/51315) [Feature] api.v1: check the render fingerprint of the caller on Generate
- [#44885](https://github.com/sgl-project/sglang/issues/44885) [Feature] kv-shard: Pass Q instead of KV for short prefills with long cached prefixes
- [#44872](https://github.com/sgl-project/sglang/issues/44872) [Feature] Support pending external linker lookup at native prefill admission
- [#44839](https://github.com/sgl-project/sglang/issues/44839) [Bug] With Speculative decoding + abort, completion can return more tokens than `max_tokens`
- [#44855](https://github.com/sgl-project/sglang/issues/44855) [Feature] Prepare registered radix cache backends before worker graph initialization
- [#44834](https://github.com/sgl-project/sglang/issues/44834) [Bug] `update_weights_from_disk` after `release_memory_occupation` is accepted and crashes the scheduler (segfault in `weight_loader`)
- [#57310](https://github.com/sgl-project/sglang/issues/57310) [Bug] Core KV-cache Triton kernels (`cache_move.py` and `mla_buffer.py:set_mla_kv_scale_buffer_kernel`) overflow signed int32 offsets on >2 GiB per-layer KV pools and crash with CUDA illegal memory access
- [#49115](https://github.com/sgl-project/sglang/issues/49115) [Bug] Kimi-K3.1-Pro: PP output relay stalls while pickling nested tensor metadata
- [#47501](https://github.com/sgl-project/sglang/issues/47501) [Bug] Qwen3.8-Flash-Next-FP8 TP4/EP4 decode ~5% slower on GB200 since #45917 (FP8 TRT-LLM MoE leaves in-kernel routing under EP)

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 139,454 · **Open issues:** 3,164 · **Last push:** <1h ago

On December 17, 2026, the llama.cpp project released version 1.2.0, which introduces significant enhancements including clef-2, Cohere Transcribe 2.0, and the new NVIDIA Nemotron 3.5 Decision 8B BF16. This update also includes the renaming of Kolibri to Bienenelfe, extended MoE cache functionalities, and the addition of a `llama-server` service mode. Notable merged pull requests include improvements to OpenCL for better event management and fixes addressing reallocations on very thin images. A new issue related to opencl FlashAttention programs bypassing the on-disk kernel cache has emerged, indicating a potential performance bottleneck for users upon every launch.

#### 🚀 New Releases
- [v1.2.0](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0) v1.2.0
- [b13404](https://github.com/ggml-org/llama.cpp/releases/tag/b13404) b13404
- [b13403](https://github.com/ggml-org/llama.cpp/releases/tag/b13403) b13403
- [b13401](https://github.com/ggml-org/llama.cpp/releases/tag/b13401) b13401
- [b13400](https://github.com/ggml-org/llama.cpp/releases/tag/b13400) b13400
- [b13399](https://github.com/ggml-org/llama.cpp/releases/tag/b13399) b13399
- [b13398](https://github.com/ggml-org/llama.cpp/releases/tag/b13398) b13398
- [b13397](https://github.com/ggml-org/llama.cpp/releases/tag/b13397) b13397
- [b13396](https://github.com/ggml-org/llama.cpp/releases/tag/b13396) b13396
- [b13394](https://github.com/ggml-org/llama.cpp/releases/tag/b13394) b13394

#### ✅ Merged PRs
- [#34528](https://github.com/ggml-org/llama.cpp/pull/34528) opencl: turn on the X2E-only defaults that also help Adreno A8X
- [#34579](https://github.com/ggml-org/llama.cpp/pull/34579) llama: no_realloc for all decision models
- [#34847](https://github.com/ggml-org/llama.cpp/pull/34847) server : prefer localhost in the printed URL for 127.0.0.1
- [#34773](https://github.com/ggml-org/llama.cpp/pull/34773) opencl : fix divergent barriers in some MoE GEMV kernels
- [#34952](https://github.com/ggml-org/llama.cpp/pull/34952) mtmd : fix reallocs on very thin images (minicpm-v, nemotron omni, lfm2)
- [#34781](https://github.com/ggml-org/llama.cpp/pull/34781) opencl: release events
- [#34924](https://github.com/ggml-org/llama.cpp/pull/34924) ui: lighter settings and search: advanced sections for models, data and tabs
- [#34947](https://github.com/ggml-org/llama.cpp/pull/34947) mtmd : fix remaining reallocs (kimi k2.5/k3.1, granite4 vision, deepseek-ocr)
- [#34530](https://github.com/ggml-org/llama.cpp/pull/34530) opencl: fetch the Adreno binary kernel library for Android on ARM64
- [#34559](https://github.com/ggml-org/llama.cpp/pull/34559) opencl: fix the q8_0 `signed_values` flash-attention test (partial set_tensor + FA V tail)
- [#32159](https://github.com/ggml-org/llama.cpp/pull/32159) CUDA: fix one-column MUL_MAT_ID mat-vec store past the expert rows
- [#32029](https://github.com/ggml-org/llama.cpp/pull/32029) opencl: fix fused group_norm_mul_add and test batched group_norm
- [#34836](https://github.com/ggml-org/llama.cpp/pull/34836) opencl: fix flash attention on Adreno A7x
- [#34438](https://github.com/ggml-org/llama.cpp/pull/34438) grammar : skip successor expansion without matching candidates
- [#32432](https://github.com/ggml-org/llama.cpp/pull/32432) tests: Make test-backend-tensor non-system-ggml-dependent
- [#33412](https://github.com/ggml-org/llama.cpp/pull/33412) vulkan: generated epilogue fusion
- [#34246](https://github.com/ggml-org/llama.cpp/pull/34246) vulkan: use the Intel xe_fa prefill kernel for quantized K/V
- [#34096](https://github.com/ggml-org/llama.cpp/pull/34096) vulkan: run IQ1/IQ2 quants through the integer-dot matmul
- [#34261](https://github.com/ggml-org/llama.cpp/pull/34261) vulkan: use the idle thread groups for small-K K-quant mat-vec
- [#34336](https://github.com/ggml-org/llama.cpp/pull/34336) vulkan: use the context fence when the perf logger waits for the graph
- [#34401](https://github.com/ggml-org/llama.cpp/pull/34401) sycl: port CUDA's Inkling 2 fusions
- [#34231](https://github.com/ggml-org/llama.cpp/pull/34231) docs : [SYCL] clarify Windows build prerequisites and CMake steps
- [#34879](https://github.com/ggml-org/llama.cpp/pull/34879) server : skip the enc-dec GGUF probe when the model path is empty
- [#33987](https://github.com/ggml-org/llama.cpp/pull/33987) server : typed answers and request options of d1-2B and d1-Omni-2B
- [#34825](https://github.com/ggml-org/llama.cpp/pull/34825) webgpu: fix circular PAD and ROLL on negative indices (Fix CI)
- [#34911](https://github.com/ggml-org/llama.cpp/pull/34911) moe-cache : bind the cached experts of each device separately
- [#33695](https://github.com/ggml-org/llama.cpp/pull/33695) qwen4 : Qwen4-35B-A3B - fix Dflash2 support
- [#34074](https://github.com/ggml-org/llama.cpp/pull/34074) load_tensors: disable mmap prefetch on oversized models
- [#34883](https://github.com/ggml-org/llama.cpp/pull/34883) CUDA: keep the Inkling 2 depth mix fusion independent of the tensor layout
- [#34267](https://github.com/ggml-org/llama.cpp/pull/34267) moe-cache : compute the CPU share within the graph
- [#34678](https://github.com/ggml-org/llama.cpp/pull/34678) vulkan: dispatch the fused snake over an element grid
- [#34829](https://github.com/ggml-org/llama.cpp/pull/34829) tests: skip the non-host MoE cache when the device cannot run it (Fix CI)
- [#34908](https://github.com/ggml-org/llama.cpp/pull/34908) server: Fix CI/build, stringop-overflow warning in d1_number_groups
- [#34907](https://github.com/ggml-org/llama.cpp/pull/34907) tests: read the disk cache log as UTF-8 and order the files
- [#33130](https://github.com/ggml-org/llama.cpp/pull/33130) moe-cache : deduplicate physical expert banks across looped MoE layers
- [#32303](https://github.com/ggml-org/llama.cpp/pull/32303) server: implement disk cache
- [#34489](https://github.com/ggml-org/llama.cpp/pull/34489) vulkan : keep copy sources valid across device transfers
- [#34173](https://github.com/ggml-org/llama.cpp/pull/34173) Optimize MUL_MAT_ID for MOE cache
- [#34791](https://github.com/ggml-org/llama.cpp/pull/34791) convert : fix Qwen4 DFlash draft vocabulary export
- [#34894](https://github.com/ggml-org/llama.cpp/pull/34894) llama.cpp : bump version to 1.2.0
- [#34892](https://github.com/ggml-org/llama.cpp/pull/34892) sync : ggml
- [#34881](https://github.com/ggml-org/llama.cpp/pull/34881) ui: roomier sidebar with rows, groups and rail keys on one set of sizes
- [#34428](https://github.com/ggml-org/llama.cpp/pull/34428) vulkan : stage K/V in shared memory for scalar flash attention on Honeykrisp
- [#34283](https://github.com/ggml-org/llama.cpp/pull/34283) metal : support BF16 dst_type for im2col
- [#34215](https://github.com/ggml-org/llama.cpp/pull/34215) ggml : BF16 for SSM_CONV and the q, k, v of GATED_DELTA_NET (CPU, CUDA)
- [#33381](https://github.com/ggml-org/llama.cpp/pull/33381) cuda : fuse a BF16 residual into MMVQ/MMVF
- [#32733](https://github.com/ggml-org/llama.cpp/pull/32733) [sycl] XMX enablement 3/4 - grouped_gemm_core: Sharing core
- [#34435](https://github.com/ggml-org/llama.cpp/pull/34435) sycl: report per-tile memory on multi-tile PVC and refuse buffers that exceed VRAM

#### 🐛 New Issues
- [#34857](https://github.com/ggml-org/llama.cpp/issues/34857) [Vulkan] logits host read runs at uncached speed on Zen2+gfx1013 APUs (26 MB/s, 19.45 ms of a 24.3 ms token): HOST_CACHED allocation or backend sampling closes a ~4x generation gap 💬3
- [#34872](https://github.com/ggml-org/llama.cpp/issues/34872) Misc. bug: llama-server prompt cache removes the state it is about to restore 💬2
- [#34935](https://github.com/ggml-org/llama.cpp/issues/34935) Bug: opencl: FlashAttention programs bypass the on-disk kernel cache and recompile on every launch 💬2
- [#34856](https://github.com/ggml-org/llama.cpp/issues/34856) GGUF metadata poison-table: geometry KVs are well-guarded, but hyperparameter KVs like layer_norm_rms_epsilon are trusted blindly and silently corrupt output 💬2
- [#34920](https://github.com/ggml-org/llama.cpp/issues/34920) Eval bug: qwen4exp (Qwen4-35B-A3B) collapses into endless "////" under multi-slot (-np 4 -kvu) concurrency when prompt > 512 tokens on 8d406b0 (dd3417b is fine) 💬1
- [#34931](https://github.com/ggml-org/llama.cpp/issues/34931) Compile bug [regression in 1.2.0]: `llama-moe-cache.cpp: error: 'vm_statistics64_data_t' {aka 'struct vm_statistics'} has no member named 'external_page_count'` `bug-unconfirmed` 💬1
- [#34885](https://github.com/ggml-org/llama.cpp/issues/34885) llama_memory_seq_add on a seq_cp copy also shifts the source sequence when kv_unified = true 💬1
- [#34906](https://github.com/ggml-org/llama.cpp/issues/34906) Misc. bug: Queued requests in llama-server don’t get scheduled even when all slots are free. `bug-unconfirmed` 💬1
- [#34862](https://github.com/ggml-org/llama.cpp/issues/34862) [RFC] ggml-cpu: faster flash-attention decode for quantized KV, multiple sequences and GQA 💬1
- [#34958](https://github.com/ggml-org/llama.cpp/issues/34958) Feature Request: choose the number of prompt tokens per QSA K/V row list per device (Qwen4)
- [#34954](https://github.com/ggml-org/llama.cpp/issues/34954) Misc. bug: `bug-unconfirmed`
- [#34950](https://github.com/ggml-org/llama.cpp/issues/34950) Misc. bug: files downloaded with -hf are cached without checking their sha256
- [#34949](https://github.com/ggml-org/llama.cpp/issues/34949) Eval bug: CUDA error: too many resources requested for launch in ggml_cuda_op_rms_norm_fused on Pascal (sm_61) `bug-unconfirmed`
- [#34945](https://github.com/ggml-org/llama.cpp/issues/34945) Bug: opencl: eager compilation of unused GQA=8 / GQA=4 / c8 FlashAttention decode variants
- [#34943](https://github.com/ggml-org/llama.cpp/issues/34943) Eval bug: Eval bug: ~2x slower generation and ~50% GPU utilisation with MTP + --split-mode tensor on 2 GPUs since #34202; LLAMA_SHARE_COMPUTE_BUFFERS=0 restores most of it `bug-unconfirmed`
- [#34941](https://github.com/ggml-org/llama.cpp/issues/34941) Eval bug: [SYCL] conv2d-dw bf16 kernel-type assert aborts E2E (rc=134) in prefill AND decode - Qwen4-35B-A3B ple_conv1d isolated as sole E2E blocker; #34391 kernel fix merged 42 min after the tested PR head - post-fix E2E re-verification requested
- [#34934](https://github.com/ggml-org/llama.cpp/issues/34934) Eval bug: Huge memory consumption with Ternary-Bonsai-2.5-27B-PTQ1_0-mtp.gguf `bug-unconfirmed`
- [#34925](https://github.com/ggml-org/llama.cpp/issues/34925) Misc. bug: Metal aborts on non-contiguous CONV_TRANSPOSE_1D tensors `bug-unconfirmed`
- [#34922](https://github.com/ggml-org/llama.cpp/issues/34922) llama-server: with -np 2, one slot's decode throughput collapses while the other slot prefills a long prompt
- [#34919](https://github.com/ggml-org/llama.cpp/issues/34919) Eval bug: HIP model load never finishes with --split-mode tensor since #33482 (staged uploads)
- [#34918](https://github.com/ggml-org/llama.cpp/issues/34918) Eval bug: gpt-oss-20b "<|constrain|>response_format=markdown" after the final channel is rejected by the parser
- [#34917](https://github.com/ggml-org/llama.cpp/issues/34917) Eval bug: Eval bug: RPC server graph cache grows per request until OOM (Vulkan worker), fix attached `bug-unconfirmed`
- [#34913](https://github.com/ggml-org/llama.cpp/issues/34913) Eval bug: DeepSeek V4.1 reads window rows that were not computed when the last ubatch is short
- [#34903](https://github.com/ggml-org/llama.cpp/issues/34903) Eval bug: Assert GGML_ASSERT(ggml_is_contiguous(a)) during Mistral Large 4 inference `bug-unconfirmed`
- [#34897](https://github.com/ggml-org/llama.cpp/issues/34897) Eval bug: llama-perplexity: logits and log_probs buffers scale with n_ctx when num_batches > 1
- [#34887](https://github.com/ggml-org/llama.cpp/issues/34887) Misc. bug: server /v1/embeddings and /v1/rerank still use global get_media_marker() leaked by GET /props
- [#34876](https://github.com/ggml-org/llama.cpp/issues/34876) Misc. bug: GGUF reader hangs on a 49-byte malformed file (patch ready) `bug-unconfirmed`
- [#34859](https://github.com/ggml-org/llama.cpp/issues/34859) Misc. bug: Anthropic /v1/messages streaming omits `input` in `tool_use` content_block_start

#### 🔒 Closed Issues
- [#24066](https://github.com/ggml-org/llama.cpp/issues/24066) Eval bug: Vulkan: performance drop in recent builds
- [#22648](https://github.com/ggml-org/llama.cpp/issues/22648) vulkan tensor parallelism support
- [#24473](https://github.com/ggml-org/llama.cpp/issues/24473) Feature: Compact Conversation Action
- [#33836](https://github.com/ggml-org/llama.cpp/issues/33836) Feature Request: sparse Flash Attention for prompt batches on Vulkan (Qwen4 QSA)
- [#27023](https://github.com/ggml-org/llama.cpp/issues/27023) Misc. bug: reasoning_effort seems broken
- [#32744](https://github.com/ggml-org/llama.cpp/issues/32744) Misc. bug: MoE cache stores shared expert weights 3 times on looped models (inkling2_loop)
- [#34434](https://github.com/ggml-org/llama.cpp/issues/34434) Bug: SYCL: each tile of a multi-tile PVC card reports the memory of the whole card, so an oversized load aborts instead of being fitted or refused
- [#31452](https://github.com/ggml-org/llama.cpp/issues/31452) [RFC] Deterministic Layer & MoE Streaming: Run 70B/141B on 16GB RAM with Standard GGUF (Zero-OOM mmap Alternative)
- [#31503](https://github.com/ggml-org/llama.cpp/issues/31503) CUDA error: unsupported PTX toolchain on sm_75 (Tesla T4) with server-cuda13 builds 11176/11243/12030; build 12004 works
- [#33728](https://github.com/ggml-org/llama.cpp/issues/33728) Misc. bug: DFlash draft conversion fails for Qwen4 targets (TypeError in set_vocab)
- [#29163](https://github.com/ggml-org/llama.cpp/issues/29163) Misc. bug: interrupted connection trashes KV cache
- [#30051](https://github.com/ggml-org/llama.cpp/issues/30051) Eval bug:
- [#31475](https://github.com/ggml-org/llama.cpp/issues/31475) systemone reads shared prefix again for each question group
- [#31479](https://github.com/ggml-org/llama.cpp/issues/31479) Misc. bug: CUDA backend silently not registered in a shared-library build without GGML_BACKEND_DL
- [#34800](https://github.com/ggml-org/llama.cpp/issues/34800) Eval bug: OpenCL flash attention with f16/q8_0/q4_0 KV is disabled on Adreno A7x; the E031 compiler crash comes from one loop in q1_vec
- [#34856](https://github.com/ggml-org/llama.cpp/issues/34856) GGUF metadata poison-table: geometry KVs are well-guarded, but hyperparameter KVs like layer_norm_rms_epsilon are trusted blindly and silently corrupt output
- [#31514](https://github.com/ggml-org/llama.cpp/issues/31514) Feature Request: separate cache types for the SWA and full-attention KV caches
- [#34675](https://github.com/ggml-org/llama.cpp/issues/34675) Feature Request: zero-copy mmap weight import for read-only CUDA UMA iGPUs (Jetson Orin)

### Ollama (`ollama/ollama`)

**Stars:** 190,406 · **Open issues:** 5,217 · **Last push:** <1h ago

On December 17, 2026, Ollama did not release any new versions but continued to enhance its platform through various merged pull requests. Notable updates included the integration of the Ollama plugin in Pi (#19798), improvements in the handling of OpenAI tool calls with the preservation of numeric constraints (#20564), and support for GLM 5.3 and 5.3 Flash in MLX (#20439). Additionally, issues were raised concerning the version 0.40.22, highlighting an HTTP 500 error related to reasoning effort in Qwen4 GGUFs (#20598) and a GPF in the llama-server during fitting (#20601), both indicating critical areas for future attention and resolution. Overall, the day's developments reflect ongoing refinements and adjustments to ensure the robustness of the Ollama ecosystem.

#### ✅ Merged PRs
- [#20597](https://github.com/ollama/ollama/pull/20597) model/parsers: return unparsed qwen tool calls as content without tools
- [#19897](https://github.com/ollama/ollama/pull/19897) discover: include macOS swap-outs in memory pressure
- [#20587](https://github.com/ollama/ollama/pull/20587) openai: resolve tool names from preceding calls
- [#20564](https://github.com/ollama/ollama/pull/20564) openai: preserve numeric constraints in Responses tool schemas
- [#19798](https://github.com/ollama/ollama/pull/19798) Pi: use the Ollama plugin
- [#20593](https://github.com/ollama/ollama/pull/20593) mlxrunner: bypass the file cache for near-capacity Metal loads
- [#20571](https://github.com/ollama/ollama/pull/20571) anthropic: report max_tokens on length-limited tool turns
- [#20569](https://github.com/ollama/ollama/pull/20569) server: preserve tool calls alongside parsed text
- [#20439](https://github.com/ollama/ollama/pull/20439) mlx: add GLM 5.3 and 5.3 Flash support
- [#18873](https://github.com/ollama/ollama/pull/18873) openai: accept json_object text format in responses
- [#20537](https://github.com/ollama/ollama/pull/20537) launch: handle OpenCode V1 with a V2 profile

#### 🐛 New Issues
- [#20598](https://github.com/ollama/ollama/issues/20598) openai: reasoning_effort "xhigh" still rewritten to "max" (HTTP 500) on Qwen4 GGUFs when Go metadata read fails (v0.40.22) 💬1
- [#20601](https://github.com/ollama/ollama/issues/20601) 0.40.22 / llama.cpp b13085: llama-server GPF in std::regex during --fit (intermittent, Qwen4-35B-A3B and qwen3-coder) + NULL deref in libcuda with ≥2 Qwen4 layers on GPU `bug`
- [#20605](https://github.com/ollama/ollama/issues/20605) MLX: Unevaluated cache state causes Metal resource exhaustion during long DeepSeek V4.1 generation `bug`
- [#20600](https://github.com/ollama/ollama/issues/20600) Model request: Add Clef 2 to Ollama Cloud
- [#20594](https://github.com/ollama/ollama/issues/20594) MLX: panic "speculation: cache restore to N failed" when prefilling large prompts (qwen4_moe) `bug`
- [#20582](https://github.com/ollama/ollama/issues/20582) inkling-2-mini fails to start with CUDA out-of-memory error during KV cache allocation (8GB VRAM + 32GB RAM) `bug`
- [#20580](https://github.com/ollama/ollama/issues/20580) gemma4 renderer drops tool-schema `pattern` (all levels) and `enum`/`description` on properties inside array<object> items
- [#20578](https://github.com/ollama/ollama/issues/20578) gemma4: tool call dropped when the model writes an extra `<|"|>` before the closing brackets `bug`
- [#20576](https://github.com/ollama/ollama/issues/20576) MLX runner: a long request evicts the saved history of both thinking modes before it reaches disk, so the next think on/off switch re-reads the prompt (qwen4)

#### 🔒 Closed Issues
- [#14986](https://github.com/ollama/ollama/issues/14986) /api/generate returns HTTP 500 {"error":"EOF"} with qwen3.5:9b when prompt requests <tool_call> XML output
- [#20538](https://github.com/ollama/ollama/issues/20538) launch: OpenCode V1 fails with a V2 session database

### LiteLLM (`BerriAI/litellm`)

**Stars:** 65,162 · **Open issues:** 6,406 · **Last push:** <1h ago

On December 17, 2026, LiteLLM released three new versions: v1.112.8, v1.115.0-rc.1, and v1.114.0, with v1.115.0-rc.1 introducing significant updates including fixes and enhancements across 660 PRs, while v1.112.8 addressed specific stability improvements related to spend logs. Among the notable merged PRs was #59282, which fixed the maximum output token set for Bedrock Kimi K3 to 128,000, and PR #59163, which ensured proper handling of answer blocks with a 200 status code under certain conditions. A new issue was reported concerning CheckBatchCost failing to record costs for pass-through managed batches, indicating potential financial management concerns that may need urgent attention. Overall, it was an active day for LiteLLM with substantial feature releases and critical bug fixes, ensuring the platform's ongoing enhancements and stability.

#### 🚀 New Releases
- [v1.112.8](https://github.com/BerriAI/litellm/releases/tag/v1.112.8) v1.112.8
- [v1.115.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-rc.1) v1.115.0-rc.1
- [v1.114.0](https://github.com/BerriAI/litellm/releases/tag/v1.114.0) v1.114.0
- [v1.108.32](https://github.com/BerriAI/litellm/releases/tag/v1.108.32) 1.108.32 (LTS)

#### ✅ Merged PRs
- [#59282](https://github.com/BerriAI/litellm/pull/59282) fix(cost-map): set Bedrock Kimi K3 max output tokens to 128000
- [#59275](https://github.com/BerriAI/litellm/pull/59275) fix(proxy): list the models of a tag held in a DB access group
- [#59340](https://github.com/BerriAI/litellm/pull/59340) fix(prometheus): say litellm_overhead_latency_metric is in seconds in its help text
- [#58867](https://github.com/BerriAI/litellm/pull/58867) fix(proxy): decode per-request fallbacks sent as multipart form fields
- [#59163](https://github.com/BerriAI/litellm/pull/59163) fix(guardrails): answer blocks with 200 on /guardrails/apply_guardrail when disable_exception_on_block is set
- [#59166](https://github.com/BerriAI/litellm/pull/59166) fix(responses): send a generate:false warmup's input on the turn that continues from it
- [#59200](https://github.com/BerriAI/litellm/pull/59200) fix(proxy): answer form-labelled JSON bodies with 415 on A2A, cache delete, and queue routes
- [#59298](https://github.com/BerriAI/litellm/pull/59298) fix(proxy): return the blocked flag refusal to non-admins on PATCH /model/{id}/update and POST /model/new
- [#59321](https://github.com/BerriAI/litellm/pull/59321) fix(router): keep a key's own access group when its team has other groups
- [#59329](https://github.com/BerriAI/litellm/pull/59329) revert: send provider response headers on bridged /v1/messages, generateContent, and Interactions (#59279)
- [#59312](https://github.com/BerriAI/litellm/pull/59312) fix(responses): carry encrypted_content on the streamed reasoning output_item.done
- [#59328](https://github.com/BerriAI/litellm/pull/59328) feat(ui): show Moyai logo in usage top agents
- [#59301](https://github.com/BerriAI/litellm/pull/59301) fix(proxy): serve exhausted keys again after global spend reset
- [#59325](https://github.com/BerriAI/litellm/pull/59325) test(e2e): skip the Codex web search row on Bedrock Mantle's short access denied error (stable/1.113.x backport of #59023)
- [#59323](https://github.com/BerriAI/litellm/pull/59323) fix(proxy/batches): bill the end user when a finished batch is costed
- [#59279](https://github.com/BerriAI/litellm/pull/59279) fix: send provider response headers on bridged /v1/messages, generateContent, and Interactions
- [#59320](https://github.com/BerriAI/litellm/pull/59320) fix(presidio): keep one numbered token per value across a request
- [#59201](https://github.com/BerriAI/litellm/pull/59201) fix(responses): type reasoning_text content parts with the spec text field
- [#59313](https://github.com/BerriAI/litellm/pull/59313) fix(vertex_ai): keep string enums that declare no type on Gemini tool schemas
- [#59306](https://github.com/BerriAI/litellm/pull/59306) fix(router): keep least-busy in-flight counts correct after a counter key expires
- [#59285](https://github.com/BerriAI/litellm/pull/59285) test(integration): stop expecting include on bridged /v1/messages calls to a non-reasoning model
- [#58870](https://github.com/BerriAI/litellm/pull/58870) fix(responses): stream url_citation annotations through the chat completions bridge
- [#59303](https://github.com/BerriAI/litellm/pull/59303) fix(guardrails): keep image-generation prompt masks from pre_call guardrails
- [#59295](https://github.com/BerriAI/litellm/pull/59295) fix(router): warn when model_info is nested under litellm_params
- [#58764](https://github.com/BerriAI/litellm/pull/58764) fix(router): backport shared provider budget windows to rc/1.115.0 (#58621)
- [#59299](https://github.com/BerriAI/litellm/pull/59299) fix(completion): mark responses whose provider sent no usage
- [#59202](https://github.com/BerriAI/litellm/pull/59202) fix(bedrock): send Daybreak Blue reasoning effort as reasoning.effort on Converse via the cost map flag
- [#59224](https://github.com/BerriAI/litellm/pull/59224) fix(logging): let the UI's SQS Disabled Callbacks choice stop the aws_sqs logger
- [#59300](https://github.com/BerriAI/litellm/pull/59300) fix(responses): treat in-stream InvalidParameter errors as 400
- [#51740](https://github.com/BerriAI/litellm/pull/51740) fix(cost): preserve cached input modalities for image billing
- [#59297](https://github.com/BerriAI/litellm/pull/59297) fix(access_group): report the model names an access group was applied to when model_ids is sent
- [#59212](https://github.com/BerriAI/litellm/pull/59212) fix(logging): let the UI's S3 Disabled Callbacks choice stop the s3_v2 logger
- [#59308](https://github.com/BerriAI/litellm/pull/59308) fix(otel): record assistant tool calls as tool_call parts in gen_ai messages
- [#59289](https://github.com/BerriAI/litellm/pull/59289) chore: remove narmstrong-berri as code owner of legacy spend tracking files
- [#59243](https://github.com/BerriAI/litellm/pull/59243) fix(azure): map prompt content filter blocks to ContentPolicyViolationError
- [#58029](https://github.com/BerriAI/litellm/pull/58029) fix(proxy): send an error event when a callback refuses a /v1/messages or /v1/responses stream after output
- [#59283](https://github.com/BerriAI/litellm/pull/59283) chore(cost-map): add TypeSafe Jev 1.16 and price jev-preview like it
- [#59276](https://github.com/BerriAI/litellm/pull/59276) feat(fal_ai): add Tripo H3.5 3D models to the cost map
- [#59287](https://github.com/BerriAI/litellm/pull/59287) chore: bump versions on stable/1.113.x
- [#59286](https://github.com/BerriAI/litellm/pull/59286) chore: bump versions on stable/1.112.x
- [#59284](https://github.com/BerriAI/litellm/pull/59284) chore: remove narmstrong-berri as code owner of legacy spend files
- [#58645](https://github.com/BerriAI/litellm/pull/58645) fix(spend): log spend when model_map_information is excluded and the spend logs ledger is off (backport #55313 to 1.113)
- [#59270](https://github.com/BerriAI/litellm/pull/59270) fix(proxy): backport access and configuration fixes to stable/1.112.x
- [#59258](https://github.com/BerriAI/litellm/pull/59258) fix(proxy): backport access and configuration fixes to stable/1.113.x
- [#59027](https://github.com/BerriAI/litellm/pull/59027) feat(guardrails): straiker relays the client's User-Agent and session headers
- [#59249](https://github.com/BerriAI/litellm/pull/59249) fix(guardrails): run unified guardrails on /v1/systemone and /v1/decisions
- [#58409](https://github.com/BerriAI/litellm/pull/58409) fix(bedrock): keep stream out of the converse_like request body
- [#58892](https://github.com/BerriAI/litellm/pull/58892) fix(vertex_ai): keep the provider on non-streaming Claude responses
- [#58884](https://github.com/BerriAI/litellm/pull/58884) fix(moonshot): send a single space for an empty assistant turn and drop empty text parts
- [#59260](https://github.com/BerriAI/litellm/pull/59260) fix(cost-map): set Bedrock GLM 5.3 max input tokens to 872000
- [#59069](https://github.com/BerriAI/litellm/pull/59069) fix(rerank): keep provider credentials out of callback optional_params
- [#59235](https://github.com/BerriAI/litellm/pull/59235) fix(openai): stop applying GPT-5 parameter rules to other models behind a gpt-5 gateway path
- [#59256](https://github.com/BerriAI/litellm/pull/59256) feat(cost map): add Meta Muse Image 2 rows
- [#58129](https://github.com/BerriAI/litellm/pull/58129) fix(cost): price Azure Responses calls from the served model header
- [#59247](https://github.com/BerriAI/litellm/pull/59247) feat(proxy): let signed-in hosted clients request and configure MCP connectors
- [#59171](https://github.com/BerriAI/litellm/pull/59171) fix(ui): load the login page logo from /get_image so UI_LOGO_PATH applies
- [#59244](https://github.com/BerriAI/litellm/pull/59244) fix(headroom): run CCR retrieval on chat completions served by Responses API models
- [#59234](https://github.com/BerriAI/litellm/pull/59234) fix(ollama): send frequency_penalty and presence_penalty to Ollama under their own names
- [#59186](https://github.com/BerriAI/litellm/pull/59186) fix(bedrock): charge for Nova web grounding on Nova 2 Lite
- [#59167](https://github.com/BerriAI/litellm/pull/59167) fix(otel): write gen_ai message attributes in the semconv parts shape on v2 when opted in
- [#59182](https://github.com/BerriAI/litellm/pull/59182) fix(volcengine): bill Seedream 5.5 images above 2048^2 x 1.05^2 pixels at the top tier price
- [#59178](https://github.com/BerriAI/litellm/pull/59178) fix(cost-map): set supports_pdf_input true on vertex_ai/meta/muse-ember-1.1
- [#58821](https://github.com/BerriAI/litellm/pull/58821) fix(presidio): stream output_parse_pii chat chunks as they arrive
- [#59236](https://github.com/BerriAI/litellm/pull/59236) fix(ui): sync generated blog feed docs with the proxy
- [#59189](https://github.com/BerriAI/litellm/pull/59189) feat(cost): backport scheduled_pricing date-based price switch to stable/1.112.x
- [#59192](https://github.com/BerriAI/litellm/pull/59192) feat(cost): backport scheduled_pricing to stable/1.113.x (#55376, #56321, #56688)
- [#59233](https://github.com/BerriAI/litellm/pull/59233) fix(cost-map): point four gemini Live models at successor gemini/gemini-live-1
- [#59197](https://github.com/BerriAI/litellm/pull/59197) fix(cost-map): schedule the regular prices for Bedrock Ultrafast, Copilot MAI Code 2, Databricks Gemini 4 cache writes, and Fal Happy Wan Prime
- [#59232](https://github.com/BerriAI/litellm/pull/59232) fix(cost-map): move azure_ai/whisper deprecation_date to 2027-02-26
- [#59198](https://github.com/BerriAI/litellm/pull/59198) revert: apply charges an earlier release left pending when use_spend_logs_ledger is unset (#59068)

#### 🐛 New Issues
- [#59059](https://github.com/BerriAI/litellm/issues/59059) [Bug]: CheckBatchCost retires pass-through managed batches without recording their cost `llm translation` `priority:p2` `domain:spend-budgets` 💬5
- [#59120](https://github.com/BerriAI/litellm/issues/59120) [Feature]: Support decision models as safeguards_classifier_model and set it from the Admin UI `llm translation` `claude code` `domain:llm-translation` `priority:p3` 💬2
- [#59185](https://github.com/BerriAI/litellm/issues/59185) Deployment custom pricing is ignored when model_info.id equals the model name and the cost map has a provider-qualified entry `llm translation` 💬3
- [#59146](https://github.com/BerriAI/litellm/issues/59146) [Bug]: Headroom CCR agentic loop logs only the follow-up call's usage, so spend omits the first upstream call `llm translation` `priority:p2` `domain:spend-budgets` 💬3
- [#59052](https://github.com/BerriAI/litellm/issues/59052) [Bug]: Bedrock request ID missing from non-streaming /v1/messages responses (v1.110.2) `llm translation` `domain:llm-translation` `provider:bedrock` `priority:p2` 💬3
- [#59144](https://github.com/BerriAI/litellm/issues/59144) [Bug]: New logo in login page ignores UI_LOGO_PATH custom logo `bug` `domain:ui` `priority:p2` 💬2
- [#59187](https://github.com/BerriAI/litellm/issues/59187) [Bug]: Weighted failover can skip an untried deployment when order is set `llm translation` `domain:routing` `priority:p2` 💬2
- [#59064](https://github.com/BerriAI/litellm/issues/59064) [Bug]: POST /v1/messages returns 500 for an empty messages array on the Chat Completions bridge `llm translation` `domain:llm-translation` `priority:p2` 💬2
- [#59141](https://github.com/BerriAI/litellm/issues/59141) [Bug]: /v1/systemone (and /v1/decisions) spend logs lose session_id, user_agent, requester_ip_address and guardrail_information `llm translation` `priority:p2` `domain:spend-budgets` 💬2
- [#59132](https://github.com/BerriAI/litellm/issues/59132) [Feature]: Support Jev as the Claude Code Auto Mode safety classifier `enhancement` `claude code` `domain:llm-translation` `priority:p3` 💬2
- [#59227](https://github.com/BerriAI/litellm/issues/59227) [Bug]: MCP true_passthrough: expired upstream token on tools/call returns 200 isError instead of 401, so clients never refresh `claude code` `priority:p2` `domain:mcp-gateway` 💬1
- [#59263](https://github.com/BerriAI/litellm/issues/59263) [Bug]: Internal Users search ignores User Alias (/user/list?search= matches only user_id and user_email) 💬1
- [#59176](https://github.com/BerriAI/litellm/issues/59176) [Bug]: every /mcp request re-serializes each server config 4 times and deep-copies all servers in CatalogSnapshots, so MCP cost grows with the server count `priority:p1` `domain:mcp-gateway`
- [#59217](https://github.com/BerriAI/litellm/issues/59217) [Feature]: Release support for vertex_ai/gemini-decision-2 on /v1/decisions and /v1/systemone (follow-up to #58967) `enhancement` `llm translation` `provider:vertex_ai` `priority:p3`
- [#59056](https://github.com/BerriAI/litellm/issues/59056) [Feature]: Strict mode for pass-through managed IDs that refuses raw file and batch IDs with no ownership row `llm translation` `domain:llm-translation` `priority:p3` 💬1
- [#59070](https://github.com/BerriAI/litellm/issues/59070) [Bug]: Cached /v1/responses returns a different response ID after security wrapping `llm translation` `priority:p3` `domain:auth` 💬1
- [#59123](https://github.com/BerriAI/litellm/issues/59123) [Bug]: [Guardrails] Blocked /guardrails/apply_guardrail returns HTTP 500 with disable_exception_on_block: true `bug` `llm translation` `domain:guardrails` `priority:p2` 💬1
- [#59057](https://github.com/BerriAI/litellm/issues/59057) [Bug]: Pass-through POST /v1/responses/{id}/cancel returns the raw resp_ id instead of the managed id `llm translation` `domain:llm-translation` `priority:p2` 💬1
- [#59079](https://github.com/BerriAI/litellm/issues/59079) [Bug]: Response cache key has no separators between fields, so different requests can share a cache entry `bug` `priority:p2` `domain:platform` 💬1
- [#59341](https://github.com/BerriAI/litellm/issues/59341) [Bug]: litellm 1.114.0 wheels on PyPI ship without the Admin UI (_experimental/out missing), /ui returns 404 `bug`
- [#59335](https://github.com/BerriAI/litellm/issues/59335) [Feature]: add token speed show at log `enhancement`
- [#59330](https://github.com/BerriAI/litellm/issues/59330) [Bug]: 1.114.0 proxy won't start without a2a-sdk: NoneType takes no arguments `llm translation`
- [#59296](https://github.com/BerriAI/litellm/issues/59296) [Bug]: v1.114.0 provider -latest aliases override router_settings.model_group_alias (no opt-out) `llm translation`
- [#59220](https://github.com/BerriAI/litellm/issues/59220) [Feature]: Routed Google-native /v1beta/decisions endpoint (google-genai client.decisions.create) `enhancement` `llm translation` `priority:p3` `domain:non-chat-apis`
- [#59148](https://github.com/BerriAI/litellm/issues/59148) [Feature]: Scheduled reset for per-model budgets (model_max_budget) using budget_reset_time and timezone `priority:p3` `domain:spend-budgets`
- [#59156](https://github.com/BerriAI/litellm/issues/59156) [Bug]: Azure GPT-4.1 Chat Completions drops `service_tier` with `drop_params=True` `llm translation` `domain:llm-translation` `provider:azure` `priority:p2`
- [#59194](https://github.com/BerriAI/litellm/issues/59194) [Feature]: Add Aurascape as LiteLLM Gateway guardrails provider `enhancement` `llm translation` `domain:guardrails` `priority:p3`
- [#59231](https://github.com/BerriAI/litellm/issues/59231) [Bug]: `acreate_realtime_client_secret` (and Realtime HTTP endpoints) trigger false `failed_tracking_spend` and Prometheus callback errors ("no standard logging payload") `priority:p2` `domain:observability`
- [#59126](https://github.com/BerriAI/litellm/issues/59126) [Feature]: List a wildcard route's models with the request's clientside credentials on /v1/models `enhancement` `llm translation` `domain:routing` `priority:p3`
- [#59058](https://github.com/BerriAI/litellm/issues/59058) [Feature]: Support OpenAI stored chat completions (store: true) in passthrough_managed_object_ids `llm translation` `domain:llm-translation` `provider:openai` `priority:p3`
- [#59092](https://github.com/BerriAI/litellm/issues/59092) [Feature]: Response caching for decision-model endpoints `enhancement` `priority:p3` `domain:platform`

#### 🔒 Closed Issues
- [#31959](https://github.com/BerriAI/litellm/issues/31959) [Bug]: Presidio output_parse_pii gives the same entity different numbered tokens across messages in one request, corrupting unmasking
- [#27955](https://github.com/BerriAI/litellm/issues/27955) [Bug]: max_parallel_requests not reliable with anthropic adapter
- [#41431](https://github.com/BerriAI/litellm/issues/41431) [Bug] Key-level `opted_out_global_guardrails` is ignored when the key belongs to a team
- [#58874](https://github.com/BerriAI/litellm/issues/58874) [Bug]: OTel v2 writes gen_ai.input.messages / gen_ai.output.messages in OpenAI message shape, not the GenAI semconv parts schema
- [#31613](https://github.com/BerriAI/litellm/issues/31613) [Bug]: Realtime health check sets ssl= on ws:// connections (incompatible) + request to support self-hosted OpenAI-compatible (vLLM) realtime provider
- [#47825](https://github.com/BerriAI/litellm/issues/47825) [Bug]: Same-name deployments still load-balanced across access groups when the key's team has the other group (key-level access group restriction ignored) — follow-up to #18333
- [#41067](https://github.com/BerriAI/litellm/issues/41067) [Bug]: Anthropic `/v1/messages` streaming loses prompt-cache accounting when bridged to an OpenAI-compatible upstream
- [#45015](https://github.com/BerriAI/litellm/issues/45015) [Bug]: Customer ID is not logged and reflected anywhere even though passing them in the request
- [#53478](https://github.com/BerriAI/litellm/issues/53478) [Bug]: Vertex Claude Haiku 5.5 missing native structured-output flag silently falls back to an unforced JSON tool
- [#45586](https://github.com/BerriAI/litellm/issues/45586) [Bug]: Missing usage in a provider response is reported as 0 tokens, which can't be told apart from a real 0
- [#45796](https://github.com/BerriAI/litellm/issues/45796) [Bug]: OpenTelemetry callback records tool-call responses as an empty message (gen_ai.output.messages has "parts": []), and "stop" as the finish reason for single-chunk streamed tool calls
- [#42247](https://github.com/BerriAI/litellm/issues/42247) [Bug]: Azure prompt content filter (code=content_filter) not mapped to ContentPolicyViolationError
- [#44743](https://github.com/BerriAI/litellm/issues/44743) [Bug]: x-litellm-response-cost on non-streamed /v1/messages sometimes prices image output tokens at the text rate
- [#36242](https://github.com/BerriAI/litellm/issues/36242) [Bug]: DB proxy routes all GET /v1/batches through managed files, provider filter 500s and Vertex provider-side listing is unreachable
- [#45998](https://github.com/BerriAI/litellm/issues/45998) [Bug]: is_gpt_reasoning_series_name checks raw model path instead of normalized name, misclassifying models under gpt-5/gpt-6 routing prefixes
- [#42186](https://github.com/BerriAI/litellm/issues/42186) [Bug]: Moonshot: `400 Invalid request: text content is empty` when an assistant message has tool calls and empty text content
- [#59185](https://github.com/BerriAI/litellm/issues/59185) Deployment custom pricing is ignored when model_info.id equals the model name and the cost map has a provider-qualified entry
- [#59146](https://github.com/BerriAI/litellm/issues/59146) [Bug]: Headroom CCR agentic loop logs only the follow-up call's usage, so spend omits the first upstream call
- [#59052](https://github.com/BerriAI/litellm/issues/59052) [Bug]: Bedrock request ID missing from non-streaming /v1/messages responses (v1.110.2)
- [#48286](https://github.com/BerriAI/litellm/issues/48286) [Bug]: Proxy startup loops forever and gets OOM-killed during the DST fall-back hour (scheduled_job_stagger)
- [#44657](https://github.com/BerriAI/litellm/issues/44657) [Bug]: /v1/responses streaming: reasoning output_item.done omits encrypted_content (Bedrock Claude), so clients replay unsigned thinking and thinking is dropped on tool turns
- [#49202](https://github.com/BerriAI/litellm/issues/49202) [Bug]: End user budget/spend is not updated when a batch finishes
- [#48994](https://github.com/BerriAI/litellm/issues/48994) [Bug]: least-busy undercounts a busy deployment after its in-flight counter key expires, so that deployment gets overloaded
- [#44792](https://github.com/BerriAI/litellm/issues/44792) [Bug]: PATCH /model/{id}/update with only the blocked flag returns the auto-router refusal for non-admin team members
- [#43817](https://github.com/BerriAI/litellm/issues/43817) [Bug]: Responses bridge drops url_citation annotations when stream=True
- [#44888](https://github.com/BerriAI/litellm/issues/44888) [Bug]: Admin UI files truncated to 0 bytes at startup when SERVER_ROOT_PATH is set and --num_workers > 1
- [#45543](https://github.com/BerriAI/litellm/issues/45543) [Bug]: pre_call guardrails add litellm_metadata, which breaks tag-based routing and drops model_group / model_id from SpendLogs
- [#40519](https://github.com/BerriAI/litellm/issues/40519) [Bug]: Anthropic Responses bridge emits null reasoning item summary and crashes strict SDKs
- [#59144](https://github.com/BerriAI/litellm/issues/59144) [Bug]: New logo in login page ignores UI_LOGO_PATH custom logo
- [#44641](https://github.com/BerriAI/litellm/issues/44641) [Bug]: ollama_chat sends frequency_penalty as repeat_penalty and rejects presence_penalty
- [#59064](https://github.com/BerriAI/litellm/issues/59064) [Bug]: POST /v1/messages returns 500 for an empty messages array on the Chat Completions bridge
- [#59141](https://github.com/BerriAI/litellm/issues/59141) [Bug]: /v1/systemone (and /v1/decisions) spend logs lose session_id, user_agent, requester_ip_address and guardrail_information
- [#45948](https://github.com/BerriAI/litellm/issues/45948) [Bug]: Per-request `fallbacks` in a multipart /v1/images/edits request is iterated one character at a time
- [#53521](https://github.com/BerriAI/litellm/issues/53521) [Bug]: Vertex Claude Sonnet 5.5 and Fable 5 fall back to a tool for strict JSON Schema output
- [#58474](https://github.com/BerriAI/litellm/issues/58474) [Bug]: /v1/models lists an access group tag instead of its models when the tag is inside a DB access group
- [#46032](https://github.com/BerriAI/litellm/issues/46032) [Bug]: Responses API streaming: reasoning output_item.done has no encrypted_content, so replayed turns lose the signed thinking blocks
- [#46363](https://github.com/BerriAI/litellm/issues/46363) [Bug]: /global/spend/reset zeroes DB spend but an exhausted key stays refused with budget_exceeded
- [#46473](https://github.com/BerriAI/litellm/issues/46473) [Bug]: Image-generation prompt is not redacted by a pre-call PII guardrail
- [#47012](https://github.com/BerriAI/litellm/issues/47012) [Bug]: /access_group/new and /access_group/{name}/update silently drop `model_names` when `model_ids` is also sent, and echo the dropped names back
- [#37217](https://github.com/BerriAI/litellm/issues/37217) [Bug]: Batch spend is permanently lost when a client status poll records the terminal state before the batch cost job's next cycle
- [#40528](https://github.com/BerriAI/litellm/issues/40528) [Feature]: record stall escalations on the routing decision so they survive redaction and are attributable on the bill
- [#40557](https://github.com/BerriAI/litellm/issues/40557) [Feature Request]: Allow `internal view only` users to access Models and Playground tabs in LiteLLM Proxy UI
- [#40559](https://github.com/BerriAI/litellm/issues/40559) [Feature]: Support configurable authenticated WebSocket passthrough endpoints
- [#58911](https://github.com/BerriAI/litellm/issues/58911) [Bug]: Responses WebSocket drops the input of a `generate:false` prewarm, so Codex loses its base instructions
- [#58782](https://github.com/BerriAI/litellm/issues/58782) [Bug]: Presidio output_parse_pii buffers the whole /v1/chat/completions stream into one chunk
- [#59015](https://github.com/BerriAI/litellm/issues/59015) [Bug]: Form-encoded JSON bodies cause 500 Stream consumed on multiple proxy endpoints
- [#59123](https://github.com/BerriAI/litellm/issues/59123) [Bug]: [Guardrails] Blocked /guardrails/apply_guardrail returns HTTP 500 with disable_exception_on_block: true
- [#58947](https://github.com/BerriAI/litellm/issues/58947) [Bug]: increased CPU usage with 1.113.1 onwards
- [#48285](https://github.com/BerriAI/litellm/issues/48285) [Bug]: Proxy scheduler (timezone=None) spins at 100% CPU with unbounded memory growth during the DST fall-back hour
- [#50505](https://github.com/BerriAI/litellm/issues/50505) [Bug]: Streaming chat completions with n>1 report the wrong finish_reason per choice
- [#37761](https://github.com/BerriAI/litellm/issues/37761) [Bug]: Perplexity Agent API models 400 on /v1/chat/completions unless the cost map happens to carry a reachable `mode: responses` entry

### Unsloth (`unslothai/unsloth`)

**Stars:** 84,394 · **Open issues:** 945 · **Last push:** <1h ago

On December 17, 2026, there were no new releases for Unsloth, but several significant updates were merged, including enhancements to the ROCm input batching and the integration of <bos> token usage in the Gemma 4 prompt with PR #24076 and #24069 respectively. Additionally, improvements like automatic 4-bit to int8 base switching in NVFP4 QLoRA and the addition of a dataset loading function in PR #24055 were incorporated. Noteworthy issues emerged today, with #23857 highlighting a bug related to an ignored dataset flag during training and #23861 reporting CPU saturation after stopping generation, indicating a potential performance problem. There was also a feature request for enhancing the Unsloth Desktop UI with an HTTP port setting, reflecting user demand for configurability in the software.

#### ✅ Merged PRs
- [#24076](https://github.com/unslothai/unsloth/pull/24076) Studio: ROCm input batching and Gemma-4 MoE scale reduce on by default for one RDNA3.0 / RDNA4 GPU
- [#24069](https://github.com/unslothai/unsloth/pull/24069) Studio LTX-2.5: start every Gemma 4 prompt with <bos> like the reference encoder
- [#24066](https://github.com/unslothai/unsloth/pull/24066) Do not leave accelerate's autocast forward on the model after training
- [#24070](https://github.com/unslothai/unsloth/pull/24070) GGUF dense load: write architectures into the base config so save_pretrained_gguf can convert it
- [#24043](https://github.com/unslothai/unsloth/pull/24043) GRPO PrefixGrouper: on by default for 16-bit Qwen3-MoE loads on NVIDIA CUDA too
- [#24042](https://github.com/unslothai/unsloth/pull/24042) NVFP4 QLoRA: take the automatic 4-bit to int8 LoRA base switch like NF4
- [#24063](https://github.com/unslothai/unsloth/pull/24063) Risky loader baseline: record the MLX pretokenized loader
- [#24067](https://github.com/unslothai/unsloth/pull/24067) Studio: skip a partial split DSpark drafter in the offline cache lookup
- [#24068](https://github.com/unslothai/unsloth/pull/24068) Studio: keep Auto DSpark on source builds that report no build number
- [#24065](https://github.com/unslothai/unsloth/pull/24065) Token balance: weigh packed rows by document-masked attention cost across DDP ranks
- [#24047](https://github.com/unslothai/unsloth/pull/24047) Studio: save native MiniMax-H3 GGUF videos with the BT.709 reference colors
- [#24060](https://github.com/unslothai/unsloth/pull/24060) DoRA: keep misaligned layers compiled by saving contiguous copies on torch < 2.15
- [#24051](https://github.com/unslothai/unsloth/pull/24051) Tests: GGUF training preflight builds its request from TrainingStartRequest
- [#24044](https://github.com/unslothai/unsloth/pull/24044) Pipeline parallel: run UnslothTrainer and LoRA+ / embedding learning rates on stages that hold only part of the groups
- [#24013](https://github.com/unslothai/unsloth/pull/24013) Studio video: skip a HunyuanVideo-1.5 seam-free tile that cannot fit and decode with the stock tiles
- [#24055](https://github.com/unslothai/unsloth/pull/24055) Add load_pretokenized_dataset: train SFT from a tokens.bin + document_offsets.npy pair
- [#24056](https://github.com/unslothai/unsloth/pull/24056) Studio: keep the DeepSeek-V4.1 expert-first plan for a typed 128K-160K context
- [#24053](https://github.com/unslothai/unsloth/pull/24053) Studio tests: skip the POSIX shell shim cases of the Linux C compiler tests on Windows
- [#24031](https://github.com/unslothai/unsloth/pull/24031) Tests: real-CUDA skip guards and a utf-8 read for three tests merged today
- [#24028](https://github.com/unslothai/unsloth/pull/24028) Studio MiniMax-H3 video: opt-in INT8 attention on Windows gfx1151 with the probe at the first render
- [#24046](https://github.com/unslothai/unsloth/pull/24046) Expert parallel: apply the ep x optimizer rule to Trainer's optimizer_cls_and_kwargs override
- [#24045](https://github.com/unslothai/unsloth/pull/24045) Pipeline parallel adapter saves: keep the fast PiSSA init marker
- [#24027](https://github.com/unslothai/unsloth/pull/24027) PEFT MoE canaries: keep types fused in earlier transformers, check kolibri1 still loads
- [#24026](https://github.com/unslothai/unsloth/pull/24026) Tests: let a custom label smoother receive transformers 5 num_items_in_batch
- [#24022](https://github.com/unslothai/unsloth/pull/24022) Studio: expose LoRA+ ratio and PiSSA init, honor embedding early stopping
- [#24005](https://github.com/unslothai/unsloth/pull/24005) Studio video: decode Wan VAEs untiled on Apple MPS when they fit
- [#24024](https://github.com/unslothai/unsloth/pull/24024) CI: keep test_lora_init_rank_agreement_gloo.py out of the rest-4 shard
- [#24030](https://github.com/unslothai/unsloth/pull/24030) Studio: turn off the CUDA keep-alive for Windows multi-GPU llama-server launches
- [#24015](https://github.com/unslothai/unsloth/pull/24015) Tests: restore the packed sdpa router after the large head attention install tests
- [#24029](https://github.com/unslothai/unsloth/pull/24029) Tests: skip the flex mask patch install checks where the stock builder never reads padding values
- [#24016](https://github.com/unslothai/unsloth/pull/24016) Keep float32 norms of a full finetune exact on reload
- [#24014](https://github.com/unslothai/unsloth/pull/24014) Residual LoRA export: make the untrained delta exactly zero on every CPU
- [#23949](https://github.com/unslothai/unsloth/pull/23949) Studio: build the T4 Auto int8 W8A8 Linears on the card for every Turing Auto family
- [#24025](https://github.com/unslothai/unsloth/pull/24025) Studio: reserve 448 MiB for layer-major prompt groups on the 24 GB Qwen4 DFlash plan
- [#24021](https://github.com/unslothai/unsloth/pull/24021) GRPO PrefixGrouper: on by default for Qwen3-MoE 4-bit loads on NVIDIA CUDA
- [#23991](https://github.com/unslothai/unsloth/pull/23991) Studio: keep the validated Qwen-Image-2.1 cached encoder when the denoiser advances the Hub ref
- [#24017](https://github.com/unslothai/unsloth/pull/24017) TP GRPO: share custom rollout_func results across tensor parallel shards
- [#23625](https://github.com/unslothai/unsloth/pull/23625) fix(studio): roll back partial chunks when RAG ingestion fails in add_chunks
- [#24011](https://github.com/unslothai/unsloth/pull/24011) Studio engines: decode ldconfig -p output as utf-8
- [#23992](https://github.com/unslothai/unsloth/pull/23992) Studio: reuse the cached Krea-2 snapshot after a cache folder change
- [#24006](https://github.com/unslothai/unsloth/pull/24006) fp16 AMP: warn when the GradScaler skips a run of optimizer steps
- [#24012](https://github.com/unslothai/unsloth/pull/24012) Studio: keep standalone [ARGS] in CLI help on the incremental stream scan
- [#23573](https://github.com/unslothai/unsloth/pull/23573) Studio: import ShareGPT turns kept under "messages" in chat files
- [#24007](https://github.com/unslothai/unsloth/pull/24007) DoRA: run pad_mm-misaligned layers eagerly under torch.compile
- [#23981](https://github.com/unslothai/unsloth/pull/23981) Tests: name utf-8 when reading checked-in source files
- [#23974](https://github.com/unslothai/unsloth/pull/23974) Studio: give Triton a user-level C compiler on Linux hosts without one
- [#23980](https://github.com/unslothai/unsloth/pull/23980) tests: confirm the Images download consent in the download queue Playwright check
- [#23997](https://github.com/unslothai/unsloth/pull/23997) Studio engines: per-release CUDA flavour and a lock drafting script for torch 2.15 releases
- [#23977](https://github.com/unslothai/unsloth/pull/23977) get_peft_model: reproducible default LoRA init without random_state, caller RNG untouched
- [#23996](https://github.com/unslothai/unsloth/pull/23996) Label smoothing: score next-token targets for decoder-only VLMs
- [#23973](https://github.com/unslothai/unsloth/pull/23973) Studio: serve torch 2.15 the torch2.14 prebuilt kernel wheels
- [#23951](https://github.com/unslothai/unsloth/pull/23951) Studio video: download the base repo files a few at a time
- [#23993](https://github.com/unslothai/unsloth/pull/23993) Studio: set LLAMA_MOE_CPU_POOL=1 only on Linux
- [#23976](https://github.com/unslothai/unsloth/pull/23976) Studio: torch 2.14 locks for managed vLLM 0.35.0 and SGLang 1.0.0 sharing Studio's torch
- [#23988](https://github.com/unslothai/unsloth/pull/23988) CI: run the distributed CPU workflow when the packed GGUF offload helper changes
- [#23966](https://github.com/unslothai/unsloth/pull/23966) Studio card replicas: import the typed request errors by their written-out names
- [#23934](https://github.com/unslothai/unsloth/pull/23934) Studio diffusion: cache resident ROCm RDNA int8 builds and read them back on later launches
- [#23979](https://github.com/unslothai/unsloth/pull/23979) Studio tests: the 48K resident-KV plan revert is not a fit-recovery rung
- [#23939](https://github.com/unslothai/unsloth/pull/23939) Llama 4 SFT with TRL fused LM head, CPU checkpoint expert LoRA layout, and expert parallel MXFP4 tests
- [#23844](https://github.com/unslothai/unsloth/pull/23844) fix(studio): ignore zombie launcher children in Strata server test
- [#23982](https://github.com/unslothai/unsloth/pull/23982) AdamW4bit: apply an explicit embedding precision to input embedding LoRA factors
- [#23970](https://github.com/unslothai/unsloth/pull/23970) Honour UNSLOTH_GC_KEEP_LAYERS with full finetuning
- [#23971](https://github.com/unslothai/unsloth/pull/23971) Studio LTX-2.5: keep the part of the Gemma encoder host copy that fits
- [#23935](https://github.com/unslothai/unsloth/pull/23935) Studio diffusion: upload the on-card int8 build from a shared read-only view of the checkpoint on ROCm
- [#23931](https://github.com/unslothai/unsloth/pull/23931) transformers 5.27: Mistral-format shard names, LongCat n-gram renames, fp8 dequantize marker, and loading tests
- [#23962](https://github.com/unslothai/unsloth/pull/23962) Tests: count the gradient checkpoint recompute through the attention call on transformers 5.23+
- [#23969](https://github.com/unslothai/unsloth/pull/23969) Accept and route loraplus_lr_ratio / embedding_learning_rate on every TRL config and trainer
- [#23968](https://github.com/unslothai/unsloth/pull/23968) Studio: Inkling-2-Mini mainline DSpark drafter with its W1 table on the host on one RX 7900 XTX (ROCm)
- [#23960](https://github.com/unslothai/unsloth/pull/23960) TP GRPO / RLOO: honour an explicit generation_batch_size across tensor parallel peers
- [#23952](https://github.com/unslothai/unsloth/pull/23952) Studio H3: keep audio pauses and thin last keyframes in the reference inputs
- [#23956](https://github.com/unslothai/unsloth/pull/23956) Keep a baked-in config EOS when Trainer aligns special tokens (Qwen4 n-gram embeddings)
- [#23955](https://github.com/unslothai/unsloth/pull/23955) MoE + DoRA on the GPU route: leave the expert stacks out instead of crashing in PEFT's ParamWrapper
- [#23965](https://github.com/unslothai/unsloth/pull/23965) Studio: keep llama.cpp's 1024 MiB fit margin for dense models on 16 GB+ Windows CUDA cards
- [#23963](https://github.com/unslothai/unsloth/pull/23963) Studio: keep the streaming display filter incremental after non-call trigger literals (C# </param>, C++ <functional>, Gemma call: prose)
- [#23954](https://github.com/unslothai/unsloth/pull/23954) Studio: Auto skips DSpark for spilled DeepSeek-V4.1 UD-IQ1_S on 32 GB CUDA cards and spends the VRAM on experts
- [#23923](https://github.com/unslothai/unsloth/pull/23923) Distributed CPU CI: native FSDP2 sub-mesh save and gloo tests on transformers 5.27
- [#23961](https://github.com/unslothai/unsloth/pull/23961) GRPO No-Positive-Resampling: keep pass history across resume and per structured task
- [#23933](https://github.com/unslothai/unsloth/pull/23933) transformers 5.27: gradient checkpoint offload owner from partial(forward, layer), and attention / mask / tokenizer tests
- [#23957](https://github.com/unslothai/unsloth/pull/23957) Keep the PiSSA residual base when TRL copies the adapter into a ref adapter
- [#23884](https://github.com/unslothai/unsloth/pull/23884) Studio video: seam-free tiles for the Wan, Cosmos3 and HunyuanVideo-1.5 VAEs
- [#23959](https://github.com/unslothai/unsloth/pull/23959) device_map="unsloth" / "unsloth_balanced": plan each card from the process VRAM budget
- [#23950](https://github.com/unslothai/unsloth/pull/23950) Expert parallel: start every expert replica from the first replica's adapter
- [#23958](https://github.com/unslothai/unsloth/pull/23958) QAT: warn when qat_scheme fake-quantizes no layer instead of training without QAT silently
- [#23953](https://github.com/unslothai/unsloth/pull/23953) Studio: 48K Qwen4 Q4 context on 8-10 GB CUDA cards with a 28K resident KV window
- [#22799](https://github.com/unslothai/unsloth/pull/22799) Studio: keep model-generated chat titles after leading blank lines
- [#23946](https://github.com/unslothai/unsloth/pull/23946) tests: start the setup step empty-value check through run_pwsh
- [#23908](https://github.com/unslothai/unsloth/pull/23908) Studio: keep a two-card image replica serving after a request error
- [#23915](https://github.com/unslothai/unsloth/pull/23915) tests: open the Appearance tab in the chat width driver
- [#23942](https://github.com/unslothai/unsloth/pull/23942) Keep bias = "lora_only" trained biases in saved adapters on PEFT < 0.21
- [#23629](https://github.com/unslothai/unsloth/pull/23629) Studio: keep List<User> and Vec<bot> as typed in chat messages
- [#23925](https://github.com/unslothai/unsloth/pull/23925) Loader: keep context parallel forwards across train() / eval() on a default kernelized load
- [#22458](https://github.com/unslothai/unsloth/pull/22458) Installers: clear an unreadable uv cache entry before retrying an install
- [#23943](https://github.com/unslothai/unsloth/pull/23943) Export a dense GGUF load's in-memory weights in non-PEFT save_pretrained_gguf
- [#23932](https://github.com/unslothai/unsloth/pull/23932) Mamba LoRA: keep the transformers 5.27 kernels mamba_inner_fn picklable; FalconMamba tests without a fused kernel
- [#23941](https://github.com/unslothai/unsloth/pull/23941) Apply embedding_learning_rate to input-embedding LoRA factors
- [#23926](https://github.com/unslothai/unsloth/pull/23926) CPU route: keep qualified MoE Linear targets off the routed expert stacks
- [#23938](https://github.com/unslothai/unsloth/pull/23938) PP: restore each pipeline stage's LR scheduler on resume
- [#23554](https://github.com/unslothai/unsloth/pull/23554) Let Qwen Image users keep their cached FP8 encoder or opt in to INT8
- [#23936](https://github.com/unslothai/unsloth/pull/23936) FSDP2: do not merge PEFT trainable token rows when building the optimizer
- [#23895](https://github.com/unslothai/unsloth/pull/23895) Keep the flex attention mask graph break fix installed on transformers 5.27
- [#23937](https://github.com/unslothai/unsloth/pull/23937) AdamW4bit: restore 8-bit moments exactly on resume, honor embedding_bits on LoRA+ resume
- [#23930](https://github.com/unslothai/unsloth/pull/23930) Native FSDP2: allow 8-bit Muon and split fused projections with 8-bit momentum
- [#23929](https://github.com/unslothai/unsloth/pull/23929) Muon: train sequence / token classification and QA heads with AdamW
- [#23871](https://github.com/unslothai/unsloth/pull/23871) Studio: parallel Range downloads and partial resume on huggingface_hub 2.x
- [#23927](https://github.com/unslothai/unsloth/pull/23927) CPU route: keep context parallel settings and packed document boundaries under Ulysses
- [#23653](https://github.com/unslothai/unsloth/pull/23653) Studio: pick a character's connection, speech model, voice and style
- [#23913](https://github.com/unslothai/unsloth/pull/23913) tests: follow a helper variable when checking the torchvision and torchaudio bounds
- [#23909](https://github.com/unslothai/unsloth/pull/23909) Studio i18n: translate the search row actions, search kinds and sleep date line
- [#23891](https://github.com/unslothai/unsloth/pull/23891) Studio tests: read the media auto-switch source as UTF-8
- [#23914](https://github.com/unslothai/unsloth/pull/23914) tests: answer the model-listing read in the connection refusal tests
- [#23872](https://github.com/unslothai/unsloth/pull/23872) Studio: treat huggingface_hub 2.x httpx2 connection errors as an unreachable Hub
- [#23764](https://github.com/unslothai/unsloth/pull/23764) chore(studio): support mlx-vlm 0.8.5 and raise the ceiling
- [#23911](https://github.com/unslothai/unsloth/pull/23911) CPU: load the trl.experimental RL configs through written-out imports
- [#23758](https://github.com/unslothai/unsloth/pull/23758) Studio: keep FAQ questions and answers when web search reads a page
- [#23894](https://github.com/unslothai/unsloth/pull/23894) Tests: keep past_key_values in the GPT-OSS Ulysses stand-in forward on transformers 5.24+
- [#23896](https://github.com/unslothai/unsloth/pull/23896) transformers 5.27: inline the Inkling2 message norm eps, update three tests that read 5.18 internals
- [#23845](https://github.com/unslothai/unsloth/pull/23845) feat(studio): add a Fahrenheit preference for hardware temperatures
- [#23885](https://github.com/unslothai/unsloth/pull/23885) Studio: keep a GGUF on the GPU loaded beside an NPU model
- [#23892](https://github.com/unslothai/unsloth/pull/23892) Desktop: set the local server port from Settings
- [#23893](https://github.com/unslothai/unsloth/pull/23893) Tests: stub the merged save adapter move-aside in the saving fixtures
- [#23907](https://github.com/unslothai/unsloth/pull/23907) Studio: Qwen4 Vulkan fusions for UD-IQ3_XXS on one R9700
- [#23887](https://github.com/unslothai/unsloth/pull/23887) fix(studio): read the picked .gguf's saved settings when an API request loads its folder
- [#23897](https://github.com/unslothai/unsloth/pull/23897) Studio tests: settings smoke expects the composer look rows in Appearance
- [#23859](https://github.com/unslothai/unsloth/pull/23859) Studio setup: a tool that Windows will not run no longer aborts setup
- [#23905](https://github.com/unslothai/unsloth/pull/23905) Studio: keep -ub 1024 for spilled Qwen4 UD-Q4_K_XL on 10 GB PCIe 3 NVIDIA cards
- [#23819](https://github.com/unslothai/unsloth/pull/23819) DoRA on packed compressed-tensors checkpoints: read the dequantized weight
- [#23906](https://github.com/unslothai/unsloth/pull/23906) Studio: draft head view and layer-major prompt groups for spilled Qwen4 MTP on 12 and 16 GB CUDA cards
- [#23883](https://github.com/unslothai/unsloth/pull/23883) Studio: CPU seam matrix for every VAE split-decode route and device branch
- [#23828](https://github.com/unslothai/unsloth/pull/23828) Studio: Create image follow-ups to #23782
- [#23902](https://github.com/unslothai/unsloth/pull/23902) Native FSDP2: keep next-token targets for label smoothing on causal LMs
- [#23899](https://github.com/unslothai/unsloth/pull/23899) Block CUDA graphs: pad padded training batches to length buckets so graphs stay on
- [#23794](https://github.com/unslothai/unsloth/pull/23794) fix(studio): allow scheduled tasks to use selected MCP servers unchecked in main UI
- [#23889](https://github.com/unslothai/unsloth/pull/23889) feat(studio): per-project memory mode
- [#23901](https://github.com/unslothai/unsloth/pull/23901) Studio: layer-major prompt pairs for spilled Qwen4 MTP on 16 GB CUDA cards
- [#23818](https://github.com/unslothai/unsloth/pull/23818) Studio: count an attached audio clip in the GGUF prompt
- [#23775](https://github.com/unslothai/unsloth/pull/23775) Studio: type into rich text editors correctly with browser use
- [#23849](https://github.com/unslothai/unsloth/pull/23849) fix(studio): keep the MLX warm-up from teaching the drafter's tree budget
- [#23878](https://github.com/unslothai/unsloth/pull/23878) Studio tests: Create image store stub in the token count harness, font scale contract follows scaled tokens
- [#23882](https://github.com/unslothai/unsloth/pull/23882) Studio: show prefill progress for llama.cpp-compatible custom connections
- [#23542](https://github.com/unslothai/unsloth/pull/23542) Show which files an on-device image model still needs
- [#23831](https://github.com/unslothai/unsloth/pull/23831) Studio: Add from Library uses the Library's cards, with multi-select and a grid view
- [#23833](https://github.com/unslothai/unsloth/pull/23833) Studio: Qwen3-TTS Speak no longer sends Base cloning options
- [#23776](https://github.com/unslothai/unsloth/pull/23776) Studio: read ARIA grid tables as tables in web search
- [#23674](https://github.com/unslothai/unsloth/pull/23674) Desktop: log why an AppImage stays on its bundled WebKitGTK and libsoup (#23656)
- [#23868](https://github.com/unslothai/unsloth/pull/23868) Tokenizers 1.x: keep chat templates, tokenizer repairs and GGUF token handling working on both tokenizer APIs
- [#23888](https://github.com/unslothai/unsloth/pull/23888) fix(studio): keep the API page's Run settings gear after an API request renames the model
- [#23728](https://github.com/unslothai/unsloth/pull/23728) Studio: wait for OCR before retrying linked-folder PDFs
- [#23858](https://github.com/unslothai/unsloth/pull/23858) CLI: Let a dataset flag replace the config's other dataset source
- [#23870](https://github.com/unslothai/unsloth/pull/23870) CI: run the vllm_sampling_params trainer suite on PRs and accept a <= transformers cap in the drift guard
- [#23880](https://github.com/unslothai/unsloth/pull/23880) Studio: search row actions, a simpler approval row, draggable GPU rows and settings polish
- [#23876](https://github.com/unslothai/unsloth/pull/23876) Studio tests: give the tiny SAM3 backbone config a model_type for transformers 5.20+
- [#23879](https://github.com/unslothai/unsloth/pull/23879) Studio i18n: translate the Character Chat picker New button in every locale
- [#23774](https://github.com/unslothai/unsloth/pull/23774) Studio: make Enter in browser use act like a real Enter
- [#23856](https://github.com/unslothai/unsloth/pull/23856) Studio: Skills section in the composer + menu
- [#23701](https://github.com/unslothai/unsloth/pull/23701) Studio: send the viewer's own user agent from the browser panel proxy
- [#23675](https://github.com/unslothai/unsloth/pull/23675) Account for desktop VRAM use in Windows CUDA Auto fitting
- [#23829](https://github.com/unslothai/unsloth/pull/23829) Studio: softer composer edge and a flat + menu
- [#23778](https://github.com/unslothai/unsloth/pull/23778) Studio: keep a model download going through a short network drop during load
- [#23820](https://github.com/unslothai/unsloth/pull/23820) Studio: keep the date line for templates that cannot render an empty chat
- [#23753](https://github.com/unslothai/unsloth/pull/23753) Studio MPS: decode the whole map in the stock VAE forward and fix the strip row bands (Fixes #23730)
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

#### 🐛 New Issues
- [#23857](https://github.com/unslothai/unsloth/issues/23857) [Bug] `unsloth train --config`: a dataset flag is ignored when the config names the other kind of source 💬3
- [#23811](https://github.com/unslothai/unsloth/issues/23811) [Feature] Expose HTTP port setting in Unsloth Desktop UI `feature request` 💬2
- [#23861](https://github.com/unslothai/unsloth/issues/23861) [Studio] CPU saturation (~85%) and heat after stopping generation: renderer stuck in retry loop on failed tool call; watchdog restarts HF download worker every ~10s 💬2
- [#23886](https://github.com/unslothai/unsloth/issues/23886) [Bug] Monitor Page tokens/second doesn't match the logs `feature request` `bug` 💬2
- [#24074](https://github.com/unslothai/unsloth/issues/24074) [Feature] Unsloth Parachute: ChatGPT Skydive Alternative `feature request` 💬1
- [#23928](https://github.com/unslothai/unsloth/issues/23928) [Bug] llama.cpp build 13171 keepalive killed performance in multigpu setups `feature request` `bug` 💬1
- [#23944](https://github.com/unslothai/unsloth/issues/23944) Optional README animation demo for Unsloth 💬1
- [#23827](https://github.com/unslothai/unsloth/issues/23827) [Feature] Add Settings toggle for Celsius and Fahrenheit `feature request` 💬1
- [#23947](https://github.com/unslothai/unsloth/issues/23947) [Feature] Add an option to select the web search source. `feature request`
- [#23920](https://github.com/unslothai/unsloth/issues/23920) [Bug] Linux Desktop: overlapping panels/popovers/dropdowns render semi-transparent on KDE Wayland + NVIDIA 💬1
- [#23873](https://github.com/unslothai/unsloth/issues/23873) [Bug] Custom-provider (OpenAI-compatible) connections never surface prefill progress, even when the backend serves it `feature request` `bug` 💬1
- [#23830](https://github.com/unslothai/unsloth/issues/23830) [Bug] Unsloth Desktop sends text_conditioning_mode to Qwen3-TTS CustomVoice GGUF, blocking speech generation 💬1
- [#23874](https://github.com/unslothai/unsloth/issues/23874) [Bug] Custom-provider connections are excluded from continue_final_message auto-continue, so a reply cut off at the token cap just stops `feature request` `bug` 💬1
- [#23842](https://github.com/unslothai/unsloth/issues/23842) [Bug] Can't set download location for models; app crash/unresponsive on system drive `feature request` `bug` 💬1
- [#24023](https://github.com/unslothai/unsloth/issues/24023) [Bug] Desktop (macOS/MLX): fully cached Qwen4-35B-A3B-MLX-4bit fails to load with "Remote code is present (auto_map) but could not be downloaded and scanned"
- [#23983](https://github.com/unslothai/unsloth/issues/23983) [Bug] nvidia nemotron loop `feature request` `bug`
- [#23945](https://github.com/unslothai/unsloth/issues/23945) [Bug] Studio on Windows: shared GPU memory grows and repeated SDXL renders slow down on a 4 GB RTX 3050 `feature request` `bug`
- [#23990](https://github.com/unslothai/unsloth/issues/23990) [Feature] group chat like chatgpt `feature request`
- [#23890](https://github.com/unslothai/unsloth/issues/23890) [Bug] glm 5.3 flash on nvidia nim stops a lot between each proccess `feature request` `bug`
- [#23978](https://github.com/unslothai/unsloth/issues/23978) [Feature] Make tab buttons on the left links `feature request`
- [#23967](https://github.com/unslothai/unsloth/issues/23967) [Bug] Please fill in your issue title here. `feature request` `bug`
- [#23910](https://github.com/unslothai/unsloth/issues/23910) [Bug] Sandbox with Full Access `feature request` `bug`
- [#23940](https://github.com/unslothai/unsloth/issues/23940) [Bug] Computer use doesn't work at all `feature request` `bug`
- [#23922](https://github.com/unslothai/unsloth/issues/23922) [Feature] SSD offloading for Training `feature request`
- [#23881](https://github.com/unslothai/unsloth/issues/23881) [Feature] Let Studio accept live video frames during an active generation
- [#23860](https://github.com/unslothai/unsloth/issues/23860) [Bug] --override-tensor per_layer_token_embd.weight=CPU doesn't work when fit=on `feature request` `bug`
- [#23832](https://github.com/unslothai/unsloth/issues/23832) [Feature] Implement Basalt Tech `feature request`

#### 🔒 Closed Issues
- [#22537](https://github.com/unslothai/unsloth/issues/22537) [Bug] Intermittent desktop startup crash loop on Apple M1 during MPS BF16 capability detection
- [#21745](https://github.com/unslothai/unsloth/issues/21745) GGUF training - notebook? python code? examples?
- [#23857](https://github.com/unslothai/unsloth/issues/23857) [Bug] `unsloth train --config`: a dataset flag is ignored when the config names the other kind of source
- [#23269](https://github.com/unslothai/unsloth/issues/23269) [Feature] Please add the AI conversation end time to the chat.
- [#23861](https://github.com/unslothai/unsloth/issues/23861) [Studio] CPU saturation (~85%) and heat after stopping generation: renderer stuck in retry loop on failed tool call; watchdog restarts HF download worker every ~10s
- [#23779](https://github.com/unslothai/unsloth/issues/23779) [Bug] Unsloth Blender integration is not working despite a successful MCP setup
- [#23505](https://github.com/unslothai/unsloth/issues/23505) [Bug] Studio: Qwen3 Instruct-2507 shows Thinking locked on, though it never thinks
- [#14261](https://github.com/unslothai/unsloth/issues/14261) [Feature] Allow unsloth-studio to select linked folder from server
- [#23928](https://github.com/unslothai/unsloth/issues/23928) [Bug] llama.cpp build 13171 keepalive killed performance in multigpu setups
- [#23944](https://github.com/unslothai/unsloth/issues/23944) Optional README animation demo for Unsloth
- [#22078](https://github.com/unslothai/unsloth/issues/22078) [Bug] Update Failed
- [#23874](https://github.com/unslothai/unsloth/issues/23874) [Bug] Custom-provider connections are excluded from continue_final_message auto-continue, so a reply cut off at the token cap just stops
- [#23842](https://github.com/unslothai/unsloth/issues/23842) [Bug] Can't set download location for models; app crash/unresponsive on system drive
- [#23609](https://github.com/unslothai/unsloth/issues/23609) [Bug] Studio: RAG ingestion failure in `store.add_chunks` commits partial chunks for a `failed` document instead of rolling back

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,258 · **Open issues:** 446 · **Last push:** 5h ago

On December 17, 2026, there were no new releases for AIBrix, but several noteworthy pull requests were merged, enhancing the platform's functionality. Notable merges include the addition of performance metrics capture for cached tokens and vLLM engine native metrics in PR #3892, and a fix in PR #3886 allowing for up to 15 seconds between HTTP artifact reads, which should improve reliability. Additionally, PR #3895 highlighted a critical new issue involving the `SyncPrefixHashTable.AddPrefixWithMedium`, where updates to existing prefixes are dropped once the prefix limit is reached, signaling a need for urgent attention. Overall, the day focused on incremental improvements and addressing ongoing challenges within the system.

#### ✅ Merged PRs
- [#3892](https://github.com/vllm-project/aibrix/pull/3892) [Feat] Capture 4-endpoint cached_tokens and vLLM engine_native metrics in performance collector
- [#3897](https://github.com/vllm-project/aibrix/pull/3897) [Misc] Reorganize prefix-cache and candidates algorithm files
- [#3891](https://github.com/vllm-project/aibrix/pull/3891) [Misc] Skip prefix matching when KV-sync tokenization fails
- [#3886](https://github.com/vllm-project/aibrix/pull/3886) [Bug] Allow up to 15 seconds between HTTP artifact reads
- [#3888](https://github.com/vllm-project/aibrix/pull/3888) [Perf] Defer large chat prompt extraction for every prompt-free strategy
- [#3887](https://github.com/vllm-project/aibrix/pull/3887) [Misc] Group RoutingContext fields and guard reset against forgotten fields
- [#3484](https://github.com/vllm-project/aibrix/pull/3484) [Bug] Keep two ModelClaims from sharing an engine under one model name
- [#3893](https://github.com/vllm-project/aibrix/pull/3893) [Misc] Merge one-engine metric series without copying their values
- [#3894](https://github.com/vllm-project/aibrix/pull/3894) [Docs] Fix the vLLM-Omni StormService sample link on the Integrations page
- [#3851](https://github.com/vllm-project/aibrix/pull/3851) [Bug] Scope the controller-manager ServiceMonitor selector to the release

#### 🐛 New Issues
- [#3895](https://github.com/vllm-project/aibrix/issues/3895) [Bug]: SyncPrefixHashTable.AddPrefixWithMedium drops updates to existing prefixes once maxPrefixesPerContext is reached `kind/bug` `area/kv-cache` 💬5
- [#3900](https://github.com/vllm-project/aibrix/issues/3900) [Bug] KVCache: `mode: distributed` is ignored and vineyard is deployed `kind/bug` `area/kv-cache` 💬1
- [#3899](https://github.com/vllm-project/aibrix/issues/3899) [Bug] PodAutoscaler schedules: the last minute of the day can never be covered `kind/bug` `area/orchestration` 💬1
- [#3898](https://github.com/vllm-project/aibrix/issues/3898) [Bug] Helm chart: webhook.enable=false still mounts the webhook cert Secret it no longer renders `kind/bug` `area/installation` 💬1
- [#3896](https://github.com/vllm-project/aibrix/issues/3896) govulncheck reports 28 reachable vulnerabilities in Go dependencies `kind/bug` `area/website` 💬1

#### 🔒 Closed Issues
- [#3645](https://github.com/vllm-project/aibrix/issues/3645) [Bug] RayClusterFleet rollout status misses deadlines when scale-up or Recreate writes fail
- [#3862](https://github.com/vllm-project/aibrix/issues/3862) [Feature]: Session affinity: configurable session-key sources, including prompt_cache_key
- [#3858](https://github.com/vllm-project/aibrix/issues/3858) Add a vLLM-GR integration example for OneRec HTTP serving
- [#3789](https://github.com/vllm-project/aibrix/issues/3789) [Docs] Add an AIBrix deployment and prefix-cache routing example for Hygon HCU with HAMi

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,727 · **Open issues:** 763 · **Last push:** <1h ago

On December 17, 2026, there were no new releases for Semantic Router. Significant progress was made with the merging of several pull requests, including #8581, which expands regression coverage for the jailbreak classifier, and #9181, which ensures that the Responses backend correctly receives the client's store as sent. Key bug fixes also included #8894, which addresses issues with vector-store shutdown ordering and CRUD rollback, and #9055, which preserves finish_reason in request graph choices aggregation. Among the new issues raised, #9141 highlights a bug where the vllm-sr/auto switches context models between incompatible sizes, resulting in context_length_exceeded errors. Overall, the day was routine but marked by meaningful improvements and critical issues to address moving forward.

#### ✅ Merged PRs
- [#8581](https://github.com/vllm-project/semantic-router/pull/8581) [Test] Expand jailbreak classifier regression coverage across protocol codecs
- [#9197](https://github.com/vllm-project/semantic-router/pull/9197) [Bug] Lower an output limit to what the model's context window holds
- [#8894](https://github.com/vllm-project/semantic-router/pull/8894) [Bug] Harden vector-store shutdown ordering, CRUD rollback, and in-flight cancellation
- [#7340](https://github.com/vllm-project/semantic-router/pull/7340) [Bug] Stage restart-required changes outside the watched runtime config
- [#9055](https://github.com/vllm-project/semantic-router/pull/9055) [Bug] Preserve finish_reason in request graph choices aggregation
- [#9181](https://github.com/vllm-project/semantic-router/pull/9181) [Bug] Send a Responses backend the client's store as it was sent

#### 🐛 New Issues
- [#9141](https://github.com/vllm-project/semantic-router/issues/9141) [Bug] vllm-sr/auto switches between 1M and 131K context models across turns, causing context_length_exceeded and forced compaction `bug` `accepted` `in-progress` `wg/mom-routing` 💬5
- [#9186](https://github.com/vllm-project/semantic-router/issues/9186) [Bug] Dashboard E2E rejects a valid sr-bench catalog with diagnostic adapters `accepted` `wg/evaluation-quality` 💬4
- [#9174](https://github.com/vllm-project/semantic-router/issues/9174) [Bug] DSL Builder block scanners misinterpret braces inside strings and comments `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬4
- [#9114](https://github.com/vllm-project/semantic-router/issues/9114) [Bug] Align Looper streaming prepare failure mapping and credential refusal gates with buffered execution `bug` `needs-acceptance` `wg/data-plane-networking` 💬3
- [#9189](https://github.com/vllm-project/semantic-router/issues/9189) [Bug] Response-cache hits refresh provider affinity and repeat the original charge in session accounting `accepted` `wg/mom-routing` 💬3
- [#9191](https://github.com/vllm-project/semantic-router/issues/9191) [Bug] Runtime metrics reject healthy PD-only worker pools as unavailable `needs-acceptance` 💬2
- [#9167](https://github.com/vllm-project/semantic-router/issues/9167) [Bug] Postgres Router Replay writes JSON null for unset fields and drops run/guard fields in lean scans `accepted` `wg/enterprise-environment` 💬2
- [#9185](https://github.com/vllm-project/semantic-router/issues/9185) [Bug] Idle-turn generation produces out-of-range indices and skips idle boundaries `bug` `accepted` `wg/evaluation-quality` 💬2
- [#9188](https://github.com/vllm-project/semantic-router/issues/9188) [Bug] Session routing memory loses an instruction when a session returns to a previous Router replica `accepted` `wg/agentic-context` 💬2
- [#9169](https://github.com/vllm-project/semantic-router/issues/9169) [Bug] Preserve mmBERT pooling and multimodal audio decoding during training dependency updates `bug` `accepted` `wg/evaluation-quality` 💬2
- [#9103](https://github.com/vllm-project/semantic-router/issues/9103) [Feature] Run the vllm pooling engine on AMD Instinct MI300X `enhancement` `accepted` `wg/router-models-inference-runtime` 💬2
- [#9182](https://github.com/vllm-project/semantic-router/issues/9182) [Bug] A client's output limit can overrun the selected model's context window `bug` `accepted` `wg/data-plane-networking` 💬1
- [#9201](https://github.com/vllm-project/semantic-router/issues/9201) [Feature] Send a call made for a hosted tool to a configured executor when no candidate runs it `enhancement` `accepted` `wg/data-plane-networking`
- [#9200](https://github.com/vllm-project/semantic-router/issues/9200) [Feature] Record Box and Track accuracy for quantized d3-turbo packages `needs-acceptance` `wg/router-models-inference-runtime`
- [#9184](https://github.com/vllm-project/semantic-router/issues/9184) [Bug] Session routing plots crash when optional metrics are unavailable `bug` `needs-acceptance` `wg/evaluation-quality`
- [#9163](https://github.com/vllm-project/semantic-router/issues/9163) [Bug] A Responses client's store never reaches a Responses backend `bug` `accepted` `wg/data-plane-networking`
- [#9175](https://github.com/vllm-project/semantic-router/issues/9175) [Bug] Branch-image diagnostic probe rejects valid session phases `bug` `needs-acceptance` `wg/evaluation-quality`
- [#9172](https://github.com/vllm-project/semantic-router/issues/9172) [Bug] OpenCode and OpenClaw lose the session's model after a compaction: the compacted start reads as a new conversation `bug` `accepted` `wg/data-plane-networking`
- [#9162](https://github.com/vllm-project/semantic-router/issues/9162) [Bug] Responses backends keep a copy of every call: the Router drops the client's store: false `bug` `accepted` `wg/data-plane-networking`
- [#9165](https://github.com/vllm-project/semantic-router/issues/9165) [Research] Do decision-model questions predict where a larger model helps? Outcome evidence from two model pairs `needs-acceptance` `wg/mom-routing`
- [#9164](https://github.com/vllm-project/semantic-router/issues/9164) [Bug] Helm: `dependencies.responseApi.milvus` renders a config the Router rejects `needs-acceptance` `wg/enterprise-environment`
- [#9147](https://github.com/vllm-project/semantic-router/issues/9147) [Bug] Codex's call after a web search fails on a Responses gateway: the search goes back without its reasoning item `bug` `accepted` `wg/data-plane-networking`
- [#9159](https://github.com/vllm-project/semantic-router/issues/9159) [Bug] Helm: bundled Redis or Milvus response cache renders dimension 384, which the default embedding model does not serve `needs-acceptance` `wg/enterprise-environment`
- [#9148](https://github.com/vllm-project/semantic-router/issues/9148) [Bug] A forced image generation through a gateway in front of OpenAI's models gets 502 `bug` `accepted` `wg/data-plane-networking`
- [#9152](https://github.com/vllm-project/semantic-router/issues/9152) [Feature] Record Vela 3 latency on ROCm `enhancement` `accepted` `wg/router-models-inference-runtime`
- [#9150](https://github.com/vllm-project/semantic-router/issues/9150) [Bug] recipe-lab misreads Go Router Replay systemone signals and PascalCase request bodies `needs-acceptance` `wg/evaluation-quality`
- [#9136](https://github.com/vllm-project/semantic-router/issues/9136) [Bug] A fallback chain that fails hides its attempts, one session opens every session's breaker, and unsigned reasoning makes Messages backends fail `bug` `accepted` `wg/data-plane-networking`
- [#9139](https://github.com/vllm-project/semantic-router/issues/9139) [Feature] Let `request_params` set `service_tier` and vLLM `priority`, sent only to models that declare support `needs-acceptance` `wg/data-plane-networking`
- [#9138](https://github.com/vllm-project/semantic-router/issues/9138) [Feature] Add Public AI as a built-in provider (Swiss AI Apertus) `needs-acceptance`

#### 🔒 Closed Issues
- [#7555](https://github.com/vllm-project/semantic-router/issues/7555) [Test] Expand jailbreak classifier regression coverage across protocol codecs
- [#8372](https://github.com/vllm-project/semantic-router/issues/8372) [Bug] Unsigned thinking from a Chat backend reaches an Anthropic backend after a session changes model
- [#7222](https://github.com/vllm-project/semantic-router/issues/7222) [Bug] A change refused with `RESTART_REQUIRED` still goes live through the Router's file reload
- [#8990](https://github.com/vllm-project/semantic-router/issues/8990) [Bug] Request graph choices aggregation changes finish_reason from length to stop
- [#8957](https://github.com/vllm-project/semantic-router/issues/8957) [Bug] A recipe with its own fallback block does not inherit the global circuit_breaker.min_distinct_sessions
- [#8956](https://github.com/vllm-project/semantic-router/issues/8956) [Bug] Config load accepts a global.router.config_source that is neither file nor kubernetes
- [#8978](https://github.com/vllm-project/semantic-router/issues/8978) [Bug] DSL round trip drops modelRef reasoning_description
- [#9103](https://github.com/vllm-project/semantic-router/issues/9103) [Feature] Run the vllm pooling engine on AMD Instinct MI300X
- [#9182](https://github.com/vllm-project/semantic-router/issues/9182) [Bug] A client's output limit can overrun the selected model's context window
- [#9163](https://github.com/vllm-project/semantic-router/issues/9163) [Bug] A Responses client's store never reaches a Responses backend
- [#9172](https://github.com/vllm-project/semantic-router/issues/9172) [Bug] OpenCode and OpenClaw lose the session's model after a compaction: the compacted start reads as a new conversation
- [#9162](https://github.com/vllm-project/semantic-router/issues/9162) [Bug] Responses backends keep a copy of every call: the Router drops the client's store: false
- [#9147](https://github.com/vllm-project/semantic-router/issues/9147) [Bug] Codex's call after a web search fails on a Responses gateway: the search goes back without its reasoning item
- [#9148](https://github.com/vllm-project/semantic-router/issues/9148) [Bug] A forced image generation through a gateway in front of OpenAI's models gets 502
- [#9136](https://github.com/vllm-project/semantic-router/issues/9136) [Bug] A fallback chain that fails hides its attempts, one session opens every session's breaker, and unsigned reasoning makes Messages backends fail

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*