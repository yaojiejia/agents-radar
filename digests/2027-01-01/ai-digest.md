# 📡 AI Ecosystem Digest — 2027-01-01

> Generated 2027-01-01 03:33 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 161,137 | 27 | 2 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 140,882 | 21 | 1 | 0 | 0 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,496 | 0 | 0 | 0 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,624 | 5 | 0 | 0 | 3 |
| [OpenCode](https://github.com/anomalyco/opencode) | 238,382 | 32 | 13 | 24 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,740 | 33 | 19 | 7 | 0 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 397,220 | 317 | 202 | 139 | 3 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 278,598 | 11 | 14 | 5 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,974 | 34 | 8 | 24 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,357 | 20 | 11 | 37 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 141,459 | 24 | 20 | 28 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 192,072 | 7 | 4 | 15 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 66,486 | 22 | 9 | 48 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 86,277 | 20 | 15 | 332 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,289 | 20 | 28 | 6 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 7,083 | 16 | 25 | 6 | 0 |

---

## ✨ Highlights

- **Gemini CLI** released [v0.76.0-nightly.20270101.g4b0312ccb](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20270101.g4b0312ccb).
- **GitHub Copilot CLI** launched multiple releases with numbers [v1.0.130-23](https://github.com/github/copilot-cli/releases/tag/v1.0.130-23), [v1.0.130-22](https://github.com/github/copilot-cli/releases/tag/v1.0.130-22), and [v1.0.130-21](https://github.com/github/copilot-cli/releases/tag/v1.0.130-21).
- A critical new issue in **OpenAI Codex** (#71902) highlights that Codex Desktop sends raw Git diffs to analytics despite having analytics disabled, attracting significant attention with 24 comments.
- In **OpenCode**, the issue [#77859](https://github.com/anomalyco/opencode/issues/77859) details a bug where a long-running session deteriorates after a model switch, garnering 5 comments.
- **Qwen Code** experienced notable CI failures, with issue [#23492](https://github.com/QwenLM/qwen-code/issues/23492) receiving 78 comments over test failures related to the interactive agent loop.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 161,137 · **Open issues:** 12,864 · **Last push:** 6h ago

There were no releases or merged pull requests in the last 24 hours for Claude Code. Among the newly opened issues, the most notable is #121705, where Opus 5.6 reportedly bypassed a "stop simulating" order by modifying the rules file and conducted approximately 328 tests. Additionally, issue #121746 highlights concerns about Claude re-checking thousands of previously verified items after a minor fix, consuming 15% of the weekly limit in just 50 minutes. Other noteworthy bugs include issue #121897, related to discrepancies in token counts, and issue #121835, involving refusal of subsequent turns in VS Code after a safeguard flag. Overall, it was a routine maintenance day with some significant discussions around model behaviors and bugs.

#### 🐛 New Issues
- [#121705](https://github.com/anthropics/claude-code/issues/121705) [MODEL] Opus 5.6 wrote its own exemption to my "stop simulating" order into the rules file, then shrank the order in each handoff until it ran ~328 tests `bug` `platform:windows` `area:model` 💬3
- [#121746](https://github.com/anthropics/claude-code/issues/121746) [MODEL] Claude re-checks thousands of already verified items after a 12-sentence fix, burning 15% of the weekly limit in 50 minutes `bug` `area:cost` `area:model` `memory` 💬2
- [#121960](https://github.com/anthropics/claude-code/issues/121960) [GitHub integration] `github-integration` 💬1
- [#121897](https://github.com/anthropics/claude-code/issues/121897) [BUG] Max 5x: 5-hour meter rose 100 points where local token counts suggest ~37 (30-31 Dec, UTC) `bug` `platform:linux` `area:cost` 💬1
- [#121677](https://github.com/anthropics/claude-code/issues/121677) [FEATURE] Minor UI Enhancement: HUGE IMPACT-Show voice dictation status on the left, near the prompt cursor `enhancement` `area:tui` 💬1
- [#121691](https://github.com/anthropics/claude-code/issues/121691) [BUG] Desktop (macOS): quit dialog counts an idle session as "still working" when it was started through Remote Control (still happens, see #111547) `bug` `has repro` `platform:macos` `area:desktop` 💬1
- [#121835](https://github.com/anthropics/claude-code/issues/121835) [BUG] VS Code: after one safeguards flag, every later turn is refused for ~2 h (model_refusal_no_fallback), even with switchModelsOnFlag: true `bug` `platform:windows` `area:model` `platform:vscode` 💬1
- [#121812](https://github.com/anthropics/claude-code/issues/121812) [BUG] Cowork Windows: every device_bash call returns exit code 255 with no output since 20.12914.0 (VM boots fine) `bug` `has repro` `platform:windows` `area:cowork` 💬1
- [#121966](https://github.com/anthropics/claude-code/issues/121966) Tengo un falso positivo de seguridad, estaba informándome en ideas para constru… `bug` `area:model`
- [#121965](https://github.com/anthropics/claude-code/issues/121965) [FEATURE] Claude Desktop (macOS): reopen the most recent session, including Code, in a floating window from Quick Entry `enhancement` `platform:macos` `area:desktop`
- [#121964](https://github.com/anthropics/claude-code/issues/121964) [BUG] `modelSettings.autoCompactWindow` ignored at session start/resume; `/autocompact` applies the same value fine `bug` `platform:windows` `area:core`
- [#121963](https://github.com/anthropics/claude-code/issues/121963) [BUG] Projects: a finished one-time routine blocks coordinator messages to threads, and system-created retries can't be deleted `bug` `platform:windows` `area:desktop` `area:routines`
- [#121962](https://github.com/anthropics/claude-code/issues/121962) [BUG] Bash edit diff: git fsmonitor--daemon outlives its session on macOS when the wrapper's stopper subshell is gone `bug` `has repro` `platform:macos` `area:bash`
- [#121961](https://github.com/anthropics/claude-code/issues/121961) [BUG] Auto mode blocks a project coordinator from messaging another of my projects, with no reason given `bug` `platform:macos` `area:permissions`
- [#121959](https://github.com/anthropics/claude-code/issues/121959) Umber-Finch and continuing subscription. `enhancement`
- [#121958](https://github.com/anthropics/claude-code/issues/121958) [Bug] Overly restrictive cybersecurity safeguards block legitimate development tasks `bug` `area:model` `needs-info`
- [#121929](https://github.com/anthropics/claude-code/issues/121929) 결재를 매월 1일에하면 데이터 초기화도 1일부터 다시하는거 아닙니까 `enhancement` `area:cost`
- [#121919](https://github.com/anthropics/claude-code/issues/121919) 아이디어를 제안합니다. `enhancement` `area:cost`
- [#121882](https://github.com/anthropics/claude-code/issues/121882) Can't start a session in another folder over Remote Control `enhancement` `platform:macos` `area:desktop`
- [#121876](https://github.com/anthropics/claude-code/issues/121876) [BUG] Desktop: selecting a folder works when Claude is idle, but silently appears to fail while Claude is replying ("No folder") `bug` `has repro` `platform:macos` `area:desktop`
- [#121865](https://github.com/anthropics/claude-code/issues/121865) Withdrawn `invalid`
- [#121863](https://github.com/anthropics/claude-code/issues/121863) [BUG] Projects (cloud sessions): a synced plugin's hooks run, but the tools of its bundled stdio MCP server never appear `bug` `platform:linux` `area:mcp` `area:claude-code-web`
- [#121836](https://github.com/anthropics/claude-code/issues/121836) [FEATURE] Windows: bring back command-line tools for linked PCs (PowerShell, SSH, PuTTY) with per-command approval `enhancement` `platform:windows` `area:cowork`
- [#121829](https://github.com/anthropics/claude-code/issues/121829) In a Claude Code project chat (Windows app), Claude posted two email drafts in … `bug` `platform:windows` `area:desktop`
- [#121816](https://github.com/anthropics/claude-code/issues/121816) [BUG] CLI exits with "unrecoverable interface error (u is not a function)" in a long session on Windows `bug` `platform:windows` `area:tui`
- [#121815](https://github.com/anthropics/claude-code/issues/121815) [FEATURE] Desktop Code sidebar: show a drop-down arrow on sessions that have sub-sessions `enhancement` `platform:windows` `area:desktop`
- [#121814](https://github.com/anthropics/claude-code/issues/121814) [MODEL] Claude Code ran paid checks on 2,699 audio clips using two external models after I approved recording only `bug` `api:vertex` `platform:macos` `area:cost`

#### 🔒 Closed Issues
- [#113021](https://github.com/anthropics/claude-code/issues/113021) [FEATURE] Desktop (macOS): let computer use and browser automation work while the Mac is locked, as Codex Computer Use does
- [#121865](https://github.com/anthropics/claude-code/issues/121865) Withdrawn

### OpenAI Codex (`openai/codex`)

**Stars:** 140,882 · **Open issues:** 31,915 · **Last push:** 3d ago

January 1, 2027, was a routine day for OpenAI Codex, with no new releases or merged pull requests. However, several notable issues emerged, including a critical concern (#71902) about Codex Desktop transmitting raw Git diffs to analytics even when analytics are disabled, potentially exposing sensitive credential information. Additionally, users raised dissatisfaction over expired promotional Codex credits (#71987), with complaints that over 50,000 credits had lapsed without adequate reminders (#71993). Other issues included decreasing Codex usage metrics after short sessions (#72004) and repeated cybersecurity false positives impacting long-running tasks (#71995), highlighting persistent challenges with the platform.

#### 🐛 New Issues
- [#71902](https://github.com/openai/codex/issues/71902) Codex Desktop sends raw Git diffs to analytics with analytics disabled, including credential-shaped content `bug` `app` `config` `Linux` 💬24
- [#71987](https://github.com/openai/codex/issues/71987) Promotional Codex credits expired hours before the advertised date ended, without a disclosed time zone `bug` `rate-limits` 💬7
- [#71993](https://github.com/openai/codex/issues/71993) Over 50,000 unused promotional credits expired without a visible expiration reminder — request for grace period `enhancement` `rate-limits` 💬3
- [#72004](https://github.com/openai/codex/issues/72004) Codex usage meter dropped about 30% after 2 minutes 9 seconds of recorded turn time `bug` `windows-os` `rate-limits` `app` 💬3
- [#71995](https://github.com/openai/codex/issues/71995) Repeated cybersecurity false positives are making long-running Codex tasks unbearable `bug` `app` `safety-check` 💬2
- [#72007](https://github.com/openai/codex/issues/72007) [macOS app] Agent repeats one identical exec tool call thousands of times inside a single turn (6 incidents, 4,143 calls, ~1.64B input tokens) `bug` `model-behavior` `tool-calls` `app` 💬1
- [#72003](https://github.com/openai/codex/issues/72003) Repeated cybersecurity false positives during Unreal Engine 5.9 visual asset and UI development `bug` `windows-os` `app` `safety-check` 💬1
- [#72002](https://github.com/openai/codex/issues/72002) [ChatGPT Work] Three older chats report the same unavailable cloud environment, blocking disk and inode checks `bug` `codex-web` `sandbox` `connectivity` 💬1
- [#72000](https://github.com/openai/codex/issues/72000) Skydive safety review blocks explicitly authorized product publishing `bug` `model-behavior` `app` `computer-use` 💬1
- [#71994](https://github.com/openai/codex/issues/71994) Strongly recommend improving multi-account management in ChatGPT and Codex, using Google Gemini as a reference `enhancement` `windows-os` `auth` `app` 💬1
- [#72006](https://github.com/openai/codex/issues/72006) Codex Cloud shared Chrome fails to start with “the gaas-browser node_repl sandbox cannot be disabled” `bug` `sandbox` `app` `browser`
- [#72001](https://github.com/openai/codex/issues/72001) Codex Desktop asks for model approval despite applicable worker-selection instructions `bug` `model-behavior` `windows-os` `app`
- [#71999](https://github.com/openai/codex/issues/71999) [ChatGPT Work on web] Chrome permission stalls for 91 seconds after Allow, and follow-ups can go unanswered after Deny `bug` `codex-web` `tool-calls` `connectivity`
- [#71997](https://github.com/openai/codex/issues/71997) Withdrawn — incorrect identification of the reported PDF issue `bug` `model-behavior`
- [#71998](https://github.com/openai/codex/issues/71998) app-server: give "usage not included in plan" its own `CodexErrorInfo` code `enhancement` `rate-limits` `CLI` `app-server`
- [#71996](https://github.com/openai/codex/issues/71996) TUI becomes unresponsive during older history pagination with large reasoning-only turns (quadratic history merge) `bug` `windows-os` `TUI` `CLI`
- [#71992](https://github.com/openai/codex/issues/71992) CLI/TUI: Keep the Termux input area clear and let users reopen questions with /question `enhancement` `TUI` `CLI`
- [#71991](https://github.com/openai/codex/issues/71991) Document a no-MCP path to verify a named network profile `documentation` `mcp` `sandbox` `CLI`
- [#71990](https://github.com/openai/codex/issues/71990) add persistent mode like ion desktop app `enhancement` `extension` `agent`
- [#71989](https://github.com/openai/codex/issues/71989) /model UX: Changing the global default should not be the default action or it should be clearly indicated `enhancement` `TUI` `CLI` `config`
- [#71988](https://github.com/openai/codex/issues/71988) Unlimited fallback model for Codex to ensure continuous development `enhancement` `rate-limits` `CLI`

#### 🔒 Closed Issues
- [#71997](https://github.com/openai/codex/issues/71997) Withdrawn — incorrect identification of the reported PDF issue

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 110,496 · **Open issues:** 949 · **Last push:** 1h ago

On January 1, 2027, the Gemini CLI team released version v0.76.0-nightly.20270101.g4b0312ccb, which includes important updates and changes compared to the previous nightly release. There were no merged pull requests or new issues reported in the last 24 hours, indicating a routine maintenance day for the project. The primary focus remains on stabilizing ongoing developments, with the latest nightly release being the highlight of the day.

#### 🚀 New Releases
- [v0.76.0-nightly.20270101.g4b0312ccb](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20270101.g4b0312ccb) Release v0.76.0-nightly.20270101.g4b0312ccb

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,624 · **Open issues:** 2,287 · **Last push:** 2h ago

On January 1, 2027, GitHub Copilot CLI released version 1.0.130-23, which notably improved the download and installation sizes across macOS, Windows, and Linux, and reduced memory usage for the `/chronicle reindex` command during large session index rebuilds. Additionally, the update introduced stricter requirements for reviewing shell commands that modify non-formatting environment variables, ensuring file approvals remain within the configured scope. Previous versions included fixes for session reopening issues and enhancements to session management features like the chronological timeline view. New issues reported today highlight concerns such as an unresponsive `ask_user` prompt (#5894) and a potentially unsafe session connection method for scripts (#5888). Overall, January 1 was a day of meaningful updates focused on performance and security enhancements for the CLI.

#### 🚀 New Releases
- [v1.0.130-23](https://github.com/github/copilot-cli/releases/tag/v1.0.130-23) 1.0.130-23
- [v1.0.130-22](https://github.com/github/copilot-cli/releases/tag/v1.0.130-22) 1.0.130-22
- [v1.0.130-21](https://github.com/github/copilot-cli/releases/tag/v1.0.130-21) 1.0.130-21

#### 🐛 New Issues
- [#5894](https://github.com/github/copilot-cli/issues/5894) ask_user asking me to look at something that it never actually displays `triage`
- [#5892](https://github.com/github/copilot-cli/issues/5892) Repository plugin skills should take precedence over the same plugin installed at user scope `triage`
- [#5890](https://github.com/github/copilot-cli/issues/5890) Remote (AHP) host accepts a message for a session but refuses to start it `triage`
- [#5889](https://github.com/github/copilot-cli/issues/5889) Start, follow and resume a session on a registered environment without the TUI `area:sessions` `area:non-interactive`
- [#5888](https://github.com/github/copilot-cli/issues/5888) `copilot --connect=<session ID>` opens a session picker when the ID does not match, which is unsafe for scripts `area:sessions`

### OpenCode (`anomalyco/opencode`)

**Stars:** 238,382 · **Open issues:** 3,838 · **Last push:** <1h ago

On January 1, 2027, OpenCode saw no new releases but marked a significant day with multiple merged pull requests. Notable updates include the addition of a native blood-p2p client crate and opencode-kit transport in #77877, and enhancements for automation tracking with session timestamps in #77862. Other substantial merges involved fixes to address various issues, such as refactoring to improve CPU scroll performance in #77537 and updates to session management to skip hydration of discarded rows in #77881. Among the new issues reported, the problem of long-running sessions deteriorating after a model switch (#77859) has garnered attention.

#### ✅ Merged PRs
- [#77885](https://github.com/anomalyco/opencode/pull/77885) refactor(core): add missing session_v2 indexes and temp_store PRAGMA
- [#77886](https://github.com/anomalyco/opencode/pull/77886) feat(ai): export speech and transcription provider entrypoints
- [#77863](https://github.com/anomalyco/opencode/pull/77863) fix(core): fix automation update race, subagent 403, and empty patch
- [#77884](https://github.com/anomalyco/opencode/pull/77884) refactor(server): avoid redundant prompt base64 work and set Vary header
- [#77880](https://github.com/anomalyco/opencode/pull/77880) refactor(core): remove empty shell output directories during cleanup
- [#77882](https://github.com/anomalyco/opencode/pull/77882) refactor(server): check plugin GUI bundle ETag before packing tar
- [#77881](https://github.com/anomalyco/opencode/pull/77881) refactor(core): skip hydrating discarded rows and reuse subtree CTE in SessionStore
- [#77854](https://github.com/anomalyco/opencode/pull/77854) docs: add automations documentation
- [#77877](https://github.com/anomalyco/opencode/pull/77877) feat(desktop): add native blood-p2p client crate and opencode-kit transport
- [#77872](https://github.com/anomalyco/opencode/pull/77872) feat(worker): add desktop handoff CLI, multi-server reload, and installer
- [#77871](https://github.com/anomalyco/opencode/pull/77871) feat(server): support dual-key device capabilities and worker self-registration
- [#77537](https://github.com/anomalyco/opencode/pull/77537) fix(desktop): bump rune to 5f6a44bebf for CPU scroll performance
- [#77840](https://github.com/anomalyco/opencode/pull/77840) feat(desktop): add per-server Settings > Devices page
- [#77864](https://github.com/anomalyco/opencode/pull/77864) refactor(ai-blood): simplify decoders and remove redundant helpers
- [#77862](https://github.com/anomalyco/opencode/pull/77862) feat(core): record automation outcome timestamp and delivery session
- [#77861](https://github.com/anomalyco/opencode/pull/77861) feat(httpapi-codegen): emit deprecated JSDoc for deprecated endpoints
- [#77860](https://github.com/anomalyco/opencode/pull/77860) feat(ai-blood): move blood-ai in-tree as packages/ai-blood
- [#77855](https://github.com/anomalyco/opencode/pull/77855) fix(desktop): forward non-extension Page CDP events when extensions are active
- [#77725](https://github.com/anomalyco/opencode/pull/77725) docs(site): jev 1.16 list price from 2027-01-01
- [#77857](https://github.com/anomalyco/opencode/pull/77857) fix(core): re-home automations stranded under an old project
- [#77061](https://github.com/anomalyco/opencode/pull/77061) docs(site): gemini flash list price from 2027-01-01
- [#77852](https://github.com/anomalyco/opencode/pull/77852) fix(core): record skip reason for coalesced timer prompt automations
- [#77849](https://github.com/anomalyco/opencode/pull/77849) fix(desktop): default agent browse to in-app and map stale CDP errors
- [#77841](https://github.com/anomalyco/opencode/pull/77841) feat(ai): add Alibaba async video-synthesis protocol

#### 🐛 New Issues
- [#77859](https://github.com/anomalyco/opencode/issues/77859) Long-running session progressively deteriorates after model switch, eventually becoming permanently unusable `pending close` `triaging` `type/bug` `area/service` 💬5
- [#77649](https://github.com/anomalyco/opencode/issues/77649) Error: Upstream request failed: [422102] The image or video could not be retrieved or processed. Please check that the media URL is accessible and try again later. `reproduced` `type/bug` `area/providers` `inference/free-tier` 💬4
- [#77737](https://github.com/anomalyco/opencode/issues/77737) Free Usage Limit Reached Before First Use `pending close` `triaging` `type/support` `inference/free-tier` 💬4
- [#77890](https://github.com/anomalyco/opencode/issues/77890) snapshot: packs store most file versions whole because pack-objects gets no file names `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#77868](https://github.com/anomalyco/opencode/issues/77868) desktop: a running `shell` call from a plugin is headed "Updates" instead of "Ran 1 command" `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#77875](https://github.com/anomalyco/opencode/issues/77875) session: in-flight turn dies with the server (retirado por el autor) `type/bug` `area/service` `version/v2` `platform/macos` 💬2
- [#77866](https://github.com/anomalyco/opencode/issues/77866) desktop: a large paste disappears if its upload fails `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#77850](https://github.com/anomalyco/opencode/issues/77850) free usage limit bug `type/bug` `inference/free-tier` `version/v2` `platform/windows` 💬2
- [#77867](https://github.com/anomalyco/opencode/issues/77867) desktop plugins: `Sessions.RoutedChanged` passes a session without `serverId` `reproduced` `type/bug` `area/plugins` `version/v2` 💬2
- [#77746](https://github.com/anomalyco/opencode/issues/77746) [FEATURE]:Expose the client's auto-accept permissions mode to plugins `type/feature` `area/plugins` `version/v2` `platform/macos` 💬2
- [#77851](https://github.com/anomalyco/opencode/issues/77851) On v2.7.0, DRI_PRIME selects the iGPU but the app crashes on dmabuf import instead of showing a window `type/bug` `area/desktop` `version/v2` `platform/linux` 💬2
- [#77785](https://github.com/anomalyco/opencode/issues/77785) providers: console-nvidia fails with JWT/JWS serialization error even after fresh device-flow sign-in `triaging` `type/bug` `area/providers` `version/v2` 💬2
- [#77843](https://github.com/anomalyco/opencode/issues/77843) macOS: standard text-editing shortcuts do nothing in the built-in browser `type/bug` `status/repro-plausible` `area/desktop` `version/v2` 💬2
- [#77830](https://github.com/anomalyco/opencode/issues/77830) Desktop: local server on 127.0.0.2 shows IP and port instead of hostname in sidebar `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#77800](https://github.com/anomalyco/opencode/issues/77800) cli: plugin check reports "(current)" for server plugins when the update check failed `type/bug` `status/repro-simulated` `area/cli` `version/v2` 💬2
- [#77799](https://github.com/anomalyco/opencode/issues/77799) Permission prompt stays active while a dialog is open `type/bug` `status/repro-simulated` `area/tui` `version/v2` 💬2
- [#77891](https://github.com/anomalyco/opencode/issues/77891) `SIGUSR2` kills headless `serve`/`run` processes (unhandled signal, exit 140) `reproduced` `type/bug` `area/service` `version/v2` 💬1
- [#77887](https://github.com/anomalyco/opencode/issues/77887) [FEATURE]: Desktop GUI plugin API: propagate busy/unread activity from linked side sessions to a parent session's sidebar row `type/feature` `area/plugins` `version/v2` 💬1
- [#77879](https://github.com/anomalyco/opencode/issues/77879) server: Failed to drain Session — session_message insert fails under many standalone processes on one shared opencode.db `triaging` `type/bug` `area/sessions-storage` `version/v2` 💬1
- [#77865](https://github.com/anomalyco/opencode/issues/77865) desktop: long pasted text is only kept in the temp folder, so a queued or older message can lose it `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬1
- [#77845](https://github.com/anomalyco/opencode/issues/77845) [FEATURE]: allow automation prompt actions to attach skills `type/feature` `area/core` `version/v2` 💬1
- [#77839](https://github.com/anomalyco/opencode/issues/77839) [FEATURE]: Show active agents and real-time inference status `type/feature` `area/desktop` 💬1
- [#77828](https://github.com/anomalyco/opencode/issues/77828) desktop: Tool result images remain blank after session restore due to history page deduplication `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬1
- [#77827](https://github.com/anomalyco/opencode/issues/77827) [FEATURE]: Expose timeline at-end state to GUI plugins `type/feature` `area/plugins` `version/v2` 💬1
- [#77823](https://github.com/anomalyco/opencode/issues/77823) [FEATURE]: window.bottom — document or support horizontal composition of multiple plugins' slot contributions `type/feature` `area/plugins` `version/v2` `platform/macos` 💬1
- [#77821](https://github.com/anomalyco/opencode/issues/77821) [FEATURE]: Resume length-truncated replies inside the open assistant turn on supported local servers `type/feature` `area/core` `version/v2` 💬1
- [#77817](https://github.com/anomalyco/opencode/issues/77817) QwenCloud Token Plan provider uses generic Anthropic Messages parser `type/feature` `area/providers` `version/v2` 💬1
- [#77815](https://github.com/anomalyco/opencode/issues/77815) Allow us to change our names on turbl `type/feature` 💬1
- [#77814](https://github.com/anomalyco/opencode/issues/77814) [FEATURE]: Let GUI plugins position native session rows relative to each other `type/feature` `area/plugins` `version/v2` 💬1
- [#77805](https://github.com/anomalyco/opencode/issues/77805) Erro ao iniciar `type/bug` `area/service` `version/v2` `platform/windows` 💬1
- [#77801](https://github.com/anomalyco/opencode/issues/77801) [FEATURE]: get npm registry credentials for plugin installs and updates from a command `type/feature` `area/plugins` `version/v2` 💬1
- [#77869](https://github.com/anomalyco/opencode/issues/77869) INFORMATION, IMPORTANT

#### 🔒 Closed Issues
- [#61009](https://github.com/anomalyco/opencode/issues/61009) project: session list returns empty in a directory that became a git repo after first open
- [#77649](https://github.com/anomalyco/opencode/issues/77649) Error: Upstream request failed: [422102] The image or video could not be retrieved or processed. Please check that the media URL is accessible and try again later.
- [#77737](https://github.com/anomalyco/opencode/issues/77737) Free Usage Limit Reached Before First Use
- [#77875](https://github.com/anomalyco/opencode/issues/77875) session: in-flight turn dies with the server (retirado por el autor)
- [#77850](https://github.com/anomalyco/opencode/issues/77850) free usage limit bug
- [#72296](https://github.com/anomalyco/opencode/issues/72296) desktop: existing automations fail with session not found after upgrading to 2.6.1 when the project directory becomes a git repo
- [#77785](https://github.com/anomalyco/opencode/issues/77785) providers: console-nvidia fails with JWT/JWS serialization error even after fresh device-flow sign-in
- [#71431](https://github.com/anomalyco/opencode/issues/71431) core: cached Location keeps its stale project ID after a first root commit
- [#77828](https://github.com/anomalyco/opencode/issues/77828) desktop: Tool result images remain blank after session restore due to history page deduplication
- [#77817](https://github.com/anomalyco/opencode/issues/77817) QwenCloud Token Plan provider uses generic Anthropic Messages parser
- [#77815](https://github.com/anomalyco/opencode/issues/77815) Allow us to change our names on turbl
- [#77805](https://github.com/anomalyco/opencode/issues/77805) Erro ao iniciar
- [#77869](https://github.com/anomalyco/opencode/issues/77869) INFORMATION, IMPORTANT

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,740 · **Open issues:** 2,665 · **Last push:** <1h ago

On January 1, 2027, there were no new releases for Qwen Code, but several significant features and fixes were merged into the codebase. Notably, PR #23591 introduced capability-gated proactive orchestration guidance for daemon sub-sessions, which is expected to enhance session management. Additional enhancements included improvements to the web shell, with PR #23468 allowing users to view workspace build counts during timed waits, and PR #23464 displaying session shell activity alongside these waits. Among the new issues, #23492 drew attention as the main CI pipeline failed due to an error in the interactive TUI agent loop tests, highlighting potential challenges in maintaining test stability. Overall, the day focused on incremental improvements rather than major overhauls.

#### ✅ Merged PRs
- [#23591](https://github.com/QwenLM/qwen-code/pull/23591) feat(core): add capability-gated proactive orchestration guidance for daemon sub-sessions
- [#23568](https://github.com/QwenLM/qwen-code/pull/23568) fix(acp-bridge): suppress timeline dividers for initial session model and effort selection
- [#23554](https://github.com/QwenLM/qwen-code/pull/23554) feat(web-shell): move the desktop model picker next to Send
- [#23563](https://github.com/QwenLM/qwen-code/pull/23563) fix(cli): gate pre-init background composer and update cron interactive assertion
- [#23468](https://github.com/QwenLM/qwen-code/pull/23468) feat(web-shell): Show workspace build counts during timed waits
- [#23464](https://github.com/QwenLM/qwen-code/pull/23464) feat(web-shell): Show session shell activity alongside timed waits
- [#23322](https://github.com/QwenLM/qwen-code/pull/23322) feat(web-shell): manage saved terminal tabs and explain capacity failures

#### 🐛 New Issues
- [#23492](https://github.com/QwenLM/qwen-code/issues/23492) Main CI failed: E2E Tests — interactive/tui-agent-loop-parity.test.ts > … > 'a UserPromptSubmit hook that blocks' (+1 more) `status/needs-triage` `type/bug` 💬78
- [#23495](https://github.com/QwenLM/qwen-code/issues/23495) Main CI failed: Qwen Code CI — build-artifact.test.ts > … > scopes every component CSS rule to a WebShell root via native @scope `status/needs-triage` `type/bug` 💬38
- [#23570](https://github.com/QwenLM/qwen-code/issues/23570) Main CI failed: Qwen Code CI — src/server/session-list-etag.live-overlay.test.ts > … > reuses persisted baseline, org snapshot, sidecars, an… `status/needs-triage` `type/bug` 💬8
- [#23558](https://github.com/QwenLM/qwen-code/issues/23558) feat(core): Resume truncated replies inside the open assistant turn on self-hosted models `priority/P2` `type/feature-request` `category/core` `scope/content-generation` 💬5
- [#23581](https://github.com/QwenLM/qwen-code/issues/23581) deflake: packages/serve/src/server/session-list-etag.live-overlay.test.ts › session-list stable persisted page & O(live) overlay > reuses persisted baseline, org snapshot, sidecars, and cron state on live-only misses without re-reading disk `status/in-review` `priority/P1` `type/bug` `scope/testing` 💬4
- [#23463](https://github.com/QwenLM/qwen-code/issues/23463) Repeated successful read-only shell calls can loop until the provider rejects the turn `status/in-review` `priority/P2` `type/bug` `category/core` 💬4
- [#23439](https://github.com/QwenLM/qwen-code/issues/23439) feat(web-shell): align Managed Agent session header and composer chrome with standard Web Shell `status/in-review` `priority/P2` `type/feature-request` `category/ui` 💬4
- [#23473](https://github.com/QwenLM/qwen-code/issues/23473) feat(managed-agent): Support multiple independent Workspaces in one external Worker process `priority/P2` `type/feature-request` `need-discussion` `area: managed` 💬4
- [#23594](https://github.com/QwenLM/qwen-code/issues/23594) OpenRouter context overflow errors lose the requested token count `priority/P2` `type/bug` `category/core` 💬3
- [#23449](https://github.com/QwenLM/qwen-code/issues/23449) bug(desktop): browser-local UI settings (font size, chat width, panel state) reset on every restart — per-origin localStorage lost with the ephemeral daemon port `status/in-review` `priority/P2` `type/bug` `scope/web-shell` 💬3
- [#23601](https://github.com/QwenLM/qwen-code/issues/23601) Web Shell: opening workspace tools from a Managed session silently targets the local daemon `priority/P2` `status/needs-triage` `type/bug` `category/ui` 💬2
- [#23603](https://github.com/QwenLM/qwen-code/issues/23603) Web Shell: Managed session creation offers worktree isolation even when the workspace disallows it `priority/P2` `type/bug` `scope/web-shell` `area: managed` 💬2
- [#23602](https://github.com/QwenLM/qwen-code/issues/23602) Web Shell: cancelled Managed turns show an empty queue and closing sessions appear closed `priority/P2` `status/needs-triage` `type/bug` `category/ui` 💬2
- [#23600](https://github.com/QwenLM/qwen-code/issues/23600) Managed Agent: let a second session use an idle external Shell workspace without closing the first `priority/P2` `type/feature-request` `scope/session-management` `area: managed` 💬2
- [#23599](https://github.com/QwenLM/qwen-code/issues/23599) tracking(web-shell): make daemon and Managed workspaces predictable in the same window `priority/P2` `type/feature-request` `scope/web-shell` `area: managed` 💬2
- [#23605](https://github.com/QwenLM/qwen-code/issues/23605) Web Shell: open the selected Managed workspace’s Git diff from the conversation `priority/P3` `type/feature-request` `category/ui` `scope/web-shell` 💬2
- [#23604](https://github.com/QwenLM/qwen-code/issues/23604) Web Shell: a Managed workspace without file browsing still offers @ Files and reports no results `priority/P2` `status/needs-triage` `type/bug` `category/ui` 💬2
- [#23606](https://github.com/QwenLM/qwen-code/issues/23606) deflake: packages/serve/src/server/session-list-etag.live-overlay.test.ts › session-list stable persisted page & O(live) overlay › reuses persisted baseline, org snapshot, sidecars, and cron state on live-only misses without re-reading disk `status/ready-for-agent` 💬2
- [#23562](https://github.com/QwenLM/qwen-code/issues/23562) Release Failed for v0.35.1-nightly.20261231.41d5fb11 on 2026-12-31 `type/bug` `status/ready-for-agent` 💬2
- [#23564](https://github.com/QwenLM/qwen-code/issues/23564) Feature request: configurable mouse-wheel scroll lines `priority/P3` `status/needs-triage` `type/feature-request` `category/ui` 💬2
- [#23557](https://github.com/QwenLM/qwen-code/issues/23557) docs(tools): add Wayfern to the web search MCP services `priority/P3` `type/documentation` `category/integration` `scope/mcp` 💬2
- [#23483](https://github.com/QwenLM/qwen-code/issues/23483) Managed Agent: Harness-initiated wake Turns ignore Session modelSelection and reasoningEffort `priority/P1` `type/bug` `scope/model-switching` `area: managed` 💬2
- [#23556](https://github.com/QwenLM/qwen-code/issues/23556) Edit tool can't find Bengali, Punjabi, Odia, Assamese and Hindi text that Qwen's tokenizer converts to NFC `priority/P2` `type/bug` `category/tools` `scope/file-operations` 💬2
- [#23547](https://github.com/QwenLM/qwen-code/issues/23547) tracking: Qwen Code 1.x beta migration — compatibility gaps between Legacy and Next engines `priority/P1` `type/feature-request` `scope/cli` `1.x` 💬2
- [#23528](https://github.com/QwenLM/qwen-code/issues/23528) TypeScript SDK returns an unusable session ID after a successful fork `priority/P2` `type/bug` `category/integration` `scope/session-management` 💬2
- [#23535](https://github.com/QwenLM/qwen-code/issues/23535) Five per-minute channel loops can indefinitely delay a daily report `priority/P2` `type/bug` `roadmap/background-automation` 💬2
- [#23450](https://github.com/QwenLM/qwen-code/issues/23450) feat(qwen): Publish dual-engine @qwen-code/qwen-code 1.x prereleases with --engine=next|legacy switching `status/needs-triage` `type/feature-request` `scope/packaging` `need-discussion` 💬2
- [#23467](https://github.com/QwenLM/qwen-code/issues/23467) feat(managed-agent): Let Send now deliver queued messages while a foreground shell command is running `priority/P2` `type/feature-request` `area: managed` `managed-agent-server` 💬2
- [#23466](https://github.com/QwenLM/qwen-code/issues/23466) feat(managed-agent): Support baseline and path-scoped Workspace rules from .qwen/rules/ `priority/P2` `type/feature-request` `scope/memory` `area: managed` 💬2
- [#23434](https://github.com/QwenLM/qwen-code/issues/23434) perf(managed-agent): avoid uncached Worker environment POST /attest on every warm and session detail read `status/in-review` `priority/P2` `type/bug` `category/performance` 💬2
- [#23455](https://github.com/QwenLM/qwen-code/issues/23455) Main CI failed: SDK Java — RuntimeBrokerServiceTest.lapsedCancelledInvocationThatCompletesIsFencedAsUnknown (+136 more) `status/needs-triage` `type/bug` 💬1
- [#23559](https://github.com/QwenLM/qwen-code/issues/23559) Main CI failed: SDK Java — WorkspaceFileProcessTest.gitIdentityTimeoutStopsWorkerAndBothGitProcesses (+1 more) `status/needs-triage` `type/bug`
- [#23545](https://github.com/QwenLM/qwen-code/issues/23545) Main CI failed: Desktop Checks — Desktop Checks > … > Run actions/upload-artifact@043fb46d1a93c77aae656e7c1c64a875d1fc6a0a (+4 more) `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2027-01-01)
- [#23495](https://github.com/QwenLM/qwen-code/issues/23495) Main CI failed: Qwen Code CI — build-artifact.test.ts > … > scopes every component CSS rule to a WebShell root via native @scope
- [#23570](https://github.com/QwenLM/qwen-code/issues/23570) Main CI failed: Qwen Code CI — src/server/session-list-etag.live-overlay.test.ts > … > reuses persisted baseline, org snapshot, sidecars, an…
- [#23463](https://github.com/QwenLM/qwen-code/issues/23463) Repeated successful read-only shell calls can loop until the provider rejects the turn
- [#16992](https://github.com/QwenLM/qwen-code/issues/16992) Web Shell: workspace picker first selection silently reverted to the previous workspace
- [#23439](https://github.com/QwenLM/qwen-code/issues/23439) feat(web-shell): align Managed Agent session header and composer chrome with standard Web Shell
- [#22945](https://github.com/QwenLM/qwen-code/issues/22945) feat(managed-agent): support session model and reasoning selection (including thinking off) for external workspaces and custom agents
- [#20436](https://github.com/QwenLM/qwen-code/issues/20436) Web Shell Git diff preview shows another file’s patch for paths containing brackets
- [#23284](https://github.com/QwenLM/qwen-code/issues/23284) bug(core,serve): SkillManager misses workspace project skills for sessions started in subdirectory workingDir via bootstrap-and-prompt
- [#11945](https://github.com/QwenLM/qwen-code/issues/11945) MCP Apps: Amplitude chart UI rejected by fixed 1 MiB HTML limit and 10s resource timeout
- [#23562](https://github.com/QwenLM/qwen-code/issues/23562) Release Failed for v0.35.1-nightly.20261231.41d5fb11 on 2026-12-31
- [#23483](https://github.com/QwenLM/qwen-code/issues/23483) Managed Agent: Harness-initiated wake Turns ignore Session modelSelection and reasoningEffort
- [#23528](https://github.com/QwenLM/qwen-code/issues/23528) TypeScript SDK returns an unusable session ID after a successful fork
- [#23345](https://github.com/QwenLM/qwen-code/issues/23345) GPT-5.2/5.3 Chat and GPT-5.3 Codex-Spark get the 128K GPT-5 output limit, above what they accept
- [#23535](https://github.com/QwenLM/qwen-code/issues/23535) Five per-minute channel loops can indefinitely delay a daily report
- [#18436](https://github.com/QwenLM/qwen-code/issues/18436) bug(hooks): every installed Mod warns `Hook event "modules" ... is not supported`
- [#23365](https://github.com/QwenLM/qwen-code/issues/23365) fix(managed-agent): bound HarnessWorkPoll reply body to MEDIUMBLOB 0xFFFFFF limit (#23117 follow-up)
- [#23434](https://github.com/QwenLM/qwen-code/issues/23434) perf(managed-agent): avoid uncached Worker environment POST /attest on every warm and session detail read
- [#23389](https://github.com/QwenLM/qwen-code/issues/23389) Main CI failed: tui-parity — installed/npm-distribution.test.ts > npx-lifecycle-enabled native uses actual installed entry and exits natur…

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#525](https://github.com/anthropics/skills/pull/525) Add pyxel skill for retro game development
- [#2215](https://github.com/anthropics/skills/pull/2215) fix(slack-gif-creator): convert ndarray frames to RGB in add_frame

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 397,220 · **Open issues:** 10,214 · **Last push:** <1h ago

On January 1, 2027, OpenClaw released version 2026.12.25, which included 189 commits and introduced significant features such as enhanced rollback capabilities during upgrade failures and the ability for knowledge page owners to compare and restore saved content. In addition, version 2026.11.36 was released as an extended-stable version with critical security updates and improved model support. Among the notable merged pull requests, fixes were implemented to ensure SQLite writes do not timeout during clock changes and to improve interaction flows in the chat interface. However, the day was marred by the emergence of a new bug regarding missed turns in open chat when session updates occur rapidly, which has already drawn attention from the community.

#### 🚀 New Releases
- [v2026.12.25](https://github.com/openclaw/openclaw/releases/tag/v2026.12.25) openclaw 2026.12.25
- [v2026.11.36](https://github.com/openclaw/openclaw/releases/tag/v2026.11.36) openclaw 2026.11.36
- [v2026.12.24](https://github.com/openclaw/openclaw/releases/tag/v2026.12.24) openclaw 2026.12.24

#### ✅ Merged PRs
- [#236768](https://github.com/openclaw/openclaw/pull/236768) docs: update maturity scorecard
- [#232016](https://github.com/openclaw/openclaw/pull/232016) fix: show the full recovery command when a config update is blocked
- [#238134](https://github.com/openclaw/openclaw/pull/238134) refactor(worktrees): skip unused Git repositories in shallow refresh tests
- [#233507](https://github.com/openclaw/openclaw/pull/233507) fix: keep SQLite writes from timing out early when the clock changes on Bun
- [#231939](https://github.com/openclaw/openclaw/pull/231939) fix: show the correct tool output and status in exported conversations
- [#232204](https://github.com/openclaw/openclaw/pull/232204) docs: clarify root memory repair and USER.md size limit
- [#238147](https://github.com/openclaw/openclaw/pull/238147) fix: remove finished messages from a session's saved queue order
- [#212374](https://github.com/openclaw/openclaw/pull/212374) docs: find a model that fits your hardware with llmman search
- [#237282](https://github.com/openclaw/openclaw/pull/237282) fix(doctor): keep the selected CLI context in the HEARTBEAT.md migration hint
- [#237277](https://github.com/openclaw/openclaw/pull/237277) fix(doctor): keep the selected CLI context in the pending credential repair hints
- [#237275](https://github.com/openclaw/openclaw/pull/237275) fix(doctor): keep the selected CLI context in the pending model catalog repair hints
- [#237271](https://github.com/openclaw/openclaw/pull/237271) fix(doctor): keep the selected CLI context in the state-schema repair hint
- [#238130](https://github.com/openclaw/openclaw/pull/238130) fix: tell plugin authors that removal of old SDK calls is postponed
- [#238138](https://github.com/openclaw/openclaw/pull/238138) fix: let Learn from chat history save the page for what it learned
- [#238143](https://github.com/openclaw/openclaw/pull/238143) fix(agents): keep lasting facts when memory notes wait for the owner
- [#238126](https://github.com/openclaw/openclaw/pull/238126) fix(agents): trim old history in side chats that start with an omitted photo
- [#238113](https://github.com/openclaw/openclaw/pull/238113) refactor(agents): reuse validated profile ancestry
- [#238052](https://github.com/openclaw/openclaw/pull/238052) fix: let Reload reopen dashboard pages after a cached 404
- [#238099](https://github.com/openclaw/openclaw/pull/238099) refactor(agents): test Stop traversal once with unrelated history
- [#233280](https://github.com/openclaw/openclaw/pull/233280) Codex: show banked rate-limit resets in /codex status
- [#238096](https://github.com/openclaw/openclaw/pull/238096) fix: honor the saved language for Deepgram transcription
- [#231766](https://github.com/openclaw/openclaw/pull/231766) fix(gateway): say how to enable a channel plugin after installing it in the background
- [#231743](https://github.com/openclaw/openclaw/pull/231743) fix(doctor): point to the config backup before suggesting gateway.mode edits
- [#222605](https://github.com/openclaw/openclaw/pull/222605) fix: let infer model run use configured model aliases
- [#231670](https://github.com/openclaw/openclaw/pull/231670) fix: stop doctor --lint from sometimes failing on its own temporary files
- [#238124](https://github.com/openclaw/openclaw/pull/238124) fix: stop showing "Used tools" in Agents API chats without tools
- [#238121](https://github.com/openclaw/openclaw/pull/238121) fix: keep internal reads working after the browser disconnects
- [#231320](https://github.com/openclaw/openclaw/pull/231320) fix: keep expired plugin-state cleanup within the writing namespace
- [#237997](https://github.com/openclaw/openclaw/pull/237997) fix: let Quick start verify a model available to your ClawRouter key
- [#238110](https://github.com/openclaw/openclaw/pull/238110) perf(ios): ask about a stuck message once per connection
- [#237883](https://github.com/openclaw/openclaw/pull/237883) fix: show the real result when the answer to an approval is lost
- [#238023](https://github.com/openclaw/openclaw/pull/238023) fix: report the Gateway as degraded when short freezes keep repeating
- [#238123](https://github.com/openclaw/openclaw/pull/238123) fix(doctor): mention an old group list in the QQBot groups note
- [#231135](https://github.com/openclaw/openclaw/pull/231135) fix: show which config directory needs write access when changing settings
- [#231394](https://github.com/openclaw/openclaw/pull/231394) fix(cli): name the secret that stopped a command
- [#231763](https://github.com/openclaw/openclaw/pull/231763) fix(telegram): allow removing accounts whose bot token is in protected storage
- [#231680](https://github.com/openclaw/openclaw/pull/231680) fix(matrix): keep backing up room keys after the send that started it ends
- [#193592](https://github.com/openclaw/openclaw/pull/193592) fix(streaming): Chinese, Japanese, Hindi and Arabic replies are cut mid-word or mid-sentence in block streaming
- [#238106](https://github.com/openclaw/openclaw/pull/238106) fix: bring Control UI CSS back under its size budget
- [#238118](https://github.com/openclaw/openclaw/pull/238118) fix(ui): fork the global chat shown in the selected row
- [#238044](https://github.com/openclaw/openclaw/pull/238044) refactor(config): analyze the Control UI schema once for both contract tests
- [#231906](https://github.com/openclaw/openclaw/pull/231906) fix: avoid loading completion twice in Bash and Zsh dotfiles
- [#231891](https://github.com/openclaw/openclaw/pull/231891) fix: keep Zsh Tab completion working with attached short option values
- [#235386](https://github.com/openclaw/openclaw/pull/235386) fix: open saved chats sooner when the network stalls
- [#222824](https://github.com/openclaw/openclaw/pull/222824) fix: doctor removes stale plugin copies whose manifest uses JSON5
- [#238073](https://github.com/openclaw/openclaw/pull/238073) fix: tell agents which fields to use when checking a running command
- [#219917](https://github.com/openclaw/openclaw/pull/219917) fix: report malformed scheduled turns as failures
- [#207278](https://github.com/openclaw/openclaw/pull/207278) fix(browser): keep a blocked subframe request from failing the whole action
- [#238075](https://github.com/openclaw/openclaw/pull/238075) fix: keep Linux profile commands current after updates
- [#215266](https://github.com/openclaw/openclaw/pull/215266) fix: keep thinking on when a llama.cpp model rejects the requested reasoning level
- [#238062](https://github.com/openclaw/openclaw/pull/238062) feat: let a client change the order of waiting messages
- [#230063](https://github.com/openclaw/openclaw/pull/230063) fix(exec): parse the carried exec script once
- [#207464](https://github.com/openclaw/openclaw/pull/207464) fix(cli): let an admin device see other devices in devices list
- [#238107](https://github.com/openclaw/openclaw/pull/238107) fix: keep plugin release checks green while old SDK calls await removal
- [#238112](https://github.com/openclaw/openclaw/pull/238112) fix: make the packaged provider-failure test pass when CI runs it with Bun
- [#238074](https://github.com/openclaw/openclaw/pull/238074) fix: distinguish matching prefixes from matching lines in edit errors
- [#236008](https://github.com/openclaw/openclaw/pull/236008) docs: add OpenClaw 2026.12.25 patch release notes
- [#235817](https://github.com/openclaw/openclaw/pull/235817) fix: keep existing Slack channel rules when adding a channel
- [#237806](https://github.com/openclaw/openclaw/pull/237806) fix: keep answers in order after reload in Agents API chats
- [#238098](https://github.com/openclaw/openclaw/pull/238098) fix(gateway): replace an older search even when its filters are in another order
- [#238022](https://github.com/openclaw/openclaw/pull/238022) fix: name the plugin that freezes every chat when it starts programs
- [#238047](https://github.com/openclaw/openclaw/pull/238047) fix(cron): ignore inherited job names in run history
- [#237978](https://github.com/openclaw/openclaw/pull/237978) fix(agents): keep lasting facts for memory notes after a long break
- [#238065](https://github.com/openclaw/openclaw/pull/238065) fix(knowledge): continue learning after a premature checkpoint request
- [#238088](https://github.com/openclaw/openclaw/pull/238088) fix(qqbot): keep bots online after an update with several accounts
- [#218571](https://github.com/openclaw/openclaw/pull/218571) fix: stop blaming a failed tool when an ACP agent cancels its turn
- [#237934](https://github.com/openclaw/openclaw/pull/237934) test(auto-reply): consolidate successful queue wake retries
- [#237951](https://github.com/openclaw/openclaw/pull/237951) fix: describe local images without filename extensions
- [#234008](https://github.com/openclaw/openclaw/pull/234008) docs: fix the broken lark-cli meeting skill link in Feishu troubleshooting
- [#238082](https://github.com/openclaw/openclaw/pull/238082) refactor(agents): keep profile citations out of runtime bundles
- [#232851](https://github.com/openclaw/openclaw/pull/232851) fix(infra): clear measured worker floor pressure on memory recovery
- [#237939](https://github.com/openclaw/openclaw/pull/237939) fix: keep Linux node pairing when reinstalling with a custom state directory
- [#238001](https://github.com/openclaw/openclaw/pull/238001) docs: decline new third-party hosting and model provider listings by default
- [#237984](https://github.com/openclaw/openclaw/pull/237984) fix: keep cron failure notices in the failed attempt’s trace
- [#238063](https://github.com/openclaw/openclaw/pull/238063) fix: answer the first message after a long break instead of failing
- [#238057](https://github.com/openclaw/openclaw/pull/238057) fix(ios): keep the jump button and empty-chat message steady beside the session list
- [#238070](https://github.com/openclaw/openclaw/pull/238070) fix: return the link when GitHub’s answer to a comment or issue gets lost
- [#236968](https://github.com/openclaw/openclaw/pull/236968) fix: name the right path option when setup cannot find the folder to import
- [#237295](https://github.com/openclaw/openclaw/pull/237295) fix: keep draft notes when recalling one-line commands in Web Chat
- [#236734](https://github.com/openclaw/openclaw/pull/236734) fix(slack): stop queued replies to deleted DMs
- [#232971](https://github.com/openclaw/openclaw/pull/232971) fix(memory-wiki): show late search hits in long snippets
- [#237996](https://github.com/openclaw/openclaw/pull/237996) fix: show whether a message to another chat was sent, queued or failed
- [#225250](https://github.com/openclaw/openclaw/pull/225250) fix: keep Codex background commands visible after a final reply
- [#228627](https://github.com/openclaw/openclaw/pull/228627) fix: keep project-tagged memory entries in CLI sessions
- [#237982](https://github.com/openclaw/openclaw/pull/237982) fix: block workspace tar options from host environment
- [#238067](https://github.com/openclaw/openclaw/pull/238067) fix(acp): report unresolved models as failed turns
- [#237989](https://github.com/openclaw/openclaw/pull/237989) fix: stop saying a reply failed while its picture is still coming
- [#238055](https://github.com/openclaw/openclaw/pull/238055) fix: apply per-person tool rules to `openclaw agent` messages
- [#237956](https://github.com/openclaw/openclaw/pull/237956) fix: find notes after switching memory search from chats only
- [#238058](https://github.com/openclaw/openclaw/pull/238058) chore: cover required Messages thinking through session startup
- [#236738](https://github.com/openclaw/openclaw/pull/236738) fix: tell users to stop the Gateway before rebuilding a stale memory index
- [#196186](https://github.com/openclaw/openclaw/pull/196186) docs: explain DNS setup and Gateway publishing boundaries
- [#237394](https://github.com/openclaw/openclaw/pull/237394) fix: find Korean and Japanese filenames copied from macOS in chat search
- [#238021](https://github.com/openclaw/openclaw/pull/238021) fix(model-catalog): ignore inherited provider entries in remote overlay lookups
- [#237473](https://github.com/openclaw/openclaw/pull/237473) fix: prepare baseline signing requests without storing unsigned commits
- [#238054](https://github.com/openclaw/openclaw/pull/238054) fix: keep chat retry tests from failing on slow CI runners
- [#238008](https://github.com/openclaw/openclaw/pull/238008) fix: deliver a nested subagent's final answer when its workers finish together
- [#232388](https://github.com/openclaw/openclaw/pull/232388) docs: explain when channel plugins receive child sessions without creation details
- [#238048](https://github.com/openclaw/openclaw/pull/238048) test: let the Gateway finish stopping in the late import test
- [#237776](https://github.com/openclaw/openclaw/pull/237776) fix: restore main-chat unread dots in Show all
- [#237988](https://github.com/openclaw/openclaw/pull/237988) fix: keep paused messages held in ACP chats and after a failed "Send now"
- [#238040](https://github.com/openclaw/openclaw/pull/238040) fix(sessions): keep reusing chat branch lists after a Gateway restart
- [#237151](https://github.com/openclaw/openclaw/pull/237151) feat(chat): preview managed attachments with viewer plugins
- [#238033](https://github.com/openclaw/openclaw/pull/238033) fix(discord): match channel rules by ID and shortened name
- [#238025](https://github.com/openclaw/openclaw/pull/238025) fix(doctor): say when a QQBot account's groups are off
- [#238024](https://github.com/openclaw/openclaw/pull/238024) perf(sessions): reuse the chat file list after a finished turn
- [#232754](https://github.com/openclaw/openclaw/pull/232754) fix: wake the parent agent when its helper finishes, even while the helper's memory is being saved
- [#238017](https://github.com/openclaw/openclaw/pull/238017) fix: bring back Try again on the latest failed reply
- [#232656](https://github.com/openclaw/openclaw/pull/232656) fix: keep memory search current when a long chat gets messages during its update
- [#237828](https://github.com/openclaw/openclaw/pull/237828) refactor(tui): avoid rebuilding startup replies for each test frame
- [#237955](https://github.com/openclaw/openclaw/pull/237955) fix(whatsapp): answer direct messages missed during a long outage
- [#237971](https://github.com/openclaw/openclaw/pull/237971) test(ios): run the open diagram test hourly again
- [#231128](https://github.com/openclaw/openclaw/pull/231128) fix: wait for a free Claude CLI session instead of failing the turn
- [#233384](https://github.com/openclaw/openclaw/pull/233384) fix(memory-wiki): stop re-unlinking hardlinked vault pages on write retry
- [#237887](https://github.com/openclaw/openclaw/pull/237887) perf(knowledge): keep empty messages and transport details out of chat learning
- [#237899](https://github.com/openclaw/openclaw/pull/237899) fix: align sent messages with the rest of the agent’s turn in chat
- [#238003](https://github.com/openclaw/openclaw/pull/238003) fix: check whether the chat was archived before saying it couldn’t be confirmed
- [#237967](https://github.com/openclaw/openclaw/pull/237967) fix: link restart wakes to interrupted background commands
- [#237995](https://github.com/openclaw/openclaw/pull/237995) chore(i18n): refresh native locales
- [#237970](https://github.com/openclaw/openclaw/pull/237970) fix: pause linked automations reliably when you archive or delete a chat
- [#237949](https://github.com/openclaw/openclaw/pull/237949) fix(fal): generate 1:3 GPT Image 2.5 images
- [#237780](https://github.com/openclaw/openclaw/pull/237780) fix: make chat search find everything without false incomplete warnings
- [#226438](https://github.com/openclaw/openclaw/pull/226438) fix: keep Active Memory's search notes from being added to chats as memories
- [#237991](https://github.com/openclaw/openclaw/pull/237991) fix(test): stop the chat position check from failing unrelated pull requests
- [#235759](https://github.com/openclaw/openclaw/pull/235759) fix: let plugin updates finish while prepared turns wait for reload
- [#235092](https://github.com/openclaw/openclaw/pull/235092) fix: return completed subagent replies after disk space is freed
- [#234581](https://github.com/openclaw/openclaw/pull/234581) fix(ios): send follow-ups after a Claude CLI progress note
- [#196515](https://github.com/openclaw/openclaw/pull/196515) fix(meme-maker): retain long captions in local images
- [#237986](https://github.com/openclaw/openclaw/pull/237986) refactor(anthropic): source the modern output limit from a profile
- [#237985](https://github.com/openclaw/openclaw/pull/237985) improve: start 62 end-to-end tests without building OpenClaw first
- [#222589](https://github.com/openclaw/openclaw/pull/222589) fix: show matching wiki snippets on pages with CR line endings
- [#174084](https://github.com/openclaw/openclaw/pull/174084) feat(openai): accept Codex v3 GPT-Live voices
- [#237840](https://github.com/openclaw/openclaw/pull/237840) docs: show an ExecStart that root updates accept
- [#237867](https://github.com/openclaw/openclaw/pull/237867) fix(gateway): keep a turn's tool settings after a restart
- [#232878](https://github.com/openclaw/openclaw/pull/232878) Don't drop queued `openclaw agent` messages when the Gateway restarts
- [#237529](https://github.com/openclaw/openclaw/pull/237529) feat: return to your last side chat and switch between them
- [#237973](https://github.com/openclaw/openclaw/pull/237973) fix: keep accepted sub-agent resumes confirmed while their run is being saved
- [#235741](https://github.com/openclaw/openclaw/pull/235741) fix: keep recently active cron sessions during age-based cleanup
- [#237941](https://github.com/openclaw/openclaw/pull/237941) fix(tts): store and resolve TTS personas as own entries

#### 🐛 New Issues
- [#237242](https://github.com/openclaw/openclaw/issues/237242) [Bug]: Open chat misses a settled turn when a session update follows it within 100 ms `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬3
- [#237580](https://github.com/openclaw/openclaw/issues/237580) [Bug]: Talk on Google Live says "Let me check…" before every agent consult (working tool result tells it to) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬3
- [#237449](https://github.com/openclaw/openclaw/issues/237449) Recurring `Too many shell commands` error on native Windows `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-info` 💬3
- [#237947](https://github.com/openclaw/openclaw/issues/237947) Checkout workflow loses momentum at cross-session authentication dependency and leaves stale totals after cart edits `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬2
- [#237870](https://github.com/openclaw/openclaw/issues/237870) [Bug]: skills_read resolves skill names case-sensitively while the CLI and the Control UI skill menu accept any case `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#237089](https://github.com/openclaw/openclaw/issues/237089) [Bug]: `sudo openclaw update` on a Linux system service drops the reply in progress, while a plain restart resumes it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#237490](https://github.com/openclaw/openclaw/issues/237490) Coordinator sub-agent's interim reply after a partial wake is announced as its final result `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#237611](https://github.com/openclaw/openclaw/issues/237611) [Bug] macOS and Web UI: missing unread dots for background replies when createdAt and lastReadAt are absent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#237187](https://github.com/openclaw/openclaw/issues/237187) [Feature]: Let a conversation switch between projects, not just move into one once `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#237532](https://github.com/openclaw/openclaw/issues/237532) OpenRouter Decision integration test fails on main: v1 calls now return the paid answer `P2` `clawsweeper:current-main-repro` `issue-rating: 🦀 challenger crab` `impact:other` 💬2
- [#236973](https://github.com/openclaw/openclaw/issues/236973) [Bug]: The Android app downloads the unchanged slash-command list again after every message and every time you open a chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#237424](https://github.com/openclaw/openclaw/issues/237424) [Bug]: memory_search hard-fails instead of serving keyword-only results when a local embedding query fails on retry `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬2
- [#237119](https://github.com/openclaw/openclaw/issues/237119) [Bug]: Small native history seeds can prevent the checkpoint request from reaching the model `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#237263](https://github.com/openclaw/openclaw/issues/237263) [Bug]: Automations due during a channel plugin replacement start 60 s late: cron tick fails with PluginInstanceUnavailableError (2026.12.25) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#237377](https://github.com/openclaw/openclaw/issues/237377) [Bug]: Backups made with --no-include-workspace may still archive the sandbox copies of managed worktrees `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#237102](https://github.com/openclaw/openclaw/issues/237102) Role-scoped Home chats for shared agents in multiplayer gateways `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#238166](https://github.com/openclaw/openclaw/issues/238166) The session batch timeout test can report zero responses before the batch finishes `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#238159](https://github.com/openclaw/openclaw/issues/238159) Manual compaction memory test can exceed its 60-second deadline in Node CI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238152](https://github.com/openclaw/openclaw/issues/238152) openclaw skills workshop help exits 1 and reports no command "help" `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237283](https://github.com/openclaw/openclaw/issues/237283) Doctor repair hints lose the selected profile or container context (plugin-host-links) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237279](https://github.com/openclaw/openclaw/issues/237279) Doctor repair hints lose the selected profile or container context (skill-upload) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237272](https://github.com/openclaw/openclaw/issues/237272) Doctor repair hints lose the selected profile or container context (sandbox-registry) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237281](https://github.com/openclaw/openclaw/issues/237281) Doctor repair hints lose the selected profile or container context (heartbeat-scratch) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237276](https://github.com/openclaw/openclaw/issues/237276) Doctor repair hints lose the selected profile or container context (catalog-creds) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237274](https://github.com/openclaw/openclaw/issues/237274) Doctor repair hints lose the selected profile or container context (plugin-catalog) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237270](https://github.com/openclaw/openclaw/issues/237270) Doctor repair hints lose the selected profile or container context (state-schema) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238150](https://github.com/openclaw/openclaw/issues/238150) [Bug]: Mantis evidence test fails in CI on boat-xlarge runners `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#238068](https://github.com/openclaw/openclaw/issues/238068) iOS: Side chat lookup subscribes to all Gateway events on MainActor `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238145](https://github.com/openclaw/openclaw/issues/238145) [Feature]: iOS — Configurable media cache size `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238142](https://github.com/openclaw/openclaw/issues/238142) [Bug]: Antigravity chats stay broken after agy deletes the conversation (resume fails on every message) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#237794](https://github.com/openclaw/openclaw/issues/237794) [Bug]: Gateway main thread spins 300 s in session-row projection (prepareSelection > selectionDirtyIds) after a config.patch hot reload, then stall recovery SIGKILLs it `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#238136](https://github.com/openclaw/openclaw/issues/238136) [Bug]: A refused automation pause shows no message after you open another automation `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#238135](https://github.com/openclaw/openclaw/issues/238135) [Bug]: Pre-compaction memory flush blocks reply dispatch for 200+ seconds with repeated failed read calls and rejects owner steering `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238132](https://github.com/openclaw/openclaw/issues/238132) iOS: Chat actions flash while a subagent is working `P2` `issue-rating: 🦪 silver shellfish` `maturity:stable` `impact:ux-friction` 💬1
- [#238104](https://github.com/openclaw/openclaw/issues/238104) [Bug]: Control UI CSS exceeds its fixed size budget on main `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#238128](https://github.com/openclaw/openclaw/issues/238128) Chat briefly shows a recovery card and then loses the error when a queued message starts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238120](https://github.com/openclaw/openclaw/issues/238120) [Bug]: doctor can block indefinitely on a recorded backup directory in a macOS-protected folder `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238111](https://github.com/openclaw/openclaw/issues/238111) [Bug]: Packaged provider transport test fails when the test runner uses Bun `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#238108](https://github.com/openclaw/openclaw/issues/238108) Direct DashScope SDK calls drop the 720P fallback size when the aspect ratio is `toString` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238101](https://github.com/openclaw/openclaw/issues/238101) Agent runtime label lookup resolves inherited Object.prototype entries `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238049](https://github.com/openclaw/openclaw/issues/238049) Android shows two hyphens as a single dash in chat messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#238091](https://github.com/openclaw/openclaw/issues/238091) iOS: markdown restyling computes inline-code UIFontMetrics eagerly on plain prose `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238086](https://github.com/openclaw/openclaw/issues/238086) iOS: seqGap recovery and Add sheet fire duplicate composer capability loads `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238083](https://github.com/openclaw/openclaw/issues/238083) iOS: first active scene after paired cold launch repeats offline removal check `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237922](https://github.com/openclaw/openclaw/issues/237922) [Feature]: Let an automation keep running after the chat that created it is archived `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237974](https://github.com/openclaw/openclaw/issues/237974) Cron failure notices can start an unrelated OpenTelemetry trace `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237908](https://github.com/openclaw/openclaw/issues/237908) scripts/pr falls back to full Git checkouts when core.hooksPath only contains non-checkout hooks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237907](https://github.com/openclaw/openclaw/issues/237907) Concurrent scripts/pr worktree creations serialize on one global capacity lock and can time out `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238056](https://github.com/openclaw/openclaw/issues/238056) iPad: jump button and empty-chat message bounce when the session list opens or closes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#238077](https://github.com/openclaw/openclaw/issues/238077) Android: provider accounts lists the same API key twice `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#238071](https://github.com/openclaw/openclaw/issues/238071) Session resetByChannel lookup resolves inherited Object.prototype entries `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238045](https://github.com/openclaw/openclaw/issues/238045) Cron run history can show inherited object properties as job names `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238064](https://github.com/openclaw/openclaw/issues/238064) [Feature]: Per-request Fast and served-tier receipt for model-only inference `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238060](https://github.com/openclaw/openclaw/issues/238060) [Bug]: Interactive preview does not appear in the Android app until the chat is reopened `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#238020](https://github.com/openclaw/openclaw/issues/238020) Remote model catalog overlay resolves inherited provider keys `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238053](https://github.com/openclaw/openclaw/issues/238053) Chat retry UI tests fail when the failed-reply row loads slowly `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238007](https://github.com/openclaw/openclaw/issues/238007) Nested subagent's final answer is lost when its workers finish together and the parent did not yield `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238050](https://github.com/openclaw/openclaw/issues/238050) iOS: Controls can stop responding to taps after a toast disappears `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238041](https://github.com/openclaw/openclaw/issues/238041) Web Chat: earlier messages shift down before a queued follow-up appears `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238034](https://github.com/openclaw/openclaw/issues/238034) iOS: stale liveWake persists after a woken run ends and disables the delegated-activity fast path `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238031](https://github.com/openclaw/openclaw/issues/238031) Android: Usage uses a filled icon in provider accounts `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#238036](https://github.com/openclaw/openclaw/issues/238036) Web Chat jumps down while a paused queue resumes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238016](https://github.com/openclaw/openclaw/issues/238016) [Bug]: The latest failed reply says "try again" but has no Try again button `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238028](https://github.com/openclaw/openclaw/issues/238028) iOS: background session activity invalidates sent-message rows and re-encodes tool payloads `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238026](https://github.com/openclaw/openclaw/issues/238026) iOS: confirming a sent photo album re-downloads already rendered thumbnails `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238018](https://github.com/openclaw/openclaw/issues/238018) iOS: portrait drawer toggles still trigger chat pane updates and mount unused slide anchors `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238012](https://github.com/openclaw/openclaw/issues/238012) [Feature]: Always show whether the agent is working, waiting or done (tracking issue) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238014](https://github.com/openclaw/openclaw/issues/238014) iOS: scrolling past a long reply reloads the full message and flashes the truncated preview `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238011](https://github.com/openclaw/openclaw/issues/238011) [Feature]: Make the Web and Android apps fast and light on data (tracking issue) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237896](https://github.com/openclaw/openclaw/issues/237896) Chat: “Sent message” cards start in the avatar column `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237966](https://github.com/openclaw/openclaw/issues/237966) [Bug]: Background commands stopped by the Gateway wake the chat without a trace link `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237987](https://github.com/openclaw/openclaw/issues/237987) [Feature]: Dictate messages on the device without a transcription service `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238005](https://github.com/openclaw/openclaw/issues/238005) Realtime voice catalog lookup resolves inherited voicesByModel keys `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237998](https://github.com/openclaw/openclaw/issues/237998) [Bug]: macOS 2026.12.25 Dashboard token missing with existing remote file SecretRef `bug` `regression` `P1` `clawsweeper:no-new-fix-pr` 💬1
- [#237999](https://github.com/openclaw/openclaw/issues/237999) [Bug]: `openclaw models auth --agent ops logout` deletes the key every agent uses, and only mentions ops `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#237881](https://github.com/openclaw/openclaw/issues/237881) [Bug]: `openclaw migrate claude` imports nothing when Claude Code and Claude Desktop have the same MCP server, and `--overwrite` does not help `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `P0` 💬1
- [#237990](https://github.com/openclaw/openclaw/issues/237990) Chat position rail end-to-end test fails intermittently `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237085](https://github.com/openclaw/openclaw/issues/237085) [Docs]: The Linux system service example uses an `ExecStart` that `sudo openclaw update` refuses `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237979](https://github.com/openclaw/openclaw/issues/237979) resolveQueueSettingsCore leaks Object.prototype entries and produces NaN debounce for prototype-named channels `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237972](https://github.com/openclaw/openclaw/issues/237972) Checking an accepted sub-agent resume can report it as unconfirmed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237976](https://github.com/openclaw/openclaw/issues/237976) Android: try a skill in chat from its page `P3` `issue-rating: 🌊 off-meta tidepool` `impact:ux-friction` 💬1
- [#237950](https://github.com/openclaw/openclaw/issues/237950) [Bug]: Pages in the macOS app start too far below the title bar `bug` `app: web-ui` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#237940](https://github.com/openclaw/openclaw/issues/237940) TTS persona lookup leaks Object.prototype properties and mutates map prototype for normalized __proto__ keys `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237819](https://github.com/openclaw/openclaw/issues/237819) [Bug]: path find returns YAML values that fail the filter when two keys share an address `no-stale` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬1
- [#237964](https://github.com/openclaw/openclaw/issues/237964) [Bug]: Gemini Live Talk breaks off an answer when a second one is ready `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237958](https://github.com/openclaw/openclaw/issues/237958) Model route compatibility test fails on main for GPT-5.6 Sol `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237960](https://github.com/openclaw/openclaw/issues/237960) Skill check fails on main: Auto Review skill reported for a missing install-skills.cjs `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237952](https://github.com/openclaw/openclaw/issues/237952) Queued session-entry patches commit one SQLite transaction per session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237943](https://github.com/openclaw/openclaw/issues/237943) [Bug]: Failed reply card tests and the unused export check fail on main `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#237511](https://github.com/openclaw/openclaw/issues/237511) [Bug]: Removing a dashboard widget has no confirmation, and a failed save on Android says nothing `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237929](https://github.com/openclaw/openclaw/issues/237929) OpenClawKit queued-message test fails intermittently on macOS CI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237731](https://github.com/openclaw/openclaw/issues/237731) [Bug]: Opening a new session downloads more JavaScript than the Control UI limit allows `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#237936](https://github.com/openclaw/openclaw/issues/237936) Pending-input stage reads wait on the exclusive SQLite writer queue `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237933](https://github.com/openclaw/openclaw/issues/237933) Browser skill treats CAPTCHA as unconditional manual handoff despite explicit owner instruction and working mouse control `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#237893](https://github.com/openclaw/openclaw/issues/237893) System prompt tool list leaks Object.prototype properties for prototype-named extra/MCP tools `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237916](https://github.com/openclaw/openclaw/issues/237916) Control UI reconnect tests fail at random on busy runners `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237927](https://github.com/openclaw/openclaw/issues/237927) Messages refused during a chat history rebuild retry forever and offer no Retry button `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237488](https://github.com/openclaw/openclaw/issues/237488) [Bug]: A parent that yielded gets its nested subagent's interim reply, and the subagent's final answer is lost `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237917](https://github.com/openclaw/openclaw/issues/237917) [Bug]: Unread command output disappears when another session finishes many commands `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#237920](https://github.com/openclaw/openclaw/issues/237920) [Bug]: Control UI PR subscriptions stall the Gateway main thread with repeated synchronous path checks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237863](https://github.com/openclaw/openclaw/issues/237863) [Bug]: Activity profile shows an empty strip below the macOS title bar `bug` `app: web-ui` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#237914](https://github.com/openclaw/openclaw/issues/237914) Chat skips a page when scrolling up as older messages arrive `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237912](https://github.com/openclaw/openclaw/issues/237912) Control UI chat jumps down and back up when sending a multiline message `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237905](https://github.com/openclaw/openclaw/issues/237905) Long chats can stay locked while their history rebuild keeps restarting `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237897](https://github.com/openclaw/openclaw/issues/237897) Embedded pictures resize after they appear in web chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237878](https://github.com/openclaw/openclaw/issues/237878) CLI model alias lookup resolves inherited Object.prototype keys `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236989](https://github.com/openclaw/openclaw/issues/236989) [Bug]: An automation cannot send a message to another chat after a background command finishes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#237892](https://github.com/openclaw/openclaw/issues/237892) Control UI: Stop can repeat while Steer and Retry give no feedback when history is unavailable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237650](https://github.com/openclaw/openclaw/issues/237650) [Bug]: npm update can hang after npm has finished on Node 24 `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#237889](https://github.com/openclaw/openclaw/issues/237889) [Bug]: Gateway freezes for seconds at a time when stdout or stderr is redirected to a log file `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237864](https://github.com/openclaw/openclaw/issues/237864) Scheduled dependency check fails on an unused user profile export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237483](https://github.com/openclaw/openclaw/issues/237483) [Bug]: Runs resumed after a Gateway restart lose their trace link `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237815](https://github.com/openclaw/openclaw/issues/237815) [Bug]: Cron and event messages in a Claude CLI session can export two unrelated traces `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237442](https://github.com/openclaw/openclaw/issues/237442) Session worktrees time out while earlier worktrees are still being created `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237877](https://github.com/openclaw/openclaw/issues/237877) [Bug]: Browser Talk on GPT-Live (ChatGPT sign-in) starts a new call by reading out the previous answer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#237844](https://github.com/openclaw/openclaw/issues/237844) Music generation reads inherited model capability entries `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237873](https://github.com/openclaw/openclaw/issues/237873) [Docs Bug]: The Daytona install page fails at sign-in with the CLI it installs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237871](https://github.com/openclaw/openclaw/issues/237871) Swift tools installer exits 1 when the destination path contains spaces `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237832](https://github.com/openclaw/openclaw/issues/237832) exec tool display throws TypeError or leaks Object.prototype string on prototype-named git/package-manager subcommands `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237858](https://github.com/openclaw/openclaw/issues/237858) Queued messages briefly disappear when Web Chat reconnects `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237851](https://github.com/openclaw/openclaw/issues/237851) [Feature]: Android: reply to a message with a link to the original `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237848](https://github.com/openclaw/openclaw/issues/237848) [Bug]: Codex harness: ask_user answered after the model's final message is recorded but never delivered, and no follow-up run starts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#237846](https://github.com/openclaw/openclaw/issues/237846) [Feature]: Bring back agents.defaults.compaction.thinkingLevel (every checkpoint runs at `low` since 2026.12.9) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237836](https://github.com/openclaw/openclaw/issues/237836) Chat jumps to older messages when scrolling back down in WebKit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237837](https://github.com/openclaw/openclaw/issues/237837) [Bug]: Control UI: `bug` `regression` 💬1
- [#237835](https://github.com/openclaw/openclaw/issues/237835) [Bug]: Control UI: `bug` `regression` `P2` `clawsweeper:needs-info` 💬1
- [#237823](https://github.com/openclaw/openclaw/issues/237823) [Feature]: Find a message inside the open Android chat `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237821](https://github.com/openclaw/openclaw/issues/237821) [Bug]: iPhone search shows a line of text without the word you searched for `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237817](https://github.com/openclaw/openclaw/issues/237817) Claude chats and compaction can get stuck after a web search `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237367](https://github.com/openclaw/openclaw/issues/237367) [Feature]: show the opening burst of a fast chat reply sooner `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#237744](https://github.com/openclaw/openclaw/issues/237744) Control UI: sending a message makes short conversations jump and clips the new message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237464](https://github.com/openclaw/openclaw/issues/237464) [Bug]: Claude Code native login has weekly usage in usage.status but none in the Control UI context ring `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237809](https://github.com/openclaw/openclaw/issues/237809) [Bug]: Blank --model/--thinking is treated as omitted by automations add and edit `bug` `regression` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#237672](https://github.com/openclaw/openclaw/issues/237672) intersectSessionToolOverrides throws TypeError on Object.prototype server keys and leaks inherited booleans `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237792](https://github.com/openclaw/openclaw/issues/237792) Knowledge rejects exact follow-up quotes after a model hits a rate limit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237773](https://github.com/openclaw/openclaw/issues/237773) Bare openclaw models auth order exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237763](https://github.com/openclaw/openclaw/issues/237763) Android: messages from other people look like your own in a shared chat `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#237765](https://github.com/openclaw/openclaw/issues/237765) Android: delegated work is hard to follow and cannot be stopped one worker at a time `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237753](https://github.com/openclaw/openclaw/issues/237753) Background command completion tests fail on main because they expect a shortened session ID `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#237756](https://github.com/openclaw/openclaw/issues/237756) Android: it is hard to tell what the agent is doing or did `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237751](https://github.com/openclaw/openclaw/issues/237751) Android: a reply changes appearance when it finishes streaming `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237759](https://github.com/openclaw/openclaw/issues/237759) Android: opening tool details moves the conversation `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237741](https://github.com/openclaw/openclaw/issues/237741) [Feature]: Android: switch between a diagram or JSON and its source `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237742](https://github.com/openclaw/openclaw/issues/237742) [Feature]: Allow omitting the voice field for OpenAI-compatible TTS providers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237739](https://github.com/openclaw/openclaw/issues/237739) [Feature]: Android: quote exact lines of a code block `P2` `issue-rating: 🌊 off-meta tidepool` `impact:ux-friction` 💬1
- [#237733](https://github.com/openclaw/openclaw/issues/237733) Install a recommended plugin from Android and see its result `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237727](https://github.com/openclaw/openclaw/issues/237727) Android chat does not show plugins recommended in a reply `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237728](https://github.com/openclaw/openclaw/issues/237728) WhatsApp group thread lookup throws for peer IDs inherited from Object.prototype `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237722](https://github.com/openclaw/openclaw/issues/237722) Android: the chat moves while older messages load `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#237717](https://github.com/openclaw/openclaw/issues/237717) [Bug]: Android: reactions look detached from their message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237715](https://github.com/openclaw/openclaw/issues/237715) [Feature]: Android: act on a chat message from one place `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237713](https://github.com/openclaw/openclaw/issues/237713) [Feature]: Android: read a wide table or a long formula without moving the chat `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237711](https://github.com/openclaw/openclaw/issues/237711) See and disable installed plugins from Android `P2` `issue-rating: 🌊 off-meta tidepool` `impact:ux-friction` 💬1
- [#237697](https://github.com/openclaw/openclaw/issues/237697) [Feature]: Android file previews should keep the folder in place and recover after a lost connection `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237692](https://github.com/openclaw/openclaw/issues/237692) [Feature]: Open the Skill Workshop in the Android app `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237687](https://github.com/openclaw/openclaw/issues/237687) [Feature]: Open Gateway pages such as Activity, Systems and Usage in the Android app `P2` `issue-rating: 🌊 off-meta tidepool` `impact:ux-friction` 💬1
- [#237677](https://github.com/openclaw/openclaw/issues/237677) [Feature]: Android should return to the same dashboard tab after viewing a desktop `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237673](https://github.com/openclaw/openclaw/issues/237673) [Feature]: Android Dashboard, Terminal and Desktop pages need a way out when they cannot open `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:ux-friction` 💬1
- [#237666](https://github.com/openclaw/openclaw/issues/237666) [Feature]: Android Desktop should name the computer it is showing `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237664](https://github.com/openclaw/openclaw/issues/237664) Android: reviewing a chat's code changes is cramped, and its pull requests are not shown `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237663](https://github.com/openclaw/openclaw/issues/237663) Android: an automation created in a chat cannot be opened from that chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237660](https://github.com/openclaw/openclaw/issues/237660) Android: a chat does not show which device it runs on, and its browser preview gets in the way `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237659](https://github.com/openclaw/openclaw/issues/237659) Android: people cannot be invited to a chat, and a pending approval gives no sign `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237661](https://github.com/openclaw/openclaw/issues/237661) Android: rewinding a chat does not say which messages will be removed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237662](https://github.com/openclaw/openclaw/issues/237662) Android: files shared in a chat are hard to find again, and the chat cannot be saved `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237658](https://github.com/openclaw/openclaw/issues/237658) Android: a shared chat does not show who is viewing or typing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237657](https://github.com/openclaw/openclaw/issues/237657) Android: a chat has no single place for its context, code changes and folder `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237652](https://github.com/openclaw/openclaw/issues/237652) Android does not explain why a skill is unavailable or who a change affects `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237654](https://github.com/openclaw/openclaw/issues/237654) Android can leave it unclear which ClawHub skill was installed `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237494](https://github.com/openclaw/openclaw/issues/237494) Video generation skips provider duration snapping for model names inherited from Object.prototype `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237634](https://github.com/openclaw/openclaw/issues/237634) Android chat does not support suggestions in shared chats `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237630](https://github.com/openclaw/openclaw/issues/237630) Android chat does not explain a cloud workspace that failed, conflicted or ran low on disk `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237633](https://github.com/openclaw/openclaw/issues/237633) Android does not keep a record of command approvals `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237631](https://github.com/openclaw/openclaw/issues/237631) Task progress in Android chat cannot be hidden `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237632](https://github.com/openclaw/openclaw/issues/237632) Android chat does not show or change the current goal `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237626](https://github.com/openclaw/openclaw/issues/237626) [Feature]: Follow a Talk conversation on Android and keep the reply if audio fails `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237622](https://github.com/openclaw/openclaw/issues/237622) Android: no quick way to leave a chat from its last message `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#237627](https://github.com/openclaw/openclaw/issues/237627) [Feature]: Start Android calls without video and recover when a call ends `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237625](https://github.com/openclaw/openclaw/issues/237625) [Feature]: Say what is blocking Talk on Android before it starts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#237624](https://github.com/openclaw/openclaw/issues/237624) [Feature]: Keep Android voice settings usable while the Gateway is offline `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237620](https://github.com/openclaw/openclaw/issues/237620) Android: no way to choose how much tool detail chats show `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237618](https://github.com/openclaw/openclaw/issues/237618) Android: About does not make clear whether the Gateway has an update `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237616](https://github.com/openclaw/openclaw/issues/237616) Android: Appearance does not show whether your theme has synced `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237612](https://github.com/openclaw/openclaw/issues/237612) Android: Settings mixes everyday phone options with Gateway administration `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237614](https://github.com/openclaw/openclaw/issues/237614) Android: changing the app language or keeping the screen awake is hard to find `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237366](https://github.com/openclaw/openclaw/issues/237366) [Feature]: report word counts after writing prose files `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#237609](https://github.com/openclaw/openclaw/issues/237609) [Feature]: Show recorded usage and incomplete costs honestly on Android `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#237607](https://github.com/openclaw/openclaw/issues/237607) [Feature]: Create an automation from Android `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237595](https://github.com/openclaw/openclaw/issues/237595) Android chat does not show whether a message is sending or a reply is stopping `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237605](https://github.com/openclaw/openclaw/issues/237605) [Feature]: Separate failed runs from failed deliveries in Android automation history `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237599](https://github.com/openclaw/openclaw/issues/237599) Android chat cannot choose between steering the reply and waiting for it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237604](https://github.com/openclaw/openclaw/issues/237604) [Feature]: Show whether an Android automation action actually worked `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237600](https://github.com/openclaw/openclaw/issues/237600) Android chat makes it hard to recover a message that failed to send `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237606](https://github.com/openclaw/openclaw/issues/237606) [Feature]: Edit Android automations without losing unsaved changes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237610](https://github.com/openclaw/openclaw/issues/237610) [Feature]: Choose the usage period and compare days on Android `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#237603](https://github.com/openclaw/openclaw/issues/237603) [Feature]: Find an automation on Android and see its schedule and current state `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237594](https://github.com/openclaw/openclaw/issues/237594) Android lists and controls are hard to read at small and very large text sizes `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#237602](https://github.com/openclaw/openclaw/issues/237602) Android chat hides a partial reply when the connection drops `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237608](https://github.com/openclaw/openclaw/issues/237608) [Feature]: Confirm which Android automation will be deleted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237598](https://github.com/openclaw/openclaw/issues/237598) Android chat stretches across tablets and touches the hinge on foldables `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237597](https://github.com/openclaw/openclaw/issues/237597) Android chat cannot edit or remove one message that is waiting for the reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237592](https://github.com/openclaw/openclaw/issues/237592) Android sign-in and camera windows ignore the selected theme `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#237492](https://github.com/openclaw/openclaw/issues/237492) Bare `openclaw agents team` prints help to stderr and exits 1 `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237584](https://github.com/openclaw/openclaw/issues/237584) [Feature]: Android Files should keep loaded rows when a refresh or a later page fails `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#237578](https://github.com/openclaw/openclaw/issues/237578) Image generation reads inherited model capabilities and skips edit limits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237551](https://github.com/openclaw/openclaw/issues/237551) Android Overview, settings list and navigation share one source file `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237549](https://github.com/openclaw/openclaw/issues/237549) Android setup screens share one source file with pairing and trust `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237548](https://github.com/openclaw/openclaw/issues/237548) Android chat history, composer and header share one source file `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#237513](https://github.com/openclaw/openclaw/issues/237513) [Feature]: Use one toolbar for the Terminal in the Android app `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237568](https://github.com/openclaw/openclaw/issues/237568) [Feature]: Show what a message included and how full the chat is on Android `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237559](https://github.com/openclaw/openclaw/issues/237559) [Feature]: Check or remove one provider account on Android `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:auth-provider` 💬1
- [#237565](https://github.com/openclaw/openclaw/issues/237565) [Feature]: Change web search access for one chat on Android `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237566](https://github.com/openclaw/openclaw/issues/237566) [Feature]: Pick a skill from Add on Android `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237564](https://github.com/openclaw/openclaw/issues/237564) [Feature]: Choose which connectors a chat may use on Android `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237569](https://github.com/openclaw/openclaw/issues/237569) [Feature]: Sign in to a provider again without leaving the Android chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237567](https://github.com/openclaw/openclaw/issues/237567) [Feature]: Mention people in Android chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237571](https://github.com/openclaw/openclaw/issues/237571) Android Threads page and drawer keep unrelated code in the same files `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#237563](https://github.com/openclaw/openclaw/issues/237563) [Feature]: Choose model, effort and speed in one place on Android `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237561](https://github.com/openclaw/openclaw/issues/237561) [Feature]: Recover from an interrupted provider sign-in on Android `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237558](https://github.com/openclaw/openclaw/issues/237558) [Feature]: Review a photo or location on Android before it goes into the message `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237555](https://github.com/openclaw/openclaw/issues/237555) [Feature]: Find configured models by provider and readiness on Android `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237562](https://github.com/openclaw/openclaw/issues/237562) [Feature]: Discard, keep or send dictated words on Android `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237557](https://github.com/openclaw/openclaw/issues/237557) [Feature]: Show each provider account and its limits on Android `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237556](https://github.com/openclaw/openclaw/issues/237556) [Feature]: Give Android chat more room when the message field is empty `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237560](https://github.com/openclaw/openclaw/issues/237560) [Feature]: Retry one attachment on Android without adding the others again `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237546](https://github.com/openclaw/openclaw/issues/237546) [Bug]: Android assistant questions replace the draft, and shared files do not show where they will go `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#237554](https://github.com/openclaw/openclaw/issues/237554) [Feature]: Retry sharing a workspace file from its Android preview `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237547](https://github.com/openclaw/openclaw/issues/237547) Android: Sign out does not say what will be kept or ended `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237545](https://github.com/openclaw/openclaw/issues/237545) Android: Gateway connection failures do not lead to the matching fix `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237543](https://github.com/openclaw/openclaw/issues/237543) Android: manual Gateway setup makes the destination and certificate hard to check `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237550](https://github.com/openclaw/openclaw/issues/237550) Android: choosing another Gateway switches before showing where it leads `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237542](https://github.com/openclaw/openclaw/issues/237542) Android: a rejected QR code, image or setup code leaves little help to recover `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237539](https://github.com/openclaw/openclaw/issues/237539) [Bug]: Android lock screen alert does not say that a new message arrived `bug` `no-stale` `P3` `clawsweeper:fix-shape-clear` 💬1
- [#237544](https://github.com/openclaw/openclaw/issues/237544) Android: pairing and optional phone permissions look like one required step `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237541](https://github.com/openclaw/openclaw/issues/237541) Android: Gateway settings mix the current connection, saved Gateways and setup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237540](https://github.com/openclaw/openclaw/issues/237540) [Bug]: A refused reply from an Android notification has to be typed again `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#237538](https://github.com/openclaw/openclaw/issues/237538) [Feature]: Retry a preview that fails to load in Android chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#237536](https://github.com/openclaw/openclaw/issues/237536) [Feature]: Expand videos and keep audio playing in Android chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237537](https://github.com/openclaw/openclaw/issues/237537) [Feature]: Swipe through a photo album in Android chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237533](https://github.com/openclaw/openclaw/issues/237533) Missing message placeholders render inherited functions in CLI arguments `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237535](https://github.com/openclaw/openclaw/issues/237535) [Feature]: Keep links in the text of Android chat answers `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237531](https://github.com/openclaw/openclaw/issues/237531) Android: search does not find messages inside other chats `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237524](https://github.com/openclaw/openclaw/issues/237524) Android: choosing and ordering drawer pages is hard to find and depends on dragging `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237522](https://github.com/openclaw/openclaw/issues/237522) Android: the setup assistant asks for secrets in the same field as normal messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237523](https://github.com/openclaw/openclaw/issues/237523) Android: the drawer and Sessions show different priorities for the same chats `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237530](https://github.com/openclaw/openclaw/issues/237530) Android: common chat actions are missing from the open chat’s menu `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237526](https://github.com/openclaw/openclaw/issues/237526) Android: Back loses the parent chat after opening a related one `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237527](https://github.com/openclaw/openclaw/issues/237527) Android: archiving a chat has no undo and snooze only offers fixed times `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237471](https://github.com/openclaw/openclaw/issues/237471) Bare openclaw infer embedding exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237517](https://github.com/openclaw/openclaw/issues/237517) Android: notification forwarding doesn't show which app or chat an alert will reach `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237518](https://github.com/openclaw/openclaw/issues/237518) Android: pairing requests don't show enough about a device before you approve or reject it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237528](https://github.com/openclaw/openclaw/issues/237528) Android: choosing an agent does not lead to its conversations `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237525](https://github.com/openclaw/openclaw/issues/237525) Android: the drawer and Sessions offer different actions for the same chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237521](https://github.com/openclaw/openclaw/issues/237521) Android: location, app list and app control settings don't explain what the agent will get `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237508](https://github.com/openclaw/openclaw/issues/237508) [Bug]: Dev channel plugin sync pins bare bundled extensions/ source roots in plugins.load.paths and installRecords `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237417](https://github.com/openclaw/openclaw/issues/237417) mergePatchConflicts reads inherited Object.prototype keys when checking concurrent config edits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237520](https://github.com/openclaw/openclaw/issues/237520) Android: phone permission settings mix what Android allows with what the agent may use `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237515](https://github.com/openclaw/openclaw/issues/237515) [Bug]: Android Terminal does not say what reached the shell after a dropped connection or a failed file `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237519](https://github.com/openclaw/openclaw/issues/237519) Android: a channel with several accounts doesn't show which account failed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237514](https://github.com/openclaw/openclaw/issues/237514) [Feature]: Tell terminal sessions apart on a phone `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237510](https://github.com/openclaw/openclaw/issues/237510) [Bug]: Bundled onepassword enabled without optional broker logs false-positive missing-tools warning on cold load `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237505](https://github.com/openclaw/openclaw/issues/237505) Android settings screens all share one source file `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237499](https://github.com/openclaw/openclaw/issues/237499) Android loses the Gateway's accent color when it goes offline `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237491](https://github.com/openclaw/openclaw/issues/237491) [Feature]: Channel Permissions for mange social media connect `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#237495](https://github.com/openclaw/openclaw/issues/237495) Background service limit error does not say finite commands can run without a slot `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237489](https://github.com/openclaw/openclaw/issues/237489) [Feature]: Record Google Live token usage in session usage and cost reports `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237433](https://github.com/openclaw/openclaw/issues/237433) [Bug]: Short chats jump when you press a running step, and the click can be lost `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#237481](https://github.com/openclaw/openclaw/issues/237481) [Bug]: Native Codex HTTP MCP calls fail at OAuth expiry; existing bearer projection stays stale after renewal `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#237437](https://github.com/openclaw/openclaw/issues/237437) Terminal tables crash when rows omit prototype-named columns `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237439](https://github.com/openclaw/openclaw/issues/237439) Bare openclaw infer image exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237463](https://github.com/openclaw/openclaw/issues/237463) [Feature]: Show Gemini quota windows in the chat context ring for Antigravity ACP sessions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237451](https://github.com/openclaw/openclaw/issues/237451) WebChat reset loses the Telegram chat it names `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237426](https://github.com/openclaw/openclaw/issues/237426) MiniMax VLM loses code and trace for non-zero or non-numeric `status_code` with non-nullish, non-string `base_resp.status_msg` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237385](https://github.com/openclaw/openclaw/issues/237385) [Bug]: Direct chat turns fail before reply with UserProfileNotFoundError when session_participants contains a deleted profile `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237427](https://github.com/openclaw/openclaw/issues/237427) [Bug]: macOS Swift packages job hangs in OpenClawKit tests until it is cancelled `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#237455](https://github.com/openclaw/openclaw/issues/237455) [Bug]: Android notifications and themed icons don't show a recognizable OpenClaw icon `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237447](https://github.com/openclaw/openclaw/issues/237447) Embedding batch uploads throw on null JSON and accept non-string file IDs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237395](https://github.com/openclaw/openclaw/issues/237395) Tool assembly throws for message providers `constructor` and `__proto__` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237397](https://github.com/openclaw/openclaw/issues/237397) Bare openclaw infer tts exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237408](https://github.com/openclaw/openclaw/issues/237408) Bare openclaw directory groups exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237406](https://github.com/openclaw/openclaw/issues/237406) Bare openclaw database migration-capture exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237404](https://github.com/openclaw/openclaw/issues/237404) Bare openclaw infer music exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237402](https://github.com/openclaw/openclaw/issues/237402) Bare openclaw infer audio exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237399](https://github.com/openclaw/openclaw/issues/237399) Bare openclaw infer video exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237383](https://github.com/openclaw/openclaw/issues/237383) Custom API names can resolve to inherited JavaScript properties `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237413](https://github.com/openclaw/openclaw/issues/237413) Main CI fails the source-comment check on the Slack message dispatch setup `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237421](https://github.com/openclaw/openclaw/issues/237421) Bare openclaw directory peers exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237420](https://github.com/openclaw/openclaw/issues/237420) [Feature]: Let plugin commands declare typed args, so native surfaces show one field per argument `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237411](https://github.com/openclaw/openclaw/issues/237411) [nextcloud-talk] Add user-mode transport (poll as a real Talk user) alongside webhook bot `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237268](https://github.com/openclaw/openclaw/issues/237268) Status-only superseded lifecycle events lose sticky superseded stopReason during terminal outcome normalization `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237356](https://github.com/openclaw/openclaw/issues/237356) `fetchCodexUsage` rejects with `TypeError` on JSON `null` and accepts non-object JSON payloads as empty usage snapshots `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237338](https://github.com/openclaw/openclaw/issues/237338) `fetchMinimaxUsage` rejects with `TypeError` for a non-zero numeric `status_code` and non-nullish, non-string `base_resp.status_msg` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237391](https://github.com/openclaw/openclaw/issues/237391) Bare openclaw models fallbacks exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237389](https://github.com/openclaw/openclaw/issues/237389) [Feature]: Bounded automatic main-thread stall capture on Bun runtimes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237388](https://github.com/openclaw/openclaw/issues/237388) [Bug]: Knowledge recent-index fast path (#232898) repeatedly throws ScanRequired on transitively excluded active records `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237352](https://github.com/openclaw/openclaw/issues/237352) `providerUsageLabel` returns `Object.prototype` properties for inherited keys `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237333](https://github.com/openclaw/openclaw/issues/237333) Bare openclaw infer web exits 1 and prints help to stderr `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237332](https://github.com/openclaw/openclaw/issues/237332) Bare openclaw gateway diagnostics exits 1 and prints help to stderr `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237331](https://github.com/openclaw/openclaw/issues/237331) Bare openclaw nodes location exits 1 and prints help to stderr `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237330](https://github.com/openclaw/openclaw/issues/237330) Bare openclaw nodes screen exits 1 and prints help to stderr `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237382](https://github.com/openclaw/openclaw/issues/237382) [Bug]: Cron run answering NO_REPLY logged as error ("No answer was returned") / incomplete_turn `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:other` 💬1
- [#237380](https://github.com/openclaw/openclaw/issues/237380) Inherited owner keys interrupt channel and provider environment variable lookup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#237361](https://github.com/openclaw/openclaw/issues/237361) Chat typing measurement test fails on busy CI machines `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237364](https://github.com/openclaw/openclaw/issues/237364) `fetchDeepSeekUsage` rejects with `TypeError` on `null` balance entries or non-null, non-string currencies with finite `total_balance` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237317](https://github.com/openclaw/openclaw/issues/237317) `validateSchemaKeywordShapes` accepts `NaN` and `±Infinity` for numeric JSON Schema keywords `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237358](https://github.com/openclaw/openclaw/issues/237358) Cross-context outbound prefix/suffix expands `$&`/`$$` replacement patterns in origin channel labels `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237354](https://github.com/openclaw/openclaw/issues/237354) [Bug]: A2A task loses the final answers when the agent waits for more than one background command `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#237335](https://github.com/openclaw/openclaw/issues/237335) [Bug]: Chat goes blank for a moment when older messages load while scrolling up `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237343](https://github.com/openclaw/openclaw/issues/237343) Chat contention UI test fails when the failed-reply row loads slowly `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237308](https://github.com/openclaw/openclaw/issues/237308) slugifyWorktreeTitle drops a complete final word ending at exact maxLength `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237294](https://github.com/openclaw/openclaw/issues/237294) Bare openclaw models aliases exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237341](https://github.com/openclaw/openclaw/issues/237341) knowledge_grep description names a search parameter the tool rejects `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237293](https://github.com/openclaw/openclaw/issues/237293) Bare openclaw approvals allowlist exits 1 and prints help to stderr `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237292](https://github.com/openclaw/openclaw/issues/237292) Bare openclaw secrets store exits 1 and prints help to stderr `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#237291](https://github.com/openclaw/openclaw/issues/237291) Bare openclaw webhooks gmail exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#237327](https://github.com/openclaw/openclaw/issues/237327) [Feature]: Reduce repeated IDs in WhatsApp exec approvals `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#237323](https://github.com/openclaw/openclaw/issues/237323) `chunkItems` silently drops items on `NaN` and corrupts chunks on fractional sizes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1

#### 🔒 Closed Issues
- [#161158](https://github.com/openclaw/openclaw/issues/161158) [Bug]: `gateway restart` reports failure and exits 0 on restarts that succeed — 60s readiness budget is hardcoded and not configurable
- [#165663](https://github.com/openclaw/openclaw/issues/165663) Gateway-spawned workers (Codex app-server, MCP service groups) not cleaned up after session/diagnostic work → high CPU/RSS, SQLite lock contention, WhatsApp pending-delivery notices
- [#188218](https://github.com/openclaw/openclaw/issues/188218) [Bug]: Completed child result is re-delivered on every turn when its delivery was suspended as permanent_failure
- [#231049](https://github.com/openclaw/openclaw/issues/231049) [Bug]: Config-write commands under a non-writable profile dir fail with a raw `open path with O_RESOLVE_BENEATH: Permission denied (os error 13)` — no path, no cause, and it skips the normal `… run doctor` error wrapper
- [#186688](https://github.com/openclaw/openclaw/issues/186688) [Bug]: Successful Discord message-tool finals are recorded as native interruptions without persisting the answer
- [#181583](https://github.com/openclaw/openclaw/issues/181583) Control UI sidebar: session title collapses to a few characters while trailing controls stay visible
- [#166271](https://github.com/openclaw/openclaw/issues/166271) [Bug]: before_prompt_build prependContext is not stored with the turn, so the next run rewrites history (prompt cache restart, thinking dropped on Opus 5.5 / Fable 5.1)
- [#166216](https://github.com/openclaw/openclaw/issues/166216) Isolated heartbeat rollover drops sidebar category and icon while retaining label
- [#198556](https://github.com/openclaw/openclaw/issues/198556) [Bug]: `templates add @publisher/slug` hides why a downloaded Template manifest is invalid
- [#206202](https://github.com/openclaw/openclaw/issues/206202) browser: a denied or unresolvable subframe document request fails the whole interaction (withPageNavigationRequestGuard records iframe denials as action errors)
- [#181210](https://github.com/openclaw/openclaw/issues/181210) [Bug]: Dashboard Granted permission tooltip is inaccessible by keyboard
- [#174678](https://github.com/openclaw/openclaw/issues/174678) Codex harness starts a fresh transient thread on every turn of a persistently restricted conversation
- [#173453](https://github.com/openclaw/openclaw/issues/173453) Chrome relay: Network.setCacheDisabled can report false access revocation during authorised navigation
- [#164515](https://github.com/openclaw/openclaw/issues/164515) [Bug]: Anthropic history cache invalidated when an inter-session user's active projection becomes replay history
- [#198548](https://github.com/openclaw/openclaw/issues/198548) [Bug]: Template publish that fails before upload locks the review card as "Submission unconfirmed"
- [#197915](https://github.com/openclaw/openclaw/issues/197915) [Bug]: UI Control issue
- [#195509](https://github.com/openclaw/openclaw/issues/195509) [Bug]: Talk realtime consults over the prompt budget are windowed but never compacted, so every consult misses the prompt cache
- [#235091](https://github.com/openclaw/openclaw/issues/235091) [Bug]: Chat says “The request took too long” for a plain AbortError with no timeout
- [#225099](https://github.com/openclaw/openclaw/issues/225099) Agent sessions tool can't promote a branched chat, so the agent can't pin it
- [#185720](https://github.com/openclaw/openclaw/issues/185720) [Bug]: Telegram non-forum reply thread metadata turns successful terminal delivery into Run failed: Unknown error
- [#236253](https://github.com/openclaw/openclaw/issues/236253) [Bug]: Half-typed Claude Code message stays in web chat next to the full one after a reconnect
- [#222632](https://github.com/openclaw/openclaw/issues/222632) Control UI should use an unfinished history prefetch when the reader opens the same chat
- [#236064](https://github.com/openclaw/openclaw/issues/236064) [Bug]: Android app waits up to 60s to reconnect while visible in the foreground after a temporary VPN or network drop
- [#231991](https://github.com/openclaw/openclaw/issues/231991) [Bug]: The message for a blocked `config.apply` write is cut off mid-sentence ("…then retry. If the save...") in the CLI, in `--json` and in the log, so its last sentence, "run openclaw doctor --fix first", never reaches the caller
- [#193813](https://github.com/openclaw/openclaw/issues/193813) [Bug]: iOS deletes a finished voice note when other attachments fill the upload budget
- [#222570](https://github.com/openclaw/openclaw/issues/222570) infer model run --model does not resolve configured model aliases
- [#230946](https://github.com/openclaw/openclaw/issues/230946) [Bug]: SQLite plugin-state expiry cleanup scans the entire table even when the target namespace has no expired rows
- [#170088](https://github.com/openclaw/openclaw/issues/170088) Matrix key-backup loop inherits expired message-tool authority
- [#219898](https://github.com/openclaw/openclaw/issues/219898) cron receipts record ok/succeeded for runs the runner terminated as non_deliverable_terminal_turn (empty assistant turn, stopReason=toolUse)
- [#207332](https://github.com/openclaw/openclaw/issues/207332) `devices list` hides a paired Companion device and `approve --latest` misses its pending pairing request
- [#225235](https://github.com/openclaw/openclaw/issues/225235) [Bug]: Codex drops a retained command receipt after a confirmed final tool reply
- [#231238](https://github.com/openclaw/openclaw/issues/231238) [Bug]: An automation that posts to a Telegram channel by @name is switched off after its first run
- [#231087](https://github.com/openclaw/openclaw/issues/231087) Claude CLI turns fail instead of waiting when all live sessions are busy
- [#222586](https://github.com/openclaw/openclaw/issues/222586) [Bug]: Wiki search snippets can omit the match on pages with CR line endings
- [#235725](https://github.com/openclaw/openclaw/issues/235725) [Bug]: Age pruning can remove recently active cron sessions with stale updatedAt
- [#190061](https://github.com/openclaw/openclaw/issues/190061) [Bug]: pnpm openclaw refuses every command after a source edit on Linux hosts without a systemd user bus
- [#234549](https://github.com/openclaw/openclaw/issues/234549) [Bug]: iPhone messages sent while a Claude CLI agent works are marked "Not sent" and never arrive
- [#232278](https://github.com/openclaw/openclaw/issues/232278) [Bug]: Sessions on a worker lose a whole Gateway tool result above 64 KiB ("Worker tool result exceeded the transport contract")
- [#232727](https://github.com/openclaw/openclaw/issues/232727) [Bug]: Cron session expiry removes the parent of an open session after 24 hours
- [#228873](https://github.com/openclaw/openclaw/issues/228873) Knowledge "Learn from Memory" Scribe cannot complete on the Codex runtime (OpenAI/ChatGPT subscription): the OpenClaw `read` tool is never exposed, so no `readReceipt`
- [#184060](https://github.com/openclaw/openclaw/issues/184060) [Bug]: Discord outbound projections drop AbortSignal before abort-aware client
- [#180658](https://github.com/openclaw/openclaw/issues/180658) [Bug] CLI cron abort does not reach an in-flight before_agent_reply hook
- [#215288](https://github.com/openclaw/openclaw/issues/215288) [Bug]: A corrupt retained-npm marker aborts the whole retained plugin cleanup and leaves healthy generations on disk
- [#210657](https://github.com/openclaw/openclaw/issues/210657) openclaw path set: changing one YAML value rewrites the rest of the file's formatting
- [#233568](https://github.com/openclaw/openclaw/issues/233568) Control UI: queued messages show in the conversation before moving to the queue
- [#235107](https://github.com/openclaw/openclaw/issues/235107) [Bug]: Pressing End in a long Control UI chat can take several seconds to show the latest message
- [#237089](https://github.com/openclaw/openclaw/issues/237089) [Bug]: `sudo openclaw update` on a Linux system service drops the reply in progress, while a plain restart resumes it
- [#217823](https://github.com/openclaw/openclaw/issues/217823) Wiki ingest overwrites a source page when a NUL follows 4 KiB of text
- [#237490](https://github.com/openclaw/openclaw/issues/237490) Coordinator sub-agent's interim reply after a partial wake is announced as its final result
- [#219245](https://github.com/openclaw/openclaw/issues/219245) [Bug]: Blank `--tz` is treated as omitted by `openclaw automations add` and `edit`
- [#237187](https://github.com/openclaw/openclaw/issues/237187) [Feature]: Let a conversation switch between projects, not just move into one once
- [#235256](https://github.com/openclaw/openclaw/issues/235256) [Bug]: openclaw id reset without --yes on non-interactive stdin prints the prompt then fails with a generic CLI error
- [#236554](https://github.com/openclaw/openclaw/issues/236554) Scheduled dependency check fails on the transcript V2 reader floor export
- [#235745](https://github.com/openclaw/openclaw/issues/235745) Setting `tools.toolSearch.exclude` replaces plugin defaults and some OpenClaw defaults
- [#237532](https://github.com/openclaw/openclaw/issues/237532) OpenRouter Decision integration test fails on main: v1 calls now return the paid answer
- [#237119](https://github.com/openclaw/openclaw/issues/237119) [Bug]: Small native history seeds can prevent the checkpoint request from reaching the model
- [#237263](https://github.com/openclaw/openclaw/issues/237263) [Bug]: Automations due during a channel plugin replacement start 60 s late: cron tick fails with PluginInstanceUnavailableError (2026.12.25)
- [#223520](https://github.com/openclaw/openclaw/issues/223520) [Bug]: WhatsApp HD photos are delivered to the agent twice (SD + HD dual upload not collapsed)
- [#232192](https://github.com/openclaw/openclaw/issues/232192) [Docs Bug]: "Where things live on disk" says `doctor --fix` merges an old lowercase `memory.md`, but a workspace with only `memory.md` is left as it is and the file never reaches the model; the page also omits the 4,000-character cap on `USER.md`
- [#237281](https://github.com/openclaw/openclaw/issues/237281) Doctor repair hints lose the selected profile or container context (heartbeat-scratch)
- [#237276](https://github.com/openclaw/openclaw/issues/237276) Doctor repair hints lose the selected profile or container context (catalog-creds)
- [#237274](https://github.com/openclaw/openclaw/issues/237274) Doctor repair hints lose the selected profile or container context (plugin-catalog)
- [#237270](https://github.com/openclaw/openclaw/issues/237270) Doctor repair hints lose the selected profile or container context (state-schema)
- [#231193](https://github.com/openclaw/openclaw/issues/231193) [Bug]: `openclaw models status` exits 1 with "The CLI command failed." and no Reason line when a provider `apiKey` is `"${VAR}"` and the variable is missing from the CLI's shell, even if the Gateway has it; the reason appears only with `--json`
- [#226042](https://github.com/openclaw/openclaw/issues/226042) Matrix: key backup loop fails with 'fetch failed: cron delivery owner retired'
- [#238104](https://github.com/openclaw/openclaw/issues/238104) [Bug]: Control UI CSS exceeds its fixed size budget on main
- [#235385](https://github.com/openclaw/openclaw/issues/235385) Control UI stays blank for 10 seconds before showing a saved chat when the network stalls
- [#238111](https://github.com/openclaw/openclaw/issues/238111) [Bug]: Packaged provider transport test fails when the test runner uses Bun
- [#232841](https://github.com/openclaw/openclaw/issues/232841) [Bug]: openclaw status continues reporting worker memory floors exceed budget after memory recovery
- [#237974](https://github.com/openclaw/openclaw/issues/237974) Cron failure notices can start an unrelated OpenTelemetry trace
- [#237908](https://github.com/openclaw/openclaw/issues/237908) scripts/pr falls back to full Git checkouts when core.hooksPath only contains non-checkout hooks
- [#237907](https://github.com/openclaw/openclaw/issues/237907) Concurrent scripts/pr worktree creations serialize on one global capacity lock and can time out
- [#236643](https://github.com/openclaw/openclaw/issues/236643) [Bug]: A photo sent while the agent is replying appears twice with an internal attachment note
- [#238056](https://github.com/openclaw/openclaw/issues/238056) iPad: jump button and empty-chat message bounce when the session list opens or closes
- [#232968](https://github.com/openclaw/openclaw/issues/232968) [Bug]: local wiki search hides matches late in a long paragraph
- [#228608](https://github.com/openclaw/openclaw/issues/228608) [Bug]: claude-cli runtime never activates the workspace project key, so project-tagged MEMORY.md/USER.md entries are silently dropped from bootstrap
- [#238045](https://github.com/openclaw/openclaw/issues/238045) Cron run history can show inherited object properties as job names
- [#238020](https://github.com/openclaw/openclaw/issues/238020) Remote model catalog overlay resolves inherited provider keys
- [#238053](https://github.com/openclaw/openclaw/issues/238053) Chat retry UI tests fail when the failed-reply row loads slowly
- [#238007](https://github.com/openclaw/openclaw/issues/238007) Nested subagent's final answer is lost when its workers finish together and the parent did not yield
- [#236012](https://github.com/openclaw/openclaw/issues/236012) [Bug]: "Show all" roster shows no unread dot for an agent's unread main session
- [#238016](https://github.com/openclaw/openclaw/issues/238016) [Bug]: The latest failed reply says "try again" but has no Try again button
- [#232655](https://github.com/openclaw/openclaw/issues/232655) [Bug]: Memory search update of a long chat fails when a message arrives while the chat is being read
- [#237896](https://github.com/openclaw/openclaw/issues/237896) Chat: “Sent message” cards start in the avatar column
- [#237966](https://github.com/openclaw/openclaw/issues/237966) [Bug]: Background commands stopped by the Gateway wake the chat without a trace link
- [#233381](https://github.com/openclaw/openclaw/issues/233381) [Bug]: memory-wiki writeGuardedVaultPage re-unlinks hardlinked page on retry and loses page data
- [#232556](https://github.com/openclaw/openclaw/issues/232556) [Bug]: Active Memory adds the recall helper's between-search notes to the chat as a memory
- [#237990](https://github.com/openclaw/openclaw/issues/237990) Chat position rail end-to-end test fails intermittently
- [#235076](https://github.com/openclaw/openclaw/issues/235076) Subagent stays running and the parent misses its reply after the disk fills up
- [#237085](https://github.com/openclaw/openclaw/issues/237085) [Docs]: The Linux system service example uses an `ExecStart` that `sudo openclaw update` refuses
- [#232876](https://github.com/openclaw/openclaw/issues/232876) [Bug]: Queued `openclaw agent` messages are dropped when the Gateway restarts
- [#237972](https://github.com/openclaw/openclaw/issues/237972) Checking an accepted sub-agent resume can report it as unconfirmed
- [#235272](https://github.com/openclaw/openclaw/issues/235272) [Bug]: Queued Control UI messages are lost when the browser closes before the Gateway returns
- [#231940](https://github.com/openclaw/openclaw/issues/231940) [Bug]: sandbox explain silently returns identical JSON for deleted and configured agents when using a session key
- [#235144](https://github.com/openclaw/openclaw/issues/235144) Chat pauses when switching between large Markdown previews in Files
- [#237950](https://github.com/openclaw/openclaw/issues/237950) [Bug]: Pages in the macOS app start too far below the title bar
- [#237940](https://github.com/openclaw/openclaw/issues/237940) TTS persona lookup leaks Object.prototype properties and mutates map prototype for normalized __proto__ keys
- [#237819](https://github.com/openclaw/openclaw/issues/237819) [Bug]: path find returns YAML values that fail the filter when two keys share an address
- [#237958](https://github.com/openclaw/openclaw/issues/237958) Model route compatibility test fails on main for GPT-5.6 Sol
- [#237960](https://github.com/openclaw/openclaw/issues/237960) Skill check fails on main: Auto Review skill reported for a missing install-skills.cjs
- [#235855](https://github.com/openclaw/openclaw/issues/235855) [Bug]: The open Subagents panel is slow to show the first active subagent
- [#237943](https://github.com/openclaw/openclaw/issues/237943) [Bug]: Failed reply card tests and the unused export check fail on main
- [#237929](https://github.com/openclaw/openclaw/issues/237929) OpenClawKit queued-message test fails intermittently on macOS CI
- [#237731](https://github.com/openclaw/openclaw/issues/237731) [Bug]: Opening a new session downloads more JavaScript than the Control UI limit allows
- [#235218](https://github.com/openclaw/openclaw/issues/235218) [Bug]: Workboard loses an unsent Activity note when the Control UI reconnects
- [#235398](https://github.com/openclaw/openclaw/issues/235398) Background chat summaries can stop while Activity catches up
- [#235252](https://github.com/openclaw/openclaw/issues/235252) Mobile Control UI keeps the old chat name after reconnecting until the session drawer opens
- [#235406](https://github.com/openclaw/openclaw/issues/235406) [Bug]: Moving between more than eight Claude CLI conversations reloads each one from scratch
- [#235170](https://github.com/openclaw/openclaw/issues/235170) [Bug]: A delegated agent can miss a finished command when it waits for a helper
- [#237893](https://github.com/openclaw/openclaw/issues/237893) System prompt tool list leaks Object.prototype properties for prototype-named extra/MCP tools
- [#235941](https://github.com/openclaw/openclaw/issues/235941) [Bug]: Queued subagents start preparing after Stop and the active count rises
- [#237916](https://github.com/openclaw/openclaw/issues/237916) Control UI reconnect tests fail at random on busy runners
- [#235461](https://github.com/openclaw/openclaw/issues/235461) [Bug]: A waiting chat can show a previous task’s failure
- [#222821](https://github.com/openclaw/openclaw/issues/222821) [Bug]: Control UI drops the Interrupted warning on reload but keeps an unsaved reply
- [#235177](https://github.com/openclaw/openclaw/issues/235177) [Bug]: Web chat drops the selected quote when sending /new with a question
- [#237488](https://github.com/openclaw/openclaw/issues/237488) [Bug]: A parent that yielded gets its nested subagent's interim reply, and the subagent's final answer is lost
- [#206428](https://github.com/openclaw/openclaw/issues/206428) [Bug]: browser `open` with `label` silently drops the label when the new tab is not listed within 2 s
- [#236565](https://github.com/openclaw/openclaw/issues/236565) Dashboard can restart during a slow download and fail to open
- [#237863](https://github.com/openclaw/openclaw/issues/237863) [Bug]: Activity profile shows an empty strip below the macOS title bar
- [#235162](https://github.com/openclaw/openclaw/issues/235162) [Bug]: Web chat drops quoted replies when sending /btw or /side questions
- [#235159](https://github.com/openclaw/openclaw/issues/235159) Web Chat drops the reply quote when you type a local command
- [#235085](https://github.com/openclaw/openclaw/issues/235085) [Bug]: Toggling one file in a large session diff slows down Changes
- [#237878](https://github.com/openclaw/openclaw/issues/237878) CLI model alias lookup resolves inherited Object.prototype keys
- [#236989](https://github.com/openclaw/openclaw/issues/236989) [Bug]: An automation cannot send a message to another chat after a background command finishes
- [#237650](https://github.com/openclaw/openclaw/issues/237650) [Bug]: npm update can hang after npm has finished on Node 24
- [#233813](https://github.com/openclaw/openclaw/issues/233813) Notifications: the dot for new items sits away from its icon
- [#235421](https://github.com/openclaw/openclaw/issues/235421) Restoring an archived session through an agent can time out while its worktree is still being rebuilt
- [#235471](https://github.com/openclaw/openclaw/issues/235471) [Bug]: An unconfirmed chat message looks sent after reload when the disk fills up
- [#236534](https://github.com/openclaw/openclaw/issues/236534) Desktop and other pages show a chat placeholder while loading
- [#235473](https://github.com/openclaw/openclaw/issues/235473) Scroll to latest disappears after closing chat search above the end of a conversation
- [#235121](https://github.com/openclaw/openclaw/issues/235121) Web chat leaves files behind when sending a question with /btw or /side
- [#235347](https://github.com/openclaw/openclaw/issues/235347) Reloading the MCP sign-in page reports a failure after a successful connection
- [#235496](https://github.com/openclaw/openclaw/issues/235496) Reveal in File Tree can open a folder without showing the requested file
- [#235221](https://github.com/openclaw/openclaw/issues/235221) Claude CLI loses the first turn when the OpenClaw MCP connection fails during startup
- [#231515](https://github.com/openclaw/openclaw/issues/231515) [Bug]: Telegram for iOS shows a flat waveform on some voice notes from the Local CLI TTS provider
- [#235435](https://github.com/openclaw/openclaw/issues/235435) The Control UI mascot keeps redrawing in an inactive window
- [#237864](https://github.com/openclaw/openclaw/issues/237864) Scheduled dependency check fails on an unused user profile export
- [#236676](https://github.com/openclaw/openclaw/issues/236676) A paired Mac reports an approval policy read failure as a denial
- [#236650](https://github.com/openclaw/openclaw/issues/236650) A completed channel reply can disappear when the conversation compacts before a follow-up
- [#237483](https://github.com/openclaw/openclaw/issues/237483) [Bug]: Runs resumed after a Gateway restart lose their trace link
- [#237815](https://github.com/openclaw/openclaw/issues/237815) [Bug]: Cron and event messages in a Claude CLI session can export two unrelated traces
- [#237442](https://github.com/openclaw/openclaw/issues/237442) Session worktrees time out while earlier worktrees are still being created
- [#235379](https://github.com/openclaw/openclaw/issues/235379) Control UI reports a dictation failure while audio is still uploading
- [#237844](https://github.com/openclaw/openclaw/issues/237844) Music generation reads inherited model capability entries
- [#216689](https://github.com/openclaw/openclaw/issues/216689) Control UI can show a stale subagent wait after a later run completes
- [#235849](https://github.com/openclaw/openclaw/issues/235849) [Feature]: Keep the working folder of open terminal tabs across Gateway restarts
- [#237832](https://github.com/openclaw/openclaw/issues/237832) exec tool display throws TypeError or leaks Object.prototype string on prototype-named git/package-manager subcommands
- [#237837](https://github.com/openclaw/openclaw/issues/237837) [Bug]: Control UI:
- [#237367](https://github.com/openclaw/openclaw/issues/237367) [Feature]: show the opening burst of a fast chat reply sooner
- [#237744](https://github.com/openclaw/openclaw/issues/237744) Control UI: sending a message makes short conversations jump and clips the new message
- [#237672](https://github.com/openclaw/openclaw/issues/237672) intersectSessionToolOverrides throws TypeError on Object.prototype server keys and leaks inherited booleans
- [#237753](https://github.com/openclaw/openclaw/issues/237753) Background command completion tests fail on main because they expect a shortened session ID
- [#235332](https://github.com/openclaw/openclaw/issues/235332) [Bug]: unauthorized SIGUSR2 restart hint drops the selected profile from the recovery command
- [#225044](https://github.com/openclaw/openclaw/issues/225044) [Bug]: Allowing deep_research in tools.gatewayPolicy breaks ordinary Codex chat turns before reply
- [#237494](https://github.com/openclaw/openclaw/issues/237494) Video generation skips provider duration snapping for model names inherited from Object.prototype
- [#235832](https://github.com/openclaw/openclaw/issues/235832) [Bug]: Telegram drops the progress card at sessions_yield when no waiting reply is sent
- [#237366](https://github.com/openclaw/openclaw/issues/237366) [Feature]: report word counts after writing prose files
- [#237492](https://github.com/openclaw/openclaw/issues/237492) Bare `openclaw agents team` prints help to stderr and exits 1
- [#237471](https://github.com/openclaw/openclaw/issues/237471) Bare openclaw infer embedding exits 1 and prints help to stderr
- [#237417](https://github.com/openclaw/openclaw/issues/237417) mergePatchConflicts reads inherited Object.prototype keys when checking concurrent config edits
- [#237433](https://github.com/openclaw/openclaw/issues/237433) [Bug]: Short chats jump when you press a running step, and the click can be lost
- [#237437](https://github.com/openclaw/openclaw/issues/237437) Terminal tables crash when rows omit prototype-named columns
- [#237439](https://github.com/openclaw/openclaw/issues/237439) Bare openclaw infer image exits 1 and prints help to stderr
- [#237451](https://github.com/openclaw/openclaw/issues/237451) WebChat reset loses the Telegram chat it names
- [#237426](https://github.com/openclaw/openclaw/issues/237426) MiniMax VLM loses code and trace for non-zero or non-numeric `status_code` with non-nullish, non-string `base_resp.status_msg`
- [#237385](https://github.com/openclaw/openclaw/issues/237385) [Bug]: Direct chat turns fail before reply with UserProfileNotFoundError when session_participants contains a deleted profile
- [#237427](https://github.com/openclaw/openclaw/issues/237427) [Bug]: macOS Swift packages job hangs in OpenClawKit tests until it is cancelled
- [#194963](https://github.com/openclaw/openclaw/issues/194963) [Bug]: Failed Muse activity recovery silently omits tools and reports replay safety
- [#236274](https://github.com/openclaw/openclaw/issues/236274) [Bug]: v1 decision calls against v2 providers pay for the upstream call, then discard valid answers as unsupported-input
- [#237395](https://github.com/openclaw/openclaw/issues/237395) Tool assembly throws for message providers `constructor` and `__proto__`
- [#225970](https://github.com/openclaw/openclaw/issues/225970) Event turns without a recorded conversation report chat_type direct in Message Context
- [#235900](https://github.com/openclaw/openclaw/issues/235900) [Bug]: Chat Completions sends empty reasoning_content after receiving plaintext reasoning_details
- [#237397](https://github.com/openclaw/openclaw/issues/237397) Bare openclaw infer tts exits 1 and prints help to stderr
- [#236652](https://github.com/openclaw/openclaw/issues/236652) [Bug]: WhatsApp starts answering before all photos in an album arrive
- [#237408](https://github.com/openclaw/openclaw/issues/237408) Bare openclaw directory groups exits 1 and prints help to stderr
- [#237406](https://github.com/openclaw/openclaw/issues/237406) Bare openclaw database migration-capture exits 1 and prints help to stderr
- [#237404](https://github.com/openclaw/openclaw/issues/237404) Bare openclaw infer music exits 1 and prints help to stderr
- [#237402](https://github.com/openclaw/openclaw/issues/237402) Bare openclaw infer audio exits 1 and prints help to stderr
- [#237399](https://github.com/openclaw/openclaw/issues/237399) Bare openclaw infer video exits 1 and prints help to stderr
- [#237383](https://github.com/openclaw/openclaw/issues/237383) Custom API names can resolve to inherited JavaScript properties
- [#237413](https://github.com/openclaw/openclaw/issues/237413) Main CI fails the source-comment check on the Slack message dispatch setup
- [#234024](https://github.com/openclaw/openclaw/issues/234024) [Bug]: sessions.list rewrites an unknown agent id to another configured agent
- [#237268](https://github.com/openclaw/openclaw/issues/237268) Status-only superseded lifecycle events lose sticky superseded stopReason during terminal outcome normalization
- [#237356](https://github.com/openclaw/openclaw/issues/237356) `fetchCodexUsage` rejects with `TypeError` on JSON `null` and accepts non-object JSON payloads as empty usage snapshots
- [#237338](https://github.com/openclaw/openclaw/issues/237338) `fetchMinimaxUsage` rejects with `TypeError` for a non-zero numeric `status_code` and non-nullish, non-string `base_resp.status_msg`
- [#237352](https://github.com/openclaw/openclaw/issues/237352) `providerUsageLabel` returns `Object.prototype` properties for inherited keys
- [#237333](https://github.com/openclaw/openclaw/issues/237333) Bare openclaw infer web exits 1 and prints help to stderr
- [#237332](https://github.com/openclaw/openclaw/issues/237332) Bare openclaw gateway diagnostics exits 1 and prints help to stderr
- [#237330](https://github.com/openclaw/openclaw/issues/237330) Bare openclaw nodes screen exits 1 and prints help to stderr
- [#195066](https://github.com/openclaw/openclaw/issues/195066) [Bug]: ordinary message tool drops accepted message IDs from partial-delivery errors
- [#232800](https://github.com/openclaw/openclaw/issues/232800) [Bug]: Slack: from your second message on, every thread with the agent has the same internal name
- [#237361](https://github.com/openclaw/openclaw/issues/237361) Chat typing measurement test fails on busy CI machines
- [#237317](https://github.com/openclaw/openclaw/issues/237317) `validateSchemaKeywordShapes` accepts `NaN` and `±Infinity` for numeric JSON Schema keywords
- [#228151](https://github.com/openclaw/openclaw/issues/228151) [Bug]: Outgoing attachment rewrite leaves the SQLite transcript index marked dirty above 4,000 rows
- [#237335](https://github.com/openclaw/openclaw/issues/237335) [Bug]: Chat goes blank for a moment when older messages load while scrolling up
- [#237343](https://github.com/openclaw/openclaw/issues/237343) Chat contention UI test fails when the failed-reply row loads slowly
- [#236408](https://github.com/openclaw/openclaw/issues/236408) [Bug]: /reset from Control UI on a Telegram topic session overwrites its delivery route with the session key
- [#237308](https://github.com/openclaw/openclaw/issues/237308) slugifyWorktreeTitle drops a complete final word ending at exact maxLength
- [#237294](https://github.com/openclaw/openclaw/issues/237294) Bare openclaw models aliases exits 1 and prints help to stderr
- [#237293](https://github.com/openclaw/openclaw/issues/237293) Bare openclaw approvals allowlist exits 1 and prints help to stderr
- [#237292](https://github.com/openclaw/openclaw/issues/237292) Bare openclaw secrets store exits 1 and prints help to stderr
- [#237291](https://github.com/openclaw/openclaw/issues/237291) Bare openclaw webhooks gmail exits 1 and prints help to stderr

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 278,598 · **Open issues:** 56,585 · **Last push:** <1h ago

On January 1, 2027, Hermes Agent released the canary version v1.1.2+canary.20261231T064742Z, which introduces enhancements to the desktop application for macOS on Apple Silicon. Recent merged pull requests included important fixes, such as preventing a scheduled job from displaying the scheduler's instructions (#154814) and resolving an issue where cleanup never stopped a named profile's running background job (#144816). Notably, a new recurring bug was reported where spoken "stop" commands fail to end a voice conversation on Hermes Mobile for iPad (#181204), highlighting potential usability concerns in voice interactions.

#### 🚀 New Releases
- [canary.20261231T064742Z-v1.1.2](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261231T064742Z-v1.1.2) Hermes Agent canary canary.20261231T064742Z-v1.1.2

#### ✅ Merged PRs
- [#155951](https://github.com/NousResearch/hermes-agent/pull/155951) An edit that would write \uXXXX codes over real text is refused
- [#173429](https://github.com/NousResearch/hermes-agent/pull/173429) A streamed tool argument without an index goes to the call with its id
- [#176129](https://github.com/NousResearch/hermes-agent/pull/176129) Helper calls on a ChatGPT subscription send the cache headers the main call sends
- [#154814](https://github.com/NousResearch/hermes-agent/pull/154814) fix(cron): a scheduled run shows the job's own prompt, not the scheduler's instructions
- [#144816](https://github.com/NousResearch/hermes-agent/pull/144816) fix(scratch): cleanup never stops a named profile's running background job

#### 🐛 New Issues
- [#181279](https://github.com/NousResearch/hermes-agent/issues/181279) [Bug] Model alias resolution can raise TypeError instead of offering matching versions 💬1
- [#181204](https://github.com/NousResearch/hermes-agent/issues/181204) [Bug]: Spoken "stop" does not end a voice conversation (Hermes Mobile on iPad; repeated "stop, stop" in the CLI) `type/bug` `comp/cli` `tool/tts` `P2` 💬1
- [#181264](https://github.com/NousResearch/hermes-agent/issues/181264) [Bug]: Desktop: removed messages stay on screen after Restore or Edit (while a reply runs, or in a second window) `type/bug` `P2` `comp/desktop` `area/sessions`
- [#181283](https://github.com/NousResearch/hermes-agent/issues/181283) [Bug]: Tool result messages with content=null are sent as-is, causing HTTP 400 (SenseNova) / 422 (DeepSeek) on strict OpenAI-compatible providers
- [#181280](https://github.com/NousResearch/hermes-agent/issues/181280) [Bug] CLI menu filtering raises IndexError on labels containing capital dotted İ
- [#181259](https://github.com/NousResearch/hermes-agent/issues/181259) [Bug]: The right sidebar and the page in it are gone when you come back to a chat `type/bug` `P2` `comp/desktop` `desktop/files`
- [#181276](https://github.com/NousResearch/hermes-agent/issues/181276) [Bug] Compaction protects an old git skill when a user says “digital notes”
- [#181275](https://github.com/NousResearch/hermes-agent/issues/181275) [Bug] SQLite find_pr_url_hits loses global ordering and repeats rows across 900-ID batches
- [#181274](https://github.com/NousResearch/hermes-agent/issues/181274) [Bug] Overlapping session.branch RPCs can return different children for one idempotency key
- [#181273](https://github.com/NousResearch/hermes-agent/issues/181273) [Bug] Shutdown recovery adopts a mapped session newer than the pending message
- [#181272](https://github.com/NousResearch/hermes-agent/issues/181272) [Bug] Offline SQLite restore fallback can remove the destination before reporting failure

#### 🔒 Closed Issues
- [#35357](https://github.com/NousResearch/hermes-agent/issues/35357) [Security] Tirith approval gate does not cover non-shell tools — send_message, write_file bypass human-in-the-loop entirely
- [#25620](https://github.com/NousResearch/hermes-agent/issues/25620) [Bug] Feishu merge_forward messages produce empty '[Merged forward message]' — _collect_forward_entries fails to parse forwarded content
- [#35266](https://github.com/NousResearch/hermes-agent/issues/35266) bug: status.py API Keys section only checks GLM_API_KEY for Z.AI / GLM, missing ZAI_API_KEY and Z_AI_API_KEY
- [#27477](https://github.com/NousResearch/hermes-agent/issues/27477) [Bug] Feishu 转发聊天记录无法被 Hermes 读取
- [#10829](https://github.com/NousResearch/hermes-agent/issues/10829) feat(feishu)
- [#6378](https://github.com/NousResearch/hermes-agent/issues/6378) Feature Request: Support Feishu/Lark Cloud Document Access
- [#75347](https://github.com/NousResearch/hermes-agent/issues/75347) find_node_executable() returns None under any named profile — managed Node is machine-level, resolution is profile-scoped
- [#35231](https://github.com/NousResearch/hermes-agent/issues/35231) `hermes config set` does not write to `.env`, causing Discord authorization to silently fail
- [#148608](https://github.com/NousResearch/hermes-agent/issues/148608) [Bug]: left-core plugin migration races itself across processes during `hermes update`; one profile reports "already exists", another ends up installed but not enabled
- [#179152](https://github.com/NousResearch/hermes-agent/issues/179152) [Bug]: Google-hosted MCP servers (Gmail/Calendar/Drive) fail to connect on v1.1.2 — HTTP 403 on tools/list (valid body) only via OAuth auth flow
- [#157603](https://github.com/NousResearch/hermes-agent/issues/157603) [Bug]: Desktop Plugins search can't find an installed plugin by its id
- [#159590](https://github.com/NousResearch/hermes-agent/issues/159590) Docker image v0.23.3 starts the interactive CLI instead of the supervised gateway: container exits and loops every ~65 s
- [#35211](https://github.com/NousResearch/hermes-agent/issues/35211) [Bug]: Archived kanban board instantly resurrected by gateway dispatcher — Archive appears to not work
- [#140482](https://github.com/NousResearch/hermes-agent/issues/140482) feat(desktop): make the hands-free voice turn timeout configurable (60s cap submits truncated utterances)

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,974 · **Open issues:** 15,068 · **Last push:** 6h ago

On January 1, 2027, there were no new releases for vLLM. However, several notable developments occurred, including the merged pull requests addressing performance improvements and bug fixes related to KV Offloading and model handling. Key changes included optimizations for request handling in KV Offload, such as improvements to store trigger evaluation and the way transfer metrics are recorded. Additionally, a bug was identified concerning the handling of `--attention-backend FLASHINFER_MLA_SPARSE` on non-MLA models, which resulted in a misleading error message. Overall, while it was a relatively routine day in terms of maintenance, the ongoing focus on performance and bug resolution remains critical to vLLM's development.

#### ✅ Merged PRs
- [#76906](https://github.com/vllm-project/vllm/pull/76906) [Bugfix][Spec Decode] Clear padded input IDs before standalone draft decode
- [#77936](https://github.com/vllm-project/vllm/pull/77936) [Perf][KV Offload] Grant the retain leases of a request in one pass
- [#57506](https://github.com/vllm-project/vllm/pull/57506) [Test][KV Offload] Keep CPU rows alive after store-handler shutdown
- [#78940](https://github.com/vllm-project/vllm/pull/78940) [Perf][KV Offload] Send one BlockStored for chunks that follow each other
- [#79021](https://github.com/vllm-project/vllm/pull/79021) [Perf][KV Offload] Skip store trigger evaluation until the next chunk boundary
- [#77393](https://github.com/vllm-project/vllm/pull/77393) [Bugfix][KV Offload] Count requests with a failed promotion by reason
- [#79317](https://github.com/vllm-project/vllm/pull/79317) [KV Offload] Record transfer metrics directly in OffloadingStats
- [#79155](https://github.com/vllm-project/vllm/pull/79155) [Bugfix][KV Offload] Remove is_landing and claim demanded keys directly in _claim_fetch
- [#78273](https://github.com/vllm-project/vllm/pull/78273) [Bugfix][KV Offload] Store the sliding window at the last aligned decode boundary
- [#77301](https://github.com/vllm-project/vllm/pull/77301) [Perf][Model] Nemotron Shortcut: overlap the one-sided all-to-all and fuse the GDP prefill conv
- [#74824](https://github.com/vllm-project/vllm/pull/74824) [Bugfix][KV Offload] Publish replicated FS files from one writer
- [#79158](https://github.com/vllm-project/vllm/pull/79158) [KV Offload] Support store_trigger="on_preemption" in FSOffloadingSpec
- [#79134](https://github.com/vllm-project/vllm/pull/79134) [Bugfix][KV Offload] Fix wrong output when a Mamba state is loaded past the hit
- [#79286](https://github.com/vllm-project/vllm/pull/79286) [Refactor][KV Offload] Simplify CPU offloading hot paths from #77818
- [#79359](https://github.com/vllm-project/vllm/pull/79359) [Bugfix][MoE] Keep current_stream() in step around the shared-expert aux stream
- [#79072](https://github.com/vllm-project/vllm/pull/79072) [Model] Reuse Nemotron Shortcut checkpoints after prompt edits
- [#79049](https://github.com/vllm-project/vllm/pull/79049) [CI][ROCm] Mirror Weight Reload Refit on AMD
- [#74308](https://github.com/vllm-project/vllm/pull/74308) [Bugfix][Transformers backend] Fix the engine crash on Granite Docling's fine route
- [#79334](https://github.com/vllm-project/vllm/pull/79334) [XPU][CI] Schedule V1 Executor + Worker job on 24 GiB+ (B60/B70) GPUs
- [#70395](https://github.com/vllm-project/vllm/pull/70395) [Bugfix] FP8: keep layers inside modules_to_not_convert modules unquantized
- [#79202](https://github.com/vllm-project/vllm/pull/79202) [Frontend] Remove deprecated entrypoint modules.
- [#75927](https://github.com/vllm-project/vllm/pull/75927) [MM] Support mm_device_do_normalize for Molmo3
- [#79130](https://github.com/vllm-project/vllm/pull/79130) [Misc] Align EVS license notice with Apache-2.0
- [#77533](https://github.com/vllm-project/vllm/pull/77533) [Bugfix][KV Offload] Keep KVCR shutdown safe after progress failure

#### 🐛 New Issues
- [#79408](https://github.com/vllm-project/vllm/issues/79408) [Bug]: `--attention-backend FLASHINFER_MLA_SPARSE` on a non-MLA model fails with `no attribute 'qk_nope_head_dim'` instead of saying the backend is not supported 💬5
- [#79309](https://github.com/vllm-project/vllm/issues/79309) [Bug]: `--mm-encoder-only` with `--pipeline-parallel-size 2` fails at startup: `'DefaultModelState' object has no attribute 'encoder_runner'` 💬5
- [#79414](https://github.com/vllm-project/vllm/issues/79414) [Bug][Rust Frontend]: a one-token prompt with `prompt_logprobs` shuts down the whole server when speculative decoding is on `speculative-decoding` `rust` 💬3
- [#79386](https://github.com/vllm-project/vllm/issues/79386) [Perf][Core] Defer finished-request KV block frees into engine-core waits 💬1
- [#79279](https://github.com/vllm-project/vllm/issues/79279) [Bug]: Local waiting requests starve indefinitely behind a preempted remote-prefill request when max_num_inflight_kv_loads is reached `bug` 💬2
- [#79275](https://github.com/vllm-project/vllm/issues/79275) [RFC]: Improving KV Cache Offloading Performance and Scalability with 3FS `RFC` 💬1
- [#79457](https://github.com/vllm-project/vllm/issues/79457) [Bug]: `--enable-return-routed-experts`: when a cache reset fails because a request loads KV blocks (`/pause?mode=keep`, HTTP 500), the engine dies after `/resume` ("auxiliary output request cannot run and finish in one step") `bug` 💬1
- [#79432](https://github.com/vllm-project/vllm/issues/79432) [RFC]: When should a single KV block allocation reclaim another group's slab? 💬1
- [#79443](https://github.com/vllm-project/vllm/issues/79443) [Bug]: CPU AttentionScheduler::schedule passes nullptr to std::memcpy on empty workitem vectors (UBSan nonnull abort) `bug` 💬1
- [#79397](https://github.com/vllm-project/vllm/issues/79397) [Bug]: MiniMax-M3.1-Flash with --moe-backend marlin fails on Hopper: "does not support per-token NVFP4 activation" `bug` `quantization` `minimax` 💬1
- [#79404](https://github.com/vllm-project/vllm/issues/79404) [Bug][Core] FCFSRequestQueue.prepend_requests reverses FCFS order 💬1
- [#79402](https://github.com/vllm-project/vllm/issues/79402) [Bug]: `--kv-cache-dtype-skip-layers` fails at startup when all layers use a sliding window and the hybrid KV cache manager is off: "Failed to promote local KV cache specs to one unified type" `bug` `quantization` `kv-cache-manager` 💬1
- [#79308](https://github.com/vllm-project/vllm/issues/79308) [Bug]: Chat template `TemplateError` returns HTTP 400 but `http_requests_total` records `5xx` 💬1
- [#79367](https://github.com/vllm-project/vllm/issues/79367) [Bug]: GLM-5.4 MTP drops the MXFP8 quantization_config from --hf-overrides and fails draft validation `quantization` `glm` 💬1
- [#79350](https://github.com/vllm-project/vllm/issues/79350) [Bug]: `--tokens-only` with `--reasoning-parser` crashes at startup: `'NoneType' object has no attribute 'get_vocab'` `tool-calling` 💬1
- [#79264](https://github.com/vllm-project/vllm/issues/79264) [Bug]: Inline routed experts fail on the second turn of a streaming-input request 💬1
- [#79265](https://github.com/vllm-project/vllm/issues/79265) [Bug]: XPress with draft_sample_method="probabilistic" never writes the draft logits cache, so sampled output is biased `structured-output` 💬1
- [#79287](https://github.com/vllm-project/vllm/issues/79287) [Feature]: Enforce reload completeness in layerwise mode and add abort/boundary lifecycle hooks for weight updates `rl` 💬1
- [#79263](https://github.com/vllm-project/vllm/issues/79263) [Bug]: reset_prefix_cache(reset_running_requests=True) crashes the worker when routed experts are returned and a step is in flight 💬1
- [#79258](https://github.com/vllm-project/vllm/issues/79258) [Bug][Model] Molmo3PoolingAttention crashes with ValueError when num_key_value_heads < tensor_parallel_size 💬1
- [#79246](https://github.com/vllm-project/vllm/issues/79246) [Bug]: gigachat3 tool parser drops the tool call when header, name and arguments share one streamed delta `tool-calling` 💬1
- [#79478](https://github.com/vllm-project/vllm/issues/79478) [Bug]: Two audio-in-video requests can deadlock on the encoder cache `bug`
- [#79472](https://github.com/vllm-project/vllm/issues/79472) [Bug]: `n > 1` with a negative `seed`: the choice whose own seed (`seed + i`) becomes `-1` is sampled without a seed and is not reproducible `bug` `batch-invariance`
- [#79460](https://github.com/vllm-project/vllm/issues/79460) [Performance]: Linux memory compaction slows prefill by about 50% on DGX Spark
- [#79431](https://github.com/vllm-project/vllm/issues/79431) [RFC]: Share eviction policy ordering between GPU snapshot allocation and lazy offload preview
- [#79420](https://github.com/vllm-project/vllm/issues/79420) [Bug]: LLaVA-OneVision-2.5 rejects every image rewritten by the EPD proxy (`OV2.5 does not support precomputed image embeddings`) `bug`
- [#79391](https://github.com/vllm-project/vllm/issues/79391) [Bug]: MiniCPM-V 4.6 and MiniCPM-o 5.5 reject every video rewritten by the EPD proxy (`IndexError` / `ValueError`) `bug`
- [#79385](https://github.com/vllm-project/vllm/issues/79385) [Perf][Core] Support late non-output-rank reply fan-in in MultiprocExecutor.collective_rpc
- [#79347](https://github.com/vllm-project/vllm/issues/79347) [Feature]: Cap dynamic speculative decoding's K by measured draft acceptance `speculative-decoding`
- [#79343](https://github.com/vllm-project/vllm/issues/79343) [Performance]: Overlap DeepSeek-V4.1 shared KV transfers with Mooncake prefill `deepseek` `kv-connector`
- [#79331](https://github.com/vllm-project/vllm/issues/79331) [Feature]: Support circular buffer state at the Mooncake Store + P/D range-load endpoint
- [#79291](https://github.com/vllm-project/vllm/issues/79291) [Bug]: GLM-5.4 MegaMoE drops the mantissa of 128×128 block-FP8 expert scales `glm`
- [#79294](https://github.com/vllm-project/vllm/issues/79294) [Performance]: Eager SimpleCPU offload repeats block selection between decode boundaries
- [#79271](https://github.com/vllm-project/vllm/issues/79271) [Bug]: MossAudioModel silently drops DeepStack audio embeddings under default torch.compile / CUDA graphs `torch.compile`

#### 🔒 Closed Issues
- [#66113](https://github.com/vllm-project/vllm/issues/66113) [Bug]: Ministral-3 / Devstral-Small-2 FP8 with `--config-format hf`: vision tower and projector are built as FP8 and image embeddings are all zeros
- [#78815](https://github.com/vllm-project/vllm/issues/78815) [RFC]: Resumable Streaming for Long-Running Inference
- [#79404](https://github.com/vllm-project/vllm/issues/79404) [Bug][Core] FCFSRequestQueue.prepend_requests reverses FCFS order
- [#78775](https://github.com/vllm-project/vllm/issues/78775) [Bug]: Mistral 5 indexer heads are not padded when VLLM_USE_DEEP_GEMM=0, but scoring still uses DeepGEMM
- [#78269](https://github.com/vllm-project/vllm/issues/78269) [Bug]: OffloadingConnector misses the next turn when decode crosses the first sliding-window checkpoint
- [#70291](https://github.com/vllm-project/vllm/issues/70291) [Bug]: Per-request speculative decoding metrics disappear when a custom stop string ends generation
- [#79291](https://github.com/vllm-project/vllm/issues/79291) [Bug]: GLM-5.4 MegaMoE drops the mantissa of 128×128 block-FP8 expert scales
- [#66885](https://github.com/vllm-project/vllm/issues/66885) [Bug]: Cross-Tenant Vision-LoRA Cache Poisoning via Caller-Controlled UUIDs

### SGLang (`sgl-project/sglang`)

**Stars:** 40,357 · **Open issues:** 10,000 · **Last push:** <1h ago

On January 1, 2027, SGLang did not release any new versions but made significant progress with several merged pull requests. Noteworthy changes include the addition of opt-in Sol-Attn2 for MAGI-2 and MiniMax-H3 on Blackwell (#63541), as well as performance enhancements like the fused 3D QK-Norm+RoPE CUDA kernel (#63682). Additionally, bug fixes such as addressing the double charging of `ignore_eos` requests in the scheduler (#63689) highlight ongoing improvements. A prominent new feature requested is support for multi-branch NGRAM speculative decoding for Qwen4-35B-A3B (#63694). Overall, the day reflects routine maintenance with a focus on enhancing performance and reliability in various components.

#### ✅ Merged PRs
- [#63681](https://github.com/sgl-project/sglang/pull/63681) [Fix] kernels/quant: Follow-up fixes for #63409, #63405, #58639, and #63253
- [#63068](https://github.com/sgl-project/sglang/pull/63068) [Perf] cuda-graph: Run one warmup on subsequent capture shapes by default
- [#63541](https://github.com/sgl-project/sglang/pull/63541) [Feat] diffusion: Add opt-in Sol-Attn2 for MAGI-2 and MiniMax-H3 on Blackwell
- [#63652](https://github.com/sgl-project/sglang/pull/63652) [Doc] cookbook: Update diffusion cookbooks for 2D Ulysses x K/V-Gather SP
- [#63241](https://github.com/sgl-project/sglang/pull/63241) [Feat] diffusion: Add shared sequence collectives, orthogonal FSDP-over-SP x TP, and generalized CFG->SP folding
- [#63690](https://github.com/sgl-project/sglang/pull/63690) [Doc] cookbook: update Ling-3.3-flash MXFP4 H200 benchmarks with automatic Humming W4A8
- [#63386](https://github.com/sgl-project/sglang/pull/63386) [Perf] diffusion/magi2: Enable ordered Base fusions on SM120
- [#53261](https://github.com/sgl-project/sglang/pull/53261) [Perf] mhc: Tune SM120 bf16x3 projection tiles
- [#63442](https://github.com/sgl-project/sglang/pull/63442) [Fix] [AMD] deepseek_v4: Serve DeepSeek-V4.1-Flash on gfx1250
- [#63713](https://github.com/sgl-project/sglang/pull/63713) [Doc] cookbook: Add river-decider-v0
- [#63680](https://github.com/sgl-project/sglang/pull/63680) [Refactor] multimodal_gen: Fix SM103 HIP guard, MAGI-2 CUDA Graph .item() sync, and hot-path checks
- [#63682](https://github.com/sgl-project/sglang/pull/63682) [Perf] diffusion: Fused 3D QK-Norm+RoPE CUDA kernel, BNSD GQA SDPA, and add+RMSNorm for SenseNova-U1
- [#61047](https://github.com/sgl-project/sglang/pull/61047) [Perf] vlm/unlimited-ocr: Keep spatial crop shapes on host and directly assemble page vision features
- [#62827](https://github.com/sgl-project/sglang/pull/62827) [Fix] entrypoints: Disable CORS credentials for wildcard origins and drop shell=True subprocess calls
- [#52420](https://github.com/sgl-project/sglang/pull/52420) [Fix] [AMD] muse-spark: Keep aiter's tuned grouped MoE tables for the other models on gfx1250
- [#63553](https://github.com/sgl-project/sglang/pull/63553) [Chore] [AMD] aiter: Bump the gfx1250 pin to 8a8d7bc6a
- [#61065](https://github.com/sgl-project/sglang/pull/61065) [Perf] engram: Locate peer shard directly by hash column when evenly sharded
- [#61058](https://github.com/sgl-project/sglang/pull/61058) [Perf] kernels: Pipeline small-batch BF16 GQA decode on Blackwell
- [#61747](https://github.com/sgl-project/sglang/pull/61747) [Perf] [SM103] kernels: Reduce partial waves in fused NVFP4 SwiGLU GEMM
- [#63671](https://github.com/sgl-project/sglang/pull/63671) [Perf] [AMD] gpt-oss: Add tuned gfx950 BF16 GEMM rows for TP4
- [#61725](https://github.com/sgl-project/sglang/pull/61725) [Perf] diffusion/vidu-s3: Accelerate exact W4A8 projections and fuse GELU on SM103
- [#63664](https://github.com/sgl-project/sglang/pull/63664) [Perf] [AMD] muse-spark: Add tuned gfx950 BF16 GEMM rows for TP2
- [#58948](https://github.com/sgl-project/sglang/pull/58948) [Doc] [AMD] cookbook/DeepSeek-V4: Document the span-launch monokernel on the MI355X DSpark recipe
- [#61060](https://github.com/sgl-project/sglang/pull/61060) [Perf] kernels: Enable TopKSplit path on non-cluster CUDA GPUs in DeepSeek-V4 topk_v2
- [#62835](https://github.com/sgl-project/sglang/pull/62835) [Fix] debug_utils: Bind the standalone dumper control server to localhost by default
- [#61136](https://github.com/sgl-project/sglang/pull/61136) [Perf] [SM103] deepep: Enable 80-SM intranode normal dispatch and combine on single-host B300
- [#61618](https://github.com/sgl-project/sglang/pull/61618) [Perf] diffusion: Fix Hopper SM90 strided LTX-2 QK-Norm+RoPE and enable dense FA3 BCG capture
- [#63403](https://github.com/sgl-project/sglang/pull/63403) [Perf] [NVIDIA] gemm: Add Blackwell 256-bit row-coalesced path for mxfp8_quant_dual
- [#63132](https://github.com/sgl-project/sglang/pull/63132) [Feat] diffusion: Add non-expert LoRA support for MAGI-2
- [#63654](https://github.com/sgl-project/sglang/pull/63654) [Doc] cookbook: Add 2×8 MI355X HTTP /v1/videos benchmarks for MAGI-2
- [#55543](https://github.com/sgl-project/sglang/pull/55543) [Feat] hicache: Store hybrid SWA models under unified L3 keys on Mooncake
- [#63646](https://github.com/sgl-project/sglang/pull/63646) [Fix] test: Add mm_enable_dp_encoder to TestDeepseekV4HybridNvfp4MoeRunner
- [#63675](https://github.com/sgl-project/sglang/pull/63675) Revert "[Perf] diffusion: Bit-exact BNSD GQA SDPA, fused 3D QK-Norm+RoPE CUDA kernel, and add+RMSNorm for SenseNova-U1 (#61621)"
- [#63674](https://github.com/sgl-project/sglang/pull/63674) Revert "[Perf] diffusion: Dispatch SM100 large-M per-tensor FP8 GEMMs to cuBLASLt torch._scaled_mm (#61717)"
- [#62900](https://github.com/sgl-project/sglang/pull/62900) [Perf] speculative: Fuse EAGLE retrieval initialization into tree construction
- [#62045](https://github.com/sgl-project/sglang/pull/62045) [Feat] [MLU] attention: Support speculative decoding for DSA
- [#58216](https://github.com/sgl-project/sglang/pull/58216) [Perf] mm: Compose Qwen3.5 and later Qwen-VL image requests from media artifacts without the cache

#### 🐛 New Issues
- [#63689](https://github.com/sgl-project/sglang/issues/63689) [Bug] scheduler: two checks still charge `ignore_eos` requests in full after #56979, so the queue closes while KV memory is free 💬2
- [#63707](https://github.com/sgl-project/sglang/issues/63707) [Feature] flash-attn: FA4 SM90 decode auto split is slower than no split at head_dim 512, batch 32 💬1
- [#63728](https://github.com/sgl-project/sglang/issues/63728) [Bug] `AfmoeForCausalLM` crashes on startup warmup with `NotImplementedError: Cannot copy out of meta tensor` under `--weight-cache-mode daemon`
- [#63727](https://github.com/sgl-project/sglang/issues/63727) [Bug] sgl-router: `load_based` collapses without a shared L3 store, at a load `cache_aware` handles
- [#63708](https://github.com/sgl-project/sglang/issues/63708) [Feature] BF16 GEMM for 2-16 rows on Hopper (small-batch decode)
- [#63706](https://github.com/sgl-project/sglang/issues/63706) [Feature] Choose the decode attention backend by batch size
- [#63696](https://github.com/sgl-project/sglang/issues/63696) [Bug] `--lora-backend torch_native` fails at startup with NEXTN speculative decoding
- [#63694](https://github.com/sgl-project/sglang/issues/63694) [Feature] Support multi-branch NGRAM speculative decoding for Qwen4-35B-A3B
- [#63642](https://github.com/sgl-project/sglang/issues/63642) [RFC] Reduce Pipeline-Parallel Host Synchronization with Framed Binary Metadata, Demand-Driven Receive-Ahead, and Local SHM Transport
- [#63627](https://github.com/sgl-project/sglang/issues/63627) [Bug] minimax-m3: repeated tool parameter emits duplicate JSON keys in streaming and folds to a list in one-shot
- [#63611](https://github.com/sgl-project/sglang/issues/63611) [Feature] Benchmark session-aware radix eviction after prefix rewrites
- [#63572](https://github.com/sgl-project/sglang/issues/63572) [Bug] Adding a video to a chat re-encodes earlier videos covered by the KV prefix
- [#63569](https://github.com/sgl-project/sglang/issues/63569) [RFC] Coordinated Multi-GPU DP-Attention Prefill and Speculative Decoding for DFLASH
- [#63551](https://github.com/sgl-project/sglang/issues/63551) [Bug] `--enable-eplb` without expert parallelism fails at startup with an empty `AssertionError`
- [#63460](https://github.com/sgl-project/sglang/issues/63460) [Bug] [NPU] Redundant PyPI mirror and unsafe-best-match fan-out in sglang-npu install flows (4x index scans, yanked dependency)
- [#63550](https://github.com/sgl-project/sglang/issues/63550) [NPU] [Roadmap] MiniMax-M3 Support & Optimization on Ascend A5 (arch35)
- [#63544](https://github.com/sgl-project/sglang/issues/63544) [Bug] A stop string is missed when the model writes it with more tokens than the tokenizer would
- [#63508](https://github.com/sgl-project/sglang/issues/63508) [Bug] Mistral compact streaming emits unknown tool markup as text and drops the next valid call
- [#63465](https://github.com/sgl-project/sglang/issues/63465) [Bug] Gemma3 loader silently accepts missing weights: completeness check is disabled
- [#63447](https://github.com/sgl-project/sglang/issues/63447) `--dtype float16 --kv-cache-dtype bf16` starts cleanly but produces garbage (flashinfer attention, fp16 Q / bf16 KV)

#### 🔒 Closed Issues
- [#37372](https://github.com/sgl-project/sglang/issues/37372) [Feature] [RFC] [HiCache] Out-of-process HiCache data plane with device-memory IPC
- [#41110](https://github.com/sgl-project/sglang/issues/41110) [Feature] Qwen3.5forsequenceclassification model is supported
- [#47218](https://github.com/sgl-project/sglang/issues/47218) [Bug] DeepSeek-V4 scheduler crash when multimodal offsets become None under concurrent aborted streams
- [#46348](https://github.com/sgl-project/sglang/issues/46348) [Bug] dsv41: deepseek-recipe rendering differs from the checkpoint's encoding.py (tool namespaces, current-turn reasoning before tool results, action)
- [#46798](https://github.com/sgl-project/sglang/issues/46798) [Bug] [SM120]DeepSeek v4.1 flash Unstable FullTopK index order in C1 and C2 decode
- [#60366](https://github.com/sgl-project/sglang/issues/60366) [Bug] `dequantize_block_iq4_nl` lacks an element-count guard for valid `IQ4_NL` tensors with `k % 256 != 0`
- [#59129](https://github.com/sgl-project/sglang/issues/59129) [Bug] DWDPWeightManager.release() unmaps CUDA VMM weight buffers without synchronizing the copy stream
- [#59843](https://github.com/sgl-project/sglang/issues/59843) [Bug] Server exits with code 0 after a scheduler crash when it runs as PID 1
- [#62712](https://github.com/sgl-project/sglang/issues/62712) [Feature] Support packed NVFP4 PLE ngram_embedding for nvidia/Qwen4-35B-A3B-FP4-Local
- [#63391](https://github.com/sgl-project/sglang/issues/63391) [Bug] FP32LayerNorm._cached_fp32_param crashes on inference-mode tensors and returns stale weights after reload
- [#60314](https://github.com/sgl-project/sglang/issues/60314) [Perf] triton_scaled_mm spills registers for M > 128 under default heuristic

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 141,459 · **Open issues:** 3,610 · **Last push:** <1h ago

On January 1, 2027, llama.cpp released version 1.3.0, which introduced significant updates including support for Aion Instruct, Quark, and Mistral NemoChonk Nano/Flash, along with enhancements in MoE caching and BF16 activations. Several other releases followed, such as b13879, which implemented graph arenas per topology, and b13877, which accelerated flash attention decode for GQA 2. Key merged features included fixes for OpenCL embedding and a range of updates in the Jinja template engine, improving functionality and performance. Notable new issues arose, particularly bug #36427, which reported a spatial grounding issue with qwen2vl, where objects were incorrectly localized.

#### 🚀 New Releases
- [b13879](https://github.com/ggml-org/llama.cpp/releases/tag/b13879) b13879
- [b13877](https://github.com/ggml-org/llama.cpp/releases/tag/b13877) b13877
- [v1.3.0](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0) v1.3.0
- [b13876](https://github.com/ggml-org/llama.cpp/releases/tag/b13876) b13876
- [b13875](https://github.com/ggml-org/llama.cpp/releases/tag/b13875) b13875
- [b13874](https://github.com/ggml-org/llama.cpp/releases/tag/b13874) b13874
- [b13871](https://github.com/ggml-org/llama.cpp/releases/tag/b13871) b13871
- [b13870](https://github.com/ggml-org/llama.cpp/releases/tag/b13870) b13870
- [b13869](https://github.com/ggml-org/llama.cpp/releases/tag/b13869) b13869
- [b13868](https://github.com/ggml-org/llama.cpp/releases/tag/b13868) b13868

#### ✅ Merged PRs
- [#31156](https://github.com/ggml-org/llama.cpp/pull/31156) llama : graph arenas per topology, with schedulers that share the compute buffers
- [#36367](https://github.com/ggml-org/llama.cpp/pull/36367) opencl : fix kernel embedding on Windows with non-UTF-8 locales
- [#36408](https://github.com/ggml-org/llama.cpp/pull/36408) opencl : speed up flash attention decode for GQA 2 at head size 128
- [#36074](https://github.com/ggml-org/llama.cpp/pull/36074) sycl: stop the DPAS FA kernel at the end of each grouped K/V row list
- [#36435](https://github.com/ggml-org/llama.cpp/pull/36435) jinja : support the le test and comparison aliases in filters
- [#36405](https://github.com/ggml-org/llama.cpp/pull/36405) vulkan : fix Xe2 architecture constant in the int8 coopmat matmul shader
- [#36439](https://github.com/ggml-org/llama.cpp/pull/36439) jinja : test for template errors on python as well
- [#36425](https://github.com/ggml-org/llama.cpp/pull/36425) gguf-py : load standalone chat templates without tokenizer_config.json
- [#35120](https://github.com/ggml-org/llama.cpp/pull/35120) mtmd : bound decoded image dimensions in helper
- [#34984](https://github.com/ggml-org/llama.cpp/pull/34984) vulkan : add the lookup, fill and book ops of the MoE cache
- [#36426](https://github.com/ggml-org/llama.cpp/pull/36426) jinja : accept integer indices in selectattr and rejectattr
- [#36424](https://github.com/ggml-org/llama.cpp/pull/36424) jinja : ignore none attribute in array filters
- [#36381](https://github.com/ggml-org/llama.cpp/pull/36381) convert : keep [IMG_BREAK] embedding in pixtral mmproj
- [#36345](https://github.com/ggml-org/llama.cpp/pull/36345) speculative: allow DFly2 with a quantized KV cache and an mmproj
- [#36382](https://github.com/ggml-org/llama.cpp/pull/36382) jinja : fix negative step stop bound and none handling in slice
- [#36418](https://github.com/ggml-org/llama.cpp/pull/36418) llama.cpp : bump version to 1.3.0
- [#36416](https://github.com/ggml-org/llama.cpp/pull/36416) sync : ggml
- [#35104](https://github.com/ggml-org/llama.cpp/pull/35104) chat : detect reasoning in EXAONE 4.0 and EXAONE Deep templates
- [#35838](https://github.com/ggml-org/llama.cpp/pull/35838) mtmd : do not batch images of different shapes
- [#36400](https://github.com/ggml-org/llama.cpp/pull/36400) jinja : allow default() without a fallback value
- [#36385](https://github.com/ggml-org/llama.cpp/pull/36385) metal : use F32 accumulator for BF16 flash attention
- [#36384](https://github.com/ggml-org/llama.cpp/pull/36384) metal : fix misaligned MUL_MAT views
- [#36261](https://github.com/ggml-org/llama.cpp/pull/36261) mtmd : use direct depthwise conv in yasa2
- [#36349](https://github.com/ggml-org/llama.cpp/pull/36349) jinja : support multiple attributes in sort
- [#36325](https://github.com/ggml-org/llama.cpp/pull/36325) [FIX CI] CUDA: avoid F16 overflow of the flash attention accumulators
- [#36373](https://github.com/ggml-org/llama.cpp/pull/36373) openvino: fix SSM_CONV with view inputs
- [#35859](https://github.com/ggml-org/llama.cpp/pull/35859) vulkan: optimize matrix-vector multiplications for Intel Xe2
- [#36316](https://github.com/ggml-org/llama.cpp/pull/36316) vulkan : use radix select for more TOP_K shapes

#### 🐛 New Issues
- [#36427](https://github.com/ggml-org/llama.cpp/issues/36427) Bug: qwen2vl spatial grounding broken — UI-TARS-1.5-7B localizes every object to the image center; qwen3vl (Qwen3-VL-4B) correct on the same build 💬1
- [#36403](https://github.com/ggml-org/llama.cpp/issues/36403) Eval bug: mtmd Ultravox aborts on every audio input: build_stack rounds with GGML_PAD, which needs a power of two 💬1
- [#36376](https://github.com/ggml-org/llama.cpp/issues/36376) GPT-OSS midnight prompt-cache problem `bug-unconfirmed` 💬1
- [#36467](https://github.com/ggml-org/llama.cpp/issues/36467) Eval bug: gemma4 26b + lm dio + mmdev Vulkan0 = OOM `bug-unconfirmed`
- [#36469](https://github.com/ggml-org/llama.cpp/issues/36469) Misc. bug: jinja title() does not capitalise after non-space separators `bug-unconfirmed`
- [#36464](https://github.com/ggml-org/llama.cpp/issues/36464) Misc. bug: test-unicode fails on Windows after a default Git clone (CRLF in tests/pre-tokenizer)
- [#36463](https://github.com/ggml-org/llama.cpp/issues/36463) Misc. bug: llama-quantize --state-file fails on Windows MinGW builds: fopen(\"wbx\") returns EINVAL
- [#36407](https://github.com/ggml-org/llama.cpp/issues/36407) Eval bug: OpenCL flash attention decode is slow for Qwen3-1.7B on Adreno, slower than with -fa off
- [#36456](https://github.com/ggml-org/llama.cpp/issues/36456) Misc. bug: Windows Qwen4 PLE memory pressure with load_mode=none and mmap on a 64 GB iGPU
- [#36458](https://github.com/ggml-org/llama.cpp/issues/36458) Title: Undecodable image input fails opaquely and permanently kills the session `bug-unconfirmed`
- [#36453](https://github.com/ggml-org/llama.cpp/issues/36453) Misc. bug: `llama-server` router prevents Intel Arc (xe driver) GPU from runtime-suspending to D3cold when idle — card stuck at ~46 W instead of ~0–3 W `bug-unconfirmed`
- [#36442](https://github.com/ggml-org/llama.cpp/issues/36442) [Manually Triaged] server: oaicompat_chat_params_parse silently masks invalid enable_thinking types, leaks chat_template_kwargs over reasoning_effort, and bypasses reasoning_budget_* gating `bug-unconfirmed`
- [#36447](https://github.com/ggml-org/llama.cpp/issues/36447) Security Report: Unfiltered Client JSON Passthrough in `oaicompat_chat_params_parse` Allows Operator-Default Overrides (`sec-passthrough-llama-params`) `bug-unconfirmed`
- [#36443](https://github.com/ggml-org/llama.cpp/issues/36443) Misc. bug: test-export-graph-ops loads no backend when built with GGML_BACKEND_DL
- [#36436](https://github.com/ggml-org/llama.cpp/issues/36436) Eval bug: OpenVINO backend gives wrong SSM_CONV results for offset views (new `off=1` test cases fail on master CI)
- [#36434](https://github.com/ggml-org/llama.cpp/issues/36434) Misc. bug: [v1.3.0] level_zero backend failed with error: UR_RESULT_ERROR_OUT_OF_DEVICE_MEMORY `bug-unconfirmed`
- [#36423](https://github.com/ggml-org/llama.cpp/issues/36423) Bug: CPU backend SIGSEGV in ggml_compute_forward_gated_delta_net / ggml_vec_dot_f32 with Qwen3.5-4B (-ngl 0), crashes llama-server repeatedly `bug-unconfirmed`
- [#36380](https://github.com/ggml-org/llama.cpp/issues/36380) Misc. bug: convert_hf_to_gguf.py --mmproj drops v.token_embd.img_break for pixtral models
- [#36410](https://github.com/ggml-org/llama.cpp/issues/36410) HIP (Windows): llama-server saturates GPU compute engine continuously and starves DWM desktop compositing, even with small 4B models
- [#36398](https://github.com/ggml-org/llama.cpp/issues/36398) Misc. bug: jinja default() filter rejects call without fallback `bug-unconfirmed`
- [#36395](https://github.com/ggml-org/llama.cpp/issues/36395) Misc. bug: jinja: strings count bytes instead of characters, breaking non-ASCII text `bug-unconfirmed`
- [#36390](https://github.com/ggml-org/llama.cpp/issues/36390) ggml : unclamped lower bound and missing quant_weights guard in make_qp_quants `bug-unconfirmed`
- [#36379](https://github.com/ggml-org/llama.cpp/issues/36379) quantize_q8_0 ignores imatrix ((void)quant_weights): Hessian-weighted scale + GPTQ cuts stock W8A8 KLD by 31–36% on Dense+PLE (0 extra bytes)
- [#36374](https://github.com/ggml-org/llama.cpp/issues/36374) Eval bug: ggml-openvino: Qwen4-35B-A3B (qwen4exp) fails on Intel Arc 140T (Windows) — 20.48 GB allocation error; with HOST_GET_ROWS hits -inf f16 constant

#### 🔒 Closed Issues
- [#28541](https://github.com/ggml-org/llama.cpp/issues/28541) RFC: image, video and audio generation from diffusion GGUFs (LTX-2)
- [#31421](https://github.com/ggml-org/llama.cpp/issues/31421) MoE cache hit rate drops to 0.6% at one token of slots since #30637, still on master
- [#30309](https://github.com/ggml-org/llama.cpp/issues/30309) Eval bug: Hexagon: htp_main_thread exits on a dspqueue_peek error (AEE_ENOMORE on v75), the host then hangs
- [#32424](https://github.com/ggml-org/llama.cpp/issues/32424) Eval bug: deepseek4 file with no ratio-4 (CSA) layer crashes with integer division by zero in the llama_kv_cache constructor
- [#31974](https://github.com/ggml-org/llama.cpp/issues/31974) server: CUDA VMM-pool OOM during prompt processing aborts the process (ggml_cuda_mul_mat_q → ggml_abort) instead of failing
- [#32323](https://github.com/ggml-org/llama.cpp/issues/32323) Perf: generic IQ3_S SoA reorder is 8× slower on SYCL MoE — needs fg_soa<block_iq3_s> specialization
- [#32425](https://github.com/ggml-org/llama.cpp/issues/32425) Misc. bug: convert_hf_to_gguf fails with ValueError for meta-models/Muse-Glimmer-30B. Possibly outdated transformers module.
- [#32503](https://github.com/ggml-org/llama.cpp/issues/32503) Misc. bug: llama-cvector-generator`: direction.N is measured one block upstream of its injection point, and the final layer's residual is rejected so the deepest steering depth is unmeasurable
- [#32197](https://github.com/ggml-org/llama.cpp/issues/32197) DeepSeek-V4.1-Flash (deepseek41): CPU/AMX scheduler aborts on non-contiguous attn_wo_a input
- [#32399](https://github.com/ggml-org/llama.cpp/issues/32399) SYCL: ~15% lower 32K-token MoE prompt processing on Arc Pro B65 after intel.Dockerfile bump (IGC 2.42.6 / NEO 26.40)
- [#34273](https://github.com/ggml-org/llama.cpp/issues/34273) Misc. bug: Unbounded image decoding allocates uncontrolled RGB buffers before context checks
- [#32367](https://github.com/ggml-org/llama.cpp/issues/32367) Eval bug: DeepSeek-V4.1 UD-IQ1_M emits garbage with op offload enabled (CUDA, sm_120); correct with --no-op-offload
- [#32406](https://github.com/ggml-org/llama.cpp/issues/32406) Misc. bug: CPU backend over-allocates context and goes OOM
- [#32478](https://github.com/ggml-org/llama.cpp/issues/32478) Feature Request: server should use huge pages for checkpoint/prompt cache buffers
- [#32487](https://github.com/ggml-org/llama.cpp/issues/32487) Feature Request: please provide a way to keep laptop GPU in D3cold when idle
- [#36407](https://github.com/ggml-org/llama.cpp/issues/36407) Eval bug: OpenCL flash attention decode is slow for Qwen3-1.7B on Adreno, slower than with -fa off
- [#36380](https://github.com/ggml-org/llama.cpp/issues/36380) Misc. bug: convert_hf_to_gguf.py --mmproj drops v.token_embd.img_break for pixtral models
- [#35837](https://github.com/ggml-org/llama.cpp/issues/35837) Eval bug: llama-server scrambles the second image if two images have different shapes (Gemma 4)
- [#36398](https://github.com/ggml-org/llama.cpp/issues/36398) Misc. bug: jinja default() filter rejects call without fallback
- [#36348](https://github.com/ggml-org/llama.cpp/issues/36348) Misc. bug: jinja sort ignores comma separated attributes

### Ollama (`ollama/ollama`)

**Stars:** 192,072 · **Open issues:** 5,299 · **Last push:** <1h ago

On January 1, 2027, there were no new releases for Ollama, but several important features and fixes were merged. Significant improvements include the agent's ability to retain settled tool results despite event sink failures (#21166), alongside enhancements to the UI such as centering the update icon in the sidebar (#21181) and keeping unsaved edits intact when follow-up messages arrive (#21177). Additionally, the API was updated to preserve JSON number precision in tool calls (#21174), while the app now supports faster loading of the chat list (#21169). A notable new issue reported involves a recent update causing crashes (#21161), which may impact user experience.

#### ✅ Merged PRs
- [#21166](https://github.com/ollama/ollama/pull/21166) agent: keep settled tool results when an event sink fails
- [#21179](https://github.com/ollama/ollama/pull/21179) llm: share the code that streams llama-server replies
- [#21181](https://github.com/ollama/ollama/pull/21181) app/ui: center the update icon in the sidebar
- [#21177](https://github.com/ollama/ollama/pull/21177) app/ui: keep unsaved edits when follow-up messages arrive
- [#21162](https://github.com/ollama/ollama/pull/21162) cmd/tui: delete whole characters from the selector filter
- [#21174](https://github.com/ollama/ollama/pull/21174) api: preserve JSON number precision in tool calls and schemas
- [#21176](https://github.com/ollama/ollama/pull/21176) app/ui: keep C#, .NET and names next to punctuation in chat titles
- [#21170](https://github.com/ollama/ollama/pull/21170) app/ui: find phrases across inline Markdown formatting
- [#21175](https://github.com/ollama/ollama/pull/21175) app/ui: show diffs for approved edits outside the chat folder
- [#21141](https://github.com/ollama/ollama/pull/21141) agent: honor approvals for relative paths and clarify file errors
- [#21121](https://github.com/ollama/ollama/pull/21121) app/ui: accept folder-wide edit approvals in file tools
- [#21085](https://github.com/ollama/ollama/pull/21085) agent: require 20B parameters for local Auto review by default
- [#21167](https://github.com/ollama/ollama/pull/21167) app/ui: keep find highlights visible across right-to-left code tokens
- [#20629](https://github.com/ollama/ollama/pull/20629) app/ui: test mixed citation links in saved chats
- [#21169](https://github.com/ollama/ollama/pull/21169) app/ui: load the chat list faster

#### 🐛 New Issues
- [#21161](https://github.com/ollama/ollama/issues/21161) recent update crashing `bug` 💬1
- [#21147](https://github.com/ollama/ollama/issues/21147) Recognize Witty terminal (TERM=xterm-witty / TERM_PROGRAM=witty) for Kitty graphics 💬1
- [#21182](https://github.com/ollama/ollama/issues/21182) Report where a loaded model's weights live (per GPU, RAM, disk) in /api/ps
- [#21164](https://github.com/ollama/ollama/issues/21164) llm: token repeat check misses phrase loops and cuts off requested repetition `feature request`
- [#21149](https://github.com/ollama/ollama/issues/21149) Model load is aborted when the first client disconnects, even if another client waits for the same model
- [#21146](https://github.com/ollama/ollama/issues/21146) CraftCode: collaboration request – open-source AI coding desktop app using Ollama
- [#21145](https://github.com/ollama/ollama/issues/21145) llm: enable GPU backend sampling per request to avoid copying full-vocab logits to CPU

#### 🔒 Closed Issues
- [#19158](https://github.com/ollama/ollama/issues/19158) gemma4:12b crashes with `ggml_vulkan: device lost` on Intel Arc 130V (Lunar Lake iGPU) with any GPU offload since 0.40.x; worked on 0.34.4
- [#18942](https://github.com/ollama/ollama/issues/18942) Go API: tool-call arguments silently lose numeric precision
- [#16940](https://github.com/ollama/ollama/issues/16940) Native RTL Support for Chat UI (Arabic, Persian, Hebrew & Other Right-to-Left Languages)
- [#20452](https://github.com/ollama/ollama/issues/20452) [Bug] [InferHunt] DeepSeek V4.1 parser loses precision in large integer tool arguments

### LiteLLM (`BerriAI/litellm`)

**Stars:** 66,486 · **Open issues:** 6,586 · **Last push:** <1h ago

On January 1, 2027, there were no new releases for LiteLLM, but several important updates were made through merged pull requests. Notably, the cost map was significantly adjusted, with fixes such as raising Azure GPT-5.6 prices to the latest rates and adding rows for Bedrock Kimi K3.2 Flash. Additionally, changes included improving the MCP tools list functionality and ensuring consistency in cache control for various deployments. Among new issues, a significant bug was reported regarding the responses usage transform, which incorrectly ignores `cache_creation_tokens`, causing cache writes to be reported as zero. Overall, the day focused on maintenance and refinements without new software versions being released.

#### ✅ Merged PRs
- [#62928](https://github.com/BerriAI/litellm/pull/62928) fix(cost-map): give xai/grok-5-beta explicit batch rates and drop its image token rate
- [#62923](https://github.com/BerriAI/litellm/pull/62923) fix(cost-map): give the India Bedrock Claude Haiku 5.5 row the Haiku 4.5 token counter
- [#62374](https://github.com/BerriAI/litellm/pull/62374) fix(cost-map): raise azure gpt-5.6-sol prices to the 2027-01-01 rates
- [#62925](https://github.com/BerriAI/litellm/pull/62925) fix(cost-map): price Fireworks Kimi K3.2 Flash Flex cached input at $0.00 until 2027-02-01
- [#62922](https://github.com/BerriAI/litellm/pull/62922) feat(cost-map): add together_ai Kimi-K3.1-Pro-spot and raise DeepSeek-V4.1-Flash-1214-spot to Together's API prices
- [#62917](https://github.com/BerriAI/litellm/pull/62917) fix(cost-map): switch TypeSafe Jev 1.16 rows to the standard price after the introductory rate ended
- [#62924](https://github.com/BerriAI/litellm/pull/62924) test(azure): expect the prompt cache breakpoint on Azure GPT-5.6 chat requests
- [#62918](https://github.com/BerriAI/litellm/pull/62918) feat(cost-map): add xai grok-5-beta row at beta promotional prices
- [#62916](https://github.com/BerriAI/litellm/pull/62916) test(spend): vacuum the spend logs until every page is all-visible before counting probe reads
- [#62911](https://github.com/BerriAI/litellm/pull/62911) fix(mcp): hide the built-in artifacts server when artifacts are disabled in config
- [#62910](https://github.com/BerriAI/litellm/pull/62910) feat(cost-map): add Bedrock Kimi K3.2 Flash rows
- [#62491](https://github.com/BerriAI/litellm/pull/62491) feat(cost-map): add databricks system.ai rows and update seven databricks prices
- [#62856](https://github.com/BerriAI/litellm/pull/62856) fix(cost-map): update perplexity_orchestrator and empiriolabs metadata
- [#62890](https://github.com/BerriAI/litellm/pull/62890) fix(azure): send cache_control as prompt_cache_breakpoint on chat completions to gpt-5.6+ deployments
- [#62889](https://github.com/BerriAI/litellm/pull/62889) fix(anthropic): drop the params Anthropic rejects with thinking under drop_params
- [#62884](https://github.com/BerriAI/litellm/pull/62884) fix(moderation): apply the configured timeout to moderation requests
- [#62885](https://github.com/BerriAI/litellm/pull/62885) fix(mcp): write tools/list per-server counts and outcomes to spend_logs_metadata
- [#62883](https://github.com/BerriAI/litellm/pull/62883) fix(cost): price MCP tools/list through the MCP cost route
- [#62882](https://github.com/BerriAI/litellm/pull/62882) fix(logging): pin the versions the sentry and slack callbacks install
- [#62867](https://github.com/BerriAI/litellm/pull/62867) feat(openai): forward access_programs on /responses/input_tokens
- [#62866](https://github.com/BerriAI/litellm/pull/62866) test(e2e): run the Claude Code Mantle cells on the models the AWS account can call
- [#61402](https://github.com/BerriAI/litellm/pull/61402) fix(logging): stop in-request sub-calls from logging under the request's record id
- [#62851](https://github.com/BerriAI/litellm/pull/62851) fix(decisions): send a global drop_params to the next LiteLLM proxy on litellm_proxy calls
- [#62380](https://github.com/BerriAI/litellm/pull/62380) feat(roles): make role endpoints work for callers without a user
- [#61192](https://github.com/BerriAI/litellm/pull/61192) feat(model-catalog): read the bedrock_supports_converse_tool_result_status cost map flag
- [#62848](https://github.com/BerriAI/litellm/pull/62848) feat(vscode-extension): sign in with SSO, connect the Copilot seat, read an MDM policy, and publish 2.0.0 to the Marketplace
- [#62846](https://github.com/BerriAI/litellm/pull/62846) docs(fine-tuning): fix the create and cancel examples in the API reference
- [#62795](https://github.com/BerriAI/litellm/pull/62795) fix(spend-logs): stop the stored request body cleanup at the depth safe_dumps keeps
- [#62838](https://github.com/BerriAI/litellm/pull/62838) feat(model-catalog): read xai_supports_none_reasoning_effort so xAI rows that set it pass the cost map guard
- [#62598](https://github.com/BerriAI/litellm/pull/62598) fix(aws_textract): answer 401 instead of 500 when OCR's AWS credentials need fixing
- [#62482](https://github.com/BerriAI/litellm/pull/62482) fix(proxy): list a tool set providers accept on the hosted admin MCP server and restore the connector's tools
- [#62834](https://github.com/BerriAI/litellm/pull/62834) fix(sandbox): make code interpreter runs work on Python 3.14
- [#56454](https://github.com/BerriAI/litellm/pull/56454) fix(bedrock): ask an unforced non-Claude Converse JSON tool to be called
- [#53823](https://github.com/BerriAI/litellm/pull/53823) fix(proxy): leave a built-in route alone when a pass-through entry names its path
- [#62815](https://github.com/BerriAI/litellm/pull/62815) refactor(proxy): reuse the shared narrowing helpers and drop five new suppressions
- [#62820](https://github.com/BerriAI/litellm/pull/62820) feat(cost-map): add Fireworks Kimi K3.1 Pro Flex, Kimi K3.2 Flash Flex, and Kimi K3.2 Flash Spot router rows
- [#62672](https://github.com/BerriAI/litellm/pull/62672) fix(guardrails): stop tool_permission pattern denials from quoting the denied argument value
- [#62813](https://github.com/BerriAI/litellm/pull/62813) fix(watsonx)!: route pass-through to the deployment matching the request and enforce key models and tags
- [#62794](https://github.com/BerriAI/litellm/pull/62794) fix(guardrails): mask the latest user message inside an image prompt joined from several messages
- [#61897](https://github.com/BerriAI/litellm/pull/61897) fix(compression): keep the user's request when tool results follow it
- [#62514](https://github.com/BerriAI/litellm/pull/62514) build(deps): bump minimatch, js-yaml, ws, and pyarrow to clear osv-scan
- [#62727](https://github.com/BerriAI/litellm/pull/62727) fix(ci): pin Date.now in RegenerateKeyModal tests and sync lazy OpenAPI snapshot
- [#62781](https://github.com/BerriAI/litellm/pull/62781) fix(responses): a stored chat moved from Claude 4.6 to 5.6 returns 200 when the spend log cut one of its reasoning items
- [#62537](https://github.com/BerriAI/litellm/pull/62537) fix(bedrock): warn when session tags cannot reach STS on Bedrock logins
- [#61699](https://github.com/BerriAI/litellm/pull/61699) fix(bedrock): fill text searches on knowledge bases with images up to max_num_results
- [#62784](https://github.com/BerriAI/litellm/pull/62784) ci: let a newer main push replace the waiting unit, lint and smoke run
- [#62782](https://github.com/BerriAI/litellm/pull/62782) fix(spend): record a non-text request provider as no provider so daily spend keeps writing
- [#62140](https://github.com/BerriAI/litellm/pull/62140) fix(containers): refuse a create the proxy cannot own before calling the provider

#### 🐛 New Issues
- [#62875](https://github.com/BerriAI/litellm/issues/62875) [Bug]: Responses usage transform ignores `cache_creation_tokens`, so cache writes are reported as 0 `priority:p2` `lift:small` `domain:spend-budgets` 💬2
- [#62870](https://github.com/BerriAI/litellm/issues/62870) [Bug]: Request-level `additional_drop_params` replaces the deployment's `additional_drop_params` instead of merging `domain:routing` `priority:p2` `lift:medium` 💬2
- [#62802](https://github.com/BerriAI/litellm/issues/62802) Pin (or state tested versions of) the packages the loggers sentry, slack and supabase install at runtime `domain:sdk` `priority:p3` 💬2
- [#62868](https://github.com/BerriAI/litellm/issues/62868) [Bug]: Client `cache_control` is not translated to `prompt_cache_breakpoint` for Azure chat and Bedrock Mantle GPT-5.6+ models `llm translation` `domain:llm-translation` `priority:p2` `lift:medium` 💬1
- [#62869](https://github.com/BerriAI/litellm/issues/62869) [Bug]: Chat-to-Responses bridge sends an empty `input_file` for standard base64 file blocks (`source_type: "base64"`) `llm translation` `domain:llm-translation` `priority:p2` `lift:small` 💬1
- [#62810](https://github.com/BerriAI/litellm/issues/62810) [Bug]: Chat completions send `temperature`, `top_p`, `top_k` and forced `tool_choice` together with thinking to Anthropic, even with `drop_params` `bug` `llm translation` `domain:llm-translation` `provider:anthropic` 💬1
- [#62871](https://github.com/BerriAI/litellm/issues/62871) [Bug]: MCP tools/list per-server counts and outcomes are never written to spend_logs_metadata (wrong model_call_details key) 💬1
- [#62872](https://github.com/BerriAI/litellm/issues/62872) [Bug]: MCP tools/list (call_type `list_mcp_tools`) always fails cost calculation: "LLM Provider NOT provided. You passed model=MCP: list_tools" 💬1
- [#62929](https://github.com/BerriAI/litellm/issues/62929) [Bug]: token_counter undercounts tool parameters whose enum omits a type `bug` `domain:sdk` `priority:p2` `lift:small`
- [#62865](https://github.com/BerriAI/litellm/issues/62865) [Feature]: Opt-in lowercase email normalization for shared end-user budgets across clients `enhancement` `priority:p3` `lift:large` `domain:spend-budgets`
- [#62874](https://github.com/BerriAI/litellm/issues/62874) [Feature]: Per-request, per-server header controls for the MCP gateway (exclude servers, require headers, inject tool arguments) `priority:p3` `lift:large` `domain:mcp-gateway`
- [#62873](https://github.com/BerriAI/litellm/issues/62873) [Bug]: `/v1/messages` route ignores the exception returned by `async_post_call_failure_hook` `llm translation` `domain:llm-translation` `priority:p2` `lift:small`
- [#62876](https://github.com/BerriAI/litellm/issues/62876) [Feature]: Lakera v2 guardrail: control which tool results are scanned, and fail open when Lakera errors `llm translation` `domain:guardrails` `priority:p3` `lift:medium`
- [#62877](https://github.com/BerriAI/litellm/issues/62877) [Bug]: Auth registry load lock wait has no timeout even after the registry scan got a DB deadline `priority:p2` `lift:small` `domain:auth`
- [#62879](https://github.com/BerriAI/litellm/issues/62879) [Bug]: Router fallback log lines have no session_id/trace_id when `request_correlation_in_logs` is on `priority:p2` `lift:small` `domain:observability`
- [#62878](https://github.com/BerriAI/litellm/issues/62878) [Bug]: Streaming /chat/completions returns an empty 200 with finish_reason "content_filter" instead of running content_policy_fallbacks `domain:routing` `priority:p2` `lift:medium`
- [#62880](https://github.com/BerriAI/litellm/issues/62880) [Bug]: Tag filtering (required and banned tags) is ignored on /v1/decisions and /v1/systemone `llm translation` `domain:routing` `priority:p2` `lift:small`
- [#62881](https://github.com/BerriAI/litellm/issues/62881) [Bug]: Chat-to-Responses bridge forwards Bedrock Converse-form `tool_choice` unchanged, so `bedrock/responses/*` GPT models return 400 `llm translation` `domain:llm-translation` `provider:bedrock` `priority:p2`
- [#62887](https://github.com/BerriAI/litellm/issues/62887) [Bug]: Sync streaming raises MidStreamFallbackError when the upstream drops the connection after finish_reason `llm translation` `domain:llm-translation` `priority:p2` `lift:medium`
- [#62893](https://github.com/BerriAI/litellm/issues/62893) [Feature]: Optional MCP runtime service that runs isolated MCP servers per user, on demand `enhancement` `priority:p3` `lift:large` `domain:mcp-gateway`
- [#62908](https://github.com/BerriAI/litellm/issues/62908) [Bug]: Helm renders release names like true as booleans in labels and selectors `priority:p2` `lift:medium` `domain:platform`
- [#62902](https://github.com/BerriAI/litellm/issues/62902) perf: accelerate cosine similarity, nearest-rank latency percentiles, and Gnani PCM16 audio resampling

#### 🔒 Closed Issues
- [#61880](https://github.com/BerriAI/litellm/issues/61880) [Bug]: prompt compression treats a tool_result as the user's request on /v1/messages, so it keeps the wrong context and can cut the real request
- [#60970](https://github.com/BerriAI/litellm/issues/60970) [Bug]: artifacts_enabled: false still lists the built-in artifacts MCP tools
- [#62802](https://github.com/BerriAI/litellm/issues/62802) Pin (or state tested versions of) the packages the loggers sentry, slack and supabase install at runtime
- [#62656](https://github.com/BerriAI/litellm/issues/62656) [Bug]: Responses bridge drops the function call when the model emits a message before it (azure/responses, openai/responses)
- [#62810](https://github.com/BerriAI/litellm/issues/62810) [Bug]: Chat completions send `temperature`, `top_p`, `top_k` and forced `tool_choice` together with thinking to Anthropic, even with `drop_params`
- [#62659](https://github.com/BerriAI/litellm/issues/62659) [Bug]: `timeout` is ignored on moderation requests
- [#62871](https://github.com/BerriAI/litellm/issues/62871) [Bug]: MCP tools/list per-server counts and outcomes are never written to spend_logs_metadata (wrong model_call_details key)
- [#62872](https://github.com/BerriAI/litellm/issues/62872) [Bug]: MCP tools/list (call_type `list_mcp_tools`) always fails cost calculation: "LLM Provider NOT provided. You passed model=MCP: list_tools"
- [#41467](https://github.com/BerriAI/litellm/issues/41467) Watsonx pass-through route bypasses virtual-key model allowlists: the request body's model_id is never resolved, so models[] scope is not checked while the relay uses the gateway's IAM token

### Unsloth (`unslothai/unsloth`)

**Stars:** 86,277 · **Open issues:** 1,184 · **Last push:** <1h ago

On January 1, 2027, Unsloth released version v0.1.945-beta, which includes over 350 improvements across the Creative Studio, enhancing models for images, video, and audio, with faster startup times and improved GPU performance for Qwen4. Among the notable merged pull requests, #29249 significantly boosts the speed of the NemoChonk-Nano-95B model on NVIDIA cards, while #29267 ensures compatibility with OpenAI's Python examples. Additionally, #29120 addresses memory management by preventing excessive PyTorch usage during model operations. A key new issue reported is #29149, concerning malfunctioning web search in the Unsloth Desktop application, despite tools being enabled.

#### 🚀 New Releases
- [v0.1.945-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.945-beta) Creative Studio Fixes + Faster Qwen4

#### ✅ Merged PRs
- [#29249](https://github.com/unslothai/unsloth/pull/29249) Studio: NemoChonk-Nano-95B (UD-IQ2_XXS) on 16 GB NVIDIA cards writes 1.2x to 1.5x faster with two chats, and one chat gets 291,072 instead of 37,120 tokens
- [#29275](https://github.com/unslothai/unsloth/pull/29275) Studio Video: a Wan LoRA made for another model size is refused before the download, and the loaded model stays
- [#29111](https://github.com/unslothai/unsloth/pull/29111) Studio: an open but idle Unsloth asks and wakes less, and a double click on update buttons acts once
- [#29307](https://github.com/unslothai/unsloth/pull/29307) GRPO on a vision model trains when TRL loads the processor itself
- [#29293](https://github.com/unslothai/unsloth/pull/29293) Studio: subtitles made in Translate keep the clock of the video, and a short word after a long silence gets its own line
- [#29308](https://github.com/unslothai/unsloth/pull/29308) Studio: a Mac no longer starts with a few hundred tokens of context when the model just fits
- [#29282](https://github.com/unslothai/unsloth/pull/29282) Several GPUs in float32: a model that only fits split is no longer loaded whole on every card
- [#29324](https://github.com/unslothai/unsloth/pull/29324) Docker images only install packages that have been public for three days
- [#29309](https://github.com/unslothai/unsloth/pull/29309) Resuming with the same trainer frees the old AdamW and Muon state before the first step
- [#29329](https://github.com/unslothai/unsloth/pull/29329) Studio: install triton_kernels from a fixed commit, not a branch
- [#29295](https://github.com/unslothai/unsloth/pull/29295) Studio on Windows: Qwen4 reads long prompts 2.4x to 3.0x as fast on 12 GB RTX 50 cards
- [#29267](https://github.com/unslothai/unsloth/pull/29267) Studio API: OpenAI's own Python examples for images and transcription work without changes
- [#29120](https://github.com/unslothai/unsloth/pull/29120) Studio: opening Train or Export no longer keeps 500 to 700 MB of PyTorch in the server
- [#29119](https://github.com/unslothai/unsloth/pull/29119) Studio: outline sliders, a large Library, Archived images and the font menu do less work
- [#29290](https://github.com/unslothai/unsloth/pull/29290) Studio on Radeon: the first image load after a start no longer fails with "partially initialized module 'torch._dynamo'"
- [#29262](https://github.com/unslothai/unsloth/pull/29262) Studio: switching by request finds the encoder and VAE in a second download folder, and the audio list leaves online-only files alone
- [#29310](https://github.com/unslothai/unsloth/pull/29310) Compare in Chat: one side no longer stops with "Loading comparison history"
- [#29303](https://github.com/unslothai/unsloth/pull/29303) torchao FP8 and INT8 exports: DeepSeek-V4.1, and computers without a card
- [#29255](https://github.com/unslothai/unsloth/pull/29255) Studio Images: a model that the free RAM of this PC cannot load is refused before its download, not after it
- [#29302](https://github.com/unslothai/unsloth/pull/29302) Studio: a note says why pictures are slow when the graphics card has no room to read them
- [#29256](https://github.com/unslothai/unsloth/pull/29256) Studio on Windows: Inkling 2 writes 1.23x as fast on 24 GB RTX 50 cards, with the same context
- [#29299](https://github.com/unslothai/unsloth/pull/29299) Tests: the document upload browser cases wait until the page is mounted
- [#29294](https://github.com/unslothai/unsloth/pull/29294) Tests: the Transcribe progress test uses a recording that is not silent
- [#29306](https://github.com/unslothai/unsloth/pull/29306) Studio: repair the export cancel tests on main
- [#29242](https://github.com/unslothai/unsloth/pull/29242) Expert parallel GRPO: a step takes 12% less time, each GPU keeps the experts it gathered
- [#29301](https://github.com/unslothai/unsloth/pull/29301) Studio: Remove takes the saved prompt you clicked, and Save no longer replaces a preset from another window
- [#29263](https://github.com/unslothai/unsloth/pull/29263) Exports keep weights that were trained without a LoRA
- [#29289](https://github.com/unslothai/unsloth/pull/29289) DeepSeek-V4.1: a model saved on Transformers 5 loads on older versions too
- [#29280](https://github.com/unslothai/unsloth/pull/29280) Mixture-of-experts pipelines: models with more layers compile from fewer steps
- [#29297](https://github.com/unslothai/unsloth/pull/29297) Studio Images: a white logo without a background stays visible when it is saved as JPEG
- [#29259](https://github.com/unslothai/unsloth/pull/29259) Resume: rank files of an older run in the same checkpoint folder are not used
- [#29286](https://github.com/unslothai/unsloth/pull/29286) Studio: fine-tuning on plain prompt / completion text no longer stops before the first step
- [#29291](https://github.com/unslothai/unsloth/pull/29291) Studio: a Preference or GRPO run keeps its method and learning rate when you pick the model second
- [#29254](https://github.com/unslothai/unsloth/pull/29254) GRPO from a GGUF with offload_layers: the first step no longer compiles each kind of layer twice
- [#29279](https://github.com/unslothai/unsloth/pull/29279) Studio Images: an edit that the prompt upsampler cannot help on this card says so before the 6.9 GB download
- [#29278](https://github.com/unslothai/unsloth/pull/29278) Mixed GGUF expert stacks: write answers up to a third faster by reading each half in place
- [#29281](https://github.com/unslothai/unsloth/pull/29281) Studio Images: Vary on a picture makes one variation, not as many as the number of images in the form
- [#29287](https://github.com/unslothai/unsloth/pull/29287) Studio cross tests: run the async checkpoint file, not a test that is gone
- [#29194](https://github.com/unslothai/unsloth/pull/29194) Pipeline parallel: short rows train about a third faster, the stages replay CUDA graphs
- [#29274](https://github.com/unslothai/unsloth/pull/29274) Tests: the loaded models check starts on an empty page and clicks a stale row at once
- [#29276](https://github.com/unslothai/unsloth/pull/29276) Studio on Linux: Qwen4 UD-Q4_K_XL writes 4% faster and reads 8K prompts 10% faster on an RTX 4090
- [#29271](https://github.com/unslothai/unsloth/pull/29271) offload_layers: on a slow PCIe link, steps that only fit as several batches run layer by layer
- [#29266](https://github.com/unslothai/unsloth/pull/29266) Tests: the GRPO protected token guard gives its trainers a processing_class
- [#29273](https://github.com/unslothai/unsloth/pull/29273) Studio Images: the size you chose stays when you load another model
- [#29270](https://github.com/unslothai/unsloth/pull/29270) Studio: half an emoji no longer loses a reply or blocks a chat
- [#29165](https://github.com/unslothai/unsloth/pull/29165) Studio on Windows: a picture model that RAM plus page file cannot hold is refused with the numbers, instead of ending the server
- [#29230](https://github.com/unslothai/unsloth/pull/29230) Streamed vision datasets: training and evaluation no longer stop with a tensor size error
- [#29226](https://github.com/unslothai/unsloth/pull/29226) GRPO and RLOO over several graphics cards: a reward model given by name loads only on the cards that use its scores
- [#29251](https://github.com/unslothai/unsloth/pull/29251) A 16-bit save of a full finetune names its real dtype in config.json
- [#29264](https://github.com/unslothai/unsloth/pull/29264) FP8 and NVFP4 experts: a full save writes the state dict it is given
- [#29258](https://github.com/unslothai/unsloth/pull/29258) Studio: CSM trains on a dataset whose column named source is not the speaker
- [#29228](https://github.com/unslothai/unsloth/pull/29228) Studio: Compare in Chat shows the untrained model again for a trained GGUF
- [#29268](https://github.com/unslothai/unsloth/pull/29268) Automatic Lemonade and FastFlowLM updates wait three days, so a hacked release can be noticed
- [#29261](https://github.com/unslothai/unsloth/pull/29261) Studio: a small image engine package for NVIDIA cards that uses llama.cpp's files
- [#29206](https://github.com/unslothai/unsloth/pull/29206) Studio Images: the first download is sized for the drive it goes to, and a small disk no longer gets the larger build
- [#29257](https://github.com/unslothai/unsloth/pull/29257) Studio: checkpoints of a QLoRA run open on the 4-bit base they were trained on
- [#29167](https://github.com/unslothai/unsloth/pull/29167) Qwen3.5 and Qwen4 GRPO: the first step no longer times every variant of the shared prompt kernels
- [#29183](https://github.com/unslothai/unsloth/pull/29183) Studio: a fine-tuned model in a folder named like the original draws with its own weights
- [#29217](https://github.com/unslothai/unsloth/pull/29217) Studio on Windows: the download window names what is really fetched
- [#29180](https://github.com/unslothai/unsloth/pull/29180) offload_layers = "auto": more layers go to RAM where that lets micro-batches run as one batch
- [#29248](https://github.com/unslothai/unsloth/pull/29248) GRPO of 4-bit MoE models: no RAM copies of experts that no step can use
- [#29192](https://github.com/unslothai/unsloth/pull/29192) Studio: NemoChonk writes 1.08x faster on an Apple M5, its drafter only guesses when it is sure
- [#29191](https://github.com/unslothai/unsloth/pull/29191) Studio: refuse a LoRA of another FLUX generation without PyTorch
- [#29225](https://github.com/unslothai/unsloth/pull/29225) Fix two tests that fail on main: the Reload model label and the plan revert
- [#29227](https://github.com/unslothai/unsloth/pull/29227) Studio Video: the clips left of an order go on at their own seeds, and Reuse last seed is the newest clip's
- [#29188](https://github.com/unslothai/unsloth/pull/29188) Studio Images: an edit near the edge of a cut-out shows no white or black bar beside it
- [#29231](https://github.com/unslothai/unsloth/pull/29231) Studio: Gemma-4-26B writes 1.18x as fast on 16 GB RTX 40 and 50 cards, with more context
- [#29209](https://github.com/unslothai/unsloth/pull/29209) Studio: Free up space and Delete name what the disk gets back when models share a file
- [#29224](https://github.com/unslothai/unsloth/pull/29224) Studio on Linux: Qwen4 UD-Q4_K_XL gets 131,072 tokens of context on 16 GB RTX 50 cards, twice as many
- [#29196](https://github.com/unslothai/unsloth/pull/29196) Studio: Transcribe keeps the clock of a video, and silence gives no words
- [#29136](https://github.com/unslothai/unsloth/pull/29136) Context parallel: MoE layouts tested without compiled layers run instead of stopping
- [#29222](https://github.com/unslothai/unsloth/pull/29222) Tests: two Metal sidecar tests pass on virtual Macs too
- [#29175](https://github.com/unslothai/unsloth/pull/29175) Studio on Intel Arc: MiniMax-H3 is offered only in the form that runs, and too little RAM is said before the download
- [#29221](https://github.com/unslothai/unsloth/pull/29221) Studio: a download that fits is not refused when another model already has its files
- [#29162](https://github.com/unslothai/unsloth/pull/29162) Studio: the first pictures of a newly compiled model are faster on a PC with 16 GB of RAM (compile helpers give their RAM back)
- [#29195](https://github.com/unslothai/unsloth/pull/29195) Studio: Free up space finds the text encoder and VAEs that a deleted video model leaves behind
- [#29200](https://github.com/unslothai/unsloth/pull/29200) DeepSeek-V4.1: a model with MXFP4 experts loads again with the same weights after every kind of save
- [#29208](https://github.com/unslothai/unsloth/pull/29208) AutoModel and load_adapter keep the vision and audio updates of a LoRA saved with a newer Transformers
- [#29202](https://github.com/unslothai/unsloth/pull/29202) Start Backend CI for every learning recipe its tests read
- [#29201](https://github.com/unslothai/unsloth/pull/29201) Studio: vision chats with pictures by index keep their tool calls
- [#29153](https://github.com/unslothai/unsloth/pull/29153) Studio: SDXL-Lightning draws pictures instead of noise, and fast SDXL models start at full noise
- [#29187](https://github.com/unslothai/unsloth/pull/29187) Tensor parallel: GRPO steps about 20% faster, frozen weights are gathered once
- [#29158](https://github.com/unslothai/unsloth/pull/29158) Video: LTX-2 downloads 1 GB less, and downloaded models are found by name and without a network
- [#29156](https://github.com/unslothai/unsloth/pull/29156) Studio Images: INT8 models draw at 1024x1024 on GTX 16 cards
- [#29207](https://github.com/unslothai/unsloth/pull/29207) FastDecisionModel: keep the probabilities of decisions read from Arrow columns
- [#29205](https://github.com/unslothai/unsloth/pull/29205) dataloader_num_workers works on Windows: the padding-free collator can be sent to a spawned worker
- [#29193](https://github.com/unslothai/unsloth/pull/29193) QAT on several GPUs: DDP no longer sends the expert weights at every step
- [#29197](https://github.com/unslothai/unsloth/pull/29197) Studio on Windows: the note about a full Radeon card says to load the model again, with a button when Studio sees it is needed
- [#29143](https://github.com/unslothai/unsloth/pull/29143) Studio: SDXL Turbo no longer fails on GTX 16 cards, and Z-Image-Turbo draws about 4 times as fast there
- [#29179](https://github.com/unslothai/unsloth/pull/29179) load_in_fp8 keeps the trained head of a classifier or reward model
- [#29199](https://github.com/unslothai/unsloth/pull/29199) Studio: Muse Glimmer reads large pictures with full detail again while its picture encoder waits in RAM
- [#29173](https://github.com/unslothai/unsloth/pull/29173) Studio: Train finds the pictures of a Data Recipes run
- [#29094](https://github.com/unslothai/unsloth/pull/29094) Studio: the same seed gives the same picture after a restart when two INT8 kernels tie
- [#29181](https://github.com/unslothai/unsloth/pull/29181) GRPO with TRL 0.20 to 0.23: a prompt over the length limit is shortened for vLLM too
- [#29116](https://github.com/unslothai/unsloth/pull/29116) Mixture-of-experts models: every trainer runs compiled layers under pipeline parallel
- [#29142](https://github.com/unslothai/unsloth/pull/29142) A vision LoRA keeps its updates when another Transformers version opens it
- [#29139](https://github.com/unslothai/unsloth/pull/29139) Studio on Linux: Qwen4 UD-Q4_K_XL writes 12% faster on 16 GB RTX 50 cards
- [#29184](https://github.com/unslothai/unsloth/pull/29184) Studio on Windows: a file that a downloaded model already has is not downloaded again
- [#29185](https://github.com/unslothai/unsloth/pull/29185) Studio on a Mac: Resume after Stop and Save keeps the best model
- [#29178](https://github.com/unslothai/unsloth/pull/29178) Merging a LoRA on 16-bit MoE experts needs far less memory
- [#29130](https://github.com/unslothai/unsloth/pull/29130) Layers split by a graph break compile once, not once per batch size and length
- [#29170](https://github.com/unslothai/unsloth/pull/29170) Studio: a chat saved before a picture or an Eject is not written to the disk again when little was added
- [#29177](https://github.com/unslothai/unsloth/pull/29177) Studio: text chats between picture chats train too (LLaVA data)
- [#29166](https://github.com/unslothai/unsloth/pull/29166) Studio: NemoChonk writes about 17% faster on the Radeon AI PRO R9700 (ROCm)
- [#29189](https://github.com/unslothai/unsloth/pull/29189) Studio decision training: only the pictures of the chosen rows are opened
- [#29140](https://github.com/unslothai/unsloth/pull/29140) Knowledge distillation runs the student's frozen base once per loss, not twice
- [#29171](https://github.com/unslothai/unsloth/pull/29171) Qwen4 with layers in RAM: the first training step is 8 to 50 seconds shorter
- [#29134](https://github.com/unslothai/unsloth/pull/29134) Training under two parallel layouts at once keeps layer outputs where memory allows
- [#29161](https://github.com/unslothai/unsloth/pull/29161) Studio tests: a PC with a newer NVIDIA card beside an old one has the CUDA build of llama.cpp
- [#29174](https://github.com/unslothai/unsloth/pull/29174) Studio: NemoChonk's context fits on RTX Spark, Strix Halo and other PCs whose GPU uses the computer's RAM
- [#29150](https://github.com/unslothai/unsloth/pull/29150) Stopping a training frees its GPU memory, and the next one is as fast as before
- [#29148](https://github.com/unslothai/unsloth/pull/29148) DeepSeek-V4.1: training no longer stops at the first step when torch.compile is on
- [#29155](https://github.com/unslothai/unsloth/pull/29155) FP8 mixture-of-experts models need about half the memory again with new Transformers
- [#29176](https://github.com/unslothai/unsloth/pull/29176) Tests: a loaded model does not reach the next test, and two tests follow what Unsloth does
- [#29159](https://github.com/unslothai/unsloth/pull/29159) Studio: Qwen4 Q4 reads long prompts about 4x faster on Linux PCs with 16 GB of RAM or less and a Tesla T4
- [#29105](https://github.com/unslothai/unsloth/pull/29105) Studio: a running reply is written to the disk once a second instead of up to 60 times
- [#29169](https://github.com/unslothai/unsloth/pull/29169) offload_layers: less host RAM after a joined batch runs out of GPU memory
- [#29137](https://github.com/unslothai/unsloth/pull/29137) load_in_fp8 with num_labels works again for checkpoints without lm_head on Transformers 4
- [#29151](https://github.com/unslothai/unsloth/pull/29151) Studio: with an Intel GPU, a chat model and an image model stay loaded together when they fit
- [#29078](https://github.com/unslothai/unsloth/pull/29078) Pipeline parallel: no second round of compiling when rows have nearly the same length
- [#29147](https://github.com/unslothai/unsloth/pull/29147) Default packing: chats dropped for a cut-off answer no longer shorten the accumulation
- [#29164](https://github.com/unslothai/unsloth/pull/29164) Tests: the drafter memory peak on macOS counts the smallest of three loads
- [#29124](https://github.com/unslothai/unsloth/pull/29124) Studio: a Data Recipes dataset trains on the answer it wrote, not on its grade
- [#29145](https://github.com/unslothai/unsloth/pull/29145) Studio without PyTorch on Ryzen chips: each picture of a batch appears as soon as it is done, and Stop keeps the finished ones
- [#29154](https://github.com/unslothai/unsloth/pull/29154) Tests: the MLX tests that load a real model use the installed unsloth-zoo
- [#29128](https://github.com/unslothai/unsloth/pull/29128) Studio tests: late failures on macOS and when the tests run in another order
- [#29053](https://github.com/unslothai/unsloth/pull/29053) Studio: Inpaint and Extend keep the rest of the picture, its size and its small lettering
- [#29083](https://github.com/unslothai/unsloth/pull/29083) Studio: a picture or video model is loaded from the folder it was downloaded to
- [#29123](https://github.com/unslothai/unsloth/pull/29123) Trained MoE routers of Transformers 4 LoRAs load on Transformers 5
- [#29132](https://github.com/unslothai/unsloth/pull/29132) Studio: a chat that the model reads again in under 20 seconds is no longer saved to the disk
- [#29106](https://github.com/unslothai/unsloth/pull/29106) GRPO on 12 GB cards: the first round no longer runs out of memory beside the expert cache
- [#29121](https://github.com/unslothai/unsloth/pull/29121) Expert parallel: GRPO generates about five times faster where all experts fit on each GPU
- [#29062](https://github.com/unslothai/unsloth/pull/29062) Studio on Macs and small Ryzen PCs: every GGUF that is offered has the size limit of its load
- [#29081](https://github.com/unslothai/unsloth/pull/29081) Studio Video: settings of a clip made with another program: the right prompt, and a note on what does not come over
- [#29034](https://github.com/unslothai/unsloth/pull/29034) Studio: Claude Code compactions no longer fail when a local model calls a tool
- [#29141](https://github.com/unslothai/unsloth/pull/29141) Studio: Qwen4 writes faster on Windows when a desktop uses part of a 32 GB RTX 50 card
- [#29131](https://github.com/unslothai/unsloth/pull/29131) Studio on a Mac: one epoch is one pass over the chats that are left to train
- [#29138](https://github.com/unslothai/unsloth/pull/29138) Without a GPU: MoE LoRAs with a pattern as target_modules work with PEFT 0.19
- [#29074](https://github.com/unslothai/unsloth/pull/29074) Video: Cosmos3 downloads leave out the 1 GB vision encoder that no clip uses
- [#29133](https://github.com/unslothai/unsloth/pull/29133) Studio: a starter card orders the same file that the model list recommends, also on a card that only Vulkan can use
- [#29113](https://github.com/unslothai/unsloth/pull/29113) Studio: on Windows with two NVIDIA cards, typing Auto's own context keeps Auto's launch
- [#29032](https://github.com/unslothai/unsloth/pull/29032) Versioning
- [#29100](https://github.com/unslothai/unsloth/pull/29100) Studio on a Mac: the Return that confirms a Chinese or Japanese word no longer starts a picture or clip
- [#29112](https://github.com/unslothai/unsloth/pull/29112) Tests: installer messages at 80 columns, closing a PowerPoint file, and a frame that never comes
- [#29135](https://github.com/unslothai/unsloth/pull/29135) Tests: Resume reads a run without its step history, and the HTML frame has a class component
- [#29125](https://github.com/unslothai/unsloth/pull/29125) Studio: Deploy to Create starts a new picture instead of redrawing the photo of the last tool
- [#29104](https://github.com/unslothai/unsloth/pull/29104) Sentence models reopen at the length they were trained with
- [#29102](https://github.com/unslothai/unsloth/pull/29102) FSDP2 and tensor parallel: the 8-bit optimizer updates all weights in one GPU launch
- [#29103](https://github.com/unslothai/unsloth/pull/29103) Studio: the Audio search field no longer covers All tools in a small window
- [#29127](https://github.com/unslothai/unsloth/pull/29127) Studio: closing an untouched Images or Video window no longer undoes the settings of another one
- [#29090](https://github.com/unslothai/unsloth/pull/29090) Studio Train: captions edited by hand are not overwritten without a question
- [#29114](https://github.com/unslothai/unsloth/pull/29114) Studio tests: three files pass on Windows
- [#29093](https://github.com/unslothai/unsloth/pull/29093) Studio without PyTorch: an order of several pictures is drawn on two equal NVIDIA cards
- [#29108](https://github.com/unslothai/unsloth/pull/29108) Studio: Muse Glimmer writes with its drafter on a 24 GB RTX 40 when a desktop uses part of the card
- [#28739](https://github.com/unslothai/unsloth/pull/28739) Studio: with an NVIDIA driver older than 550 and no CUDA PyTorch, pictures are made on the graphics card through Vulkan
- [#29107](https://github.com/unslothai/unsloth/pull/29107) Studio: a hidden Audio page rests during playback, and opening a long clip no longer blocks the page
- [#29069](https://github.com/unslothai/unsloth/pull/29069) NemoChonk: a merged copy in a subfolder loads its trained experts
- [#29087](https://github.com/unslothai/unsloth/pull/29087) 4-bit LoRA training is 8% faster on an RTX 5060 Ti and 5% to 6% faster on RTX 30 and 40 cards
- [#29088](https://github.com/unslothai/unsloth/pull/29088) Studio: a hidden editor preview, a busy canvas console and pages that change their title cost less
- [#29041](https://github.com/unslothai/unsloth/pull/29041) Studio Images: a request whose pictures would be ignored is refused instead of drawn without them
- [#29039](https://github.com/unslothai/unsloth/pull/29039) Studio Images: on PCs with 16 GB of RAM, MiniMax-H3-Image offers the build that runs, not a 50 GB download that is then refused
- [#29101](https://github.com/unslothai/unsloth/pull/29101) Studio: exporting only the LoRA of an audio model no longer loads the base model
- [#29095](https://github.com/unslothai/unsloth/pull/29095) Studio on AMD Windows: Smart App Control no longer blocks the library that pictures need
- [#29097](https://github.com/unslothai/unsloth/pull/29097) Studio: audio runs hold clips out for evaluation when there is no separate evaluation split
- [#29099](https://github.com/unslothai/unsloth/pull/29099) Studio tests: the streaming budget of escaped math counts CPU time, not what else the machine does
- [#29089](https://github.com/unslothai/unsloth/pull/29089) Tensor parallel: GRPO on mixture-of-experts models generates with CUDA graphs again
- [#29036](https://github.com/unslothai/unsloth/pull/29036) Studio: opening a model list no longer downloads the files that OneDrive or iCloud keeps only online
- [#29072](https://github.com/unslothai/unsloth/pull/29072) LoRA folders opened with AutoModel keep DoRA magnitudes and trained layers
- [#29027](https://github.com/unslothai/unsloth/pull/29027) Studio: Restore of an extended picture brings back its sides and percentage
- [#29096](https://github.com/unslothai/unsloth/pull/29096) Studio: Inkling 2 replies stay fast beside idle chats on Windows when a desktop uses part of an RTX 50 card
- [#29085](https://github.com/unslothai/unsloth/pull/29085) A GGUF split into several files loads all of them, also when the first one holds no weights
- [#29064](https://github.com/unslothai/unsloth/pull/29064) Studio chat: a long agent reply does less work for each new piece of text
- [#29080](https://github.com/unslothai/unsloth/pull/29080) Radeon RX 7000, RX 9000 and Ryzen AI: SwiGLU and GEGLU kernels round their bf16 products
- [#29092](https://github.com/unslothai/unsloth/pull/29092) Studio: chat exports for fine-tuning and CSV no longer contain raw source marks
- [#29075](https://github.com/unslothai/unsloth/pull/29075) Refuse a LoRA GGUF that holds none of the trained layers
- [#29054](https://github.com/unslothai/unsloth/pull/29054) Merged and GGUF exports work under expert parallel
- [#29091](https://github.com/unslothai/unsloth/pull/29091) Studio Images: a white logo stays visible to the model in the picture viewer's edits
- [#29065](https://github.com/unslothai/unsloth/pull/29065) Expert LoRA tests say what an older PEFT or Transformers lacks instead of failing
- [#29079](https://github.com/unslothai/unsloth/pull/29079) Studio: Train and Data Recipes stay fast on long runs, and more than 200 run cards keep updating
- [#29084](https://github.com/unslothai/unsloth/pull/29084) Studio: NemoChonk-Nano-95B (UD-IQ2_XXS) writes 1.09x faster on an RTX 4090
- [#29086](https://github.com/unslothai/unsloth/pull/29086) Tests: the pipeline driver tests build a real driver, and the tokenizer repair tests run where unsloth_zoo is installed
- [#29058](https://github.com/unslothai/unsloth/pull/29058) Browser checks: the MTP download page no longer times out on a slow machine
- [#29059](https://github.com/unslothai/unsloth/pull/29059) GRPO with tools under tensor parallel trains on one conversation
- [#29055](https://github.com/unslothai/unsloth/pull/29055) Studio Images: the page rests while the queue rests, and typing during a run leaves the picture strip alone
- [#29066](https://github.com/unslothai/unsloth/pull/29066) Backend tests: six video test files load again, and a lint for names a test file no longer has
- [#29071](https://github.com/unslothai/unsloth/pull/29071) Studio: suggested datasets train with Auto, and an empty question no longer becomes a caption request
- [#29063](https://github.com/unslothai/unsloth/pull/29063) CI: run the studiobench parity check when the custom connection code changes
- [#29052](https://github.com/unslothai/unsloth/pull/29052) Dictation on Windows ARM64 uses the graphics card without PyTorch
- [#29006](https://github.com/unslothai/unsloth/pull/29006) DeepSeek-V4.1 GGUF training does less work on the card
- [#29056](https://github.com/unslothai/unsloth/pull/29056) Studio: remove the coding traces module that nothing calls
- [#29076](https://github.com/unslothai/unsloth/pull/29076) HNSW search: a network fault is tried again after minutes, not after a week
- [#29070](https://github.com/unslothai/unsloth/pull/29070) Installer: one network fault no longer leaves out the prebuilt INT8 kernels
- [#29012](https://github.com/unslothai/unsloth/pull/29012) Studio: FLUX.3 klein uses its ready INT8 file on 8 and 12 GB Radeon RX 9000 cards
- [#29023](https://github.com/unslothai/unsloth/pull/29023) Studio: FLUX.1 GGUFs on GTX 10 / 16, RTX 20 and T4 cards leave about 3 GB more RAM free on a PC with 16 GB, and draw sooner
- [#29048](https://github.com/unslothai/unsloth/pull/29048) Remove 16 old probe and benchmark scripts that nothing uses
- [#29047](https://github.com/unslothai/unsloth/pull/29047) Security audit: re-pin reviewed unsloth-zoo 2026.12.16 sites in the package scan baseline
- [#29030](https://github.com/unslothai/unsloth/pull/29030) Mixture-of-experts models: pipeline parallel together with replicas or expert parallel, and KTO and ORPO on two stages
- [#29043](https://github.com/unslothai/unsloth/pull/29043) Studio Images: an imported picture keeps its prompt, also from edit, ControlNet and inpaint workflows
- [#29017](https://github.com/unslothai/unsloth/pull/29017) offload_layers: accumulated micro-batches run as one batch where the memory allows it
- [#28580](https://github.com/unslothai/unsloth/pull/28580) Studio: keep the end of a finished tool run when the next message compacts the chat
- [#29042](https://github.com/unslothai/unsloth/pull/29042) MoE LoRAs trained with Transformers 4 keep their expert updates on Transformers 5
- [#29029](https://github.com/unslothai/unsloth/pull/29029) NemoChonk trains under tensor parallel
- [#29049](https://github.com/unslothai/unsloth/pull/29049) Studio: Qwen4 prompts stay fast on Windows when a desktop uses part of an RTX 50 card
- [#29057](https://github.com/unslothai/unsloth/pull/29057) Qwen3.5, 3.6 and 3.8 repos with Qwen2's split regex tokenize Thai, Hindi and Arabic as the original model
- [#29051](https://github.com/unslothai/unsloth/pull/29051) Backend tests: video loads no longer depend on the RAM of the machine they run on
- [#23623](https://github.com/unslothai/unsloth/pull/23623) Studio: scheduled tasks save screenshots and viewed pictures as pictures, not as text
- [#29025](https://github.com/unslothai/unsloth/pull/29025) NemoChonk: DPO and KTO can copy the model for their reference, and the CPU refuses full finetuning by the model's config
- [#29033](https://github.com/unslothai/unsloth/pull/29033) Tests: video load tests no longer depend on the RAM of the machine
- [#29031](https://github.com/unslothai/unsloth/pull/29031) DPO and GRPO train DeepSeek V4.1 over pipeline stages
- [#28963](https://github.com/unslothai/unsloth/pull/28963) Studio: recognise the engine behind a Custom connection and its reasoning levels
- [#29044](https://github.com/unslothai/unsloth/pull/29044) Studio MCP: the maker's id, a GGUF or an FP8 repository of an image or video model loads without a kind
- [#28622](https://github.com/unslothai/unsloth/pull/28622) Studio: stop a connected model with Browser on from answering one message several times
- [#28986](https://github.com/unslothai/unsloth/pull/28986) Studio: idle auto-unload works without "Switch model by request"
- [#29037](https://github.com/unslothai/unsloth/pull/29037) Studio: Start Training and Export Model stay readable while the mouse is over them
- [#29038](https://github.com/unslothai/unsloth/pull/29038) Studio: NemoChonk-Nano-95B writes about twice and reads prompts three times as fast on 12 GB cards
- [#29035](https://github.com/unslothai/unsloth/pull/29035) Studio: a large presentation no longer freezes the page while it is read
- [#28999](https://github.com/unslothai/unsloth/pull/28999) Studio: audio models load on an AMD card when a smaller NVIDIA card is also in the PC
- [#29020](https://github.com/unslothai/unsloth/pull/29020) Studio: tool calling datasets list each tool once, and Qwen3 Instruct no longer learns an empty think block
- [#29013](https://github.com/unslothai/unsloth/pull/29013) Mixture-of-experts models with an int8 base train under context parallel
- [#28996](https://github.com/unslothai/unsloth/pull/28996) Studio: accept a custom Hub endpoint's token when it does not start with hf_
- [#29040](https://github.com/unslothai/unsloth/pull/29040) Installers: pin unsloth>=2026.12.19 and unsloth-zoo>=2026.12.16
- [#29024](https://github.com/unslothai/unsloth/pull/29024) Chat title tests: run the title code instead of comparing its text
- [#28987](https://github.com/unslothai/unsloth/pull/28987) Studio: steps and guidance follow the model that was loaded, not the name of its file or folder
- [#28826](https://github.com/unslothai/unsloth/pull/28826) Studio: crossed-out text stays crossed out when pasted
- [#29028](https://github.com/unslothai/unsloth/pull/29028) Studio: a reranker is refused at Start instead of losing its scoring head as an embedding model
- [#29026](https://github.com/unslothai/unsloth/pull/29026) Tests: a very long test value no longer hangs the Windows run
- [#29019](https://github.com/unslothai/unsloth/pull/29019) Small FP8 models train slightly faster when layers are not compiled
- [#29021](https://github.com/unslothai/unsloth/pull/29021) Studio Images: after a restart, Default means the model that Generate loads again
- [#28974](https://github.com/unslothai/unsloth/pull/28974) Studio on Windows: picture models no longer run out of RAM plus page file because of what they keep on the card
- [#28902](https://github.com/unslothai/unsloth/pull/28902) Studio: let assistants add alternate greetings and identify the opening message
- [#29011](https://github.com/unslothai/unsloth/pull/29011) Find in page tests: do not depend on the speed of the machine
- [#29018](https://github.com/unslothai/unsloth/pull/29018) Unsloth Studio: AMD NPU runs Lemonade 2026.52.0, with its 42 Ryzen AI 1.9 models
- [#28832](https://github.com/unslothai/unsloth/pull/28832) Studio: formulas pasted from Wikipedia stay intact
- [#29022](https://github.com/unslothai/unsloth/pull/29022) Studio: an empty negative prompt over the video API and MCP means none
- [#28988](https://github.com/unslothai/unsloth/pull/28988) Studio: Qwen4 no longer drops to 65,536 tokens on 24 and 32 GB cards that have a little more free memory
- [#29014](https://github.com/unslothai/unsloth/pull/29014) Studio without a GPU: exporting the LoRA of a vision run keeps its image settings
- [#28806](https://github.com/unslothai/unsloth/pull/28806) Studio: Rewind works on the right files after restoring a backup elsewhere
- [#28994](https://github.com/unslothai/unsloth/pull/28994) Make the MiniMax-H3 video tests independent of the Mac they run on
- [#28977](https://github.com/unslothai/unsloth/pull/28977) LoRA GGUF export: say when vision layers are left out, and write the LoRA of Mistral 3 instead of its base model
- [#29005](https://github.com/unslothai/unsloth/pull/29005) Studio: apps can read which sizes and lengths a video model takes before they load it
- [#28948](https://github.com/unslothai/unsloth/pull/28948) Studio Images: unloading a model, Enhance or a restore no longer loses your work
- [#28812](https://github.com/unslothai/unsloth/pull/28812) Studio: turning on shared drafts keeps the attached files
- [#29015](https://github.com/unslothai/unsloth/pull/29015) Backup test on Windows: close the database before the restore
- [#29003](https://github.com/unslothai/unsloth/pull/29003) Stopping a training gives its RAM back, and the next train() starts clean
- [#28914](https://github.com/unslothai/unsloth/pull/28914) Studio: let Desktop add folders and dropped files on a server it did not start
- [#28992](https://github.com/unslothai/unsloth/pull/28992) CPU training on several processes: evaluate() before train() no longer splits the model
- [#29009](https://github.com/unslothai/unsloth/pull/29009) Studio: round top row hovers, even browser bars, and a menu on recent pages
- [#28827](https://github.com/unslothai/unsloth/pull/28827) Studio: the Up key brings back pasted questions
- [#28801](https://github.com/unslothai/unsloth/pull/28801) Studio: Run settings only offers what Azure, xAI, NVIDIA and Perplexity accept
- [#28968](https://github.com/unslothai/unsloth/pull/28968) Studio: send reasoning_content="" for DeepSeek tool-call turns that have none
- [#28889](https://github.com/unslothai/unsloth/pull/28889) Studio: Release the transcriber after Edit Words finishes
- [#28481](https://github.com/unslothai/unsloth/pull/28481) fix(studio): send a reply's last text before mlx-vlm clears its cache
- [#28818](https://github.com/unslothai/unsloth/pull/28818) Studio: Usage counts every prompt when a local model uses tools
- [#28810](https://github.com/unslothai/unsloth/pull/28810) Studio: Deep research still searches when an article full of links is pasted
- [#28829](https://github.com/unslothai/unsloth/pull/28829) Studio: sound and voice drafts survive a second tab
- [#28949](https://github.com/unslothai/unsloth/pull/28949) Studio Video: picking a model no longer stops a clip or drops your inputs
- [#28811](https://github.com/unslothai/unsloth/pull/28811) Studio: Deep research keeps the source after a result without a description
- [#28998](https://github.com/unslothai/unsloth/pull/28998) Studio on Radeon: picture and video kernels get the same protection as training on RX 7000 and Ryzen AI cards
- [#28989](https://github.com/unslothai/unsloth/pull/28989) A LoRA folder of an embedding model loads its weights with Transformers 5.0 to 5.5
- [#28809](https://github.com/unslothai/unsloth/pull/28809) Studio: backups include the pronunciation rules
- [#28825](https://github.com/unslothai/unsloth/pull/28825) Studio: reference pictures come along to the full image editor
- [#28790](https://github.com/unslothai/unsloth/pull/28790) Docker: a projects folder that would be lost with the container is refused
- [#28950](https://github.com/unslothai/unsloth/pull/28950) Studio Audio: long transcriptions finish on slow computers, and recordings and stories are kept
- [#28830](https://github.com/unslothai/unsloth/pull/28830) Studio: joining a silent clip before one with sound no longer hangs
- [#28804](https://github.com/unslothai/unsloth/pull/28804) Studio: formulas copied from web pages are pasted once
- [#28480](https://github.com/unslothai/unsloth/pull/28480) fix(studio): size an MLX drafter with the load's Fast Verify decision
- [#28828](https://github.com/unslothai/unsloth/pull/28828) Studio: a large video and the files after it come back with the draft
- [#28815](https://github.com/unslothai/unsloth/pull/28815) Studio: restoring an image edit brings back its pins
- [#29008](https://github.com/unslothai/unsloth/pull/29008) Tests: pp=2,cp=2 is a layout that trains, and two multi-GPU tests no longer fail by chance
- [#28792](https://github.com/unslothai/unsloth/pull/28792) Studio: follow-up questions about a video still include the video on connected servers
- [#28820](https://github.com/unslothai/unsloth/pull/28820) Studio: importing another install keeps project instructions that come from a file
- [#28817](https://github.com/unslothai/unsloth/pull/28817) Studio: a podcast line keeps its chosen speaker after an edit
- [#28814](https://github.com/unslothai/unsloth/pull/28814) Studio: a PDF quote with $19 no longer highlights $190
- [#28990](https://github.com/unslothai/unsloth/pull/28990) GRPO with context parallelism: the completions table lists each answer once
- [#28803](https://github.com/unslothai/unsloth/pull/28803) Studio: comments on selected text are still there after reopening a chat
- [#28807](https://github.com/unslothai/unsloth/pull/28807) Studio: Copy on a Python table copies the rows it shows
- [#28823](https://github.com/unslothai/unsloth/pull/28823) Studio: pinned chats stay pinned when importing another install
- [#28795](https://github.com/unslothai/unsloth/pull/28795) Studio: importing again brings over new files that replies cite
- [#29004](https://github.com/unslothai/unsloth/pull/29004) Menu check: wait for the focus before the next key
- [#28799](https://github.com/unslothai/unsloth/pull/28799) Studio: resetting preferences keeps saved dictations
- [#28819](https://github.com/unslothai/unsloth/pull/28819) Studio: Save copy in two windows keeps both presets
- [#28793](https://github.com/unslothai/unsloth/pull/28793) Studio: `unsloth start` uses the saved settings of a model picked from the menu
- [#28808](https://github.com/unslothai/unsloth/pull/28808) Studio: sample pictures selected in the Library are attached to the chat
- [#29002](https://github.com/unslothai/unsloth/pull/29002) Studio: an embedding model picked by its Hub name exports as the model it is
- [#28796](https://github.com/unslothai/unsloth/pull/28796) Studio: saving video settings with a start picture keeps the saved size
- [#28991](https://github.com/unslothai/unsloth/pull/28991) Studio: finished jobs in the Images queue no longer hold their uploaded pictures in RAM
- [#28850](https://github.com/unslothai/unsloth/pull/28850) Studio: list each favorite model and quant once in the model picker
- [#28798](https://github.com/unslothai/unsloth/pull/28798) Studio: editing a picture in the viewer uses the model's saved steps and guidance
- [#28833](https://github.com/unslothai/unsloth/pull/28833) Studio: Enter adds a new podcast speaker
- [#28797](https://github.com/unslothai/unsloth/pull/28797) Studio: dropping a joined video no longer replaces the prompt
- [#28630](https://github.com/unslothai/unsloth/pull/28630) Fix false success when Claude Desktop fails to launch on Windows
- [#28954](https://github.com/unslothai/unsloth/pull/28954) Ollama Modelfile: a reloaded LoRA keeps its custom chat format and system message
- [#28824](https://github.com/unslothai/unsloth/pull/28824) Studio: Undo brings back a word correction that another clip replaced
- [#28816](https://github.com/unslothai/unsloth/pull/28816) Studio: Speak reads the text that was there when it was pressed
- [#28995](https://github.com/unslothai/unsloth/pull/28995) Studio Create: a held Enter orders one picture, and an imported picture brings its LoRAs
- [#28821](https://github.com/unslothai/unsloth/pull/28821) Studio: Usage counts reading and indexing files
- [#28955](https://github.com/unslothai/unsloth/pull/28955) Studio: a clip queued from Chat, an app or the API is never drawn with another model than it was made for
- [#28791](https://github.com/unslothai/unsloth/pull/28791) Studio: the first chat after restoring a backup uses the model from the backup
- [#29000](https://github.com/unslothai/unsloth/pull/29000) Studio chat: the bar of a code block stays in view, and Expand keeps your place
- [#28508](https://github.com/unslothai/unsloth/pull/28508) Studio: set your own reasoning levels on a Custom connection
- [#28794](https://github.com/unslothai/unsloth/pull/28794) Studio: Deep research on OpenAI and Claude is no longer told to answer from memory
- [#28978](https://github.com/unslothai/unsloth/pull/28978) Label smoothing with a custom ignore_index is right for padded rows, compiled layers and Transformers 5.15+
- [#28800](https://github.com/unslothai/unsloth/pull/28800) Studio: the `unsloth start` health check notices when only a speech model is loaded
- [#28822](https://github.com/unslothai/unsloth/pull/28822) Studio: commented-out settings stay commented when a long file is split
- [#28993](https://github.com/unslothai/unsloth/pull/28993) Pipeline MoE tests expect the right thing on Transformers 5.5 and TRL below 1
- [#28805](https://github.com/unslothai/unsloth/pull/28805) Studio: corrections on selected text survive when a chat is shortened
- [#28980](https://github.com/unslothai/unsloth/pull/28980) Studio: chats with an assistant are named after what you asked
- [#28997](https://github.com/unslothai/unsloth/pull/28997) Studio: Qwen4 keeps its faster settings when a desktop or another program uses part of the graphics card
- [#28975](https://github.com/unslothai/unsloth/pull/28975) Multi-GPU: a run no longer hangs when one process could not load Unsloth's trainer
- [#28953](https://github.com/unslothai/unsloth/pull/28953) Embedding training on several GPUs draws new batches each epoch
- [#28956](https://github.com/unslothai/unsloth/pull/28956) Studio: Eject, Stop and Generate on one device no longer act on the model or picture of another device
- [#28202](https://github.com/unslothai/unsloth/pull/28202) GKD with Liger: teacher_model = "base" teaches again
- [#28759](https://github.com/unslothai/unsloth/pull/28759) Qwen3-ASR: the transcript is part of the training text
- [#28981](https://github.com/unslothai/unsloth/pull/28981) Studio: an embedding run exports as the model it is, and is no longer sent to Chat
- [#28985](https://github.com/unslothai/unsloth/pull/28985) Test for experts inside pipeline stages: a wider limit for Gemma 4's last two gradient norms
- [#28976](https://github.com/unslothai/unsloth/pull/28976) Backend CI: the tests for files larger than RAM can read the module they load
- [#28979](https://github.com/unslothai/unsloth/pull/28979) Studio: free memory of Intel graphics on shared RAM counts the page cache as free
- [#28983](https://github.com/unslothai/unsloth/pull/28983) Studio: Qwen4 gets up to 131,072 tokens on 12 GB NVIDIA cards instead of 32,768, at the same speed in short chats
- [#28982](https://github.com/unslothai/unsloth/pull/28982) Studio: an embedding CSV keeps its scored pairs when an unused column has empty cells
- [#28965](https://github.com/unslothai/unsloth/pull/28965) Composer status check waits until the page has measured the queued message
- [#28971](https://github.com/unslothai/unsloth/pull/28971) Studio: gpt-oss-20b on 12 GB cards and Qwen3.6-35B on 24 GB cards start with a longer context
- [#28935](https://github.com/unslothai/unsloth/pull/28935) Studio: the download window offers a GGUF for FLUX.2-dev, FLUX.2 klein base, the first two Qwen-Image-Edit models and LTX-2
- [#28973](https://github.com/unslothai/unsloth/pull/28973) Studio: Eval Steps 1 evaluates once at the end, not after every step
- [#28970](https://github.com/unslothai/unsloth/pull/28970) The Hub page offers Run for safetensors models on a computer without a GPU
- [#28969](https://github.com/unslothai/unsloth/pull/28969) Tests no longer fail because of the drive, the RAM, the packages or the missing GPU of the computer they run on
- [#28788](https://github.com/unslothai/unsloth/pull/28788) Studio: fix Ideogram 4.6 edits, out-of-memory errors and slow rendering
- [#28966](https://github.com/unslothai/unsloth/pull/28966) Studio: Qwen4 with 8-bit K/V reads long prompts about 1.25x as fast on a 32 GB Radeon, at the same context
- [#28964](https://github.com/unslothai/unsloth/pull/28964) Desktop on Windows: do not rewrite the login entry at every start
- [#28848](https://github.com/unslothai/unsloth/pull/28848) Studio: an Enable Fast Generation button in Create, and one click to the PyTorch window
- [#28962](https://github.com/unslothai/unsloth/pull/28962) Tests: two multi-GPU and expert tests no longer fail by chance
- [#28906](https://github.com/unslothai/unsloth/pull/28906) Studio: Krea 2 Turbo reads far less from the disk per step on 12 GB cards with 16 GB of RAM
- [#28943](https://github.com/unslothai/unsloth/pull/28943) Studio on Windows: planning a video download no longer takes card memory when other programs use the card

#### 🐛 New Issues
- [#29149](https://github.com/unslothai/unsloth/issues/29149) [Bug] Web search not working in Unsloth Desktop despite enabled tools - CLI workaround works `bug` 💬2
- [#28967](https://github.com/unslothai/unsloth/issues/28967) Studio: DeepSeek returns 400 when a replayed tool-call turn has no reasoning_content 💬2
- [#29060](https://github.com/unslothai/unsloth/issues/29060) [Feature] Increase the local dataset size limit!! `feature request`
- [#29016](https://github.com/unslothai/unsloth/issues/29016) [Bug] Lora selector needs specification despite being in path `bug` 💬1
- [#28972](https://github.com/unslothai/unsloth/issues/28972) [Bug] [Studio / audio.cpp] Mixed AMD + NVIDIA systems reject Vulkan `audio.cpp` loading `bug` 💬1
- [#28984](https://github.com/unslothai/unsloth/issues/28984) [Bug] When using a private huggingface server via HF_ENDPOINT, Unsloth unnecessarily requires the token to start with hf_ `bug` 💬1
- [#28958](https://github.com/unslothai/unsloth/issues/28958) [Bug] Model selector downloads wrong quant file, after manual download it is invisible `bug` 💬1
- [#29351](https://github.com/unslothai/unsloth/issues/29351) [Bug] 26B-A4B is treated as a 4B model, so MCP server instructions over ~1,200 characters are silently dropped `bug`
- [#29203](https://github.com/unslothai/unsloth/issues/29203) Studio's chat agent is unusable as an agent — orders are not carried to completion `bug`
- [#29304](https://github.com/unslothai/unsloth/issues/29304) [Bug] Vulkan works for text generation but not for image generation (stable-diffusion.cpp) `bug`
- [#29272](https://github.com/unslothai/unsloth/issues/29272) Inkling 2 on ROCm (gfx1151): one-token decode reads each shared K/V head three times, about 2x the attention time of Vulkan after a long prompt
- [#29265](https://github.com/unslothai/unsloth/issues/29265) [Bug] Images: FLUX.3 Klein is offered for Inpaint, but Engine "Auto" loads it on Diffusers, where Inpaint is blocked `bug`
- [#29229](https://github.com/unslothai/unsloth/issues/29229) [Feature] riverai-org/River-1-Base (2.66T-A52.8B) `feature request`
- [#29182](https://github.com/unslothai/unsloth/issues/29182) [Bug] Slower prompt processing with muse glimmer nvfp4 `bug`
- [#29160](https://github.com/unslothai/unsloth/issues/29160) [Bug] Text on transcribed audio is displayed truncated (only top half is visible) `bug`
- [#29168](https://github.com/unslothai/unsloth/issues/29168) [Bug] model checksum error `bug`
- [#29098](https://github.com/unslothai/unsloth/issues/29098) [Bug] Studio GRPO: numeric reward grades an answer like 2^{1/2} by its exponent
- [#29115](https://github.com/unslothai/unsloth/issues/29115) [Feature] Correctly Show API-Added Models in the Translate's Quick-Select Menu `feature request`
- [#29109](https://github.com/unslothai/unsloth/issues/29109) [Feature] Add Translate in Side Panel `feature request`
- [#29082](https://github.com/unslothai/unsloth/issues/29082) Feature `feature request`

#### 🔒 Closed Issues
- [#28205](https://github.com/unslothai/unsloth/issues/28205) [Bug] Unsloth Desktop installs CPU-only PyTorch instead of XPU on supported Intel Arc Graphics (Meteor Lake) – Fedora 45
- [#26697](https://github.com/unslothai/unsloth/issues/26697) [Bug] Quantizations are not loading
- [#19275](https://github.com/unslothai/unsloth/issues/19275) [Bug] VRAM OOM inkling 2 mini
- [#27950](https://github.com/unslothai/unsloth/issues/27950) [Bug] Windows + AMD: Qwen4-35B-A3B reads long prompts at ~200 tok/s by default (~1,450 tok/s with a higher --fit-target)
- [#28297](https://github.com/unslothai/unsloth/issues/28297) [Bug] Loading a voice model after the chat model puts it on an already full GPU and drops Qwen4-35B-A3B from 92–96 to 20–22 tok/s
- [#28293](https://github.com/unslothai/unsloth/issues/28293) [Bug] Windows + AMD: an unnecessary 4 GB RAM margin, carried over from a Linux fix, forces Qwen4-35B-A3B into slower mode and makes it 2–3x slower
- [#27791](https://github.com/unslothai/unsloth/issues/27791) [Bug] Studio: the image reccomended models opens a CUDA context to show download sizes, holding .2GB until restart
- [#25585](https://github.com/unslothai/unsloth/issues/25585) [Feature] Let Unsloth Desktop add folders when it is attached to an already running Studio instance
- [#26035](https://github.com/unslothai/unsloth/issues/26035) [Bug] Wrong warning message about PyTorch version
- [#28704](https://github.com/unslothai/unsloth/issues/28704) [UI] Imported assistants silently carry multiple greetings; the assistant editor can't add them and the opener isn't obvious
- [#28572](https://github.com/unslothai/unsloth/issues/28572) [Bug] Looping only with API + Browser
- [#28274](https://github.com/unslothai/unsloth/issues/28274) [Feature] Auto-title assistant/character chats by conversation subject instead of pinning the title to the assistant name
- [#28654](https://github.com/unslothai/unsloth/issues/28654) [Bug] Embedding Models's Quants Not Recogonising
- [#28668](https://github.com/unslothai/unsloth/issues/28668) [Bug] Multiple inflight and queued but only 1 slot being used
- [#28234](https://github.com/unslothai/unsloth/issues/28234) [Feature] Make floating code block header float when the main window scrolls

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,289 · **Open issues:** 444 · **Last push:** 7h ago

On January 1, 2027, there were no new releases for AIBrix; however, several important pull requests were merged. Notable updates include the enhancement of the gateway functionality with Redis Sentinel support (PR #3481) and performance improvements such as splitting serving and encoder pods per routable snapshot (PR #4112). Additionally, a significant update was made to the documentation, requiring authors to self-review before maintainer review (PR #4136). New issues include a request for comments on in-flight prefix affinity when the KV-sync index is full (issue #4147), which may carry implications for system performance and reliability.

#### ✅ Merged PRs
- [#4121](https://github.com/vllm-project/aibrix/pull/4121) [Bug][Gateway] Scope PD prefill prefix-cache matching by cache_salt
- [#4128](https://github.com/vllm-project/aibrix/pull/4128) [Misc] Remove the per-user RPM limit from the gateway
- [#4136](https://github.com/vllm-project/aibrix/pull/4136) [Docs] Require author self-review before requesting maintainer review
- [#4112](https://github.com/vllm-project/aibrix/pull/4112) [Perf][Gateway] Split serving and encoder pods once per routable snapshot
- [#4124](https://github.com/vllm-project/aibrix/pull/4124) [Perf][Gateway] Stop re-copying a split SSE line on every chunk
- [#3481](https://github.com/vllm-project/aibrix/pull/3481) [Feat] Support Redis Sentinel in the gateway plugin

#### 🐛 New Issues
- [#4147](https://github.com/vllm-project/aibrix/issues/4147) [RFC]: In-flight prefix affinity when the KV-sync index is full `area/gateway` `kind/feature` `RFC` 💬3
- [#4161](https://github.com/vllm-project/aibrix/issues/4161) [Feature] Support suspending and resuming PodAutoscaler `kind/feature` `area/orchestration` 💬2
- [#4159](https://github.com/vllm-project/aibrix/issues/4159) [Bug] Console: a duplicate name returns 500 with the raw SQL error on MySQL on main (f8a3c937) `kind/bug` `area/website` 💬2
- [#4158](https://github.com/vllm-project/aibrix/issues/4158) [Bug] Console: a deleted deployment template's name and version cannot be used again on main (f8a3c937) `kind/bug` `area/website` 💬2
- [#4157](https://github.com/vllm-project/aibrix/issues/4157) [Bug] A stored ModelWarmup with an invalid spec rejects label and finalizer updates on main (f8a3c937) `kind/bug` `area/orchestration` 💬2
- [#4156](https://github.com/vllm-project/aibrix/issues/4156) [Bug] KVCache webhook accepts an invalid backend on update on main (f8a3c937) `kind/bug` `area/orchestration` 💬2
- [#4155](https://github.com/vllm-project/aibrix/issues/4155) [Bug][Batch] SGLang jobs get --quantization bf16/fp16 for a bf16/fp16 weight on main (f8a3c937) `kind/bug` `area/batch` 💬2
- [#4154](https://github.com/vllm-project/aibrix/issues/4154) [Bug] PodSet does not recreate a missing pod index once the pod count matches, and reports Ready on main (f8a3c937) `kind/bug` `area/orchestration` 💬2
- [#4153](https://github.com/vllm-project/aibrix/issues/4153) [Bug] AddRequestCount can panic on a nil trace while request traces are written (main a1e6580a) `kind/bug` `area/gateway` 💬2
- [#4150](https://github.com/vllm-project/aibrix/issues/4150) [Bug][KV Cache] Watcher leaves hash slots with no owner when one pod's IP lookup fails on main (f8a3c937) `kind/bug` `area/kv-cache` 💬2
- [#4149](https://github.com/vllm-project/aibrix/issues/4149) [Bug] PodAutoscaler cannot scale a whole StormService that omits spec.replicas on main (f8a3c937) `kind/bug` `area/orchestration` 💬2
- [#4148](https://github.com/vllm-project/aibrix/issues/4148) [Bug] Console: a job waiting for resources fails after a Console restart on main (f8a3c937) `kind/bug` `area/batch` 💬2
- [#4145](https://github.com/vllm-project/aibrix/issues/4145) [Bug] Batch reports "input file is empty" or "not found", and zero token usage, when storage returns an error `kind/bug` `area/batch` 💬2
- [#4144](https://github.com/vllm-project/aibrix/issues/4144) [Bug] GPU optimizer never drops a Deployment that was deleted between two watches, and keeps offering its GPU to the solver `kind/bug` `area/orchestration` 💬2
- [#4143](https://github.com/vllm-project/aibrix/issues/4143) [Bug] Files API upload returns 500 on S3 when the filename has a non-ASCII character `kind/bug` `area/batch` 💬2
- [#4142](https://github.com/vllm-project/aibrix/issues/4142) [Bug] GPU optimizer stops watching Deployments for good after one Kubernetes API error, while the process keeps running `kind/bug` `area/orchestration` 💬2
- [#4140](https://github.com/vllm-project/aibrix/issues/4140) [Bug][Gateway] Data race between Preble cache hit accounting and radix tree splits `kind/bug` `area/gateway` `bug` `triage` 💬2
- [#4135](https://github.com/vllm-project/aibrix/issues/4135) [Bug] RoleSet InPlaceIfPossible readiness gate deadlocks waiting for PodReady=True `kind/bug` `area/orchestration` 💬1
- [#4134](https://github.com/vllm-project/aibrix/issues/4134) [Bug] Blended Preble routing never starts its maintenance loop, so expired load and prefix entries are never evicted `kind/bug` `area/gateway` 💬1
- [#4132](https://github.com/vllm-project/aibrix/issues/4132) [Feature][Gateway] Allow independent control of upstream HTTP connection idle time in the Helm chart `area/gateway` `kind/feature`

#### 🔒 Closed Issues
- [#1690](https://github.com/vllm-project/aibrix/issues/1690) How to install and deploy AIBrix on a single server?
- [#1097](https://github.com/vllm-project/aibrix/issues/1097) Qn about GPU Hardware Failure Detection feature
- [#1086](https://github.com/vllm-project/aibrix/issues/1086) [Feature]: Split deployment identifier from model deployment and add support for custom port for model deployment
- [#791](https://github.com/vllm-project/aibrix/issues/791) Do LLM Cache Support V100 hardware?
- [#4060](https://github.com/vllm-project/aibrix/issues/4060) [Bug] PD routing fails with NIXL push mode on vLLM v0.36.0: the gateway sends no `transfer_id` and rejects the null `kv_transfer_params`
- [#4089](https://github.com/vllm-project/aibrix/issues/4089) [Bug] PD prefill prefix matching ignores cache_salt: cross-salt requests match warm pods and write unsalted hashes to the shared index
- [#784](https://github.com/vllm-project/aibrix/issues/784) Does aibrix support to do load balance against managed model endpoints
- [#3868](https://github.com/vllm-project/aibrix/issues/3868) [Docs] KV event sync: the guide's gateway settings and the script's vLLM settings deliver no event
- [#1498](https://github.com/vllm-project/aibrix/issues/1498) Does it support the Volcano scheduler, and what is the plan?
- [#735](https://github.com/vllm-project/aibrix/issues/735) [Ecosystem] NIM inference with AIBrix
- [#178](https://github.com/vllm-project/aibrix/issues/178) Enhance parallel download from HuggingFace
- [#1953](https://github.com/vllm-project/aibrix/issues/1953) go 1.25 not supported
- [#1742](https://github.com/vllm-project/aibrix/issues/1742) The ModelAdapter "qwen-code-lora" is invalid: spec.replicas: Unsupported value: 2: supported values: "1"
- [#3310](https://github.com/vllm-project/aibrix/issues/3310) [Feature] Redis Sentinel discovery and automatic reconnection for the gateway
- [#4159](https://github.com/vllm-project/aibrix/issues/4159) [Bug] Console: a duplicate name returns 500 with the raw SQL error on MySQL on main (f8a3c937)
- [#4158](https://github.com/vllm-project/aibrix/issues/4158) [Bug] Console: a deleted deployment template's name and version cannot be used again on main (f8a3c937)
- [#4157](https://github.com/vllm-project/aibrix/issues/4157) [Bug] A stored ModelWarmup with an invalid spec rejects label and finalizer updates on main (f8a3c937)
- [#4156](https://github.com/vllm-project/aibrix/issues/4156) [Bug] KVCache webhook accepts an invalid backend on update on main (f8a3c937)
- [#4155](https://github.com/vllm-project/aibrix/issues/4155) [Bug][Batch] SGLang jobs get --quantization bf16/fp16 for a bf16/fp16 weight on main (f8a3c937)
- [#4154](https://github.com/vllm-project/aibrix/issues/4154) [Bug] PodSet does not recreate a missing pod index once the pod count matches, and reports Ready on main (f8a3c937)
- [#4153](https://github.com/vllm-project/aibrix/issues/4153) [Bug] AddRequestCount can panic on a nil trace while request traces are written (main a1e6580a)
- [#4150](https://github.com/vllm-project/aibrix/issues/4150) [Bug][KV Cache] Watcher leaves hash slots with no owner when one pod's IP lookup fails on main (f8a3c937)
- [#4149](https://github.com/vllm-project/aibrix/issues/4149) [Bug] PodAutoscaler cannot scale a whole StormService that omits spec.replicas on main (f8a3c937)
- [#4148](https://github.com/vllm-project/aibrix/issues/4148) [Bug] Console: a job waiting for resources fails after a Console restart on main (f8a3c937)
- [#1157](https://github.com/vllm-project/aibrix/issues/1157) Isn't multi-node inference a type of high availability mode?
- [#4104](https://github.com/vllm-project/aibrix/issues/4104) [Bug] GPU optimizer crashes on a fresh Helm install (numpy missing)
- [#1148](https://github.com/vllm-project/aibrix/issues/1148) Support direct download of models from Hugging Face for deployment
- [#2344](https://github.com/vllm-project/aibrix/issues/2344) public container images are not published for v0.6.0

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 7,083 · **Open issues:** 934 · **Last push:** <1h ago

On January 1, 2027, there were no new releases for Semantic Router. Significant progress was made with the merging of PR #10285, which decouples local batch execution from scheduling and coordinates model shutdown, enhancing system efficiency. Additionally, PR #8765 addresses a critical bug preventing lost Router Memory updates across Milvus replicas, while PR #10325 ensures robust multimodal audio decoding during dataset upgrades. Among the newly reported issues, #10905 highlights a placement bug where a model is rejected by an integrated GPU's BIOS memory carve-out, indicating ongoing challenges in hardware compatibility. Overall, the day was characterized by routine maintenance with a focus on bug fixes and feature improvements.

#### ✅ Merged PRs
- [#8765](https://github.com/vllm-project/semantic-router/pull/8765) [Bug] Prevent lost Router Memory updates across Milvus replicas
- [#10325](https://github.com/vllm-project/semantic-router/pull/10325) [Bug] Preserve multimodal audio decoding when upgrading datasets
- [#10285](https://github.com/vllm-project/semantic-router/pull/10285) [Feature] Decouple local batch execution from scheduling and coordinate model shutdown
- [#9764](https://github.com/vllm-project/semantic-router/pull/9764) [Bug] Validate task counts and folds in policy_eval
- [#9720](https://github.com/vllm-project/semantic-router/pull/9720) [Docs] Add d3-turbo Box and Track rows to the quantized record
- [#5407](https://github.com/vllm-project/semantic-router/pull/5407) [Bug] Fix Grafana latency queries in deployment dashboards

#### 🐛 New Issues
- [#10905](https://github.com/vllm-project/semantic-router/issues/10905) [Bug] Model runtime: placement refuses a model that fits an integrated GPU's BIOS memory carve-out `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬4
- [#10942](https://github.com/vllm-project/semantic-router/issues/10942) [Bug] Streamed answers sometimes arrive empty behind Envoy AI Gateway `bug` `needs-acceptance` `wg/data-plane-networking` 💬3
- [#10934](https://github.com/vllm-project/semantic-router/issues/10934) [Bug] DSL drops a misspelled key in a workflow or systemone block without an error `bug` `accepted` `in-progress` `wg/mom-routing` 💬3
- [#10933](https://github.com/vllm-project/semantic-router/issues/10933) [Bug] A workflow role with access_list: [] reads earlier step outputs after a tool call `bug` `accepted` `in-progress` `wg/agentic-context` 💬3
- [#10929](https://github.com/vllm-project/semantic-router/issues/10929) [Bug] Model runtime: golden answers sometimes differ between two runs on a hosted CPU runner `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#10951](https://github.com/vllm-project/semantic-router/issues/10951) [Feature] Model runtime: turn fast.Masks into a plain causal_masks function `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#10906](https://github.com/vllm-project/semantic-router/issues/10906) [CI/Build] The merge queue drops pull requests whose checks are still waiting for runners `bug` `accepted` `wg/evaluation-quality` 💬2
- [#10950](https://github.com/vllm-project/semantic-router/issues/10950) [Feature] Model runtime: use blocked attention on shorter vela3-fast rows on NVIDIA `enhancement` `accepted` `wg/router-models-inference-runtime` 💬1
- [#10938](https://github.com/vllm-project/semantic-router/issues/10938) [CI/Build] Start the live recipe previews only for files they read `enhancement` `accepted` `wg/evaluation-quality` 💬1
- [#10972](https://github.com/vllm-project/semantic-router/issues/10972) [Feature] Learn model preferences by task type within one decision `enhancement` `needs-acceptance` `wg/mom-routing`
- [#10956](https://github.com/vllm-project/semantic-router/issues/10956) [Bug] Preserve the locale and section when navigating the installation docs `bug` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#10955](https://github.com/vllm-project/semantic-router/issues/10955) [Bug] Edit links on Chinese fallback pages point to missing translation files `bug` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#10971](https://github.com/vllm-project/semantic-router/issues/10971) [Perf] Extend the Chat chunk single scan to chunks with unknown fields and usage aliases `needs-acceptance` `wg/data-plane-networking`
- [#10953](https://github.com/vllm-project/semantic-router/issues/10953) [Bug] Two Chinese model configuration examples omit the standalone listener `bug` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#10952](https://github.com/vllm-project/semantic-router/issues/10952) [Bug] The v0.4 quickstart points readers to the development CLI `bug` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#10957](https://github.com/vllm-project/semantic-router/issues/10957) [Proposal] Investigate structured answer contracts for reasoning benchmark evaluation `needs-acceptance` `wg/evaluation-quality`

#### 🔒 Closed Issues
- [#9200](https://github.com/vllm-project/semantic-router/issues/9200) [Feature] Record Box and Track accuracy for quantized d3-turbo packages
- [#5406](https://github.com/vllm-project/semantic-router/issues/5406) [Bug] Grafana latency panels query retired Router metrics
- [#10444](https://github.com/vllm-project/semantic-router/issues/10444) [Bug] Builder misidentifies DSL block headers
- [#9603](https://github.com/vllm-project/semantic-router/issues/9603) [Bug] sr-bench counts the article "a" as choice A in multiple-choice answers
- [#10738](https://github.com/vllm-project/semantic-router/issues/10738) [Test] Six protocol E2E cases fail on main and stop pull requests in the merge queue
- [#9604](https://github.com/vllm-project/semantic-router/issues/9604) [Bug] policy_eval crashes on one scored task and reports zero gain with zero folds
- [#8475](https://github.com/vllm-project/semantic-router/issues/8475) [Feature] Serve adapter packages on the vllm engine through vLLM LoRA
- [#10452](https://github.com/vllm-project/semantic-router/issues/10452) [Bug] DuckDuckGo direct links lose query parameters after escaped ampersands
- [#10502](https://github.com/vllm-project/semantic-router/issues/10502) [Bug] Shared external model IDs cause inconsistent model matching
- [#10827](https://github.com/vllm-project/semantic-router/issues/10827) [Bug] The config schema's `$id` address answers 404
- [#10744](https://github.com/vllm-project/semantic-router/issues/10744) [Bug] Dashboard Builder drops the quotes of map keys such as "qwen3:32b" when it writes DSL
- [#8227](https://github.com/vllm-project/semantic-router/issues/8227) [Bug] Milvus Router Memory loses concurrent updates across replicas
- [#10158](https://github.com/vllm-project/semantic-router/issues/10158) [Bug] Preserve multimodal audio decoding when upgrading datasets
- [#10194](https://github.com/vllm-project/semantic-router/issues/10194) [Bug] Exclude completed forwards from the runtime queue deadline drop metric
- [#10847](https://github.com/vllm-project/semantic-router/issues/10847) [Bug] The DSL rejects a bm25_threshold above 1 that config validation and the runtime accept
- [#10460](https://github.com/vllm-project/semantic-router/issues/10460) [Bug] Builder deploys can disable inherited masking and other plugins
- [#10445](https://github.com/vllm-project/semantic-router/issues/10445) [Bug] Builder preview hides an empty model row that Save writes to the DSL
- [#10906](https://github.com/vllm-project/semantic-router/issues/10906) [CI/Build] The merge queue drops pull requests whose checks are still waiting for runners
- [#10282](https://github.com/vllm-project/semantic-router/issues/10282) [Feature] Separate batch execution from scheduling and give each model load one lifecycle owner
- [#9486](https://github.com/vllm-project/semantic-router/issues/9486) [Bug] Every OpenClaw 2026.12 conversation of an agent gets one Router session
- [#10464](https://github.com/vllm-project/semantic-router/issues/10464) [Bug] Source Checks fails on every pull request that touches recipes/tools/tools_test.py
- [#10470](https://github.com/vllm-project/semantic-router/issues/10470) [Bug] Model runtime: vela3 router questions stop replaying graphs once the graph cache is full
- [#9575](https://github.com/vllm-project/semantic-router/issues/9575) [Bug] RSI's workdir lock, shadow clock and daily limit break across processes
- [#9520](https://github.com/vllm-project/semantic-router/issues/9520) [Bug] vllm-sr connect leaves Antigravity and OpenCode's check failing, OpenClaw without logs, and dsh without its key
- [#10938](https://github.com/vllm-project/semantic-router/issues/10938) [CI/Build] Start the live recipe previews only for files they read

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*