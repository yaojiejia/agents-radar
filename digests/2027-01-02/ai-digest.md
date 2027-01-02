# 📡 AI Ecosystem Digest — 2027-01-02

> Generated 2027-01-02 03:07 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 161,212 | 24 | 0 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 141,010 | 18 | 0 | 0 | 0 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,527 | 0 | 0 | 0 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,626 | 1 | 2 | 0 | 3 |
| [OpenCode](https://github.com/anomalyco/opencode) | 238,728 | 30 | 13 | 11 | 1 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,769 | 31 | 26 | 3 | 4 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 397,274 | 99 | 282 | 255 | 3 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 278,830 | 6 | 10 | 0 | 3 |
| [vLLM](https://github.com/vllm-project/vllm) | 100,046 | 32 | 5 | 14 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,382 | 30 | 8 | 48 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 141,595 | 21 | 16 | 18 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 192,168 | 8 | 1 | 3 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 66,520 | 5 | 8 | 67 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 86,635 | 29 | 9 | 280 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,289 | 3 | 3 | 2 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 7,105 | 21 | 19 | 6 | 0 |

---

## ✨ Highlights

- **Gemini CLI** released [v0.76.0-nightly.20270102.g4b0312ccb](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20270102.g4b0312ccb).
- **GitHub Copilot CLI** announced multiple releases with versions [1.0.130-26](https://github.com/github/copilot-cli/releases/tag/v1.0.130-26), [1.0.130-25](https://github.com/github/copilot-cli/releases/tag/v1.0.130-25), and [1.0.130-24](https://github.com/github/copilot-cli/releases/tag/v1.0.130-24).
- **OpenCode** merged [PR #78094](https://github.com/anomalyco/opencode/pull/78094), which hides the Settings Devices tab when the devices flag is off.
- **OpenClaw** reported a significant issue with [#238499](https://github.com/openclaw/openclaw/issues/238499) about GPU drivers crashing when using the OpenClaw UI.
- **vLLM** highlighted a notable bug in [#79515](https://github.com/vllm-project/vllm/issues/79515), where the command reports cached measurements with altered workload parameters.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 161,212 · **Open issues:** 12,922 · **Last push:** 1h ago

On January 2, 2027, there were no new releases or merged pull requests for Claude Code, indicating a routine maintenance day. However, several notable issues were raised, including #122198, which involves an escalation request regarding a runaway thread consuming excessive plan usage. Another significant concern is #122201, detailing a billing and entitlement bug where a paid Claude Pro user was reverted to a free status, resulting in blocked functionalities. Additionally, #122190 calls for a feature to set a cloud environment as the default for new sessions, reflecting user interest in enhancing their workflow capabilities. Overall, while there were no major developments, the emerging issues highlight ongoing user challenges and feature requests.

#### 🐛 New Issues
- [#122198](https://github.com/anthropics/claude-code/issues/122198) Escalation request: runaway thread used my plan's usage. `bug` `area:cost` `area:agents` 💬1
- [#122157](https://github.com/anthropics/claude-code/issues/122157) Remote Control: WSL 2 sessions show up as "No folder" on the connected device `bug` `platform:windows` `platform:wsl` `area:desktop` 💬1
- [#122205](https://github.com/anthropics/claude-code/issues/122205) [FEATURE] Desktop: built-in coordinator mode for parallel local sessions (Code tab) `enhancement` `area:agents` `area:desktop`
- [#122204](https://github.com/anthropics/claude-code/issues/122204) [GitHub integration] my plugin isn't working i guess `bug` `needs-info` `area:plugins` `github-integration`
- [#122203](https://github.com/anthropics/claude-code/issues/122203) [BUG] Code button (</>) on a chat code block puts my previous message above the prompt in the new session `bug` `platform:macos` `area:desktop`
- [#122202](https://github.com/anthropics/claude-code/issues/122202) [BUG] Desktop app update wipes all unsent Code-tab drafts on first launch (20.10192.1 → 20.12914.0) `bug` `platform:macos` `regression` `data-loss`
- [#122201](https://github.com/anthropics/claude-code/issues/122201) [BUG] [Billing / Entitlement Bug] Paid Claude Pro reverted to Free — Claude Code blocked & Fin AI blocks human escalation `bug` `platform:windows` `area:auth`
- [#122200](https://github.com/anthropics/claude-code/issues/122200) Ultracode prompts tell the agent token cost is not a constraint; it spent my credits on tests nobody asked for `bug` `area:cost` `area:model` `area:desktop`
- [#122199](https://github.com/anthropics/claude-code/issues/122199) [BUG] Desktop: a session started over Remote Control always counts as "still working", so quitting warns every time `bug` `platform:windows` `area:desktop`
- [#122197](https://github.com/anthropics/claude-code/issues/122197) [Bug] Benign request incorrectly flagged `bug` `area:model` `needs-info` `platform:wsl`
- [#122191](https://github.com/anthropics/claude-code/issues/122191) Different sub context in a project will be good. Say App Development is the pro… `enhancement`
- [#122190](https://github.com/anthropics/claude-code/issues/122190) [FEATURE] Desktop: let me make a cloud environment the default for new sessions `enhancement` `platform:macos` `area:desktop`
- [#122189](https://github.com/anthropics/claude-code/issues/122189) Desktop app: cloud sessions started from the mobile app do not appear in the Code sidebar `enhancement` `platform:macos` `platform:ios` `area:claude-code-web`
- [#122179](https://github.com/anthropics/claude-code/issues/122179) [MODEL] Safety classifier stops replies about in-game weapons in Stormworks (Opus 5.6) `bug` `platform:linux` `area:model`
- [#122178](https://github.com/anthropics/claude-code/issues/122178) [BUG] Hidden sidebar reappears when resizing the window from the left edge (Linux) `bug` `has repro` `platform:linux` `area:desktop`
- [#122177](https://github.com/anthropics/claude-code/issues/122177) Auto-compact stops firing after `/model` switch while a precomputed summary is pending; `/compact` later applies the day-old summary `bug` `platform:macos` `area:core`
- [#122176](https://github.com/anthropics/claude-code/issues/122176) [GitHub integration] `bug` `needs-info` `github-integration`
- [#122175](https://github.com/anthropics/claude-code/issues/122175) [DOCS] Explain how to withdraw a saved sandbox website allowance `documentation` `enhancement` `area:docs` `area:sandbox`
- [#122174](https://github.com/anthropics/claude-code/issues/122174) [DOCS] Explain the terminal warning when a permission rule can’t be saved `documentation` `enhancement` `area:docs` `area:permissions`
- [#122173](https://github.com/anthropics/claude-code/issues/122173) Feature request: a floating mute button for voice calls `enhancement` `platform:macos` `area:desktop`
- [#122172](https://github.com/anthropics/claude-code/issues/122172) [DOCS] Explain which permission mode applies after rewinding a resumed or branched session `documentation` `enhancement` `area:docs` `area:permissions`
- [#122171](https://github.com/anthropics/claude-code/issues/122171) Remote Control on Windows is all or nothing. I want a project to work in one fo… `enhancement` `platform:windows` `area:security` `area:permissions`
- [#122170](https://github.com/anthropics/claude-code/issues/122170) 專案內的語音通話按鈕消失，網頁版與桌面版都一樣 (Voice mode button missing in Projects, web and desktop) `invalid`
- [#122169](https://github.com/anthropics/claude-code/issues/122169) [BUG] Desktop: outdated prompt suggestion reappears after a turn started by a background task `bug` `platform:windows` `platform:wsl` `area:desktop`

### OpenAI Codex (`openai/codex`)

**Stars:** 141,010 · **Open issues:** 32,033 · **Last push:** 4d ago

On January 2, 2027, there were no releases or merged pull requests for OpenAI Codex, indicating a routine maintenance day. Among the notable new issues, #72078 highlighted significant telemetry challenges during the Guardian review process, specifically concerning cache performance and usage visibility gaps. Additionally, #72151 reported a bug where the ChatGPT Plus usage allowance was erroneously exhausted after just over two minutes, and #72137 noted that the ChatGPT desktop app on Windows was stuck on an animated splash screen, preventing access. These ongoing issues underscore the continued focus on stability and performance improvements within the Codex ecosystem.

#### 🐛 New Issues
- [#72078](https://github.com/openai/codex/issues/72078) 3-month rollout telemetry: Guardian review (codex-auto-review) uncached burn, >1h idle cache cliff (99.3% → 28.2%), and usage-visibility gaps `bug` `rate-limits` `CLI` `subagent` 💬3
- [#72153](https://github.com/openai/codex/issues/72153) [macOS] LG UltraFine dictation times out after Codex starts capturing audio `bug` `app` 💬1
- [#72151](https://github.com/openai/codex/issues/72151) [Bug] Codex 5-hour usage allowance exhausted after only 2m 3s following reset — ChatGPT Plus `bug` `rate-limits` `context` 💬1
- [#72144](https://github.com/openai/codex/issues/72144) [macOS/Web] Daybreak switch is blocked by security-key setup prompt while CLI runs Daybreak Blue `bug` `codex-web` `auth` `safety-check` 💬1
- [#72142](https://github.com/openai/codex/issues/72142) desktop app chats not syncing `bug` `app` `session` 💬1
- [#72143](https://github.com/openai/codex/issues/72143) [TUI] `/cd` creates duplicate entries in `/agents` view `bug` `TUI` `CLI` `subagent` 💬1
- [#72146](https://github.com/openai/codex/issues/72146) Codex Desktop GPT-6.2 Sol repeatedly flags non-cybersecurity work `bug` `model-behavior` `windows-os` `app` 💬1
- [#72145](https://github.com/openai/codex/issues/72145) Codex macOS flags ordinary business development and cannot confirm feedback upload `bug` `app` `safety-check` 💬1
- [#72140](https://github.com/openai/codex/issues/72140) Blocked in codex for chat doing only maths/physics stuff `bug` `windows-os` `app` `safety-check` 💬1
- [#72137](https://github.com/openai/codex/issues/72137) [Windows] ChatGPT desktop app stuck indefinitely on animated OpenAI splash screen `bug` `windows-os` `app` `connectivity` 💬1
- [#72154](https://github.com/openai/codex/issues/72154) Stickers `enhancement` `app`
- [#72152](https://github.com/openai/codex/issues/72152) Codex mobile: Let users enable Persistent mode in an existing Remote Control chat `enhancement` `iOS` `remote`
- [#72150](https://github.com/openai/codex/issues/72150) The "retry without sandbox?" prompt does not say that the command may already have taken effect `bug` `sandbox` `CLI` `tool-calls`
- [#72149](https://github.com/openai/codex/issues/72149) [macOS] Chat and Work tabs reappear after opening a site for editing `bug`
- [#72148](https://github.com/openai/codex/issues/72148) SwiftUI State macro helper blocked during unsigned iOS simulator compilation in restricted Codex macOS task `bug` `sandbox`
- [#72147](https://github.com/openai/codex/issues/72147) [ChatGPT web] Auto-review repeatedly blocks feature-branch pushes to the owner’s verified private GitHub repository `bug` `model-behavior` `codex-web` `sandbox`
- [#72139](https://github.com/openai/codex/issues/72139) Windows elevated sandbox fails with CryptUnprotectData 0x8009000B — missing sandbox accounts and unavailable setup command `bug` `windows-os` `sandbox` `CLI`
- [#72138](https://github.com/openai/codex/issues/72138) [macOS] Subagent replies clear the parent’s answer while I’m reading it `bug` `app` `subagent`

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 110,527 · **Open issues:** 949 · **Last push:** 1h ago

On January 2, 2027, Gemini CLI released version v0.76.0-nightly.20270102.g4b0312ccb, which includes updates detailed in the full changelog compared to the previous nightly version. There were no merged pull requests, new issues, or significant bugs reported in the last 24 hours, indicating a routine maintenance day for the project. The release reflects continued development efforts, but overall activity was minimal, with no noteworthy changes beyond the new nightly version.

#### 🚀 New Releases
- [v0.76.0-nightly.20270102.g4b0312ccb](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20270102.g4b0312ccb) Release v0.76.0-nightly.20270102.g4b0312ccb

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,626 · **Open issues:** 2,287 · **Last push:** 2h ago

On January 2, 2027, GitHub Copilot CLI released three updates, with v1.0.130-24 introducing a significant improvement that allows most model switches made during a running turn to take effect on the next model request. Additionally, this update fixed issues related to keeping completed tool calls visible in session history and enhanced Plan mode to allow a plain PowerShell write of several values to a session file. Versions v1.0.130-25 and v1.0.130-26 included further fixes and changes. There were no merged pull requests today, but a new issue, #5898, was reported regarding MCP OAuth rejecting dynamically allocated loopback redirect URIs.

#### 🚀 New Releases
- [v1.0.130-26](https://github.com/github/copilot-cli/releases/tag/v1.0.130-26) 1.0.130-26
- [v1.0.130-25](https://github.com/github/copilot-cli/releases/tag/v1.0.130-25) 1.0.130-25
- [v1.0.130-24](https://github.com/github/copilot-cli/releases/tag/v1.0.130-24) 1.0.130-24

#### 🐛 New Issues
- [#5898](https://github.com/github/copilot-cli/issues/5898) MCP OAuth rejects dynamically allocated loopback redirect URI `triage`

#### 🔒 Closed Issues
- [#5125](https://github.com/github/copilot-cli/issues/5125) Add a way to track prompt execution time
- [#4033](https://github.com/github/copilot-cli/issues/4033) The "No, and tell copilot what to do option" isn't clear

### OpenCode (`anomalyco/opencode`)

**Stars:** 238,728 · **Open issues:** 3,862 · **Last push:** 1h ago

On January 2, 2027, OpenCode released the preview version `opencode-native 0.1.0-preview.12`, a new terminal client written in Rust that offers a similar user experience to the existing TUI and includes a built-in server. Significant merged changes included the addition of a "rune focus_tab" tool for managing open session tabs and a switch in device pairing to the new 22-character `opencode-pair-token/1`. In desktop updates, pinned sessions were prioritized over drafts in the navigation list, enhancing user workflow. Notably, a new issue, #77981, reported an `ECONNRESET` error during session draining on Android, drawing attention from users. Overall, the day saw productive advancements and some critical bugs that need addressing.

#### 🚀 New Releases
- [cli-rs-v0.1.0-preview.12](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.12) opencode-native 0.1.0-preview.12

#### ✅ Merged PRs
- [#78094](https://github.com/anomalyco/opencode/pull/78094) fix(desktop): hide Settings Devices tab when devices flag is off
- [#78095](https://github.com/anomalyco/opencode/pull/78095) fix(core): shrink and retry compaction on window-clamped length
- [#78093](https://github.com/anomalyco/opencode/pull/78093) chore: update nix hashes
- [#78091](https://github.com/anomalyco/opencode/pull/78091) fix(desktop): order pinned sessions before drafts in navigation list
- [#78017](https://github.com/anomalyco/opencode/pull/78017) feat(core): switch device pairing to 22-char opencode-pair-token/1
- [#78088](https://github.com/anomalyco/opencode/pull/78088) feat(desktop): add rune focus_tab tool for open session tabs
- [#78089](https://github.com/anomalyco/opencode/pull/78089) fix(desktop): require sized polling sources in opencode-p2p
- [#78025](https://github.com/anomalyco/opencode/pull/78025) chore: update nix hashes
- [#77923](https://github.com/anomalyco/opencode/pull/77923) feat(core): replace Code Mode llm() global with generate.text tool
- [#78080](https://github.com/anomalyco/opencode/pull/78080) feat(core): calibrate token estimation by script and model family
- [#78068](https://github.com/anomalyco/opencode/pull/78068) feat(desktop): stop displaying read tool images in timeline

#### 🐛 New Issues
- [#77981](https://github.com/anomalyco/opencode/issues/77981) session: ECONNRESET while draining session on Android/and-code (AI.Error.Transport) `pending close` `triaging` `type/bug` `area/network` 💬6
- [#78083](https://github.com/anomalyco/opencode/issues/78083) remote: OpenTunnel response body stalls for uncompressed responses larger than ~16 KB on Windows host `pending close` `triaging` `type/bug` `area/network` 💬3
- [#78090](https://github.com/anomalyco/opencode/issues/78090) desktop: Command shortcuts use Dvorak letter positions on macOS "Dvorak - QWERTY ⌘" layout `type/bug` `area/desktop` `version/v2` `platform/macos` 💬2
- [#78096](https://github.com/anomalyco/opencode/issues/78096) tui: /undo says "Nothing to undo" when the last prompt is not among the 20 loaded messages `type/bug` `status/repro-simulated` `area/tui` `version/v2` 💬2
- [#78086](https://github.com/anomalyco/opencode/issues/78086) [FEATURE]: /goal — re-setting a byte-identical objective after clear should restore the previous goal, not spawn a new one `type/feature` `area/core` `version/v2` `platform/linux` 💬2
- [#77992](https://github.com/anomalyco/opencode/issues/77992) desktop: [P0] Windows Rune window continuously repaints while visible (~13% app GPU, ~20% total GPU), 0% when minimized `type/bug` `area/desktop` `version/v2` `platform/windows` 💬2
- [#78082](https://github.com/anomalyco/opencode/issues/78082) Desktop thinking block displays text inside twice `reproduced` `type/bug` `area/providers` `inference/free-tier` 💬2
- [#78075](https://github.com/anomalyco/opencode/issues/78075) Reverting a compaction discards the held background summary, forcing a slow inline re-summary `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#78064](https://github.com/anomalyco/opencode/issues/78064) grep hides matches even when the full output fits the byte limit `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#77986](https://github.com/anomalyco/opencode/issues/77986) free-tier: repeated false-positive safety/content-filter blocks during normal coding session (iceman-free) `triaging` `type/bug` `area/providers` `inference/free-tier` 💬2
- [#78055](https://github.com/anomalyco/opencode/issues/78055) cli: {env:VAR} in cli.json is not expanded (worked in V1 tui.json) `reproduced` `type/bug` `area/tui` `version/v2` 💬2
- [#78041](https://github.com/anomalyco/opencode/issues/78041) server error `type/bug` `area/desktop` `version/v1` `platform/windows` 💬2
- [#78037](https://github.com/anomalyco/opencode/issues/78037) opencode-native: pinned sessions don't update in other open windows `reproduced` `type/bug` `area/tui` `version/v2` 💬2
- [#78109](https://github.com/anomalyco/opencode/issues/78109) [FEATURE]: Per-directory opt-out from history persistence (privacy mode) `type/feature` `area/sessions-storage` `version/v2` 💬1
- [#78108](https://github.com/anomalyco/opencode/issues/78108) [FEATURE]: Discover local MLX-Serve chat models alongside LM Studio and vLLM `type/feature` `area/providers` `version/v2` 💬1
- [#78107](https://github.com/anomalyco/opencode/issues/78107) [FEATURE]: desktop: bind Ctrl+PageUp/PageDown to previous/next tab on Windows and Linux `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#78105](https://github.com/anomalyco/opencode/issues/78105) device pairing race and revocation gaps `severity:high` `status/repro-simulated` 💬1
- [#78104](https://github.com/anomalyco/opencode/issues/78104) Desktop: Markdown rendering not applied to submitted user messages `type/bug` `area/desktop` `version/v2` `platform/macos` 💬1
- [#78103](https://github.com/anomalyco/opencode/issues/78103) [FEATURE]: fork dialog should offer compaction/goal checkpoints as fork points — core already supports arbitrary message boundaries `type/feature` `area/tui` `version/v2` `platform/linux` 💬1
- [#78099](https://github.com/anomalyco/opencode/issues/78099) Error: ConfigInvalidError `type/bug` `area/core` `version/v1` `platform/macos` 💬1
- [#78098](https://github.com/anomalyco/opencode/issues/78098) [FEATURE]: Support conditional branching in the question tool `type/feature` `area/core` `version/v2` 💬1
- [#78081](https://github.com/anomalyco/opencode/issues/78081) [FEATURE]: Discover local network servers via mDNS in client apps `type/feature` `version/v2` `area/mobile` `platform/ios` 💬1
- [#78078](https://github.com/anomalyco/opencode/issues/78078) [FEATURE]: Support audio content blocks over ACP `type/feature` `area/ide-acp` `version/v2` 💬1
- [#78077](https://github.com/anomalyco/opencode/issues/78077) [FEATURE]: Explain CLI log redaction in the troubleshooting guide `type/feature` `area/cli` `version/v2` 💬1
- [#78066](https://github.com/anomalyco/opencode/issues/78066) feat(workspace): ChronoVM bare-metal KVM microVM WorkspaceProvider (sub-120 ms boot, CoW suspend, $0/hr idle) `type/feature` `area/sdk-api` `version/v2` 💬1
- [#78063](https://github.com/anomalyco/opencode/issues/78063) Вы израсходовали бесплатные сообщения на сегодня. `type/bug` `area/providers` `inference/free-tier` `version/v1` 💬1
- [#78059](https://github.com/anomalyco/opencode/issues/78059) feature request: a demo video plugin `type/feature` `area/plugins` `version/v2` 💬1
- [#78046](https://github.com/anomalyco/opencode/issues/78046) [FEATURE]: Select reasoning effort for compatible models `type/feature` `area/providers` 💬1
- [#78045](https://github.com/anomalyco/opencode/issues/78045) "Select variant" dialogue only appears when Grok model is currently "Default" `type/feature` `area/tui` `version/v2` `platform/macos` 💬1
- [#78043](https://github.com/anomalyco/opencode/issues/78043) [FEATURE]: Projects sort and group by improvements `type/feature` `area/desktop` `version/v2` 💬1

#### 🔒 Closed Issues
- [#77981](https://github.com/anomalyco/opencode/issues/77981) session: ECONNRESET while draining session on Android/and-code (AI.Error.Transport)
- [#61202](https://github.com/anomalyco/opencode/issues/61202) Token estimate undercounts Korean/Chinese/Japanese text
- [#77986](https://github.com/anomalyco/opencode/issues/77986) free-tier: repeated false-positive safety/content-filter blocks during normal coding session (iceman-free)
- [#78041](https://github.com/anomalyco/opencode/issues/78041) server error
- [#78109](https://github.com/anomalyco/opencode/issues/78109) [FEATURE]: Per-directory opt-out from history persistence (privacy mode)
- [#78108](https://github.com/anomalyco/opencode/issues/78108) [FEATURE]: Discover local MLX-Serve chat models alongside LM Studio and vLLM
- [#78099](https://github.com/anomalyco/opencode/issues/78099) Error: ConfigInvalidError
- [#78066](https://github.com/anomalyco/opencode/issues/78066) feat(workspace): ChronoVM bare-metal KVM microVM WorkspaceProvider (sub-120 ms boot, CoW suspend, $0/hr idle)
- [#78063](https://github.com/anomalyco/opencode/issues/78063) Вы израсходовали бесплатные сообщения на сегодня.
- [#78059](https://github.com/anomalyco/opencode/issues/78059) feature request: a demo video plugin
- [#78046](https://github.com/anomalyco/opencode/issues/78046) [FEATURE]: Select reasoning effort for compatible models
- [#78045](https://github.com/anomalyco/opencode/issues/78045) "Select variant" dialogue only appears when Grok model is currently "Default"
- [#78043](https://github.com/anomalyco/opencode/issues/78043) [FEATURE]: Projects sort and group by improvements

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,769 · **Open issues:** 2,691 · **Last push:** <1h ago

On January 2, 2027, Qwen Code released version 0.36.0, which notably enhanced managed sessions by displaying a "Waiting for workspace access" status during tool mount retries without generating additional running tool rows. The nightly releases included v0.36.0-nightly.20270101.bcaf7986, which introduced a fix for scoping workspace tools in managed sessions, and v0.35.1-nightly.20270101.c0e750e1, which added features for tracking tools waiting for workspace access. Significant merged pull requests included updates to enhance retarget requests in the web shell and improvements to scheduling persistent Inbox PR tasks. Among new issues, the failure of the main CI process drew attention, particularly regarding problems with upstream warning displays in the test suite.

#### 🚀 New Releases
- [v0.36.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.36.0) Release v0.36.0
- [v0.36.0-nightly.20270101.bcaf7986](https://github.com/QwenLM/qwen-code/releases/tag/v0.36.0-nightly.20270101.bcaf7986) Release v0.36.0-nightly.20270101.bcaf7986
- [v0.35.1-nightly.20270101.c0e750e1](https://github.com/QwenLM/qwen-code/releases/tag/v0.35.1-nightly.20270101.c0e750e1) Release v0.35.1-nightly.20270101.c0e750e1
- [sdk-typescript-v0.1.67](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.67) SDK TypeScript Release v0.1.67

#### ✅ Merged PRs
- [#23652](https://github.com/QwenLM/qwen-code/pull/23652) feat(web-shell): Send retarget requests from overview stack popovers
- [#23298](https://github.com/QwenLM/qwen-code/pull/23298) feat(serve): schedule persistent Inbox PR tasks with latest-head-wins
- [#23785](https://github.com/QwenLM/qwen-code/pull/23785) test(managed-agent): isolate crash proxy traffic and delegation MySQL database

#### 🐛 New Issues
- [#23756](https://github.com/QwenLM/qwen-code/issues/23756) Main CI failed: Qwen Code CI — components/pr-panel/PrPanelView.retarget.test.tsx > … > hides the open-upstream warning until fallback retarg… (+2 more) `status/needs-triage` `type/bug` 💬5
- [#23763](https://github.com/QwenLM/qwen-code/issues/23763) deflake: packages/web-shell/client/components/pr-panel/PrPanelView.retarget.test.tsx › PrPanelView retarget support › hides the open-upstream warning until fallback retarget-info resolves `priority/P2` `type/bug` `status/ready-for-agent` `scope/web-shell` 💬4
- [#23740](https://github.com/QwenLM/qwen-code/issues/23740) Feature request: independently configurable Auto Mode classifier model and optional tool-free JSON `priority/P3` `type/feature-request` `category/configuration` `scope/settings` 💬4
- [#23599](https://github.com/QwenLM/qwen-code/issues/23599) tracking(web-shell): make daemon and Managed workspaces predictable in the same window `priority/P2` `type/feature-request` `scope/web-shell` `area: managed` 💬4
- [#23738](https://github.com/QwenLM/qwen-code/issues/23738) Mid-stream repetitive tool-call rejections skip automatic compaction and leave retries stuck `priority/P2` `type/bug` `category/core` `scope/token-management` 💬3
- [#23707](https://github.com/QwenLM/qwen-code/issues/23707) bug(harness): 1.x runtime lacks XML <tool_call> fallback recovery for OpenAI-compatible models/gateways `status/in-review` `priority/P0` `type/bug` `category/core` 💬3
- [#23706](https://github.com/QwenLM/qwen-code/issues/23706) Repeated read-only shell reads through code mode exec bypass the stall guard `status/in-review` `priority/P2` `type/bug` `category/tools` 💬3
- [#23727](https://github.com/QwenLM/qwen-code/issues/23727) bug(harness): persistent HTTP 429 with Retry-After: 0 performs retries without emitting api_retry frames in stream-json `priority/P3` `status/needs-triage` `type/bug` `category/cli` 💬3
- [#23726](https://github.com/QwenLM/qwen-code/issues/23726) bug(harness): headless mid-stream SSE disconnect concatenates partial and continuation text into result without delimiter or retry signal `priority/P2` `type/bug` `category/cli` `scope/non-interactive` 💬3
- [#23705](https://github.com/QwenLM/qwen-code/issues/23705) Repeated read-only shell calls escape stall detection when two commands alternate `priority/P2` `type/bug` `category/core` `scope/shell` 💬3
- [#23701](https://github.com/QwenLM/qwen-code/issues/23701) Keep deferred MCP reminders and declarations on one policy decision `priority/P3` `type/feature-request` `category/core` `scope/mcp` 💬3
- [#23708](https://github.com/QwenLM/qwen-code/issues/23708) bug(harness): --output-format stream-json prints non-JSON "Skill **<name>** activated." line to stdout `priority/P2` `type/bug` `category/cli` `scope/non-interactive` 💬3
- [#23684](https://github.com/QwenLM/qwen-code/issues/23684) Web Shell: the Managed session tasks button announces environment information after Worker release `status/in-review` `priority/P3` `type/bug` `category/ui` 💬3
- [#23755](https://github.com/QwenLM/qwen-code/issues/23755) Managed Agent: a Turn stays blocked after the Harness loses the control plane for more than 30 s `priority/P2` `type/bug` `area: managed` 💬2
- [#23728](https://github.com/QwenLM/qwen-code/issues/23728) fix(managed-agent): external workspace permanently deadlocks in CLOSING after Worker or server restart `priority/P1` `type/bug` `managed-agent-server` 💬2
- [#23759](https://github.com/QwenLM/qwen-code/issues/23759) Release Failed for v0.36.0-nightly.20270101.f9b7b78b on 2027-01-01 `type/bug` `status/ready-for-agent` 💬2
- [#23762](https://github.com/QwenLM/qwen-code/issues/23762) AUTO mode: the classifier reviews a sub-agent's call without seeing what that sub-agent did `priority/P1` `type/bug` `category/core` 💬2
- [#23736](https://github.com/QwenLM/qwen-code/issues/23736) Read-only shell stall guard resets its streak when LLM and command latency reaches 10s `status/needs-triage` `type/bug` 💬2
- [#23743](https://github.com/QwenLM/qwen-code/issues/23743) feat(managed-agent): Show the replies of Turns that the Harness starts itself `priority/P2` `type/feature-request` `roadmap/background-automation` `scope/web-shell` 💬2
- [#23737](https://github.com/QwenLM/qwen-code/issues/23737) Repeated identical custom-CLI or piped shell queries bypass stalled-tool recovery `priority/P2` `type/bug` `category/core` `scope/shell` 💬2
- [#23699](https://github.com/QwenLM/qwen-code/issues/23699) Repeated failing shell calls with changing arguments bypass stall detection `priority/P2` `status/needs-triage` `type/bug` `category/core` 💬2
- [#23725](https://github.com/QwenLM/qwen-code/issues/23725) bug(harness): headless /goal pollutes stream-json stdout via createNonInteractiveUI and exits 0 after hitting 100-turn safety limit `priority/P2` `status/needs-triage` `type/bug` `category/cli` 💬2
- [#23710](https://github.com/QwenLM/qwen-code/issues/23710) qwen serve --managed: startup failure on locked/unavailable managed DB reports only 409 workspace_unavailable, root cause hidden in server.log `priority/P2` `type/bug` `daemon` `area: managed` 💬2
- [#23723](https://github.com/QwenLM/qwen-code/issues/23723) Managed Agent vs daemon — runtime performance baseline (startup latency, resident memory, call-path hops) `status/on-hold` `category/performance` `status/ready-for-human` `autofix/skip` 💬2
- [#23722](https://github.com/QwenLM/qwen-code/issues/23722) managed-local serve orphans Java control-plane process (deleted cwd, still listening) after interrupted/e2e run `priority/P2` `type/bug` `area: managed` 💬2
- [#23690](https://github.com/QwenLM/qwen-code/issues/23690) Managed Agent: closing a cancelled Shell waiter retries while another session owns the directory `status/in-review` `type/bug` `area: managed` `managed-agent-server` 💬2
- [#23689](https://github.com/QwenLM/qwen-code/issues/23689) Goal Stages confirmation banner offers only "Confirm and continue" — no reject/dismiss action, overlays the conversation `status/in-review` 💬2
- [#23692](https://github.com/QwenLM/qwen-code/issues/23692) bug(harness): specifier-qualified coreTools entries (e.g. Bash(gh issue view)) cause startup rule inversion to deny the base tool `status/needs-triage` `type/bug` `1.x` 💬1
- [#23698](https://github.com/QwenLM/qwen-code/issues/23698) Repeated failing shell calls escape stall detection when three or more commands cycle `status/in-review` `priority/P1` `type/bug` `category/core` 💬1
- [#23700](https://github.com/QwenLM/qwen-code/issues/23700) Make tool-definition limit failures actionable `priority/P2` `status/needs-triage` `type/feature-request` `category/tools` 💬1
- [#23758](https://github.com/QwenLM/qwen-code/issues/23758) Main CI failed: SDK Java — HostedProcessCrashIT.processCrashesNeverReplayHostedToolsOnMySql (+1 more) `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2027-01-01)
- [#23492](https://github.com/QwenLM/qwen-code/issues/23492) Main CI failed: E2E Tests — interactive/tui-agent-loop-parity.test.ts > … > 'a UserPromptSubmit hook that blocks' (+1 more)
- [#3520](https://github.com/QwenLM/qwen-code/issues/3520) Tool ran without output or errors
- [#23581](https://github.com/QwenLM/qwen-code/issues/23581) deflake: packages/serve/src/server/session-list-etag.live-overlay.test.ts › session-list stable persisted page & O(live) overlay > reuses persisted baseline, org snapshot, sidecars, and cron state on live-only misses without re-reading disk
- [#22906](https://github.com/QwenLM/qwen-code/issues/22906) Managed Agent: Support cross-workspace task delegation and follow-ups like qwen serve
- [#23756](https://github.com/QwenLM/qwen-code/issues/23756) Main CI failed: Qwen Code CI — components/pr-panel/PrPanelView.retarget.test.tsx > … > hides the open-upstream warning until fallback retarg… (+2 more)
- [#23279](https://github.com/QwenLM/qwen-code/issues/23279) General-purpose subagents fail with HTTP 400 when more than 128 tools are available
- [#23763](https://github.com/QwenLM/qwen-code/issues/23763) deflake: packages/web-shell/client/components/pr-panel/PrPanelView.retarget.test.tsx › PrPanelView retarget support › hides the open-upstream warning until fallback retarget-info resolves
- [#4046](https://github.com/QwenLM/qwen-code/issues/4046) unavailability of rewind in certain sessions
- [#23706](https://github.com/QwenLM/qwen-code/issues/23706) Repeated read-only shell reads through code mode exec bypass the stall guard
- [#23705](https://github.com/QwenLM/qwen-code/issues/23705) Repeated read-only shell calls escape stall detection when two commands alternate
- [#23701](https://github.com/QwenLM/qwen-code/issues/23701) Keep deferred MCP reminders and declarations on one policy decision
- [#23449](https://github.com/QwenLM/qwen-code/issues/23449) bug(desktop): browser-local UI settings (font size, chat width, panel state) reset on every restart — per-origin localStorage lost with the ephemeral daemon port
- [#23684](https://github.com/QwenLM/qwen-code/issues/23684) Web Shell: the Managed session tasks button announces environment information after Worker release
- [#23755](https://github.com/QwenLM/qwen-code/issues/23755) Managed Agent: a Turn stays blocked after the Harness loses the control plane for more than 30 s
- [#23728](https://github.com/QwenLM/qwen-code/issues/23728) fix(managed-agent): external workspace permanently deadlocks in CLOSING after Worker or server restart
- [#23759](https://github.com/QwenLM/qwen-code/issues/23759) Release Failed for v0.36.0-nightly.20270101.f9b7b78b on 2027-01-01
- [#23466](https://github.com/QwenLM/qwen-code/issues/23466) feat(managed-agent): Support baseline and path-scoped Workspace rules from .qwen/rules/
- [#23710](https://github.com/QwenLM/qwen-code/issues/23710) qwen serve --managed: startup failure on locked/unavailable managed DB reports only 409 workspace_unavailable, root cause hidden in server.log
- [#23690](https://github.com/QwenLM/qwen-code/issues/23690) Managed Agent: closing a cancelled Shell waiter retries while another session owns the directory
- [#23689](https://github.com/QwenLM/qwen-code/issues/23689) Goal Stages confirmation banner offers only "Confirm and continue" — no reject/dismiss action, overlays the conversation
- [#3924](https://github.com/QwenLM/qwen-code/issues/3924) Show TODO for sub-agent
- [#10246](https://github.com/QwenLM/qwen-code/issues/10246) qwen serve 似乎无法重命名成功？
- [#23545](https://github.com/QwenLM/qwen-code/issues/23545) Main CI failed: Desktop Checks — Desktop Checks > … > Run actions/upload-artifact@043fb46d1a93c77aae656e7c1c64a875d1fc6a0a (+4 more)
- [#23698](https://github.com/QwenLM/qwen-code/issues/23698) Repeated failing shell calls escape stall detection when three or more commands cycle
- [#23758](https://github.com/QwenLM/qwen-code/issues/23758) Main CI failed: SDK Java — HostedProcessCrashIT.processCrashesNeverReplayHostedToolsOnMySql (+1 more)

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

**Stars:** 397,274 · **Open issues:** 9,756 · **Last push:** <1h ago

On January 2, 2027, OpenClaw released v2027.1.1-beta.1, highlighting new defaults that allow paired Macs and Linux machines to host chats automatically, with an option for command-only mode. This release also introduced a streamlined setup option to sign in to OpenRouter for free. Additionally, several important fixes were merged, including adjustments to the gateway to prevent unbounded session growth and an enhancement to the iOS app that ensures long chats remain usable despite slower history rebuilding. Among the new issues, a significant bug was reported regarding the crashing of GPU drivers when using the OpenClaw UI, highlighting ongoing stability challenges.

#### 🚀 New Releases
- [v2027.1.1-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2027.1.1-beta.1) openclaw 2027.1.1-beta.1
- [v2026.12.27](https://github.com/openclaw/openclaw/releases/tag/v2026.12.27) openclaw 2026.12.27
- [v2026.12.26](https://github.com/openclaw/openclaw/releases/tag/v2026.12.26) openclaw 2026.12.26

#### ✅ Merged PRs
- [#238886](https://github.com/openclaw/openclaw/pull/238886) fix(android): let release checks finish with the current menu and button names
- [#238871](https://github.com/openclaw/openclaw/pull/238871) fix: use a person's own tool limits in Side chat, apps and plugin helpers
- [#238892](https://github.com/openclaw/openclaw/pull/238892) fix(doctor): say why limited QQBot approvals are off
- [#238849](https://github.com/openclaw/openclaw/pull/238849) fix(postgres): stop blaming unrelated chats for write delays
- [#238895](https://github.com/openclaw/openclaw/pull/238895) fix(gateway): use the shared access check for restart messages
- [#232386](https://github.com/openclaw/openclaw/pull/232386) fix(gateway): pass policy-scoped mediaAccess to source reply transcript mirror
- [#238365](https://github.com/openclaw/openclaw/pull/238365) fix(doctor): preserve the selected profile in disable unused skills hint
- [#238877](https://github.com/openclaw/openclaw/pull/238877) fix(agents): stop result retries that cannot succeed and show why
- [#230953](https://github.com/openclaw/openclaw/pull/230953) fix: use the configured system agent for single-agent memory CLI commands
- [#238084](https://github.com/openclaw/openclaw/pull/238084) perf(ios): skip duplicate offline removal check on first active scene after launch restore
- [#233251](https://github.com/openclaw/openclaw/pull/233251) improve: open large Skill Library files and chat attachments faster
- [#238847](https://github.com/openclaw/openclaw/pull/238847) fix(postgres): let a new chat start while another chat is blocked
- [#237906](https://github.com/openclaw/openclaw/pull/237906) fix: keep long chats usable when rebuilding their history is slow
- [#238355](https://github.com/openclaw/openclaw/pull/238355) fix(doctor): preserve the selected CLI context in the heartbeat task repair hint
- [#238789](https://github.com/openclaw/openclaw/pull/238789) feat(ios): send a message that didn't reach another chat again
- [#238840](https://github.com/openclaw/openclaw/pull/238840) chore(postgres): check that saved tool scores survive an upgrade
- [#205767](https://github.com/openclaw/openclaw/pull/205767) fix: say which agent's session store blocked an update and why
- [#238543](https://github.com/openclaw/openclaw/pull/238543) fix: stop an empty MCP server name from selecting every server
- [#238717](https://github.com/openclaw/openclaw/pull/238717) fix(cli): show the retained agent when templates add runs out of space
- [#238857](https://github.com/openclaw/openclaw/pull/238857) fix(ui): keep iOS theme generation from failing the export check
- [#238835](https://github.com/openclaw/openclaw/pull/238835) fix: use the channel's default bot for group tool limits
- [#238854](https://github.com/openclaw/openclaw/pull/238854) fix(agents): clear the unused Codex harness ID from dependency checks
- [#238863](https://github.com/openclaw/openclaw/pull/238863) fix(test): cover the automatic agent settings save after reconnect
- [#238674](https://github.com/openclaw/openclaw/pull/238674) improve(usage): show which models make up a session creator’s token total
- [#238092](https://github.com/openclaw/openclaw/pull/238092) perf(ios): defer inline code UIFontMetrics scaling until a code run is styled
- [#238781](https://github.com/openclaw/openclaw/pull/238781) fix: save chat messages during compaction and show pending confirmation
- [#238864](https://github.com/openclaw/openclaw/pull/238864) fix(doctor): finish when a deleted agent left an import receipt
- [#238144](https://github.com/openclaw/openclaw/pull/238144) fix: stop losing OpenRouter videos when one status check fails
- [#238035](https://github.com/openclaw/openclaw/pull/238035) perf(ios): filter settled liveWake in transcript presentation
- [#205219](https://github.com/openclaw/openclaw/pull/205219) fix: send configured topP to Bedrock model families that accept it
- [#228480](https://github.com/openclaw/openclaw/pull/228480) chore(linux): check Omarchy widget backups across reinstalls
- [#238027](https://github.com/openclaw/openclaw/pull/238027) perf(ios): keep rendered previews when confirming sent photo albums
- [#238859](https://github.com/openclaw/openclaw/pull/238859) fix(test): check partial usage after refreshing Chat Context
- [#238090](https://github.com/openclaw/openclaw/pull/238090) fix: keep queued messages sent for you after a restart
- [#238069](https://github.com/openclaw/openclaw/pull/238069) perf(ios): filter side chat lookup event subscription to sessions.changed
- [#237862](https://github.com/openclaw/openclaw/pull/237862) fix: keep queued messages visible when chat reconnects
- [#238856](https://github.com/openclaw/openclaw/pull/238856) fix: use a team's tool limits in Teams threads
- [#238019](https://github.com/openclaw/openclaw/pull/238019) perf(ios): avoid portrait drawer chat pane updates and unused slide anchors
- [#238129](https://github.com/openclaw/openclaw/pull/238129) fix: keep failed replies readable as the next queued message starts
- [#237890](https://github.com/openclaw/openclaw/pull/237890) fix(logging): keep the Gateway responsive when stdout or stderr is redirected to a log file
- [#217649](https://github.com/openclaw/openclaw/pull/217649) fix(codex): show why a background process failed in cron warnings
- [#238845](https://github.com/openclaw/openclaw/pull/238845) fix(automations): pause automations while their owner has no access
- [#226921](https://github.com/openclaw/openclaw/pull/226921) test(android): share Gateway handshake fixtures across JVM tests
- [#236687](https://github.com/openclaw/openclaw/pull/236687) fix: skip unused image providers when the model can read a screenshot
- [#226210](https://github.com/openclaw/openclaw/pull/226210) fix: keep Stop working when session reads are busy
- [#235223](https://github.com/openclaw/openclaw/pull/235223) fix: keep streamed chat text in place when a tool starts or a reply is saved
- [#211470](https://github.com/openclaw/openclaw/pull/211470) fix: record skill usage for native CLI reads in prepared and sandboxed runs
- [#237162](https://github.com/openclaw/openclaw/pull/237162) improve: use less mobile data on Android while your chats update
- [#237576](https://github.com/openclaw/openclaw/pull/237576) fix: edit a refused Android notification reply instead of typing it again
- [#238642](https://github.com/openclaw/openclaw/pull/238642) fix(android): open the conversation you tapped after the app restarts
- [#238641](https://github.com/openclaw/openclaw/pull/238641) fix(android): keep the app responsive when it opens while connecting
- [#225920](https://github.com/openclaw/openclaw/pull/225920) fix: show a healthy Gateway right away when its service uses a resident wrapper
- [#238133](https://github.com/openclaw/openclaw/pull/238133) fix(ios): keep open chat menus steady while the agent works
- [#238042](https://github.com/openclaw/openclaw/pull/238042) fix: keep earlier chat messages still while a follow-up waits to appear
- [#238061](https://github.com/openclaw/openclaw/pull/238061) fix: show an interactive preview as soon as the answer finishes
- [#237898](https://github.com/openclaw/openclaw/pull/237898) fix: keep embedded chat pictures from resizing after they appear
- [#238832](https://github.com/openclaw/openclaw/pull/238832) fix(ui): keep a failed Stop visible when its pause could not be saved
- [#237841](https://github.com/openclaw/openclaw/pull/237841) fix: keep your place when scrolling back down as older chat messages load
- [#238828](https://github.com/openclaw/openclaw/pull/238828) fix: follow a Discord server's tool limits in web chat
- [#237913](https://github.com/openclaw/openclaw/pull/237913) fix: stop chat from bouncing when you send a multiline message
- [#236448](https://github.com/openclaw/openclaw/pull/236448) fix: macOS window titles follow the app language
- [#238823](https://github.com/openclaw/openclaw/pull/238823) fix(memory): keep indexing when an extra folder loses access
- [#238787](https://github.com/openclaw/openclaw/pull/238787) perf(ios): don't reload skills, settings and tools for every chat
- [#238838](https://github.com/openclaw/openclaw/pull/238838) fix(test): check the silent provider retry for the active Code Mode run
- [#238051](https://github.com/openclaw/openclaw/pull/238051) fix(ios): let taps reach controls after a toast disappears
- [#238826](https://github.com/openclaw/openclaw/pull/238826) fix(ios): save and apply the Gateway theme only when it changes
- [#238834](https://github.com/openclaw/openclaw/pull/238834) refactor(ui): start waiting messages after a refresh without a second idle check
- [#238739](https://github.com/openclaw/openclaw/pull/238739) fix: hand over all waiting command results of a request in one turn
- [#237915](https://github.com/openclaw/openclaw/pull/237915) fix: stop chat from skipping a page when scrolling up
- [#238829](https://github.com/openclaw/openclaw/pull/238829) fix(automations): deliver the first result of an automation in a new chat
- [#238460](https://github.com/openclaw/openclaw/pull/238460) fix: keep corrections in the current reply during memory saves
- [#238714](https://github.com/openclaw/openclaw/pull/238714) refactor(gateway): simplify worker live-event test fixtures
- [#238713](https://github.com/openclaw/openclaw/pull/238713) fix: stop the current reply without losing messages still waiting to reach it
- [#237884](https://github.com/openclaw/openclaw/pull/237884) fix: let skills_read recognize skill names with different capitalization
- [#237921](https://github.com/openclaw/openclaw/pull/237921) fix(gateway): keep the Gateway responsive when Control UI subscribes to many session PRs
- [#238765](https://github.com/openclaw/openclaw/pull/238765) fix(postgres): keep tool usage moving when another chat is blocked
- [#238813](https://github.com/openclaw/openclaw/pull/238813) perf(ios): unlock an automation after one request instead of three
- [#238790](https://github.com/openclaw/openclaw/pull/238790) fix(ios): keep an approval on Resolving while its result is checked
- [#238815](https://github.com/openclaw/openclaw/pull/238815) fix(ios): don't suggest commands that only work in another channel
- [#238821](https://github.com/openclaw/openclaw/pull/238821) fix(gateway): tell people when a crashed turn can't be resumed
- [#227710](https://github.com/openclaw/openclaw/pull/227710) feat(android): ask a Side Chat question without leaving the current draft
- [#233527](https://github.com/openclaw/openclaw/pull/233527) fix(android): close the keyboard after you send a chat message
- [#237977](https://github.com/openclaw/openclaw/pull/237977) improve(android): open a new chat with a skill suggestion in the draft
- [#205229](https://github.com/openclaw/openclaw/pull/205229) fix: let the sessions tool clear a thinking override
- [#236614](https://github.com/openclaw/openclaw/pull/236614) fix(android): keep finished questions in their place in the chat
- [#226662](https://github.com/openclaw/openclaw/pull/226662) feat: save or share chat attachments from the Android app
- [#237826](https://github.com/openclaw/openclaw/pull/237826) improve(android): compare daily usage by agent and choose the period
- [#238810](https://github.com/openclaw/openclaw/pull/238810) fix(ui): keep messages stopped offline on hold after a page reload
- [#211666](https://github.com/openclaw/openclaw/pull/211666) fix: capture trajectories from third-party agent harnesses
- [#237825](https://github.com/openclaw/openclaw/pull/237825) improve(android): compare native usage, recorded costs and plan limits without inventing totals
- [#237783](https://github.com/openclaw/openclaw/pull/237783) improve(android): confirm the exact automation to delete
- [#237782](https://github.com/openclaw/openclaw/pull/237782) feat(android): create an automation from a schedule or an editable example
- [#238634](https://github.com/openclaw/openclaw/pull/238634) fix: deliver background command results through configured backups
- [#238818](https://github.com/openclaw/openclaw/pull/238818) fix: keep WhatsApp album captions in text replies to photos
- [#238817](https://github.com/openclaw/openclaw/pull/238817) fix: show this computer's network address once the network is back
- [#237781](https://github.com/openclaw/openclaw/pull/237781) improve(android): edit a schedule or command trigger without losing unsaved changes
- [#237166](https://github.com/openclaw/openclaw/pull/237166) fix(ui): clarify latest run input excludes reported cache
- [#237779](https://github.com/openclaw/openclaw/pull/237779) improve(android): distinguish run outcomes from delivery failures in automation history
- [#237115](https://github.com/openclaw/openclaw/pull/237115) fix(ui): keep partial chat context visible
- [#238803](https://github.com/openclaw/openclaw/pull/238803) fix(ui): settle a settings save after the connection drops
- [#237778](https://github.com/openclaw/openclaw/pull/237778) improve(android): pause, resume or run the selected automation and check its result
- [#237114](https://github.com/openclaw/openclaw/pull/237114) fix(ui): show context breakdowns for routed models
- [#237777](https://github.com/openclaw/openclaw/pull/237777) improve(android): find an automation and inspect its schedule and current state
- [#237734](https://github.com/openclaw/openclaw/pull/237734) feat(android): follow a plugin install from confirmation to its recorded result
- [#214558](https://github.com/openclaw/openclaw/pull/214558) fix: send Telegram reactions on topic text replies to the topic session
- [#237345](https://github.com/openclaw/openclaw/pull/237345) fix: keep one Slack progress card when someone posts elsewhere in the channel
- [#237729](https://github.com/openclaw/openclaw/pull/237729) feat(android): inspect the exact plugin recommended in a chat
- [#207736](https://github.com/openclaw/openclaw/pull/207736) fix: reduce "No such tool available" errors on Claude CLI
- [#238764](https://github.com/openclaw/openclaw/pull/238764) improve(postgres): distinguish writer lock waits from statement time
- [#237712](https://github.com/openclaw/openclaw/pull/237712) feat(android): inspect installed plugins and safely disable the selected one
- [#238806](https://github.com/openclaw/openclaw/pull/238806) fix(codex): keep reply instructions under the byte limit in chats without task cards
- [#237954](https://github.com/openclaw/openclaw/pull/237954) feat: the iOS app follows your Control UI theme and fonts
- [#237655](https://github.com/openclaw/openclaw/pull/237655) improve(android): review and install the right ClawHub release without repeating an install
- [#238769](https://github.com/openclaw/openclaw/pull/238769) fix: use the group's own bot for web chat tool limits
- [#237653](https://github.com/openclaw/openclaw/pull/237653) improve(android): show why a skill is unavailable before changing it
- [#237800](https://github.com/openclaw/openclaw/pull/237800) improve(android): show the selected agent before a new chat sends its first message
- [#237869](https://github.com/openclaw/openclaw/pull/237869) feat(android): keep a partial reply on screen when the connection drops
- [#238085](https://github.com/openclaw/openclaw/pull/238085) fix: show both dashes in Android chat messages and the message box
- [#237852](https://github.com/openclaw/openclaw/pull/237852) improve(android): reply to a message or passage without losing the draft
- [#238795](https://github.com/openclaw/openclaw/pull/238795) fix(android): keep the session time pattern out of the text check
- [#237725](https://github.com/openclaw/openclaw/pull/237725) improve(android): answer private setup questions outside the conversation
- [#237724](https://github.com/openclaw/openclaw/pull/237724) improve(android): choose what your agent can use on this phone
- [#238534](https://github.com/openclaw/openclaw/pull/238534) fix(discord): use the same channel rule for access and tools
- [#238804](https://github.com/openclaw/openclaw/pull/238804) fix(automations): clear the old waiting reason after a pause
- [#237824](https://github.com/openclaw/openclaw/pull/237824) feat(android): find a message inside the open chat
- [#237708](https://github.com/openclaw/openclaw/pull/237708) improve(android): see what Android allows the app to use
- [#237695](https://github.com/openclaw/openclaw/pull/237695) improve(android): see which channel account failed and read its log entry
- [#238758](https://github.com/openclaw/openclaw/pull/238758) fix(gateway): continue channel and main chat turns after a crash
- [#237629](https://github.com/openclaw/openclaw/pull/237629) improve(android): see which device you are approving before you pair it
- [#237790](https://github.com/openclaw/openclaw/pull/237790) feat(android): start a chat offline and deliver it once to the right place
- [#238768](https://github.com/openclaw/openclaw/pull/238768) chore(postgres): test writer reservations after a session queue drains
- [#237789](https://github.com/openclaw/openclaw/pull/237789) feat(android): fix a failed message without sending it twice
- [#238682](https://github.com/openclaw/openclaw/pull/238682) fix: use edited text in queued Discord DMs
- [#238785](https://github.com/openclaw/openclaw/pull/238785) fix: keep sent files working in forks after the original chat is deleted
- [#238791](https://github.com/openclaw/openclaw/pull/238791) fix(automations): keep earlier automations running as before after an update
- [#237788](https://github.com/openclaw/openclaw/pull/237788) feat(android): hold Send to guide the reply or wait for the next turn
- [#238766](https://github.com/openclaw/openclaw/pull/238766) fix(postgres): let Stop save before queued writes in other chats
- [#237747](https://github.com/openclaw/openclaw/pull/237747) feat(android): review, edit or discard messages that wait for the reply
- [#234291](https://github.com/openclaw/openclaw/pull/234291) improve: spend less CPU splitting long unbroken lines in Discord replies
- [#237745](https://github.com/openclaw/openclaw/pull/237745) improve(android): show what is sending and stop a reply without losing queued messages
- [#237775](https://github.com/openclaw/openclaw/pull/237775) improve(android): send a suggestion to the owner without granting approval rights
- [#237787](https://github.com/openclaw/openclaw/pull/237787) improve: review changed files and a chat's pull requests on Android
- [#237786](https://github.com/openclaw/openclaw/pull/237786) improve: open the automation a chat created from that chat on Android
- [#238794](https://github.com/openclaw/openclaw/pull/238794) refactor(doctor): decide QQBot access in one place
- [#238551](https://github.com/openclaw/openclaw/pull/238551) fix: speed up read-only Gateway connections with a device token
- [#237785](https://github.com/openclaw/openclaw/pull/237785) feat: find a chat's files and save a copy of it on Android
- [#237628](https://github.com/openclaw/openclaw/pull/237628) improve(android): choose which apps' notifications reach your agent, and where
- [#238732](https://github.com/openclaw/openclaw/pull/238732) fix: keep the Linux npx CLI after state-only uninstall
- [#238799](https://github.com/openclaw/openclaw/pull/238799) fix(ci): recognize the iOS Access restart test in Knip
- [#237784](https://github.com/openclaw/openclaw/pull/237784) improve: know what a rewind or reset removes before confirming on Android
- [#237772](https://github.com/openclaw/openclaw/pull/237772) feat: see and stop the device a chat runs on from Android
- [#215183](https://github.com/openclaw/openclaw/pull/215183) fix: show messages from retained sessions after agent removal
- [#238626](https://github.com/openclaw/openclaw/pull/238626) fix: finish the reply by itself when the AI service stops answering
- [#238752](https://github.com/openclaw/openclaw/pull/238752) fix: keep the built-in agent's work when the disk is full
- [#237769](https://github.com/openclaw/openclaw/pull/237769) feat: invite people to a chat and set their access from Android
- [#198472](https://github.com/openclaw/openclaw/pull/198472) fix: stop rewriting stuck media deliveries every second
- [#237762](https://github.com/openclaw/openclaw/pull/237762) feat: see who is viewing or typing in a shared chat on Android
- [#238757](https://github.com/openclaw/openclaw/pull/238757) fix: tell people to disable a built-in plugin when they try to uninstall it
- [#238796](https://github.com/openclaw/openclaw/pull/238796) perf(ui): load older messages faster in chats with long agent turns
- [#238669](https://github.com/openclaw/openclaw/pull/238669) fix(ios): group commands that automatic review allowed
- [#238797](https://github.com/openclaw/openclaw/pull/238797) test(ui): run the side chat archive test with a page
- [#238725](https://github.com/openclaw/openclaw/pull/238725) fix(ui): send messages written offline to the Gateway queue
- [#238771](https://github.com/openclaw/openclaw/pull/238771) refactor(ios): drop the assistant avatar column no app shows
- [#237752](https://github.com/openclaw/openclaw/pull/237752) feat: see a chat's details on Android without leaving it
- [#237689](https://github.com/openclaw/openclaw/pull/237689) fix: keep your draft and show where shared items will go on Android
- [#237686](https://github.com/openclaw/openclaw/pull/237686) improve(android): find a message across sessions
- [#237685](https://github.com/openclaw/openclaw/pull/237685) improve(android): keep the agent and current chat menu within reach
- [#237684](https://github.com/openclaw/openclaw/pull/237684) improve(android): open the selected agent’s conversations from the drawer or Overview
- [#237683](https://github.com/openclaw/openclaw/pull/237683) improve(android): file, snooze or archive a chat and bring it back safely
- [#231791](https://github.com/openclaw/openclaw/pull/231791) fix: keep streamed replies in order after a slow message arrives
- [#237682](https://github.com/openclaw/openclaw/pull/237682) improve(android): follow a conversation across branches and related sessions
- [#238767](https://github.com/openclaw/openclaw/pull/238767) fix(ios): keep text readable after you send or delete a mention
- [#237681](https://github.com/openclaw/openclaw/pull/237681) improve(android): open the same session menu from either list
- [#238770](https://github.com/openclaw/openclaw/pull/238770) fix(agents): don't repeat a command's result after its turn succeeded
- [#238772](https://github.com/openclaw/openclaw/pull/238772) refactor(shared): share selected-day creator accounting between usage overview builders
- [#237680](https://github.com/openclaw/openclaw/pull/237680) improve(android): choose and reorder pages in the drawer
- [#237678](https://github.com/openclaw/openclaw/pull/237678) improve(android): keep session priorities and filters consistent in the drawer and Sessions
- [#237768](https://github.com/openclaw/openclaw/pull/237768) improve(android): edit the current goal without losing an unconfirmed change
- [#237750](https://github.com/openclaw/openclaw/pull/237750) improve(android): hide task progress and restore it from Chat settings
- [#237705](https://github.com/openclaw/openclaw/pull/237705) improve(android): review a command once and see who decided it in chat or settings
- [#238013](https://github.com/openclaw/openclaw/pull/238013) feat: archive side chats from the side chat itself
- [#237704](https://github.com/openclaw/openclaw/pull/237704) improve(android): recover a blocked workspace without losing a draft
- [#238755](https://github.com/openclaw/openclaw/pull/238755) fix(ui): send the first message after the connection drops while its worker starts
- [#236741](https://github.com/openclaw/openclaw/pull/236741) fix(skills): let the goplaces and wacli skills install their Homebrew tools
- [#237767](https://github.com/openclaw/openclaw/pull/237767) improve(android): follow delegated work and stop only the selected worker
- [#235851](https://github.com/openclaw/openclaw/pull/235851) fix: stop telling Codex it can suggest tasks in chats without cards
- [#237764](https://github.com/openclaw/openclaw/pull/237764) improve(android): identify each message by participant, chat or channel
- [#237760](https://github.com/openclaw/openclaw/pull/237760) improve(android): follow a live step in Activity
- [#238760](https://github.com/openclaw/openclaw/pull/238760) refactor(agents): share empty finalizer decisions and typed missing-answer reasons
- [#238761](https://github.com/openclaw/openclaw/pull/238761) refactor(sessions): narrow pending input transaction ownership
- [#237872](https://github.com/openclaw/openclaw/pull/237872) fix: let the Swift tools installer use directories with spaces
- [#238776](https://github.com/openclaw/openclaw/pull/238776) fix: keep the Android photo layout test passing
- [#237758](https://github.com/openclaw/openclaw/pull/237758) improve(android): show one clear work summary in chat
- [#238554](https://github.com/openclaw/openclaw/pull/238554) chore(release): close out 2026.12.27 on main
- [#237754](https://github.com/openclaw/openclaw/pull/237754) improve(android): keep each reply easy to follow as it streams
- [#238684](https://github.com/openclaw/openclaw/pull/238684) refactor(clawrouter): share speech request expectations across native and manifest tests
- [#237723](https://github.com/openclaw/openclaw/pull/237723) improve(android): keep your place when chat history loads in separate pages
- [#237703](https://github.com/openclaw/openclaw/pull/237703) feat(android): start calls without video and recover when a call ends
- [#238740](https://github.com/openclaw/openclaw/pull/238740) refactor(ci): check optional macOS AOT artifacts without Python
- [#238754](https://github.com/openclaw/openclaw/pull/238754) refactor(gateway): remove duplicate terminal producer settlement
- [#237702](https://github.com/openclaw/openclaw/pull/237702) feat(android): keep the spoken reply on screen when audio fails
- [#238749](https://github.com/openclaw/openclaw/pull/238749) fix(doctor): keep host logging out of plugin discovery and config repairs
- [#238738](https://github.com/openclaw/openclaw/pull/238738) refactor(ci): verify iOS Access restarts without Python
- [#237701](https://github.com/openclaw/openclaw/pull/237701) feat(android): say which device needs attention before starting Talk
- [#238746](https://github.com/openclaw/openclaw/pull/238746) refactor(cron): share update draft preparation and delivery retargeting
- [#237700](https://github.com/openclaw/openclaw/pull/237700) feat(android): keep voice settings usable while the Gateway is offline
- [#237738](https://github.com/openclaw/openclaw/pull/237738) feat(android): return to the same model and draft after provider sign-in
- [#238753](https://github.com/openclaw/openclaw/pull/238753) refactor(process): share respawn shutdown escalation timers
- [#237737](https://github.com/openclaw/openclaw/pull/237737) feat(android): inspect the context attached to a turn and how much it used
- [#238715](https://github.com/openclaw/openclaw/pull/238715) fix: keep the latest screenshot in text-only Gemini forks
- [#238731](https://github.com/openclaw/openclaw/pull/238731) fix(automations): save who scheduled a reminder
- [#238745](https://github.com/openclaw/openclaw/pull/238745) fix: stop the sidebar filter test failing when its phone sheet closes
- [#237736](https://github.com/openclaw/openclaw/pull/237736) feat(android): choose chat permissions and web search access from the shield
- [#233999](https://github.com/openclaw/openclaw/pull/233999) fix: skip voice checks while writing or sending a chat message
- [#238729](https://github.com/openclaw/openclaw/pull/238729) refactor(active-memory): share French past-recall patterns
- [#237735](https://github.com/openclaw/openclaw/pull/237735) improve(android): choose a model, effort and speed without losing a draft
- [#238742](https://github.com/openclaw/openclaw/pull/238742) refactor(msteams): share attachment ordering for media advertisement and download
- [#237640](https://github.com/openclaw/openclaw/pull/237640) feat(android): finish provider sign-in through the browser or an API key
- [#238707](https://github.com/openclaw/openclaw/pull/238707) fix: show how to recover when a Control UI update can’t start
- [#235825](https://github.com/openclaw/openclaw/pull/235825) feat: edit unsent Web Chat messages without losing a newer draft
- [#238616](https://github.com/openclaw/openclaw/pull/238616) fix(ios): offer Try again when a reply failed
- [#237639](https://github.com/openclaw/openclaw/pull/237639) feat(android): check a provider account before removing its sign-in
- [#237766](https://github.com/openclaw/openclaw/pull/237766) improve(android): retry sharing a workspace file without downloading it again
- [#237638](https://github.com/openclaw/openclaw/pull/237638) feat(android): check which sign-in methods and limits belong to each account
- [#237698](https://github.com/openclaw/openclaw/pull/237698) improve: read workspace files on Android and recover an interrupted preview
- [#237743](https://github.com/openclaw/openclaw/pull/237743) improve(android): switch between diagrams or JSON and their source
- [#238751](https://github.com/openclaw/openclaw/pull/238751) fix: bring the Control UI release build back under its CSS limit
- [#237637](https://github.com/openclaw/openclaw/pull/237637) improve(android): find configured models by provider and readiness
- [#238643](https://github.com/openclaw/openclaw/pull/238643) perf(ios): load skills and settings once when a new chat is sent
- [#237740](https://github.com/openclaw/openclaw/pull/237740) improve(android): quote the exact lines of a code block in a draft
- [#237720](https://github.com/openclaw/openclaw/pull/237720) improve(android): mention a participant without changing the message recipient
- [#237719](https://github.com/openclaw/openclaw/pull/237719) improve(android): insert a skill prompt into a draft before sending
- [#238649](https://github.com/openclaw/openclaw/pull/238649) fix: keep Gemini video descriptions on the preferred account after chat limits
- [#237710](https://github.com/openclaw/openclaw/pull/237710) improve(android): connect a requested tool and choose which tools this chat may use
- [#237699](https://github.com/openclaw/openclaw/pull/237699) improve(android): choose whether to send dictated text or a voice note
- [#238730](https://github.com/openclaw/openclaw/pull/238730) test(ios): check taps in text inputs without the screenshot job
- [#238547](https://github.com/openclaw/openclaw/pull/238547) fix: stop GPT-Live audio from sending an extra frame after the clock stops
- [#238546](https://github.com/openclaw/openclaw/pull/238546) fix: stop reusing a database connection after an uncertain write
- [#237676](https://github.com/openclaw/openclaw/pull/237676) improve(android): preview attachments and retry only the file that failed to prepare
- [#238716](https://github.com/openclaw/openclaw/pull/238716) chore(release): update appcast for 2026.12.27
- [#237671](https://github.com/openclaw/openclaw/pull/237671) improve(android): review photos, camera captures and location from Add
- [#237670](https://github.com/openclaw/openclaw/pull/237670) improve(android): keep the composer compact and its model picker on one row
- [#237718](https://github.com/openclaw/openclaw/pull/237718) improve(android): keep reactions attached to the right message
- [#237716](https://github.com/openclaw/openclaw/pull/237716) improve(android): read, listen to or inspect the message you hold
- [#235879](https://github.com/openclaw/openclaw/pull/235879) fix: show private child results in visible sessions that an agent spawned
- [#238623](https://github.com/openclaw/openclaw/pull/238623) fix(ios): send the selected message with /btw
- [#222728](https://github.com/openclaw/openclaw/pull/222728) improve(postgres): reduce blocking between independent chat sessions
- [#237714](https://github.com/openclaw/openclaw/pull/237714) improve(android): read wide tables and formulas without moving the chat
- [#238647](https://github.com/openclaw/openclaw/pull/238647) refactor(test): share Periphery comment report fixtures and rejection checks
- [#238727](https://github.com/openclaw/openclaw/pull/238727) fix(ios): a network change no longer freezes a connection that is closing
- [#234750](https://github.com/openclaw/openclaw/pull/234750) fix: show Copy code on short code blocks in Android chat
- [#237709](https://github.com/openclaw/openclaw/pull/237709) improve(android): retry a failed preview without reloading the chat
- [#235852](https://github.com/openclaw/openclaw/pull/235852) fix: stop false subagent settlement warnings after finished requests
- [#237647](https://github.com/openclaw/openclaw/pull/237647) improve(android): find or add a Gateway and confirm it before leaving the current one
- [#237646](https://github.com/openclaw/openclaw/pull/237646) improve(android): sign out of the right account without losing saved Gateways

#### 🐛 New Issues
- [#238499](https://github.com/openclaw/openclaw/issues/238499) [Bug]: Ollama app and Messages directly to agent by wsl work fine, but when I use openclaw ui, gpu drivers crash and no answer comes back `bug` `bug:crash` `P2` `clawsweeper:needs-info` 💬6
- [#238708](https://github.com/openclaw/openclaw/issues/238708) [Bug]: Quota-resume handoff message is sent in one run and missing from the next, shifting history and breaking the prompt cache `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#238697](https://github.com/openclaw/openclaw/issues/238697) [Bug]: Gateway dashboard sessions (agent:*:dashboard:*) grow unboundedly and can never be compacted — optimistic-concurrency guard rejects every CLI attempt `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦐 gold shrimp` 💬4
- [#238582](https://github.com/openclaw/openclaw/issues/238582) [Bug]: `openclaw update --json` logs routine progress at ERROR level (2026.12.27) `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#238870](https://github.com/openclaw/openclaw/issues/238870) [Bug]: Gateway repeatedly retries catalog worker startup when the spawn broker cannot listen (EPERM) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#238778](https://github.com/openclaw/openclaw/issues/238778) [Bug]: update blocked at acp-session-metadata — deleted agents (receipts/hr) leave deferred-plugin-session-import receipts with no supported retire path `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#238855](https://github.com/openclaw/openclaw/issues/238855) [Bug]: Browser Talk on Gemini Live hides the agent's final answer, even when the call ended before it was spoken `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#238852](https://github.com/openclaw/openclaw/issues/238852) [Bug]: Control UI rewind loses the message when clicked twice, or when you type, while the reply is pending `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#238278](https://github.com/openclaw/openclaw/issues/238278) [Bug]: Long-lived session toolbelt desync — tool_search returns a tool but calls fail with "Tool is not loaded in this session" `bug` `bug:behavior` `P2` `clawsweeper:needs-info` 💬2
- [#238747](https://github.com/openclaw/openclaw/issues/238747) [Bug]: WebChat attachment Download button does nothing (no request reaches gateway) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#238711](https://github.com/openclaw/openclaw/issues/238711) [Bug]: Late tool-start progress event after the reply operation completed crashes the Gateway ("Cannot borrow execution from a completed session operation") `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#238304](https://github.com/openclaw/openclaw/issues/238304) [Bug]: Tracked browser tab close retries forever (every 5 min) when an existing-session profile is unreachable `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#238627](https://github.com/openclaw/openclaw/issues/238627) [Feature]: Let manual `/compact` read the warm prompt cache too (follow-up to #204111) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#238544](https://github.com/openclaw/openclaw/issues/238544) Host context-compaction path: tool-result reducer reports zero reducible chars under exec-heavy load; compaction delegated for sessions with no turn store; `recoverContextPressure` passes budget+1 as current token count `P2` `clawsweeper:needs-live-repro` `impact:session-state` `issue-rating: 🐚 platinum hermit` 💬2
- [#238671](https://github.com/openclaw/openclaw/issues/238671) SQLite: periodic WAL maintenance can skip planner statistics on SQLITE_BUSY without reporting a deferral `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#238675](https://github.com/openclaw/openclaw/issues/238675) Changed Node test plan flags the resend integration test as unexpected `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:not-repro-on-main` 💬2
- [#238287](https://github.com/openclaw/openclaw/issues/238287) [Bug]: Gateway health refresh fails for every channel while one channel plugin is being replaced (2026.12.26) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#238885](https://github.com/openclaw/openclaw/issues/238885) Android release check fails on main because it looks for old menu and button names `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238915](https://github.com/openclaw/openclaw/issues/238915) Open Reasoning panel loses text selection while thinking streams and collapses when the reply finishes `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#238904](https://github.com/openclaw/openclaw/issues/238904) iOS: Add Reaction opens the letter keyboard for emoji outside the shortcuts `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238901](https://github.com/openclaw/openclaw/issues/238901) Production export check flags the console sink on main `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238911](https://github.com/openclaw/openclaw/issues/238911) Model picker search input receives focus later when opened by pointer `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` 💬1
- [#238906](https://github.com/openclaw/openclaw/issues/238906) [Bug]: Claude CLI loses files written before a tool call when Telegram shows a live preview `clawsweeper:intake:bug` 💬1
- [#238909](https://github.com/openclaw/openclaw/issues/238909) iOS: Chat strip behind the open sidebar keeps the previous theme's tint until the sidebar closes `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` 💬1
- [#238907](https://github.com/openclaw/openclaw/issues/238907) [Bug]: Speech-only text and its [[tts:text]] tags are sent as chat text when speech is off `clawsweeper:intake:bug` 💬1
- [#238908](https://github.com/openclaw/openclaw/issues/238908) [Bug]: Telegram upload keeps running after /stop or a time limit, and holds back the reply `clawsweeper:intake:bug` 💬1
- [#238364](https://github.com/openclaw/openclaw/issues/238364) Doctor disable-unused-skills hint omits the selected --profile context `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#238878](https://github.com/openclaw/openclaw/issues/238878) Chat can show a session ID or omit the name of the automation that sent a message `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238898](https://github.com/openclaw/openclaw/issues/238898) fix(ios): slash command menu overlaps attached photos in the composer `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238865](https://github.com/openclaw/openclaw/issues/238865) Choose a theme and accent color in the iOS app `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#238880](https://github.com/openclaw/openclaw/issues/238880) iOS: Settings navigation bar titles fall back to the system font under custom themes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238897](https://github.com/openclaw/openclaw/issues/238897) [Bug]: Pending steering messages in Web Chat render as full-width queue rows and shift the conversation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238890](https://github.com/openclaw/openclaw/issues/238890) iOS: Grouped list cards in Usage, Automations, and Files keep the previous theme's dark color after switching Gateways `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238896](https://github.com/openclaw/openclaw/issues/238896) [Bug]: Android: the first message of a new chat ignores your model and effort choice `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#238354](https://github.com/openclaw/openclaw/issues/238354) Doctor heartbeat-task migration hint omits the selected --profile or --container `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#238887](https://github.com/openclaw/openclaw/issues/238887) Android store screenshots can't finish because the script waits for old screen text `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238721](https://github.com/openclaw/openclaw/issues/238721) Signal: cross-channel send inherits source accountId, plugin silently drops socketPath and dials 127.0.0.1:8080 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#238850](https://github.com/openclaw/openclaw/issues/238850) Production export check flags the theme font table used by the iOS generator `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238882](https://github.com/openclaw/openclaw/issues/238882) fix(ios): chat photos flash blank gray placeholders on send, confirmation, and scroll `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238853](https://github.com/openclaw/openclaw/issues/238853) Dependency checks flag the embedded runner’s Codex harness ID as an unused export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238862](https://github.com/openclaw/openclaw/issues/238862) Agent settings browser test misses the automatic save after reconnecting `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238873](https://github.com/openclaw/openclaw/issues/238873) [Feature]: Add a comment to the option you choose when an agent asks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238866](https://github.com/openclaw/openclaw/issues/238866) [Bug]: Agent can't remove its own automation when the automation reports the work is done `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#238858](https://github.com/openclaw/openclaw/issues/238858) Chat Context browser test expects the controls to disappear when only the report is missing `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238640](https://github.com/openclaw/openclaw/issues/238640) [Bug]: Starting Android from a chat notification can open the wrong conversation `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#238639](https://github.com/openclaw/openclaw/issues/238639) [Bug]: Android can stop responding when the app opens during a Gateway connection `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#238844](https://github.com/openclaw/openclaw/issues/238844) Note: browser profile isolation is unclear when the same site is signed in across profiles `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#238837](https://github.com/openclaw/openclaw/issues/238837) Gateway Code Mode test expects a timeout when the provider goes silent `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238825](https://github.com/openclaw/openclaw/issues/238825) iOS app saves and applies an unchanged Gateway theme again `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238830](https://github.com/openclaw/openclaw/issues/238830) Control UI: Sent message previews take up too much space in chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238831](https://github.com/openclaw/openclaw/issues/238831) [Bug]: Teams DM announcements arrive but delivery stays unknown, causing recurring watchers to repeat alerts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#238777](https://github.com/openclaw/openclaw/issues/238777) Android chat readers always stop waiting for the keyboard after one second `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238712](https://github.com/openclaw/openclaw/issues/238712) Stop on iOS can discard waiting messages instead of stopping the current reply `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238590](https://github.com/openclaw/openclaw/issues/238590) [Bug]: exec completion turn gets no model fallback after /model, so the finished command's result is lost `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238809](https://github.com/openclaw/openclaw/issues/238809) [Bug]: Hosted MCP relay returns “Unknown client” when reconnecting an existing ChatGPT connector `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `impact:auth-provider` 💬1
- [#238805](https://github.com/openclaw/openclaw/issues/238805) Codex reply instructions exceed the byte limit in chats without task cards `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238811](https://github.com/openclaw/openclaw/issues/238811) [Bug]: Configured thinkingDefault is laundered into openclawThinkingExplicit=true on the run path, silencing plugin adaptation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238808](https://github.com/openclaw/openclaw/issues/238808) How should a third-party contextEngine legitimately persist a compaction boundary? (SDK params + minimal safe change) `P3` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` 💬1
- [#238798](https://github.com/openclaw/openclaw/issues/238798) Knip reports the iOS Access restart check as unused `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238800](https://github.com/openclaw/openclaw/issues/238800) Native translation check fails on Android clock formats 💬1
- [#238792](https://github.com/openclaw/openclaw/issues/238792) [Feature]: Allow session-scoped callers to receive replies to authorized peer sessions_send runs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238793](https://github.com/openclaw/openclaw/issues/238793) [Bug]: `plugins list --json` reports "loaded" when runtime registration fails `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#238788](https://github.com/openclaw/openclaw/issues/238788) [Feature]: Let a Gateway use a separate PostgreSQL reader for selected reporting queries `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238783](https://github.com/openclaw/openclaw/issues/238783) [Bug]: macOS: bundled plugins are blocked when OpenClaw is launched through a path with different capitalization `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#238774](https://github.com/openclaw/openclaw/issues/238774) [Bug]: Gateway startup still repeats one missing plugin path and plugin-skill warning despite #235057 `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#238736](https://github.com/openclaw/openclaw/issues/238736) Doctor loads host logging during plugin catalog discovery and config repairs `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#238744](https://github.com/openclaw/openclaw/issues/238744) Closing the sidebar filter on a phone can cancel its animations and fail the browser test `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238750](https://github.com/openclaw/openclaw/issues/238750) [Bug]: Control UI release build exceeds the CSS limit by 6 bytes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#238743](https://github.com/openclaw/openclaw/issues/238743) Google Chat plugin: DM replies are force-flattened — configured replyToMode has no effect in DMs; every reply spawns a new conversation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238734](https://github.com/openclaw/openclaw/issues/238734) [Bug]: Dependency check flags the schema migration result reader as unused `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#238728](https://github.com/openclaw/openclaw/issues/238728) [Feature]: Allow plan–execute–verify at any reasoning effort, with delegation reserved for Ultra `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238719](https://github.com/openclaw/openclaw/issues/238719) Knip reports the macOS sleep frame audit as unused during dependency checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238188](https://github.com/openclaw/openclaw/issues/238188) [Feature]: Route realtime Voice Call consults by remote number and direction `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238648](https://github.com/openclaw/openclaw/issues/238648) [Feature]: Let browser Talk users switch chats and explicitly resume voice input `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238701](https://github.com/openclaw/openclaw/issues/238701) Discord thread: native /status and the model picker show the agent default while typed messages run on the parent channel's /model selection (display paths never get ModelParentSessionKey) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#238189](https://github.com/openclaw/openclaw/issues/238189) [Feature]: Let an outbound Voice Call consult the conversation that placed it `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238666](https://github.com/openclaw/openclaw/issues/238666) [Feature]: Knowledge conversation Scribes: support a fixed start date for ongoing learning `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238661](https://github.com/openclaw/openclaw/issues/238661) Node CI fails to start sandbox measurement tests without Bun `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238470](https://github.com/openclaw/openclaw/issues/238470) agents_wait doesn't say which model answered after a fallback `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238658](https://github.com/openclaw/openclaw/issues/238658) [Bug]: Skill Workshop applies stale drafts over newer skill revisions without conflict detection `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238644](https://github.com/openclaw/openclaw/issues/238644) Listing session tools can stall the Gateway when policy excludes web search `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238636](https://github.com/openclaw/openclaw/issues/238636) [Bug]: OpenAI model discovery sends a self-hosted transcription server's key to api.openai.com when the media entry has no `capabilities` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238635](https://github.com/openclaw/openclaw/issues/238635) [Bug]: path find loses valid matches or returns a different entry for keys containing control characters `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#238624](https://github.com/openclaw/openclaw/issues/238624) [Bug]: Edited conversation Scribe instructions silently drop listing activity and requeue reviewed chats `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#238622](https://github.com/openclaw/openclaw/issues/238622) [Bug]: In exec allowlist mode, an allowed command can start any program through `RIPGREP_CONFIG_PATH` or `SYSTEMD_PAGER` in the `env` parameter `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238609](https://github.com/openclaw/openclaw/issues/238609) Resume leaves a message paused after stopping a reply in Web Chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238545](https://github.com/openclaw/openclaw/issues/238545) [Feature]: Show each provider’s share of a selected model’s tokens in Usage `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#238561](https://github.com/openclaw/openclaw/issues/238561) [Bug]: Agents on Claude CLI can't send with the message tool from web chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#238602](https://github.com/openclaw/openclaw/issues/238602) [Feature]: Per-run pause request and settlement receipt for external schedulers `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238593](https://github.com/openclaw/openclaw/issues/238593) Opening Changes in an unread chat can leave the file list empty `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238596](https://github.com/openclaw/openclaw/issues/238596) [Bug]: model tool-call arguments can contain leaked markup fragments that reach tool dispatch verbatim `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:other` 💬1
- [#238496](https://github.com/openclaw/openclaw/issues/238496) Update failure: outcome (2026.12.19) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#238521](https://github.com/openclaw/openclaw/issues/238521) [Bug]: Stopping a reply to a queued message loses its text after reload `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#238569](https://github.com/openclaw/openclaw/issues/238569) Gateway stream reassignment test fails on the first missing-owner alert `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#238556](https://github.com/openclaw/openclaw/issues/238556) The saved chat browser test can lose its snapshot before the chat opens `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#238567](https://github.com/openclaw/openclaw/issues/238567) [Feature]: A browser timer is NOT a replacement for Gateway-side scheduled retries — please reconsider the closure of #208875 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238562](https://github.com/openclaw/openclaw/issues/238562) macOS app: turning off "Keep OpenClaw running" or pausing loses settings kept only in the service environment file `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#238553](https://github.com/openclaw/openclaw/issues/238553) Supported bootstrap flow for a remote Paperclip operator without sharing the Gateway token? `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#238775](https://github.com/openclaw/openclaw/issues/238775) Android photo layout test fails on main

#### 🔒 Closed Issues
- [#212026](https://github.com/openclaw/openclaw/issues/212026) Supported first update for a macOS LaunchAgent with active work preserved?
- [#211410](https://github.com/openclaw/openclaw/issues/211410) [Bug]: an operator can't resolve a retained automation blocker (blocked/needs_attention) from the Gateway
- [#210831](https://github.com/openclaw/openclaw/issues/210831) [Bug]: transient retry window carried over from earlier failure: late-turn overload gets 0/8 retries after successful responses (regression of #148755)
- [#186494](https://github.com/openclaw/openclaw/issues/186494) [Bug]: Android keeps expired/answered secret prompt cards docked — /reset doesn't clear them, only force-stop does
- [#211516](https://github.com/openclaw/openclaw/issues/211516) mcp serve: exec/plugin approvals are never pushed to MCP clients, and expiry is silent and indistinguishable from unknown
- [#204998](https://github.com/openclaw/openclaw/issues/204998) agents: sessions tool cannot clear a thinking override (thinkingLevel default/inherit/reset rejected as invalid)
- [#195520](https://github.com/openclaw/openclaw/issues/195520) ACPX: the stalled-run watchdog stops long ACP turns after about six minutes
- [#210915](https://github.com/openclaw/openclaw/issues/210915) Telegram reports timeout after plugin replacement has already applied; model auth error obscures outcome
- [#212297](https://github.com/openclaw/openclaw/issues/212297) [Feature]: Doctor results in the Control UI: per-check records, last-checked time and recheck for one item
- [#212292](https://github.com/openclaw/openclaw/issues/212292) [Bug]: CLI backends pass runtime context to agent_end as the user's message text
- [#211534](https://github.com/openclaw/openclaw/issues/211534) [Bug]: OpenRouter Anthropic routes reject an assistant-last turn (prefill 400), masked by silent fallback routing
- [#211464](https://github.com/openclaw/openclaw/issues/211464) [Feature]: Add a Knowledge section to the iOS app
- [#211190](https://github.com/openclaw/openclaw/issues/211190) [Bug]: Plugin source admission re-parses every plugin's import graph on every gateway start (fsCache disabled), 2–4 min startup on macOS
- [#232747](https://github.com/openclaw/openclaw/issues/232747) [Feature]: Search in the Android app should also find words inside your chats, not only chat names
- [#230957](https://github.com/openclaw/openclaw/issues/230957) [Bug]: Block streaming: when one block reply takes over 15 s to send, later blocks are skipped and the final reply is suppressed (silent truncation)
- [#166215](https://github.com/openclaw/openclaw/issues/166215) [Bug]: Mattermost: mid-turn block replies fail with "Mattermost runtime not initialized" (streaming.mode "off" + block.enabled) while the final delivers
- [#212020](https://github.com/openclaw/openclaw/issues/212020) Update failure: outcome (2026.12.1)
- [#211846](https://github.com/openclaw/openclaw/issues/211846) Windows: elevated gateway install --force moves an interactive task to S4U and the interactive CLI cannot supervise it
- [#211701](https://github.com/openclaw/openclaw/issues/211701) [Bug]: Ctrl-C on a local agent turn orphans a process holding the state DB; later --local runs demand "exclusive offline state ownership" and point at a gateway that isn't running
- [#211686](https://github.com/openclaw/openclaw/issues/211686) [Bug]: Windows npm backup stops at managed-browser directory realpath with EPERM and no actionable recovery diagnostic
- [#211621](https://github.com/openclaw/openclaw/issues/211621) [Bug]: Templates detail page previews only SOUL.md, though the docs say all workspace files are readable before Add
- [#211120](https://github.com/openclaw/openclaw/issues/211120) [Bug]: Stop does not end the model loop, and a run starts with continuation=restart without a gateway restart
- [#210911](https://github.com/openclaw/openclaw/issues/210911) [Bug]: SQLite automatic session maintenance fails every cycle on one agent DB, and the error is logged as `{}`
- [#238582](https://github.com/openclaw/openclaw/issues/238582) [Bug]: `openclaw update --json` logs routine progress at ERROR level (2026.12.27)
- [#214087](https://github.com/openclaw/openclaw/issues/214087) MCP loopback: capability reads after the first `await` in tool resolution fail with "Session capability metadata requires worker preparation"
- [#201908](https://github.com/openclaw/openclaw/issues/201908) Matrix ingress: one undecryptable event blocks the room lane for 24h+ with no signal
- [#138499](https://github.com/openclaw/openclaw/issues/138499) [Bug]: Timed-out cron session leaves session-scoped CLI task running
- [#192734](https://github.com/openclaw/openclaw/issues/192734) Backport request: extended-stable 2026.9.36 and latest 2026.10.10 lack #186085, so Claude CLI token frames are charged in full
- [#193594](https://github.com/openclaw/openclaw/issues/193594) [Bug]: Memory Core CLI ignores configured systemAgent for single-agent commands
- [#232406](https://github.com/openclaw/openclaw/issues/232406) [Bug]: Android chat loses answered questions and your answers after a restart
- [#222492](https://github.com/openclaw/openclaw/issues/222492) [Bug]: Codex plugin reload across versions leaves the old app-server alive; its sessions fail with "thread already has an active writer"
- [#179962](https://github.com/openclaw/openclaw/issues/179962) [Bug] Usage-limit 429 is slept out in full when its message embeds a Python-style dict: the long-window check reads the redacted text
- [#185879](https://github.com/openclaw/openclaw/issues/185879) CLI `message send` runs two full agent-DB integrity checks after the Slack post, then exits 1 with "Delivery platform claim was lost" (2026.10.7, macOS)
- [#212334](https://github.com/openclaw/openclaw/issues/212334) docs(agents): say where learned lessons go, so they stay out of AGENTS.md
- [#212307](https://github.com/openclaw/openclaw/issues/212307) [Feature]: Mention gate for Slack group DMs
- [#212269](https://github.com/openclaw/openclaw/issues/212269) [Bug]: iOS chat leaves an undismissable quoted-message block
- [#212253](https://github.com/openclaw/openclaw/issues/212253) Link Weeny.Cloud one-click setup from the VPS guide
- [#212207](https://github.com/openclaw/openclaw/issues/212207) [Bug]: /readyz stays ready while Gateway maintenance timers have stopped firing
- [#212136](https://github.com/openclaw/openclaw/issues/212136) [Feature]: Privacy-preserving targeted context diagnostics
- [#212126](https://github.com/openclaw/openclaw/issues/212126) [Feature]: Add WorldRouter as a bundled model provider
- [#211932](https://github.com/openclaw/openclaw/issues/211932) Active Memory: let operators add literal recall-intent phrases alongside the built-ins
- [#211914](https://github.com/openclaw/openclaw/issues/211914) Update failure: gateway-recovery-verification (2026.12.2)
- [#211883](https://github.com/openclaw/openclaw/issues/211883) [Bug]: Mobile Control UI counts an idle cron-target session as a running subagent
- [#211863](https://github.com/openclaw/openclaw/issues/211863) Doctor migration backups in a configured external agent database root cannot be safely retired
- [#211661](https://github.com/openclaw/openclaw/issues/211661) [Bug]: Third-party plugin harnesses do not receive a trajectory recorder
- [#211647](https://github.com/openclaw/openclaw/issues/211647) [Bug]: 2026.12.1 WSL gateway restart intermittently restarts twice and times out
- [#211620](https://github.com/openclaw/openclaw/issues/211620) [Feature]: Add a copy button to Template file previews in the Control UI
- [#211608](https://github.com/openclaw/openclaw/issues/211608) Copilot Auto can show “selected model unavailable” on a successful Control UI reply
- [#211562](https://github.com/openclaw/openclaw/issues/211562) Codex: report omitted tool-output images with count and source references
- [#211548](https://github.com/openclaw/openclaw/issues/211548) Quiet automation run is marked failed when the model revises its accepted record_result
- [#211531](https://github.com/openclaw/openclaw/issues/211531) Recurring condition job stops evaluating after a cold-start admission failure, and a heartbeat waits until shutdown
- [#211527](https://github.com/openclaw/openclaw/issues/211527) [Bug]: Managed llama.cpp setup rejects 8 GiB hosts unless 6 GiB is free at that moment
- [#211489](https://github.com/openclaw/openclaw/issues/211489) [Feature]: Configurable Responses model for Codex OAuth image generation (currently hard-coded to gpt-6-astra)
- [#211468](https://github.com/openclaw/openclaw/issues/211468) [Feature]: diagnostics-otel: expose content-free tool result status on tool.execution spans
- [#211427](https://github.com/openclaw/openclaw/issues/211427) [Bug]: doctor reports a Matrix account's client/credentials.sqlite as a "state" store with 40 pending migrations (false warning that --fix never clears)
- [#211397](https://github.com/openclaw/openclaw/issues/211397) Docs: explain reconnecting to an existing hosted Chrome desktop after pause
- [#211393](https://github.com/openclaw/openclaw/issues/211393) [Bug]: Automations Owner field cannot set the ownership required for chat edits
- [#211326](https://github.com/openclaw/openclaw/issues/211326) before_prompt_build toolsAllow keeps denied tool definitions in the model request (docs: [] submits no optional tools)
- [#211289](https://github.com/openclaw/openclaw/issues/211289) Local CLI control-plane writes show device=unknown-device ip=unknown-ip, so the writing process cannot be identified
- [#211146](https://github.com/openclaw/openclaw/issues/211146) [Feature]: Add native memory-wiki entity upserts
- [#211085](https://github.com/openclaw/openclaw/issues/211085) [Feature request]: Keep the chat navigation menu accessible while scrolling on mobile
- [#211078](https://github.com/openclaw/openclaw/issues/211078) [Bug]: Dashboard widget links never open: host link forwarding doesn't fire for target=_blank, ⌘-click or middle-click
- [#211046](https://github.com/openclaw/openclaw/issues/211046) Feature: Add Workflow for Manual Version Bumps
- [#210951](https://github.com/openclaw/openclaw/issues/210951) Path searches rescan earlier JSONL rows for every match
- [#210933](https://github.com/openclaw/openclaw/issues/210933) TUI: assistant messages duplicate (2-3x) in chat log after long sessions; finalizeAssistant lacks identity dedup that addUser has
- [#236101](https://github.com/openclaw/openclaw/issues/236101) [Bug]: Failed background Antigravity runs are reported to the parent chat as "completed"
- [#232371](https://github.com/openclaw/openclaw/issues/232371) [Bug]: Pictures the assistant sends in Telegram show up as a file name in the Control UI
- [#225919](https://github.com/openclaw/openclaw/issues/225919) [Bug]: health and status wait a minute and report a healthy Gateway as unreachable when the service uses a resident wrapper
- [#237870](https://github.com/openclaw/openclaw/issues/237870) [Bug]: skills_read resolves skill names case-sensitively while the CLI and the Control UI skill menu accept any case
- [#226661](https://github.com/openclaw/openclaw/issues/226661) [Feature]: Android chat needs Save and Share actions for assistant-sent videos, files and images
- [#172275](https://github.com/openclaw/openclaw/issues/172275) Android relay Talk aborts the accepted agent consult when Talk fails (for example on audio focus loss)
- [#198483](https://github.com/openclaw/openclaw/issues/198483) claude-cli runtime: system prompt lists bare tool names ("call exact"), but only mcp__openclaw__<name> is callable
- [#218465](https://github.com/openclaw/openclaw/issues/218465) [Bug]: A chat.send run can end silent without calling the model when a sub-agent status lands after its message
- [#198958](https://github.com/openclaw/openclaw/issues/198958) [Bug]: memory-core heading-only chunk merge produces 8000-byte chunks that non-native OpenAI-compatible embedding endpoints reject (400/1210), aborting the whole index rebuild
- [#233372](https://github.com/openclaw/openclaw/issues/233372) [Bug]: Android chat repeats the time under every note the agent writes while it works
- [#219752](https://github.com/openclaw/openclaw/issues/219752) [Bug]: Retrying config.set during a deferred channel reload stalls both writes for five minutes
- [#238304](https://github.com/openclaw/openclaw/issues/238304) [Bug]: Tracked browser tab close retries forever (every 5 min) when an existing-session profile is unreachable
- [#196744](https://github.com/openclaw/openclaw/issues/196744) [Bug]: Native image hydration drops staged attachments with sandbox and file-transfer workspace binding (residual after #195992)
- [#238675](https://github.com/openclaw/openclaw/issues/238675) Changed Node test plan flags the resend integration test as unexpected
- [#225637](https://github.com/openclaw/openclaw/issues/225637) message send run=true: automatic TTS can turn the request into a media post
- [#235967](https://github.com/openclaw/openclaw/issues/235967) [Bug]: maxChildrenPerAgent is not applied to ACP children spawned from a main session
- [#238885](https://github.com/openclaw/openclaw/issues/238885) Android release check fails on main because it looks for old menu and button names
- [#238364](https://github.com/openclaw/openclaw/issues/238364) Doctor disable-unused-skills hint omits the selected --profile context
- [#238083](https://github.com/openclaw/openclaw/issues/238083) iOS: first active scene after paired cold launch repeats offline removal check
- [#237905](https://github.com/openclaw/openclaw/issues/237905) Long chats can stay locked while their history rebuild keeps restarting
- [#238354](https://github.com/openclaw/openclaw/issues/238354) Doctor heartbeat-task migration hint omits the selected --profile or --container
- [#238850](https://github.com/openclaw/openclaw/issues/238850) Production export check flags the theme font table used by the iOS generator
- [#238853](https://github.com/openclaw/openclaw/issues/238853) Dependency checks flag the embedded runner’s Codex harness ID as an unused export
- [#238862](https://github.com/openclaw/openclaw/issues/238862) Agent settings browser test misses the automatic save after reconnecting
- [#238091](https://github.com/openclaw/openclaw/issues/238091) iOS: markdown restyling computes inline-code UIFontMetrics eagerly on plain prose
- [#238034](https://github.com/openclaw/openclaw/issues/238034) iOS: stale liveWake persists after a woken run ends and disables the delegated-activity fast path
- [#238026](https://github.com/openclaw/openclaw/issues/238026) iOS: confirming a sent photo album re-downloads already rendered thumbnails
- [#238858](https://github.com/openclaw/openclaw/issues/238858) Chat Context browser test expects the controls to disappear when only the report is missing
- [#238068](https://github.com/openclaw/openclaw/issues/238068) iOS: Side chat lookup subscribes to all Gateway events on MainActor
- [#237858](https://github.com/openclaw/openclaw/issues/237858) Queued messages briefly disappear when Web Chat reconnects
- [#238018](https://github.com/openclaw/openclaw/issues/238018) iOS: portrait drawer toggles still trigger chat pane updates and mount unused slide anchors
- [#238128](https://github.com/openclaw/openclaw/issues/238128) Chat briefly shows a recovery card and then loses the error when a queued message starts
- [#237889](https://github.com/openclaw/openclaw/issues/237889) [Bug]: Gateway freezes for seconds at a time when stdout or stderr is redirected to a log file
- [#236686](https://github.com/openclaw/openclaw/issues/236686) Describing a screenshot loads media providers even when the active model handles images
- [#235214](https://github.com/openclaw/openclaw/issues/235214) [Bug]: Chat can repeat streamed text and lose the selection when a tool starts
- [#237540](https://github.com/openclaw/openclaw/issues/237540) [Bug]: A refused reply from an Android notification has to be typed again
- [#238640](https://github.com/openclaw/openclaw/issues/238640) [Bug]: Starting Android from a chat notification can open the wrong conversation
- [#238639](https://github.com/openclaw/openclaw/issues/238639) [Bug]: Android can stop responding when the app opens during a Gateway connection
- [#238041](https://github.com/openclaw/openclaw/issues/238041) Web Chat: earlier messages shift down before a queued follow-up appears
- [#238060](https://github.com/openclaw/openclaw/issues/238060) [Bug]: Interactive preview does not appear in the Android app until the chat is reopened
- [#237897](https://github.com/openclaw/openclaw/issues/237897) Embedded pictures resize after they appear in web chat
- [#237912](https://github.com/openclaw/openclaw/issues/237912) Control UI chat jumps down and back up when sending a multiline message
- [#195560](https://github.com/openclaw/openclaw/issues/195560) macOS: Connection, Welcome, Agent Events and Add Gateway window titles always show in English
- [#238837](https://github.com/openclaw/openclaw/issues/238837) Gateway Code Mode test expects a timeout when the provider goes silent
- [#238050](https://github.com/openclaw/openclaw/issues/238050) iOS: Controls can stop responding to taps after a toast disappears
- [#238825](https://github.com/openclaw/openclaw/issues/238825) iOS app saves and applies an unchanged Gateway theme again
- [#237914](https://github.com/openclaw/openclaw/issues/237914) Chat skips a page when scrolling up as older messages arrive
- [#238777](https://github.com/openclaw/openclaw/issues/238777) Android chat readers always stop waiting for the keyboard after one second
- [#238712](https://github.com/openclaw/openclaw/issues/238712) Stop on iOS can discard waiting messages instead of stopping the current reply
- [#237920](https://github.com/openclaw/openclaw/issues/237920) [Bug]: Control UI PR subscriptions stall the Gateway main thread with repeated synchronous path checks
- [#233352](https://github.com/openclaw/openclaw/issues/233352) [Bug]: Android chat keeps the keyboard open after you send a message, so it covers half of the answer
- [#237976](https://github.com/openclaw/openclaw/issues/237976) Android: try a skill in chat from its page
- [#237610](https://github.com/openclaw/openclaw/issues/237610) [Feature]: Choose the usage period and compare days on Android
- [#237609](https://github.com/openclaw/openclaw/issues/237609) [Feature]: Show recorded usage and incomplete costs honestly on Android
- [#237608](https://github.com/openclaw/openclaw/issues/237608) [Feature]: Confirm which Android automation will be deleted
- [#237607](https://github.com/openclaw/openclaw/issues/237607) [Feature]: Create an automation from Android
- [#238590](https://github.com/openclaw/openclaw/issues/238590) [Bug]: exec completion turn gets no model fallback after /model, so the finished command's result is lost
- [#237606](https://github.com/openclaw/openclaw/issues/237606) [Feature]: Edit Android automations without losing unsaved changes
- [#237605](https://github.com/openclaw/openclaw/issues/237605) [Feature]: Separate failed runs from failed deliveries in Android automation history
- [#237604](https://github.com/openclaw/openclaw/issues/237604) [Feature]: Show whether an Android automation action actually worked
- [#237603](https://github.com/openclaw/openclaw/issues/237603) [Feature]: Find an automation on Android and see its schedule and current state
- [#237733](https://github.com/openclaw/openclaw/issues/237733) Install a recommended plugin from Android and see its result
- [#214409](https://github.com/openclaw/openclaw/issues/214409) Telegram: reactions to the bot's own text replies are dropped in forum topics and land in the base DM session in threaded private chats
- [#232739](https://github.com/openclaw/openclaw/issues/232739) [Bug]: Slack: someone writes in the channel, and your running job alerts you with just “Working”
- [#237727](https://github.com/openclaw/openclaw/issues/237727) Android chat does not show plugins recommended in a reply
- [#237711](https://github.com/openclaw/openclaw/issues/237711) See and disable installed plugins from Android
- [#238805](https://github.com/openclaw/openclaw/issues/238805) Codex reply instructions exceed the byte limit in chats without task cards
- [#237654](https://github.com/openclaw/openclaw/issues/237654) Android can leave it unclear which ClawHub skill was installed
- [#237652](https://github.com/openclaw/openclaw/issues/237652) Android does not explain why a skill is unavailable or who a change affects
- [#232319](https://github.com/openclaw/openclaw/issues/232319) [Feature]: Open a new chat instantly in the Android app, without a loading spinner
- [#237602](https://github.com/openclaw/openclaw/issues/237602) Android chat hides a partial reply when the connection drops
- [#238049](https://github.com/openclaw/openclaw/issues/238049) Android shows two hyphens as a single dash in chat messages
- [#237851](https://github.com/openclaw/openclaw/issues/237851) [Feature]: Android: reply to a message with a link to the original
- [#237522](https://github.com/openclaw/openclaw/issues/237522) Android: the setup assistant asks for secrets in the same field as normal messages
- [#237521](https://github.com/openclaw/openclaw/issues/237521) Android: location, app list and app control settings don't explain what the agent will get
- [#237823](https://github.com/openclaw/openclaw/issues/237823) [Feature]: Find a message inside the open Android chat
- [#237520](https://github.com/openclaw/openclaw/issues/237520) Android: phone permission settings mix what Android allows with what the agent may use
- [#237519](https://github.com/openclaw/openclaw/issues/237519) Android: a channel with several accounts doesn't show which account failed
- [#237518](https://github.com/openclaw/openclaw/issues/237518) Android: pairing requests don't show enough about a device before you approve or reject it
- [#235449](https://github.com/openclaw/openclaw/issues/235449) [Bug]: Android New chat opens the previous conversation when the Gateway is offline
- [#237600](https://github.com/openclaw/openclaw/issues/237600) Android chat makes it hard to recover a message that failed to send
- [#237599](https://github.com/openclaw/openclaw/issues/237599) Android chat cannot choose between steering the reply and waiting for it
- [#237597](https://github.com/openclaw/openclaw/issues/237597) Android chat cannot edit or remove one message that is waiting for the reply
- [#237595](https://github.com/openclaw/openclaw/issues/237595) Android chat does not show whether a message is sending or a reply is stopping
- [#237634](https://github.com/openclaw/openclaw/issues/237634) Android chat does not support suggestions in shared chats
- [#237664](https://github.com/openclaw/openclaw/issues/237664) Android: reviewing a chat's code changes is cramped, and its pull requests are not shown
- [#237663](https://github.com/openclaw/openclaw/issues/237663) Android: an automation created in a chat cannot be opened from that chat
- [#237662](https://github.com/openclaw/openclaw/issues/237662) Android: files shared in a chat are hard to find again, and the chat cannot be saved
- [#237517](https://github.com/openclaw/openclaw/issues/237517) Android: notification forwarding doesn't show which app or chat an alert will reach
- [#238798](https://github.com/openclaw/openclaw/issues/238798) Knip reports the iOS Access restart check as unused
- [#237661](https://github.com/openclaw/openclaw/issues/237661) Android: rewinding a chat does not say which messages will be removed
- [#237660](https://github.com/openclaw/openclaw/issues/237660) Android: a chat does not show which device it runs on, and its browser preview gets in the way
- [#215161](https://github.com/openclaw/openclaw/issues/215161) [Bug]: Listing recent messages fails for retained sessions after agent removal
- [#237659](https://github.com/openclaw/openclaw/issues/237659) Android: people cannot be invited to a chat, and a pending approval gives no sign
- [#237658](https://github.com/openclaw/openclaw/issues/237658) Android: a shared chat does not show who is viewing or typing
- [#238800](https://github.com/openclaw/openclaw/issues/238800) Native translation check fails on Android clock formats
- [#237657](https://github.com/openclaw/openclaw/issues/237657) Android: a chat has no single place for its context, code changes and folder
- [#237546](https://github.com/openclaw/openclaw/issues/237546) [Bug]: Android assistant questions replace the draft, and shared files do not show where they will go
- [#237531](https://github.com/openclaw/openclaw/issues/237531) Android: search does not find messages inside other chats
- [#237530](https://github.com/openclaw/openclaw/issues/237530) Android: common chat actions are missing from the open chat’s menu
- [#237528](https://github.com/openclaw/openclaw/issues/237528) Android: choosing an agent does not lead to its conversations
- [#237527](https://github.com/openclaw/openclaw/issues/237527) Android: archiving a chat has no undo and snooze only offers fixed times
- [#237526](https://github.com/openclaw/openclaw/issues/237526) Android: Back loses the parent chat after opening a related one
- [#237525](https://github.com/openclaw/openclaw/issues/237525) Android: the drawer and Sessions offer different actions for the same chat
- [#237524](https://github.com/openclaw/openclaw/issues/237524) Android: choosing and ordering drawer pages is hard to find and depends on dragging
- [#237523](https://github.com/openclaw/openclaw/issues/237523) Android: the drawer and Sessions show different priorities for the same chats
- [#237632](https://github.com/openclaw/openclaw/issues/237632) Android chat does not show or change the current goal
- [#237631](https://github.com/openclaw/openclaw/issues/237631) Task progress in Android chat cannot be hidden
- [#237633](https://github.com/openclaw/openclaw/issues/237633) Android does not keep a record of command approvals
- [#237630](https://github.com/openclaw/openclaw/issues/237630) Android chat does not explain a cloud workspace that failed, conflicted or ran low on disk
- [#237765](https://github.com/openclaw/openclaw/issues/237765) Android: delegated work is hard to follow and cannot be stopped one worker at a time
- [#237763](https://github.com/openclaw/openclaw/issues/237763) Android: messages from other people look like your own in a shared chat
- [#237759](https://github.com/openclaw/openclaw/issues/237759) Android: opening tool details moves the conversation
- [#237871](https://github.com/openclaw/openclaw/issues/237871) Swift tools installer exits 1 when the destination path contains spaces
- [#237756](https://github.com/openclaw/openclaw/issues/237756) Android: it is hard to tell what the agent is doing or did
- [#237751](https://github.com/openclaw/openclaw/issues/237751) Android: a reply changes appearance when it finishes streaming
- [#237722](https://github.com/openclaw/openclaw/issues/237722) Android: the chat moves while older messages load
- [#237627](https://github.com/openclaw/openclaw/issues/237627) [Feature]: Start Android calls without video and recover when a call ends
- [#237626](https://github.com/openclaw/openclaw/issues/237626) [Feature]: Follow a Talk conversation on Android and keep the reply if audio fails
- [#238736](https://github.com/openclaw/openclaw/issues/238736) Doctor loads host logging during plugin catalog discovery and config repairs
- [#237625](https://github.com/openclaw/openclaw/issues/237625) [Feature]: Say what is blocking Talk on Android before it starts
- [#237624](https://github.com/openclaw/openclaw/issues/237624) [Feature]: Keep Android voice settings usable while the Gateway is offline
- [#237569](https://github.com/openclaw/openclaw/issues/237569) [Feature]: Sign in to a provider again without leaving the Android chat
- [#237568](https://github.com/openclaw/openclaw/issues/237568) [Feature]: Show what a message included and how full the chat is on Android
- [#238744](https://github.com/openclaw/openclaw/issues/238744) Closing the sidebar filter on a phone can cancel its animations and fail the browser test
- [#237565](https://github.com/openclaw/openclaw/issues/237565) [Feature]: Change web search access for one chat on Android
- [#237563](https://github.com/openclaw/openclaw/issues/237563) [Feature]: Choose model, effort and speed in one place on Android
- [#237561](https://github.com/openclaw/openclaw/issues/237561) [Feature]: Recover from an interrupted provider sign-in on Android
- [#237559](https://github.com/openclaw/openclaw/issues/237559) [Feature]: Check or remove one provider account on Android
- [#237554](https://github.com/openclaw/openclaw/issues/237554) [Feature]: Retry sharing a workspace file from its Android preview
- [#237557](https://github.com/openclaw/openclaw/issues/237557) [Feature]: Show each provider account and its limits on Android
- [#237697](https://github.com/openclaw/openclaw/issues/237697) [Feature]: Android file previews should keep the folder in place and recover after a lost connection
- [#237741](https://github.com/openclaw/openclaw/issues/237741) [Feature]: Android: switch between a diagram or JSON and its source
- [#238750](https://github.com/openclaw/openclaw/issues/238750) [Bug]: Control UI release build exceeds the CSS limit by 6 bytes
- [#237555](https://github.com/openclaw/openclaw/issues/237555) [Feature]: Find configured models by provider and readiness on Android
- [#237739](https://github.com/openclaw/openclaw/issues/237739) [Feature]: Android: quote exact lines of a code block
- [#237567](https://github.com/openclaw/openclaw/issues/237567) [Feature]: Mention people in Android chat
- [#237566](https://github.com/openclaw/openclaw/issues/237566) [Feature]: Pick a skill from Add on Android
- [#237564](https://github.com/openclaw/openclaw/issues/237564) [Feature]: Choose which connectors a chat may use on Android
- [#237562](https://github.com/openclaw/openclaw/issues/237562) [Feature]: Discard, keep or send dictated words on Android
- [#237560](https://github.com/openclaw/openclaw/issues/237560) [Feature]: Retry one attachment on Android without adding the others again
- [#237558](https://github.com/openclaw/openclaw/issues/237558) [Feature]: Review a photo or location on Android before it goes into the message
- [#237556](https://github.com/openclaw/openclaw/issues/237556) [Feature]: Give Android chat more room when the message field is empty
- [#237717](https://github.com/openclaw/openclaw/issues/237717) [Bug]: Android: reactions look detached from their message
- [#237715](https://github.com/openclaw/openclaw/issues/237715) [Feature]: Android: act on a chat message from one place
- [#237713](https://github.com/openclaw/openclaw/issues/237713) [Feature]: Android: read a wide table or a long formula without moving the chat
- [#234682](https://github.com/openclaw/openclaw/issues/234682) [Bug]: Android chat omits Copy code button for short fenced code blocks
- [#237538](https://github.com/openclaw/openclaw/issues/237538) [Feature]: Retry a preview that fails to load in Android chat
- [#237550](https://github.com/openclaw/openclaw/issues/237550) Android: choosing another Gateway switches before showing where it leads
- [#237547](https://github.com/openclaw/openclaw/issues/237547) Android: Sign out does not say what will be kept or ended
- [#237537](https://github.com/openclaw/openclaw/issues/237537) [Feature]: Swipe through a photo album in Android chat
- [#237545](https://github.com/openclaw/openclaw/issues/237545) Android: Gateway connection failures do not lead to the matching fix
- [#238734](https://github.com/openclaw/openclaw/issues/238734) [Bug]: Dependency check flags the schema migration result reader as unused
- [#237544](https://github.com/openclaw/openclaw/issues/237544) Android: pairing and optional phone permissions look like one required step
- [#237543](https://github.com/openclaw/openclaw/issues/237543) Android: manual Gateway setup makes the destination and certificate hard to check
- [#237542](https://github.com/openclaw/openclaw/issues/237542) Android: a rejected QR code, image or setup code leaves little help to recover
- [#237692](https://github.com/openclaw/openclaw/issues/237692) [Feature]: Open the Skill Workshop in the Android app
- [#237541](https://github.com/openclaw/openclaw/issues/237541) Android: Gateway settings mix the current connection, saved Gateways and setup
- [#237677](https://github.com/openclaw/openclaw/issues/237677) [Feature]: Android should return to the same dashboard tab after viewing a desktop
- [#237687](https://github.com/openclaw/openclaw/issues/237687) [Feature]: Open Gateway pages such as Activity, Systems and Usage in the Android app
- [#237673](https://github.com/openclaw/openclaw/issues/237673) [Feature]: Android Dashboard, Terminal and Desktop pages need a way out when they cannot open
- [#227575](https://github.com/openclaw/openclaw/issues/227575) [Docs Bug]: No hosting guide for PlayNHost, a managed OpenClaw host
- [#237622](https://github.com/openclaw/openclaw/issues/237622) Android: no quick way to leave a chat from its last message
- [#237618](https://github.com/openclaw/openclaw/issues/237618) Android: About does not make clear whether the Gateway has an update
- [#237616](https://github.com/openclaw/openclaw/issues/237616) Android: Appearance does not show whether your theme has synced
- [#238719](https://github.com/openclaw/openclaw/issues/238719) Knip reports the macOS sleep frame audit as unused during dependency checks
- [#237666](https://github.com/openclaw/openclaw/issues/237666) [Feature]: Android Desktop should name the computer it is showing
- [#237614](https://github.com/openclaw/openclaw/issues/237614) Android: changing the app language or keeping the screen awake is hard to find
- [#232178](https://github.com/openclaw/openclaw/issues/232178) [Bug]: Android app cuts off tables with three or more columns
- [#237536](https://github.com/openclaw/openclaw/issues/237536) [Feature]: Expand videos and keep audio playing in Android chat
- [#237511](https://github.com/openclaw/openclaw/issues/237511) [Bug]: Removing a dashboard widget has no confirmation, and a failed save on Android says nothing
- [#237612](https://github.com/openclaw/openclaw/issues/237612) Android: Settings mixes everyday phone options with Gateway administration
- [#237515](https://github.com/openclaw/openclaw/issues/237515) [Bug]: Android Terminal does not say what reached the shell after a dropped connection or a failed file
- [#237514](https://github.com/openclaw/openclaw/issues/237514) [Feature]: Tell terminal sessions apart on a phone
- [#237513](https://github.com/openclaw/openclaw/issues/237513) [Feature]: Use one toolbar for the Terminal in the Android app
- [#237584](https://github.com/openclaw/openclaw/issues/237584) [Feature]: Android Files should keep loaded rows when a refresh or a later page fails
- [#236858](https://github.com/openclaw/openclaw/issues/236858) media: optimizeImageBufferForWebMedia flattens GIF buffers when contentType is missing, unnormalized, or misdeclared
- [#237598](https://github.com/openclaw/openclaw/issues/237598) Android chat stretches across tablets and touches the hinge on foldables
- [#237594](https://github.com/openclaw/openclaw/issues/237594) Android lists and controls are hard to read at small and very large text sizes
- [#237535](https://github.com/openclaw/openclaw/issues/237535) [Feature]: Keep links in the text of Android chat answers
- [#237551](https://github.com/openclaw/openclaw/issues/237551) Android Overview, settings list and navigation share one source file
- [#237592](https://github.com/openclaw/openclaw/issues/237592) Android sign-in and camera windows ignore the selected theme
- [#237549](https://github.com/openclaw/openclaw/issues/237549) Android setup screens share one source file with pairing and trust
- [#219380](https://github.com/openclaw/openclaw/issues/219380) [Bug]: agents set-identity updates the wrong agent when --workspace and --identity-file point to different workspaces
- [#237455](https://github.com/openclaw/openclaw/issues/237455) [Bug]: Android notifications and themed icons don't show a recognizable OpenClaw icon
- [#237539](https://github.com/openclaw/openclaw/issues/237539) [Bug]: Android lock screen alert does not say that a new message arrived
- [#237548](https://github.com/openclaw/openclaw/issues/237548) Android chat history, composer and header share one source file
- [#238661](https://github.com/openclaw/openclaw/issues/238661) Node CI fails to start sandbox measurement tests without Bun
- [#236934](https://github.com/openclaw/openclaw/issues/236934) Android chat puts the return-to-latest arrow out of reach in the header
- [#237499](https://github.com/openclaw/openclaw/issues/237499) Android loses the Gateway's accent color when it goes offline
- [#237571](https://github.com/openclaw/openclaw/issues/237571) Android Threads page and drawer keep unrelated code in the same files
- [#236681](https://github.com/openclaw/openclaw/issues/236681) openclaw secrets reload reports success on malformed Gateway replies
- [#236849](https://github.com/openclaw/openclaw/issues/236849) Bare openclaw promos exits 1 and prints help to stderr
- [#229454](https://github.com/openclaw/openclaw/issues/229454) [Bug]: Switching cron nested failure destination from webhook to chat keeps the old webhook URL
- [#236735](https://github.com/openclaw/openclaw/issues/236735) openclaw gateway suspend accepts malformed gateway.suspend.prepare replies
- [#233569](https://github.com/openclaw/openclaw/issues/233569) [Bug]: path set silently rounds newly written JSON integer IDs
- [#238609](https://github.com/openclaw/openclaw/issues/238609) Resume leaves a message paused after stopping a reply in Web Chat
- [#238545](https://github.com/openclaw/openclaw/issues/238545) [Feature]: Show each provider’s share of a selected model’s tokens in Usage
- [#238561](https://github.com/openclaw/openclaw/issues/238561) [Bug]: Agents on Claude CLI can't send with the message tool from web chat
- [#233792](https://github.com/openclaw/openclaw/issues/233792) [Docs Bug]: Open WebUI setup leaves out the settings that stop it from filling OpenClaw with extra chats
- [#238593](https://github.com/openclaw/openclaw/issues/238593) Opening Changes in an unread chat can leave the file list empty
- [#235544](https://github.com/openclaw/openclaw/issues/235544) plugins reload CLI accepts or crashes on malformed Gateway reload replies
- [#238521](https://github.com/openclaw/openclaw/issues/238521) [Bug]: Stopping a reply to a queued message loses its text after reload
- [#206569](https://github.com/openclaw/openclaw/issues/206569) [Bug]: xAI realtime Talk ends on any provider socket drop with no reason reaching the client
- [#234344](https://github.com/openclaw/openclaw/issues/234344) [Bug]: Opening a tab from the agent switches away from your active Chromium tab
- [#236356](https://github.com/openclaw/openclaw/issues/236356) [Bug]: openclaw triage --run without a TTY suggests the same failing command as its next step
- [#238569](https://github.com/openclaw/openclaw/issues/238569) Gateway stream reassignment test fails on the first missing-owner alert
- [#235067](https://github.com/openclaw/openclaw/issues/235067) CLI: openclaw health accepts malformed Gateway replies without a sessions.recent array
- [#238556](https://github.com/openclaw/openclaw/issues/238556) The saved chat browser test can lose its snapshot before the chat opens
- [#237533](https://github.com/openclaw/openclaw/issues/237533) Missing message placeholders render inherited functions in CLI arguments
- [#235468](https://github.com/openclaw/openclaw/issues/235468) CLI: sessions force-kill leaks raw TypeError or reports false success when sessions.forceKill omits receipt fields
- [#237380](https://github.com/openclaw/openclaw/issues/237380) Inherited owner keys interrupt channel and provider environment variable lookup
- [#235117](https://github.com/openclaw/openclaw/issues/235117) openclaw automations scratch accepts malformed Gateway cron.scratch.get replies without failing
- [#236629](https://github.com/openclaw/openclaw/issues/236629) openclaw users link-email accepts malformed users.linkEmail replies and reports false success
- [#238120](https://github.com/openclaw/openclaw/issues/238120) [Bug]: doctor can block indefinitely on a recorded backup directory in a macOS-protected folder
- [#234852](https://github.com/openclaw/openclaw/issues/234852) CLI: infer tts providers --gateway treats malformed Gateway replies as an empty provider list
- [#238775](https://github.com/openclaw/openclaw/issues/238775) Android photo layout test fails on main

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 278,830 · **Open issues:** 55,540 · **Last push:** <1h ago

On January 1, 2027, Hermes Agent released version 1.1.3, a patch update that consolidates 1,691 merged pull requests since v1.1.2, ensuring stability across all platforms, including desktop apps and Docker. Additionally, a canary version (canary.20270101T192859Z-v1.1.3) was also made available, providing early access to the latest changes. New issues reported include a feature request to send "strict: false" for OpenRouter function tool schemas to maintain optional tool inputs, and a bug regarding desktop voice chat that interrupts replies when the microphone picks up speaker sound. Furthermore, users noted a bug related to tool results disappearing upon switching chats, raising concerns about session management.

#### 🚀 New Releases
- [v1.1.3](https://github.com/nousresearch/hermes-agent/releases/tag/v1.1.3) Hermes Agent v1.1.3
- [canary.20270101T192859Z-v1.1.3](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20270101T192859Z-v1.1.3) Hermes Agent canary canary.20270101T192859Z-v1.1.3
- [canary.20270101T064715Z-v1.1.2](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20270101T064715Z-v1.1.2) Hermes Agent canary canary.20270101T064715Z-v1.1.2

#### 🐛 New Issues
- [#181659](https://github.com/NousResearch/hermes-agent/issues/181659) [Feature]: Send strict: false for OpenRouter function tool schemas so optional tool inputs remain optional `type/feature` `comp/agent` `comp/gateway` `comp/plugins` 💬1
- [#181857](https://github.com/NousResearch/hermes-agent/issues/181857) [Bug]: Desktop chained Voice Chat cuts its own replies when the mic hears the speakers (echo barge-in; lowering mic gain fixes it) 💬1
- [#181893](https://github.com/NousResearch/hermes-agent/issues/181893) [Bug]: Desktop loses a finished tool result, or a step, when you switch back into a working chat
- [#181891](https://github.com/NousResearch/hermes-agent/issues/181891) [Feature]: Intermediate progress updates in long-running sessions — concise cadence and thread liveness
- [#181890](https://github.com/NousResearch/hermes-agent/issues/181890) # Bug report: auto-applied plugin update failure triggers endless gateway restart loop (non-interactive Docker deployment) `bug`
- [#181730](https://github.com/NousResearch/hermes-agent/issues/181730) [Bug]: follow_bot_chat leaks JSONDecodeError on a corrupt frozen session policy `type/bug` `comp/gateway` `P2` `area/sessions`

#### 🔒 Closed Issues
- [#144581](https://github.com/NousResearch/hermes-agent/issues/144581) [Bug]: in-place compaction mid-turn stores an image turn's agent-only text as the user row — image shows as "[The user attached an image: …]" after reload
- [#51450](https://github.com/NousResearch/hermes-agent/issues/51450) [Bug] credential_pool.py: Regex misses 'Please retry in X.Xs' format from Gemini API
- [#72287](https://github.com/NousResearch/hermes-agent/issues/72287) Bug: Live subagent activity panel stays empty under `hermes serve` (desktop app)
- [#51438](https://github.com/NousResearch/hermes-agent/issues/51438) [cron] Malformed [SILENT] marker (missing closing bracket) bypasses delivery suppression
- [#51384](https://github.com/NousResearch/hermes-agent/issues/51384) [Bug]: SSH backend can authenticate with the wrong key when ssh-agent offers multiple identities
- [#51394](https://github.com/NousResearch/hermes-agent/issues/51394) feat: respect manually-set conversation titles (don't auto-overwrite)
- [#51282](https://github.com/NousResearch/hermes-agent/issues/51282) [Bug]: Discord DM voice messages transcribe correctly but no auto-TTS voice reply is sent when chat voice mode is `voice_only`
- [#171521](https://github.com/NousResearch/hermes-agent/issues/171521) Status bar hardware item shows only the first GPU on a multi-GPU host (2x RTX 4060 Ti: card 1 is never reported)
- [#51159](https://github.com/NousResearch/hermes-agent/issues/51159) [Feature Request] Critical Accessibility Issue: Web Dashboard Chat is completely inaccessible to Screen Readers
- [#161018](https://github.com/NousResearch/hermes-agent/issues/161018) From "the cheapest, Chinese AI" to my daily driver — a MiMo + Hermes user story

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 100,046 · **Open issues:** 15,186 · **Last push:** <1h ago

On January 2, 2027, vLLM did not release any new versions, but several significant updates were merged. Key enhancements included performance optimizations that reduced the Inkling 2 attention overhead in piecewise CUDA graphs and improvements for asynchronous online scoring media. Additionally, there were important bug fixes addressing issues like hanging GPUs when multiple vLLM processes run on shared hardware and problems with HTTP 500 errors related to specific endpoints. Notably, the issue #79515 surfaced, reporting that the command `vllm bench sweep serve --resume` incorrectly presented cached measurements even when workload parameters were altered, highlighting ongoing challenges with caching mechanisms.

#### ✅ Merged PRs
- [#79623](https://github.com/vllm-project/vllm/pull/79623) [Perf][Model] Reduce Inkling 2 attention overhead in piecewise CUDA graphs
- [#79106](https://github.com/vllm-project/vllm/pull/79106) [Config][CLI] Migrate VLLM_LOG_MODEL_INSPECTION to --log-model-inspection
- [#71940](https://github.com/vllm-project/vllm/pull/71940) [Spec Decode] Hooks for speculators that draft trees
- [#74624](https://github.com/vllm-project/vllm/pull/74624) [Security] Resolve online scoring media asynchronously
- [#78717](https://github.com/vllm-project/vllm/pull/78717) [Dependency] Upgrade FlashInfer to 0.7.8.post1
- [#77406](https://github.com/vllm-project/vllm/pull/77406) [Bugfix][Core] Skip the decode step in admission when prefill ends the request
- [#77969](https://github.com/vllm-project/vllm/pull/77969) [Bugfix][KVConnector] Let keep pauses drop the KV cache while KV loads are pending
- [#74717](https://github.com/vllm-project/vllm/pull/74717) [Perf] Refreeze GC on non-rocm Platforms for Clean Shutdown
- [#74496](https://github.com/vllm-project/vllm/pull/74496) [ROCm][Perf] Add group-aligned int4 W4A16 fast path in fused_moe_kernel_gptq_awq
- [#79361](https://github.com/vllm-project/vllm/pull/79361) [Refactor][KV Offload] Use public accessors across internal kv_offload boundaries
- [#78508](https://github.com/vllm-project/vllm/pull/78508) [Perf][KV Offload] Skip idle write-candidate tracking and preemption scans
- [#78041](https://github.com/vllm-project/vllm/pull/78041) [Refactor][MRV2] Match batch shapes before CUDA graph capture
- [#76697](https://github.com/vllm-project/vllm/pull/76697) [Refactor][MRV2] Let each component release its own CUDA graphs
- [#76913](https://github.com/vllm-project/vllm/pull/76913) [Hardware] Admit sm_110 (Thor) into SM100-family build and runtime gates

#### 🐛 New Issues
- [#79515](https://github.com/vllm-project/vllm/issues/79515) [Bug]: vllm bench sweep serve --resume reports cached measurements with changed workload parameters `bug` 💬4
- [#79513](https://github.com/vllm-project/vllm/issues/79513) [Bug]: `/pause?mode=wait` and the abort calls miss a `/v1/responses` request while its built-in tool runs, and the client gets HTTP 500 `bug` `tool-calling` 💬3
- [#79603](https://github.com/vllm-project/vllm/issues/79603) [Bug]: echo with logprobs returns 500 for Mistral sentencepiece tokenizers with sentencepiece 0.2.3 `mistral` 💬3
- [#79588](https://github.com/vllm-project/vllm/issues/79588) [Bug]: Python frontend: streaming a named tool call with `include_stop_str_in_output` appends the EOS text to the arguments `tool-calling` 💬3
- [#79525](https://github.com/vllm-project/vllm/issues/79525) [Bug][ROCm][gfx1151] Qwen4-35B-A3B (Qwen4Exp): GPU hang / hipErrorInvalidValue at first GDN forward on Strix Halo (WSL2, 0.36.0+rocm101) `rocm` `qwen` 💬3
- [#79619](https://github.com/vllm-project/vllm/issues/79619) [Bug]: `minimax_m3` leaves structured output unconstrained after `</mm:think>` with thinking enabled `structured-output` `tool-calling` `minimax` 💬2
- [#79611](https://github.com/vllm-project/vllm/issues/79611) [Bug]: Repeated prompt waits forever with speculative decoding when max_num_scheduled_tokens < 1 + num_speculative_tokens `speculative-decoding` 💬2
- [#79512](https://github.com/vllm-project/vllm/issues/79512) [Bug]: `/abort_requests` with the id of a beam search does nothing and answers `"aborted": 1` (Python frontend) `bug` 💬2
- [#79607](https://github.com/vllm-project/vllm/issues/79607) [Bug][ROCm] v0.36.0 TP 8 on MI325X VFs hangs when a second vLLM process shares the GPUs: rank 0 waits forever in all-reduce `bug` `rocm` 💬2
- [#79638](https://github.com/vllm-project/vllm/issues/79638) [Bug]: MiniMax M3 can hit the Chat Completions token limit after reasoning with structured output enabled `structured-output` `tool-calling` `minimax` 💬1
- [#79599](https://github.com/vllm-project/vllm/issues/79599) [RFC]: Should LLMEngine CUMULATIVE outputs be stable snapshots or live views? `RFC` 💬1
- [#79609](https://github.com/vllm-project/vllm/issues/79609) [Bug]: ECCPUConnector fails a joined EC reader on another producer's NACK after the request that started the read aborts `rocm` 💬1
- [#79569](https://github.com/vllm-project/vllm/issues/79569) [Bug]: Signed 32-bit index wrap-around and missing 64-bit stride widening in SM100/SM103 FP4 quantization kernels for large batches `bug` `quantization` 💬1
- [#79544](https://github.com/vllm-project/vllm/issues/79544) [Bug]: `label_softmax` in `/v1/decisions` returns `[nan, nan]` on all-`-inf` or `NaN` logprobs, failing strict JSON serialization 💬1
- [#79586](https://github.com/vllm-project/vllm/issues/79586) [Bug]: `/v1/audio/transcriptions` without `language` returns HTTP 500 "list index out of range" when the request is aborted during language detection `bug` 💬1
- [#79574](https://github.com/vllm-project/vllm/issues/79574) [Bug]: `--quantization online` without `--quantization-config` crashes startup with unhandled `TypeError: OnlineQuantizationConfig.__init__() missing 1 required positional argument: 'args'` `bug` `quantization` 💬1
- [#79567](https://github.com/vllm-project/vllm/issues/79567) [Performance]: O(N²) quote rescanning in `escape_nested_quotes_in_strings` (up to 5,499× speedup) `tool-calling` 💬1
- [#79627](https://github.com/vllm-project/vllm/issues/79627) [Bug]: `/v1/audio/transcriptions` returns HTTP 500 instead of 503 for requests that a server shutdown ends
- [#79604](https://github.com/vllm-project/vllm/issues/79604) [Bug]: NixlPullConnectorWorker uses padded block length for hetero block_size sub-block descriptors, corrupting live KV tokens on padded pages `bug`
- [#79597](https://github.com/vllm-project/vllm/issues/79597) [Bug]: NixlConnector host-buffer intra-page NHD<->HND mismatch silently corrupts NVFP4 KV cache pages (LBNHC permute and BLNHC) `bug`
- [#79575](https://github.com/vllm-project/vllm/issues/79575) [Bug]: `thinking_token_budget` with `enable_in_reasoning=True` forces `</think>` into constrained JSON: HTTP 500 or split output `tool-calling`
- [#79563](https://github.com/vllm-project/vllm/issues/79563) [Bug]: Ling-3.3-flash DSpark: published draft checkpoint fails to load (settings nested under dspark_config)
- [#79577](https://github.com/vllm-project/vllm/issues/79577) [Performance]: Linux proactive memory compaction stalls multi-node prefill on DGX Spark (GB10), about 7% on GLM-5.4 `glm`
- [#79572](https://github.com/vllm-project/vllm/issues/79572) [Bug]: a default SIGTERM leaves `/dev/shm/vllm_ec_*.mmap` (`ec_cpu_bytes` large) behind: the engine core is killed before its cleanup `bug`
- [#79564](https://github.com/vllm-project/vllm/issues/79564) [Feature]: Ling-3.3-flash: native multimodal processor, so it runs without --trust-remote-code `multi-modality`
- [#79526](https://github.com/vllm-project/vllm/issues/79526) [Performance]: DSpark at batch 1 on a 70 W T4: alpha 2.17, c 4.44, speedup 0.71x
- [#79519](https://github.com/vllm-project/vllm/issues/79519) [Bug]: [KV Offload] Primary eviction can drop a deferred P2P cascade before the next flush `bug`
- [#79507](https://github.com/vllm-project/vllm/issues/79507) [Bug]: Python frontend: with `include_stop_str_in_output`, `tool_choice="required"` loses the tool call and a named tool returns invalid JSON `tool-calling`
- [#79503](https://github.com/vllm-project/vllm/issues/79503) [Bug]: step3, internlm and hy_v3 tool parsers fail on `/v1/responses`: HTTP 500 or a lost tool call (`'FunctionTool' object has no attribute 'function'`) `bug` `tool-calling`
- [#79492](https://github.com/vllm-project/vllm/issues/79492) [Bug]: GLM-5.4 with 128x128 block-FP8 gives degraded output on DeepGEMM MegaMoE with expert parallel `quantization` `glm`
- [#79491](https://github.com/vllm-project/vllm/issues/79491) [Bug]: Encoder budget sized for items longer than max_model_len: GLM-5.3-Flash does not start at --max-model-len 8192 `glm`
- [#79490](https://github.com/vllm-project/vllm/issues/79490) [Bug]: NVFP4 KV cache fails at startup with decode context parallelism (FlashInfer)

#### 🔒 Closed Issues
- [#74378](https://github.com/vllm-project/vllm/issues/74378) [Bug]: FlashInfer CUTLASS rejects the shared FC1 scale for packed NVFP4 MoE input
- [#79386](https://github.com/vllm-project/vllm/issues/79386) [Perf][Core] Defer finished-request KV block frees into engine-core waits
- [#79619](https://github.com/vllm-project/vllm/issues/79619) [Bug]: `minimax_m3` leaves structured output unconstrained after `</mm:think>` with thinking enabled
- [#73049](https://github.com/vllm-project/vllm/issues/73049) [Performance]: Disaggregated P/D KV handoff stalls for an extra prefill step under PP >= 2 or --async-scheduling
- [#78589](https://github.com/vllm-project/vllm/issues/78589) [Feature]: Let out-of-tree KV offload tiers use the built-in filesystem backpressure defaults

### SGLang (`sgl-project/sglang`)

**Stars:** 40,382 · **Open issues:** 10,135 · **Last push:** <1h ago

On January 2, 2027, there were no new releases for SGLang, but several critical improvements were merged, including a fix for the NVIDIA PTX KDA prefill kernel to prevent deadlocks and a performance enhancement for GDN RMSNormGated that fuses operations for better efficiency. Additional significant fixes addressed issues with handling error states when top-k tokens are set without specifying the number of steps and continuous eviction of the cache after failed operations. A notable new issue arose concerning the Hybrid `Lfm2ForCausalLM`, which crashes during speculative decoding due to an AttributeError, highlighting ongoing challenges in the system's performance stability. Overall, the day's developments focused on refining existing functionalities and resolving critical bugs.

#### ✅ Merged PRs
- [#36401](https://github.com/sgl-project/sglang/pull/36401) [Test] deterministic: Run the radix_cache mode in CI
- [#62236](https://github.com/sgl-project/sglang/pull/62236) [Fix] [NVIDIA] kda: Fix race that can deadlock the PTX KDA prefill kernel
- [#55804](https://github.com/sgl-project/sglang/pull/55804) [Fix] speculative: Raise a clear error when topk or draft tokens are set without num steps
- [#42488](https://github.com/sgl-project/sglang/pull/42488) [Fix] hicache: Continue eviction after a failed file unlink
- [#48965](https://github.com/sgl-project/sglang/pull/48965) [Fix] gemma4: Keep brackets inside strings in nested tool-call arrays
- [#63981](https://github.com/sgl-project/sglang/pull/63981) [Doc] cookbook: Add RadixArk/MAGI-2-Ludicrous-Preview pluggable LoRA option to MAGI-2 cookbook
- [#62303](https://github.com/sgl-project/sglang/pull/62303) [Test] [AMD] deepseek-v4: Publish the CP rank in the prefill order test
- [#62304](https://github.com/sgl-project/sglang/pull/62304) [Test] [AMD] dsa: Run the Triton top-k transform test only on gfx942 and gfx950
- [#52047](https://github.com/sgl-project/sglang/pull/52047) [Perf] [NVIDIA] qwen3_5: Fuse GDN RMSNormGated and attention sigmoid_mul with blockwise FP8 quant
- [#62298](https://github.com/sgl-project/sglang/pull/62298) [Fix] [AMD] quantization: Serve FP8, MXFP4 and INT4-FP8 MoE models on gfx1250
- [#62302](https://github.com/sgl-project/sglang/pull/62302) [Fix] [AMD] attention: Default non-MLA models to the Triton backend on gfx1250
- [#62416](https://github.com/sgl-project/sglang/pull/62416) [Fix] [AMD] docker: Cherry-pick two AITER unified attention fixes for gfx1250
- [#63735](https://github.com/sgl-project/sglang/pull/63735) [Perf] diffusion: Add Wan2.2 T2V A14B fixed-tile JIT on RTX 5090
- [#63709](https://github.com/sgl-project/sglang/pull/63709) [Feat] mem_cache: Keep an extra SWA checkpoint where a request asks for one
- [#63791](https://github.com/sgl-project/sglang/pull/63791) [Feat] diffusion: Add unified-memory single-pool residency planning
- [#28196](https://github.com/sgl-project/sglang/pull/28196) [Fix] spec: Don't inherit target quantization for an unquantized EAGLE3/MTP draft
- [#63790](https://github.com/sgl-project/sglang/pull/63790) [Feat] diffusion: Enable startup auto-residency by default
- [#63416](https://github.com/sgl-project/sglang/pull/63416) [Fix] entrypoints: Exit non-zero when a scheduler dies while the launcher waits
- [#63869](https://github.com/sgl-project/sglang/pull/63869) [Fix] benchmark: Let server_batch wait for the engine to go idle before flushing the cache
- [#63561](https://github.com/sgl-project/sglang/pull/63561) [Refactor] disaggregation: Extract the deferred-release decision for failed decode transfers
- [#63218](https://github.com/sgl-project/sglang/pull/63218) [Fix] [AMD] mla: Support non-DSA and DCP-replicated monokernel handoffs
- [#49578](https://github.com/sgl-project/sglang/pull/49578) [CI] [AMD] miles: Keep /root/models and /root/datasets on /sgl-data
- [#34586](https://github.com/sgl-project/sglang/pull/34586) [CI] [AMD] aiter: Pre-build AITER JIT kernels after a forced AITER rebuild
- [#54695](https://github.com/sgl-project/sglang/pull/54695) [Doc] [AMD] cookbook: Add DeepSeek-V4.1-Flash release PD on MI355X
- [#36236](https://github.com/sgl-project/sglang/pull/36236) [CI] [AMD] DI: 10.5/N Add DeepSeek-R1-0528 FP8 HiCache 1P1D nightly recipe
- [#59486](https://github.com/sgl-project/sglang/pull/59486) [CI] diffusion: Default unit tests to two OpenMP threads
- [#61617](https://github.com/sgl-project/sglang/pull/61617) [Perf] diffusion: Keep Qwen-Image FA3 in one Hopper graph and batch timestep modulation
- [#51405](https://github.com/sgl-project/sglang/pull/51405) [CI] [AMD] nightly-disagg: Add a basic Muse Spark MXFP4 1P1D test to the MI355X disaggregation nightly
- [#59186](https://github.com/sgl-project/sglang/pull/59186) [CI] [AMD] test: Drop internal dashboard references from GLM-5.3 test docstrings
- [#62300](https://github.com/sgl-project/sglang/pull/62300) [Test] [AMD] ci: Make the AMD suites run or skip correctly on gfx1250
- [#61808](https://github.com/sgl-project/sglang/pull/61808) [Perf] diffusion: enable Hopper FA3 BCG, bit-exact QKV norm+RoPE+pack, and SP>=2 packed QKV A2A for Nomas
- [#62061](https://github.com/sgl-project/sglang/pull/62061) [Perf] [NVIDIA] activation: Pack dense BF16 SwiGLU directly into NVFP4 on SM12x
- [#62060](https://github.com/sgl-project/sglang/pull/62060) [Perf] [NVIDIA] layernorm: Fuse SM12x sandwich RMSNorm and NVFP4 quantization
- [#61999](https://github.com/sgl-project/sglang/pull/61999) [Perf] [NVIDIA] attention: Add CUDA JIT fused QK-Norm/RoPE/KV-store for Muse Glimmer
- [#61998](https://github.com/sgl-project/sglang/pull/61998) [Perf] [NVIDIA] attention: Add SM120 FA4 uniform verify scheduler and SplitKV combine gate
- [#62000](https://github.com/sgl-project/sglang/pull/62000) [Perf] [NVIDIA] dflash: Pack KV-only projection for weight-only NVFP4 draft context
- [#61997](https://github.com/sgl-project/sglang/pull/61997) [Perf] [NVIDIA] muse-glimmer: Default SM120 to FA4, CUTLASS FP4, and Humming W4A16
- [#61655](https://github.com/sgl-project/sglang/pull/61655) [Perf] diffusion/qwen-image-layered: Hopper SM90 FA3 multimodal caption CUDA graph decode
- [#63789](https://github.com/sgl-project/sglang/pull/63789) [Feat] diffusion: Add snapshot-offload frontier and overlap scoring to residency planner
- [#61576](https://github.com/sgl-project/sglang/pull/61576) [Perf] diffusion: Skip temporal caches in single-frame tiled Anima and Qwen VAE decoding
- [#58656](https://github.com/sgl-project/sglang/pull/58656) [Fix] minimax: Let the M3.1 DSpark draft load with dummy and sharded_state weights
- [#41160](https://github.com/sgl-project/sglang/pull/41160) [Fix] hunyuan: Restore q/k shape after per-head qk_norm
- [#48744](https://github.com/sgl-project/sglang/pull/48744) [Fix] test: Propagate deterministic prefix logprob failures
- [#57719](https://github.com/sgl-project/sglang/pull/57719) [Fix] qwen3.5: Honor --speculative-token-map in tied MTP drafts
- [#46346](https://github.com/sgl-project/sglang/pull/46346) [Fix] rust-server: Reject whitespace inside a stop_regex repeat count
- [#62598](https://github.com/sgl-project/sglang/pull/62598) [CI] vlm: Cache image fixtures for VLM input and Nemotron 3.5 rerank tests
- [#61821](https://github.com/sgl-project/sglang/pull/61821) [Perf] diffusion: optimize Hy-Nomas 8B PixelUMM VAE with bit-exact RMSNorm/MRoPE and paged FA3 on SM90
- [#63853](https://github.com/sgl-project/sglang/pull/63853) [Perf] diffusion: Accelerate MAGI-2 refiner attention with paged FA4 on B300

#### 🐛 New Issues
- [#63814](https://github.com/sgl-project/sglang/issues/63814) [Bug] Hybrid `Lfm2ForCausalLM` crashes with `AttributeError: 'FlashInferAttnBackend' object has no attribute 'conv_state_metadata'` under `STANDALONE` speculative decoding 💬4
- [#63914](https://github.com/sgl-project/sglang/issues/63914) [Bug] `/pause_generation` in place during prefill crashes the server with `--pp-size 2`: "pool memory leak detected" 💬3
- [#63967](https://github.com/sgl-project/sglang/issues/63967) [Bug] command-a-plus doesn't start without the TRT-LLM MoE backend: "bias is required for non-softmax routing" 💬2
- [#63752](https://github.com/sgl-project/sglang/issues/63752) [Bug] Ling-3.3-flash-mxfp4 h200 (4 GPU) preset command fails: needs --ep-size 4 and --moe-runner-backend flashinfer_mxfp4 💬2
- [#63815](https://github.com/sgl-project/sglang/issues/63815) [Bug] `Qwen2ForCausalLM.set_embed_and_head()` double-deletes tied embedding weight and crashes speculative decoding startup with `AttributeError` 💬2
- [#64012](https://github.com/sgl-project/sglang/issues/64012) [Bug] DeepSeek-V4.1 + Hygon HCU (BW150/gfx936): --enable-cp-cache-layer-split in 1P1D produces silent wrong output (repetition/drift); disabling it fixes output but DSpark PD handshake requires it 💬1
- [#63960](https://github.com/sgl-project/sglang/issues/63960) [Bug] ShardedStateLoader runs process_weights_after_loading before loading saved tensors (NVFP4 MoE sharded_state reload fails on v1.0.1) 💬1
- [#63985](https://github.com/sgl-project/sglang/issues/63985) [Bug] A misspelled key in `--preferred-sampling-params` is accepted at startup, then every request returns 500 and `/health` stays 503 💬1
- [#63728](https://github.com/sgl-project/sglang/issues/63728) [Bug] `AfmoeForCausalLM` crashes on startup warmup with `NotImplementedError: Cannot copy out of meta tensor` under `--weight-cache-mode daemon` 💬1
- [#64021](https://github.com/sgl-project/sglang/issues/64021) [Bug] sgl-router: with a dual-stack Service, the router randomly picks IPv6 worker URLs and returns 503 for every request
- [#64006](https://github.com/sgl-project/sglang/issues/64006) [Bug] `n > 1` with `--dp-size > 1`: the prompt is prepared on one rank only, and samples on the other ranks compute it again
- [#64002](https://github.com/sgl-project/sglang/issues/64002) [Perf] gemma3: Gemma3Attention.forward_native runs unfused strided Q/K norm and RoPE
- [#63998](https://github.com/sgl-project/sglang/issues/63998) [Perf] internvl: InternVisionEncoderLayer uses unfused eager InternRMSNorm
- [#63987](https://github.com/sgl-project/sglang/issues/63987) [Bug] can_use_fused_qk_complex_rope blocks SM80-SM89 via props.major >= 9
- [#63973](https://github.com/sgl-project/sglang/issues/63973) [Bug] command-a-plus: an image in a tool result is used in place of the user's image, with HTTP 200
- [#63951](https://github.com/sgl-project/sglang/issues/63951) [Bug] Live NGRAM corpus loading blocks the tokenizer event loop for seconds before scheduler dispatch
- [#63964](https://github.com/sgl-project/sglang/issues/63964) [Perf] sgl-router: Replace O(N^2) full-shard rescan in HashTree::evict_lru with O(N + K log L) global min-heap (162.9x faster at 50k nodes)
- [#63952](https://github.com/sgl-project/sglang/issues/63952) [Bug] min_new_tokens is rejected with --skip-tokenizer-init although the penalty no longer needs a tokenizer
- [#63927](https://github.com/sgl-project/sglang/issues/63927) [Bug] `tool_choice: "required"` returns a 500 with `--grammar-backend llguidance` and the qwen tool parser
- [#63903](https://github.com/sgl-project/sglang/issues/63903) [Bug] Signed int32 index overflow across MoE Triton kernels in ep_moe_kernels.py
- [#63769](https://github.com/sgl-project/sglang/issues/63769) [Bug] _candidate_row_lens_kernel is recompiled and device-loaded per candidate width while serving, fails with OOM and crash the scheduler.
- [#63823](https://github.com/sgl-project/sglang/issues/63823) [Bug] DeepSeek-V4.1: a short prompt behind a longer one with the same prefix is answered from late-layer KV that was never written for it
- [#63811](https://github.com/sgl-project/sglang/issues/63811) DSpark at batch 1 on a 70 W T4: alpha 2.17, c 4.44, speedup 0.71x
- [#63766](https://github.com/sgl-project/sglang/issues/63766) [Bug] FoPE direct tensor updates report success but keep using the old rotary cache after #62417
- [#63794](https://github.com/sgl-project/sglang/issues/63794) [Bug] PD disaggregation fails on Gemma-4 26B (TP=2 -> TP=4) because SWA head slicing uses full-attention KV head count
- [#63759](https://github.com/sgl-project/sglang/issues/63759) [Bug] One request can kill the server with `--sampling-backend pytorch` when a logit processor bans every token the grammar allows
- [#63748](https://github.com/sgl-project/sglang/issues/63748) [Bug] A single `beam_width` request crashes the scheduler when the server runs with `--enable-lora`
- [#63739](https://github.com/sgl-project/sglang/issues/63739) [Bug] LoRA with `--moe-a2a-backend deepep` on an unquantized MoE model fails at startup with either MoE runner: "Pre-permute function for deepep_ll to triton is not registered"
- [#63737](https://github.com/sgl-project/sglang/issues/63737) [Bug] `Qwen2ForCausalLM` crashes at startup with `AssertionError: Incompatible dtypes` under `--rl-on-policy-target fsdp`
- [#63727](https://github.com/sgl-project/sglang/issues/63727) [Bug] sgl-router: `load_based` collapses without a shared L3 store, at a load `cache_aware` handles

#### 🔒 Closed Issues
- [#61960](https://github.com/sgl-project/sglang/issues/61960) [Bug] Race in the KDA prefill kernel can cause a deadlock
- [#39299](https://github.com/sgl-project/sglang/issues/39299) MoE deferred finalize is unreachable for models that supply their own routing (FLASHINFER_TRTLLM_ROUTED excluded)
- [#47420](https://github.com/sgl-project/sglang/issues/47420) [Bug] benchmark: --dataset-name random silently requires the ShareGPT download; fails on offline/restricted networks
- [#47868](https://github.com/sgl-project/sglang/issues/47868) [Bug] SMG PowerOfTwoPolicy does not track in-flight requests in regular HTTP routing
- [#63752](https://github.com/sgl-project/sglang/issues/63752) [Bug] Ling-3.3-flash-mxfp4 h200 (4 GPU) preset command fails: needs --ep-size 4 and --moe-runner-backend flashinfer_mxfp4
- [#47932](https://github.com/sgl-project/sglang/issues/47932) [Bug] expert_distribution_recorder records all-zero counts under `flashinfer_trtllm` (BYPASSED TopK skips the recorder hook)
- [#47783](https://github.com/sgl-project/sglang/issues/47783) <!-- ccr-overview-v2 -->
- [#63766](https://github.com/sgl-project/sglang/issues/63766) [Bug] FoPE direct tensor updates report success but keep using the old rotary cache after #62417

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 141,595 · **Open issues:** 3,636 · **Last push:** 4h ago

Today, llama.cpp released multiple new versions, including b13895, which added the capability to pass the `add_generation_prompt` parameter to Jinja when set to false, and b13894, which improved efficiency by using aligned 32-bit loads for MXFP4 in MMVQ and MMQ. Significant merged features included enhancements to Jinja for handling string lengths and index operations by counting characters instead of bytes, along with a unified string default filter. Among the newly reported issues, a significant concern was raised regarding CUDA Out of Memory errors occurring when using extreme prompt lengths with certain configurations.

#### 🚀 New Releases
- [b13895](https://github.com/ggml-org/llama.cpp/releases/tag/b13895) b13895
- [b13894](https://github.com/ggml-org/llama.cpp/releases/tag/b13894) b13894
- [b13893](https://github.com/ggml-org/llama.cpp/releases/tag/b13893) b13893
- [b13888](https://github.com/ggml-org/llama.cpp/releases/tag/b13888) b13888
- [b13887](https://github.com/ggml-org/llama.cpp/releases/tag/b13887) b13887
- [b13886](https://github.com/ggml-org/llama.cpp/releases/tag/b13886) b13886
- [b13885](https://github.com/ggml-org/llama.cpp/releases/tag/b13885) b13885
- [b13884](https://github.com/ggml-org/llama.cpp/releases/tag/b13884) b13884
- [b13883](https://github.com/ggml-org/llama.cpp/releases/tag/b13883) b13883
- [b13882](https://github.com/ggml-org/llama.cpp/releases/tag/b13882) b13882

#### ✅ Merged PRs
- [#36465](https://github.com/ggml-org/llama.cpp/pull/36465) gguf-py: retry transient safetensors requests
- [#36525](https://github.com/ggml-org/llama.cpp/pull/36525) gguf-py : check all four tensor dimensions in the PTQ1_0 CLI round trip
- [#36520](https://github.com/ggml-org/llama.cpp/pull/36520) chat : pass add_generation_prompt to Jinja when false
- [#36172](https://github.com/ggml-org/llama.cpp/pull/36172) CUDA: use aligned 32-bit loads for MXFP4 in MMVQ and MMQ
- [#36493](https://github.com/ggml-org/llama.cpp/pull/36493) jinja : unify string default filter with default_value
- [#36421](https://github.com/ggml-org/llama.cpp/pull/36421) jinja : fix macro keyword arguments skipping default parameters
- [#36479](https://github.com/ggml-org/llama.cpp/pull/36479) jinja : preserve the int filter default when string conversion fails
- [#36455](https://github.com/ggml-org/llama.cpp/pull/36455) jinja : join dictionary keys in insertion order
- [#36454](https://github.com/ggml-org/llama.cpp/pull/36454) jinja : accept booleans in the number test and sum filter
- [#36396](https://github.com/ggml-org/llama.cpp/pull/36396) jinja : count characters instead of bytes in string length, index, slice and loops
- [#36253](https://github.com/ggml-org/llama.cpp/pull/36253) HIP/CUDA: get_rows with one thread per value for rows of up to 32 values
- [#36297](https://github.com/ggml-org/llama.cpp/pull/36297) CUDA: add an MMQ kernel for Q4_K and Q5_K MoE experts
- [#36168](https://github.com/ggml-org/llama.cpp/pull/36168) mtmd : limit audio duration in helper decode
- [#35720](https://github.com/ggml-org/llama.cpp/pull/35720) vulkan: remove hand fusion logic for rms_norm
- [#36411](https://github.com/ggml-org/llama.cpp/pull/36411) vulkan : use more matmul split-k on Intel Xe2
- [#36369](https://github.com/ggml-org/llama.cpp/pull/36369) CUDA: multiply the Q8_1 tile scales in FP32 without MMA
- [#35064](https://github.com/ggml-org/llama.cpp/pull/35064) webgpu : avoid f16 overflow in Flash Attention by scaling Q before the dot product
- [#36357](https://github.com/ggml-org/llama.cpp/pull/36357) opencl: bug fix for Adreno A6x, write the q4_0 noshuffle GEMM output through the parent buffer

#### 🐛 New Issues
- [#36491](https://github.com/ggml-org/llama.cpp/issues/36491) Eval bug: [Bug] llama-server (1.3.0): PEG/streaming tool_call parser strips the first character of string arguments on Muse-Glimmer 1.5 at ~100k+ context `bug-unconfirmed` 💬3
- [#36504](https://github.com/ggml-org/llama.cpp/issues/36504) Eval bug: CUDA OOM at first ~30K-token prompt with --moe-cache-fit on 8GB RTX 5060 when loading GSQ-RCO-IQ2_XS NemoChonk (build b13815) 💬2
- [#36519](https://github.com/ggml-org/llama.cpp/issues/36519) Vulkan: PR #35859 (b13851) regresses decode (tg128) by 10%–18% on AMD Vega 8 (RADV RENOIR, Wave64, int dot: 0) 💬1
- [#36481](https://github.com/ggml-org/llama.cpp/issues/36481) LLGuidance matcher errors silently disable constrained decoding 💬2
- [#36536](https://github.com/ggml-org/llama.cpp/issues/36536) Misc. bug: x86 AVX2/AVX1 ggml_vec_dot_q8_0_q8_0 overflows on -128 (follow-up to #29351) 💬1
- [#36486](https://github.com/ggml-org/llama.cpp/issues/36486) Misc. bug: Vulkan compute buffer size does not match expectation `bug-unconfirmed` 💬1
- [#36480](https://github.com/ggml-org/llama.cpp/issues/36480) Unsupported JSON Schema patterns are silently dropped 💬1
- [#36550](https://github.com/ggml-org/llama.cpp/issues/36550) Inkling 2 relative position: evaluate distances per key in flash attention (alternative to #36100 / #34891)
- [#36548](https://github.com/ggml-org/llama.cpp/issues/36548) Misc. bug: `SafetensorRemote.get_data_by_range` sends inclusive `Range: bytes={start}-{start + size}` (off-by-one, requests `size + 1` bytes)
- [#36544](https://github.com/ggml-org/llama.cpp/issues/36544) Misc. bug: CI hexagon-stub ops-fusion suite times out on master (300s limit, green runs take up to 296s)
- [#36541](https://github.com/ggml-org/llama.cpp/issues/36541) Eval bug: CPU AMX: llama-perplexity gives different results between identical runs, even with one sequence and one thread `bug-unconfirmed`
- [#36518](https://github.com/ggml-org/llama.cpp/issues/36518) common/chat.cpp: pass add_generation_prompt=false explicitly to Jinja context
- [#36529](https://github.com/ggml-org/llama.cpp/issues/36529) Eval bug: -sm tensor aborts with GGML_ASSERT(offset == 0) when embedding more than one sequence in a batch
- [#36516](https://github.com/ggml-org/llama.cpp/issues/36516) Feature Request: River-1 text support
- [#36507](https://github.com/ggml-org/llama.cpp/issues/36507) Misc. bug: No Metal device on macOS 14 since MetalKit was removed `bug-unconfirmed`
- [#36503](https://github.com/ggml-org/llama.cpp/issues/36503) CUDA: CONV_2D_DW rejects BF16 kernels, so the direct PLE conv is disabled on qwen4exp GGUFs with BF16 ple_conv1d (ISTA-DASLab GSQ-RCO)
- [#36497](https://github.com/ggml-org/llama.cpp/issues/36497) Vulkan regression on Intel Xe-LP (Gen12LP) from #35859 dmmv_col_chunk=4 applied to all Intel vendors
- [#36489](https://github.com/ggml-org/llama.cpp/issues/36489) Eval bug: PLM aborts with flash attention: plm.cpp passes a 2D V tensor to build_attn
- [#36482](https://github.com/ggml-org/llama.cpp/issues/36482) CUDA scratch allocation failures use a process-wide abort
- [#36476](https://github.com/ggml-org/llama.cpp/issues/36476) Misc. bug: tool calls and JSON schema silently change numbers (1e-05 becomes 1e-0, long integers lose digits) `bug-unconfirmed`
- [#36475](https://github.com/ggml-org/llama.cpp/issues/36475) Feature Request: (webui) Support dragging selected text into the message input `enhancement`

#### 🔒 Closed Issues
- [#31451](https://github.com/ggml-org/llama.cpp/issues/31451) Eval bug: llama-server silently drops recorded logprobs and token IDs for multi-token UTF-8 characters
- [#27039](https://github.com/ggml-org/llama.cpp/issues/27039) Refactor: share thread pools across drafter and main model contexts
- [#29858](https://github.com/ggml-org/llama.cpp/issues/29858) Misc. bug: High CPU use with model running on GPU. Regression introducted in b10423)
- [#31848](https://github.com/ggml-org/llama.cpp/issues/31848) Feature Request: clover quantization fails with Failed to load model: This GGUF is missing the metadata key 'clover_moe.expert_shared_count'
- [#33251](https://github.com/ggml-org/llama.cpp/issues/33251) Misc. bug: Performance regression: Vulkan benchmark slowdown between b12359 and b12774
- [#32460](https://github.com/ggml-org/llama.cpp/issues/32460) Feature Request: CPU tensor parallelism over NUMA nodes as devices using the existing meta backend
- [#32534](https://github.com/ggml-org/llama.cpp/issues/32534) ROCm Windows large MoE crash after 4 GiB host buffer limit;
- [#32560](https://github.com/ggml-org/llama.cpp/issues/32560) Eval bug: Qwen3.8-Flash-Next draft-mtp + --kv-unified + -np 8 on HIP (W7900): GPU memory access fault when an LCP-reused slot and an LRU-cleared slot start in the same batch (v1.0.0)
- [#32569](https://github.com/ggml-org/llama.cpp/issues/32569) Feature Request: [CPU] Add a 4-Column Repack (GEMV/GEMM) for Q2_0
- [#33712](https://github.com/ggml-org/llama.cpp/issues/33712) llama.cpp #33276 Vulkan flash-attn f16 overflow (GGML_PREC_F32) — independent repro on gfx1151
- [#30747](https://github.com/ggml-org/llama.cpp/issues/30747) BPE ignores tokenizer.ggml.normalizer.nfc
- [#32568](https://github.com/ggml-org/llama.cpp/issues/32568) Misc. bug: server: with parallel slots, some slots miss the checkpoint at the end of a shared system prompt and do not get it later
- [#36518](https://github.com/ggml-org/llama.cpp/issues/36518) common/chat.cpp: pass add_generation_prompt=false explicitly to Jinja context
- [#36395](https://github.com/ggml-org/llama.cpp/issues/36395) Misc. bug: jinja: strings count bytes instead of characters, breaking non-ASCII text
- [#34274](https://github.com/ggml-org/llama.cpp/issues/34274) Misc. bug: Unbounded audio resampling and tokenization cause multi-GiB memory amplification
- [#36151](https://github.com/ggml-org/llama.cpp/issues/36151) Eval bug: Gemma 3 4B Q4_K_M accuracy regression on HIP/RDNA2 after #35431

### Ollama (`ollama/ollama`)

**Stars:** 192,168 · **Open issues:** 5,352 · **Last push:** <1h ago

On January 2, 2027, there were no new release versions for Ollama, suggesting a day of routine maintenance. Significant changes merged into the codebase include the preservation of chat logprobs across split thinking tags (#21209), enhancements for keeping the latest chat open when requests finish out of order (#21189), and improvements in command handling to prevent unnecessary copying of streamed agent replies (#21220). A notably hot new issue reported is #21197, which highlights the problem of calling PruneSplitModelDirs() when the `OLLAMA_NOPRUNE` setting is enabled. Overall, the day's developments focused on refining functionality and addressing users' reported issues.

#### ✅ Merged PRs
- [#21209](https://github.com/ollama/ollama/pull/21209) server: preserve chat logprobs across split thinking tags
- [#21189](https://github.com/ollama/ollama/pull/21189) app/ui: keep the latest chat open when requests finish out of order
- [#21220](https://github.com/ollama/ollama/pull/21220) cmd: avoid copying streamed agent replies to track tool spacing

#### 🐛 New Issues
- [#21197](https://github.com/ollama/ollama/issues/21197) PruneSplitModelDirs() shouldn't be called if `OLLAMA_NOPRUNE` is set. `bug` 💬1
- [#21239](https://github.com/ollama/ollama/issues/21239) `parseSourceSuffix` strips bare `:-cloud` into trailing colon (`llama3:`) and misclassifies it as `ModelSourceCloud`
- [#21227](https://github.com/ollama/ollama/issues/21227) Local AI's capacities up to 12Bi
- [#21223](https://github.com/ollama/ollama/issues/21223) ollama run --keepalive rejects a plain number such as -1
- [#21222](https://github.com/ollama/ollama/issues/21222) perf(llm): 16x–179x faster, zero-alloc specialTokens.overlapsContent via prefix trie + IndexByte
- [#21196](https://github.com/ollama/ollama/issues/21196) OLLAMA_ORIGINS cannot replace the built-in CORS allowlist
- [#21195](https://github.com/ollama/ollama/issues/21195) Invalid OLLAMA_HOST ports cause startup on a fallback port
- [#21194](https://github.com/ollama/ollama/issues/21194) Cloud proxy forwards caller cookies and internal tracing headers

#### 🔒 Closed Issues
- [#21196](https://github.com/ollama/ollama/issues/21196) OLLAMA_ORIGINS cannot replace the built-in CORS allowlist

### LiteLLM (`BerriAI/litellm`)

**Stars:** 66,520 · **Open issues:** 6,600 · **Last push:** <1h ago

On January 2, 2027, there were no new releases for LiteLLM. However, several significant merged pull requests were made, including a crucial fix in PR #63004 that ensures content policy fallbacks are applied for streamed outputs, and feature enhancements like those in PR #62969 that apply new form behaviors to Projects and Access Groups modals. Additional important fixes include addressing budget checks for model-less calls in PR #63032 and ensuring proper handling of JSON evidence in PR #63008. Notably, a new bug was reported in issue #62985 regarding the Chat Completions to Responses bridge, highlighting an issue with system and developer messages being incorrectly classified, which could impact usability.

#### ✅ Merged PRs
- [#63004](https://github.com/BerriAI/litellm/pull/63004) fix(router): run content policy fallbacks for streams filtered before any output
- [#62936](https://github.com/BerriAI/litellm/pull/62936) refactor(ui): remove five unused dashboard exports and re-exports
- [#62937](https://github.com/BerriAI/litellm/pull/62937) refactor(ui): remove unused dashboard component, utility, and types
- [#62969](https://github.com/BerriAI/litellm/pull/62969) feat(ui): apply Phase 2 form behavior to Projects and Access Groups modals
- [#63032](https://github.com/BerriAI/litellm/pull/63032) fix(watsonx): check per-model budgets on the pass-through deployment that serves a model-less call
- [#63031](https://github.com/BerriAI/litellm/pull/63031) test(integration): expect the post promo Gemini 3.8 Flash prices in the Responses cost fixtures
- [#63029](https://github.com/BerriAI/litellm/pull/63029) test(integration): expect both model calls in the restreamed web search usage chunk
- [#63030](https://github.com/BerriAI/litellm/pull/63030) test(e2e): wait out Azure Foundry quota 429s on the count_tokens probe
- [#63010](https://github.com/BerriAI/litellm/pull/63010) fix(openai): keep a strict response_format $ref with a description working on OpenAI and Azure OpenAI
- [#63002](https://github.com/BerriAI/litellm/pull/63002) fix(helm): keep release and chart name labels as strings
- [#63017](https://github.com/BerriAI/litellm/pull/63017) fix(watsonx): serve model-less pass-through calls with the matching deployment the key is allowed
- [#63024](https://github.com/BerriAI/litellm/pull/63024) fix(managed-files): inline target_storage files on the Responses API
- [#63025](https://github.com/BerriAI/litellm/pull/63025) feat(model-catalog): read bedrock_uses_unforced_json_tool_ask so cost map rows that set it pass the guard
- [#63000](https://github.com/BerriAI/litellm/pull/63000) fix(bedrock): send sync completion tool_choice and response_format to Responses deployments in chat form
- [#63007](https://github.com/BerriAI/litellm/pull/63007) fix(streaming): end sync streams normally when the connection drops after finish_reason
- [#63019](https://github.com/BerriAI/litellm/pull/63019) fix(router): keep Textract OCR serving other callers after one caller's bad AWS credentials
- [#63020](https://github.com/BerriAI/litellm/pull/63020) feat(model-catalog): read bedrock_converse_supports_seed so cost map rows that set it pass the guard
- [#63008](https://github.com/BerriAI/litellm/pull/63008) fix(decisions): keep JSON evidence on litellm_proxy calls when a global drop_params is set
- [#63013](https://github.com/BerriAI/litellm/pull/63013) fix(responses): stop counting a web search follow-up's model time as LiteLLM overhead
- [#59953](https://github.com/BerriAI/litellm/pull/59953) fix(managed-files): inline target_storage files for chat completions on every model
- [#63003](https://github.com/BerriAI/litellm/pull/63003) fix(vertex_ai): price Interactions at the location the request is sent to
- [#62999](https://github.com/BerriAI/litellm/pull/62999) fix(router): keep session and trace ids on router fallback log lines
- [#63001](https://github.com/BerriAI/litellm/pull/63001) fix(token_counter): count the values of a tool enum that has no single type
- [#62987](https://github.com/BerriAI/litellm/pull/62987) feat(strands_decider): stop a broken AgentCore runtime session once and retry the call
- [#62990](https://github.com/BerriAI/litellm/pull/62990) test(e2e): move the Claude Code matrix to GPT-6.3 Astra on Bedrock Mantle
- [#61994](https://github.com/BerriAI/litellm/pull/61994) fix(mcp): replace catalog entries that pointed at unpublished packages and add five hosted servers
- [#62953](https://github.com/BerriAI/litellm/pull/62953) fix(proxy): keep sign-in redirects on the browser's address when PROXY_BASE_URL is empty
- [#62938](https://github.com/BerriAI/litellm/pull/62938) fix(router): deliver a refused streamed web search instead of falling back
- [#62951](https://github.com/BerriAI/litellm/pull/62951) fix(azure_ai): answer 200 again to top_p and logprobs on a gpt-5 named custom Foundry deployment
- [#62932](https://github.com/BerriAI/litellm/pull/62932) fix(sso): resume a signed-in browser's return_to without an identity provider round trip
- [#62974](https://github.com/BerriAI/litellm/pull/62974) fix(router): answer agent text completions once on Hyperbolic, W&B and llamafile
- [#62972](https://github.com/BerriAI/litellm/pull/62972) fix(proxy): show model details for keys limited to a team-scoped wildcard's earlier Cohere names
- [#62950](https://github.com/BerriAI/litellm/pull/62950) fix(cli): lite models add and update take os.environ/NAME for a true/false chat setting again
- [#62940](https://github.com/BerriAI/litellm/pull/62940) fix(websearch_interception): a fallback's streamed answer is cached again after the first model's stream failed
- [#62965](https://github.com/BerriAI/litellm/pull/62965) fix(router): send agent text completions, fallbacks and agent pairs to the model group the agent uses
- [#62968](https://github.com/BerriAI/litellm/pull/62968) fix(proxy): bill and limit a customer registered after its first request right away
- [#62959](https://github.com/BerriAI/litellm/pull/62959) fix(count_tokens): resent reasoning notes no longer add a user turn charge to the Responses input token count
- [#62957](https://github.com/BerriAI/litellm/pull/62957) fix(openai_like): wildcard and prefix-plus-provider deployments drop tools again when they say unsupported
- [#62970](https://github.com/BerriAI/litellm/pull/62970) fix(websearch_interception): restore answers, timeouts and full spend for web_search_options chats
- [#62955](https://github.com/BerriAI/litellm/pull/62955) fix(proxy): show MCP tool parameter definitions named command, args or env in hosted admin results
- [#62961](https://github.com/BerriAI/litellm/pull/62961) fix(proxy): show tied tags with full spend on the Usage page above the tag cap
- [#62952](https://github.com/BerriAI/litellm/pull/62952) fix(policies): answer Responses WebSocket turns that send policies when a default pipeline allows the match
- [#62956](https://github.com/BerriAI/litellm/pull/62956) fix(router): a team model keeps its own provider and token URL on a fallback entry
- [#62947](https://github.com/BerriAI/litellm/pull/62947) fix(bedrock): answer knowledge base searches at the 100-condition filter limit again
- [#62966](https://github.com/BerriAI/litellm/pull/62966) fix(auth): answer 200 again on native pass-through and container calls for a team-less access group key
- [#62971](https://github.com/BerriAI/litellm/pull/62971) fix(otel): keep agent and tool callbacks in the caller's spend session when ignoring context propagation
- [#62967](https://github.com/BerriAI/litellm/pull/62967) fix(router): cool down a caller-key Azure deployment whose shared login is rejected
- [#62945](https://github.com/BerriAI/litellm/pull/62945) fix(proxy): serve the --model flag in --local mode
- [#62958](https://github.com/BerriAI/litellm/pull/62958) fix(proxy/guardrails): stop large streamed tool calls from stalling the worker twice as long
- [#62946](https://github.com/BerriAI/litellm/pull/62946) fix(openai): send a global max_completion_tokens under that name to GPT-5 and GPT-6 on custom_openai
- [#62944](https://github.com/BerriAI/litellm/pull/62944) fix(caching): cache Bedrock Responses repeats again for search tool types Bedrock is never sent
- [#62963](https://github.com/BerriAI/litellm/pull/62963) fix(batches): redact a Responses batch row's prompt in logging tools when the row asks for it
- [#62960](https://github.com/BerriAI/litellm/pull/62960) fix(cost): bill Fireworks Responses API priority requests at the standard rates Fireworks charges
- [#62954](https://github.com/BerriAI/litellm/pull/62954) fix(proxy): refuse a caller api_base on a provider model name again, keeping the caller region
- [#62948](https://github.com/BerriAI/litellm/pull/62948) fix(anthropic): keep top_k and prompt caching on a Claude fallback after a Responses deployment fails
- [#62943](https://github.com/BerriAI/litellm/pull/62943) fix(compression): keep the task in tool turns after a short approval
- [#62942](https://github.com/BerriAI/litellm/pull/62942) fix(realtime): bill a WebRTC call for the regional OpenAI host in OPENAI_API_BASE
- [#62964](https://github.com/BerriAI/litellm/pull/62964) fix(bedrock): answer requests again when AWS rejects the session name on the proxy's own role
- [#62941](https://github.com/BerriAI/litellm/pull/62941) fix(responses): answer bridged SDK calls that pass omit or NOT_GIVEN as instructions
- [#62949](https://github.com/BerriAI/litellm/pull/62949) fix(proxy): keep a public pass-through child keyless after its public parent is saved without include_subpath
- [#62920](https://github.com/BerriAI/litellm/pull/62920) chore(cost-map): switch Vertex Gemini Flash, 3.8 TTS, and Robotics-ER 2 rows to post promo prices
- [#62926](https://github.com/BerriAI/litellm/pull/62926) fix(cost-map): apply Gemini API prices effective 2027-01-01 to the gemini Flash, TTS, and Robotics rows
- [#62365](https://github.com/BerriAI/litellm/pull/62365) feat(ui): apply form validation, submit lock, and React Query mutations to Switchyard and Pass-Through forms
- [#62921](https://github.com/BerriAI/litellm/pull/62921) fix(cost-map): move databricks Gemini 3.7 Flash, Gemini 3.8 Flash, and Jev 1.16 to their regular prices now that the promotions ended
- [#62933](https://github.com/BerriAI/litellm/pull/62933) test(integration): update azure gpt-5.6-sol responses cost expectation to the new price
- [#62934](https://github.com/BerriAI/litellm/pull/62934) test(integration): make the held guardrail vendor answer after the provider instead of racing fixed sleeps
- [#62928](https://github.com/BerriAI/litellm/pull/62928) fix(cost-map): give xai/grok-5-beta explicit batch rates and drop its image token rate

#### 🐛 New Issues
- [#62985](https://github.com/BerriAI/litellm/issues/62985) [Bug]: Chat Completions to Responses bridge sends system and developer messages as role "system" input items, which the ChatGPT plan route rejects `llm translation` `regression` `domain:llm-translation` `priority:p0` 💬2
- [#62989](https://github.com/BerriAI/litellm/issues/62989) [Feature]: Let a CustomLLM handler declare its supported OpenAI params `llm translation` `domain:llm-translation` `priority:p3` `lift:medium` 💬1
- [#63009](https://github.com/BerriAI/litellm/issues/63009) [Bug]: latency-based-routing stops using the fastest deployment after one request with a short caller timeout `domain:routing` `priority:p2` `lift:small` 💬1
- [#62996](https://github.com/BerriAI/litellm/issues/62996) [Bug]: Interactions API prices `vertex_location: global` deployments as us-central1, so the regional uplift is added `llm translation` 💬1
- [#62929](https://github.com/BerriAI/litellm/issues/62929) [Bug]: token_counter undercounts tool parameters whose enum omits a type `bug` `domain:sdk` `priority:p2` `lift:small` 💬1

#### 🔒 Closed Issues
- [#62878](https://github.com/BerriAI/litellm/issues/62878) [Bug]: Streaming /chat/completions returns an empty 200 with finish_reason "content_filter" instead of running content_policy_fallbacks
- [#62908](https://github.com/BerriAI/litellm/issues/62908) [Bug]: Helm renders release names like true as booleans in labels and selectors
- [#62881](https://github.com/BerriAI/litellm/issues/62881) [Bug]: Chat-to-Responses bridge forwards Bedrock Converse-form `tool_choice` unchanged, so `bedrock/responses/*` GPT models return 400
- [#62887](https://github.com/BerriAI/litellm/issues/62887) [Bug]: Sync streaming raises MidStreamFallbackError when the upstream drops the connection after finish_reason
- [#62996](https://github.com/BerriAI/litellm/issues/62996) [Bug]: Interactions API prices `vertex_location: global` deployments as us-central1, so the regional uplift is added
- [#62879](https://github.com/BerriAI/litellm/issues/62879) [Bug]: Router fallback log lines have no session_id/trace_id when `request_correlation_in_logs` is on
- [#62929](https://github.com/BerriAI/litellm/issues/62929) [Bug]: token_counter undercounts tool parameters whose enum omits a type
- [#62880](https://github.com/BerriAI/litellm/issues/62880) [Bug]: Tag filtering (required and banned tags) is ignored on /v1/decisions and /v1/systemone

### Unsloth (`unslothai/unsloth`)

**Stars:** 86,635 · **Open issues:** 1,203 · **Last push:** <1h ago

On January 2, 2027, there were no new releases for Unsloth. Significant merges included #29658, which improved picture tests for environments lacking diffusers, and #29620, reducing the image generation time on Ryzen AI Max by 21 seconds. Additionally, enhancements to the Qwen4 model were highlighted in #29622 and #29645, increasing token context on NVIDIA cards while improving performance on 16 GB RTX 40 cards. The most notable new issues reported include #29610, requesting a feature for sound notifications when an agent is ready for the next command, and #29619, which described a recurring failure in the MiniMax-H3 GGUF generation process.

#### ✅ Merged PRs
- [#29658](https://github.com/unslothai/unsloth/pull/29658) Tests: 12 picture tests are skipped where diffusers is not installed
- [#29620](https://github.com/unslothai/unsloth/pull/29620) Studio on a Ryzen AI Max: the fourth SDXL image comes 21 seconds sooner, and a restart no longer changes the image
- [#29646](https://github.com/unslothai/unsloth/pull/29646) Studio: NemoChonk's lent chat memory and the picture encoder in RAM stay on the cards that were timed
- [#29321](https://github.com/unslothai/unsloth/pull/29321) Studio Images: honor saved Vulkan setting and probe llama.cpp Vulkan GPUs
- [#29645](https://github.com/unslothai/unsloth/pull/29645) Studio on Linux: Qwen4 writes 1.04x as fast on 16 GB RTX 40 cards without slowing very long prompts (next llama.cpp)
- [#29647](https://github.com/unslothai/unsloth/pull/29647) Tests: the H3 plan test runs without diffusers, the unloaded model test no longer depends on timing
- [#29622](https://github.com/unslothai/unsloth/pull/29622) Studio: Qwen4 on 8 GB NVIDIA cards gets 65,536 tokens of context instead of 32,768, at the same speed
- [#29652](https://github.com/unslothai/unsloth/pull/29652) Studio: a browser the model opens no longer fills the chat's list of created files
- [#29642](https://github.com/unslothai/unsloth/pull/29642) Studio: keep the first click on a model in the On Device list when the page is busy
- [#29640](https://github.com/unslothai/unsloth/pull/29640) Tests: the crashing image engine stand-in leaves no core dump
- [#29596](https://github.com/unslothai/unsloth/pull/29596) Models split over several GPUs compile their layers once on PyTorch 2.7 to 2.13
- [#29637](https://github.com/unslothai/unsloth/pull/29637) UNSLOTH_PARALLEL=auto on two T4s: gpt-oss 20B trains instead of running out of memory, small Gemma models up to 10% faster
- [#29614](https://github.com/unslothai/unsloth/pull/29614) Studio Images: Radeon RX 6000 cards are offered a model that the PC can load, and a refusal comes before the download
- [#29624](https://github.com/unslothai/unsloth/pull/29624) Studio: Inkling keeps 32K tokens of context under Vulkan by opening fewer chats
- [#29627](https://github.com/unslothai/unsloth/pull/29627) Save a merged 4-bit MoE again when its checkpoint stores experts one by one
- [#29608](https://github.com/unslothai/unsloth/pull/29608) FastModel and FastVisionModel: keep layers compiled in gradient checkpointing on PyTorch 2.7 to 2.9
- [#29626](https://github.com/unslothai/unsloth/pull/29626) Studio on Windows: Qwen4 no longer drops to 32,768 tokens in a narrow range of free memory
- [#29623](https://github.com/unslothai/unsloth/pull/29623) Embedding models: a resumed LoRA run trains the Dense layers again
- [#29531](https://github.com/unslothai/unsloth/pull/29531) Transformers' AutoModel runs FP8 and NVFP4 models in a process that used Unsloth
- [#29405](https://github.com/unslothai/unsloth/pull/29405) Studio on Macs: a Qwen4 chat larger than the prompt cache is no longer read again every turn
- [#29630](https://github.com/unslothai/unsloth/pull/29630) Studio on Linux: NemoChonk-Nano-95B writes 1.08x to 1.16x as fast on RTX 4090, RTX 5090 and Radeon AI PRO R9700
- [#29625](https://github.com/unslothai/unsloth/pull/29625) Studio: vision and video training shows the answer choices of multiple-choice questions
- [#29631](https://github.com/unslothai/unsloth/pull/29631) Studio tests: one test of the image engine expects the behavior since #29593
- [#29617](https://github.com/unslothai/unsloth/pull/29617) A PiSSA or OLoRA LoRA in training can be handed to an engine that kept the original model
- [#29600](https://github.com/unslothai/unsloth/pull/29600) Studio Images: Z-Image is about 6% faster on the RX 9060 XT
- [#29603](https://github.com/unslothai/unsloth/pull/29603) SFT: trainer.predict() returns one row per text again when packing was switched on automatically
- [#29613](https://github.com/unslothai/unsloth/pull/29613) LoRA GGUF export works for gpt-oss 4-bit models trained with LoRA on the experts
- [#29593](https://github.com/unslothai/unsloth/pull/29593) Studio: after an engine crash the next image comes without loading the model again
- [#29609](https://github.com/unslothai/unsloth/pull/29609) SFT: a row whose only answer lies past max_length is left out again when a max_steps run prepares only the rows it reads
- [#29584](https://github.com/unslothai/unsloth/pull/29584) Studio: load MiniMax-H3 files with 4-bit ConvRot layers and keep them packed on the card
- [#29601](https://github.com/unslothai/unsloth/pull/29601) Extend with FLUX.3 klein to four sides adds what your prompt asks for more often
- [#29597](https://github.com/unslothai/unsloth/pull/29597) Studio on an RX 9060 XT: the same seed gives the same Z-Image picture after a new install
- [#29598](https://github.com/unslothai/unsloth/pull/29598) Studio on Linux: chats keep up to 128 MiB more video memory free on NVIDIA cards
- [#29604](https://github.com/unslothai/unsloth/pull/29604) Vision models train about 1.3x as fast on native Windows: CPU threads rest once a batch is made
- [#29581](https://github.com/unslothai/unsloth/pull/29581) Studio Images without PyTorch: FLUX.2 klein 9B takes a text encoder of half the size on PCs with 16 GB of RAM
- [#29599](https://github.com/unslothai/unsloth/pull/29599) Studio: Images and Video keep a prompt that was typed but not yet generated
- [#29537](https://github.com/unslothai/unsloth/pull/29537) Studio Images: FLUX.2 klein reads a prompt longer than 512 tokens to its end
- [#29569](https://github.com/unslothai/unsloth/pull/29569) Studio Video: a MiniMax-H3 file whose name does not say its mode asks for it, so Reference to video can be used
- [#29565](https://github.com/unslothai/unsloth/pull/29565) Studio Video: on a GPU without bfloat16, a model that needs more RAM than the PC has is refused before the download
- [#29585](https://github.com/unslothai/unsloth/pull/29585) Native Windows trains long text runs up to 1.9x as fast: rows padded or compiled where that pays
- [#29591](https://github.com/unslothai/unsloth/pull/29591) Q-GaLore with INT8 weights: the model can be merged and exported right after training
- [#29586](https://github.com/unslothai/unsloth/pull/29586) FP8 folders with layers on the CPU: 14 % less time per LoRA training step
- [#29590](https://github.com/unslothai/unsloth/pull/29590) Studio: Whisper trains in the language and task of the chosen model
- [#29588](https://github.com/unslothai/unsloth/pull/29588) merged_4bit saves work again after training with fast_inference in 4 bit
- [#29575](https://github.com/unslothai/unsloth/pull/29575) Studio Images: Extend to the sides with FLUX.3 klein GGUF no longer leaves a plain edge at the old picture
- [#29589](https://github.com/unslothai/unsloth/pull/29589) Studio on Linux: Qwen4 on 12 GB RTX 30 cards writes faster in a PC with a fast processor and 32 GB of RAM
- [#29556](https://github.com/unslothai/unsloth/pull/29556) Studio on Windows: NemoChonk on 16 GB NVIDIA cards keeps at least 512 MiB free while it reads long prompts
- [#29568](https://github.com/unslothai/unsloth/pull/29568) Studio on a Mac: the memory that PyTorch keeps after a picture is given back after a minute without pictures or video
- [#29592](https://github.com/unslothai/unsloth/pull/29592) Tests: the trainer's tokenizer repair test runs where unsloth_zoo is installed
- [#29540](https://github.com/unslothai/unsloth/pull/29540) Studio on Windows: pictures on a PC with little RAM and a small page file, instead of an error or a dead server
- [#29579](https://github.com/unslothai/unsloth/pull/29579) Gemma 4 with FSDP2 and Voxtral Realtime train again with Transformers 5.5, and other repairs for older package versions
- [#29583](https://github.com/unslothai/unsloth/pull/29583) Studio on Linux: Inkling 2 Mini writes 1.1x to 1.2x as fast on a 16 GB RTX 50 card beside a desktop
- [#29574](https://github.com/unslothai/unsloth/pull/29574) Four repairs: layers that return from host RAM on a full GPU, video datasets with missing answers, pinned NemoChonk adapters, NVFP4 saves
- [#29578](https://github.com/unslothai/unsloth/pull/29578) Native Windows trains text up to 1.17x as fast: batches no longer keep many CPU cores busy
- [#29545](https://github.com/unslothai/unsloth/pull/29545) Studio Images: FLUX.3 klein loads about 2 s sooner on Radeon cards
- [#29539](https://github.com/unslothai/unsloth/pull/29539) Studio: packed 4 and 6 bit INT8 video models start faster and keep their picture on RTX 30 and RTX 50 cards
- [#29570](https://github.com/unslothai/unsloth/pull/29570) Studio on Linux: Inkling 2 Mini keeps more video memory free on a 16 GB RTX 30, 40 or 50 card beside a desktop
- [#29572](https://github.com/unslothai/unsloth/pull/29572) INT8 LoRA training on RTX 50 cards: starting a kernel costs the processor much less
- [#29577](https://github.com/unslothai/unsloth/pull/29577) Studio on Windows: Inkling 2 Mini writes 1.2x as fast on a 16 GB RTX 50 card beside a desktop
- [#29571](https://github.com/unslothai/unsloth/pull/29571) GRPO with pictures: a vLLM engine that TRL builds samples from the same prompt that is trained
- [#29567](https://github.com/unslothai/unsloth/pull/29567) Studio: a finished PiSSA training of a vision model on text exports and chats with the weights it was trained on
- [#29566](https://github.com/unslothai/unsloth/pull/29566) Two GPUs with offload_layers: packed mixture-of-experts checkpoints load again when the file lacks one ordinary weight
- [#29544](https://github.com/unslothai/unsloth/pull/29544) Studio: a memory crash with a drafter running also restarts with more memory free
- [#29562](https://github.com/unslothai/unsloth/pull/29562) A GLM-5.3-Flash LoRA saved without its tokenizer keeps its chat template
- [#29558](https://github.com/unslothai/unsloth/pull/29558) Studio Images: the first picture after a start comes up to 7 s sooner on the RX 9060 XT
- [#29573](https://github.com/unslothai/unsloth/pull/29573) Studio on Linux: Qwen4 reads long prompts up to 1.58x as fast on 12 GB RTX 40 cards in a PC with 64 GB of RAM or more
- [#29508](https://github.com/unslothai/unsloth/pull/29508) Studio (Windows): NemoChonk no longer fills 16 and 24 GB NVIDIA cards, and writes 1.10x as fast on 16 GB
- [#29564](https://github.com/unslothai/unsloth/pull/29564) Studio: Qwen4 with 16-bit K/V set by hand keeps its 170,000 tokens on a 24 GB card with little free memory
- [#29526](https://github.com/unslothai/unsloth/pull/29526) Studio Video: a LoRA made for another LTX-2 size is refused before the loaded model is unloaded, also for a GGUF in your own folder
- [#29535](https://github.com/unslothai/unsloth/pull/29535) Studio: a saved recording stays when only a working copy of it is too much
- [#29561](https://github.com/unslothai/unsloth/pull/29561) Studio on Linux: Inkling 2 Mini writes 8 to 20% faster on a 12 GB RTX 40 or RTX 50 card
- [#29560](https://github.com/unslothai/unsloth/pull/29560) Tests: the MiniMax-H3 layer test runs without diffusers
- [#29541](https://github.com/unslothai/unsloth/pull/29541) GGUF on Radeon without Triton needs less memory again for Q8_0
- [#29557](https://github.com/unslothai/unsloth/pull/29557) Docker and Kubernetes with a CPU limit: Unsloth starts no more CPU threads than the container may use
- [#29559](https://github.com/unslothai/unsloth/pull/29559) Studio on Linux: Qwen4 reads prompts 1.6x to 1.7x and writes up to 1.2x as fast on 12 GB RTX 30 cards behind PCIe 3.0 in a PC with 32 GB of RAM
- [#29555](https://github.com/unslothai/unsloth/pull/29555) Studio on Linux: Qwen4 writes up to 1.08x as fast on 16 GB RTX 50 cards behind a slow PCIe link, with eight processor workers of its own
- [#29552](https://github.com/unslothai/unsloth/pull/29552) Studio: Gemma 4 26B keeps its drafter and 16-bit K/V where the picture encoder took the room
- [#29554](https://github.com/unslothai/unsloth/pull/29554) Studio on a Mac: Muse Glimmer keeps 16-bit chat memory when you set the number of chats
- [#29553](https://github.com/unslothai/unsloth/pull/29553) Studio on Linux: Qwen4 reads long prompts up to 1.47x as fast on 12 GB RTX 40 cards in a PC with 32 GB of RAM
- [#29520](https://github.com/unslothai/unsloth/pull/29520) Mixture of experts models compile their layers once, not twice, when each batch is a single row
- [#29506](https://github.com/unslothai/unsloth/pull/29506) Gemma 4 E2B, E4B and 31B NVFP4 models load again after they were saved in 16 bit
- [#29523](https://github.com/unslothai/unsloth/pull/29523) offload_layers: NVFP4, MXFP8 and FP8 mixture-of-experts checkpoints load on a GPU smaller than the model
- [#29434](https://github.com/unslothai/unsloth/pull/29434) Models with short convolutions no longer compile again for each new row length
- [#29516](https://github.com/unslothai/unsloth/pull/29516) Tensor parallel with offloaded layers: K and V read their own FP8, NVFP4 and MXFP4 scales again
- [#29482](https://github.com/unslothai/unsloth/pull/29482) offload_layers = "auto": Qwen4 35B on a 12 GB card runs accumulated micro-batches as one batch, steps in half the time
- [#29530](https://github.com/unslothai/unsloth/pull/29530) Studio: Library > Edit offers only models that can edit on this computer
- [#29549](https://github.com/unslothai/unsloth/pull/29549) Studio: an earlier transcript keeps its sound when the same recording is uploaded again after an update
- [#29538](https://github.com/unslothai/unsloth/pull/29538) Studio: Qwen4 on RTX 50 and Inkling 2 Mini on RTX 30 cards get up to 1.5x the context, with the picture encoder in RAM
- [#29492](https://github.com/unslothai/unsloth/pull/29492) Studio: a loaded speech or audio server no longer ends with the thread that started it
- [#29546](https://github.com/unslothai/unsloth/pull/29546) Studio tests: the drafter restore tests pass again after the NemoChonk change for Windows
- [#29533](https://github.com/unslothai/unsloth/pull/29533) Studio on Linux: Muse Glimmer writes 1.2x as fast on a 12 GB NVIDIA card in a PC with a Core i7-14700K
- [#29463](https://github.com/unslothai/unsloth/pull/29463) Check daily and with each release that macOS does not stop the pasted install as malware
- [#29490](https://github.com/unslothai/unsloth/pull/29490) Studio: load LTX-2.3 / 2.5 files with quantized text connectors, and MiniMax-H3 files whatever their name
- [#29543](https://github.com/unslothai/unsloth/pull/29543) Tests: a masked edit with FLUX.3 Klein works in PyTorch too
- [#29525](https://github.com/unslothai/unsloth/pull/29525) Studio Images and Video: a size from your own preset or from your last visit stays when you pick another model
- [#29534](https://github.com/unslothai/unsloth/pull/29534) Studio on Linux: Muse Glimmer stays at 16-bit K/V on a 24 GB RTX 40 beside a desktop
- [#29494](https://github.com/unslothai/unsloth/pull/29494) Full finetuning with GRPO frees each gradient during backward again when memory is short
- [#29513](https://github.com/unslothai/unsloth/pull/29513) Studio: load .safetensors files with a few extra bytes after the last tensor
- [#29524](https://github.com/unslothai/unsloth/pull/29524) fast_inference: a model the installed vLLM does not have is refused before its weights are converted
- [#29511](https://github.com/unslothai/unsloth/pull/29511) GLM 5 Next GGUF files, and Qwen4 on several GPUs, work with Transformers 5.28
- [#29521](https://github.com/unslothai/unsloth/pull/29521) Studio: training can stream datasets on your computer, without preparing a copy first
- [#29527](https://github.com/unslothai/unsloth/pull/29527) Studio Images: the first picture after a download comes up to 2 seconds sooner with Z-Image and FLUX.2 klein
- [#29510](https://github.com/unslothai/unsloth/pull/29510) Studio installed without PyTorch recognises the RTX Spark and the DGX Spark again
- [#29509](https://github.com/unslothai/unsloth/pull/29509) Tests: eight launch plan tests also pass on a Mac and without PyTorch
- [#29515](https://github.com/unslothai/unsloth/pull/29515) train_on_responses_only with max_steps: find the rows whose first word hides the marker
- [#29517](https://github.com/unslothai/unsloth/pull/29517) Studio, Embeddings: a source column no longer cuts every batch down to one row
- [#29514](https://github.com/unslothai/unsloth/pull/29514) Studio: Qwen4 writes 2.7 to 5x as fast on an 8 GB NVIDIA card with a processor without hyper-threading
- [#29522](https://github.com/unslothai/unsloth/pull/29522) Studio tests: the mapped file test no longer fails on macOS
- [#29439](https://github.com/unslothai/unsloth/pull/29439) Studio: a model that ran out of GPU memory restarts with more memory free
- [#29519](https://github.com/unslothai/unsloth/pull/29519) Tests: the FLUX.3 Klein edit test knows the model's four new tools
- [#29475](https://github.com/unslothai/unsloth/pull/29475) Pipeline parallel: every row of a packed batch trains when the rows share one row of position_ids
- [#29505](https://github.com/unslothai/unsloth/pull/29505) Studio: a dataset on your computer trains where it is, without a copy or a size limit
- [#29501](https://github.com/unslothai/unsloth/pull/29501) Studio: a tap on Generate starts the run on touch screens
- [#29503](https://github.com/unslothai/unsloth/pull/29503) Studio: Qwen4 also keeps its earlier launch on 16 GB and 24 GB cards when the memory room for long prompts is set by hand
- [#29495](https://github.com/unslothai/unsloth/pull/29495) A new LoRA saved over an older one no longer loads with the older one's base or MTP head
- [#29459](https://github.com/unslothai/unsloth/pull/29459) Images: the steps of a speed LoRA no longer stay for the next model, and four smaller faults
- [#29507](https://github.com/unslothai/unsloth/pull/29507) Studio: NemoChonk writes up to 1.9x as fast on 16 GB Radeon RX 9000 cards (64 GB of RAM, Linux)
- [#29440](https://github.com/unslothai/unsloth/pull/29440) Gemma 4 E2B and E4B text notebooks start 15 to 40 seconds sooner: their layers compile once, not twice
- [#29467](https://github.com/unslothai/unsloth/pull/29467) Studio Images: the first download offer is a build that this PC can load
- [#29499](https://github.com/unslothai/unsloth/pull/29499) Studio: a second start no longer keeps the extra saved states without the smaller prompt cache
- [#29500](https://github.com/unslothai/unsloth/pull/29500) Saves and exports into a folder with an older save or LoRA leave only the new weights to load
- [#29479](https://github.com/unslothai/unsloth/pull/29479) Studio Images: FLUX.3 Klein does Inpaint, Extend, Transform and Upscale with the model that Auto loads
- [#29366](https://github.com/unslothai/unsloth/pull/29366) Studio: use total MoE model size for MCP instruction and skill list budgets
- [#29354](https://github.com/unslothai/unsloth/pull/29354) Studio: preserve oversized MCP server instructions within note budget
- [#29488](https://github.com/unslothai/unsloth/pull/29488) studio: Qwen3.8-Flash-Next keeps 290 to 410 instead of 90 to 265 MiB of video memory free on RTX 3090, RTX 4090 and 16 GB RTX 40 cards
- [#29504](https://github.com/unslothai/unsloth/pull/29504) Studio: Settings > System shows every card on a PC with an AMD and an NVIDIA card
- [#29456](https://github.com/unslothai/unsloth/pull/29456) Studio: one chat set as an extra argument gets its full context again
- [#29470](https://github.com/unslothai/unsloth/pull/29470) Tests: four checks no longer depend on test order or timing
- [#29502](https://github.com/unslothai/unsloth/pull/29502) Studio: NemoChonk on 24, 16 and 6 GB NVIDIA cards shared with other programs keeps memory free, gets more context and writes faster
- [#29483](https://github.com/unslothai/unsloth/pull/29483) GLM-5.3-Flash accepts pictures again and Qwen3.6 tool calls write true and null
- [#29478](https://github.com/unslothai/unsloth/pull/29478) Tests: launch plans of a chip with shared memory are skipped where PyTorch is missing
- [#29493](https://github.com/unslothai/unsloth/pull/29493) Studio: NemoChonk, Flash-Next and Qwen3.6 35B keep free memory on 16 GB Radeon cards with full chats
- [#29497](https://github.com/unslothai/unsloth/pull/29497) Tests: the Docker model cache tests end their background loop
- [#29477](https://github.com/unslothai/unsloth/pull/29477) Studio on Linux: Qwen4 keeps its speed after a long chat on a 16 GB Radeon RX 9060 XT
- [#29452](https://github.com/unslothai/unsloth/pull/29452) Studio on Linux: Inkling 2 Mini reads prompts about twice as fast on 8 GB NVIDIA cards
- [#29436](https://github.com/unslothai/unsloth/pull/29436) Studio: MiniMax-H3 clips work on a Linux PC with 48 GB of RAM and little of it free, and eight smaller memory faults
- [#29462](https://github.com/unslothai/unsloth/pull/29462) Pipeline parallel: DPO and KTO that recompute every layer are no longer padded for CUDA graphs
- [#29461](https://github.com/unslothai/unsloth/pull/29461) Studio: Qwen4 keeps its usual launch when the memory room for long prompts is set by hand
- [#29496](https://github.com/unslothai/unsloth/pull/29496) Studio on Linux: Qwen4 UD-Q4_K_XL keeps about 350 instead of 140 MiB of a 12 GB card free in a 32 GB PC with little free RAM
- [#29489](https://github.com/unslothai/unsloth/pull/29489) train_on_responses_only with max_steps: new markers no longer train the rows of the old ones
- [#29480](https://github.com/unslothai/unsloth/pull/29480) Chats and GRPO answers on 1-bit to 3-bit mixture-of-experts GGUFs: the faster expert kernel also runs on RTX 40 and RTX 50 cards
- [#29474](https://github.com/unslothai/unsloth/pull/29474) An offloaded INT8 embedding beside NVFP4 layers is saved so that it loads again
- [#29476](https://github.com/unslothai/unsloth/pull/29476) Studio: the browser blocks ads, trackers and harmful sites in the web app too, and fewer sites ask to turn that off
- [#29487](https://github.com/unslothai/unsloth/pull/29487) Studio: Qwen4 writes 1.13x as fast on a 16 GB RTX 50 card in an older PC (PCIe 3 x8)
- [#29485](https://github.com/unslothai/unsloth/pull/29485) Load GGUF models with Transformers 5.28
- [#29458](https://github.com/unslothai/unsloth/pull/29458) Studio: Qwen4 keeps over 256 MiB of video memory free on 24 GB NVIDIA cards
- [#29428](https://github.com/unslothai/unsloth/pull/29428) Studio: a DoRA on an INT8 model stays fast after a chat with tools, and a load from the cache asks nobody about its LoRAs
- [#29384](https://github.com/unslothai/unsloth/pull/29384) Studio Images: the first picture after an install comes about 4 s sooner on NVIDIA cards
- [#29486](https://github.com/unslothai/unsloth/pull/29486) Desktop release: every check starts as soon as its file is signed (about 26 minutes instead of 34)
- [#29471](https://github.com/unslothai/unsloth/pull/29471) Tests: four launch tests also pass on Windows
- [#29443](https://github.com/unslothai/unsloth/pull/29443) Studio on Linux: Muse Glimmer writes about 1.2x as fast with DFlash on an RTX 5090
- [#29464](https://github.com/unslothai/unsloth/pull/29464) Packing check in GRPO and RLOO no longer trains with layerwise optimizers
- [#29469](https://github.com/unslothai/unsloth/pull/29469) Studio: an image dataset with a question, an answer and a caption trains the answer
- [#29441](https://github.com/unslothai/unsloth/pull/29441) Long trainings with little free GPU memory keep CUDA graphs when their short batches gain from them
- [#29419](https://github.com/unslothai/unsloth/pull/29419) Studio on Linux: 1.2x longer context for NemoChonk on an RTX 5090, a little more for Inkling 2, Muse and Gemma 4
- [#29473](https://github.com/unslothai/unsloth/pull/29473) Core repo tests CI: rest-3 does three of the 70 four-card runs, as intended
- [#29450](https://github.com/unslothai/unsloth/pull/29450) DPO and KTO with pipeline parallel: trained embeddings no longer change the reference
- [#29422](https://github.com/unslothai/unsloth/pull/29422) Studio on two cards: a video LoRA change uses the model's card, and a token split compiles nothing again
- [#29453](https://github.com/unslothai/unsloth/pull/29453) Studio: Qwen4 writes 1.07x as fast on an RTX A6000 that holds the whole model
- [#29460](https://github.com/unslothai/unsloth/pull/29460) GRPO with pictures and tools: reward functions get the messages again, not one flat text
- [#29465](https://github.com/unslothai/unsloth/pull/29465) load_in_fp8 works on a 16-bit DeepSeek-V4.1
- [#29457](https://github.com/unslothai/unsloth/pull/29457) Studio: an edit of the last message no longer reads the whole chat again on many PCs, and saved states leave Windows its memory
- [#29437](https://github.com/unslothai/unsloth/pull/29437) Tests: pass with older Transformers, PEFT, TRL and torchao too, and in any order
- [#29455](https://github.com/unslothai/unsloth/pull/29455) Studio on Linux: Qwen4 UD-Q4_K_XL gets 65,536 tokens on a 12 GB card in a 32 GB PC while other programs use part of the card
- [#29442](https://github.com/unslothai/unsloth/pull/29442) Studio: NemoChonk on 10 GB NVIDIA cards, and on 12 GB cards with a desktop, writes up to 2.8x and reads prompts up to 3.7x as fast
- [#29445](https://github.com/unslothai/unsloth/pull/29445) Studio: Muse Glimmer gets more than half as much context again on a nearly empty 24 GB RTX 40
- [#29408](https://github.com/unslothai/unsloth/pull/29408) Studio: a chat and a video or picture model stay loaded together when there is room
- [#29444](https://github.com/unslothai/unsloth/pull/29444) Mixture-of-experts models exported in block FP8 load again
- [#29414](https://github.com/unslothai/unsloth/pull/29414) studio: Qwen3.8-Flash-Next on 16 GB RTX 50 cards keeps over 280 instead of 119 MiB of video memory free and writes 1.08x as fast
- [#29446](https://github.com/unslothai/unsloth/pull/29446) GOLD distillation on TRL 0.25 to 1.6: rows with a short prompt keep their whole answer
- [#29438](https://github.com/unslothai/unsloth/pull/29438) Studio: a picture that holds a PostScript program is refused instead of run
- [#29447](https://github.com/unslothai/unsloth/pull/29447) Tests: one file is in a Backend CI shard again, and the Lemonade pin test keeps its name between workers
- [#29421](https://github.com/unslothai/unsloth/pull/29421) Images: a picture asked for right after the load no longer makes the later ones slower
- [#29420](https://github.com/unslothai/unsloth/pull/29420) GTX 10 and 16 cards: the backward pass follows the mask of the forward pass
- [#29426](https://github.com/unslothai/unsloth/pull/29426) Radeon: resuming on the same trainer no longer holds the optimizer state twice
- [#29448](https://github.com/unslothai/unsloth/pull/29448) Trainer with model_init: the first model is freed before the steps
- [#29400](https://github.com/unslothai/unsloth/pull/29400) studio: Qwen3.8-Flash-Next on the RTX 5090 keeps 474 instead of 162 MiB of video memory free, prompts 1.17x to 1.65x
- [#29435](https://github.com/unslothai/unsloth/pull/29435) torchao FP8 checkpoints train on a T4
- [#29433](https://github.com/unslothai/unsloth/pull/29433) Studio: NemoChonk on a 24 GB card keeps its expert cache when other programs use much of the RAM, and writes twice as fast
- [#29146](https://github.com/unslothai/unsloth/pull/29146) Studio: accept custom embedding dimensions when the cached model file is in the shared blobs folder
- [#29412](https://github.com/unslothai/unsloth/pull/29412) Tests: a broken dataset file answers 400 with its line, and video plans ignore a late note that the Hub is away
- [#29210](https://github.com/unslothai/unsloth/pull/29210) Studio: a chat keeps the sampling of a preset picked before its first message
- [#29429](https://github.com/unslothai/unsloth/pull/29429) GRPO on 1-bit to 3-bit mixture-of-experts GGUFs: RTX 30 cards write the answers up to 1.2x as fast
- [#29431](https://github.com/unslothai/unsloth/pull/29431) Studio: Muse Glimmer keeps 16-bit K/V on a 24 GB RTX 40 when its drafter runs beside a desktop
- [#29427](https://github.com/unslothai/unsloth/pull/29427) Studio embeddings: a row id or a source column no longer replaces the labels of a pair
- [#29430](https://github.com/unslothai/unsloth/pull/29430) Tests: the LTX LoRA, chat picture and QAT distillation tests pass where diffusers and unsloth_zoo are not installed
- [#29416](https://github.com/unslothai/unsloth/pull/29416) Parallel training table: DeepSeek-V4.1 layers run eager in the compiled context parallel rows
- [#29432](https://github.com/unslothai/unsloth/pull/29432) Tests: the desktop save test follows the new popup for saved files
- [#29361](https://github.com/unslothai/unsloth/pull/29361) Studio: NemoChonk keeps its long context on a 32 GB card when other programs use some of it
- [#29425](https://github.com/unslothai/unsloth/pull/29425) Studio: Qwen4 on a 24 GB RTX 30 card beside a desktop writes 1.03x to 1.11x and reads 1.08x to 1.16x as fast
- [#29413](https://github.com/unslothai/unsloth/pull/29413) Studio: a PC without a usable GPU is named in the title of a refused model, and the Edit bar shows a failed check in full
- [#29211](https://github.com/unslothai/unsloth/pull/29211) Studio: Side chat reads long tool results when there is room
- [#29415](https://github.com/unslothai/unsloth/pull/29415) GGUF on Radeon without Triton no longer unpacks with the slow, memory hungry fallback
- [#25381](https://github.com/unslothai/unsloth/pull/25381) Studio API: apps can edit photos with the loaded image model (POST /v1/images/edits)
- [#29417](https://github.com/unslothai/unsloth/pull/29417) Studio: Qwen4 without pictures on a 24 GB NVIDIA card also leaves room for other programs
- [#29401](https://github.com/unslothai/unsloth/pull/29401) Studio desktop: the browser also blocks trackers and harmful sites, with switches under Settings > Security
- [#29418](https://github.com/unslothai/unsloth/pull/29418) Studio on a Mac with little memory: Gemma 4 12B keeps a third rewind point where there is room, so a long thinking reply does not make the next turn read the whole chat again
- [#29411](https://github.com/unslothai/unsloth/pull/29411) Studio (Windows): long prompts of Qwen4 no longer fill the graphics memory that other programs use
- [#29369](https://github.com/unslothai/unsloth/pull/29369) Studio: toasts match the composer's shadow and background
- [#29368](https://github.com/unslothai/unsloth/pull/29368) Studio Desktop: a popup to open or find the file you just saved
- [#29423](https://github.com/unslothai/unsloth/pull/29423) Issue forms: shorter, and remove the Windows antivirus one
- [#29212](https://github.com/unslothai/unsloth/pull/29212) Studio: Trim shows the clip that it cuts
- [#29380](https://github.com/unslothai/unsloth/pull/29380) Studio on Linux: Qwen4 UD-Q4_K_XL gets 131,072 tokens of context on 8 GB RTX 40 and RTX 50 cards, four times as many
- [#29322](https://github.com/unslothai/unsloth/pull/29322) studio: Qwen3.8-Flash-Next on RTX 40 cards with 24 GB: prompts 1.25x to 1.6x, writing 1.04x to 1.12x, more free video memory
- [#29370](https://github.com/unslothai/unsloth/pull/29370) Studio Video: LTX-2.5 on a card without bf16 is offered first in a build that its load accepts
- [#29410](https://github.com/unslothai/unsloth/pull/29410) Tests: two Qwen4 launch tests expect the launches of #29367 and #29374
- [#29399](https://github.com/unslothai/unsloth/pull/29399) Studio on Windows: Inkling 2 reads and writes faster beside other open chats on an RTX 5090
- [#29404](https://github.com/unslothai/unsloth/pull/29404) DeepSeek-V4.1: an INT8 export loads with the right experts on older Transformers
- [#29403](https://github.com/unslothai/unsloth/pull/29403) Tests: the gallery picture test needs the installed diffusers, and runs where it is installed
- [#29393](https://github.com/unslothai/unsloth/pull/29393) Studio: NemoChonk on 24 GB cards keeps enough memory free with one chat or a context set by hand, and one chat gets a long context
- [#29407](https://github.com/unslothai/unsloth/pull/29407) Studio: four chats of Gemma-4-26B at once write 1.10x as fast on 16 GB RTX 50 cards
- [#29365](https://github.com/unslothai/unsloth/pull/29365) Studio: Qwen4 with the MTP drafter writes 1.03x as fast on RTX 40 cards
- [#29186](https://github.com/unslothai/unsloth/pull/29186) SFTTrainer: a run with max_steps prepares only the rows it reads
- [#29359](https://github.com/unslothai/unsloth/pull/29359) Studio chat: "animate this picture" makes a clip that starts on the picture
- [#29406](https://github.com/unslothai/unsloth/pull/29406) Tests: the stored launch of Qwen4 on a Linux PC with 16 GB of RAM is the new one
- [#29397](https://github.com/unslothai/unsloth/pull/29397) Studio: a little more free memory no longer means fewer chats at once
- [#29383](https://github.com/unslothai/unsloth/pull/29383) INT8 LoRA training: faster forward product at every size on the RTX 5090, and three repaired card tests
- [#29385](https://github.com/unslothai/unsloth/pull/29385) offload_layers: a longer step that runs out of memory now runs again with the copied layers back in RAM
- [#29377](https://github.com/unslothai/unsloth/pull/29377) Studio on Linux: Qwen4 UD-Q4_K_XL reads the first long prompts of a chat faster on an RTX 3090
- [#29395](https://github.com/unslothai/unsloth/pull/29395) Studio: Inkling 2 Mini writes 1.08x as fast on 12 GB NVIDIA cards under Windows
- [#29398](https://github.com/unslothai/unsloth/pull/29398) Studio: a Whisper export keeps the language and task of the run
- [#29305](https://github.com/unslothai/unsloth/pull/29305) Pipeline parallel: DPO and KTO on short rows run about 20% faster with CUDA graphs
- [#29375](https://github.com/unslothai/unsloth/pull/29375) Studio Video: a LoRA made for another LTX size is refused before the download, and the loaded model stays
- [#29396](https://github.com/unslothai/unsloth/pull/29396) Studio: faster writing for NemoChonk and Muse on an RTX Spark
- [#29394](https://github.com/unslothai/unsloth/pull/29394) Studio: Gemma 4 26B keeps four chats at once on a card where only the picture encoder was in the way
- [#29391](https://github.com/unslothai/unsloth/pull/29391) Studio on Linux with Radeon: Inkling 2 writes up to 1.25x as fast after long prompts, with every UD quant and also without a drafter
- [#29367](https://github.com/unslothai/unsloth/pull/29367) Studio on Linux: Qwen4 on a PC with 16 GB of RAM reads prompts over 2x as fast on 16 GB RTX 40 cards
- [#29392](https://github.com/unslothai/unsloth/pull/29392) Studio Chat and Images: a model that this PC cannot run is refused under that title, not as a failed check
- [#29374](https://github.com/unslothai/unsloth/pull/29374) Studio: Qwen4 reads prompts faster on Windows with a 24 GB RTX 40 card
- [#29387](https://github.com/unslothai/unsloth/pull/29387) Tests: the FLUX.3 cast test passes on processors without AVX-512, and a page test removes its folders
- [#29388](https://github.com/unslothai/unsloth/pull/29388) Studio: speech and dictation use the graphics card, not the chip inside the processor
- [#29389](https://github.com/unslothai/unsloth/pull/29389) DeepSeek-V4.1: an FP8 export loads with the right experts on older Transformers
- [#29373](https://github.com/unslothai/unsloth/pull/29373) Studio: long Gemma 4 E2B and E4B prompts are up to 7.6 times faster on Radeon under Windows (Vulkan)
- [#29378](https://github.com/unslothai/unsloth/pull/29378) Studio: Inkling 2 Mini keeps its speed after a very long chat on 16 GB NVIDIA cards
- [#29379](https://github.com/unslothai/unsloth/pull/29379) Studio: the token preview shows earlier answers inside a prompt as not trained
- [#29360](https://github.com/unslothai/unsloth/pull/29360) Studio: Qwen4 with pictures, whole on an NVIDIA card, leaves room for other programs
- [#29386](https://github.com/unslothai/unsloth/pull/29386) Studio: Load in Run settings keeps the other loaded models (#22358)
- [#29340](https://github.com/unslothai/unsloth/pull/29340) Studio: FastWan clips without PyTorch no longer offer a Motion shift that does nothing
- [#29362](https://github.com/unslothai/unsloth/pull/29362) Mixture-of-experts models train over three and four cards: pipeline stages, and context parallel on four
- [#29344](https://github.com/unslothai/unsloth/pull/29344) Studio on Macs: up to 262,144 tokens of context for all chats where the memory is there
- [#29382](https://github.com/unslothai/unsloth/pull/29382) Studio: Qwen4 writes new text about 5% faster on a Radeon AI PRO R9700
- [#29331](https://github.com/unslothai/unsloth/pull/29331) Studio: Wan clips on the native engine use UniPC, the sampler the makers ship
- [#29330](https://github.com/unslothai/unsloth/pull/29330) Studio: a picture or clip is refused at once when its folder's drive is away
- [#29372](https://github.com/unslothai/unsloth/pull/29372) Streamed vision datasets keep their pictures under length buckets too, and three new tests run in CI
- [#29328](https://github.com/unslothai/unsloth/pull/29328) Studio Images: after an install the idle pass also prepares the decode
- [#29300](https://github.com/unslothai/unsloth/pull/29300) Training on GTX 16 cards is 3.6 to 4.1 times faster
- [#29350](https://github.com/unslothai/unsloth/pull/29350) Stopping a training frees its GPU memory also inside a compiled layer and with the plain Trainer
- [#29269](https://github.com/unslothai/unsloth/pull/29269) The default Llama 3.2 3B notebook no longer runs out of memory on a fast 12 GB GPU
- [#29363](https://github.com/unslothai/unsloth/pull/29363) offload_layers: a larger batch that fails no longer slows the rest of the run
- [#29252](https://github.com/unslothai/unsloth/pull/29252) Studio: Auto drops its own drafter when it would leave only a short context
- [#29352](https://github.com/unslothai/unsloth/pull/29352) Studio: starting a process after a video conversion no longer hangs with PyAV 19.2, and the release with a broken MP3 encoder is skipped
- [#29364](https://github.com/unslothai/unsloth/pull/29364) INT4 quantization aware training: torchao 0.14 to 0.17 no longer round the frozen weights at every step
- [#29371](https://github.com/unslothai/unsloth/pull/29371) Tests: the MLX drafting test no longer depends on the speed of the Mac runner
- [#29337](https://github.com/unslothai/unsloth/pull/29337) Studio: pictures inside the chats of a dataset reach a vision model
- [#29253](https://github.com/unslothai/unsloth/pull/29253) Studio: "Don't reserve system RAM for the model" keeps the expert cache on the graphics card
- [#29353](https://github.com/unslothai/unsloth/pull/29353) Sentence models: a saved 16-bit adapter with new tokens trains on under PEFT 0.18 to 0.20 and keeps its exact values
- [#29314](https://github.com/unslothai/unsloth/pull/29314) Gemma 4 26B in 4-bit trains with tp=2: layers that cannot be cut evenly stay whole
- [#29346](https://github.com/unslothai/unsloth/pull/29346) Studio: chats that mix text and lists of parts can be trained
- [#29338](https://github.com/unslothai/unsloth/pull/29338) Studio on Linux: Qwen4 UD-Q4_K_XL on an RTX 4090 starts long prompts at full speed again
- [#29357](https://github.com/unslothai/unsloth/pull/29357) Studio: a model that this PC cannot run is refused under that title, not as a failed check
- [#29298](https://github.com/unslothai/unsloth/pull/29298) Studio Images: a LoRA trained with dropout draws the same picture for the same seed, as its training preview did
- [#29292](https://github.com/unslothai/unsloth/pull/29292) A refused trainer leaves the model and the DPO / KTO reference as they were
- [#29355](https://github.com/unslothai/unsloth/pull/29355) Studio on Macs: a very long NemoChonk context counts the scores of its indexer
- [#29323](https://github.com/unslothai/unsloth/pull/29323) Studio: Qwen4 writes 1.17x as fast on a 16 GB RTX 40 card behind a slow PCIe link
- [#29313](https://github.com/unslothai/unsloth/pull/29313) SFTTrainer warns when a vision model trains on picture chats without the pictures
- [#29283](https://github.com/unslothai/unsloth/pull/29283) Studio on Windows: pictures on the CUDA engine leave room for what other programs hold on the NVIDIA card
- [#29343](https://github.com/unslothai/unsloth/pull/29343) Studio: move the sd.cpp pin to the December 31 build (Wan2.2 5B clips on Radeon are no longer too bright)
- [#29339](https://github.com/unslothai/unsloth/pull/29339) Studio tests: tests that need unsloth_zoo skip in Backend CI and run where it is installed
- [#29356](https://github.com/unslothai/unsloth/pull/29356) Studio on a Ryzen AI PC with Windows: Eject gives about 12 GB more memory back, and video clips in a row no longer get slower
- [#29348](https://github.com/unslothai/unsloth/pull/29348) Studio GRPO: the number reward reads 2^(1/6) by its value, not as 1/6
- [#29284](https://github.com/unslothai/unsloth/pull/29284) Studio Video: MiniMax-H3 is offered first in the build that runs on this PC, not in a 53 GB download that it then refuses
- [#29327](https://github.com/unslothai/unsloth/pull/29327) Studio: the download window and the room checks count files that another model already has
- [#29223](https://github.com/unslothai/unsloth/pull/29223) Studio: Gemma-4-26B writes 2.2x to 2.9x as fast on 8, 10 and 12 GB cards in ranges of free memory where it had neither drafter nor expert cache
- [#29285](https://github.com/unslothai/unsloth/pull/29285) Studio Video: Wan 2.2 5B on a card with 6 GB is refused before its download, not after it
- [#29315](https://github.com/unslothai/unsloth/pull/29315) Exports and loads after a second full save into the same folder use the new weights, and sentence models write their encoder once
- [#29126](https://github.com/unslothai/unsloth/pull/29126) Mixture-of-experts models: full finetuning over two graphics cards, and compiled Qwen4 DPO in 4-bit
- [#29249](https://github.com/unslothai/unsloth/pull/29249) Studio: NemoChonk-Nano-95B (UD-IQ2_XXS) on 16 GB NVIDIA cards writes 1.2x to 1.5x faster with two chats, and one chat gets 291,072 instead of 37,120 tokens
- [#29275](https://github.com/unslothai/unsloth/pull/29275) Studio Video: a Wan LoRA made for another model size is refused before the download, and the loaded model stays
- [#29111](https://github.com/unslothai/unsloth/pull/29111) Studio: an open but idle Unsloth asks and wakes less, and a double click on update buttons acts once
- [#29307](https://github.com/unslothai/unsloth/pull/29307) GRPO on a vision model trains when TRL loads the processor itself

#### 🐛 New Issues
- [#29610](https://github.com/unslothai/unsloth/issues/29610) [Feature] Play a Sound when Agent has finished and awaits next command `feature request` 💬1
- [#29536](https://github.com/unslothai/unsloth/issues/29536) [Feature] (Minor UI feature) Live Colour Preview in Chat `feature request`
- [#29532](https://github.com/unslothai/unsloth/issues/29532) [Feature] Liking some of the newer updates, but lost some functionality in the audio generation screen `feature request`
- [#29619](https://github.com/unslothai/unsloth/issues/29619) MiniMax-H3 GGUF: every generation fails at the final step — sd-server resets the connection (WinError 10054) while downloading the finished video, right after decode completes 💬1
- [#29611](https://github.com/unslothai/unsloth/issues/29611) [Bug] A row longer than max_seq_length trains on a wrong gradient or crashes with transformers.Trainer or a custom loop 💬1
- [#29587](https://github.com/unslothai/unsloth/issues/29587) [Studio Bug] False "HTTP error from vllm: " (502) raised inside finally block after "vllm stream complete" during response.aclose() 💬1
- [#29595](https://github.com/unslothai/unsloth/issues/29595) [Feature] `feature request` 💬1
- [#29454](https://github.com/unslothai/unsloth/issues/29454) [Bug] Vulkan backend rejects MUL_MAT in TTS codec decode graphs (length-dependent), no CPU fallback `bug` 💬1
- [#29529](https://github.com/unslothai/unsloth/issues/29529) [Feature] Add Home Assistant MCP `feature request`
- [#29491](https://github.com/unslothai/unsloth/issues/29491) [Bug] Generate button in images does nothing with a touch screen `bug` 💬1
- [#29512](https://github.com/unslothai/unsloth/issues/29512) [Bug] Exported `Chats as training data` Omits tool calls and reasoning rows from the data entirely `bug` 💬1
- [#29351](https://github.com/unslothai/unsloth/issues/29351) [Bug] 26B-A4B is treated as a 4B model, so MCP server instructions over ~1,200 characters are silently dropped `bug` 💬1
- [#29449](https://github.com/unslothai/unsloth/issues/29449) [Bug] [Studio / Settings -> System] Mixed AMD + NVIDIA Vulkan systems show only the 8 GiB CUDA card in `Live monitor` VRAM and `GPU devices` instead of 32 GiB across both GPUs `bug` 💬1
- [#29468](https://github.com/unslothai/unsloth/issues/29468) [Feature] Settings | System multi-GPU: monitor a **useful** GPU `feature request`
- [#29466](https://github.com/unslothai/unsloth/issues/29466) [Feature] Live Monitor for multi-GPU desktops: monitor GPU(s) that are *actually* hosting models `feature request`
- [#29424](https://github.com/unslothai/unsloth/issues/29424) Persist the right panel state and improve the two-panel layout `feature request` 💬1
- [#29650](https://github.com/unslothai/unsloth/issues/29650) [Bug] unsloth train silently drops settings when YAML or JSON config keys repeat
- [#29594](https://github.com/unslothai/unsloth/issues/29594) Reuse existing Engram tables and allow removal of unused tables for Qwen4-35B-A3B `feature request`
- [#29605](https://github.com/unslothai/unsloth/issues/29605) [Bug] Automatic memory fitting fails prematurely on Windows ROCm with DIO (b13729) `bug`
- [#29632](https://github.com/unslothai/unsloth/issues/29632) [Bug] Studio compaction can report a successful edit_file as refused and a declined edit as executed
- [#29606](https://github.com/unslothai/unsloth/issues/29606) [Bug] FastSentenceTransformer full finetuning in bfloat16 loses most weight updates
- [#29550](https://github.com/unslothai/unsloth/issues/29550) [Bug] Intermittent visual flashes across the app `bug`
- [#29582](https://github.com/unslothai/unsloth/issues/29582) [Bug] Unsloth Desktop on Windows: WSL2 folders (\\wsl$\…) are refused as project working folders with "Network paths are not supported for native intake"
- [#29580](https://github.com/unslothai/unsloth/issues/29580) [Bug] "The Translation. Lack of Persian in image training." `bug`
- [#29576](https://github.com/unslothai/unsloth/issues/29576) [Bug] Chat jitters up and down during agent runs, even with "Scroll while generating" set to Manual `bug`
- [#29547](https://github.com/unslothai/unsloth/issues/29547) [Bug] Overlapping text in the Changes and Activity panels `bug`
- [#29548](https://github.com/unslothai/unsloth/issues/29548) [Bug] Auto-scroll stops following new content in long chats `bug`
- [#29451](https://github.com/unslothai/unsloth/issues/29451) [Bug] [Studio / Monitor] Non-CUDA Linux GPUs miss PCIe link gen/width in `gpu_sensors.linux_card()` and `/monitor` overrides the PCIe badge with `"GGUF"` `bug`
- [#29381](https://github.com/unslothai/unsloth/issues/29381) [Feature] Add Thinking Machines Tinker to Unsloth Studio for remote fine-tuning and serving

#### 🔒 Closed Issues
- [#23585](https://github.com/unslothai/unsloth/issues/23585) [Bug] qwen4-35b slow decode speed in b13171 version of llama.cpp fork
- [#28774](https://github.com/unslothai/unsloth/issues/28774) [Bug] Severe speed regression after installing update 30/12/2025. (RTX3060)
- [#25930](https://github.com/unslothai/unsloth/issues/25930) [Feature] FermionResearch/Neutrino-2 Unsloth Quantizations Availability
- [#25647](https://github.com/unslothai/unsloth/issues/25647) Studio 0.1.941 forces mmap on oversized model (Windows iGPU), decode drops from ~22 to ~3 tok/s; explicit --load-mode none is overridden
- [#27950](https://github.com/unslothai/unsloth/issues/27950) [Bug] Windows + AMD: Qwen4-35B-A3B reads long prompts at ~200 tok/s by default (~1,450 tok/s with a higher --fit-target)
- [#27442](https://github.com/unslothai/unsloth/issues/27442) [Bug] "Use as persona" creates duplicate persona entries and fails to update default persona
- [#26536](https://github.com/unslothai/unsloth/issues/26536) [Bug] Desktop LAN access: TCP connects succeed on LAN IP but all HTTP requests get "Empty reply from server" (backend started with -H 127.0.0.1)
- [#20558](https://github.com/unslothai/unsloth/issues/20558) Embedding API: Cannot use custom dimensions for Qwen/Qwen3-Embedding-0.6B-GGUF
- [#26520](https://github.com/unslothai/unsloth/issues/26520) [Bug] Project sources: infinite retry loop on oversized files causes multi-GB logs, 150s API delays, "Wait until documents are indexed" hang, and RAG search timeouts

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,289 · **Open issues:** 449 · **Last push:** <1h ago

On January 2, 2027, there were no new releases for AIBrix, but two significant pull requests were merged, enhancing functionality and fixing bugs. The team added support for SGLang Diffusion queue metrics and autoscaling in PR #4170 and resolved an issue in PR #4166 that allowed the system to skip terminating and finished pods while collecting autoscaling metrics. Additionally, a new feature request (#4161) seeks to add the ability to suspend and resume the PodAutoscaler, while issue #4165 raises concerns about potential race conditions in the gateway's radix tree, which could lead to routing errors and crashes. Overall, the day was routine with a focus on improving scalability and reliability.

#### ✅ Merged PRs
- [#4170](https://github.com/vllm-project/aibrix/pull/4170) [Feat] Support SGLang Diffusion queue metrics and autoscaling
- [#4166](https://github.com/vllm-project/aibrix/pull/4166) [Bug] Skip terminating and finished pods when collecting autoscaling metrics

#### 🐛 New Issues
- [#4161](https://github.com/vllm-project/aibrix/issues/4161) [Feature] Support suspending and resuming PodAutoscaler `kind/feature` `area/orchestration` 💬4
- [#4165](https://github.com/vllm-project/aibrix/issues/4165) [Bug][Gateway] Preble radix tree node races during splits and eviction can skew routing and crash the gateway `kind/bug` `area/gateway` `triage/accepted` `bug` 💬2
- [#4169](https://github.com/vllm-project/aibrix/issues/4169) [Feature] Support native SGLang Diffusion queue metrics in PodAutoscaler `kind/feature` `area/orchestration` 💬1

#### 🔒 Closed Issues
- [#4111](https://github.com/vllm-project/aibrix/issues/4111) [Bug] KPA/APA collect metrics from terminating pods, so a rolling update scales the workload up
- [#4147](https://github.com/vllm-project/aibrix/issues/4147) [RFC]: In-flight prefix affinity when the KV-sync index is full
- [#4169](https://github.com/vllm-project/aibrix/issues/4169) [Feature] Support native SGLang Diffusion queue metrics in PodAutoscaler

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 7,105 · **Open issues:** 894 · **Last push:** 1h ago

On January 2, 2027, the Semantic Router saw no new releases, but several important pull requests were merged. Noteworthy fixes included addressing bugs related to the Milvus vector store scoring by cosine (#10940), handling standalone root requests (#5300), and ensuring that sessions account for shared holds accurately (#10904). A new feature was introduced with the addition of `extraContainers` in the Helm chart to enhance deployment flexibility (#4299). Among new issues, #11036 stands out, highlighting a bug where tool selection exceeds the 8 KiB limit when joining parallel results, prompting potential impact on system performance. Overall, the focus remains on refining stability and functionality within the platform.

#### ✅ Merged PRs
- [#10940](https://github.com/vllm-project/semantic-router/pull/10940) [Bug] Score Milvus vector store matches by cosine
- [#5300](https://github.com/vllm-project/semantic-router/pull/5300) [Bug] Handle standalone root requests before model routing
- [#10904](https://github.com/vllm-project/semantic-router/pull/10904) [Bug] Charge a turn that settles after its shared hold lapsed
- [#10769](https://github.com/vllm-project/semantic-router/pull/10769) [Bug] Accept the thought signature of a Gemini text answer
- [#9833](https://github.com/vllm-project/semantic-router/pull/9833) [Bug] Do not take a web search with tool_choice none for a search call
- [#4299](https://github.com/vllm-project/semantic-router/pull/4299) [Feature] Add extraContainers to the semantic-router Helm chart

#### 🐛 New Issues
- [#11036](https://github.com/vllm-project/semantic-router/issues/11036) [Bug] Tool selection exceeds its 8 KiB limit when joining parallel results `bug` `accepted` `wg/mom-routing` 💬2
- [#11043](https://github.com/vllm-project/semantic-router/issues/11043) [Bug] System One auto resumes a collection after the served model alias changes `bug` `needs-acceptance` `wg/evaluation-quality` 💬1
- [#11090](https://github.com/vllm-project/semantic-router/issues/11090) [Bug] Operator drops session_token_budget from the default recipe, and its unit tests fail on main `needs-acceptance` `wg/enterprise-environment`
- [#11038](https://github.com/vllm-project/semantic-router/issues/11038) [Feature] Let clients ask the provider why a prompt missed the cache `enhancement` `needs-acceptance` `wg/data-plane-networking`
- [#11067](https://github.com/vllm-project/semantic-router/issues/11067) [Bug] DuckDuckGo fallback parser still cuts snippets at the first bold term `needs-acceptance` `wg/developer-experience-ecosystem`
- [#11061](https://github.com/vllm-project/semantic-router/issues/11061) [Bug] Dashboard reuses Replay data across authentication changes `bug` `needs-acceptance` `wg/enterprise-environment`
- [#11057](https://github.com/vllm-project/semantic-router/issues/11057) [Bug] Vector store search answers "data": null when nothing matches `needs-acceptance` `wg/data-plane-networking`
- [#11052](https://github.com/vllm-project/semantic-router/issues/11052) [Bug] Dashboard Home fallback traffic stays stale after the first load `bug` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#11048](https://github.com/vllm-project/semantic-router/issues/11048) [Bug] Reordering files in a sed edit changes the planned handoff decision `needs-acceptance` `wg/agentic-context`
- [#11046](https://github.com/vllm-project/semantic-router/issues/11046) [Bug] Running pip through Python triggers a planned handoff before any check `needs-acceptance` `wg/agentic-context`
- [#11045](https://github.com/vllm-project/semantic-router/issues/11045) [Feature] Check System One input modalities in the Dashboard signal editor `enhancement` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#11044](https://github.com/vllm-project/semantic-router/issues/11044) [Bug] Numeric Chat Noul answers leak into System One calibration metrics `bug` `needs-acceptance` `wg/evaluation-quality`
- [#11042](https://github.com/vllm-project/semantic-router/issues/11042) [Bug] Recipes Kubernetes connect command points Codex at localhost instead of the cluster `bug` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#11041](https://github.com/vllm-project/semantic-router/issues/11041) [Bug] Recipes install command starts a local Router before the selected deployment `bug` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#11040](https://github.com/vllm-project/semantic-router/issues/11040) [Bug] Recipes Engine skips the required config step for Kubernetes `bug` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#11039](https://github.com/vllm-project/semantic-router/issues/11039) [Docs] Include MOBIUS in the model selection guide and System One support matrix `needs-acceptance` `wg/router-models-inference-runtime` `documentation`
- [#11035](https://github.com/vllm-project/semantic-router/issues/11035) [Bug] Router Memory deduplicates UTC+8 and UTC-8 as the same fact `bug` `needs-acceptance` `wg/agentic-context`
- [#11021](https://github.com/vllm-project/semantic-router/issues/11021) [Bug] Failed edits count toward a planned handoff even when no files changed `bug` `needs-acceptance` `wg/agentic-context`
- [#11025](https://github.com/vllm-project/semantic-router/issues/11025) [Feature] Add ShadowCache counterfactual KV-aware eviction policy for InMemoryCache `enhancement` `needs-acceptance` `wg/data-plane-networking`
- [#11030](https://github.com/vllm-project/semantic-router/issues/11030) [Bug] Caching a session memo miss can return an empty hit or hide a reply `bug` `needs-acceptance` `wg/agentic-context`
- [#11034](https://github.com/vllm-project/semantic-router/issues/11034) [Bug] Preserve streaming reasoning-count monotonicity across totals-only updates `bug` `needs-acceptance` `wg/data-plane-networking`

#### 🔒 Closed Issues
- [#3794](https://github.com/vllm-project/semantic-router/issues/3794) [Feature] add support for additional containers to semantic-router deployment
- [#5299](https://github.com/vllm-project/semantic-router/issues/5299) [Bug] Standalone root requests return misleading upstream errors
- [#5452](https://github.com/vllm-project/semantic-router/issues/5452) [Bug] Milvus vector search uses inner product for similarity threshold filtering
- [#10421](https://github.com/vllm-project/semantic-router/issues/10421) [Bug] Context compression takes seconds to minutes on one large tool output
- [#9656](https://github.com/vllm-project/semantic-router/issues/9656) [Bug] on_refusal misses refusals from fallback candidates and refusals streamed in words
- [#10203](https://github.com/vllm-project/semantic-router/issues/10203) [Bug] A turn that settles late is missing from the shared session budget
- [#10323](https://github.com/vllm-project/semantic-router/issues/10323) [Bug] A Gemini 3 chat stops after a text answer because the Router refuses extra_content on the message
- [#10849](https://github.com/vllm-project/semantic-router/issues/10849) [Feature] Model runtime: exact fused kernels on Radeon 8060S (gfx1151)
- [#10100](https://github.com/vllm-project/semantic-router/issues/10100) [Bug] An image placed in front of a System One state is not read where its placeholder is used again
- [#9830](https://github.com/vllm-project/semantic-router/issues/9830) [Bug] A web search request with tool_choice none is handled as a search
- [#10813](https://github.com/vllm-project/semantic-router/issues/10813) [Bug] DSL ROUTING block clears RECIPE strategy when strategy is omitted
- [#10915](https://github.com/vllm-project/semantic-router/issues/10915) [Bug] Config API and sr-dsl --base rewrite an unquoted measured_at date as a timestamp the Router refuses
- [#10189](https://github.com/vllm-project/semantic-router/issues/10189) [Bug] Report waiting jobs consistently in the model runtime queue depth metric
- [#9970](https://github.com/vllm-project/semantic-router/issues/9970) [Bug] MOBIUS-1 misreads long inputs on CUDA: sliding-window attention is aligned at the wrong end
- [#8525](https://github.com/vllm-project/semantic-router/issues/8525) [Feature] Record the vela3_d3 family on CUDA
- [#8524](https://github.com/vllm-project/semantic-router/issues/8524) [Feature] Record vela3-fast-vision parity on CUDA
- [#9318](https://github.com/vllm-project/semantic-router/issues/9318) [Feature] Read only the last token's hidden state on the llama.cpp engine
- [#9322](https://github.com/vllm-project/semantic-router/issues/9322) [Feature] Load the d3-nano readout from GGUF output weights
- [#9138](https://github.com/vllm-project/semantic-router/issues/9138) [Feature] Add Public AI as a built-in provider (Swiss AI Apertus)

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*