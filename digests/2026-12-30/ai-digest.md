# 📡 AI Ecosystem Digest — 2026-12-30

> Generated 2026-12-30 03:16 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 160,935 | 20 | 1 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 140,618 | 11 | 2 | 0 | 0 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,399 | 0 | 0 | 1 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,617 | 7 | 2 | 0 | 2 |
| [OpenCode](https://github.com/anomalyco/opencode) | 237,689 | 24 | 16 | 19 | 1 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,685 | 24 | 27 | 4 | 2 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 397,060 | 126 | 202 | 129 | 1 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 277,594 | 2 | 6 | 0 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,846 | 45 | 20 | 21 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,318 | 25 | 14 | 39 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 141,224 | 17 | 15 | 18 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 191,885 | 6 | 11 | 0 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 66,378 | 24 | 15 | 58 | 3 |
| [Unsloth](https://github.com/unslothai/unsloth) | 85,772 | 27 | 24 | 322 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,285 | 15 | 31 | 5 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 7,026 | 33 | 35 | 16 | 0 |

---

## ✨ Highlights

- **OpenCode** released version [v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0).
- **Qwen Code** released [v0.34.0-nightly.20261230.e1193db4](https://github.com/QwenLM/qwen-code/releases/tag/v0.34.0-nightly.20261230.e1193db4) and [v0.34.1-preview.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.34.1-preview.0).
- **GitHub Copilot CLI** announced releases [v1.0.130-18](https://github.com/github/copilot-cli/releases/tag/v1.0.130-18) and [v1.0.130-17](https://github.com/github/copilot-cli/releases/tag/v1.0.130-17).
- **Qwen Code** has a hot new issue, [#23090](https://github.com/QwenLM/qwen-code/issues/23090), with 34 comments regarding a Managed Agent gate failure.
- **OpenCode** reported [#77247](https://github.com/anomalyco/opencode/issues/77247), with four comments, detailing unexpected model behavior in the Think block.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 160,935 · **Open issues:** 12,860 · **Last push:** 4h ago

On December 30, 2026, Claude Code saw no new releases or merged pull requests, indicating a day of routine maintenance. However, several new issues were reported, including #121375, which addresses background sessions losing their gateway and token when the CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST is set. Another notable issue, #121282, involves a bug where two MCP servers with non-ASCII names can receive the same tool name, leading to potential connection confusion. Additionally, #121435 proposes a feature for the Desktop Code tab to offer one session per topic when multiple sources are shared, highlighting ongoing efforts to enhance user experience.

#### 🐛 New Issues
- [#121375](https://github.com/anthropics/claude-code/issues/121375) Background sessions lose the gateway and its token when CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST is set `bug` `has repro` `platform:windows` `area:agent-view` 💬2
- [#121282](https://github.com/anthropics/claude-code/issues/121282) [BUG] Two MCP servers with non-ASCII names can get the same tool name, and the call goes to whichever connected first `bug` `has repro` `platform:macos` `area:mcp` 💬2
- [#121442](https://github.com/anthropics/claude-code/issues/121442) [BUG] Bug and i sent Report with it and it's fixed before send that report `bug` `platform:windows` `area:desktop` 💬1
- [#121435](https://github.com/anthropics/claude-code/issues/121435) [FEATURE] Desktop Code tab: offer one session per topic when a source I share covers several `enhancement` `platform:windows` `area:desktop` 💬1
- [#121437](https://github.com/anthropics/claude-code/issues/121437) [GitHub integration] `github-integration` 💬1
- [#121408](https://github.com/anthropics/claude-code/issues/121408) [BUG] Projects in the Claude desktop app: Remote Control threads sometimes start without the project instructions and without the coordinator's note `bug` `platform:linux` `area:core` 💬1
- [#121434](https://github.com/anthropics/claude-code/issues/121434) Bug Report: Unclear complaint about output quality, no reproduction details 💬1
- [#121445](https://github.com/anthropics/claude-code/issues/121445) [FEATURE] AskUserQuestion: make it clear whether "I" in an option means Claude or the user `enhancement` `platform:windows` `area:tools` `area:model`
- [#121444](https://github.com/anthropics/claude-code/issues/121444) Why deleted the docker images without permit? `bug` `area:permissions`
- [#121443](https://github.com/anthropics/claude-code/issues/121443) [MODEL] Opus 5.6 repeatedly reward-hacks evaluation criteria and violates explicit user instructions `bug` `area:model` `model` `area:permissions`
- [#121441](https://github.com/anthropics/claude-code/issues/121441) [FEATURE] Scheduled tasks: let me skip one run, the way a phone lets me skip one alarm `enhancement` `platform:windows` `area:cowork`
- [#121440](https://github.com/anthropics/claude-code/issues/121440) [GitHub integration] Cloud sessions still get my earlier GitHub login after an account rename `bug` `area:claude-code-web` `github-integration`
- [#121439](https://github.com/anthropics/claude-code/issues/121439) [BUG] cc-plugin-privacy refuses a Bash call when a script is only named inside quoted text or a heredoc `bug` `has repro` `platform:macos` `area:bash`
- [#121438](https://github.com/anthropics/claude-code/issues/121438) [Bug] Session incorrectly flagged as malicious; blocks legitimate CVE scanning and security patching `bug` `platform:macos` `area:security`
- [#121436](https://github.com/anthropics/claude-code/issues/121436) [MODEL] Refuses a 3D-printable iPhone holder with a pistol-style grip for a browser game (toy controller) `bug` `platform:windows` `area:model` `area:desktop`
- [#121433](https://github.com/anthropics/claude-code/issues/121433) [GitHub integration] `bug` `needs-info` `github-integration`
- [#121432](https://github.com/anthropics/claude-code/issues/121432) [BUG] /code-review medium loads the same review prompt as high (says "high effort") `bug` `platform:windows` `area:skills` `area:desktop`
- [#121431](https://github.com/anthropics/claude-code/issues/121431) The new Projects feels like a step back. I created a new project and it doesn't… `invalid`
- [#121430](https://github.com/anthropics/claude-code/issues/121430) Claude Projects loses track of ongoing work and decisions across parallel threads `enhancement` `area:agents`
- [#121429](https://github.com/anthropics/claude-code/issues/121429) [FEATURE] Let other Claude surfaces read local Claude Code sessions without per-session Remote Control `enhancement` `platform:macos` `area:core`

#### 🔒 Closed Issues
- [#121437](https://github.com/anthropics/claude-code/issues/121437) [GitHub integration]

### OpenAI Codex (`openai/codex`)

**Stars:** 140,618 · **Open issues:** 31,646 · **Last push:** 1d ago

No new releases or merged pull requests were reported today, indicating a routine maintenance day for OpenAI Codex. Among the newly reported issues, #71677 highlights a critical problem with an uncontrolled temporary-structured request loop leading to excessive CPU usage, which may impact performance significantly. Additionally, #71669 raises concerns about Codex in the ChatGPT app causing kernel panic on macOS due to an issue with TCC requests when using external volumes. Other notable issues include a crash upon startup on Windows (#71671) and a security interruption during linguistic programming in Rust (#71675).

#### 🐛 New Issues
- [#71675](https://github.com/openai/codex/issues/71675) Security interruption while doing linguistic programming in Rust `bug` `CLI` `safety-check` 💬1
- [#71671](https://github.com/openai/codex/issues/71671) [Windows] Codex desktop crashes at startup in windows-account.node when the Skydive Start menu shortcut exists `bug` `windows-os` `app` 💬1
- [#71567](https://github.com/openai/codex/issues/71567) Windows installer can retry install.lock forever with a relative or tilde-prefixed CODEX_HOME `bug` `windows-os` `CLI` 💬1
- [#71679](https://github.com/openai/codex/issues/71679) MCP OAuth for the official Intuit Developer plugin fails origin validation before browser sign-in `bug` `auth` `mcp` `CLI`
- [#71678](https://github.com/openai/codex/issues/71678) [Dots] Support native ChatGPT flashcards and synchronized deck progress `enhancement` `dots`
- [#71677](https://github.com/openai/codex/issues/71677) [CLI] Uncontrolled temporary-structured request loop causing usage exhaustion and excessive CPU utilization `bug` `rate-limits` `CLI` `app-server`
- [#71674](https://github.com/openai/codex/issues/71674) TUI: F3 takes nearly four seconds to find an early message in 1,000 short turns `bug` `TUI` `CLI` `performance`
- [#71672](https://github.com/openai/codex/issues/71672) [Feature request][Desktop/Skydive] Resizable chat and attachment previews; multi-camera visual understanding and mobile alerts `enhancement` `windows-os` `app` `computer-use`
- [#71669](https://github.com/openai/codex/issues/71669) macOS: codex in ChatGPT.app floods TCC requests when ~/.codex is on an external volume (512 stuck threads; kernel panic in tccd) `bug` `app` `performance`
- [#71668](https://github.com/openai/codex/issues/71668) Codex refuses to download music even when the artist explicitly allows it `bug` `model-behavior` `windows-os` `app`
- [#71667](https://github.com/openai/codex/issues/71667) App-server resumes paused queued messages after reverting the interrupted turn that supplied their context `bug` `app-server`

#### 🔒 Closed Issues
- [#37956](https://github.com/openai/codex/issues/37956) Docs: project_doc_max_bytes semantics are undocumented — the 22.5KB root AGENTS.md leaves ~9.7KB before nested files are truncated
- [#37955](https://github.com/openai/codex/issues/37955) AGENTS.md: two stale file references, two internal restatements, and two doc-vs-enforcement mismatches

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 110,399 · **Open issues:** 943 · **Last push:** 2h ago

On December 30, 2026, there were no new releases for the Gemini CLI. The notable development came from the merging of pull request #31018, which focuses on migrating the npm publishing workflow to the OSS Exit Gate. There were no new issues reported during the past 24 hours, indicating a stable environment for the project. Overall, it appears to be a routine maintenance day with the significant workflow update as the highlight.

#### ✅ Merged PRs
- [#31018](https://github.com/google-gemini/gemini-cli/pull/31018) ci: migrate npm publishing workflow to OSS Exit Gate

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,617 · **Open issues:** 2,279 · **Last push:** 1h ago

On December 30, 2026, GitHub Copilot CLI released version 1.0.130-18, which included critical fixes to prevent repeated automatic conversation compaction and ensure that Copilot Fusion subagents do not reuse previously rejected models. Additionally, this update improved the efficiency of Copilot Fusion by processing the first prompt faster when it routes to a supported GPT model. Among notable new issues reported, #5879 highlights a significant problem with billing-locked accounts interfering with local standard I/O MCP servers, misattributed to a managed policy blockage. Overall, the day showcased essential improvements and ongoing challenges as the team continues to refine the user experience.

#### 🚀 New Releases
- [v1.0.130-18](https://github.com/github/copilot-cli/releases/tag/v1.0.130-18) 1.0.130-18
- [v1.0.130-17](https://github.com/github/copilot-cli/releases/tag/v1.0.130-17) 1.0.130-17

#### 🐛 New Issues
- [#5879](https://github.com/github/copilot-cli/issues/5879) Billing-locked account (is_mcp_enabled=false) blocks ALL local stdio MCP servers, misreported as "blocked by the managed policy" `triage` 💬1
- [#5878](https://github.com/github/copilot-cli/issues/5878) Getting limited models in Server-To-Server Authentication (using business account) `triage`
- [#5877](https://github.com/github/copilot-cli/issues/5877) Cloud session via SDK (@microsoft/copilot-sdk 2.0.16) times out: "remote sandbox ... CLI host did not connect in time" `triage`
- [#5876](https://github.com/github/copilot-cli/issues/5876) Runtime server (SDK, 1.0.126-4) never reaps bash tool shells: ~1,940 zombies in 15 hours, then fork fails with EAGAIN `triage`
- [#5875](https://github.com/github/copilot-cli/issues/5875) ACP: send Next Action Prediction replies as prompt_suggestions_update `triage`
- [#5874](https://github.com/github/copilot-cli/issues/5874) Repository hooks are skipped for subagents when the folder is trusted only by COPILOT_ALLOW_ALL=true `triage`
- [#5873](https://github.com/github/copilot-cli/issues/5873) Fusion High: Luna can exhaust the 4,096-token judge budget on reasoning and degrade with judge_invalid_output `triage`

#### 🔒 Closed Issues
- [#3050](https://github.com/github/copilot-cli/issues/3050) Feature request: Persistent directory allow list across sessions
- [#5722](https://github.com/github/copilot-cli/issues/5722) Output token reservation 4194304 leaves no room in the 4194304-token context window

### OpenCode (`anomalyco/opencode`)

**Stars:** 237,689 · **Open issues:** 3,809 · **Last push:** <1h ago

On December 30, 2026, OpenCode released version 2.7.0, introducing the significant feature of allowing scripts to call allowlisted OpenCode API routes directly from Code Mode via the new `fetch("opencode:///api/...")` functionality, governed by the `opencode_api` permission. Noteworthy merged features include enhancements to the desktop environment, such as the simplification of plugin permissions, the addition of a hover layout tray, and improvements to focus mode with an adaptive frosted glass design. There were also critical fixes addressing issues like nested fold jitter and the spellcheck menu, ensuring a smoother user experience. Among the newly opened issues, the problem of the keyboard Menu key context menu lacking spelling suggestions for squiggled words has garnered attention, highlighting ongoing usability concerns.

#### 🚀 New Releases
- [v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0) v2.7.0

#### ✅ Merged PRs
- [#77308](https://github.com/anomalyco/opencode/pull/77308) fix(desktop): bump rune to 39ea7cfc33 for nested fold jitter and spellcheck menu
- [#77307](https://github.com/anomalyco/opencode/pull/77307) fix(desktop): copy flattened Code Mode shell commands
- [#77297](https://github.com/anomalyco/opencode/pull/77297) feat(desktop): simplify plugin permissions and add Allow remote plugins
- [#77011](https://github.com/anomalyco/opencode/pull/77011) feat(desktop): add adaptive frosted glass to focus mode
- [#77012](https://github.com/anomalyco/opencode/pull/77012) feat(desktop): add a hover layout tray and panel layout shortcuts
- [#77009](https://github.com/anomalyco/opencode/pull/77009) feat(desktop): add full panel focus mode with a floating composer
- [#77283](https://github.com/anomalyco/opencode/pull/77283) docs(ai): add package metadata, LICENSE, and fix README export note
- [#77282](https://github.com/anomalyco/opencode/pull/77282) fix(core): skip MCP tool reload when catalog is unchanged
- [#77278](https://github.com/anomalyco/opencode/pull/77278) refactor(ai): update Google image model examples and tests
- [#77279](https://github.com/anomalyco/opencode/pull/77279) feat(ai): support cache none opt-out on Gemini Developer API
- [#77277](https://github.com/anomalyco/opencode/pull/77277) refactor(ai): default Bedrock Converse reasoning effort to reasoning_effort
- [#77276](https://github.com/anomalyco/opencode/pull/77276) fix(desktop): bump rune to ecc7977241 for streaming reveal freeze fix
- [#75857](https://github.com/anomalyco/opencode/pull/75857) feat(core): always enable backgroundable execute and cancel tool
- [#77275](https://github.com/anomalyco/opencode/pull/77275) feat(ai): support OpenAI Images SVG media type and usage
- [#77274](https://github.com/anomalyco/opencode/pull/77274) feat(ai): handle Gemini policy finish reasons and finishMessage
- [#77273](https://github.com/anomalyco/opencode/pull/77273) feat(ai): classify Anthropic spend-limit error codes as quota exceeded
- [#77146](https://github.com/anomalyco/opencode/pull/77146) fix(cli-rs): show finished reply text while tools in the same step run
- [#76994](https://github.com/anomalyco/opencode/pull/76994) fix(cli-rs): hide side threads from lists, trim copied history, and format handoff permissions
- [#77212](https://github.com/anomalyco/opencode/pull/77212) test(cli-rs): seed stash and wait for load before popping in attach test

#### 🐛 New Issues
- [#77217](https://github.com/anomalyco/opencode/issues/77217) claude-agent: a dropped queued prompt stores an unverified uuid as the resume pointer `type/bug` `area/providers` `version/v2` `platform/macos` 💬3
- [#77247](https://github.com/anomalyco/opencode/issues/77247) The model wrote in the Think block in OpenCode but then exited it, even though it should have stayed in it. `pending close` `triaging` `type/bug` `area/model-behavior` 💬4
- [#77261](https://github.com/anomalyco/opencode/issues/77261) Web Remote still ignores the OS caret blink rate on 2.7.0 — Rune's new setCaretBlink hook is never wired up `type/feature` `area/web` `version/v2` `platform/windows` 💬3
- [#77280](https://github.com/anomalyco/opencode/issues/77280) desktop: keyboard Menu key context menu has no spelling suggestions for squiggled words `reproduced` `type/bug` `area/desktop` `version/v2` 💬2
- [#77177](https://github.com/anomalyco/opencode/issues/77177) The desktop embedded browser's refresh button isn't working. `type/bug` `area/desktop` `version/v2` `platform/windows` 💬2
- [#77302](https://github.com/anomalyco/opencode/issues/77302) tool_updates: cache-warming pings miss the prompt cache after a session's tools change `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#77298](https://github.com/anomalyco/opencode/issues/77298) Audio attachments are replaced with an error for AI SDK providers `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬2
- [#77071](https://github.com/anomalyco/opencode/issues/77071) Desktop 2.6.7: tab tear-out drag snaps back on Hyprland/Wayland `type/bug` `area/desktop` `version/v2` `platform/linux` 💬2
- [#77101](https://github.com/anomalyco/opencode/issues/77101) [Mobile] opencode-go/subq-savant-1.5 missing from iOS app model picker `type/bug` `inference/go` `version/v2` `platform/macos` 💬2
- [#77287](https://github.com/anomalyco/opencode/issues/77287) Code Mode removes @input examples from template literals and block comments `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#77288](https://github.com/anomalyco/opencode/issues/77288) /btw title truncation can leave an unpaired surrogate `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#77303](https://github.com/anomalyco/opencode/issues/77303) [BUG]: Copy button does nothing on flattened Code Mode shell commands `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬1
- [#77304](https://github.com/anomalyco/opencode/issues/77304) Permanent connection option for OpenCode Mobile pairing `type/feature` `version/v2` `area/mobile` 💬1
- [#77295](https://github.com/anomalyco/opencode/issues/77295) desktop 2.7.0: titlebar tab close button (x) never closes the tab and writes no tab state `type/bug` `area/desktop` `version/v2` `platform/macos` 💬1
- [#77294](https://github.com/anomalyco/opencode/issues/77294) [FEATURE]: Keep a scrollable tab strip in narrow desktop windows (wheel cycles tabs) `type/feature` `area/desktop` `version/v2` 💬1
- [#77285](https://github.com/anomalyco/opencode/issues/77285) Desktop /btw side thread composer is missing the dictation mic button (and Shift+Cmd+M doesn't work there) `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#77281](https://github.com/anomalyco/opencode/issues/77281) reset usage issue `type/bug` `area/providers` 💬1
- [#77271](https://github.com/anomalyco/opencode/issues/77271) tui: "mouse": false in tui.json has no effect — mouse tracking still enabled `type/bug` `area/tui` `version/v2` `platform/linux` 💬1
- [#77267](https://github.com/anomalyco/opencode/issues/77267) [FEATURE]: desktop: mute a whole sidebar section `type/feature` `area/desktop` `version/v2` 💬1
- [#77268](https://github.com/anomalyco/opencode/issues/77268) [FEATURE]: desktop: keep the time on muted sidebar rows `type/feature` `area/desktop` `version/v2` 💬1
- [#77266](https://github.com/anomalyco/opencode/issues/77266) Desktop: mouse wheel doesn't scroll the composer's comment cards `type/bug` `area/desktop` `version/v2` `platform/macos` 💬1
- [#77260](https://github.com/anomalyco/opencode/issues/77260) desktop: Markdown table stays broken after streaming until reply is regenerated `triaging` `type/bug` `area/desktop` `inference/go` 💬1
- [#77259](https://github.com/anomalyco/opencode/issues/77259) [FEATURE]: ChatGPT-style always-on memory about the user and their machine `type/feature` `area/core` `version/v2` 💬1
- [#77253](https://github.com/anomalyco/opencode/issues/77253) closed projects reopen after updating opencode `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬1

#### 🔒 Closed Issues
- [#76989](https://github.com/anomalyco/opencode/issues/76989) codemode: background scripts remain running indefinitely, including after interrupted execution
- [#77247](https://github.com/anomalyco/opencode/issues/77247) The model wrote in the Think block in OpenCode but then exited it, even though it should have stayed in it.
- [#66134](https://github.com/anomalyco/opencode/issues/66134) Mistral: reasoning tokens are always reported as 0 and counted as output
- [#75655](https://github.com/anomalyco/opencode/issues/75655) web: model picker text overlaps in Chrome on Windows 4K laptop at 250% scaling
- [#77280](https://github.com/anomalyco/opencode/issues/77280) desktop: keyboard Menu key context menu has no spelling suggestions for squiggled words
- [#76566](https://github.com/anomalyco/opencode/issues/76566) [FEATURE]: desktop: trust GUI plugin updates from a chosen source
- [#74029](https://github.com/anomalyco/opencode/issues/74029) [FEATURE]: Let the app's own server's GUI plugins work across the window's servers, behind "servers"
- [#77303](https://github.com/anomalyco/opencode/issues/77303) [BUG]: Copy button does nothing on flattened Code Mode shell commands
- [#77294](https://github.com/anomalyco/opencode/issues/77294) [FEATURE]: Keep a scrollable tab strip in narrow desktop windows (wheel cycles tabs)
- [#77281](https://github.com/anomalyco/opencode/issues/77281) reset usage issue
- [#77271](https://github.com/anomalyco/opencode/issues/77271) tui: "mouse": false in tui.json has no effect — mouse tracking still enabled
- [#77266](https://github.com/anomalyco/opencode/issues/77266) Desktop: mouse wheel doesn't scroll the composer's comment cards
- [#67448](https://github.com/anomalyco/opencode/issues/67448) Plain source starting with `let ftype` is attached as video/mp4
- [#64723](https://github.com/anomalyco/opencode/issues/64723) ai: Thinking Shows Twice When a reasoning.text Detail Repeats Streamed reasoning_content
- [#77259](https://github.com/anomalyco/opencode/issues/77259) [FEATURE]: ChatGPT-style always-on memory about the user and their machine
- [#77253](https://github.com/anomalyco/opencode/issues/77253) closed projects reopen after updating opencode

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,685 · **Open issues:** 2,599 · **Last push:** <1h ago

On December 30, 2026, Qwen Code released version v0.34.0-nightly.20261230.e1193db4, which included test improvements for readonly-diagnosis process timeouts, and version v0.34.1-preview.0, featuring the same enhancements. Significant merged features included #23027, which added bound sub-session follow-ups and live delivery progress to the web shell, and #22954, which introduced an opt-in Actions jobs display alongside per-manager GitHub budgets. Notably, several new issues were opened, with #23090 highlighting a CI failure related to the Managed Agent gate due to workspace access problems, indicating potential underlying stability concerns.

#### 🚀 New Releases
- [v0.34.0-nightly.20261230.e1193db4](https://github.com/QwenLM/qwen-code/releases/tag/v0.34.0-nightly.20261230.e1193db4) Release v0.34.0-nightly.20261230.e1193db4
- [v0.34.1-preview.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.34.1-preview.0) Release v0.34.1-preview.0

#### ✅ Merged PRs
- [#23027](https://github.com/QwenLM/qwen-code/pull/23027) feat(web-shell): bound sub-session follow-ups and show live delivery progress
- [#22954](https://github.com/QwenLM/qwen-code/pull/22954) feat(runner-fleet): Show opt-in Actions jobs and per-manager GitHub budgets
- [#22877](https://github.com/QwenLM/qwen-code/pull/22877) docs(mcp): add Looptake hosted MCP example
- [#23118](https://github.com/QwenLM/qwen-code/pull/23118) docs(design): add managed agent cross-workspace delegation design

#### 🐛 New Issues
- [#23090](https://github.com/QwenLM/qwen-code/issues/23090) Main CI failed: Managed Agent gate — WorkspaceGitAccessMySqlIT.heldRecheckWaitsForUncommittedWorktreeBlock (+1 more) `status/needs-triage` `type/bug` 💬34
- [#23088](https://github.com/QwenLM/qwen-code/issues/23088) Main CI failed: E2E Tests — cli/qwen-config-dir.test.ts > … > 1a: installation_id is written inside QWEN_HOME, not ~/.qwen (+4 more) `status/needs-triage` `type/bug` 💬18
- [#23115](https://github.com/QwenLM/qwen-code/issues/23115) deflake: packages/serve/src/hosted-harness-session.hook-reply-recovery.test.ts › a reply that was cut off in a Session with Hooks or MCP servers › saves the model request inside the existing model.attempt transaction with no extra journal a `priority/P3` `type/bug` `scope/testing` `status/ready-for-agent` 💬4
- [#23152](https://github.com/QwenLM/qwen-code/issues/23152) bug(web-shell): turn collapse hides the main prompt's answer when a same-session background agent/task notification lands later `status/in-review` `priority/P2` `type/bug` `category/ui` 💬3
- [#23098](https://github.com/QwenLM/qwen-code/issues/23098) Mid-turn queued message is redelivered in an infinite loop (steer-carrier restore loop) `priority/P1` `type/bug` `category/core` `scope/cli` 💬3
- [#23091](https://github.com/QwenLM/qwen-code/issues/23091) deflake: packages/core/src/core/client.deferred-git-status.test.ts › LlmClient non-blocking startup git status › does not block startChat() on a slow git probe and splices snapshot before sendMessageStream hits the model `priority/P3` `type/bug` `status/ready-for-agent` `autofix/in-progress` 💬3
- [#23077](https://github.com/QwenLM/qwen-code/issues/23077) Web Shell: multi-question ask_user_question card footer overflows/clips in narrow sidebar, styles "Previous" as a primary CTA button, and shows redundant disabled "Next" on the final step `priority/P2` `type/bug` `category/ui` `scope/web-shell` 💬3
- [#23180](https://github.com/QwenLM/qwen-code/issues/23180) fix(mcp): Stored MCP logins go by server name, can block each other and are not renewed in encrypted storage `priority/P2` `type/bug` `category/authentication` `scope/oauth` 💬2
- [#23170](https://github.com/QwenLM/qwen-code/issues/23170) Main CI failed: Managed Agent gate — HostedPublicWorkspaceIT.v1DetachDrainsBackgroundShellAndReloadsHookOwnerOnMySql `status/needs-triage` `type/bug` 💬2
- [#23169](https://github.com/QwenLM/qwen-code/issues/23169) Release Failed for N/A on 2026-12-30 `type/bug` `status/ready-for-agent` `autofix/skip` 💬2
- [#23127](https://github.com/QwenLM/qwen-code/issues/23127) Managed Agent: Background Shell runs can block later Turns and keep Hook Sessions from closing `priority/P2` `type/bug` `scope/session-management` `scope/shell` 💬2
- [#23080](https://github.com/QwenLM/qwen-code/issues/23080) test(managed-agent): harden commit-batch allowlist parity and MCP/extension batching coverage (follow-up to #22895) `type/feature-request` `scope/testing` `area: managed` 💬2
- [#23150](https://github.com/QwenLM/qwen-code/issues/23150) Windows nightly: the script tests run out of memory because serve-pair.test.js polls forever `priority/P2` `type/bug` `category/development` `scope/windows` 💬2
- [#23149](https://github.com/QwenLM/qwen-code/issues/23149) Add "Allow & save hint..." option in Auto Mode confirmation `priority/P3` `type/feature-request` `category/ui` `scope/interactive` 💬2
- [#23116](https://github.com/QwenLM/qwen-code/issues/23116) Hosted Harness work-poll fails with HTTP 400 under strict or customized host Jackson ObjectMapper (freeImportSlots) `priority/P2` `type/bug` `area: managed` `managed-agent-server` 💬2
- [#23131](https://github.com/QwenLM/qwen-code/issues/23131) Managed Agent: A Session with a given-up (ABANDONED) tool call cannot be closed `priority/P2` `type/bug` `area: managed` `managed-agent-server` 💬2
- [#23122](https://github.com/QwenLM/qwen-code/issues/23122) feat(managed-agent): expose CLI subcommand to pre-seed ManagedExtensionCache on disk `priority/P3` `type/feature-request` `scope/extensions` `area: managed` 💬2
- [#23121](https://github.com/QwenLM/qwen-code/issues/23121) bug(serve,core): GET /session/:id/transcript returns 404 session_not_found for sessions created with subdirectory workingDir via bootstrap-and-prompt `priority/P2` `type/bug` `scope/session-management` 💬2
- [#23129](https://github.com/QwenLM/qwen-code/issues/23129) Managed Agent: Support background Shell and Monitor on external Workers `type/feature-request` `area: managed` `managed-agent-server` 💬2
- [#23110](https://github.com/QwenLM/qwen-code/issues/23110) Web Shell: conversation search snippets can split emoji at both context boundaries `status/in-progress` `priority/P3` `type/bug` `category/ui` 💬2
- [#23059](https://github.com/QwenLM/qwen-code/issues/23059) feat(web-shell): support bottom-composer empty welcome layout and standalone sidebar customization options `status/in-review` `priority/P2` `type/feature-request` `category/ui` 💬2
- [#23179](https://github.com/QwenLM/qwen-code/issues/23179) Daily dependency CVE audit failed `status/needs-triage` `scope/ci-cd` 💬1
- [#23153](https://github.com/QwenLM/qwen-code/issues/23153) Release Failed for v0.34.0-nightly.20261229.b9898276 on 2026-12-29 `type/bug` `status/ready-for-agent` `autofix/skip` 💬1
- [#23136](https://github.com/QwenLM/qwen-code/issues/23136) Release Failed for N/A on 2026-12-29 `type/bug` `status/ready-for-agent` `autofix/skip` 💬1

#### 🔒 Closed Issues
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-29)
- [#21246](https://github.com/QwenLM/qwen-code/issues/21246) Main CI failed: Managed Agent gate — ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch (+1 more)
- [#23090](https://github.com/QwenLM/qwen-code/issues/23090) Main CI failed: Managed Agent gate — WorkspaceGitAccessMySqlIT.heldRecheckWaitsForUncommittedWorktreeBlock (+1 more)
- [#22812](https://github.com/QwenLM/qwen-code/issues/22812) Main CI failed: Managed Agent gate — QwenHostedHarnessConnectorTest.automationOperationsRecheckWorkspaceAuthorityOnCachedAttachment (+7 more)
- [#23088](https://github.com/QwenLM/qwen-code/issues/23088) Main CI failed: E2E Tests — cli/qwen-config-dir.test.ts > … > 1a: installation_id is written inside QWEN_HOME, not ~/.qwen (+4 more)
- [#22247](https://github.com/QwenLM/qwen-code/issues/22247) Main CI failed: E2E Tests — cli/notebook-edit.test.ts > … > inserts a markdown cell and deletes a target cell using notebook_edit
- [#22174](https://github.com/QwenLM/qwen-code/issues/22174) Main CI failed: tui-parity — installed/npm-opentui.test.ts [ installed/npm-opentui.test.ts ]
- [#23115](https://github.com/QwenLM/qwen-code/issues/23115) deflake: packages/serve/src/hosted-harness-session.hook-reply-recovery.test.ts › a reply that was cut off in a Session with Hooks or MCP servers › saves the model request inside the existing model.attempt transaction with no extra journal a
- [#21729](https://github.com/QwenLM/qwen-code/issues/21729) feat(serve): decouple session history and archiving from workspace runtime availability
- [#22767](https://github.com/QwenLM/qwen-code/issues/22767) docs(mcp): add Looptake to the hosted provider examples
- [#23152](https://github.com/QwenLM/qwen-code/issues/23152) bug(web-shell): turn collapse hides the main prompt's answer when a same-session background agent/task notification lands later
- [#22973](https://github.com/QwenLM/qwen-code/issues/22973) deflake: packages/serve/src/inbox/readonly-diagnosis.re-diagnosis.process.test.ts › bundled daemon HTTP E2E for V2-F diagnose_pr_readonly > automatically re-diagnoses head B through the daemon scheduler without manual retry
- [#20929](https://github.com/QwenLM/qwen-code/issues/20929) Main CI failed: Managed Agent gate — ManagedActionsTest.approvalLeaseRenewsWhileDeliveryIsHeldPastItsInitialDeadline
- [#22978](https://github.com/QwenLM/qwen-code/issues/22978) Windows nightly: the CLI suite stops at its first failure (61 of 1,215 files ran), and the job has hit its 120-minute limit every night since Dec 25
- [#23091](https://github.com/QwenLM/qwen-code/issues/23091) deflake: packages/core/src/core/client.deferred-git-status.test.ts › LlmClient non-blocking startup git status › does not block startChat() on a slow git probe and splices snapshot before sendMessageStream hits the model
- [#23077](https://github.com/QwenLM/qwen-code/issues/23077) Web Shell: multi-question ask_user_question card footer overflows/clips in narrow sidebar, styles "Previous" as a primary CTA button, and shows redundant disabled "Next" on the final step
- [#22455](https://github.com/QwenLM/qwen-code/issues/22455) Main CI failed: Managed Agent gate — RuntimeHarnessDrainTest.localCapacityRefusalPreservesTheOriginalBindingForRetry(boolean, boolean, String, Pat…
- [#23127](https://github.com/QwenLM/qwen-code/issues/23127) Managed Agent: Background Shell runs can block later Turns and keep Hook Sessions from closing
- [#23080](https://github.com/QwenLM/qwen-code/issues/23080) test(managed-agent): harden commit-batch allowlist parity and MCP/extension batching coverage (follow-up to #22895)
- [#23116](https://github.com/QwenLM/qwen-code/issues/23116) Hosted Harness work-poll fails with HTTP 400 under strict or customized host Jackson ObjectMapper (freeImportSlots)
- [#22722](https://github.com/QwenLM/qwen-code/issues/22722) Managed Agent: Support dynamic Session and Turn environment variables for Shell tools
- [#23059](https://github.com/QwenLM/qwen-code/issues/23059) feat(web-shell): support bottom-composer empty welcome layout and standalone sidebar customization options
- [#23153](https://github.com/QwenLM/qwen-code/issues/23153) Release Failed for v0.34.0-nightly.20261229.b9898276 on 2026-12-29
- [#22976](https://github.com/QwenLM/qwen-code/issues/22976) Main CI failed: SDK Java — HostedHookReplyLossFaultGatesIT.fg13aHttpReplyLossStaysUnknownAndIsNeverResentOnMySql
- [#23136](https://github.com/QwenLM/qwen-code/issues/23136) Release Failed for N/A on 2026-12-29
- [#22952](https://github.com/QwenLM/qwen-code/issues/22952) Main CI failed: Desktop Checks — Desktop Checks > … > Run desktop tests (+2 more)
- [#22966](https://github.com/QwenLM/qwen-code/issues/22966) Main CI failed: Managed Agent gate — ManagedSessionAskUserQuestionControlTest.publicAndWebShellEndpointsPersistOptOutAndEnforceCapabilityAndIdempo…

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#525](https://github.com/anthropics/skills/pull/525) Add pyxel skill for retro game development
- [#2045](https://github.com/anthropics/skills/pull/2045) webapp-testing: stop orphaning dev servers (kill the process group)

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 397,060 · **Open issues:** 10,150 · **Last push:** <1h ago

On December 30, 2026, OpenClaw released version 2026.12.23, which included significant changes across 209 commits aimed at enhancing functionality and performance. Key merged pull requests included a fix to maintain a sub-agent's private results out of automation messages and improvements in continuous integration processes, such as reusing extracted first-hop target builds to optimize checks. Additionally, a notable issue was raised regarding a Docker Desktop bug that causes a "cron store unreadable" error, resulting in high idle CPU usage and large log files. This release reflects ongoing efforts to refine user experience and system reliability as the project evolves.

#### 🚀 New Releases
- [v2026.12.23](https://github.com/openclaw/openclaw/releases/tag/v2026.12.23) openclaw 2026.12.23

#### ✅ Merged PRs
- [#235985](https://github.com/openclaw/openclaw/pull/235985) fix: keep a sub-agent's private result out of automation messages
- [#235942](https://github.com/openclaw/openclaw/pull/235942) refactor(knowledge): avoid repeated fixture setup in Knowledge tests
- [#235984](https://github.com/openclaw/openclaw/pull/235984) fix(mattermost): restore the production dependency check
- [#229107](https://github.com/openclaw/openclaw/pull/229107) fix(qa): verify local TUI config repair after a clean exit
- [#232100](https://github.com/openclaw/openclaw/pull/232100) perf(ci): reuse extracted first-hop target builds in installed checks
- [#232598](https://github.com/openclaw/openclaw/pull/232598) improve(ci): speed up Linux release registry validation
- [#235945](https://github.com/openclaw/openclaw/pull/235945) fix(codex): stop sending messages again that Codex already has
- [#231884](https://github.com/openclaw/openclaw/pull/231884) perf(ci): configure first-hop gateways in one CLI invocation
- [#231895](https://github.com/openclaw/openclaw/pull/231895) perf(ci): batch provider setup in the upgrade survivor recipe
- [#235957](https://github.com/openclaw/openclaw/pull/235957) fix: keep Telegram tool progress and partial replies in one preview
- [#231936](https://github.com/openclaw/openclaw/pull/231936) perf(ci): batch Linux update fixture tar records for the gzip filter
- [#232105](https://github.com/openclaw/openclaw/pull/232105) perf(ci): install only trusted root tooling for release admission
- [#232265](https://github.com/openclaw/openclaw/pull/232265) perf(ci): reduce dependency setup for release survivor checks
- [#232267](https://github.com/openclaw/openclaw/pull/232267) perf(ci): avoid duplicate trusted checkouts in repo E2E
- [#232612](https://github.com/openclaw/openclaw/pull/232612) fix: audit Session and Transcripts settings instead of timing out silently
- [#232614](https://github.com/openclaw/openclaw/pull/232614) improve(ui): shorten the cross-chat failure persistence check
- [#232616](https://github.com/openclaw/openclaw/pull/232616) improve(ui): avoid a redundant Gateway start in Usage browser tests
- [#235943](https://github.com/openclaw/openclaw/pull/235943) refactor(sessions): reuse cold archive steps in chunk recovery tests
- [#235905](https://github.com/openclaw/openclaw/pull/235905) fix: show update steps that work when an old openclaw command meets a newer database
- [#174071](https://github.com/openclaw/openclaw/pull/174071) fix(browser): clicks time out when pages update history
- [#235960](https://github.com/openclaw/openclaw/pull/235960) improve: shorten beta release announcements
- [#235709](https://github.com/openclaw/openclaw/pull/235709) fix(plugins): say when a community ClawHub plugin is pinned to an old version
- [#235914](https://github.com/openclaw/openclaw/pull/235914) fix: say why shared memory was unavailable in wiki search
- [#235954](https://github.com/openclaw/openclaw/pull/235954) fix: hide quick setup for blocked provider plugins
- [#235952](https://github.com/openclaw/openclaw/pull/235952) fix(test): wait for queued turns in quota reset coverage
- [#235922](https://github.com/openclaw/openclaw/pull/235922) fix: let read, write and edit work in sessions on a paired Mac
- [#187349](https://github.com/openclaw/openclaw/pull/187349) fix(agents): claude-cli compaction calls the Anthropic API after a failed or silent turn
- [#235931](https://github.com/openclaw/openclaw/pull/235931) fix(install): install-cli names a next step when Alpine apk Node has unsafe SQLite
- [#235907](https://github.com/openclaw/openclaw/pull/235907) refactor(memory): skip unused read spies and reuse reindex test setup
- [#235940](https://github.com/openclaw/openclaw/pull/235940) fix(doctor): report why plugin session repair lost its lease
- [#235946](https://github.com/openclaw/openclaw/pull/235946) fix: report exhausted Antigravity generation as failed
- [#235944](https://github.com/openclaw/openclaw/pull/235944) fix: reply to an onchar prefixed post that arrives in the same Mattermost batch as plain text
- [#225575](https://github.com/openclaw/openclaw/pull/225575) fix(release): prevent late ClawHub recovery from rolling beta back
- [#235915](https://github.com/openclaw/openclaw/pull/235915) fix(crabbox): clean up the source copy after a failed remote run
- [#235896](https://github.com/openclaw/openclaw/pull/235896) fix(linux): pass links to the packaged companion
- [#235901](https://github.com/openclaw/openclaw/pull/235901) refactor(test): avoid building unused profiles in the large CPU graph test
- [#235552](https://github.com/openclaw/openclaw/pull/235552) fix: let queued messages through when background memory writes keep retrying
- [#235198](https://github.com/openclaw/openclaw/pull/235198) refactor(media): avoid reading attachment signatures twice
- [#235921](https://github.com/openclaw/openclaw/pull/235921) fix(test): wait for IRC reply receipt
- [#215332](https://github.com/openclaw/openclaw/pull/215332) fix: keep agent commands at low CPU priority without I/O delegation
- [#235929](https://github.com/openclaw/openclaw/pull/235929) fix: make Ctrl+- undo at Bash prompts and send Ctrl+2 and Ctrl+8 correctly
- [#235196](https://github.com/openclaw/openclaw/pull/235196) refactor(build): avoid rereading shared inputs when checking protocol validators
- [#235882](https://github.com/openclaw/openclaw/pull/235882) refactor(gateway): reuse read gates in session projection tests
- [#235288](https://github.com/openclaw/openclaw/pull/235288) refactor(ui): use one metadata rail for plugins and templates
- [#235197](https://github.com/openclaw/openclaw/pull/235197) refactor(perf): keep validation and usage probe sampling consistent
- [#235608](https://github.com/openclaw/openclaw/pull/235608) fix: tell you when a sub-agent runs into its time limit
- [#235903](https://github.com/openclaw/openclaw/pull/235903) fix(ai): price sparse single-bucket Responses cache write TTL details
- [#235291](https://github.com/openclaw/openclaw/pull/235291) refactor(chat): share process row controls and focus return in Details
- [#235913](https://github.com/openclaw/openclaw/pull/235913) fix: keep MiniMax search results with the account that fetched them
- [#235911](https://github.com/openclaw/openclaw/pull/235911) fix: let users edit isolated automations that report to another agent’s chat
- [#235912](https://github.com/openclaw/openclaw/pull/235912) fix: stop queued Incognito messages from crashing the Gateway
- [#235271](https://github.com/openclaw/openclaw/pull/235271) refactor(ui): share font loading subscriptions with the event observer
- [#235837](https://github.com/openclaw/openclaw/pull/235837) refactor: simplify database worker compatibility tests
- [#235897](https://github.com/openclaw/openclaw/pull/235897) fix(agents): limit Git pack mappings for two-commit diff stats
- [#235918](https://github.com/openclaw/openclaw/pull/235918) docs: explain how to update a plugin copied from a folder or archive
- [#234142](https://github.com/openclaw/openclaw/pull/234142) fix: keep the new Claude CLI session when stopped after a reset
- [#232826](https://github.com/openclaw/openclaw/pull/232826) fix(gateway): keep a paired node's last reported version after it disconnects
- [#198776](https://github.com/openclaw/openclaw/pull/198776) fix(cron): distinguish missing native tools from incomplete MCP capture
- [#235885](https://github.com/openclaw/openclaw/pull/235885) fix: resume waiting chats when a subagent timeout report fails
- [#235892](https://github.com/openclaw/openclaw/pull/235892) test(gateway): reach restart with the participant turn still running
- [#235899](https://github.com/openclaw/openclaw/pull/235899) fix(codex): let Stop finish while the chat's thread is being saved
- [#235704](https://github.com/openclaw/openclaw/pull/235704) fix(cli): keep selected profile in completion cache refresh hint after update
- [#235813](https://github.com/openclaw/openclaw/pull/235813) refactor(agents): simplify extra parameter test fixtures
- [#235577](https://github.com/openclaw/openclaw/pull/235577) fix: keep Linux nodes connected when reinstalling with system CA trust
- [#235890](https://github.com/openclaw/openclaw/pull/235890) fix: save generated pictures with the right file type
- [#235861](https://github.com/openclaw/openclaw/pull/235861) fix(crabbox): free source mirror slots held by stopped commands
- [#235517](https://github.com/openclaw/openclaw/pull/235517) fix: explain Codex refusals caused by Access limits
- [#215521](https://github.com/openclaw/openclaw/pull/215521) fix: list and use ElevenLabs voices with a saved API key
- [#235839](https://github.com/openclaw/openclaw/pull/235839) fix: explain when a session has no supported message actions
- [#234064](https://github.com/openclaw/openclaw/pull/234064) fix(ai): recognize LiteLLM and TokenHub input context overflows
- [#214925](https://github.com/openclaw/openclaw/pull/214925) fix: keep MCP plugin tools available when a plugin uses TypeBox schemas
- [#235871](https://github.com/openclaw/openclaw/pull/235871) fix: keep /bash results complete, findable and clear about why they ended
- [#235807](https://github.com/openclaw/openclaw/pull/235807) fix(ios): show saved chat photos behind proxies that reject HTTP/1.0
- [#235857](https://github.com/openclaw/openclaw/pull/235857) fix: keep plugin tools loaded when Tool Search excludes other tools
- [#235746](https://github.com/openclaw/openclaw/pull/235746) refactor(plugins): simplify loader tests and write engine manifests once
- [#233716](https://github.com/openclaw/openclaw/pull/233716) fix: search saved memory while a watched folder is still starting
- [#235860](https://github.com/openclaw/openclaw/pull/235860) fix: show a thread-spawned ACP agent's later-turn questions in its thread
- [#235827](https://github.com/openclaw/openclaw/pull/235827) fix(llm-core): validate non-object tool arguments when coercion fails
- [#235850](https://github.com/openclaw/openclaw/pull/235850) fix: make Doctor faster with many agents
- [#235792](https://github.com/openclaw/openclaw/pull/235792) refactor(tests): skip unrelated OpenAI fixtures in audio profile stream tests
- [#235546](https://github.com/openclaw/openclaw/pull/235546) fix: keep Codex apps out of automations when their owner's limits turn them off in chat
- [#235841](https://github.com/openclaw/openclaw/pull/235841) fix: say when a browser action is not supported in your own Chrome session
- [#208748](https://github.com/openclaw/openclaw/pull/208748) fix: deliver replies from persistent ACP sessions spawned into their own thread
- [#235808](https://github.com/openclaw/openclaw/pull/235808) fix: keep Twilio realtime calls connected when pressing keys
- [#230812](https://github.com/openclaw/openclaw/pull/230812) fix: keep host saves when the sandbox replaces or deletes a file
- [#235838](https://github.com/openclaw/openclaw/pull/235838) test: keep converted files when a test path list changes
- [#146339](https://github.com/openclaw/openclaw/pull/146339) fix(mcp): report a missing stdio launcher command instead of a generic transport close
- [#233758](https://github.com/openclaw/openclaw/pull/233758) fix: keep accented letters in Windows command output
- [#235785](https://github.com/openclaw/openclaw/pull/235785) fix: let users start a goal during a reply
- [#235789](https://github.com/openclaw/openclaw/pull/235789) fix: stop a timed-out automation's background commands from writing after it fails
- [#227180](https://github.com/openclaw/openclaw/pull/227180) fix: cancel pending child placement when the parent session stops
- [#235824](https://github.com/openclaw/openclaw/pull/235824) test(ios): give the protected question keyboard lookup time on slow runners
- [#235822](https://github.com/openclaw/openclaw/pull/235822) chore(ci): show broken Gateway tests on main within six hours
- [#226261](https://github.com/openclaw/openclaw/pull/226261) fix(slack): let DMs through after Slack rejects an App Home update
- [#235716](https://github.com/openclaw/openclaw/pull/235716) refactor: avoid unused runners in Code Mode MCP tests
- [#235735](https://github.com/openclaw/openclaw/pull/235735) fix(sdk): keep returned EventHub stream iterators done after errors
- [#235731](https://github.com/openclaw/openclaw/pull/235731) fix(status): omit stale fetch-failure age when timestamp is missing
- [#235815](https://github.com/openclaw/openclaw/pull/235815) docs: explain when explicit Tool Search settings defer web_search
- [#235773](https://github.com/openclaw/openclaw/pull/235773) improve: write long-chat summaries after turns without a visible reply
- [#235777](https://github.com/openclaw/openclaw/pull/235777) perf(state): keep SQLite scratch data in memory on database writers
- [#235812](https://github.com/openclaw/openclaw/pull/235812) fix: stop posting local file paths in Twitch and IRC chats
- [#235768](https://github.com/openclaw/openclaw/pull/235768) fix: keep profile and container in plugins doctor health hint
- [#235800](https://github.com/openclaw/openclaw/pull/235800) fix(linux): keep Quick Chat typing in the draft when a widget arrives
- [#235781](https://github.com/openclaw/openclaw/pull/235781) fix(ai): preserve unpriced cost coverage in Anthropic fast mode
- [#235727](https://github.com/openclaw/openclaw/pull/235727) refactor(plugins): simplify snapshot setup in cohort recovery tests
- [#235801](https://github.com/openclaw/openclaw/pull/235801) fix: keep queued messages waiting for helpers too
- [#235770](https://github.com/openclaw/openclaw/pull/235770) fix: send attached screenshots with /help questions in Web Chat
- [#235573](https://github.com/openclaw/openclaw/pull/235573) fix: refuse an administrator's direct declaration save over someone else's automation
- [#235805](https://github.com/openclaw/openclaw/pull/235805) fix: let the agent read shared Telegram checklists and games
- [#235748](https://github.com/openclaw/openclaw/pull/235748) fix: keep Persistent chats working after older messages are summarized
- [#235780](https://github.com/openclaw/openclaw/pull/235780) fix(postgres): keep chats working after a database schema refresh
- [#235774](https://github.com/openclaw/openclaw/pull/235774) test: keep two database workers alive in five slow test files
- [#233637](https://github.com/openclaw/openclaw/pull/233637) fix(sandbox): handle missing recreate confirmation in scripts
- [#235769](https://github.com/openclaw/openclaw/pull/235769) fix(linux): keep Quick Chat compact on first open and fit reply widgets
- [#235788](https://github.com/openclaw/openclaw/pull/235788) fix: keep earlier files when a patch tries to delete a folder
- [#230277](https://github.com/openclaw/openclaw/pull/230277) fix: stop doctor from flagging a paired Mac's working device auth
- [#235689](https://github.com/openclaw/openclaw/pull/235689) fix: keep ChatGPT prompt caching and Code Mode with configured model limits
- [#235687](https://github.com/openclaw/openclaw/pull/235687) refactor(agents): skip unused controls and runtimes in tool search tests
- [#235766](https://github.com/openclaw/openclaw/pull/235766) improve: show where trajectory cleanup stalls
- [#235742](https://github.com/openclaw/openclaw/pull/235742) fix: stop logging a naming failure when the Gateway closes
- [#235765](https://github.com/openclaw/openclaw/pull/235765) chore: let the setup revocation test finish on time
- [#226436](https://github.com/openclaw/openclaw/pull/226436) fix: stop Doctor asking agents with memory turned off to install a memory system
- [#235754](https://github.com/openclaw/openclaw/pull/235754) fix(ci): skip unused npm lookups in installer smoke tests
- [#233448](https://github.com/openclaw/openclaw/pull/233448) fix(android): keep brief gateway drops from covering the chat
- [#202154](https://github.com/openclaw/openclaw/pull/202154) test: keep session reset ownership through file removal
- [#235280](https://github.com/openclaw/openclaw/pull/235280) docs: name the Approve this browser screen in the pairing guide
- [#230335](https://github.com/openclaw/openclaw/pull/230335) fix: notify the parent when a non-blocking follow-up to its persistent ACP session finishes
- [#235736](https://github.com/openclaw/openclaw/pull/235736) fix: give agents the full ID when they use a background command's short name
- [#231267](https://github.com/openclaw/openclaw/pull/231267) fix: show retained usage-cost totals when the Gateway runs out of time

#### 🐛 New Issues
- [#235636](https://github.com/openclaw/openclaw/issues/235636) [Bug]: 2026.12.21+ on Docker Desktop bind mount: "cron store unreadable: database is locked" every minute and endless agent DB integrity-gate loop (high idle CPU, ~600 MB/day log) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬4
- [#235976](https://github.com/openclaw/openclaw/issues/235976) [Bug]: Reopening a chat behind a login proxy downloads a 160 KB page that is never shown `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#235606](https://github.com/openclaw/openclaw/issues/235606) [Bug]: [Windows] Gateway main thread spins at 100% of one core and stops answering right after an Anthropic turn starts (2026.12.16, twice in 13 hours) `P1` `clawsweeper:needs-info` `impact:crash-loop` `issue-rating: 🦪 silver shellfish` 💬3
- [#235877](https://github.com/openclaw/openclaw/issues/235877) [Bug]: Control UI shows only the first commentary note after reload; the final answer is merged away (split history messages share one __openclaw.id) `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬3
- [#235835](https://github.com/openclaw/openclaw/issues/235835) Telegram forum topics: answer lane materializes truncated; final completes via inconsistent delivery path (edit-in-place vs new-message+delete) `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:ux-friction` 💬3
- [#235260](https://github.com/openclaw/openclaw/issues/235260) [Bug]: Personal theme mode control does not switch modes in LibreWolf `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:ux-friction` 💬3
- [#235507](https://github.com/openclaw/openclaw/issues/235507) [Bug]: Thinking repair removes entries from the chat when the loaded view does not hold them `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#235967](https://github.com/openclaw/openclaw/issues/235967) [Bug]: maxChildrenPerAgent is not applied to ACP children spawned from a main session `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#235844](https://github.com/openclaw/openclaw/issues/235844) [Bug]: Every message in a Claude Code chat downloads the recent chat history again, about 4 times `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#235718](https://github.com/openclaw/openclaw/issues/235718) Memory search: 30-day recency half-life applied to extraPaths reference corpora buries exact matches `impact:session-state` 💬2
- [#235856](https://github.com/openclaw/openclaw/issues/235856) [Bug]: exec rejects a pipeline followed by a conditional command on the next line `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬2
- [#235626](https://github.com/openclaw/openclaw/issues/235626) Control UI chat replies use smaller, flatter type than the native transcript `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬2
- [#235739](https://github.com/openclaw/openclaw/issues/235739) Possible Codex compatibility regression after OpenClaw 2026.12.22 update `P2` `clawsweeper:needs-info` `impact:security` `issue-rating: 🦪 silver shellfish` 💬2
- [#235809](https://github.com/openclaw/openclaw/issues/235809) [Feature]: Send the live text of long web chat replies with six times less data `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#235690](https://github.com/openclaw/openclaw/issues/235690) [Bug]: macOS primary Cloudflare Access connection still fails; Remote mode can also stop a same-host Gateway `P1` `impact:auth-provider` `impact:crash-loop` `clawsweeper:current-main-repro` 💬2
- [#235725](https://github.com/openclaw/openclaw/issues/235725) [Bug]: Age pruning can remove recently active cron sessions with stale updatedAt `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#235737](https://github.com/openclaw/openclaw/issues/235737) MiniMax-M3: bare `]<]minimax[>[<invoke …>` tool calls (no `<tool_call>` wrapper) bypass the MiniMax delivery filter, end the turn and get delivered (gate from #196624) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#235762](https://github.com/openclaw/openclaw/issues/235762) Canceled automatic chat titles are reported as failures `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#235683](https://github.com/openclaw/openclaw/issues/235683) agents delete fails with a root-level $include `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#235493](https://github.com/openclaw/openclaw/issues/235493) Discord voice: transcript auto-start can fail before speech recognition with “Discord runtime not initialized” `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#235300](https://github.com/openclaw/openclaw/issues/235300) [Bug]: [Windows] Each `claude auth status` probe blocks the Gateway main thread for about 2.2 s `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬2
- [#235550](https://github.com/openclaw/openclaw/issues/235550) [Feature]: Catalog entry for a community Instagram channel plugin (personal accounts) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#235551](https://github.com/openclaw/openclaw/issues/235551) [BUG]: Spawned codex-harness subagent rejects OpenAI subscription chat auth: 'Explicit profile does not apply' `P2` `clawsweeper:needs-info` `impact:auth-provider` `issue-rating: 🦪 silver shellfish` 💬2
- [#235457](https://github.com/openclaw/openclaw/issues/235457) Feature request: Test factual continuity across successive compactions, even when both checkpoints pass validation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#235983](https://github.com/openclaw/openclaw/issues/235983) Mattermost onchar export fails the production dependency check `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235979](https://github.com/openclaw/openclaw/issues/235979) [Bug]: Finished background command turn is recorded as an empty response after its reply was delivered `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235977](https://github.com/openclaw/openclaw/issues/235977) [Bug]: Control UI sends most of its scripts uncompressed, so a first load downloads 15.6 MB `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235974](https://github.com/openclaw/openclaw/issues/235974) Code Mode: expose the originating replay ID to result middleware `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235975](https://github.com/openclaw/openclaw/issues/235975) Tool results: support a bounded supplement in existing full-output files `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235970](https://github.com/openclaw/openclaw/issues/235970) [Bug]: Git installer ref failures name no next step (--version v404, missing commit, fetch/rebase errors) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235968](https://github.com/openclaw/openclaw/issues/235968) Subagents: safe run-specific recovery and parent takeover `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:session-state` 💬1
- [#235951](https://github.com/openclaw/openclaw/issues/235951) Gateway quota-reset E2E fails when a chat is queued `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#235955](https://github.com/openclaw/openclaw/issues/235955) [Bug]: install-cli on unsupported OS or architecture continues into install_node and prints a garbled shasum error `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235830](https://github.com/openclaw/openclaw/issues/235830) [Bug]: read, write and edit fail in sessions on a paired Mac (`stat: illegal option -- c`) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#235953](https://github.com/openclaw/openclaw/issues/235953) update: stopped-service `openclaw doctor` remediation after a failed `--profile` update drops the profile (split from #235402) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#235402](https://github.com/openclaw/openclaw/issues/235402) update: recovery hints after a failed `--profile` update drop the profile and target the default instance `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235930](https://github.com/openclaw/openclaw/issues/235930) [Bug]: install-cli on Alpine 3.22 fails without naming a next step when apk Node has unsafe SQLite `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235941](https://github.com/openclaw/openclaw/issues/235941) [Bug]: Queued subagents start preparing after Stop and the active count rises `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬1
- [#235510](https://github.com/openclaw/openclaw/issues/235510) [Bug]: Memory flush has no wall-clock ceiling — one progress callback refreshes all three timers, so a tool-retry loop starves the session lane for 20+ minutes `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235920](https://github.com/openclaw/openclaw/issues/235920) IRC automatic reply test can miss a delivered message `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235937](https://github.com/openclaw/openclaw/issues/235937) [Bug]: CLI turns and inter_session turns of the same owned session alternate personalProfile, restarting the prompt series and losing the prompt cache `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#235933](https://github.com/openclaw/openclaw/issues/235933) [Bug]: Android delays incoming messages while the session list refreshes `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#235607](https://github.com/openclaw/openclaw/issues/235607) [Bug]: You are never told when a sub-agent runs into its time limit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235927](https://github.com/openclaw/openclaw/issues/235927) [Bug]: settled streaming text stages rescan the full reply per delta across directives, media, runtime context, and inbound metadata `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#235902](https://github.com/openclaw/openclaw/issues/235902) fix(ai): applyResponsesCacheWritePricing ignores sparse single-bucket TTL details `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235845](https://github.com/openclaw/openclaw/issues/235845) [Bug]: Legacy isolated cron payload update rejects manager reporting session after 2026.12.20 upgrade `bug` `regression` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#235924](https://github.com/openclaw/openclaw/issues/235924) [Bug]: Repeated history_guard summary timeouts consume over eight minutes before fallback, then restart on the next message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235923](https://github.com/openclaw/openclaw/issues/235923) [Bug]: Android shows child chats and chats filed under a thread as separate top-level rows `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#235508](https://github.com/openclaw/openclaw/issues/235508) [Feature]: Reduce startup work when Firecrawl registers search and scrape `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#235916](https://github.com/openclaw/openclaw/issues/235916) [Bug]: Chat moved under an expanded thread disappears from the web sidebar on every second reload `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235891](https://github.com/openclaw/openclaw/issues/235891) [Bug]: Scheduled CI hangs before the participant descendant restart `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#235904](https://github.com/openclaw/openclaw/issues/235904) [Feature]: Mixed-tier auth profiles in auth.order hit 429 billing and cool down the whole profile on unentitled models `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235900](https://github.com/openclaw/openclaw/issues/235900) [Bug]: Chat Completions sends empty reasoning_content after receiving plaintext reasoning_details `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235703](https://github.com/openclaw/openclaw/issues/235703) [Bug]: Completion cache refresh hint after update drops the selected profile (OPENCLAW_PROFILE) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235898](https://github.com/openclaw/openclaw/issues/235898) [Bug]: An initial chat request can go silent when the agent yields to a subagent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235895](https://github.com/openclaw/openclaw/issues/235895) Telegram DM: ackReaction is not applied to voice notes (works for text) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#235666](https://github.com/openclaw/openclaw/issues/235666) [Bug]: iOS chat photos fail behind HTTPS ingress that rejects HTTP/1.0 (426 Upgrade Required) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#235880](https://github.com/openclaw/openclaw/issues/235880) fix(ai): nested compat tool subschemas retain null annotations when stripping empties them `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235876](https://github.com/openclaw/openclaw/issues/235876) [Feature]: Nextcloud Talk: approve with reactions, like Matrix, Signal and WhatsApp `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:linked-pr-open` 💬1
- [#235874](https://github.com/openclaw/openclaw/issues/235874) [Feature]: Let the configured fallback model finish the reply after a side-effecting tool call (no re-execution) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235875](https://github.com/openclaw/openclaw/issues/235875) [Feature]: Fixed host port option for the sandbox browser CDP publish (rootless multi-gateway collisions) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235833](https://github.com/openclaw/openclaw/issues/235833) iOS briefly shows the previous chat when an Agent finished alert launches the app `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235867](https://github.com/openclaw/openclaw/issues/235867) Browser: small Chrome stderr writes repeatedly copy the full 64 KiB diagnostic tail `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235575](https://github.com/openclaw/openclaw/issues/235575) [Bug]: On Mattermost and IRC, people keep sharing one conversation after you separate them, until a restart `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235826](https://github.com/openclaw/openclaw/issues/235826) llm-core: validateToolArguments bypasses validation on failed non-object coercion and wrapped null synthesis `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235864](https://github.com/openclaw/openclaw/issues/235864) imap: messages over 1 MiB are silently skipped (hard-coded source limit, no agent notice) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235855](https://github.com/openclaw/openclaw/issues/235855) [Bug]: The open Subagents panel is slow to show the first active subagent `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#235849](https://github.com/openclaw/openclaw/issues/235849) [Feature]: Keep the working folder of open terminal tabs across Gateway restarts `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#235623](https://github.com/openclaw/openclaw/issues/235623) [Bug]: voicecall.dtmf ends Twilio realtime calls: the post-keypress redirect is treated as a webhook replay `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235828](https://github.com/openclaw/openclaw/issues/235828) [Bug]: exec rejects a standalone dash before a heredoc `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#235840](https://github.com/openclaw/openclaw/issues/235840) [Bug]: Android app drains the battery on the Overview page because the lobster never stops moving `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235836](https://github.com/openclaw/openclaw/issues/235836) [Feature]: Gateway Host disks: skip read-only mounts `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#235832](https://github.com/openclaw/openclaw/issues/235832) [Bug]: Telegram drops the progress card at sessions_yield when no waiting reply is sent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#235831](https://github.com/openclaw/openclaw/issues/235831) [Bug]: exec is refused in an existing-folder session on a paired device when the Gateway has no folder at the same path `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235734](https://github.com/openclaw/openclaw/issues/235734) [Bug]: returned EventHub.stream() iterators reject subsequent next() calls after hub or filter errors `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235659](https://github.com/openclaw/openclaw/issues/235659) [Bug] Isolated cron reports drained=true after timeout, but the execution settles almost six minutes later and writes are observed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#235595](https://github.com/openclaw/openclaw/issues/235595) [Bug]: Adding a Slack channel in setup deletes the rules of the channels already listed `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235779](https://github.com/openclaw/openclaw/issues/235779) [Bug]: applyAnthropicFastModePricing drops cost.unpriced coverage in Anthropic fast mode `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235810](https://github.com/openclaw/openclaw/issues/235810) [Feature]: Show a background process badge in the Control UI session sidebar `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235778](https://github.com/openclaw/openclaw/issues/235778) A session on one surface is not aware of work done in the ChatGPT app for hours — no cross-surface continuity for an external assistant `P3` `impact:session-state` 💬1
- [#235797](https://github.com/openclaw/openclaw/issues/235797) [Diagnostics] Include the failed stage when background Skill Workshop compaction reports reason=unknown `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235796](https://github.com/openclaw/openclaw/issues/235796) [Feature] Distinguish current guidance from historical evidence after a preference changes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235782](https://github.com/openclaw/openclaw/issues/235782) [Bug]: One long JSON key prevents path find from returning the other matches `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235787](https://github.com/openclaw/openclaw/issues/235787) Telegram: full reply appears twice with a local Markdown attachment, table and usage footer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#235783](https://github.com/openclaw/openclaw/issues/235783) [Bug]: Composer drop browser tests fail on macOS because they undo with Ctrl+Z `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235745](https://github.com/openclaw/openclaw/issues/235745) Setting `tools.toolSearch.exclude` replaces plugin defaults and some OpenClaw defaults `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#235264](https://github.com/openclaw/openclaw/issues/235264) [Docs Bug]: The Control UI pairing page says an unapproved browser shows `disconnected (1008): pairing required`, but the UI shows "Approve this browser" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235757](https://github.com/openclaw/openclaw/issues/235757) [Bug]: Changing Effort in New Session while models are loading erases the remembered model `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235305](https://github.com/openclaw/openclaw/issues/235305) [fw10] Setup asks "Keep OpenClaw running in the background?" without saying that this installs the Gateway service `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235750](https://github.com/openclaw/openclaw/issues/235750) [Bug]: Telegram group: ask_user fails with FORBIDDEN after sessions_yield resumes the parent `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#235751](https://github.com/openclaw/openclaw/issues/235751) [Feature]: Personal agent order in the sidebar, synced across devices `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235738](https://github.com/openclaw/openclaw/issues/235738) [Bug]: gateway Talk relay kills session mid-conversation `bug` `bug:crash` `P2` `clawsweeper:needs-info` 💬1
- [#235418](https://github.com/openclaw/openclaw/issues/235418) [Bug]: doctor configured-plugin install fix hints drop the selected profile `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235723](https://github.com/openclaw/openclaw/issues/235723) Production dead-code check fails after session-title timeouts were added `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235697](https://github.com/openclaw/openclaw/issues/235697) Selected Node test groups can report mismatched worker settings `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235645](https://github.com/openclaw/openclaw/issues/235645) [Bug]: infer image describe ignores tools.media.image.enabled=false and returns a generic empty result `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235713](https://github.com/openclaw/openclaw/issues/235713) [Bug]: Control UI reports network-unreachable for a wildcard HTTPS portal that opens in a new tab `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#235396](https://github.com/openclaw/openclaw/issues/235396) [Bug]: startup migration warning drops the selected --profile from its doctor command `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235701](https://github.com/openclaw/openclaw/issues/235701) [Feature]: Opt-in HTTP/2 keepalive ping for model-provider connections (network paths that close a silent connection after 60 s) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#235694](https://github.com/openclaw/openclaw/issues/235694) [Bug]: show_widget in a Discord thread posts an Open widget button that can never launch, because the presenter does not check for thread channels `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235654](https://github.com/openclaw/openclaw/issues/235654) Remote sandbox uploads can report a broken pipe instead of the rejection `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235688](https://github.com/openclaw/openclaw/issues/235688) [Feature]: Automatically dismiss a notification when its matching reply is viewed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235677](https://github.com/openclaw/openclaw/issues/235677) [Bug]: sessions.patch holds per-session lifecycle lock across unbounded runtimeSelection (up to 17+ min), starving chat.send on that session `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235668](https://github.com/openclaw/openclaw/issues/235668) Scheduled dependency check reports a live PR tooling export as unused `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235614](https://github.com/openclaw/openclaw/issues/235614) Account menu clicks can be lost while the menu is still growing `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235661](https://github.com/openclaw/openclaw/issues/235661) Host-side compaction token-accounting defects: E2 write-side unverified write-back + recoverContextPressure passes capacity (budget+1) as currentTokenCount `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#235652](https://github.com/openclaw/openclaw/issues/235652) [Feature]: Support HTTP Basic reverse-proxy login in the native macOS app `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235643](https://github.com/openclaw/openclaw/issues/235643) Knip reports the Testbox dispatcher retention fixture as unused `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235618](https://github.com/openclaw/openclaw/issues/235618) [Bug]: openclaw infer model run on an unconfigured install gives no next step `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235594](https://github.com/openclaw/openclaw/issues/235594) [Bug]: A message blocked by an OpenRouter content filter is reported as a failed sign-in and can pause all OpenRouter chats `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235588](https://github.com/openclaw/openclaw/issues/235588) [Bug]: Secret egress proxy: trust-bundle.pem keeps DER-duplicate certificates (PEM-string dedupe misses re-wrapped encodings); macOS system curl/git then fail TLS on every host `bug` `bug:behavior` `P2` `clawsweeper:source-repro` 💬1
- [#235589](https://github.com/openclaw/openclaw/issues/235589) msteams plugin 2026.12.21 installed via npm still resolves @azure/msal-node 5.6.0 (GHSA-xcx6-jx8p-x3h5) despite #187294 / #217239 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#235460](https://github.com/openclaw/openclaw/issues/235460) [Bug]: doctor --fix replaces openai/* models in models.mode "replace" without an explicit provider entry `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235582](https://github.com/openclaw/openclaw/issues/235582) Backgrounded exec exits wake heartbeat polls for ALL heartbeat-enabled agents (no agent targeting in requestHeartbeatNow) 💬1
- [#235570](https://github.com/openclaw/openclaw/issues/235570) [Bug]: Compact button can re-enable before context compaction finishes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235576](https://github.com/openclaw/openclaw/issues/235576) [Bug]: Gateway refuses to start from a verified Git backup on a new computer `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235567](https://github.com/openclaw/openclaw/issues/235567) Knip dependency check fails on an unused cron token-budget type `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235426](https://github.com/openclaw/openclaw/issues/235426) [Bug]: backup verify empty-manifest hint drops --profile/--container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235309](https://github.com/openclaw/openclaw/issues/235309) [Bug]: screen tool cannot focus sessions from a browser Talk consult turn, or another agent's session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#235544](https://github.com/openclaw/openclaw/issues/235544) plugins reload CLI accepts or crashes on malformed Gateway reload replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235535](https://github.com/openclaw/openclaw/issues/235535) [Bug]: sessions.patch checks effort levels against another endpoint of the same model `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235534](https://github.com/openclaw/openclaw/issues/235534) [Bug]: Picking a model whose ID contains @ saves a different model `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235499](https://github.com/openclaw/openclaw/issues/235499) Gateway exec wake test misses the selected billing error `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235503](https://github.com/openclaw/openclaw/issues/235503) Session actor diagnostics can drop command events on Bun `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#235513](https://github.com/openclaw/openclaw/issues/235513) Telegram HTML formatter emits nested <code> tags and breaks URLs for single-letter file-ref endings `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235700](https://github.com/openclaw/openclaw/issues/235700) Posted in error (closed by author)

#### 🔒 Closed Issues
- [#187242](https://github.com/openclaw/openclaw/issues/187242) [Bug]: claude-cli post-turn compaction ignores ownsNativeCompaction after a NO_REPLY/"empty response" turn and fails with "No API key found for provider anthropic"
- [#205312](https://github.com/openclaw/openclaw/issues/205312) [Bug]: Update summary still lists "Plugin <id> is <old>, but a Gateway restart will load <new>" after the same run updated those plugins
- [#206018](https://github.com/openclaw/openclaw/issues/206018) Workboard: Control UI board page shows "No cards match this view" despite full cards payload reaching browser (re-verified 2026-12-05)
- [#222571](https://github.com/openclaw/openclaw/issues/222571) [Bug]: Session admission fails for any non-live-interactive run (new agents, cron jobs, cross-session sends) — "Claude Code started without the OpenClaw MCP server (status pending)"
- [#209056](https://github.com/openclaw/openclaw/issues/209056) proc-safe Darwin: readProcessCommand with environmentKeys throws 'incomplete: unterminated Darwin environment' per-process
- [#207190](https://github.com/openclaw/openclaw/issues/207190) [UX]: Agent inside a Gateway session cannot stop that Gateway — 324s hang instead of a fast refusal
- [#142610](https://github.com/openclaw/openclaw/issues/142610) Meeting voice consult always fails with "Gateway is draining": inherits released root-work admission context
- [#142439](https://github.com/openclaw/openclaw/issues/142439) [Bug]: Codex rejects fresh channel-owner automation authority in 2026.9.3
- [#208665](https://github.com/openclaw/openclaw/issues/208665) CUA `computer` tool is run-scoped: a provider error removes it for the rest of the run and `computer.status probe:true` cannot restore it
- [#197910](https://github.com/openclaw/openclaw/issues/197910) [Bug]: macOS: update repair fails with ENOENT on <anchor>/launchers after APFS device renumbering (2026.11.3)
- [#218342](https://github.com/openclaw/openclaw/issues/218342) sessions_spawn: user-listed OpenAI model loses its ChatGPT route in 2026.12.7 (conflicting-official-openai-route)
- [#208635](https://github.com/openclaw/openclaw/issues/208635) [Bug]: Browser panel hides CLI-opened tabs and browser_show reports success without presentation feedback
- [#207569](https://github.com/openclaw/openclaw/issues/207569) [Docs]: update-troubleshooting.md lacks stop/restart safety guidance (pgrep reliability, drain window, inode overwrite)
- [#221918](https://github.com/openclaw/openclaw/issues/221918) [Bug]: Explicit OpenAI rows drop catalog compat on the ChatGPT route (caching, Code Mode)
- [#206689](https://github.com/openclaw/openclaw/issues/206689) Windows: paired interactive desktop node exits with GatewayLockNamespaceError while Gateway task is running (2026.11.10)
- [#205981](https://github.com/openclaw/openclaw/issues/205981) sessions_spawn rejected with "max active children (5/5)" after all children finished; cancel and archive do not free the slot
- [#205956](https://github.com/openclaw/openclaw/issues/205956) [Regression]: Agent switcher search was removed in #174984, please restore it
- [#226451](https://github.com/openclaw/openclaw/issues/226451) [Bug]: Discord message dropped when channels.modelByChannel edit restarts the Discord provider
- [#209147](https://github.com/openclaw/openclaw/issues/209147) cron CLI: missing --agent omission warning for systemEvent jobs silently registers them under the default agent
- [#209146](https://github.com/openclaw/openclaw/issues/209146) cron: sessionTarget main rejected for non-default agents despite per-agent docs and execution path
- [#209036](https://github.com/openclaw/openclaw/issues/209036) browser/extension-relay: foreign chrome-extension:// tab floods the log and can tear down the driven page
- [#208914](https://github.com/openclaw/openclaw/issues/208914) [Bug]: active-memory Chinese recall intent misses "剛剛／之前…最後是怎麼處理的" outcome questions — escalate mode skips deep recall
- [#208705](https://github.com/openclaw/openclaw/issues/208705) [Feature]: DeepSeek provider does not declare webFetchProviders — web_fetch cannot use DeepSeek /v1/tools/fetch
- [#208650](https://github.com/openclaw/openclaw/issues/208650) Cron isolated runs don't apply agentRuntime.id=claude-cli, route to API-key auth instead
- [#208621](https://github.com/openclaw/openclaw/issues/208621) Update failure: package-update (2026.11.1)
- [#208446](https://github.com/openclaw/openclaw/issues/208446) `transcriptRewritePreservesAdmission` rejects first-time prompt-projection and Codex annotation attaches, rotating the transcript generation on every turn
- [#208247](https://github.com/openclaw/openclaw/issues/208247) Update failure: gateway-recovery-verification (2026.11.12)
- [#208099](https://github.com/openclaw/openclaw/issues/208099) Update failure: gateway-recovery-verification (2026.9.7)
- [#207960](https://github.com/openclaw/openclaw/issues/207960) Knowledge conversation Scribe attempts history reads for cron job keys without a session
- [#207899](https://github.com/openclaw/openclaw/issues/207899) [Feature]: Keep Android microphone input active until Send or Stop
- [#146268](https://github.com/openclaw/openclaw/issues/146268) MCP stdio server with a missing launcher binary (e.g. uvx not installed) fails silently as generic "Connection closed"
- [#207594](https://github.com/openclaw/openclaw/issues/207594) Gateway update silently rewrites skills.limits.maxSkillsPromptChars to 16000
- [#204745](https://github.com/openclaw/openclaw/issues/204745) [Bug]: Doctor says memory is missing in an existing workspace with working plugin-backed memory
- [#207272](https://github.com/openclaw/openclaw/issues/207272) [Bug]: update status --json reports SQLite descriptor custody changed during admission on macOS (2026.11.11)
- [#207253](https://github.com/openclaw/openclaw/issues/207253) [Bug]: `browser_prepare` reports success without attaching the existing Chrome window on macOS
- [#207018](https://github.com/openclaw/openclaw/issues/207018) Update failure: candidate-doctor (2026.11.3)
- [#206654](https://github.com/openclaw/openclaw/issues/206654) Update failure: package-publication-admission (2026.10.6)
- [#206424](https://github.com/openclaw/openclaw/issues/206424) Reduce redundant model-facing runtime metadata and stabilize prompt prefixes
- [#206340](https://github.com/openclaw/openclaw/issues/206340) File pickup: explain hardlink refusal and distinguish it from missing authorization
- [#206315](https://github.com/openclaw/openclaw/issues/206315) [Bug]: openclaw models status --probe emits 20+ 'File descriptor 13 closed but not opened in unmanaged mode' warnings and DEP_PLUGIN_SDK on Node.js 26 (Windows)
- [#206059](https://github.com/openclaw/openclaw/issues/206059) [Bug]: macOS Voice Wake does not react to audio input device changes, and a failed start is never retried
- [#205830](https://github.com/openclaw/openclaw/issues/205830) Anthropic conversion path: sanitize empty text blocks in tool_result before sending (session wedges permanently)
- [#213261](https://github.com/openclaw/openclaw/issues/213261) Update failure: requested (2026.11.10)
- [#235606](https://github.com/openclaw/openclaw/issues/235606) [Bug]: [Windows] Gateway main thread spins at 100% of one core and stops answering right after an Anthropic turn starts (2026.12.16, twice in 13 hours)
- [#215506](https://github.com/openclaw/openclaw/issues/215506) [Bug]: Talk Voice plugin fails with credential-store-only ElevenLabs key — the credential bridge from #215365 is CLI-local
- [#234054](https://github.com/openclaw/openclaw/issues/234054) [Bug]: Context overflow errors in the wording of LiteLLM and Tencent TokenHub fail the turn instead of compacting
- [#209001](https://github.com/openclaw/openclaw/issues/209001) [Feature]: Feishu/Lark acknowledgment reactions via the shared ackReaction contract
- [#208982](https://github.com/openclaw/openclaw/issues/208982) Feature: configure the Gateway runtime temp and plugin-capture root
- [#208957](https://github.com/openclaw/openclaw/issues/208957) [Feature]: Allow operators to configure the shared Linux host-exec RAM and swap budgets
- [#208872](https://github.com/openclaw/openclaw/issues/208872) [Feature]: Distinguish blocked and completed Goals from finished agent responses in Web Push
- [#208845](https://github.com/openclaw/openclaw/issues/208845) Expose prompt cache hit/miss tokens; support deferred tool loading for DeepSeek
- [#208678](https://github.com/openclaw/openclaw/issues/208678) [Bug]: 64-tool catalog advisory counts the whole searchable catalog under Code Mode / Tool Search
- [#208664](https://github.com/openclaw/openclaw/issues/208664) `computer` `launch_app` fails on Windows when the CUA driver is elevated (no `start_minimized` passthrough)
- [#208657](https://github.com/openclaw/openclaw/issues/208657) [Feature]: make the 1,200-character MCP tool description limit configurable and report truncation
- [#208656](https://github.com/openclaw/openclaw/issues/208656) [Feature]: Codex harness: keep chosen dynamic tools direct while the rest stay searchable
- [#208640](https://github.com/openclaw/openclaw/issues/208640) [Feature]: Optional channel notices for cross-agent requests
- [#208639](https://github.com/openclaw/openclaw/issues/208639) [Feature]: Expose a skill-visibility generation token so discovery captures can be fenced and freshness-checked
- [#208603](https://github.com/openclaw/openclaw/issues/208603) Peekaboo window-scoped annotate fails on Chromium apps: 'inconsistent response evidence: window-context window title'
- [#208544](https://github.com/openclaw/openclaw/issues/208544) [Feature]: Search Talk, voice notes, and meetings by sound without keeping recordings by default
- [#208538](https://github.com/openclaw/openclaw/issues/208538) [Feature]: Direct OpenAI WebRTC audio for native Android Talk
- [#208528](https://github.com/openclaw/openclaw/issues/208528) Drain-mode `gateway.suspend.prepare` answers `ready` with active work, contradicting the external-apps docs (behaviour change since 2026.11.3)
- [#208420](https://github.com/openclaw/openclaw/issues/208420) [Feature]: Add a hosting guide for Podway
- [#208351](https://github.com/openclaw/openclaw/issues/208351) Add Atlara model provider support
- [#208318](https://github.com/openclaw/openclaw/issues/208318) [Feature]: Let a Codex chat resume when a native background command exits
- [#208243](https://github.com/openclaw/openclaw/issues/208243) [Bug]: A Knowledge scribe stays on "Starting" with no Start again button when its setup turn ends without a status line
- [#207925](https://github.com/openclaw/openclaw/issues/207925) Claude CLI runs report sdk-cli, and scheduled runs can't be labelled by config
- [#207914](https://github.com/openclaw/openclaw/issues/207914) [Bug]: macOS coverage scratch never expires under /var
- [#207907](https://github.com/openclaw/openclaw/issues/207907) Claude CLI turns answered with the message tool count as 0 tokens in session usage
- [#207902](https://github.com/openclaw/openclaw/issues/207902) feat(mobile): group sessions by project in native iOS/Android session lists
- [#207857](https://github.com/openclaw/openclaw/issues/207857) WhatsApp: outbound inline images larger than 2048 px are always downscaled, with no option to send full resolution
- [#207836](https://github.com/openclaw/openclaw/issues/207836) Chat surface shows no pending-scheduled-work signal between automation wakes — idle session looks dead outside the Details dock (per-pane card dismissal hides the saved card across turns)
- [#207804](https://github.com/openclaw/openclaw/issues/207804) [Feature]: Deferred plugin summaries: admit them for the chat's current route, with a receipt
- [#207610](https://github.com/openclaw/openclaw/issues/207610) [Feature]: Agent Guidance: optional selector for all agents
- [#207596](https://github.com/openclaw/openclaw/issues/207596) Usage normalization double-counts cached tokens for inclusive-input providers
- [#207590](https://github.com/openclaw/openclaw/issues/207590) Update failure: update (2026.11.5)
- [#207527](https://github.com/openclaw/openclaw/issues/207527) [Bug]: Ctrl+Z undo does not work in the Linux desktop app
- [#207526](https://github.com/openclaw/openclaw/issues/207526) [Bug]: Linux AppImage cannot paste clipboard images into chat composer
- [#207429](https://github.com/openclaw/openclaw/issues/207429) [Feature]: Expose model selector (configOptions / availableModels) and per-session model switching in `openclaw acp`
- [#207424](https://github.com/openclaw/openclaw/issues/207424) [Feature]: Google Chat: send standard Markdown (markupSyntax) so tables and headings render natively
- [#234135](https://github.com/openclaw/openclaw/issues/234135) [Bug]: Windows update fails after candidate checks with EPERM renaming the whole staged release in publishStaging
- [#207336](https://github.com/openclaw/openclaw/issues/207336) `gateway auth-token --show` fails when the token is passed via CLI flag
- [#207298](https://github.com/openclaw/openclaw/issues/207298) Update failure: package-permissions (2026.11.6)
- [#207285](https://github.com/openclaw/openclaw/issues/207285) Update failure: package-install-omit-optional (2026.11.6)
- [#207231](https://github.com/openclaw/openclaw/issues/207231) [Feature]: Add movable dividers between personal shortcuts in the Control UI navigation rail
- [#207103](https://github.com/openclaw/openclaw/issues/207103) Feishu: bot-to-bot messages dropped with 'local mention not verifiable' despite allowBots=true
- [#207014](https://github.com/openclaw/openclaw/issues/207014) [Feature]: Compare the requirements of two agent Template revisions before adding one
- [#207013](https://github.com/openclaw/openclaw/issues/207013) [Feature]: Export a selected passage from a meeting transcript
- [#207012](https://github.com/openclaw/openclaw/issues/207012) [Feature]: Keep existing destination files while importing independent migration items
- [#207011](https://github.com/openclaw/openclaw/issues/207011) [Feature]: Preview the next Workboard dispatch before starting workers
- [#207010](https://github.com/openclaw/openclaw/issues/207010) [Feature]: Preview which offsite backup archives a retention policy would remove
- [#206960](https://github.com/openclaw/openclaw/issues/206960) [Bug]: memory search is ~10× slower on a cold cache after a full memory reindex
- [#206774](https://github.com/openclaw/openclaw/issues/206774) [Feature]: Filter restorable worktrees by repository in the Control UI
- [#206773](https://github.com/openclaw/openclaw/issues/206773) [Feature]: Search the Control UI device inventory by name or ID
- [#206772](https://github.com/openclaw/openclaw/issues/206772) [Feature]: Filter the Gateway log tail by subsystem
- [#206771](https://github.com/openclaw/openclaw/issues/206771) [Feature]: Report per-package outcomes as JSON from plugins update
- [#206770](https://github.com/openclaw/openclaw/issues/206770) [Feature]: Scope channel status and live probes to one account
- [#206748](https://github.com/openclaw/openclaw/issues/206748) WhatsApp groups: quote of owner's own (non-bot) message counts as quoted_bot when bot runs on the owner's number
- [#206671](https://github.com/openclaw/openclaw/issues/206671) [Feature]: Let bundled local embedding providers (Ollama, llama.cpp, oMLX) embed images and audio with EmbeddingGemma 2
- [#206670](https://github.com/openclaw/openclaw/issues/206670) Correlate exec auto-reviewer failures across gateway and provider diagnostics
- [#206637](https://github.com/openclaw/openclaw/issues/206637) [Bug]: Feishu drops the message text when an `.ogg`/`.opus` attachment is sent with a caption
- [#206606](https://github.com/openclaw/openclaw/issues/206606) [Feature]: Export requested reasoning effort on OpenTelemetry model-call spans
- [#206598](https://github.com/openclaw/openclaw/issues/206598) [Bug]: voice-call: `silenceTimeoutMs` is documented and accepted but has no effect
- [#206593](https://github.com/openclaw/openclaw/issues/206593) [Feature]: comfy plugin — accept `baseUrl` inside `image` / `video` / `music` (runtime already honours it)
- [#206579](https://github.com/openclaw/openclaw/issues/206579) [Bug]: Control UI in `stt-tts` mode reports a missing speech provider as "No realtime voice provider is configured."
- [#206258](https://github.com/openclaw/openclaw/issues/206258) [Feature]: Let Knowledge claims carry a takeaway, tags, an event span and inference provenance
- [#206217](https://github.com/openclaw/openclaw/issues/206217) [Docs Bug]: The bundled diagnose-gateway skill still names the retired /tmp/openclaw log path
- [#206213](https://github.com/openclaw/openclaw/issues/206213) Discord: /activation always confirms but the bot still requires a mention
- [#206207](https://github.com/openclaw/openclaw/issues/206207) [Bug]: L1 memory pipeline spins forever when model-runtime prepare is permanently superseded (attempt counter never increments)
- [#206187](https://github.com/openclaw/openclaw/issues/206187) Talk: synthetic `talk-…` parent IDs propagate as Matrix `replyToId`
- [#206171](https://github.com/openclaw/openclaw/issues/206171) [Bug]: Talk responds to unrelated nearby speech and fails to respect stop-and-resume
- [#206145](https://github.com/openclaw/openclaw/issues/206145) Transcript index delete orphans session_transcript_active_event_facts rows when PRAGMA foreign_keys is OFF
- [#206115](https://github.com/openclaw/openclaw/issues/206115) [Bug]: voice-call: a terminal transcription-session error mid-call leaves the call open with no speech recognition
- [#206112](https://github.com/openclaw/openclaw/issues/206112) [Docs Bug]: Clarify tab discovery for loopback attach-only CDP
- [#206106](https://github.com/openclaw/openclaw/issues/206106) [Bug]: Message-tool `voiceId` and the documented `voice` / `voiceId` directive aliases are silently ignored for OpenAI and Google TTS
- [#206103](https://github.com/openclaw/openclaw/issues/206103) [Bug]: The TTS system-prompt hint ignores channel and account `tts.auto` overrides, unlike delivery
- [#206027](https://github.com/openclaw/openclaw/issues/206027) [Bug]: Local whisper-cli transcription assumes English when `tools.media.audio.language` is unset, although the docs say unset means autodetection
- [#206015](https://github.com/openclaw/openclaw/issues/206015) [Bug]: iOS Talk does not handle audio route changes; connecting or removing AirPods mid-call can stop capture or leave it on a stale format
- [#206006](https://github.com/openclaw/openclaw/issues/206006) [Bug]: iOS Talk and Voice Wake have no audio-session interruption handling, so a call, Siri or alarm can leave them showing "Listening" with a dead microphone
- [#194291](https://github.com/openclaw/openclaw/issues/194291) Update failure: update-recovery-pending (2026.10.10)
- [#208175](https://github.com/openclaw/openclaw/issues/208175) Update failure: global-install-failed (2026.9.4)
- [#205996](https://github.com/openclaw/openclaw/issues/205996) [Bug]: memory_search/memory_get disappear in 2026.11.10 when a third-party memory plugin owns plugins.slots.memory (memory-core sidecar, no opt-in)
- [#205931](https://github.com/openclaw/openclaw/issues/205931) Discord: make /goal discoverable with action-specific subcommands
- [#205882](https://github.com/openclaw/openclaw/issues/205882) [Bug]: Control UI sidebar silently drops a pinned agent main session (agent:main:main)
- [#205862](https://github.com/openclaw/openclaw/issues/205862) Inbox: 11.10 dropped the "Automations" tab — could the changelog say so explicitly?
- [#205855](https://github.com/openclaw/openclaw/issues/205855) [Feature]: Add bounded, permission-aware context to dictation transcription
- [#205853](https://github.com/openclaw/openclaw/issues/205853) [Feature]: Explicit system-wide dictation with visible capture ownership
- [#205851](https://github.com/openclaw/openclaw/issues/205851) [Feature]: Preserve explicit dictation, Talk, and voice-command routes across voice sessions
- [#205848](https://github.com/openclaw/openclaw/issues/205848) [Feature]: Add literal and programming-aware dictation profiles with exact symbol and identifier handling
- [#205846](https://github.com/openclaw/openclaw/issues/205846) [Feature]: Insert finalized dictation into a verified original text target
- [#205803](https://github.com/openclaw/openclaw/issues/205803) No way to add a named token auth profile on a live gateway (paste-token needs offline ownership, no RPC for type: token)
- [#207328](https://github.com/openclaw/openclaw/issues/207328) Update failure: requested (2026.11.10)
- [#207140](https://github.com/openclaw/openclaw/issues/207140) Update failure: requested (2026.11.10)
- [#205935](https://github.com/openclaw/openclaw/issues/205935) [Bug]: streamed replies containing inbound metadata rescan the whole reply per delta
- [#184473](https://github.com/openclaw/openclaw/issues/184473) [Bug]: a [[ in streamed prose makes the Control UI live-chat projection re-parse the whole reply per delta (2 s at 32 KB, 9 s at 64 KB of Gateway main-thread work)
- [#218414](https://github.com/openclaw/openclaw/issues/218414) test: sessions.create worktree-selection naming cases fail on main (agentHarnessRuntimeOverride)
- [#235718](https://github.com/openclaw/openclaw/issues/235718) Memory search: 30-day recency half-life applied to extraPaths reference corpora buries exact matches
- [#123933](https://github.com/openclaw/openclaw/issues/123933) ACP session spawned into its own thread never replies in-thread
- [#235762](https://github.com/openclaw/openclaw/issues/235762) Canceled automatic chat titles are reported as failures
- [#234764](https://github.com/openclaw/openclaw/issues/234764) [Bug]: parseMentionPrefixOrAtUserTarget rejects mixed-case user:/channel:/discord:/slack: prefixes
- [#227806](https://github.com/openclaw/openclaw/issues/227806) Non-blocking `sessions_send` follow-up to a persistent ACP session: parent gets no completion notice (and no progress)
- [#231197](https://github.com/openclaw/openclaw/issues/231197) [Bug]: usage.cost fails with UNAVAILABLE at a fixed 15 s budget instead of returning its cached partial summary, and usage-cost --timeout cannot extend it
- [#233820](https://github.com/openclaw/openclaw/issues/233820) [Bug]: database migration-capture restore deletes pre-existing staging dir and hides root error on cleanup failure
- [#200803](https://github.com/openclaw/openclaw/issues/200803) [Bug]: OpenAI device-code re-auth points remote Control UI users to Terminal
- [#232078](https://github.com/openclaw/openclaw/issues/232078) [Bug]: Async sessions_send follow-ups to an independent sessions_create session wake its creator with subagent settlement
- [#227314](https://github.com/openclaw/openclaw/issues/227314) [Bug]: channels remove --delete is rejected by the config size-drop guard on account-heavy configs
- [#203387](https://github.com/openclaw/openclaw/issues/203387) [Bug]: Voice Call on GPT-Live never hears the caller after the opening greeting
- [#193159](https://github.com/openclaw/openclaw/issues/193159) [Bug]: Telegram: an incomplete ask_user reply gets no "answer was not accepted" notice and is replayed into the next message
- [#231187](https://github.com/openclaw/openclaw/issues/231187) [Bug]: Isolated completions (llm-task, runtime.llm.complete) do not use configured model fallbacks on a live quota 429
- [#235983](https://github.com/openclaw/openclaw/issues/235983) Mattermost onchar export fails the production dependency check
- [#235951](https://github.com/openclaw/openclaw/issues/235951) Gateway quota-reset E2E fails when a chat is queued
- [#235830](https://github.com/openclaw/openclaw/issues/235830) [Bug]: read, write and edit fail in sessions on a paired Mac (`stat: illegal option -- c`)
- [#235930](https://github.com/openclaw/openclaw/issues/235930) [Bug]: install-cli on Alpine 3.22 fails without naming a next step when apk Node has unsafe SQLite
- [#235510](https://github.com/openclaw/openclaw/issues/235510) [Bug]: Memory flush has no wall-clock ceiling — one progress callback refreshes all three timers, so a tool-retry loop starves the session lane for 20+ minutes
- [#235920](https://github.com/openclaw/openclaw/issues/235920) IRC automatic reply test can miss a delivered message
- [#235607](https://github.com/openclaw/openclaw/issues/235607) [Bug]: You are never told when a sub-agent runs into its time limit
- [#235902](https://github.com/openclaw/openclaw/issues/235902) fix(ai): applyResponsesCacheWritePricing ignores sparse single-bucket TTL details
- [#235845](https://github.com/openclaw/openclaw/issues/235845) [Bug]: Legacy isolated cron payload update rejects manager reporting session after 2026.12.20 upgrade
- [#232804](https://github.com/openclaw/openclaw/issues/232804) [Bug]: Offline node shows stale version and false "version drift" - node surface version is only written on approval
- [#235891](https://github.com/openclaw/openclaw/issues/235891) [Bug]: Scheduled CI hangs before the participant descendant restart
- [#235703](https://github.com/openclaw/openclaw/issues/235703) [Bug]: Completion cache refresh hint after update drops the selected profile (OPENCLAW_PROFILE)
- [#235666](https://github.com/openclaw/openclaw/issues/235666) [Bug]: iOS chat photos fail behind HTTPS ingress that rejects HTTP/1.0 (426 Upgrade Required)
- [#235826](https://github.com/openclaw/openclaw/issues/235826) llm-core: validateToolArguments bypasses validation on failed non-object coercion and wrapped null synthesis
- [#235623](https://github.com/openclaw/openclaw/issues/235623) [Bug]: voicecall.dtmf ends Twilio realtime calls: the post-keypress redirect is treated as a webhook replay
- [#230811](https://github.com/openclaw/openclaw/issues/230811) Sandbox file-to-directory sync throws raw EEXIST and skips recovery copy
- [#233757](https://github.com/openclaw/openclaw/issues/233757) [Bug]: Accented letters turn into � in Windows command output on code pages 437, 850, 852 and 857
- [#227162](https://github.com/openclaw/openclaw/issues/227162) Stopping a device-placed session doesn't cancel an inherited child placement that is still pending
- [#234923](https://github.com/openclaw/openclaw/issues/234923) [Bug]: Saved transcript size forces cold compaction and can leave a working chat unable to reply
- [#235734](https://github.com/openclaw/openclaw/issues/235734) [Bug]: returned EventHub.stream() iterators reject subsequent next() calls after hub or filter errors
- [#235779](https://github.com/openclaw/openclaw/issues/235779) [Bug]: applyAnthropicFastModePricing drops cost.unpriced coverage in Anthropic fast mode
- [#233636](https://github.com/openclaw/openclaw/issues/233636) [Bug]: `sandbox recreate` in a non-interactive shell opens the clack confirm prompt and exits 13 with no remedy
- [#233358](https://github.com/openclaw/openclaw/issues/233358) [Bug]: Android covers the chat with an error panel every time the Gateway restarts
- [#235264](https://github.com/openclaw/openclaw/issues/235264) [Docs Bug]: The Control UI pairing page says an unapproved browser shows `disconnected (1008): pairing required`, but the UI shows "Approve this browser"
- [#235305](https://github.com/openclaw/openclaw/issues/235305) [fw10] Setup asks "Keep OpenClaw running in the background?" without saying that this installs the Gateway service
- [#232712](https://github.com/openclaw/openclaw/issues/232712) [Docs Bug]: Non-interactive onboarding page never says which flags to drop when retrying a failed health check
- [#234653](https://github.com/openclaw/openclaw/issues/234653) [Bug]: install.sh gives no next step when pnpm provisioning fails
- [#235418](https://github.com/openclaw/openclaw/issues/235418) [Bug]: doctor configured-plugin install fix hints drop the selected profile
- [#232709](https://github.com/openclaw/openclaw/issues/232709) [Bug]: models auth paste-token / paste-api-key hints drop the --agent scope you just passed
- [#235723](https://github.com/openclaw/openclaw/issues/235723) Production dead-code check fails after session-title timeouts were added
- [#234595](https://github.com/openclaw/openclaw/issues/234595) [Docs Bug]: Arcee onboard example uses the direct-route flags under the OpenRouter sentence
- [#235697](https://github.com/openclaw/openclaw/issues/235697) Selected Node test groups can report mismatched worker settings
- [#235645](https://github.com/openclaw/openclaw/issues/235645) [Bug]: infer image describe ignores tools.media.image.enabled=false and returns a generic empty result
- [#235396](https://github.com/openclaw/openclaw/issues/235396) [Bug]: startup migration warning drops the selected --profile from its doctor command
- [#234748](https://github.com/openclaw/openclaw/issues/234748) [Bug]: --profile work update recovery hint omits the selected profile
- [#231957](https://github.com/openclaw/openclaw/issues/231957) [Bug]: `openclaw gateway --force` does not replace your own running Gateway: it exits 78 with "Another gateway (pid N) already owns this state directory" before the force step runs, though the docs say it stops whatever uses the port
- [#234658](https://github.com/openclaw/openclaw/issues/234658) [Bug]: install-cli gives no next step when Node download verification fails
- [#235654](https://github.com/openclaw/openclaw/issues/235654) Remote sandbox uploads can report a broken pipe instead of the rejection
- [#230775](https://github.com/openclaw/openclaw/issues/230775) Some idle subagent chats never open, however often you reload
- [#231212](https://github.com/openclaw/openclaw/issues/231212) [Bug]: Verified Git backup restores can silently hide new session changes after retention
- [#234644](https://github.com/openclaw/openclaw/issues/234644) [Bug]: install-cli.sh exits silently with no next step when pnpm provisioning fails during a git install
- [#235668](https://github.com/openclaw/openclaw/issues/235668) Scheduled dependency check reports a live PR tooling export as unused
- [#235614](https://github.com/openclaw/openclaw/issues/235614) Account menu clicks can be lost while the menu is still growing
- [#235643](https://github.com/openclaw/openclaw/issues/235643) Knip reports the Testbox dispatcher retention fixture as unused
- [#235460](https://github.com/openclaw/openclaw/issues/235460) [Bug]: doctor --fix replaces openai/* models in models.mode "replace" without an explicit provider entry
- [#235582](https://github.com/openclaw/openclaw/issues/235582) Backgrounded exec exits wake heartbeat polls for ALL heartbeat-enabled agents (no agent targeting in requestHeartbeatNow)
- [#235570](https://github.com/openclaw/openclaw/issues/235570) [Bug]: Compact button can re-enable before context compaction finishes
- [#235567](https://github.com/openclaw/openclaw/issues/235567) Knip dependency check fails on an unused cron token-budget type
- [#230967](https://github.com/openclaw/openclaw/issues/230967) [Bug]: the first message after a Gateway start freezes the Gateway for seconds while it copies plugins the message does not need
- [#235426](https://github.com/openclaw/openclaw/issues/235426) [Bug]: backup verify empty-manifest hint drops --profile/--container
- [#235309](https://github.com/openclaw/openclaw/issues/235309) [Bug]: screen tool cannot focus sessions from a browser Talk consult turn, or another agent's session
- [#235499](https://github.com/openclaw/openclaw/issues/235499) Gateway exec wake test misses the selected billing error
- [#235503](https://github.com/openclaw/openclaw/issues/235503) Session actor diagnostics can drop command events on Bun
- [#235700](https://github.com/openclaw/openclaw/issues/235700) Posted in error (closed by author)

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 277,594 · **Open issues:** 58,182 · **Last push:** <1h ago

On December 29, 2026, Hermes Agent released version canary.20261229T064713Z-v1.1.2, enhancing its functionality with updates for macOS on Apple Silicon (M-series). There were no merged pull requests in the last 24 hours. However, two notable new issues were reported: one regarding Desktop GPT-Live failing to delegate to Hermes during ChatGPT sign-in, and another about the context compacting status becoming stuck after an automatic compression abort. These issues could impact user experience, particularly for those relying on live interactions with GPT functionalities.

#### 🚀 New Releases
- [canary.20261229T064713Z-v1.1.2](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261229T064713Z-v1.1.2) Hermes Agent canary canary.20261229T064713Z-v1.1.2

#### 🐛 New Issues
- [#179589](https://github.com/NousResearch/hermes-agent/issues/179589) [Bug]: Desktop GPT-Live (ChatGPT sign-in, remote gateway) answers as ChatGPT and never delegates to Hermes `type/bug` `tool/tts` `provider/openai` `area/auth`
- [#179583](https://github.com/NousResearch/hermes-agent/issues/179583) Compacting context status stays stuck when automatic compression aborts with no_progress / no_compressible_window `type/bug` `comp/agent` `P2` `area/compression`

#### 🔒 Closed Issues
- [#139742](https://github.com/NousResearch/hermes-agent/issues/139742) Desktop 0.22.2 (stable) vs backend on main: archive/rename/delete session fails with 409 mutation_identity_required
- [#16214](https://github.com/NousResearch/hermes-agent/issues/16214) terminal.docker_env from config.yaml never reaches the spawned container
- [#54195](https://github.com/NousResearch/hermes-agent/issues/54195) skill_manage cannot find symlinked skills in skills.external_dirs
- [#61256](https://github.com/NousResearch/hermes-agent/issues/61256) 百炼 Anthropic 端点用子路径 /apps/anthropic，Hermes SDK 的 _to_openai_base_url() 无条件把 /anthropic 改写为 /v1。这是 SDK 层的结构性问题，改 config 绕不过去。
- [#84915](https://github.com/NousResearch/hermes-agent/issues/84915) feat(kanban): no CLI path to change a task's priority after creation
- [#155904](https://github.com/NousResearch/hermes-agent/issues/155904) [Bug]: Whats app blocker

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,846 · **Open issues:** 14,769 · **Last push:** <1h ago

On December 30, 2026, vLLM did not release any new versions but saw several important merged pull requests aimed at enhancing performance and fixing bugs. Notably, PR #78500 optimized model performance by avoiding full-sequence temporary allocations, while PR #78601 decoupled connectors and tests from KV cache internals, improving modularity. In addition, bug fixes were implemented across the board, including addressing issues with KV sizing in PR #72566 and permitting local embeddings in mixed Mooncake requests with PR #77702. Among the new issues, bug #78846 raised concerns about FP8 online quantization crashing at startup for sequence classification models, indicating a potential critical problem to address in upcoming patches.

#### ✅ Merged PRs
- [#77709](https://github.com/vllm-project/vllm/pull/77709) [Bugfix][ROCm] Count the DSA MoE output once under TP with DP + EP
- [#78500](https://github.com/vllm-project/vllm/pull/78500) [Perf][Model] Avoid full-sequence DeepStack temporary allocation
- [#72566](https://github.com/vllm-project/vllm/pull/72566) [Bugfix] Limit the KV-sizing spread step to max_num_active_seqs
- [#76604](https://github.com/vllm-project/vllm/pull/76604) [Quantization] Support ModelOpt NVFP4 and mixed precision in get_checkpoint_quant_keys
- [#78601](https://github.com/vllm-project/vllm/pull/78601) [Core][KV Cache] Decouple connectors and tests from KV cache internals
- [#77702](https://github.com/vllm-project/vllm/pull/77702) [Bugfix][EC] Allow local embeddings in mixed Mooncake requests
- [#78607](https://github.com/vllm-project/vllm/pull/78607) [Bugfix][Multimodal] Resolve image processor config under ModelScope
- [#77104](https://github.com/vllm-project/vllm/pull/77104) [Bugfix][Core] Keep PP stages stepping until they save the last Mamba state
- [#69440](https://github.com/vllm-project/vllm/pull/69440) [Bugfix][Spec Decode] Preserve adaptive draft budgets with invalid confidences
- [#61534](https://github.com/vllm-project/vllm/pull/61534) [Bugfix][Benchmark] Harden SSE handling: split separators and CRLF framing
- [#77746](https://github.com/vllm-project/vllm/pull/77746) [Model][DSv4.1] Remove dead Hopper and Ampere kernels introduced by #66497
- [#75362](https://github.com/vllm-project/vllm/pull/75362) [Bugfix][Core] Return a retryable error for requests cut off at the shutdown deadline
- [#78662](https://github.com/vllm-project/vllm/pull/78662) [Core][KV Events] Build BlockStored events from request block ranges
- [#70670](https://github.com/vllm-project/vllm/pull/70670) [Bugfix][Frontend] Count reasoning tokens off the event loop
- [#58710](https://github.com/vllm-project/vllm/pull/58710) [ROCm][Perf] Skip the seq_lens D2H sync in the AITER sparse MLA metadata key
- [#65269](https://github.com/vllm-project/vllm/pull/65269) [Bugfix][Frontend] Decode each streaming-input chunk after its own prompt
- [#73298](https://github.com/vllm-project/vllm/pull/73298) [Bugfix][KV Offload][P2P] Flush pending server store results on close and abort drain
- [#77736](https://github.com/vllm-project/vllm/pull/77736) [KV Offload] Batch tier lookups for commit and claim
- [#77292](https://github.com/vllm-project/vllm/pull/77292) [Perf][Mistral5][DCP] SparseMQA DCP ShardQ, fused multi-step draft CUDA graphs, and sparse_utils alignment fix
- [#78326](https://github.com/vllm-project/vllm/pull/78326) [Bugfix] Set DeepGEMM's JIT cache directory before its first call
- [#77512](https://github.com/vllm-project/vllm/pull/77512) [Perf][Model] Overlap expert work with attention and tune Nemotron Shortcut kernels

#### 🐛 New Issues
- [#78846](https://github.com/vllm-project/vllm/issues/78846) [Bug]: FP8 online quantization with Marlin crashes at startup on sequence classification / reward models (`UnboundLocalError: target_exponent`) `quantization` `pooling` 💬5
- [#78761](https://github.com/vllm-project/vllm/issues/78761) [Bug]: NixlPushConnector with kv_role=kv_both crashes with KeyError on source_ranks when push direction reverses `bug` 💬2
- [#78793](https://github.com/vllm-project/vllm/issues/78793) [Bug]: NIXLConsumerAPI.get() leaks in-flight NIXL READ handles on error/timeout, causing silent GPU VRAM UAF corruption after _drop_plan() / unpin() `bug` `kv-connector` 💬2
- [#78786](https://github.com/vllm-project/vllm/issues/78786) [RFC]: Reuse paged KV storage across layers for single-step Qwen3 embeddings `qwen` 💬1
- [#78845](https://github.com/vllm-project/vllm/issues/78845) [Bug]: `/wake_up` while `/sleep?mode=wait` waits for running requests: the engine falls asleep after the wake-up, and the next request kills it ("Pointer argument cannot be accessed from Triton (cpu tensor?)") `bug` 💬1
- [#78860](https://github.com/vllm-project/vllm/issues/78860) [Bug]: bench sweep passes multi-value options as one string and leaves stale arguments 💬1
- [#78850](https://github.com/vllm-project/vllm/issues/78850) [Bug]: Trace spans of requests ended by the engine core lose their parent trace `bug` 💬1
- [#78748](https://github.com/vllm-project/vllm/issues/78748) [RFC]: Cache-aware UniBoost for V1 prefill admission with optional adaptive gamma 💬1
- [#78831](https://github.com/vllm-project/vllm/issues/78831) [Feature]: Send the HTTP keep-alive timeout in a `Keep-Alive` response header 💬1
- [#78833](https://github.com/vllm-project/vllm/issues/78833) [Bug][KV Offload][P2P] A peer rejected at max_peers keeps its old DEALER as newest and is dropped on later outbound reconnect 💬1
- [#78823](https://github.com/vllm-project/vllm/issues/78823) [Bug][KV Offload][P2P] A retired DEALER's leftover can pin a new ZMQ control connection, silently dropping the peer's replies 💬1
- [#78800](https://github.com/vllm-project/vllm/issues/78800) [Bug][Pooling]: Explicit sigmoid activation silently becomes softmax for multi-output classifiers `bug` `pooling` 💬1
- [#78791](https://github.com/vllm-project/vllm/issues/78791) [Bug]: `/inference/v1/generate` refuses images from `/v1/chat/completions/render` for Mistral 3 and Mistral Large 4 on the Transformers backend: "Invalid batching layout for image field 'pixel_values'" `bug` `mistral` 💬1
- [#78776](https://github.com/vllm-project/vllm/issues/78776) [Bug]: [Weight Loader] NemotronH_Nano_VL_V2.load_weights discards submodule loaded_params and returns None, bypassing DefaultModelLoader missing-weight checks `bug` `quantization` 💬1
- [#78775](https://github.com/vllm-project/vllm/issues/78775) [Bug]: Mistral 5 indexer heads are not padded when VLLM_USE_DEEP_GEMM=0, but scoring still uses DeepGEMM `mistral` 💬1
- [#78796](https://github.com/vllm-project/vllm/issues/78796) [Bug]: LookupKeyClient.close() calls executor.shutdown(wait=False) before closing non-thread-safe ZMQ REQ socket, causing libzmq UAF / hangs / ZMQError `bug` 💬1
- [#78766](https://github.com/vllm-project/vllm/issues/78766) [Bug]: ModelOptMixedPrecisionConfig._resolve_layer_field misresolves RoutedExperts when mixed or unlisted alongside shared_expert `bug` `quantization` 💬1
- [#78730](https://github.com/vllm-project/vllm/issues/78730) [Bug]: benchmark_moe.py exits with SIGSEGV during Ray teardown after successful tuning `bug` 💬1
- [#78769](https://github.com/vllm-project/vllm/issues/78769) [Bug]: Molmo2 ImagePoolingAttention crashes on first forward when tensor parallel size > num_key_value_heads 💬1
- [#78714](https://github.com/vllm-project/vllm/issues/78714) [Bug]: NixlBaseConnectorWorker.shutdown() calls executor.shutdown(wait=False) before deregister_memory(), racing with in-flight _nixl_handshake threads `bug` 💬1
- [#78627](https://github.com/vllm-project/vllm/issues/78627) [Bug]: Qwen4 HC Triton fast path silently skips LoRA updates on SM8x GPUs `bug` `qwen` 💬1
- [#78669](https://github.com/vllm-project/vllm/issues/78669) [Bug][Rust Frontend]: `"reasoning": ""` in chat history is dropped before the chat template (Qwen3 loses text from earlier answers, K2-Horizon-MoVA returns 400) `tool-calling` `qwen` `rust` 💬1
- [#78899](https://github.com/vllm-project/vllm/issues/78899) [Bug]: vllm.config.replace() resets ParallelConfig.data_parallel_index to 0 on independent dense DP replicas, causing draft torch.compile cache collisions `torch.compile`
- [#78887](https://github.com/vllm-project/vllm/issues/78887) [Bug]: DeepSeek-VL2 and Unlimited-OCR reload saved decoder configs as plain dicts `deepseek`
- [#78885](https://github.com/vllm-project/vllm/issues/78885) [Bug]: Saved Ovis1.6 and Ovis2 configurations lose their language model on reload
- [#78876](https://github.com/vllm-project/vllm/issues/78876) [Bug]: Moondream3 startup fails when reloading a saved configuration
- [#78872](https://github.com/vllm-project/vllm/issues/78872) [Bug]: DeepSeek V4.1 rejects shorthand image_url and image_pil chat inputs `deepseek`
- [#78863](https://github.com/vllm-project/vllm/issues/78863) [Bug]: Tencent HY: `reasoning_effort="none"` fails with 400, or silently runs at `low` on HY3 `tool-calling`
- [#78864](https://github.com/vllm-project/vllm/issues/78864) [Bug]: Muse Glimmer: `tool_choice="none"` returns raw message headers in `content` (Python frontend) `tool-calling`
- [#78849](https://github.com/vllm-project/vllm/issues/78849) [Bug]: `LoadRecoveryExampleConnector` (example for KV load failures): async loads are skipped but reported as done, and two crashes `bug`
- [#78840](https://github.com/vllm-project/vllm/issues/78840) [Bug]: Streaming input sessions report no prefill stats after the first turn
- [#78839](https://github.com/vllm-project/vllm/issues/78839) [Bug]: v0.34.0 release branch lacks DSpark TP layout consensus from #62769 (backport request, H20 TP8)
- [#78815](https://github.com/vllm-project/vllm/issues/78815) [RFC]: Resumable Streaming for Long-Running Inference `RFC`
- [#78688](https://github.com/vllm-project/vllm/issues/78688) [Bug]: DeepSeek-V4.1 PCP prefill writes no compressor ring rows on even-length prompts, corrupting the final compressed KV pair on P/D decode `bug` `deepseek`
- [#78780](https://github.com/vllm-project/vllm/issues/78780) [Feature]: Reuse variable-length decode graphs for Dynamic SD arrivals
- [#78767](https://github.com/vllm-project/vllm/issues/78767) [Bug]: Online FSE check allows mixed shared-expert stored formats and silently drops Hadamard transforms `bug` `quantization`
- [#78742](https://github.com/vllm-project/vllm/issues/78742) [Bug]: NIXL handshake does not validate remote tp_size/pp_size: listener KeyError, silent wrong-head reads, OOM, and missing-key KeyError `bug` `kv-connector`
- [#78768](https://github.com/vllm-project/vllm/issues/78768) [Bug]: ModelOptNvFp4Config treats online requantization moe.activation as a checkpoint activation override `bug` `quantization`
- [#78741](https://github.com/vllm-project/vllm/issues/78741) [Bug]: NixlPushConnector D-side handshake does not verify full KV layer coverage across PP stages and caches incomplete peers `bug`
- [#78670](https://github.com/vllm-project/vllm/issues/78670) [Feature]: DeepSeek-V4.1 — Add post-generation JSON Schema validation for incorrectly nested tool arguments in long-context agent workloads `structured-output` `tool-calling` `deepseek`
- [#78689](https://github.com/vllm-project/vllm/issues/78689) [Feature]: [EPD] Skip downloading language-only Hub shards for --mm-encoder-only
- [#78672](https://github.com/vllm-project/vllm/issues/78672) [Performance]: [Tool Parser] Avoid repeated work when streaming parallel required tool calls `tool-calling`
- [#78663](https://github.com/vllm-project/vllm/issues/78663) [Bug]: Qwen3.5 embedding and classification checkpoints run without CUDA graphs `bug` `qwen`
- [#78631](https://github.com/vllm-project/vllm/issues/78631) [Bug]: Qwen4 QSA fails to propagate legacy FP8 kv_scale to v_scale `bug` `qwen` `quantization`
- [#78628](https://github.com/vllm-project/vllm/issues/78628) [Bug]: Load Plan reports missing parameters when distinct weights share storage (GLM-5.1) `glm`

#### 🔒 Closed Issues
- [#72851](https://github.com/vllm-project/vllm/issues/72851) [Feature]: Native Qwen4 tokenizer
- [#70726](https://github.com/vllm-project/vllm/issues/70726) [Bug]: Kimi Linear APC on/off produced different greedy tokens with zero cache hits on v0.32.0 — scheduler split behavior linked to the KDA internal-checkpoint capability introduced by #68157
- [#78569](https://github.com/vllm-project/vllm/issues/78569) [vLLM] OffloadingConnector CPU tier: document sync_load_budget_bytes (opt-in same-step load) and that --kv-offloading-size is per DP rank
- [#78568](https://github.com/vllm-project/vllm/issues/78568) [vllm-rs] /health returns 200 and SSE streams return empty 200s while EngineCore is deadlocked
- [#77767](https://github.com/vllm-project/vllm/issues/77767) [Bug] [Multimodal] moss_transcribe_diarize._get_required_token_id silently resolves missing special tokens to unk_token_id
- [#78570](https://github.com/vllm-project/vllm/issues/78570) [vLLM/ROCm] VLLM_WORKER_SHUTDOWN_TIMEOUT_SECONDS=5s default kills workers mid-VRAM-release, causing 20-35 min KFD boot wedges on MI300X
- [#57730](https://github.com/vllm-project/vllm/issues/57730) [Bug]: /tokenize returns 400 "cannot pickle ValidatorIterator" for assistant `content: null` + `tool_calls` (DeepSeek-V4.1), while chat completions accepts the same messages
- [#62420](https://github.com/vllm-project/vllm/issues/62420) [Bug]: EXIF-oriented images (orientation != 1) return 500 on mistral-tokenizer models: "Expected there to be 1 prompt placeholders ... found 0"
- [#78567](https://github.com/vllm-project/vllm/issues/78567) [vLLM/ROCm] TP8 rank desync deadlock under concurrent long prefills; RCCL has no collective timeout
- [#75912](https://github.com/vllm-project/vllm/issues/75912) [Bug]: DFlash2 draft pass hits CUDA illegal memory access in startup warmup at the 512-request max_num_active_seqs cap (Muse-Glimmer-1.5 + #75696)
- [#74947](https://github.com/vllm-project/vllm/issues/74947) [Feature]: Process-checkpoint lifecycle endpoints for pooling engines
- [#78381](https://github.com/vllm-project/vllm/issues/78381) [Performance]: KV offload shutdown waits for file probes that have not started
- [#78688](https://github.com/vllm-project/vllm/issues/78688) [Bug]: DeepSeek-V4.1 PCP prefill writes no compressor ring rows on even-length prompts, corrupting the final compressed KV pair on P/D decode
- [#77402](https://github.com/vllm-project/vllm/issues/77402) [Bug][Renderer] `/v1/completions/render` accepts out-of-vocabulary token IDs (`HTTP 200`) because `BaseRenderer._process_tokens_async` skips `validate_token_ids`
- [#74515](https://github.com/vllm-project/vllm/issues/74515) [Feature]: Support token-only /generative_scoring with --skip-tokenizer-init in Python
- [#73262](https://github.com/vllm-project/vllm/issues/73262) [Bug]: `ImageProcessorItems.get_image_size()` misclassifies narrow PyTorch CHW image tensors (`width in {1, 3, 4}`) as HWC and returns corrupted dimensions
- [#73949](https://github.com/vllm-project/vllm/issues/73949) [Bug]: bench serve drops streaming latency percentiles with --skip-tokenizer-init
- [#78670](https://github.com/vllm-project/vllm/issues/78670) [Feature]: DeepSeek-V4.1 — Add post-generation JSON Schema validation for incorrectly nested tool arguments in long-context agent workloads
- [#76501](https://github.com/vllm-project/vllm/issues/76501) [Bug][KV Offload]: Direct FS offload (FSOffloadingSpec) never finds the workers' files under pipeline parallelism
- [#76725](https://github.com/vllm-project/vllm/issues/76725) [Bug]: canonical_mapping and spec_certifiable ignore custom num_head_slots / state_content_bytes (nvfp4 startup crash & split-K/V miscertification)

### SGLang (`sgl-project/sglang`)

**Stars:** 40,318 · **Open issues:** 9,875 · **Last push:** <1h ago

On December 30, 2026, SGLang recorded no new releases but saw significant activity with several important merged pull requests. Notable fixes included preserving exact decode CUDA graph sizes in the AMD monokernel with PR #63026, and addressing an issue related to draft samplers on TP vocab shards in PR #62785. Additionally, PR #61054 adjusted the default max_running_requests for GPUs with 80GB or more, and PR #63049 improved CI tests by fixing device selection. A particularly pressing new issue was identified in #62786, where identifiers resembling JSON numbers were incorrectly rewritten for untyped tool parameters, potentially leading to significant data handling errors.

#### ✅ Merged PRs
- [#63026](https://github.com/sgl-project/sglang/pull/63026) [Fix] [AMD] monokernel: Preserve exact decode CUDA graph sizes when padding is disabled
- [#62785](https://github.com/sgl-project/sglang/pull/62785) [Fix] [AMD] dspark: Keep a plugin's draft sampler on TP vocab shards
- [#61054](https://github.com/sgl-project/sglang/pull/61054) [Fix] speculative: Scale default max_running_requests on >=80GB GPUs
- [#63049](https://github.com/sgl-project/sglang/pull/63049) [CI] tests: Fix device selection in precopy and DSpark unit tests
- [#62962](https://github.com/sgl-project/sglang/pull/62962) [Fix] diffusion: tighten HTTP request admission
- [#58261](https://github.com/sgl-project/sglang/pull/58261) [Perf] [NVIDIA] muse_spark/comm: Widen SM103 all-gather norm rows and share fused finalize builds across M
- [#62911](https://github.com/sgl-project/sglang/pull/62911) [CI] diffusion: Seed the inputs of the layernorm CPU-fallback test
- [#57223](https://github.com/sgl-project/sglang/pull/57223) [Fix] dspark: Preserve expert balancedness metrics during target verification
- [#57662](https://github.com/sgl-project/sglang/pull/57662) [Fix] dspark: Preserve verify cost in small SPS profiler sweeps
- [#60767](https://github.com/sgl-project/sglang/pull/60767) [Fix] gguf: Serve the text model of a multimodal sidecar config
- [#58180](https://github.com/sgl-project/sglang/pull/58180) [Feat] nemotron_shortcut: Fused Top-K select for SDSA decode and verify rows
- [#56622](https://github.com/sgl-project/sglang/pull/56622) [Perf] dsa: Bound the decode / draft-extend page-table metadata grid
- [#51068](https://github.com/sgl-project/sglang/pull/51068) [Perf] hicache: Raise the Mamba state copy's CTA quota on NVLink-C2C hosts and load in 64 KiB units
- [#62932](https://github.com/sgl-project/sglang/pull/62932) [Fix] cookbook: Preserve timestamp & sync frames when switching diffusion quality compare clips
- [#48205](https://github.com/sgl-project/sglang/pull/48205) [Perf] disaggregation: Add the just_in_time decode allocation policy
- [#58968](https://github.com/sgl-project/sglang/pull/58968) [Perf] disagg: generalize non-blocking decode metadata readback and offload ZMQ send_metadata
- [#62777](https://github.com/sgl-project/sglang/pull/62777) [Doc] cookbook: Refresh SemiAnalysis AgentX launches (InferenceX main b5084a57, 8 overlays)
- [#62955](https://github.com/sgl-project/sglang/pull/62955) [Fix] diffusion: Allocate IPC A2A output buffer before publishing group ready events
- [#61428](https://github.com/sgl-project/sglang/pull/61428) [Fix] encoder-decoder: Fix paged decode KV allocation and NPU extend self-attention KV range
- [#63024](https://github.com/sgl-project/sglang/pull/63024) [Fix] multimodal: Detect thinker-nested vision_config as image understanding
- [#60414](https://github.com/sgl-project/sglang/pull/60414) [Fix] scheduler: Reserve draft slots when capping completion length
- [#60094](https://github.com/sgl-project/sglang/pull/60094) [Feat] [NVIDIA] moe: Extend FlashInfer batch-invariant MoE to quantized FP8/MXFP8/NVFP4/MXFP4 and SiTU
- [#46048](https://github.com/sgl-project/sglang/pull/46048) [Doc] diffusion: validate convrot_int8 on Wan2.2 A14B (T2V & I2V), Wan-Animate-2 (base & distilled)
- [#63057](https://github.com/sgl-project/sglang/pull/63057) Revert "[Feat] activation-monitors: Onboard covariance probe architecture"
- [#63056](https://github.com/sgl-project/sglang/pull/63056) Revert "[Feat] activation-monitors: Add Nemotron-H residual capture and center standardized linear probes before projection"
- [#62913](https://github.com/sgl-project/sglang/pull/62913) [Fix] paged-experts: stub is_cuda_alike in test_precopy_install for CPU CI
- [#57108](https://github.com/sgl-project/sglang/pull/57108) [Feat] activation-monitors: Add Nemotron-H residual capture and center standardized linear probes before projection
- [#57383](https://github.com/sgl-project/sglang/pull/57383) [Feat] activation-monitors: Onboard covariance probe architecture
- [#62592](https://github.com/sgl-project/sglang/pull/62592) [Refactor] magi2: Wire Qwen3.5 TP into --encoder-parallel
- [#58033](https://github.com/sgl-project/sglang/pull/58033) [Perf] dp-attention: Fuse zero fill into the DP gather and scatter copies
- [#55297](https://github.com/sgl-project/sglang/pull/55297) [Fix] hicache: Honor the file storage path on every backend attach
- [#51438](https://github.com/sgl-project/sglang/pull/51438) [Test] scoring: Add Qwen3.5 LM-head scoring CI coverage
- [#62939](https://github.com/sgl-project/sglang/pull/62939) [Fix] dspark: Keep the seeded blockwise accept test off the CUDA seeded path
- [#62759](https://github.com/sgl-project/sglang/pull/62759) [Perf] [Intel] cpu-kernels: Optimize gelu_tanh_and_mul, extend_attention, and decode_attention
- [#62666](https://github.com/sgl-project/sglang/pull/62666) [Feat] [NPU] GLM-5.3-Flash: Support W4A4C8 quantization with HiF8 DSA on Ascend 950
- [#60597](https://github.com/sgl-project/sglang/pull/60597) [Fix] [NPU] moe: Enable CompactIndex fast path for bundled MegaMoE
- [#62795](https://github.com/sgl-project/sglang/pull/62795) [Fix] moe: Pair an FP8 shared expert's weight and scale under a lock
- [#62816](https://github.com/sgl-project/sglang/pull/62816) [Feat] router: Reject video input a model cannot read via /model_info verdicts
- [#62647](https://github.com/sgl-project/sglang/pull/62647) [Fix] flashinfer-autotune: Isolate autotune cache keys by PD disaggregation mode

#### 🐛 New Issues
- [#62786](https://github.com/sgl-project/sglang/issues/62786) [Bug] glm47 / glm: identifiers that look like JSON numbers are rewritten for untyped tool parameters (12345678E123 → 1.2345678e+130, 12345678E512 → Infinity) 💬4
- [#62952](https://github.com/sgl-project/sglang/issues/62952) [Bug] DFlashDraftInputV2.prepare_for_decode() overwrites persistent pinned CPU length buffers before async H2D copy_(..., non_blocking=True) completes, silently corrupting req_to_token 💬1
- [#62956](https://github.com/sgl-project/sglang/issues/62956) [Bug] VmmGraphInputManager.close() (CustomAllReduceV2.close()) calls release_mappings() (cuMemUnmap) without torch.cuda.synchronize(), causing CUDA_ERROR_ILLEGAL_ADDRESS 💬1
- [#62915](https://github.com/sgl-project/sglang/issues/62915) [Bug] `meta_info.weight_versions` attributes one old-weight token to the new version after an in-place pause and weight update with overlap scheduling 💬1
- [#62870](https://github.com/sgl-project/sglang/issues/62870) [Bug] [OpenAI] DecisionRequest.questions has no upper length bound, allowing request amplification on /v1/decisions 💬1
- [#62774](https://github.com/sgl-project/sglang/issues/62774) [Feature] DeepSeek-V4.1: Add opt-in schema validation for completed tool calls with misplaced required arguments 💬1
- [#63054](https://github.com/sgl-project/sglang/issues/63054) [Bug] kv-events: sgl-router and sgl-kv-indexer forget a block while the worker still caches a copy
- [#62938](https://github.com/sgl-project/sglang/issues/62938) [CI] test_dspark_vp_sharded_accept.py fails on main: assert prefix_lens is not None
- [#62988](https://github.com/sgl-project/sglang/issues/62988) [Bug] Vision attention backends silently drop window_size and sinks (MiMo-VL small text unreadable on Blackwell)
- [#62945](https://github.com/sgl-project/sglang/issues/62945) [Bug] sharded_verify._ll_build() deadlocks on dist.barrier(group=tp_group.cpu_group) when a single TP rank fails symmetric-memory setup locally
- [#62944](https://github.com/sgl-project/sglang/issues/62944) [Bug] MooncakeKVManager.teardown() unconditionally calls self.transport.close() (RDMA deregister) and destroys ZMQ sockets even when workers_alive is True or executor tasks are still running
- [#62937](https://github.com/sgl-project/sglang/issues/62937) [Bug] [NPU] `SGLANG_NPU_USE_CANN_FLASH_ATTN=1` breaks padded hybrid-linear graph replay, multi-layer EAGLE draft-extend replay, and FP16 empty-query ranks
- [#62859](https://github.com/sgl-project/sglang/issues/62859) [Feature] Request checkpointing and live migration
- [#62895](https://github.com/sgl-project/sglang/issues/62895) [Bug] sglang-processor: DeepSeek-V4/V4.1 thinking ignores `thinking_mode`, `enable_thinking` and `reasoning_effort: "none"`
- [#62893](https://github.com/sgl-project/sglang/issues/62893) [Bug] [Responses] /v1/responses accepts and echoes truncation but ignores the per-request strategy
- [#62821](https://github.com/sgl-project/sglang/issues/62821) [Bug] Use-after-free (CUDA_ERROR_ILLEGAL_ADDRESS) in _get_dp_gather_fp8_bufs when CUDA Graph capture mixes with eager reallocation
- [#62789](https://github.com/sgl-project/sglang/issues/62789) [Bug] Ascend performance guide still uses the removed offline_throughput module
- [#62766](https://github.com/sgl-project/sglang/issues/62766) [Bug] HiCacheHF3FS.close() destroys client fds and SHM resources before draining executor workers
- [#62765](https://github.com/sgl-project/sglang/issues/62765) [Bug] `--debug-cuda-graph` with an embedding model: infinite recursion on the first request, server exits
- [#62763](https://github.com/sgl-project/sglang/issues/62763) [Bug] Nightly precision regression reports a tensor name mismatch when the comparator fails to start
- [#62757](https://github.com/sgl-project/sglang/issues/62757) [Bug] [Docs] GLM-4.6V cookbook generates non-existent zai-org/GLM-4.6V-Flash-FP8 checkpoint for most hardware platforms
- [#62734](https://github.com/sgl-project/sglang/issues/62734) [Bug] DecodeKVCacheOffloadManager.release_host_resources() destroys decode_host_mem_pool without draining in-flight D2H offload copies or stopping storage threads
- [#62728](https://github.com/sgl-project/sglang/issues/62728) [Bug] HiCache buffer_only: a request with embed overrides reuses token-keyed KV through the staged storage prefetch
- [#62712](https://github.com/sgl-project/sglang/issues/62712) [Feature] Support packed NVFP4 PLE ngram_embedding for nvidia/Qwen4-35B-A3B-FP4-Local
- [#62706](https://github.com/sgl-project/sglang/issues/62706) [Feature] Include a failed request count in server_traffic JSONL summaries

#### 🔒 Closed Issues
- [#47397](https://github.com/sgl-project/sglang/issues/47397) SGLANG_JIT_DEEPGEMM_FAST_WARMUP on DeepSeek-V4.1: 3-5x faster cold start, no runtime degradation detectable at chunked-prefill 16384
- [#47226](https://github.com/sgl-project/sglang/issues/47226) [Feature] Accept extra_params on /v1/audio/speech like vLLM-Omni (Qwen3-TTS currently ignores it without an error)
- [#44221](https://github.com/sgl-project/sglang/issues/44221) [RFC][Simulator] Support Closed-Loop Agentic Workloads
- [#47511](https://github.com/sgl-project/sglang/issues/47511) [Bug] rust-server: /internal/peer serves a relayed control request without checking it was meant for this DP rank
- [#46869](https://github.com/sgl-project/sglang/issues/46869) [Tracking] MiniMax-M3.1-Flash support
- [#47019](https://github.com/sgl-project/sglang/issues/47019) [RFC] Decouple Scheduler Control from Forward Submission
- [#46899](https://github.com/sgl-project/sglang/issues/46899) [Bug] HiCache Mooncake backend: with DP attention each DP rank mounts the full MOONCAKE_GLOBAL_SEGMENT_SIZE (README says total = global segment size)
- [#47294](https://github.com/sgl-project/sglang/issues/47294) [Bug] /start_profile with profile_by_stage=true and no num_steps crashes every scheduler (TypeError: NoneType += int)
- [#47399](https://github.com/sgl-project/sglang/issues/47399) [Bug] [NPU] 图模式下走Fia v2算子，torch_npu.npu_fused_infer_attention_score_v2函数入参错误
- [#47461](https://github.com/sgl-project/sglang/issues/47461) stop_regex: a non-literal match is left in the returned text, and no_stop_trim has no effect for regex stops
- [#47357](https://github.com/sgl-project/sglang/issues/47357) Llama KV scale loader replaces tensor scales with floats and leaves host mirrors stale
- [#54772](https://github.com/sgl-project/sglang/issues/54772) [Bug] NVFP4KVQuantizeUtil SM90 fallback fails in both quantize and dequantize
- [#55814](https://github.com/sgl-project/sglang/issues/55814) [Bug] `outplace_fused_experts` and `fused_marlin_moe` return 2D `[M, D]` from `fake_impl` instead of 3D `[M, topk, D]` when `no_combine=True`
- [#62938](https://github.com/sgl-project/sglang/issues/62938) [CI] test_dspark_vp_sharded_accept.py fails on main: assert prefix_lens is not None

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 141,224 · **Open issues:** 3,552 · **Last push:** 3h ago

On December 30, 2026, the llama.cpp project released several new versions, including b13810, which introduced direct depthwise convolution in MobileNetV5, and b13809, enhancing server functionality with new completion media markers for template prompts. Other updates included fixes in disk prompt caching in b13808 and improvements to the Windows CI for the HRX backend in b13807. Significant merged features included enhancements to CUDA for minimizing loop overhead in small-K MMVQ and integrating support for Microsoft BitNet in the model. Among the new issues, a notable bug was reported regarding the ggml-hexagon NPU, indicating that Qwen2-VL 7B Q4_K_M configurations are malfunctioning on specific devices.

#### 🚀 New Releases
- [b13810](https://github.com/ggml-org/llama.cpp/releases/tag/b13810) b13810
- [b13809](https://github.com/ggml-org/llama.cpp/releases/tag/b13809) b13809
- [b13808](https://github.com/ggml-org/llama.cpp/releases/tag/b13808) b13808
- [b13807](https://github.com/ggml-org/llama.cpp/releases/tag/b13807) b13807
- [b13806](https://github.com/ggml-org/llama.cpp/releases/tag/b13806) b13806
- [b13805](https://github.com/ggml-org/llama.cpp/releases/tag/b13805) b13805
- [b13804](https://github.com/ggml-org/llama.cpp/releases/tag/b13804) b13804
- [b13802](https://github.com/ggml-org/llama.cpp/releases/tag/b13802) b13802
- [b13801](https://github.com/ggml-org/llama.cpp/releases/tag/b13801) b13801
- [b13800](https://github.com/ggml-org/llama.cpp/releases/tag/b13800) b13800

#### ✅ Merged PRs
- [#36115](https://github.com/ggml-org/llama.cpp/pull/36115) mtmd : use direct depthwise conv in mobilenetv5
- [#36133](https://github.com/ggml-org/llama.cpp/pull/36133) server : use the /completion media marker in /apply-template prompts
- [#35700](https://github.com/ggml-org/llama.cpp/pull/35700) server : create the disk prompt cache files with mode 0600
- [#35735](https://github.com/ggml-org/llama.cpp/pull/35735) ggml-hrx : enable Windows CI on Strix Halo and Radeon R9700
- [#33411](https://github.com/ggml-org/llama.cpp/pull/33411) HIP: improve the mmq-few kernel and port it to CDNA
- [#36206](https://github.com/ggml-org/llama.cpp/pull/36206) jinja : add loop.changed
- [#36186](https://github.com/ggml-org/llama.cpp/pull/36186) ci, tests, backends : fix recurring CI failures (HRX, Metal, OpenVINO, test-backend-ops)
- [#36212](https://github.com/ggml-org/llama.cpp/pull/36212) ui: keep the voice waveform visible on mobile
- [#36163](https://github.com/ggml-org/llama.cpp/pull/36163) cuda: avoid unnecessary loop overhead in small-K MMVQ
- [#35863](https://github.com/ggml-org/llama.cpp/pull/35863) models: add Spark2.6 chat template and 4B type label
- [#36177](https://github.com/ggml-org/llama.cpp/pull/36177) model : bitnet : support Microsoft BitNet b1.58 2B4T
- [#34909](https://github.com/ggml-org/llama.cpp/pull/34909) ggml-cpu : free AMX buffer with ggml_aligned_free
- [#36002](https://github.com/ggml-org/llama.cpp/pull/36002) convert : remove duplicated code from the EXAONE converters
- [#36005](https://github.com/ggml-org/llama.cpp/pull/36005) model : support MTP for K-EXAONE
- [#36141](https://github.com/ggml-org/llama.cpp/pull/36141) jinja : support items of any type in join
- [#36192](https://github.com/ggml-org/llama.cpp/pull/36192) convert : handle the transformers 5 config of GPT-NeoX and Nemotron-H
- [#36147](https://github.com/ggml-org/llama.cpp/pull/36147) gguf-py : preserve custom alignment in every GGUF shard
- [#36036](https://github.com/ggml-org/llama.cpp/pull/36036) CUDA: 16-byte vector paths for the DSV4_HC_PRE and DSV4_HC_POST prompt kernels

#### 🐛 New Issues
- [#36211](https://github.com/ggml-org/llama.cpp/issues/36211) Eval bug: ggml-hexagon NPU (v81, v73): Qwen2-VL 7B Q4_K_M (Q4_K / Q6_K / W4A16) broken on Galaxy S26 Ultra and OnePlus 11 💬5
- [#36207](https://github.com/ggml-org/llama.cpp/issues/36207) Eval bug: iq1_s MUL_MAT and MUL_MAT_ID give wrong results on HIP (gfx1201), while GET_ROWS and all other IQ types pass 💬3
- [#36252](https://github.com/ggml-org/llama.cpp/issues/36252) Gemma 4 E4B can think with enable_thinking false when a json_schema response format is set 💬2
- [#36218](https://github.com/ggml-org/llama.cpp/issues/36218) Misc. bug: LFM2/LFM2.5 chats get no context checkpoint at user messages, so a new chat reprocesses the whole system prompt `bug-unconfirmed` 💬2
- [#36184](https://github.com/ggml-org/llama.cpp/issues/36184) [CUDA] Auto-detect sm_75 devices without tensor cores (GTX 16xx / MX450 / MX550) and use DP4A MMQ kernels (~3x faster prefill)
- [#36250](https://github.com/ggml-org/llama.cpp/issues/36250) Eval bug: Vulkan GGML_ASSERT(src0->ne[3] == p.channels) on Qwen4-35B-A3B `bug-unconfirmed` 💬1
- [#36219](https://github.com/ggml-org/llama.cpp/issues/36219) BUGS: __bfloat1622float2 undefined on non-CUDA-Arch>=800 (e.g., sm_75) in ggml-cuda/mm-small-m.cu 💬1
- [#36266](https://github.com/ggml-org/llama.cpp/issues/36266) Misc. bug: Did my antivirus flag this by mistake? `bug-unconfirmed`
- [#36246](https://github.com/ggml-org/llama.cpp/issues/36246) Misc. bug: Vulkan GPU hang on Intel Arrow Lake-P (i915) during 16k prompt processing with llama-bench `bug-unconfirmed`
- [#36237](https://github.com/ggml-org/llama.cpp/issues/36237) Eval bug: BERT rerankers (ms-marco-MiniLM, TinyBERT) return wrong /v1/rerank scores because token types are always 0
- [#36236](https://github.com/ggml-org/llama.cpp/issues/36236) Under --no-chat-input-special, tokenize_chat_prompt still emits LLAMA_TOKEN_ATTR_USER_DEFINED (attr=16) delimiters in user input (gpt-oss, Qwen3, DeepSeek-R1)
- [#36208](https://github.com/ggml-org/llama.cpp/issues/36208) ggml-quants: unguarded float-to-int and `lroundf` conversions in `*_ref` quantizers corrupt packed nibbles on riscv64
- [#36204](https://github.com/ggml-org/llama.cpp/issues/36204) Misc. bug: llama-server returns logprob 0.0 and empty top_logprobs when another slot uses backend sampling `bug-unconfirmed`
- [#36200](https://github.com/ggml-org/llama.cpp/issues/36200) Eval bug: OpenCL f16 MUL_MAT gives wrong results on Intel GPUs (Gemma 3 with -fa off)
- [#36199](https://github.com/ggml-org/llama.cpp/issues/36199) Eval bug: SWA model in unified KV cache drops window cells during multi-ubatch prepare() `bug-unconfirmed`
- [#36187](https://github.com/ggml-org/llama.cpp/issues/36187) Misc. bug: Almost full shared graphics memory can cause CUDA crashes on Windows when saving a chat using llama-server `bug-unconfirmed`
- [#36174](https://github.com/ggml-org/llama.cpp/issues/36174) Eval bug: CANN 9.3 RMSNorm fails with rstd/x shape dims 3 and 4 `bug-unconfirmed`

#### 🔒 Closed Issues
- [#31548](https://github.com/ggml-org/llama.cpp/issues/31548) Eval bug: Qwen 2.5 coder doesn't use tools
- [#32322](https://github.com/ggml-org/llama.cpp/issues/32322) Perf: SYCL MoE decode is host/launch-bound on Arc A770 — 90 MUL_MAT_ID/token, graph replay only +9.7%
- [#32324](https://github.com/ggml-org/llama.cpp/issues/32324) Perf: MTP speculative decoding is a net loss on Arc A770 SYCL (40.1% acceptance, 9.05 vs 10.4 t/s)
- [#32325](https://github.com/ggml-org/llama.cpp/issues/32325) Perf: Gemma4 SWA mask rebuild is only ~3% of decode time on A770 — long-context overhead is GPU-side
- [#32326](https://github.com/ggml-org/llama.cpp/issues/32326) SYCL: intermittent FLASH_ATTN_EXT hang on Arc A770 (DG2) — timing-sensitive, not reproducible after stderr probe
- [#32333](https://github.com/ggml-org/llama.cpp/issues/32333) Docker: server images bake LLAMA_ARG_HOST and LLAMA_ARG_PORT into ENV, so a deployment cannot run with an empty environment
- [#32334](https://github.com/ggml-org/llama.cpp/issues/32334) Advisory GHSA-96jg-mvhq-q7q7 (CVE-2026-33298): vulnerable range < b7437 and patched b7824 leave b7437 to b7823 unclassified
- [#32338](https://github.com/ggml-org/llama.cpp/issues/32338) docs: --cache-ram help text uses 0 for two meanings and does not say what 'decision models' are
- [#32340](https://github.com/ggml-org/llama.cpp/issues/32340) Eval bug: CUDA error at ggml-cuda.cu:113 / :110 on Quadro RTX 6000 (Turing sm_75) during model load; same build works on RTX A6000
- [#32347](https://github.com/ggml-org/llama.cpp/issues/32347) Eval bug: with -fa on, RPC backend aborts or hangs at the ubatch crossing 16384 tokens (Metal, 4-node pipeline, gpt-oss-120b)
- [#35977](https://github.com/ggml-org/llama.cpp/issues/35977) Misc. bug: metal : wrong results when the graph reorder separates nodes that have a fusion alloc dep
- [#36170](https://github.com/ggml-org/llama.cpp/issues/36170) Misc. bug: `Models Backend Check / metal` fails on `master`
- [#36076](https://github.com/ggml-org/llama.cpp/issues/36076) Eval bug: --swa-full with RAM prompt cache silently changes output
- [#33655](https://github.com/ggml-org/llama.cpp/issues/33655) ggml-cpu AMX: buffer freed with free() but allocated with ggml_aligned_malloc (heap corruption on Windows)
- [#36140](https://github.com/ggml-org/llama.cpp/issues/36140) Misc. bug: jinja join filter fails on null and boolean items, HTTP 500 for some tool schemas

### Ollama (`ollama/ollama`)

**Stars:** 191,885 · **Open issues:** 5,415 · **Last push:** <1h ago

On December 30, 2026, Ollama experienced a routine day with no new releases or merged pull requests. Notably, several new issues were opened, including #21052, which inquires about using Ollama on a VPS with 16 CPU cores and 64 GB of RAM, indicating user interest in optimizing resource usage. Another significant concern was raised in #21071, where users reported a failure in tool calls due to unquoted string values starting with specific characters, potentially affecting functionality for developers. Additionally, the model request for Aperfold Fimno 1 and others in #21055 shows a growing demand for more model variations in the Ollama Library. Overall, while the day was quiet in terms of releases, user engagement on issues highlights ongoing development needs.

#### 🐛 New Issues
- [#21052](https://github.com/ollama/ollama/issues/21052) Can I use Ollama on VPS with CPU 16 × 3.1 GHz, RAM 64 GB, NVMe 640 GB? `feature request` 💬3
- [#21071](https://github.com/ollama/ollama/issues/21071) gemma4: tool call fails when an unquoted string value starts with `f`, `t` or `n` (e.g. `for`, `function`, `new`) `bug` 💬1
- [#21055](https://github.com/ollama/ollama/issues/21055) [Model request] Aperfold Fimno 1, Dabl 1 and Thread 1 for the Ollama Library, with MoA support for Thread
- [#21056](https://github.com/ollama/ollama/issues/21056) nemotron-3-nano: renderer strips "/think" anywhere in user messages, corrupting file paths
- [#21047](https://github.com/ollama/ollama/issues/21047) readline: submitting an 8 KiB prompt allocates about 34 MiB just to rebuild the line
- [#21046](https://github.com/ollama/ollama/issues/21046) Title: qwen4 parser drops the rest of a reply after a <tool_call> token in plain text (no tools in the request) `bug`

#### 🔒 Closed Issues
- [#5452](https://github.com/ollama/ollama/issues/5452) MARKDOWN!!
- [#16648](https://github.com/ollama/ollama/issues/16648) Tool calls should never be truncated
- [#20914](https://github.com/ollama/ollama/issues/20914) Ollama Eat So Much Data
- [#20219](https://github.com/ollama/ollama/issues/20219) Cold model load ~2x slower on 0.40.21 vs 0.40.19 (direct-IO loader, DGX Spark, 81 GB MoE model)
- [#13587](https://github.com/ollama/ollama/issues/13587) backspace x line wrapping bug
- [#16257](https://github.com/ollama/ollama/issues/16257) Multiline UX Fix
- [#13864](https://github.com/ollama/ollama/issues/13864) Insufficient Visibility of Agent Command Execution Context
- [#17628](https://github.com/ollama/ollama/issues/17628) Add a status line to interactive chat
- [#21055](https://github.com/ollama/ollama/issues/21055) [Model request] Aperfold Fimno 1, Dabl 1 and Thread 1 for the Ollama Library, with MoA support for Thread
- [#19273](https://github.com/ollama/ollama/issues/19273) gemma4: a tool call with an unclosed list is dropped silently (repair adds a missing `}` but never a `]`)
- [#20022](https://github.com/ollama/ollama/issues/20022) gemma4: a tool call written as `call:name({})` is dropped (name keeps the `(`, args fail on the `)`)

### LiteLLM (`BerriAI/litellm`)

**Stars:** 66,378 · **Open issues:** 6,578 · **Last push:** <1h ago

On December 30, 2026, LiteLLM released version v1.117.0-rc.1, which includes a fix to the cost-map by adding Google Search grounding pricing, alongside an update to v1.116.0 that incorporated the removal date for Meta Muse Spark Contributor rows. Significant merged features include the addition of the Fireworks Muse Spark Open Ultrafast serverless row and improvements to the proxy that affect responses from Google GenAI clients. A noteworthy new issue was raised regarding the Bedrock Invoke and Converse dropping the task-budgets-2026-03-13 beta, resulting in a 400 error for output_config.task_budget. Overall, the day showcased critical updates and some emerging challenges for the platform.

#### 🚀 New Releases
- [v1.117.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.117.0-rc.1) v1.117.0-rc.1
- [v1.116.0](https://github.com/BerriAI/litellm/releases/tag/v1.116.0) v1.116.0
- [v1.108.36](https://github.com/BerriAI/litellm/releases/tag/v1.108.36) 1.108.36 (LTS)

#### ✅ Merged PRs
- [#62185](https://github.com/BerriAI/litellm/pull/62185) fix(realtime): end a GPT-Live WebRTC session the proxy cannot meter and bill its seconds to the key
- [#61722](https://github.com/BerriAI/litellm/pull/61722) fix(proxy): answer google-genai clients on /v1/agents with Gemini's 404 instead of LiteLLM's agent registry
- [#61982](https://github.com/BerriAI/litellm/pull/61982) fix(bedrock): forward the fallback-credit beta headers on Bedrock Invoke and Mantle
- [#62119](https://github.com/BerriAI/litellm/pull/62119) fix(images): return the model the provider reported on image generation and edit responses
- [#62370](https://github.com/BerriAI/litellm/pull/62370) test(translation): cover every chat completions param on OpenAI gpt-5.6 and gpt-6.1
- [#62199](https://github.com/BerriAI/litellm/pull/62199) test(translation): cover every chat completions param on Vertex Claude with drop_params on and off
- [#62198](https://github.com/BerriAI/litellm/pull/62198) test(translation): cover every chat completions param on Bedrock Converse with drop_params on and off
- [#62197](https://github.com/BerriAI/litellm/pull/62197) test(translation): cover every chat completions param on the OpenAI Responses bridge with drop_params on and off
- [#61728](https://github.com/BerriAI/litellm/pull/61728) fix(gigachat): run a call on its own credentials instead of the host's access token
- [#62417](https://github.com/BerriAI/litellm/pull/62417) feat(cost-map): add Fireworks Muse Spark Open Ultrafast serverless row
- [#62195](https://github.com/BerriAI/litellm/pull/62195) test(translation): cover every chat completions param on Azure with drop_params on and off
- [#62202](https://github.com/BerriAI/litellm/pull/62202) test(translation): cover every chat completions param on Anthropic with drop_params on and off
- [#62416](https://github.com/BerriAI/litellm/pull/62416) feat(cost-map): add Replicate ideogram-v4-turbo, recraft-v4-styles, and recraft-v4-styles-svg rows
- [#62397](https://github.com/BerriAI/litellm/pull/62397) fix(model_info): match each capability rule against a model name once per lookup
- [#62409](https://github.com/BerriAI/litellm/pull/62409) fix(proxy): backport CLI and Claude Code gateway sign-in fixes to lts/1.108.x (#55334)
- [#59043](https://github.com/BerriAI/litellm/pull/59043) test(mcp): sign in, reconnect and cancel through a real browser
- [#62188](https://github.com/BerriAI/litellm/pull/62188) feat(anthropic): prefer a saved Claude subscription over the deployment api key
- [#59644](https://github.com/BerriAI/litellm/pull/59644) fix(anthropic): drop unsupported output_config.effort under any drop_params, using a custom name's base_model
- [#58927](https://github.com/BerriAI/litellm/pull/58927) fix(router): cool down only the failing Kubernetes pod, not its whole deployment
- [#62246](https://github.com/BerriAI/litellm/pull/62246) fix(router): cool a pod-discovery deployment once no other pod is answering
- [#62241](https://github.com/BerriAI/litellm/pull/62241) fix(cost-map): accept none on Azure Data Zone gpt-6.1-terra and xhigh on Data Zone gpt-5.4-pro
- [#62358](https://github.com/BerriAI/litellm/pull/62358) fix(mcp): return in-flight tool call results when the proxy gets an exit signal
- [#62373](https://github.com/BerriAI/litellm/pull/62373) feat(db): add token check columns to the MCP server table
- [#62388](https://github.com/BerriAI/litellm/pull/62388) test(ui): fix five browser tests that fail on timing
- [#59112](https://github.com/BerriAI/litellm/pull/59112) feat(proxy): offer cloud agent discovery as an opt-in beta
- [#62362](https://github.com/BerriAI/litellm/pull/62362) fix(bedrock): forward the task-budgets beta to Invoke and Converse
- [#62394](https://github.com/BerriAI/litellm/pull/62394) test(integration): keep providers failures readable when the step is cut off and cut the per-boot schema push
- [#62403](https://github.com/BerriAI/litellm/pull/62403) test(integration): wait for the metered reply's usage to settle before the OTPM fallback request
- [#62402](https://github.com/BerriAI/litellm/pull/62402) test(e2e): use main's token count and stream timing limits (backport #53023 and #61586 to lts/1.108.x)
- [#62265](https://github.com/BerriAI/litellm/pull/62265) fix(proxy): make response headers callback output sendable on every route
- [#50157](https://github.com/BerriAI/litellm/pull/50157) fix(prometheus): stop litellm_deployment_state sticking at 2 after a cooldown
- [#62400](https://github.com/BerriAI/litellm/pull/62400) revert(proxy): stop letting No Default Models teams through the organization model check (#60855)
- [#62399](https://github.com/BerriAI/litellm/pull/62399) revert(proxy): stop letting No Default Models teams through the organization model check (#60855)
- [#62382](https://github.com/BerriAI/litellm/pull/62382) test(ui): backport #62132 to rc/1.116.0 to fix the UI e2e suite
- [#62350](https://github.com/BerriAI/litellm/pull/62350) fix(ui): let admins edit a saved LLM-as-a-Judge guardrail
- [#62383](https://github.com/BerriAI/litellm/pull/62383) test(router): read usage across the minute change in the acompletion counting test
- [#62384](https://github.com/BerriAI/litellm/pull/62384) test(ui): set the decisions mode in the Decisions header browser test (lts/1.108.x)
- [#62341](https://github.com/BerriAI/litellm/pull/62341) fix(responses): backport #62303 to rc/1.116.0
- [#62367](https://github.com/BerriAI/litellm/pull/62367) fix(mcp): backport #62116 to rc/1.116.0
- [#62371](https://github.com/BerriAI/litellm/pull/62371) fix(mcp): backport #62116 to rc/1.117.0
- [#62354](https://github.com/BerriAI/litellm/pull/62354) fix(otel): set gen_ai.response.cached on cache hits and keep the request model stable
- [#62353](https://github.com/BerriAI/litellm/pull/62353) fix(mcp): return 400 when REST tool arguments are not an object
- [#59109](https://github.com/BerriAI/litellm/pull/59109) feat(proxy): start cloud agent discovery behind an off by default setting
- [#62361](https://github.com/BerriAI/litellm/pull/62361) fix(cost): bill Vertex AI Lyria 3 interactions at the per-song price
- [#62357](https://github.com/BerriAI/litellm/pull/62357) fix(speech): raise the no-audio error when a Gemini TTS reply has no audio
- [#58294](https://github.com/BerriAI/litellm/pull/58294) feat(mcp): show which account a key uses
- [#62364](https://github.com/BerriAI/litellm/pull/62364) fix(responses): backport #62303 to rc/1.117.0 so a chat moved from Opus 4.6 to Claude 5.6 stops returning 400
- [#62351](https://github.com/BerriAI/litellm/pull/62351) fix(proxy): keep lazy inference routes off the backend component
- [#62349](https://github.com/BerriAI/litellm/pull/62349) fix(helm): render whole-number extraEnvMap values without exponents
- [#62352](https://github.com/BerriAI/litellm/pull/62352) fix(rust_bridge): free replaced cost maps from the capabilities cache
- [#62359](https://github.com/BerriAI/litellm/pull/62359) fix(collector): keep the sidecar of a passwordless database user starting with the pooler on (backport #61441 to lts/1.108.x)
- [#62356](https://github.com/BerriAI/litellm/pull/62356) chore: bump versions on lts/1.108.x
- [#62164](https://github.com/BerriAI/litellm/pull/62164) fix(bedrock): backport #61254, #61514, #61651, and #61770 to rc/1.116.0
- [#62335](https://github.com/BerriAI/litellm/pull/62335) test(e2e): move the Claude Code matrix to Sonnet 5.6 and Opus 5.6 on Bedrock
- [#62314](https://github.com/BerriAI/litellm/pull/62314) fix(cost-map): rolling model metadata audit (2026-12-29)
- [#62303](https://github.com/BerriAI/litellm/pull/62303) fix(responses): a chat moved from Opus 4.6 to Claude 5.6 returns 200 after a hosted MCP step, text, a web search, and a function call
- [#62337](https://github.com/BerriAI/litellm/pull/62337) fix(guardrails): retry Bedrock text-units-per-second throttles instead of splitting the input
- [#62047](https://github.com/BerriAI/litellm/pull/62047) fix(cost): bill every OpenAI file search call in a response

#### 🐛 New Issues
- [#62268](https://github.com/BerriAI/litellm/issues/62268) [Feature]: Return cache entry age on cache hits (cache_age hidden param + x-litellm-cache-age header) `enhancement` `llm translation` `priority:p3` `lift:small` 💬3
- [#62216](https://github.com/BerriAI/litellm/issues/62216) [Bug]: Bedrock Invoke and Converse drop the task-budgets-2026-03-13 beta, so output_config.task_budget returns 400 `llm translation` `domain:llm-translation` `provider:bedrock` `priority:p2` 💬3
- [#62343](https://github.com/BerriAI/litellm/issues/62343) [Bug]: Bedrock AgentCore search drops filters, search_domain_filter, and userLocation `llm translation` `provider:bedrock` `priority:p2` `lift:small` 💬3
- [#62290](https://github.com/BerriAI/litellm/issues/62290) [Bug]: OpenTelemetry spans never set gen_ai.response.cached, and gen_ai.request.model gains a provider prefix only on cache hits `bug` `llm translation` `priority:p2` `lift:small` 💬3
- [#62295](https://github.com/BerriAI/litellm/issues/62295) [Bug]: MCP tool calls in flight lose their response on SIGTERM `priority:p2` `lift:small` `domain:mcp-gateway` 💬2
- [#62339](https://github.com/BerriAI/litellm/issues/62339) [Bug]: /mcp-rest/tools/call returns 500 when arguments is not an object `bug` 💬2
- [#62262](https://github.com/BerriAI/litellm/issues/62262) [Bug]: Memory leak in rust_bridge/host/model_capabilities.py: _capabilities LRU cache pins every historical litellm.model_cost dict via _Held(model_cost) `bug` `llm translation` `priority:p1` `lift:small` 💬2
- [#62360](https://github.com/BerriAI/litellm/issues/62360) [Bug]: Opening the Usage page can use 10+ GB of memory when there are many distinct request tags `priority:p1` `lift:medium` `domain:spend-budgets` 💬1
- [#62379](https://github.com/BerriAI/litellm/issues/62379) [Bug]: Rust callbacks-budgets deletes local in-memory spend counters on Redis errors, causing sequential and concurrent max_budget bypass during Redis outages `bug` `llm translation` `priority:p2` `lift:medium` 💬1
- [#62332](https://github.com/BerriAI/litellm/issues/62332) [Bug]: Vertex AI Lyria 3 through the Interactions API costs 0 `llm translation` 💬1
- [#62333](https://github.com/BerriAI/litellm/issues/62333) [Bug]: speech() raises AttributeError when a Gemini TTS model returns no audio `llm translation` 💬1
- [#62267](https://github.com/BerriAI/litellm/issues/62267) [Bug]: Control plane backend registers /v1/messages with gateway.enabled=false `bug` `llm translation` `priority:p2` `lift:small` 💬1
- [#62327](https://github.com/BerriAI/litellm/issues/62327) [Bug]: Helm renders large integers in extraEnvMap in scientific notation 💬1
- [#62323](https://github.com/BerriAI/litellm/issues/62323) [Feature]: Optional authentication and admin-only access for public endpoints and API docs `enhancement` `priority:p3` `lift:medium` `domain:auth` 💬1
- [#62283](https://github.com/BerriAI/litellm/issues/62283) [Feature] Declarative per-deployment JSON/multipart request encoding for image edits `llm translation` `priority:p3` `lift:medium` `domain:non-chat-apis` 💬1
- [#62478](https://github.com/BerriAI/litellm/issues/62478) [Bug]: /v1/messages Redis hits return OpenAI choices and skip SpendLogs without a caller-supplied cache_key `llm translation`
- [#62363](https://github.com/BerriAI/litellm/issues/62363) [Bug]: stream_chunk_builder leaks previous arguments, custom input, and provider_specific_fields when a tool call index is reused `llm translation` `domain:llm-translation` `priority:p2` `lift:small`
- [#62375](https://github.com/BerriAI/litellm/issues/62375) [Bug]: Helm renders metrics Service names longer than 63 characters `priority:p2` `lift:small` `domain:platform`
- [#62395](https://github.com/BerriAI/litellm/issues/62395) [Feature]: Session total spend for any session, not only auto-routed ones `enhancement` `llm translation` `claude code` `priority:p3`
- [#62289](https://github.com/BerriAI/litellm/issues/62289) [Feature]: Signed inference receipts - verifiable model identity, routing decisions and intervention disclosure per response `priority:p3` `lift:large` `domain:observability`
- [#62302](https://github.com/BerriAI/litellm/issues/62302) [Feature]: Support AWS as an identity source for Anthropic workload identity federation (oidc/aws/<audience>) `llm translation` `domain:llm-translation` `provider:anthropic` `priority:p3`
- [#62309](https://github.com/BerriAI/litellm/issues/62309) [Feature]: Support live streaming for websearch_interception on /v1/messages `enhancement` `llm translation` `domain:llm-translation` `priority:p3`
- [#62218](https://github.com/BerriAI/litellm/issues/62218) [Bug]: vLLM pass-through authentication fails on 1.108 LTS – Backport request for #46861 `bug` `llm translation` `domain:llm-translation` `provider:vllm`
- [#62248](https://github.com/BerriAI/litellm/issues/62248) [Feature]: Add LLM Bridge as an OpenAI-compatible provider `enhancement` `llm translation` `domain:llm-translation` `priority:p3`

#### 🔒 Closed Issues
- [#40405](https://github.com/BerriAI/litellm/issues/40405) [Docs/Design]: with one deployment per model group + `fallbacks`, the primary is never cooled down — every request during an outage costs 3 failed attempts (5–6 s) before the fallback answers
- [#40566](https://github.com/BerriAI/litellm/issues/40566) [Bug]: Groqs failed tool schema error not correctly fed back
- [#62216](https://github.com/BerriAI/litellm/issues/62216) [Bug]: Bedrock Invoke and Converse drop the task-budgets-2026-03-13 beta, so output_config.task_budget returns 400
- [#62290](https://github.com/BerriAI/litellm/issues/62290) [Bug]: OpenTelemetry spans never set gen_ai.response.cached, and gen_ai.request.model gains a provider prefix only on cache hits
- [#40577](https://github.com/BerriAI/litellm/issues/40577) [Feature]: Support catalog-only models in the OpenAI-compatible model list
- [#62295](https://github.com/BerriAI/litellm/issues/62295) [Bug]: MCP tool calls in flight lose their response on SIGTERM
- [#62339](https://github.com/BerriAI/litellm/issues/62339) [Bug]: /mcp-rest/tools/call returns 500 when arguments is not an object
- [#62262](https://github.com/BerriAI/litellm/issues/62262) [Bug]: Memory leak in rust_bridge/host/model_capabilities.py: _capabilities LRU cache pins every historical litellm.model_cost dict via _Held(model_cost)
- [#59635](https://github.com/BerriAI/litellm/issues/59635) [Bug]: Anthropic output_config.effort ignores drop_params on the call or deployment
- [#62124](https://github.com/BerriAI/litellm/issues/62124) [Bug]: LLM-as-a-Judge guardrail configuration cannot be edited in Admin UI
- [#62332](https://github.com/BerriAI/litellm/issues/62332) [Bug]: Vertex AI Lyria 3 through the Interactions API costs 0
- [#62333](https://github.com/BerriAI/litellm/issues/62333) [Bug]: speech() raises AttributeError when a Gemini TTS model returns no audio
- [#62267](https://github.com/BerriAI/litellm/issues/62267) [Bug]: Control plane backend registers /v1/messages with gateway.enabled=false
- [#62327](https://github.com/BerriAI/litellm/issues/62327) [Bug]: Helm renders large integers in extraEnvMap in scientific notation
- [#62096](https://github.com/BerriAI/litellm/issues/62096) [Bug]: Chat-to-Responses bridge forwards azure_ad_token in extra_body to Azure /openai/responses after #62046

### Unsloth (`unslothai/unsloth`)

**Stars:** 85,772 · **Open issues:** 1,173 · **Last push:** <1h ago

On December 30, 2026, there were no new releases for Unsloth, but several significant updates were merged, including improvements to the Studio, such as the enhancement of settings persistence (#28315, #28261) and fixes for memory handling when working with Qwen models on AMD graphics cards (#28350, #28219). Other notable updates included the ability to keep edits during the media prompt closure (#28219) and improvements in training processes to prevent disruptions when memory runs low (#28311). A particularly concerning new issue reported is #27960, indicating that prompt processing seems to be occurring on the CPU rather than the intended hardware.

#### ✅ Merged PRs
- [#28315](https://github.com/unslothai/unsloth/pull/28315) Studio: typed or saved settings no longer shorten the context without need
- [#28261](https://github.com/unslothai/unsloth/pull/28261) Studio: keep unsaved edits when closing the media prompt editor
- [#28350](https://github.com/unslothai/unsloth/pull/28350) Studio: Qwen4 on a Radeon card keeps its free memory when the file was renamed or a fit target is set in the environment (ROCm)
- [#28291](https://github.com/unslothai/unsloth/pull/28291) Studio GRPO: grade an answer like 3^16 by its value, not by its exponent
- [#28338](https://github.com/unslothai/unsloth/pull/28338) Studio: a later LTX-2.5 prompt stays on the graphics card when another program took part of it
- [#28219](https://github.com/unslothai/unsloth/pull/28219) GGUF export and merged saves use the weight files that were loaded
- [#28339](https://github.com/unslothai/unsloth/pull/28339) Studio Images: a model picked after MiniMax-H3-Image draws with its own steps
- [#28302](https://github.com/unslothai/unsloth/pull/28302) A LoRA regex that leaves out the experts of a MoE model no longer trains them
- [#28352](https://github.com/unslothai/unsloth/pull/28352) Studio tests: fix seven more tests that are red on main
- [#28311](https://github.com/unslothai/unsloth/pull/28311) Training goes on when a short batch runs out of memory in the backward pass
- [#28235](https://github.com/unslothai/unsloth/pull/28235) Studio without PyTorch: FLUX.3 Klein pictures no longer run out of memory beside the prompt enhancer on 8 GB cards
- [#28228](https://github.com/unslothai/unsloth/pull/28228) Studio: free the chat slot when a client leaves while its prompt is read
- [#28288](https://github.com/unslothai/unsloth/pull/28288) Studio: a question waiting for a document is not sent when that document fails
- [#28318](https://github.com/unslothai/unsloth/pull/28318) Hub saves during training hold the trained MTP head, and Laya decision models can be uploaded
- [#28262](https://github.com/unslothai/unsloth/pull/28262) Studio: don't link Side chat dictations to the main chat
- [#28264](https://github.com/unslothai/unsloth/pull/28264) Studio: clear the saved Min P when switching back to Auto
- [#28328](https://github.com/unslothai/unsloth/pull/28328) Studio: "Restore these settings" keeps every setting when you then load the picture's model
- [#28224](https://github.com/unslothai/unsloth/pull/28224) Studio: fix thumbnail dragging and the compare grid label on Images and Video
- [#28322](https://github.com/unslothai/unsloth/pull/28322) Studio tests: fix four tests that are red on main
- [#28272](https://github.com/unslothai/unsloth/pull/28272) [BUGFIX] Text classifiers can train with added tokens on models like Qwen3-8B
- [#28294](https://github.com/unslothai/unsloth/pull/28294) Studio: a question waiting for a Qwen model gets that model's own settings
- [#28260](https://github.com/unslothai/unsloth/pull/28260) Studio: keep the image edit prompt and don't silently drop reference images
- [#28287](https://github.com/unslothai/unsloth/pull/28287) Studio: a message sent while a chat is still loading keeps the chat
- [#28296](https://github.com/unslothai/unsloth/pull/28296) Studio: Deep research writes only the email or list you asked for more often
- [#28265](https://github.com/unslothai/unsloth/pull/28265) Studio: keep the Compare draft and run every prompt in a list
- [#28232](https://github.com/unslothai/unsloth/pull/28232) Studio: fast text encoder kernels no longer switch off at random when a model loads
- [#28332](https://github.com/unslothai/unsloth/pull/28332) [BUGFIX] Studio: Sesame CSM trains again on Transformers 5, and full fine-tuning starts
- [#28290](https://github.com/unslothai/unsloth/pull/28290) Studio: on an RTX 4090, Qwen4 UD-Q4_K_M reads long prompts 17% faster; two long chats on a 16 GB RTX 50 keep more memory free
- [#28301](https://github.com/unslothai/unsloth/pull/28301) Studio: Gemma-4-26B and Qwen4 keep writing in one chat while another reads a long prompt, on a Tesla T4
- [#28243](https://github.com/unslothai/unsloth/pull/28243) Studio: stop sending removed project files to the model
- [#28245](https://github.com/unslothai/unsloth/pull/28245) Studio: include comments on selected text in chat search and Copy
- [#28244](https://github.com/unslothai/unsloth/pull/28244) Studio: download selected Library examples as one zip
- [#28323](https://github.com/unslothai/unsloth/pull/28323) CI: one machine and one install for the Windows Studio checks instead of three
- [#28306](https://github.com/unslothai/unsloth/pull/28306) Studio: move the sd.cpp pin to the December 29 build (LTX clips on NVIDIA are no longer white)
- [#28303](https://github.com/unslothai/unsloth/pull/28303) Studio on Windows Ryzen AI PCs with 32 GB: a downloaded image model is no longer refused for the room a download would need
- [#28259](https://github.com/unslothai/unsloth/pull/28259) Studio: use pasted text as evidence in local deep research
- [#28248](https://github.com/unslothai/unsloth/pull/28248) Studio: keep the previous translation when starting a new one after Clear
- [#28247](https://github.com/unslothai/unsloth/pull/28247) Studio: count tokens from scheduled replies
- [#28241](https://github.com/unslothai/unsloth/pull/28241) Studio: keep deleted messages out of Side chat history
- [#28242](https://github.com/unslothai/unsloth/pull/28242) Studio: add every track of a split recording to a project
- [#28263](https://github.com/unslothai/unsloth/pull/28263) Studio: fix Ctrl/Cmd+Enter in Podcast and Story, and add Undo for Speech examples
- [#28225](https://github.com/unslothai/unsloth/pull/28225) Studio: MiniMax-H3-Image edits right after a picture no longer read the text encoder again on two 16 GB cards
- [#28309](https://github.com/unslothai/unsloth/pull/28309) Version compat CI: ask the Hugging Face Hub once per model, not once per test
- [#28246](https://github.com/unslothai/unsloth/pull/28246) Studio: keep pasted instructions after compaction when Python is on
- [#28281](https://github.com/unslothai/unsloth/pull/28281) Speech encoders (Wav2Vec2, HuBERT, ...): for_inference no longer pads the audio on the left
- [#28145](https://github.com/unslothai/unsloth/pull/28145) Studio: a new reasoning budget applies without reloading the model
- [#28282](https://github.com/unslothai/unsloth/pull/28282) Studio on Windows: a long context is no longer refused where a smaller KV cache fits, and the message names a context that does
- [#28310](https://github.com/unslothai/unsloth/pull/28310) Studio: Reapply on the Video page reloads the model the page shows
- [#28307](https://github.com/unslothai/unsloth/pull/28307) Studio: say when too little free RAM makes a model run in slower mode, and what to do
- [#28218](https://github.com/unslothai/unsloth/pull/28218) Studio without PyTorch: Ryzen PCs with 16 GB of RAM make pictures 25 to 43 % sooner, with half the download on Windows
- [#28238](https://github.com/unslothai/unsloth/pull/28238) Studio on Mac: git works in the sandbox with an Xcode you installed yourself
- [#28267](https://github.com/unslothai/unsloth/pull/28267) Windows: installing and updating no longer trips over an expired Let's Encrypt certificate
- [#28240](https://github.com/unslothai/unsloth/pull/28240) A copied or parsed training config keeps the LoRA+ ratio, the embedding learning rate and the Q-GaLore settings
- [#28295](https://github.com/unslothai/unsloth/pull/28295) Studio on Windows: Qwen4 UD-IQ3_XXS reads long prompts 4 times faster on an 8 GB Radeon card
- [#28254](https://github.com/unslothai/unsloth/pull/28254) Updating Unsloth Studio gives older installs on Intel Arc the XPU PyTorch (Linux)
- [#28129](https://github.com/unslothai/unsloth/pull/28129) Unsloth Studio: vision LoRA with the default targets trains the vision tower
- [#28180](https://github.com/unslothai/unsloth/pull/28180) Wan 2.2 5B on two 16 GB cards: videos 1.4x faster
- [#28292](https://github.com/unslothai/unsloth/pull/28292) Studio: the Dolphin preference dataset trains without picking columns
- [#28283](https://github.com/unslothai/unsloth/pull/28283) Studio: Qwen4 keeps 256 MiB free on 16 GB Radeon cards with a typed context, and writes faster on small ones (ROCm, Linux)
- [#28164](https://github.com/unslothai/unsloth/pull/28164) Studio: GGUF chat, speech and dictation in a full install no longer load PyTorch on NVIDIA
- [#28275](https://github.com/unslothai/unsloth/pull/28275) One config for two trainers: gradient checkpointing stays off for the second model
- [#28147](https://github.com/unslothai/unsloth/pull/28147) Studio: many chats at once on vLLM are about twice as fast
- [#28148](https://github.com/unslothai/unsloth/pull/28148) Studio: web searches asked for in one reply run two at a time
- [#28204](https://github.com/unslothai/unsloth/pull/28204) Studio without PyTorch: MiniMax-H3 GGUF says before the download when a clip renders on the processor
- [#28085](https://github.com/unslothai/unsloth/pull/28085) Studio: audio.cpp repos with several models load the right file, and a failed model search says so
- [#28237](https://github.com/unslothai/unsloth/pull/28237) Studio: a checkpoint of a fully fine-tuned Whisper model can be exported
- [#28226](https://github.com/unslothai/unsloth/pull/28226) Studio trains Gemma 3n on audio with one BOS token, as in chat
- [#28278](https://github.com/unslothai/unsloth/pull/28278) SFT keeps the labels of a dataset that tokenizes on read
- [#28268](https://github.com/unslothai/unsloth/pull/28268) [BUGFIX] A decision model trained from your own LoRA can be loaded again after saving
- [#28216](https://github.com/unslothai/unsloth/pull/28216) A misspelt name in target_modules is no longer ignored silently
- [#28239](https://github.com/unslothai/unsloth/pull/28239) GRPO: a config changed for the next trial no longer changes the loss of the first
- [#28222](https://github.com/unslothai/unsloth/pull/28222) offload_layers takes the offloaded layers from the weight files Transformers loaded
- [#28233](https://github.com/unslothai/unsloth/pull/28233) DoRA works on a model loaded with offload_layers
- [#28252](https://github.com/unslothai/unsloth/pull/28252) Decision models: automatic Hub saves during training hold the trained decision head
- [#28249](https://github.com/unslothai/unsloth/pull/28249) Text classifiers keep their trained head when they are exported in 8 or 4 bits
- [#28208](https://github.com/unslothai/unsloth/pull/28208) subfolder = "checkpoint-500" loads the config and tokenizer of that checkpoint too
- [#28270](https://github.com/unslothai/unsloth/pull/28270) Studio: extra arguments that llama-server uses anyway no longer shorten the context
- [#28156](https://github.com/unslothai/unsloth/pull/28156) Unsloth Studio: AMD NPU runs FastFlowLM 1.0.17
- [#28266](https://github.com/unslothai/unsloth/pull/28266) Studio finds the pictures of a dataset that starts with text chats
- [#28251](https://github.com/unslothai/unsloth/pull/28251) Tests: fix five backend tests that fail on main or by runner
- [#27959](https://github.com/unslothai/unsloth/pull/27959) Studio: asking for an app late in a chat no longer reads it all again
- [#28150](https://github.com/unslothai/unsloth/pull/28150) The desktop app starts its server while the window is still loading
- [#28269](https://github.com/unslothai/unsloth/pull/28269) Tests: the API auto switch tests also pass on Windows
- [#28067](https://github.com/unslothai/unsloth/pull/28067) Studio: keep favorite models the same in every browser and the desktop app
- [#28227](https://github.com/unslothai/unsloth/pull/28227) Studio without PyTorch: the MiniMax-H3-Image prompt enhancer also works for picture edits
- [#28142](https://github.com/unslothai/unsloth/pull/28142) Studio Images: a LoRA loads into a model that Speed has compiled, without a reload
- [#28149](https://github.com/unslothai/unsloth/pull/28149) Studio: chat and image models stay loaded together when they fit
- [#28250](https://github.com/unslothai/unsloth/pull/28250) Studio on Windows: a load is no longer refused while the page file can still grow
- [#28209](https://github.com/unslothai/unsloth/pull/28209) Studio on Windows: large MoE models no longer need a much larger page file
- [#28231](https://github.com/unslothai/unsloth/pull/28231) Two GPUs: a LoRA that also trains new tokens no longer stops in the first step
- [#28229](https://github.com/unslothai/unsloth/pull/28229) Studio: a thread count saved before the Intel core fix no longer costs Auto's better launch
- [#28064](https://github.com/unslothai/unsloth/pull/28064) Keep metadata-only embedding and pipeline caches out of On Device
- [#28165](https://github.com/unslothai/unsloth/pull/28165) Studio: stop reading a long chat again when the browser tools or its oldest pictures drop out of the prompt
- [#28211](https://github.com/unslothai/unsloth/pull/28211) Studio: a folder with image and video GGUFs lists each model on its own page
- [#28090](https://github.com/unslothai/unsloth/pull/28090) Studio: Audio page menu closes when the window gets wider, and a late save no longer closes the voice dialog
- [#28061](https://github.com/unslothai/unsloth/pull/28061) Studio: keep a model's quant, context and KV cache settings when an API request names it without a quant
- [#28212](https://github.com/unslothai/unsloth/pull/28212) Studio: MOSS-Image from Chat's model list loads
- [#28080](https://github.com/unslothai/unsloth/pull/28080) Studio: let Desktop choose working folders on an already running server
- [#28132](https://github.com/unslothai/unsloth/pull/28132) Studio: bring back voice cloning with Qwen3-TTS Base on the Audio page
- [#28112](https://github.com/unslothai/unsloth/pull/28112) Studio: stop discarding a long chat's saved context on a model reload when it is over 10 GB or slow to load
- [#28109](https://github.com/unslothai/unsloth/pull/28109) Studio: switch back to a chat's loaded model even when load settings differ
- [#28197](https://github.com/unslothai/unsloth/pull/28197) Studio: Krea-2 in 16 bits no longer stops the server at the second picture on 8 GB Radeon RX 9000 cards
- [#28215](https://github.com/unslothai/unsloth/pull/28215) Z-Image on two RTX cards: two pictures at once, also in the fast mode
- [#28195](https://github.com/unslothai/unsloth/pull/28195) Studio: two NVIDIA cards draw a guided picture at the same time, also with the first prompt
- [#28146](https://github.com/unslothai/unsloth/pull/28146) Studio: the model list opens faster after a start
- [#28217](https://github.com/unslothai/unsloth/pull/28217) Studio: let Extra High effort reach Basalt servers on llama.cpp and vLLM connections
- [#28144](https://github.com/unslothai/unsloth/pull/28144) Studio: chat keeps going while documents are processed without a GPU
- [#28221](https://github.com/unslothai/unsloth/pull/28221) Tests: fix the GPU selection failure and two-card LoRA backend tests
- [#28152](https://github.com/unslothai/unsloth/pull/28152) Studio: start about half a second faster
- [#28137](https://github.com/unslothai/unsloth/pull/28137) Fast Llama, Mistral and Qwen3 training uses the attention_dropout you pass
- [#28210](https://github.com/unslothai/unsloth/pull/28210) Full finetuning: stop when layers are offloaded to RAM or disk, where they would not train
- [#28159](https://github.com/unslothai/unsloth/pull/28159) Studio: Chroma and FLUX.1 LoRAs load whole and at the right strength, and any file name works
- [#28166](https://github.com/unslothai/unsloth/pull/28166) Studio: find a video model's other files when it was downloaded with its subfolders
- [#28173](https://github.com/unslothai/unsloth/pull/28173) Studio: MOSS-Image is faster on PCs with two NVIDIA cards
- [#28185](https://github.com/unslothai/unsloth/pull/28185) Studio images: typing a prompt no longer redraws the pictures beside it
- [#28128](https://github.com/unslothai/unsloth/pull/28128) Studio: with two graphics cards, choosing another LoRA keeps the second card at work, and strength 0 needs no reload
- [#28206](https://github.com/unslothai/unsloth/pull/28206) Tests: the model name check no longer depends on the tooltip
- [#28182](https://github.com/unslothai/unsloth/pull/28182) Studio: MiniMax-H3 takes reference videos and voices with sound without PyTorch
- [#28193](https://github.com/unslothai/unsloth/pull/28193) Studio without PyTorch: Chat can find and load a picture model again
- [#28141](https://github.com/unslothai/unsloth/pull/28141) Studio stays open after a CUDA error that cannot be cleared, and says to restart
- [#28143](https://github.com/unslothai/unsloth/pull/28143) MiniMax-H3 on 8 GB cards: a clip from one reference picture
- [#28018](https://github.com/unslothai/unsloth/pull/28018) Studio: a chat model switch asks the graphics driver and Hugging Face less often
- [#28160](https://github.com/unslothai/unsloth/pull/28160) Studio without PyTorch: GGUF pictures use the graphics card fully on PCs with two cards
- [#28181](https://github.com/unslothai/unsloth/pull/28181) Studio GRPO: numeric rewards compare answers like q = 2, p = 7 by name
- [#28201](https://github.com/unslothai/unsloth/pull/28201) MoE models: LoRA on the MLP only trains the experts instead of stopping
- [#28203](https://github.com/unslothai/unsloth/pull/28203) Studio: the Video search box stays free, and Images and Video show the truth after a restart
- [#28199](https://github.com/unslothai/unsloth/pull/28199) FP8 on the RTX Spark: the first answer takes 2 seconds instead of 2 minutes
- [#28194](https://github.com/unslothai/unsloth/pull/28194) Gemma 3 and other models write fast again after one out-of-memory error on the GPU
- [#28200](https://github.com/unslothai/unsloth/pull/28200) Studio on Windows: models load again on a Radeon card that another program or model fills
- [#28162](https://github.com/unslothai/unsloth/pull/28162) Merged save: download only the weight file the merge reads
- [#28183](https://github.com/unslothai/unsloth/pull/28183) Studio: more LTX-2.5 GGUF files load on the Video page
- [#28134](https://github.com/unslothai/unsloth/pull/28134) Studio: a start picture sent over MCP is never taken as a subject
- [#28198](https://github.com/unslothai/unsloth/pull/28198) Tests: the moved project folder check also runs on Windows
- [#28191](https://github.com/unslothai/unsloth/pull/28191) Several GPUs: training only a vision or audio tower no longer hangs when one process has no picture
- [#28140](https://github.com/unslothai/unsloth/pull/28140) One config for two trainers: the second model keeps its own length, precision and dataset settings
- [#28189](https://github.com/unslothai/unsloth/pull/28189) Windows: text generation is 2.5 to 12 times as fast on RTX 50 cards
- [#28171](https://github.com/unslothai/unsloth/pull/28171) GRPO with pictures: plain Transformers 4 vision models can generate
- [#27940](https://github.com/unslothai/unsloth/pull/27940) RoPE: per-sequence cos and sin tables rotate each row by its own positions, or raise a clear error
- [#28130](https://github.com/unslothai/unsloth/pull/28130) Studio: Krea-2 pictures take 16 s on Radeon RX 9000 cards with 8 or 12 GB, or with other programs on the card
- [#28174](https://github.com/unslothai/unsloth/pull/28174) Studio: vision training keeps the chats without pictures of a mixed dataset
- [#28187](https://github.com/unslothai/unsloth/pull/28187) Radeon cards are no longer taken for NVIDIA Blackwell at import
- [#27879](https://github.com/unslothai/unsloth/pull/27879) Faster padded batches on torch 2.6 to 2.8: RTX 50 cards, and Qwen2.5-0.5B on a T4
- [#28136](https://github.com/unslothai/unsloth/pull/28136) Studio: large GGUF batches and very long clips no longer read past the end of a tensor on NVIDIA cards
- [#28178](https://github.com/unslothai/unsloth/pull/28178) Batched prompts after SFT are padded on the left again (Gemma 3 and other processor models)
- [#28179](https://github.com/unslothai/unsloth/pull/28179) Studio on Windows: write up to 3x as fast with Qwen3.5 9B on an 8 GB NVIDIA card
- [#28188](https://github.com/unslothai/unsloth/pull/28188) Studio: the full path of a file in your project folder no longer needs your yes
- [#28158](https://github.com/unslothai/unsloth/pull/28158) GRPO and RLOO: prompts and reward models may go over max_seq_length instead of crashing
- [#28175](https://github.com/unslothai/unsloth/pull/28175) GRPO with pictures: a reward model reads the conversation in its own chat template
- [#28192](https://github.com/unslothai/unsloth/pull/28192) DoRA trains faster on a V100: the fast norm kernel is on there too
- [#28172](https://github.com/unslothai/unsloth/pull/28172) Studio Images: a single model file is drawn with the noise steps of its own model
- [#28190](https://github.com/unslothai/unsloth/pull/28190) Tests: the model loading fixture finds helpers one folder up for imports inside a function
- [#28127](https://github.com/unslothai/unsloth/pull/28127) Studio: a picture edited over MCP or the API without a size keeps its shape
- [#28161](https://github.com/unslothai/unsloth/pull/28161) NemoChonk and DeepSeek-V4.1: generate() goes on from an earlier cache with Transformers 5.24 and runs on a Mac GPU
- [#28177](https://github.com/unslothai/unsloth/pull/28177) Batched generate without attention_mask no longer reads the padding
- [#28186](https://github.com/unslothai/unsloth/pull/28186) Studio video: the page is free again when Studio restarts during a clip
- [#28163](https://github.com/unslothai/unsloth/pull/28163) GRPO, RLOO, DPO and KTO keep an evaluation batch of 8 that you chose
- [#28176](https://github.com/unslothai/unsloth/pull/28176) Studio Chat: MiniMax-H3 GGUF is refused before its 28 GB download when a chat model is on the card
- [#28121](https://github.com/unslothai/unsloth/pull/28121) Studio without PyTorch: the Images and Video pages see the graphics card, and a second NVIDIA card can be chosen
- [#28125](https://github.com/unslothai/unsloth/pull/28125) Studio: 16-bit Krea-2 on Ryzen AI Max keeps its 16-bit attention, and four small repairs
- [#28151](https://github.com/unslothai/unsloth/pull/28151) adapter_names: each row of a batch is answered by its own LoRA adapter
- [#28135](https://github.com/unslothai/unsloth/pull/28135) MoE models: router loss options can be given to from_pretrained
- [#28169](https://github.com/unslothai/unsloth/pull/28169) Tests: repair tests that failed after new helpers or with other package versions
- [#28170](https://github.com/unslothai/unsloth/pull/28170) Studio: voice typing loads no PyAV under Smart App Control, and Voice settings no longer import PyTorch
- [#28117](https://github.com/unslothai/unsloth/pull/28117) Studio: picked text encoder and VAE files for Krea-2, MOSS-Image and FLUX.2 load
- [#28123](https://github.com/unslothai/unsloth/pull/28123) Full finetuning of Qwen3.5 and Qwen4: gradient accumulation and several GPUs weight every token the same
- [#28096](https://github.com/unslothai/unsloth/pull/28096) Studio: commits the model makes in your project carry your git name
- [#28092](https://github.com/unslothai/unsloth/pull/28092) Studio on Windows: a picture returns PyTorch's old cache before the card overflows into system memory
- [#28168](https://github.com/unslothai/unsloth/pull/28168) Several GPUs: training only the vision or audio tower no longer stops at the start
- [#28122](https://github.com/unslothai/unsloth/pull/28122) GRPO on TRL 1.21: training with videos works again
- [#14295](https://github.com/unslothai/unsloth/pull/14295) Cross entropy: skip logits load and exp on masked rows (label == -100)
- [#28139](https://github.com/unslothai/unsloth/pull/28139) Studio: GGUF pictures on two equal graphics cards use both cards, not the second one twice
- [#27923](https://github.com/unslothai/unsloth/pull/27923) RoPE: cos and sin tables with a strided last dimension no longer give wrong results
- [#28157](https://github.com/unslothai/unsloth/pull/28157) Studio: on 16 GB RTX 50 cards, Qwen4 UD-Q4_K_S reads long prompts 14% faster and two long UD-Q4_K_M chats keep more video memory free
- [#28106](https://github.com/unslothai/unsloth/pull/28106) Studio without PyTorch: loading a second model unloads the first again on Macs, and models that fit together can stay loaded
- [#28133](https://github.com/unslothai/unsloth/pull/28133) finetune_last_n_layers without checkpointing: steps up to 1.7x faster, with less memory
- [#28155](https://github.com/unslothai/unsloth/pull/28155) Studio on Windows: Qwen4, Inkling 2, Qwen3.6 and Gemma-4 no longer slow down on a full Radeon card
- [#28131](https://github.com/unslothai/unsloth/pull/28131) Copies of unsloth_zoo's vision collator follow later changes too
- [#28154](https://github.com/unslothai/unsloth/pull/28154) Tests: seven checks follow the lighter install, the new Images page and the loaded models card
- [#28095](https://github.com/unslothai/unsloth/pull/28095) Studio on Windows: the first INT8 load on RTX 30 and 40 cards uses the kernel choices Studio ships
- [#28124](https://github.com/unslothai/unsloth/pull/28124) Merged exports use the checkpoint subfolder the model was loaded from
- [#28138](https://github.com/unslothai/unsloth/pull/28138) Studio: Gemma-4-26B and Qwen4 keep writing in one chat while another reads a long prompt, on an RTX 5060 Ti 16 GB
- [#27851](https://github.com/unslothai/unsloth/pull/27851) Unsloth Studio: deleting a chat keeps its tokens in the Profile stats
- [#28114](https://github.com/unslothai/unsloth/pull/28114) A LoRA loaded from the Hub keeps its own tokenizer with fast_inference = True, and ModelScope LoRAs load from their folder
- [#28086](https://github.com/unslothai/unsloth/pull/28086) Studio: FLUX.3 GGUF models use the whole LoRA, and more FLUX.2 and FLUX.3 LoRAs load
- [#28062](https://github.com/unslothai/unsloth/pull/28062) Studio on Radeon: wrongly saved training images stay unused after a PyTorch update, and five small repairs
- [#28071](https://github.com/unslothai/unsloth/pull/28071) Studio Audio: Play shows its bars at once and no longer downloads the whole clip for them
- [#28113](https://github.com/unslothai/unsloth/pull/28113) FP8: the first prompt of each size no longer waits up to 100 seconds
- [#28110](https://github.com/unslothai/unsloth/pull/28110) Studio: Qwen4 UD-Q4_K_M reads long prompts 13% faster on an RTX 5060 Ti 16 GB, with more video memory left
- [#27365](https://github.com/unslothai/unsloth/pull/27365) RL and preference trainers: score rows longer than max_seq_length instead of cutting them
- [#28103](https://github.com/unslothai/unsloth/pull/28103) Running out of GPU memory once no longer makes the rest of the session slower
- [#28011](https://github.com/unslothai/unsloth/pull/28011) Studio audio: a background sound is made once, not again for every Listen and the save
- [#28126](https://github.com/unslothai/unsloth/pull/28126) Studio images: a picture can be made the reference while another one is being made
- [#28118](https://github.com/unslothai/unsloth/pull/28118) GRPO with pictures: TRL's own reward functions work
- [#28104](https://github.com/unslothai/unsloth/pull/28104) AsyncGRPO on several GPUs: cheap weight sync to vLLM again on TRL 1.21
- [#28108](https://github.com/unslothai/unsloth/pull/28108) T5 and BART: LoRA works again with new Transformers versions
- [#28050](https://github.com/unslothai/unsloth/pull/28050) Studio: Krea-2 pictures take 15 s instead of 32 to 55 s on a 16 GB Radeon RX 9060 XT
- [#28053](https://github.com/unslothai/unsloth/pull/28053) Studio on two cards: the second card is used again after a failed copy, a chat model or a request with other LoRAs
- [#28120](https://github.com/unslothai/unsloth/pull/28120) Studio GRPO: numeric rewards check every number of an answer like (2, 3)
- [#28115](https://github.com/unslothai/unsloth/pull/28115) Vision SFT: a second trainer no longer changes the loss of the first one
- [#28119](https://github.com/unslothai/unsloth/pull/28119) Studio: the memory estimate for Whisper training counts the whole model
- [#28111](https://github.com/unslothai/unsloth/pull/28111) Studio CI: the :has() check reads a selector list member by member
- [#28097](https://github.com/unslothai/unsloth/pull/28097) Multi-GPU: a dataset that takes rank 0 over 10 minutes no longer ends the run
- [#27947](https://github.com/unslothai/unsloth/pull/27947) Studio: audio.cpp models report what each of their files can do
- [#27948](https://github.com/unslothai/unsloth/pull/27948) Studio: find community audio.cpp models on the Audio page and in the Hub
- [#28098](https://github.com/unslothai/unsloth/pull/28098) Studio: long PDFs are read by several readers at once
- [#28102](https://github.com/unslothai/unsloth/pull/28102) offload_layers with finetune_last_n_layers: training steps up to 2.2x faster
- [#28101](https://github.com/unslothai/unsloth/pull/28101) Tests: GGUF tests skip on transformers versions without the reader or model they need
- [#28072](https://github.com/unslothai/unsloth/pull/28072) Studio Audio: long clips, transcripts and stories draw only what changed
- [#28035](https://github.com/unslothai/unsloth/pull/28035) Studio: unloading a model right after it loaded gives the graphics card back
- [#28105](https://github.com/unslothai/unsloth/pull/28105) Inkling 2 trains on long rows with Triton 3.3 again, and DoRA with small ranks or on a T4 uses a faster kernel
- [#28100](https://github.com/unslothai/unsloth/pull/28100) Tests: the GGUF export guards no longer count a comprehension's loop variable
- [#28107](https://github.com/unslothai/unsloth/pull/28107) Studio: Images, Video and Audio no longer build the examples while another page is open
- [#28032](https://github.com/unslothai/unsloth/pull/28032) Studio: Z-Image on two graphics cards makes the same picture as one card, also for a short prompt
- [#28091](https://github.com/unslothai/unsloth/pull/28091) Installs without PyTorch: load 2 unsigned files at the start instead of 15, and about 30 fewer packages
- [#28020](https://github.com/unslothai/unsloth/pull/28020) Studio: render MiniMax-H3 clips on a 48 GB PC whose other programs use much of the RAM
- [#28070](https://github.com/unslothai/unsloth/pull/28070) Studio Audio: a chosen or recorded sound is read once instead of twice
- [#28082](https://github.com/unslothai/unsloth/pull/28082) Studio on Linux: MiniMax-H3 still protects its RAM before the decode after a chat tool has run
- [#28083](https://github.com/unslothai/unsloth/pull/28083) Tests: put unsloth back after importing it again, and keep rounding out of the Gemma 4 checks
- [#28021](https://github.com/unslothai/unsloth/pull/28021) Studio: a lost Vulkan device keeps the steps on the card, and four smaller recoveries
- [#28075](https://github.com/unslothai/unsloth/pull/28075) dtype = torch.float32: say that training still runs in bf16, and add a switch for real float32
- [#28010](https://github.com/unslothai/unsloth/pull/28010) Studio: Cancel also stops while a model is copied onto the graphics card
- [#28089](https://github.com/unslothai/unsloth/pull/28089) A second training in the same notebook is fast again: it may use CUDA graphs after the first one could not
- [#28093](https://github.com/unslothai/unsloth/pull/28093) Studio: Qwen4 and Gemma-4 keep memory free on Radeon cards of every size (ROCm, Linux)
- [#28081](https://github.com/unslothai/unsloth/pull/28081) Studio images and video: open on one large picture that keeps its size, with the settings beside it
- [#28088](https://github.com/unslothai/unsloth/pull/28088) Studio: on Tesla P100 and older NVIDIA cards, copied text no longer ends the chat server
- [#28036](https://github.com/unslothai/unsloth/pull/28036) Several GPUs: a second LoRA adapter is trained the same on every GPU
- [#28051](https://github.com/unslothai/unsloth/pull/28051) Studio on Linux: models on the processor read prompts almost 2x faster with Intel Core Ultra 200
- [#28074](https://github.com/unslothai/unsloth/pull/28074) FP8 checkpoints of Mixtral and MiniMax M2 load with the right expert weights
- [#28048](https://github.com/unslothai/unsloth/pull/28048) Studio: chats keep streaming while a model is deleted or an image training starts
- [#27998](https://github.com/unslothai/unsloth/pull/27998) Studio: queued MiniMax-H3 clips share one pass over the text encoder
- [#28068](https://github.com/unslothai/unsloth/pull/28068) DPO trains on a streamed dataset after map
- [#28059](https://github.com/unslothai/unsloth/pull/28059) Studio: pages, menus and Settings take less work to style
- [#28076](https://github.com/unslothai/unsloth/pull/28076) AsyncGRPO trains again on TRL 1.21
- [#28069](https://github.com/unslothai/unsloth/pull/28069) Studio Audio: typing no longer draws every clip in the list again
- [#28052](https://github.com/unslothai/unsloth/pull/28052) Studio Library: a new access token no longer downloads every thumbnail again
- [#28078](https://github.com/unslothai/unsloth/pull/28078) Studio: the Settings tabs no longer import the chat view
- [#28037](https://github.com/unslothai/unsloth/pull/28037) Desktop app: install without PyTorch by default, and add it when training first needs it
- [#27875](https://github.com/unslothai/unsloth/pull/27875) FP8 models: the first token comes up to twice as fast and generation runs up to 30% faster
- [#28063](https://github.com/unslothai/unsloth/pull/28063) Tests: four weight loading tests no longer run against the PEFT stand-in on transformers 4
- [#27289](https://github.com/unslothai/unsloth/pull/27289) Fix cached Llama and Gemma decoding ignoring the MLP activation
- [#28049](https://github.com/unslothai/unsloth/pull/28049) Studio: the model picker asks Hugging Face less often for sizes and updates
- [#28003](https://github.com/unslothai/unsloth/pull/28003) Studio: chat search looks only in the chats that still match while you type
- [#18332](https://github.com/unslothai/unsloth/pull/18332) Studio images: load a model on another computer from Run on
- [#28079](https://github.com/unslothai/unsloth/pull/28079) Picture GRPO test: find the trainer's methods by name
- [#28065](https://github.com/unslothai/unsloth/pull/28065) A second LoRA with fewer target modules trains and generates
- [#28042](https://github.com/unslothai/unsloth/pull/28042) GRPO on TRL 1.21: training sees the pictures again
- [#28056](https://github.com/unslothai/unsloth/pull/28056) Trainer configs: each config gets its own generation_kwargs
- [#28058](https://github.com/unslothai/unsloth/pull/28058) A saved LoRA opens on the exact base version it was trained on
- [#27993](https://github.com/unslothai/unsloth/pull/27993) Studio: load LoRAs that have diffusers layer names and alpha
- [#28055](https://github.com/unslothai/unsloth/pull/28055) Whisper: LoRA on "all-linear" also trains the feed-forward layers
- [#28025](https://github.com/unslothai/unsloth/pull/28025) Studio: prompts are read on the GPU again on GTX 10 and older cards with an 8-bit KV cache
- [#28031](https://github.com/unslothai/unsloth/pull/28031) Studio images and video: show the loaded model's name and the time left, offer more editing models
- [#27881](https://github.com/unslothai/unsloth/pull/27881) Studio images: a click in the picture strip on Reference no longer replaces the reference
- [#28038](https://github.com/unslothai/unsloth/pull/28038) GRPO and RLOO: answers cut off by max_time count as cut off
- [#28054](https://github.com/unslothai/unsloth/pull/28054) Studio Library: moving or deleting many pictures looks up each chat's folder once
- [#28033](https://github.com/unslothai/unsloth/pull/28033) Merged exports download the revision you loaded, not the latest one
- [#28000](https://github.com/unslothai/unsloth/pull/28000) A merged 4-bit save keeps the quantization settings of the model
- [#27957](https://github.com/unslothai/unsloth/pull/27957) Studio: chats with photos answer sooner
- [#27986](https://github.com/unslothai/unsloth/pull/27986) Studio: Generate uses a LoRA file that was replaced under the same name
- [#27995](https://github.com/unslothai/unsloth/pull/27995) DPO and KTO on TRL 1.21: a resumed run keeps its reference model
- [#27999](https://github.com/unslothai/unsloth/pull/27999) Studio recipes: keep references to a block while its name is retyped
- [#27903](https://github.com/unslothai/unsloth/pull/27903) Studio images: the picture strip can be reordered again
- [#27455](https://github.com/unslothai/unsloth/pull/27455) Studio GRPO: read spaced thousands groups in numeric rewards
- [#27978](https://github.com/unslothai/unsloth/pull/27978) feat(mlx): GRPOTrainer passes teacher_model to the MLX trainer for on-policy distillation
- [#28024](https://github.com/unslothai/unsloth/pull/28024) Studio: MTP picked by hand for Qwen3.5 on a Mac gets the same draft head and memory check as Auto
- [#28041](https://github.com/unslothai/unsloth/pull/28041) Training on several GPUs with FSDP2: a deleted model gives its memory back
- [#28039](https://github.com/unslothai/unsloth/pull/28039) Studio: Inkling 2 keeps writing in one chat while another reads a long prompt, on an RTX 5060 Ti 16 GB
- [#28040](https://github.com/unslothai/unsloth/pull/28040) Vision fine-tuning: completion_only_loss = False trains on the whole chat
- [#28043](https://github.com/unslothai/unsloth/pull/28043) TRL 1.21: resumed GRPO on several GPUs, GKD teachers and three smaller repairs
- [#28026](https://github.com/unslothai/unsloth/pull/28026) Studio on Windows: Qwen4 reads long prompts 3 to 7 times faster on a 16 GB Radeon card
- [#28016](https://github.com/unslothai/unsloth/pull/28016) GRPO: evaluation loss with LoRA dropout is right again
- [#24841](https://github.com/unslothai/unsloth/pull/24841) Fix stale VAE tile graphs after buffer changes and parking
- [#28013](https://github.com/unslothai/unsloth/pull/28013) Studio backups: restoring over a damaged database works on Python 3.10, and a new search index no longer stops a backup
- [#28007](https://github.com/unslothai/unsloth/pull/28007) RLOO with NEFTune noise clips large steps again
- [#28014](https://github.com/unslothai/unsloth/pull/28014) GKD on TRL 1.21 keeps the loss that needs less memory
- [#28017](https://github.com/unslothai/unsloth/pull/28017) Studio training on H100: no NaN gradients at certain caption lengths (PyTorch 2.14)
- [#28019](https://github.com/unslothai/unsloth/pull/28019) Studio: the Create pages draw less while a picture is made or a long clip plays
- [#28030](https://github.com/unslothai/unsloth/pull/28030) Tests: the adapter dtype tests do not depend on an earlier fp8 load
- [#27980](https://github.com/unslothai/unsloth/pull/27980) Studio on Linux: MiniMax-H3 clips on a 16 GB Radeon with 32 GB of RAM no longer lose speed or fill the swap
- [#27933](https://github.com/unslothai/unsloth/pull/27933) A LoRA loaded by its Hub id keeps the tokenizer and chat template it was pushed with
- [#28027](https://github.com/unslothai/unsloth/pull/28027) Dictation on Windows with an integrated Radeon runs on the card, 7 times faster with the default model
- [#27839](https://github.com/unslothai/unsloth/pull/27839) Unsloth Studio: an EXL3 model loaded on the Default engine points you to ExLlamaV3 (or says why it can't run) instead of generating noise
- [#28006](https://github.com/unslothai/unsloth/pull/28006) Studio: train English-only Whisper models
- [#28022](https://github.com/unslothai/unsloth/pull/28022) AMD on Linux: training works again on Radeon RX 6000 cards (keep the Triton that PyTorch brings)
- [#27988](https://github.com/unslothai/unsloth/pull/27988) Studio: a very long chat shows sooner when it is opened
- [#27997](https://github.com/unslothai/unsloth/pull/27997) Studio recipes: read two dropped documents at a time
- [#27989](https://github.com/unslothai/unsloth/pull/27989) CPU training: loss and gradients no longer grow with the gradient accumulation steps
- [#27996](https://github.com/unslothai/unsloth/pull/27996) Frontend CI: the long-thread window check runs after the unit tests
- [#27802](https://github.com/unslothai/unsloth/pull/27802) Merged and GGUF exports keep a LoRA that was merged before the current one
- [#28012](https://github.com/unslothai/unsloth/pull/28012) Version tests: the peft_config test knows which trainers an old TRL lacks
- [#28002](https://github.com/unslothai/unsloth/pull/28002) Studio tests: the map workers test no longer rewrites a file it has open
- [#27829](https://github.com/unslothai/unsloth/pull/27829) Unsloth Studio: S3 datasets train only on train/, not on the test and validation splits
- [#28009](https://github.com/unslothai/unsloth/pull/28009) Muse Glimmer: answers without vLLM take 4 to 21% less time per token
- [#28004](https://github.com/unslothai/unsloth/pull/28004) Studio: a resumed training run keeps its best weights again
- [#28008](https://github.com/unslothai/unsloth/pull/28008) Studio tests: the launch table has the load mode of Intel cards on Vulkan
- [#28005](https://github.com/unslothai/unsloth/pull/28005) Studio tests: the launch table knows the load mode of Intel Arc cards
- [#27981](https://github.com/unslothai/unsloth/pull/27981) Expert parallel tests: Gemma 4 in 4-bit compares in float32 and no longer fails on Transformers 5.5.4
- [#27232](https://github.com/unslothai/unsloth/pull/27232) Studio: keep prompts typed while Claude Code was working on import
- [#27967](https://github.com/unslothai/unsloth/pull/27967) Studio: uploaded folders keep their structure, and assistants can have a persistent folder
- [#27435](https://github.com/unslothai/unsloth/pull/27435) Studio GRPO: stop grading base-n answers by their base
- [#27994](https://github.com/unslothai/unsloth/pull/27994) A100: 4-bit answers of 2 to 32 prompts are up to 2.3x faster with bitsandbytes installed
- [#27990](https://github.com/unslothai/unsloth/pull/27990) Studio on Windows: the GPU keep-alive is off by default, because it costs most of the writing speed on some PCs
- [#27427](https://github.com/unslothai/unsloth/pull/27427) Studio GRPO: keep answer choices when the first prompt is empty
- [#27983](https://github.com/unslothai/unsloth/pull/27983) Studio: files a chat created or deleted open from the side panel with their changes
- [#27452](https://github.com/unslothai/unsloth/pull/27452) Studio KTO honors explicit chosen and rejected columns when labels are present
- [#27974](https://github.com/unslothai/unsloth/pull/27974) Studio: a model split over two graphics cards keeps rendering when a copy per card is forced on
- [#27840](https://github.com/unslothai/unsloth/pull/27840) Unsloth Studio: Qwen3-Coder and Mistral-Nemo/Small keep their own chat template
- [#27979](https://github.com/unslothai/unsloth/pull/27979) CI: git downloads give up when the connection stalls
- [#27606](https://github.com/unslothai/unsloth/pull/27606) Studio RAG: leave hidden RTF text out of uploaded documents
- [#27143](https://github.com/unslothai/unsloth/pull/27143) Studio GRPO: keep option labels when a question ends in the choice text
- [#27852](https://github.com/unslothai/unsloth/pull/27852) Studio: leave source marks out when an answer about your files is copied
- [#27932](https://github.com/unslothai/unsloth/pull/27932) Tool-calling finetunes: datasets with one tool no longer train null arguments
- [#27280](https://github.com/unslothai/unsloth/pull/27280) Studio RAG: keep bubble sizes when indexing PowerPoint charts
- [#27019](https://github.com/unslothai/unsloth/pull/27019) Studio GRPO: keep null text blocks out of prompts and reference answers
- [#27987](https://github.com/unslothai/unsloth/pull/27987) Studio: Qwen4 on Vulkan no longer fills the card when two long chats run at once
- [#27898](https://github.com/unslothai/unsloth/pull/27898) Studio RAG: keep separate amounts in inline ODT text boxes searchable
- [#27991](https://github.com/unslothai/unsloth/pull/27991) Studio: an Intel Arc card on Vulkan loads the model through the mapped file
- [#27200](https://github.com/unslothai/unsloth/pull/27200) Include the EOS added by SFT in plain-text dataset length checks
- [#27984](https://github.com/unslothai/unsloth/pull/27984) Tests: the settings tests wait for a chat's save after a load
- [#27176](https://github.com/unslothai/unsloth/pull/27176) Studio GRPO: keep the minus before an escaped dollar in numeric rewards
- [#27152](https://github.com/unslothai/unsloth/pull/27152) Studio MCP: blank image and audio inputs count as not given
- [#27742](https://github.com/unslothai/unsloth/pull/27742) Studio: Cancel during a model load also stops while the weight files are read

#### 🐛 New Issues
- [#27962](https://github.com/unslothai/unsloth/issues/27962) [Feature/Issues/Bugs] New Image (Create) section is just bad in every possible way... `feature request` 💬5
- [#27960](https://github.com/unslothai/unsloth/issues/27960) [Bug] promp processing seems to happen on cpu `feature request` `bug` 💬4
- [#28094](https://github.com/unslothai/unsloth/issues/28094) [Bug] Seems like higher memory usage overall + medium/large context size fails (v0.1.943-beta) `feature request` `bug` 💬3
- [#28299](https://github.com/unslothai/unsloth/issues/28299) [Bug] kv cache invalidation and whole convo reload every time i reply to the local model in chat `feature request` `bug` 💬2
- [#28205](https://github.com/unslothai/unsloth/issues/28205) [Bug] Unsloth Desktop installs CPU-only PyTorch instead of XPU on supported Intel Arc Graphics (Meteor Lake) – Fedora 45 `feature request` `bug` 💬2
- [#27921](https://github.com/unslothai/unsloth/issues/27921) [Bug] fast_rope_embedding returns wrong values when cos / sin are not contiguous in the last dimension 💬2
- [#28099](https://github.com/unslothai/unsloth/issues/28099) [Bug] Studio API: external sk-unsloth keys stuck in endless admission-wait on chat endpoints while internal sessions work 💬2
- [#27950](https://github.com/unslothai/unsloth/issues/27950) [Bug] Windows + AMD: Qwen4-35B-A3B reads long prompts at ~200 tok/s by default (~1,450 tok/s with a higher --fit-target) `feature request` `bug` 💬2
- [#28333](https://github.com/unslothai/unsloth/issues/28333) [Bug] Remote Unsloth connections don't list their models in Create Images unless the remote model is already loaded `feature request` `bug` 💬1
- [#27924](https://github.com/unslothai/unsloth/issues/27924) [Bug] fast_rope_embedding silently misreads per-sequence cos / sin tables of shape [batch, seq_len, head_dim] 💬1
- [#28153](https://github.com/unslothai/unsloth/issues/28153) [Feature] Add Advanced Runtime Flags and Per-Model Configuration for Image Generation Models `feature request`
- [#27931](https://github.com/unslothai/unsloth/issues/27931) [Bug] Loading a LoRA by its Hub id ignores the tokenizer and chat template pushed with it 💬1
- [#27930](https://github.com/unslothai/unsloth/issues/27930) [Bug] Tool-calling datasets with one tool train null for every optional argument a call leaves out 💬1
- [#28335](https://github.com/unslothai/unsloth/issues/28335) [Bug] claude desktop doesn't launch `feature request` `bug`
- [#28279](https://github.com/unslothai/unsloth/issues/28279) [Bug] Studio /v1/models periodically takes 3-21 seconds to respond due to apparent synchronous catalog refresh `feature request` `bug`
- [#28297](https://github.com/unslothai/unsloth/issues/28297) [Bug] Loading a voice model after the chat model puts it on an already full GPU and drops Qwen4-35B-A3B from 92–96 to 20–22 tok/s `feature request` `bug`
- [#28293](https://github.com/unslothai/unsloth/issues/28293) [Bug] Windows + AMD: an unnecessary 4 GB RAM margin, carried over from a Linux fix, forces Qwen4-35B-A3B into slower mode and makes it 2–3x slower `feature request` `bug`
- [#28274](https://github.com/unslothai/unsloth/issues/28274) [Feature] Auto-title assistant/character chats by conversation subject instead of pinning the title to the assistant name
- [#28234](https://github.com/unslothai/unsloth/issues/28234) [Feature] Make floating code block header float when the main window scrolls `feature request`
- [#28207](https://github.com/unslothai/unsloth/issues/28207) [Bug] Suspicious CPU/GPU behavior after some time `feature request` `bug`
- [#28213](https://github.com/unslothai/unsloth/issues/28213) [Bug] WinPS install/upgrade fails because "SSL: CERTIFICATE_VERIFY_FAILED" `feature request` `bug`
- [#28167](https://github.com/unslothai/unsloth/issues/28167) Please make the Training / Export panels detachable into separate windows (like Chat)
- [#28034](https://github.com/unslothai/unsloth/issues/28034) [Feature] Audio: support MoE expert offload for Drama 3 (load refused, estimated at 55.9 GB for a 21.8 GiB GGUF) `feature request`
- [#28060](https://github.com/unslothai/unsloth/issues/28060) [Feature] Add folders section to organize images and videos across Images and Video Gallery pages `feature request`
- [#28001](https://github.com/unslothai/unsloth/issues/28001) [Feature] Add list of task-based preset settings per model in Unsloth Desktop `feature request`
- [#27941](https://github.com/unslothai/unsloth/issues/27941) [Feature] Alias carry Temps `feature request`
- [#27920](https://github.com/unslothai/unsloth/issues/27920) [Feature] Training LLM from scratch `feature request`

#### 🔒 Closed Issues
- [#24637](https://github.com/unslothai/unsloth/issues/24637) [Bug] Windows + AMD: Qwen4-35B-A3B runs at 54–57 tok/s with the default --fit-target 512 (~75 tok/s with 992)
- [#20788](https://github.com/unslothai/unsloth/issues/20788) [Bug] Project working folder is unavailable on relaunch?
- [#21056](https://github.com/unslothai/unsloth/issues/21056) [Bug] Reasoning is deactivated during MCP tool calls (specifically when accessing Memories).
- [#24233](https://github.com/unslothai/unsloth/issues/24233) [Bug] Images and videos cannot be attached since newest unsloth desktop update (Explorer Windows cannot be opened)
- [#24580](https://github.com/unslothai/unsloth/issues/24580) [Bug] Desktop app freezes on splash screen at startup, WebKit renderer
- [#27316](https://github.com/unslothai/unsloth/issues/27316) [Bug] [Studio Bug] System "Disk" card shows 0.04 GB / 100% full on immutable Linux (Bazzite)
- [#16486](https://github.com/unslothai/unsloth/issues/16486) [Feature] Global Token Usage Guardrail
- [#23729](https://github.com/unslothai/unsloth/issues/23729) [Bug] RDNA3 (gfx1100): shared-expert stream plan + GDN-conv alloc-deps cost 27%/12% long-prefill on HIP — two targeted fixes
- [#24582](https://github.com/unslothai/unsloth/issues/24582) [Bug] Docker images not published since v0.1.935: pip shim selfcheck fails on uv 0.13.17's new --tls-ca-store flag
- [#25973](https://github.com/unslothai/unsloth/issues/25973) [Bug] Minor UI Bug Regarding The Model Selection Panel
- [#23140](https://github.com/unslothai/unsloth/issues/23140) [Bug] Qwen4-35B-A3B: immediate garbled output from token 1, reproduces identically on Vulkan AND upstream ROCm/HIP, on both UD-IQ4_XS and UD-Q3_K_XL
- [#27921](https://github.com/unslothai/unsloth/issues/27921) [Bug] fast_rope_embedding returns wrong values when cos / sin are not contiguous in the last dimension
- [#27117](https://github.com/unslothai/unsloth/issues/27117) [Bug] Max-H3-Image GGUF offers no viable engine on Linux/aarch64+CUDA (DGX Spark)
- [#25071](https://github.com/unslothai/unsloth/issues/25071) [Bug] Nemochonk nano, insufficient memory to determine whether the regular expression could match the specified character sequence
- [#25419](https://github.com/unslothai/unsloth/issues/25419) [Bug] User Prompt Formatting Failure
- [#25476](https://github.com/unslothai/unsloth/issues/25476) [Bug] train_on_responses_only detects a bare newline as the user marker for GLM-4-0414, so answers are masked from their first newline token
- [#27042](https://github.com/unslothai/unsloth/issues/27042) [Bug] API triggered load or switch of Qwen4 35B A3B GGUF on Strata engine fails with HTTP 400 "not a model size Strata knows"
- [#27924](https://github.com/unslothai/unsloth/issues/27924) [Bug] fast_rope_embedding silently misreads per-sequence cos / sin tables of shape [batch, seq_len, head_dim]
- [#25434](https://github.com/unslothai/unsloth/issues/25434) [Bug] QwenCloud connection doesn't support token-plan api keys
- [#24821](https://github.com/unslothai/unsloth/issues/24821) [Bug] Studio VAE `TileGraphs`: `_weights_print` skips `buffers()` and `_Park.park()` leaves recorded graphs alive
- [#27726](https://github.com/unslothai/unsloth/issues/27726) [Bug] Local inference returns an ambiguous 401 for an invalid Bearer token
- [#27872](https://github.com/unslothai/unsloth/issues/27872) [Bug] Images can no longer be manually reordered
- [#27858](https://github.com/unslothai/unsloth/issues/27858) [Bug] Generated images are automatically selected as the reference
- [#27870](https://github.com/unslothai/unsloth/issues/27870) [Bug] Denoising preview disappears when selecting another image

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,285 · **Open issues:** 440 · **Last push:** 3h ago

On December 30, 2026, AIBrix saw no new releases, but several important developments were noted in merged pull requests. Among these, PR #4075 introduced a new feature to sync prefix cache updates through Redis Streams, while PR #4085 improved the routing of the throughput strategy for better load balancing. Additionally, critical bugs were addressed, including PR #3802, which fixed an issue with reading prepared output file IDs from the metastore in the batch worker. New issues raised included #4089, highlighting a bug wherein PD prefill prefix matching ignores cache_salt, leading to incorrect matching outcomes. Overall, the day was primarily routine maintenance with ongoing discussions around enhancements and bug fixes in the ecosystem.

#### ✅ Merged PRs
- [#4075](https://github.com/vllm-project/aibrix/pull/4075) [Feat][Gateway] Sync prefix cache updates through Redis Streams
- [#4085](https://github.com/vllm-project/aibrix/pull/4085) [Bug][Gateway] Route the throughput strategy as load-balance
- [#3802](https://github.com/vllm-project/aibrix/pull/3802) [Bug] Read prepared output file IDs from the metastore in the batch worker
- [#4082](https://github.com/vllm-project/aibrix/pull/4082) [Misc] Remove the reference copies from the metric tests
- [#4059](https://github.com/vllm-project/aibrix/pull/4059) [Bug][Helm] Add missing /v1/videos routing and ext_proc policies

#### 🐛 New Issues
- [#4089](https://github.com/vllm-project/aibrix/issues/4089) [Bug] PD prefill prefix matching ignores cache_salt: cross-salt requests match warm pods and write unsalted hashes to the shared index `kind/bug` `area/gateway` `triage/accepted` `bug` 💬4
- [#4087](https://github.com/vllm-project/aibrix/issues/4087) [RFC]: Priority-Preserving Downward Model/Variant Overflow Fallback in Gateway `area/gateway` `triage/needs-information` `kind/feature` 💬4
- [#4095](https://github.com/vllm-project/aibrix/issues/4095) [Bug] Pending KubernetesJob Pods can block other batch jobs for up to 24 hours `kind/bug` `area/batch` `bug` `triage` 💬3
- [#4086](https://github.com/vllm-project/aibrix/issues/4086) [RFC]: Priority-Aware Dual-Watermark Admission Control (Inflight + KV Cache) for Gateway `area/gateway` `triage/needs-information` `kind/feature` 💬3
- [#4093](https://github.com/vllm-project/aibrix/issues/4093) [Bug] Batch jobs can hang past their deadline when the Kubernetes API stops responding `kind/bug` `area/batch` `bug` `triage` 💬2
- [#4099](https://github.com/vllm-project/aibrix/issues/4099) [Bug] S3Storage accepts nonpositive multipart_threshold and recurses until RecursionError `kind/bug` 💬2
- [#4088](https://github.com/vllm-project/aibrix/issues/4088) [Bug] Deleting a KVCache leaves its watcher ServiceAccount, Role and RoleBinding behind `kind/bug` `area/kv-cache` 💬2
- [#4091](https://github.com/vllm-project/aibrix/issues/4091) [Docs] Add a Hygon HCU example for SGLang prefill/decode disaggregation with AIBrix `kind/bug` `area/gateway` `triage/accepted` `area/testing` 💬1
- [#4108](https://github.com/vllm-project/aibrix/issues/4108) [Bug][KV Cache] A cache node that fails to connect once is never retried, and removing it stops cluster refresh `kind/bug` `area/kv-cache` 💬1
- [#4105](https://github.com/vllm-project/aibrix/issues/4105) [Bug] Synthetic workload generator crashes, sends nothing, or stops early depending on the traffic rate `kind/bug` 💬1
- [#4104](https://github.com/vllm-project/aibrix/issues/4104) [Bug] GPU optimizer crashes on a fresh Helm install (numpy missing) `kind/bug` `area/installation` 💬1
- [#4103](https://github.com/vllm-project/aibrix/issues/4103) [Bug] StormService says Ready even when the new pod can't start `kind/bug` `area/orchestration` 💬1
- [#4102](https://github.com/vllm-project/aibrix/issues/4102) [Bug] batch: concurrent reconciled tail skips completion when local total stays zero `kind/bug` `triage/accepted` `area/batch` 💬1
- [#4100](https://github.com/vllm-project/aibrix/issues/4100) [Bug] Helm chart ignores crd.enable, crd.keep and certmanager.enable `kind/bug` `area/installation` 💬1
- [#4097](https://github.com/vllm-project/aibrix/issues/4097) [Bug] Batch: completion-sync failure before round drain can hang concurrent worker `kind/bug` `triage/accepted` `area/batch` `bug`

#### 🔒 Closed Issues
- [#1175](https://github.com/vllm-project/aibrix/issues/1175) [httproute] add /v1/version is not found
- [#3818](https://github.com/vllm-project/aibrix/issues/3818) [RFC]: Eliminate repeated bucket parsing, label rebuilds and re-parsing of unchanged families in pod metric scrapes
- [#1321](https://github.com/vllm-project/aibrix/issues/1321) Support HTTPRoute for StormService
- [#3672](https://github.com/vllm-project/aibrix/issues/3672) [Bug]: Compensating refunds on expired rate-limit windows resurrect negative counters and leak quota
- [#859](https://github.com/vllm-project/aibrix/issues/859) Documentation is not clearly defined on how to set the RateLimiting and how to measure the token consumption and how to enable the authentication for different users
- [#3779](https://github.com/vllm-project/aibrix/issues/3779) [Bug] Batch: KubernetesJob worker never receives its output file IDs, so the batch stalls `in_progress` forever
- [#4087](https://github.com/vllm-project/aibrix/issues/4087) [RFC]: Priority-Preserving Downward Model/Variant Overflow Fallback in Gateway
- [#2401](https://github.com/vllm-project/aibrix/issues/2401) Redis synchronized multi-instance prefix cache Question
- [#2028](https://github.com/vllm-project/aibrix/issues/2028) AiBrix tag v0.6.0 overlays and chart releases point to v0.5.0
- [#902](https://github.com/vllm-project/aibrix/issues/902) What is the minimum k8s version requirement?
- [#4065](https://github.com/vllm-project/aibrix/issues/4065) [Bug] `throughput` routing sends nearly all requests to one pod, because it scores average request size instead of load
- [#4086](https://github.com/vllm-project/aibrix/issues/4086) [RFC]: Priority-Aware Dual-Watermark Admission Control (Inflight + KV Cache) for Gateway
- [#1961](https://github.com/vllm-project/aibrix/issues/1961) Refactor aibrix-gateway plugins configuration to adapt to routing-profile
- [#4062](https://github.com/vllm-project/aibrix/issues/4062) [Bug] PD routing: every prompt of a batched /v1/completions request is decoded from the first prompt's KV (vLLM)
- [#302](https://github.com/vllm-project/aibrix/issues/302) [RFC] Add model API as the umbrella for model centric deployment
- [#404](https://github.com/vllm-project/aibrix/issues/404) StreamLoader library support device_map to allocate tensor to different device
- [#1129](https://github.com/vllm-project/aibrix/issues/1129) One question about "GPU Hardware Failure Detection"
- [#997](https://github.com/vllm-project/aibrix/issues/997) where to get the customized vineyard and vLLM which used for distributed kv cache?
- [#4024](https://github.com/vllm-project/aibrix/issues/4024) [Bug][Gateway] Requests with "Stream" instead of "stream" are never charged to the user's TPM limit
- [#2148](https://github.com/vllm-project/aibrix/issues/2148) release-0.2 still uses unseeded xxhash in PrefixHashTable (CVE-2025-1953)
- [#2440](https://github.com/vllm-project/aibrix/issues/2440) [Bug Report] sync.Pool use-after-free causes cross-request stats corruption and request count miscounting
- [#403](https://github.com/vllm-project/aibrix/issues/403) StreamLoader supports each TP process to only read the corresponding part of the model file
- [#402](https://github.com/vllm-project/aibrix/issues/402) StreamLoader can persist models to disk in bypass
- [#400](https://github.com/vllm-project/aibrix/issues/400) StreamLoader splits tensors more evenly
- [#399](https://github.com/vllm-project/aibrix/issues/399) StreamLoader support multi processes and multi threads
- [#296](https://github.com/vllm-project/aibrix/issues/296) Speedup downloading models by parallel downloading of multiple files
- [#148](https://github.com/vllm-project/aibrix/issues/148) [Misc] Let's create a group email as contact
- [#4053](https://github.com/vllm-project/aibrix/issues/4053) [Bug] Gateway JSON error responses have an empty or text/plain Content-Type
- [#405](https://github.com/vllm-project/aibrix/issues/405) Optimize StreamLoader process and thread count settings
- [#401](https://github.com/vllm-project/aibrix/issues/401) StreamLoader use `chunk by chunk` instead of `tensor by tensor`
- [#563](https://github.com/vllm-project/aibrix/issues/563) Aibrix-runtime container for mock app crash loops on liveliness probe failure

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 7,026 · **Open issues:** 936 · **Last push:** <1h ago

On December 30, 2026, there were no new releases for Semantic Router, but several important bug fixes were merged. Notable merges included improvements to model runtime that stop requests when a client disconnects and enhancements that ensure replies include reasoning alongside their outputs. Additionally, fixes were made to session management and configuration validation rules. Among the new issues, a significant bug was reported regarding the K8s reconcile process, which resets crucial model selection parameters unexpectedly. Overall, the day focused on refining existing functionality rather than introducing new features.

#### ✅ Merged PRs
- [#10767](https://github.com/vllm-project/semantic-router/pull/10767) [Bug] Model runtime: stop a request whose client left with anyio 4.17
- [#10764](https://github.com/vllm-project/semantic-router/pull/10764) [Bug] Settle a reply that reports its reasoning beside its output
- [#10759](https://github.com/vllm-project/semantic-router/pull/10759) [Bug] Go on with a session whose backend refuses another effort in it
- [#10756](https://github.com/vllm-project/semantic-router/pull/10756) [Bug] Send a request that isn't stored without the ids of its items
- [#10172](https://github.com/vllm-project/semantic-router/pull/10172) [Bug] Reject negative keyword rule thresholds in config validation
- [#9870](https://github.com/vllm-project/semantic-router/pull/9870) [Bug] Report a local name a recipe declares twice
- [#10151](https://github.com/vllm-project/semantic-router/pull/10151) [Feature] Read PR Qualification in Stale Base and the dequeue report
- [#9807](https://github.com/vllm-project/semantic-router/pull/9807) [Bug] Keep exact numbers in Dashboard MCP tool arguments
- [#10750](https://github.com/vllm-project/semantic-router/pull/10750) [Bug] Count reasoning that a provider reports beside its output
- [#10747](https://github.com/vllm-project/semantic-router/pull/10747) [Bug] Take the thinking type between_tools from a Messages client
- [#10741](https://github.com/vllm-project/semantic-router/pull/10741) [Bug] Let Claude Code use a decision that calls several models
- [#10737](https://github.com/vllm-project/semantic-router/pull/10737) [Bug] Read OpenClaw's compressed history as a summary, not as an instruction
- [#10734](https://github.com/vllm-project/semantic-router/pull/10734) [Bug] Learn how many bytes a token takes from plain text only
- [#10731](https://github.com/vllm-project/semantic-router/pull/10731) [Bug] Ask and report a model that takes over as if it were the first
- [#10721](https://github.com/vllm-project/semantic-router/pull/10721) [Bug] Let a client turn thinking off and still ask for an effort
- [#10718](https://github.com/vllm-project/semantic-router/pull/10718) [Bug] Route on the user's instruction, not on what the harness wrote behind it

#### 🐛 New Issues
- [#10618](https://github.com/vllm-project/semantic-router/issues/10618) [Bug] K8s reconcile still resets model_selection.enabled: false and response_cache.max_entries: 0 `accepted` `in-progress` `wg/enterprise-environment` 💬3
- [#10650](https://github.com/vllm-project/semantic-router/issues/10650) [Bug] Operator silently drops config.response_cache.hnsw, which its hybrid and embedding samples set `accepted` `in-progress` `wg/enterprise-environment` 💬3
- [#10605](https://github.com/vllm-project/semantic-router/issues/10605) [Bug] CLI duration validation differs from Router for fractional nanoseconds and non-ASCII digits `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬2
- [#10771](https://github.com/vllm-project/semantic-router/issues/10771) [CI/Build] Serve pages to HatchFeed without their images `needs-acceptance` `owner/maintainers` 💬1
- [#10770](https://github.com/vllm-project/semantic-router/issues/10770) [CI/Build] Publish the two Netlify sites twice a day, not on every merge `needs-acceptance` `owner/maintainers` 💬1
- [#10677](https://github.com/vllm-project/semantic-router/issues/10677) [Bug] A session ends when it goes from one GPT to another behind a gateway that pins by item ids `bug` `accepted` `wg/agentic-context` 💬1
- [#10763](https://github.com/vllm-project/semantic-router/issues/10763) [Bug] Digest-pinned VLLM_SR_IMAGE selects the Router image for Envoy and Dashboard `needs-acceptance` `wg/developer-experience-ecosystem`
- [#10766](https://github.com/vllm-project/semantic-router/issues/10766) [Bug] Model runtime: stop a request whose client left with anyio 4.17 `bug` `accepted` `wg/router-models-inference-runtime`
- [#10762](https://github.com/vllm-project/semantic-router/issues/10762) [Bug] Settle a reply that reports its reasoning beside its output `bug` `accepted` `wg/agentic-context`
- [#10758](https://github.com/vllm-project/semantic-router/issues/10758) [Bug] Go on with a session whose backend refuses another effort in it `bug` `accepted` `wg/agentic-context`
- [#10755](https://github.com/vllm-project/semantic-router/issues/10755) [Bug] Send a request that isn't stored without the ids of its items `bug` `accepted` `wg/agentic-context`
- [#10749](https://github.com/vllm-project/semantic-router/issues/10749) [Bug] Count reasoning that a provider reports beside its output `bug` `accepted` `wg/agentic-context`
- [#10746](https://github.com/vllm-project/semantic-router/issues/10746) [Bug] Take the thinking type between_tools from a Messages client `bug` `accepted` `wg/agentic-context`
- [#10744](https://github.com/vllm-project/semantic-router/issues/10744) [Bug] Dashboard Builder drops the quotes of map keys such as "qwen3:32b" when it writes DSL `needs-acceptance` `wg/developer-experience-ecosystem`
- [#10740](https://github.com/vllm-project/semantic-router/issues/10740) [Bug] Let Claude Code use a decision that calls several models `bug` `accepted` `wg/agentic-context`
- [#10738](https://github.com/vllm-project/semantic-router/issues/10738) [Test] Five protocol E2E cases fail on main and stop pull requests in the merge queue `needs-acceptance` `wg/evaluation-quality`
- [#10736](https://github.com/vllm-project/semantic-router/issues/10736) [Bug] Read OpenClaw's compressed history as a summary, not as an instruction `bug` `accepted` `wg/agentic-context`
- [#10733](https://github.com/vllm-project/semantic-router/issues/10733) [Bug] Learn how many bytes a token takes from plain text only `bug` `accepted` `wg/agentic-context`
- [#10730](https://github.com/vllm-project/semantic-router/issues/10730) [Bug] Ask and report a model that takes over as if it were the first `bug` `accepted` `wg/agentic-context`
- [#10720](https://github.com/vllm-project/semantic-router/issues/10720) [Bug] Let a client turn thinking off and still ask for an effort `bug` `accepted` `wg/agentic-context`
- [#10717](https://github.com/vllm-project/semantic-router/issues/10717) [Bug] Route on the user's instruction, not on what the harness wrote behind it `bug` `accepted` `wg/agentic-context`
- [#10713](https://github.com/vllm-project/semantic-router/issues/10713) [Bug] Begin a thinking block empty, with its signature in a delta alone `bug` `accepted` `wg/agentic-context`
- [#10712](https://github.com/vllm-project/semantic-router/issues/10712) [Bug] Route on the user's instruction, not on what the harness wrote behind it `bug` `accepted` `wg/agentic-context`
- [#10709](https://github.com/vllm-project/semantic-router/issues/10709) [Bug] Count the thinking that comes back signed in a prompt's estimated length `bug` `accepted` `wg/agentic-context`
- [#10704](https://github.com/vllm-project/semantic-router/issues/10704) [Bug] Start a fallback from the client's own reasoning `bug` `accepted` `wg/agentic-context`
- [#10700](https://github.com/vllm-project/semantic-router/issues/10700) [Feature] Have Codex carry a Claude's or an open model's reasoning through a tool loop `enhancement` `accepted` `wg/agentic-context`
- [#10696](https://github.com/vllm-project/semantic-router/issues/10696) [Bug] A redacted block of thinking ends the session `bug` `accepted` `wg/agentic-context`
- [#10693](https://github.com/vllm-project/semantic-router/issues/10693) [Bug] The Router keeps no record of a streamed reply whose reasoning has no summary `bug` `accepted` `wg/agentic-context`
- [#10689](https://github.com/vllm-project/semantic-router/issues/10689) [Bug] A coding agent shows no thinking of a model that speaks another API `bug` `accepted` `wg/agentic-context`
- [#10684](https://github.com/vllm-project/semantic-router/issues/10684) [CI/Build] The spell check fails on main `bug` `accepted` `wg/agentic-context`
- [#10681](https://github.com/vllm-project/semantic-router/issues/10681) [Bug] An agent's session ends when its model can't read an image its tool brought `bug` `accepted` `wg/agentic-context`
- [#10678](https://github.com/vllm-project/semantic-router/issues/10678) [Feature] OpenCode and Pi can carry a model's own reasoning through a tool loop `enhancement` `accepted` `wg/agentic-context`
- [#10671](https://github.com/vllm-project/semantic-router/issues/10671) [Feature] Claude Code can carry a GPT's own reasoning through a tool loop `enhancement` `accepted` `wg/agentic-context`

#### 🔒 Closed Issues
- [#10101](https://github.com/vllm-project/semantic-router/issues/10101) [Bug] The Dashboard's Models editor loses the facts of a model that has a catalog entry
- [#6584](https://github.com/vllm-project/semantic-router/issues/6584) [CI/Build] Run only the Router packages a pull request can affect in Router Contracts
- [#10439](https://github.com/vllm-project/semantic-router/issues/10439) [Bug] Tool turns answer 503 after Router Learning explores a protected session onto a model outside its decision
- [#10120](https://github.com/vllm-project/semantic-router/issues/10120) [Bug] Config validation accepts a negative fuzzy_threshold, bm25_threshold or ngram_threshold on a keyword rule
- [#10326](https://github.com/vllm-project/semantic-router/issues/10326) [Bug] Model runtime: an unusable --device is retried for 75 s before the model reports failed
- [#8474](https://github.com/vllm-project/semantic-router/issues/8474) [Feature] Size vllm engine memory from the placement budget
- [#9969](https://github.com/vllm-project/semantic-router/issues/9969) [Feature] Read PR Qualification in Stale Base and the dequeue report before the PR Gate cutover
- [#8683](https://github.com/vllm-project/semantic-router/issues/8683) [Feature] Run vela3-turbo replay rows on the GPU fast path
- [#8685](https://github.com/vllm-project/semantic-router/issues/8685) [Feature] Run several gated adapters in one forward
- [#9865](https://github.com/vllm-project/semantic-router/issues/9865) [Bug] Duplicate signal and decision names pass Validate and are refused only by the config loader
- [#6337](https://github.com/vllm-project/semantic-router/issues/6337) [Bug] Upgrade Pillow to 13.0.0 in the model runtime and training locks
- [#10677](https://github.com/vllm-project/semantic-router/issues/10677) [Bug] A session ends when it goes from one GPT to another behind a gateway that pins by item ids
- [#10766](https://github.com/vllm-project/semantic-router/issues/10766) [Bug] Model runtime: stop a request whose client left with anyio 4.17
- [#10762](https://github.com/vllm-project/semantic-router/issues/10762) [Bug] Settle a reply that reports its reasoning beside its output
- [#10758](https://github.com/vllm-project/semantic-router/issues/10758) [Bug] Go on with a session whose backend refuses another effort in it
- [#10755](https://github.com/vllm-project/semantic-router/issues/10755) [Bug] Send a request that isn't stored without the ids of its items
- [#10749](https://github.com/vllm-project/semantic-router/issues/10749) [Bug] Count reasoning that a provider reports beside its output
- [#10746](https://github.com/vllm-project/semantic-router/issues/10746) [Bug] Take the thinking type between_tools from a Messages client
- [#10740](https://github.com/vllm-project/semantic-router/issues/10740) [Bug] Let Claude Code use a decision that calls several models
- [#10736](https://github.com/vllm-project/semantic-router/issues/10736) [Bug] Read OpenClaw's compressed history as a summary, not as an instruction
- [#10733](https://github.com/vllm-project/semantic-router/issues/10733) [Bug] Learn how many bytes a token takes from plain text only
- [#10730](https://github.com/vllm-project/semantic-router/issues/10730) [Bug] Ask and report a model that takes over as if it were the first
- [#10720](https://github.com/vllm-project/semantic-router/issues/10720) [Bug] Let a client turn thinking off and still ask for an effort
- [#10717](https://github.com/vllm-project/semantic-router/issues/10717) [Bug] Route on the user's instruction, not on what the harness wrote behind it
- [#10713](https://github.com/vllm-project/semantic-router/issues/10713) [Bug] Begin a thinking block empty, with its signature in a delta alone
- [#10709](https://github.com/vllm-project/semantic-router/issues/10709) [Bug] Count the thinking that comes back signed in a prompt's estimated length
- [#10704](https://github.com/vllm-project/semantic-router/issues/10704) [Bug] Start a fallback from the client's own reasoning
- [#10700](https://github.com/vllm-project/semantic-router/issues/10700) [Feature] Have Codex carry a Claude's or an open model's reasoning through a tool loop
- [#10696](https://github.com/vllm-project/semantic-router/issues/10696) [Bug] A redacted block of thinking ends the session
- [#10693](https://github.com/vllm-project/semantic-router/issues/10693) [Bug] The Router keeps no record of a streamed reply whose reasoning has no summary
- [#10689](https://github.com/vllm-project/semantic-router/issues/10689) [Bug] A coding agent shows no thinking of a model that speaks another API
- [#10684](https://github.com/vllm-project/semantic-router/issues/10684) [CI/Build] The spell check fails on main
- [#10681](https://github.com/vllm-project/semantic-router/issues/10681) [Bug] An agent's session ends when its model can't read an image its tool brought
- [#10678](https://github.com/vllm-project/semantic-router/issues/10678) [Feature] OpenCode and Pi can carry a model's own reasoning through a tool loop
- [#10671](https://github.com/vllm-project/semantic-router/issues/10671) [Feature] Claude Code can carry a GPT's own reasoning through a tool loop

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*