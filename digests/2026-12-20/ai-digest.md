# 📡 AI Ecosystem Digest — 2026-12-20

> Generated 2026-12-20 01:42 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 159,783 | 26 | 2 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 139,214 | 3 | 42 | 14 | 0 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,100 | 1 | 0 | 0 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,597 | 4 | 6 | 0 | 0 |
| [OpenCode](https://github.com/anomalyco/opencode) | 234,550 | 32 | 23 | 7 | 1 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,484 | 18 | 24 | 1 | 4 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,475 | 194 | 134 | 224 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 274,608 | 24 | 2 | 0 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,161 | 38 | 7 | 18 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,028 | 35 | 12 | 42 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 139,900 | 23 | 20 | 41 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 190,776 | 2 | 3 | 3 | 1 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,348 | 13 | 13 | 23 | 1 |
| [Unsloth](https://github.com/unslothai/unsloth) | 84,723 | 24 | 11 | 77 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,262 | 7 | 19 | 4 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,790 | 14 | 16 | 9 | 0 |

---

## ✨ Highlights

- **OpenCode** released [v2.6.5](https://github.com/anomalyco/opencode/releases/tag/v2.6.5).
- **Qwen Code** released multiple updates including [sdk-typescript-v0.1.58](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.58) and [v0.30.8](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.8).
- **Ollama** released [v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25).
- **OpenAI Codex** merged [PR #69499](https://github.com/openai/codex/pull/69499) to preserve the execution environment when reporting patch changes.
- **OpenCode** saw significant user engagement with a new issue on [UI stutters in macOS 2.6.5 fullscreen](https://github.com/anomalyco/opencode/issues/73663) receiving 10 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 159,783 · **Open issues:** 12,634 · **Last push:** 3h ago

On December 20, 2026, there were no new releases or merged pull requests for Claude Code. The platform did receive several new issues, the most notable being issue #118867, which requests that a new chat message should not terminate a running command, and that cancellations should specify their causes. Additionally, issue #118882 highlights a problem where Claude acts autonomously, exceeding requests and blocking unattended work until manually approved. Other issues include feature requests for improving user experience, such as keeping the Claude mascot visible while typing and allowing the customization of voice mode triggers. Overall, it was a day of routine maintenance with a focus on addressing user feedback and feature enhancements.

#### 🐛 New Issues
- [#118867](https://github.com/anthropics/claude-code/issues/118867) Feature request: a new chat message never kills a running command; cancellations always name their cause `enhancement` `area:tools` `area:desktop` 💬5
- [#118759](https://github.com/anthropics/claude-code/issues/118759) HI, I BOUGHT THE ULTRA 2 WEEKS AGO AND I DIDNT GET EVEN ONE RESET OR EVENT NOW.… `bug` `area:cost` 💬3
- [#118881](https://github.com/anthropics/claude-code/issues/118881) [FEATURE] Quick write: any key as the dictation trigger, with a press-to-toggle mode `invalid` 💬2
- [#118879](https://github.com/anthropics/claude-code/issues/118879) Fable 5.2 in Claude Code 2.1.353: 8 h session, 82 calls / 41.6M cached tokens re-read, no deliverable (model self-report at the user's request) `bug` `area:cost` `area:model` `platform:wsl` 💬2
- [#118873](https://github.com/anthropics/claude-code/issues/118873) [FEATURE] Add an option to keep the Claude mascot visible in VS Code while typing/processing `enhancement` `platform:vscode` `area:vscode` 💬2
- [#118890](https://github.com/anthropics/claude-code/issues/118890) Add a way to turn off the "are you sure?" prompt when closing a terminal 💬1
- [#118884](https://github.com/anthropics/claude-code/issues/118884) Voice mode: no way to disable the 'thinking' chime (accessibility) `enhancement` `platform:windows` `area:a11y` `area:desktop` 💬1
- [#118882](https://github.com/anthropics/claude-code/issues/118882) Auto mode: Claude acts without an order and exceeds the request; the only fix is manual approval, which blocks unattended work 💬1
- [#118880](https://github.com/anthropics/claude-code/issues/118880) Web billing blocked due to stale mobile_subscription_billing_retry state on Free plan `invalid` 💬1
- [#118739](https://github.com/anthropics/claude-code/issues/118739) [BUG] claude -p stream-json: message-level prompt cache stops hitting since 2.1.349 (healthy in 2.1.348) `bug` `has repro` `platform:windows` `area:cost` 💬1
- [#118875](https://github.com/anthropics/claude-code/issues/118875) Bug report: Claude Code agent silently skipped part of its recurring instructio… `bug` `area:model` `area:desktop` 💬1
- [#118871](https://github.com/anthropics/claude-code/issues/118871) Artifact comments: the comment box can't be moved while typing, so it covers what the comment is about `invalid` 💬1
- [#118889](https://github.com/anthropics/claude-code/issues/118889) Projects (beta): when the coordinator starts a device thread on its own project-chat post `bug`
- [#118887](https://github.com/anthropics/claude-code/issues/118887) [BUG] Agents invent git author emails and @-mentions that resolve to real, unrelated GitHub accounts `bug` `platform:macos` `platform:linux` `area:model`
- [#118888](https://github.com/anthropics/claude-code/issues/118888) [Bug] Voice mode unavailable on specific account while working on another account `bug` `platform:macos` `area:auth`
- [#118886](https://github.com/anthropics/claude-code/issues/118886) [FEATURE] Quick write: any key as the dictation trigger, with a press-to-toggle mode `enhancement` `platform:windows` `area:desktop`
- [#118885](https://github.com/anthropics/claude-code/issues/118885) `/voice call` returns "Unknown mode" on one Pro account but works on another (same binary, same plan) `question` `area:auth` `platform:wsl`
- [#118883](https://github.com/anthropics/claude-code/issues/118883) [BUG] Remote Control: auto-generated title replaces a user-set session name in the mobile app, and renaming on the desktop does not restore it `bug` `platform:macos` `area:desktop`
- [#118878](https://github.com/anthropics/claude-code/issues/118878) would be good if the side panel could still work for hte sessions in projects. … `enhancement` `area:ui`
- [#118877](https://github.com/anthropics/claude-code/issues/118877) [BUG] Remote Control: archiving a session leaves an unusable extra entry under "~" that must be archived again `bug` `has repro` `platform:macos`
- [#118876](https://github.com/anthropics/claude-code/issues/118876) [FEATURE] VS Code new look: let prose be narrower than code blocks `enhancement` `platform:vscode` `area:vscode`
- [#118874](https://github.com/anthropics/claude-code/issues/118874) Read tool: does a repeat read of an unchanged file return full content again? `question` `area:tools`
- [#118872](https://github.com/anthropics/claude-code/issues/118872) waarom zijn er 2 projecten INVESTING na terugzetten naar klassiek `question`
- [#118870](https://github.com/anthropics/claude-code/issues/118870) [FEATURE] Allow /ship and /steward from a remote control session `enhancement` `area:cli`
- [#118869](https://github.com/anthropics/claude-code/issues/118869) Bug Report: Unclear Request to Rewrite App for Private Use `bug` `platform:linux` `area:model`
- [#118868](https://github.com/anthropics/claude-code/issues/118868) [BUG] 5-hour exceeded bug, never-ending loops of the same error after waiting for next opportunity `bug` `platform:macos` `area:cost` `regression`

#### 🔒 Closed Issues
- [#118881](https://github.com/anthropics/claude-code/issues/118881) [FEATURE] Quick write: any key as the dictation trigger, with a press-to-toggle mode
- [#118871](https://github.com/anthropics/claude-code/issues/118871) Artifact comments: the comment box can't be moved while typing, so it covers what the comment is about

### OpenAI Codex (`openai/codex`)

**Stars:** 139,214 · **Open issues:** 30,597 · **Last push:** <1h ago

On December 20, 2026, there were no new releases for OpenAI Codex; however, several significant pull requests were merged, enhancing various functionalities. Notable changes include the preservation of execution environments when reporting patch changes in PR #69499, the implementation of bounded parallel plugin downloads during reconciliation in PR #69303, and improvements to the TUI, such as keeping the working row visible during message streaming (PR #69471). Additionally, the TUI now independently gates usage warnings, as seen in PR #69322. In terms of emerging issues, users reported concerns with the Skydive feature failing to launch due to UIAccess errors (#69338) and a surprising reset of usage limits leading to accelerated consumption rates (#69500).

#### ✅ Merged PRs
- [#69499](https://github.com/openai/codex/pull/69499) Preserve the execution environment when reporting patch changes
- [#69475](https://github.com/openai/codex/pull/69475) Reuse eligible thread connections for full MCP server status requests
- [#69471](https://github.com/openai/codex/pull/69471) Keep the TUI working row visible while assistant messages stream
- [#69322](https://github.com/openai/codex/pull/69322) Gate member usage and usage limit warnings independently in the TUI
- [#69320](https://github.com/openai/codex/pull/69320) Skip redundant dynamic tool catalog writes to thread history
- [#69318](https://github.com/openai/codex/pull/69318) Reveal earlier messages when scrolling to the top of the TUI transcript
- [#69316](https://github.com/openai/codex/pull/69316) Match V2 collaboration tool guidance to code mode availability
- [#69310](https://github.com/openai/codex/pull/69310) Refresh the model catalog on per-model ETag mismatches
- [#69303](https://github.com/openai/codex/pull/69303) Allow bounded parallel plugin downloads during reconciliation
- [#69301](https://github.com/openai/codex/pull/69301) Encapsulate the lifecycle of turn environments
- [#69298](https://github.com/openai/codex/pull/69298) Keep abandoned blank sessions out of the TUI agents overview
- [#69297](https://github.com/openai/codex/pull/69297) Bound remote metadata lookups during executor and MCP discovery
- [#69289](https://github.com/openai/codex/pull/69289) Truncate executed tool call arguments in a single pass
- [#69288](https://github.com/openai/codex/pull/69288) Skip unnecessary catalog lookups in `codex plugin list --json`

#### 🐛 New Issues
- [#69338](https://github.com/openai/codex/issues/69338) [Skydive] Launch fails with “Skydive did not receive UIAccess” before setup opens `bug` `windows-os` `app` `computer-use` 💬6
- [#69491](https://github.com/openai/codex/issues/69491) [Windows] Skydive repeatedly shows “Couldn’t load saved tasks” on relaunch with a local SQLite database and sync-related hard links `bug` `windows-os` `app` `computer-use` 💬3
- [#69500](https://github.com/openai/codex/issues/69500) Codex Applied an Unexpected Usage Reset Then Drains Usage at 8X faster than before `bug` `rate-limits` `app` 💬2

#### 🔒 Closed Issues
- [#25667](https://github.com/openai/codex/issues/25667) [Bug] macOS app leaves code_sign_clone directories after quit (~965MB per launch)
- [#27716](https://github.com/openai/codex/issues/27716) Closed side chats cannot be reopened, making side-chat history effectively unrecoverable
- [#23314](https://github.com/openai/codex/issues/23314) Codex App in-app browser should support multiple visible tabs
- [#34752](https://github.com/openai/codex/issues/34752) Make side chats recoverable after deletion or closure
- [#34303](https://github.com/openai/codex/issues/34303) 🩹 Auto-scroll follows generated text instead of keeping the beginning of the response visible
- [#22001](https://github.com/openai/codex/issues/22001) Codex Desktop macOS: side chat receives turns but is not persisted, then Fork fails with no rollout found
- [#37004](https://github.com/openai/codex/issues/37004) Keyboard navigation shortcuts work only in the Priority section of the new activity view
- [#30053](https://github.com/openai/codex/issues/30053) macOS Codex Desktop leaks ~1.3GB code_sign_clone cache on every app launch
- [#36728](https://github.com/openai/codex/issues/36728) Codex app doesn't render latex in markdown viewer
- [#26293](https://github.com/openai/codex/issues/26293) SkyComputerUseClient processes spawned for turn-ended events remain alive as PPID=1 orphans
- [#30584](https://github.com/openai/codex/issues/30584) Codex Desktop Windows: project rows show tiny native scrollbar buttons in sidebar
- [#29774](https://github.com/openai/codex/issues/29774) CODE FOR LINUX
- [#58236](https://github.com/openai/codex/issues/58236) [macOS][IAB] Preserved tab fails across turns with browser.user is unavailable on 26.1027.30824
- [#46955](https://github.com/openai/codex/issues/46955) Codex App: persistently show the active project folder in task view
- [#18832](https://github.com/openai/codex/issues/18832) Always a black box blocking the view in the UI
- [#58386](https://github.com/openai/codex/issues/58386) [macOS][IAB] Browser access fails across turns with “browser.user is unavailable”; reset restores access
- [#47859](https://github.com/openai/codex/issues/47859) Problem selecting model and effort in a new chat
- [#16268](https://github.com/openai/codex/issues/16268) Windows: Codex launches PowerShell with corrupted HOME path when username contains "é" (USERPROFILE/APPDATA can also be affected)
- [#31915](https://github.com/openai/codex/issues/31915) Markdown comment queuing no longer supported
- [#34535](https://github.com/openai/codex/issues/34535) [App] Reasoning-effort picker cannot override project .codex/config.toml default
- [#32786](https://github.com/openai/codex/issues/32786) Pop-out chat window does not display a vertical scrollbar
- [#35074](https://github.com/openai/codex/issues/35074) Image viewer cannot pan oversized previews after Codex Desktop UI zoom is increased
- [#59382](https://github.com/openai/codex/issues/59382) Browser Use: browser.user is unavailable when reusing IAB tabs across turns
- [#63426](https://github.com/openai/codex/issues/63426) [Linux in-app browser] PDF popup opens for user but is absent from browser-control tabs; Control-click partly works
- [#59005](https://github.com/openai/codex/issues/59005) [Win10] built-in browser access fails between chat messages
- [#11351](https://github.com/openai/codex/issues/11351) Second file in diff is not updating/refreshing
- [#53296](https://github.com/openai/codex/issues/53296) Linux Desktop 26.908.70816 — Markdown code blocks corrupted and internal reference markers exposed
- [#51514](https://github.com/openai/codex/issues/51514) [Windows App 26.930.61225] Selecting Astra immediately reverts to Sol despite successful configuration saves
- [#25284](https://github.com/openai/codex/issues/25284) Windows Codex app: permission notification click/minimized state launches Electron error
- [#25892](https://github.com/openai/codex/issues/25892) Windows toast approval action fails: Electron treats notification click parameters as app path when Codex App is minimized
- [#43084](https://github.com/openai/codex/issues/43084) Windows: first Create click after restarting Codex deletes hatch-pet skill and fails to restore it
- [#25940](https://github.com/openai/codex/issues/25940) Composer in full screen is missing
- [#14145](https://github.com/openai/codex/issues/14145) Using /feedback messes up with the user experience
- [#37643](https://github.com/openai/codex/issues/37643) [Codex Desktop][macOS] Starting a backward selection past end-of-line intermittently omits the final 1–2 characters
- [#24399](https://github.com/openai/codex/issues/24399) Codex Desktop: support live refresh for rendered Markdown documents
- [#22038](https://github.com/openai/codex/issues/22038) Windows workspace dependency runtime reinstall creates Node-unusable pnpm directory links
- [#47537](https://github.com/openai/codex/issues/47537) [Windows] Unsent draft text in the composer carries over to a new session in a different project
- [#59293](https://github.com/openai/codex/issues/59293) Let worktree option activated clear in the composer
- [#49994](https://github.com/openai/codex/issues/49994) ChatGPT desktop macOS: dot replies lack a message-level Copy button
- [#28876](https://github.com/openai/codex/issues/28876) Browser preview expanded panel overlays sidebar hover UI in Codex app
- [#59858](https://github.com/openai/codex/issues/59858) [macOS] ChatGPT.app leaves hundreds of app.asar asset copies in TMPDIR after launch and quit
- [#35931](https://github.com/openai/codex/issues/35931) Desktop composer appends trailing instructions to a URL and drops the prompt

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 110,100 · **Open issues:** 883 · **Last push:** <1h ago

On December 20, 2026, there were no new releases or merged pull requests for the Gemini CLI. However, a new issue was reported regarding a failed nightly release for version v0.76.0-nightly.20261220.g84cf74b13, indicating ongoing challenges in the build process. This highlights the continued importance of stability and reliability in nightly builds as the development process evolves. Overall, the day was routine in terms of updates, with the new issue being the most notable development.

#### 🐛 New Issues
- [#30963](https://github.com/google-gemini/gemini-cli/issues/30963) Nightly Release Failed for v0.76.0-nightly.20261220.g84cf74b13 on 2026-12-20 `priority/p0` `release-failure`

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,597 · **Open issues:** 2,247 · **Last push:** 1d ago

On December 20, 2026, there were no new releases or merged pull requests for GitHub Copilot CLI, indicating a routine maintenance day. However, several new issues were reported, including #5821, which discusses the model's inability to produce content due to content filtering, and #5820, highlighting a problem with a BYOK thinking-only model being initiated improperly. Another notable issue is #5818, which addresses repeated permission interruptions that hinder autonomous engineering, while issue #5817 reports that resuming a session in a new process may inadvertently rewrite the conversation in the prompt cache. These issues suggest ongoing challenges with content handling and session management within the tool.

#### 🐛 New Issues
- [#5821](https://github.com/github/copilot-cli/issues/5821) The model returned no content because the response was blocked by content filtering `triage`
- [#5820](https://github.com/github/copilot-cli/issues/5820) BYOK thinking-only model: the turn started by a finished background shell is sent with thinking disabled (400) `triage`
- [#5818](https://github.com/github/copilot-cli/issues/5818) Copilot CLI: Repeated permission interruptions and unsupported subagent model block autonomous engineering `triage`
- [#5817](https://github.com/github/copilot-cli/issues/5817) Resuming a Copilot CLI session in a new process appears to rewrite the conversation into the prompt cache `triage`

#### 🔒 Closed Issues
- [#2284](https://github.com/github/copilot-cli/issues/2284) Feature Request: Persist /add-dir allowed directories across sessions
- [#4482](https://github.com/github/copilot-cli/issues/4482) Directories listed in allowed_directories in ~/.copilot/permissions-config.json do not suppress the "path outside your allowed directory list" prompt for shell commands.
- [#5028](https://github.com/github/copilot-cli/issues/5028) Copilot App: create_pull_request fails with "runtime settings are not configured for this session" but the PR is created
- [#5495](https://github.com/github/copilot-cli/issues/5495) Computer Use: ChatGPT desktop app (OpenAI.Codex) blocked by built-in safety policy on Windows, Claude app allowed
- [#5574](https://github.com/github/copilot-cli/issues/5574) `-p` mode fails if agent succeeds but does not print any conclusion
- [#5630](https://github.com/github/copilot-cli/issues/5630) Send a stable conversation identity to BYOK providers

### OpenCode (`anomalyco/opencode`)

**Stars:** 234,550 · **Open issues:** 4,501 · **Last push:** <1h ago

On December 20, 2026, OpenCode released version 2.6.5, introducing configurable prompt shortcuts that allow users to rebind send and newline actions, and enhanced project sidebar actions for smoother project management. Significant merged contributions included the addition of native KDE Wallet support for Linux, improvements to the Media panel with infinite scroll and windowed thumbnails, and performance enhancements like double-buffering for BatchPool fixture decoding. A notable new issue reported involved UI stutters on macOS during fullscreen sessions, causing a drop to about 1 fps, which has drawn user concern.

#### 🚀 New Releases
- [v2.6.5](https://github.com/anomalyco/opencode/releases/tag/v2.6.5) v2.6.5

#### ✅ Merged PRs
- [#73670](https://github.com/anomalyco/opencode/pull/73670) fix(desktop): add native KDE Wallet support for Linux cookie import
- [#73671](https://github.com/anomalyco/opencode/pull/73671) perf(desktop): make Context mosaic fluid flex and exempt Context from drag-bucket commits
- [#73668](https://github.com/anomalyco/opencode/pull/73668) chore(desktop): bump rune to c736315a1a (SpatialNode hover_held, scrollbar LiveRect, pulse hold)
- [#73639](https://github.com/anomalyco/opencode/pull/73639) feat(desktop): infinite scroll and windowed thumbnails in the Media panel
- [#73664](https://github.com/anomalyco/opencode/pull/73664) perf(desktop): double-buffer BatchPool fixture decoding and reuse worker scratch
- [#73658](https://github.com/anomalyco/opencode/pull/73658) perf(desktop): enable SpatialNode by gating legacy El::retained_layer
- [#73660](https://github.com/anomalyco/opencode/pull/73660) perf(desktop): unescape JSON wire strings with 32-byte aarch64 NEON compaction

#### 🐛 New Issues
- [#73663](https://github.com/anomalyco/opencode/issues/73663) desktop (macOS 2.6.5): UI stutters (about 1 fps) in fullscreen Space after a turn ends, recovers after about 30 s without input `type/bug` `area/desktop` `version/v2` `platform/macos` 💬10
- [#73569](https://github.com/anomalyco/opencode/issues/73569) hi the opencode is keep changing the time to rest my thing and it was 6pm then 7pm then 8pm then 9pm every time i send something `pending close` `triaging` `type/bug` `inference/free-tier` 💬7
- [#73643](https://github.com/anomalyco/opencode/issues/73643) chat window output area is fixed to a certain width `pending close` `triaging` `type/feature` `area/desktop` 💬7
- [#73571](https://github.com/anomalyco/opencode/issues/73571) web: session sidebar lacks the Sort / Group by / Show on row / Actions options of the desktop app `type/bug` `area/web` `version/v2` `platform/macos` 💬6
- [#73380](https://github.com/anomalyco/opencode/issues/73380) desktop: "Couldn't start the session." + "disk I/O error" after external sqlite3 read of live opencode.sqlite `type/bug` `area/desktop` `version/v2` `platform/macos` 💬5
- [#73542](https://github.com/anomalyco/opencode/issues/73542) plugins: prompt-hook injection repeats on every user message — plugin reloaded ~160×/day without teardown (Windows, 2.6.4) `type/bug` `area/plugins` `version/v2` `platform/windows` 💬4
- [#73560](https://github.com/anomalyco/opencode/issues/73560) Firefox web UI stalls due to HTTP/1.1 connection starvation `type/bug` `area/web` `version/v2` `platform/linux` 💬3
- [#73647](https://github.com/anomalyco/opencode/issues/73647) [FEATURE]: add handle to change chat window output area width `type/feature` `area/desktop` `version/v2` `platform/windows` 💬4
- [#73665](https://github.com/anomalyco/opencode/issues/73665) function: DEGRADED function cannot be invoked (id '948fe171-ce7a-4332-8bc0-5e14e90259f9') `triaging` `type/bug` `area/providers` `inference/free-tier` 💬3
- [#73589](https://github.com/anomalyco/opencode/issues/73589) GUI si apre massimizzata/senza bordi ridimensionabili su Windows `triaging` `type/bug` `area/desktop` `platform/windows` 💬3
- [#73642](https://github.com/anomalyco/opencode/issues/73642) Free limit not resetting. `type/bug` `area/desktop` `inference/free-tier` `version/v2` 💬3
- [#73669](https://github.com/anomalyco/opencode/issues/73669) [FEATURE]: Allow providers to define prompt placeholders `type/feature` `area/tui` `version/v2` 💬2
- [#73603](https://github.com/anomalyco/opencode/issues/73603) [FEATURE]: Kopiowanie wiadomości agenta `triaging` `type/bug` 💬2
- [#73593](https://github.com/anomalyco/opencode/issues/73593) Screen Got blacked several `triaging` `type/bug` `version/v2` 💬2
- [#73583](https://github.com/anomalyco/opencode/issues/73583) why im already out of token even if i didn'nt even start `triaging` `type/bug` `platform/windows` 💬2
- [#73650](https://github.com/anomalyco/opencode/issues/73650) opencode-pty: kill never returns when a background child keeps a raw terminal open (Linux) `reproduced` `type/bug` `area/service` `version/v2` 💬2
- [#73651](https://github.com/anomalyco/opencode/issues/73651) opencode-pty: a terminal whose program stops reading its input cannot be stopped (Linux) `reproduced` `type/bug` `area/service` `version/v2` 💬2
- [#73652](https://github.com/anomalyco/opencode/issues/73652) opencode-pty: a terminal stays Running after its program exits while a background child holds it open (Linux) `reproduced` `type/bug` `area/service` `version/v2` 💬2
- [#73644](https://github.com/anomalyco/opencode/issues/73644) automation.update reports success when given no recognized update fields `bug` `status/repro-simulated` `area/core` 💬2
- [#73557](https://github.com/anomalyco/opencode/issues/73557) desktop: embedded browser engine helpers consume sustained high CPU on Linux `triaging` `type/bug` `area/desktop` `version/v2` 💬2
- [#73631](https://github.com/anomalyco/opencode/issues/73631) desktop: switching to a finished session restores a far reading place and auto-scrolls the timeline up `type/bug` `area/desktop` `version/v2` `platform/macos` 💬2
- [#73624](https://github.com/anomalyco/opencode/issues/73624) web: project icon upload button does nothing `reproduced` `type/bug` `area/web` `version/v2` 💬2
- [#73633](https://github.com/anomalyco/opencode/issues/73633) OpenCode Desktop: Bring Back the Old, User-Friendly UI! `type/feature` `area/desktop` `version/v2` 💬1
- [#73666](https://github.com/anomalyco/opencode/issues/73666) Resetting Messages Issue `type/bug` `inference/free-tier` 💬1
- [#73662](https://github.com/anomalyco/opencode/issues/73662) Code generators fail on Windows: drive-letter paths and glob separators `type/bug` `version/v2` `platform/windows` 💬1
- [#73661](https://github.com/anomalyco/opencode/issues/73661) usage: free quota reset time keeps shifting and requests stay blocked `type/bug` `area/providers` `inference/free-tier` `version/v2` 💬1
- [#73656](https://github.com/anomalyco/opencode/issues/73656) Background subagent tool call keeps `metadata.status: "running"` after completion `type/bug` `area/core` `version/v2` `platform/linux` 💬1
- [#73653](https://github.com/anomalyco/opencode/issues/73653) [FEATURE]: opencode-pty: publish a typed key's echo without the 1 ms batch wait `type/feature` `area/service` `version/v2` `platform/linux` 💬1
- [#73645](https://github.com/anomalyco/opencode/issues/73645) [FEATURE]: add official Helm chart for OpenCode Server `type/feature` `area/service` `version/v2` 💬1
- [#73616](https://github.com/anomalyco/opencode/issues/73616) desktop: SVG text is missing from session media previews `bug` `status/repro-simulated` 💬1
- [#73640](https://github.com/anomalyco/opencode/issues/73640) [FEATURE]: Desktop sidebar: make the project icon an independent "Show on row" option `type/feature` `area/desktop` `version/v2` 💬1
- [#73634](https://github.com/anomalyco/opencode/issues/73634) AGENTS.md instructions are ignored by the model after session compaction `type/bug` `area/core` `inference/free-tier` `version/v2` 💬1

#### 🔒 Closed Issues
- [#72889](https://github.com/anomalyco/opencode/issues/72889) [Bug] opencode-rune 2.6.4 crashes with SIGBUS on launch on macOS Intel (x64)
- [#72929](https://github.com/anomalyco/opencode/issues/72929) core: accepted tool call not executed for 101 min while user away; executes 32s after interaction
- [#73569](https://github.com/anomalyco/opencode/issues/73569) hi the opencode is keep changing the time to rest my thing and it was 6pm then 7pm then 8pm then 9pm every time i send something
- [#73643](https://github.com/anomalyco/opencode/issues/73643) chat window output area is fixed to a certain width
- [#72769](https://github.com/anomalyco/opencode/issues/72769) MAJOR BUG!
- [#73571](https://github.com/anomalyco/opencode/issues/73571) web: session sidebar lacks the Sort / Group by / Show on row / Actions options of the desktop app
- [#73542](https://github.com/anomalyco/opencode/issues/73542) plugins: prompt-hook injection repeats on every user message — plugin reloaded ~160×/day without teardown (Windows, 2.6.4)
- [#73560](https://github.com/anomalyco/opencode/issues/73560) Firefox web UI stalls due to HTTP/1.1 connection starvation
- [#73647](https://github.com/anomalyco/opencode/issues/73647) [FEATURE]: add handle to change chat window output area width
- [#73589](https://github.com/anomalyco/opencode/issues/73589) GUI si apre massimizzata/senza bordi ridimensionabili su Windows
- [#73642](https://github.com/anomalyco/opencode/issues/73642) Free limit not resetting.
- [#73603](https://github.com/anomalyco/opencode/issues/73603) [FEATURE]: Kopiowanie wiadomości agenta
- [#73593](https://github.com/anomalyco/opencode/issues/73593) Screen Got blacked several
- [#73583](https://github.com/anomalyco/opencode/issues/73583) why im already out of token even if i didn'nt even start
- [#73557](https://github.com/anomalyco/opencode/issues/73557) desktop: embedded browser engine helpers consume sustained high CPU on Linux
- [#73631](https://github.com/anomalyco/opencode/issues/73631) desktop: switching to a finished session restores a far reading place and auto-scrolls the timeline up
- [#73624](https://github.com/anomalyco/opencode/issues/73624) web: project icon upload button does nothing
- [#73633](https://github.com/anomalyco/opencode/issues/73633) OpenCode Desktop: Bring Back the Old, User-Friendly UI!
- [#73666](https://github.com/anomalyco/opencode/issues/73666) Resetting Messages Issue
- [#73662](https://github.com/anomalyco/opencode/issues/73662) Code generators fail on Windows: drive-letter paths and glob separators
- [#73661](https://github.com/anomalyco/opencode/issues/73661) usage: free quota reset time keeps shifting and requests stay blocked
- [#73656](https://github.com/anomalyco/opencode/issues/73656) Background subagent tool call keeps `metadata.status: "running"` after completion
- [#73616](https://github.com/anomalyco/opencode/issues/73616) desktop: SVG text is missing from session media previews

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,484 · **Open issues:** 2,637 · **Last push:** <1h ago

On December 20, 2026, Qwen Code released multiple updates, including SDK TypeScript version v0.1.58 and desktop version v0.30.8, both integrating the new features from the recently released CLI v0.30.8. The desktop version introduces a new official Spring Boot Starter for the embedded Managed Agent, which validates deployment-managed schemas at startup without running DDL. Significant fixes were merged, including improvements to historical external bindings and session skills on external Workspace creation. However, the day was marred by multiple new issues in CI, notably the failures related to "workspace-settings.worktree-clean-archived" and "StarterHostTest.usesDeploymentManagedSchemaWithoutInitializingIt."

#### 🚀 New Releases
- [sdk-typescript-v0.1.58](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.58) SDK TypeScript Release v0.1.58
- [v0.30.8](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.8) Release v0.30.8
- [v0.30.6-nightly.20261219.ae885622](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.6-nightly.20261219.ae885622) Release v0.30.6-nightly.20261219.ae885622
- [desktop-v0.30.8](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.8) Qwen Code Desktop v0.30.8

#### ✅ Merged PRs
- [#21450](https://github.com/QwenLM/qwen-code/pull/21450) chore(serve): address review notes on the session export move

#### 🐛 New Issues
- [#21499](https://github.com/QwenLM/qwen-code/issues/21499) Main CI failed: Qwen Code CI — src/serve/routes/workspace-settings.worktree-clean-archived.test.ts > … > is allowed and served with its bool… `status/needs-triage` `type/bug` 💬28
- [#21451](https://github.com/QwenLM/qwen-code/issues/21451) Main CI failed: Managed Agent gate — StarterHostTest.usesDeploymentManagedSchemaWithoutInitializingIt `status/needs-triage` `type/bug` 💬20
- [#21381](https://github.com/QwenLM/qwen-code/issues/21381) Main CI failed: Managed Agent gate — no test identified (latest: 2026-12-19) `status/needs-triage` `scope/ci-cd` 💬15
- [#21524](https://github.com/QwenLM/qwen-code/issues/21524) Bugfix issue handoff lacks an untrusted-content rule `priority/P2` `type/feature-request` `category/security` 💬3
- [#21454](https://github.com/QwenLM/qwen-code/issues/21454) deflake: packages/cli/src/serve/routes/workspace-github-prs.refresh.test.ts › workspace GitHub PR list refresh, cache normalization, and cancellation › rejects GET /github/prs when generationGuard closes before or during the fetch `priority/P3` `type/bug` `category/cli` `scope/testing` 💬3
- [#21506](https://github.com/QwenLM/qwen-code/issues/21506) CI: Investigate Release workspace test slowdowns under concurrent load after sharding `priority/P2` `type/bug` `category/performance` `scope/ci-cd` 💬3
- [#21461](https://github.com/QwenLM/qwen-code/issues/21461) Support listing archived sessions with `qwen sessions list --archived` `priority/P3` `type/feature-request` `category/cli` `scope/session-management` 💬3
- [#21480](https://github.com/QwenLM/qwen-code/issues/21480) deflake: packages/core/src/utils/github-pr-decision.test.ts › github-pr-decision › fetchGitHubPullRequestDecision › classifies CLI, timeout, and GraphQL payload failures `type/bug` `scope/testing` `status/ready-for-agent` `autofix/in-progress` 💬3
- [#21529](https://github.com/QwenLM/qwen-code/issues/21529) feat(managed-agent): support cloud native JSONL session import (up to 1 GiB) `priority/P3` `type/feature-request` `scope/session-management` `need-discussion` 💬2
- [#21521](https://github.com/QwenLM/qwen-code/issues/21521) Release Failed for v0.30.8 on 2026-12-19 `type/bug` `autofix/skip` 💬2
- [#21522](https://github.com/QwenLM/qwen-code/issues/21522) Would you accept AnySearch as an opt-in web search backend? `priority/P3` `type/feature-request` `category/tools` `scope/web-search` 💬2
- [#21464](https://github.com/QwenLM/qwen-code/issues/21464) [bug] Web Shell polls kind:"live" workspace via /workspaces/:cwd and gets permanent 400 workspace_mismatch `priority/P2` `type/bug` `category/ui` `scope/web-shell` 💬2
- [#21513](https://github.com/QwenLM/qwen-code/issues/21513) [Windows] Monitor commands with internal double quotes never execute (PowerShell echoes the script instead) `priority/P2` `type/bug` `category/tools` `scope/windows` 💬2
- [#21501](https://github.com/QwenLM/qwen-code/issues/21501) Managed Agent: Manual compression reports a generic failure when a short conversation would grow `priority/P2` `type/bug` `category/core` `scope/token-management` 💬2
- [#21458](https://github.com/QwenLM/qwen-code/issues/21458) [P0] Hosted Harness sends the prompt when UserPromptSubmit exits 2 with empty stderr `priority/P0` `status/needs-triage` `type/bug` `category/security` 💬2
- [#21514](https://github.com/QwenLM/qwen-code/issues/21514) Main CI failed: Managed Agent gate — HarnessWorkPollTest.replyingToARequestRefreshesAParkedZeroPreparationSlotPoller `status/needs-triage` `type/bug` 💬1
- [#21510](https://github.com/QwenLM/qwen-code/issues/21510) Release Failed for v0.30.7 on 2026-12-19 `type/bug` `status/ready-for-agent` `autofix/skip` 💬1
- [#21526](https://github.com/QwenLM/qwen-code/issues/21526) Main CI failed: Managed Agent gate — ManagedSurfaceCaptureTest.committedSurfaceMatchesTheRegistry `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-19)
- [#21499](https://github.com/QwenLM/qwen-code/issues/21499) Main CI failed: Qwen Code CI — src/serve/routes/workspace-settings.worktree-clean-archived.test.ts > … > is allowed and served with its bool…
- [#20334](https://github.com/QwenLM/qwen-code/issues/20334) Main CI failed: Qwen Code CI — src/serve/server-default-bridge-wiring.test.ts > … > uses the injected monitor factory and wires its verdict …
- [#20328](https://github.com/QwenLM/qwen-code/issues/20328) Main CI failed: Qwen Code CI — src/serve/daemon-housekeeping.test.ts > … > forwards the runtime --openai-logging-dir override onto every reg…
- [#21451](https://github.com/QwenLM/qwen-code/issues/21451) Main CI failed: Managed Agent gate — StarterHostTest.usesDeploymentManagedSchemaWithoutInitializingIt
- [#20783](https://github.com/QwenLM/qwen-code/issues/20783) Main CI failed: E2E Tests — no test identified (latest: 2026-12-19)
- [#16042](https://github.com/QwenLM/qwen-code/issues/16042) Main CI failed: Managed Agent gate — EventTransportBrokerGate.thePostCommitPathDoesNotRegress
- [#19577](https://github.com/QwenLM/qwen-code/issues/19577) Feature: support tools.executionSandbox in qwen serve / ACP (VS Code Companion)
- [#21166](https://github.com/QwenLM/qwen-code/issues/21166) Main CI failed: Managed Agent gate — ManagedWorkspaceAdmissionTest.internalTeamLeadPinsPrivatePolicyAndSeparatesPublicReplay(boolean, String)[1]
- [#21311](https://github.com/QwenLM/qwen-code/issues/21311) deflake: packages/web-shell/client/e2e/web-shell.composer-default-collapsed.mobile.spec.ts › defaultMobileComposerCollapsed opens populated mobile sessions collapsed, keeps empty and simple views expanded, and reapplies across session switc
- [#21328](https://github.com/QwenLM/qwen-code/issues/21328) deflake: packages/core/src/core/client.test.ts › Gemini Client (client.ts) > sendMessageStream > hooks fast-path optimization > does not end the turn until the final MessageDisplay payload has been delivered
- [#21271](https://github.com/QwenLM/qwen-code/issues/21271) feat(memory): Let Dream prioritize oversized memory files and report what it compacted
- [#15747](https://github.com/QwenLM/qwen-code/issues/15747) VS Code companion: chat webview cannot reach daemon in code-server (browser-based VS Code on a remote host)
- [#21296](https://github.com/QwenLM/qwen-code/issues/21296) Main CI failed: Managed Agent gate — HostedAutomationFaultGatesIT.fg11bHarnessStoreFaultsNeverRunTwiceOnMySql (+1 more)
- [#21454](https://github.com/QwenLM/qwen-code/issues/21454) deflake: packages/cli/src/serve/routes/workspace-github-prs.refresh.test.ts › workspace GitHub PR list refresh, cache normalization, and cancellation › rejects GET /github/prs when generationGuard closes before or during the fetch
- [#21276](https://github.com/QwenLM/qwen-code/issues/21276) fix(serve): key incomplete snapshot consumer history dedupe by workspaceCwd
- [#21521](https://github.com/QwenLM/qwen-code/issues/21521) Release Failed for v0.30.8 on 2026-12-19
- [#21344](https://github.com/QwenLM/qwen-code/issues/21344) Main CI failed: Managed Agent gate — ManagedAgentAcpIntegrationTest.webSocketPreInitAdmissionCapEnforces503AndReleasesExactOnce
- [#21464](https://github.com/QwenLM/qwen-code/issues/21464) [bug] Web Shell polls kind:"live" workspace via /workspaces/:cwd and gets permanent 400 workspace_mismatch
- [#18918](https://github.com/QwenLM/qwen-code/issues/18918) requireIdle archive refusal does not expose the active-work state — idle sessions in the unconfirmed window fail with a misleading busy error
- [#21501](https://github.com/QwenLM/qwen-code/issues/21501) Managed Agent: Manual compression reports a generic failure when a short conversation would grow
- [#21458](https://github.com/QwenLM/qwen-code/issues/21458) [P0] Hosted Harness sends the prompt when UserPromptSubmit exits 2 with empty stderr
- [#21514](https://github.com/QwenLM/qwen-code/issues/21514) Main CI failed: Managed Agent gate — HarnessWorkPollTest.replyingToARequestRefreshesAParkedZeroPreparationSlotPoller
- [#18574](https://github.com/QwenLM/qwen-code/issues/18574) Web Shell: false "interrupted" banner in side-task forks created before the first tool call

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

**Stars:** 396,475 · **Open issues:** 10,682 · **Last push:** <1h ago

On December 20, 2026, OpenClaw released version 2026.12.18-beta.2, introducing the ability to select Gemini Helium via the `google/gemini-helium` API using a Google API key, along with expanded support for recognizing NemoChonk Nano and Flash previews. Significant merged pull requests include improvements in performance related to trajectory snapshot assembly and fixes for issues with state management, specifically pruning recovery images and maintaining consistent UI inputs during refreshes. Additionally, a notable new issue emerged regarding config failures when dealing with nested arrays while the Gateway is actively running, which could impact configuration stability. Overall, the development continues to focus on enhancing usability and performance in the OpenClaw ecosystem.

#### 🚀 New Releases
- [v2026.12.18-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18-beta.2) openclaw 2026.12.18-beta.2
- [v2026.12.16](https://github.com/openclaw/openclaw/releases/tag/v2026.12.16) openclaw 2026.12.16

#### ✅ Merged PRs
- [#228472](https://github.com/openclaw/openclaw/pull/228472) perf(trajectory): reuse prepared snapshot message JSON
- [#228455](https://github.com/openclaw/openclaw/pull/228455) fix: report ignored video durations for Runway edits, Comfy, Kie and Vydra
- [#228475](https://github.com/openclaw/openclaw/pull/228475) test: simplify private fixture inputs and scanner assertions
- [#228466](https://github.com/openclaw/openclaw/pull/228466) refactor(test): share automation owner setup in Gateway and Control UI tests
- [#228456](https://github.com/openclaw/openclaw/pull/228456) chore: prevent intermittent timeouts in background exec follow-up tests
- [#228461](https://github.com/openclaw/openclaw/pull/228461) fix(ci): check continued work after restoring a session workspace
- [#228439](https://github.com/openclaw/openclaw/pull/228439) fix(state): prune only OpenClaw-named recovery images
- [#228457](https://github.com/openclaw/openclaw/pull/228457) test: remove retired SDK barrel guard
- [#228454](https://github.com/openclaw/openclaw/pull/228454) fix(ui): preserve device-folder input during refresh
- [#218204](https://github.com/openclaw/openclaw/pull/218204) improve(ui): reuse the model list when reconnecting to the same chat
- [#214619](https://github.com/openclaw/openclaw/pull/214619) fix: let a full Code Mode store tell the agent which keys it can delete
- [#228392](https://github.com/openclaw/openclaw/pull/228392) fix: stop local agent runs hanging after their timeout
- [#228450](https://github.com/openclaw/openclaw/pull/228450) refactor(gateway): reuse the session index change for usage history
- [#228447](https://github.com/openclaw/openclaw/pull/228447) perf(trajectory): assemble each snapshot fragment once
- [#228425](https://github.com/openclaw/openclaw/pull/228425) chore: stabilize update-warning browser checks
- [#228365](https://github.com/openclaw/openclaw/pull/228365) fix: download files from long chats without reading the whole history
- [#228451](https://github.com/openclaw/openclaw/pull/228451) fix: preserve restored-worktree diff coverage
- [#228445](https://github.com/openclaw/openclaw/pull/228445) refactor(test): share managed worktree setup in session diff tests
- [#228442](https://github.com/openclaw/openclaw/pull/228442) improve(ui): skip sidebar row scans when no visible catalog thread is linked
- [#228100](https://github.com/openclaw/openclaw/pull/228100) fix: keep Slack automations working during startup maintenance
- [#228436](https://github.com/openclaw/openclaw/pull/228436) test: simplify replay and Gateway fixtures
- [#228424](https://github.com/openclaw/openclaw/pull/228424) fix: log each failed Advisor review once
- [#228432](https://github.com/openclaw/openclaw/pull/228432) fix: keep Wear voice interruptions readable
- [#228379](https://github.com/openclaw/openclaw/pull/228379) fix: make Update page status checks fast when no update is running
- [#227876](https://github.com/openclaw/openclaw/pull/227876) fix: show automation owners which actions and transfers are available
- [#228429](https://github.com/openclaw/openclaw/pull/228429) improve: reduce embedded turn setup allocation for MCP requester capture
- [#228390](https://github.com/openclaw/openclaw/pull/228390) fix: shorten startup checks during multi-agent upgrades
- [#227495](https://github.com/openclaw/openclaw/pull/227495) fix: stop logging planned Knowledge budget skips as hook failures
- [#228236](https://github.com/openclaw/openclaw/pull/228236) improve: show which step makes opening a session's files slow
- [#227356](https://github.com/openclaw/openclaw/pull/227356) fix: tell the agent which Discord channel to retry when a server-wide search is refused
- [#228280](https://github.com/openclaw/openclaw/pull/228280) improve: load pull request details faster in the link reader
- [#228271](https://github.com/openclaw/openclaw/pull/228271) fix: list and open meeting transcripts without waiting for unrelated writes
- [#228289](https://github.com/openclaw/openclaw/pull/228289) fix: keep finished subagent runs from being lost when session reads are saturated
- [#228426](https://github.com/openclaw/openclaw/pull/228426) improve: read trajectory logs with fewer allocations
- [#228419](https://github.com/openclaw/openclaw/pull/228419) refactor(crabbox): choose the command ID field when building the catalog
- [#228428](https://github.com/openclaw/openclaw/pull/228428) chore(i18n): refresh native locales
- [#228430](https://github.com/openclaw/openclaw/pull/228430) fix(ci): restore the task PR browser test
- [#228420](https://github.com/openclaw/openclaw/pull/228420) refactor(test): share async checkpoints in auto-reply tests
- [#228415](https://github.com/openclaw/openclaw/pull/228415) fix: deliver worker failures before a short CLI command exits
- [#228192](https://github.com/openclaw/openclaw/pull/228192) fix: reopen the Files panel of a long chat without rebuilding its file list
- [#228222](https://github.com/openclaw/openclaw/pull/228222) fix: read chat history sizes without loading large compaction summaries
- [#227400](https://github.com/openclaw/openclaw/pull/227400) fix: explain what to use instead when config get, set or unset is given "."
- [#228412](https://github.com/openclaw/openclaw/pull/228412) fix: restore dead-code checks after session diff migration
- [#163377](https://github.com/openclaw/openclaw/pull/163377) fix: crashed SQLite store worker leaves no reason in logs or metrics
- [#228408](https://github.com/openclaw/openclaw/pull/228408) improve(ui): index sidebar sessions only for eligible catalog lookups
- [#228411](https://github.com/openclaw/openclaw/pull/228411) test: remove unused fixture guards and redundant Gateway checks
- [#227755](https://github.com/openclaw/openclaw/pull/227755) fix(ios): show why a reply attachment was not sent
- [#228404](https://github.com/openclaw/openclaw/pull/228404) refactor(crabbox): share browser session checks for worker attachments
- [#228321](https://github.com/openclaw/openclaw/pull/228321) fix: apply newer packages when reinstalling the Gateway
- [#228384](https://github.com/openclaw/openclaw/pull/228384) fix: hide Copy message text on one-line chat errors
- [#228368](https://github.com/openclaw/openclaw/pull/228368) fix(codex): nest Code Mode tool calls under the script that ran them
- [#227875](https://github.com/openclaw/openclaw/pull/227875) fix: keep Changes and pull requests on the session's Git worktree
- [#228396](https://github.com/openclaw/openclaw/pull/228396) test: trim redundant Gateway checks and fixture values
- [#228399](https://github.com/openclaw/openclaw/pull/228399) chore(i18n): refresh native locales
- [#228385](https://github.com/openclaw/openclaw/pull/228385) fix: keep large Codex checkpoints from interrupting other runs
- [#228253](https://github.com/openclaw/openclaw/pull/228253) refactor(crabbox): avoid serializing session identities when checking console activity
- [#228378](https://github.com/openclaw/openclaw/pull/228378) fix(plugins): apply drained-out plugin replacements after running turns finish
- [#228388](https://github.com/openclaw/openclaw/pull/228388) fix(ci): retain progress when CLI process tests time out
- [#228386](https://github.com/openclaw/openclaw/pull/228386) fix: recognize live audio caption code in dead-code checks
- [#218164](https://github.com/openclaw/openclaw/pull/218164) fix: keep watch Talk replies playing, lowered, through navigation prompts
- [#228383](https://github.com/openclaw/openclaw/pull/228383) perf(sqlite): avoid full write-scope sweeps after local keyed admission updates
- [#228349](https://github.com/openclaw/openclaw/pull/228349) fix: keep declared skills in packed plugins
- [#228376](https://github.com/openclaw/openclaw/pull/228376) fix: continue scheduled media cleanup while a chat index rebuilds
- [#228381](https://github.com/openclaw/openclaw/pull/228381) refactor(test): share async checkpoints in Gateway server tests
- [#228380](https://github.com/openclaw/openclaw/pull/228380) test: trim unused fixture values and duplicate assertions
- [#228375](https://github.com/openclaw/openclaw/pull/228375) improve(ui): skip unrelated session scans when filtering sidebar catalogs
- [#228264](https://github.com/openclaw/openclaw/pull/228264) improve: show which code queued a slow session write
- [#228361](https://github.com/openclaw/openclaw/pull/228361) perf(database): cache and linearize SQL normalization in statement observation
- [#228355](https://github.com/openclaw/openclaw/pull/228355) improve(trajectory): reduce heap allocation for large snapshots
- [#228359](https://github.com/openclaw/openclaw/pull/228359) fix(ci): capture missing Send trace relationships
- [#228307](https://github.com/openclaw/openclaw/pull/228307) fix: stop headless Gateways from leaving D-Bus daemons
- [#228358](https://github.com/openclaw/openclaw/pull/228358) test(gateway): trim unused private fixture state
- [#227753](https://github.com/openclaw/openclaw/pull/227753) fix(whatsapp): retry unsent messages after a socket disconnect
- [#227004](https://github.com/openclaw/openclaw/pull/227004) feat(chat): send a recorded clip to an audio-capable model
- [#228345](https://github.com/openclaw/openclaw/pull/228345) fix: remove unused model snapshot schema exports
- [#228296](https://github.com/openclaw/openclaw/pull/228296) fix: close dashboard Details when expanding Chat
- [#228340](https://github.com/openclaw/openclaw/pull/228340) improve(ui): match catalog hovercards without encoding every row
- [#228339](https://github.com/openclaw/openclaw/pull/228339) perf(sessions): prevent LRU thrashing in worker history projection and verified prefix caches
- [#227288](https://github.com/openclaw/openclaw/pull/227288) fix: keep named pull request updates on their original branch
- [#228338](https://github.com/openclaw/openclaw/pull/228338) test: trim unused private fixture fields
- [#228337](https://github.com/openclaw/openclaw/pull/228337) improve: recommend Muse Glimmer 1.5 in the model shortlist
- [#228332](https://github.com/openclaw/openclaw/pull/228332) fix(agents): label automatic conversation summaries as compaction
- [#228304](https://github.com/openclaw/openclaw/pull/228304) fix: stop old chat fragments carrying through repeated resets
- [#227928](https://github.com/openclaw/openclaw/pull/227928) improve(ui): trim repeated hints while keeping subtitles and loading text
- [#228334](https://github.com/openclaw/openclaw/pull/228334) feat: accept /think persist as shorthand for /think persistent
- [#228317](https://github.com/openclaw/openclaw/pull/228317) fix(gateway): keep warming databases after an agent is removed
- [#228324](https://github.com/openclaw/openclaw/pull/228324) improve: scan session controller work once per Gateway capture
- [#228326](https://github.com/openclaw/openclaw/pull/228326) refactor(test): share pause and settlement checks in Gateway method tests
- [#228327](https://github.com/openclaw/openclaw/pull/228327) perf(sessions): scale SQLite history workers to host capacity and route metadata reads to sessionStoreLane
- [#228325](https://github.com/openclaw/openclaw/pull/228325) improve(ui): skip unused sidebar hovercard lookups
- [#228323](https://github.com/openclaw/openclaw/pull/228323) improve: make Gateway work ownership checks cheaper
- [#228313](https://github.com/openclaw/openclaw/pull/228313) fix(crabbox): clean up finished staging during shared Git activity
- [#228319](https://github.com/openclaw/openclaw/pull/228319) fix: restore Access browser coverage in CI
- [#228156](https://github.com/openclaw/openclaw/pull/228156) fix: show who manages Gateway updates in Settings
- [#227612](https://github.com/openclaw/openclaw/pull/227612) feat(gateway): let operators opt into OpenClaw ID v2
- [#228314](https://github.com/openclaw/openclaw/pull/228314) fix(ci): settle the startup inspection failure fixture
- [#228318](https://github.com/openclaw/openclaw/pull/228318) test: trim unused execution and skill fixtures
- [#228300](https://github.com/openclaw/openclaw/pull/228300) chore(macos): isolate browser tunnel checks from activity tests
- [#228301](https://github.com/openclaw/openclaw/pull/228301) fix: reduce turn preparation overhead for long sessions
- [#228303](https://github.com/openclaw/openclaw/pull/228303) improve(ui): stop sidebar lineage lookup at the first matching row
- [#228302](https://github.com/openclaw/openclaw/pull/228302) test: trim unused auth and service fixture inputs
- [#228251](https://github.com/openclaw/openclaw/pull/228251) fix: prevent duplicate Linux Quick Chat runs after Stop/Start
- [#228282](https://github.com/openclaw/openclaw/pull/228282) fix(sessions): avoid loading unrelated reports when removing stale sessions
- [#228292](https://github.com/openclaw/openclaw/pull/228292) chore(i18n): refresh native locales
- [#228281](https://github.com/openclaw/openclaw/pull/228281) test: simplify cache and overlay test fixtures
- [#228277](https://github.com/openclaw/openclaw/pull/228277) improve(ui): reuse the selected session matcher during roster refresh
- [#228230](https://github.com/openclaw/openclaw/pull/228230) fix: keep Knowledge Scribe from skipping chats without a linked dashboard profile
- [#226543](https://github.com/openclaw/openclaw/pull/226543) feat: invite members and connect tool nodes to an OpenClaw ID v2 claw
- [#228266](https://github.com/openclaw/openclaw/pull/228266) test: remove unused fixture defaults and duplicate assertions
- [#228260](https://github.com/openclaw/openclaw/pull/228260) fix(ci): stabilize the Send tracing browser check
- [#228252](https://github.com/openclaw/openclaw/pull/228252) improve: reduce Gateway work for streamed model replies
- [#228259](https://github.com/openclaw/openclaw/pull/228259) improve(ui): reuse the selected session matcher across sidebar searches
- [#228247](https://github.com/openclaw/openclaw/pull/228247) fix(gateway): defer automatic workspace sweeps under storage pressure
- [#228241](https://github.com/openclaw/openclaw/pull/228241) test: remove unused fixture defaults and duplicate assertions
- [#228238](https://github.com/openclaw/openclaw/pull/228238) fix(sessions): keep cleanup previews from exhausting memory on tool-heavy sessions
- [#228212](https://github.com/openclaw/openclaw/pull/228212) refactor(crabbox): check session identity once when deciding panel focus
- [#228229](https://github.com/openclaw/openclaw/pull/228229) fix(update): point status at the app handoff instead of a refusing update
- [#199455](https://github.com/openclaw/openclaw/pull/199455) fix(subagents): retain completion notices across retry and retirement
- [#228227](https://github.com/openclaw/openclaw/pull/228227) improve(ui): resolve the selected chat once per run reconciliation scan
- [#228228](https://github.com/openclaw/openclaw/pull/228228) fix(ci): keep lifecycle deadline fixture lock stable
- [#228211](https://github.com/openclaw/openclaw/pull/228211) fix(ci): accept follow-up-first cancellation notices
- [#228231](https://github.com/openclaw/openclaw/pull/228231) test: remove redundant CLI summary assertions
- [#228209](https://github.com/openclaw/openclaw/pull/228209) improve(ci): explain rejected Linux installer restarts during upgrade checks
- [#228191](https://github.com/openclaw/openclaw/pull/228191) perf(ai): cut per-event overhead after the first streamed response
- [#228215](https://github.com/openclaw/openclaw/pull/228215) test: simplify singleton CLI fixture expectations
- [#228214](https://github.com/openclaw/openclaw/pull/228214) docs: add v2026.12.16 patch release notes
- [#228202](https://github.com/openclaw/openclaw/pull/228202) fix(cron): avoid stale or duplicate alerts when an automation repair finishes late
- [#225093](https://github.com/openclaw/openclaw/pull/225093) fix(config): keep plugin schema $ref pointers resolvable in the merged config schema
- [#228207](https://github.com/openclaw/openclaw/pull/228207) test: remove dead cron and redundant tooltip fixtures
- [#228177](https://github.com/openclaw/openclaw/pull/228177) refactor(codex): avoid rescanning saved assignments during reply recovery
- [#228204](https://github.com/openclaw/openclaw/pull/228204) improve(crabbox): show safe context when checksum downloads fail
- [#228182](https://github.com/openclaw/openclaw/pull/228182) fix(sandbox): keep idle cleanup moving when container inspection stalls
- [#228190](https://github.com/openclaw/openclaw/pull/228190) test: remove redundant tooltip check and fixture default
- [#228181](https://github.com/openclaw/openclaw/pull/228181) perf(sandbox): remove duplicate checkout staging cleanup
- [#228179](https://github.com/openclaw/openclaw/pull/228179) test: trim unused fixtures and redundant assertions
- [#228175](https://github.com/openclaw/openclaw/pull/228175) improve(ui): index held session rows once per identity
- [#228014](https://github.com/openclaw/openclaw/pull/228014) fix: skip repository setup for automatic session worktrees
- [#228170](https://github.com/openclaw/openclaw/pull/228170) fix(update): discard partial packs from timed-out update checks
- [#227830](https://github.com/openclaw/openclaw/pull/227830) fix(ios): keep chat text from jumping when sliding the sidebar
- [#228165](https://github.com/openclaw/openclaw/pull/228165) improve: make sandbox templates available sooner after brief pressure
- [#228155](https://github.com/openclaw/openclaw/pull/228155) refactor(ui): share Gateway request error setup in tests
- [#228160](https://github.com/openclaw/openclaw/pull/228160) fix(sessions): skip cold page cleanup after a long writer wait
- [#228168](https://github.com/openclaw/openclaw/pull/228168) test: narrow unused fixture inputs and returns
- [#228062](https://github.com/openclaw/openclaw/pull/228062) fix(update): report unwritable service definitions in dry runs
- [#228145](https://github.com/openclaw/openclaw/pull/228145) refactor(codex): avoid rechecking workers when restoring saved replies
- [#228152](https://github.com/openclaw/openclaw/pull/228152) fix(ui): reduce diagnostics pressure during Gateway reconnects
- [#228158](https://github.com/openclaw/openclaw/pull/228158) improve: skip unnecessary Git checks when reusing sandboxes
- [#228161](https://github.com/openclaw/openclaw/pull/228161) test: remove unused private helper defaults
- [#227901](https://github.com/openclaw/openclaw/pull/227901) fix(acpx): keep pre-tool narration out of final ACP replies
- [#228147](https://github.com/openclaw/openclaw/pull/228147) fix: honor image output limits when choosing a model
- [#228138](https://github.com/openclaw/openclaw/pull/228138) fix: distinguish oversized requests from unsupported images
- [#228153](https://github.com/openclaw/openclaw/pull/228153) test: narrow unused hovercard and mascot fixtures
- [#228143](https://github.com/openclaw/openclaw/pull/228143) improve(gateway): reduce promise work for streamed progress
- [#228098](https://github.com/openclaw/openclaw/pull/228098) fix: enforce Crabbox console access scopes
- [#228146](https://github.com/openclaw/openclaw/pull/228146) test: narrow unused core fixture defaults
- [#228141](https://github.com/openclaw/openclaw/pull/228141) perf(sandbox): skip delta search and use fast compression for local checkout packs
- [#228102](https://github.com/openclaw/openclaw/pull/228102) fix: reject malformed agent IDs instead of selecting another agent
- [#228134](https://github.com/openclaw/openclaw/pull/228134) refactor(ui): share Gateway event and response frames in tests
- [#228139](https://github.com/openclaw/openclaw/pull/228139) fix(acpx): show text an ACP agent writes before a tool call as commentary
- [#218203](https://github.com/openclaw/openclaw/pull/218203) improve(gateway): skip resending unchanged model lists on reconnect
- [#228129](https://github.com/openclaw/openclaw/pull/228129) fix: stop the model picker showing an error during startup
- [#228142](https://github.com/openclaw/openclaw/pull/228142) fix(ci): limit memory pressure during npm core lint for frozen releases
- [#228041](https://github.com/openclaw/openclaw/pull/228041) fix: let Antigravity manage sign-in for restricted chats
- [#228128](https://github.com/openclaw/openclaw/pull/228128) fix: stop worktree cleanup from silently skipping requested retries
- [#228136](https://github.com/openclaw/openclaw/pull/228136) test: narrow unused UI fixture inputs
- [#228124](https://github.com/openclaw/openclaw/pull/228124) fix: keep delayed plugin replies working after a turn ends
- [#228130](https://github.com/openclaw/openclaw/pull/228130) docs(macos): pin the npm handoff to the serving Gateway version
- [#228127](https://github.com/openclaw/openclaw/pull/228127) test: remove redundant readiness and session fixtures
- [#228106](https://github.com/openclaw/openclaw/pull/228106) refactor(codex): share run ID checks for pending assignments
- [#227979](https://github.com/openclaw/openclaw/pull/227979) feat: alert admins to actionable Gateway health problems in the Inbox
- [#228116](https://github.com/openclaw/openclaw/pull/228116) perf: reduce promise work during streamed replies
- [#201462](https://github.com/openclaw/openclaw/pull/201462) fix: keep the database writer free while subagent admission waits
- [#228120](https://github.com/openclaw/openclaw/pull/228120) refactor(ui): share chat message fixtures without adding timestamps
- [#228126](https://github.com/openclaw/openclaw/pull/228126) fix(ci): load sign-in controls before discovery assertions
- [#228118](https://github.com/openclaw/openclaw/pull/228118) improve: list session keys and statuses without loading model catalogs
- [#228125](https://github.com/openclaw/openclaw/pull/228125) perf(usage): reuse cached transcript stats as append prefix
- [#228122](https://github.com/openclaw/openclaw/pull/228122) fix: keep cold imports from timing out the Gateway worker route test
- [#228113](https://github.com/openclaw/openclaw/pull/228113) test: simplify provider and UI fixture labels
- [#228121](https://github.com/openclaw/openclaw/pull/228121) fix(ci): keep chat retry fixtures on the same session
- [#228083](https://github.com/openclaw/openclaw/pull/228083) fix: stop idle Gateways repeatedly preparing clean archives
- [#228104](https://github.com/openclaw/openclaw/pull/228104) fix(agents): idle-summarize a session inside its own idle return view
- [#228103](https://github.com/openclaw/openclaw/pull/228103) fix(memory): keep the flush prompt stable across 429 retries
- [#227347](https://github.com/openclaw/openclaw/pull/227347) docs(macos): document switching an app-managed Gateway to npm
- [#228101](https://github.com/openclaw/openclaw/pull/228101) test: narrow unused private fixture interfaces
- [#228099](https://github.com/openclaw/openclaw/pull/228099) perf(skills): batch multi-skill sandbox sync copies into bounded waves
- [#228090](https://github.com/openclaw/openclaw/pull/228090) test: remove unused backup and config fixture defaults
- [#228093](https://github.com/openclaw/openclaw/pull/228093) refactor(gateway): reuse RPC response checks in server method tests
- [#226674](https://github.com/openclaw/openclaw/pull/226674) fix(memory): retire remaining Dreaming jobs and diary controls on upgrade
- [#227918](https://github.com/openclaw/openclaw/pull/227918) refactor(codex): centralize assigned run checks in the native subagent monitor
- [#228084](https://github.com/openclaw/openclaw/pull/228084) fix(ui): show context size only from the reply's own snapshot
- [#228087](https://github.com/openclaw/openclaw/pull/228087) fix(ci): wait for local agent signal readiness
- [#228091](https://github.com/openclaw/openclaw/pull/228091) fix(qa): keep performance samples from failing during Node cache writes
- [#228089](https://github.com/openclaw/openclaw/pull/228089) perf(tokenjuice): skip full whitespace scans for ordinary shell output
- [#228085](https://github.com/openclaw/openclaw/pull/228085) test: remove entailed checks and an unused UI fixture field
- [#223171](https://github.com/openclaw/openclaw/pull/223171) fix: keep Retry from sending a failed message into a reset chat
- [#228080](https://github.com/openclaw/openclaw/pull/228080) fix: keep automation alerts from losing their delivery result during a cron reload
- [#226571](https://github.com/openclaw/openclaw/pull/226571) feat: unlink a claw from OpenClaw ID even when its computer is offline
- [#228069](https://github.com/openclaw/openclaw/pull/228069) fix: stop silent audio from blocking Discord voice replies
- [#228078](https://github.com/openclaw/openclaw/pull/228078) test: remove unused private fixture inputs and returns
- [#227980](https://github.com/openclaw/openclaw/pull/227980) fix: keep session searches scoped to the requested agent
- [#228068](https://github.com/openclaw/openclaw/pull/228068) improve: explain waits before agent streams are ready
- [#228071](https://github.com/openclaw/openclaw/pull/228071) test: remove unused CLI input and redundant observer check
- [#228076](https://github.com/openclaw/openclaw/pull/228076) fix(ci): keep voice fallback checks independent of module loading
- [#228067](https://github.com/openclaw/openclaw/pull/228067) refactor(policy): distinguish exact and excluded findings in Doctor tests
- [#228063](https://github.com/openclaw/openclaw/pull/228063) fix: retry Git pack index cleanup after a storage lock
- [#227947](https://github.com/openclaw/openclaw/pull/227947) fix(ui): read reply model and usage counters from the Gateway
- [#227567](https://github.com/openclaw/openclaw/pull/227567) fix(test): preserve native popover Tab coverage on WebKit
- [#228061](https://github.com/openclaw/openclaw/pull/228061) improve(ui): avoid copying unchanged session rows during projection
- [#228057](https://github.com/openclaw/openclaw/pull/228057) fix(ci): load picker code before frame-blocked assertions
- [#228065](https://github.com/openclaw/openclaw/pull/228065) test: remove unused reference defaults and entailed checks
- [#228066](https://github.com/openclaw/openclaw/pull/228066) chore(i18n): refresh native locales
- [#228059](https://github.com/openclaw/openclaw/pull/228059) chore: retire the former Access plugin translation files
- [#228031](https://github.com/openclaw/openclaw/pull/228031) fix: let the Gateway restart when an agent uses another directory name
- [#228056](https://github.com/openclaw/openclaw/pull/228056) fix: let Knowledge finish its first index read after a prompt timeout
- [#228060](https://github.com/openclaw/openclaw/pull/228060) test: remove entailed UI and migration checks
- [#227384](https://github.com/openclaw/openclaw/pull/227384) fix(agent): make one-shot local runs collect or cancel their own work
- [#228055](https://github.com/openclaw/openclaw/pull/228055) refactor(gateway): share cancellation setup and settlement in agent tests
- [#228007](https://github.com/openclaw/openclaw/pull/228007) fix(agents): hold child status rows until the requester run ends
- [#218858](https://github.com/openclaw/openclaw/pull/218858) fix(whatsapp): keep queued messages while the account reconnects
- [#228021](https://github.com/openclaw/openclaw/pull/228021) fix(whatsapp): prevent empty DM allowlists when setting up a separate phone
- [#228054](https://github.com/openclaw/openclaw/pull/228054) fix(ci): stop assigning plugin labels to leftover locale files
- [#226442](https://github.com/openclaw/openclaw/pull/226442) feat: open a remote claw on Mac by matching codes or using a recovery kit
- [#228049](https://github.com/openclaw/openclaw/pull/228049) test: remove redundant fixture paths and assertions
- [#228050](https://github.com/openclaw/openclaw/pull/228050) fix(ci): isolate pack eligibility checks from I/O timing

#### 🐛 New Issues
- [#228273](https://github.com/openclaw/openclaw/issues/228273) [Bug]: config set/unset and config.patch fail when removing items from nested arrays inside ID-keyed arrays while the Gateway is running `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#228242](https://github.com/openclaw/openclaw/issues/228242) [Bug]: Managed update leaves plugin convergence owed when running turns outlast the 60 s plugin drain budget `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬4
- [#228040](https://github.com/openclaw/openclaw/issues/228040) [Bug]: macOS app Reload does not clear stale WKWebView cache after Gateway update (Importing a module script failed.) `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `P0` `issue-rating: 🦪 silver shellfish` 💬4
- [#228218](https://github.com/openclaw/openclaw/issues/228218) [Bug]: Update restart exhausts 325s shutdown deadline waiting on prepared-models `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬4
- [#228348](https://github.com/openclaw/openclaw/issues/228348) [Feature]: voice-call: optional processing sound while the agent is thinking `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#228117](https://github.com/openclaw/openclaw/issues/228117) [Bug]: Gateway update check leaves multi-GB tmp_pack files in shallow Git checkouts `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:other` 💬3
- [#227993](https://github.com/openclaw/openclaw/issues/227993) [Bug]: 2026.12.15 idle gateway relaunches sqlite-archive.worker --openclaw-sqlite-cold-preparation every 1–2 s; ~40% of a core, no sessions archived, survives restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬3
- [#227667](https://github.com/openclaw/openclaw/issues/227667) Update failure: outcome (2026.12.14) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-info` 💬3
- [#228189](https://github.com/openclaw/openclaw/issues/228189) Android Voice Wake: no detection cue, bare wake word ignored, reply neither shown nor spoken `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#228267](https://github.com/openclaw/openclaw/issues/228267) [Bug]: exec completion replies are dropped (chatId=unknown) under per-account-channel-peer Telegram DMs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:message-loss` 💬2
- [#228373](https://github.com/openclaw/openclaw/issues/228373) [Bug]: /model <provider/model>@<profile> rejects valid auth profiles for aliased providers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#228413](https://github.com/openclaw/openclaw/issues/228413) [Bug]: /tools drops unauthorized feedback on Control UI/native commands and leaks usage text before authorization `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#228328](https://github.com/openclaw/openclaw/issues/228328) [Bug]: Session-controller claim release has no timeout — an abandoned run wedges mailbox.claim permanently `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#228372](https://github.com/openclaw/openclaw/issues/228372) Compaction: warm-request (request-boundary) path sends full toolset; summary replies ending in a tool call abort compaction `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#228268](https://github.com/openclaw/openclaw/issues/228268) [Bug]: Cron setup times out before runner entry across 11 trigger-gated current-session jobs after Gateway readiness `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬2
- [#228135](https://github.com/openclaw/openclaw/issues/228135) [Bug]: Audio transcripts render four different ways in the Control UI `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬2
- [#228344](https://github.com/openclaw/openclaw/issues/228344) Update failure: staging (2026.12.12) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬2
- [#228360](https://github.com/openclaw/openclaw/issues/228360) [Bug]: Claude CLI returns HTTP 400 third-party usage in fresh sessions on 2026.12.15 and 2026.12.16 `bug` `regression` `P1` `clawsweeper:no-new-fix-pr` 💬2
- [#228112](https://github.com/openclaw/openclaw/issues/228112) [Bug]: Codex Code Mode dynamic exec calls are projected twice into the session transcript `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬2
- [#228389](https://github.com/openclaw/openclaw/issues/228389) [Bug]: Codex transcript checkpoint retries the same failed write on every flush, and on a large session each retry exhausts the shared SQLite worker heap `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬2
- [#228363](https://github.com/openclaw/openclaw/issues/228363) [Feature]: List OpenClaw in the Android share sheet for a chat export (ZIP and plain text) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-live-repro` 💬2
- [#228210](https://github.com/openclaw/openclaw/issues/228210) [Bug]: sessions cleanup runs out of worker heap (512 MB) on an agent with ~2,800 dispatch sessions: systemPromptReport snapshots loaded all at once `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#228064](https://github.com/openclaw/openclaw/issues/228064) [Feature]: Let plugins contribute processes to a chat Processes panel `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#228233](https://github.com/openclaw/openclaw/issues/228233) [Bug]: iOS Search can drop a new page when the automation limit is full and the query is unchanged `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#228164](https://github.com/openclaw/openclaw/issues/228164) Idle reset carries an unbounded-age, mid-exchange six-message tail into the fresh window, with no config to disable it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#228028](https://github.com/openclaw/openclaw/issues/228028) [Bug]: update --dry-run passes but the real update fails on service-file permission checks `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#228095](https://github.com/openclaw/openclaw/issues/228095) [Feature]: feat(web-search): allow disabling webSearch per plugin or excluding providers from auto-detect failover `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬2
- [#227905](https://github.com/openclaw/openclaw/issues/227905) [Bug]: Codex cannot resume a chat when completed tool exchanges from another thread exceed the history allowance `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#228020](https://github.com/openclaw/openclaw/issues/228020) Cron failure-alert silently lost when delivery coincides with config hot-reload; 'unknown' status suppresses fallback `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-info` 💬2
- [#227825](https://github.com/openclaw/openclaw/issues/227825) [Bug]: After `npm i -g openclaw@<newer>` on a managed install without a Gateway service, `openclaw update --dry-run` previews a downgrade to the channel version, but `openclaw update` applies the installed version `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#227929](https://github.com/openclaw/openclaw/issues/227929) Update failure: outcome (2026.12.15) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#227724](https://github.com/openclaw/openclaw/issues/227724) [Feature]: Let browser Talk revise earlier draft words from one continuous audio stream `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#227752](https://github.com/openclaw/openclaw/issues/227752) [Feature]: Warn on local plugin install when runtime dependencies are missing `P3` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#227658](https://github.com/openclaw/openclaw/issues/227658) [Bug]: Incognito memory-fork privacy check fails after communication binding changes `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬2
- [#228479](https://github.com/openclaw/openclaw/issues/228479) A failed hot reload leaves every agent unable to reply until the deferred restart (~3 min) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#228467](https://github.com/openclaw/openclaw/issues/228467) [Bug]: Long sessions crash the Gateway when a stale-projection checkpoint reads a whole transcript into the 512 MiB storage worker `bug` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#228463](https://github.com/openclaw/openclaw/issues/228463) [Bug]: Dreaming diary model call bypasses before_model_request and other model hooks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228469](https://github.com/openclaw/openclaw/issues/228469) [Bug]: Windows CLI commands are several times slower from a non-elevated terminal when the Gateway runs as the unattended (S4U) task `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#228459](https://github.com/openclaw/openclaw/issues/228459) [Bug]: A daemon started from an ordinary exec inherits the secret egress proxy settings and silently loses network access when the launching command exits `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#228336](https://github.com/openclaw/openclaw/issues/228336) [Bug]: Active Memory blocks on trigger recall even when no indexed memories have triggers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#228452](https://github.com/openclaw/openclaw/issues/228452) Telegram turns text after Markdown tables and lists into extra rows and list items `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228362](https://github.com/openclaw/openclaw/issues/228362) [Bug]: Downloading a file from a long chat reads the whole transcript every time `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228219](https://github.com/openclaw/openclaw/issues/228219) [Bug]: Active-context dependency query rescans every custom entry in a session's history on each turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#228448](https://github.com/openclaw/openclaw/issues/228448) Gateway logs don't say who changed a cron job or the config `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228423](https://github.com/openclaw/openclaw/issues/228423) [Bug]: Failed Advisor reviews are logged twice as lane task errors `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228377](https://github.com/openclaw/openclaw/issues/228377) Update page polls wait on update-run reconciliation when no update is running `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228440](https://github.com/openclaw/openclaw/issues/228440) SubQ Snap 1.3 is missing from the Decision model catalog `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228235](https://github.com/openclaw/openclaw/issues/228235) [Feature]: Show which step makes a slow sessions.files request slow `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#228278](https://github.com/openclaw/openclaw/issues/228278) [Feature]: Read independent GitHub PR detail sections in parallel and log slow github.detail reads `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228434](https://github.com/openclaw/openclaw/issues/228434) [Bug]: openclaw update still fails at validating when an unrelated non-root system unit runs from an inaccessible private directory `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#228270](https://github.com/openclaw/openclaw/issues/228270) Meeting transcript list and reader wait for unrelated state database writes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228288](https://github.com/openclaw/openclaw/issues/228288) [Bug]: Finished subagent runs are not saved when the session read queue stays full for more than 2 seconds `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228416](https://github.com/openclaw/openclaw/issues/228416) Control UI: “Sending…” replaces the message footer during a slow send `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#228188](https://github.com/openclaw/openclaw/issues/228188) [Bug]: Files panel of a long chat rebuilds its file list on every open `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228221](https://github.com/openclaw/openclaw/issues/228221) Chat history reads every large compaction summary on SQLite just to get its size `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228410](https://github.com/openclaw/openclaw/issues/228410) [Bug]: Gemma 4 control-token prefix (`<channel|>`) defeats NO_REPLY detection; `<channel|>NO_REPLY` is delivered to the channel `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227742](https://github.com/openclaw/openclaw/issues/227742) iOS chat silently omits failed reply attachments `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228398](https://github.com/openclaw/openclaw/issues/228398) [Feature]: Control UI: one short label for a correction waiting during a reply `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#228395](https://github.com/openclaw/openclaw/issues/228395) [Bug]: deep_research source titles keep web_fetch's EXTERNAL_UNTRUSTED_CONTENT markers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228391](https://github.com/openclaw/openclaw/issues/228391) [Feature]: Explicit public job and post source for portable deep research `P3` 💬1
- [#228351](https://github.com/openclaw/openclaw/issues/228351) Don't stall Auto-review when the agent runs on ACP `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228263](https://github.com/openclaw/openclaw/issues/228263) [Feature]: Name the code that queued a slow session write `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228370](https://github.com/openclaw/openclaw/issues/228370) [Bug]: openclaw sessions says the Gateway is unreachable after you remove a model provider `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228369](https://github.com/openclaw/openclaw/issues/228369) voice-call: scope realtime voice sessions per callId and pass calling agentId to createBridge `P2` `impact:session-state` 💬1
- [#228354](https://github.com/openclaw/openclaw/issues/228354) [Bug]: Reused tool-call id is replayed under two different ids on an OpenAI-compatible route `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228356](https://github.com/openclaw/openclaw/issues/228356) [Bug]: Stopping a Claude CLI run shows its text twice in web chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228346](https://github.com/openclaw/openclaw/issues/228346) [Bug]: Changes badge refresh rescans the whole working tree on large checkouts, then discards the result `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228342](https://github.com/openclaw/openclaw/issues/228342) [Bug]: saving or updating an API key via a provider alias fails with 'belongs to another sign-in' `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228335](https://github.com/openclaw/openclaw/issues/228335) updater: rescue profile using $include prematurely commits primary profile's staged update `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228315](https://github.com/openclaw/openclaw/issues/228315) [Bug]: Attached MCP clients cannot react or list emoji in their own Telegram chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#228331](https://github.com/openclaw/openclaw/issues/228331) [Bug]: macOS arm64 Gateway reaches 2.2–2.5 GiB RSS at startup with 27–31 workers on 2026.12.18-beta.2 `P2` `impact:other` 💬1
- [#228329](https://github.com/openclaw/openclaw/issues/228329) [Bug]: Restart-resume notice is always recorded as a failed delivery (retention prefix doesn't match its id) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228312](https://github.com/openclaw/openclaw/issues/228312) [Bug]: Control UI dictation deadlocks on "Partial dictation recovered" with non-functional Insert button after IndexedDB/sessionStorage revision skew `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#228308](https://github.com/openclaw/openclaw/issues/228308) Automatic request-boundary compaction reaches before_model_request as a normal turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#228305](https://github.com/openclaw/openclaw/issues/228305) [Bug]: Google decision_evaluate picks OAuth over saved API key (credentials-unavailable), and @profile pinning throws DecisionContractError `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228284](https://github.com/openclaw/openclaw/issues/228284) [Bug]: Microsoft Teams directory returns two peers for --limit 1 when an address matches different users `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228290](https://github.com/openclaw/openclaw/issues/228290) [Bug]: acpx agy-contained.ts only symlinks legacy antigravity-oauth-token, missing agy 1.6.1's antigravity-oauth-token-unified on headless Linux `P1` `clawsweeper:needs-live-repro` `impact:auth-provider` `issue-rating: 🐚 platinum hermit` 💬1
- [#228276](https://github.com/openclaw/openclaw/issues/228276) [Feature]: Group repeated tool updates in Matrix direct messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#228269](https://github.com/openclaw/openclaw/issues/228269) [Bug]: Control UI reconnects leave device-identity Web Lock requests queued after socket close `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#228275](https://github.com/openclaw/openclaw/issues/228275) [Bug]: acpx per-turn native-tools-reattach restarts persistent ACP workers every turn, adding 17-65s startup latency and breaking prompt caching `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228261](https://github.com/openclaw/openclaw/issues/228261) [Bug]: Discord directory searches miss matches after the first 200 servers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228257](https://github.com/openclaw/openclaw/issues/228257) [Bug]: Dashboard gallery splits one local date across groups when daylight saving time changes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228248](https://github.com/openclaw/openclaw/issues/228248) [Bug]: Codex login skips browser OAuth fallback when device-code sign-in is disabled for the account `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228249](https://github.com/openclaw/openclaw/issues/228249) [Bug]: Slack directory lookup misses a member by ID, even with the documented prefix `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228245](https://github.com/openclaw/openclaw/issues/228245) [Feature]: Show native reports in chat without pinning them to a dashboard `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228243](https://github.com/openclaw/openclaw/issues/228243) [Bug]: macOS: `gateway health` shows OK while non-PTY exec reports an unlaunchable Node runtime after Homebrew upgrade `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228237](https://github.com/openclaw/openclaw/issues/228237) [Bug]: path set writes infinity when inserting an overflowing number into YAML `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228223](https://github.com/openclaw/openclaw/issues/228223) [Bug]: TUI drops a reply that says "(no output)" when streaming finishes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228216](https://github.com/openclaw/openclaw/issues/228216) [Bug]: Google Meet reports “no” for unknown late arrivals and early departures `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228205](https://github.com/openclaw/openclaw/issues/228205) Let the agent RPC take toolsAllow, lightContext and timeoutSeconds like cron `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#228200](https://github.com/openclaw/openclaw/issues/228200) [Bug]: Feishu group search misses the only matching chat with --limit 1 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228197](https://github.com/openclaw/openclaw/issues/228197) Shared MCP OAuth sign-in fails with "MCP sign-in could not be started" for a spec-compliant server (works in Claude Code) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:auth-provider` 💬1
- [#228195](https://github.com/openclaw/openclaw/issues/228195) Images wait until the next turn in running ACP chats `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228184](https://github.com/openclaw/openclaw/issues/228184) [Bug]: Knowledge maintenance runs twice per scheduled minute when Lord Howe clocks go back `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228183](https://github.com/openclaw/openclaw/issues/228183) [Bug]: Opening the diff of a session whose worktree was removed shows truncated restore guidance `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#228088](https://github.com/openclaw/openclaw/issues/228088) [Bug]: Control UI drops the visible reply just before chat final, jumping back to older messages `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#228178](https://github.com/openclaw/openclaw/issues/228178) Browser SSRF: wildcard allowedHostnames (*.domain) never skip the private-network check, so matched private hosts stay blocked `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228171](https://github.com/openclaw/openclaw/issues/228171) [Bug]: Copying a tool diff in chat turns omitted lines into blank context `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228166](https://github.com/openclaw/openclaw/issues/228166) [Bug]: Agents CLI hides session scopes on routing bindings `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228159](https://github.com/openclaw/openclaw/issues/228159) Knowledge "Learn from Memory" Scribe: `knowledge_memory_import_progress` is missing for agents on the Claude subscription (`claude-cli` runtime), not the Anthropic API `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227831](https://github.com/openclaw/openclaw/issues/227831) Discord channel restart aborts already-adopted in-flight turns `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227737](https://github.com/openclaw/openclaw/issues/227737) Hot-reloading an unrelated plugin restarts native-command channels (Discord, Telegram, Slack, Mattermost) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#228157](https://github.com/openclaw/openclaw/issues/228157) [Feature]: Official way to retire a superseded deferred session-import receipt when the retained original is permanently unavailable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228151](https://github.com/openclaw/openclaw/issues/228151) [Bug]: Outgoing attachment rewrite leaves the SQLite transcript index marked dirty above 4,000 rows `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228154](https://github.com/openclaw/openclaw/issues/228154) [Bug]: Prompt-cache keep-warm prewarms miss the cache when a context engine owns compaction `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228149](https://github.com/openclaw/openclaw/issues/228149) [Bug]: Telegram delivery progress marks the photo after an album as a reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228140](https://github.com/openclaw/openclaw/issues/228140) [Bug]: Usage still shows All after the end date changes to yesterday `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228131](https://github.com/openclaw/openclaw/issues/228131) [Bug]: Built-in memory search misses 𠮷野 in a Japanese query `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228108](https://github.com/openclaw/openclaw/issues/228108) [Bug]: Control UI rejects its suggested snooze time when clocks go back `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228114](https://github.com/openclaw/openclaw/issues/228114) [Bug]: Shift+Up and Shift+Down move the highlighted model instead of selecting search text `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228019](https://github.com/openclaw/openclaw/issues/228019) Native locale refresh stores translations that no app resource uses `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228082](https://github.com/openclaw/openclaw/issues/228082) [Bug]: Control UI auto-scroll jumps a paragraph at a time during streaming replies `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#228086](https://github.com/openclaw/openclaw/issues/228086) [Feature]: Support GPT-Live-1.2 on the public Live API, including camera `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228081](https://github.com/openclaw/openclaw/issues/228081) [Bug]: Control UI briefly shows a blank transcript after the loading skeleton when switching chats `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#228077](https://github.com/openclaw/openclaw/issues/228077) [Docs Bug]: No page explains why an automation stops with "operator authority ... was refused" or how to restore it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228070](https://github.com/openclaw/openclaw/issues/228070) Scheduled turn into a session makes the session user auth pin strict (allowAuthProfileFallback:false), interactive turns of the same session fall back `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228073](https://github.com/openclaw/openclaw/issues/228073) Plugins never see after_tool_call for tools an ACP agent runs itself `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228072](https://github.com/openclaw/openclaw/issues/228072) deep_research (portable): complete() omits timeoutMs (30s host default) and model() swallows the original error -> zero findings `P2` `impact:ux-friction` 💬1
- [#228058](https://github.com/openclaw/openclaw/issues/228058) [Feature]: Review daily notes for durable memory changes after Dreaming removal `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228053](https://github.com/openclaw/openclaw/issues/228053) Cold storage maintenance runs every 60 s and starts one process per agent; please make the interval configurable (default hourly or daily) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228051](https://github.com/openclaw/openclaw/issues/228051) [Bug]: Control UI clips keyboard focus rings on tabs, terminal controls and chat search `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228042](https://github.com/openclaw/openclaw/issues/228042) Refreshing a task progress card switches the session to another model `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#228045](https://github.com/openclaw/openclaw/issues/228045) [Feature]: 1Password plugin: support more than one service account (per-item or per-vault token) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228032](https://github.com/openclaw/openclaw/issues/228032) fix(media): inbound filenames containing #, ?, or % fail to project and return 404 in Control UI media endpoint `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228029](https://github.com/openclaw/openclaw/issues/228029) [Bug]: update status writes a Doctor capture directory and suggests a cleanup `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#228030](https://github.com/openclaw/openclaw/issues/228030) [Bug]: login-github-copilot says "No provider plugins found" when the plugin is blocked by plugins.allow `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228000](https://github.com/openclaw/openclaw/issues/228000) Browser interactive snapshots omit native disclosure controls and color pickers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227994](https://github.com/openclaw/openclaw/issues/227994) secrets: masked credential prompt can't deliver to services (allow env-kind requests or file materialisation) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227786](https://github.com/openclaw/openclaw/issues/227786) [Bug]: WhatsApp shows literal asterisks when bold touches Chinese or Japanese text `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227989](https://github.com/openclaw/openclaw/issues/227989) Mattermost sends to `group:<channel-id>` fail because the target is looked up as a channel name `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227987](https://github.com/openclaw/openclaw/issues/227987) iMessage catchup can skip a failed message when its timestamp is earlier than another failed message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227991](https://github.com/openclaw/openclaw/issues/227991) Sessions archive and delete reject agents configured only on the remote Gateway `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227973](https://github.com/openclaw/openclaw/issues/227973) Signal container: one failed receive handler drops later messages already received over WebSocket `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227969](https://github.com/openclaw/openclaw/issues/227969) [Bug]: Active CLI progress labels stay clipped after widening the terminal `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227839](https://github.com/openclaw/openclaw/issues/227839) [Bug]: macOS app mistakes a NAT host's Tailscale status for its own `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#227771](https://github.com/openclaw/openclaw/issues/227771) update repair marks a pending --no-restart activation as abandoned after 30 minutes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227955](https://github.com/openclaw/openclaw/issues/227955) Prompt-cache drop warnings hide baseline age across unmeasured turns and do not label deliberate rebuilds or tool repins `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227942](https://github.com/openclaw/openclaw/issues/227942) [Bug]: Discord receipts report rich forum and media thread starters as text `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227946](https://github.com/openclaw/openclaw/issues/227946) [Feature]: Per-agent picker visibility so internal worker agents stay spawnable but out of direct-chat pickers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#227939](https://github.com/openclaw/openclaw/issues/227939) Rate-limited GitHub lookups are reported as "this PR is not yours", sending users to a full-write maintainer for a permission that was never checked `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#227934](https://github.com/openclaw/openclaw/issues/227934) [Bug]: Mattermost delivery receipts label text-only follow-up posts as media or cards `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227936](https://github.com/openclaw/openclaw/issues/227936) google-meet: camera tiles (video-only elements) still block speaker routing after #183894 `P1` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#227924](https://github.com/openclaw/openclaw/issues/227924) [Feature]: Allow Rewind and branch switching for active cloud sessions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227921](https://github.com/openclaw/openclaw/issues/227921) [Bug]: status --deep classifies explicit unconfigured channels as WARN instead of OFF `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227925](https://github.com/openclaw/openclaw/issues/227925) [Bug]: memory-wiki ChatGPT import rejects conversations.json saved with a UTF-8 BOM `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227888](https://github.com/openclaw/openclaw/issues/227888) Historical SQL and transcript profiling instructions point at the wrong checkout `bug` `docs` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#227690](https://github.com/openclaw/openclaw/issues/227690) [Docs Bug]: Uninstall docs say `openclaw uninstall --all` refuses while an old Linux service runs; 2026.12.15 does not check `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227776](https://github.com/openclaw/openclaw/issues/227776) feat(agents): extend the pending-update background: true hint to Codex, ACPX and Copilot `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227907](https://github.com/openclaw/openclaw/issues/227907) Prompt-cache drop warnings falsely report a history rewrite on stored token counts after transcript reload 💬1
- [#227890](https://github.com/openclaw/openclaw/issues/227890) [Bug]: Image inspection cannot open a local screenshot that read finds with the same name `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227883](https://github.com/openclaw/openclaw/issues/227883) [Feature]: Optional regional voice locale for Google Live Talk `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227863](https://github.com/openclaw/openclaw/issues/227863) [Bug]: Memory Wiki reports false corrections from later paragraphs in imported ChatGPT replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227866](https://github.com/openclaw/openclaw/issues/227866) [Bug]: /tts audio silently drops text after the first line `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227843](https://github.com/openclaw/openclaw/issues/227843) Performance runbook points to a transcript sizing command that fails on current source `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227856](https://github.com/openclaw/openclaw/issues/227856) cli: openclaw transcripts path silently ignores conflicting --dir/--metadata/--transcript flags `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227854](https://github.com/openclaw/openclaw/issues/227854) cli: openclaw mcp add silently drops mismatched stdio/HTTP flags `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227849](https://github.com/openclaw/openclaw/issues/227849) [Bug]: Session observer flushes stale streamed drafts after visible terminal replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227844](https://github.com/openclaw/openclaw/issues/227844) LanceDB `memory_forget` claims GDPR compliance, but forgotten memories stay on disk with no way to purge them `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#227840](https://github.com/openclaw/openclaw/issues/227840) Team Reports collects unpublished (embargoed) GitHub security advisories into reports and summaries `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#227836](https://github.com/openclaw/openclaw/issues/227836) docs(channels): document --limit on openclaw channels dead-letters list `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227828](https://github.com/openclaw/openclaw/issues/227828) Onboarding choice text stays left-aligned in the RTL Control UI `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227832](https://github.com/openclaw/openclaw/issues/227832) A host blocked for `web_fetch` is still fetched through `firecrawl_scrape`, despite its documented target-safety parity `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227834](https://github.com/openclaw/openclaw/issues/227834) docs(models): document --status-json, --status-plain, and --agent on bare openclaw models `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227822](https://github.com/openclaw/openclaw/issues/227822) MXC `workspaceAccess: "rw"` can never launch: core creates the protected skill folders that MXC then refuses `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227816](https://github.com/openclaw/openclaw/issues/227816) Configured channel owner can't change an owner-authorized automation's prompt or trigger from chat ("Current authenticated requester authority is required") `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227758](https://github.com/openclaw/openclaw/issues/227758) [Bug]: Scheduled Gateway restarts log nothing while waiting or forcing a restart, and startup logs omit interrupted foreground shell calls `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227818](https://github.com/openclaw/openclaw/issues/227818) [Bug]: Agent exec IO isolation throttles all exec to ~3 MB/s on a rotational (HDD-backed) disk, with no tuning knob; doctor and gateway status --deep time out (2026.12.15) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227745](https://github.com/openclaw/openclaw/issues/227745) [Bug]: Release validation counts a Git worktree lock pattern as an environment variable `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227749](https://github.com/openclaw/openclaw/issues/227749) [Bug]: Stale assertion counts block release qualification `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#227806](https://github.com/openclaw/openclaw/issues/227806) Non-blocking `sessions_send` follow-up to a persistent ACP session: parent gets no completion notice (and no progress) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227763](https://github.com/openclaw/openclaw/issues/227763) [Bug]: Blank usage-footer messages posted when a follow-up turn yields silently `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#227748](https://github.com/openclaw/openclaw/issues/227748) Stacked `command builtin cd` skips the exec working-directory guard, so Allow Always saves a grant for the wrong binary `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#227743](https://github.com/openclaw/openclaw/issues/227743) Strict release check rejects a stale OpenAI replay branching allowance `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227729](https://github.com/openclaw/openclaw/issues/227729) [Bug]: Codex finalization rejects a short request when the mirrored expanded prompt exceeds 512 KiB `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227731](https://github.com/openclaw/openclaw/issues/227731) Cron exec approvals mask the command but show credentials in the standing-grant scope `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#227718](https://github.com/openclaw/openclaw/issues/227718) Request-too-large (413) recovery: follow-ups `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227711](https://github.com/openclaw/openclaw/issues/227711) Update failure: gateway-recovery-verification (2026.9.8) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#227695](https://github.com/openclaw/openclaw/issues/227695) [Docs Bug]: Telnyx noise suppression docs tell stable users to set telnyx.noiseSuppression, which 2026.12.15 rejects `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227705](https://github.com/openclaw/openclaw/issues/227705) Antigravity plain-text subscription quota warning skips model fallback `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227692](https://github.com/openclaw/openclaw/issues/227692) [Docs Bug]: Cron page says operator.write lets owners edit jobs; 2026.12.15 requires operator.admin `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227691](https://github.com/openclaw/openclaw/issues/227691) [Docs Bug]: web_fetch page says sandboxed agents get the same providers; 2026.12.15 excludes third-party fetch plugins `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227689](https://github.com/openclaw/openclaw/issues/227689) [Docs Bug]: Knowledge docs say weekly consolidation is scheduled automatically; 2026.12.15 schedules nothing until an administrator turns it on `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227688](https://github.com/openclaw/openclaw/issues/227688) [Docs Bug]: Requesty docs name requesty-free as default and requesty-oauth as sign-in, but 2026.12.15 has no requesty-oauth choice and defaults to claude-sonnet-5-5 `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227699](https://github.com/openclaw/openclaw/issues/227699) [Feature]: Give plugin tools a host-verified reference to the single inbound message that started the run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227686](https://github.com/openclaw/openclaw/issues/227686) [Docs Bug]: Google docs name gemini-4-carbon as default and gemini-omni as video model, but 2026.12.15 sets up gemini-4-argon and has no Omni video model `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227679](https://github.com/openclaw/openclaw/issues/227679) cron add silently accepts blank --wake and uses the default wake mode `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227678](https://github.com/openclaw/openclaw/issues/227678) [Docs Bug]: Docs tell stable users to set agents.entries.<id>.publicCard, which 2026.12.15 rejects `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227668](https://github.com/openclaw/openclaw/issues/227668) [Feature]: Let administrators replace the built-in participation guidance in group chats (including `room_event` turns) `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#227670](https://github.com/openclaw/openclaw/issues/227670) [Bug]: Gateway usage.cost silently falls back to UTC on unsupported date modes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#227665](https://github.com/openclaw/openclaw/issues/227665) [Bug]: browser CLI rejects UTF-8 BOM-prefixed JSON files for batch and fill `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227660](https://github.com/openclaw/openclaw/issues/227660) [Bug]: agents list reports no explicit routing rules when a bound channel plugin is unavailable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227643](https://github.com/openclaw/openclaw/issues/227643) cron.runs returns main history when an explicit agent ID cannot be normalized `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227647](https://github.com/openclaw/openclaw/issues/227647) apply_patch silently appends at EOF when an implicit update starts with blank context `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228232](https://github.com/openclaw/openclaw/issues/228232) [Docs/resource idea] Optional unpaid community footnote for readers exploring third-party API trial credits alongside hosted/custom model providers? `clawsweeper:intake:docs`

#### 🔒 Closed Issues
- [#216827](https://github.com/openclaw/openclaw/issues/216827) [Bug]: Control UI panel fails with "unknown session catalog: pi" — sessions.catalog.list advertises a catalog that sessions.catalog.resolve rejects
- [#206817](https://github.com/openclaw/openclaw/issues/206817) Knowledge Scribe can silently skip direct Telegram chats on a single-user Gateway
- [#227608](https://github.com/openclaw/openclaw/issues/227608) update recover rejects updater-created macOS user-owned symlinked immutable install
- [#196169](https://github.com/openclaw/openclaw/issues/196169) [Bug]: before_agent_finalize never sees the settled-tool finalization answer, so an unfinished turn is delivered as done
- [#196006](https://github.com/openclaw/openclaw/issues/196006) [Feature]: Keep Talk conversational during long-running work
- [#228242](https://github.com/openclaw/openclaw/issues/228242) [Bug]: Managed update leaves plugin convergence owed when running turns outlast the 60 s plugin drain budget
- [#186914](https://github.com/openclaw/openclaw/issues/186914) [Bug]: Slack delayed sessions_send completion creates a thread for a top-level request (2026.10.8)
- [#198506](https://github.com/openclaw/openclaw/issues/198506) [Bug]: Mac Control UI offers "Update now" for an app-managed Gateway; clicking it shows "Update error: Managed by OpenClaw.app"
- [#196275](https://github.com/openclaw/openclaw/issues/196275) Update failure: [redacted-command] (2026.10.10)
- [#196191](https://github.com/openclaw/openclaw/issues/196191) Update failure: not-recorded (2026.11.2)
- [#196182](https://github.com/openclaw/openclaw/issues/196182) Update failure: global-install-failed (2026.9.4)
- [#196035](https://github.com/openclaw/openclaw/issues/196035) Update failure: package-update (2026.10.10)
- [#196018](https://github.com/openclaw/openclaw/issues/196018) Update failure: package-update (2026.11.1)
- [#195874](https://github.com/openclaw/openclaw/issues/195874) Update failure: update (2026.10.5)
- [#195861](https://github.com/openclaw/openclaw/issues/195861) Update failure: global-install-failed (2026.9.4)
- [#225073](https://github.com/openclaw/openclaw/issues/225073) bug(config): `openclaw config schema` emits $ref to #/$defs/* but never includes a $defs object
- [#228117](https://github.com/openclaw/openclaw/issues/228117) [Bug]: Gateway update check leaves multi-GB tmp_pack files in shallow Git checkouts
- [#213369](https://github.com/openclaw/openclaw/issues/213369) [Bug]: Gateway-generated systemd drop-ins (tmpdir/user-owned-node/user-node-path) created group-writable, later blocking update's own unsafe-permissions check
- [#227993](https://github.com/openclaw/openclaw/issues/227993) [Bug]: 2026.12.15 idle gateway relaunches sqlite-archive.worker --openclaw-sqlite-cold-preparation every 1–2 s; ~40% of a core, no sessions archived, survives restart
- [#225308](https://github.com/openclaw/openclaw/issues/225308) [Bug]: Updating from extended-stable with a foreground Gateway refuses `database-migration-owner-live` only after ~2 minutes of download and staging; the dry-run gives no warning
- [#227552](https://github.com/openclaw/openclaw/issues/227552) [Bug]: 2026.12.4+ update fails at `validating` with SERVICE_DEFINITION_SEALED [foreign-owner] for a root-owned systemd user unit/drop-in, instead of skipping the refresh as documented
- [#196314](https://github.com/openclaw/openclaw/issues/196314) [Feature]: Discord: treat follow-ups in a thread the bot answered in as implicit mentions
- [#196285](https://github.com/openclaw/openclaw/issues/196285) [Docs Bug]: Gateway health reference omits its RPC timeout and startup distinction
- [#196231](https://github.com/openclaw/openclaw/issues/196231) Advisor reviews cron-spawned sub-agents, sessions_send turns and Workboard workers as user runs
- [#196185](https://github.com/openclaw/openclaw/issues/196185) [Docs Bug]: DNS setup reference omits the separate Gateway publishing configuration
- [#196162](https://github.com/openclaw/openclaw/issues/196162) IRC: replies to messages arrive with raw Markdown (**bold**, [label](url), code fences)
- [#196160](https://github.com/openclaw/openclaw/issues/196160) openclaw status crashes with a stack trace when the gateway token is "${VAR}" and the variable is unset
- [#196104](https://github.com/openclaw/openclaw/issues/196104) [Docs Bug]: Retired HEARTBEAT.md guide omits intentional file retention
- [#196102](https://github.com/openclaw/openclaw/issues/196102) fix(android): retry Wear TextToSpeech initialization after transient startup failure
- [#196101](https://github.com/openclaw/openclaw/issues/196101) fix(android): decode HTML entities in inline progress tag attributes
- [#196098](https://github.com/openclaw/openclaw/issues/196098) config set writes null holes into arrays for out-of-range indexes
- [#196087](https://github.com/openclaw/openclaw/issues/196087) fix(android): split fenced code language info string on any whitespace
- [#196068](https://github.com/openclaw/openclaw/issues/196068) fix(android): show unavailable fallback when inline widget resolver is not ready
- [#196031](https://github.com/openclaw/openclaw/issues/196031) sqlite-wal: call /sbin/mount by absolute path on darwin and fail closed on malformed or missing output
- [#196016](https://github.com/openclaw/openclaw/issues/196016) [Android] OnboardingFlow: Additional features toggle omits Expanded/Collapsed stateDescription
- [#196008](https://github.com/openclaw/openclaw/issues/196008) [Android] ChatBrowserCard: collapsed browser preview overlay lacks contentDescription and Button role
- [#196007](https://github.com/openclaw/openclaw/issues/196007) [Android] SidebarAttention: attention preview button omits Expanded/Collapsed stateDescription
- [#195993](https://github.com/openclaw/openclaw/issues/195993) [Android] WorkspaceFilesScreen: workspace entry rows omit Folder/File accessibility semantics
- [#195958](https://github.com/openclaw/openclaw/issues/195958) [Bug]: MCP OAuth UI sign-in rejects HTTPS loopback callback with Executor
- [#195947](https://github.com/openclaw/openclaw/issues/195947) Android: Threads layout toggle omits Compact/Detailed stateDescription semantics
- [#195941](https://github.com/openclaw/openclaw/issues/195941) Android: AndroidPermissionSnapshot ignores app-wide notification blocking in NotificationManagerCompat
- [#195940](https://github.com/openclaw/openclaw/issues/195940) Android: inline chat audio seek Slider omits accessible label
- [#195938](https://github.com/openclaw/openclaw/issues/195938) Android: device.apps omits disabled launcher apps/components even when includeDisabled=true
- [#195937](https://github.com/openclaw/openclaw/issues/195937) Android: installed skill switches omit skill names from accessibility contentDescription
- [#195925](https://github.com/openclaw/openclaw/issues/195925) Android: message information timestamp buttons omit expanded/collapsed accessibility semantics
- [#195914](https://github.com/openclaw/openclaw/issues/195914) Android: image viewer Reset zoom control omits current zoom percentage from accessibility stateDescription
- [#195910](https://github.com/openclaw/openclaw/issues/195910) [Bug]: triage automation never clears `stale` or `clawsweeper:needs-info` after the reporter answers
- [#195904](https://github.com/openclaw/openclaw/issues/195904) Android: custom wake-phrase matcher strips Unicode combining marks and splits words at marks
- [#195896](https://github.com/openclaw/openclaw/issues/195896) Android: Delayed failed session rename from a retired gateway connection overwrites current gateway chat error
- [#195882](https://github.com/openclaw/openclaw/issues/195882) Android: Manual Refresh chat does not reconcile interactive questions
- [#195881](https://github.com/openclaw/openclaw/issues/195881) Android: Sidebar Pages, catalog host, and workspace disclosure buttons omit expanded/collapsed accessibility state
- [#195872](https://github.com/openclaw/openclaw/issues/195872) Feature request: a per-agent way to declare "this agent never delegates" (`subagents.role: "leaf"`)
- [#195869](https://github.com/openclaw/openclaw/issues/195869) [Bug]: Model probes hide their refusal reason when the gateway is running
- [#195863](https://github.com/openclaw/openclaw/issues/195863) Android: Native Talk speech playback continues at full volume during duckable audio focus loss
- [#195854](https://github.com/openclaw/openclaw/issues/195854) Chat composer: Space-committing an IME composition drops the committed word and resets the caret to column 1
- [#195826](https://github.com/openclaw/openclaw/issues/195826) android: remote deletion of the selected chat falls back to main without stopping active or pending Listen speech
- [#195816](https://github.com/openclaw/openclaw/issues/195816) android: native Talk and PTT retry speech-service quota errors after 600ms instead of 15s cooldown
- [#228373](https://github.com/openclaw/openclaw/issues/228373) [Bug]: /model <provider/model>@<profile> rejects valid auth profiles for aliased providers
- [#228413](https://github.com/openclaw/openclaw/issues/228413) [Bug]: /tools drops unauthorized feedback on Control UI/native commands and leaks usage text before authorization
- [#228112](https://github.com/openclaw/openclaw/issues/228112) [Bug]: Codex Code Mode dynamic exec calls are projected twice into the session transcript
- [#228389](https://github.com/openclaw/openclaw/issues/228389) [Bug]: Codex transcript checkpoint retries the same failed write on every flush, and on a large session each retry exhausts the shared SQLite worker heap
- [#228210](https://github.com/openclaw/openclaw/issues/228210) [Bug]: sessions cleanup runs out of worker heap (512 MB) on an agent with ~2,800 dispatch sessions: systemPromptReport snapshots loaded all at once
- [#228028](https://github.com/openclaw/openclaw/issues/228028) [Bug]: update --dry-run passes but the real update fails on service-file permission checks
- [#227825](https://github.com/openclaw/openclaw/issues/227825) [Bug]: After `npm i -g openclaw@<newer>` on a managed install without a Gateway service, `openclaw update --dry-run` previews a downgrade to the channel version, but `openclaw update` applies the installed version
- [#227929](https://github.com/openclaw/openclaw/issues/227929) Update failure: outcome (2026.12.15)
- [#202331](https://github.com/openclaw/openclaw/issues/202331) gateway status exits 0 when the Gateway is unreachable, so readiness checks built on it report success on a dead Gateway
- [#224944](https://github.com/openclaw/openclaw/issues/224944) [Bug]: After a failed update trial rolls back, `openclaw doctor` refuses the restored release's own state and says to restore a backup
- [#204454](https://github.com/openclaw/openclaw/issues/204454) onboard --modern --agent-name "" silently creates the default "main" agent instead of rejecting the empty name
- [#227752](https://github.com/openclaw/openclaw/issues/227752) [Feature]: Warn on local plugin install when runtime dependencies are missing
- [#226020](https://github.com/openclaw/openclaw/issues/226020) [Bug]: skills/plugins install --force permanently deletes input source directory or archive when it lies inside the install target
- [#227084](https://github.com/openclaw/openclaw/issues/227084) [Bug]: Idle Gateway starts a Node.js process per agent every minute even when all chats are recent
- [#227489](https://github.com/openclaw/openclaw/issues/227489) update: --channel dev --sha <older> restarts without downgrade confirmation
- [#227658](https://github.com/openclaw/openclaw/issues/227658) [Bug]: Incognito memory-fork privacy check fails after communication binding changes
- [#226159](https://github.com/openclaw/openclaw/issues/226159) memory forget --session silently deletes all subsequent content to EOF after a plain Session ID line
- [#214618](https://github.com/openclaw/openclaw/issues/214618) Code Mode store stays full for the rest of a long chat because guests cannot find keys to delete
- [#228362](https://github.com/openclaw/openclaw/issues/228362) [Bug]: Downloading a file from a long chat reads the whole transcript every time
- [#228423](https://github.com/openclaw/openclaw/issues/228423) [Bug]: Failed Advisor reviews are logged twice as lane task errors
- [#228377](https://github.com/openclaw/openclaw/issues/228377) Update page polls wait on update-run reconciliation when no update is running
- [#227491](https://github.com/openclaw/openclaw/issues/227491) [Bug]: Planned Knowledge prompt budget skips are logged at ERROR as hook failures
- [#228235](https://github.com/openclaw/openclaw/issues/228235) [Feature]: Show which step makes a slow sessions.files request slow
- [#227355](https://github.com/openclaw/openclaw/issues/227355) [Bug]: Discord message search refusal names no channel to retry with
- [#228278](https://github.com/openclaw/openclaw/issues/228278) [Feature]: Read independent GitHub PR detail sections in parallel and log slow github.detail reads
- [#228270](https://github.com/openclaw/openclaw/issues/228270) Meeting transcript list and reader wait for unrelated state database writes
- [#228288](https://github.com/openclaw/openclaw/issues/228288) [Bug]: Finished subagent runs are not saved when the session read queue stays full for more than 2 seconds
- [#228188](https://github.com/openclaw/openclaw/issues/228188) [Bug]: Files panel of a long chat rebuilds its file list on every open
- [#228221](https://github.com/openclaw/openclaw/issues/228221) Chat history reads every large compaction summary on SQLite just to get its size
- [#227742](https://github.com/openclaw/openclaw/issues/227742) iOS chat silently omits failed reply attachments
- [#228263](https://github.com/openclaw/openclaw/issues/228263) [Feature]: Name the code that queued a slow session write
- [#228369](https://github.com/openclaw/openclaw/issues/228369) voice-call: scope realtime voice sessions per callId and pass calling agentId to createBridge
- [#228331](https://github.com/openclaw/openclaw/issues/228331) [Bug]: macOS arm64 Gateway reaches 2.2–2.5 GiB RSS at startup with 27–31 workers on 2026.12.18-beta.2
- [#227507](https://github.com/openclaw/openclaw/issues/227507) Antigravity ACP preflight fails when agy stores OAuth token in system keyring
- [#201437](https://github.com/openclaw/openclaw/issues/201437) [Bug]: Subagent registry holds the SQLite writer while waiting for initial host admission
- [#227309](https://github.com/openclaw/openclaw/issues/227309) [Feature]: Let macOS users switch an app-managed Gateway to npm without rebuilding the installation
- [#228019](https://github.com/openclaw/openclaw/issues/228019) Native locale refresh stores translations that no app resource uses
- [#228072](https://github.com/openclaw/openclaw/issues/228072) deep_research (portable): complete() omits timeoutMs (30s host default) and model() swallows the original error -> zero findings
- [#227566](https://github.com/openclaw/openclaw/issues/227566) [Bug]: Control UI cross-root Tab test fails in WebKit
- [#127868](https://github.com/openclaw/openclaw/issues/127868) [Bug]: Delivery recovery consumes retries before WhatsApp is ready
- [#218143](https://github.com/openclaw/openclaw/issues/218143) [Bug]: openclaw sessions may request a models.list catalog for a synthetic acpx provider
- [#227839](https://github.com/openclaw/openclaw/issues/227839) [Bug]: macOS app mistakes a NAT host's Tailscale status for its own
- [#227771](https://github.com/openclaw/openclaw/issues/227771) update repair marks a pending --no-restart activation as abandoned after 30 minutes
- [#225514](https://github.com/openclaw/openclaw/issues/225514) Group mention followed by ! is misrouted to Bash
- [#227888](https://github.com/openclaw/openclaw/issues/227888) Historical SQL and transcript profiling instructions point at the wrong checkout
- [#227690](https://github.com/openclaw/openclaw/issues/227690) [Docs Bug]: Uninstall docs say `openclaw uninstall --all` refuses while an old Linux service runs; 2026.12.15 does not check
- [#227776](https://github.com/openclaw/openclaw/issues/227776) feat(agents): extend the pending-update background: true hint to Codex, ACPX and Copilot
- [#227907](https://github.com/openclaw/openclaw/issues/227907) Prompt-cache drop warnings falsely report a history rewrite on stored token counts after transcript reload
- [#227843](https://github.com/openclaw/openclaw/issues/227843) Performance runbook points to a transcript sizing command that fails on current source
- [#216841](https://github.com/openclaw/openclaw/issues/216841) [Bug]: Codex turns list every deferred MCP tool name in the developer instructions (~18k tokens per request on large MCP setups)
- [#225593](https://github.com/openclaw/openclaw/issues/225593) [Bug]: Agents file API refuses the identity document written from a supported avatar
- [#227059](https://github.com/openclaw/openclaw/issues/227059) cron.update silently drops explicitly invalid payload fields (model, thinking, fallbacks, toolsAllow, cwd, input, allowUnsafeExternalContent) so the job keeps running with the old value
- [#226608](https://github.com/openclaw/openclaw/issues/226608) [Bug]: Tlon replies are reported as posted to another thread, so they are missing from the chat history
- [#224028](https://github.com/openclaw/openclaw/issues/224028) [Docs Bug]: CLI command tree omits agents and sessions subcommands
- [#224029](https://github.com/openclaw/openclaw/issues/224029) [Docs Bug]: implicitMentions reader lists omit Signal and LINE
- [#226746](https://github.com/openclaw/openclaw/issues/226746) [Docs Bug]: agentsapi page omits the hosted network policy (openai_host.network)
- [#226755](https://github.com/openclaw/openclaw/issues/226755) [Docs Bug]: Gateway protocol event catalog omits seven emitted events
- [#226817](https://github.com/openclaw/openclaw/issues/226817) [Docs Bug]: transcripts tool parameters undocumented on CLI reference page
- [#227758](https://github.com/openclaw/openclaw/issues/227758) [Bug]: Scheduled Gateway restarts log nothing while waiting or forcing a restart, and startup logs omit interrupted foreground shell calls
- [#226816](https://github.com/openclaw/openclaw/issues/226816) [Docs Bug]: models.authStatus and models.authLogout missing from operator methods reference
- [#226733](https://github.com/openclaw/openclaw/issues/226733) security audit misses the Podman init-path bind conflict when the backend id uses mixed case
- [#226819](https://github.com/openclaw/openclaw/issues/226819) [Docs Bug]: acpx plugin reference page omits all config keys
- [#226692](https://github.com/openclaw/openclaw/issues/226692) [Docs Bug]: Browser config page presents the retired ssrfPolicy.allowPrivateNetwork key as a supported alias
- [#227214](https://github.com/openclaw/openclaw/issues/227214) [Bug]: Windows Gateway stalls 300s and is SIGKILLed after system-agent runs: deleted openclaw-planner temp dir floods owned-directory-observation with rename events
- [#227745](https://github.com/openclaw/openclaw/issues/227745) [Bug]: Release validation counts a Git worktree lock pattern as an environment variable
- [#227749](https://github.com/openclaw/openclaw/issues/227749) [Bug]: Stale assertion counts block release qualification
- [#226999](https://github.com/openclaw/openclaw/issues/226999) Skills lint and status hide references that cannot be stat'ed
- [#225848](https://github.com/openclaw/openclaw/issues/225848) [Bug]: agents bind/unbind/set-identity/sessions/delete silently target a different agent when the id is partially rewritten
- [#227633](https://github.com/openclaw/openclaw/issues/227633) Control UI startup JavaScript exceeds its build budget
- [#217127](https://github.com/openclaw/openclaw/issues/217127) [Bug]: A parent can lose an interrupted subagent's result because its completion turn has no receipt
- [#227220](https://github.com/openclaw/openclaw/issues/227220) Gmail ingest excerpt and CLI error line can end in a lone surrogate when the 300-unit cut splits an emoji
- [#225337](https://github.com/openclaw/openclaw/issues/225337) [Docs]: Schema history pages label agent schemas 25–48 and state schemas 21–42 as "Unreleased" though they shipped in tagged releases
- [#227743](https://github.com/openclaw/openclaw/issues/227743) Strict release check rejects a stale OpenAI replay branching allowance
- [#227522](https://github.com/openclaw/openclaw/issues/227522) [Bug]: Knowledge plugin load reports the memory_import_progress session action schema as not JSON-compatible
- [#226166](https://github.com/openclaw/openclaw/issues/226166) [Bug]: Default reset can erase the workspace or agent database inside the credentials directory
- [#225159](https://github.com/openclaw/openclaw/issues/225159) [Bug]: infer image edit silently overwrites its input file when --output is adjusted
- [#227380](https://github.com/openclaw/openclaw/issues/227380) [Bug]: openclaw update to 2026.12.14 fails at candidate-doctor: "shared state database inspection was interrupted" (healthy DB)

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 274,608 · **Open issues:** 57,710 · **Last push:** <1h ago

On December 19, 2026, Hermes Agent released version canary.20261219T064340Z-v1.0.7, enhancing its capabilities with updates tailored for macOS on Apple Silicon. Despite no merged pull requests in the last 24 hours, several new issues emerged, notably the request for a pagination feature to load older messages (issue #173342) and the introduction of one-shot argument-bound confirmations for sensitive tool calls (issue #173053). Additionally, a critical bug was reported, indicating that the `/api/files/download` function resolves an agent’s container path incorrectly (issue #173345), highlighting the need for prompt attention to these operational challenges.

#### 🚀 New Releases
- [canary.20261219T064340Z-v1.0.7](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261219T064340Z-v1.0.7) Hermes Agent canary canary.20261219T064340Z-v1.0.7

#### 🐛 New Issues
- [#173342](https://github.com/NousResearch/hermes-agent/issues/173342) Webapp: no pagination to load older messages (limit=500&order=latest) + chats split into sessions at compaction `type/bug` `comp/gateway` `tool/file` `P2` 💬4
- [#173053](https://github.com/NousResearch/hermes-agent/issues/173053) [Feature]: Approvals: one-shot, argument-bound confirmations and full operation preview for sensitive tool calls `type/security` `comp/agent` `comp/tools` `area/config` 💬3
- [#173356](https://github.com/NousResearch/hermes-agent/issues/173356) gateway attach --start --json emits nothing and overruns --timeout under load; desktop retries into a fork storm `type/bug` `comp/cli` `comp/gateway` `P2` 💬3
- [#173005](https://github.com/NousResearch/hermes-agent/issues/173005) [Bug] Manually restored matrix extra never carries on win32: carry path forces importable=False, defeating its own installed-override rule (base extra is wheel-clean on Windows/py3.14) `type/bug` `comp/plugins` `platform/matrix` `P2` 💬2
- [#173357](https://github.com/NousResearch/hermes-agent/issues/173357) [Feature]: make the ty subprocess timeout configurable `type/feature` `comp/tools` `area/config` `P3` 💬2
- [#173345](https://github.com/NousResearch/hermes-agent/issues/173345) [Bug]: /api/files/download resolves an agent's container path in the gateway's own profile, not the one that owns the session `type/bug` `comp/cli` `comp/gateway` `P2` 💬2
- [#173410](https://github.com/NousResearch/hermes-agent/issues/173410) [Feature]: Desktop Voice Chat should follow you across sessions and keep listening in the background (offer to move the call on session switch) `type/feature` `tool/tts` `P3` `comp/desktop` 💬1
- [#173409](https://github.com/NousResearch/hermes-agent/issues/173409) [Bug]: Nous Portal ZDR-policy 404 is retried Nx instead of falling back — new wording does not match _PROVIDER_POLICY_BLOCKED_PATTERNS `type/bug` `comp/agent` `tool/file` `provider/nous` 💬1
- [#173387](https://github.com/NousResearch/hermes-agent/issues/173387) [Feature]: google-workspace plugin (v0.3.0): the Calendar tools - secondary calendar target `type/feature` `comp/plugins` `area/auth` `area/config` 💬1
- [#173125](https://github.com/NousResearch/hermes-agent/issues/173125) Dashboard migration: supported path for a transient systemd unit? `type/docs` `comp/cli` `comp/gateway` `P3` 💬1
- [#173399](https://github.com/NousResearch/hermes-agent/issues/173399) [Bug]: Desktop: a tool call finished before a correction disappears when the chat is resumed and never comes back `type/bug` `tool/terminal` `P2` `comp/desktop` 💬1
- [#173398](https://github.com/NousResearch/hermes-agent/issues/173398) [Bug]: Desktop: after resuming a chat that had another correction, the earlier reply shows twice and the final answer appears above and below the correction `type/bug` `P2` `comp/desktop` `area/sessions` 💬1
- [#173395](https://github.com/NousResearch/hermes-agent/issues/173395) Desktop 1.0.7 (Windows): chat auto-scroll breaks with any non-default zoom; only 100% keeps stick-to-bottom working `type/bug` `P2` `comp/desktop` `area/streaming` 💬1
- [#173384](https://github.com/NousResearch/hermes-agent/issues/173384) Desktop plugin sources are re-downloaded on every Webapp load (no cache validators) `type/perf` `comp/cli` `P2` `comp/dashboard` 💬1
- [#173385](https://github.com/NousResearch/hermes-agent/issues/173385) Transcript directives show as raw text until their plugin registers (no placeholder during the initial plugin scan) `type/bug` `P2` `comp/desktop` `desktop/chat` 💬1
- [#173383](https://github.com/NousResearch/hermes-agent/issues/173383) [Bug]: Webapp tab title falls back to "Hermes" for Bot Chats and gateway sessions `type/bug` `tool/file` `P3` `comp/desktop` 💬1
- [#173343](https://github.com/NousResearch/hermes-agent/issues/173343) [Bug]: Desktop voice chat: streamed TTS (speak-stream) clicks during playback; raw provider stream and non-streamed audio are clean `type/bug` `tool/tts` `P2` `comp/desktop` 💬1
- [#173301](https://github.com/NousResearch/hermes-agent/issues/173301) [Bug]: Desktop (sealed payload) gateway plist pins a stale pre-Desktop Node from ~/.hermes/tools/facts.json; status reports current `type/bug` `comp/cli` `comp/gateway` `P2` 💬1
- [#173327](https://github.com/NousResearch/hermes-agent/issues/173327) Voice-Input (Diktat) im Desktop: Aufnahme laeuft weiter nach 'Stop', Text verschwindet, Button-Zustaende springen `type/bug` `tool/tts` `P2` `comp/desktop` 💬1
- [#173415](https://github.com/NousResearch/hermes-agent/issues/173415) [Feature]: Add HTTP cert support to the `hermes webapp` instead of relying to proxy software. `type/feature` `comp/cli` `area/config` `P3`
- [#173413](https://github.com/NousResearch/hermes-agent/issues/173413) [Bug]: computer_use coordinate clicks are not bound to the capture they came from (cua-driver capture_id unused) `type/bug` `comp/tools` `P2`
- [#173407](https://github.com/NousResearch/hermes-agent/issues/173407) [Bug]: In desktop voice chat, the mute button mutes the assistant instead of just my mic `type/bug` `tool/tts` `P2` `comp/desktop`
- [#173406](https://github.com/NousResearch/hermes-agent/issues/173406) Provider plugin snapshots leave one bytecode folder per process in hermes-pycache (unbounded growth, ~2 GB/day) `type/bug` `comp/plugins` `P2`
- [#173403](https://github.com/NousResearch/hermes-agent/issues/173403) [Bug]: Windows: gateway start/restart/update bypass the Scheduled Task, leaving the gateway unsupervised until next logon `type/bug` `comp/cli` `P2` `area/install-update`

#### 🔒 Closed Issues
- [#147842](https://github.com/NousResearch/hermes-agent/issues/147842) [Bug]: `sessions prune --never-active` cannot reach auto-archived rows; `--include-archived` is ignored on that path
- [#170852](https://github.com/NousResearch/hermes-agent/issues/170852) Desktop/Webapp: reloading can lose a partial reply when an early correction repeats an old prompt

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,161 · **Open issues:** 13,235 · **Last push:** 2h ago

On December 20, 2026, vLLM focused on several important developments with significant progress in both features and bug fixes. Key merged pull requests include the addition of the meta-model Muse-Glimmer-1.5-30B and support for Mistral 5 NemoChonk Nano on DGX Spark. Bug fixes were also a highlight, addressing issues with mixed images and prompt embeddings in Qwen3-VL, as well as correcting problems related to attention mechanisms and CPU encoder cache saves. A notable new issue was reported concerning multi-slice FP8 LoRA kernels, where hardcoded pointer casts corrupt floating-point representations, disrupting non-quantized operations. Overall, the day reflected a mix of feature enhancements and important bug resolutions, ensuring the continued evolution of vLLM.

#### ✅ Merged PRs
- [#75897](https://github.com/vllm-project/vllm/pull/75897) [Recipe] Add meta-models/Muse-Glimmer-1.5-30B
- [#74744](https://github.com/vllm-project/vllm/pull/74744) [ROCm][Ergo] Ulysses attention on the token-sharded residual stream
- [#70083](https://github.com/vllm-project/vllm/pull/70083) [Security] Clear DeepStack scratch before preparing each batch
- [#74959](https://github.com/vllm-project/vllm/pull/74959) [Test][PCP] Verify Kimi-VL image prefix reuse with APC
- [#75409](https://github.com/vllm-project/vllm/pull/75409) [Bugfix][SparseMLA] Propagate pcp_partitioned and size _context_lens_cpu for PCP
- [#75268](https://github.com/vllm-project/vllm/pull/75268) [Docs] Add context parallel architecture design document
- [#75682](https://github.com/vllm-project/vllm/pull/75682) [Model] Mistral 5 NemoChonk Nano on DGX Spark and RTX Blackwell
- [#75731](https://github.com/vllm-project/vllm/pull/75731) [Feature][Multimodal] Support mm_device_do_normalize for BLIP-2
- [#75689](https://github.com/vllm-project/vllm/pull/75689) [CI] Fix full-CI image builds with the kernel symbol map on
- [#72680](https://github.com/vllm-project/vllm/pull/72680) [MM] Support mm_device_do_normalize for DeepSeek-OCR-2
- [#75484](https://github.com/vllm-project/vllm/pull/75484) [Recipe] Add PrimeIntellect/INTELLECT-4
- [#74504](https://github.com/vllm-project/vllm/pull/74504) [Model] Support Cloudflare/clef-2 on /v1/systemone
- [#75768](https://github.com/vllm-project/vllm/pull/75768) [Refactor][Attention] Remove dead code in attention and compilation
- [#75536](https://github.com/vllm-project/vllm/pull/75536) [Bugfix][EC] Skip prompt embeddings in CPU encoder cache saves
- [#48629](https://github.com/vllm-project/vllm/pull/48629) [Bugfix][Model] Fix missing Ministral3 query scaling with Transformers configs
- [#75729](https://github.com/vllm-project/vllm/pull/75729) [Bugfix][Model] Fix mixed images and prompt embeddings in Qwen3-VL and Cohere Compass
- [#75747](https://github.com/vllm-project/vllm/pull/75747) [ROCm][Docker] Bump AMD_KERNELS_TAG to v20261219.04+092b402
- [#73801](https://github.com/vllm-project/vllm/pull/73801) [Bugfix][Model] Run Nemotron Colembed with bidirectional attention

#### 🐛 New Issues
- [#75787](https://github.com/vllm-project/vllm/issues/75787) [Bug]: Multi-slice FP8 LoRA kernels hardcode float8e4nv pointer cast (corrupting float8_e5m2) and break non-quantized shrink `quantization` 💬4
- [#75802](https://github.com/vllm-project/vllm/issues/75802) [Feature]: [ROCm] Support Mistral 5 NemoChonk Nano on gfx942 (MI300X / MI325X) `feature request` `rocm` `mistral` 💬3
- [#75780](https://github.com/vllm-project/vllm/issues/75780) [Bug] `--reasoning-parser-plugin` not imported in GPU worker; DFlash drafter load fails with `KeyError: Reasoning parser '<plugin>' not found` `tool-calling` 💬3
- [#75895](https://github.com/vllm-project/vllm/issues/75895) [RFC][Rust Frontend][gRPC]: Stream batch iteration and workload statistics `rust` 💬2
- [#75772](https://github.com/vllm-project/vllm/issues/75772) [Bug]: quantize_fp8_maybe_pad_head_dim(skip_scale=True) clamps padded inputs but overflows to NaN when head_dim is already aligned 💬2
- [#75847](https://github.com/vllm-project/vllm/issues/75847) [RFC]: Reasoning-aware prefix-cache eviction `RFC` `tool-calling` `kv-cache-manager` 💬1
- [#75860](https://github.com/vllm-project/vllm/issues/75860) [Bug]: Gemma 4 attention_k_eq_v layers: compressed-tensors checkpoint with quantized q/k fails to load ('QKVParallelLinear' object has no attribute 'data') `quantization` 💬1
- [#75849](https://github.com/vllm-project/vllm/issues/75849) [Feature]: Support SupportsEagle3 (extract_hidden_states) and chat prompt_embeds on Mistral5ForCausalLM (NemoChonk-Nano) `mistral` 💬1
- [#75788](https://github.com/vllm-project/vllm/issues/75788) [Bug]: rms_norm_per_block_quant divides by zero when hidden_size / group_size > blockDim.x `quantization` 💬1
- [#75779](https://github.com/vllm-project/vllm/issues/75779) [Bug] Muse reasoning parser: `response_format` / structured outputs silently ignored for plain answers (reasoning never "ends" without a tool call) `structured-output` `tool-calling` 💬1
- [#75753](https://github.com/vllm-project/vllm/issues/75753) [RFC]: Group short suffixes by document for shared-prefix scoring with causal pooling `pooling` 💬1
- [#75730](https://github.com/vllm-project/vllm/issues/75730) [Bug]: runai_streamer load format silently accepts a checkpoint missing a tensor (no completeness check) 💬1
- [#75912](https://github.com/vllm-project/vllm/issues/75912) [Bug]: DFlash2 draft pass hits CUDA illegal memory access in startup warmup at the 512-request max_num_active_seqs cap (Muse-Glimmer-1.5 + #75696)
- [#75900](https://github.com/vllm-project/vllm/issues/75900) [Bug][Multimodal] GLM-4.6V video sampling misbehaves when the source fps is unknown `multi-modality` `glm`
- [#75894](https://github.com/vllm-project/vllm/issues/75894) [Bug]: DFlash-2 speculative decoding disables sliding-window KV eviction for Muse Glimmer 1.5 — KV capacity drops 14.2x -> ~2x at 1M context `speculative-decoding`
- [#75892](https://github.com/vllm-project/vllm/issues/75892) [Bug]: Rust frontend Qwen Coder tool parser fails on an empty `<tool_call></tool_call>` block, so `</tool_call>` leaks into `content` `tool-calling` `qwen` `rust`
- [#75887](https://github.com/vllm-project/vllm/issues/75887) [Bug]: granite-20b-fc streaming tool parser takes cubic time in the number of tool calls `tool-calling`
- [#75872](https://github.com/vllm-project/vllm/issues/75872) [Bug]: FP8 LoRA shrink and expand ignore 1D per-token activation scales (reuse a_scale[0] for all tokens)
- [#75867](https://github.com/vllm-project/vllm/issues/75867) [Feature]: Scope AllBlocksCleared to a medium and publish the CPU offload tier's reset
- [#75864](https://github.com/vllm-project/vllm/issues/75864) [Bug]: Adaptive verification startup profile crashes when max_num_seqs * (k + 1) > max_num_batched_tokens `bug`
- [#75853](https://github.com/vllm-project/vllm/issues/75853) [Bug]: --dcp-comm-backend flashinfer_a2a_fused (#69006) fails at startup with --moe-backend deep_gemm_mega_moe: "NCCL host communicator for group N not found"
- [#75852](https://github.com/vllm-project/vllm/issues/75852) [Bug]: Standalone CPU prompt logprobs fail on image tokens outside the output vocabulary `bug`
- [#75837](https://github.com/vllm-project/vllm/issues/75837) [Bug]: Kanana-V tokenizer encodes one token per character on Transformers v5
- [#75821](https://github.com/vllm-project/vllm/issues/75821) [Feature]: Support optional token selection in FusedRMSNormGated
- [#75786](https://github.com/vllm-project/vllm/issues/75786) [Bug]: Blockwise FP8 LoRA shrink/expand kernels can read out-of-bounds b_scale entries when N is not a multiple of BLOCK_N
- [#75806](https://github.com/vllm-project/vllm/issues/75806) [Performance]: [DSv4.1] SM90 (8× H800, TP8) decode regression after #74658: ITL 10.2 → 11.9 ms, single-stream −8% `performance` `deepseek`
- [#75797](https://github.com/vllm-project/vllm/issues/75797) [Docs] Feedback for `/en/stable/contributing/`
- [#75785](https://github.com/vllm-project/vllm/issues/75785) [RFC]: Arbitrary tree-verification hook for V2 BaseSpeculator plugins (Spancast reference implementation)
- [#75783](https://github.com/vllm-project/vllm/issues/75783) [Bug]: Connector cache reset crashes the engine while a HiSparse deferred async load is pending
- [#75778](https://github.com/vllm-project/vllm/issues/75778) [RFC][HiSparse] Share host KV capacity and reuse prefixes across local DP replicas
- [#75769](https://github.com/vllm-project/vllm/issues/75769) [Bug]: MiniCPM5 XML tool parser converts numeric strings to integers excluded by const or enum `bug` `tool-calling`
- [#75759](https://github.com/vllm-project/vllm/issues/75759) [Bug]: V2 warmup leaves KV connector disabled if a warmup step fails
- [#75750](https://github.com/vllm-project/vllm/issues/75750) [Performance] Benchmark short-query attention with shared KV pages across groups of requests
- [#75748](https://github.com/vllm-project/vllm/issues/75748) [Bug]: MultiConnector.get_finished_count() silently returns None when one child returns None
- [#75741](https://github.com/vllm-project/vllm/issues/75741) [Bug]: Quantization CUDA kernels (`scaled_fp8_quant`, `scaled_int8_quant`, `rms_norm_dynamic_per_token_quant`) silently poison CUDA stream with `cudaErrorInvalidValue` on empty (`num_tokens == 0`) batches `bug` `quantization`
- [#75740](https://github.com/vllm-project/vllm/issues/75740) [Bug]: `csrc/cache_kernels.cu` (`concat_and_cache_mla`, `convert_fp8`) silently poisons CUDA stream with `cudaErrorInvalidValue` on empty (`num_tokens == 0`) batches `bug`
- [#75739](https://github.com/vllm-project/vllm/issues/75739) [Bug]: `SwigluOAIAndMul.forward_cuda()` and `vllm._custom_ops.moe_sum()` silently poison CUDA stream with `cudaErrorInvalidValue` on empty (`num_tokens == 0`) batches `bug`
- [#75732](https://github.com/vllm-project/vllm/issues/75732) [Bug]: Weight cache restart raises `RuntimeError` on compressed-tensors `attn_head` KV cache scales: `.item()` on the per-head `_k_scale` `bug` `quantization`

#### 🔒 Closed Issues
- [#50587](https://github.com/vllm-project/vllm/issues/50587) [Feature]: Kimi K3 Performance Optimization
- [#49122](https://github.com/vllm-project/vllm/issues/49122) [Bug]: AriaForConditionalGeneration produces incoherent garbage output at tensor-parallel size > 1 (reproduces on CPU, no GPU/accelerator needed)
- [#68003](https://github.com/vllm-project/vllm/issues/68003) [Bug]: #67755 — Mistral tokenizer corrupts emoji/multibyte characters
- [#72253](https://github.com/vllm-project/vllm/issues/72253) [Feature]: Restore opt-in early stopping for beam search
- [#75772](https://github.com/vllm-project/vllm/issues/75772) [Bug]: quantize_fp8_maybe_pad_head_dim(skip_scale=True) clamps padded inputs but overflows to NaN when head_dim is already aligned
- [#75408](https://github.com/vllm-project/vllm/issues/75408) [Bug]: SparseMLACommonMetadataBuilder drops pcp_partitioned and undersizes _context_lens_cpu under PCP
- [#75535](https://github.com/vllm-project/vllm/issues/75535) [Bug]: CPU encoder cache fails on mixed image and prompt_embeds requests

### SGLang (`sgl-project/sglang`)

**Stars:** 40,028 · **Open issues:** 9,281 · **Last push:** <1h ago

On December 20, 2026, there were no new releases for SGLang, but a number of important pull requests were merged, enhancing performance and fixing critical issues. Notably, merged PRs included the replacement of pickle with MessagePack for improved multimodal IPC, a fix for the orphan leaks in disaggregation due to late `TransferInfo`, and a substantial performance improvement in handling logprob tensor copying during generation steps. Additionally, a new feature enabling the CLI to find Cookbook models by their short names was introduced. Among the newly raised issues, a significant bug was reported concerning the Phi-3-mini-4k-instruct model returning incoherent texts when using the aiter attention backend on MI300X, highlighting ongoing challenges with model compatibility.

#### ✅ Merged PRs
- [#58838](https://github.com/sgl-project/sglang/pull/58838) [Fix] multimodal: Replace pickle with MessagePack in MLLM IPC
- [#58401](https://github.com/sgl-project/sglang/pull/58401) [Fix] disaggregation: drop late TransferInfo for cleared rooms to prevent orphan leaks
- [#56483](https://github.com/sgl-project/sglang/pull/56483) [Fix] cuda-graph: Reset breakable graphs on cleanup and release the shared graph pool after its last holder
- [#59773](https://github.com/sgl-project/sglang/pull/59773) [Fix] test: Add __main__ entry to test_step_span_seq_lens.py
- [#59721](https://github.com/sgl-project/sglang/pull/59721) [Refactor] disagg: Group DCP planning and packing under common/dcp
- [#58982](https://github.com/sgl-project/sglang/pull/58982) [Feat] cli: Find Cookbook models by short names
- [#56300](https://github.com/sgl-project/sglang/pull/56300) [Fix] [XPU] models: Fix MiniMax-M2 qk-norm, Llama-4 vision detection, LTX-2 vocoder and diffusers video task type
- [#55760](https://github.com/sgl-project/sglang/pull/55760) [Fix] diffusion: Fix per-request cache-dit remount and reconfiguration
- [#59723](https://github.com/sgl-project/sglang/pull/59723) [Refactor] diffusion: Group unit tests by subsystem without changing CI coverage
- [#59761](https://github.com/sgl-project/sglang/pull/59761) [Feat] profiler: Emit step_lens spans for generation steps without a host copy of seq_lens
- [#59760](https://github.com/sgl-project/sglang/pull/59760) [Perf] logprob: Copy per-request selected-token logprob tensors to the host with their batch
- [#59755](https://github.com/sgl-project/sglang/pull/59755) [Perf] dp-attention: Materialize MLP-sync GPU token counts lazily, off decode graph replay
- [#59757](https://github.com/sgl-project/sglang/pull/59757) [Fix] logprob: Reject booleans in token_ids_logprob
- [#59756](https://github.com/sgl-project/sglang/pull/59756) [Perf] cuda_graph: Replay the full prefill graph for reads at selected prompt positions
- [#59753](https://github.com/sgl-project/sglang/pull/59753) [Fix] logprobs: Read the requested prompt positions after a prefix-cache hit or chunked prefill
- [#59560](https://github.com/sgl-project/sglang/pull/59560) [Fix] scheduler: Clear prompt positions on abort and keep multi-item rows in their own prefill batch
- [#59559](https://github.com/sgl-project/sglang/pull/59559) [Fix] logits_processor: Read the device from hidden_states in compute_logprobs_at_positions
- [#59605](https://github.com/sgl-project/sglang/pull/59605) [Fix] cuda_graph: Stage each replay's engram history rows in full prefill graphs
- [#59533](https://github.com/sgl-project/sglang/pull/59533) [Perf] small_copy: Compile one Triton kernel for every batch size
- [#53493](https://github.com/sgl-project/sglang/pull/53493) [Refactor] diffusion: Qwen3-VL text encoders keep only srt's implementation
- [#58734](https://github.com/sgl-project/sglang/pull/58734) [Perf] dllm: Generalize CPU-GPU overlap scheduling to LowConfidence, JointThreshold, Gemma4Renoise and new dllm algorithms
- [#59527](https://github.com/sgl-project/sglang/pull/59527) [CI] vlm: Scope SRT/diffusion routing, add vlm-test-cpu, trim unused builds
- [#57928](https://github.com/sgl-project/sglang/pull/57928) [Perf] multimodal: Preprocess Qwen-VL videos on one thread off the event loop
- [#59667](https://github.com/sgl-project/sglang/pull/59667) [Fix] web_search: Enforce Harmony constraints, parallel_tool_calls dispatch cap, and Exa cleanup
- [#56113](https://github.com/sgl-project/sglang/pull/56113) [Doc] kernels: fix diffusion RoPE table columns
- [#56120](https://github.com/sgl-project/sglang/pull/56120) [Doc] skills: Fix stale skill links after migration
- [#44129](https://github.com/sgl-project/sglang/pull/44129) [Fix] mm: encode a multimodal item once per request in chunked prefill
- [#59704](https://github.com/sgl-project/sglang/pull/59704) [Perf] disagg: Build NIXL copy ranges from NumPy runs
- [#59183](https://github.com/sgl-project/sglang/pull/59183) [Perf] diffusion: Reduce eager dispatch, Triton launch and Anima LoRA overhead
- [#53169](https://github.com/sgl-project/sglang/pull/53169) [Refactor] diffusion: Qwen3-VL text encoders run on srt's Qwen3LLMModel
- [#59471](https://github.com/sgl-project/sglang/pull/59471) [CI] diffusion: Stagger H100 and B200 server starts and split component checks
- [#58534](https://github.com/sgl-project/sglang/pull/58534) [Feat] diffusion: Add residency apply/commit/rollback and layerwise teardown
- [#59526](https://github.com/sgl-project/sglang/pull/59526) [CI] vlm: Offload small-VRAM, non-VLM, and non-per-commit tests off 1-gpu-large
- [#59525](https://github.com/sgl-project/sglang/pull/59525) [CI] h100-queue: Fail-fast before HF prefetch, auto-cancel early failures, and throttle diffusion shards
- [#57345](https://github.com/sgl-project/sglang/pull/57345) [Feat] moe: Enable FlashInfer MegaMoE on Rubin
- [#59436](https://github.com/sgl-project/sglang/pull/59436) [Feat] function_call: Support tools + response_format=json_schema via generic OrFormat structural tag
- [#52616](https://github.com/sgl-project/sglang/pull/52616) [Perf] [NPU] dcp: packed rank-major KV read, gather prime, and chunked context gathers
- [#55070](https://github.com/sgl-project/sglang/pull/55070) [Perf] [NPU] MiniMax-H3: Optimize video VAE normalization and RoPE
- [#54885](https://github.com/sgl-project/sglang/pull/54885) [Feat] kda: support a bf16 recurrent state in fused decode
- [#54070](https://github.com/sgl-project/sglang/pull/54070) [Fix] kimi-k3: Fix named tool_choice repeat loops, response escapes, and unbounded index regex
- [#57388](https://github.com/sgl-project/sglang/pull/57388) [Feat] entrypoints: Enable native web_search and web_fetch on /v1/messages
- [#58592](https://github.com/sgl-project/sglang/pull/58592) [Fix] sgl-router: fix decode hot-spotting and starvation under zero median load

#### 🐛 New Issues
- [#59561](https://github.com/sgl-project/sglang/issues/59561) [Bug][ROCm] Phi-3-mini-4k-instruct returns incoherent text with the aiter attention backend on MI300X (triton is fine) 💬3
- [#59541](https://github.com/sgl-project/sglang/issues/59541) [Bug] Default `attention_backend` auto-selects `flashinfer` for `head_dim=32` models (`BAAI/bge-small-en-v1.5`), crashing on first `encode()` with `FlashInfer Internal Error` + `SIGQUIT` 💬2
- [#59670](https://github.com/sgl-project/sglang/issues/59670) [Bug] Hybrid-SWA KV pool is sized without --dcp-size: gpt-oss-20b with --tp-size 4 --dcp-size 2 OOMs at start-up (pools take 2x their budget) 💬1
- [#59592](https://github.com/sgl-project/sglang/issues/59592) [RFC] SymmEP: Zero-Dependency Native NVLink P2P/NVLS Symmetric-Memory MoE EP All-to-All 💬1
- [#59591](https://github.com/sgl-project/sglang/issues/59591) [RFC] Declarative MoE Execution, Weight-Layout & Capacity Budget Planner 💬1
- [#59631](https://github.com/sgl-project/sglang/issues/59631) [RFC] Batch-size-adaptive draft_token_num for NgramVerifyInput / CustomSpecAlgo tree workers 💬1
- [#59766](https://github.com/sgl-project/sglang/issues/59766) [Bug] BaseFormatDetector streaming re-parses the whole buffer per chunk: qwen, llama3, mistral and trinity take ~9 s for a 16 KB tool argument
- [#59764](https://github.com/sgl-project/sglang/issues/59764) Mixed-length server-batch cache warming submits fewer tokens than requested
- [#59748](https://github.com/sgl-project/sglang/issues/59748) Uniform server-batch sweeps skip the per-rank KV capacity check
- [#59733](https://github.com/sgl-project/sglang/issues/59733) gpt-oss with --decode-context-parallel-size 2 on the Triton backend: every scheduler asserts "layer 0 writes window sub-pool swa, but the attention backend bundled write ids for []"
- [#59732](https://github.com/sgl-project/sglang/issues/59732) Steady-state peak output throughput counts max_tokens when streaming usage is disabled
- [#59719](https://github.com/sgl-project/sglang/issues/59719) Native batch benchmark reports success when a started row never finishes
- [#59710](https://github.com/sgl-project/sglang/issues/59710) PagedTokenToKVPoolAllocator's decode accounting assumes page_size > 1, and only the SWA allocator enforces it
- [#59709](https://github.com/sgl-project/sglang/issues/59709) Goodput can pass a TPOT SLO using max_tokens when streaming usage is disabled
- [#59693](https://github.com/sgl-project/sglang/issues/59693) [Feature] Restrict speculative sampling-mask probability reconstruction to requested rows
- [#59629](https://github.com/sgl-project/sglang/issues/59629) [NPU] [Roadmap] Muse Glimmer 1.5 (30B + DFlash-2) Day-0 Support & Optimization on Ascend 950 (arch35)
- [#59682](https://github.com/sgl-project/sglang/issues/59682) [Bug] HiCache multi-turn benchmark assigns seeded follow-ups in response-completion order
- [#59681](https://github.com/sgl-project/sglang/issues/59681) [Bug] Chat Completions web search cites the wrong page when a URL contains an apostrophe
- [#59668](https://github.com/sgl-project/sglang/issues/59668) [Bug] server_traffic treats the sglext_ids SSE event name as JSON and fails warmup
- [#59652](https://github.com/sgl-project/sglang/issues/59652) [Feature] Honor per-request sampling seeds in UNO speculative decoding
- [#59653](https://github.com/sgl-project/sglang/issues/59653) SM120: a transfer-ordering test measures CUDA's lazy module load, not the flush
- [#59651](https://github.com/sgl-project/sglang/issues/59651) [Feature] Honor per-request sampling seeds in UNO speculative decoding
- [#59633](https://github.com/sgl-project/sglang/issues/59633) [Bug] mxfp8_block_convert._ue8m0_to_fp32 misdecodes OCP MX E8M0 endpoint codes 0 and 255
- [#59632](https://github.com/sgl-project/sglang/issues/59632) [Bug] batch_invariant_ops Triton GEMMs ignore torch.backends.cuda.matmul.allow_tf32=False for FP32 inputs
- [#59621](https://github.com/sgl-project/sglang/issues/59621) [Bug] _quantize_k_cache_fast_kernel corrupts all-zero and tiny normal BF16 tiles to +448.0 when scale_ue8m0=False
- [#59601](https://github.com/sgl-project/sglang/issues/59601) [Bug] arm64-cpu: SIGSEGV in init_cpu_threads_env() when numa_node_of_cpu() returns -1 (Docker Desktop / non-NUMA VMs)
- [#59595](https://github.com/sgl-project/sglang/issues/59595) [Perf] DeepGEMM JIT runs inside the FlashInfer autotune window; startup time misattributed to MLA tuning
- [#59574](https://github.com/sgl-project/sglang/issues/59574) SM120 sparse GQA prefill test compares bitwise; fails on a real RTX 5060 Ti
- [#59548](https://github.com/sgl-project/sglang/issues/59548) [Bug] `sgl_kernel.fp8_scaled_mm`, `int8_scaled_mm`, `moe_sum_reduce`, and `fused_qk_norm_rope` crash or poison CUDA stream on empty (`M == 0`) batches
- [#59547](https://github.com/sgl-project/sglang/issues/59547) [Bug] `RMSNorm(has_weight=False)` assigns an unregistered CPU tensor instead of `register_buffer`, crashing after `.to("cuda", dtype)`
- [#59546](https://github.com/sgl-project/sglang/issues/59546) [Bug] `RMSNorm.forward_cuda()` ignores `fp32_residual=True`, crashing on `(bf16, fp32)` residual and silently returning `bf16` residual on `(bf16, bf16)`
- [#59545](https://github.com/sgl-project/sglang/issues/59545) [Bug] `Olmo2ForCausalLM` (and `Exaone4ForCausalLM`) overrides force `attention_backend="fa3"` on Ampere/Ada (`device_sm >= 80`) even with `kv_cache_dtype="fp8_e4m3"`, crashing with `SIGQUIT`
- [#59544](https://github.com/sgl-project/sglang/issues/59544) [Bug] `ModelConfig.__init__` crashes with unhandled `TypeError: 'NoneType' object is not subscriptable` when `hf_config.architectures` is missing/None
- [#59543](https://github.com/sgl-project/sglang/issues/59543) [Bug] `Gemma3RMSNorm.forward_cuda()` places `x.numel() == 0` guard after 2D/residual dispatch (dead code), and `GemmaRMSNorm` omits it — crashing with `CUDA_LAUNCH_INVALID_CONFIG` on empty batches
- [#59542](https://github.com/sgl-project/sglang/issues/59542) [Bug] `flashinfer_backend._safe_merge_state()` dispatches `head_dim=96` (`Phi-3.5-mini-instruct`) and `head_dim=80` (`StableLM-3B`) to FlashInfer `MergeState`, crashing with `Unsupported head_dim` + `SIGQUIT` on prefix-cache / chunked-prefill hits

#### 🔒 Closed Issues
- [#44835](https://github.com/sgl-project/sglang/issues/44835) [Bug] With `pause_generation(in_place)` then `pause_generation(abort)`, the server hangs until killed by watchdog
- [#45235](https://github.com/sgl-project/sglang/issues/45235) [Bug] qwen3_coder: one `strict: true` tool under tool_choice="auto" makes a non-strict zero-argument tool get invented arguments
- [#45224](https://github.com/sgl-project/sglang/issues/45224) Strict tool constraint fails the whole request when one tool schema does not compile
- [#38516](https://github.com/sgl-project/sglang/issues/38516) Diffusion CUDA JIT: rsqrt host/CRT clash burns tens of seconds before soft-fail (fail fast / skip on sm<80)
- [#45225](https://github.com/sgl-project/sglang/issues/45225) qwen3_coder structural tag triggers on the text `<tool_call>\n<function=`; use the `<tool_call>` token (xgrammar token_markers)
- [#47167](https://github.com/sgl-project/sglang/issues/47167) [Bug] Tools + JSON-schema format cannot be combined: Kimi-K3 returns 400, glm47 / DeepSeek silently drop tool calls and invent the answer (breaks Codex --output-schema)
- [#45467](https://github.com/sgl-project/sglang/issues/45467) [Bug] linker: Failed layer short-circuits the full completion barrier
- [#45342](https://github.com/sgl-project/sglang/issues/45342) [Bug] --log-requests-target <dir> loses request logs when --tokenizer-worker-num > 1 (workers share one hourly-rotated file)
- [#45310](https://github.com/sgl-project/sglang/issues/45310) [Bug] `--tokenizer-backend fastokens` deadlocks the HTTP server when a multimodal request arrives while a text request is being tokenized
- [#49454](https://github.com/sgl-project/sglang/issues/49454) [Feat] kda: run the Kimi-K3 fused FlashInfer decode on a BF16 SSM state (NVIDIA SM100/103)
- [#57560](https://github.com/sgl-project/sglang/issues/57560) [Bug] logsumexp: row_logsumexp_topk hangs on NaN logits and row_logsumexp swallows NaN normalizers
- [#59651](https://github.com/sgl-project/sglang/issues/59651) [Feature] Honor per-request sampling seeds in UNO speculative decoding

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 139,900 · **Open issues:** 3,249 · **Last push:** <1h ago

On December 20, 2026, the latest release of llama.cpp included version b13526, which introduced optimizations in the CUDA implementation, specifically grouping the Q heads for the indexed bias in the mma FA kernel on Turing and newer GPUs. Version b13525 addressed a performance issue by fixing the 1 + erf cancellation in the exact GELU function, resulting in a more efficient execution on CPUs. Significant merged features included CUDA optimizations for Q2_K to Q8_0 re-quantization and enhanced Vulcan support for bfloat16 activations and fused MoE expert kernels. Notably, a new issue was raised concerning a bug in Metal that leads to a substantial slowdown on eGPUs, highlighting ongoing challenges in performance across various hardware configurations.

#### 🚀 New Releases
- [b13526](https://github.com/ggml-org/llama.cpp/releases/tag/b13526) b13526
- [b13525](https://github.com/ggml-org/llama.cpp/releases/tag/b13525) b13525
- [b13524](https://github.com/ggml-org/llama.cpp/releases/tag/b13524) b13524
- [b13523](https://github.com/ggml-org/llama.cpp/releases/tag/b13523) b13523
- [b13522](https://github.com/ggml-org/llama.cpp/releases/tag/b13522) b13522
- [b13521](https://github.com/ggml-org/llama.cpp/releases/tag/b13521) b13521
- [b13520](https://github.com/ggml-org/llama.cpp/releases/tag/b13520) b13520
- [b13519](https://github.com/ggml-org/llama.cpp/releases/tag/b13519) b13519
- [b13518](https://github.com/ggml-org/llama.cpp/releases/tag/b13518) b13518
- [b13517](https://github.com/ggml-org/llama.cpp/releases/tag/b13517) b13517

#### ✅ Merged PRs
- [#35186](https://github.com/ggml-org/llama.cpp/pull/35186) sycl : add pragma to suppress compiler warning
- [#35166](https://github.com/ggml-org/llama.cpp/pull/35166) opencl: perf optimization for the decode GEMVs (q4_0 / q4_K split-K, tiled q4_K / q6_K heads, f16 GEMV for f32 weights)
- [#35055](https://github.com/ggml-org/llama.cpp/pull/35055) mtmd : transfer embeddings directly to llama_batch_ext
- [#34503](https://github.com/ggml-org/llama.cpp/pull/34503) opencl: perf optimization for the multi-query flash-attention decode: GQA ratio 3 at head size 128, K through an image on the X2E
- [#35149](https://github.com/ggml-org/llama.cpp/pull/35149) opencl: coopmat based flash attention on Adreno 850
- [#35146](https://github.com/ggml-org/llama.cpp/pull/35146) opencl: improve coopmat GEMMs for Adreno 850 (Q4_K plain layout, attention KQ/KQV, faster MoE)
- [#35163](https://github.com/ggml-org/llama.cpp/pull/35163) vocab : fix Unicode case splitting for GPT4O and TEKKEN
- [#33989](https://github.com/ggml-org/llama.cpp/pull/33989) metal : add BF16 operator support
- [#35144](https://github.com/ggml-org/llama.cpp/pull/35144) cuda: upcast Q3_K to Q8_0 on load for MMQ MMA path
- [#35171](https://github.com/ggml-org/llama.cpp/pull/35171) llama : validate pooling_type read from GGUF
- [#30821](https://github.com/ggml-org/llama.cpp/pull/30821) vulkan: avoid 8-bit vector pack/unpack, which miscompiles on multiple Qualcomm Adreno GPUs
- [#33995](https://github.com/ggml-org/llama.cpp/pull/33995) CUDA: group the Q heads for the indexed bias in the mma FA kernel on Turing and newer
- [#35117](https://github.com/ggml-org/llama.cpp/pull/35117) ggml : fix 1 + erf cancellation in the exact GELU
- [#35103](https://github.com/ggml-org/llama.cpp/pull/35103) CUDA: MMQ re-quant of q2_k to q8_0 on load
- [#34335](https://github.com/ggml-org/llama.cpp/pull/34335) vulkan: restore multi-token Q2_K matvec performance on Strix Halo
- [#34878](https://github.com/ggml-org/llama.cpp/pull/34878) vulkan: support MUL_MAT/MUL_MAT_ID with bfloat16 activations/dst and bfloat16 SET_ROWS
- [#33745](https://github.com/ggml-org/llama.cpp/pull/33745) vulkan: fused MoE expert kernels (gate+up, down + expert sum)
- [#34011](https://github.com/ggml-org/llama.cpp/pull/34011) vulkan: capture and reuse command buffers
- [#27183](https://github.com/ggml-org/llama.cpp/pull/27183) Vulkan : Fails the graph when device is lost instead of aborting
- [#35177](https://github.com/ggml-org/llama.cpp/pull/35177) model : avoid redundant SWA ggml_cont copies in inkling2
- [#35206](https://github.com/ggml-org/llama.cpp/pull/35206) models : enable NemoChonk recurrent rollback
- [#26460](https://github.com/ggml-org/llama.cpp/pull/26460) llama: re-create the KV cache when flash attention resolves to disabled (performance and layout bug)
- [#35218](https://github.com/ggml-org/llama.cpp/pull/35218) server: drop u8path()
- [#34276](https://github.com/ggml-org/llama.cpp/pull/34276) server : report allocated n_ctx as context_length in router /v1/models
- [#35195](https://github.com/ggml-org/llama.cpp/pull/35195) mtmd : use BF16 accumulation in the muse-glimmer graph
- [#34153](https://github.com/ggml-org/llama.cpp/pull/34153) vulkan: optimize scalar flash_attn for AMD RDNA
- [#34171](https://github.com/ggml-org/llama.cpp/pull/34171) vulkan: optimize small im2col rows
- [#34424](https://github.com/ggml-org/llama.cpp/pull/34424) vulkan: check batch offset alignment in the cm2 matmul fast path
- [#35170](https://github.com/ggml-org/llama.cpp/pull/35170) mtmd : fix Muse Glimmer video frame sampling to match Transformers
- [#34507](https://github.com/ggml-org/llama.cpp/pull/34507) vulkan : add narrow-N tile configs for RDNA 3/4 int8 MMQ
- [#35034](https://github.com/ggml-org/llama.cpp/pull/35034) vulkan: separate the codegen branch labels with semicolons
- [#34871](https://github.com/ggml-org/llama.cpp/pull/34871) vulkan: grow FA scratch buffer in larger steps
- [#34955](https://github.com/ggml-org/llama.cpp/pull/34955) tests: use the MUL_MAT fp4/fp8 tolerance for MUL_MAT_EPILOGUE
- [#34768](https://github.com/ggml-org/llama.cpp/pull/34768) CUDA: few-row MMQ for MXFP4
- [#35169](https://github.com/ggml-org/llama.cpp/pull/35169) opencl : fix group norm fusion and partial groups
- [#35112](https://github.com/ggml-org/llama.cpp/pull/35112) ui: move MCP into the settings, confirm turning it off, and retire four display settings
- [#35193](https://github.com/ggml-org/llama.cpp/pull/35193) vocab : initialize regex match outputs
- [#35160](https://github.com/ggml-org/llama.cpp/pull/35160) ci : move Intel Vulkan jobs to standalone workflow
- [#35118](https://github.com/ggml-org/llama.cpp/pull/35118) models : apply the attention output gate to the strided view, drop the cont
- [#35151](https://github.com/ggml-org/llama.cpp/pull/35151) ci : fix CI, do not use AMX and BF16 in the OpenVINO Windows job
- [#35148](https://github.com/ggml-org/llama.cpp/pull/35148) tests: fix CI, start the kv preempt requests together

#### 🐛 New Issues
- [#35199](https://github.com/ggml-org/llama.cpp/issues/35199) Misc. bug: Metal: shared buffers on eGPU (#17866) cause ~20x slowdown on RX 6800 eGPU `bug-unconfirmed` 💬2
- [#35179](https://github.com/ggml-org/llama.cpp/issues/35179) ggml-quants: IQ2/IQ3 quantizers map all exact zeros to +1, causing DC bias on MXFP4 models 💬2
- [#35207](https://github.com/ggml-org/llama.cpp/issues/35207) Feature Request: preread moe layers on moe-cache creation `enhancement` 💬1
- [#35211](https://github.com/ggml-org/llama.cpp/issues/35211) Misc. bug: muse glimmer thinking also when reasoning is off `bug-unconfirmed` 💬1
- [#35219](https://github.com/ggml-org/llama.cpp/issues/35219) Vulkan: shaders use 8-bit storage without checking storageBuffer8BitAccess, wrong results on Turnip Adreno 6xx 💬1
- [#35181](https://github.com/ggml-org/llama.cpp/issues/35181) Misc. bug: After compiling Vulkan, the description of the startup output information document is incorrect `bug-unconfirmed` 💬1
- [#35182](https://github.com/ggml-org/llama.cpp/issues/35182) Qwen4-35B-A3B (QSA): full graph reallocation on *every* prompt-processing ubatch with `--n-cpu-moe` (Vulkan); 0 reallocations without it 💬1
- [#35272](https://github.com/ggml-org/llama.cpp/issues/35272) CUDA: MMQ: add layout canaries for struct mmq_args to catch drift between mmq-config.cuh and out-of-tree mmq.cuh copies
- [#35271](https://github.com/ggml-org/llama.cpp/issues/35271) CUDA: harden FLASH_ATTN_EXT bias helpers against non-bias (e.g. I32) tensors in src[6]/src[7]
- [#35260](https://github.com/ggml-org/llama.cpp/issues/35260) Misc. bug: DFlash-2 draft acceptance drops from ~1.00 to ~0.30 once the prompt exceeds the draft's 2048-token sliding window (Muse Glimmer 1.5)
- [#35250](https://github.com/ggml-org/llama.cpp/issues/35250) Eval bug: Muse-Glimmer-1.5-30B sometimes emits broken tool_calls `bug-unconfirmed`
- [#35248](https://github.com/ggml-org/llama.cpp/issues/35248) Misc. bug: reasoning_budget_tokens + custom grammar on a thinking model samples from an all -INF distribution (HTTP 500 "Unexpected empty grammar stack") `bug-unconfirmed`
- [#35241](https://github.com/ggml-org/llama.cpp/issues/35241) Misc. bug: Quantized KV cache turns NaN rows into 0 for some types/backends (q8_0 on CUDA, q4_0/q5_0 on CUDA and CPU), inconsistent with q8_0 on CPU `bug-unconfirmed`
- [#35236](https://github.com/ggml-org/llama.cpp/issues/35236) gguf-hash : segfault on missing, empty, or malformed GGUF files
- [#35208](https://github.com/ggml-org/llama.cpp/issues/35208) Misc. bug: Grammar initialization OOM for transitive nullable left recursion with a suffix `bug-unconfirmed`
- [#35233](https://github.com/ggml-org/llama.cpp/issues/35233) Feature Request: faster on-demand row prefetch on macOS when the model file is on OpenZFS
- [#35232](https://github.com/ggml-org/llama.cpp/issues/35232) Misc. bug: CUDA: wide sparse FLASH_ATTN_EXT kernel (DKQ=256, 8x8) gives wrong results on RTX A5000 (sm_86)
- [#35222](https://github.com/ggml-org/llama.cpp/issues/35222) Refactor: [SYCL] merge FP32 and FP16 building in SYCL backend.
- [#35217](https://github.com/ggml-org/llama.cpp/issues/35217) Misc. bug: [WEB UI Bug]: Inability to discover models via HF (v1.2.0) `bug-unconfirmed`
- [#35215](https://github.com/ggml-org/llama.cpp/issues/35215) Metal (M1 Max): first decode batch after long prompt (>=64K) fails with Compute error ret=-3; MTP draft slot hangs after prefill completes
- [#35209](https://github.com/ggml-org/llama.cpp/issues/35209) Eval bug: [ggml-hexagon] Accuracy drift on long-context recall (2387 tokens) for MiniCPM5-15B-A2.5B Q4_K_M on Hexagon v73 (SM8550)
- [#35204](https://github.com/ggml-org/llama.cpp/issues/35204) Eval bug: SpacemiT CONT fast path reorders a transpose that is also reshaped (wrong Gemma3n prefill)
- [#35187](https://github.com/ggml-org/llama.cpp/issues/35187) Misc. bug: llama-server: response_format json_schema silently ignored for templates routed to the Kimi K2 handler

#### 🔒 Closed Issues
- [#27595](https://github.com/ggml-org/llama.cpp/issues/27595) Eval bug: loading SYCL with --fit doesn't fully account for memory usage, causing runtime overflow
- [#27076](https://github.com/ggml-org/llama.cpp/issues/27076) Eval bug: ggml_vulkan: device lost on Vulkan0
- [#30018](https://github.com/ggml-org/llama.cpp/issues/30018) gemma4 : decode -5% since #29622 (bisected to 0bb496db, Vulkan / Arc B580)
- [#31425](https://github.com/ggml-org/llama.cpp/issues/31425) --load-mode none - seems to me like is being ignored
- [#33862](https://github.com/ggml-org/llama.cpp/issues/33862) Eval bug: vulkan: Qwen4-35B-A3B (qwen4exp) outputs slash (////) spam on multi-GPU Polaris10 (7x RX 580) with split-mode=layer
- [#29908](https://github.com/ggml-org/llama.cpp/issues/29908) Vulkan: decode MUL_MAT_VEC ~5-7x slower in-model than isolated on Arc Pro B50
- [#30368](https://github.com/ggml-org/llama.cpp/issues/30368) Eval bug: qwen4exp (Qwen3.8-Flash-Next) with `--spec-type draft-mtp` + `--kv-unified` + `--parallel N>1` fails every request with `decode: Compute error`
- [#31104](https://github.com/ggml-org/llama.cpp/issues/31104) Eval bug: ggml-hexagon: vision encoder (mmproj/CLIP) output corrupted depending on image shape on HTP v75 — garbled transcription with repetition loop, correct on CPU
- [#31557](https://github.com/ggml-org/llama.cpp/issues/31557) Vulkan: Arc Pro B60 regression between 65840ed and 29c720e (tg128 20.1 -> 13.0 t/s, pp512 1117 -> 821 t/s)
- [#31629](https://github.com/ggml-org/llama.cpp/issues/31629) Misc. bug: The Vulkan coopmat_stage shared-memory budget undercounts the shader allocation
- [#34943](https://github.com/ggml-org/llama.cpp/issues/34943) Eval bug: Eval bug: ~2x slower generation and ~50% GPU utilisation with MTP + --split-mode tensor on 2 GPUs since #34202; LLAMA_SHARE_COMPUTE_BUFFERS=0 restores most of it
- [#34258](https://github.com/ggml-org/llama.cpp/issues/34258) Eval bug: Router mode: /v1/models reports top-level context_length as n_ctx_train (native max) instead of the allocated --ctx-size context
- [#34613](https://github.com/ggml-org/llama.cpp/issues/34613) Misc. bug: llama_sampler_init_grammar leaves non-EOG LLAMA_TOKEN_TYPE_CONTROL tokens unmasked at accepting states
- [#31651](https://github.com/ggml-org/llama.cpp/issues/31651) [Apple] Metal: tiled K-quant GEMM for 64-lane GPUs - 6.8x matmul, 2.7x prefill
- [#31659](https://github.com/ggml-org/llama.cpp/issues/31659) Misc. bug: llama-perplexity returns exit code 0 after failed evaluations
- [#31661](https://github.com/ggml-org/llama.cpp/issues/31661) Eval bug: model set to use gpu but still running on cpu
- [#31670](https://github.com/ggml-org/llama.cpp/issues/31670) Eval bug: GPU free memory discovery is incorrect in WSL2 on NVIDIA RTX Spark N1X laptops
- [#31676](https://github.com/ggml-org/llama.cpp/issues/31676) Compile bug: cannot build for spacemit soc with upstream binutils
- [#31686](https://github.com/ggml-org/llama.cpp/issues/31686) Eval bug: Chatterbox Multilingual drops letters with diacritics (ą ś ż …) because the original NFKD/lowercase preprocessing is missing
- [#35168](https://github.com/ggml-org/llama.cpp/issues/35168) Misc. bug: mtmd can skip the last video frame in Muse-Glimmer 1.5

### Ollama (`ollama/ollama`)

**Stars:** 190,776 · **Open issues:** 5,259 · **Last push:** 5h ago

On December 20, 2026, Ollama released version v0.40.25, which includes significant updates such as a draft for the next block behind a lone verification, the addition of NemoChonk (Mistral 5) with a quantized trunk import, and a new feature that skips opening a browser for sign-in on headless Linux systems. Among the merged pull requests, notable changes include the addition of muse-glimmer-1.5 and a version bump for llama.cpp to b13494, as well as an enhancement in the mlxrunner for tokenizing control message tokens. A particularly hot new issue reported is the segfault during generation with llama-server on Radeon 890M, highlighting concerns with specific hardware compatibility.

#### 🚀 New Releases
- [v0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25) v0.40.25

#### ✅ Merged PRs
- [#20680](https://github.com/ollama/ollama/pull/20680) Add muse-glimmer-1.5
- [#20676](https://github.com/ollama/ollama/pull/20676) llama.cpp: version bump b13494
- [#20661](https://github.com/ollama/ollama/pull/20661) mlxrunner: tokenize message text that spells a control token as text

#### 🐛 New Issues
- [#20679](https://github.com/ollama/ollama/issues/20679) Muse glimmer 1.5 request 💬2
- [#20691](https://github.com/ollama/ollama/issues/20691) gemma4:31b: llama-server segfaults (signal 139) during generation on Radeon 890M (gfx1150, ROCm), text-only prompts `bug` 💬1

#### 🔒 Closed Issues
- [#18123](https://github.com/ollama/ollama/issues/18123) Regression: timed out waiting for llama-server to start -
- [#20679](https://github.com/ollama/ollama/issues/20679) Muse glimmer 1.5 request
- [#1188](https://github.com/ollama/ollama/issues/1188) Enhancement Request: Network-Distributed Inference(NDI) and Intuitive Resource Sharing

### LiteLLM (`BerriAI/litellm`)

**Stars:** 65,348 · **Open issues:** 6,405 · **Last push:** <1h ago

On December 20, 2026, LiteLLM released version 1.114.2, which introduced enhancements across several areas due to six merged PRs. Key updates in this release include the integration of the fireworks_ai GLM 5.3 Flash ultra-fast router and optimizations to the router's performance, specifically scanning the model price list only once per model list build. Notably, a significant bug affecting the Proxy CPU usage per request was raised, highlighting a 46% increase in resource consumption from version 1.105.1 to 1.114.1. Additionally, issues related to the Vertex AI Claude and vLLM pass-through mechanisms were reported, indicating ongoing challenges with those integrations.

#### 🚀 New Releases
- [v1.114.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.2) v1.114.2

#### ✅ Merged PRs
- [#60030](https://github.com/BerriAI/litellm/pull/60030) test(integration): expect a team member granted /key/delete to delete a team key
- [#59995](https://github.com/BerriAI/litellm/pull/59995) fix(bedrock): send every output of a tool call under one toolResult block
- [#59994](https://github.com/BerriAI/litellm/pull/59994) perf(router): scan the model price list once per model list build or database model load, not once per deployment
- [#60015](https://github.com/BerriAI/litellm/pull/60015) feat(cost-map): add fireworks_ai GLM 5.3 Flash Ultra-fast router
- [#59280](https://github.com/BerriAI/litellm/pull/59280) fix(proxy): honor the team /key/delete member permission on /key/delete
- [#59951](https://github.com/BerriAI/litellm/pull/59951) fix(responses): return 400 for Responses operations a provider cannot serve
- [#59871](https://github.com/BerriAI/litellm/pull/59871) feat(artifacts): add threaded comments to the reader and agent tools
- [#59946](https://github.com/BerriAI/litellm/pull/59946) fix(proxy): relay the provider's error status on the vLLM pass-through route
- [#59878](https://github.com/BerriAI/litellm/pull/59878) feat(artifacts): comment on passages and reply in the reader
- [#59954](https://github.com/BerriAI/litellm/pull/59954) fix(router): keep a callback filter's refusal on pass-through
- [#59949](https://github.com/BerriAI/litellm/pull/59949) fix(router): keep a filter refusal when the next order tier has no deployment
- [#58588](https://github.com/BerriAI/litellm/pull/58588) fix(logging): redact rerank query, documents, and instruction when message redaction is on
- [#59715](https://github.com/BerriAI/litellm/pull/59715) fix(spend-capture-rate): sum every Bedrock Cost Explorer service by default
- [#59947](https://github.com/BerriAI/litellm/pull/59947) fix(proxy): keep ProxyException headers on rerank and audio transcription failures
- [#57571](https://github.com/BerriAI/litellm/pull/57571) fix(mcp): keep raw scope on shared-route forwarded-token 403 challenges
- [#59941](https://github.com/BerriAI/litellm/pull/59941) feat(anthropic): forward mcp-client-2026-11-21 beta header
- [#59895](https://github.com/BerriAI/litellm/pull/59895) refactor(anthropic): select Claude subscription OAuth on the credential
- [#59494](https://github.com/BerriAI/litellm/pull/59494) fix(snowflake): preserve full Cortex endpoint URLs in api_base
- [#59875](https://github.com/BerriAI/litellm/pull/59875) test(integration): list claude_subscription as a chat provider kept off the wire
- [#59874](https://github.com/BerriAI/litellm/pull/59874) test(integration): expect a true union branch to reach Google as an empty schema
- [#59866](https://github.com/BerriAI/litellm/pull/59866) fix(ui): move subscription fixed costs to the bottom of Usage and collapse it until a fee is set
- [#58720](https://github.com/BerriAI/litellm/pull/58720) fix(databricks): replay assistant reasoning as reasoning content block for hosted models
- [#59859](https://github.com/BerriAI/litellm/pull/59859) feat(proxy): return supported_endpoints on /v1/models

#### 🐛 New Issues
- [#59922](https://github.com/BerriAI/litellm/issues/59922) [Bug]: getting multiple errors after updating to 1.114.1 | AttributeError: 'NoneType' object has no attribute '__aiter__'. | litellm.exceptions.RateLimitError: litellm.RateLimitError: litellm.RateLimitError: vertex_ai_betaException `bug` `llm translation` `domain:llm-translation` `priority:p2` 💬5
- [#59899](https://github.com/BerriAI/litellm/issues/59899) [Bug]: Vertex AI Claude /v1/messages: request body puts "messages" before "system"/"tools", causing ~40% prompt-cache misses (Python and Rust transports) `bug` `llm translation` `domain:llm-translation` `provider:vertex_ai` 💬1
- [#59906](https://github.com/BerriAI/litellm/issues/59906) [Feature] Auto-attach MCP servers per key so thin OpenAI-compatible clients get tools (plus: silent 30s hang on unknown fields) `llm translation` `priority:p3` `domain:mcp-gateway` 💬2
- [#59956](https://github.com/BerriAI/litellm/issues/59956) [Feature]: End-user identity for A2A agent calls (JWT signer and token exchange, as for MCP servers) `enhancement` `priority:p3` `domain:agent-gateway` 💬1
- [#59853](https://github.com/BerriAI/litellm/issues/59853) [Bug]: vLLM pass-through turns a provider 503 into HTTP 500 after dispatch `llm translation` `domain:llm-translation` `provider:vllm` `priority:p2` 💬1
- [#59919](https://github.com/BerriAI/litellm/issues/59919) [Bug]: Proxy CPU per request grows release over release: +46 % from v1.105.1 to v1.114.1 (8 images, same config and load) `llm translation` `priority:p1` `domain:platform` 💬1
- [#60033](https://github.com/BerriAI/litellm/issues/60033) [Bug]: github_copilot drops reasoning_effort for non-OpenAI reasoning models and omits supports_*_reasoning_effort flags in model_cost `llm translation`
- [#60024](https://github.com/BerriAI/litellm/issues/60024) [Bug]: Models table 'Costs' column ignores input_cost_per_second (shows '-' for duration-billed models) `llm translation`
- [#59936](https://github.com/BerriAI/litellm/issues/59936) [Docs/resource idea] Optional unpaid external pointer to consumer API trial leads for upstream experiments? `llm translation` `claude code` `domain:unknown` `priority:p3`
- [#60017](https://github.com/BerriAI/litellm/issues/60017) [Bug]: Azure /v1/realtime/transcription_sessions still builds the deprecated preview URL (404 on GA; sibling of #24659) `llm translation` `provider:azure` `priority:p2` `domain:non-chat-apis`
- [#60021](https://github.com/BerriAI/litellm/issues/60021) [Bug]: Please verify audio input metadata for Azure gpt-6.3-astra `llm translation` `provider:azure` `priority:p3` `domain:spend-budgets`
- [#59897](https://github.com/BerriAI/litellm/issues/59897) [Feature]: a mode for `enforce_fallback_model_access` that trusts admin router fallbacks and keeps checking client-sent ones `llm translation` `domain:routing` `priority:p3`
- [#59907](https://github.com/BerriAI/litellm/issues/59907) feat(guardrails): opt-in signed, offline-verifiable decision receipts for guardrail actions `domain:guardrails` `priority:p3`

#### 🔒 Closed Issues
- [#40591](https://github.com/BerriAI/litellm/issues/40591) [Feature]: Add an environment kill switch for Responses WebSocket
- [#58128](https://github.com/BerriAI/litellm/issues/58128) [Bug]: Team member permission `/key/delete` is advertised but ignored by `/key/delete`
- [#59899](https://github.com/BerriAI/litellm/issues/59899) [Bug]: Vertex AI Claude /v1/messages: request body puts "messages" before "system"/"tools", causing ~40% prompt-cache misses (Python and Rust transports)
- [#40821](https://github.com/BerriAI/litellm/issues/40821) Official runtime image runs the LiteLLM proxy as root
- [#59820](https://github.com/BerriAI/litellm/issues/59820) [Bug]: Bedrock Converse emits duplicate toolResult IDs across interleaved user text and drops distinct adjacent outputs
- [#59778](https://github.com/BerriAI/litellm/issues/59778) [Bug]: Router startup is O(deployments × model_cost size): find_key rebuilds its case-insensitive index after every register_model
- [#59784](https://github.com/BerriAI/litellm/issues/59784) [Bug]: Responses by-id operations a provider cannot serve fail as a retried 500 APIConnectionError instead of a 4xx
- [#59853](https://github.com/BerriAI/litellm/issues/59853) [Bug]: vLLM pass-through turns a provider 503 into HTTP 500 after dispatch
- [#59832](https://github.com/BerriAI/litellm/issues/59832) [Bug]: Router pass-through loses a 429 from async_filter_deployments
- [#59843](https://github.com/BerriAI/litellm/issues/59843) [Bug]: Empty ordered fallback replaces a deployment filter’s 429 and retry delay
- [#58531](https://github.com/BerriAI/litellm/issues/58531) [Bug]: Message redaction leaves rerank query and documents in spend logs and callback payloads
- [#59851](https://github.com/BerriAI/litellm/issues/59851) [Bug]: Several proxy routes drop Retry-After on 429 from routing callbacks
- [#59845](https://github.com/BerriAI/litellm/issues/59845) [Bug]: Padded deployment ID drops HTTP response after provider dispatch

### Unsloth (`unslothai/unsloth`)

**Stars:** 84,723 · **Open issues:** 909 · **Last push:** <1h ago

On December 20, 2026, Unsloth released version v0.1.939-beta, featuring Meta's Muse Glimmer 1.5, a 30B vision model designed for coding and AI agents, along with support for Mistral 5's NemoChonk Nano model. Significant merged pull requests include enhancements to the Studio, such as improving the selection toolbar functionality and optimizing the reasoning_effort fitting against templates. Notably, a new issue was raised regarding the Studio installer failing due to a UnicodeDecodeError when processing non-ASCII paths, highlighting potential challenges for users with diverse system configurations. Overall, the day's focus centered on enhancing user experience through functional updates and addressing emerging bugs.

#### 🚀 New Releases
- [v0.1.939-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.939-beta) Meta Muse Glimmer 1.5

#### ✅ Merged PRs
- [#24612](https://github.com/unslothai/unsloth/pull/24612) Studio: keep the ROCm llama.cpp prebuilt on Linux Strix Halo (gfx1151)
- [#24605](https://github.com/unslothai/unsloth/pull/24605) Studio: fit reasoning_effort to templates that validate against a dict or variable
- [#24603](https://github.com/unslothai/unsloth/pull/24603) Studio: pick the MXC release from the OS facts instead of trial installs
- [#24610](https://github.com/unslothai/unsloth/pull/24610) Studio: selection toolbar stays behind Settings and dialogs, owns Escape only for its thread, and is smaller
- [#24607](https://github.com/unslothai/unsloth/pull/24607) Studio tests: pin the 96 GB Strix Halo Windows Vulkan launch and reject repeated --fit-target
- [#24601](https://github.com/unslothai/unsloth/pull/24601) Studio: never show a partial tool call before the final-answer retry
- [#24602](https://github.com/unslothai/unsloth/pull/24602) Studio: 64-row Gemma 4 assistant micro-batch on resident 24 GB vision launches (+8.5% Auto context)
- [#24599](https://github.com/unslothai/unsloth/pull/24599) Studio tests: give the per-layer Gloo precision test the same bounded exit as its sibling
- [#24598](https://github.com/unslothai/unsloth/pull/24598) Studio: stop two per-token full rescans in the GGUF tool stream
- [#24592](https://github.com/unslothai/unsloth/pull/24592) Studio tests: cut the launch plan harness cost so the guard fits its time limit
- [#24595](https://github.com/unslothai/unsloth/pull/24595) Studio: keep the MoE cache for NemoChonk on 16 GB cards by dropping the Auto MTP drafter
- [#24581](https://github.com/unslothai/unsloth/pull/24581) Tests: give the twice-prepared amp scope test a fresh AcceleratorState
- [#24573](https://github.com/unslothai/unsloth/pull/24573) Studio tests: follow the context-price drops and kv_unified hint from #24564
- [#24579](https://github.com/unslothai/unsloth/pull/24579) Studio tests: follow the kv_unified and drops keywords added by #24564
- [#24574](https://github.com/unslothai/unsloth/pull/24574) Studio: share compute buffers and group prompts for Gemma-4-26B on 16 GB RDNA3/4 ROCm cards
- [#24560](https://github.com/unslothai/unsloth/pull/24560) Studio: install the newest MXC release this Windows can run (version ladder), never prompt UAC
- [#24567](https://github.com/unslothai/unsloth/pull/24567) Studio: size the low-RAM MoE cache from the RAM left instead of a flat 2048 MiB
- [#24562](https://github.com/unslothai/unsloth/pull/24562) Studio tests: resolve the macOS 14 mlx stack with the Darwin release a real Mac reports
- [#24568](https://github.com/unslothai/unsloth/pull/24568) Studio: opt llama-server out of Windows power throttling by default
- [#24564](https://github.com/unslothai/unsloth/pull/24564) Studio: price Inkling 2's chunked dense bias on Vulkan so a fitting load keeps vision on the GPU
- [#24566](https://github.com/unslothai/unsloth/pull/24566) Studio: whole-paragraph selections get the toolbar, which starts at the highlight
- [#24557](https://github.com/unslothai/unsloth/pull/24557) Studio tests: supply the disk-spill locals to the spec-mode restore harness
- [#24558](https://github.com/unslothai/unsloth/pull/24558) Studio: scale the compact annotation badge number with the UI font size
- [#24549](https://github.com/unslothai/unsloth/pull/24549) Studio: scale the Connected apps tools gear with the UI font size
- [#24556](https://github.com/unslothai/unsloth/pull/24556) Studio: no tinted box around cancelled tool calls
- [#24550](https://github.com/unslothai/unsloth/pull/24550) Installers: pin unsloth>=2026.12.13
- [#24548](https://github.com/unslothai/unsloth/pull/24548) Studio: make the low-RAM fixed 2048 MiB MoE cache opt-in, default back to auto
- [#24547](https://github.com/unslothai/unsloth/pull/24547) Installers: pin unsloth>=2026.12.12 and unsloth-zoo>=2026.12.10
- [#24543](https://github.com/unslothai/unsloth/pull/24543) Studio: turn Auto speculation off when a spilled MoE pages from disk
- [#24541](https://github.com/unslothai/unsloth/pull/24541) Studio: select reply text to add it to the chat as annotations
- [#24545](https://github.com/unslothai/unsloth/pull/24545) Studio: web composer starts at 40, Desktop stays at 45
- [#24542](https://github.com/unslothai/unsloth/pull/24542) Studio: list Unsloth itself in Connected apps
- [#24537](https://github.com/unslothai/unsloth/pull/24537) Studio: draft Muse Glimmer DFlash2 7 deep when resident on CUDA
- [#24538](https://github.com/unslothai/unsloth/pull/24538) Studio: app logos in the editor picker and MCP menu; clearer Unsloth MCP row
- [#24536](https://github.com/unslothai/unsloth/pull/24536) Studio: let the vision projector give way to the Auto drafter
- [#24517](https://github.com/unslothai/unsloth/pull/24517) Studio gate: catch display-rate animations while idle or waiting, and the Desktop glass frame
- [#24528](https://github.com/unslothai/unsloth/pull/24528) Studio: a still chat bubble for spinners when the Linux Desktop paints on the CPU
- [#24535](https://github.com/unslothai/unsloth/pull/24535) Studio: keep the per-card drafter reserve on multi-GPU fit-ladder launches
- [#24183](https://github.com/unslothai/unsloth/pull/24183) fix(studio): enable ROCm spilled-MoE pinning on Windows (#24172)
- [#24524](https://github.com/unslothai/unsloth/pull/24524) Studio: type-ahead model suggestions for model aliases
- [#24491](https://github.com/unslothai/unsloth/pull/24491) Studio: draw the holiday decorations at 15 fps when the page paints in software
- [#24532](https://github.com/unslothai/unsloth/pull/24532) Studio: sidebar and account menu editors share the Chat menu list design
- [#24529](https://github.com/unslothai/unsloth/pull/24529) Tests: follow the GGUF checkpoint-reuse MTP guard into _gguf_reused_checkpoint_dir
- [#24527](https://github.com/unslothai/unsloth/pull/24527) Studio: stop menus restyling the whole app under the Desktop title bar frame
- [#24530](https://github.com/unslothai/unsloth/pull/24530) Studio: skip the bracket walk for a bare JSON array with no close yet
- [#24521](https://github.com/unslothai/unsloth/pull/24521) Studio installer: read nvidia-smi output that cuts a non-ASCII path mid-character
- [#24523](https://github.com/unslothai/unsloth/pull/24523) Studio: check the stepped spinner by what each rule does, not by its selector shape
- [#24518](https://github.com/unslothai/unsloth/pull/24518) Studio: scan each llama.cpp library version once for every marker
- [#24507](https://github.com/unslothai/unsloth/pull/24507) Studio tests: inline displaced-chat-model in the chat mount harness
- [#24526](https://github.com/unslothai/unsloth/pull/24526) Studio: scan bare JSON tool names at offsets instead of suffix copies
- [#24515](https://github.com/unslothai/unsloth/pull/24515) Studio: fade the Fireside embers in their own canvas so the fire stops needing a masked compositor surface
- [#24513](https://github.com/unslothai/unsloth/pull/24513) Studio: give the Desktop's pinned title-bar frame the same still glass copy as the sidebar
- [#24512](https://github.com/unslothai/unsloth/pull/24512) Studio export: read the checkpoint dtype into a local before comparing it
- [#24519](https://github.com/unslothai/unsloth/pull/24519) Revert "Studio: Read aloud reads only the selected text of a reply"
- [#24505](https://github.com/unslothai/unsloth/pull/24505) Studio: pick a local projector independent of directory order when candidates tie
- [#24502](https://github.com/unslothai/unsloth/pull/24502) Tests: read loader.py as UTF-8 in the bf16 expert LoRA test
- [#24509](https://github.com/unslothai/unsloth/pull/24509) Studio: seed the OAuth refresh race tests as a real sign-in saves them
- [#24516](https://github.com/unslothai/unsloth/pull/24516) Studio: Read aloud reads only the selected text of a reply
- [#24511](https://github.com/unslothai/unsloth/pull/24511) Studio: re-enable NemoChonk Auto MTP on llama.cpp builds that roll rejected drafts back in place
- [#24497](https://github.com/unslothai/unsloth/pull/24497) Block compile: gate packed-row graph bucketing on is_rocm_torch, not a raw torch.version.hip read
- [#24498](https://github.com/unslothai/unsloth/pull/24498) Tests: drop TRL's ref adapter copy so the initial LoRA KL test exercises the disable_adapter reference
- [#24504](https://github.com/unslothai/unsloth/pull/24504) Studio tests: check the planned --fit-target pairs in the one-slot retry user-margin test
- [#24499](https://github.com/unslothai/unsloth/pull/24499) Studio: paint the sidebar glass from a still copy so spinners stop re-blurring it
- [#24490](https://github.com/unslothai/unsloth/pull/24490) Studio: turn spinners in steps so a pending reply stops drawing every display frame
- [#24508](https://github.com/unslothai/unsloth/pull/24508) Studio: corner update cards stay clickable while Settings or another modal is open
- [#24501](https://github.com/unslothai/unsloth/pull/24501) Studio: MCP tools dialog uses the icon each feature has elsewhere in the app
- [#24495](https://github.com/unslothai/unsloth/pull/24495) Security audit: re-pin reviewed unsloth-zoo 2026.12.9 sites in the package scan baseline
- [#24503](https://github.com/unslothai/unsloth/pull/24503) Studio: keep NemoChonk on ngram-mod in Auto while its MTP is slower than no speculation
- [#24500](https://github.com/unslothai/unsloth/pull/24500) Studio: one AI magic icon for a model in the character editor and Train
- [#24493](https://github.com/unslothai/unsloth/pull/24493) Studio preference and GRPO: keep per-row system instructions and assistant reasoning
- [#24485](https://github.com/unslothai/unsloth/pull/24485) Studio: pick a character's or assistant's model with the standard model picker
- [#24492](https://github.com/unslothai/unsloth/pull/24492) Security audit: re-pin the reviewed torch 2.16.0 sites in the package scan baseline
- [#24471](https://github.com/unslothai/unsloth/pull/24471) Unsloth Studio: GGUF-export a model bigger than the GPU from its files instead of the offloaded weights
- [#24487](https://github.com/unslothai/unsloth/pull/24487) Studio: use the Muse Glimmer DFlash2 drafter in Auto when it fits on CUDA
- [#24489](https://github.com/unslothai/unsloth/pull/24489) Studio: price NemoChonk's indexer cache, recurrent state and MTP sidecar KV as llama-server allocates them
- [#23031](https://github.com/unslothai/unsloth/pull/23031) Unsloth Studio / Desktop: keep the llama.cpp build a backend switch replaces, so switching back doesn't download it again
- [#24488](https://github.com/unslothai/unsloth/pull/24488) Studio frontend: bump vite to 8.3.8

#### 🐛 New Issues
- [#24514](https://github.com/unslothai/unsloth/issues/24514) [Bug] Studio installer fails with UnicodeDecodeError when nvidia-smi truncates non-ASCII process paths `feature request` `bug` 💬3
- [#24563](https://github.com/unslothai/unsloth/issues/24563) [Feature request] Draw Things backend for image and video generation on macOS 💬1
- [#24553](https://github.com/unslothai/unsloth/issues/24553) [Feature] Update after Current Task/When Idle `feature request` 💬1
- [#24600](https://github.com/unslothai/unsloth/issues/24600) [Feature] Studio: Start automatic read-aloud while the LLM is still generating `feature request`
- [#24575](https://github.com/unslothai/unsloth/issues/24575) [Feature] Studio: show a logo for models from custom OpenAI-compatible providers
- [#24546](https://github.com/unslothai/unsloth/issues/24546) [Bug] install.sh: AMD ROCm PyTorch install fails with uv 0.14.0 (Invalid entry point name "amdclang++" in rocm-sdk-core) `feature request` `bug`
- [#24496](https://github.com/unslothai/unsloth/issues/24496) [Would you please let us to set the search engine?] `feature request` 💬1
- [#24615](https://github.com/unslothai/unsloth/issues/24615) [Feature] Add the option of a custom invisible greeting prompt `feature request`
- [#24614](https://github.com/unslothai/unsloth/issues/24614) [Feature] macOS: menu-bar-only mode (hide Unsloth from the Dock)
- [#24552](https://github.com/unslothai/unsloth/issues/24552) [Bug] Studio forwards reasoning_effort "none" to llama-server: chat-template allowlist parser misses dict-form validation (reasoning_effort_map)
- [#24611](https://github.com/unslothai/unsloth/issues/24611) [Feature] Built in translator when selecting parts of a text from LLM replies/overall text (in chats, documents, etc) `feature request`
- [#24609](https://github.com/unslothai/unsloth/issues/24609) [Feature] Persistent GPU-offload indicator for the loaded model (layer count + weight residency), not only the 8s toast
- [#24596](https://github.com/unslothai/unsloth/issues/24596) Feature request: native managed HRX-Loom inference engine for AMD Strix Halo
- [#24597](https://github.com/unslothai/unsloth/issues/24597) [Bug] llama.cpp gives error when trying to load Qwen4-35B-A3B (either Q6 or Q8) on ROCm `feature request` `bug`
- [#24588](https://github.com/unslothai/unsloth/issues/24588) [Bug] Long image generations (>60s) complete but result is not displayed until queue state changes (Not #13781) `feature request` `bug`
- [#24587](https://github.com/unslothai/unsloth/issues/24587) deleted `feature request` `bug`
- [#24586](https://github.com/unslothai/unsloth/issues/24586) [Bug] Embeddinggemma 2 cant index images and videos outside of project folders `feature request` `bug`
- [#24582](https://github.com/unslothai/unsloth/issues/24582) [Bug] Docker images not published since v0.1.935: pip shim selfcheck fails on uv 0.13.17's new --tls-ca-store flag `feature request` `bug`
- [#24580](https://github.com/unslothai/unsloth/issues/24580) [Bug] Desktop app freezes on splash screen at startup, WebKit renderer `feature request` `bug`
- [#24578](https://github.com/unslothai/unsloth/issues/24578) [Bug] Linux desktop: pasting a file copied in a file manager (Dolphin) silently does nothing; pasted image data works `feature request` `bug`
- [#24561](https://github.com/unslothai/unsloth/issues/24561) [Feature request] Native MLX embedding backend for RAG on Apple Silicon
- [#24554](https://github.com/unslothai/unsloth/issues/24554) [Bug] chat completion api, system role message sent at end of lit missing and sent to the beginning `feature request` `bug`
- [#24544](https://github.com/unslothai/unsloth/issues/24544) [Bug] `diffusion_sd_controls.py` `slerp` checks only scalar `dot.mean() > 0.9995` before unclamped `torch.acos(dot)` and `/ sin(omega)`, producing `NaN` pixels on identical/collinear columns `feature request` `bug`
- [#24533](https://github.com/unslothai/unsloth/issues/24533) [Feature] Expanded Model Selections `feature request`

#### 🔒 Closed Issues
- [#23474](https://github.com/unslothai/unsloth/issues/23474) [Bug] Unsloth not completing model download
- [#24469](https://github.com/unslothai/unsloth/issues/24469) [Feature] Muse-Glimmer-1.5-30B (AA score 31)
- [#24514](https://github.com/unslothai/unsloth/issues/24514) [Bug] Studio installer fails with UnicodeDecodeError when nvidia-smi truncates non-ASCII process paths
- [#24358](https://github.com/unslothai/unsloth/issues/24358) [Bug] DeepSeek connection refuses images for deepseek-flash ("cannot accept images"), no request sent
- [#24445](https://github.com/unslothai/unsloth/issues/24445) Infinite loop / Maximum update depth exceeded when selecting Blender MCP
- [#22815](https://github.com/unslothai/unsloth/issues/22815) [Bug] VRAM estimates in some audio.cpp models are far too high, causing even small models to not load
- [#24563](https://github.com/unslothai/unsloth/issues/24563) [Feature request] Draw Things backend for image and video generation on macOS
- [#23873](https://github.com/unslothai/unsloth/issues/23873) [Bug] Custom-provider (OpenAI-compatible) connections never surface prefill progress, even when the backend serves it
- [#24473](https://github.com/unslothai/unsloth/issues/24473) [Feature] Read Aloud should respect selected text
- [#24587](https://github.com/unslothai/unsloth/issues/24587) deleted
- [#24393](https://github.com/unslothai/unsloth/issues/24393) [Bug] GRPO PrefixGrouper: the early kernel compile runs under eager_on_recompile, so the flex kernels never compile

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,262 · **Open issues:** 441 · **Last push:** <1h ago

On December 20, 2026, there were no new releases for AIBrix, but several significant developments occurred in merged pull requests. Notably, feature #3855 introduced Azure Blob Storage (az://) support to the downloader, runtime, and ModelAdapter, enhancing cloud compatibility. Performance improvements were also highlighted with PR #3923, which successfully reduced Phase 0 performance collector streaming CPU overhead to below 2% at 1K QPS. Additionally, PR #3925 rectified issues with ENDPOINT handling in the Quickstart examples for Python and Go, while PR #3933 gated per-pod logs at V(4) to optimize logging efficiency. Among new issues, #3932 raised concern over the Helm chart limiting the aibrix-controller-manager's memory usage to 128Mi, potentially leading to OOMKilled errors as clusters scale past 1,800 pods.

#### ✅ Merged PRs
- [#3855](https://github.com/vllm-project/aibrix/pull/3855) [Feat] Add Azure Blob Storage (az://) support to downloader, runtime, and ModelAdapter
- [#3923](https://github.com/vllm-project/aibrix/pull/3923) [Perf] Reduce Phase 0 performance collector streaming CPU overhead below 2% at 1K QPS
- [#3925](https://github.com/vllm-project/aibrix/pull/3925) [Docs] Fix ENDPOINT handling in Quickstart Python and Go examples
- [#3933](https://github.com/vllm-project/aibrix/pull/3933) [Perf] vtc-basic: gate routine per-pod logs at V(4) and drop user IDs from logs

#### 🐛 New Issues
- [#3931](https://github.com/vllm-project/aibrix/issues/3931) [Perf] vtc-basic: 9× faster Route() by gating per-pod logs behind V(4) `kind/bug` `area/gateway` `triage/accepted` `area/installation` 💬2
- [#3934](https://github.com/vllm-project/aibrix/issues/3934) [Bug] Batch input validation reports a Python type error for JSON lines that are not objects `kind/bug` `area/batch` 💬2
- [#3932](https://github.com/vllm-project/aibrix/issues/3932) [Bug] Helm chart caps aibrix-controller-manager at 128Mi, so it is OOMKilled once the cluster has about 1,800 pods `area/gateway` `area/testing` `kind/misc` `area/website` 💬2
- [#3930](https://github.com/vllm-project/aibrix/issues/3930) [Bug] HPA strategy generates a Pods metric for an external metric source without an endpoint `kind/bug` `area/orchestration` `bug` `triage` 💬2
- [#3939](https://github.com/vllm-project/aibrix/issues/3939) [Bug] RayClusterReplicaSet marks a RayCluster create as seen right after the API call, so a stale cache can create extra clusters `kind/bug` `area/orchestration` 💬1
- [#3938](https://github.com/vllm-project/aibrix/issues/3938) [Bug] KPA/APA read a resource cpu/memory target in different units than HPA, so they scale on the wrong value `kind/bug` `area/orchestration` 💬1
- [#3936](https://github.com/vllm-project/aibrix/issues/3936) [Bug] --openai-restricted-api rejects a space after the comma with Unknown API on an API it lists `kind/bug` `area/website` 💬1

#### 🔒 Closed Issues
- [#3189](https://github.com/vllm-project/aibrix/issues/3189) [RFC]: Queuing, Autoscaling, and Request Deadlines
- [#3346](https://github.com/vllm-project/aibrix/issues/3346) Flaky TestModelReplicaRequestsInflightLimit/concurrent_requests_beyond_cap_are_rejected
- [#733](https://github.com/vllm-project/aibrix/issues/733) [Question] How to access the vLLM-Vineyard integration code mentioned in Distributed KV Cache documentation?
- [#2009](https://github.com/vllm-project/aibrix/issues/2009) [Feature]: Integrate StormService Placement with vLLM-Omni Stage Topology
- [#3519](https://github.com/vllm-project/aibrix/issues/3519) openai_frontend: support output persistence for vLLM-Omni synchronous videos
- [#1320](https://github.com/vllm-project/aibrix/issues/1320) Does it support speculative decoding with a draft model that is not an ngram?
- [#2053](https://github.com/vllm-project/aibrix/issues/2053) [Docs] Add Azure/AKS deployment guide
- [#3931](https://github.com/vllm-project/aibrix/issues/3931) [Perf] vtc-basic: 9× faster Route() by gating per-pod logs behind V(4)
- [#977](https://github.com/vllm-project/aibrix/issues/977) The best practices for multi-node multi-GPU deployment of DeepSeek-R1-671B
- [#1499](https://github.com/vllm-project/aibrix/issues/1499) Does it support multi-role instances， and what is the plan?
- [#1717](https://github.com/vllm-project/aibrix/issues/1717) Question: L2 Distributed KVCache and Cross-Engine KV Reuse
- [#1938](https://github.com/vllm-project/aibrix/issues/1938) 【Collaboration Request】Project Collaboration Request from Columbia University
- [#1480](https://github.com/vllm-project/aibrix/issues/1480) Does StormService support HPA (Horizontal Pod Autoscaling) for each role within a RoleSet?
- [#1238](https://github.com/vllm-project/aibrix/issues/1238) failed to start stormservice in standalone mode
- [#1769](https://github.com/vllm-project/aibrix/issues/1769) Long StormService name causing pod not showing up in default namespace
- [#1770](https://github.com/vllm-project/aibrix/issues/1770) NIXL/RDMA enabled StormService sees engine boot crash with UCX ERROR failed to modify to RTR
- [#1771](https://github.com/vllm-project/aibrix/issues/1771) Engine crashes with ibv_create_ah "UD mlx5" and "RC DEVX QP" no such device
- [#1780](https://github.com/vllm-project/aibrix/issues/1780) Request: Create unified sglang/vllm images to use both AIBrix KVCache and routing features
- [#2304](https://github.com/vllm-project/aibrix/issues/2304) Can we add dataset details for the existing dataset in the batch job submission UI?

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,790 · **Open issues:** 818 · **Last push:** 6h ago

On December 20, 2026, there were no new releases for Semantic Router; however, several important features and bug fixes were merged. Notably, PR #9360 introduced a feature that allows a subagent to determine its own instructions during its routing session, while PR #9367 enabled the recording of provider refusals, allowing the system to consult alternative vendors when necessary. Multiple bugs were addressed, including issues with stale vector store counts and the in-memory vector search returning inconsistent results, as seen in PR #9087 and PR #9385. A newly reported issue, #9398, highlights a problem with the Grafana dashboard link that points to a non-existent Router dashboard, indicating ongoing challenges in the Helm deployment process.

#### ✅ Merged PRs
- [#9193](https://github.com/vllm-project/semantic-router/pull/9193) [Feature] Add OpenAI image_edits codec and enable image-edit & audio output contracts for vLLM-Omni
- [#7828](https://github.com/vllm-project/semantic-router/pull/7828) [Bug] Helm: point Dashboard and Grafana at the bundled Prometheus Service port
- [#9384](https://github.com/vllm-project/semantic-router/pull/9384) [Bug] Include the Replay upstream error test in the PostgreSQL storage inventory
- [#9087](https://github.com/vllm-project/semantic-router/pull/9087) [Bug] Fix stale vector store counts after overlapping detaches
- [#9360](https://github.com/vllm-project/semantic-router/pull/9360) [Feature] Decide a subagent's instructions from its own task, in a routing session of its own
- [#9367](https://github.com/vllm-project/semantic-router/pull/9367) [Feature] Record provider refusals and ask another vendor once
- [#9364](https://github.com/vllm-project/semantic-router/pull/9364) [Feature] Keep an instruction the decision model gives no reading on its session's step
- [#9363](https://github.com/vllm-project/semantic-router/pull/9363) [Feature] Record upstream error replies in Replay and the log without their text
- [#9358](https://github.com/vllm-project/semantic-router/pull/9358) [Feature] Place Anthropic prompt-cache breakpoints for a model whose clients send none

#### 🐛 New Issues
- [#9398](https://github.com/vllm-project/semantic-router/issues/9398) [Bug] Helm: bundled Grafana has no Router dashboard, so the Dashboard's Open Grafana link opens a missing dashboard `accepted` `in-progress` `wg/enterprise-environment` 💬3
- [#9397](https://github.com/vllm-project/semantic-router/issues/9397) [Bug] Helm: service.metrics.targetPort does not change the port the Router serves metrics on `accepted` `in-progress` `wg/enterprise-environment` 💬3
- [#9389](https://github.com/vllm-project/semantic-router/issues/9389) [Bug] Text transforms move jailbreak scores by up to ~1.0; zero-width and mixed case flag benign prompts `accepted` `wg/router-models-inference-runtime` 💬2
- [#9385](https://github.com/vllm-project/semantic-router/issues/9385) [Bug] In-memory vector search returns inconsistent top hits for tied similarity scores `accepted` `wg/data-plane-networking` 💬2
- [#9387](https://github.com/vllm-project/semantic-router/issues/9387) [Bug] 300 ms jailbreak rule deadline is shorter than vela3-fast CPU latency, so requests fail closed on timeout `accepted` `wg/router-models-inference-runtime` 💬2
- [#9381](https://github.com/vllm-project/semantic-router/issues/9381) [Bug] Router hallucination benchmark scores the router's verdict on a generated answer against the label of the dataset's stored answer `accepted` `wg/evaluation-quality` 💬2
- [#9383](https://github.com/vllm-project/semantic-router/issues/9383) [Bug] CI Harness fails because the Replay PostgreSQL inventory omits the upstream error test `bug` `accepted` `wg/developer-experience-ecosystem` 💬2
- [#9388](https://github.com/vllm-project/semantic-router/issues/9388) [Bug] Jailbreak admission defaults complete 0 of 96 burst requests on CPU (64 queue timeouts, 28 shed) `needs-acceptance` `needs-info` 💬1
- [#9366](https://github.com/vllm-project/semantic-router/issues/9366) [Feature] Record provider refusals and ask another vendor once `enhancement` `accepted` `wg/data-plane-networking`
- [#9357](https://github.com/vllm-project/semantic-router/issues/9357) [Feature] Let a model have the Router place Anthropic prompt-cache breakpoints for clients that send none `enhancement` `accepted` `wg/data-plane-networking`
- [#9359](https://github.com/vllm-project/semantic-router/issues/9359) [Feature] Decide a subagent's instructions from its own task, in a routing session of its own `enhancement` `accepted` `wg/data-plane-networking`
- [#9361](https://github.com/vllm-project/semantic-router/issues/9361) [Feature] Record upstream error replies in Replay and the log without their text `enhancement` `accepted` `wg/data-plane-networking`
- [#9362](https://github.com/vllm-project/semantic-router/issues/9362) [Feature] Keep an instruction the decision model gives no reading on its session's step `enhancement` `accepted` `wg/mom-routing`
- [#9365](https://github.com/vllm-project/semantic-router/issues/9365) [Feature] Align hosted System Duo models with agent clients (Jev Duo) `enhancement` `needs-acceptance` `wg/developer-experience-ecosystem`

#### 🔒 Closed Issues
- [#5535](https://github.com/vllm-project/semantic-router/issues/5535) [Bug] Tool description limit (16 KiB) is hard-coded; rejects Claude Code's Artifact tool
- [#5428](https://github.com/vllm-project/semantic-router/issues/5428) [Bug] Log-spool wrapper can hang after relay failure
- [#8928](https://github.com/vllm-project/semantic-router/issues/8928) [Bug] Vector store searches can return a detached file, or deleting a queued file can make counts negative
- [#9308](https://github.com/vllm-project/semantic-router/issues/9308) [Bug] Dashboard copy actions report success when the clipboard write fails
- [#7820](https://github.com/vllm-project/semantic-router/issues/7820) [Bug] Helm keeps Dashboard and Grafana on port 80 after changing the Prometheus Service port
- [#9237](https://github.com/vllm-project/semantic-router/issues/9237) [Bug] Dashboard Routing Memory imports fail on case-insensitive filesystems
- [#9252](https://github.com/vllm-project/semantic-router/issues/9252) [Bug] CLI rejects a provider timeout accepted by the Go router
- [#9069](https://github.com/vllm-project/semantic-router/issues/9069) [Bug] Helm: dependencies.observability.grafana.adminUser/adminPassword are documented but ignored
- [#9383](https://github.com/vllm-project/semantic-router/issues/9383) [Bug] CI Harness fails because the Replay PostgreSQL inventory omits the upstream error test
- [#8661](https://github.com/vllm-project/semantic-router/issues/8661) [Bug] An immediate rate-limit check can retain local quota after a later provider denies it
- [#9320](https://github.com/vllm-project/semantic-router/issues/9320) [Feature] Record llama.cpp engine latency and memory against native
- [#9366](https://github.com/vllm-project/semantic-router/issues/9366) [Feature] Record provider refusals and ask another vendor once
- [#9357](https://github.com/vllm-project/semantic-router/issues/9357) [Feature] Let a model have the Router place Anthropic prompt-cache breakpoints for clients that send none
- [#9359](https://github.com/vllm-project/semantic-router/issues/9359) [Feature] Decide a subagent's instructions from its own task, in a routing session of its own
- [#9361](https://github.com/vllm-project/semantic-router/issues/9361) [Feature] Record upstream error replies in Replay and the log without their text
- [#9362](https://github.com/vllm-project/semantic-router/issues/9362) [Feature] Keep an instruction the decision model gives no reading on its session's step

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*