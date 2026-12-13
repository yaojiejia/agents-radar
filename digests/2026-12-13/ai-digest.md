# 📡 AI Ecosystem Digest — 2026-12-13

> Generated 2026-12-13 09:54 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 159,118 | 22 | 12 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 138,164 | 17 | 2 | 18 | 3 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,930 | 0 | 0 | 1 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,562 | 2 | 1 | 0 | 1 |
| [OpenCode](https://github.com/anomalyco/opencode) | 232,722 | 28 | 18 | 12 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,338 | 27 | 24 | 6 | 0 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,088 | 366 | 187 | 277 | 1 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 271,322 | 21 | 3 | 2 | 3 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,766 | 42 | 43 | 23 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,782 | 34 | 14 | 40 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 139,059 | 31 | 29 | 24 | 0 |
| [Ollama](https://github.com/ollama/ollama) | 190,041 | 15 | 0 | 1 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,019 | 13 | 22 | 71 | 4 |
| [Unsloth](https://github.com/unslothai/unsloth) | 83,749 | 15 | 3 | 149 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,249 | 3 | 3 | 9 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,699 | 16 | 18 | 9 | 0 |

---

## ✨ Highlights

- **LiteLLM** released version [v1.113.4](https://github.com/BerriAI/litellm/releases/tag/v1.113.4) and several previous versions, enhancing stability and features.
- **OpenAI Codex** merged several significant PRs including [#67646](https://github.com/openai/codex/pull/67646), enabling better cloud task management in the TUI editor.
- **Ollama** merged PR [#20340](https://github.com/ollama/ollama/pull/20340), introducing Qwen MoE routed-expert Metal kernels for improved performance.
- **Hermes Agent** has a new issue [#168875](https://github.com/NousResearch/hermes-agent/issues/168875) regarding session management that has attracted 7 comments, indicating active community engagement.
- **Qwen Code's** issue [#20195](https://github.com/QwenLM/qwen-code/issues/20195) about managed-agent session deletion is also receiving attention with 5 comments, highlighting potential bugs in session management.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 159,118 · **Open issues:** 12,375 · **Last push:** <1h ago

December 13, 2026, was a routine day for Claude Code, with no new releases or merged pull requests reported. However, several new issues were raised, highlighting user concerns and feature requests. Notably, issue #116719 proposes cost-aware tool result processing and error recovery, which could enhance functionality for managing resources. Additionally, users expressed frustration with browser access in issue #116794 and reported a bug in the desktop app regarding a quality drop after an update, noted in issue #116671. Other feature requests include the ability to upload local files in Safari for macOS and support for custom fonts in Claude Desktop.

#### 🐛 New Issues
- [#116719](https://github.com/anthropics/claude-code/issues/116719) [FEATURE] Cost-Aware Tool Result Processing and Error Recovery in Claude Code and Cowork `enhancement` `area:cost` `area:core` 💬4
- [#116642](https://github.com/anthropics/claude-code/issues/116642) I'm on Max and run automated Claude Code work. My limits now run out much soone… `enhancement` `area:cost` `area:desktop` 💬1
- [#116651](https://github.com/anthropics/claude-code/issues/116651) Feedback: Claude Code Projects (coordinator + threads beta) `enhancement` `platform:macos` `area:agents` 💬1
- [#116794](https://github.com/anthropics/claude-code/issues/116794) Browser access rarely works! So frustrating `bug` `needs-info` 💬1
- [#116671](https://github.com/anthropics/claude-code/issues/116671) [BUG] Desktop app: sharp quality drop after bundled Claude Code updated 2.1.341 → 2.1.345, same model and effort `bug` `platform:macos` `area:model` `regression` 💬1
- [#116801](https://github.com/anthropics/claude-code/issues/116801) [GitHub integration] `bug` `platform:web` `github-integration`
- [#116800](https://github.com/anthropics/claude-code/issues/116800) Opus 5.5 ignores loaded CLAUDE.md verification rules and silently works around failures during multi-step tasks `bug` `area:model` `model` `area:desktop`
- [#116799](https://github.com/anthropics/claude-code/issues/116799) [GitHub integration] MOON `question` `github-integration`
- [#116798](https://github.com/anthropics/claude-code/issues/116798) [FEATURE] macOS: let Claude upload a user-approved local file into a web page when the browser is Safari `enhancement` `platform:macos` `area:tools`
- [#116796](https://github.com/anthropics/claude-code/issues/116796) Title: Allow custom / installed fonts in Claude Desktop (especially for Devanag… `enhancement` `platform:windows` `area:desktop`
- [#116797](https://github.com/anthropics/claude-code/issues/116797) [FEATURE] `enhancement`
- [#116795](https://github.com/anthropics/claude-code/issues/116795) [BUG] 자동 압축 뒤 language 설정(korean)을 벗어나 답이 영어로 바뀜 `bug` `platform:macos` `area:model` `area:desktop`
- [#116793](https://github.com/anthropics/claude-code/issues/116793) [FEATURE] [Desktop, macOS] "Allow once" button disappears on hover which is fiddly to approve from notification pop up - let it stay on until clicked `enhancement` `platform:macos` `area:desktop`
- [#116792](https://github.com/anthropics/claude-code/issues/116792) Feature request: sections/subsections inside Projects `enhancement` `area:desktop`
- [#116791](https://github.com/anthropics/claude-code/issues/116791) Bug Report: Unclear Issue, No Details Provided `bug` `platform:windows` `platform:vscode`
- [#116790](https://github.com/anthropics/claude-code/issues/116790) 앱 안내문(「hasn't heard from you」 등)이 언어 설정을 무시하고 영어라 답이 영어로 바뀜 — 끄거나 언어를 정할 공식 설정 요청 `enhancement` `platform:macos` `area:hooks` `area:desktop`
- [#116789](https://github.com/anthropics/claude-code/issues/116789) [GitHub integration] `bug` `needs-info` `github-integration`
- [#116788](https://github.com/anthropics/claude-code/issues/116788) chrome extension doens't work here `bug` `needs-info` `area:chrome`
- [#116787](https://github.com/anthropics/claude-code/issues/116787) プロジェクトにいれると、プロジェクト内の個別のチャットやスレッドが表示されず、わざわざクロードにチャット一覧を開いてといわないといけないのが面倒 `enhancement`
- [#116786](https://github.com/anthropics/claude-code/issues/116786) arabic language style, content, context, professionality, storytelling and qual… `enhancement` `area:model`
- [#116785](https://github.com/anthropics/claude-code/issues/116785) [Desktop, Windows] Permission mode dropdown replaced by a "Plan ✕" chip and a "Switch to Auto" toggle; picking a mode now needs Ctrl+Shift+M `bug` `platform:windows` `regression` `area:permissions`
- [#116784](https://github.com/anthropics/claude-code/issues/116784) Cloudflare error 1034 "Edge IP Restricted" on api.anthropic.com from one host (Italy, FCO PoP) `bug` `platform:linux` `platform:vscode` `area:networking`

#### 🔒 Closed Issues
- [#107275](https://github.com/anthropics/claude-code/issues/107275) Assistant refused to find and message Facebook friends and became unhelpful
- [#115733](https://github.com/anthropics/claude-code/issues/115733) [BUG] HTTP 403 when downloading Claude and Claude Code over VPN
- [#115819](https://github.com/anthropics/claude-code/issues/115819) [Bug] Responds in English despite repeated requests for Spanish
- [#115849](https://github.com/anthropics/claude-code/issues/115849) [FEATURE] Configure multiple model providers in one session (subscription + self-hosted endpoint)
- [#115915](https://github.com/anthropics/claude-code/issues/115915) Feature request: let users customize fonts and colors in the desktop app sideba…
- [#115926](https://github.com/anthropics/claude-code/issues/115926) Hello Claude Support Team,
- [#115934](https://github.com/anthropics/claude-code/issues/115934) [BUG] Built-in Bash checks stop read-only commands: two dollar signs before a bracket, and sed on a saved tool result
- [#115967](https://github.com/anthropics/claude-code/issues/115967) [Bug] Obsidium Incorrectly Flagged as Malicious
- [#115986](https://github.com/anthropics/claude-code/issues/115986) [BUG] False Positive Account Suspension & Appeal Loop - Need Human Review
- [#115990](https://github.com/anthropics/claude-code/issues/115990) [Feature Request] Option to hide mascot logo and model name for privacy
- [#116049](https://github.com/anthropics/claude-code/issues/116049) [Bug] Incorrectly Triggers [reasoning_extraction]
- [#116798](https://github.com/anthropics/claude-code/issues/116798) [FEATURE] macOS: let Claude upload a user-approved local file into a web page when the browser is Safari

### OpenAI Codex (`openai/codex`)

**Stars:** 138,164 · **Open issues:** 30,607 · **Last push:** <1h ago

On December 13, 2026, OpenAI Codex released the new version rust-v0.177.4, along with two alpha versions, rust-v0.178.0-alpha.5 and rust-v0.178.0-alpha.4. Key updates included features in the TUI editor such as support for commands like `/mcp login` and improvements for visible Cloud threads and bidirectional text rendering. Merged pull requests addressed various user interface enhancements, including improved alignment during emoji redraws and better navigation with Vim motions. However, a significant concern was raised in new issues regarding severe account-specific response delays across multiple PCs, which may affect user experience and operational efficiency.

#### 🚀 New Releases
- [rust-v0.177.4](https://github.com/openai/codex/releases/tag/rust-v0.177.4) 0.177.4
- [rust-v0.178.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5) 0.178.0-alpha.5
- [rust-v0.178.0-alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.4) 0.178.0-alpha.4

#### ✅ Merged PRs
- [#67646](https://github.com/openai/codex/pull/67646) Open Cloud tasks in the TUI editor while they connect
- [#67641](https://github.com/openai/codex/pull/67641) Add server name completion for `/mcp login` in the TUI
- [#67635](https://github.com/openai/codex/pull/67635) Preload visible Cloud threads in the TUI agents overview
- [#67630](https://github.com/openai/codex/pull/67630) Keep TUI sidebar titles and resize guides aligned across emoji redraws
- [#67628](https://github.com/openai/codex/pull/67628) Tighten automatic approval criteria for TUI changes
- [#67617](https://github.com/openai/codex/pull/67617) Support Vim motions for Command Center navigation in the TUI
- [#67597](https://github.com/openai/codex/pull/67597) Fix bidirectional text rendering in TUI Markdown headings
- [#67596](https://github.com/openai/codex/pull/67596) Keep wheel scrolling working when TUI mouse capture is disabled
- [#67583](https://github.com/openai/codex/pull/67583) Reuse the thread's initial Git snapshot in the rollout header
- [#67550](https://github.com/openai/codex/pull/67550) Overlap the Linux reduced-motion lookup with TUI startup
- [#67540](https://github.com/openai/codex/pull/67540) Retry interrupted model refreshes during initial TUI thread setup
- [#67523](https://github.com/openai/codex/pull/67523) Append piped stdin to explicit prompts in `exec resume` and `exec fork`
- [#67519](https://github.com/openai/codex/pull/67519) Preserve saved permissions and verify overrides in `codex fork`
- [#67512](https://github.com/openai/codex/pull/67512) Preserve parent permissions and workspace roots in TUI session forks
- [#67511](https://github.com/openai/codex/pull/67511) Preserve saved workspace roots when resuming threads in the TUI
- [#67508](https://github.com/openai/codex/pull/67508) Preserve saved permissions when switching threads in the TUI
- [#67507](https://github.com/openai/codex/pull/67507) Keep TUI permissions scoped to the active thread
- [#67501](https://github.com/openai/codex/pull/67501) Stop inheriting the source turn’s access program for composer predictions

#### 🐛 New Issues
- [#67538](https://github.com/openai/codex/issues/67538) [macOS][CLI 0.177.3] Managed app-server daemon gets stuck indefinitely in draining state during long-running turns (and daemon_updates = false is ignored) `bug` `CLI` `config` `app-server` 💬5
- [#67570](https://github.com/openai/codex/issues/67570) Banked full reset disappeared before its displayed expiration `bug` `rate-limits` 💬3
- [#67632](https://github.com/openai/codex/issues/67632) [Windows CLI] Git Bash hangs and OpenConsole memory grows after /exit in Windows Terminal since 0.175.0 `bug` `windows-os` `TUI` `CLI` 💬3
- [#67626](https://github.com/openai/codex/issues/67626) Severe account-specific Codex response delays across multiple PCs (GPT-6.1 Sol / GPT-6.2 Sol) `bug` `app` `connectivity` `performance` 💬3
- [#67650](https://github.com/openai/codex/issues/67650) Repeated cybersecurity false positives during ordinary Codex application development `bug` `windows-os` `extension` `safety-check` 💬2
- [#67651](https://github.com/openai/codex/issues/67651) [Windows][ChatGPT Work] New local Work chats require manual approval for every SSH escalation; Approve for me selector missing `bug` `windows-os` `sandbox` `app` 💬2
- [#67559](https://github.com/openai/codex/issues/67559) Cost-Aware Tool Result Processing and Error Recovery in Codex `enhancement` `custom-model` `tool-calls` 💬2
- [#67644](https://github.com/openai/codex/issues/67644) [Windows][Plus] GPT-6.3 Astra Medium: 100% of 5-hour quota and 19% of weekly quota lost within 5 minutes after session reconnection `bug` `windows-os` `rate-limits` `app` 💬1
- [#67642](https://github.com/openai/codex/issues/67642) Cross-Session Agent Coordination `enhancement` `app` `subagent` `session` 💬1
- [#67653](https://github.com/openai/codex/issues/67653) [ChatGPT Projects] ChatGPT should know its own UI constraints and validate them programmatically `enhancement` `model-behavior`
- [#67652](https://github.com/openai/codex/issues/67652) [iOS] Inconsistent audio attachment validation: file picker rejects M4A, clipboard paste leads to Codex connection error `bug` `iOS` `connectivity` `session`
- [#67649](https://github.com/openai/codex/issues/67649) [Windows][GPT-6.3 Astra Persistent] Long-running Goal hit a usage limit before delivery, without a final handoff `bug` `windows-os` `rate-limits` `app`
- [#67648](https://github.com/openai/codex/issues/67648) Codex added an unrequested restriction to AGENTS.md and refused to remove it `bug` `model-behavior` `CLI`
- [#67647](https://github.com/openai/codex/issues/67647) False positive security filter `bug` `CLI` `safety-check`
- [#67645](https://github.com/openai/codex/issues/67645) [Windows] In-app browser getAXState/getScreenshot on loaded pages take ~30–40s and hit the 30s CUA timeout; persists after clearing all browser caches (26.1209.41427) `bug` `windows-os` `app` `browser`
- [#67643](https://github.com/openai/codex/issues/67643) Linux Desktop: Sandbox initialization fails with read-only project folders — Per-directory access permissions needed `bug` `sandbox` `app`
- [#67640](https://github.com/openai/codex/issues/67640) Typo/Misleading tip for edit past turns `bug` `TUI` `CLI`

#### 🔒 Closed Issues
- [#22466](https://github.com/openai/codex/issues/22466) Plugins unavailable with ChatGPT login and custom model provider using env_key
- [#66366](https://github.com/openai/codex/issues/66366) Tab submits a partial MCP server name in the Codex TUI

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,930 · **Open issues:** 848 · **Last push:** 4h ago

On December 13, 2026, Gemini CLI released version v0.75.0-nightly.20261213.g2ecf9dce4, which includes updates detailed in its full changelog. A notable fix was merged, addressing the alignment of shell comment and line-continuation parsing to better conform with bash word boundaries in pull request #30748. There were no new issues reported in the last 24 hours, indicating a stable day for the project after the recent updates.

#### 🚀 New Releases
- [v0.75.0-nightly.20261213.g2ecf9dce4](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-nightly.20261213.g2ecf9dce4) Release v0.75.0-nightly.20261213.g2ecf9dce4

#### ✅ Merged PRs
- [#30748](https://github.com/google-gemini/gemini-cli/pull/30748) fix(core): align shell comment and line-continuation parsing with bash word boundaries

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,562 · **Open issues:** 2,223 · **Last push:** 4h ago

On December 13, 2026, GitHub Copilot CLI released version 1.0.126-3, which introduces the new GPT-6.3 Astra model for accounts with access and allows users to customize reasoning summaries using the `reasoningSummary` setting. Additionally, programmatic tool calls now feature syntax-highlighted JavaScript and improved summaries in permission prompts. There were no merged pull requests today, but two new issues were reported, including issue #5754, where the Assisted Permissions judge sends an unsupported minimal reasoning effort to a custom model, and issue #5753, concerning repeated prompts for SDK host approval.

#### 🚀 New Releases
- [v1.0.126-3](https://github.com/github/copilot-cli/releases/tag/v1.0.126-3) 1.0.126-3

#### 🐛 New Issues
- [#5754](https://github.com/github/copilot-cli/issues/5754) Assisted Permissions judge sends unsupported minimal reasoning effort to a custom model `area:permissions` `area:models`
- [#5753](https://github.com/github/copilot-cli/issues/5753) Computer Use asks again and again for SDK hosts; let users approve a host once `area:permissions` `area:non-interactive`

#### 🔒 Closed Issues
- [#5744](https://github.com/github/copilot-cli/issues/5744) Managed policy refresh fails with no policy configured and leaves queued turns paused

### OpenCode (`anomalyco/opencode`)

**Stars:** 232,722 · **Open issues:** 4,406 · **Last push:** <1h ago

On December 13, 2026, there were no new releases for OpenCode, but the repository saw several significant merged pull requests. Key updates included a refactor of the CLI by renaming the `opencode-ui` crate to `opencode-tui-ui` and enhancements to code mode, which now preserves ArrayBuffers across extension calls and allows for disabling wait functionality. Notable fixes were made to clarify remote output read failures and ensure that the auto-selection of Go models is based on usable features rather than just the newest option. Among new issues, #70550 reported a critical problem where accessing password-protected remote servers exhausts the Chromium loader limit, highlighting a potentially impactful area needing attention.

#### ✅ Merged PRs
- [#70443](https://github.com/anomalyco/opencode/pull/70443) chore: update nix node_modules hashes
- [#70556](https://github.com/anomalyco/opencode/pull/70556) refactor(cli-rs): rename opencode-ui crate to opencode-tui-ui
- [#70541](https://github.com/anomalyco/opencode/pull/70541) chore(app): revert the Desktop Go onboarding work
- [#70511](https://github.com/anomalyco/opencode/pull/70511) feat(codemode): preserve ArrayBuffers across extension calls
- [#70520](https://github.com/anomalyco/opencode/pull/70520) fix(ai): default Responses image detail
- [#70430](https://github.com/anomalyco/opencode/pull/70430) fix(core): clarify remote output read failures
- [#70528](https://github.com/anomalyco/opencode/pull/70528) chore: add @Hona as .github code owner
- [#70525](https://github.com/anomalyco/opencode/pull/70525) fix(core): make the wait tool opt-in
- [#70524](https://github.com/anomalyco/opencode/pull/70524) fix(app): auto-select a Go model the workspace region allows
- [#70517](https://github.com/anomalyco/opencode/pull/70517) fix(core): wake wait for user steers instead of queued prompts
- [#70518](https://github.com/anomalyco/opencode/pull/70518) feat(core): allow disabling wait in Code Mode
- [#70519](https://github.com/anomalyco/opencode/pull/70519) chore(app): revert the Go twin balance label

#### 🐛 New Issues
- [#70550](https://github.com/anomalyco/opencode/issues/70550) desktop: unreachable password-protected remote server exhausts Chromium loader limit (ClientError: Transport: Failed to fetch) `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬6
- [#70552](https://github.com/anomalyco/opencode/issues/70552) Model Picker following other clients is NOT a "feature" `type/feature` `area/tui` `version/v2` `platform/windows` 💬5
- [#70545](https://github.com/anomalyco/opencode/issues/70545) feat(tui/desktop): Models & routing side panel with cost-tier profiles `pending close` `triaging` `type/feature` `area/tui` 💬4
- [#70506](https://github.com/anomalyco/opencode/issues/70506) Diff viewer shows incorrect git diff, wrong line counts, and displays new code on the "before" side `type/bug` `area/core` `version/v2` `platform/windows` 💬4
- [#70504](https://github.com/anomalyco/opencode/issues/70504) error message `pending close` `triaging` `type/bug` `area/providers` 💬4
- [#70527](https://github.com/anomalyco/opencode/issues/70527) Bun.file arrayBuffer returns Uint8Array in Code Mode `status/repro-simulated` 💬3
- [#70531](https://github.com/anomalyco/opencode/issues/70531) nvidia: GLM models ignore catalog reasoning efforts — hardcoded none/thinking toggle variants `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬3
- [#70569](https://github.com/anomalyco/opencode/issues/70569) OpenCode 2.x silently skips the legacy global config.json on upgrade `reproduced` `type/bug` `area/core` `version/v2` 💬2
- [#70495](https://github.com/anomalyco/opencode/issues/70495) desktop: switching session tabs can freeze the renderer for seconds `type/bug` `area/desktop` `version/v2` `platform/windows` 💬2
- [#70546](https://github.com/anomalyco/opencode/issues/70546) Continuous polling loop on ~/.claude/ide ignoring OPENCODE_DISABLE_CLAUDE_CODE=1 `type/feature` `area/tui` `version/v2` `platform/windows` 💬2
- [#70537](https://github.com/anomalyco/opencode/issues/70537) Go auto-select picks the newest Go model instead of a featured, usable one `type/bug` `status/repro-plausible` `area/tui` `area/desktop` 💬2
- [#70489](https://github.com/anomalyco/opencode/issues/70489) Legacy type:"api" or undecodable credential row breaks /api/model, /api/provider, and plugin reloads `triaging` `type/bug` `area/auth` `version/v2` 💬2
- [#70477](https://github.com/anomalyco/opencode/issues/70477) Custom MiniMax provider runs crash: undefined is not an object (A.text.length) `triaging` `type/bug` `area/providers` `version/v2` 💬2
- [#70573](https://github.com/anomalyco/opencode/issues/70573) [FEATURE]: Add actions to open or inspect files in the "Changed files" list `type/feature` `area/desktop` `version/v2` 💬1
- [#70572](https://github.com/anomalyco/opencode/issues/70572) desktop(rune): trackpad scrolling intermittently runs at 40-60 fps on a 120 Hz display `type/bug` `area/desktop` `platform/macos` 💬1
- [#70571](https://github.com/anomalyco/opencode/issues/70571) Comment connecter? `type/support` 💬1
- [#70565](https://github.com/anomalyco/opencode/issues/70565) [FEATURE]: desktop: shortcut to attach the frontmost app's window to the prompt (like ChatGPT's Appshots) `type/feature` `area/desktop` `version/v2` 💬1
- [#70563](https://github.com/anomalyco/opencode/issues/70563) [FEATURE]: desktop/mobile: user-defined session folders (Telegram-style chat organization) `type/feature` `area/sessions-storage` `version/v2` 💬1
- [#70562](https://github.com/anomalyco/opencode/issues/70562) [FEATURE]: Setting to make /fork fork the full session without the picker `type/feature` `area/tui` `version/v2` 💬1
- [#70561](https://github.com/anomalyco/opencode/issues/70561) MCP tool args: JSON boolean serialized as Python-style string "True" — schema rejects (Expected boolean) `triaging` `type/bug` `area/mcp` `version/v2` 💬1
- [#70560](https://github.com/anomalyco/opencode/issues/70560) Reset notice date in UI stays out of sync after changing system clock `triaging` `type/bug` `platform/windows` 💬1
- [#70555](https://github.com/anomalyco/opencode/issues/70555) [FEATURE]: Add a project from the customized Sessions sidebar `type/feature` `area/desktop` `version/v2` 💬1
- [#70547](https://github.com/anomalyco/opencode/issues/70547) [FEATURE]: wait and retry before failing a long session on a connection limit `type/feature` `area/providers` `inference/go` `version/v2` 💬1
- [#70540](https://github.com/anomalyco/opencode/issues/70540) Pause the Desktop Go onboarding work 💬1
- [#70542](https://github.com/anomalyco/opencode/issues/70542) Desktop: re-adding the same SSH server loses pins and hides older Recent and Archived sessions `type/bug` `status/repro-plausible` `area/desktop` `version/v2` 💬1
- [#70534](https://github.com/anomalyco/opencode/issues/70534) Output-file worker error lacks a usable recovery path `status/repro-plausible` 💬1
- [#70530](https://github.com/anomalyco/opencode/issues/70530) A message sent in the first seconds after start runs on the built-in default model, not the saved model (and --prompt always does) `type/bug` `area/tui` `inference/go` `inference/free-tier` 💬1
- [#70426](https://github.com/anomalyco/opencode/issues/70426) Remote shell output read failure says command was not sent `status/repro-plausible` 💬1

#### 🔒 Closed Issues
- [#54985](https://github.com/anomalyco/opencode/issues/54985) web: DOCX preview renders Chinese characters as squares
- [#59404](https://github.com/anomalyco/opencode/issues/59404) Responses image parts omit detail, 400 on strict upstreams
- [#70545](https://github.com/anomalyco/opencode/issues/70545) feat(tui/desktop): Models & routing side panel with cost-tier profiles
- [#70000](https://github.com/anomalyco/opencode/issues/70000) ⚠ Retry due · attempt * · ECONNRESET: The socket connection was closed unexpectedly. For more information, pass `verbose: true` in the second argument to fetch()
- [#70504](https://github.com/anomalyco/opencode/issues/70504) error message
- [#70527](https://github.com/anomalyco/opencode/issues/70527) Bun.file arrayBuffer returns Uint8Array in Code Mode
- [#70495](https://github.com/anomalyco/opencode/issues/70495) desktop: switching session tabs can freeze the renderer for seconds
- [#70537](https://github.com/anomalyco/opencode/issues/70537) Go auto-select picks the newest Go model instead of a featured, usable one
- [#70489](https://github.com/anomalyco/opencode/issues/70489) Legacy type:"api" or undecodable credential row breaks /api/model, /api/provider, and plugin reloads
- [#70477](https://github.com/anomalyco/opencode/issues/70477) Custom MiniMax provider runs crash: undefined is not an object (A.text.length)
- [#70572](https://github.com/anomalyco/opencode/issues/70572) desktop(rune): trackpad scrolling intermittently runs at 40-60 fps on a 120 Hz display
- [#70571](https://github.com/anomalyco/opencode/issues/70571) Comment connecter?
- [#70563](https://github.com/anomalyco/opencode/issues/70563) [FEATURE]: desktop/mobile: user-defined session folders (Telegram-style chat organization)
- [#68211](https://github.com/anomalyco/opencode/issues/68211) [FEATURE]: acp: model labels truncate the model name — use compact provider names and add metadata descriptions
- [#70562](https://github.com/anomalyco/opencode/issues/70562) [FEATURE]: Setting to make /fork fork the full session without the picker
- [#70540](https://github.com/anomalyco/opencode/issues/70540) Pause the Desktop Go onboarding work
- [#70530](https://github.com/anomalyco/opencode/issues/70530) A message sent in the first seconds after start runs on the built-in default model, not the saved model (and --prompt always does)
- [#70426](https://github.com/anomalyco/opencode/issues/70426) Remote shell output read failure says command was not sent

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,338 · **Open issues:** 2,674 · **Last push:** <1h ago

On December 13, 2026, there were no new releases for Qwen Code; however, several significant features and fixes were merged into the codebase. Notable additions include the implementation of a sidebar reorder transition and session sorting by creation time in the web shell with PR #20141, as well as enhanced efficiency tracking through execution timelines as per PR #20132. Additionally, PR #20242 fixed an issue that retained web fetch download paths through compaction and resume. A noteworthy new issue surfaced regarding the managed agent, where sessions remain in a DELETING state after the provisioning timeout (issue #20195), attracting particular attention due to its potential impact on user experience. Overall, the day reflects routine maintenance punctuated by meaningful improvements in functionality and performance tracking.

#### ✅ Merged PRs
- [#20141](https://github.com/QwenLM/qwen-code/pull/20141) feat(web-shell): add sidebar reorder transition and creation-time session sorting
- [#20132](https://github.com/QwenLM/qwen-code/pull/20132) feat(web-shell): show efficiency trends, turn history and execution timeline in Usage & Time
- [#20242](https://github.com/QwenLM/qwen-code/pull/20242) fix(core): retain web fetch download paths through compaction and resume
- [#20291](https://github.com/QwenLM/qwen-code/pull/20291) docs(web-shell): clarify the Managed trajectory pending failure code arm
- [#20147](https://github.com/QwenLM/qwen-code/pull/20147) perf(core): add persistent multiplexed Rust session-scan worker (#19608)
- [#20144](https://github.com/QwenLM/qwen-code/pull/20144) feat(serve): discover sub-session tools on demand and wait by task ID

#### 🐛 New Issues
- [#20195](https://github.com/QwenLM/qwen-code/issues/20195) bug(managed-agent): Session stays DELETING after external Worker provisioning times out during delete `priority/P2` `type/bug` `managed-agent-server` 💬5
- [#20307](https://github.com/QwenLM/qwen-code/issues/20307) Main CI failed: E2E Tests — cli/qwen-serve-session-scan-worker.test.ts > … > reuses one worker across a concurrent burst and matches a wo… `status/needs-triage` `type/bug` 💬4
- [#20215](https://github.com/QwenLM/qwen-code/issues/20215) proposal(managed-agent): trim the fixed SQL cost of the Java ↔ Hosted Harness channel `priority/P2` `type/feature-request` `category/performance` `area: managed` 💬4
- [#20244](https://github.com/QwenLM/qwen-code/issues/20244) Main CI failed: Qwen Code CI — scripts/tests/hosted-process-ci.test.js > … > runs the packaged suite on relevant PRs without credentials or … `status/needs-triage` `type/bug` 💬4
- [#20301](https://github.com/QwenLM/qwen-code/issues/20301) deflake: packages/core/src/services/session-search-scanner.done-exit.test.ts › keeps done hits complete when the helper hangs on exit, and still arms cooldown on repeat hangs `priority/P3` `type/bug` `scope/testing` `scope/ci-cd` 💬3
- [#20256](https://github.com/QwenLM/qwen-code/issues/20256) Main CI failed: Build unit-test tree — acp-bridge references undefined sessionStatsCache after #20218 `priority/P0` `type/bug` `scope/session-management` `scope/ci-cd` 💬3
- [#20148](https://github.com/QwenLM/qwen-code/issues/20148) deflake: packages/web-shell/client/e2e/generated-ui.retention.spec.ts › handles retained App and Worker lifetime after load returns 404 @smoke `priority/P2` `type/bug` `scope/testing` `status/ready-for-agent` 💬3
- [#20297](https://github.com/QwenLM/qwen-code/issues/20297) feat(serve): allow per-session opt-out of automatic memory reads and writes `priority/P2` `type/feature-request` `category/core` `scope/session-management` 💬2
- [#20163](https://github.com/QwenLM/qwen-code/issues/20163) Async hook output can reach the first model request after /clear `priority/P2` `type/bug` `category/core` `roadmap/hooks-events` 💬2
- [#20188](https://github.com/QwenLM/qwen-code/issues/20188) Main CI failed: Managed Agent gate — LinkedPackagePreparationTraceTest.harnessPoolConnectorAppliesTracerEvenWhenConfiguredAfterUsePackagePreparati… `status/needs-triage` `type/bug` 💬2
- [#20265](https://github.com/QwenLM/qwen-code/issues/20265) bug(core): notebook_edit silently rounds large integers in untouched cells `priority/P2` `type/bug` `category/core` `scope/file-operations` 💬2
- [#20229](https://github.com/QwenLM/qwen-code/issues/20229) proposal(core): cut per-chunk main-thread CPU in the model-stream chain `priority/P2` `type/feature-request` `category/performance` `scope/latency` 💬2
- [#20258](https://github.com/QwenLM/qwen-code/issues/20258) test(managed-agent): pin the unpinned tool-details branches from #20231 and wire Web Shell cards `priority/P3` `type/enhancement` `scope/web-shell` `area: managed` 💬2
- [#20251](https://github.com/QwenLM/qwen-code/issues/20251) deflake: packages/cli/src/serve/hosted-harness-telemetry.test.ts › Hosted Harness internal trace propagation › wraps extension-command approval waits in tool.blocked_on_user for allow and park without orphan tool spans `priority/P3` `scope/testing` `duplicate` `status/ready-for-agent` 💬2
- [#20228](https://github.com/QwenLM/qwen-code/issues/20228) web-shell: unify the remaining autofix watch vocabulary with the Watch and fix start action `priority/P3` `category/ui` `type/enhancement` `scope/web-shell` 💬2
- [#20173](https://github.com/QwenLM/qwen-code/issues/20173) Background hook output enters session recaps and automatic memory extraction `priority/P2` `type/bug` `category/core` `roadmap/hooks-events` 💬2
- [#20172](https://github.com/QwenLM/qwen-code/issues/20172) Headless runs skip StopFailure when a model request fails `priority/P2` `status/needs-triage` `type/bug` `category/cli` 💬2
- [#20190](https://github.com/QwenLM/qwen-code/issues/20190) fix(managed-agent): InnoDB gap-lock deadlock on concurrent placement-free admitSession inserts into ma_runtime_session `priority/P2` `type/bug` `managed-agent-server` 💬2
- [#20273](https://github.com/QwenLM/qwen-code/issues/20273) Main CI failed: Managed Agent gate — ManagedAgentAcpP2bIntegrationTest.shellExecutesAsynchronouslyOnBoundSessionOverHttpAndWebSocketAndMapsTimeout… `status/needs-triage` `type/bug` 💬1
- [#20279](https://github.com/QwenLM/qwen-code/issues/20279) Main CI failed: E2E Tests — cli/qwen-serve-session-scheduled-tasks.test.ts > … > requires a genuine bound-session prompt for manual runs,… `status/needs-triage` `type/bug` 💬1
- [#20259](https://github.com/QwenLM/qwen-code/issues/20259) Main CI failed: Qwen Code CI — src/serve/hosted-harness-session.action-parking-observability.test.ts > … > restores ordinary idleSuspendMs w… `status/needs-triage` `type/bug` 💬1
- [#20216](https://github.com/QwenLM/qwen-code/issues/20216) Main CI failed: Qwen Code CI — src/services/session-search-scanner.done-exit.test.ts > keeps done hits complete when the helper hangs on exi… `status/needs-triage` `type/bug` 💬1
- [#20248](https://github.com/QwenLM/qwen-code/issues/20248) Release Failed for v0.29.10-nightly.20261212.14a53644 on 2026-12-12 `type/bug` `status/ready-for-agent` `autofix/skip` 💬1
- [#20243](https://github.com/QwenLM/qwen-code/issues/20243) Release Failed for v0.29.11 on 2026-12-12 `type/bug` `status/ready-for-agent` `autofix/skip` 💬1
- [#20213](https://github.com/QwenLM/qwen-code/issues/20213) Main CI failed: Managed Agent gate — HostedProcessCrashIT.harnessIngestResumesPublicSseAfterAdmittingJavaDiesAndAckIsLostOnMySql(boolean)[1] `status/needs-triage` `type/bug` 💬1
- [#20247](https://github.com/QwenLM/qwen-code/issues/20247) Main CI failed: SDK Java — EventTransportBrokerGate.thePostCommitPathDoesNotRegress `status/needs-triage` `type/bug`
- [#20238](https://github.com/QwenLM/qwen-code/issues/20238) Main CI failed: Managed Agent gate — AliyunToolPublicationReadRetryTest.exhaustedOrPermanentErrorsPreserveSdkDiagnostics(int, String, int)[4] `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#14796](https://github.com/QwenLM/qwen-code/issues/14796) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-12)
- [#15712](https://github.com/QwenLM/qwen-code/issues/15712) Main CI failed: E2E Tests — interactive/tui-foreground-shell.test.ts > keeps PTY bytes and composer drafts with their actual input owner
- [#17734](https://github.com/QwenLM/qwen-code/issues/17734) Main CI failed: Managed Agent loop verification — no test identified (latest: 2026-12-13)
- [#14957](https://github.com/QwenLM/qwen-code/issues/14957) Main CI failed: E2E Tests — no test identified (latest: 2026-12-13)
- [#14866](https://github.com/QwenLM/qwen-code/issues/14866) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-13)
- [#19662](https://github.com/QwenLM/qwen-code/issues/19662) Main CI failed: E2E Tests — cli/qwen-serve-session-scheduled-tasks.test.ts > … > does not let the cron task cancel route cancel a durable…
- [#19909](https://github.com/QwenLM/qwen-code/issues/19909) deflake: packages/web-shell/client/e2e/web-shell.files.spec.ts › @smoke browses files with Pierre, previews Markdown and source, and restores the workspace tab
- [#18927](https://github.com/QwenLM/qwen-code/issues/18927) managed-agent: warm shared external Workspaces with DEVELOPER_CAPABILITY_DIGEST when external workspace execution is configured
- [#18873](https://github.com/QwenLM/qwen-code/issues/18873) fix(managed-agent): allow retiring shared external workspace to acknowledge persisted tools from already-deleted sessions
- [#20244](https://github.com/QwenLM/qwen-code/issues/20244) Main CI failed: Qwen Code CI — scripts/tests/hosted-process-ci.test.js > … > runs the packaged suite on relevant PRs without credentials or …
- [#18043](https://github.com/QwenLM/qwen-code/issues/18043) fix(core): protect web_fetch binary-only spill from microcompaction clearing (F5 / R2-1 deferred from #17875)
- [#19462](https://github.com/QwenLM/qwen-code/issues/19462) bug(serve): worktree session creation returns HTTP 500 with no diagnostic trace in any log
- [#20256](https://github.com/QwenLM/qwen-code/issues/20256) Main CI failed: Build unit-test tree — acp-bridge references undefined sessionStatsCache after #20218
- [#20148](https://github.com/QwenLM/qwen-code/issues/20148) deflake: packages/web-shell/client/e2e/generated-ui.retention.spec.ts › handles retained App and Worker lifetime after load returns 404 @smoke
- [#19608](https://github.com/QwenLM/qwen-code/issues/19608) perf(core,serve): modularize the native session scanner and support a persistent daemon worker
- [#20163](https://github.com/QwenLM/qwen-code/issues/20163) Async hook output can reach the first model request after /clear
- [#20173](https://github.com/QwenLM/qwen-code/issues/20173) Background hook output enters session recaps and automatic memory extraction
- [#20172](https://github.com/QwenLM/qwen-code/issues/20172) Headless runs skip StopFailure when a model request fails
- [#20190](https://github.com/QwenLM/qwen-code/issues/20190) fix(managed-agent): InnoDB gap-lock deadlock on concurrent placement-free admitSession inserts into ma_runtime_session
- [#20279](https://github.com/QwenLM/qwen-code/issues/20279) Main CI failed: E2E Tests — cli/qwen-serve-session-scheduled-tasks.test.ts > … > requires a genuine bound-session prompt for manual runs,…
- [#20259](https://github.com/QwenLM/qwen-code/issues/20259) Main CI failed: Qwen Code CI — src/serve/hosted-harness-session.action-parking-observability.test.ts > … > restores ordinary idleSuspendMs w…
- [#20045](https://github.com/QwenLM/qwen-code/issues/20045) feat(managed-agent): complete Hosted tool and model diagnostic data
- [#20216](https://github.com/QwenLM/qwen-code/issues/20216) Main CI failed: Qwen Code CI — src/services/session-search-scanner.done-exit.test.ts > keeps done hits complete when the helper hangs on exi…
- [#20247](https://github.com/QwenLM/qwen-code/issues/20247) Main CI failed: SDK Java — EventTransportBrokerGate.thePostCommitPathDoesNotRegress

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing: avoid shell=True in with_server.py
- [#1975](https://github.com/anthropics/skills/pull/1975) pptx: reject --cols below 1 in thumbnail.py

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 396,088 · **Open issues:** 10,745 · **Last push:** <1h ago

On December 13, 2026, OpenClaw released version 2026.12.12-beta.2, which includes key enhancements such as the integration of GPT-6.3 Astra with the bundled Codex runtime and the option for Persistent reasoning on compatible OpenClaw routes, streamlining context management and speed settings. The development team also merged several important pull requests, notably refactoring the SDK and auto-reply features to improve code clarity by removing outdated source comments and shared helpers. Among the newly reported issues, a significant bug (issue #219827) was noted where the OpenClaw path set could destroy a target document if the write operation fails, warranting immediate attention from developers.

#### 🚀 New Releases
- [v2026.12.12-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.12-beta.2) openclaw 2026.12.12-beta.2

#### ✅ Merged PRs
- [#220604](https://github.com/openclaw/openclaw/pull/220604) refactor(sdk): remove agent and harness SDK source comments
- [#220603](https://github.com/openclaw/openclaw/pull/220603) refactor(sdk): remove session SDK (2 of 2) source comments
- [#220606](https://github.com/openclaw/openclaw/pull/220606) refactor(sdk): remove approval, credentials, and policy SDK (2 of 2) source comments
- [#220605](https://github.com/openclaw/openclaw/pull/220605) refactor(sdk): remove approval, credentials, and policy SDK (1 of 2) source comments
- [#220645](https://github.com/openclaw/openclaw/pull/220645) style(export): remove session stylesheet comments
- [#220644](https://github.com/openclaw/openclaw/pull/220644) refactor(auto-reply): remove auto-reply shared helpers (2 of 2) source comments
- [#220643](https://github.com/openclaw/openclaw/pull/220643) refactor(auto-reply): remove auto-reply shared helpers (1 of 2) source comments
- [#220602](https://github.com/openclaw/openclaw/pull/220602) refactor(sdk): remove session SDK (1 of 2) source comments
- [#220601](https://github.com/openclaw/openclaw/pull/220601) refactor(sdk): remove provider runtime and catalog SDK (2 of 2) source comments
- [#220642](https://github.com/openclaw/openclaw/pull/220642) refactor(auto-reply): remove reply helpers and fixtures source comments
- [#220600](https://github.com/openclaw/openclaw/pull/220600) refactor(sdk): remove provider runtime and catalog SDK (1 of 2) source comments
- [#220641](https://github.com/openclaw/openclaw/pull/220641) refactor(auto-reply): remove reply models, prompts, and state source comments
- [#220599](https://github.com/openclaw/openclaw/pull/220599) refactor(sdk): remove provider auth and setup SDK source comments
- [#220598](https://github.com/openclaw/openclaw/pull/220598) refactor(sdk): remove channel SDK source comments
- [#220640](https://github.com/openclaw/openclaw/pull/220640) refactor(auto-reply): remove reply routing and source handling (2 of 2) source comments
- [#220638](https://github.com/openclaw/openclaw/pull/220638) refactor(auto-reply): remove reply routing and source handling (1 of 2) source comments
- [#220637](https://github.com/openclaw/openclaw/pull/220637) refactor(auto-reply): remove reply queue and follow-ups (2 of 2) source comments
- [#220636](https://github.com/openclaw/openclaw/pull/220636) refactor(auto-reply): remove reply queue and follow-ups (1 of 2) source comments
- [#220635](https://github.com/openclaw/openclaw/pull/220635) refactor(auto-reply): remove reply session lifecycle and event handling (2 of 2) source comments
- [#220634](https://github.com/openclaw/openclaw/pull/220634) refactor(auto-reply): remove reply session lifecycle and event handling (1 of 2) source comments
- [#220632](https://github.com/openclaw/openclaw/pull/220632) refactor(auto-reply): remove reply rendering and delivery (2 of 2) source comments
- [#220631](https://github.com/openclaw/openclaw/pull/220631) refactor(auto-reply): remove reply rendering and delivery (1 of 2) source comments
- [#220630](https://github.com/openclaw/openclaw/pull/220630) refactor(auto-reply): remove reply preparation (2 of 2) source comments
- [#220629](https://github.com/openclaw/openclaw/pull/220629) refactor(auto-reply): remove reply preparation (1 of 2) source comments
- [#220628](https://github.com/openclaw/openclaw/pull/220628) refactor(auto-reply): remove reply dispatch (2 of 2) source comments
- [#220627](https://github.com/openclaw/openclaw/pull/220627) refactor(auto-reply): remove reply dispatch (1 of 2) source comments
- [#220595](https://github.com/openclaw/openclaw/pull/220595) refactor(plugins): remove plugin helpers and fixtures (2 of 2) source comments
- [#220626](https://github.com/openclaw/openclaw/pull/220626) refactor(auto-reply): remove agent run lifecycle and reply integration (3 of 3) source comments
- [#220594](https://github.com/openclaw/openclaw/pull/220594) refactor(plugins): remove plugin helpers and fixtures (1 of 2) source comments
- [#220625](https://github.com/openclaw/openclaw/pull/220625) refactor(auto-reply): remove agent run lifecycle (2 of 3) source comments
- [#220623](https://github.com/openclaw/openclaw/pull/220623) refactor(auto-reply): remove agent run lifecycle (1 of 3) source comments
- [#220593](https://github.com/openclaw/openclaw/pull/220593) refactor(plugins): remove plugin contract coverage source comments
- [#220622](https://github.com/openclaw/openclaw/pull/220622) refactor(auto-reply): remove reply command handlers (2 of 2) source comments
- [#220592](https://github.com/openclaw/openclaw/pull/220592) refactor(plugins): remove plugin configuration and management (2 of 2) source comments
- [#220621](https://github.com/openclaw/openclaw/pull/220621) refactor(auto-reply): remove reply command handlers (1 of 2) source comments
- [#220590](https://github.com/openclaw/openclaw/pull/220590) refactor(plugins): remove plugin configuration and management (1 of 2) source comments
- [#220620](https://github.com/openclaw/openclaw/pull/220620) refactor(auto-reply): remove configuration and model commands source comments
- [#220588](https://github.com/openclaw/openclaw/pull/220588) refactor(plugins): remove plugin memory and embedding source comments
- [#220619](https://github.com/openclaw/openclaw/pull/220619) refactor(auto-reply): remove session and agent commands source comments
- [#220618](https://github.com/openclaw/openclaw/pull/220618) refactor(auto-reply): remove session export handlers and scripts source comments
- [#220587](https://github.com/openclaw/openclaw/pull/220587) refactor(plugins): remove plugin tools and HTTP (2 of 2) source comments
- [#220586](https://github.com/openclaw/openclaw/pull/220586) refactor(plugins): remove plugin tools and HTTP (1 of 2) source comments
- [#220617](https://github.com/openclaw/openclaw/pull/220617) refactor(auto-reply): remove reply directives and command parsing source comments
- [#220585](https://github.com/openclaw/openclaw/pull/220585) refactor(plugins): remove plugin service and Gateway bindings (3 of 3) source comments
- [#220584](https://github.com/openclaw/openclaw/pull/220584) refactor(plugins): remove plugin service and Gateway bindings (2 of 3) source comments
- [#220583](https://github.com/openclaw/openclaw/pull/220583) refactor(plugins): remove plugin service and Gateway bindings (1 of 3) source comments
- [#220582](https://github.com/openclaw/openclaw/pull/220582) refactor(plugins): remove plugin hooks and lifecycle events (2 of 2) source comments
- [#220581](https://github.com/openclaw/openclaw/pull/220581) refactor(plugins): remove plugin hooks and lifecycle events (1 of 2) source comments
- [#220580](https://github.com/openclaw/openclaw/pull/220580) refactor(plugins): remove plugin boundaries and fixtures source comments
- [#220579](https://github.com/openclaw/openclaw/pull/220579) refactor(plugins): remove plugin API types and entrypoints (2 of 2) source comments
- [#220577](https://github.com/openclaw/openclaw/pull/220577) refactor(plugins): remove plugin API types and entrypoints (1 of 2) source comments
- [#220575](https://github.com/openclaw/openclaw/pull/220575) refactor(plugins): remove plugin runtime services (2 of 2) source comments
- [#220573](https://github.com/openclaw/openclaw/pull/220573) refactor(plugins): remove plugin runtime services (1 of 2) source comments
- [#220615](https://github.com/openclaw/openclaw/pull/220615) refactor(sdk): remove SDK shared helpers (2 of 2) source comments
- [#220569](https://github.com/openclaw/openclaw/pull/220569) refactor(plugins): remove plugin runtime, scope, and lifecycle source comments
- [#220614](https://github.com/openclaw/openclaw/pull/220614) refactor(sdk): remove SDK shared helpers (1 of 2) source comments
- [#220613](https://github.com/openclaw/openclaw/pull/220613) refactor(sdk): remove SDK test helpers (2 of 2) source comments
- [#220568](https://github.com/openclaw/openclaw/pull/220568) refactor(plugins): remove plugin metadata and module loading (2 of 2) source comments
- [#220567](https://github.com/openclaw/openclaw/pull/220567) refactor(plugins): remove plugin metadata and module loading (1 of 2) source comments
- [#220612](https://github.com/openclaw/openclaw/pull/220612) refactor(sdk): remove SDK test helpers (1 of 2) source comments
- [#220566](https://github.com/openclaw/openclaw/pull/220566) refactor(plugins): remove plugin generation and instances source comments
- [#220611](https://github.com/openclaw/openclaw/pull/220611) refactor(sdk): remove command, Gateway, and tool SDK (2 of 2) source comments
- [#220562](https://github.com/openclaw/openclaw/pull/220562) refactor(plugins): remove provider runtime and policy (1 of 2) source comments
- [#220565](https://github.com/openclaw/openclaw/pull/220565) refactor(plugins): remove plugin source and provenance source comments
- [#220564](https://github.com/openclaw/openclaw/pull/220564) refactor(plugins): remove provider runtime and policy (2 of 2) source comments
- [#220610](https://github.com/openclaw/openclaw/pull/220610) refactor(sdk): remove command, Gateway, and tool SDK (1 of 2) source comments
- [#220561](https://github.com/openclaw/openclaw/pull/220561) refactor(plugins): remove provider catalog discovery and metadata source comments
- [#220609](https://github.com/openclaw/openclaw/pull/220609) refactor(sdk): remove runtime and plugin entry SDK source comments
- [#220560](https://github.com/openclaw/openclaw/pull/220560) refactor(plugins): remove provider authentication source comments
- [#220608](https://github.com/openclaw/openclaw/pull/220608) refactor(sdk): remove media and meeting SDK source comments
- [#220558](https://github.com/openclaw/openclaw/pull/220558) refactor(plugins): remove plugin updates and recovery (2 of 2) source comments
- [#220607](https://github.com/openclaw/openclaw/pull/220607) refactor(sdk): remove memory, persistence, and SQLite SDK source comments
- [#220556](https://github.com/openclaw/openclaw/pull/220556) refactor(plugins): remove plugin updates and recovery (1 of 2) source comments
- [#220555](https://github.com/openclaw/openclaw/pull/220555) refactor(plugins): remove installed plugin metadata source comments
- [#220554](https://github.com/openclaw/openclaw/pull/220554) refactor(plugins): remove plugin installation (2 of 2) source comments
- [#220553](https://github.com/openclaw/openclaw/pull/220553) refactor(plugins): remove plugin installation (1 of 2) source comments
- [#220552](https://github.com/openclaw/openclaw/pull/220552) refactor(plugins): remove bundled plugin discovery and contracts (2 of 2) source comments
- [#220551](https://github.com/openclaw/openclaw/pull/220551) refactor(plugins): remove bundled plugin discovery and contracts (1 of 2) source comments
- [#220549](https://github.com/openclaw/openclaw/pull/220549) refactor(plugins): remove plugin discovery and activation source comments
- [#220548](https://github.com/openclaw/openclaw/pull/220548) refactor(plugins): remove plugin registry source comments
- [#220547](https://github.com/openclaw/openclaw/pull/220547) refactor(plugins): remove plugin loader source comments
- [#220546](https://github.com/openclaw/openclaw/pull/220546) refactor(plugins): remove plugin manifest parsing and validation source comments
- [#220539](https://github.com/openclaw/openclaw/pull/220539) refactor(cli): remove CLI helpers and fixtures (3 of 3) source comments
- [#220535](https://github.com/openclaw/openclaw/pull/220535) refactor(cli): remove CLI helpers and fixtures (2 of 3) source comments
- [#220533](https://github.com/openclaw/openclaw/pull/220533) refactor(cli): remove CLI helpers and fixtures (1 of 3) source comments
- [#220532](https://github.com/openclaw/openclaw/pull/220532) refactor(cli): remove CLI help, logging, and command output (2 of 2) source comments
- [#220530](https://github.com/openclaw/openclaw/pull/220530) refactor(cli): remove update, cron, and state CLI (2 of 2) source comments
- [#220531](https://github.com/openclaw/openclaw/pull/220531) refactor(cli): remove CLI help, logging, and command output (1 of 2) source comments
- [#220529](https://github.com/openclaw/openclaw/pull/220529) refactor(cli): remove update, cron, and state CLI (1 of 2) source comments
- [#220527](https://github.com/openclaw/openclaw/pull/220527) refactor(cli): remove connections, devices, and messaging CLI (1 of 2) source comments
- [#220528](https://github.com/openclaw/openclaw/pull/220528) refactor(cli): remove connections, devices, and messaging CLI (2 of 2) source comments
- [#220526](https://github.com/openclaw/openclaw/pull/220526) refactor(cli): remove capability, exec, and process CLI (2 of 2) source comments
- [#220525](https://github.com/openclaw/openclaw/pull/220525) refactor(cli): remove capability, exec, and process CLI (1 of 2) source comments
- [#220523](https://github.com/openclaw/openclaw/pull/220523) refactor(cli): remove configuration and profiles CLI source comments
- [#220520](https://github.com/openclaw/openclaw/pull/220520) refactor(cli): remove plugin and skill CLI (2 of 2) source comments
- [#220518](https://github.com/openclaw/openclaw/pull/220518) refactor(cli): remove plugin and skill CLI (1 of 2) source comments
- [#220515](https://github.com/openclaw/openclaw/pull/220515) refactor(cli): remove CLI program and command registration (2 of 2) source comments
- [#220513](https://github.com/openclaw/openclaw/pull/220513) refactor(cli): remove CLI program and command registration (1 of 2) source comments
- [#220510](https://github.com/openclaw/openclaw/pull/220510) refactor(cli): remove daemon CLI (1 of 2) source comments
- [#220512](https://github.com/openclaw/openclaw/pull/220512) refactor(cli): remove daemon CLI (2 of 2) source comments
- [#220509](https://github.com/openclaw/openclaw/pull/220509) refactor(cli): remove Gateway CLI (2 of 2) source comments
- [#220508](https://github.com/openclaw/openclaw/pull/220508) refactor(cli): remove Gateway CLI (1 of 2) source comments
- [#220506](https://github.com/openclaw/openclaw/pull/220506) refactor(cli): remove legacy updater bridge (4 of 4) source comments
- [#220503](https://github.com/openclaw/openclaw/pull/220503) refactor(cli): remove legacy updater bridge (3 of 4) source comments
- [#220500](https://github.com/openclaw/openclaw/pull/220500) refactor(cli): remove legacy updater bridge (2 of 4) source comments
- [#220498](https://github.com/openclaw/openclaw/pull/220498) refactor(cli): remove legacy updater bridge (1 of 4) source comments
- [#220496](https://github.com/openclaw/openclaw/pull/220496) refactor(cli): remove updater execution and compatibility (2 of 2) source comments
- [#219357](https://github.com/openclaw/openclaw/pull/219357) fix: edit a protected secret's allowed hosts without replacing its value
- [#220494](https://github.com/openclaw/openclaw/pull/220494) refactor(cli): remove updater execution and compatibility (1 of 2) source comments
- [#220493](https://github.com/openclaw/openclaw/pull/220493) refactor(cli): remove updater activation and finalization (2 of 2) source comments
- [#220490](https://github.com/openclaw/openclaw/pull/220490) refactor(cli): remove updater activation and finalization (1 of 2) source comments
- [#220488](https://github.com/openclaw/openclaw/pull/220488) refactor(cli): remove updater recovery and cleanup source comments
- [#220489](https://github.com/openclaw/openclaw/pull/220489) refactor(cli): remove updater package and install flows source comments
- [#220486](https://github.com/openclaw/openclaw/pull/220486) refactor(cli): remove updater database validation and rollback source comments
- [#220482](https://github.com/openclaw/openclaw/pull/220482) refactor(cli): remove updater status and reporting source comments
- [#219888](https://github.com/openclaw/openclaw/pull/219888) refactor(process): simplify command shutdown and output accounting
- [#220478](https://github.com/openclaw/openclaw/pull/220478) refactor(commands): remove command helpers and fixtures source comments
- [#220476](https://github.com/openclaw/openclaw/pull/220476) refactor(commands): remove update and installation commands source comments
- [#220474](https://github.com/openclaw/openclaw/pull/220474) refactor(commands): remove gateway and daemon commands source comments
- [#220472](https://github.com/openclaw/openclaw/pull/220472) refactor(commands): remove backup and migration commands (1 of 2) source comments
- [#220473](https://github.com/openclaw/openclaw/pull/220473) refactor(commands): remove backup and migration commands (2 of 2) source comments
- [#220470](https://github.com/openclaw/openclaw/pull/220470) refactor(commands): remove channel commands and setup source comments
- [#220467](https://github.com/openclaw/openclaw/pull/220467) refactor(commands): remove agent and session commands (2 of 2) source comments
- [#220465](https://github.com/openclaw/openclaw/pull/220465) refactor(commands): remove agent and session commands (1 of 2) source comments
- [#220463](https://github.com/openclaw/openclaw/pull/220463) refactor(commands): remove status and health commands (2 of 2) source comments
- [#220462](https://github.com/openclaw/openclaw/pull/220462) refactor(commands): remove status and health commands (1 of 2) source comments
- [#220457](https://github.com/openclaw/openclaw/pull/220457) refactor(commands): remove model commands (1 of 2) source comments
- [#220460](https://github.com/openclaw/openclaw/pull/220460) refactor(commands): remove model commands (2 of 2) source comments
- [#220455](https://github.com/openclaw/openclaw/pull/220455) refactor(commands): remove onboarding commands (2 of 2) source comments
- [#220453](https://github.com/openclaw/openclaw/pull/220453) refactor(commands): remove onboarding commands (1 of 2) source comments
- [#220451](https://github.com/openclaw/openclaw/pull/220451) refactor(commands): remove Doctor command handlers (2 of 2) source comments
- [#220449](https://github.com/openclaw/openclaw/pull/220449) refactor(commands): remove Doctor command handlers (1 of 2) source comments
- [#220447](https://github.com/openclaw/openclaw/pull/220447) refactor(commands): remove Doctor cron repair source comments
- [#220443](https://github.com/openclaw/openclaw/pull/220443) refactor(commands): remove Doctor shared repair helpers (2 of 2) source comments
- [#220440](https://github.com/openclaw/openclaw/pull/220440) refactor(commands): remove Doctor shared repair helpers (1 of 2) source comments
- [#220438](https://github.com/openclaw/openclaw/pull/220438) refactor(commands): remove Doctor plugin repair adapters (2 of 2) source comments
- [#220436](https://github.com/openclaw/openclaw/pull/220436) refactor(commands): remove Doctor plugin repair adapters (1 of 2) source comments
- [#220434](https://github.com/openclaw/openclaw/pull/220434) refactor(commands): remove Doctor legacy configuration adapters (2 of 2) source comments
- [#220433](https://github.com/openclaw/openclaw/pull/220433) refactor(commands): remove Doctor legacy configuration adapters (1 of 2) source comments
- [#220430](https://github.com/openclaw/openclaw/pull/220430) refactor(commands): remove Doctor lint commands source comments
- [#220428](https://github.com/openclaw/openclaw/pull/220428) refactor(commands): remove Doctor update and installation source comments
- [#220427](https://github.com/openclaw/openclaw/pull/220427) refactor(commands): remove Doctor agent, model, and memory source comments
- [#220425](https://github.com/openclaw/openclaw/pull/220425) refactor(commands): remove Doctor authentication and gateway (2 of 2) source comments
- [#220422](https://github.com/openclaw/openclaw/pull/220422) refactor(commands): remove Doctor authentication and gateway (1 of 2) source comments
- [#220419](https://github.com/openclaw/openclaw/pull/220419) refactor(commands): remove Doctor database and migration (2 of 2) source comments
- [#220416](https://github.com/openclaw/openclaw/pull/220416) refactor(commands): remove Doctor database and migration (1 of 2) source comments
- [#220413](https://github.com/openclaw/openclaw/pull/220413) refactor(commands): remove Doctor maintenance and recovery source comments
- [#220412](https://github.com/openclaw/openclaw/pull/220412) refactor(commands): remove Doctor session repair (3 of 3) source comments
- [#220411](https://github.com/openclaw/openclaw/pull/220411) refactor(commands): remove Doctor session repair (2 of 3) source comments
- [#220409](https://github.com/openclaw/openclaw/pull/220409) refactor(commands): remove Doctor session repair (1 of 3) source comments
- [#220408](https://github.com/openclaw/openclaw/pull/220408) refactor(commands): remove Doctor configuration source comments
- [#220403](https://github.com/openclaw/openclaw/pull/220403) refactor(sessions): name the cold-storage budget rule
- [#220401](https://github.com/openclaw/openclaw/pull/220401) refactor(sessions): remove storage helpers and adjacent records (2 of 2) source comments
- [#220398](https://github.com/openclaw/openclaw/pull/220398) refactor(sessions): remove storage helpers and adjacent records (1 of 2) source comments
- [#220395](https://github.com/openclaw/openclaw/pull/220395) refactor(sessions): remove session storage helpers (2 of 2) source comments
- [#220393](https://github.com/openclaw/openclaw/pull/220393) refactor(sessions): remove session storage helpers (1 of 2) source comments
- [#220391](https://github.com/openclaw/openclaw/pull/220391) refactor(sessions): remove session identity and creation (2 of 2) source comments
- [#220389](https://github.com/openclaw/openclaw/pull/220389) refactor(sessions): remove session identity and creation (1 of 2) source comments
- [#220385](https://github.com/openclaw/openclaw/pull/220385) refactor(sessions): remove conversation routing and delivery state source comments
- [#220383](https://github.com/openclaw/openclaw/pull/220383) refactor(sessions): remove session store migration and startup (2 of 2) source comments
- [#220382](https://github.com/openclaw/openclaw/pull/220382) refactor(sessions): remove session store migration and startup (1 of 2) source comments
- [#220379](https://github.com/openclaw/openclaw/pull/220379) refactor(sessions): remove session turns and messages (2 of 2) source comments
- [#220378](https://github.com/openclaw/openclaw/pull/220378) refactor(sessions): remove session turns and messages (1 of 2) source comments
- [#220376](https://github.com/openclaw/openclaw/pull/220376) refactor(sessions): remove session cleanup and storage budgets source comments
- [#220375](https://github.com/openclaw/openclaw/pull/220375) refactor(sessions): remove session history and archival source comments
- [#220374](https://github.com/openclaw/openclaw/pull/220374) refactor(sessions): remove session pending input state source comments
- [#218846](https://github.com/openclaw/openclaw/pull/218846) fix: don't leave the Gateway stopped when a plugin update target is unavailable
- [#220373](https://github.com/openclaw/openclaw/pull/220373) refactor(sessions): remove session cold storage source comments
- [#218865](https://github.com/openclaw/openclaw/pull/218865) fix: enable a removed plugin when it's reinstalled with --force
- [#220372](https://github.com/openclaw/openclaw/pull/220372) refactor(sessions): remove session entry reads and metadata (2 of 2) source comments
- [#220371](https://github.com/openclaw/openclaw/pull/220371) refactor(sessions): remove session entry reads and metadata (1 of 2) source comments
- [#220370](https://github.com/openclaw/openclaw/pull/220370) refactor(sessions): remove session entry creation and updates source comments
- [#220369](https://github.com/openclaw/openclaw/pull/220369) refactor(sessions): remove session actors and fixtures source comments
- [#220368](https://github.com/openclaw/openclaw/pull/220368) refactor(sessions): remove session actor storage and projection (2 of 2) source comments
- [#220367](https://github.com/openclaw/openclaw/pull/220367) refactor(sessions): remove session actor storage and projection (1 of 2) source comments
- [#220365](https://github.com/openclaw/openclaw/pull/220365) refactor(sessions): remove session actor state and commands source comments
- [#220364](https://github.com/openclaw/openclaw/pull/220364) refactor(sessions): remove transcript storage contracts (2 of 2) source comments
- [#220361](https://github.com/openclaw/openclaw/pull/220361) refactor(sessions): remove transcript storage contracts (1 of 2) source comments
- [#220358](https://github.com/openclaw/openclaw/pull/220358) refactor(sessions): remove transcript writing and encoding source comments
- [#220357](https://github.com/openclaw/openclaw/pull/220357) refactor(sessions): remove transcript retrieval and search source comments
- [#220355](https://github.com/openclaw/openclaw/pull/220355) refactor(sessions): remove transcript reconciliation and hydration source comments
- [#220354](https://github.com/openclaw/openclaw/pull/220354) refactor(sessions): remove session accessor APIs and fixtures source comments
- [#220353](https://github.com/openclaw/openclaw/pull/220353) refactor(sessions): remove SQLite accessor data reads and writes source comments
- [#220352](https://github.com/openclaw/openclaw/pull/220352) refactor(sessions): remove SQLite accessor routing and session metadata source comments
- [#220351](https://github.com/openclaw/openclaw/pull/220351) refactor(sessions): remove SQLite accessor lifecycle and authority source comments
- [#220350](https://github.com/openclaw/openclaw/pull/220350) refactor(sessions): remove SQLite accessor workers and storage boundaries source comments
- [#220349](https://github.com/openclaw/openclaw/pull/220349) refactor(sessions): remove SQLite accessor history and archives source comments
- [#220348](https://github.com/openclaw/openclaw/pull/220348) refactor(sessions): remove SQLite accessor maintenance and reclamation source comments
- [#220347](https://github.com/openclaw/openclaw/pull/220347) refactor(sessions): remove SQLite accessor entry operations source comments
- [#220343](https://github.com/openclaw/openclaw/pull/220343) refactor(sessions): remove SQLite accessor transcripts source comments
- [#220345](https://github.com/openclaw/openclaw/pull/220345) fix(lint): restore cron SQL guardrail directives
- [#220338](https://github.com/openclaw/openclaw/pull/220338) refactor(sessions): remove remaining session source comments
- [#220337](https://github.com/openclaw/openclaw/pull/220337) refactor(config): remove remaining configuration source comments
- [#219315](https://github.com/openclaw/openclaw/pull/219315) fix(sandbox): prevent remote workspace uploads from closing early
- [#220336](https://github.com/openclaw/openclaw/pull/220336) refactor(sessions): remove session helpers source comments
- [#220335](https://github.com/openclaw/openclaw/pull/220335) refactor(sessions): remove session runtime source comments
- [#220334](https://github.com/openclaw/openclaw/pull/220334) refactor(sessions): remove session message and transcript source comments
- [#220333](https://github.com/openclaw/openclaw/pull/220333) refactor(sessions): remove session state and turns source comments
- [#220331](https://github.com/openclaw/openclaw/pull/220331) refactor(sessions): remove session controller source comments
- [#220329](https://github.com/openclaw/openclaw/pull/220329) refactor(sessions): remove session controller fixtures source comments
- [#217213](https://github.com/openclaw/openclaw/pull/217213) fix(ci): reduce Plugin Prerelease queueing during Full Release Validation
- [#220328](https://github.com/openclaw/openclaw/pull/220328) refactor(sessions): remove session controller operations source comments
- [#220203](https://github.com/openclaw/openclaw/pull/220203) fix(ci): clear Settings asset and Markdown lint failures
- [#220327](https://github.com/openclaw/openclaw/pull/220327) refactor(config): remove configuration helpers source comments
- [#220326](https://github.com/openclaw/openclaw/pull/220326) refactor(config): remove feature configuration source comments
- [#220195](https://github.com/openclaw/openclaw/pull/220195) improve: shrink translation files and CI checkouts
- [#220325](https://github.com/openclaw/openclaw/pull/220325) refactor(config): remove model configuration source comments
- [#220324](https://github.com/openclaw/openclaw/pull/220324) refactor(config): remove runtime configuration state source comments
- [#220323](https://github.com/openclaw/openclaw/pull/220323) refactor(config): remove plugin and channel configuration source comments
- [#220009](https://github.com/openclaw/openclaw/pull/220009) fix: keep workspace file links the attachment policy rejects openable in chat
- [#220321](https://github.com/openclaw/openclaw/pull/220321) refactor(config): remove configuration includes and source resolution source comments
- [#220319](https://github.com/openclaw/openclaw/pull/220319) refactor(config): remove configuration mutations source comments
- [#220318](https://github.com/openclaw/openclaw/pull/220318) refactor(config): remove configuration validation and migrations source comments
- [#220317](https://github.com/openclaw/openclaw/pull/220317) refactor(config): remove configuration IO source comments
- [#220316](https://github.com/openclaw/openclaw/pull/220316) refactor(config): remove configuration reads and observation source comments
- [#220314](https://github.com/openclaw/openclaw/pull/220314) refactor(config): remove configuration writes source comments
- [#220211](https://github.com/openclaw/openclaw/pull/220211) fix(github): keep concurrent public searches responsive
- [#220312](https://github.com/openclaw/openclaw/pull/220312) refactor(config): remove configuration entrypoint source comments
- [#216233](https://github.com/openclaw/openclaw/pull/216233) fix(release): avoid Docker ZIP transfers during receipt recovery
- [#220311](https://github.com/openclaw/openclaw/pull/220311) refactor(config): remove configuration types source comments
- [#220310](https://github.com/openclaw/openclaw/pull/220310) refactor(config): remove configuration validators source comments
- [#220308](https://github.com/openclaw/openclaw/pull/220308) refactor(config): remove configuration schema source comments
- [#216507](https://github.com/openclaw/openclaw/pull/216507) fix(release): stop rechecking accepted child receipts during FRV
- [#219856](https://github.com/openclaw/openclaw/pull/219856) chore: drop a duplicate New Session project-retry E2E test that wrote to /tmp
- [#220305](https://github.com/openclaw/openclaw/pull/220305) refactor(node): remove remaining node host source comments
- [#220304](https://github.com/openclaw/openclaw/pull/220304) refactor(secrets): remove remaining secret management source comments
- [#220073](https://github.com/openclaw/openclaw/pull/220073) refactor: simplify how CLI turns resume and finish replies
- [#220303](https://github.com/openclaw/openclaw/pull/220303) refactor(cron): remove remaining cron source comments
- [#220302](https://github.com/openclaw/openclaw/pull/220302) refactor(secrets): remove secret egress proxy source comments
- [#220301](https://github.com/openclaw/openclaw/pull/220301) refactor(node): remove node host runtime source comments
- [#220300](https://github.com/openclaw/openclaw/pull/220300) refactor(node): remove node host connection source comments
- [#220299](https://github.com/openclaw/openclaw/pull/220299) refactor(node): remove node invocation source comments
- [#220298](https://github.com/openclaw/openclaw/pull/220298) refactor(node): remove node worker source comments
- [#220021](https://github.com/openclaw/openclaw/pull/220021) fix: let Antigravity chats use show_widget and every other OpenClaw tool
- [#220297](https://github.com/openclaw/openclaw/pull/220297) refactor(node): remove node worker lifecycle source comments
- [#220295](https://github.com/openclaw/openclaw/pull/220295) refactor(node): remove node worker workspace source comments
- [#220294](https://github.com/openclaw/openclaw/pull/220294) refactor(secrets): remove secret management source comments
- [#220292](https://github.com/openclaw/openclaw/pull/220292) refactor(secrets): remove secret resolution source comments
- [#220290](https://github.com/openclaw/openclaw/pull/220290) refactor(secrets): remove credential runtime source comments
- [#220287](https://github.com/openclaw/openclaw/pull/220287) refactor(secrets): remove credential runtime routing source comments
- [#220286](https://github.com/openclaw/openclaw/pull/220286) refactor(secrets): remove secret store source comments
- [#220284](https://github.com/openclaw/openclaw/pull/220284) refactor(cron): remove cron runtime source comments
- [#220282](https://github.com/openclaw/openclaw/pull/220282) refactor(cron): remove cron service entrypoint source comments
- [#220280](https://github.com/openclaw/openclaw/pull/220280) refactor(cron): remove cron job and schedule contracts source comments
- [#220279](https://github.com/openclaw/openclaw/pull/220279) refactor(cron): remove cron session and delivery source comments
- [#220278](https://github.com/openclaw/openclaw/pull/220278) refactor(cron): remove cron execution paths source comments
- [#220277](https://github.com/openclaw/openclaw/pull/220277) refactor(cron): remove isolated cron agent source comments
- [#220274](https://github.com/openclaw/openclaw/pull/220274) refactor(cron): remove isolated cron run source comments
- [#220273](https://github.com/openclaw/openclaw/pull/220273) refactor(cron): remove isolated cron run preparation source comments
- [#219880](https://github.com/openclaw/openclaw/pull/219880) fix: release waiting replies when a turn stops before its status is sent
- [#220271](https://github.com/openclaw/openclaw/pull/220271) refactor(cron): remove cron service runtime source comments
- [#220268](https://github.com/openclaw/openclaw/pull/220268) refactor(cron): remove cron service operations source comments
- [#220266](https://github.com/openclaw/openclaw/pull/220266) refactor(cron): remove cron service scheduling source comments
- [#220263](https://github.com/openclaw/openclaw/pull/220263) refactor(cron): remove cron run store source comments
- [#220262](https://github.com/openclaw/openclaw/pull/220262) refactor(cron): remove cron store source comments
- [#219877](https://github.com/openclaw/openclaw/pull/219877) refactor(gateway): simplify chat delivery, channel restarts and event fan-out
- [#220252](https://github.com/openclaw/openclaw/pull/220252) refactor(outbound): remove remaining outbound source comments
- [#220250](https://github.com/openclaw/openclaw/pull/220250) refactor(logging): remove remaining logging source comments
- [#220248](https://github.com/openclaw/openclaw/pull/220248) refactor(process): remove remaining process source comments
- [#220247](https://github.com/openclaw/openclaw/pull/220247) refactor(daemon): remove remaining daemon source comments
- [#220246](https://github.com/openclaw/openclaw/pull/220246) refactor(channels): remove remaining channel source comments
- [#220244](https://github.com/openclaw/openclaw/pull/220244) refactor(outbound): remove outbound delivery helpers source comments
- [#220243](https://github.com/openclaw/openclaw/pull/220243) refactor(outbound): remove outbound routing source comments
- [#220242](https://github.com/openclaw/openclaw/pull/220242) refactor(outbound): remove outbound message delivery source comments
- [#220241](https://github.com/openclaw/openclaw/pull/220241) refactor(outbound): remove outbound message actions source comments
- [#220240](https://github.com/openclaw/openclaw/pull/220240) refactor(outbound): remove outbound delivery queue source comments
- [#219867](https://github.com/openclaw/openclaw/pull/219867) fix(process): report command output callback failures with cleanup details
- [#220238](https://github.com/openclaw/openclaw/pull/220238) refactor(channels): remove channel plugin adapters source comments
- [#220236](https://github.com/openclaw/openclaw/pull/220236) refactor(channels): remove channel plugin registry source comments
- [#220235](https://github.com/openclaw/openclaw/pull/220235) refactor(channels): remove channel plugin setup source comments
- [#220234](https://github.com/openclaw/openclaw/pull/220234) refactor(channels): remove channel plugin contracts source comments
- [#220233](https://github.com/openclaw/openclaw/pull/220233) refactor(channels): remove channel runtime source comments
- [#220232](https://github.com/openclaw/openclaw/pull/220232) refactor(channels): remove channel streaming source comments
- [#220231](https://github.com/openclaw/openclaw/pull/220231) refactor(channels): remove channel turn and transport source comments
- [#220230](https://github.com/openclaw/openclaw/pull/220230) refactor(channels): remove message access source comments
- [#220228](https://github.com/openclaw/openclaw/pull/220228) refactor(channels): remove channel message routing source comments
- [#220227](https://github.com/openclaw/openclaw/pull/220227) refactor(channels): remove durable channel ingress source comments

#### 🐛 New Issues
- [#219445](https://github.com/openclaw/openclaw/issues/219445) [Feature]: Allow an opt-in transaction-local PostgreSQL work_mem budget for long context reads `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#219420](https://github.com/openclaw/openclaw/issues/219420) [Bug]: skipIfScratchEmpty runs the full agent turn when scratch is null (missing), instead of skipping `bug` `bug:behavior` 💬3
- [#219249](https://github.com/openclaw/openclaw/issues/219249) [Bug]: Moving a Telegram automation to another group keeps the previous group's failure-alert topic `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬3
- [#220141](https://github.com/openclaw/openclaw/issues/220141) [Bug]: Cold model discovery omits an enabled companion provider that shares another provider's credential `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#219724](https://github.com/openclaw/openclaw/issues/219724) agents.defaults.compaction.model is rejected after its intentional retirement (since v2026.12.9) - no deprecation warning on the still-supporting version 💬2
- [#220037](https://github.com/openclaw/openclaw/issues/220037) Supported retirement for a relocated sealed Doctor capture `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#220025](https://github.com/openclaw/openclaw/issues/220025) restart.close.memory-preparation is the only close step with no grace budget — 4 s main-thread JSON.parse at shutdown `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#220031](https://github.com/openclaw/openclaw/issues/220031) [Feature]: Give sessions list and the Control UI a way to hide or filter synthetic cron sessions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#219584](https://github.com/openclaw/openclaw/issues/219584) iOS opening a chat waits for the previous conversation to unsubscribe `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬2
- [#219927](https://github.com/openclaw/openclaw/issues/219927) iMessage owner check doesn't normalize like ingress, so owners written with phone formatting or email casing lose owner commands `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#219751](https://github.com/openclaw/openclaw/issues/219751) [Bug]: `agents add` reports “already exists” but clears the deletion journal after a roster restore `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#219827](https://github.com/openclaw/openclaw/issues/219827) [Bug]: openclaw path set destroys the target document when the write fails `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#219423](https://github.com/openclaw/openclaw/issues/219423) [Bug]: channels remove deletes the default Telegram account when given a Chinese display name `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:data-loss` 💬2
- [#219755](https://github.com/openclaw/openclaw/issues/219755) [Feature]: Keep "waiting-on-user" after a run ends with a question, so the sessions board can show "Needs input" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#219491](https://github.com/openclaw/openclaw/issues/219491) [Bug]: Detailed PWA notifications repeatedly fall back after notification-summary timeouts `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#219387](https://github.com/openclaw/openclaw/issues/219387) [Bug]: 2026.12.10 lean profile: each background usage-refresh failure replaces the shared worker host and fails unrelated turns ("The database connection was lost") `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#219408](https://github.com/openclaw/openclaw/issues/219408) Bare `gateway install` changes a running Gateway’s custom port `good first issue` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬2
- [#219435](https://github.com/openclaw/openclaw/issues/219435) [Bug]: agents unbind removes the default route for an invalid account selector `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#220639](https://github.com/openclaw/openclaw/issues/220639) Dreaming cron session stalls after `global_lane:wait_ended`, killed by reply watchdog (`semantic_stall`) while the memory-core pipeline completes — job reports ok with a dead parent session `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro` 💬1
- [#220517](https://github.com/openclaw/openclaw/issues/220517) iOS: a model that needs a sign-in shows as a "Something went wrong" banner at the top of the chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220578](https://github.com/openclaw/openclaw/issues/220578) [Feature]: Add an interactive desktop mascot companion (Molty) `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#220589](https://github.com/openclaw/openclaw/issues/220589) iOS: replace the composer when a chat is archived or its workspace is removed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220574](https://github.com/openclaw/openclaw/issues/220574) Telegram replies lose the selected passage between the agent and chat history `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220576](https://github.com/openclaw/openclaw/issues/220576) Bursts of transcript updates can interrupt chat history and subagent announcements `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220563](https://github.com/openclaw/openclaw/issues/220563) [Bug]: Personal theme derives --bg-hover from muted-foreground, making Workboard columns and hovers dark in light mode `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#220557](https://github.com/openclaw/openclaw/issues/220557) iOS: show cloud session preparation and low disk space in the chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220541](https://github.com/openclaw/openclaw/issues/220541) iOS: show failed replies that block the next message in the chat status strip `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220542](https://github.com/openclaw/openclaw/issues/220542) iOS: toasts mix phrases and sentences with a final period `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220536](https://github.com/openclaw/openclaw/issues/220536) ClawHub docs checks can select different package examples `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#220538](https://github.com/openclaw/openclaw/issues/220538) iOS: the Connection problem sheet spreads its actions around and doesn't lead with the fix `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220497](https://github.com/openclaw/openclaw/issues/220497) Feishu: keep reply and broadcast decisions consistent across delivery paths `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#220519](https://github.com/openclaw/openclaw/issues/220519) iOS: finished subagents don't say how they ended or how long they ran `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220511](https://github.com/openclaw/openclaw/issues/220511) Codex scheduled turn: own-run record_result(no_change) rejected as requiring Gateway owner `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#220514](https://github.com/openclaw/openclaw/issues/220514) iOS: show the wait for the creator's approval in the chat status strip `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220502](https://github.com/openclaw/openclaw/issues/220502) iOS: the slash command list fits few commands and shows dead-end loading, empty and error boxes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220501](https://github.com/openclaw/openclaw/issues/220501) iOS: Task progress sheet shows a bar without a count and an empty sheet with actions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220492](https://github.com/openclaw/openclaw/issues/220492) iOS: an empty chat that fails to load shows the raw error and doesn't say what failed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220484](https://github.com/openclaw/openclaw/issues/220484) [Bug]: Android “New chat in worktree” silently targets the agent repository when the active chat uses a different folder `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#220442](https://github.com/openclaw/openclaw/issues/220442) iOS: chat actions menu lacks Delete and buries hidden pull requests at the top `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#220481](https://github.com/openclaw/openclaw/issues/220481) iOS: automation details header cuts off its status line `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220483](https://github.com/openclaw/openclaw/issues/220483) iOS: Goal sheet explains its state below the actions instead of above them `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220435](https://github.com/openclaw/openclaw/issues/220435) iOS: turned-off skills hide their turn-on action in Use a skill `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220479](https://github.com/openclaw/openclaw/issues/220479) iOS: subagents pill avatars are square while the Subagents sheet shows circles `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220439](https://github.com/openclaw/openclaw/issues/220439) iOS: the Send menu's queue options use a different capitalization from other menus `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220475](https://github.com/openclaw/openclaw/issues/220475) iOS: media and files page uses boxed file symbols and plain-text empty tabs `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220466](https://github.com/openclaw/openclaw/issues/220466) iOS: media strip shows files as bare symbols `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220468](https://github.com/openclaw/openclaw/issues/220468) iOS: the effort gauge looks the same whether or not its bar is open `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220458](https://github.com/openclaw/openclaw/issues/220458) iOS: options you can't change in the chat Permissions sheet look available `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220381](https://github.com/openclaw/openclaw/issues/220381) The environment variable count check fails on main with 473 names `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#220400](https://github.com/openclaw/openclaw/issues/220400) iOS chat file cards don't show type or size and fail with a generic alert `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220456](https://github.com/openclaw/openclaw/issues/220456) iOS: session Dashboard sheet uses Done instead of the standard close button `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220450](https://github.com/openclaw/openclaw/issues/220450) iOS: Read only summary in Permissions runs longer than the other modes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220444](https://github.com/openclaw/openclaw/issues/220444) iOS: failed load of earlier chat messages only shows "Show earlier" `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220396](https://github.com/openclaw/openclaw/issues/220396) iOS: new chat agent picker shows agent names without their avatars `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220404](https://github.com/openclaw/openclaw/issues/220404) iOS: ask side questions about a chat without interrupting the agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#220386](https://github.com/openclaw/openclaw/issues/220386) iOS: sending /new should open the new chat page `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#220387](https://github.com/openclaw/openclaw/issues/220387) iOS: review the checkout's changed files and diffs from the chat info page `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220392](https://github.com/openclaw/openclaw/issues/220392) iOS: suggestion pill lacks the suggester's avatar and the sheet splits its decisions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220429](https://github.com/openclaw/openclaw/issues/220429) [Bug]: `gateway stop` fails with raw `kill ESRCH` when the stalled startup process exits naturally during the stop sequence `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220424](https://github.com/openclaw/openclaw/issues/220424) iOS: chat loading placeholder shifts when the history arrives `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220420](https://github.com/openclaw/openclaw/issues/220420) iOS: stop a session on its device from the chat info page `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#220418](https://github.com/openclaw/openclaw/issues/220418) iOS: Add sheet photo tiles look squarer than the rows below them `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220414](https://github.com/openclaw/openclaw/issues/220414) iOS: agent profile hides automations beyond the first three `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220406](https://github.com/openclaw/openclaw/issues/220406) iOS: provider account removal is buried under the model list `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220359](https://github.com/openclaw/openclaw/issues/220359) iOS: the @ mention list grows without scrolling and looks different from the command list `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220363](https://github.com/openclaw/openclaw/issues/220363) iOS: show the context breakdown by category from the chat info page `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#220339](https://github.com/openclaw/openclaw/issues/220339) iOS chat: inline widgets add a title, jump while loading, and cannot open full screen `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220344](https://github.com/openclaw/openclaw/issues/220344) Cron timer outcomes fail the core lint check `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#220320](https://github.com/openclaw/openclaw/issues/220320) iOS: upload indicator covers sent photos and sits at the edge of file cards `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220342](https://github.com/openclaw/openclaw/issues/220342) Cron run storage fails the Kysely and SQLite boundary check 💬1
- [#220309](https://github.com/openclaw/openclaw/issues/220309) Cold Search locale test can fail before the translation loader starts `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#220330](https://github.com/openclaw/openclaw/issues/220330) [Feature]: Add opt-in wait for reply to outbound A2A chat sends 💬1
- [#220306](https://github.com/openclaw/openclaw/issues/220306) iOS image viewer: current album photo is hard to spot and failed photos can't be retried `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220264](https://github.com/openclaw/openclaw/issues/220264) QA: publication recovery tests fail before the Gateway restarts `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#220267](https://github.com/openclaw/openclaw/issues/220267) iOS chat: show a color sample for hex values in inline code `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#220281](https://github.com/openclaw/openclaw/issues/220281) iOS: show picked people as chips in the composer and messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#220259](https://github.com/openclaw/openclaw/issues/220259) State reader tests fail during transcript worker pool cleanup on Bun `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#220269](https://github.com/openclaw/openclaw/issues/220269) iOS chat: consecutive messages from another chat each take a full row `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220289](https://github.com/openclaw/openclaw/issues/220289) iOS chat doesn't show the app context sent with a message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220288](https://github.com/openclaw/openclaw/issues/220288) iOS chat shows only a generic failure when a Mac is missing a permission `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219868](https://github.com/openclaw/openclaw/issues/219868) Simplify CLI session recovery and reply handling `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#220237](https://github.com/openclaw/openclaw/issues/220237) iOS tool details sheet does not show each step's outcome and duration `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220258](https://github.com/openclaw/openclaw/issues/220258) Gateway chat attachment test can lose its scripted tool call to a background request `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#220254](https://github.com/openclaw/openclaw/issues/220254) Usage partition test can read stale quarter rows after deleting a transcript `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#220256](https://github.com/openclaw/openclaw/issues/220256) QA hook account routing test rejects correctly labeled replies `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220251](https://github.com/openclaw/openclaw/issues/220251) Control UI browser tests can click the chat effort picker while it is disabled `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#220253](https://github.com/openclaw/openclaw/issues/220253) Telegram ingress cancellation tests expect plain text to stop pending input `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#220255](https://github.com/openclaw/openclaw/issues/220255) Store writer ordering test can check a disjoint write before it runs `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#220014](https://github.com/openclaw/openclaw/issues/220014) GitHub publication replaces a clean SSH-signed PR head with an unsigned empty commit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#220223](https://github.com/openclaw/openclaw/issues/220223) iOS chat doesn't show ClawHub plugin recommendations `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219957](https://github.com/openclaw/openclaw/issues/219957) iPhone chat does not identify or open individual Swarm workers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#220219](https://github.com/openclaw/openclaw/issues/220219) iOS shows YouTube embed shortcodes as raw text in assistant replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#220200](https://github.com/openclaw/openclaw/issues/220200) [Feature]: Show automatic approval reviews in the iOS chat transcript `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#220196](https://github.com/openclaw/openclaw/issues/220196) iOS: audio attachments in chat change size while playing and hide why Talk blocks them `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220198](https://github.com/openclaw/openclaw/issues/220198) iOS: chat video posters do not show they can be played, and Talk mode covers a playing video `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219613](https://github.com/openclaw/openclaw/issues/219613) iOS sending a recalled message directly erases the draft being written `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#220169](https://github.com/openclaw/openclaw/issues/220169) WebChat: MEDIA: video attachment (mp4) renders a preview card but no video player or file fallback `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#220160](https://github.com/openclaw/openclaw/issues/220160) [Feature]: Collapse long code blocks in iOS chat answers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220171](https://github.com/openclaw/openclaw/issues/220171) [Feature]: Simpler Mermaid diagram controls in iOS chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220165](https://github.com/openclaw/openclaw/issues/220165) [Feature]: Tree view for JSON code blocks in iOS chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220163](https://github.com/openclaw/openclaw/issues/220163) [Feature]: Compact cited sources under iOS chat answers `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220168](https://github.com/openclaw/openclaw/issues/220168) [Feature]: Expand and copy wide Markdown tables in iOS chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220156](https://github.com/openclaw/openclaw/issues/220156) [Bug]: iOS chat opens wide display equations in the middle `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220098](https://github.com/openclaw/openclaw/issues/220098) iOS: show which subagent a finished reply is waiting on `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#220173](https://github.com/openclaw/openclaw/issues/220173) [Feature]: Show embedded Markdown images in place in iOS chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219945](https://github.com/openclaw/openclaw/issues/219945) iOS chat repeats the date beside every earlier message during a drag `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#220126](https://github.com/openclaw/openclaw/issues/220126) iOS chat: a reply doesn't show which message it answers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220142](https://github.com/openclaw/openclaw/issues/220142) [Feature]: Let a live-catalog provider opt in to a shorter minimum listing age `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#220139](https://github.com/openclaw/openclaw/issues/220139) Update failure: outcome (2026.12.4) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#220114](https://github.com/openclaw/openclaw/issues/220114) iOS: Rewind to Here rewinds the conversation without asking `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220096](https://github.com/openclaw/openclaw/issues/220096) iPhone chat shows progress card updates as generic tool calls `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219416](https://github.com/openclaw/openclaw/issues/219416) Apple Watch Chat needs a refresh to receive slow /btw answers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220105](https://github.com/openclaw/openclaw/issues/220105) iOS chat: inline code background in dark mode differs from content blocks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220082](https://github.com/openclaw/openclaw/issues/220082) iOS: forwarded message source offers a link the reader cannot open `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220080](https://github.com/openclaw/openclaw/issues/220080) iOS: the working line gives no sign that a running call opens its details `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220088](https://github.com/openclaw/openclaw/issues/220088) iOS chat: show when a reply was interrupted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220056](https://github.com/openclaw/openclaw/issues/220056) Files browser tests repeat desktop sizing and container cleanup `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220063](https://github.com/openclaw/openclaw/issues/220063) Returning to Persistent after a fixed-effort reply can fail in a compacted chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#220067](https://github.com/openclaw/openclaw/issues/220067) iOS chat shows reasoning fully expanded between the assistant's narration `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220076](https://github.com/openclaw/openclaw/issues/220076) iOS chat has no way to sign in when an MCP server asks for authorization `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220051](https://github.com/openclaw/openclaw/issues/220051) Modal browser tests duplicate the setup for the native link menu `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#220060](https://github.com/openclaw/openclaw/issues/220060) iOS chat: working line shows no label while a reply streams `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219881](https://github.com/openclaw/openclaw/issues/219881) Inspect cloud workspace conflicts in iOS chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#220054](https://github.com/openclaw/openclaw/issues/220054) iOS chat doesn't indicate an unavailable inline plugin view `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219645](https://github.com/openclaw/openclaw/issues/219645) iOS opening the model picker repeatedly scans the catalog for each chat `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219977](https://github.com/openclaw/openclaw/issues/219977) iOS chat: tool outcomes sit apart from their operations and completed command groups lack counts `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219811](https://github.com/openclaw/openclaw/issues/219811) iOS: Pull request details stay hidden while checks load `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219976](https://github.com/openclaw/openclaw/issues/219976) [Bug]: iOS chat omits template plugin installation receipts `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#219803](https://github.com/openclaw/openclaw/issues/219803) iOS prepares and discards formatted text when plain chat rows return to view `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219800](https://github.com/openclaw/openclaw/issues/219800) iOS repeatedly parses block structure for simple one-line replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219799](https://github.com/openclaw/openclaw/issues/219799) iOS repeatedly scans Markdown tables and lists for files that cannot be present `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219622](https://github.com/openclaw/openclaw/issues/219622) iOS a slow skills request can block available plugin search results `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219783](https://github.com/openclaw/openclaw/issues/219783) iOS reads past the visible preview of long chat prompts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219621](https://github.com/openclaw/openclaw/issues/219621) iOS an older session link can take the reader away from the current chat `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219632](https://github.com/openclaw/openclaw/issues/219632) iOS voice and Watch requests read past the matching reply `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219631](https://github.com/openclaw/openclaw/issues/219631) iOS opening a chat serializes each reaction summary before reading it again `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219620](https://github.com/openclaw/openclaw/issues/219620) iOS a rejected model change can restore outdated chat settings `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219648](https://github.com/openclaw/openclaw/issues/219648) iOS adding a word to a streaming list rebuilds unchanged earlier items `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219599](https://github.com/openclaw/openclaw/issues/219599) iOS a cancelled message can still be sent while chat is preparing a command `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219630](https://github.com/openclaw/openclaw/issues/219630) iOS changing the line count of an active edit refreshes unrelated chat history `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#220044](https://github.com/openclaw/openclaw/issues/220044) Control UI shows replies to another session's request as messages for the reader `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#219780](https://github.com/openclaw/openclaw/issues/219780) iOS Live Activity repeatedly processes the previous reply during tool updates `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219810](https://github.com/openclaw/openclaw/issues/219810) A different agent’s global chat update can undo a sidebar rename on iOS `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219647](https://github.com/openclaw/openclaw/issues/219647) iOS code examples containing a literal context marker lose blank lines `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219635](https://github.com/openclaw/openclaw/issues/219635) iOS a recalled prompt can replace the working draft when it leaves input history `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219640](https://github.com/openclaw/openclaw/issues/219640) iOS streaming a reply repeatedly converts the same event text to and from JSON `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219573](https://github.com/openclaw/openclaw/issues/219573) iOS a later answer from the same run can pull readers away from an earlier reply `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#220028](https://github.com/openclaw/openclaw/issues/220028) Media probe tests define the same video sample in two places `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219642](https://github.com/openclaw/openclaw/issues/219642) iOS matching repeated questions creates temporary strings for every message block `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#220039](https://github.com/openclaw/openclaw/issues/220039) [Feature]: On-device Core ML TTS provider for iOS Talk (iOS counterpart of the macOS mlx provider) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219974](https://github.com/openclaw/openclaw/issues/219974) [Feature]: Make restart and background task notices easier to follow in iOS chat `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#220032](https://github.com/openclaw/openclaw/issues/220032) [Bug]: openclaw security audit reports no Telegram channel findings `bug` `security` `bug:behavior` `P2` 💬1
- [#220023](https://github.com/openclaw/openclaw/issues/220023) iOS shows session IDs instead of task titles in Subagents `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#220026](https://github.com/openclaw/openclaw/issues/220026) Forced-retirement diagnostic counts owner-lifetime calls: every shutdown reports '1 still-running call(s)' for all plugins and waits the full 5 s `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#219619](https://github.com/openclaw/openclaw/issues/219619) iOS a failed chat rename can roll back newer conversation activity `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#220020](https://github.com/openclaw/openclaw/issues/220020) [Bug]: Progress messages sent when yielding a turn fail with "This agent run is no longer active" `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219603](https://github.com/openclaw/openclaw/issues/219603) iOS reopening quoted lists and tables parses file labels again `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219943](https://github.com/openclaw/openclaw/issues/219943) [Bug]: Telegram upgrade rejects queued former controls as changed update identity `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#219604](https://github.com/openclaw/openclaw/issues/219604) iOS the Live Activities preview keeps waking while Settings is inactive `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219602](https://github.com/openclaw/openclaw/issues/219602) iOS returning to a cached Markdown reply can compare it with many unrelated messages `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#220022](https://github.com/openclaw/openclaw/issues/220022) [Bug]: Since 2026.12.9, Codex subagents of an unrestricted Claude CLI parent are policy-restricted and lose all native Codex MCP servers and apps `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#219595](https://github.com/openclaw/openclaw/issues/219595) iOS retrying the conversation list can refresh session groups twice `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219574](https://github.com/openclaw/openclaw/issues/219574) iOS scrolling a live reply repeats the same text visibility checks `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219981](https://github.com/openclaw/openclaw/issues/219981) [Bug]: Main chat opens with an empty history after a subagent reports back during Gateway restart recovery `bug` `no-stale` `P1` `clawsweeper:fix-shape-clear` 💬1
- [#219565](https://github.com/openclaw/openclaw/issues/219565) iOS progress updates refresh unchanged chat rows while reading older replies `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#220012](https://github.com/openclaw/openclaw/issues/220012) [Bug]: One slow initialize (4 s cap) drops the installed newer Codex for the rest of the Gateway process, so models that need it fall back until restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219778](https://github.com/openclaw/openclaw/issues/219778) iOS repeatedly scans recent send confirmations when loading chat history `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219582](https://github.com/openclaw/openclaw/issues/219582) iOS streaming more text repeatedly parses finished tables and code blocks `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219627](https://github.com/openclaw/openclaw/issues/219627) iOS opening a new code block copies the entire source character by character `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219571](https://github.com/openclaw/openclaw/issues/219571) iOS an old session list error can mark a healthy conversation offline `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219655](https://github.com/openclaw/openclaw/issues/219655) iOS saving recent messages processes the full transcript on every update `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219643](https://github.com/openclaw/openclaw/issues/219643) iOS matching CLI progress comments checks ownership of unrelated tool calls `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219596](https://github.com/openclaw/openclaw/issues/219596) iOS coloring code in a chat or file preview creates many separate text fragments `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219633](https://github.com/openclaw/openclaw/issues/219633) iOS messages without source cards update when unrelated live runs change `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219625](https://github.com/openclaw/openclaw/issues/219625) iOS chat reloads queued attachments even when the draft has no room for them `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219558](https://github.com/openclaw/openclaw/issues/219558) iOS conversation lists prepare parent lookups even with no active helper `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219637](https://github.com/openclaw/openclaw/issues/219637) iOS streamed CLI replies repeatedly process commentary that was already displayed `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219608](https://github.com/openclaw/openclaw/issues/219608) iOS a newly typed draft can disappear when it matches a message sent from history `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219562](https://github.com/openclaw/openclaw/issues/219562) iOS live comments repeatedly search chat history for the same question `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219545](https://github.com/openclaw/openclaw/issues/219545) iOS chat processes the entire session list when another conversation reports progress `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#220000](https://github.com/openclaw/openclaw/issues/220000) Automations Activity History repeats the same error on a failed run `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219614](https://github.com/openclaw/openclaw/issues/219614) iOS new comments trigger comparisons of chat rows that already carried over unchanged `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#220001](https://github.com/openclaw/openclaw/issues/220001) [Bug]: A credential write for one provider can stop a healthy run on another `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219601](https://github.com/openclaw/openclaw/issues/219601) iOS chat scans links and tool results even when no web sources are available `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219796](https://github.com/openclaw/openclaw/issues/219796) iOS copies loaded messages to find the sender of a linked reply `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219586](https://github.com/openclaw/openclaw/issues/219586) iOS scrolling back can stop at an empty or overlapping page of saved messages `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219581](https://github.com/openclaw/openclaw/issues/219581) iOS two replies with the same text and time can collapse into one history row `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219624](https://github.com/openclaw/openclaw/issues/219624) iOS refreshing unchanged agent profiles rewrites every cached portrait `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219646](https://github.com/openclaw/openclaw/issues/219646) iOS opening message actions repeatedly extracts the same reply text `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219616](https://github.com/openclaw/openclaw/issues/219616) iOS opening a chat can copy the full history when there are no matching tool results `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219579](https://github.com/openclaw/openclaw/issues/219579) iOS a history correction can remove saved rows during an active scroll `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219567](https://github.com/openclaw/openclaw/issues/219567) iOS preparing earlier chat messages competes with scrolling `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219593](https://github.com/openclaw/openclaw/issues/219593) iOS refreshing an unchanged sidebar writes the same conversations to storage `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219782](https://github.com/openclaw/openclaw/issues/219782) iOS checks the same saved message twice when displaying reactions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219576](https://github.com/openclaw/openclaw/issues/219576) iOS chat rechecks the working indicator’s identity on every reply fragment `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219808](https://github.com/openclaw/openclaw/issues/219808) iOS can read the same signed text twice to distinguish commentary from a final answer `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219987](https://github.com/openclaw/openclaw/issues/219987) Gateway keeps a profile reference when shutdown interrupts session recovery `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219791](https://github.com/openclaw/openclaw/issues/219791) iOS continues decoding draft photos after the reader switches chats `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219553](https://github.com/openclaw/openclaw/issues/219553) iOS chat refresh makes extra copies of earlier messages `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219985](https://github.com/openclaw/openclaw/issues/219985) [Bug]: structured_output hides maxLength errors for JSON-encoded objects (follow-up to #150167) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219591](https://github.com/openclaw/openclaw/issues/219591) iOS advancing chat history by one message can rewrite the entire offline window `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219607](https://github.com/openclaw/openclaw/issues/219607) iOS streaming updates rebuild the transcript when the same runs are still active `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219983](https://github.com/openclaw/openclaw/issues/219983) iOS chat repeats the Queued label between consecutive follow-ups `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219575](https://github.com/openclaw/openclaw/issues/219575) iOS chat searches the history for reactions on messages that have none `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219775](https://github.com/openclaw/openclaw/issues/219775) iOS chat messages reserve memory for source metadata even when it is absent `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219638](https://github.com/openclaw/openclaw/issues/219638) iOS mixed replies repeat the same grouping work for each paragraph and tool call `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219971](https://github.com/openclaw/openclaw/issues/219971) Inline resource links are hard to distinguish in iPhone chat `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#219580](https://github.com/openclaw/openclaw/issues/219580) iOS loading another history page can remove messages already confirmed by a refresh `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219975](https://github.com/openclaw/openclaw/issues/219975) [Bug]: iOS chat does not indicate when imported catalog output was cut short `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#219968](https://github.com/openclaw/openclaw/issues/219968) [Feature]: Preserve trusted interaction provenance for Slack agent-authored button callbacks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219569](https://github.com/openclaw/openclaw/issues/219569) iOS a completed chat refresh can keep replaced messages in memory `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219972](https://github.com/openclaw/openclaw/issues/219972) `channels logout --account <invalid id>` deletes the default WhatsApp account's session `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219970](https://github.com/openclaw/openclaw/issues/219970) Migration plans and reports leave MCP `env`/`args`/`url` credentials unredacted, and a Hermes non-secret import still writes them `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219590](https://github.com/openclaw/openclaw/issues/219590) iOS switching conversations leaves the previous chat decoding saved messages `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219577](https://github.com/openclaw/openclaw/issues/219577) iOS opening ordinary text messages incurs repeated missing field errors `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219920](https://github.com/openclaw/openclaw/issues/219920) [Feature]: Keep camera switching out of Talk on iPhone `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219966](https://github.com/openclaw/openclaw/issues/219966) Prometheus scrape shows Gateway-wide cost and usage to roles that `usage.cost` refuses (`sessions.others: "invited"`/`"none"`) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219960](https://github.com/openclaw/openclaw/issues/219960) iOS chat doesn’t link to newly created automations `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219941](https://github.com/openclaw/openclaw/issues/219941) iOS Select Text covers the conversation for short messages `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219959](https://github.com/openclaw/openclaw/issues/219959) `lobster` tool ignores the run's abort signal, so Stop and access loss don't stop a running workflow's shell steps `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219958](https://github.com/openclaw/openclaw/issues/219958) Windows: gateway fails to start after unclean shutdown — stale lock not validated, no retry; `--force` works as a workaround `P2` `impact:crash-loop` 💬1
- [#219947](https://github.com/openclaw/openclaw/issues/219947) [Bug]: Delivered filter hides confirmed cron runs after history migration `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219948](https://github.com/openclaw/openclaw/issues/219948) iOS chat cannot quote just the selected part of a message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219844](https://github.com/openclaw/openclaw/issues/219844) iOS: Listen status does not show how to cancel or stop playback `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219936](https://github.com/openclaw/openclaw/issues/219936) iOS: Failed replies look like part of the assistant’s answer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219934](https://github.com/openclaw/openclaw/issues/219934) `secrets apply` scrubEnv removes a `.env` variable still used by `${VAR}` inside a config string `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219931](https://github.com/openclaw/openclaw/issues/219931) Update failure: candidate-gateway-startup (2026.11.7) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#219932](https://github.com/openclaw/openclaw/issues/219932) WhatsApp DM command authorization misses the Brazil ninth-digit fold, so admitted senders can't run commands `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219864](https://github.com/openclaw/openclaw/issues/219864) [Docs Bug]: `openclaw database` command tree in the CLI index omits migration-capture, restore-session-dependencies and restore-migration-backup `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219863](https://github.com/openclaw/openclaw/issues/219863) [Docs Bug]: MCP transports page documents the retired `workingDirectory` alias as a valid Stdio field; the schema rejects it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219865](https://github.com/openclaw/openclaw/issues/219865) [Docs Bug]: Matrix QA operator flow documents `OPENCLAW_QA_MATRIX_DISABLE_FORCE_EXIT`, which does not exist in the code `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219549](https://github.com/openclaw/openclaw/issues/219549) iOS chat reads the same reply text twice per incoming update `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219612](https://github.com/openclaw/openclaw/issues/219612) iOS conversations without tool activity still pay the cost of grouping work `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219572](https://github.com/openclaw/openclaw/issues/219572) iOS a growing reply causes repeated measurements of earlier paragraphs during scroll `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219926](https://github.com/openclaw/openclaw/issues/219926) [Bug]: /allowlist ignores the active chat account and reads or mutates the default account instead `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219924](https://github.com/openclaw/openclaw/issues/219924) Discord voice-channel speech-to-text ignores `tools.media.audio.scope` rules `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219921](https://github.com/openclaw/openclaw/issues/219921) [Feature]: Make history changes less prominent in iOS chat `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#219914](https://github.com/openclaw/openclaw/issues/219914) `secrets audit --check` reports clean while `.env` holds the Gateway token and channel bot tokens `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219335](https://github.com/openclaw/openclaw/issues/219335) [Bug]: Code Mode stops a running command when the local agent yields to a helper before receiving its process handle `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219910](https://github.com/openclaw/openclaw/issues/219910) [Bug]: CLI state-store guard prints its gateway-credentials warning to stdout instead of stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219908](https://github.com/openclaw/openclaw/issues/219908) [Feature]: Send a voice note directly from the iOS recorder `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#219906](https://github.com/openclaw/openclaw/issues/219906) `strictInlineEval` misses inline eval run through a package manager (`pnpm exec node -e`, `npx python3 -c`, `bunx node -e` and similar) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#219897](https://github.com/openclaw/openclaw/issues/219897) iOS keeps Stop visible while typing a follow-up that cannot be sent yet `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#219901](https://github.com/openclaw/openclaw/issues/219901) Proposal: official security-reviewed Nostr contact skill (pubkey-as-address) for agents `security` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#219364](https://github.com/openclaw/openclaw/issues/219364) Reloading during Edit goal turns a selected person into plain text `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219899](https://github.com/openclaw/openclaw/issues/219899) iOS chat makes it hard to compare photos in a message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219898](https://github.com/openclaw/openclaw/issues/219898) cron receipts record ok/succeeded for runs the runner terminated as non_deliverable_terminal_turn (empty assistant turn, stopReason=toolUse) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219890](https://github.com/openclaw/openclaw/issues/219890) iOS: The notice above a restored draft repeats where the text went and gets cut off `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#219885](https://github.com/openclaw/openclaw/issues/219885) iOS: tapping a failed message status retries it immediately `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219560](https://github.com/openclaw/openclaw/issues/219560) iOS following the latest question repeatedly collects every chat row ID `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219893](https://github.com/openclaw/openclaw/issues/219893) CLI tests miss incorrect documentation link destinations in search and help `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219557](https://github.com/openclaw/openclaw/issues/219557) iOS chat loses the current line when older messages change how a reply is grouped `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219556](https://github.com/openclaw/openclaw/issues/219556) iOS chat calculates spacing for every row on each list update `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219554](https://github.com/openclaw/openclaw/issues/219554) iOS finishing a direct reply regroups the entire conversation `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219879](https://github.com/openclaw/openclaw/issues/219879) [Bug]: Feishu DM: deep_research start fails with “This operation requires a current authenticated profile” for an explicit command owner `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219841](https://github.com/openclaw/openclaw/issues/219841) [Feature]: iOS Settings needs one native Notifications page `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219752](https://github.com/openclaw/openclaw/issues/219752) [Bug]: Retrying config.set during a deferred channel reload stalls both writes for five minutes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219858](https://github.com/openclaw/openclaw/issues/219858) `security audit` misses `dangerouslyAllowPrivateNetwork` on `tools.web.fetch` and `cron.webhookSsrfPolicy`; docs flag lists are stale `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#219860](https://github.com/openclaw/openclaw/issues/219860) [Bug]: models auth add renders a provider picker instead of refusing when stdin is not a TTY `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219641](https://github.com/openclaw/openclaw/issues/219641) iOS unrelated default settings can trigger work on chat reactions `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219644](https://github.com/openclaw/openclaw/issues/219644) iOS a large chat attachment can fail to save despite sufficient cache space `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219847](https://github.com/openclaw/openclaw/issues/219847) iOS: a failed reaction leaves a technical error under the message `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219542](https://github.com/openclaw/openclaw/issues/219542) iOS sidebar repeatedly looks up the main conversation to show one activity badge `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219547](https://github.com/openclaw/openclaw/issues/219547) iOS chat repeatedly searches an entire multipart reply for its final answer `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219850](https://github.com/openclaw/openclaw/issues/219850) Codex app-server channel replies silently never dispatched (no queued reply payloads) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#219843](https://github.com/openclaw/openclaw/issues/219843) Gateway cleanup repeats ownership checks for retained outgoing attachments `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219589](https://github.com/openclaw/openclaw/issues/219589) iOS saving an older chat page sorts cached message contents that are not needed `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219555](https://github.com/openclaw/openclaw/issues/219555) iOS chat closes expanded reply details when the next question is sent `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219548](https://github.com/openclaw/openclaw/issues/219548) iOS chat can lose the reader’s place when a model warning appears `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219840](https://github.com/openclaw/openclaw/issues/219840) Session model changes return a generic retry message for provider refusals `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219568](https://github.com/openclaw/openclaw/issues/219568) iOS switching chats during Send can lose a message before it reaches the queue `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219564](https://github.com/openclaw/openclaw/issues/219564) iOS opening highlighted code again recounts every line `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219807](https://github.com/openclaw/openclaw/issues/219807) Editing an iOS chat suggestion can overwrite a newer draft `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219552](https://github.com/openclaw/openclaw/issues/219552) iOS chat can show removed messages again after retrying a history request `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219790](https://github.com/openclaw/openclaw/issues/219790) iOS resizes the same photo again for each JPEG quality attempt `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219787](https://github.com/openclaw/openclaw/issues/219787) iOS reads a local photo again when returning to its retained original `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219793](https://github.com/openclaw/openclaw/issues/219793) iOS can show a blank gallery page after a photo is removed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219649](https://github.com/openclaw/openclaw/issues/219649) iOS cancelled media playback can still start requests and write a temporary file `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219809](https://github.com/openclaw/openclaw/issues/219809) iOS refreshes chat controls for unchanged Swarm progress `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219794](https://github.com/openclaw/openclaw/issues/219794) iOS can keep waiting after a background outbox check runs out of time `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219650](https://github.com/openclaw/openclaw/issues/219650) iOS the chat activity bar prepares finished subagents to show the working count `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219792](https://github.com/openclaw/openclaw/issues/219792) iOS can lose newly typed text when a send fails during a prompt history preview `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219639](https://github.com/openclaw/openclaw/issues/219639) iOS queuing a recalled prompt leaves the composer blank and skips the latest entry `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219784](https://github.com/openclaw/openclaw/issues/219784) iOS prepares full file edit previews just to show line counts in chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219797](https://github.com/openclaw/openclaw/issues/219797) iOS can retain a corrected answer in memory after it has been replaced `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219785](https://github.com/openclaw/openclaw/issues/219785) iOS scans unrelated earlier turns when listing tools for the active reply `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219615](https://github.com/openclaw/openclaw/issues/219615) iOS chat formats command previews that the activity group never displays `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219777](https://github.com/openclaw/openclaw/issues/219777) iOS rechecks the entire conversation when appending a new reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219543](https://github.com/openclaw/openclaw/issues/219543) iOS chat checks messages that cannot match an incoming progress update `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219652](https://github.com/openclaw/openclaw/issues/219652) iOS confirming one history update can copy every confirmed message `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219651](https://github.com/openclaw/openclaw/issues/219651) iOS history refresh copies message content even when no voice duration is missing `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219559](https://github.com/openclaw/openclaw/issues/219559) iOS chat searches past turns for a saved reply that is already identified `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219835](https://github.com/openclaw/openclaw/issues/219835) Feature request: protocol-native push notifications for the A2A channel plugin `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#219544](https://github.com/openclaw/openclaw/issues/219544) iOS chat snaps back to the latest reply on the first scroll after reopening `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219617](https://github.com/openclaw/openclaw/issues/219617) [Bug]: Mistral’s default model still uses Large 3 limits and pricing and disables Large 4 reasoning controls `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219771](https://github.com/openclaw/openclaw/issues/219771) iOS repeatedly checks queued messages after a branch lookup fails `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219806](https://github.com/openclaw/openclaw/issues/219806) The iOS share extension can request the same link twice `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219816](https://github.com/openclaw/openclaw/issues/219816) [Bug]: Control UI right panel grid transition drives repeated style and layout work after the opening click `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219817](https://github.com/openclaw/openclaw/issues/219817) [Bug]: Control UI repeatedly lays out anchored menus during their entrance animation in Chromium `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#219781](https://github.com/openclaw/openclaw/issues/219781) [Feature]: Guild- and category-level conversation access policies for Knowledge `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#219611](https://github.com/openclaw/openclaw/issues/219611) iOS sharing a link can fetch a preview that the sheet will never show `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219597](https://github.com/openclaw/openclaw/issues/219597) iOS chat photos can still decode after the reader scrolls away `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219618](https://github.com/openclaw/openclaw/issues/219618) iOS older messages can appear mid-scroll after reopening a conversation `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219629](https://github.com/openclaw/openclaw/issues/219629) iOS returning to a long chat reorders earlier pages even when nothing has changed `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219587](https://github.com/openclaw/openclaw/issues/219587) iOS editing an earlier question can hide a later message with the same text `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219776](https://github.com/openclaw/openclaw/issues/219776) iOS: VoiceOver misreports reaction totals when names are missing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219628](https://github.com/openclaw/openclaw/issues/219628) iOS finishing chat startup can undo the first scroll through visible messages `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219594](https://github.com/openclaw/openclaw/issues/219594) iOS a history reset can bring back removed chat messages while reading `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219566](https://github.com/openclaw/openclaw/issues/219566) iOS the first swipe away from the latest message rebuilds the chat list `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219774](https://github.com/openclaw/openclaw/issues/219774) iOS chat can lay out Markdown tables twice as they scroll into view `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219773](https://github.com/openclaw/openclaw/issues/219773) iOS: Effort preview loses the selected level when options change during a drag `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219769](https://github.com/openclaw/openclaw/issues/219769) [Bug]: GPT-Live replaces a custom OpenAI voice with marin (custom voice ids need { id } on the Live API) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219609](https://github.com/openclaw/openclaw/issues/219609) iOS a saved reply can move out of view when streaming ends `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219600](https://github.com/openclaw/openclaw/issues/219600) iOS the reading line can jump when a progress comment moves without changing the chat height `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219583](https://github.com/openclaw/openclaw/issues/219583) iOS a separate working indicator can pull streaming text out of place `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219570](https://github.com/openclaw/openclaw/issues/219570) iOS a failed attachment can keep a discarded conversation in memory `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219758](https://github.com/openclaw/openclaw/issues/219758) [Bug]: Control UI sign-in logo keeps repainting at ~60 Hz with reduced motion enabled `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#219757](https://github.com/openclaw/openclaw/issues/219757) [Bug]: Control UI repeatedly scans the growing reply to track scroll position during streaming `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#219738](https://github.com/openclaw/openclaw/issues/219738) [Bug]: Control UI stalls for 171–221 ms when an older chat history page arrives after scrolling stops `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#219753](https://github.com/openclaw/openclaw/issues/219753) [Bug]: Managed Dreaming run is recorded as ok when workspaces fail in the sweep `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#219737](https://github.com/openclaw/openclaw/issues/219737) [Bug]: Control UI pauses when switching between already opened chats — 48–51 ms layout in holdsEnd() `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#219740](https://github.com/openclaw/openclaw/issues/219740) Update failure: gateway-recovery-verification (2026.11.12) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `maturity:stable` 💬1
- [#219739](https://github.com/openclaw/openclaw/issues/219739) [Bug]: Under gVisor (runsc) a volume is 9p, so the gateway switches a WAL store to rollback journal and fails with "database is locked" `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#219683](https://github.com/openclaw/openclaw/issues/219683) Control UI: show Home activity above the Home dock composer `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219730](https://github.com/openclaw/openclaw/issues/219730) [Bug]: A cancelled Activity recap marks the installed Codex as broken, and the Gateway uses the bundled Codex until restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `impact:auth-provider` 💬1
- [#219719](https://github.com/openclaw/openclaw/issues/219719) [Feature]: Show and reopen active Portals from the originating conversation’s Details sidebar `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#219723](https://github.com/openclaw/openclaw/issues/219723) [Bug]: Chat → Explore panels → Portal opens one preview with no way to switch between active portals `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219687](https://github.com/openclaw/openclaw/issues/219687) [Feature]: Show the agent's avatar and name in the Home sidebar header `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#219700](https://github.com/openclaw/openclaw/issues/219700) [Feature]: Run optional post-turn maintenance after a yielded turn settles `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219704](https://github.com/openclaw/openclaw/issues/219704) [Bug]: 插件 ID 与注册渠道 ID 不同时，channelIngress 准入成功但身份交接失败（openclaw-qqbot / qqbot） `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219659](https://github.com/openclaw/openclaw/issues/219659) Control UI: model fallback notices show the requested speed next to the reason `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219290](https://github.com/openclaw/openclaw/issues/219290) Embedded agent end: bare MCP_AUTHORIZATION_UNAVAILABLE is unclassified and hides retry guidance `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219678](https://github.com/openclaw/openclaw/issues/219678) [Bug]: Control UI: New session device picker leaves excess space around short hostnames `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219660](https://github.com/openclaw/openclaw/issues/219660) [Feature]: Allow GPU opt-in for managed headless Chromium without forcing --disable-gpu `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219238](https://github.com/openclaw/openclaw/issues/219238) [Bug]: Linux uninstall leaves clawdbot-gateway.service enabled and running `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#219654](https://github.com/openclaw/openclaw/issues/219654) iOS one late delivery confirmation can rewrite the rest of the saved chat `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219653](https://github.com/openclaw/openclaw/issues/219653) iOS older pages full of links can disappear from offline chat history `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219636](https://github.com/openclaw/openclaw/issues/219636) iOS a delayed skill activation can overwrite a newer draft `bug` `app: ios` `P2` `clawsweeper:source-repro` 💬1
- [#219634](https://github.com/openclaw/openclaw/issues/219634) iOS Stop can ignore a tap after switching to another running chat `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219626](https://github.com/openclaw/openclaw/issues/219626) iOS offline chat can show only queued messages and omit saved replies `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219610](https://github.com/openclaw/openclaw/issues/219610) iOS loading earlier messages keeps a discarded chat in memory `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219606](https://github.com/openclaw/openclaw/issues/219606) iOS edited chat replies can revert or disappear when the loaded history shrinks `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219605](https://github.com/openclaw/openclaw/issues/219605) iOS a brief app interruption can reevaluate the entire chat transcript `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219588](https://github.com/openclaw/openclaw/issues/219588) iOS copying or previewing an older multipart answer can return only one fragment `bug` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219561](https://github.com/openclaw/openclaw/issues/219561) iOS checking for duplicate live text rebuilds unrelated chat history `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219563](https://github.com/openclaw/openclaw/issues/219563) iOS chat parses a growing reply twice to detect simple text changes `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219551](https://github.com/openclaw/openclaw/issues/219551) iOS chat revisits completed runs on unrelated session updates `enhancement` `app: ios` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#219550](https://github.com/openclaw/openclaw/issues/219550) iOS chat repeats the same run state update for each fragment of a reply `enhancement` `app: ios` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#219530](https://github.com/openclaw/openclaw/issues/219530) Withdrawn: usage-only plugin hook dispatch (no repro available) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#219443](https://github.com/openclaw/openclaw/issues/219443) Gateway requester profile test fails with a device token mismatch on main `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#219528](https://github.com/openclaw/openclaw/issues/219528) [Bug]: WebChat Stop leaves a killed session blocked on cleanup and unable to archive `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#219419](https://github.com/openclaw/openclaw/issues/219419) Scrolling away from a comment pin discards an unsaved edit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219532](https://github.com/openclaw/openclaw/issues/219532) Bug: WhatsApp allowFrom changes require gateway restart for outbound messages `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:other` 💬1
- [#219533](https://github.com/openclaw/openclaw/issues/219533) Restart resume refuses every turn from a path-installed channel plugin since 2026.12.x (requester-source-unavailable), and the refusal never reaches the user `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#219367](https://github.com/openclaw/openclaw/issues/219367) [Bug]: Discord loses queued reply text when the attachment download fails `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#219448](https://github.com/openclaw/openclaw/issues/219448) Runway Gen-4 models incorrectly advertise video editing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219465](https://github.com/openclaw/openclaw/issues/219465) Run-once watchers can execute twice after a cron-expression edit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219417](https://github.com/openclaw/openclaw/issues/219417) Fresh Claude CLI forks lose which screenshots belong to a correction `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219518](https://github.com/openclaw/openclaw/issues/219518) [Feature]: Select Mistral Vibe from the chat model picker `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `impact:auth-provider` 💬1
- [#219453](https://github.com/openclaw/openclaw/issues/219453) Codex /context can credit AGENTS.md when AGENTS.override.md replaced it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219493](https://github.com/openclaw/openclaw/issues/219493) Update failure: global-install-failed (2026.9.3) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#219352](https://github.com/openclaw/openclaw/issues/219352) config patch --replace-path refuses an array-to-object replacement while the Gateway is running `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219425](https://github.com/openclaw/openclaw/issues/219425) [Bug]: agents bind drops the existing default route when explicitly binding both default and a second account `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219289](https://github.com/openclaw/openclaw/issues/219289) Control UI Talk (gateway-relay): delegated reply can be silent after the agent finishes; forced readback also drops the tail of long answers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#219484](https://github.com/openclaw/openclaw/issues/219484) [Bug]: Windows Store Gateway loses recoverable Telegram requester authority after a second restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-info` 💬1
- [#219271](https://github.com/openclaw/openclaw/issues/219271) [Bug]: Config churn invalidates scheduled-operator authority on healthy cron automations and auto-disables them; recovery requires per-agent authenticated re-save `bug` `bug:behavior` `P1` `clawsweeper:no-new-fix-pr` 💬1

#### 🔒 Closed Issues
- [#119720](https://github.com/openclaw/openclaw/issues/119720) Synchronous agent persistence and transcript maintenance block the Gateway event loop at scale
- [#48003](https://github.com/openclaw/openclaw/issues/48003) Steer mode does not inject messages mid-turn for main sessions
- [#205007](https://github.com/openclaw/openclaw/issues/205007) [![Security Review](https://github.com/openclaw/openclaw/actions/workflows/security-review.yml/badge.svg)](https://github.com/openclaw/openclaw/actions/workflows/security-r[![Security Review](https://github.com/openclaw/openclaw/actions/workflows/security-review.yml/badge.svg)]My device is being completely overtaken, can't get into my accounts. Found BSD license GO wrote?Allows people to do the complete take over no consequences no reverse except 1 possible below through Microsoft,the counter to stop it. go1.27.4src/os/exec/lookpath.go lp_windows_test.goread3.golookpath.go // Copyright 2026 The Go Authors. All rights reserved. // Use of this source code is governed by a BSD-style // license that can be found in the LICENSE file.
- [#194664](https://github.com/openclaw/openclaw/issues/194664) [Bug]: Codex protected continuation blocks all follow-ups while session Stop reports no active run (2026.11.1)
- [#203876](https://github.com/openclaw/openclaw/issues/203876) [Bug]: Browser xAI Talk repeatedly cuts off and does not follow up
- [#142922](https://github.com/openclaw/openclaw/issues/142922) Bug: system-agent delegation loses active run authority
- [#89257](https://github.com/openclaw/openclaw/issues/89257) openclaw backup create --verify exits 13, leaves corrupt .tmp archive; verifier also rejects older backup hardlinks
- [#204283](https://github.com/openclaw/openclaw/issues/204283) [Bug]: Discord provider never reaches client init after upgrading to 2026.11.7 when commands.nativeSkills is enabled (silent, health-monitor restart loop)
- [#137907](https://github.com/openclaw/openclaw/issues/137907) [Bug]: Skill security scanner flags prose 'Self-eval (' as critical dynamic code execution
- [#51911](https://github.com/openclaw/openclaw/issues/51911) Anthropic setup-token onboarding path has multiple failure modes (docs gap, credential propagation, multi-agent sync)
- [#141191](https://github.com/openclaw/openclaw/issues/141191) System-expert inference probe rejects documented store SecretRef on `models.providers.*.apiKey` — "Couldn't sign in to zai / No API key found" while normal sessions work
- [#137469](https://github.com/openclaw/openclaw/issues/137469) A failed structured-image hydration throws and kills the whole turn instead of degrading to text, and in a group/channel that failure becomes the silent-reply token — the second, unaddressed defect of #122616
- [#148240](https://github.com/openclaw/openclaw/issues/148240) [Bug]: Side chat loses its direct read-only tool setup on configured gateways
- [#190151](https://github.com/openclaw/openclaw/issues/190151) [Bug]: macOS status menu: "Open session log in Code" does nothing and the Finder fallback is unreachable
- [#190153](https://github.com/openclaw/openclaw/issues/190153) [Bug]: macOS Debug settings: "Attach only" toggle write failures are silent (error erased by the revert; success reported without a marker)
- [#212209](https://github.com/openclaw/openclaw/issues/212209) [Feature]: Let operators turn off agent desktop control without disabling vision or other tools
- [#217293](https://github.com/openclaw/openclaw/issues/217293) [Feature]: Show favicons next to inline links in native iOS chat
- [#217292](https://github.com/openclaw/openclaw/issues/217292) [Bug]: iOS chat looks idle after a project move while work continues
- [#164109](https://github.com/openclaw/openclaw/issues/164109) Telegram token redaction pattern masks Atlassian account IDs in tool results (breaks Jira assignee)
- [#207725](https://github.com/openclaw/openclaw/issues/207725) [Bug]: SQLite backup exceeds session-archiving deadline with per-archive autocommit embedding
- [#208750](https://github.com/openclaw/openclaw/issues/208750) [Bug]: Outbound sends from a group-topic session are copied into agent:main:main as automation-result rows (group topics registered as kind=direct conversations with main as participant)
- [#194819](https://github.com/openclaw/openclaw/issues/194819) [Bug]: DeepSeek recommendedModels still contains a removed id and omits the working default
- [#195927](https://github.com/openclaw/openclaw/issues/195927) Android: phone-to-Wear reply projection discards canonical input_text and output_text blocks
- [#206434](https://github.com/openclaw/openclaw/issues/206434) Cron failure notices say "Cause: unknown" for Codex usage-limit failures and the cooldown runs after them
- [#218749](https://github.com/openclaw/openclaw/issues/218749) [Bug]: Code Mode MCP calls fail with input_contract when an omitted optional parameter has `"default": null` (regression in 2026.12.x)
- [#144885](https://github.com/openclaw/openclaw/issues/144885) [Bug]: Slack DM completion rejects a committed final receipt addressed to the verified conversation ID
- [#199045](https://github.com/openclaw/openclaw/issues/199045) [Bug]: Wide-area discovery silently splits oversized TXT values
- [#199643](https://github.com/openclaw/openclaw/issues/199643) [Bug]: DeepSeek usage loses valid balances when a sibling row is malformed
- [#162075](https://github.com/openclaw/openclaw/issues/162075) [Bug]: macOS hostname drift restart refusal omits supported safe RPC recovery
- [#219420](https://github.com/openclaw/openclaw/issues/219420) [Bug]: skipIfScratchEmpty runs the full agent turn when scratch is null (missing), instead of skipping
- [#199588](https://github.com/openclaw/openclaw/issues/199588) [Feature]: Per-job delivery prefix for cron announce, so a scheduled message carries its origin without relying on the model
- [#219724](https://github.com/openclaw/openclaw/issues/219724) agents.defaults.compaction.model is rejected after its intentional retirement (since v2026.12.9) - no deprecation warning on the still-supporting version
- [#205979](https://github.com/openclaw/openclaw/issues/205979) [Bug]: Usage refresh fails after every internal model run with "Chat history for the requested usage is unavailable"
- [#219584](https://github.com/openclaw/openclaw/issues/219584) iOS opening a chat waits for the previous conversation to unsubscribe
- [#217120](https://github.com/openclaw/openclaw/issues/217120) [Bug]: Update fails at validating with SERVICE_DEFINITION_UNKNOWN on a hand-added IOAccounting=yes in the managed systemd user unit
- [#193281](https://github.com/openclaw/openclaw/issues/193281) Android reconnects with no delay when the Gateway closes right after hello
- [#218556](https://github.com/openclaw/openclaw/issues/218556) [Bug]: One missing active-events row dead-letters every message to a channel; reconciler never repairs it (still on 2026.12.7)
- [#206980](https://github.com/openclaw/openclaw/issues/206980) [Bug]: CLI backend runs never report the serving model while they work (no lifecycle model phase, activeModel stays null)
- [#202915](https://github.com/openclaw/openclaw/issues/202915) [Bug]: FaceTime realtime calls: openclaw_agent_consult is always refused with "Gateway is temporarily unavailable" (consult runs under a released root)
- [#219751](https://github.com/openclaw/openclaw/issues/219751) [Bug]: `agents add` reports “already exists” but clears the deletion journal after a roster restore
- [#210338](https://github.com/openclaw/openclaw/issues/210338) [Bug]: Session list shows the agent default model for sessions routed by channels.modelByChannel
- [#219423](https://github.com/openclaw/openclaw/issues/219423) [Bug]: channels remove deletes the default Telegram account when given a Chinese display name
- [#217326](https://github.com/openclaw/openclaw/issues/217326) [Bug]: Gateway fails to start when the temp directory path is long and `/tmp` is not writable: the socket fallback to `/tmp` is not checked
- [#218400](https://github.com/openclaw/openclaw/issues/218400) [Docs Bug]: Claude ACP authentication troubleshooting omits LiteLLM credentials in user settings
- [#218732](https://github.com/openclaw/openclaw/issues/218732) [Bug]: System agent rejects a single env.vars key in config unset
- [#218695](https://github.com/openclaw/openclaw/issues/218695) Allow non-admin users to install theme-only plugins without broader plugin permissions
- [#218655](https://github.com/openclaw/openclaw/issues/218655) [Feature]: Show pending visitor invitations in the People tab
- [#218559](https://github.com/openclaw/openclaw/issues/218559) [Feature]: Prevent false "PR run failed" email storms and wasted workflow_run jobs from unapproved fork action_required runs
- [#205095](https://github.com/openclaw/openclaw/issues/205095) Docker activation can report SIGTERM exit 143 after Doctor has already reported a final validation error
- [#195776](https://github.com/openclaw/openclaw/issues/195776) fix(ios): VoiceOver skips question option descriptions
- [#198691](https://github.com/openclaw/openclaw/issues/198691) Claude sessions OpenClaw starts on a paired node run under Claude Code's default prompt, with OpenClaw's prompt only appended
- [#216895](https://github.com/openclaw/openclaw/issues/216895) infer audio/video fail with UnresolvedSecretInputError when their section request uses a SecretRef
- [#211472](https://github.com/openclaw/openclaw/issues/211472) [Bug]: Node and browser reconnect delays restart after every short successful connection
- [#182663](https://github.com/openclaw/openclaw/issues/182663) google-meet: Meet's /meet/<code> URL rewrite breaks transcripts, recovery, and audio ownership
- [#203956](https://github.com/openclaw/openclaw/issues/203956) Session observer disables itself with Haiku: model echoes previousDigest.revision, strict ModelDigestSchema rejects it
- [#205032](https://github.com/openclaw/openclaw/issues/205032) [Docs/API]: Distinguish agent memory_search/get from the selected provider Gateway interface
- [#207752](https://github.com/openclaw/openclaw/issues/207752) [Bug]: gateway suspend stays busy on "runtime:worktree-cleanup" for nearly 2 hours
- [#219408](https://github.com/openclaw/openclaw/issues/219408) Bare `gateway install` changes a running Gateway’s custom port
- [#220342](https://github.com/openclaw/openclaw/issues/220342) Cron run storage fails the Kysely and SQLite boundary check
- [#220330](https://github.com/openclaw/openclaw/issues/220330) [Feature]: Add opt-in wait for reply to outbound A2A chat sends
- [#219868](https://github.com/openclaw/openclaw/issues/219868) Simplify CLI session recovery and reply handling
- [#219613](https://github.com/openclaw/openclaw/issues/219613) iOS sending a recalled message directly erases the draft being written
- [#216002](https://github.com/openclaw/openclaw/issues/216002) [Bug]: Native chat loses submitted text after rejection while typing the next draft
- [#219416](https://github.com/openclaw/openclaw/issues/219416) Apple Watch Chat needs a refresh to receive slow /btw answers
- [#220056](https://github.com/openclaw/openclaw/issues/220056) Files browser tests repeat desktop sizing and container cleanup
- [#220051](https://github.com/openclaw/openclaw/issues/220051) Modal browser tests duplicate the setup for the native link menu
- [#219645](https://github.com/openclaw/openclaw/issues/219645) iOS opening the model picker repeatedly scans the catalog for each chat
- [#219811](https://github.com/openclaw/openclaw/issues/219811) iOS: Pull request details stay hidden while checks load
- [#219803](https://github.com/openclaw/openclaw/issues/219803) iOS prepares and discards formatted text when plain chat rows return to view
- [#219800](https://github.com/openclaw/openclaw/issues/219800) iOS repeatedly parses block structure for simple one-line replies
- [#219799](https://github.com/openclaw/openclaw/issues/219799) iOS repeatedly scans Markdown tables and lists for files that cannot be present
- [#219622](https://github.com/openclaw/openclaw/issues/219622) iOS a slow skills request can block available plugin search results
- [#219783](https://github.com/openclaw/openclaw/issues/219783) iOS reads past the visible preview of long chat prompts
- [#219621](https://github.com/openclaw/openclaw/issues/219621) iOS an older session link can take the reader away from the current chat
- [#219632](https://github.com/openclaw/openclaw/issues/219632) iOS voice and Watch requests read past the matching reply
- [#219631](https://github.com/openclaw/openclaw/issues/219631) iOS opening a chat serializes each reaction summary before reading it again
- [#219620](https://github.com/openclaw/openclaw/issues/219620) iOS a rejected model change can restore outdated chat settings
- [#219648](https://github.com/openclaw/openclaw/issues/219648) iOS adding a word to a streaming list rebuilds unchanged earlier items
- [#219599](https://github.com/openclaw/openclaw/issues/219599) iOS a cancelled message can still be sent while chat is preparing a command
- [#219630](https://github.com/openclaw/openclaw/issues/219630) iOS changing the line count of an active edit refreshes unrelated chat history
- [#219780](https://github.com/openclaw/openclaw/issues/219780) iOS Live Activity repeatedly processes the previous reply during tool updates
- [#219810](https://github.com/openclaw/openclaw/issues/219810) A different agent’s global chat update can undo a sidebar rename on iOS
- [#219647](https://github.com/openclaw/openclaw/issues/219647) iOS code examples containing a literal context marker lose blank lines
- [#219635](https://github.com/openclaw/openclaw/issues/219635) iOS a recalled prompt can replace the working draft when it leaves input history
- [#219640](https://github.com/openclaw/openclaw/issues/219640) iOS streaming a reply repeatedly converts the same event text to and from JSON
- [#219573](https://github.com/openclaw/openclaw/issues/219573) iOS a later answer from the same run can pull readers away from an earlier reply
- [#220028](https://github.com/openclaw/openclaw/issues/220028) Media probe tests define the same video sample in two places
- [#219642](https://github.com/openclaw/openclaw/issues/219642) iOS matching repeated questions creates temporary strings for every message block
- [#217464](https://github.com/openclaw/openclaw/issues/217464) [Bug]: "worker task capacity reached" (sessionTranscript pool 128/128) fails chat.metadata/chat.startup during runtime under multi-agent load
- [#217484](https://github.com/openclaw/openclaw/issues/217484) Scheduled Telegram edits can reject a live registration when a prepared turn borrows the Gateway plugin
- [#219619](https://github.com/openclaw/openclaw/issues/219619) iOS a failed chat rename can roll back newer conversation activity
- [#206417](https://github.com/openclaw/openclaw/issues/206417) [Bug]: Telegram progress reposts after a queued follow-up and does not silence preview notifications
- [#219603](https://github.com/openclaw/openclaw/issues/219603) iOS reopening quoted lists and tables parses file labels again
- [#219943](https://github.com/openclaw/openclaw/issues/219943) [Bug]: Telegram upgrade rejects queued former controls as changed update identity
- [#219604](https://github.com/openclaw/openclaw/issues/219604) iOS the Live Activities preview keeps waking while Settings is inactive
- [#219602](https://github.com/openclaw/openclaw/issues/219602) iOS returning to a cached Markdown reply can compare it with many unrelated messages
- [#219595](https://github.com/openclaw/openclaw/issues/219595) iOS retrying the conversation list can refresh session groups twice
- [#219574](https://github.com/openclaw/openclaw/issues/219574) iOS scrolling a live reply repeats the same text visibility checks
- [#219981](https://github.com/openclaw/openclaw/issues/219981) [Bug]: Main chat opens with an empty history after a subagent reports back during Gateway restart recovery
- [#219565](https://github.com/openclaw/openclaw/issues/219565) iOS progress updates refresh unchanged chat rows while reading older replies
- [#219778](https://github.com/openclaw/openclaw/issues/219778) iOS repeatedly scans recent send confirmations when loading chat history
- [#219582](https://github.com/openclaw/openclaw/issues/219582) iOS streaming more text repeatedly parses finished tables and code blocks
- [#219627](https://github.com/openclaw/openclaw/issues/219627) iOS opening a new code block copies the entire source character by character
- [#219571](https://github.com/openclaw/openclaw/issues/219571) iOS an old session list error can mark a healthy conversation offline
- [#219655](https://github.com/openclaw/openclaw/issues/219655) iOS saving recent messages processes the full transcript on every update
- [#219643](https://github.com/openclaw/openclaw/issues/219643) iOS matching CLI progress comments checks ownership of unrelated tool calls
- [#219596](https://github.com/openclaw/openclaw/issues/219596) iOS coloring code in a chat or file preview creates many separate text fragments
- [#219633](https://github.com/openclaw/openclaw/issues/219633) iOS messages without source cards update when unrelated live runs change
- [#219625](https://github.com/openclaw/openclaw/issues/219625) iOS chat reloads queued attachments even when the draft has no room for them
- [#219558](https://github.com/openclaw/openclaw/issues/219558) iOS conversation lists prepare parent lookups even with no active helper
- [#219637](https://github.com/openclaw/openclaw/issues/219637) iOS streamed CLI replies repeatedly process commentary that was already displayed
- [#219608](https://github.com/openclaw/openclaw/issues/219608) iOS a newly typed draft can disappear when it matches a message sent from history
- [#219562](https://github.com/openclaw/openclaw/issues/219562) iOS live comments repeatedly search chat history for the same question
- [#219545](https://github.com/openclaw/openclaw/issues/219545) iOS chat processes the entire session list when another conversation reports progress
- [#219614](https://github.com/openclaw/openclaw/issues/219614) iOS new comments trigger comparisons of chat rows that already carried over unchanged
- [#219601](https://github.com/openclaw/openclaw/issues/219601) iOS chat scans links and tool results even when no web sources are available
- [#219796](https://github.com/openclaw/openclaw/issues/219796) iOS copies loaded messages to find the sender of a linked reply
- [#219586](https://github.com/openclaw/openclaw/issues/219586) iOS scrolling back can stop at an empty or overlapping page of saved messages
- [#219581](https://github.com/openclaw/openclaw/issues/219581) iOS two replies with the same text and time can collapse into one history row
- [#219624](https://github.com/openclaw/openclaw/issues/219624) iOS refreshing unchanged agent profiles rewrites every cached portrait
- [#219646](https://github.com/openclaw/openclaw/issues/219646) iOS opening message actions repeatedly extracts the same reply text
- [#219616](https://github.com/openclaw/openclaw/issues/219616) iOS opening a chat can copy the full history when there are no matching tool results
- [#219579](https://github.com/openclaw/openclaw/issues/219579) iOS a history correction can remove saved rows during an active scroll
- [#219567](https://github.com/openclaw/openclaw/issues/219567) iOS preparing earlier chat messages competes with scrolling
- [#219593](https://github.com/openclaw/openclaw/issues/219593) iOS refreshing an unchanged sidebar writes the same conversations to storage
- [#219782](https://github.com/openclaw/openclaw/issues/219782) iOS checks the same saved message twice when displaying reactions
- [#219576](https://github.com/openclaw/openclaw/issues/219576) iOS chat rechecks the working indicator’s identity on every reply fragment
- [#219808](https://github.com/openclaw/openclaw/issues/219808) iOS can read the same signed text twice to distinguish commentary from a final answer
- [#219791](https://github.com/openclaw/openclaw/issues/219791) iOS continues decoding draft photos after the reader switches chats
- [#219553](https://github.com/openclaw/openclaw/issues/219553) iOS chat refresh makes extra copies of earlier messages
- [#219591](https://github.com/openclaw/openclaw/issues/219591) iOS advancing chat history by one message can rewrite the entire offline window
- [#219607](https://github.com/openclaw/openclaw/issues/219607) iOS streaming updates rebuild the transcript when the same runs are still active
- [#219575](https://github.com/openclaw/openclaw/issues/219575) iOS chat searches the history for reactions on messages that have none
- [#219775](https://github.com/openclaw/openclaw/issues/219775) iOS chat messages reserve memory for source metadata even when it is absent
- [#219638](https://github.com/openclaw/openclaw/issues/219638) iOS mixed replies repeat the same grouping work for each paragraph and tool call
- [#219580](https://github.com/openclaw/openclaw/issues/219580) iOS loading another history page can remove messages already confirmed by a refresh
- [#219569](https://github.com/openclaw/openclaw/issues/219569) iOS a completed chat refresh can keep replaced messages in memory
- [#219590](https://github.com/openclaw/openclaw/issues/219590) iOS switching conversations leaves the previous chat decoding saved messages
- [#219577](https://github.com/openclaw/openclaw/issues/219577) iOS opening ordinary text messages incurs repeated missing field errors
- [#218420](https://github.com/openclaw/openclaw/issues/218420) Skill dependency installs from the managed dir and `skills.load.extraDirs` skip `before_install` and the non-bundled warning
- [#219958](https://github.com/openclaw/openclaw/issues/219958) Windows: gateway fails to start after unclean shutdown — stale lock not validated, no retry; `--force` works as a workaround
- [#219549](https://github.com/openclaw/openclaw/issues/219549) iOS chat reads the same reply text twice per incoming update
- [#219612](https://github.com/openclaw/openclaw/issues/219612) iOS conversations without tool activity still pay the cost of grouping work
- [#219572](https://github.com/openclaw/openclaw/issues/219572) iOS a growing reply causes repeated measurements of earlier paragraphs during scroll
- [#219335](https://github.com/openclaw/openclaw/issues/219335) [Bug]: Code Mode stops a running command when the local agent yields to a helper before receiving its process handle
- [#218091](https://github.com/openclaw/openclaw/issues/218091) `secrets audit` misses plaintext `gateway.controlUi.github.token`, `gateway.remote.edgeAuth` headers and storage encryption passphrases
- [#219364](https://github.com/openclaw/openclaw/issues/219364) Reloading during Edit goal turns a selected person into plain text
- [#219560](https://github.com/openclaw/openclaw/issues/219560) iOS following the latest question repeatedly collects every chat row ID
- [#219557](https://github.com/openclaw/openclaw/issues/219557) iOS chat loses the current line when older messages change how a reply is grouped
- [#219556](https://github.com/openclaw/openclaw/issues/219556) iOS chat calculates spacing for every row on each list update
- [#219554](https://github.com/openclaw/openclaw/issues/219554) iOS finishing a direct reply regroups the entire conversation
- [#219752](https://github.com/openclaw/openclaw/issues/219752) [Bug]: Retrying config.set during a deferred channel reload stalls both writes for five minutes
- [#219641](https://github.com/openclaw/openclaw/issues/219641) iOS unrelated default settings can trigger work on chat reactions
- [#219644](https://github.com/openclaw/openclaw/issues/219644) iOS a large chat attachment can fail to save despite sufficient cache space
- [#219542](https://github.com/openclaw/openclaw/issues/219542) iOS sidebar repeatedly looks up the main conversation to show one activity badge
- [#219547](https://github.com/openclaw/openclaw/issues/219547) iOS chat repeatedly searches an entire multipart reply for its final answer
- [#219589](https://github.com/openclaw/openclaw/issues/219589) iOS saving an older chat page sorts cached message contents that are not needed
- [#219555](https://github.com/openclaw/openclaw/issues/219555) iOS chat closes expanded reply details when the next question is sent
- [#219548](https://github.com/openclaw/openclaw/issues/219548) iOS chat can lose the reader’s place when a model warning appears
- [#219568](https://github.com/openclaw/openclaw/issues/219568) iOS switching chats during Send can lose a message before it reaches the queue
- [#219564](https://github.com/openclaw/openclaw/issues/219564) iOS opening highlighted code again recounts every line
- [#219552](https://github.com/openclaw/openclaw/issues/219552) iOS chat can show removed messages again after retrying a history request
- [#219543](https://github.com/openclaw/openclaw/issues/219543) iOS chat checks messages that cannot match an incoming progress update
- [#219544](https://github.com/openclaw/openclaw/issues/219544) iOS chat snaps back to the latest reply on the first scroll after reopening
- [#217310](https://github.com/openclaw/openclaw/issues/217310) [Bug]: Event automation with an unknown source or unreadable mcp-events options saves without error and never subscribes
- [#217608](https://github.com/openclaw/openclaw/issues/217608) [Bug]: Codex scribe checkpoints omit listing activity and requeue fully reviewed conversations
- [#206087](https://github.com/openclaw/openclaw/issues/206087) [Bug]: Discord never sends the transcript echo for voice messages in DMs or mention-gated channels
- [#206652](https://github.com/openclaw/openclaw/issues/206652) [Bug]: Android microphone permission help for dictation and voice notes expires after 20 seconds
- [#207095](https://github.com/openclaw/openclaw/issues/207095) [Bug]: Nested subagent's final answer is never delivered when its yielded grandchildren finish in separate partitions (already_pending → "end this turn normally" finalizes the task early) (2026.11.10)
- [#200599](https://github.com/openclaw/openclaw/issues/200599) Codex harness: allow removing web_search from one agent without forcing a restricted turn
- [#211456](https://github.com/openclaw/openclaw/issues/211456) xAI Responses costs ignore the provider-reported bill
- [#219659](https://github.com/openclaw/openclaw/issues/219659) Control UI: model fallback notices show the requested speed next to the reason
- [#218540](https://github.com/openclaw/openclaw/issues/218540) Control UI shows a stray command after an already delivered reply
- [#216194](https://github.com/openclaw/openclaw/issues/216194) [Docs Bug]: MCP registry docs omit several mcp add and mcp configure options
- [#204146](https://github.com/openclaw/openclaw/issues/204146) [Bug]: Git release launcher conversion leaves the managed profile CLI on the old checkout
- [#219290](https://github.com/openclaw/openclaw/issues/219290) Embedded agent end: bare MCP_AUTHORIZATION_UNAVAILABLE is unclassified and hides retry guidance
- [#193958](https://github.com/openclaw/openclaw/issues/193958) [Bug]: Reminder guard appends "I did not schedule a reminder" even after a successful `automations` add (claude-cli / MCP tool path)
- [#219530](https://github.com/openclaw/openclaw/issues/219530) Withdrawn: usage-only plugin hook dispatch (no repro available)
- [#203958](https://github.com/openclaw/openclaw/issues/203958) [Bug]: Telegram DM topics: session keeps placeholder name after auto-rename
- [#217163](https://github.com/openclaw/openclaw/issues/217163) [Bug]: iOS keyboard dismissal starts at the keyboard’s top edge instead of the composer’s
- [#219443](https://github.com/openclaw/openclaw/issues/219443) Gateway requester profile test fails with a device token mismatch on main
- [#219448](https://github.com/openclaw/openclaw/issues/219448) Runway Gen-4 models incorrectly advertise video editing
- [#218248](https://github.com/openclaw/openclaw/issues/218248) Fork from here silently drops an accepted 6 MiB PDF
- [#209850](https://github.com/openclaw/openclaw/issues/209850) [Bug]: Plugin WebSocket upgrade disconnects without an HTTP status when the handler throws
- [#218236](https://github.com/openclaw/openclaw/issues/218236) agent --local can exit successfully after its timeout while waiting for a yielded exec
- [#219352](https://github.com/openclaw/openclaw/issues/219352) config patch --replace-path refuses an array-to-object replacement while the Gateway is running
- [#217571](https://github.com/openclaw/openclaw/issues/217571) [Bug]: Agent picker misses unread Home replies after switching agents in Control UI

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 271,322 · **Open issues:** 55,643 · **Last push:** <1h ago

On December 13, 2026, Hermes Agent released v1.0.3 and its canary version canary.20261213T065224Z-v1.0.3, following the previous days’ release which consolidated approximately 372 pull requests. Key enhancements in v1.0.3 include various stability improvements across all supported platforms, such as desktop apps and the Microsoft Store. Notable merged features include a new on/off Dictate switch for live transcription and a fix for configuration issues related to home directories not functioning in container mode. However, the introduction of several new issues listed, including a critical bug concerning GPT-Live session appending failures, indicates ongoing challenges in the system's robustness.

#### 🚀 New Releases
- [canary.20261213T065224Z-v1.0.3](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261213T065224Z-v1.0.3) Hermes Agent canary canary.20261213T065224Z-v1.0.3
- [v1.0.3](https://github.com/nousresearch/hermes-agent/releases/tag/v1.0.3) Hermes Agent v1.0.3
- [canary.20261212T203744Z-v1.0.3](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261212T203744Z-v1.0.3) Hermes Agent canary canary.20261212T203744Z-v1.0.3

#### ✅ Merged PRs
- [#169150](https://github.com/NousResearch/hermes-agent/pull/169150) fix(config): a home spelled through a file is not in container mode
- [#169124](https://github.com/NousResearch/hermes-agent/pull/169124) feat(desktop): Dictate is a simple on/off switch with live words; Talk hands the mic off

#### 🐛 New Issues
- [#168875](https://github.com/NousResearch/hermes-agent/issues/168875) GPT-Live on ChatGPT subscription: appends rejected (needs session/delegation.context.append wire) `type/bug` `tool/delegate` `tool/tts` `provider/openai` 💬7
- [#168888](https://github.com/NousResearch/hermes-agent/issues/168888) Peer-route member dispatch cannot carry attachments — images undeliverable (attachments: false), and the refusal is logged nowhere `type/bug` `comp/gateway` `P2` `comp/tui-gateway` 💬3
- [#168923](https://github.com/NousResearch/hermes-agent/issues/168923) llm.oneshot ignores auxiliary.<task>.enabled: false `type/bug` `comp/agent` `area/config` `P3` 💬2
- [#169128](https://github.com/NousResearch/hermes-agent/issues/169128) Gateway crash masks state.db corruption: 'launch session authority cannot be removed' overwrites StateDbCorruptError `type/bug` `comp/gateway` `P2` `area/sessions` 💬1
- [#169095](https://github.com/NousResearch/hermes-agent/issues/169095) [Bug][Desktop]: clicking "Confirm and Continue" on a clarify card can silently drop the answer — card shows submitted state while the lock request is never sent, turn later reports timed_out/unanswered `type/bug` `P2` `comp/desktop` `area/profiles` 💬1
- [#169153](https://github.com/NousResearch/hermes-agent/issues/169153) [Bug]: Session appends fail with disk I/O error when messages_fts is corrupt, but Hermes health checks report the database is clean `type/bug` `comp/gateway` `P2` `area/sessions`
- [#169154](https://github.com/NousResearch/hermes-agent/issues/169154) [Bug]: session.title is declared in gateway RPC contracts but never registered in GatewaySessionControls.handlers() `type/bug` `comp/gateway` `P2` `area/sessions`
- [#169151](https://github.com/NousResearch/hermes-agent/issues/169151) Session auto-prune deleted 51 sessions on first start after upgrade, with `sessions.auto_prune` never configured `type/bug` `comp/cli` `area/config` `P2`
- [#169146](https://github.com/NousResearch/hermes-agent/issues/169146) [Bug]: Windows: `hermes update` cold-starts the gateway even when the `Hermes_Gateway` Scheduled Task is disabled `type/bug` `comp/cli` `P2` `area/install-update`
- [#169145](https://github.com/NousResearch/hermes-agent/issues/169145) [Bug] Desktop v1.0.3 (8299) MSIX missing icudtl.dat/locales — fails to start with 'Invalid file descriptor to ICU data received' `type/bug` `P2` `comp/desktop` `os/windows`
- [#169144](https://github.com/NousResearch/hermes-agent/issues/169144) cron bot-chat deliveries with MEDIA: tags never render attachments (delivered as user-role turns; clients parse MEDIA only in assistant messages) `type/bug` `comp/cron` `P2`
- [#169142](https://github.com/NousResearch/hermes-agent/issues/169142) [Bug]: plugin update check/auto-apply runs on the heartbeat thread: a slow re-pin stops updated_at, gets the gateway restarted, and the unstamped check re-runs on every start (restart loop) `type/bug` `comp/gateway` `P2`
- [#169136](https://github.com/NousResearch/hermes-agent/issues/169136) [Bug]: update's multiplex migration deletes hermes-gateway.service as a named profile's unit, then fails to restart the default through it; host left with no gateway unit `type/bug` `comp/cli` `P2` `area/install-update`
- [#169134](https://github.com/NousResearch/hermes-agent/issues/169134) [Feature]: Desktop — option to keep the Sessions sidebar visible while Inbox / Routines / other pages are open `type/feature` `tool/file` `area/config` `P3`
- [#169131](https://github.com/NousResearch/hermes-agent/issues/169131) Desktop: Retry/Regenerate/Edit of a turn with a pasted or dropped image sends "![name](blob:file:///…)" as prompt text and drops the image `type/bug` `P2` `comp/desktop` `desktop/chat`
- [#169098](https://github.com/NousResearch/hermes-agent/issues/169098) [Bug]: Desktop: unsent draft in a gateway group chat is lost when switching to another chat `type/bug` `P2` `comp/desktop` `desktop/chat`
- [#169094](https://github.com/NousResearch/hermes-agent/issues/169094) [Feature]: Filter the Skills catalog by lock state `type/feature` `tool/skills` `P3` `comp/desktop`
- [#169088](https://github.com/NousResearch/hermes-agent/issues/169088) [Feature]: Strata engine integration via plugin / Local Models extension points `type/feature` `area/config` `P3` `comp/desktop`
- [#169082](https://github.com/NousResearch/hermes-agent/issues/169082) [Bug] Windows: HERMES_DESKTOP_IGNORE_EXISTING=1 + remote gateway makes the forced-local dial hand off to hermes-setup --update on every launch, bypassing the first-run choice `type/bug` `area/config` `P3` `comp/desktop`
- [#169076](https://github.com/NousResearch/hermes-agent/issues/169076) [Bug]: clarify over ACP has no free-text Other option `type/bug` `comp/acp` `P2`
- [#169068](https://github.com/NousResearch/hermes-agent/issues/169068) [Feature]: Use prebuilt Dashboard and Webapp bundles for release updates `type/feature` `comp/cli` `P3` `comp/dashboard`

#### 🔒 Closed Issues
- [#164760](https://github.com/NousResearch/hermes-agent/issues/164760) A stale absolute CLI override (process_command_env_vars, e.g. CLAUDE_SUBSCRIPTION_DIRECTSDK_COMMAND) hard-fails every external-process turn instead of falling back to PATH
- [#166755](https://github.com/NousResearch/hermes-agent/issues/166755) [Bug]: model picker reports external-process plugin providers as authenticated when their CLI is logged out
- [#157305](https://github.com/NousResearch/hermes-agent/issues/157305) [Bug]: Exception from a provider's create_client() at agent init bypasses fallback_providers

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,766 · **Open issues:** 12,337 · **Last push:** <1h ago

On December 13, 2026, there were no new releases for vLLM; however, several significant pull requests were merged, enhancing the KV Offload functionality. Noteworthy changes include enhancements to CPU-tier KV hint action outcome tracking and optimizations to remove store copies from the host critical path. Important bug fixes addressed issues such as matching HiSparse's KV layout for non-MLA models and preventing zero-hit lookups from hanging onto pending commits. Among the newly reported issues, the most prominent concern is the bug related to `--decode-context-parallel-size 2` crashing during startup when using the online `--quantization fp8` option.

#### ✅ Merged PRs
- [#73369](https://github.com/vllm-project/vllm/pull/73369) [KV Offload] Count CPU-tier KV hint action outcomes
- [#71301](https://github.com/vllm-project/vllm/pull/71301) [Perf][KV Offload] Take store copies off the host critical path
- [#56928](https://github.com/vllm-project/vllm/pull/56928) [Bugfix][KV Offload] Derive the namespace cache dtype from the KV cache specs
- [#73213](https://github.com/vllm-project/vllm/pull/73213) [Bugfix][KV Offload] Match HiSparse's KV layout for non-MLA models in OffloadingConnector
- [#73351](https://github.com/vllm-project/vllm/pull/73351) [Bugfix][KV Offload] Release prior pending commit when lookup returns zero hits
- [#73321](https://github.com/vllm-project/vllm/pull/73321) [KV Cache] Revert #67941: refuse mixed page sizes in a multi-group layer-compact layout
- [#54240](https://github.com/vllm-project/vllm/pull/54240) [KV Connector] Support piecewise prefix loading in MultiConnector
- [#73919](https://github.com/vllm-project/vllm/pull/73919) [Bugfix][EC] Fix KeyError when a filesystem read lands after an encoder cache reset
- [#71778](https://github.com/vllm-project/vllm/pull/71778) [ROCm][Muse Spark] Monokernel: compile launchers once, fail-stop on peer timeouts, lower HM / HA fixed costs
- [#68970](https://github.com/vllm-project/vllm/pull/68970) [Bugfix][Model] Skip unbuilt indexer weights in DeepseekV32Model loaders
- [#73381](https://github.com/vllm-project/vllm/pull/73381) [CI][CPU] Avoid deferred PP sampled-token broadcast deadlocks
- [#73945](https://github.com/vllm-project/vllm/pull/73945) [CI] Limit GPU memory requested by the multimodal OOV logprobs test
- [#69488](https://github.com/vllm-project/vllm/pull/69488) [Feature] Batch invariance for the Qwen GatedDeltaNet (GDN_ATTN) layers
- [#71547](https://github.com/vllm-project/vllm/pull/71547) [Bugfix][EC] Count load completion reports from every Ray rank
- [#71548](https://github.com/vllm-project/vllm/pull/71548) [Bugfix][EC] Fall back when a remote encoding exceeds the CPU region
- [#73517](https://github.com/vllm-project/vllm/pull/73517) [Kernel] Remove gptq_gemm and ExllamaLinearKernel
- [#66944](https://github.com/vllm-project/vllm/pull/66944) [Bugfix][RL] Stop sparse weight patches from storing NaN markers
- [#73753](https://github.com/vllm-project/vllm/pull/73753) [Refactor][KV Connector][Mooncake] Register Store tensors in local layer order
- [#61283](https://github.com/vllm-project/vllm/pull/61283) [Build] Tag wheels cp311-abi3 and look up release wheel URLs in install docs
- [#73394](https://github.com/vllm-project/vllm/pull/73394) [Bugfix][Frontend] Keep the DP rank on Whisper temperature fallback requests
- [#73426](https://github.com/vllm-project/vllm/pull/73426) [Model][Spec Decode] ZAYA1.5-8B-Diffusion: single- and double-forward self-speculative decoding
- [#68878](https://github.com/vllm-project/vllm/pull/68878) [Model] Add Kanana-2-v-decide to structured decisions
- [#70304](https://github.com/vllm-project/vllm/pull/70304) [Bugfix][Parser] Return 400 for malformed Cohere tool schemas

#### 🐛 New Issues
- [#73859](https://github.com/vllm-project/vllm/issues/73859) [Tracking] HiSparse + KV offloading for hybrid models 💬3
- [#73929](https://github.com/vllm-project/vllm/issues/73929) [Bug]: `--decode-context-parallel-size 2` with online `--quantization fp8` crashes at start-up: `SymmetricMemory does not support device type meta` (MLA DCP query-gather workspace on the meta device) `quantization` 💬2
- [#73940](https://github.com/vllm-project/vllm/issues/73940) [Bug]: Non-streaming `/v1/chat/completions/derender` rejects a `/inference/v1/generate` answer aborted before its first token (HTTP 400 "choice 0 has empty or null token_ids") `bug` 💬1
- [#73908](https://github.com/vllm-project/vllm/issues/73908) [Bug]: HunyuanA13BToolParser corrupts or truncates multi-tool streaming arguments `tool-calling` 💬1
- [#73876](https://github.com/vllm-project/vllm/issues/73876) [Bug]: [InferHunt] Outlines regex validator `_prefix_needs_context` falsely rejects valid zero-max repetitions (`{0}`, `{0,0}`, `{0,0}?`) containing anchors `structured-output` 💬1
- [#73882](https://github.com/vllm-project/vllm/issues/73882) [Bug]: Cohere ASR feature extractor draws dither from a single shared generator, so output depends on batch composition and request order `cohere` 💬1
- [#73872](https://github.com/vllm-project/vllm/issues/73872) [Bug]: DeepSeek-V4.1 (deepseek_v41) parser leaks orphan DSML closing/parameter tags into content with finish_reason="stop" `tool-calling` `deepseek` 💬1
- [#73864](https://github.com/vllm-project/vllm/issues/73864) [Bug]: KV budget is a residual, so a step transient the profiler cannot run silently shrinks the pool and OOMs the first wide prefill 💬1
- [#74002](https://github.com/vllm-project/vllm/issues/74002) [Bug]: compute_token_logprobs assumes unit inner stride on logits and token_ids, silently returning wrong logprobs on strided views
- [#74001](https://github.com/vllm-project/vllm/issues/74001) [Bug]: cutlass_w4a8_mm silently returns wrong output on strided views and triggers sticky cudaErrorIllegalInstruction on unaligned slices `quantization`
- [#73997](https://github.com/vllm-project/vllm/issues/73997) [Performance]: HiSparse `_finish_mirror_phase` host sync is a large share of the decode step on fast single-stream decode
- [#73998](https://github.com/vllm-project/vllm/issues/73998) [Performance]: GDN `update_block_table` takes a much larger share of the decode step under HiSparse (56 KV cache groups vs 6)
- [#73969](https://github.com/vllm-project/vllm/issues/73969) [Bug]: NIXL push with DCP > 1 and speculative lookahead writes P's KV into D's blocks shifted by one (`get_block_ids_for_computed_tokens` clips by the per-rank block size) `bug` `kv-connector`
- [#73965](https://github.com/vllm-project/vllm/issues/73965) [Bug]: HF3FS misses reusable KV blocks when the local prefix is absent from storage `bug`
- [#73964](https://github.com/vllm-project/vllm/issues/73964) [Bug]: [InferHunt] Inkling renderers omit assistant refusal text when message content is absent `inkling`
- [#73963](https://github.com/vllm-project/vllm/issues/73963) [Bug]: [InferHunt] Harmony drops explicit developer messages when system-instruction mode is enabled `tool-calling` `gpt-oss`
- [#73962](https://github.com/vllm-project/vllm/issues/73962) [Bug]: [InferHunt] Ergo renderer omits assistant refusal text when chat history has empty content
- [#73961](https://github.com/vllm-project/vllm/issues/73961) [Bug]: [InferHunt] Structured output misclassifies Lark grammars containing the literal `::=` as EBNF `structured-output`
- [#73960](https://github.com/vllm-project/vllm/issues/73960) [Bug]: [InferHunt] Gemma 4 tool parser silently drops hyphenated and dotted function names `tool-calling`
- [#73959](https://github.com/vllm-project/vllm/issues/73959) [Bug]: [InferHunt] Kimi K3 find_reasoning_end misses implicit response-channel exits `tool-calling` `kimi`
- [#73958](https://github.com/vllm-project/vllm/issues/73958) [Bug]: [InferHunt] Jina ranking incorrectly splits a scalar string into document and query characters
- [#73957](https://github.com/vllm-project/vllm/issues/73957) [Bug]: [InferHunt] Beam parser raises AttributeError for named custom tools in the Responses API `tool-calling`
- [#73956](https://github.com/vllm-project/vllm/issues/73956) [Bug]: [InferHunt] Llama 4 non-streaming Pythonic parser rejects tool names and first keyword arguments beginning with `_` `tool-calling` `llama`
- [#73955](https://github.com/vllm-project/vllm/issues/73955) [Bug]: [InferHunt] Hermes streaming parser mistakes a nested argument named `name` for the tool name `tool-calling`
- [#73949](https://github.com/vllm-project/vllm/issues/73949) [Bug]: bench serve drops streaming latency percentiles with --skip-tokenizer-init
- [#73947](https://github.com/vllm-project/vllm/issues/73947) [Bug]: gRPC server and run-batch log hf_token and api_key in plain text
- [#73942](https://github.com/vllm-project/vllm/issues/73942) [Performance]: Transcription audio decoding is ~26x slower since `auto` prefers torchcodec, capping STT request rate
- [#73922](https://github.com/vllm-project/vllm/issues/73922) [Bug]: DCP 2 + ngram spec decode + TRITON_MLA: wrong tokens (repeated draft tokens) even with --enforce-eager; with CUDA graphs it fails at start (max_query_len <= reorder_batch_threshold)
- [#73920](https://github.com/vllm-project/vllm/issues/73920) [Bug]: PoolsideV1ToolParser streaming emits empty tool name when <tool_call> is followed by a leading newline `tool-calling`
- [#73917](https://github.com/vllm-project/vllm/issues/73917) [Bug]: FunctionGemmaToolParser streaming duplicates buffered tag prefix across chunks, truncating JSON arguments `tool-calling`
- [#73916](https://github.com/vllm-project/vllm/issues/73916) [Bug][EC] `ECTieringConnector`'s filesystem tier keeps serving encoder outputs computed before `reset_encoder_cache`
- [#73914](https://github.com/vllm-project/vllm/issues/73914) [Bug]: Structured decisions on Qwen4: lettered (choice) reads land on almost no label mass because the reply opens with "**" `qwen`
- [#73912](https://github.com/vllm-project/vllm/issues/73912) [Bug]: Olmo3ReasoningParser drops trailing tag-substring tokens and corrupts literal </think> in streaming mode `tool-calling`
- [#73910](https://github.com/vllm-project/vllm/issues/73910) [Bug]: Internlm2ToolParser.extract_tool_calls missing return statement allows unregistered tool calls `tool-calling`
- [#73898](https://github.com/vllm-project/vllm/issues/73898) [Bug]: Two servers sharing a GPU through CUDA MPS both stop; core dumps show a few blocks of one kernel spinning in its cross-block lock (GB10)
- [#73902](https://github.com/vllm-project/vllm/issues/73902) [Bug] OffloadingConnector: a connector lookup that defers (returns None) is retried every scheduler step with no bound — a permanent defer condition parks the request indefinitely `scheduler`
- [#73893](https://github.com/vllm-project/vllm/issues/73893) [Bug]: float32 RoPE cos/sin cache drifts up to 3.9 deg at 1M context
- [#73875](https://github.com/vllm-project/vllm/issues/73875) [Bug]: [InferHunt] OnlineQuantizationConfig.unmatched_target_patterns falsely reports required sibling shard patterns of fused layers as having "no effect" `quantization`
- [#73866](https://github.com/vllm-project/vllm/issues/73866) [Bug]: CPU MoE top-k softmax weights can sum to more than one in BF16
- [#73857](https://github.com/vllm-project/vllm/issues/73857) [Bug]: KV budget is a residual, so a step transient the profiler cannot run silently shrinks the pool and OOMs the first wide prefill
- [#73860](https://github.com/vllm-project/vllm/issues/73860) [Bug]: `vllm collect-env` prints Azure storage keys `bug`
- [#73838](https://github.com/vllm-project/vllm/issues/73838) [Bug]: Online beam search drops cached_tokens on prefix cache hits `bug` `kv-cache-manager`

#### 🔒 Closed Issues
- [#49413](https://github.com/vllm-project/vllm/issues/49413) [RFC]: KV offload event path refactor — provenance-carrying events and key-only removals
- [#48752](https://github.com/vllm-project/vllm/issues/48752) [Bug]: sample_tokens RPC timeout with GLM-5.2-FP8 + DSpark speculative decoding, TP=8 across 2 nodes (Blackwell GB200)
- [#49538](https://github.com/vllm-project/vllm/issues/49538) [Feature]: Real-time request-queue signal (NUM_REQUESTS_RUNNING/WAITING) for external routers
- [#49411](https://github.com/vllm-project/vllm/issues/49411) [RFC] [Feature] [Experimental] Support GigaToken Accelerated Tokenizer Mode
- [#49927](https://github.com/vllm-project/vllm/issues/49927) [Perf] #48137 costs ~10.6% spec-decode acceptance and #48660 shifts output distributions on DeepSeek-V4-Flash — isolated via #48660-only arm on a production 2-node deployment
- [#49614](https://github.com/vllm-project/vllm/issues/49614) [Bug]: DFlash 推理效率异常
- [#49533](https://github.com/vllm-project/vllm/issues/49533) [Feature]: Support for Responses API `/v1/responses/input_tokens`
- [#48723](https://github.com/vllm-project/vllm/issues/48723) [Bug]: [ROCm][gfx1201] AITER update in v0.25.0 generates unified-attention kernel exceeding LDS limit
- [#49360](https://github.com/vllm-project/vllm/issues/49360) [Bug]: `MooncakeStoreConnector` KV Offload hangs the vLLM engine on a GDN model (`Qwen3.6-35B-A3B`)
- [#48732](https://github.com/vllm-project/vllm/issues/48732) [Performance]: Qwen3-Omni MoE decode 3-6x slower on RTX 5090 (sm_120) — no fused-MoE tuned configs for GeForce Blackwell
- [#68919](https://github.com/vllm-project/vllm/issues/68919) [Bug][ROCm] GLM-5.3 with `index_topk_freq` > 1 dies at load in the AMD DeepSeek V3.2 loader: `KeyError 'layers.14.self_attn.indexer.k_norm.weight'` (v0.31.0 to v0.34.0)
- [#49589](https://github.com/vllm-project/vllm/issues/49589) [Bug]: if passed temperature=0.0 there is no output of its value in telemetry span
- [#49370](https://github.com/vllm-project/vllm/issues/49370) [Usage]: DeepSeek-V4-Flash on single B300 — auto-enabled VLLM_USE_BREAKABLE_CUDAGRAPH caps throughput (disabling gives ~1.6x); is it safe, and is torch.compile support planned?
- [#49076](https://github.com/vllm-project/vllm/issues/49076) [Bug]: --linear-backend=flashinfer_b12x crashes on Qwen3.6-35B-A3B-NVFP4 — no kernel for FP8-quantized GDN QKVZ layer
- [#49031](https://github.com/vllm-project/vllm/issues/49031) [Bug]: FlashInfer B12x W4A16 runtime repacking retains original and packed MoE weights, causing startup OOM
- [#48786](https://github.com/vllm-project/vllm/issues/48786) [Bug]: Qwen3.5-35B FP8 kv cache is slower than BF16 kv cache on SM90 (Hopper)
- [#49616](https://github.com/vllm-project/vllm/issues/49616) [Bug]: Suspected RMSNorm precision regression after 225936a causes NGRAM/target token divergence for Qwen3-VL
- [#49594](https://github.com/vllm-project/vllm/issues/49594) [Bug]: deadlock / hang with GLM-5.2-FP8 EP+DP on GB200 - with ablation table
- [#49537](https://github.com/vllm-project/vllm/issues/49537) [Feature] Support KV-cache events & KV-transfer for hybrid-attention models
- [#49475](https://github.com/vllm-project/vllm/issues/49475) [Bug]: Failed to run RedHatAI/gemma-4-31B-it-speculator.dspark
- [#48744](https://github.com/vllm-project/vllm/issues/48744) [Bug]: Gemma-4-26B-A4B-it MoE fails to deploy on XPU backend (vLLM v0.21.0)
- [#49630](https://github.com/vllm-project/vllm/issues/49630) [Feature]: Integration of HieraSparse N:M Semi-Structured Sparse KV Cache Attention
- [#49559](https://github.com/vllm-project/vllm/issues/49559) [Bug]: QWEN 3.6-35Ba3B+DFlash (Train by Speculator) when vllm0.25.1 use V2, the acceptance rate is 0%.
- [#49556](https://github.com/vllm-project/vllm/issues/49556) [Bug]: In-tree fallback LMCache adapter does not propagate retrieve failures to the engine
- [#49552](https://github.com/vllm-project/vllm/issues/49552) [Bug]: MTP draft model ignores checkpoint per-layer quantization config (block_name_to_quantize mapped inconsistently vs target)
- [#49530](https://github.com/vllm-project/vllm/issues/49530) [Feature]: Make PG_WAIT_TIMEOUT configurable via environment variable
- [#49527](https://github.com/vllm-project/vllm/issues/49527) [Feature]: Make Ray placement group strategy configurable via VLLM_RAY_PG_STRATEGY
- [#49463](https://github.com/vllm-project/vllm/issues/49463) [Bug]: BatchPrefillWithPagedKVCache failed with error invalid argument
- [#49404](https://github.com/vllm-project/vllm/issues/49404) [Feature]: enhance pcp with vllm
- [#49368](https://github.com/vllm-project/vllm/issues/49368) [Bug]: GLM-4.1V fails to start at tensor-parallel size 32 — vision tower head-count mismatch
- [#70219](https://github.com/vllm-project/vllm/issues/70219) [Bug]: Cohere tool parser returns HTTP 500 for a malformed tool schema that should be HTTP 400
- [#56894](https://github.com/vllm-project/vllm/issues/56894) [KV Offload] Offload namespace records a different cache_dtype depending on the executor, so a TP1 MLA engine never shares blocks with mp engines
- [#73206](https://github.com/vllm-project/vllm/issues/73206) [Bug]: [KV Offload] HiSparse + OffloadingConnector refuses to start on non-MLA models: KV cache layout mismatch (BLHNC vs BLNHC)
- [#73908](https://github.com/vllm-project/vllm/issues/73908) [Bug]: HunyuanA13BToolParser corrupts or truncates multi-tool streaming arguments
- [#73864](https://github.com/vllm-project/vllm/issues/73864) [Bug]: KV budget is a residual, so a step transient the profiler cannot run silently shrinks the pool and OOMs the first wide prefill
- [#65121](https://github.com/vllm-project/vllm/issues/65121) [RFC]: DBO with the allgather_reducescatter all2all backend on CUDA
- [#64440](https://github.com/vllm-project/vllm/issues/64440) [Feature]: [MRV2][DBO] Scoped eager decode overlap with attention-only LoRA
- [#64353](https://github.com/vllm-project/vllm/issues/64353) [Feature]: [MRV2][DBO] Select bounded active microbatch counts within a fixed capacity
- [#64351](https://github.com/vllm-project/vllm/issues/64351) [Feature]: Compose PCP partitioning with DBO microbatches in MRV2 (eager PCP2 × DP2)
- [#64354](https://github.com/vllm-project/vllm/issues/64354) [Feature]: Stage-local CUDA Graph DBO with pipeline parallelism in MRV2
- [#65119](https://github.com/vllm-project/vllm/issues/65119) [RFC]: DBO for the MTP/EAGLE drafter forward in Model Runner V2
- [#64334](https://github.com/vllm-project/vllm/issues/64334) [Feature]: Stage-local eager DBO with pipeline parallelism in MRV2
- [#64439](https://github.com/vllm-project/vllm/issues/64439) [Feature]: [MRV2][DBO] Scoped eager decode overlap for hybrid attention/recurrent MoE models

### SGLang (`sgl-project/sglang`)

**Stars:** 39,782 · **Open issues:** 8,548 · **Last push:** <1h ago

On December 13, 2026, SGLang saw no new releases, but several key developments were made with merged pull requests. Notably, the merged PR #56165 fixed the GPU image preprocessing for Kimi-K2.5/K3 on ROCm, while #57502 ensured the tokenizer handle loop correctly starts before routed pause and continue control requests. Additionally, significant performance enhancements were introduced in #54663 with the addition of shared-expert DWDP functionality on pure-TP prefill. Among the numerous bug reports, the issue #57611 stands out, highlighting a non-streaming parser in Cohere Command 4 that silently drops subsequent action blocks, which could impact operational reliability.

#### ✅ Merged PRs
- [#56165](https://github.com/sgl-project/sglang/pull/56165) [Fix] VLM: Keep Kimi-K2.5/K3 image preprocessing on the GPU on ROCm
- [#57502](https://github.com/sgl-project/sglang/pull/57502) [Fix] tokenizer: Ensure handle loop starts before routed pause/continue control requests
- [#54178](https://github.com/sgl-project/sglang/pull/54178) [Feat] [AMD] dsa: Add MXFP4 latent KV encoder and Triton sparse MLA readers
- [#54663](https://github.com/sgl-project/sglang/pull/54663) [Perf] kimi-k3: Add --shared-experts-dwdp-size for shared-expert DWDP on pure-TP prefill
- [#57640](https://github.com/sgl-project/sglang/pull/57640) [Refactor] server-args: Deprecate --enable-shared-experts-attn-tp in favor of --shared-experts-tp-size
- [#56573](https://github.com/sgl-project/sglang/pull/56573) [Perf] [NVIDIA] moe: Add H20 Triton 3.8.0 MoE configs for Qwen4-35B-A3B (FP8 TP1/2/4, BF16 TP2/4)
- [#55304](https://github.com/sgl-project/sglang/pull/55304) [Feat] cuda_graph: Capture MLA prefill graphs up to chunked_prefill_size under post-capture KV sizing (3/6)
- [#57484](https://github.com/sgl-project/sglang/pull/57484) [Fix] [NPU] deterministic: Align flash attention import with renamed operator package
- [#57598](https://github.com/sgl-project/sglang/pull/57598) [Refactor] benchmark: Print results from row tables, read /server_info through one helper, and share the stream parsing
- [#52625](https://github.com/sgl-project/sglang/pull/52625) [Perf] [NVIDIA] nemotron_decision: Speed up packed reads on Blackwell
- [#49283](https://github.com/sgl-project/sglang/pull/49283) [Perf] [AMD] deepseek-v4.1: Run the closed mHC seams through Mega-mHC in prefill
- [#51884](https://github.com/sgl-project/sglang/pull/51884) [Fix] gemma4: Scope FA4 image masks to sliding-window layers
- [#55303](https://github.com/sgl-project/sglang/pull/55303) [Feat] mem_cache: Support post-capture KV sizing for MLA and DSA KV pools (2/6)
- [#56874](https://github.com/sgl-project/sglang/pull/56874) [Feat] mistral-large-4: Model fast paths, tiled SSMax, KV-sharing PP stages and mixed NVFP4/FP8 experts
- [#57334](https://github.com/sgl-project/sglang/pull/57334) [Fix] multimodal: Release a deferred CUDA IPC feature on data-parallel encoder ranks that do not encode it
- [#56973](https://github.com/sgl-project/sglang/pull/56973) [Fix] sgl-router: honor Mistral thinking on /v1/messages
- [#57501](https://github.com/sgl-project/sglang/pull/57501) [Fix] cuda-graph: Initialize full-backend forward metadata inside prefill CUDA graph capture
- [#51353](https://github.com/sgl-project/sglang/pull/51353) [Refactor] multimodal_gen: Move Qwen-Image 2.1 onto the shared request-size alignment
- [#57490](https://github.com/sgl-project/sglang/pull/57490) [Feat] radix-tree: Build an rlib so other crates can link the tree core
- [#57585](https://github.com/sgl-project/sglang/pull/57585) [Refactor] mem_cache: Declare fused-draft layers as draft parts
- [#57176](https://github.com/sgl-project/sglang/pull/57176) [Fix] diffusion: Stop the head-group pipeline's output waits from holding an SM while later groups attend
- [#57401](https://github.com/sgl-project/sglang/pull/57401) [Fix] deps: Replace orjson with meteorjson to avoid its unpatched RCE
- [#57408](https://github.com/sgl-project/sglang/pull/57408) [Fix] cuda_graph: Keep each breakable-graph output leaf on its own rows
- [#57559](https://github.com/sgl-project/sglang/pull/57559) [Fix] diffusion: Release both experts when Cache-DiT is disabled on a dual-transformer model
- [#57600](https://github.com/sgl-project/sglang/pull/57600) [Fix] profiler: Update the ROCTx test to the `latency_test_run_once` options API
- [#57451](https://github.com/sgl-project/sglang/pull/57451) [Feat] [AMD] profiler: Support rocprofv3 --selected-regions via roctxProfilerResume/Pause
- [#57475](https://github.com/sgl-project/sglang/pull/57475) [Refactor] benchmark: Pass the options objects down and remove dead paths
- [#55301](https://github.com/sgl-project/sglang/pull/55301) [Feat] mem_cache: Size post-capture KV headroom from a measured worst-shape replay (1/6)
- [#57493](https://github.com/sgl-project/sglang/pull/57493) [Fix] moe: Allow hybrid EP and TP for FlashInfer CuTe DSL with standard dispatch
- [#57182](https://github.com/sgl-project/sglang/pull/57182) [Refactor] kvcache: Keep linear-attention verify scratch in request entries
- [#57398](https://github.com/sgl-project/sglang/pull/57398) [Fix] diffusion-residency: Cast layerwise components to their declared use dtype
- [#56903](https://github.com/sgl-project/sglang/pull/56903) [Refactor] logits: Introduce unified LogitsLayout contract
- [#57384](https://github.com/sgl-project/sglang/pull/57384) [Fix] ci: Keep the diffusion cache on the shared model-cache mount
- [#56131](https://github.com/sgl-project/sglang/pull/56131) [Refactor] pd: Parse Mori legacy control messages into typed structs
- [#57225](https://github.com/sgl-project/sglang/pull/57225) [Fix] diffusion: Drop causal VAE frame caches when an encode or decode fails
- [#55671](https://github.com/sgl-project/sglang/pull/55671) [Perf] vision: Batch equal short segments in per-segment SDPA
- [#57552](https://github.com/sgl-project/sglang/pull/57552) [Feat] model/ergo: [sglang-miles] Support Hopper (SM90) MXFP4 Marlin W4A16 and DP attention all-reduce EP
- [#57551](https://github.com/sgl-project/sglang/pull/57551) [cherry-pick #54787] [sglang-miles] Add all-reduce EP and breakable prefill graphs for Ergo
- [#57550](https://github.com/sgl-project/sglang/pull/57550) [cherry-pick #54692] [sglang-miles] Add core Day-0 support for Amazon Ergo
- [#55859](https://github.com/sgl-project/sglang/pull/55859) [Fix] gemm/marlin: Fix race on the shared group scale slot

#### 🐛 New Issues
- [#57611](https://github.com/sgl-project/sglang/issues/57611) [Bug] [InferHunt] Cohere Command 4 non-streaming parser silently drops subsequent action blocks 💬1
- [#57618](https://github.com/sgl-project/sglang/issues/57618) [Bug] Negative speculative_num_draft_tokens reaches tensor allocation and crashes Engine startup 💬1
- [#57614](https://github.com/sgl-project/sglang/issues/57614) [Bug] [InferHunt] ResponseParser prematurely commits shorter overlapping delimiters across streaming chunks 💬1
- [#57599](https://github.com/sgl-project/sglang/issues/57599) [Bug] speculative/cache_locs: int32 offset overflows (CUDA IMA on >2^31 tables), topk>128 truncation, strided view bug, empty-batch crash, and Triton 3.3.0 compile error 💬1
- [#57588](https://github.com/sgl-project/sglang/issues/57588) [Bug] macOS: all multimodal requests fail — shared-memory receiver sizes the tensor from a page-rounded segment 💬1
- [#57521](https://github.com/sgl-project/sglang/issues/57521) [Bug] [InferHunt] Gemma4Detector.detect_and_parse silently truncates user prose (and drops subsequent tool calls) whenever literal `<|tool_call>` appears in text 💬1
- [#57486](https://github.com/sgl-project/sglang/issues/57486) [Bug] Mori PD transfer backend accepts unauthenticated REGISTER/TRANSFER control messages and unbounded memory-descriptor lists on the prefill rank socket 💬1
- [#57661](https://github.com/sgl-project/sglang/issues/57661) [Bug] interns1 tool parser misses every Intern-S1 tool call: start markers have no space
- [#57657](https://github.com/sgl-project/sglang/issues/57657) [Bug] minimax-m3 tool parser streams an empty array parameter as {} instead of []
- [#57656](https://github.com/sgl-project/sglang/issues/57656) [Bug] Apertus-2509 tool calls are lost: <|tools_suffix|> is an EOS token and gets trimmed
- [#57645](https://github.com/sgl-project/sglang/issues/57645) [Bug] `--lora-drain-wait-threshold` with `--pp-size > 1`: pipeline stages make different drain decisions and the server exits with a shape error
- [#57644](https://github.com/sgl-project/sglang/issues/57644) [Bug] Native sessions with `--dp-size > 1`: streaming-session turns are answered from partial history, non-streaming follow-ups fail with "Invalid request session id"
- [#57643](https://github.com/sgl-project/sglang/issues/57643) [Bug] `min_tokens` / `min_new_tokens` combined with structured output fails with HTTP 500 once the grammar completes early
- [#57641](https://github.com/sgl-project/sglang/issues/57641) [Bug] `--enable-lora-overlap-loading`: a `--pp-size 2` server exits and a `--tp-size 2` server hangs
- [#57620](https://github.com/sgl-project/sglang/issues/57620) [Bug] `nvfp4_kv_cache.py`: overlapping `move_nvfp4_native_scales` data race, negative-slot OOB writes, ignored strides, missing validation (GPU div-by-zero / IMA), and signed `int32` offset overflow (`>= 2^31`)
- [#57615](https://github.com/sgl-project/sglang/issues/57615) [Bug] [InferHunt] Automatic parser detection fails on dictionary-valued Hugging Face chat templates
- [#57613](https://github.com/sgl-project/sglang/issues/57613) [Bug] [InferHunt] MiniMax M3 streaming converts JSON null to a string for nullable string parameters
- [#57610](https://github.com/sgl-project/sglang/issues/57610) [Bug] [InferHunt] MiniMax M3 streaming parser corrupts nested tool arguments with repeated tag names
- [#57609](https://github.com/sgl-project/sglang/issues/57609) [Bug] [InferHunt] Harmony streaming emits analysis-channel tool arguments as reasoning before the call terminator
- [#57608](https://github.com/sgl-project/sglang/issues/57608) [Bug] [InferHunt] Responses API structured output raises AttributeError when Muse passes a ResponseFormat instance to chat validation
- [#57607](https://github.com/sgl-project/sglang/issues/57607) [Bug] [InferHunt] MinimaxM2Detector converts non-null tool arguments to null for nullable schemas
- [#57606](https://github.com/sgl-project/sglang/issues/57606) [Bug] [InferHunt] Harmony parser drops tool calls when JSON arguments contain an unmatched literal `<|`
- [#57605](https://github.com/sgl-project/sglang/issues/57605) [Bug] MXFP8 KV-cache and quantization Triton kernels suffer from non-pow2 `D` compile crash, negative-slot OOB writes, `int32` offset overflow (`>= 2^31`), and wide/empty grid failures
- [#57602](https://github.com/sgl-project/sglang/issues/57602) Frontend `select` again scores choices with prompt tokens (#1257 recurred): greedy raises, default method can mis-pick or raise
- [#57595](https://github.com/sgl-project/sglang/issues/57595) [Bug] deepep_waterfill_kernels: signed int32 bitmask overflow at EP>=32, non-pow2 world_size crash, modulo-by-zero when total_w==0, and hardcoded strides
- [#57591](https://github.com/sgl-project/sglang/issues/57591) [Bug] mla_kv_pack_quantize_fp8: unclamped FP8 cast, signed int32 offset overflow, non-power-of-2 dim crash, empty input, and unvalidated output buffers
- [#57587](https://github.com/sgl-project/sglang/issues/57587) [RFC] Keeping SGLang's FA4 kernels in sync with upstream FlashAttention
- [#57567](https://github.com/sgl-project/sglang/issues/57567) [Bug] DeepSeek-V2-Lite (MLA) with `--attention-backend triton --decode-context-parallel-size 2` reports start-up complete, then every scheduler dies on the first decode: `MLATokenToKVPool.set_kv_buffer has no DCP-aware write path`
- [#57563](https://github.com/sgl-project/sglang/issues/57563) [Bug] mamba: no_buffer + --strip-thinking-cache donates post-generation recurrent state under truncated prompt key
- [#57560](https://github.com/sgl-project/sglang/issues/57560) [Bug] logsumexp: row_logsumexp_topk hangs on NaN logits and row_logsumexp swallows NaN normalizers
- [#57548](https://github.com/sgl-project/sglang/issues/57548) [CI] simulator-test-cpu fails on main: No module named 'mooncake' in PD e2e
- [#57545](https://github.com/sgl-project/sglang/issues/57545) [Bug] sgl-router rejects max_tokens like 128.0 or "128" that the Python server accepts
- [#57534](https://github.com/sgl-project/sglang/issues/57534) [Feature] HiCache TMA transfer: spread the 4 CTAs over both dies on B200 (host loads stop at ~37 GB/s instead of ~52 GB/s on 1024 B KV rows)
- [#57538](https://github.com/sgl-project/sglang/issues/57538) [Bug] Rust OpenAI path ignores stream_options.include_usage=false when --stream-response-default-include-usage is on

#### 🔒 Closed Issues
- [#37066](https://github.com/sgl-project/sglang/issues/37066) [Feature] compute-mamba-ratio skill: plain-spec D is off the slot budget; admission clamp needs a +1 slot margin
- [#44121](https://github.com/sgl-project/sglang/issues/44121) [Bug] Native gRPC Generate caps output at 128 tokens when max_new_tokens is unset
- [#43930](https://github.com/sgl-project/sglang/issues/43930) [Bug] bench_serving: --request-rate falls further behind schedule with every request, so the achieved rate is below the requested rate
- [#43287](https://github.com/sgl-project/sglang/issues/43287) [Bug] EAGLE + DP attention: idle verify crashes with AttributeError: 'EagleVerifyInput' object has no attribute 'kv_indptr' (triton, eager)
- [#42364](https://github.com/sgl-project/sglang/issues/42364) [Bug] DeepSeek-V4.1 fails at attention backend init on SM12x (GB10): the candidate indexer requires DeepGEMM paged sparse MQA logits, which are SM100-only
- [#43411](https://github.com/sgl-project/sglang/issues/43411) [RFC] Native worker batching for ComfyUI diffusion requests
- [#51861](https://github.com/sgl-project/sglang/issues/51861) [Bug] Gemma 4 FA4 image masks ignore sliding_layers_only on full-attention layers
- [#44145](https://github.com/sgl-project/sglang/issues/44145) [Bug][Speculative] EAGLE/MTP causes 90% KV cache starvation on models with untied embeddings (Fix Included)
- [#44044](https://github.com/sgl-project/sglang/issues/44044) Feature request: optional compact readout for PPLX decision checkpoints — skip the materialized vocabulary head (~2.37 GiB) and read the native 255-row readout directly
- [#43958](https://github.com/sgl-project/sglang/issues/43958) [NPU] Qwen3-ASR compiled decode graph capture fails even with CPU offload disabled
- [#43987](https://github.com/sgl-project/sglang/issues/43987) [Bug] GraniteMoE can't load with --moe-runner-backend flashinfer_trtllm (routing_method_type is None)
- [#43965](https://github.com/sgl-project/sglang/issues/43965) [Feature] [RFC] SGLang Engine Initialization Snapshots: Reusing Initialized State for Faster Startup
- [#54367](https://github.com/sgl-project/sglang/issues/54367) [Bug] DeepSeek-V4 CompressorPrefillPlan pinned host buffer use-after-free causes silent plan corruption and CUDA error: an illegal memory access
- [#56421](https://github.com/sgl-project/sglang/issues/56421) [Bug] DeepseekVL2MlpProjector raises AttributeError when projector_type="identity"

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 139,059 · **Open issues:** 3,078 · **Last push:** 1h ago

There were no new releases for llama.cpp on December 13, 2026, but the development team made significant strides by merging several important pull requests. Notably, PR #34515 updated the CI workflow to use the Ninja generator for CPU and HIP on Ubuntu, while PR #34560 resolved a stringop-overflow error in the chat_mark_continuation function. Other key contributions included fixes related to the server's tool calls and adjustments to the Qwen4 implementation, particularly in multi-parameter function handling. New issues emerged, with #34491 highlighting a bug in the Qwen4-35B-A3B evaluation, indicating a notable increase in KLD between different builds, raising concerns among users about performance consistency.

#### ✅ Merged PRs
- [#34515](https://github.com/ggml-org/llama.cpp/pull/34515) ci: use Ninja generator in CPU and HIP Ubuntu workflows
- [#34560](https://github.com/ggml-org/llama.cpp/pull/34560) common : fix stringop-overflow error in chat_mark_continuation
- [#32033](https://github.com/ggml-org/llama.cpp/pull/32033) server: add --no-chat-input-special
- [#31638](https://github.com/ggml-org/llama.cpp/pull/31638) server : fix Responses tool call completion (#30773)
- [#34516](https://github.com/ggml-org/llama.cpp/pull/34516) hexagon: support for GGML_HEXAGON_STUB build for testing host-side of the backend on standard CPU runners
- [#29286](https://github.com/ggml-org/llama.cpp/pull/29286) llama: sanity check for dflash n_embd_inp_enc and qwen4 ple_n_heads
- [#34514](https://github.com/ggml-org/llama.cpp/pull/34514) llama: cap max decision span to a constant
- [#34486](https://github.com/ggml-org/llama.cpp/pull/34486) llama: for dflash with mrope, generate sections if gguf don't have it
- [#34512](https://github.com/ggml-org/llama.cpp/pull/34512) vendor, mtmd: add PNM and TGA back to wuffs
- [#33769](https://github.com/ggml-org/llama.cpp/pull/33769) jinja : keep leading blank lines in indent filter
- [#34505](https://github.com/ggml-org/llama.cpp/pull/34505) opencl: bug fix, index the MoE activation reorder with uint instead of ushort
- [#34506](https://github.com/ggml-org/llama.cpp/pull/34506) hexagon : fuse RMS_NORM+SCALE into staged SSM_CONV epilogue pipeline
- [#34475](https://github.com/ggml-org/llama.cpp/pull/34475) ui: offer the browser tools only with Enable MCP or the server's tools
- [#34461](https://github.com/ggml-org/llama.cpp/pull/34461) qwen4exp : keep the hyper-connection norm on the layer's device
- [#34072](https://github.com/ggml-org/llama.cpp/pull/34072) vulkan: disable FA q_in_regs on discrete RDNA3 above head size 64
- [#34229](https://github.com/ggml-org/llama.cpp/pull/34229) HIP: raise the RDNA3 mmf cutoff from 8 to 14 columns
- [#33585](https://github.com/ggml-org/llama.cpp/pull/33585) ggml-cuda: preserve signed Q8 values on HIP targets with unsigned char
- [#34467](https://github.com/ggml-org/llama.cpp/pull/34467) hexagon: support for norm glu mm and another round of mm fusion refactoring
- [#34292](https://github.com/ggml-org/llama.cpp/pull/34292) ggml-et: fix get alloc size
- [#33758](https://github.com/ggml-org/llama.cpp/pull/33758) llama4: read rope_pattern and fix all-RoPE layouts
- [#34445](https://github.com/ggml-org/llama.cpp/pull/34445) skills: update code-review
- [#34449](https://github.com/ggml-org/llama.cpp/pull/34449) server: rm prompt running hash
- [#34248](https://github.com/ggml-org/llama.cpp/pull/34248) ci : report HIP scratch size and occupancy regression reasons
- [#34473](https://github.com/ggml-org/llama.cpp/pull/34473) ui: open the /cwd suggestions above the chat form

#### 🐛 New Issues
- [#34491](https://github.com/ggml-org/llama.cpp/issues/34491) Eval bug: Qwen4-35B-A3B: ~4x higher KLD between any two backends/builds than Qwen3.6 (not Vulkan-specific). `bug-unconfirmed` 💬3
- [#34485](https://github.com/ggml-org/llama.cpp/issues/34485) Research: V100 16GB single-card cmoe+MTP tuning 💬1
- [#34519](https://github.com/ggml-org/llama.cpp/issues/34519) Vulkan: scalar flash attention at head size 256 spills registers on AMD Vega iGPU (~30x slower above 1k KV) `bug-unconfirmed` 💬1
- [#34508](https://github.com/ggml-org/llama.cpp/issues/34508) Eval bug: set LLAMA_MOE_CACHE_IN_GRAPH=1 seems break result(qwen4) `bug-unconfirmed` 💬1
- [#34529](https://github.com/ggml-org/llama.cpp/issues/34529) Qwen4 native tool-calling drops all arguments from multi-parameter functions (write_file returns empty arguments) 💬1
- [#34510](https://github.com/ggml-org/llama.cpp/issues/34510) Misc. bug: Slot erase, save and restore act on a different slot when id_slot is out of range `bug-unconfirmed` 💬1
- [#34484](https://github.com/ggml-org/llama.cpp/issues/34484) Misc. bug: ggml-cpu: RVV vec_dot gives wrong results at VLEN 512 and 1024 for 6 quant types 💬1
- [#34563](https://github.com/ggml-org/llama.cpp/issues/34563) Misc. bug: [InferHunt] `resolve_ref` uses JSON Pointer tokens without decoding `~1` and `~0`
- [#34558](https://github.com/ggml-org/llama.cpp/issues/34558) Misc. bug: [InferHunt] TranslateGemma silently ignores JSON Schema response-format constraints
- [#34557](https://github.com/ggml-org/llama.cpp/issues/34557) Misc. bug: [InferHunt] Jinja macro defaults cannot resolve earlier parameters and silently omit tool names
- [#34556](https://github.com/ggml-org/llama.cpp/issues/34556) Misc. bug: [InferHunt] Jinja list stringification fails to escape backslashes and newlines in string elements
- [#34555](https://github.com/ggml-org/llama.cpp/issues/34555) Misc. bug: [InferHunt] Jinja unique(attribute='function.name') collapses distinct tool calls
- [#34554](https://github.com/ggml-org/llama.cpp/issues/34554) Misc. bug: [InferHunt] Cohere2MoE leaks reasoning into visible content when reasoning contains literal `<|START_TEXT|>`
- [#34553](https://github.com/ggml-org/llama.cpp/issues/34553) Misc. bug: [InferHunt] K2 Horizon ignores explicit string type tags when parsing numeric-looking XML tool arguments
- [#34552](https://github.com/ggml-org/llama.cpp/issues/34552) Misc. bug: [InferHunt] Qwen3-Coder parses decimal strings as invalid numbers for string-or-integer tool parameters
- [#34551](https://github.com/ggml-org/llama.cpp/issues/34551) Misc. bug: [InferHunt] Jinja array membership throws when a nullable tool schema supplies a list-valued type
- [#34550](https://github.com/ggml-org/llama.cpp/issues/34550) Misc. bug: [InferHunt] Apertus drops tool calls when tool names collide after grammar rule sanitization
- [#34549](https://github.com/ggml-org/llama.cpp/issues/34549) Misc. bug: [InferHunt] Muse Spark drops subsequent parallel tool calls after interleaved commentary
- [#34548](https://github.com/ggml-org/llama.cpp/issues/34548) Misc. bug: [InferHunt] Ling3 converts numeric-looking nullable string arguments into schema-invalid numbers
- [#34547](https://github.com/ggml-org/llama.cpp/issues/34547) Misc. bug: [InferHunt] LLM-jp Harmony resolves tool calls to shorter prefix-matching function names
- [#34546](https://github.com/ggml-org/llama.cpp/issues/34546) Misc. bug: [InferHunt] Functionary v3.2 fails to parse `>>>` separators between parallel tool calls
- [#34544](https://github.com/ggml-org/llama.cpp/issues/34544) Misc. bug: [InferHunt] GigaChat v3 ignores JSON Schema response formats and allows unconstrained prose
- [#34570](https://github.com/ggml-org/llama.cpp/issues/34570) Feature Request: Clang as the CUDA compiler. `enhancement`
- [#34542](https://github.com/ggml-org/llama.cpp/issues/34542) Misc. bug: llama-server edit_file crashes or reports success when old_text is only whitespace
- [#34540](https://github.com/ggml-org/llama.cpp/issues/34540) Feature Request: opt-in MoE router norm calibration ("Watch Your Norms" Eq. 4) when expert_used_count is overridden
- [#34532](https://github.com/ggml-org/llama.cpp/issues/34532) Misc. bug: tools no longer apply to the PC running WebUI `bug-unconfirmed`
- [#34526](https://github.com/ggml-org/llama.cpp/issues/34526) Eval bug: CUDA illegal memory access on Maxwell (sm_52) with USE_GRAPHS=1 during MoE generation `bug-unconfirmed`
- [#34525](https://github.com/ggml-org/llama.cpp/issues/34525) Eval bug: Vulkan (RADV gfx1100): Qwen4-35B-A3B IQ3_S + --ple degenerates into '0000...' / '/' spam on -p "test" (works on ROCm) `bug-unconfirmed`
- [#34501](https://github.com/ggml-org/llama.cpp/issues/34501) Misc. bug: `--split-mode layer` assigns layers to devices by index, so `-ncmoe` piles all expert-bearing layers on the last GPU and the load OOMs (qwen4exp) `bug-unconfirmed`
- [#34497](https://github.com/ggml-org/llama.cpp/issues/34497) ggml: float32 RoPE phase drift at 256K-1M context and CPU/CUDA mismatch
- [#34479](https://github.com/ggml-org/llama.cpp/issues/34479) Eval bug: qwen4exp with -nkvo copies the whole indexer cache to the GPU for every token

#### 🔒 Closed Issues
- [#32404](https://github.com/ggml-org/llama.cpp/issues/32404) WebUI: New 'Browser' tools are not opt-in, dispite the '--tools' CLI argument being omitted
- [#31262](https://github.com/ggml-org/llama.cpp/issues/31262) Eval bug: SYCL llama-server prompt processing ~35% slower in b11804 than b11046 with CPU-offloaded MoE experts (-ncmoe), not reproduced by llama-bench
- [#28249](https://github.com/ggml-org/llama.cpp/issues/28249) wiring up jinja input marking
- [#30773](https://github.com/ggml-org/llama.cpp/issues/30773) server: /v1/responses reports a truncated tool call as completed and never emits function_call_arguments.done
- [#29002](https://github.com/ggml-org/llama.cpp/issues/29002) hybrid (LFM2) models: co-batching sequences corrupts the recurrent/short-conv state — greedy output diverges and can stop mid-sentence
- [#30783](https://github.com/ggml-org/llama.cpp/issues/30783) Misc. bug: /completion context checkpoints missing at the end of the system prompt
- [#31199](https://github.com/ggml-org/llama.cpp/issues/31199) Misc. bug: json-schema-to-grammar copies raw control characters (e.g. NUL from "\u0000") in "pattern" verbatim into GBNF → "failed to parse grammar"
- [#30951](https://github.com/ggml-org/llama.cpp/issues/30951) Eval bug: CUDA gpt-oss-120b with IQ1_M (or TQ1_0/TQ2_0) experts produces NaN ("GGGG") at prompt batch > 8: fp16 accumulation and result in the dequantize + cuBLAS fallback overflow
- [#33814](https://github.com/ggml-org/llama.cpp/issues/33814) Misc. bug: Clef decision head compute buffer grows with n_ubatch^2 (since #32754)
- [#33882](https://github.com/ggml-org/llama.cpp/issues/33882) Eval bug: Garbled output on gfx1152 Qwen4-35B-A3B-Q4_K_M
- [#31396](https://github.com/ggml-org/llama.cpp/issues/31396) Feature Request: CUDA: faster token generation for Hadamard-rotated models (fused GPU kernels)
- [#34403](https://github.com/ggml-org/llama.cpp/issues/34403) Eval bug: qwen4exp layer split sends two hc-wide tensors per token across each device boundary
- [#34563](https://github.com/ggml-org/llama.cpp/issues/34563) Misc. bug: [InferHunt] `resolve_ref` uses JSON Pointer tokens without decoding `~1` and `~0`
- [#34558](https://github.com/ggml-org/llama.cpp/issues/34558) Misc. bug: [InferHunt] TranslateGemma silently ignores JSON Schema response-format constraints
- [#34557](https://github.com/ggml-org/llama.cpp/issues/34557) Misc. bug: [InferHunt] Jinja macro defaults cannot resolve earlier parameters and silently omit tool names
- [#34556](https://github.com/ggml-org/llama.cpp/issues/34556) Misc. bug: [InferHunt] Jinja list stringification fails to escape backslashes and newlines in string elements
- [#34555](https://github.com/ggml-org/llama.cpp/issues/34555) Misc. bug: [InferHunt] Jinja unique(attribute='function.name') collapses distinct tool calls
- [#34554](https://github.com/ggml-org/llama.cpp/issues/34554) Misc. bug: [InferHunt] Cohere2MoE leaks reasoning into visible content when reasoning contains literal `<|START_TEXT|>`
- [#34553](https://github.com/ggml-org/llama.cpp/issues/34553) Misc. bug: [InferHunt] K2 Horizon ignores explicit string type tags when parsing numeric-looking XML tool arguments
- [#34552](https://github.com/ggml-org/llama.cpp/issues/34552) Misc. bug: [InferHunt] Qwen3-Coder parses decimal strings as invalid numbers for string-or-integer tool parameters
- [#34551](https://github.com/ggml-org/llama.cpp/issues/34551) Misc. bug: [InferHunt] Jinja array membership throws when a nullable tool schema supplies a list-valued type
- [#34550](https://github.com/ggml-org/llama.cpp/issues/34550) Misc. bug: [InferHunt] Apertus drops tool calls when tool names collide after grammar rule sanitization
- [#34549](https://github.com/ggml-org/llama.cpp/issues/34549) Misc. bug: [InferHunt] Muse Spark drops subsequent parallel tool calls after interleaved commentary
- [#34548](https://github.com/ggml-org/llama.cpp/issues/34548) Misc. bug: [InferHunt] Ling3 converts numeric-looking nullable string arguments into schema-invalid numbers
- [#34547](https://github.com/ggml-org/llama.cpp/issues/34547) Misc. bug: [InferHunt] LLM-jp Harmony resolves tool calls to shorter prefix-matching function names
- [#34546](https://github.com/ggml-org/llama.cpp/issues/34546) Misc. bug: [InferHunt] Functionary v3.2 fails to parse `>>>` separators between parallel tool calls
- [#34544](https://github.com/ggml-org/llama.cpp/issues/34544) Misc. bug: [InferHunt] GigaChat v3 ignores JSON Schema response formats and allows unconstrained prose
- [#34394](https://github.com/ggml-org/llama.cpp/issues/34394) Misc. bug: [InferHunt] Kimi-K3 PEG parser ignores `parallel_tool_calls: false` and emits multiple parallel tool calls
- [#34393](https://github.com/ggml-org/llama.cpp/issues/34393) Misc. bug: [InferHunt] DeepSeek V4 PEG parser returns HTTP 500 with `--reasoning-format none` and tools enabled

### Ollama (`ollama/ollama`)

**Stars:** 190,041 · **Open issues:** 5,132 · **Last push:** 1h ago

On December 13, 2026, there were no new releases for Ollama, but significant activity occurred in the merged pull requests, particularly with PR #20340, which introduced routed-expert Metal kernels for Qwen MoE in mlxrunner. Several new issues were raised, with #20435 addressing the enforcement of a combined physical memory budget on AMD APUs drawing notable attention. Other issues included Technical difficulties with the local installation of Ollama in #20431 and various bugs reported under the InferHunt feature. Overall, the day featured routine maintenance with a focus on bug resolutions and performance enhancements.

#### ✅ Merged PRs
- [#20340](https://github.com/ollama/ollama/pull/20340) mlxrunner: Qwen MoE routed-expert Metal kernels

#### 🐛 New Issues
- [#20435](https://github.com/ollama/ollama/issues/20435) Does Ollama support an enforceable combined physical memory budget on AMD APUs? 💬2
- [#20431](https://github.com/ollama/ollama/issues/20431) no me puedo instalar ollama de forma local `bug` 💬2
- [#20440](https://github.com/ollama/ollama/issues/20440) Qwen4-35B-A3B: thinking/content split at first </think> when model writes the marker mid-reasoning `bug` 💬1
- [#20462](https://github.com/ollama/ollama/issues/20462) [Bug] [InferHunt] `template.collate()` drops `ToolCalls` from subsequent consecutive assistant messages
- [#20456](https://github.com/ollama/ollama/issues/20456) [Bug] [InferHunt] Cohere parser misclassifies answers as thinking after an empty assistant prefill
- [#20454](https://github.com/ollama/ollama/issues/20454) [Bug] [InferHunt] FunctionGemma parser can corrupt the next tool name when prose and multiple calls share a chunk
- [#20452](https://github.com/ollama/ollama/issues/20452) [Bug] [InferHunt] DeepSeek V4.1 parser loses precision in large integer tool arguments
- [#20451](https://github.com/ollama/ollama/issues/20451) [Bug] [InferHunt] Glimmer drops namespaced tool calls at implicit assistant message boundaries
- [#20449](https://github.com/ollama/ollama/issues/20449) [Bug] [InferHunt] OLMo3 tool parser panics on quoted dictionary keys beginning with a colon
- [#20448](https://github.com/ollama/ollama/issues/20448) [Bug] [InferHunt] DeepSeek3 parser misclassifies final answers as thinking after tool results
- [#20447](https://github.com/ollama/ollama/issues/20447) [Bug] [InferHunt] FunctionGemma parser panics on multiline string arguments containing a closing brace before a newline
- [#20445](https://github.com/ollama/ollama/issues/20445) [Bug] [InferHunt] Qwen3-VL thinking parser returns answers in the thinking field when think=false
- [#20444](https://github.com/ollama/ollama/issues/20444) [Bug] [InferHunt] OLMo3 silently corrupts multibyte UTF-8 in tool-call arguments
- [#20425](https://github.com/ollama/ollama/issues/20425) mlxrunner: DFlash2 confidence cut barely trims drafts at low non-zero temperature (qwen4 dflash2 slower than plain qwen4 at temperature 0.2)
- [#20412](https://github.com/ollama/ollama/issues/20412) Try the last successful GPU backend first on daemon restart

### LiteLLM (`BerriAI/litellm`)

**Stars:** 65,019 · **Open issues:** 6,348 · **Last push:** <1h ago

On December 13, 2026, LiteLLM released versions v1.113.4 and v1.112.6, with version 1.113.4 introducing changes from six merged PRs, including fixes and improvements to the database and proxy functionalities. Additionally, a development version, v1.115.0-dev.2, was made available, addressing routing issues with router affinity settings. Among the significant merged features was the addition of a credential provider for Redis in PR #58138, aimed at enhancing security by re-reading passwords as needed. New issues arose, notably #58366, which reports that the MCP auto-execution stops after the first tool call in chat completions. This highlights a pressing concern regarding the robustness of multi-step interactions within the system.

#### 🚀 New Releases
- [v1.113.4](https://github.com/BerriAI/litellm/releases/tag/v1.113.4) v1.113.4
- [v1.112.6](https://github.com/BerriAI/litellm/releases/tag/v1.112.6) v1.112.6
- [v1.108.31](https://github.com/BerriAI/litellm/releases/tag/v1.108.31) 1.108.31 (LTS)
- [v1.115.0-dev.2](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-dev.2) v1.115.0-dev.2

#### ✅ Merged PRs
- [#57777](https://github.com/BerriAI/litellm/pull/57777) fix(db): backport native startup checks and repository transactions to 1.113
- [#58138](https://github.com/BerriAI/litellm/pull/58138) feat(redis): add a credential provider that re-reads a Redis password
- [#58442](https://github.com/BerriAI/litellm/pull/58442) fix(fips): backport the FIPS fixes to rc/1.114.0
- [#55502](https://github.com/BerriAI/litellm/pull/55502) feat(logs): load request and response bodies from Azure Blob Storage on the Logs page
- [#58445](https://github.com/BerriAI/litellm/pull/58445) fix(ci): regenerate dashboard API types for the artifact upload route
- [#58444](https://github.com/BerriAI/litellm/pull/58444) fix(openai): load the embeddings resource on first use instead of at import
- [#57774](https://github.com/BerriAI/litellm/pull/57774) fix(db): backport pooled key reads and startup checks to rc/1.114.0
- [#58435](https://github.com/BerriAI/litellm/pull/58435) fix(artifacts): scroll in-frame for hash links instead of navigating srcdoc
- [#58406](https://github.com/BerriAI/litellm/pull/58406) feat(proxy): backport managed Microsoft SSO secrets to stable/1.112.x
- [#58431](https://github.com/BerriAI/litellm/pull/58431) fix(artifacts): allow javascript links and isolate invalid stored viewer domains
- [#58429](https://github.com/BerriAI/litellm/pull/58429) test(e2e): match Bedrock's access denied wording in the Codex web search row
- [#58430](https://github.com/BerriAI/litellm/pull/58430) test(e2e): match Bedrock's access denied wording in the Codex web search row (stable/1.113.x)
- [#58277](https://github.com/BerriAI/litellm/pull/58277) feat(gateway): serve Messages natively with the Redis transaction buffer on
- [#56804](https://github.com/BerriAI/litellm/pull/56804) feat(gateway): write to the Redis transaction buffer from the spend log writer
- [#56826](https://github.com/BerriAI/litellm/pull/56826) refactor(redis): serve the transaction buffer's lists from a native store
- [#56811](https://github.com/BerriAI/litellm/pull/56811) refactor(accounting): type the spend settings and state the spend crate boundaries
- [#58374](https://github.com/BerriAI/litellm/pull/58374) chore(release): backport #58028, #58244 to stable/1.113.x
- [#58427](https://github.com/BerriAI/litellm/pull/58427) fix(artifacts): guard disabled uploads, prefix upload_path, and ignore null optional fields
- [#58428](https://github.com/BerriAI/litellm/pull/58428) docs: add a link to LiteLLM on X in the README badges
- [#57981](https://github.com/BerriAI/litellm/pull/57981) fix(rust): abort stream pipe pump when awaiting it is cancelled
- [#58187](https://github.com/BerriAI/litellm/pull/58187) fix(proxy): list audit rows whose before or after value is a list or scalar in GET /audit
- [#58405](https://github.com/BerriAI/litellm/pull/58405) feat(artifacts): let gateway admins allow external links, images, and live data
- [#58244](https://github.com/BerriAI/litellm/pull/58244) feat(accounting): drain spend ledger deliveries from one leader pod, with a switch to opt a deployment out
- [#58415](https://github.com/BerriAI/litellm/pull/58415) chore: bump versions on lts/1.108.x
- [#58416](https://github.com/BerriAI/litellm/pull/58416) chore: bump versions on stable/1.112.x
- [#58417](https://github.com/BerriAI/litellm/pull/58417) chore: bump versions on stable/1.113.x
- [#58388](https://github.com/BerriAI/litellm/pull/58388) test(integration): add deterministic audit tests for vertex/gemini recovered 4xx reporting
- [#58391](https://github.com/BerriAI/litellm/pull/58391) feat(artifacts): publish local HTML and screenshots through MCP
- [#58372](https://github.com/BerriAI/litellm/pull/58372) feat(accounting): backport the one lock spend ledger drain, the drain switch, whole batch retry and the delivery indexes to stable/1.112.x (#58244, #58028)
- [#58371](https://github.com/BerriAI/litellm/pull/58371) feat(accounting): drain spend ledger deliveries under one lock per drain, with a deployment opt out (backport #58244 to rc/1.114.0)
- [#58402](https://github.com/BerriAI/litellm/pull/58402) fix(cli): exit non-zero when lite login fails
- [#58155](https://github.com/BerriAI/litellm/pull/58155) feat(proxy): read MICROSOFT_CLIENT_SECRET from configured secret manager
- [#58382](https://github.com/BerriAI/litellm/pull/58382) test(integration): deterministic audit suite for recovered 4xx reporting (#58176)
- [#58384](https://github.com/BerriAI/litellm/pull/58384) test(integration): add deterministic recovered provider 400 reporting audit suite
- [#58252](https://github.com/BerriAI/litellm/pull/58252) fix(fips): backport FIPS sealing of session and MCP state tokens to stable/1.113.x (#58189)
- [#58379](https://github.com/BerriAI/litellm/pull/58379) test(integration): add deterministic audit tests for retry snapshot guard (#58243)
- [#58375](https://github.com/BerriAI/litellm/pull/58375) test(proxy): add deterministic integration audit for /v1/messages key hash stamping
- [#58394](https://github.com/BerriAI/litellm/pull/58394) fix(redis): use AKS Workload Identity for Azure Redis with a client ID
- [#58396](https://github.com/BerriAI/litellm/pull/58396) fix(responses): drop resent Gemini web searches before they reach any provider
- [#58287](https://github.com/BerriAI/litellm/pull/58287) fix(fips): turn fips_mode on with the FIPS build, not a setting (stable/1.113.x)
- [#58285](https://github.com/BerriAI/litellm/pull/58285) fix(fips): turn fips_mode on with the FIPS build, not a setting
- [#58381](https://github.com/BerriAI/litellm/pull/58381) test(vertex_ai): fix flaky rejected cache retry test
- [#58385](https://github.com/BerriAI/litellm/pull/58385) fix(router): reuse model metadata and invalidate stale cache entries
- [#58027](https://github.com/BerriAI/litellm/pull/58027) fix(proxy): log why a realtime WebRTC call's metering sideband did not join or stopped rejoining
- [#58342](https://github.com/BerriAI/litellm/pull/58342) fix(router): reuse the per-group encrypted content affinity check across settings syncs
- [#56577](https://github.com/BerriAI/litellm/pull/56577) fix(proxy): stamp the key hash into metadata.user_id on /v1/messages
- [#57727](https://github.com/BerriAI/litellm/pull/57727) fix: classify control plane passthrough access with route-level metadata
- [#58339](https://github.com/BerriAI/litellm/pull/58339) feat(proxy): add Anthropic direct to provider cost reconciliation
- [#58346](https://github.com/BerriAI/litellm/pull/58346) fix(cost): keep the response body out of the model-is-none cost error
- [#58347](https://github.com/BerriAI/litellm/pull/58347) feat(ui): link the Artifacts library to its feedback discussion
- [#57907](https://github.com/BerriAI/litellm/pull/57907) feat(proxy): pin Claude gateway sign-in to a configured default team
- [#58343](https://github.com/BerriAI/litellm/pull/58343) test(integration): pass a ProxyLogging to the ledger in the spend lock order tests
- [#58324](https://github.com/BerriAI/litellm/pull/58324) fix(mistral): map embedding dimensions to output_dimension for codestral-embed
- [#58175](https://github.com/BerriAI/litellm/pull/58175) fix(anthropic): report recovered provider 400s in /v1/messages adapters
- [#58172](https://github.com/BerriAI/litellm/pull/58172) fix(vertex/gemini): report recovered provider 4xx errors on retry paths
- [#58176](https://github.com/BerriAI/litellm/pull/58176) fix(logging): report recovered 4xx in shared HTTP and OpenAI chat retry loops
- [#58338](https://github.com/BerriAI/litellm/pull/58338) fix(dashscope): send X-DashScope-Async only when creating a video
- [#58248](https://github.com/BerriAI/litellm/pull/58248) fix(router): import redis lazily so Router() works without the proxy extras
- [#58327](https://github.com/BerriAI/litellm/pull/58327) fix(proxy): end a late Google passthrough stream failure with a Google error, not an OpenAI frame and [DONE]
- [#58266](https://github.com/BerriAI/litellm/pull/58266) fix(ui): show each provider's cost reconciliation row as its own bill loads
- [#58208](https://github.com/BerriAI/litellm/pull/58208) fix(guardrails): keep masked texts when a guardrail echoes the rows it was shown
- [#58183](https://github.com/BerriAI/litellm/pull/58183) fix(bedrock): preserve native chat content cache checkpoints [lts/1.108.x] (#53370)
- [#58188](https://github.com/BerriAI/litellm/pull/58188) fix(bedrock): backport native chat content cache checkpoints to v1.109.x (#53370)
- [#58185](https://github.com/BerriAI/litellm/pull/58185) fix(bedrock): backport native chat content cache breakpoint preservation (#53370) to v1.110.x
- [#58243](https://github.com/BerriAI/litellm/pull/58243) fix(logging): guard retry snapshots against uncopyable objects
- [#57976](https://github.com/BerriAI/litellm/pull/57976) feat(ui): add budget_limits and model_max_budget parity for Teams and Internal Users (LIT-6961, LIT-6963)
- [#58323](https://github.com/BerriAI/litellm/pull/58323) fix(deepgram): forward the transcription language to the request URL
- [#58309](https://github.com/BerriAI/litellm/pull/58309) fix(cost-map): rolling model metadata and deprecation audit (2026-12-12)
- [#58251](https://github.com/BerriAI/litellm/pull/58251) fix(guardrails): respect attachment policy on Bedrock InvokeModel
- [#58321](https://github.com/BerriAI/litellm/pull/58321) fix(cost): bill a rerank that reports zero search units as no queries
- [#58322](https://github.com/BerriAI/litellm/pull/58322) fix(ui): rank the usage Top agents list by the selected metric

#### 🐛 New Issues
- [#58366](https://github.com/BerriAI/litellm/issues/58366) Chat completions route: MCP auto-execution stops after the first round — the model's second tool call in the same request is returned to the client unexecuted (`finish_reason: "tool_calls"`) `llm translation` `priority:p2` `domain:mcp-gateway` 💬2
- [#58434](https://github.com/BerriAI/litellm/issues/58434) [Bug]: Setting default_fallbacks on one Router changes where later routers retry failed requests `domain:routing` `priority:p2` 💬1
- [#58377](https://github.com/BerriAI/litellm/issues/58377) [Feature]: Create Skill Hub skills as private `priority:p3` `domain:agent-gateway` 💬1
- [#58423](https://github.com/BerriAI/litellm/issues/58423) [Bug]: Cache control permission check silently lets requests through if an error happens `priority:p2` `domain:auth` 💬1
- [#58367](https://github.com/BerriAI/litellm/issues/58367) Top-level `require_approval` in the chat-completions body is silently ignored — MCP server listed, schemas NOT injected, nothing executed, response 200 with no warning `priority:p2` `domain:mcp-gateway` 💬1
- [#58454](https://github.com/BerriAI/litellm/issues/58454) [Bug]: Streaming Responses and text completions release max_parallel_requests slots too early `priority:p2` `domain:spend-budgets`
- [#58456](https://github.com/BerriAI/litellm/issues/58456) [Feature]: Monthly budget windows anchored to a configurable day of month `priority:p3` `domain:spend-budgets`
- [#58389](https://github.com/BerriAI/litellm/issues/58389) [Bug]: Dependency floors still allow aiohttp, starlette, PyJWT, and python-multipart releases with published advisories `domain:sdk` `priority:p2`
- [#58413](https://github.com/BerriAI/litellm/issues/58413) [Bug]: Azure Content Safety check silently lets requests through if an error happens `llm translation` `domain:guardrails` `priority:p2`
- [#58333](https://github.com/BerriAI/litellm/issues/58333) [Bug]: open_sse_before_first_byte returns plain StreamingResponse, leaking upstream LLM task/stream on client disconnect `bug` `priority:p2` `domain:platform`
- [#58368](https://github.com/BerriAI/litellm/issues/58368) [Bug]: Presidio output_parse_pii does not restore a token the model writes without its angle brackets `bug` `llm translation` `domain:guardrails` `priority:p2`
- [#58370](https://github.com/BerriAI/litellm/issues/58370) Skills Hub: make the publish rate limit configurable `priority:p3` `domain:agent-gateway`
- [#58303](https://github.com/BerriAI/litellm/issues/58303) [Feature]: Discover and read MCP skills through a named gateway endpoint `priority:p3` `domain:mcp-gateway`

#### 🔒 Closed Issues
- [#30772](https://github.com/BerriAI/litellm/issues/30772) [Bug]: POST /config/reload returns 404 on litellm-database:main-stable
- [#56426](https://github.com/BerriAI/litellm/issues/56426) [Bug]: DashScope async task status retrieval fails for Wan 2.7 and Wan 3.0 due to incorrect X-DashScope-Async header
- [#39979](https://github.com/BerriAI/litellm/issues/39979) [Bug]: Request Logs date-range filter interprets the picker's local times as UTC — non-UTC users get silently shifted windows
- [#57805](https://github.com/BerriAI/litellm/issues/57805) [Bug]: the proxy extra requires orjson, and five CVEs affect every orjson release from 3.10.6 through 3.13.0
- [#57755](https://github.com/BerriAI/litellm/issues/57755) Chat completions route drops `require_approval` during MCP tool parsing — auto-execution never fires (documented feature)
- [#57882](https://github.com/BerriAI/litellm/issues/57882) [Bug]: MCP OAuth with n8n fails when automatically requesting all advertised scopes — Incorrect padding / Authentication incomplete
- [#58204](https://github.com/BerriAI/litellm/issues/58204) [Bug]: DBLookupDeadlineExceeded in litellm/proxy/db/db_lookup_gate.py
- [#44920](https://github.com/BerriAI/litellm/issues/44920) [Bug]: Proxy auth and dynamic rate-limit checks repeatedly bypass the Router model-group metadata cache
- [#39547](https://github.com/BerriAI/litellm/issues/39547) `/model/new` added models never reach a `gateway`-only process — misleading error points to log lines that are never emitted
- [#58229](https://github.com/BerriAI/litellm/issues/58229) [Bug]: Mistral embeddings reject dimensions (Mistral's output_dimension)
- [#58083](https://github.com/BerriAI/litellm/issues/58083) [Bug]: langfuse_otel does not emit gen_ai.usage.cost — all generations show /usr/bin/bash in Langfuse
- [#58247](https://github.com/BerriAI/litellm/issues/58247) [Bug]: litellm.Router() raises ModuleNotFoundError for redis on SDK-only installs
- [#56696](https://github.com/BerriAI/litellm/issues/56696) [Bug]: v1.109.1: HTTP 200 + null body when all attempts 429 (no fallback); /v1/messages crashes (NoneType choices); SpendLogs row lost (relates #43165)
- [#58273](https://github.com/BerriAI/litellm/issues/58273) [Bug]: Deepgram transcription drops the language param (language=multi never reaches /v1/listen)
- [#40003](https://github.com/BerriAI/litellm/issues/40003) [Bug]: _fix_enum_empty_strings skips anyOf: nullable enums keep empty string
- [#40064](https://github.com/BerriAI/litellm/issues/40064) [Bug] Bedrock Converse: raw `stopReason` is unrecoverable after `map_finish_reason` folds `stop_sequence` into `stop`
- [#58206](https://github.com/BerriAI/litellm/issues/58206) [Bug]: OptionalChecks.set() tears down and recreates EncryptedContentAffinityCheck on every call when enabled via model_group_affinity_config
- [#58160](https://github.com/BerriAI/litellm/issues/58160) [Bug]: Google/Vertex SSE streams emit OpenAI error frame and data: [DONE] after keepalive opens the response
- [#58071](https://github.com/BerriAI/litellm/issues/58071) [Bug]: x-litellm-response-cost on /v1/messages reports the standard price for Vertex Gemini Priority PayGo requests (spend logs correct)
- [#56800](https://github.com/BerriAI/litellm/issues/56800) [Bug]: /v1/messages with thinking enabled ignores use_chat_completions_url_for_anthropic_messages and custom api_base, forcing openai/responses/ and emitting redacted_thinking
- [#58130](https://github.com/BerriAI/litellm/issues/58130) [Bug]: A rerank response that reports zero search units is counted as one query
- [#55989](https://github.com/BerriAI/litellm/issues/55989) [Bug]: Azure Managed Redis Workload Identity fails in native Rust Redis stores

### Unsloth (`unslothai/unsloth`)

**Stars:** 83,749 · **Open issues:** 852 · **Last push:** <1h ago

On December 13, 2026, Unsloth released version 0.1.934-beta, which includes important fixes for Qwen4, substantial speed improvements for GGUF training on Kaggle's T4 GPUs, and the introduction of a new live Monitor page alongside ten new character voices. Significant merged pull requests addressed cache and compile scheduling for stored verdicts, optimized the decoding of AdamW4bit rank state, and enhanced type handling for the TP-2 adapter file. Notably, new issues reported include a bug with Discord login rendering a blank page in Windows desktop browsers and a significant feedback point regarding immediate garbled outputs from the Qwen4-35B-A3B model, underscoring ongoing challenges with the latest updates.

#### 🚀 New Releases
- [v0.1.934-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta) Qwen4 Fixes + Monitor

#### ✅ Merged PRs
- [#23247](https://github.com/unslothai/unsloth/pull/23247) Studio: cache and compile-scheduling fixes for stored verdicts, Wan decode plans and the background compile pool (recheck follow-ups)
- [#23262](https://github.com/unslothai/unsloth/pull/23262) EP resume: decode AdamW4bit rank state for torch AdamW
- [#23264](https://github.com/unslothai/unsloth/pull/23264) Studio diffusion: type the TP-2 adapter file refusal and keep it typed through the load handler (g-l red since #23226)
- [#23242](https://github.com/unslothai/unsloth/pull/23242) TP GRPO / RLOO: resume after a completed epoch replays that epoch's prompt order
- [#23266](https://github.com/unslothai/unsloth/pull/23266) GGUF int8 LoRA base: honor UNSLOTH_INT8_LORA_CACHE_T for the input gradient
- [#23258](https://github.com/unslothai/unsloth/pull/23258) TP GRPO / RLOO: count each shared tensor parallel rollout once in batch statistics
- [#23255](https://github.com/unslothai/unsloth/pull/23255) CPU SFT: keep packed filler tokens out of the MoE router aux loss
- [#23259](https://github.com/unslothai/unsloth/pull/23259) TP GRPO / RLOO: keep whole prompt groups in each rank's eval batch
- [#23261](https://github.com/unslothai/unsloth/pull/23261) TP resume: decode AdamW4bit packed moments for torch AdamW
- [#23251](https://github.com/unslothai/unsloth/pull/23251) TP GRPO prompt coverage test: shared rendezvous port, UTF-8 result file (lints red since #23228)
- [#23260](https://github.com/unslothai/unsloth/pull/23260) CPU: keep an explicit float32 load in float32 in the generated RL trainers
- [#23254](https://github.com/unslothai/unsloth/pull/23254) Studio Characters: keep the card's hover Chat button opaque
- [#23263](https://github.com/unslothai/unsloth/pull/23263) CPU resume: install the layout-portable optimizer loader
- [#23244](https://github.com/unslothai/unsloth/pull/23244) Studio H3-Image fp16: share the ConvRot input across Q, K, V and quantize activations in Triton on sm75
- [#23252](https://github.com/unslothai/unsloth/pull/23252) Context parallel: build rebalanced SFT batches over data ranks so CP peers share rows
- [#23227](https://github.com/unslothai/unsloth/pull/23227) TP: keep an explicit CPU tensor parallel mesh out of the Trainer's DDP wrapper
- [#23253](https://github.com/unslothai/unsloth/pull/23253) Context parallel: keep every shard in SFT token counts and accuracy on partial batches
- [#23236](https://github.com/unslothai/unsloth/pull/23236) Muon distributed_ns: apply shared updates with the local layout
- [#23246](https://github.com/unslothai/unsloth/pull/23246) Muon FSDP2 owner: step row shards through the single-process update layout on CPU
- [#23240](https://github.com/unslothai/unsloth/pull/23240) Studio DSpark GGUF export: decode the converter output as UTF-8 (text I/O lint red since #23220)
- [#23248](https://github.com/unslothai/unsloth/pull/23248) TP: score only the kept rows in the CPU vocab-parallel masked scorer
- [#23249](https://github.com/unslothai/unsloth/pull/23249) Studio drafter: name a saved DSpark drafter in the completion message
- [#23245](https://github.com/unslothai/unsloth/pull/23245) Translate: settings sidebar with copy, Markdown preview, scroll sync, two-way and sampling options
- [#23224](https://github.com/unslothai/unsloth/pull/23224) Studio: OOM and allocation-refusal fallbacks that hold on real hardware (recheck follow-ups)
- [#23243](https://github.com/unslothai/unsloth/pull/23243) TP vocab-parallel CE: optional recompute=False keeps the local logits for backward
- [#23241](https://github.com/unslothai/unsloth/pull/23241) Studio: keep short batches on the CPU for weak-link CPU experts
- [#23217](https://github.com/unslothai/unsloth/pull/23217) Merged QAT-LoRA with activation quantization: skip the full-width adapter projection
- [#23238](https://github.com/unslothai/unsloth/pull/23238) CPU backend: refuse a plain resume of a shard-only parallel checkpoint
- [#23226](https://github.com/unslothai/unsloth/pull/23226) Studio: decode and numerics fixes for TP-2 LoRA, VAE tiles, LTX-2 upsampler and MPS per-tap conv (recheck follow-ups)
- [#23231](https://github.com/unslothai/unsloth/pull/23231) Studio ROCm conv3d interpreter test: apply the Triton 3.9 scalar splat fix
- [#23237](https://github.com/unslothai/unsloth/pull/23237) Studio: upload Qwen3-VL language RoPE on text prompts after an image-first streamed trace
- [#23223](https://github.com/unslothai/unsloth/pull/23223) int8 LoRA base: turn on automatically on RTX PRO 6000 for dense Qwen3 (hidden 2560+)
- [#23234](https://github.com/unslothai/unsloth/pull/23234) Ulysses right padding correction: split the batch once instead of indexing per row
- [#23230](https://github.com/unslothai/unsloth/pull/23230) GGUF CPU decode: gather expanded IQ2/IQ3 sign rows and scale the gathered grid in place
- [#23233](https://github.com/unslothai/unsloth/pull/23233) Ulysses sliding window chunks: bound each K/V slice gradient to two chunks
- [#23235](https://github.com/unslothai/unsloth/pull/23235) Library: fit five cards per row and tidy card icon sizes
- [#23228](https://github.com/unslothai/unsloth/pull/23228) TP GRPO: size the prompt repeat block for one shared tensor parallel batch
- [#23229](https://github.com/unslothai/unsloth/pull/23229) Studio LTX-2.5: keep warm Gemma rows when one batch prompt is cold
- [#23219](https://github.com/unslothai/unsloth/pull/23219) Studio INT8: pre-raced CUTLASS verdicts for FLUX.2-klein-4B and batch-4 rows on RTX 3090 / 4090
- [#23232](https://github.com/unslothai/unsloth/pull/23232) QAT full fine-tuning: recompute trainable vocabulary sized INT4 weights per row block when memory runs short
- [#23220](https://github.com/unslothai/unsloth/pull/23220) Studio: train a DSpark drafter for Qwen3 after the fine-tune
- [#23225](https://github.com/unslothai/unsloth/pull/23225) Studio tests: integrated GPU pin guard and an order-dependent strided attention test
- [#23222](https://github.com/unslothai/unsloth/pull/23222) Tests: keep large-head direct kernel tests on ROCm, skip only the TMA path counts there
- [#23218](https://github.com/unslothai/unsloth/pull/23218) TP vocab-parallel CE: share one dense local gradient between the normalizer and the target logit
- [#23209](https://github.com/unslothai/unsloth/pull/23209) Packed GGUF: keep the selected attention on repeated default loads without kernels
- [#23213](https://github.com/unslothai/unsloth/pull/23213) Studio: QAT distillation weight control next to the QAT scheme picker
- [#23216](https://github.com/unslothai/unsloth/pull/23216) Tests: skip NVIDIA-only FP8 one-pass and large-head kernel tests where they cannot run
- [#23211](https://github.com/unslothai/unsloth/pull/23211) Studio: keep the CPU experts for Qwen4 on a 6 GB card behind a weak PCIe link
- [#23210](https://github.com/unslothai/unsloth/pull/23210) Studio H3: dequantize the fp16 INT8 text encoder straight to half rows
- [#23207](https://github.com/unslothai/unsloth/pull/23207) QAT: fake quantize vocabulary sized frozen INT4 weights in row blocks on a memo miss
- [#23205](https://github.com/unslothai/unsloth/pull/23205) Muon distributed_ns: split Newton-Schulz under Trainer DDP (Unsloth's cache step hooks, DDP found after the heap freeze)
- [#23201](https://github.com/unslothai/unsloth/pull/23201) Studio LTX-2.5: stream the text encoder under Balanced when it does not fit the card
- [#23203](https://github.com/unslothai/unsloth/pull/23203) Studio: free each LTX-2 VAE up block input before its full-resolution resnets
- [#23199](https://github.com/unslothai/unsloth/pull/23199) Studio desktop: stop a zoomed-out app cutting off the browser page's left and top
- [#23198](https://github.com/unslothai/unsloth/pull/23198) Studio: pass QAT distillation (qat_distill) through as a training request field
- [#23197](https://github.com/unslothai/unsloth/pull/23197) fp8 QAT: rowwise fake quantization in one FP32 scratch buffer
- [#23146](https://github.com/unslothai/unsloth/pull/23146) Muon unbatched experts: tall experts copy instead of writing through a transposed slice (bitwise on AVX2 BLAS, red since #23055)
- [#23194](https://github.com/unslothai/unsloth/pull/23194) Studio ROCm conv3d: keep the Triton path retryable after a HIP allocation failure
- [#23192](https://github.com/unslothai/unsloth/pull/23192) Studio LTX-2 VAE: retry a failed minimum tile once with minimum temporal conv chunks
- [#23193](https://github.com/unslothai/unsloth/pull/23193) Studio: two 896-token prefill passes for spilled Gemma 4 26B + MTP on 12 GB cards
- [#23190](https://github.com/unslothai/unsloth/pull/23190) TP vocab-parallel SFT CE: keep row reductions out of checkpoint replay
- [#23191](https://github.com/unslothai/unsloth/pull/23191) QAT distillation: skip the unused fused CE gradient for pure KD
- [#23189](https://github.com/unslothai/unsloth/pull/23189) Muon CPU: free the Gram iterates before the Newton-Schulz projection
- [#23186](https://github.com/unslothai/unsloth/pull/23186) Ulysses on CPU sdpa: share one sliding-window mask across the layers of a forward
- [#23187](https://github.com/unslothai/unsloth/pull/23187) Studio: keep the CPU experts for a looped Inkling-2 on a weak PCIe link
- [#23185](https://github.com/unslothai/unsloth/pull/23185) CPU Ulysses: carry document lengths for BFD packed and padding-free SFT batches
- [#23184](https://github.com/unslothai/unsloth/pull/23184) Studio MiniMax-H3-Image: return weights to the host when a streamed block or sequential component fails part way
- [#23182](https://github.com/unslothai/unsloth/pull/23182) Studio: key ROCm Conv3d weight packs on the source weight and its current storage
- [#23178](https://github.com/unslothai/unsloth/pull/23178) Studio MiniMax-H3: keep only the decoded Ref2VA reference frames the render reads
- [#23181](https://github.com/unslothai/unsloth/pull/23181) Studio: Trim comments in the browser Changes view
- [#23176](https://github.com/unslothai/unsloth/pull/23176) Studio LTX-2 deferred VAE columns: read the per-thread compiling flag (diffusion lane red on main)
- [#23173](https://github.com/unslothai/unsloth/pull/23173) Studio: put a streamed group back on its host copies when its upload fails part way
- [#23174](https://github.com/unslothai/unsloth/pull/23174) Expert parallel grouped local experts: release the packed gate/up output once both expert LoRA sums replace its views
- [#23170](https://github.com/unslothai/unsloth/pull/23170) bnb stand-in FSDP2 clipping test: skip worker teardown after a clean finish
- [#23171](https://github.com/unslothai/unsloth/pull/23171) Studio LTX-2.5: return a partially moved Gemma encoder home before the CPU retry
- [#23169](https://github.com/unslothai/unsloth/pull/23169) TP RL scorer: reuse softmax row statistics on checkpoint replay
- [#23168](https://github.com/unslothai/unsloth/pull/23168) AdamW4bit: tile the CPU float32-state step and skip the unused rounding index
- [#23167](https://github.com/unslothai/unsloth/pull/23167) Studio: keep the CPU experts for a spilled Qwen4 on a weak PCIe link
- [#23166](https://github.com/unslothai/unsloth/pull/23166) Studio: keep the expert cache share for Auto-promoted DFlash on spilled Qwen4
- [#23151](https://github.com/unslothai/unsloth/pull/23151) Studio Wan two-card decode: assemble split tiles straight into one home-card output
- [#23161](https://github.com/unslothai/unsloth/pull/23161) GGUF loads: read the vocabulary arrays whole instead of element by element
- [#23160](https://github.com/unslothai/unsloth/pull/23160) Studio MiniMax-H3: roll back a partially onloaded group when a re-fit promotion fails
- [#23150](https://github.com/unslothai/unsloth/pull/23150) Studio LTX-2.5: read the per-thread compiling flag (diffusion lane red since #23139)
- [#23155](https://github.com/unslothai/unsloth/pull/23155) Studio LTX-2: defer the one-row VAE tile accumulator until every column has decoded
- [#23156](https://github.com/unslothai/unsloth/pull/23156) Studio LTX-2.5: roll back a partially failed upsampler move
- [#23153](https://github.com/unslothai/unsloth/pull/23153) Studio offload: share one host pin for tied parameters across offload groups
- [#23152](https://github.com/unslothai/unsloth/pull/23152) Studio Wan: recheck pairing eligibility when restoring a saved plan
- [#23147](https://github.com/unslothai/unsloth/pull/23147) QAT int4 expert stacks: quantize the export values in one FP32 scratch buffer
- [#23145](https://github.com/unslothai/unsloth/pull/23145) Studio Qwen-Image-2.1: join text and projected target once in prefill and release the projections
- [#23144](https://github.com/unslothai/unsloth/pull/23144) Studio RDNA W8A8: redirect discarded GEMM lanes to index 0 on the short-K tile
- [#23128](https://github.com/unslothai/unsloth/pull/23128) Tests: re-set the torch thread count after every test (rest-3 worker aborts in gemma3 flex since #23013)
- [#23143](https://github.com/unslothai/unsloth/pull/23143) ROCm: apply the AOTriton SDPA self-check to Hugging Face attention too
- [#23139](https://github.com/unslothai/unsloth/pull/23139) Studio LTX-2.5: shorter VAE decode tensor lifetimes, same output bytes
- [#23142](https://github.com/unslothai/unsloth/pull/23142) ROCm: remember a passing AOTriton SDPA self-check across processes
- [#23131](https://github.com/unslothai/unsloth/pull/23131) CI guards: 8-bit AdamW _fma_moment constexpr comment, TP expert pad test port (rest lane red since #23102, #23098)
- [#23138](https://github.com/unslothai/unsloth/pull/23138) Studio Windows ROCm: read LTX replicated edge frames inside the per-tap VAE convolution instead of padding the input
- [#23134](https://github.com/unslothai/unsloth/pull/23134) Graph decode: write a warm generate's prefill KV into the resident decode buffer
- [#23130](https://github.com/unslothai/unsloth/pull/23130) Studio TP-2: release reduced partials after their residual read
- [#23129](https://github.com/unslothai/unsloth/pull/23129) Studio TP-2: do not leave a host-only HostSwap entry when device scratch allocation fails
- [#23127](https://github.com/unslothai/unsloth/pull/23127) Qwen4: mark packed seq_idx, counts mask and PLE outputs dynamic so step 2 does not recompile
- [#23126](https://github.com/unslothai/unsloth/pull/23126) Studio: keep flash attention on for Inkling 2 on Metal builds that run the indexed bias on the GPU
- [#23125](https://github.com/unslothai/unsloth/pull/23125) Studio MPS: one-pass Metal widen for stored fp8 / int8 weights
- [#23124](https://github.com/unslothai/unsloth/pull/23124) Studio MiniMax-H3: free encoder shortcuts, decoder projections and attention outputs as soon as they are consumed
- [#23113](https://github.com/unslothai/unsloth/pull/23113) TP data-parallel gathers: detach metrics before all_gather_into_tensor (dp > 1 training red since #23047)
- [#23122](https://github.com/unslothai/unsloth/pull/23122) Studio i18n: translate the Characters bulk-select strings in every overlay (i18n strict check red since #22948)
- [#23111](https://github.com/unslothai/unsloth/pull/23111) CI guards: INT4 WORDS constexpr comment, chat Files shortcut in the area matrix, UTF-8 in the launch plan harness (red since #23081, #23076, #23068)
- [#23120](https://github.com/unslothai/unsloth/pull/23120) Distillation terminal gap on a vocab-parallel head: project only the stop rows
- [#23123](https://github.com/unslothai/unsloth/pull/23123) Studio gfx1151: race the RDNA int8 GEMM tiles in idle time instead of on the first render
- [#23117](https://github.com/unslothai/unsloth/pull/23117) Studio: size FP8 experts Core keeps FP8 on sm80 with the keep opt-in
- [#23100](https://github.com/unslothai/unsloth/pull/23100) Studio: skip the spilled Qwen4 cache-share cap when the expert cache cannot launch
- [#23119](https://github.com/unslothai/unsloth/pull/23119) GGUF loads: parse the file's metadata once per load, not once per config / tokenizer read
- [#23121](https://github.com/unslothai/unsloth/pull/23121) AsyncDistillation fused JSD: take the entropy metric from the score pass, one vocabulary projection fewer
- [#23116](https://github.com/unslothai/unsloth/pull/23116) Studio video: copy each uint8 clip into the batch as it lands instead of stacking all pinned clips
- [#23107](https://github.com/unslothai/unsloth/pull/23107) Drop the dequant cache budget when auto mode turns off with an empty cache
- [#23102](https://github.com/unslothai/unsloth/pull/23102) ROCm: run 8-bit / 32-bit AdamW on Unsloth's Triton route instead of bitsandbytes' per-weight ROCm kernel
- [#23109](https://github.com/unslothai/unsloth/pull/23109) Pass the FP8 block size into FP8BlockQuantLinear explicitly
- [#22980](https://github.com/unslothai/unsloth/pull/22980) GGUF stream merge: float64 LoRA delta so a row does not depend on its tile (row-tile test red on AVX2 BLAS since #22910)
- [#23108](https://github.com/unslothai/unsloth/pull/23108) Add the bias inside the NF4 rows GEMV before rounding
- [#23114](https://github.com/unslothai/unsloth/pull/23114) Studio: pass UNSLOTH_FP8_EXPERTS_KEEP_SM80 through as a training request field
- [#23098](https://github.com/unslothai/unsloth/pull/23098) TP / EP uneven expert split: build only the local padded shard
- [#23101](https://github.com/unslothai/unsloth/pull/23101) Studio: H3 video download planner checks the RDNA int8 route on the selected GPU
- [#23106](https://github.com/unslothai/unsloth/pull/23106) Studio ROCm: share mapped weights before auto tensor parallel copies the denoiser shards
- [#23105](https://github.com/unslothai/unsloth/pull/23105) Studio: roll back a resident group move that fails part way
- [#23104](https://github.com/unslothai/unsloth/pull/23104) Studio: LTX-2.5 idle batch compile honours the batch row cap and frees its input clones
- [#23103](https://github.com/unslothai/unsloth/pull/23103) Studio: seeded image batching admits only the batch size its quality verdict measured
- [#23093](https://github.com/unslothai/unsloth/pull/23093) Pipeline parallel x FSDP2: keep accumulated gradients across an eval of a new shape
- [#23096](https://github.com/unslothai/unsloth/pull/23096) QAT expert stacks: per-expert NVFP4 fallback under torch.compile on torchao < 0.18
- [#23090](https://github.com/unslothai/unsloth/pull/23090) Tests: TP / PP direct-scaling CUDA case skips on the real CUDA probe (studio lane red since #23059)
- [#23082](https://github.com/unslothai/unsloth/pull/23082) Studio: on a spilled Qwen4, trade Auto context for expert cache
- [#23099](https://github.com/unslothai/unsloth/pull/23099) Bump installer pin to unsloth 2026.12.8
- [#22966](https://github.com/unslothai/unsloth/pull/22966) Studio: shrink the prompt cache instead of skipping the ROCm expert copy
- [#23094](https://github.com/unslothai/unsloth/pull/23094) Studio: Show chat edits as a Changes view in the browser panel
- [#23087](https://github.com/unslothai/unsloth/pull/23087) Expert replica and TP data-parallel gradient sync: one foreach copy per reduced bucket
- [#23095](https://github.com/unslothai/unsloth/pull/23095) load_in_8bit auto pick: check the device_map target GPU, not the current one
- [#23097](https://github.com/unslothai/unsloth/pull/23097) LoRA GGUF export: fold expert stacks with the rank they trained at
- [#23091](https://github.com/unslothai/unsloth/pull/23091) FSDP2 8-bit optimizer export: gather each decoded moment before decoding the next
- [#23092](https://github.com/unslothai/unsloth/pull/23092) Muon 8-bit momentum: convert dense resume checkpoints in bounded tiles
- [#23084](https://github.com/unslothai/unsloth/pull/23084) Scaled GGUF experts: scale routed rows without float32 activation copies
- [#23076](https://github.com/unslothai/unsloth/pull/23076) Studio: Redesign the chat Files popover with code, HTML and text previews
- [#23083](https://github.com/unslothai/unsloth/pull/23083) Inkling 2 residual kernels follow the Triton conventions; TP / DP gather test uses the shared port (rest lane red since #23045, #23047)
- [#23085](https://github.com/unslothai/unsloth/pull/23085) GGUF dense base export: flush a full shard before copying the next weight to the host
- [#23088](https://github.com/unslothai/unsloth/pull/23088) QAT distillation: save only candidate KD gradients in the dense top-k fallback
- [#23068](https://github.com/unslothai/unsloth/pull/23068) Studio: guard launch plans on CPU runners (hardware matrix, invariants, golden table)
- [#23070](https://github.com/unslothai/unsloth/pull/23070) TP vocab entropy backward: reuse the softmax tiles in place during GRPO
- [#23079](https://github.com/unslothai/unsloth/pull/23079) Swap TinyGEMM nibbles in bytes when repacking INT4 weights
- [#23078](https://github.com/unslothai/unsloth/pull/23078) Native TP: gather vocab-parallel head rows directly for no-grad dense scoring
- [#23080](https://github.com/unslothai/unsloth/pull/23080) Check INT4 repacks in row chunks instead of two whole-weight decodes
- [#23081](https://github.com/unslothai/unsloth/pull/23081) Pack INT4 checkpoint words inside the inverse layout kernel
- [#23069](https://github.com/unslothai/unsloth/pull/23069) Risky loader baseline: record the Inkling 2 residual kernel standalone fallback (Source lint red since #23045)

#### 🐛 New Issues
- [#23195](https://github.com/unslothai/unsloth/issues/23195) [Bug] Fully updated doesnt reflect `feature request` `bug` 💬2
- [#23208](https://github.com/unslothai/unsloth/issues/23208) [Bug] Discord login renders a blank page in the Windows desktop browser panel 💬1
- [#23086](https://github.com/unslothai/unsloth/issues/23086) [Bug] Update Struck `feature request` `bug` 💬1
- [#23137](https://github.com/unslothai/unsloth/issues/23137) [Studio] Managed Strata fails with custom Qwen4-35B-A3B GSQ-RCO GGUF models — missing shard, model recognition, custom config and inference errors `feature request` `bug` 💬1
- [#23118](https://github.com/unslothai/unsloth/issues/23118) [Bug] Web search splices irrelevant images under conceptual headings (extractListSubjects) `feature request` `bug`
- [#23162](https://github.com/unslothai/unsloth/issues/23162) [Bug] Studio: WebP attachments are missing from chat PDF exports
- [#23164](https://github.com/unslothai/unsloth/issues/23164) [Bug] Studio: agent runs stop on the second tool call because call_0 repeats
- [#23175](https://github.com/unslothai/unsloth/issues/23175) [Bug] Studio agent is not faithful to injected AGENTS.md rules and neglects them excessively `feature request` `bug`
- [#23269](https://github.com/unslothai/unsloth/issues/23269) [Feature] Please add the AI conversation end time to the chat. `feature request`
- [#23140](https://github.com/unslothai/unsloth/issues/23140) [Bug] Qwen4-35B-A3B: immediate garbled output from token 1, reproduces identically on Vulkan AND upstream ROCm/HIP, on both UD-IQ4_XS and UD-Q3_K_XL
- [#23177](https://github.com/unslothai/unsloth/issues/23177) [Bug] Reduced context window with Inkling-2-Mini after update to `v0.1.934-beta`, despite using same model and quant settings `feature request` `bug`
- [#23180](https://github.com/unslothai/unsloth/issues/23180) [Feature] A better lorebook manager `feature request`
- [#23159](https://github.com/unslothai/unsloth/issues/23159) [Feature] Studio: filter model hub results by inference engine (e.g. only what Strata can load)
- [#23132](https://github.com/unslothai/unsloth/issues/23132) [Feature Request] Route Chat Attachments to Workspace via Drag & Drop
- [#23133](https://github.com/unslothai/unsloth/issues/23133) [Feature] models ACL for API keys akin to the model ACL for webpage accounts `feature request`

#### 🔒 Closed Issues
- [#21488](https://github.com/unslothai/unsloth/issues/21488) WORKING Snapdragon NPU Support on Unsloth Desktop. LITERALLY FINISHED, looking for guidance
- [#23208](https://github.com/unslothai/unsloth/issues/23208) [Bug] Discord login renders a blank page in the Windows desktop browser panel
- [#22947](https://github.com/unslothai/unsloth/issues/22947) Supported Studio GGUF unload and cold maintenance verification on Windows

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,249 · **Open issues:** 433 · **Last push:** 4h ago

On December 13, 2026, AIBrix saw routine maintenance with no new releases. Significant merged pull requests included the addition of trace characterization tools for LLM-inference arrival traces in #3840 and an update to apply the pod blacklist to PD and E+PD pods in #3796. Notably, documentation was enhanced with the addition of a sample for the vLLM-Omni Talker autoscaling in #3830 and a new Integrations section in #3849. A critical new issue surfaced, labeled as #3846, where the batch worker pod cannot read its input due to uninitialized batch storage outside the BatchDriver context.

#### ✅ Merged PRs
- [#3828](https://github.com/vllm-project/aibrix/pull/3828) [Misc] Parse histogram bucket bounds twice per export instead of four times
- [#3796](https://github.com/vllm-project/aibrix/pull/3796) [Feat] Apply the pod blacklist to PD and E+PD pods
- [#3830](https://github.com/vllm-project/aibrix/pull/3830) [Docs] Add vLLM-Omni Talker autoscaling sample
- [#3849](https://github.com/vllm-project/aibrix/pull/3849) [Docs] Add an Integrations section
- [#3841](https://github.com/vllm-project/aibrix/pull/3841) [CI] Load e2e images onto kind workers only and build test images with bake
- [#3848](https://github.com/vllm-project/aibrix/pull/3848) [CI] Shorten the kubelet sync period in the smoke kind cluster
- [#3358](https://github.com/vllm-project/aibrix/pull/3358) [Bug] Bound runtime engine shutdown with a force-stop grace period
- [#3842](https://github.com/vllm-project/aibrix/pull/3842) [CI] Shorten the kubelet sync period in the installation kind cluster
- [#3840](https://github.com/vllm-project/aibrix/pull/3840) [Feat] Add trace characterization tools for LLM-inference arrival traces

#### 🐛 New Issues
- [#3846](https://github.com/vllm-project/aibrix/issues/3846) [Bug] Batch worker pod cannot read its input: batch storage is never initialised outside BatchDriver `kind/bug` `area/testing` `area/runtime` `area/batch` 💬3
- [#3853](https://github.com/vllm-project/aibrix/issues/3853) [RFC]: Reduce Node label event fan-out without breaking custom nodeSelector semantics `triage/needs-information` `kind/feature` `area/orchestration` `RFC` 💬2
- [#3847](https://github.com/vllm-project/aibrix/issues/3847) [Bug] Gateway returns 500 for an unknown user `area/gateway` `kind/misc` `bug` 💬2

#### 🔒 Closed Issues
- [#3837](https://github.com/vllm-project/aibrix/issues/3837) [Bug] Gateway inference spans miss PD prefill time and combined pods report negative routing latency
- [#3846](https://github.com/vllm-project/aibrix/issues/3846) [Bug] Batch worker pod cannot read its input: batch storage is never initialised outside BatchDriver
- [#3836](https://github.com/vllm-project/aibrix/issues/3836) [Bug] metadata-service /v1/models can block the event loop when Kubernetes config or RBAC is missing

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,699 · **Open issues:** 742 · **Last push:** 4h ago

On December 13, 2026, there were no new releases for Semantic Router. The day saw several significant merged pull requests, including the addition of the Baseten provider and model mappings in PR #8758, and the integration of the d3.1-nano model as a built-in Decision 3.0 option in PR #8692. Additionally, a bug fix in PR #8747 improved retry logic for timeouts in the Redis Responses store. Among the newly reported issues, bug #8762 concerning stale session timelines due to Routing Memory Refresh has garnered attention. Overall, it was a productive day with enhancements to features and important stability fixes being implemented.

#### ✅ Merged PRs
- [#8541](https://github.com/vllm-project/semantic-router/pull/8541) [Test] Record the vela3_pico family on CUDA
- [#8659](https://github.com/vllm-project/semantic-router/pull/8659) [Bug] Clamp available tokens at zero in overdrawn local buckets
- [#8758](https://github.com/vllm-project/semantic-router/pull/8758) [Feature] Add Baseten provider and model mappings
- [#8692](https://github.com/vllm-project/semantic-router/pull/8692) [Feature] Add d3.1-nano as a built-in Decision 3.0 model
- [#7589](https://github.com/vllm-project/semantic-router/pull/7589) [Feature] recipe-lab sub 12: Derive search state, diagnose posture and export selective memory
- [#8747](https://github.com/vllm-project/semantic-router/pull/8747) [Bug] Retry an inner dial timeout in the Redis Responses store while the failover budget remains
- [#8752](https://github.com/vllm-project/semantic-router/pull/8752) [Feature] Read a bare re-ask as feedback: a re-ask cue that stands in for negative-implicit and counts as a repeated instruction
- [#8561](https://github.com/vllm-project/semantic-router/pull/8561) [Feature] Helm: opt-in ConfigMap directory mount so saved config activates without a rollout
- [#8463](https://github.com/vllm-project/semantic-router/pull/8463) [Docs] Say escalate confidence is uncalibrated and show how to choose gte

#### 🐛 New Issues
- [#8762](https://github.com/vllm-project/semantic-router/issues/8762) [Bug] Routing Memory Refresh leaves the selected session timeline stale `bug` `accepted` `in-progress` `wg/mom-routing` 💬4
- [#8721](https://github.com/vllm-project/semantic-router/issues/8721) [Feature] Add Baseten provider and model mappings `enhancement` `accepted` `in-progress` `wg/data-plane-networking` 💬4
- [#8766](https://github.com/vllm-project/semantic-router/issues/8766) [Bug] Helm renders duplicate /app/config-live mounts when live reload is enabled `bug` `accepted` `ready-for-dev` `wg/enterprise-environment` 💬2
- [#8761](https://github.com/vllm-project/semantic-router/issues/8761) [Bug] Router and Dashboard still resolve klauspost/compress v1.18.4 `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#8763](https://github.com/vllm-project/semantic-router/issues/8763) [Bug] DSL decompile and format drop a systemone rule's input.session_memory `bug` `needs-acceptance` `wg/mom-routing` 💬1
- [#8746](https://github.com/vllm-project/semantic-router/issues/8746) [Bug] The Redis Responses store gives up on a dial timeout go-redis reports as context.DeadlineExceeded `bug` `accepted` `wg/agentic-context` 💬1
- [#8741](https://github.com/vllm-project/semantic-router/issues/8741) [Bug] KServe deployment preview applies and patches Services with --dry-run `bug` `accepted` `wg/enterprise-environment` 💬1
- [#8750](https://github.com/vllm-project/semantic-router/issues/8750) [Bug] CLI setup-wait test can race the config unlock `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬1
- [#8731](https://github.com/vllm-project/semantic-router/issues/8731) [Bug] One session's failures open the fallback circuit breaker for every user `bug` `accepted` `wg/mom-routing` 💬1
- [#8726](https://github.com/vllm-project/semantic-router/issues/8726) [Bug] Router Replay doesn't record why a fallback candidate was skipped `bug` `accepted` `wg/mom-routing` 💬1
- [#8737](https://github.com/vllm-project/semantic-router/issues/8737) [Bug] The Redis Responses store doesn't retry NOREPLICAS during a failover `bug` `accepted` `wg/agentic-context` 💬1
- [#8724](https://github.com/vllm-project/semantic-router/issues/8724) [Bug] Requests that set prompt_cache_retention are refused with 400 `bug` `accepted` `wg/data-plane-networking` 💬1
- [#8773](https://github.com/vllm-project/semantic-router/issues/8773) [Bug] JSON ingestion changes large integer values in vector store chunks `needs-acceptance` `wg/data-plane-networking`
- [#8774](https://github.com/vllm-project/semantic-router/issues/8774) [Bug] A leading developer or system input item is listed twice when Responses instructions are omitted `needs-acceptance` `wg/data-plane-networking`
- [#8768](https://github.com/vllm-project/semantic-router/issues/8768) [Bug] Fused classification accepts duplicate result indices within one call `needs-acceptance` `wg/router-models-inference-runtime`
- [#8735](https://github.com/vllm-project/semantic-router/issues/8735) [Bug] A tool turn loses its held decision when the client sends a tool result's media as a user message `bug` `accepted` `wg/mom-routing`

#### 🔒 Closed Issues
- [#4877](https://github.com/vllm-project/semantic-router/issues/4877) [Bug] Router Memory Update semantics differ across backends
- [#8656](https://github.com/vllm-project/semantic-router/issues/8656) [Bug] Overdrawn local token buckets report negative quota and reject zero-token requests
- [#7588](https://github.com/vllm-project/semantic-router/issues/7588) [Feature] recipe-lab sub-issue 12: Derive search state, diagnose posture and export selective memory
- [#8425](https://github.com/vllm-project/semantic-router/issues/8425) [Bug] Escalate confidence on full answers stays above 0.8, so the documented `gte: 0.72` never escalates
- [#8448](https://github.com/vllm-project/semantic-router/issues/8448) [Bug] Static vector-store chunking ignores an explicit zero overlap
- [#4934](https://github.com/vllm-project/semantic-router/issues/4934) [Feature] Assess a Ryzen AI NPU path for the AMD AI PC profile
- [#8526](https://github.com/vllm-project/semantic-router/issues/8526) [Feature] Record the vela3_pico family on CUDA
- [#8676](https://github.com/vllm-project/semantic-router/issues/8676) [Feature] Add d3.1-nano as a built-in Decision 3.0 model
- [#8686](https://github.com/vllm-project/semantic-router/issues/8686) [Feature] List d3.1-nano in the router and dashboard catalogs
- [#8449](https://github.com/vllm-project/semantic-router/issues/8449) [Feature] Helm: opt-in ConfigMap directory mount so saved config activates without a rollout
- [#8180](https://github.com/vllm-project/semantic-router/issues/8180) [Bug] Register original MMLU benchmark to the correct dataset implementation
- [#8746](https://github.com/vllm-project/semantic-router/issues/8746) [Bug] The Redis Responses store gives up on a dial timeout go-redis reports as context.DeadlineExceeded
- [#8731](https://github.com/vllm-project/semantic-router/issues/8731) [Bug] One session's failures open the fallback circuit breaker for every user
- [#8726](https://github.com/vllm-project/semantic-router/issues/8726) [Bug] Router Replay doesn't record why a fallback candidate was skipped
- [#8737](https://github.com/vllm-project/semantic-router/issues/8737) [Bug] The Redis Responses store doesn't retry NOREPLICAS during a failover
- [#8724](https://github.com/vllm-project/semantic-router/issues/8724) [Bug] Requests that set prompt_cache_retention are refused with 400
- [#7535](https://github.com/vllm-project/semantic-router/issues/7535) [Feature] Exercise the Copilot CLI plugin's listener-rules path against a live Router
- [#8735](https://github.com/vllm-project/semantic-router/issues/8735) [Bug] A tool turn loses its held decision when the client sends a tool result's media as a user message

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*