# 📡 AI Ecosystem Digest — 2026-12-31

> Generated 2026-12-31 03:27 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 161,037 | 25 | 1 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 140,753 | 13 | 0 | 0 | 0 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,459 | 0 | 0 | 2 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,621 | 8 | 4 | 0 | 2 |
| [OpenCode](https://github.com/anomalyco/opencode) | 238,062 | 23 | 10 | 12 | 1 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,722 | 26 | 18 | 6 | 7 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 397,153 | 205 | 210 | 207 | 0 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 278,302 | 5 | 13 | 2 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,928 | 38 | 14 | 20 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,343 | 21 | 12 | 51 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 141,352 | 21 | 14 | 39 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 191,995 | 5 | 5 | 0 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 66,445 | 13 | 23 | 79 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 86,051 | 15 | 39 | 320 | 2 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,288 | 6 | 1 | 8 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 7,059 | 16 | 17 | 6 | 0 |

---

## ✨ Highlights

- **Gemini CLI** released [v0.76.0-nightly.20261230.g4b0312ccb](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261230.g4b0312ccb).
- **GitHub Copilot CLI** had two releases: [v1.0.130-20](https://github.com/github/copilot-cli/releases/tag/v1.0.130-20) and [v1.0.130-19](https://github.com/github/copilot-cli/releases/tag/v1.0.130-19).
- **OpenCode** merged [three significant PRs](https://github.com/anomalyco/opencode/pull/76521), [fixing core issues related to code automations](https://github.com/anomalyco/opencode/pull/77627) and [allowing for enhanced functionality](https://github.com/anomalyco/opencode/pull/77616).
- **Qwen Code** experienced high engagement with the new issue [#23363](https://github.com/QwenLM/qwen-code/issues/23363) attracting 23 comments about a CI failure.
- **OpenClaw** reported critical bugs in new issues, notably [#236509](https://github.com/openclaw/openclaw/issues/236509) which raised concerns over credential recovery loops, generating 9 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 161,037 · **Open issues:** 12,897 · **Last push:** 19h ago

December 31, 2026, was a quiet day for Claude Code, with no releases or merged pull requests reported. A variety of new issues were opened, with a notable feature request (#121665) for adding a camera option to the desktop app's menu, which highlights an increased focus on user interface enhancements. Additionally, users reported several bugs, including a critical issue (#121657) where plugins can no longer be temporarily disabled in the desktop client, impacting functionality significantly. Other issues of note include voice call reliability, with reports of problems in Brazilian Portuguese accents (#121534) and a failure of voice calls to be heard due to long Bash calls (#121668), reflecting ongoing challenges in voice interaction features.

#### 🐛 New Issues
- [#121665](https://github.com/anthropics/claude-code/issues/121665) [FEATURE] Desktop app: add a Camera option to the + menu `enhancement` `platform:macos` `area:desktop`
- [#121534](https://github.com/anthropics/claude-code/issues/121534) Voice calls: wrong Brazilian Portuguese accent, voice setting ignored `invalid` 💬1
- [#121657](https://github.com/anthropics/claude-code/issues/121657) [BUG] Can't temporarily disable plugins in the desktop client anymore `bug` `platform:windows` `regression` `area:plugins` 💬1
- [#121647](https://github.com/anthropics/claude-code/issues/121647) [BUG] VS Code extension: Focus Input moves focus more than once, so NVDA switches modes and can miss the prompt box `bug` `has repro` `platform:windows` `area:a11y` 💬1
- [#121650](https://github.com/anthropics/claude-code/issues/121650) [Bug] Opus 5.6 - Relayed instruction generalized into standing policy across agents after compaction `bug` `platform:macos` `area:model` 💬1
- [#121536](https://github.com/anthropics/claude-code/issues/121536) Short commands like `claude auth status` exit mid token refresh and lose the rotated refresh token, signing the user out `bug` `has repro` `platform:linux` `area:auth` 💬1
- [#121669](https://github.com/anthropics/claude-code/issues/121669) [FEATURE] Shorter slash-menu name for skills that a plugin's MCP server serves (plugin_<plugin>_<server>:<skill>) `enhancement` `platform:macos` `area:mcp` `area:skills`
- [#121668](https://github.com/anthropics/claude-code/issues/121668) [MODEL] Voice calls fail silently: a long foreground Bash call leaves the user unheard for minutes `bug` `platform:windows` `area:a11y` `area:bash`
- [#121667](https://github.com/anthropics/claude-code/issues/121667) [BUG] Voice call in a Claude Code project: replies appear in the project chat but aren't read aloud `bug` `platform:windows` `platform:android` `area:desktop`
- [#121666](https://github.com/anthropics/claude-code/issues/121666) I set this project up as a shared (organisational) project but it defaults to a… `bug`
- [#121664](https://github.com/anthropics/claude-code/issues/121664) I absolutely hate how the coordinator agent makes me go into a thread to copy a… `enhancement` `area:agents`
- [#121663](https://github.com/anthropics/claude-code/issues/121663) [BUG] Claude Approvals: "!pr/authors" still excludes an approver after their commits were force-pushed away `bug` `area:integrations`
- [#121662](https://github.com/anthropics/claude-code/issues/121662) Bug: Claude Code Desktop App Bypass Permission no Code Mode (REPL) `bug` `needs-info` `area:permissions` `area:desktop`
- [#121661](https://github.com/anthropics/claude-code/issues/121661) [BUG] /goal is silently stripped in Projects (Windows desktop app) `bug` `platform:windows` `area:desktop`
- [#121660](https://github.com/anthropics/claude-code/issues/121660) [Bug] Model Downgrade When Executing Sandbox Breakout Security Test Plan `bug` `platform:linux` `area:model`
- [#121659](https://github.com/anthropics/claude-code/issues/121659) [FEATURE] Suggest skill names in AskUserQuestion's "Type something else" field `enhancement` `platform:macos` `area:tui` `area:skills`
- [#121658](https://github.com/anthropics/claude-code/issues/121658) Bug Report: Missing Report Contents `bug` `platform:macos` `needs-info`
- [#121656](https://github.com/anthropics/claude-code/issues/121656) [BUG] deniedMcpServers misses claude.ai connectors that get a name suffix, and there is no way to allow only some connectors `bug` `platform:macos` `area:mcp` `area:permissions`
- [#121655](https://github.com/anthropics/claude-code/issues/121655) [Bug] Claude Code merged unreleasable version, misattributed CI failures to GitHub billing, requests usage reset `bug` `platform:macos` `area:cost` `area:model`
- [#121654](https://github.com/anthropics/claude-code/issues/121654) 早く音声会話ができるようにしてほしい。 `enhancement`
- [#121653](https://github.com/anthropics/claude-code/issues/121653) [BUG] Skill save cards are reported as shown, then refused as rate_limited with no count or reset time `bug` `area:tools` `area:skills`
- [#121652](https://github.com/anthropics/claude-code/issues/121652) [Bug] Opus 5.6 - Orchestrator conflates "publish issue" with "start work", assigns tasks to self and agents unprompted `bug` `platform:macos` `area:model` `area:agents`
- [#121651](https://github.com/anthropics/claude-code/issues/121651) [BUG] Desktop Code tab: clicking an answer button sends only its text and silently leaves pending inline comments unsent `bug` `has repro` `platform:windows` `area:desktop`
- [#121649](https://github.com/anthropics/claude-code/issues/121649) [FEATURE] Expose which background session a terminal pane is attached to `enhancement` `platform:macos` `area:agent-view`
- [#121648](https://github.com/anthropics/claude-code/issues/121648) [BUG] VS Code extension: session hangs on "Deciphering..." after a long Bash task, Remote Control disconnects `bug` `platform:windows` `area:ide` `platform:vscode`

#### 🔒 Closed Issues
- [#117132](https://github.com/anthropics/claude-code/issues/117132) [BUG] Skill save cards (propose_skills): undocumented account-wide rate limit after 6 cards, and the tool says "shown" before taking it back

### OpenAI Codex (`openai/codex`)

**Stars:** 140,753 · **Open issues:** 31,798 · **Last push:** 2d ago

On December 31, 2026, there were no new releases or merged pull requests for OpenAI Codex, indicating a day of routine maintenance. A notable new issue was raised regarding the ability to enforce a specific language for Codex progress updates, identified as issue #71863. Additionally, several issues related to account management and performance discrepancies were reported, including #71696 concerning persistent silent routing between different versions and #71858 highlighting an unexpected drop in weekly allowance tied to a sign-in delay. Other technical concerns included potential cybersecurity false positives during software QA on Windows and problematic behavior in the Linux sandbox.

#### 🐛 New Issues
- [#71863](https://github.com/openai/codex/issues/71863) Let users enforce a language for Codex progress updates, questions, and replies `enhancement` `model-behavior` `app` `config` 💬2
- [#71696](https://github.com/openai/codex/issues/71696) [Pro] Account-level silent routing from gpt-6.3-astra to gpt-5.6-luna persists after weekly quota reset (same-machine A/B control) `bug` `model-behavior` `rate-limits` `CLI` 💬2
- [#71858](https://github.com/openai/codex/issues/71858) [Pro][Dots] Only a dot waiting for a website sign-in was left running overnight, and my weekly allowance dropped 31 points (81% → 50%) `bug` `rate-limits` `app` `dots` 💬1
- [#71857](https://github.com/openai/codex/issues/71857) [Issue consolidation] Linux sandbox creates files and directories for permission enforcement `bug` `sandbox` `CLI` 💬1
- [#71855](https://github.com/openai/codex/issues/71855) Codex chose an authentication design, promised to remove it, paused installation, then refused `bug` `model-behavior` `app` `subagent` 💬1
- [#71853](https://github.com/openai/codex/issues/71853) Suspected cybersecurity false positive during authorised read-only software QA on Windows `bug` `windows-os` `app` `safety-check` 💬1
- [#71866](https://github.com/openai/codex/issues/71866) Codex Desktop: Let users choose how /side chats share context in each direction `enhancement` `app` `session`
- [#71865](https://github.com/openai/codex/issues/71865) [Codex Desktop] Compare iOS and Android side by side in a Devices panel, with support for physical devices `enhancement` `app` `computer-use`
- [#71864](https://github.com/openai/codex/issues/71864) Cybersecurity research tasks are over-restricted: attack and defense should be treated as one practice, not two `bug` `model-behavior` `CLI` `app`
- [#71862](https://github.com/openai/codex/issues/71862) Windows: versioned command runners accumulate in .sandbox-bin across updates (20 files, 127.5 MiB) `bug` `windows-os` `sandbox` `app`
- [#71859](https://github.com/openai/codex/issues/71859) Flexible Monthly Usage Limits and Credit Rollover for Plus and Pro Subscribers `enhancement` `codex-web` `rate-limits`
- [#71856](https://github.com/openai/codex/issues/71856) [macOS desktop] `latex` and `tex` fenced code blocks appear blank for a LaTeX macro definition `bug` `app`
- [#71854](https://github.com/openai/codex/issues/71854) [Windows Desktop] Archiving a Recent Tasks entry leaves a different active thread missing its paginated rollout `bug` `windows-os` `app` `app-server`

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 110,459 · **Open issues:** 955 · **Last push:** 2h ago

On December 31, 2026, Gemini CLI released v0.76.0-nightly.20261230.g4b0312ccb, which includes important fixes such as synchronizing initial IDE trust with workspace trust and hardening local subagent execution for improved failure feedback. Significant merged pull requests addressed issues in the core, including enhancements to ANSI-C quoting in shell policy checks and preventing headless exit_plan_mode from escalating to YOLO. There were no new issues reported in the last 24 hours, indicating a stable day for the project.

#### 🚀 New Releases
- [v0.76.0-nightly.20261230.g4b0312ccb](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261230.g4b0312ccb) Release v0.76.0-nightly.20261230.g4b0312ccb

#### ✅ Merged PRs
- [#31126](https://github.com/google-gemini/gemini-cli/pull/31126) fix(core): handle ANSI-C quoting and parsed substitutions in shell policy checks
- [#31123](https://github.com/google-gemini/gemini-cli/pull/31123) fix(core): prevent headless exit_plan_mode from escalating to YOLO

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,621 · **Open issues:** 2,282 · **Last push:** 2h ago

On December 31, 2026, GitHub Copilot CLI released two new versions, v1.0.130-20 and v1.0.130-19, introducing important fixes and improvements. Version 1.0.130-20 addressed issues with Gemini rejecting prompts involving recursive map values and ensured that context usage metrics were accurate before the first request. Meanwhile, v1.0.130-19 enhanced compaction reliability for tool-heavy conversations and fixed issues with prompt submission in the interactive CLI. Notably, a new issue (#5887) was raised regarding the rubber-duck agent being disabled with critic_unavailable settings, drawing attention to a potential configuration oversight. Overall, the day focused on refining existing capabilities and addressing user concerns rather than introducing new features.

#### 🚀 New Releases
- [v1.0.130-20](https://github.com/github/copilot-cli/releases/tag/v1.0.130-20) 1.0.130-20
- [v1.0.130-19](https://github.com/github/copilot-cli/releases/tag/v1.0.130-19) 1.0.130-19

#### 🐛 New Issues
- [#5883](https://github.com/github/copilot-cli/issues/5883) ista `triage` `invalid` 💬1
- [#5880](https://github.com/github/copilot-cli/issues/5880) Hi `invalid` 💬1
- [#5887](https://github.com/github/copilot-cli/issues/5887) rubber-duck: disabled with critic_unavailable on GPT parent models even when subagents.agents.rubber-duck.model is explicitly configured `triage`
- [#5881](https://github.com/github/copilot-cli/issues/5881) Cannot select long context in a --host-environment session `triage`
- [#5886](https://github.com/github/copilot-cli/issues/5886) Design defect: agents cannot execute their own CLI actions `triage`
- [#5885](https://github.com/github/copilot-cli/issues/5885) Resuming a session drops what `preToolUse` hooks changed, so the prompt cache is lost and Claude's reasoning is dropped `triage`
- [#5884](https://github.com/github/copilot-cli/issues/5884) Render LaTeX expressions in agent output `triage`
- [#5882](https://github.com/github/copilot-cli/issues/5882) Voice: runtime-downloaded onnxruntime-genai.dll is unsigned, so AppLocker/WDAC publisher rules block voice dictation on Windows `triage`

#### 🔒 Closed Issues
- [#5883](https://github.com/github/copilot-cli/issues/5883) ista
- [#5823](https://github.com/github/copilot-cli/issues/5823) Completion notification from a fast async background shell is delayed until a longer concurrent async shell finishes
- [#5767](https://github.com/github/copilot-cli/issues/5767) 400 with deepseek-flash-v4.1-1214
- [#5880](https://github.com/github/copilot-cli/issues/5880) Hi

### OpenCode (`anomalyco/opencode`)

**Stars:** 238,062 · **Open issues:** 3,817 · **Last push:** <1h ago

On December 31, 2026, OpenCode introduced `opencode-native` version 0.1.0-preview.11, a new terminal client written in Rust that mirrors the functionality of the existing `opencode` TUI. Key changes in the merged pull requests included significant improvements like the enforcement of full Code Mode runtime in code automations (PR #77616) and fixes to streamline the in-app browsing experience (PR #77605). Additionally, a crucial fix addressed issues with handling transient MCP negotiation failures (PR #77608). Among new issues, a notable concern reported was the inability to connect to the OpenCode server (Issue #77361), indicating potential server connectivity problems that may affect user experience.

#### 🚀 New Releases
- [cli-rs-v0.1.0-preview.11](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.11) opencode-native 0.1.0-preview.11

#### ✅ Merged PRs
- [#76521](https://github.com/anomalyco/opencode/pull/76521) fix(core): stop prompting for scoped ask rules when creating code automations
- [#77627](https://github.com/anomalyco/opencode/pull/77627) chore(ci): skip bot-scope runner on non-bot branches
- [#77616](https://github.com/anomalyco/opencode/pull/77616) feat(core): always enable full Code Mode runtime in code automations
- [#77612](https://github.com/anomalyco/opencode/pull/77612) fix(core): stop treating MCP probe 408 and 429 as legacy
- [#77613](https://github.com/anomalyco/opencode/pull/77613) refactor(core): always register built-in tool Code Mode metadata
- [#77605](https://github.com/anomalyco/opencode/pull/77605) fix(desktop): close in-app browse tool and preview gaps
- [#77609](https://github.com/anomalyco/opencode/pull/77609) refactor(core): drop redundant mode.full guard on repaired shell background
- [#77608](https://github.com/anomalyco/opencode/pull/77608) fix(core): handle transient MCP negotiation failures and short probes
- [#77603](https://github.com/anomalyco/opencode/pull/77603) refactor(desktop): always use full Code Mode timeline layout
- [#76523](https://github.com/anomalyco/opencode/pull/76523) fix(core): read config cold in Automation.list without booting locations
- [#75816](https://github.com/anomalyco/opencode/pull/75816) feat(core): enable full_codemode by default with model allowlist
- [#77600](https://github.com/anomalyco/opencode/pull/77600) fix(desktop): wait for command catalog before submitting slash commands

#### 🐛 New Issues
- [#77361](https://github.com/anomalyco/opencode/issues/77361) 配对失败Message: 无法连接到 OpenCode 服务器 💬6
- [#77527](https://github.com/anomalyco/opencode/issues/77527) Signing in again with the same OAuth account adds a duplicate account `type/bug` `status/repro-simulated` `area/auth` `version/v2` 💬6
- [#77571](https://github.com/anomalyco/opencode/issues/77571) tool.execute.before fires twice per call; second firing has no input and a different call id `type/bug` `area/plugins` `version/v2` `platform/linux` 💬6
- [#77394](https://github.com/anomalyco/opencode/issues/77394) mobile: Android app shows only first message in new session after Desktop auto-update to 2.7.0 `type/bug` `version/v2` `platform/windows` `area/mobile` 💬5
- [#77533](https://github.com/anomalyco/opencode/issues/77533) [Bug] Stream silently returns empty (infinite 0-token step-finish loop) with Zhipu Anthropic-compatible provider on CLI 1.19.6 `pending close` `triaging` `type/bug` `area/providers` 💬4
- [#77572](https://github.com/anomalyco/opencode/issues/77572) Web UI: mermaid diagrams re-render and flicker when resizing the right sidebar `type/bug` `status/repro-simulated` `area/web` `version/v2` 💬4
- [#77602](https://github.com/anomalyco/opencode/issues/77602) desktop: pasting WeChat screenshot image does nothing on Linux in 2.7.0 (clipboard BMP served as image/png) `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬3
- [#77569](https://github.com/anomalyco/opencode/issues/77569) [FEATURE]: Desktop: show top session tabs alongside the Recent sidebar `type/feature` `area/desktop` `version/v2` `platform/windows` 💬2
- [#77504](https://github.com/anomalyco/opencode/issues/77504) Skills, agents and commands are dropped when a frontmatter value starts with a quoted word `reproduced` `type/bug` `area/plugins` `version/v2` 💬3
- [#77586](https://github.com/anomalyco/opencode/issues/77586) Unable to use says free limit exceeded whereas i just registered my account `pending close` `triaging` `type/bug` `area/desktop` 💬3
- [#77629](https://github.com/anomalyco/opencode/issues/77629) Interrupting a session kills a background `shell` call and starts a new run `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#77626](https://github.com/anomalyco/opencode/issues/77626) ai: runTools dispatches unstarted sibling tool after AbortSignal aborts inside an earlier tool `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬2
- [#77519](https://github.com/anomalyco/opencode/issues/77519) Desktop browser fails with `ERR_TUNNEL_CONNECTION_FAILED` after `opencode pair --remote` `type/bug` `area/desktop` `version/v2` `platform/linux` 💬2
- [#77584](https://github.com/anomalyco/opencode/issues/77584) Nix Desktop build fails because system AWS-LC is missing `reproduced` `type/bug` `area/desktop` `version/v2` 💬2
- [#77622](https://github.com/anomalyco/opencode/issues/77622) Scheduled code automations do not scan file() global for permissions `status/repro-simulated` 💬1
- [#77624](https://github.com/anomalyco/opencode/issues/77624) [FEATURE]: Enhance structural visual hierarchy in High-readability timeline mode (Rune Desktop) `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#77620](https://github.com/anomalyco/opencode/issues/77620) [FEATURE]: Desktop: Allow projects/sessions sidebar visibility independently of tab layout `type/feature` `area/desktop` `version/v2` 💬1
- [#77618](https://github.com/anomalyco/opencode/issues/77618) [FEATURE]: Skill curator pass for home-memory skills (stale/duplicate report, archive on approval) `type/feature` `area/plugins` `version/v2` 💬1
- [#77611](https://github.com/anomalyco/opencode/issues/77611) [FEATURE]: Desktop window plugin API: timeline message rendering, mention providers, composer insert, and clipboard write `type/feature` `area/plugins` `version/v2` 💬1
- [#77606](https://github.com/anomalyco/opencode/issues/77606) Prompt picture viewing `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#77604](https://github.com/anomalyco/opencode/issues/77604) [FEATURE]: Restore "Running at bottom" option in Desktop sidebar `type/feature` `area/desktop` `version/v2` 💬1
- [#77598](https://github.com/anomalyco/opencode/issues/77598) desktop: fully typed slash commands submit as plain messages unless selected from the autocomplete dropdown `type/bug` `area/desktop` `version/v2` `platform/macos` 💬1
- [#77590](https://github.com/anomalyco/opencode/issues/77590) desktop: dragging an e-mail from Outlook inserts only the list row text instead of attaching the mail `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1

#### 🔒 Closed Issues
- [#77571](https://github.com/anomalyco/opencode/issues/77571) tool.execute.before fires twice per call; second firing has no input and a different call id
- [#77533](https://github.com/anomalyco/opencode/issues/77533) [Bug] Stream silently returns empty (infinite 0-token step-finish loop) with Zhipu Anthropic-compatible provider on CLI 1.19.6
- [#74299](https://github.com/anomalyco/opencode/issues/74299) Browser frames fails when a cached OOPIF session is unverified
- [#70726](https://github.com/anomalyco/opencode/issues/70726) browser.wait state "attached" requires visibility and "detached" accepts hidden elements
- [#77519](https://github.com/anomalyco/opencode/issues/77519) Desktop browser fails with `ERR_TUNNEL_CONNECTION_FAILED` after `opencode pair --remote`
- [#77620](https://github.com/anomalyco/opencode/issues/77620) [FEATURE]: Desktop: Allow projects/sessions sidebar visibility independently of tab layout
- [#77618](https://github.com/anomalyco/opencode/issues/77618) [FEATURE]: Skill curator pass for home-memory skills (stale/duplicate report, archive on approval)
- [#77606](https://github.com/anomalyco/opencode/issues/77606) Prompt picture viewing
- [#77604](https://github.com/anomalyco/opencode/issues/77604) [FEATURE]: Restore "Running at bottom" option in Desktop sidebar
- [#77598](https://github.com/anomalyco/opencode/issues/77598) desktop: fully typed slash commands submit as plain messages unless selected from the autocomplete dropdown

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,722 · **Open issues:** 2,663 · **Last push:** <1h ago

On December 31, 2026, Qwen Code released version v0.35.1 of its CLI, which notably introduced the ability for TypeScript and Python SDKs to default stream-JSON sessions to Ask Permissions on supporting CLIs, alongside new scheduling options for local daemon encrypted backups to Alibaba Cloud OSS. Additionally, version v0.35.0 was released, enhancing managed Agent sessions with new messaging features. Significant merged features included the implementation of tabbed technical diagrams in the Web Shell and improved session management by prioritizing user sessions. Among the new issues, a critical concern was raised regarding the failure of the CI for scheduled tasks, highlighting potential stability issues in testing frameworks.

#### 🚀 New Releases
- [sdk-typescript-v0.1.66](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.66) SDK TypeScript Release v0.1.66
- [v0.35.1](https://github.com/QwenLM/qwen-code/releases/tag/v0.35.1) Release v0.35.1
- [v0.35.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.35.0) Release v0.35.0
- [v0.35.0-nightly.20261230.f36ce0fa](https://github.com/QwenLM/qwen-code/releases/tag/v0.35.0-nightly.20261230.f36ce0fa) Release v0.35.0-nightly.20261230.f36ce0fa
- [sdk-typescript-v0.1.65](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.65) SDK TypeScript Release v0.1.65
- [desktop-v0.35.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.35.0) Qwen Code Desktop v0.35.0
- [bun-aot-preview-v0.35.0](https://github.com/QwenLM/qwen-code/releases/tag/bun-aot-preview-v0.35.0) Qwen Code Bun AOT Preview bun-aot-preview-v0.35.0

#### ✅ Merged PRs
- [#23186](https://github.com/QwenLM/qwen-code/pull/23186) feat(generated-ui): render tabbed technical diagrams in Web Shell
- [#23195](https://github.com/QwenLM/qwen-code/pull/23195) fix(permissions): Ask before a read-only shell command reads outside the workspace
- [#23250](https://github.com/QwenLM/qwen-code/pull/23250) feat(web-shell): Put own sessions first and fold scheduled runs in the sidebar
- [#23416](https://github.com/QwenLM/qwen-code/pull/23416) fix(vscode): use paperclip icon for composer attach-file button
- [#23248](https://github.com/QwenLM/qwen-code/pull/23248) fix(serve): restore user images when loading or waking a session
- [#23413](https://github.com/QwenLM/qwen-code/pull/23413) fix(serve): reject trailing-slash and glob pathspecs in Swarm diff and patch

#### 🐛 New Issues
- [#23363](https://github.com/QwenLM/qwen-code/issues/23363) Main CI failed: Qwen Code CI — src/routes/scheduled-tasks-webhooks.test.ts > … > settles per_run run history atomically and survives runtime… `status/needs-triage` `type/bug` 💬23
- [#23370](https://github.com/QwenLM/qwen-code/issues/23370) Swarm (Wave 3): Hybrid Swarm — Dynamic Workflows bridge, warm context forking, and offline Dream consolidation `status/in-review` `type/feature-request` `roadmap/multi-agent` 💬5
- [#23386](https://github.com/QwenLM/qwen-code/issues/23386) deflake: packages/serve/src/routes/scheduled-tasks-webhooks.test.ts › scheduled-tasks webhook management and trigger routes › settles per_run run history atomically and survives runtime close after admission `status/ready-for-agent` 💬4
- [#23411](https://github.com/QwenLM/qwen-code/issues/23411) VS Code chat shows two “+” buttons for different actions `status/in-review` `priority/P3` `category/ui` `scope/vscode` 💬3
- [#23358](https://github.com/QwenLM/qwen-code/issues/23358) Agent Team reuses the id of a deleted task, so a teammate can complete the wrong task `status/in-review` `priority/P2` `type/bug` `category/core` 💬3
- [#23252](https://github.com/QwenLM/qwen-code/issues/23252) Managed Agent: audit 56 LONGTEXT columns and support TEXT for bounded values `priority/P3` `status/needs-triage` `type/feature-request` `area: managed` 💬3
- [#23330](https://github.com/QwenLM/qwen-code/issues/23330) Repeated tool calls go undetected when run_shell_command keeps failing `priority/P2` `status/needs-triage` `type/bug` `category/core` 💬3
- [#23329](https://github.com/QwenLM/qwen-code/issues/23329) Bun AOT Stage 3: dogfooding soak, release.yml consolidation, Windows decision, and default standalone installer promotion `type/feature-request` `category/platform` `scope/installation` `scope/packaging` 💬3
- [#23285](https://github.com/QwenLM/qwen-code/issues/23285) bug(core,cli): compiledExtensionIndexV1 pins silently dropped for standby-bound workspace when a sibling workspace writes global extension-store/state.json `priority/P2` `type/bug` `category/core` `scope/extensions` 💬3
- [#23284](https://github.com/QwenLM/qwen-code/issues/23284) bug(core,serve): SkillManager misses workspace project skills for sessions started in subdirectory workingDir via bootstrap-and-prompt `priority/P2` `type/bug` `category/core` `scope/session-management` 💬3
- [#23421](https://github.com/QwenLM/qwen-code/issues/23421) Managed Agent: A Turn fails instead of moving to a new container when the external Worker was deleted within 30 s `priority/P1` `type/bug` `area: managed` `managed-agent-server` 💬2
- [#23393](https://github.com/QwenLM/qwen-code/issues/23393) AUTO mode: the classifier is not told that an earlier call was denied, so its bypass rule has nothing to act on `priority/P2` `type/bug` `category/security` `scope/core` 💬2
- [#23371](https://github.com/QwenLM/qwen-code/issues/23371) perf(managed-agent): avoid duplicate warmRuntime and uncached remote confirm() on hot Turns `status/in-review` `priority/P2` `type/bug` `category/performance` 💬2
- [#23387](https://github.com/QwenLM/qwen-code/issues/23387) Support per-subagent context window overrides `priority/P3` `status/needs-triage` `type/feature-request` `category/core` 💬2
- [#23212](https://github.com/QwenLM/qwen-code/issues/23212) feat(managed-agent): let embedded hosts pass modelSelection without registering a model catalog `priority/P2` `type/feature-request` `need-discussion` `area: managed` 💬2
- [#23365](https://github.com/QwenLM/qwen-code/issues/23365) fix(managed-agent): bound HarnessWorkPoll reply body to MEDIUMBLOB 0xFFFFFF limit (#23117 follow-up) `priority/P1` `type/bug` `area: managed` `managed-agent-server` 💬2
- [#23345](https://github.com/QwenLM/qwen-code/issues/23345) GPT-5.2/5.3 Chat and GPT-5.3 Codex-Spark get the 128K GPT-5 output limit, above what they accept `priority/P2` `type/bug` `scope/model-switching` 💬2
- [#23209](https://github.com/QwenLM/qwen-code/issues/23209) Managed Agent: Support dynamic instructions at Session and Turn scope `type/feature-request` `scope/session-management` `area: managed` `managed-agent-server` 💬2
- [#23324](https://github.com/QwenLM/qwen-code/issues/23324) Managed Agent: a cross-replica rename can fail the first Turn with managed_session_not_found `priority/P2` `type/bug` `scope/session-management` `managed-agent-server` 💬2
- [#23313](https://github.com/QwenLM/qwen-code/issues/23313) ci(security): provision separate preview-release GitHub Environment, credentials, and Aliyun RAM OIDC role (#20564) `priority/P1` `category/security` `scope/credential-security` `scope/ci-cd` 💬2
- [#23390](https://github.com/QwenLM/qwen-code/issues/23390) Main CI failed: SDK Java — RuntimeBrokerHttpExecutorTest.closeRejectsRunningAndQueuedRequestsAndStopsWorkers (+220 more) `status/needs-triage` `type/bug` 💬1
- [#23417](https://github.com/QwenLM/qwen-code/issues/23417) Daily dependency CVE audit failed `status/in-review` `scope/ci-cd` 💬1
- [#23410](https://github.com/QwenLM/qwen-code/issues/23410) Desktop Release Failed for 0.35.1 on 2026-12-31 `status/in-review` 💬1
- [#23354](https://github.com/QwenLM/qwen-code/issues/23354) Main CI failed: SDK Java — LocalPhysicalWorkerPoolGuardTest.cappedPoolRejectsStaleZeroUnregisterReplyAfterNewRegistration (+6 more) `status/needs-triage` `type/bug` 💬1
- [#23406](https://github.com/QwenLM/qwen-code/issues/23406) Windows: a managed session can't be opened again after a crash in the middle of a write (EPERM from ftruncate) `priority/P2` `type/bug` `category/core` `scope/session-management`
- [#23389](https://github.com/QwenLM/qwen-code/issues/23389) Main CI failed: tui-parity — installed/npm-distribution.test.ts > npx-lifecycle-enabled native uses actual installed entry and exits natur… `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-30)
- [#22686](https://github.com/QwenLM/qwen-code/issues/22686) Main CI failed: Qwen Code CI — src/process-env-guard.test.ts > … > allows only documented process-scoped process.env expressions
- [#23363](https://github.com/QwenLM/qwen-code/issues/23363) Main CI failed: Qwen Code CI — src/routes/scheduled-tasks-webhooks.test.ts > … > settles per_run run history atomically and survives runtime…
- [#20068](https://github.com/QwenLM/qwen-code/issues/20068) proposal(serve): design Hosted Session restore from a checkpoint and journal tail
- [#14540](https://github.com/QwenLM/qwen-code/issues/14540) Extension submission guidance: five independent media extensions by Ace Data Cloud
- [#23386](https://github.com/QwenLM/qwen-code/issues/23386) deflake: packages/serve/src/routes/scheduled-tasks-webhooks.test.ts › scheduled-tasks webhook management and trigger routes › settles per_run run history atomically and survives runtime close after admission
- [#20035](https://github.com/QwenLM/qwen-code/issues/20035) proposal(serve): remeasure the Hosted cold-open ceiling and how its cost grows with Session history
- [#23411](https://github.com/QwenLM/qwen-code/issues/23411) VS Code chat shows two “+” buttons for different actions
- [#23358](https://github.com/QwenLM/qwen-code/issues/23358) Agent Team reuses the id of a deleted task, so a teammate can complete the wrong task
- [#23252](https://github.com/QwenLM/qwen-code/issues/23252) Managed Agent: audit 56 LONGTEXT columns and support TEXT for bounded values
- [#23330](https://github.com/QwenLM/qwen-code/issues/23330) Repeated tool calls go undetected when run_shell_command keeps failing
- [#23285](https://github.com/QwenLM/qwen-code/issues/23285) bug(core,cli): compiledExtensionIndexV1 pins silently dropped for standby-bound workspace when a sibling workspace writes global extension-store/state.json
- [#23371](https://github.com/QwenLM/qwen-code/issues/23371) perf(managed-agent): avoid duplicate warmRuntime and uncached remote confirm() on hot Turns
- [#23209](https://github.com/QwenLM/qwen-code/issues/23209) Managed Agent: Support dynamic instructions at Session and Turn scope
- [#16962](https://github.com/QwenLM/qwen-code/issues/16962) "Ask for details": the side task's HTML file is never registered as a session artifact, so the turn-output card and preview never appear
- [#17369](https://github.com/QwenLM/qwen-code/issues/17369) Windows: four gitPull tests in git-branches.test.ts fail when the host git enables autocrlf
- [#23410](https://github.com/QwenLM/qwen-code/issues/23410) Desktop Release Failed for 0.35.1 on 2026-12-31
- [#23354](https://github.com/QwenLM/qwen-code/issues/23354) Main CI failed: SDK Java — LocalPhysicalWorkerPoolGuardTest.cappedPoolRejectsStaleZeroUnregisterReplyAfterNewRegistration (+6 more)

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

**Stars:** 397,153 · **Open issues:** 10,079 · **Last push:** <1h ago

On December 31, 2026, OpenClaw did not release any new versions, but several important fixes and improvements were merged. Notable changes include the restoration of activity recaps after refreshing model providers, alongside a fix that maintains fallback models when OpenAI or Anthropic encounters spending limits. The ClawRouter was enhanced to ensure continued responses from Claude when the model catalog is unavailable. Additionally, multiple bugs were addressed, including issues with session management and handling of parallel collector spawns that could exceed group limits. Among the new issues raised today, the credential recovery loop on macOS and the persistent downloading of public chat links after new messages were highlighted as particularly concerning.

#### ✅ Merged PRs
- [#236667](https://github.com/openclaw/openclaw/pull/236667) fix(gateway): restore activity recaps after refreshing one model provider
- [#236781](https://github.com/openclaw/openclaw/pull/236781) docs(update): drop the rollback preview that can refuse wrongly
- [#236646](https://github.com/openclaw/openclaw/pull/236646) fix(clawrouter): keep fallback models available when OpenAI or Anthropic hits a spending limit
- [#236699](https://github.com/openclaw/openclaw/pull/236699) improve: show which live output-limit request lost its terminal event
- [#218180](https://github.com/openclaw/openclaw/pull/218180) fix: show the model a spawned ACP child session really runs, not its parent's
- [#236696](https://github.com/openclaw/openclaw/pull/236696) fix(release): read back stable plugins without requiring beta promotion
- [#186889](https://github.com/openclaw/openclaw/pull/186889) fix(codex): don't resend a generated image the agent already sent as a copy
- [#210695](https://github.com/openclaw/openclaw/pull/210695) fix: tell A2A sessions from one peer apart in the sidebar
- [#236733](https://github.com/openclaw/openclaw/pull/236733) refactor(update): reuse plugin persistence test fixtures
- [#236632](https://github.com/openclaw/openclaw/pull/236632) fix: keep other ClawRouter providers usable when one runs out of budget
- [#236559](https://github.com/openclaw/openclaw/pull/236559) Validate DeepInfra hosted video references before returning results
- [#236642](https://github.com/openclaw/openclaw/pull/236642) fix(clawrouter): keep Claude replying when the model catalog is unavailable
- [#236724](https://github.com/openclaw/openclaw/pull/236724) fix: show the reasoning effort the model actually uses when reopening a chat
- [#197121](https://github.com/openclaw/openclaw/pull/197121) fix(channels): keep bundled companions in host scope (openclaw-ngui)
- [#236721](https://github.com/openclaw/openclaw/pull/236721) fix(update): allow going back to a version that can read the data
- [#227204](https://github.com/openclaw/openclaw/pull/227204) fix(daemon): decode systemd escapes when reading ExecStart paths
- [#236030](https://github.com/openclaw/openclaw/pull/236030) fix(sessions): warn when archiving a chat leaves automations running
- [#236353](https://github.com/openclaw/openclaw/pull/236353) fix: keep parallel collector spawns within group limits
- [#236485](https://github.com/openclaw/openclaw/pull/236485) fix: let people go back to a release after running a build from main
- [#236382](https://github.com/openclaw/openclaw/pull/236382) fix: free the disk space of deleted snapshot and restore copies on Windows
- [#209803](https://github.com/openclaw/openclaw/pull/209803) fix: tell users when an API key is paused after a billing error
- [#236737](https://github.com/openclaw/openclaw/pull/236737) fix: remove the temporary file when an update save fails
- [#236750](https://github.com/openclaw/openclaw/pull/236750) docs: tell Amazon Bedrock users to install the plugin first
- [#236760](https://github.com/openclaw/openclaw/pull/236760) fix(qa): verify MCP session cleanup when a Gateway chat is deleted
- [#231608](https://github.com/openclaw/openclaw/pull/231608) fix: stop posting footer-only messages on silent follow-up yields
- [#236754](https://github.com/openclaw/openclaw/pull/236754) fix(doctor): read heartbeat models with the prepared plugins
- [#227472](https://github.com/openclaw/openclaw/pull/227472) fix: deliver web push notifications after an idle connection drops
- [#175490](https://github.com/openclaw/openclaw/pull/175490) fix(wizard): honor effective plugin activation in configuration (#127578)
- [#192578](https://github.com/openclaw/openclaw/pull/192578) fix(whatsapp): avoid warnings for healthy idle connections
- [#228767](https://github.com/openclaw/openclaw/pull/228767) fix(mistral): estimate usage costs for GLM 5.3 aliases
- [#236753](https://github.com/openclaw/openclaw/pull/236753) fix(ci): split real-Gateway tests for exact PR builds
- [#236673](https://github.com/openclaw/openclaw/pull/236673) fix(acpx): clamp unsupported carried-over thinking levels on fallback
- [#236594](https://github.com/openclaw/openclaw/pull/236594) fix: let a continued automation or webhook session take its next turn on its existing worker
- [#236702](https://github.com/openclaw/openclaw/pull/236702) refactor(sessions): reuse worker probes in patch authority tests
- [#236748](https://github.com/openclaw/openclaw/pull/236748) test(gateway): share gateways in the model switch compaction tests
- [#236024](https://github.com/openclaw/openclaw/pull/236024) feat(automations): recover finished temporary jobs before automatic cleanup
- [#236713](https://github.com/openclaw/openclaw/pull/236713) feat: let operators give restarting model servers more time to recover
- [#236740](https://github.com/openclaw/openclaw/pull/236740) fix(test): keep the worker prompt pin check independent of memory recall timing
- [#226250](https://github.com/openclaw/openclaw/pull/226250) fix(sessions): give completed retry waits time to dispatch the next request
- [#236723](https://github.com/openclaw/openclaw/pull/236723) fix: keep read-only update checks from changing agent database files
- [#234591](https://github.com/openclaw/openclaw/pull/234591) fix(ios): keep daily TestFlight builds coming while Apple reviews an older one
- [#218940](https://github.com/openclaw/openclaw/pull/218940) fix: keep replies working when an unrelated channel reloads
- [#236711](https://github.com/openclaw/openclaw/pull/236711) fix(ai): trim baseUrl in resolveOpenAIClientBaseUrl
- [#231752](https://github.com/openclaw/openclaw/pull/231752) fix(config): resolve role model policy aliases for mixed-case source agents
- [#233375](https://github.com/openclaw/openclaw/pull/233375) fix: keep the latest session model when an earlier run finishes
- [#200759](https://github.com/openclaw/openclaw/pull/200759) fix: keep memory notes that start with a CR or CRLF line break exactly as written
- [#236725](https://github.com/openclaw/openclaw/pull/236725) fix(ios): wait for a usable keyboard in chat screenshot tests
- [#233150](https://github.com/openclaw/openclaw/pull/233150) fix(telegram): keep incoming voice note durations in chat history
- [#232286](https://github.com/openclaw/openclaw/pull/232286) fix: `openclaw agent` turns no longer stop after six minutes of memory flush
- [#232006](https://github.com/openclaw/openclaw/pull/232006) fix: close a deleted agent's database before the CLI moves it to Trash
- [#231591](https://github.com/openclaw/openclaw/pull/231591) fix: show exported session token totals near a million as 1.0M
- [#236727](https://github.com/openclaw/openclaw/pull/236727) fix(update): accept v-prefixed releases when npm is unavailable
- [#236729](https://github.com/openclaw/openclaw/pull/236729) fix(test): run the Doctor plugin tool inspection test on the main thread
- [#236680](https://github.com/openclaw/openclaw/pull/236680) refactor(gateway): reuse the worker restart recovery harness
- [#236704](https://github.com/openclaw/openclaw/pull/236704) perf(knowledge): stop each save from freezing the Gateway
- [#234633](https://github.com/openclaw/openclaw/pull/234633) fix(infra): respect explicit and wildcard quality weights over implicit identity encoding
- [#235046](https://github.com/openclaw/openclaw/pull/235046) fix(media): ignore base64 line breaks when checking image data URL size
- [#228001](https://github.com/openclaw/openclaw/pull/228001) fix(browser): include disclosure triangles and color pickers in interactive snapshots
- [#235820](https://github.com/openclaw/openclaw/pull/235820) feat(automations): keep completed one-shots when a lifetime is set
- [#235425](https://github.com/openclaw/openclaw/pull/235425) fix(cli): honor --json for mcp set
- [#234211](https://github.com/openclaw/openclaw/pull/234211) docs: explain how to stop hosted model catalog downloads
- [#234127](https://github.com/openclaw/openclaw/pull/234127) fix(diagnostics-otel): failed tool spans include the standard error.type attribute
- [#233863](https://github.com/openclaw/openclaw/pull/233863) fix(models): reject blank --profile-id in auth paste commands
- [#233773](https://github.com/openclaw/openclaw/pull/233773) docs: clarify GPT-Live 1.2 Codex support with ChatGPT sign-in
- [#233401](https://github.com/openclaw/openclaw/pull/233401) fix(sandbox): reject blank recreate scope options before removing containers
- [#233399](https://github.com/openclaw/openclaw/pull/233399) fix(plugins): reject blank --expected-sha256 in marketplace refresh
- [#233179](https://github.com/openclaw/openclaw/pull/233179) fix(cli): reject blank --session in attach during option parsing
- [#233152](https://github.com/openclaw/openclaw/pull/233152) fix(cli): reject blank --version/--tag in skills verify
- [#232988](https://github.com/openclaw/openclaw/pull/232988) fix(gateway): pace startup metadata retries with a 500 ms floor
- [#232922](https://github.com/openclaw/openclaw/pull/232922) fix(cli): reject blank mcp tools filter values without clearing toolFilter
- [#232502](https://github.com/openclaw/openclaw/pull/232502) docs: diagnose missed reminders without sending them again
- [#229986](https://github.com/openclaw/openclaw/pull/229986) docs(slack): clarify progress defaults
- [#225177](https://github.com/openclaw/openclaw/pull/225177) fix: reject command options on non-command automations
- [#222082](https://github.com/openclaw/openclaw/pull/222082) fix: keep other agents in their workspaces during baseline setup
- [#218445](https://github.com/openclaw/openclaw/pull/218445) docs: point session automations to Details instead of removed sidebar badge
- [#201608](https://github.com/openclaw/openclaw/pull/201608) docs: fix browser profile creation examples
- [#197147](https://github.com/openclaw/openclaw/pull/197147) docs(daemon): document preserve-definition restart option
- [#194802](https://github.com/openclaw/openclaw/pull/194802) fix(codex): private conversation recall misses indexed sessions
- [#236593](https://github.com/openclaw/openclaw/pull/236593) fix: keep scheduled automations launching when timer maintenance fails
- [#196719](https://github.com/openclaw/openclaw/pull/196719) fix: keep CLI listings working during brief database setup
- [#232871](https://github.com/openclaw/openclaw/pull/232871) fix(cli): reject blank --channel in pairing approve
- [#228115](https://github.com/openclaw/openclaw/pull/228115) fix: keep the model highlight steady when selecting search text
- [#234977](https://github.com/openclaw/openclaw/pull/234977) docs: add OpenClaw 2026.12.24 release notes
- [#235707](https://github.com/openclaw/openclaw/pull/235707) fix: release the session lock when model discovery times out
- [#229007](https://github.com/openclaw/openclaw/pull/229007) fix: deliver failure alerts after a declared report leaves its last chat
- [#196336](https://github.com/openclaw/openclaw/pull/196336) docs: explain portable filename collisions in backups
- [#236110](https://github.com/openclaw/openclaw/pull/236110) fix: say when a long PDF transcription or translation was cut off
- [#236447](https://github.com/openclaw/openclaw/pull/236447) fix: attach each file in backtick-quoted MEDIA lists
- [#235516](https://github.com/openclaw/openclaw/pull/235516) fix(telegram): avoid nested code tags when wrapping file references
- [#236695](https://github.com/openclaw/openclaw/pull/236695) fix(cli): say when `gateway restart` waits, and use one time limit
- [#233491](https://github.com/openclaw/openclaw/pull/233491) fix: don't overwrite existing files when diagnostics paths end in a slash
- [#234202](https://github.com/openclaw/openclaw/pull/234202) fix: report depth errors in path find JSON output
- [#236697](https://github.com/openclaw/openclaw/pull/236697) fix: keep the chosen setup option when going back from the provider list
- [#236679](https://github.com/openclaw/openclaw/pull/236679) fix: keep QQBot logged in after an update when its secret comes from a file
- [#236664](https://github.com/openclaw/openclaw/pull/236664) refactor(gateway): simplify worker revocation listener test setup
- [#236183](https://github.com/openclaw/openclaw/pull/236183) fix: show how to reinstall when an incomplete install blocks every command
- [#234694](https://github.com/openclaw/openclaw/pull/234694) fix(cli): warn when message timeout receives both duration and until
- [#210481](https://github.com/openclaw/openclaw/pull/210481) docs: name the real setting that enables the bash chat command
- [#226178](https://github.com/openclaw/openclaw/pull/226178) fix: let Slack text /steer reach the active turn without waiting for it to finish
- [#236562](https://github.com/openclaw/openclaw/pull/236562) fix: keep conversation labels and Skill Workshop runs in their traces
- [#234841](https://github.com/openclaw/openclaw/pull/234841) fix(discord): preserve 429 retry order and reschedule shorter REST drain waits
- [#235319](https://github.com/openclaw/openclaw/pull/235319) fix(media): detect JPEG SOS and EOI markers at the end of header prefixes
- [#173425](https://github.com/openclaw/openclaw/pull/173425) fix(memory-wiki): reclaim abandoned compiled snapshots
- [#236654](https://github.com/openclaw/openclaw/pull/236654) fix(models): trim before stripping huggingface provider prefix
- [#196650](https://github.com/openclaw/openclaw/pull/196650) fix(templates): adding the same ClawHub Template again fails on Windows
- [#214688](https://github.com/openclaw/openclaw/pull/214688) fix: keep a Codex custom-provider chat on one thread across turns
- [#234822](https://github.com/openclaw/openclaw/pull/234822) fix(doctor): keep the selected profile in the retired workspaces state repair hint
- [#213711](https://github.com/openclaw/openclaw/pull/213711) fix(subagents): tell a parent its completion reply reaches the user
- [#203377](https://github.com/openclaw/openclaw/pull/203377) fix: keep FaceTime playback open after interruptions
- [#236683](https://github.com/openclaw/openclaw/pull/236683) fix: treat Kimi's input-too-long error as a full chat
- [#172164](https://github.com/openclaw/openclaw/pull/172164) chore(oc-path): retain wildcard array-path regression coverage
- [#235017](https://github.com/openclaw/openclaw/pull/235017) fix(mcp): let the next tool call wait for recovery after a notification stream closes
- [#236587](https://github.com/openclaw/openclaw/pull/236587) fix(ui): recover offline downloads from stale browser cache entries
- [#195165](https://github.com/openclaw/openclaw/pull/195165) fix(doctor): stop core schema checks emitting SDK deprecations (#195109)
- [#235989](https://github.com/openclaw/openclaw/pull/235989) fix(qa): explicitly invoke the hot-installed workspace skill
- [#235992](https://github.com/openclaw/openclaw/pull/235992) fix(qa): keep the CLI channel picker off the live Telegram API
- [#189172](https://github.com/openclaw/openclaw/pull/189172) fix(memory-wiki): honor system agent for CLI defaults
- [#177317](https://github.com/openclaw/openclaw/pull/177317) fix(codex): record rejected dynamic-tool cleanup on ordinary runs
- [#236657](https://github.com/openclaw/openclaw/pull/236657) fix: keep saved Home and Ask OpenClaw panels closed on phone reload
- [#186098](https://github.com/openclaw/openclaw/pull/186098) fix: skip final-tag scans when no marker is present
- [#209783](https://github.com/openclaw/openclaw/pull/209783) fix: transcribe voice notes with the bound agent's login
- [#236645](https://github.com/openclaw/openclaw/pull/236645) fix(release): keep manual beta promotion out of stable publication gates
- [#215097](https://github.com/openclaw/openclaw/pull/215097) fix: Together replies that end with finish_reason "eos" fail as incomplete turns
- [#235686](https://github.com/openclaw/openclaw/pull/235686) fix(slack): use edited earlier replies in queued answers
- [#236638](https://github.com/openclaw/openclaw/pull/236638) refactor(crabbox): avoid unused watchers in panel tests
- [#236678](https://github.com/openclaw/openclaw/pull/236678) docs(pairing): point to the reason Doctor shows for a file it kept
- [#236633](https://github.com/openclaw/openclaw/pull/236633) fix: leave agent databases untouched when checking for renamed folders
- [#177029](https://github.com/openclaw/openclaw/pull/177029) fix: newly created batch scripts fail to find CMD labels
- [#236627](https://github.com/openclaw/openclaw/pull/236627) fix: remove half-copied sandbox input when the turn is cancelled
- [#236634](https://github.com/openclaw/openclaw/pull/236634) fix: keep publishing chats out of the ordinary list on iPhone and Mac
- [#233378](https://github.com/openclaw/openclaw/pull/233378) ci: check OpenClaw ID binding licenses before packing
- [#236201](https://github.com/openclaw/openclaw/pull/236201) perf(ci): speed up Linux update fixture compression
- [#235980](https://github.com/openclaw/openclaw/pull/235980) perf(ci): parallelize same-revision release harness checkout
- [#236187](https://github.com/openclaw/openclaw/pull/236187) improve(ci): speed up repo E2E build transfers
- [#236661](https://github.com/openclaw/openclaw/pull/236661) fix(android): load automations without waiting for unused delivery previews
- [#236436](https://github.com/openclaw/openclaw/pull/236436) improve(ci): shorten release source readiness before fanout
- [#236432](https://github.com/openclaw/openclaw/pull/236432) improve(ci): skip full controller checkouts during release evidence reuse and sealing
- [#236428](https://github.com/openclaw/openclaw/pull/236428) improve(ci): shorten release admission before validation fans out
- [#236425](https://github.com/openclaw/openclaw/pull/236425) improve(ci): shorten final release verification after diagnostic drain
- [#199716](https://github.com/openclaw/openclaw/pull/199716) fix(whatsapp): stop showing typing after replies finish
- [#232471](https://github.com/openclaw/openclaw/pull/232471) fix(text): stop holding bracket candidates ended by another '<'
- [#236094](https://github.com/openclaw/openclaw/pull/236094) fix: let web chat corrections reach a running turn when the Gateway has no login
- [#236615](https://github.com/openclaw/openclaw/pull/236615) refactor(gateway): reuse plugin fixtures in MCP reload tests
- [#236644](https://github.com/openclaw/openclaw/pull/236644) fix: let QQBot access group members keep messaging the bot after an update
- [#236649](https://github.com/openclaw/openclaw/pull/236649) fix: keep the chat file editor tests from failing on slow loads
- [#236641](https://github.com/openclaw/openclaw/pull/236641) test(gateway): check recovery admission before counting task chat resumes
- [#193808](https://github.com/openclaw/openclaw/pull/193808) fix(infra): resolve the Windows system encoding probe under SystemRoot
- [#207538](https://github.com/openclaw/openclaw/pull/207538) fix(google): Gemini thinking tokens are missing from reasoning usage telemetry
- [#235784](https://github.com/openclaw/openclaw/pull/235784) test: let the composer drop tests pass on macOS
- [#236585](https://github.com/openclaw/openclaw/pull/236585) fix(ios): keep the saved offline chat list when reconnecting
- [#236616](https://github.com/openclaw/openclaw/pull/236616) fix: keep people paired with external channel plugins after an update
- [#204108](https://github.com/openclaw/openclaw/pull/204108) fix(models): /model with a denied provider/model no longer switches to a near-match
- [#236606](https://github.com/openclaw/openclaw/pull/236606) fix(knowledge): bind empty probes to planned windows without crediting unread messages
- [#236601](https://github.com/openclaw/openclaw/pull/236601) fix(knowledge): collect scheduled chat inventories without model paging
- [#231264](https://github.com/openclaw/openclaw/pull/231264) fix: tell users how to move state when a parent folder is writable by others
- [#228933](https://github.com/openclaw/openclaw/pull/228933) fix: keep relative dates from overriding explicit event dates in Knowledge imports
- [#163986](https://github.com/openclaw/openclaw/pull/163986) fix(gateway): reverting a deferred restart-required config edit still restarts the Gateway
- [#236582](https://github.com/openclaw/openclaw/pull/236582) refactor(test): reuse read gates in session-share filter tests
- [#235511](https://github.com/openclaw/openclaw/pull/235511) fix: keep tools in visible sub-agent sessions and runs after reading a web page
- [#236600](https://github.com/openclaw/openclaw/pull/236600) fix(ai): sanitize surrogates in ChatGPT Responses instructions
- [#184356](https://github.com/openclaw/openclaw/pull/184356) fix(inworld): redact reflected credentials in HTTP errors
- [#236556](https://github.com/openclaw/openclaw/pull/236556) perf(ios): stop downloading the chat list again after reconnecting
- [#196834](https://github.com/openclaw/openclaw/pull/196834) fix(cli): restore PowerShell completion for quoted option assignments
- [#236544](https://github.com/openclaw/openclaw/pull/236544) fix: keep paired node replies in the caller’s trace and skip routine RPC roots
- [#236611](https://github.com/openclaw/openclaw/pull/236611) fix: show SQLite statement time in slow session history reads
- [#236605](https://github.com/openclaw/openclaw/pull/236605) perf(ios): redraw messages only when they change
- [#236592](https://github.com/openclaw/openclaw/pull/236592) fix: let guided setup run again when you have several agents
- [#236558](https://github.com/openclaw/openclaw/pull/236558) fix: keep queued subagent completions in the same trace
- [#235928](https://github.com/openclaw/openclaw/pull/235928) fix: keep a chat send moving when history finishes rebuilding
- [#231277](https://github.com/openclaw/openclaw/pull/231277) fix: keep a forwarded Telegram message with the comment typed before it
- [#236596](https://github.com/openclaw/openclaw/pull/236596) fix(worktrees): update the commit-graph when its chain stays locked
- [#236590](https://github.com/openclaw/openclaw/pull/236590) fix(knowledge): read fuller history pages during scheduled learning
- [#236572](https://github.com/openclaw/openclaw/pull/236572) refactor(gateway): reuse worker tunnel fixtures and avoid unused desktop mocks
- [#231250](https://github.com/openclaw/openclaw/pull/231250) fix: show the automatically selected channel in queued message JSON
- [#236499](https://github.com/openclaw/openclaw/pull/236499) Gateway: require opt-in for direct session creation over HTTP and WebSocket
- [#236567](https://github.com/openclaw/openclaw/pull/236567) fix: keep exec spans in the trace that launched the command
- [#236549](https://github.com/openclaw/openclaw/pull/236549) fix(ai): trim baseUrl in resolveCodexUrl
- [#190525](https://github.com/openclaw/openclaw/pull/190525) fix(infra): preserve spaced macOS gateway discovery metadata (#189479)
- [#236574](https://github.com/openclaw/openclaw/pull/236574) fix: summarize long chats at their real size after a pause
- [#226858](https://github.com/openclaw/openclaw/pull/226858) fix: show billing guidance for Google depleted prepayment 402
- [#230847](https://github.com/openclaw/openclaw/pull/230847) fix: keep Tool Search off across Auto Review passes
- [#235889](https://github.com/openclaw/openclaw/pull/235889) fix: keep long chats ready after a recording is confirmed
- [#236477](https://github.com/openclaw/openclaw/pull/236477) feat(qqbot): let listed people send direct messages without approval rights
- [#191642](https://github.com/openclaw/openclaw/pull/191642) fix(voice-call): responseModel ignores configured model aliases
- [#224464](https://github.com/openclaw/openclaw/pull/224464) fix: keep the active goal in shortened model handoffs
- [#236573](https://github.com/openclaw/openclaw/pull/236573) fix(ios): keep the chat readable when you send a second message in a row
- [#160528](https://github.com/openclaw/openclaw/pull/160528) fix(plugins): name the timeout or signal when a Git plugin install fails (#127449)
- [#236397](https://github.com/openclaw/openclaw/pull/236397) fix: gateway restart no longer fails while the Gateway is still starting
- [#236542](https://github.com/openclaw/openclaw/pull/236542) fix(knowledge): keep catch-up running when a fully read chat gets the wrong timestamp
- [#231788](https://github.com/openclaw/openclaw/pull/231788) fix(memory): avoid index changes when excluded sessions have nothing to remove
- [#236524](https://github.com/openclaw/openclaw/pull/236524) fix: let Doctor finish when an agent's memory folder is a link
- [#236488](https://github.com/openclaw/openclaw/pull/236488) fix(ios): let people type in a saved chat while the Gateway connects
- [#236523](https://github.com/openclaw/openclaw/pull/236523) refactor(gateway): reuse workspace template fixtures within each test
- [#236575](https://github.com/openclaw/openclaw/pull/236575) test: wait for the queued message itself in the busy retry check
- [#236531](https://github.com/openclaw/openclaw/pull/236531) test(gateway): expect a task chat to resume while handling a helper's result
- [#236469](https://github.com/openclaw/openclaw/pull/236469) refactor: remove duplicate model timing state and test matrices
- [#236547](https://github.com/openclaw/openclaw/pull/236547) improve(ios): show two speech bubbles for Side Chat
- [#231035](https://github.com/openclaw/openclaw/pull/231035) fix: release the worker of a finished cron run and let its session continue on a new one
- [#236160](https://github.com/openclaw/openclaw/pull/236160) fix: stop telling agents project memory was removed when its lookup times out
- [#236002](https://github.com/openclaw/openclaw/pull/236002) fix: explain why WebChat can't deliver to another conversation
- [#235790](https://github.com/openclaw/openclaw/pull/235790) fix: keep path find results when one address is too long
- [#236564](https://github.com/openclaw/openclaw/pull/236564) fix(test): count only live-output interest in reply navigation
- [#236496](https://github.com/openclaw/openclaw/pull/236496) refactor: reuse sibling setup in filesystem removal tests
- [#235172](https://github.com/openclaw/openclaw/pull/235172) fix(cli): explain how to retry openclaw id unlink when stdin closes without an answer
- [#207203](https://github.com/openclaw/openclaw/pull/207203) chore: stop the Copilot attempt tests leaving an openclaw-agent.sqlite in the checkout
- [#229390](https://github.com/openclaw/openclaw/pull/229390) fix: show the matching memory line when i and ı differ
- [#229020](https://github.com/openclaw/openclaw/pull/229020) fix: reuse workspace plugins when switching prepared models for mixed-case agent IDs

#### 🐛 New Issues
- [#236509](https://github.com/openclaw/openclaw/issues/236509) macOS desktop 2026.12.21 credential recovery loop; Git Gateway/CLI 2026.12.13 update returns HTTP 404 `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬9
- [#236122](https://github.com/openclaw/openclaw/issues/236122) [Bug]: Ollama effort selector does not match model-supported reasoning levels `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬6
- [#236166](https://github.com/openclaw/openclaw/issues/236166) [Bug]: Public chat links download about 175 KB again after every new message, without compression `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#236174](https://github.com/openclaw/openclaw/issues/236174) [Bug]: On Windows, `openclaw gateway stop` or `restart` loses the answer in progress when the Gateway runs from the login item `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬3
- [#236505](https://github.com/openclaw/openclaw/issues/236505) [Feature]: Persistent Talk control in the Control UI composer `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#236014](https://github.com/openclaw/openclaw/issues/236014) [Bug]: Verified backup skips a whole workspace directory when its Linux filename uses a legacy encoding `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#236176](https://github.com/openclaw/openclaw/issues/236176) [Bug]: The Desktop panel's full screen shows no mouse pointer on a device with a touch screen `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#236344](https://github.com/openclaw/openclaw/issues/236344) [Bug]: parallel collector spawns can exceed maxChildrenPerGroup and maxTotalPerGroup `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#236730](https://github.com/openclaw/openclaw/issues/236730) [Bug]: Android chat stands still for up to a minute when the connection dies silently `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#236351](https://github.com/openclaw/openclaw/issues/236351) [Bug]: A Telegram voice note after a long pause does not reset the session when its transcript is echoed `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#236757](https://github.com/openclaw/openclaw/issues/236757) [Bug]: The Android app downloads the recent chat again with every message and every time you open a chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#236569](https://github.com/openclaw/openclaw/issues/236569) [Bug]: cron claims can be committed but never launched if the following cron.schedule-unowned write fails; job stays "running" until gateway restart `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#236086](https://github.com/openclaw/openclaw/issues/236086) [Bug]: Read-only update checks change offline agent SQLite files `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#236431](https://github.com/openclaw/openclaw/issues/236431) [Feature]: Keep queued follow-ups behind promised command results after a Gateway restart `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#236618](https://github.com/openclaw/openclaw/issues/236618) [Feature]: Choose an agent, model, and reasoning effort in ACP clients `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#236470](https://github.com/openclaw/openclaw/issues/236470) [Bug] Control UI Read aloud and stt-tts Talk are silent on macOS Safari: unlock clip fails to decode and `ready` never settles `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#236464](https://github.com/openclaw/openclaw/issues/236464) [Bug]: Claude CLI: a web chat message sent while another source's turn is still starting is saved but never answered, and its failure notice is refused (`session-rebound`) `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬2
- [#236365](https://github.com/openclaw/openclaw/issues/236365) Managed private GitHub worktrees fail during blob hydration despite a valid per-agent GitHub identity `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-info` 💬2
- [#236366](https://github.com/openclaw/openclaw/issues/236366) [Bug]: Gateway crash-loops for hours after unclean stop: slow agent-DB startup inspection makes 'prepared model runtime publication (configured model projection) timed out' exit the process (2026.12.9) `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `impact:crash-loop` 💬2
- [#236304](https://github.com/openclaw/openclaw/issues/236304) [Feature]: iOS chat should clearly separate work activity from the final answer `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#236278](https://github.com/openclaw/openclaw/issues/236278) [Bug]: Terminal chat repeats a Claude Code agent's messages when you open it while the agent works `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#236253](https://github.com/openclaw/openclaw/issues/236253) [Bug]: Half-typed Claude Code message stays in web chat next to the full one after a reconnect `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#236191](https://github.com/openclaw/openclaw/issues/236191) ci: update-command-admit.test.ts leaves sqlite-wal/shm sidecars in checks-node-changed-compact-small-4 `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬2
- [#236105](https://github.com/openclaw/openclaw/issues/236105) openclaw pair can report approval or decline on malformed Gateway replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#236101](https://github.com/openclaw/openclaw/issues/236101) [Bug]: Failed background Antigravity runs are reported to the parent chat as "completed" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#236059](https://github.com/openclaw/openclaw/issues/236059) [Bug]: Native video check ignores stored session model override `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#236064](https://github.com/openclaw/openclaw/issues/236064) [Bug]: Android app waits up to 60s to reconnect while visible in the foreground after a temporary VPN or network drop `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#236048](https://github.com/openclaw/openclaw/issues/236048) [Bug]: Live tool updates in the web chat resend all the chat's details, twice each `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#236666](https://github.com/openclaw/openclaw/issues/236666) [Bug]: Activity recaps stay unavailable after refreshing only the ClawRouter catalog `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#236787](https://github.com/openclaw/openclaw/issues/236787) TUI Gateway reset test times out waiting for the /reset confirmation `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236788](https://github.com/openclaw/openclaw/issues/236788) bug(ai): cached ChatGPT Responses WebSocket idle expiry timer stays ref'd in Node.js `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236025](https://github.com/openclaw/openclaw/issues/236025) [Bug]: /btw in a Claude CLI chat goes to the direct Anthropic API with a saved API key `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#236761](https://github.com/openclaw/openclaw/issues/236761) [Bug]: Gateway RPC phases appear as three traces when the caller sends no trace context `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236783](https://github.com/openclaw/openclaw/issues/236783) Chat photos start over when the connection drops `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236762](https://github.com/openclaw/openclaw/issues/236762) [Bug]: A background command can wake the agent in a separate trace `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236628](https://github.com/openclaw/openclaw/issues/236628) ClawRouter disables the shared key when only one provider runs out of budget `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236706](https://github.com/openclaw/openclaw/issues/236706) [Bug]: Chat effort picker still shows Off after switching to a model that requires High `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236779](https://github.com/openclaw/openclaw/issues/236779) Onboarding recommendations commands fail with AGENT_SELECTION_REQUIRED despite configured systemAgent (explicit ownership) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236776](https://github.com/openclaw/openclaw/issues/236776) iOS: Reply quotes the message but leaves the keyboard closed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236775](https://github.com/openclaw/openclaw/issues/236775) [Bug]: Claude CLI replies disappear from chat history when the Gateway restarts mid-turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236773](https://github.com/openclaw/openclaw/issues/236773) openclaw system heartbeat enable/disable report success on malformed or rejected set-heartbeats replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236380](https://github.com/openclaw/openclaw/issues/236380) [Bug]: snapshot verify, Git backup restore, and scoped migration snapshots leave deleted SQLite copies open `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236651](https://github.com/openclaw/openclaw/issues/236651) [Bug]: ClawRouter cache writes can show zero cost despite a listed price `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#236639](https://github.com/openclaw/openclaw/issues/236639) ClawRouter blocks other providers after an upstream spending limit `P2` `clawsweeper:needs-info` `impact:auth-provider` `issue-rating: 🦐 gold shrimp` 💬1
- [#236631](https://github.com/openclaw/openclaw/issues/236631) ClawRouter GPT conversations ignore the selected prompt cache lifetime `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#236746](https://github.com/openclaw/openclaw/issues/236746) Exact-build CI for PR revisions times out during real-Gateway UI tests `good first issue` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#236764](https://github.com/openclaw/openclaw/issues/236764) [Bug]: Codex requester-policy error in Linux requester-settle turns after subagent completion `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬1
- [#236758](https://github.com/openclaw/openclaw/issues/236758) iOS reads the same chat history twice after sending a photo `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236755](https://github.com/openclaw/openclaw/issues/236755) iOS chat can leave a message unsent after a silent disconnect `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236751](https://github.com/openclaw/openclaw/issues/236751) bug(ai): buildGoogleHttpOptions and streamGoogle do not trim model.baseUrl for generative-ai `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236739](https://github.com/openclaw/openclaw/issues/236739) Worker prompt pin E2E test fails when Project Memory recall is slow `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236744](https://github.com/openclaw/openclaw/issues/236744) [Bug]: Extension relay port is fixed at controlPort+8; a squatted port permanently breaks the Chrome extension and a cdpPort pin needs re-pairing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236700](https://github.com/openclaw/openclaw/issues/236700) Apple chat can stay on a silent connection after the network recovers `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:ux-friction` 💬1
- [#236709](https://github.com/openclaw/openclaw/issues/236709) bug(ai): resolveOpenAIClientBaseUrl returns untrimmed baseUrl strings `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236735](https://github.com/openclaw/openclaw/issues/236735) openclaw gateway suspend accepts malformed gateway.suspend.prepare replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236728](https://github.com/openclaw/openclaw/issues/236728) [Bug]: Doctor plugin tool inspection test fails on main `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236731](https://github.com/openclaw/openclaw/issues/236731) Reopening chat downloads an unchanged photo preview again `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236722](https://github.com/openclaw/openclaw/issues/236722) [Bug]: The managed Linux desktop is slow to follow the mouse and keyboard because XFCE display compositing stays on `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236560](https://github.com/openclaw/openclaw/issues/236560) [Bug]: Gateway HTTP spans do not identify the matched route `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236719](https://github.com/openclaw/openclaw/issues/236719) [Bug]: Reload-safe plugin updates still stall on a continuously busy Gateway after #234264 `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#236716](https://github.com/openclaw/openclaw/issues/236716) iOS downloads unchanged feature lists when reconnecting `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236714](https://github.com/openclaw/openclaw/issues/236714) [Bug]: A view-only Desktop opened in a new window shows no mouse pointer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236710](https://github.com/openclaw/openclaw/issues/236710) Mobile session updates repeat chat details during replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236109](https://github.com/openclaw/openclaw/issues/236109) [Bug]: Translating or transcribing a long PDF stops in the middle, and the assistant says it is done `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236665](https://github.com/openclaw/openclaw/issues/236665) Web chat shows my own channel messages as another person when I use Shared Owner `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236701](https://github.com/openclaw/openclaw/issues/236701) iOS: Expired and skipped questions stay below newer replies `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236694](https://github.com/openclaw/openclaw/issues/236694) Implement RFC 0038: Host-Owned Process Execution Policy and External Authorization `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:security` 💬1
- [#236676](https://github.com/openclaw/openclaw/issues/236676) A paired Mac reports an approval policy read failure as a denial `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#236539](https://github.com/openclaw/openclaw/issues/236539) [Bug]: Conversation label and skill diet usage appears outside the trace that requested it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236652](https://github.com/openclaw/openclaw/issues/236652) [Bug]: WhatsApp starts answering before all photos in an album arrive `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#236692](https://github.com/openclaw/openclaw/issues/236692) [Feature]: Let a scheduled automation read a path-free id for the run in progress `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236689](https://github.com/openclaw/openclaw/issues/236689) ACP turns cut short by a denied permission request succeed silently with only pre-tool text `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236643](https://github.com/openclaw/openclaw/issues/236643) [Bug]: A photo sent while the agent is replying appears twice with an internal attachment note `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:ux-friction` 💬1
- [#236650](https://github.com/openclaw/openclaw/issues/236650) A completed channel reply can disappear when the conversation compacts before a follow-up `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#236686](https://github.com/openclaw/openclaw/issues/236686) Describing a screenshot loads media providers even when the active model handles images `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236684](https://github.com/openclaw/openclaw/issues/236684) Talk can save a reply above the question that prompted it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236653](https://github.com/openclaw/openclaw/issues/236653) bug(models): normalizeBuiltInProviderModelId slices untrimmed Hugging Face model IDs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236681](https://github.com/openclaw/openclaw/issues/236681) openclaw secrets reload reports success on malformed Gateway replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236671](https://github.com/openclaw/openclaw/issues/236671) Responses stream errors can lose the provider’s retry delay `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236668](https://github.com/openclaw/openclaw/issues/236668) [Bug]: Workspace files acquire a second hardlink and AGENTS.md becomes unsafe on macOS `bug` `bug:behavior` `P2` `clawsweeper:needs-info` 💬1
- [#236662](https://github.com/openclaw/openclaw/issues/236662) Android: automatic retries expand a recovery panel over the chat after 30 seconds `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236658](https://github.com/openclaw/openclaw/issues/236658) Android: a visible chat photo disappears when the Gateway disconnects `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#236648](https://github.com/openclaw/openclaw/issues/236648) Chat file editor test fails when the editor loads slowly `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236655](https://github.com/openclaw/openclaw/issues/236655) [Feature]: List HIPS as an external provider plugin `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#236637](https://github.com/openclaw/openclaw/issues/236637) Apple apps can disconnect a slow chat during a network change `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236635](https://github.com/openclaw/openclaw/issues/236635) [Feature]: Approve one Codex plugin release for deployment across a managed fleet `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236629](https://github.com/openclaw/openclaw/issues/236629) openclaw users link-email accepts malformed users.linkEmail replies and reports false success `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236625](https://github.com/openclaw/openclaw/issues/236625) Android chat can stay connected in airplane mode and miss messages after mobile data returns `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236623](https://github.com/openclaw/openclaw/issues/236623) iOS: recent chats can stay unreadable on a weak connection until first opened online `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236599](https://github.com/openclaw/openclaw/issues/236599) bug(ai): ChatGPT Responses instructions skips surrogate sanitization and leaks lone surrogates `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236540](https://github.com/openclaw/openclaw/issues/236540) [Bug]: Paired node replies start separate OpenTelemetry traces and routine RPCs create extra roots `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236555](https://github.com/openclaw/openclaw/issues/236555) [Bug]: Queued subagent completion wakes can start a separate trace `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236613](https://github.com/openclaw/openclaw/issues/236613) [Feature]: Owner-authorized recovery for delivered terminal tool calls with unfinished workflow closeout `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#236608](https://github.com/openclaw/openclaw/issues/236608) Give administrators a confirmed way to stop all work in one chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236607](https://github.com/openclaw/openclaw/issues/236607) Talk in a second chat can wait behind an unrelated voice request `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236604](https://github.com/openclaw/openclaw/issues/236604) memory-wiki: compile pass overwrites source page body with digest summary (2026-12-25, 2026-12-30) `P2` `clawsweeper:needs-info` `impact:data-loss` `issue-rating: 🦪 silver shellfish` 💬1
- [#236602](https://github.com/openclaw/openclaw/issues/236602) [Bug]: Retried messages copy the same attachment into the agent workspace again on every attempt `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236595](https://github.com/openclaw/openclaw/issues/236595) [Feature]: Allow explicitly trusted Discord guild channels to access agent-specific long-term memory `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#236553](https://github.com/openclaw/openclaw/issues/236553) [Bug]: Channel reply delivery can point to a span that was never exported `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236561](https://github.com/openclaw/openclaw/issues/236561) [Bug]: iOS chat goes blurry for a moment after sending a second queued message `bug` `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` 💬1
- [#236586](https://github.com/openclaw/openclaw/issues/236586) web_search auto-fallback silently skips providers whose SecretRef was not materialized by auto-detect `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236486](https://github.com/openclaw/openclaw/issues/236486) iOS: the message field can ignore taps while the Gateway connects `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#236583](https://github.com/openclaw/openclaw/issues/236583) infer model run --gateway --agent rejects agents configured only on the remote Gateway `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236580](https://github.com/openclaw/openclaw/issues/236580) [Feature]: Image block for Control UI dashboard widgets `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#236579](https://github.com/openclaw/openclaw/issues/236579) [Feature]: Knowledge-aware consistent backup and restore with native archive verification `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236546](https://github.com/openclaw/openclaw/issues/236546) iOS: Side Chat looks like a split-screen control `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236548](https://github.com/openclaw/openclaw/issues/236548) bug(ai): resolveCodexUrl retains untrimmed baseUrl whitespace and breaks SSE/WebSocket URLs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236576](https://github.com/openclaw/openclaw/issues/236576) iOS: Desktop shows competing loading states and can leave an unfinished Dashboard page on screen `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#236563](https://github.com/openclaw/openclaw/issues/236563) Node release validation counts an extra subscription in reply navigation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236570](https://github.com/openclaw/openclaw/issues/236570) [Bug]: cron claims can be committed but never launched if the following cron.schedule-unowned write fails; job stays "running" until gateway restart `P2` `impact:other` 💬1
- [#236565](https://github.com/openclaw/openclaw/issues/236565) Dashboard can restart during a slow download and fail to open `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#236516](https://github.com/openclaw/openclaw/issues/236516) [Bug]: iOS chat puts pending messages between activity pills and the message field `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236554](https://github.com/openclaw/openclaw/issues/236554) Scheduled dependency check fails on the transcript V2 reader floor export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236538](https://github.com/openclaw/openclaw/issues/236538) [Bug]: Discord: a plugin cannot unbind a thread silently, because the session-binding adapter drops the manager's sendFarewell option `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236534](https://github.com/openclaw/openclaw/issues/236534) Desktop and other pages show a chat placeholder while loading `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#236512](https://github.com/openclaw/openclaw/issues/236512) iOS: chat history hides recorded sender names on channel messages `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236507](https://github.com/openclaw/openclaw/issues/236507) iOS: the iPhone Duo side column crowds chat actions and repeats New Chat in landscape `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236521](https://github.com/openclaw/openclaw/issues/236521) Inline lspServers in Claude bundle plugin.json are ignored by bundle LSP loader `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236514](https://github.com/openclaw/openclaw/issues/236514) [Bug]: path resolve and find return empty Markdown lists after a frontmatter key comment `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236511](https://github.com/openclaw/openclaw/issues/236511) [Bug]: infer model run through the Gateway sends local images that the prompt text only names `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#236502](https://github.com/openclaw/openclaw/issues/236502) [Bug]: iOS Gateway settings give no feedback after tapping Reconnect `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#236503](https://github.com/openclaw/openclaw/issues/236503) [Bug]: iOS Gateway settings expose switches as buttons `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#236501](https://github.com/openclaw/openclaw/issues/236501) [Bug]: macOS offers Set as primary for a Tailscale-signed-in gateway, then rejects it on confirmation `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236500](https://github.com/openclaw/openclaw/issues/236500) [Bug]: macOS status menu lists the primary gateway twice when its saved dashboard is open `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236490](https://github.com/openclaw/openclaw/issues/236490) [Bug]: Control UI docks lose open state on resize, exceed height limits and allow stale layout writes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236489](https://github.com/openclaw/openclaw/issues/236489) [Feature]: Optional contextual activity emoji instead of the working claw `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236483](https://github.com/openclaw/openclaw/issues/236483) [Bug]: Linux Gateways started outside the installer still hold gigabytes of unused memory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236481](https://github.com/openclaw/openclaw/issues/236481) [Bug] WebChat attachment failures show no reason or local recovery path `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#236480](https://github.com/openclaw/openclaw/issues/236480) [Bug]: image_generate completion after turn end fails with "requires a gateway request scope or instance binding" and settles as permanent_failure (2026.12.4) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#236474](https://github.com/openclaw/openclaw/issues/236474) Skills verify and source install accept damaged ClawHub tracking files `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236466](https://github.com/openclaw/openclaw/issues/236466) acpx drops final=true message tool calls from ACP transcripts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236462](https://github.com/openclaw/openclaw/issues/236462) [Docs Bug]: toolsBySender docs don't mention that collaborative steering runs another sender's message under the turn owner's tools `bug` `docs` `P2` `clawsweeper:source-repro` 💬1
- [#236459](https://github.com/openclaw/openclaw/issues/236459) iOS: Show optional per-agent avatars in native push notification banners `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236443](https://github.com/openclaw/openclaw/issues/236443) [Feature]: Official Cloudflare Workers/VPC ingress for self-hosted multiplayer gateways without a custom domain `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236433](https://github.com/openclaw/openclaw/issues/236433) plugins pack includes an extra JavaScript file after build --check passes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236392](https://github.com/openclaw/openclaw/issues/236392) Knip reports an unused system prompt budget export on main `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236417](https://github.com/openclaw/openclaw/issues/236417) [Feature]: Workboard — show and edit a card’s source URL, with a clickable link `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236420](https://github.com/openclaw/openclaw/issues/236420) [Feature]: Workboard — opt-in monitoring of external sources linked to cards `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236411](https://github.com/openclaw/openclaw/issues/236411) [Bug]: Forwarded exec approval timeout can report both “expired” and “denied” for the same ID `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236412](https://github.com/openclaw/openclaw/issues/236412) [Feature]: Give channel plugins a turn-bound receipt for final replies sent via the message tool `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236413](https://github.com/openclaw/openclaw/issues/236413) [Feature]: Let channel plugins follow the run that accepted a steered message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236408](https://github.com/openclaw/openclaw/issues/236408) [Bug]: /reset from Control UI on a Telegram topic session overwrites its delivery route with the session key `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#236406](https://github.com/openclaw/openclaw/issues/236406) [Bug]: Together's default model GLM-5.2 is listed with 262,144 context tokens instead of 1,048,575 `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#236399](https://github.com/openclaw/openclaw/issues/236399) Cold transcript custody test can miss physical qualification `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236394](https://github.com/openclaw/openclaw/issues/236394) Device binding can accept a change before settings can save it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236367](https://github.com/openclaw/openclaw/issues/236367) [Feature]: Add TinyASR as a local CPU-friendly speech-to-text backend `P3` 💬1
- [#236384](https://github.com/openclaw/openclaw/issues/236384) [Feature]: Filter skills by availability in Settings → Agents → Skills `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#236354](https://github.com/openclaw/openclaw/issues/236354) plugins build overwrites metadata files that contain an array `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236371](https://github.com/openclaw/openclaw/issues/236371) [Bug]: pressing Enter through a plugin's questions in `openclaw configure` turns off features that were on by default `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#236356](https://github.com/openclaw/openclaw/issues/236356) [Bug]: openclaw triage --run without a TTY suggests the same failing command as its next step `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236340](https://github.com/openclaw/openclaw/issues/236340) [Feature]: Workboard: per-board read/write permissions for personal and shared Cards boards `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#236336](https://github.com/openclaw/openclaw/issues/236336) [Feature]: iOS: Share Gateway authentication across native chat and embedded Control UI after sign-in `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#236324](https://github.com/openclaw/openclaw/issues/236324) claude-cli: read quota windows from Claude Code's stream rate_limit_event (usage poll returns 429) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236299](https://github.com/openclaw/openclaw/issues/236299) [Feature]: iOS: paste or share original audio into chat and offer direct audio to capable reply models `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236313](https://github.com/openclaw/openclaw/issues/236313) [Feature]: iOS: keep recording voice notes through screen lock without losing audio `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236188](https://github.com/openclaw/openclaw/issues/236188) [Bug]: Rewinding a chat can bring back an old prompt-cache countdown `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236157](https://github.com/openclaw/openclaw/issues/236157) [Bug]: Built-in GPT-5.6 Sol estimates stay at the short rate above 272,000 input tokens `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236314](https://github.com/openclaw/openclaw/issues/236314) [Bug]: message tool silently drops a table with an empty cell or header and still reports sent `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236297](https://github.com/openclaw/openclaw/issues/236297) [Bug]: CLI --profile from env plus profile .env OPENCLAW_STATE_DIR points state at a different directory `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236292](https://github.com/openclaw/openclaw/issues/236292) [Feature]: Tell the user which `background: true` services are still running after a task, and allow a separate default lifetime for them `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#236291](https://github.com/openclaw/openclaw/issues/236291) [Bug]: An A2A message that arrives while a finished command's turn runs is answered, but its task stays TASK_STATE_WORKING `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#236267](https://github.com/openclaw/openclaw/issues/236267) openclaw storage test loses read-back verification error when cleanup fails `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236283](https://github.com/openclaw/openclaw/issues/236283) [Bug]: Claude CLI promises automatic delivery for private exec wakes after a parent completion `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236275](https://github.com/openclaw/openclaw/issues/236275) Transferred automations can use the shared model account `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236274](https://github.com/openclaw/openclaw/issues/236274) [Bug]: v1 decision calls against v2 providers pay for the upstream call, then discard valid answers as unsupported-input `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236271](https://github.com/openclaw/openclaw/issues/236271) Compiled worker shutdown tests fail before stopping background commands `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236265](https://github.com/openclaw/openclaw/issues/236265) Google profile CI expects Medium for a supported High default `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#236092](https://github.com/openclaw/openclaw/issues/236092) [Bug]: Chat says "Couldn't finish this reply" although the agent retried and answered `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236222](https://github.com/openclaw/openclaw/issues/236222) Main CI expects eight main-push ratchet checks but runs nine `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#236233](https://github.com/openclaw/openclaw/issues/236233) [Bug]: Ctrl/Cmd+Enter uses the wrong follow-up action while a saved chat opens `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236226](https://github.com/openclaw/openclaw/issues/236226) Source-comment check fails in main branch CI `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236225](https://github.com/openclaw/openclaw/issues/236225) Control UI locale refresh can lag npm release qualification `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236209](https://github.com/openclaw/openclaw/issues/236209) [Bug]: `openclaw configure` cannot remove a channel that is more than half of the config `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236203](https://github.com/openclaw/openclaw/issues/236203) [Bug]: A canceled collect batch delays new messages after /stop `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236192](https://github.com/openclaw/openclaw/issues/236192) Update failure: package-update (2026.11.2) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `maturity:stable` 💬1
- [#236177](https://github.com/openclaw/openclaw/issues/236177) Dependency check reports Omarchy bridge test executables as unused `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236171](https://github.com/openclaw/openclaw/issues/236171) [Bug]: Switching back to a model in a long chat trips the prompt-cache check and retries the turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236169](https://github.com/openclaw/openclaw/issues/236169) Production dependency audit fails for the locked tar version `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#236161](https://github.com/openclaw/openclaw/issues/236161) Gateway xAI fallback test removes state before shutdown on timeout `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236149](https://github.com/openclaw/openclaw/issues/236149) Bare openclaw proxy exits 1 and prints help to stderr `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236154](https://github.com/openclaw/openclaw/issues/236154) [Bug]: Android app shows a chat as finished while it waits for its background command `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236088](https://github.com/openclaw/openclaw/issues/236088) [Bug]: Corrections typed in web chat are held back when the chat began in Telegram or Slack `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236151](https://github.com/openclaw/openclaw/issues/236151) [Bug]: Android drops a saved final answer when chat history refreshes after progress notes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236140](https://github.com/openclaw/openclaw/issues/236140) A Gateway database-worker timeout can fail later catalog tests `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236135](https://github.com/openclaw/openclaw/issues/236135) [Bug]: Codex shutdown recovery test races sibling startup on Bun `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#236133](https://github.com/openclaw/openclaw/issues/236133) [Bug]: Leaving the web search key blank in setup turns web search off, and adding the key later does not bring it back `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236073](https://github.com/openclaw/openclaw/issues/236073) Bare openclaw transcripts sends help to stderr and exits 1 `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236131](https://github.com/openclaw/openclaw/issues/236131) Glazyr Lab v2: OpenClaw's messy-page cells held up; the controlled-arm loss has a documented cause 💬1
- [#236123](https://github.com/openclaw/openclaw/issues/236123) [Bug]: Provider API-key update leaves auto-pinned auth profile stale; pinned sessions keep sending the old key (repeated 401/compaction failures) `P2` `impact:auth-provider` 💬1
- [#236119](https://github.com/openclaw/openclaw/issues/236119) [Feature]: Flag stale installed-version claims in skills after an OpenClaw update `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236096](https://github.com/openclaw/openclaw/issues/236096) [Bug]: Rendering a full Meetings list takes over 50 ms on a throttled CPU `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236075](https://github.com/openclaw/openclaw/issues/236075) [Bug]: OAuth MCP connections stay open after session close because the abort signal is lost after garbage collection `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236066](https://github.com/openclaw/openclaw/issues/236066) [Feature]: Honor a gateway-owned provider retry limit in sandboxed Codex runs (fast fallback on 429/503) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236031](https://github.com/openclaw/openclaw/issues/236031) [Bug]: Queued Web Chat messages are clipped in short windows `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#236046](https://github.com/openclaw/openclaw/issues/236046) Swift build cache metadata fails with Homebrew Node `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236042](https://github.com/openclaw/openclaw/issues/236042) Automation queue E2E times out when Steer remains the primary action `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236056](https://github.com/openclaw/openclaw/issues/236056) [Bug]: read tool's non-vision notice does not name view_image, so a text-only model concludes it cannot see images `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236037](https://github.com/openclaw/openclaw/issues/236037) Queued follow-up end-to-end check waits for the wrong chat state `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236044](https://github.com/openclaw/openclaw/issues/236044) [Bug]: Android sends a separate chat history request for every message in a burst `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236028](https://github.com/openclaw/openclaw/issues/236028) ai: model-utils skips Anthropic native thinking levels and mandatory adaptive contract on openclaw-anthropic-messages-transport `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#236026](https://github.com/openclaw/openclaw/issues/236026) [Bug]: /model cannot switch a chat back to the Claude CLI sign-in: "Auth profile not found" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#236021](https://github.com/openclaw/openclaw/issues/236021) claude-cli + steer: finished answer isn't delivered to Telegram until the whole run ends `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#236017](https://github.com/openclaw/openclaw/issues/236017) [Bug]: Plugins that trim or mask tool output silently do nothing in Claude Code chats `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#236013](https://github.com/openclaw/openclaw/issues/236013) [Feature Request]: Opt-in context-aware exec review and two-stage classification `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#236012](https://github.com/openclaw/openclaw/issues/236012) [Bug]: "Show all" roster shows no unread dot for an agent's unread main session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1

#### 🔒 Closed Issues
- [#209745](https://github.com/openclaw/openclaw/issues/209745) [Bug]: Telegram voice preflight resolves media auth in the default agent store, not the routed agent
- [#213710](https://github.com/openclaw/openclaw/issues/213710) Subagent completion turn never tells the parent its reply reaches the user, so models send a third-person memo
- [#219073](https://github.com/openclaw/openclaw/issues/219073) [Bug]: ClawSweeper keeps outside Telegram PRs at "needs proof" when only a maintainer can do the run that is missing
- [#225171](https://github.com/openclaw/openclaw/issues/225171) [Bug]: A saved cron stream is stopped for good when the Gateway restarts before its context is ready
- [#223431](https://github.com/openclaw/openclaw/issues/223431) [Bug]: Owner cannot edit own cron agentTurn prompt from linked Discord channel ("The original authenticated authority could not be retained for this automation.")
- [#210385](https://github.com/openclaw/openclaw/issues/210385) [Bug]: Control UI web chat can never steer active turns: steer caller has no requester principal key (logged as tool_authority_mismatch)
- [#210270](https://github.com/openclaw/openclaw/issues/210270) doctor --fix (2026.11.13) hangs 37 min in "legacy state migrations": quadratic new Map() copying starves the event loop; not reproducible on path-remapped copies
- [#216040](https://github.com/openclaw/openclaw/issues/216040) bundle-mcp: Ahrefs remote MCP tools/call always fails with MCP_SDK_RESULT_UNREPRESENTABLE (2026.11.12)
- [#196718](https://github.com/openclaw/openclaw/issues/196718) [Bug]: CLI state reads fail while another CLI holds a transient schema lease
- [#222645](https://github.com/openclaw/openclaw/issues/222645) [Bug]: WhatsApp group replies dropped after update to 2026.12.10 (claude-cli runtime)
- [#210732](https://github.com/openclaw/openclaw/issues/210732) [Bug]: backup create fails with misleading "Private update capture marker is unreadable" on EACCES (unreadable sandbox dirs in state tree)
- [#210679](https://github.com/openclaw/openclaw/issues/210679) [Bug]: WebChat settled-tool final reply skipped after session writer change on 2026.12.1 (Synthetic / Kimi K3.1 Pro)
- [#210218](https://github.com/openclaw/openclaw/issues/210218) Provide a supervised update path for NixOS-managed Gateways
- [#210150](https://github.com/openclaw/openclaw/issues/210150) Discord approval tap says not pending for live CLI-run request (2026.11.7)
- [#209791](https://github.com/openclaw/openclaw/issues/209791) [Bug]: models status reports missing Codex runtime auth and requires an API key while OAuth chat works
- [#186719](https://github.com/openclaw/openclaw/issues/186719) Telegram resends a tool image already delivered by message() when the paths differ
- [#210560](https://github.com/openclaw/openclaw/issues/210560) A2A sessions: default title "<peer>: <contextId>" instead of the bare peer name
- [#229270](https://github.com/openclaw/openclaw/issues/229270) [Bug]: Telegram: a typed comment and the message forwarded with it start two separate turns
- [#192153](https://github.com/openclaw/openclaw/issues/192153) [Bug]: xai provider on openai-responses drops runtime-context carriers every turn, breaking prefix-cache reuse (plugin-owned path not covered by #190440)
- [#184260](https://github.com/openclaw/openclaw/issues/184260) [Bug]: Windows Talk stale-session recovery fails with DataCloneError on each call start
- [#211439](https://github.com/openclaw/openclaw/issues/211439) [Bug]: cron startup overflow jobs stall behind a long immediate agent run when startup scheduling is retried (2026.12.1)
- [#210478](https://github.com/openclaw/openclaw/issues/210478) [Feature]: Gateway-wide default stagger window for recurring cron jobs
- [#210371](https://github.com/openclaw/openclaw/issues/210371) [Bug]: Cron run records a Twilio WhatsApp (sms) announce as delivered when Twilio later reports it undelivered (63016)
- [#210353](https://github.com/openclaw/openclaw/issues/210353) [Bug]: active-session cap archives an in-flight GitHub publication session (protected sessions exceed maxEntries; no in-flight guard; cap archives are disk-evictable)
- [#210324](https://github.com/openclaw/openclaw/issues/210324) [Showcase] OpenClaw Hardening Pack - 20 Production Fixes and 7 Deploy-Ready Skills
- [#210280](https://github.com/openclaw/openclaw/issues/210280) Update failure: gateway-recovery-verification (2026.10.9)
- [#210135](https://github.com/openclaw/openclaw/issues/210135) Update failure: package-update (2026.10.10)
- [#210113](https://github.com/openclaw/openclaw/issues/210113) [Feature]: claude-cli: send final-answer sentences as block replies, so `tts.mode: "all"` can speak before the answer ends
- [#210060](https://github.com/openclaw/openclaw/issues/210060) [Bug]: idle-only automation targeting the main session records "Session event was not admitted" instead of deferring when busy
- [#209932](https://github.com/openclaw/openclaw/issues/209932) Update failure: gateway-recovery-verification (2026.10.3)
- [#218142](https://github.com/openclaw/openclaw/issues/218142) [Bug]: Spawned ACP child sessions may report the parent's model as inherited
- [#188562](https://github.com/openclaw/openclaw/issues/188562) [Bug]: ClawRouter catalog miss after rate limiting routes Claude through OpenAI Responses
- [#233188](https://github.com/openclaw/openclaw/issues/233188) mcp set does not support --json unlike mcp unset
- [#233451](https://github.com/openclaw/openclaw/issues/233451) [Bug]: Gateway diagnostics export silently overwrites an existing regular file when --output ends with a trailing slash on POSIX
- [#232461](https://github.com/openclaw/openclaw/issues/232461) [Bug]: `<<` or `< <` in a streamed reply freezes the Gateway (58 s at 32 KB)
- [#210877](https://github.com/openclaw/openclaw/issues/210877) Update failure: package-swap (2026.11.3)
- [#210875](https://github.com/openclaw/openclaw/issues/210875) Update failure: gateway-recovery-verification (2026.12.1)
- [#210855](https://github.com/openclaw/openclaw/issues/210855) [Feature]: Control UI layout selector or stable-layout mode to reduce relearning after updates
- [#210837](https://github.com/openclaw/openclaw/issues/210837) CLI-backend (claude-cli) runtime double-posts replies to webchat in 2026.11.1 (partial-message projection; no config toggle)
- [#210761](https://github.com/openclaw/openclaw/issues/210761) [Feature]: Let Discord guilds choose whether @everyone and @here satisfy requireMention
- [#210634](https://github.com/openclaw/openclaw/issues/210634) [Bug]: Gateway update does not queue a retry for late ClawHub plugin releases
- [#210519](https://github.com/openclaw/openclaw/issues/210519) Make local exec scratch placement configurable for sessions bound to existing checkouts
- [#210431](https://github.com/openclaw/openclaw/issues/210431) [Feature]: Reduce idle keepalive wake-ups for the Android app (ping + tick on two unaligned sockets ≈ 7 wakes/min)
- [#210394](https://github.com/openclaw/openclaw/issues/210394) Feishu: forwarded approval prompts (exec/plugin/system-agent) render Allow/Deny as plain text instead of buttons
- [#210358](https://github.com/openclaw/openclaw/issues/210358) [Bug] Daily session reset never fires on SQLite session store: entry startedAt re-anchored to now on every turn, making sessionStartedAt < atHour unreachable
- [#210290](https://github.com/openclaw/openclaw/issues/210290) [Feature]: iOS app icon unread badge for new agent messages (still missing)
- [#210227](https://github.com/openclaw/openclaw/issues/210227) [Bug]: Skill Workshop daily maintenance always fails after Gateway start ("Skill Workshop runtime is not initialized")
- [#210214](https://github.com/openclaw/openclaw/issues/210214) claude-cli: isolated cron runs and failed turns keep an unusable Claude process alive for 10 minutes
- [#210177](https://github.com/openclaw/openclaw/issues/210177) [Bug]: memory-core sqlite-vec index never reclaims deleted vector slots (88–92% dead, agent DB grows ~1 GB/day)
- [#210176](https://github.com/openclaw/openclaw/issues/210176) Talk: native Codex consult ends before call end with inactive run authority
- [#210137](https://github.com/openclaw/openclaw/issues/210137) [Bug]: Workboard lifecycle sweep can still write card state after the service generation stops (stop/restart during an in-flight session read)
- [#210086](https://github.com/openclaw/openclaw/issues/210086) Since 2026.11.10, workspace .openclaw/tmp/ is deleted after 24 h with no option, and nothing flags existing files before the first pass
- [#210081](https://github.com/openclaw/openclaw/issues/210081) [Feature]: Skill loader silently hides child SKILL.md directories under a grouped parent — propose diagnostic
- [#209921](https://github.com/openclaw/openclaw/issues/209921) [Feature]: Let Ask OpenClaw think harder when it's diagnosing, not when it's chatting
- [#209920](https://github.com/openclaw/openclaw/issues/209920) [Feature]: Let Ask OpenClaw search the installed docs and read a relevant section
- [#209855](https://github.com/openclaw/openclaw/issues/209855) docs: add a guide for installing OpenClaw on your own VPS with Hanoo
- [#209444](https://github.com/openclaw/openclaw/issues/209444) [Bug]: Bundled plugin keeps a path install record into a deleted OpenClaw tree, and no command clears it
- [#227705](https://github.com/openclaw/openclaw/issues/227705) Antigravity plain-text subscription quota warning skips model fallback
- [#236344](https://github.com/openclaw/openclaw/issues/236344) [Bug]: parallel collector spawns can exceed maxChildrenPerGroup and maxTotalPerGroup
- [#227471](https://github.com/openclaw/openclaw/issues/227471) Web Push notifications are dropped after the gateway's push connection goes idle
- [#127578](https://github.com/openclaw/openclaw/issues/127578) Plugin wizard enabled inventory bypasses canonical effective activation
- [#218910](https://github.com/openclaw/openclaw/issues/218910) [Bug]: A retired channel can block replies through another live channel
- [#233374](https://github.com/openclaw/openclaw/issues/233374) [Bug]: Finishing an earlier model check can undo a newer session choice
- [#225170](https://github.com/openclaw/openclaw/issues/225170) [Bug]: Automations add saves non-command jobs while silently dropping command options
- [#236569](https://github.com/openclaw/openclaw/issues/236569) [Bug]: cron claims can be committed but never launched if the following cron.schedule-unowned write fails; job stays "running" until gateway restart
- [#226270](https://github.com/openclaw/openclaw/issues/226270) [Bug]: Individually backtick-quoted MEDIA: attachment lists collapse or drop files
- [#214676](https://github.com/openclaw/openclaw/issues/214676) [Bug]: Codex native-command custom provider starts a new Codex thread on every turn
- [#202916](https://github.com/openclaw/openclaw/issues/202916) [Bug]: FaceTime call is hung up with "SoX playback exited (0)" when audio is written right after the playback process is respawned (SoX takes a socket stdin for a fixed-length file)
- [#204059](https://github.com/openclaw/openclaw/issues/204059) /model provider/model silently selects a different allowed model when the exact one is not allowed (grok-4.7 → grok-4.3)
- [#127449](https://github.com/openclaw/openclaw/issues/127449) Git-backed plugin install flattens subprocess timeout and signal termination to generic errors
- [#127455](https://github.com/openclaw/openclaw/issues/127455) Darwin DNS-SD browse resolves and publishes services removed before browse completion
- [#203609](https://github.com/openclaw/openclaw/issues/203609) [Bug]: Windows: gateway close fails after the stdin lifeline closes (spawn broker never ready), so the gateway hangs to its ~325 s hard exit and plugins fail to load (regressed in 2026.11.5)
- [#236470](https://github.com/openclaw/openclaw/issues/236470) [Bug] Control UI Read aloud and stt-tts Talk are silent on macOS Safari: unlock clip fails to decode and `ready` never settles
- [#218001](https://github.com/openclaw/openclaw/issues/218001) [Docs Bug]: Bun compatibility history labels 23 shipped changes "Unreleased (main)"
- [#222885](https://github.com/openclaw/openclaw/issues/222885) [Bug]: Background exec started in a plugin subagent.run turn is killed when the turn ends ("stopped by request", no wake)
- [#226227](https://github.com/openclaw/openclaw/issues/226227) Slack: permanent Web API errors (e.g. views.publish not_enabled) retried forever by ingress spool, blocking that user's DM lane
- [#236191](https://github.com/openclaw/openclaw/issues/236191) ci: update-command-admit.test.ts leaves sqlite-wal/shm sidecars in checks-node-changed-compact-small-4
- [#157368](https://github.com/openclaw/openclaw/issues/157368) LINE: pairing challenges and question notices can be sent twice after an ambiguous reply failure
- [#235844](https://github.com/openclaw/openclaw/issues/235844) [Bug]: Every message in a Claude Code chat downloads the recent chat history again, about 4 times
- [#235344](https://github.com/openclaw/openclaw/issues/235344) [Bug]: Claude CLI parent cannot check a subagent result in direct chats: every tool is listed, but only `message` works
- [#205799](https://github.com/openclaw/openclaw/issues/205799) [Bug]: Claude CLI agents get only 2 of the 6 Deep Research actions
- [#230626](https://github.com/openclaw/openclaw/issues/230626) [Bug]: amazon-bedrock drops OpenAI GPT redacted reasoning on replay, so the model loses its reasoning after every tool call
- [#229950](https://github.com/openclaw/openclaw/issues/229950) [Bug]: amazon-bedrock never sends reasoning effort to OpenAI GPT models, so thinking level is ignored
- [#227185](https://github.com/openclaw/openclaw/issues/227185) status --usage silently reports main when --agent is unrepresentable
- [#234160](https://github.com/openclaw/openclaw/issues/234160) [Bug]: On macOS, a `.DS_Store` file appearing in the new version during `openclaw update` from extended-stable fails the update with `unexpected-error`
- [#235493](https://github.com/openclaw/openclaw/issues/235493) Discord voice: transcript auto-start can fail before speech recognition with “Discord runtime not initialized”
- [#234365](https://github.com/openclaw/openclaw/issues/234365) [Bug]: A killed backup leaves a temporary folder that Doctor and later backups refuse to remove
- [#236666](https://github.com/openclaw/openclaw/issues/236666) [Bug]: Activity recaps stay unavailable after refreshing only the ClawRouter catalog
- [#236628](https://github.com/openclaw/openclaw/issues/236628) ClawRouter disables the shared key when only one provider runs out of budget
- [#236706](https://github.com/openclaw/openclaw/issues/236706) [Bug]: Chat effort picker still shows Off after switching to a model that requires High
- [#227203](https://github.com/openclaw/openclaw/issues/227203) gateway status misreads systemd ExecStart paths containing \x20 or \s escaped spaces
- [#236380](https://github.com/openclaw/openclaw/issues/236380) [Bug]: snapshot verify, Git backup restore, and scoped migration snapshots leave deleted SQLite copies open
- [#209792](https://github.com/openclaw/openclaw/issues/209792) [Bug]: Chat shows the generic failure text while an API key is paused after a billing error
- [#228764](https://github.com/openclaw/openclaw/issues/228764) [Bug]: Mistral GLM 5.3 aliases record zero estimated cost
- [#236746](https://github.com/openclaw/openclaw/issues/236746) Exact-build CI for PR revisions times out during real-Gateway UI tests
- [#236739](https://github.com/openclaw/openclaw/issues/236739) Worker prompt pin E2E test fails when Project Memory recall is slow
- [#236709](https://github.com/openclaw/openclaw/issues/236709) bug(ai): resolveOpenAIClientBaseUrl returns untrimmed baseUrl strings
- [#231968](https://github.com/openclaw/openclaw/issues/231968) [Bug]: CLI agent deletion retains 100 SQLite file descriptors and 69.92 MiB after emptying the trash
- [#227763](https://github.com/openclaw/openclaw/issues/227763) [Bug]: Blank usage-footer messages posted when a follow-up turn yields silently
- [#236728](https://github.com/openclaw/openclaw/issues/236728) [Bug]: Doctor plugin tool inspection test fails on main
- [#234632](https://github.com/openclaw/openclaw/issues/234632) [Bug]: resolveHttpContentEncodings gives omitted identity q=1, overriding weighted Accept-Encoding compression
- [#234178](https://github.com/openclaw/openclaw/issues/234178) [Docs Bug]: The telemetry page says `update.checkOnStart: false` stops "everything the Gateway sends" and the FAQ lists what OpenClaw sends, but neither mentions the hosted model catalog download, which that setting does not stop
- [#234125](https://github.com/openclaw/openclaw/issues/234125) [Bug]: OTel failed tool spans are missing the standard error.type attribute
- [#233861](https://github.com/openclaw/openclaw/issues/233861) [Bug]: models auth paste-token/paste-api-key silently ignore blank --profile-id
- [#233631](https://github.com/openclaw/openclaw/issues/233631) [Docs Bug]: Clarify GPT-Live 1.2 Codex support with ChatGPT sign-in
- [#233400](https://github.com/openclaw/openclaw/issues/233400) [Bug]: openclaw sandbox recreate with a blank --agent or --session bypasses scope exclusivity and can remove all containers
- [#233398](https://github.com/openclaw/openclaw/issues/233398) [Bug]: openclaw plugins marketplace refresh with blank --expected-sha256 silently disables checksum pinning and exits 0
- [#233176](https://github.com/openclaw/openclaw/issues/233176) [Bug]: openclaw attach with a blank --session silently targets the default main session
- [#233151](https://github.com/openclaw/openclaw/issues/233151) fix(cli): reject blank --version/--tag before verifying a skill
- [#232920](https://github.com/openclaw/openclaw/issues/232920) [Bug]: mcp tools with a blank --include/--exclude silently deletes toolFilter and exposes all tools
- [#229593](https://github.com/openclaw/openclaw/issues/229593) [Bug]: Clarify the Slack card default for threaded and top-level turns in the progress drafts guide
- [#222065](https://github.com/openclaw/openclaw/issues/222065) [Bug]: Changing a pinned system agent’s workspace in baseline setup disconnects other agents from their files
- [#235045](https://github.com/openclaw/openclaw/issues/235045) decodeDataUrl counts base64 line breaks toward maxBytes size limit
- [#232869](https://github.com/openclaw/openclaw/issues/232869) fix(cli): blank --channel in pairing approve silently approves the positional or default channel
- [#228000](https://github.com/openclaw/openclaw/issues/228000) Browser interactive snapshots omit native disclosure controls and color pickers
- [#228114](https://github.com/openclaw/openclaw/issues/228114) [Bug]: Shift+Up and Shift+Down move the highlighted model instead of selecting search text
- [#235677](https://github.com/openclaw/openclaw/issues/235677) [Bug]: sessions.patch holds per-session lifecycle lock across unbounded runtimeSelection (up to 17+ min), starving chat.send on that session
- [#236109](https://github.com/openclaw/openclaw/issues/236109) [Bug]: Translating or transcribing a long PDF stops in the middle, and the assistant says it is done
- [#235513](https://github.com/openclaw/openclaw/issues/235513) Telegram HTML formatter emits nested <code> tags and breaks URLs for single-letter file-ref endings
- [#234197](https://github.com/openclaw/openclaw/issues/234197) [Bug]: path find --json drops the error code when a recursive search exceeds the depth limit
- [#232243](https://github.com/openclaw/openclaw/issues/232243) [Feature]: Make capabilities consistent when adding, switching or removing providers across OpenClaw
- [#234692](https://github.com/openclaw/openclaw/issues/234692) CLI: openclaw message timeout accepts conflicting --duration-min and --until flags
- [#226157](https://github.com/openclaw/openclaw/issues/226157) [Bug]: Slack DM text /steer waits for the active turn to finish before reply resolution
- [#236539](https://github.com/openclaw/openclaw/issues/236539) [Bug]: Conversation label and skill diet usage appears outside the trace that requested it
- [#234839](https://github.com/openclaw/openclaw/issues/234839) Discord RestScheduler reverses HTTP 429 retry order and starves shorter cross-bucket drain waits
- [#234821](https://github.com/openclaw/openclaw/issues/234821) [Bug]: Doctor retired workspaces state repair hint drops the selected profile or container
- [#236653](https://github.com/openclaw/openclaw/issues/236653) bug(models): normalizeBuiltInProviderModelId slices untrimmed Hugging Face model IDs
- [#235318](https://github.com/openclaw/openclaw/issues/235318) fix(media): JPEG prefix probe drops dimensions when SOS or EOI lands in the last 4 bytes
- [#215095](https://github.com/openclaw/openclaw/issues/215095) [Bug]: Together replies that end with finish_reason "eos" fail with "OpenClaw couldn't finish this reply"
- [#235016](https://github.com/openclaw/openclaw/issues/235016) [Bug]: An immediate MCP tool call fails while OpenClaw replaces an expired Streamable HTTP session
- [#236648](https://github.com/openclaw/openclaw/issues/236648) Chat file editor test fails when the editor loads slowly
- [#207537](https://github.com/openclaw/openclaw/issues/207537) [Bug]: Gemini thinking tokens are missing from reasoning usage (reasoningTokens) for Gemini runs
- [#235783](https://github.com/openclaw/openclaw/issues/235783) [Bug]: Composer drop browser tests fail on macOS because they undo with Ctrl+Z
- [#146804](https://github.com/openclaw/openclaw/issues/146804) fix(inworld): reflected Basic credentials leak into TTS/voices error messages
- [#236599](https://github.com/openclaw/openclaw/issues/236599) bug(ai): ChatGPT Responses instructions skips surrogate sanitization and leaks lone surrogates
- [#236540](https://github.com/openclaw/openclaw/issues/236540) [Bug]: Paired node replies start separate OpenTelemetry traces and routine RPCs create extra roots
- [#236555](https://github.com/openclaw/openclaw/issues/236555) [Bug]: Queued subagent completion wakes can start a separate trace
- [#191631](https://github.com/openclaw/openclaw/issues/191631) [Bug]: voice-call responseModel doesn't resolve model aliases
- [#236561](https://github.com/openclaw/openclaw/issues/236561) [Bug]: iOS chat goes blurry for a moment after sending a second queued message
- [#236486](https://github.com/openclaw/openclaw/issues/236486) iOS: the message field can ignore taps while the Gateway connects
- [#236546](https://github.com/openclaw/openclaw/issues/236546) iOS: Side Chat looks like a split-screen control
- [#236548](https://github.com/openclaw/openclaw/issues/236548) bug(ai): resolveCodexUrl retains untrimmed baseUrl whitespace and breaks SSE/WebSocket URLs
- [#230859](https://github.com/openclaw/openclaw/issues/230859) [Bug]: Worker placement of a finished cron run stays active after its session entry is gone, and the Gateway logs "Worker disk-space check failed" every minute
- [#235782](https://github.com/openclaw/openclaw/issues/235782) [Bug]: One long JSON key prevents path find from returning the other matches
- [#236563](https://github.com/openclaw/openclaw/issues/236563) Node release validation counts an extra subscription in reply navigation
- [#236570](https://github.com/openclaw/openclaw/issues/236570) [Bug]: cron claims can be committed but never launched if the following cron.schedule-unowned write fails; job stays "running" until gateway restart
- [#235171](https://github.com/openclaw/openclaw/issues/235171) [Bug]: openclaw id unlink without --yes on non-interactive stdin prints the prompt then fails with a generic CLI error
- [#236516](https://github.com/openclaw/openclaw/issues/236516) [Bug]: iOS chat puts pending messages between activity pills and the message field
- [#235164](https://github.com/openclaw/openclaw/issues/235164) [Bug]: Android app waits several seconds to reconnect after traffic moves from stalled Wi-Fi to mobile data
- [#227866](https://github.com/openclaw/openclaw/issues/227866) [Bug]: /tts audio silently drops text after the first line
- [#235833](https://github.com/openclaw/openclaw/issues/235833) iOS briefly shows the previous chat when an Agent finished alert launches the app
- [#235235](https://github.com/openclaw/openclaw/issues/235235) iOS: returning to the app on a slow connection delays new chats in the sidebar
- [#235428](https://github.com/openclaw/openclaw/issues/235428) iOS: CPU usage grows with each visible working session in the sidebar
- [#235362](https://github.com/openclaw/openclaw/issues/235362) [Bug]: iPhone chat loses dictated words when switching apps
- [#234231](https://github.com/openclaw/openclaw/issues/234231) iOS: chat behavior checks time out after the reply finishes
- [#218781](https://github.com/openclaw/openclaw/issues/218781) [Bug]: Workspace skills are skipped when both the state directory and the workspace cwd are symlinks
- [#235275](https://github.com/openclaw/openclaw/issues/235275) openclaw infer tts status accepts malformed Gateway tts.status replies without failing
- [#234559](https://github.com/openclaw/openclaw/issues/234559) openclaw nodes status silently reports an empty inventory when node.list returns a missing or non-array nodes collection
- [#233585](https://github.com/openclaw/openclaw/issues/233585) [Feature]: distinguish model startup from generation time in traces
- [#227239](https://github.com/openclaw/openclaw/issues/227239) `exec-policy show --agent` with an unrepresentable id reports main's terminal access
- [#231312](https://github.com/openclaw/openclaw/issues/231312) [Bug]: logs --port silently reads the local file when config is malformed despite explicit Gateway credentials
- [#236392](https://github.com/openclaw/openclaw/issues/236392) Knip reports an unused system prompt budget export on main
- [#225265](https://github.com/openclaw/openclaw/issues/225265) [Bug]: models status --probe checks every profile when --probe-profile or --probe-provider is empty
- [#236399](https://github.com/openclaw/openclaw/issues/236399) Cold transcript custody test can miss physical qualification
- [#236394](https://github.com/openclaw/openclaw/issues/236394) Device binding can accept a change before settings can save it
- [#219972](https://github.com/openclaw/openclaw/issues/219972) `channels logout --account <invalid id>` deletes the default WhatsApp account's session
- [#236354](https://github.com/openclaw/openclaw/issues/236354) plugins build overwrites metadata files that contain an array
- [#234017](https://github.com/openclaw/openclaw/issues/234017) [Bug]: Google Chat: textChunkLimit is applied in bytes, so non-ASCII chunks are split twice
- [#236188](https://github.com/openclaw/openclaw/issues/236188) [Bug]: Rewinding a chat can bring back an old prompt-cache countdown
- [#236157](https://github.com/openclaw/openclaw/issues/236157) [Bug]: Built-in GPT-5.6 Sol estimates stay at the short rate above 272,000 input tokens
- [#230420](https://github.com/openclaw/openclaw/issues/230420) Clarify the names of nested agent directories
- [#236267](https://github.com/openclaw/openclaw/issues/236267) openclaw storage test loses read-back verification error when cleanup fails
- [#223357](https://github.com/openclaw/openclaw/issues/223357) [Bug]: Cron skips the first valid run after Lord Howe clocks move forward
- [#236271](https://github.com/openclaw/openclaw/issues/236271) Compiled worker shutdown tests fail before stopping background commands
- [#236265](https://github.com/openclaw/openclaw/issues/236265) Google profile CI expects Medium for a supported High default
- [#227989](https://github.com/openclaw/openclaw/issues/227989) Mattermost sends to `group:<channel-id>` fail because the target is looked up as a channel name
- [#236222](https://github.com/openclaw/openclaw/issues/236222) Main CI expects eight main-push ratchet checks but runs nine
- [#236226](https://github.com/openclaw/openclaw/issues/236226) Source-comment check fails in main branch CI
- [#231578](https://github.com/openclaw/openclaw/issues/231578) [Bug]: Telegram creator cannot clear reauthorizationRequired by re-saving an unchanged tool cap after an operator edit
- [#236177](https://github.com/openclaw/openclaw/issues/236177) Dependency check reports Omarchy bridge test executables as unused
- [#219161](https://github.com/openclaw/openclaw/issues/219161) [Bug]: Claude CLI rate-limit notices appear as assistant replies before fallback
- [#236161](https://github.com/openclaw/openclaw/issues/236161) Gateway xAI fallback test removes state before shutdown on timeout
- [#236149](https://github.com/openclaw/openclaw/issues/236149) Bare openclaw proxy exits 1 and prints help to stderr
- [#236140](https://github.com/openclaw/openclaw/issues/236140) A Gateway database-worker timeout can fail later catalog tests
- [#236135](https://github.com/openclaw/openclaw/issues/236135) [Bug]: Codex shutdown recovery test races sibling startup on Bun
- [#236073](https://github.com/openclaw/openclaw/issues/236073) Bare openclaw transcripts sends help to stderr and exits 1
- [#235867](https://github.com/openclaw/openclaw/issues/235867) Browser: small Chrome stderr writes repeatedly copy the full 64 KiB diagnostic tail
- [#236123](https://github.com/openclaw/openclaw/issues/236123) [Bug]: Provider API-key update leaves auto-pinned auth profile stale; pinned sessions keep sending the old key (repeated 401/compaction failures)
- [#230918](https://github.com/openclaw/openclaw/issues/230918) [Docs]: Recommended rescue Gateway setup can block in-app updates when both Gateways share one installation
- [#231237](https://github.com/openclaw/openclaw/issues/231237) [Bug]: doctor config-audit-scrub recovery hints omit the selected --profile/--container
- [#236031](https://github.com/openclaw/openclaw/issues/236031) [Bug]: Queued Web Chat messages are clipped in short windows
- [#236046](https://github.com/openclaw/openclaw/issues/236046) Swift build cache metadata fails with Homebrew Node
- [#236042](https://github.com/openclaw/openclaw/issues/236042) Automation queue E2E times out when Steer remains the primary action
- [#236037](https://github.com/openclaw/openclaw/issues/236037) Queued follow-up end-to-end check waits for the wrong chat state
- [#234622](https://github.com/openclaw/openclaw/issues/234622) [Bug]: ClickClack rejects the cc: and clickclack: target prefixes it declares itself
- [#235368](https://github.com/openclaw/openclaw/issues/235368) [Bug]: openclaw gateway resume accepts malformed replies without a boolean resumed field
- [#228171](https://github.com/openclaw/openclaw/issues/228171) [Bug]: Copying a tool diff in chat turns omitted lines into blank context
- [#228257](https://github.com/openclaw/openclaw/issues/228257) [Bug]: Dashboard gallery splits one local date across groups when daylight saving time changes
- [#232115](https://github.com/openclaw/openclaw/issues/232115) [Bug]: openclaw resume / silently opens an unrelated session when one recent session exists
- [#227934](https://github.com/openclaw/openclaw/issues/227934) [Bug]: Mattermost delivery receipts label text-only follow-up posts as media or cards
- [#227942](https://github.com/openclaw/openclaw/issues/227942) [Bug]: Discord receipts report rich forum and media thread starters as text
- [#233426](https://github.com/openclaw/openclaw/issues/233426) [Bug]: /context detail and /context map leave out tool descriptions, so known prompt text is shown as untracked overhead
- [#235979](https://github.com/openclaw/openclaw/issues/235979) [Bug]: Finished background command turn is recorded as an empty response after its reply was delivered
- [#234126](https://github.com/openclaw/openclaw/issues/234126) [Bug]: Usage chart uses the full range's message count for a selected day's Avg tokens / msg
- [#228249](https://github.com/openclaw/openclaw/issues/228249) [Bug]: Slack directory lookup misses a member by ID, even with the documented prefix
- [#231474](https://github.com/openclaw/openclaw/issues/231474) [Bug]: JSONL paths with a dot after the line selector fail in path resolve and set
- [#228131](https://github.com/openclaw/openclaw/issues/228131) [Bug]: Built-in memory search misses 𠮷野 in a Japanese query
- [#233177](https://github.com/openclaw/openclaw/issues/233177) [Bug]: openclaw connect accepts an empty --target-file and treats it as omitted
- [#228184](https://github.com/openclaw/openclaw/issues/228184) [Bug]: Knowledge maintenance runs twice per scheduled minute when Lord Howe clocks go back
- [#236006](https://github.com/openclaw/openclaw/issues/236006) Compaction boundary: expose memoryTranscript/sessionManager to third-party contextEngine plugins (auto + manual paths)

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 278,302 · **Open issues:** 57,795 · **Last push:** <1h ago

On December 30, 2026, Hermes Agent released version canary.20261230T064714Z-v1.1.2, which is now available for download for macOS on Apple Silicon. Key improvements include adjustments in OAuth client secret management for MCP servers and a fix that ensures messages sent while chat summaries are being generated are processed correctly rather than flagged as errors. Among the new issues reported, a significant concern has arisen regarding the web app's inability to handle agent file imports exceeding 16 MiB without providing an error message, indicating potential limitations in file management functionalities.

#### 🚀 New Releases
- [canary.20261230T064714Z-v1.1.2](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261230T064714Z-v1.1.2) Hermes Agent canary canary.20261230T064714Z-v1.1.2

#### ✅ Merged PRs
- [#176124](https://github.com/NousResearch/hermes-agent/pull/176124) Changing an MCP server's OAuth client secret keeps you signed in
- [#178505](https://github.com/NousResearch/hermes-agent/pull/178505) fix(agent): a message sent while the chat is being summarized is answered, not shown as an error

#### 🐛 New Issues
- [#180503](https://github.com/NousResearch/hermes-agent/issues/180503) [Bug]: Web app: importing an agent file over 16 MiB does nothing, with no error message 💬1
- [#179830](https://github.com/NousResearch/hermes-agent/issues/179830) [Bug]: The native compaction table omits the lower bound applied to explicit thresholds `type/docs` `comp/agent` `tool/file` `area/config` 💬1
- [#180490](https://github.com/NousResearch/hermes-agent/issues/180490) [Bug]: doctor says 'Repair or reinstall the Hermes launcher' on a healthy Homebrew install, because a PM store python makes the bottle look PM-managed `type/bug` `comp/cli` `P2` `area/install-update`
- [#179917](https://github.com/NousResearch/hermes-agent/issues/179917) [Bug]: A profile's rejected Nous refresh deletes another account's shared login `type/bug` `comp/cli` `tool/file` `provider/nous`
- [#180502](https://github.com/NousResearch/hermes-agent/issues/180502) [Bug]: Agent export packs environments/ (the Office and PDF tools' Python environment), so the file cannot be imported again

#### 🔒 Closed Issues
- [#100996](https://github.com/NousResearch/hermes-agent/issues/100996) In-app Browser (preview webview) blocks window.open() popups — OAuth (Google Sign-In) fails silently
- [#161060](https://github.com/NousResearch/hermes-agent/issues/161060) session_search: short CJK tokens force LIKE OR-scan ordered by timestamp DESC, so Japanese queries return only the newest sessions
- [#152451](https://github.com/NousResearch/hermes-agent/issues/152451) [Bug]: Linux multiplexer refuses with exit 75 at boot when a standalone profile gateway wins the host lock, because _owner_is_standalone() does not wait for the owner's control channel
- [#105659](https://github.com/NousResearch/hermes-agent/issues/105659) hermes update leaves package-lock.json dirty on Windows: desktop build stamp never matches again (stale-build verification failure + endless update autostashes)
- [#147209](https://github.com/NousResearch/hermes-agent/issues/147209) [Bug]: Webapp roster shows placeholder avatars for non-default profiles and overwrites their real avatar.png with a 160x160 face raster
- [#59997](https://github.com/NousResearch/hermes-agent/issues/59997) Logging backend EIO can leak stdlib tracebacks into chat output
- [#25364](https://github.com/NousResearch/hermes-agent/issues/25364) C:/Program Files/Git/model 选择器中增加思考模式（reasoning）的可视化配置
- [#171321](https://github.com/NousResearch/hermes-agent/issues/171321) Gateway turn fails in 0.1s (0 API calls) when a local session's frozen policy declares no fallback_providers
- [#25482](https://github.com/NousResearch/hermes-agent/issues/25482) [Bug]:
- [#26774](https://github.com/NousResearch/hermes-agent/issues/26774) Xiaomi MiMo models via Anthropic-compatible relay: thinking blocks stripped causing HTTP 400
- [#145368](https://github.com/NousResearch/hermes-agent/issues/145368) Desktop preview pane rejects a CA the OS trust store accepts
- [#137992](https://github.com/NousResearch/hermes-agent/issues/137992) [Bug]: in App Browser Fails to render
- [#125131](https://github.com/NousResearch/hermes-agent/issues/125131) [Docs]: delegation max_concurrent_children / max_spawn_depth docs contradict the shipped defaults

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,928 · **Open issues:** 14,942 · **Last push:** <1h ago

On December 31, 2026, there were no new releases for vLLM, but several significant PRs were merged, including optimizations for KV Offload and bug fixes across various components. Notable enhancements include a reduction in CPU overhead on the scheduler store and completion paths (#77818) and promoting resident prefixes across concurrent promotions (#78809). Additionally, various bug fixes addressed issues such as handling profiling in requests (#78955) and correcting the GLM-5.4 decode topk kernel JIT build (#79115). Among new issues, #79012 raised a request for in-place KV cache capacity reconfiguration, which may spark further discussion in the community. Overall, the day involved routine maintenance with key improvements that enhance both performance and reliability.

#### ✅ Merged PRs
- [#78892](https://github.com/vllm-project/vllm/pull/78892) [KV Connector][Mooncake] Use KVCacheMemory for registration for MooncakeStore
- [#78970](https://github.com/vllm-project/vllm/pull/78970) [Core][Platform] Unify VMM driver dispatch via Platform.get_vmm_driver_cls to support OOT plugins
- [#71502](https://github.com/vllm-project/vllm/pull/71502) [Frontend][DeepSeek-V4.1] Use the prefix token cache in the DeepSeek-V4.1 renderer
- [#77818](https://github.com/vllm-project/vllm/pull/77818) [Perf][KV Offload] Reduce CPU overhead on scheduler store and completion paths
- [#68244](https://github.com/vllm-project/vllm/pull/68244) [Perf][Core] Hash prompt-embeds blocks in parallel for prefix caching
- [#78955](https://github.com/vllm-project/vllm/pull/78955) [Bugfix][EPD] Fix profiling requests and stop the same workers
- [#78961](https://github.com/vllm-project/vllm/pull/78961) [CI][Test] Drop stale num_cpu_blocks assertion from test_engine_core_tp
- [#76220](https://github.com/vllm-project/vllm/pull/76220) [Bugfix][Core] Allow reset_prefix_cache when only deferred_frees hold blocks
- [#79115](https://github.com/vllm-project/vllm/pull/79115) [Bugfix] Fix GLM-5.4 decode topk kernel JIT build
- [#79065](https://github.com/vllm-project/vllm/pull/79065) [Bugfix][KV Offload] Report actual bytes written by direct FS offloading
- [#77906](https://github.com/vllm-project/vllm/pull/77906) [KV Offload] Spill the window a preempted request resumes from
- [#78165](https://github.com/vllm-project/vllm/pull/78165) [Bugfix][Build] Honor explicit non-ROCm wheel variants on ROCm-detected hosts
- [#77147](https://github.com/vllm-project/vllm/pull/77147) [Bugfix][KV Offload] Promote once more after a claim loses its CPU room
- [#77625](https://github.com/vllm-project/vllm/pull/77625) [KV Offload] Add a tier-sized default to the store tracker
- [#78809](https://github.com/vllm-project/vllm/pull/78809) [KV Offload] Protect resident prefixes across concurrent promotions
- [#77225](https://github.com/vllm-project/vllm/pull/77225) [Perf][KV Offload] Reduce scheduler and manager CPU overhead on miss paths
- [#75276](https://github.com/vllm-project/vllm/pull/75276) [Bugfix] Use the checkpoint's KDA head_dim with the native Ling 3.0 config
- [#71411](https://github.com/vllm-project/vllm/pull/71411) [Bugfix] Match the logprob string of the token that starts the output text
- [#78897](https://github.com/vllm-project/vllm/pull/78897) [Perf][Multimodal] Skip dummy text tokenization for PaddleOCR-VL
- [#77951](https://github.com/vllm-project/vllm/pull/77951) [Bugfix][Model] Preserve the Qwen3.5 text decoder config for MTP

#### 🐛 New Issues
- [#79012](https://github.com/vllm-project/vllm/issues/79012) [RFC]: In-place KV cache capacity reconfiguration (Phase 3 / L4 Part 1 of #73184) 💬2
- [#78996](https://github.com/vllm-project/vllm/issues/78996) [Bug]: `BlockWiseTorchFp8LinearKernel` silently returns wrong output when `ceil(K / 128)` is not a multiple of 4 `quantization` 💬2
- [#79211](https://github.com/vllm-project/vllm/issues/79211) [Bug]: Global LoRA pointer caches in triton_ops return stale strides/offsets on data_ptr reuse or changed offset_start 💬1
- [#79166](https://github.com/vllm-project/vllm/issues/79166) [Bug]: v0.36.0 CUDA release lock rejects reasoning.effort="max" in Python Responses API `tool-calling` 💬1
- [#79150](https://github.com/vllm-project/vllm/issues/79150) [Bug]: --enable-mfu-metrics counts all compressed-tensors and quark checkpoints at 0.5 bytes per weight, so read bytes for FP8/INT8 checkpoints are under-counted about 2x `bug` 💬1
- [#79151](https://github.com/vllm-project/vllm/issues/79151) [Bug]: Request-token histograms stop at the largest 1-2-5 value at or below max_model_len, so the top 24-51% of the context range only lands in +Inf `bug` 💬1
- [#79142](https://github.com/vllm-project/vllm/issues/79142) [Bug]: --kv-cache-memory still fails the gpu_memory_utilization startup check, although the docs say it ignores gpu_memory_utilization `bug` 💬1
- [#79096](https://github.com/vllm-project/vllm/issues/79096) Any kv_transfer_config zeroes the extensible KV cache (0 blocks) on hybrid SWA + DFlash models — transient peak subtracted twice in measure_kv_cache_bytes 💬1
- [#79002](https://github.com/vllm-project/vllm/issues/79002) [Spec Decode] Track Qwen4 DSpine2 base correctness and follow-up optimizations `qwen` 💬1
- [#78977](https://github.com/vllm-project/vllm/issues/78977) [Bug] `PyNcclCommunicator.__init__()` deadlocks peer ranks in `dist.broadcast` / `ncclCommInitRank` when one rank fails to load `NCCLLibrary` 💬1
- [#79102](https://github.com/vllm-project/vllm/issues/79102) [Bug]: Synthetic `vllm bench` prompts contain special tokens for tokenizers that keep them in the base vocabulary 💬1
- [#79101](https://github.com/vllm-project/vllm/issues/79101) [Bug]: `int4_per_token_head` KV cache with full CUDA graphs: NaN in a padded row spoils a real row in `hadacore_transform` (NaN logits, wrong token) `bug` 💬1
- [#79064](https://github.com/vllm-project/vllm/issues/79064) [Bug]: GPU P2P cache lookup can hang TP initialization when only some ranks reach the world barrier `bug` 💬1
- [#79070](https://github.com/vllm-project/vllm/issues/79070) [Performance] LoRA adapters with partial target coverage still execute LoRA kernels on every wrapped projection 💬1
- [#79069](https://github.com/vllm-project/vllm/issues/79069) Can't resume reasoning that was cut off (closed </think> or a 400) `tool-calling` 💬1
- [#78985](https://github.com/vllm-project/vllm/issues/78985) [Bug]: [Scale-out] Nemotron-3.5-Parse EngineCore exits on conflicting image inputs `multi-modality` 💬1
- [#78975](https://github.com/vllm-project/vllm/issues/78975) [Bug] `CustomAllreduce._init_mnnvl_buffer()` deadlocks on `dist.barrier()` when any rank fails locally (missing `_all_ranks_true` consensus) 💬1
- [#79024](https://github.com/vllm-project/vllm/issues/79024) [Bug]: NCCL Load Plan accepts invalid dtypes and negative dimensions during worker initialization 💬1
- [#78974](https://github.com/vllm-project/vllm/issues/78974) [Bug] `in_the_same_node_as()` deadlocks all ranks when `SharedMemory(create=True)` raises `OSError` on `source_rank` 💬1
- [#78969](https://github.com/vllm-project/vllm/issues/78969) [Bug]: `--load-format ipc_cache` cold start keeps a stale copy of NVFP4 MoE block scales with `flashinfer_cutedsl`, and the warm start then fails `bug` `quantization` 💬1
- [#78965](https://github.com/vllm-project/vllm/issues/78965) [Bug]: Weight transfer waits for a blocked worker RPC after trainer initialization fails 💬1
- [#78918](https://github.com/vllm-project/vllm/issues/78918) [Bug]: PD Decode crashes with 507034 after a static-kernel Gloo probe timeout when enable_static_kernel=true `bug` `quantization` 💬1
- [#78923](https://github.com/vllm-project/vllm/issues/78923) [Bug]: MiMo-V2-Omni audio tokenizer silently accepts missing weights (load_state_dict(strict=False)) 💬1
- [#79221](https://github.com/vllm-project/vllm/issues/79221) [RFC]: Content continuation under the response_format constraint `RFC`
- [#79214](https://github.com/vllm-project/vllm/issues/79214) [RFC]: Harnessing Sampling Randomness as a Degree of Freedom in vLLM `RFC` `quantization`
- [#79213](https://github.com/vllm-project/vllm/issues/79213) [Bug]: CuTeDSL imports block kernel fallbacks on CUDA-compatible OOT platforms
- [#79097](https://github.com/vllm-project/vllm/issues/79097) [Bug]: Qwen3.5 text-only MTP overwrites the decoder model type and fails with Invalid model_type qwen3_5_mtp `qwen`
- [#79010](https://github.com/vllm-project/vllm/issues/79010) [Feature]: Support optional JSON indentation in vllm bench serve `feature request`
- [#78990](https://github.com/vllm-project/vllm/issues/78990) [Feature]: Let the NIXL push proxy time decode dispatch using prefill progress `kv-connector`
- [#78987](https://github.com/vllm-project/vllm/issues/78987) [Bug]: [Scale-out] Qwen3-ASR EngineCore exits on nested audio features `qwen`
- [#78984](https://github.com/vllm-project/vllm/issues/78984) [Bug]: [Scale-out] InternVL EngineCore exits on a floating-point video_token_id
- [#78976](https://github.com/vllm-project/vllm/issues/78976) [Bug] EPLB `transfer_run_periodically()` deadlocks in `_transfer_cycle()` `dist.all_reduce` when `async_worker_stop` is set with cross-rank skew
- [#78972](https://github.com/vllm-project/vllm/issues/78972) [Feature] Match PEFT weight-update rounding for Muse Spark FP32 expert LoRA on Hopper
- [#78949](https://github.com/vllm-project/vllm/issues/78949) [Feature]: Support pure and mixed prompt embeddings in Rust gRPC generation `rust`
- [#78938](https://github.com/vllm-project/vllm/issues/78938) [Bug]: Process can take minutes to exit when S3 stops responding
- [#78924](https://github.com/vllm-project/vllm/issues/78924) [Bug]: bench serve gives no warning when every warmup request fails `bug`
- [#78912](https://github.com/vllm-project/vllm/issues/78912) [RFC]: Distinguish dense-only pipeline stages from unknown expert layouts in EPLB weight loading `quantization`
- [#78916](https://github.com/vllm-project/vllm/issues/78916) [RFC]: Decide whether to repopulate WeightVault after an unreachable lookup

#### 🔒 Closed Issues
- [#47179](https://github.com/vllm-project/vllm/issues/47179) [Rust Frontend] Tool-call argument parsing diverges from the Python parsers (coercion, whitespace, unions)
- [#74195](https://github.com/vllm-project/vllm/issues/74195) [RFC]: Unify MooncakeConnector startup configuration and report effective settings
- [#66724](https://github.com/vllm-project/vllm/issues/66724) [Bug]: Prefill node livelocks forever (Running: 0, 0 tokens/step) with sliding-window KV groups and async KV loads: capped admission counts null-padded blocks
- [#65626](https://github.com/vllm-project/vllm/issues/65626) [Bug]: OffloadingConnector KV events drop the request's extra_keys (cache_salt), so a KV-event consumer can't place CPU-tier blocks in their salted namespace
- [#78369](https://github.com/vllm-project/vllm/issues/78369) [Bug]: `convert="embed"` with `runner="draft"` and explicit `pooler_config` bypasses validation and fails internal invariant `tok_pooling_type is not set` during model init
- [#67250](https://github.com/vllm-project/vllm/issues/67250) [Feature]: Honor request priority (`X-Vllm-Priority` / `priority`) on `/v1/audio/transcriptions` and `/v1/audio/translations`
- [#76141](https://github.com/vllm-project/vllm/issues/76141) [Bug]: reset_prefix_cache(reset_running_requests=True) raises RuntimeError under async_scheduling + defer_block_free because preempted blocks are placed in deferred_frees
- [#79097](https://github.com/vllm-project/vllm/issues/79097) [Bug]: Qwen3.5 text-only MTP overwrites the decoder model type and fails with Invalid model_type qwen3_5_mtp
- [#63168](https://github.com/vllm-project/vllm/issues/63168) [Bug]: GLM-5.3-Flash kpool prefill writer leaves the pool straddling an unaligned chunk start unwritten or pooled from another request's tokens
- [#75269](https://github.com/vllm-project/vllm/issues/75269) [Bug]: Ling 3.0 KDA uses the wrong head_dim with the native transformers config
- [#74514](https://github.com/vllm-project/vllm/issues/74514) [Performance]: Pooling byte responses incur a worker handoff per row
- [#75200](https://github.com/vllm-project/vllm/issues/75200) [Bug]: Engine hangs with pipeline parallelism + PCP when a PCP rank gets no tokens
- [#78056](https://github.com/vllm-project/vllm/issues/78056) [Feature]: [KV Offload] Pass the prefix caching hash algorithm to offloading specs
- [#72551](https://github.com/vllm-project/vllm/issues/72551) [Bug][XPU] Per-channel int4 W4A16 models fail on XPU: `XPUwNa16LinearKernel` passes `group_size=-1` to `int4_gemm_w4a16`

### SGLang (`sgl-project/sglang`)

**Stars:** 40,343 · **Open issues:** 9,970 · **Last push:** <1h ago

On December 31, 2026, there were no new releases for SGLang, but several impactful pull requests were merged. Notable enhancements included optimization of FP8 quantization in NVIDIA's diffusion process (#63318) and improved performance with TMA-aligned FP32 scales directly on the SM90 architecture (#63348). Fixes focused on enhancing reliability and performance, such as resolving a deadlock in Pipeline Parallelism on the CPU (#58687) and rectifying an attribute typo in the DSpark target-verify graph (#63375). Among the new issues, a critical bug was reported regarding the `WeightExporter.send_weights_to_remote_instance()` method, which can lead to collective mismatches and hangs (#63167).

#### ✅ Merged PRs
- [#63318](https://github.com/sgl-project/sglang/pull/63318) [Perf] [NVIDIA] diffusion/fp8_fa_sm120: Optimize Ulysses FP8 quantize-pack and accept packed QKV views
- [#63348](https://github.com/sgl-project/sglang/pull/63348) [Perf] [NVIDIA] quantization: Emit TMA-aligned col-major FP32 scales directly on SM90
- [#63375](https://github.com/sgl-project/sglang/pull/63375) [Fix] [NPU] dspark: Fix attribute typo in DSpark target-verify graph capture
- [#63315](https://github.com/sgl-project/sglang/pull/63315) [Fix] moe: Mask padded rows across fused shared-expert columns
- [#63352](https://github.com/sgl-project/sglang/pull/63352) [Perf] [NVIDIA] distributed: Enable SM90 fused AR-mHC post-combine for TP MoE with 2-shot/multicast dispatch
- [#62317](https://github.com/sgl-project/sglang/pull/62317) [Perf] [NVIDIA] qwen3: Relax prefill QK-norm/RoPE gates and clamp negative positions
- [#63356](https://github.com/sgl-project/sglang/pull/63356) [Perf] [NVIDIA] mamba: Skip SSD chunk scan autotune tiles that exceed shared memory
- [#63383](https://github.com/sgl-project/sglang/pull/63383) [Doc] cookbook: Update Ling-3.3-flash image to lmsysorg/sglang-nightly:dev
- [#63388](https://github.com/sgl-project/sglang/pull/63388) [Test] [NPU] glm5.3: Widen PD accuracy case startup timeouts
- [#63393](https://github.com/sgl-project/sglang/pull/63393) [CI] permissions: Grant xiedeyantu CI permissions
- [#63149](https://github.com/sgl-project/sglang/pull/63149) [CI] [Intel] ci/xpu: Skip building the unused Rust server extension in XPU CI
- [#62446](https://github.com/sgl-project/sglang/pull/62446) [Perf] [NVIDIA] gemm: Add tuned NVIDIA RTX 6000D [32, 32] block-FP8 GEMM configs
- [#59267](https://github.com/sgl-project/sglang/pull/59267) [Fix] linker: Preserve restored checkpoints across short extends
- [#58687](https://github.com/sgl-project/sglang/pull/58687) [Fix] [CPU] PP: Fix deadlock when using Pipeline Parallelism on the CPU.
- [#59674](https://github.com/sgl-project/sglang/pull/59674) [Fix] rotary: Fix off-by-one long-table threshold in Phi3LongRoPEScaledRotaryEmbedding
- [#63309](https://github.com/sgl-project/sglang/pull/63309) [Perf] [NVIDIA] muse-spark: Enable TP8 unpooler GEMM+AG on SM107
- [#62858](https://github.com/sgl-project/sglang/pull/62858) [Fix] [Intel] distributed: Keep oneCCL's Arc all-reduce off with attention DP
- [#58785](https://github.com/sgl-project/sglang/pull/58785) [Feat] hicache: Store attention TP pages with Mooncake PiecePut
- [#63118](https://github.com/sgl-project/sglang/pull/63118) [Perf] [Intel] gemm: Unify weight_packed_linear with Split-K/arbitrary OC and add linear_bf16_fp32_cpu
- [#62929](https://github.com/sgl-project/sglang/pull/62929) [Perf] [CPU] shm: Optimize x86_64 shm_allreduce with per-thread sync and AVX-512
- [#61031](https://github.com/sgl-project/sglang/pull/61031) [Feat] diffusion: Add heterogeneous async/streaming stage execution and MediaEncodeStage
- [#59680](https://github.com/sgl-project/sglang/pull/59680) [Fix] rotary: Support mrope_interleaved_glm in MRotaryEmbedding native path and Triton kernel
- [#62142](https://github.com/sgl-project/sglang/pull/62142) [Perf] moe: Enable FlashInfer sentinel dispatch for small batches with BF16 or FP16 routing weights
- [#62075](https://github.com/sgl-project/sglang/pull/62075) [Perf] DFlash: Reduce Triton recompilation for Mamba commit preparation
- [#63336](https://github.com/sgl-project/sglang/pull/63336) [Perf] kernels/moe: Optimize post_reorder_deepgemm launch grid and TOPK specialization
- [#63104](https://github.com/sgl-project/sglang/pull/63104) [Fix] diffusion: Avoid a TP2 hang when one rank fails peer setup
- [#61720](https://github.com/sgl-project/sglang/pull/61720) [Perf] nemotron_decision: Serialize shared state once per request
- [#58704](https://github.com/sgl-project/sglang/pull/58704) [Feat] pd-disaggregation: Support decode_allocation_policy and emit gRPC PrefillStarted event in Rust server
- [#56728](https://github.com/sgl-project/sglang/pull/56728) [Fix] [SM100] flashinfer-autotune: Skip solo warmup forward on elastic-EP joiners
- [#40998](https://github.com/sgl-project/sglang/pull/40998) [Feat] [NPU] moe: Support Ascend DWDP with composite VMM weights
- [#61820](https://github.com/sgl-project/sglang/pull/61820) [Fix] [NPU] attention: Support long FP8 sparse KV tables and share PD decode capacity
- [#63294](https://github.com/sgl-project/sglang/pull/63294) [CI] diffusion: Fix the HiDream RoPE dispatch test on main
- [#63212](https://github.com/sgl-project/sglang/pull/63212) [Fix] diffusion: Fix TP/GQA auto-SP & FSDP mesh checks and unify P2P ring attention
- [#62381](https://github.com/sgl-project/sglang/pull/62381) [Refactor] model_runner: Own per-runner execution_config
- [#57869](https://github.com/sgl-project/sglang/pull/57869) [Feat] nemotron_shortcut: Serve SDSA with NVFP4 KV cache and index keys
- [#63376](https://github.com/sgl-project/sglang/pull/63376) [Fix] dsv4: Fix test_topk_v2_plan_b200 import of jit_cuda_version after #61882
- [#60576](https://github.com/sgl-project/sglang/pull/60576) [Chore] [NVIDIA] deps: Bump MSA to 6cf1665 for SM107 decode
- [#63023](https://github.com/sgl-project/sglang/pull/63023) [Fix] rust: Split Muse Glimmer recipient channels in native chat responses
- [#56947](https://github.com/sgl-project/sglang/pull/56947) [Feat] router: Add opt-in OpenTelemetry tracing over OTLP
- [#62826](https://github.com/sgl-project/sglang/pull/62826) [Perf] processor: Avoid cloning GenerateMetaInfo on every chat streaming frame
- [#54428](https://github.com/sgl-project/sglang/pull/54428) [Fix] sgl-router: Accept Anthropic thinking display updates
- [#53966](https://github.com/sgl-project/sglang/pull/53966) [Perf] model_executor: Add VerifyMetadataRunner to overlap graph-captured target-verify metadata prep
- [#63364](https://github.com/sgl-project/sglang/pull/63364) [Chore] lint: Remove DeepEP v2 trace flags and block runtime print() calls
- [#62943](https://github.com/sgl-project/sglang/pull/62943) [Perf] [AMD] mistral-large-4: Add tuned gfx942 GEMM rows for TP8
- [#60827](https://github.com/sgl-project/sglang/pull/60827) [Perf] [NVIDIA] dsv4: deterministic top-k v2 pool order, B200 pool admission and cluster floor
- [#55668](https://github.com/sgl-project/sglang/pull/55668) [Feat] multimodal: [sglang-miles] Return each media's rows in the merged fields from token-space processing
- [#63211](https://github.com/sgl-project/sglang/pull/63211) [Perf] sampling: Trim host CPU overhead in sampling launch and dispatch
- [#63332](https://github.com/sgl-project/sglang/pull/63332) [Fix] rust: Keep the reasoning split when a forced tool choice has no tool parser
- [#63340](https://github.com/sgl-project/sglang/pull/63340) [Fix] sgl-router: Backfill late prompt and cache usage in Anthropic message_delta
- [#57435](https://github.com/sgl-project/sglang/pull/57435) [Perf] moe: Reserve SMs in Blackwell MegaMoE for concurrent HiCache/HiSparse kernel IO
- [#62409](https://github.com/sgl-project/sglang/pull/62409) [Refactor] cleanup: Fix ROCm arch-gate leaks, remove dead code and hot-path double checks, and deduplicate tests

#### 🐛 New Issues
- [#63167](https://github.com/sgl-project/sglang/issues/63167) [Bug] `WeightExporter.send_weights_to_remote_instance()` aborts mid-loop without signaling destination `load_model_from_remote_instance_by_nccl()`, causing collective mismatch / NCCL hang 💬2
- [#63425](https://github.com/sgl-project/sglang/issues/63425) [Bug] disaggregation/nixl: _prepare_payload_xfer maps all PP stages to decode layers [0, n_src) under DCP relayout when kv_layer_ids is empty 💬1
- [#63390](https://github.com/sgl-project/sglang/issues/63390) [Bug] Missing record_stream() in IndexerKPool dual-stream paths causes stream-ordered use-after-free under cudaMallocAsync 💬1
- [#63379](https://github.com/sgl-project/sglang/issues/63379) [Doc] server_arguments.mdx: 13 rows list fewer option values than the CLI actually accepts 💬1
- [#63166](https://github.com/sgl-project/sglang/issues/63166) [Bug] `agree_on_copy_engine()` triggers Gloo collective mismatch / deadlock when `resolve_physical_device_index()` raises on one PP rank 💬1
- [#63165](https://github.com/sgl-project/sglang/issues/63165) [Bug] Paused PP + Attention-DP scheduler deadlocks in `_pp_finish_shutdown()` `dist.barrier` because `_pp_may_launch()` short-circuits before `shutdown_vote_pending()` 💬1
- [#63235](https://github.com/sgl-project/sglang/issues/63235) [Doc] The docs still tell users to pass --enable-dp-attention, which SGLang 1.0 removed 💬1
- [#63096](https://github.com/sgl-project/sglang/issues/63096) [Bug] Multi-turn server_traffic sends stream_options when the request overrides stream to false 💬1
- [#63106](https://github.com/sgl-project/sglang/issues/63106) [Bug] InternLM streaming emits a phantom nameless "{}" tool call after dropping an undefined tool 💬1
- [#63213](https://github.com/sgl-project/sglang/issues/63213) [CI] [NPU] The NPU nightly on main has failed every night since 2026-12-08 (22/22 runs); the GLM-5.3 32P PCP GPQA case is SIGKILLed on the prefill node 💬1
- [#63414](https://github.com/sgl-project/sglang/issues/63414) [Bug] diffusion: 8-GPU first-request VAE decode regresses 7.21x vs 4-GPU
- [#63391](https://github.com/sgl-project/sglang/issues/63391) [Bug] FP32LayerNorm._cached_fp32_param crashes on inference-mode tensors and returns stale weights after reload
- [#63374](https://github.com/sgl-project/sglang/issues/63374) [CI] test_topk_v2_plan_b200.py fails on main: ImportError _jit_cuda_version
- [#63342](https://github.com/sgl-project/sglang/issues/63342) [Bug] LPM load reporting ignores 128 freshly matched prefixes when the waiting queue reaches 129 requests
- [#63334](https://github.com/sgl-project/sglang/issues/63334) [Feature] Transfer DeepSeek V4.1 shared KV before the last prefill layer in Mooncake PD
- [#63295](https://github.com/sgl-project/sglang/issues/63295) [Bug] [Apple] Native MLX with LoRA enabled crashes the scheduler on the first base-model request
- [#63178](https://github.com/sgl-project/sglang/issues/63178) [RFC] [NPU] Support Tencent Hy4.1-flash on Ascend
- [#63163](https://github.com/sgl-project/sglang/issues/63163) [Perf] Coalesce in-flight HiCache storage reads for concurrent prefix misses
- [#63162](https://github.com/sgl-project/sglang/issues/63162) [Perf] Reduce CPU descriptor construction in disaggregated Mooncake KV transfers
- [#63156](https://github.com/sgl-project/sglang/issues/63156) [RFC] Unified & Pluggable Multimodal Embedding Cache Offload for Colocated and EPD Deployments
- [#63116](https://github.com/sgl-project/sglang/issues/63116) [Feature] paged-experts: run the disk tier on Arm hosts (GH200 / GB200)

#### 🔒 Closed Issues
- [#32774](https://github.com/sgl-project/sglang/issues/32774) [Roadmap] Integrate NCCL 2.30 Features into SGLang
- [#61988](https://github.com/sgl-project/sglang/issues/61988) [Bug] GLM-5.4 NVFP4, pipeline-parallel on GB300: decode output garbles past ~4K context with decode CUDA graphs (correct with --disable-decode-cuda-graph)
- [#47428](https://github.com/sgl-project/sglang/issues/47428) [Bug] S3 model URI overrides explicit remote_instance + modelexpress with runai_streamer
- [#47505](https://github.com/sgl-project/sglang/issues/47505) [Bug] rust-server: gather_server_endpoints runs on elastic-EP joiners over a WORLD group the serving ranks never enter
- [#53172](https://github.com/sgl-project/sglang/issues/53172) [Bug] Gemma 4 video preprocessing fails for Torch tensor frames
- [#56488](https://github.com/sgl-project/sglang/issues/56488) [Bug] Elastic EP scale-up on SM100: the joiner's FlashInfer autotune warmup forward dispatches through NIXL before the cohort is wired and deadlocks
- [#63374](https://github.com/sgl-project/sglang/issues/63374) [CI] test_topk_v2_plan_b200.py fails on main: ImportError _jit_cuda_version
- [#55023](https://github.com/sgl-project/sglang/issues/55023) [Bug] sgl-router rejects thinking.display="updates" from Claude Code with HTTP 400
- [#49789](https://github.com/sgl-project/sglang/issues/49789) [Bug] SM12x: block-fp8-as-MXFP8 gate (k%32) is looser than b12x dispatch (K%128); K%128!=0 layers regress silently
- [#61826](https://github.com/sgl-project/sglang/issues/61826) [Bug] TRITON_PTXAS_PATH in the v1.0.1 image makes Triton prefill up to 4.9x slower on A100
- [#55395](https://github.com/sgl-project/sglang/issues/55395) [Bug] ModelOpt MIXED_PRECISION configs without NVFP4 layers are routed to w4afp8 instead of modelopt_mixed
- [#54717](https://github.com/sgl-project/sglang/issues/54717) [Feature] Move blocking video preprocessing off the asyncio event loop for Qwen-VL, ERNIE 4.5 VL, and MiMo V2

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 141,352 · **Open issues:** 3,579 · **Last push:** <1h ago

On December 31, 2026, llama.cpp released several new versions, including b13845, which removed compiler warning suppression pragmas, and b13844, which introduced core support for Granite Docling V2. Notable merged features included fixes for the server's streaming content lifecycle in response to Anthropic requests and enhancements to speculative drafting for HY4 Flash in b13841. A significant new issue was raised regarding the /v1/messages endpoint dropping document blocks without error, affecting the model's document comprehension. Additionally, concerns surfaced about the server erasing context checkpoints, indicating potential reliability issues in ongoing sessions. Overall, the day encapsulated a mix of enhancements and emerging challenges for the ecosystem.

#### 🚀 New Releases
- [b13845](https://github.com/ggml-org/llama.cpp/releases/tag/b13845) b13845
- [b13844](https://github.com/ggml-org/llama.cpp/releases/tag/b13844) b13844
- [b13843](https://github.com/ggml-org/llama.cpp/releases/tag/b13843) b13843
- [b13842](https://github.com/ggml-org/llama.cpp/releases/tag/b13842) b13842
- [b13841](https://github.com/ggml-org/llama.cpp/releases/tag/b13841) b13841
- [b13840](https://github.com/ggml-org/llama.cpp/releases/tag/b13840) b13840
- [b13839](https://github.com/ggml-org/llama.cpp/releases/tag/b13839) b13839
- [b13838](https://github.com/ggml-org/llama.cpp/releases/tag/b13838) b13838
- [b13837](https://github.com/ggml-org/llama.cpp/releases/tag/b13837) b13837
- [b13836](https://github.com/ggml-org/llama.cpp/releases/tag/b13836) b13836

#### ✅ Merged PRs
- [#36010](https://github.com/ggml-org/llama.cpp/pull/36010) sycl: Fix alignment of bf16 in MAT_MUL m=1,k=1 oneDNN path
- [#35472](https://github.com/ggml-org/llama.cpp/pull/35472) sycl: replace deprecated barrier with group_barrier, & tidy warnings
- [#35830](https://github.com/ggml-org/llama.cpp/pull/35830) sycl: remove pragmas used to suppress compiler warnings
- [#36144](https://github.com/ggml-org/llama.cpp/pull/36144) sycl: fix SSM_CONV for non-contiguous inputs
- [#35256](https://github.com/ggml-org/llama.cpp/pull/35256) sycl: rank each top_k_rows pick in its own sub-group
- [#33607](https://github.com/ggml-org/llama.cpp/pull/33607) mtmd: add core support for Granite Docling V2 (part 1)
- [#35853](https://github.com/ggml-org/llama.cpp/pull/35853) server : fix Anthropic /v1/messages streaming content block lifecycle
- [#36248](https://github.com/ggml-org/llama.cpp/pull/36248) server : wake the yield worker only when a task is queued
- [#35929](https://github.com/ggml-org/llama.cpp/pull/35929) speculative : add native DFly2 drafting for HY4 Flash
- [#36333](https://github.com/ggml-org/llama.cpp/pull/36333) jinja : handle negative width in indent filter
- [#36324](https://github.com/ggml-org/llama.cpp/pull/36324) [FIX CI] tests : use the MUL_MAT error limit in test_mul_mat_vec_strided
- [#35597](https://github.com/ggml-org/llama.cpp/pull/35597) server : do not share the prompt between questions on non-causal decision models
- [#36267](https://github.com/ggml-org/llama.cpp/pull/36267) CUDA: do not read misaligned MUL_MAT views in pairs
- [#36126](https://github.com/ggml-org/llama.cpp/pull/36126) CUDA: add fusion debug API for test-fusion
- [#36190](https://github.com/ggml-org/llama.cpp/pull/36190) CUDA: vectorize DSV4_HC_POST with comb and affine DSV4_HC_PRE
- [#36189](https://github.com/ggml-org/llama.cpp/pull/36189) cuda : replace expert scan with counting sort in ggml_cuda_mul_mat_id
- [#36041](https://github.com/ggml-org/llama.cpp/pull/36041) vulkan: add missing ops for BF16 activations
- [#35351](https://github.com/ggml-org/llama.cpp/pull/35351) [SYCL][Refactor] Merge fp32 & fp16 code path in one built package
- [#36149](https://github.com/ggml-org/llama.cpp/pull/36149) common : fit a MoE cache on integrated GPUs when the model does not fit in RAM
- [#34823](https://github.com/ggml-org/llama.cpp/pull/34823) ggml-hrx : add MUL_MAT for F32, F16 and BF16 weights
- [#36169](https://github.com/ggml-org/llama.cpp/pull/36169) metal : update fa-vec tunings for M6 and M5 Ultra
- [#36171](https://github.com/ggml-org/llama.cpp/pull/36171) tests : retry the RPC server start in test-rpc-multi-server with another port
- [#36067](https://github.com/ggml-org/llama.cpp/pull/36067) vulkan: add tile reuse flash attention shader for Intel Xe2
- [#36220](https://github.com/ggml-org/llama.cpp/pull/36220) chat : add message delimiters to the LFM2/LFM2.5 parser
- [#36307](https://github.com/ggml-org/llama.cpp/pull/36307) quantize: apply --tensor-type overrides for non-quantized types
- [#36296](https://github.com/ggml-org/llama.cpp/pull/36296) vocab : treat </s> as EOG only when it is a control token
- [#36256](https://github.com/ggml-org/llama.cpp/pull/36256) vocab : apply NFC for EXAONE 4.5 and K-EXAONE
- [#36294](https://github.com/ggml-org/llama.cpp/pull/36294) convert : fix UnboundLocalError for --mistral-format with --mtp/--no-nextn
- [#36254](https://github.com/ggml-org/llama.cpp/pull/36254) ci : build the OpenCL backend without the Adreno kernels
- [#35196](https://github.com/ggml-org/llama.cpp/pull/35196) quantize : advance layer counters for manual tensor-type overrides
- [#35980](https://github.com/ggml-org/llama.cpp/pull/35980) vulkan : fix quantize_q8_1 for subgroup sizes below 8
- [#35433](https://github.com/ggml-org/llama.cpp/pull/35433) metal : fix tensor metallib build with GGML_METAL_MACOSX_VERSION_MIN
- [#35569](https://github.com/ggml-org/llama.cpp/pull/35569) sycl: include block_q4_0 in fg_reorder_layout
- [#36072](https://github.com/ggml-org/llama.cpp/pull/36072) HIP: classify gfx1011 as RDNA1
- [#35836](https://github.com/ggml-org/llama.cpp/pull/35836) vulkan : use 2 rows for multi-column K-quant MMVQ on Intel Xe2 Mesa
- [#36224](https://github.com/ggml-org/llama.cpp/pull/36224) requirements : require protobuf 7.36.1 for sentencepiece 0.2.3
- [#33537](https://github.com/ggml-org/llama.cpp/pull/33537) dflash : slice output rows in draft graphs to fix reserve buffer bloat
- [#36201](https://github.com/ggml-org/llama.cpp/pull/36201) opencl : fix f16 MUL_MAT with a single column on Intel GPUs
- [#36281](https://github.com/ggml-org/llama.cpp/pull/36281) openvino: fixes, perf improvements, speculative decoding fixes, CPU offload, NPU vision input

#### 🐛 New Issues
- [#36284](https://github.com/ggml-org/llama.cpp/issues/36284) Misc. bug: /v1/messages drops document blocks without an error, so the model makes up what a PDF says `bug-unconfirmed` 💬3
- [#36362](https://github.com/ggml-org/llama.cpp/issues/36362) Misc. bug: metal - ADDs are fused despite intermediate results being used as src1 later in the chain `bug-unconfirmed` 💬1
- [#36270](https://github.com/ggml-org/llama.cpp/issues/36270) Misc. bug: server-metal CI test_systemone_audio_then_text_no_realloc aborts with "unexpected graph reallocation" since #35273 💬1
- [#36365](https://github.com/ggml-org/llama.cpp/issues/36365) Misc. bug: llama-server: /infill can build a prompt that does not fit the context `bug-unconfirmed`
- [#36351](https://github.com/ggml-org/llama.cpp/issues/36351) Misc. bug: server erases all context checkpoints between the oldest one and the last checkpoint-min-step tokens
- [#36348](https://github.com/ggml-org/llama.cpp/issues/36348) Misc. bug: jinja sort ignores comma separated attributes `bug-unconfirmed`
- [#36347](https://github.com/ggml-org/llama.cpp/issues/36347) Misc. bug: Metal and WebGPU CI fail on master in new test-backend-ops cases (odd-offset MUL_MAT/MUL_MAT_ID, GATED_DELTA_NET offset_qkv, FLASH_ATTN_EXT large values)
- [#36343](https://github.com/ggml-org/llama.cpp/issues/36343) Eval bug: ggml-hexagon mixes up a weight and a compute tensor that are 4 GiB apart, NPU hangs `bug-unconfirmed`
- [#36342](https://github.com/ggml-org/llama.cpp/issues/36342) Misc. bug: MoE cache timing reveals which known reply is sent `bug-unconfirmed`
- [#36332](https://github.com/ggml-org/llama.cpp/issues/36332) jinja : negative width in indent filter throws std::length_error
- [#36330](https://github.com/ggml-org/llama.cpp/issues/36330) Misc. bug: Incorrect free VRAM causes spill into shared memory on AMD GPU on Windows `bug-unconfirmed`
- [#36328](https://github.com/ggml-org/llama.cpp/issues/36328) Eval bug: SIGSEGV/GP-fault in CPU backend under load — ggml_vec_dot_f16_f32 / flash_attn_ext_f16_one_chunk (occurs with --flash-attn on AND off) `bug-unconfirmed`
- [#36322](https://github.com/ggml-org/llama.cpp/issues/36322) Eval bug: Vulkan device lost (Windows WDDM TDR) during mtmd vision encoding on Intel Arc iGPU (Xe-LPG)
- [#36313](https://github.com/ggml-org/llama.cpp/issues/36313) Misc. bug: `bug-unconfirmed`
- [#36311](https://github.com/ggml-org/llama.cpp/issues/36311) ROCm (gfx1201): ~489 MiB peak VRAM regression in b13815 vs v1.2.0 (b13368) / b13414 during Qwen4-35B-A3B long prefill `bug-unconfirmed`
- [#36305](https://github.com/ggml-org/llama.cpp/issues/36305) Misc. bug: scripts/get-wikitext-2.sh prints usage even if successfully run `bug-unconfirmed`
- [#36298](https://github.com/ggml-org/llama.cpp/issues/36298) Documentation improvement: Mention scripts/get-wikitext-2.sh in examples/training/README.md `enhancement`
- [#36295](https://github.com/ggml-org/llama.cpp/issues/36295) Misc. bug: Server doesn't detect manually downloaded dspark draft model `bug-unconfirmed`
- [#36292](https://github.com/ggml-org/llama.cpp/issues/36292) Misc. bug: The f32 GELU on CPU is inaccurate due to the fp16 table `bug-unconfirmed`
- [#36279](https://github.com/ggml-org/llama.cpp/issues/36279) Feature Request: zero-shared-memory FP32-acc register-tiled GEMM for Qualcomm Adreno (Vulkan)
- [#36271](https://github.com/ggml-org/llama.cpp/issues/36271) CI : server-metal fails test_systemone_audio_then_text_no_realloc[lfm2-d1-omni] with an unexpected graph reallocation since #35273

#### 🔒 Closed Issues
- [#29473](https://github.com/ggml-org/llama.cpp/issues/29473) Eval bug: ggml-hexagon on Snapdragon 7 Gen 4 (SM7750, HTP v73) - HMX MUL_MAT returns inf for n>=5, FLASH_ATTN_EXT and GATED_DELTA_NET fail, garbled output
- [#33342](https://github.com/ggml-org/llama.cpp/issues/33342) Eval bug: OpenVINO: llama.cpp OpenVINO uses more VRAM than OVMS on similar model
- [#36008](https://github.com/ggml-org/llama.cpp/issues/36008) Misc. bug: [SYCL] bf16 m=1,k=1 oneDNN alignment
- [#34906](https://github.com/ggml-org/llama.cpp/issues/34906) Misc. bug: Queued requests in llama-server don’t get scheduled even when all slots are free.
- [#35289](https://github.com/ggml-org/llama.cpp/issues/35289) Misc. bug: router mode failing to unload model with load-on-startup
- [#36218](https://github.com/ggml-org/llama.cpp/issues/36218) Misc. bug: LFM2/LFM2.5 chats get no context checkpoint at user messages, so a new chat reprocesses the whole system prompt
- [#36270](https://github.com/ggml-org/llama.cpp/issues/36270) Misc. bug: server-metal CI test_systemone_audio_then_text_no_realloc aborts with "unexpected graph reallocation" since #35273
- [#34450](https://github.com/ggml-org/llama.cpp/issues/34450) Misc. bug: llama-quantize function '--tensor-type' skips calling 'llama_tensor_get_type_impl()'
- [#35909](https://github.com/ggml-org/llama.cpp/issues/35909) Misc. bug: /v1/messages stream uses the same content block index twice, clients lose text
- [#36332](https://github.com/ggml-org/llama.cpp/issues/36332) jinja : negative width in indent filter throws std::length_error
- [#35409](https://github.com/ggml-org/llama.cpp/issues/35409) Misc. bug: /v1/systemone aborts (GGML_ASSERT n_tokens_shared == 0) with an image and several questions on a non-causal decision model
- [#36266](https://github.com/ggml-org/llama.cpp/issues/36266) Misc. bug: Did my antivirus flag this by mistake?
- [#35427](https://github.com/ggml-org/llama.cpp/issues/35427) Compile bug: ggml build fails with GGML_METAL_MACOSX_VERSION_MIN and GGML_METAL_EMBED_LIBRARY=OFF on SDK 26+
- [#36200](https://github.com/ggml-org/llama.cpp/issues/36200) Eval bug: OpenCL f16 MUL_MAT gives wrong results on Intel GPUs (Gemma 3 with -fa off)

### Ollama (`ollama/ollama`)

**Stars:** 191,995 · **Open issues:** 5,294 · **Last push:** 1h ago

On December 31, 2026, Ollama saw no new releases or merged pull requests, indicating a routine maintenance day. However, several new issues have surfaced, with the most notable being issue #21117, which reports a regression in version 0.40.26 resulting in a CUDA out-of-memory error. Additionally, issue #21122 highlights a problem where a truncated tool call leads to an HTTP 500 error instead of the expected finish reason, prompting further investigation. Other new issues include requests for feature support, such as issue #21109 for `ignore_eos` to control token output, and documentation updates referenced in issue #21144. Overall, while the day lacked significant updates, the emerging issues suggest areas of improvement and user concerns in the Ollama ecosystem.

#### 🐛 New Issues
- [#21117](https://github.com/ollama/ollama/issues/21117) 0.40.26 regression CUDA OOM `bug` 💬3
- [#21122](https://github.com/ollama/ollama/issues/21122) Truncated tool call (max_tokens / num_predict) returns HTTP 500 "llama-server returned invalid tool call arguments" instead of finish_reason "length" 💬1
- [#21109](https://github.com/ollama/ollama/issues/21109) Support `ignore_eos` so benchmarks can request a fixed number of output tokens 💬1
- [#21144](https://github.com/ollama/ollama/issues/21144) docs: Modelfile reference lists stale num_ctx and seed defaults
- [#21108](https://github.com/ollama/ollama/issues/21108) 0.40.26: large-context model with a DFlash draft now spills to CPU (46/53 layers, about 5x slower) while the vision projector stays on the GPU

#### 🔒 Closed Issues
- [#162](https://github.com/ollama/ollama/issues/162) Don't automatically start on startup / have an option to disable this
- [#13394](https://github.com/ollama/ollama/issues/13394) allow configuring ollama's start behavior
- [#13790](https://github.com/ollama/ollama/issues/13790) ollama keeps starting at launch. no way to prevent it
- [#21071](https://github.com/ollama/ollama/issues/21071) gemma4: tool call fails when an unquoted string value starts with `f`, `t` or `n` (e.g. `for`, `function`, `new`)
- [#20378](https://github.com/ollama/ollama/issues/20378) macOS app hangs on launch: main thread blocked mounting an SMB login item (LSSharedFileListItemResolve → NetFSMountURLSync)

### LiteLLM (`BerriAI/litellm`)

**Stars:** 66,445 · **Open issues:** 6,537 · **Last push:** <1h ago

On December 31, 2026, there were no new releases for LiteLLM, but several significant pull requests were merged. Key fixes included enhancements to the proxy functionality, such as maintaining user_config off the response cache (#62475) and properly routing tool call results during legacy connections (#62760). Noteworthy features included the addition of native Evon v3.5 chat support (#62508) and support for live streaming in web searches (#62316). Among new issues, a regression bug (#62572) affecting the Messages-to-Chat bridge was raised, highlighting problems with prompt caching on OpenAI-compatible upstreams.

#### ✅ Merged PRs
- [#62763](https://github.com/BerriAI/litellm/pull/62763) fix(realtime): keep a blocked side request's refusal out of the live conversation
- [#62753](https://github.com/BerriAI/litellm/pull/62753) fix(proxy): reach agent, skills and Claude Code gateway routes on a split backend deployment
- [#62747](https://github.com/BerriAI/litellm/pull/62747) fix(caching): stop replaying Bedrock Responses answers that lost their web search to drop_params
- [#62469](https://github.com/BerriAI/litellm/pull/62469) feat(proxy,cli): backport zero-config local coding-agent mode to rc/1.117.0 (#59886)
- [#62760](https://github.com/BerriAI/litellm/pull/62760) fix(mcp): return in-flight tool call results on legacy /mcp/sse connections when the proxy gets an exit signal
- [#62745](https://github.com/BerriAI/litellm/pull/62745) fix(sap): fallback models use their own key when a call brings a SAP service key
- [#62757](https://github.com/BerriAI/litellm/pull/62757) fix(websearch_interception): repeat streamed web searches get the cached answer, not an internal tool call
- [#62758](https://github.com/BerriAI/litellm/pull/62758) fix(mcp): run tool calls again when a guardrail checks the arguments of tools it picks by name
- [#58036](https://github.com/BerriAI/litellm/pull/58036) fix(openai): map provider config token limits like call params
- [#62751](https://github.com/BerriAI/litellm/pull/62751) fix(proxy)!: keep U+0085, U+2028 and U+2029 in strings written to the database
- [#62444](https://github.com/BerriAI/litellm/pull/62444) fix(replicate): return image outputs that Replicate sends as data URIs
- [#57199](https://github.com/BerriAI/litellm/pull/57199) fix(proxy): stop reading a cut Responses stream when cancel_on_disconnect is a truthy non-bool
- [#62316](https://github.com/BerriAI/litellm/pull/62316) feat(websearch_interception): support live streaming on /v1/messages
- [#59038](https://github.com/BerriAI/litellm/pull/59038) fix(realtime): screen session.update and response.create instructions through pre_call guardrails
- [#62076](https://github.com/BerriAI/litellm/pull/62076) fix(sap): authenticate with the call's own service key instead of the host's
- [#62496](https://github.com/BerriAI/litellm/pull/62496) fix(proxy): probe interactions-only models through the Interactions API in health checks
- [#62475](https://github.com/BerriAI/litellm/pull/62475) fix(proxy)!: keep a request's user_config off the proxy's response cache and Redis
- [#61626](https://github.com/BerriAI/litellm/pull/61626) fix(proxy): keep a caller's rejected provider key on the queue route off deployment health
- [#62508](https://github.com/BerriAI/litellm/pull/62508) feat(gnani): add native Evon v3.5 chat support
- [#57067](https://github.com/BerriAI/litellm/pull/57067) fix(lint_config): ship the config linter in the wheel and the proxy image
- [#62567](https://github.com/BerriAI/litellm/pull/62567) fix(proxy): block /queue/chat/completions when DISABLE_LLM_API_ENDPOINTS is on, and skip its license error for false
- [#62723](https://github.com/BerriAI/litellm/pull/62723) fix(passthrough): bill an OpenAI Agents API turn's subagent tokens once
- [#62155](https://github.com/BerriAI/litellm/pull/62155) feat(logging): add litellm_version to the standard logging payload
- [#60747](https://github.com/BerriAI/litellm/pull/60747) feat(guardrails): restore placeholders from a generic guardrail's token_map in chat completions replies
- [#62565](https://github.com/BerriAI/litellm/pull/62565) feat(cost-map): add fal_ai Qwen Image 3.5 and Mundus Pro rows and price Fibo 2.0 Edit by resolution
- [#58687](https://github.com/BerriAI/litellm/pull/58687) fix(otel): honor OTEL_IGNORE_CONTEXT_PROPAGATION in OTel v2
- [#62413](https://github.com/BerriAI/litellm/pull/62413) feat(otel): add opt-in provider model as gen_ai.request.model on v2 LLM spans
- [#62418](https://github.com/BerriAI/litellm/pull/62418) fix(otel): keep the provider's error class on the v2 server span
- [#62210](https://github.com/BerriAI/litellm/pull/62210) fix(otel): name the root span of the first call to a lazily loaded route
- [#62733](https://github.com/BerriAI/litellm/pull/62733) fix(cli): type lite models add and update -p values like the docs show, and require -p model= on add
- [#62663](https://github.com/BerriAI/litellm/pull/62663) fix(proxy): keep built-in routes keyed when an auth: false pass-through names their path
- [#62726](https://github.com/BerriAI/litellm/pull/62726) test(router_rust): start the first output deadline of a sync chat stream only once its human is asked
- [#62489](https://github.com/BerriAI/litellm/pull/62489) fix(cli): keep the lite login refresh token when ~/.litellm refuses writes
- [#62724](https://github.com/BerriAI/litellm/pull/62724) feat(cost-map): add Fireworks Kimi K3.2 Flash US serverless row
- [#62725](https://github.com/BerriAI/litellm/pull/62725) test(sqs): wait for SQS to be offered a refused log again, not every log of the outage burst
- [#62694](https://github.com/BerriAI/litellm/pull/62694) fix(cost): bill Fireworks priority tier calls at the priority rates
- [#59237](https://github.com/BerriAI/litellm/pull/59237) fix(model_info): resolve openai/responses/ deployments to the plain model's context window and prices
- [#62673](https://github.com/BerriAI/litellm/pull/62673) fix(fine-tuning): read the custom-llm-provider header on every fine-tuning job route
- [#54509](https://github.com/BerriAI/litellm/pull/54509) fix(decisions): remove the 128-question cap on /v1/decisions and the decision_model guardrail
- [#61575](https://github.com/BerriAI/litellm/pull/61575) fix(bedrock): shape batch records for the model behind an application inference profile ARN
- [#62690](https://github.com/BerriAI/litellm/pull/62690) fix(ci): regenerate lazy OpenAPI snapshot after #62632
- [#62707](https://github.com/BerriAI/litellm/pull/62707) perf(spend-logs): index error rows so the Logs page error filters stop scanning every row
- [#62377](https://github.com/BerriAI/litellm/pull/62377) feat(db): add a column for the roles an API key holds
- [#62681](https://github.com/BerriAI/litellm/pull/62681) fix(packaging): backport #62579 and #62504 to rc/1.117.0
- [#62657](https://github.com/BerriAI/litellm/pull/62657) test(packaging): check the pip-installed Admin UI with a real dashboard build
- [#62669](https://github.com/BerriAI/litellm/pull/62669) fix(router): stop a sync stream within a second of Ctrl+C while it waits for its first output
- [#62693](https://github.com/BerriAI/litellm/pull/62693) fix(guardrails)!: make Presidio scan only what its own guardrail config sets
- [#61646](https://github.com/BerriAI/litellm/pull/61646) fix(google_genai): read snake_case tool declarations so non-Gemini models get the tool's parameters
- [#62492](https://github.com/BerriAI/litellm/pull/62492) feat(cost-map): add Fireworks Ultramarine 1.5 Flash, Kimi K3.2 Flash, and Nemotron 3.5 Super VL serverless rows
- [#62077](https://github.com/BerriAI/litellm/pull/62077) fix(vertex_ai): use a vertex_credentials mapping on the legacy Vertex route and its private endpoints
- [#62579](https://github.com/BerriAI/litellm/pull/62579) feat(packaging): embed release versions in SDK wheels and Rust binaries
- [#62611](https://github.com/BerriAI/litellm/pull/62611) fix(rag): run the managed file access check on /v1/rag/query messages
- [#61614](https://github.com/BerriAI/litellm/pull/61614) fix(proxy): answer 400 for a Host header Starlette cannot parse instead of 500 on every route
- [#62495](https://github.com/BerriAI/litellm/pull/62495) test(bedrock): time the long-version bad-key refusal against an equally long unversioned model
- [#62625](https://github.com/BerriAI/litellm/pull/62625) fix(cost): price Bedrock Messages calls by the inference profile set in model_id
- [#62683](https://github.com/BerriAI/litellm/pull/62683) fix(cohere): send mixed image and text embedding lists as v4 inputs
- [#62632](https://github.com/BerriAI/litellm/pull/62632) perf(proxy): let the Usage page cap the tags it reads from the tag endpoints
- [#62679](https://github.com/BerriAI/litellm/pull/62679) test(spend): hold the scripted background response queued until the tag exists
- [#62504](https://github.com/BerriAI/litellm/pull/62504) fix(packaging): verify SDK and runtime versions after target upgrades and metadata removal
- [#62665](https://github.com/BerriAI/litellm/pull/62665) feat(model-catalog): read the host-rendered tool framing and host tool template cost map fields
- [#62676](https://github.com/BerriAI/litellm/pull/62676) test(routing): parse only the MGET lines of the Redis MONITOR capture
- [#55255](https://github.com/BerriAI/litellm/pull/55255) fix(cohere): return Cohere v2 thinking and reasoning tokens, and count billed usage
- [#62487](https://github.com/BerriAI/litellm/pull/62487) test(gigachat): give trailing-slash and PDF bridge deployments their own access token
- [#62615](https://github.com/BerriAI/litellm/pull/62615) fix(azure_ai): return non-streamed agent answers that cite a file instead of a 500
- [#62666](https://github.com/BerriAI/litellm/pull/62666) fix(sdk): send litellm_agent/ models to the provider behind the prefix on completion, acompletion, and model_list
- [#62648](https://github.com/BerriAI/litellm/pull/62648) fix(batches): drop client-sent callback vars from LiteLLM-executed batch rows
- [#62408](https://github.com/BerriAI/litellm/pull/62408) feat(mcp): check forwarded tokens against a server's own accepted issuers
- [#58987](https://github.com/BerriAI/litellm/pull/58987) test(mcp): verify member consent and scoped tool calls through Connect
- [#62622](https://github.com/BerriAI/litellm/pull/62622) fix(streaming): rebuild every tool call when a stream sends parallel calls on one index
- [#62652](https://github.com/BerriAI/litellm/pull/62652) fix(bedrock): replay GPT, Ergo, and Grok models' own signed reasoning on Converse
- [#62618](https://github.com/BerriAI/litellm/pull/62618) fix(messages): price Claude Platform /v1/messages calls without a Bedrock region
- [#62645](https://github.com/BerriAI/litellm/pull/62645) fix(count_tokens): count the per-turn tokens Perplexity grok-4.3 and Azure grok-4-1-fast-non-reasoning bill
- [#62617](https://github.com/BerriAI/litellm/pull/62617) fix(websearch_interception): search for streamed and drop_params web_search_options on chat completions
- [#62623](https://github.com/BerriAI/litellm/pull/62623) fix(fallbacks): use fallbacks when a streamed Gemini request is refused
- [#62196](https://github.com/BerriAI/litellm/pull/62196) test(translation): cover every chat completions param on Vertex Gemini with drop_params on and off
- [#62620](https://github.com/BerriAI/litellm/pull/62620) fix(helm): keep the metrics Service and migrations Job names within 63 characters
- [#62605](https://github.com/BerriAI/litellm/pull/62605) fix(image_generation): guard every prompt shape the image endpoints send to the provider
- [#62534](https://github.com/BerriAI/litellm/pull/62534) fix(cost): stop a suffixed-only tier price from billing prompt tokens at $0
- [#62628](https://github.com/BerriAI/litellm/pull/62628) fix(router)!: apply a fallback entry's credentials only outside a team's own model

#### 🐛 New Issues
- [#62572](https://github.com/BerriAI/litellm/issues/62572) [Bug]: Messages-to-Chat bridge always strips Claude Code's x-anthropic-billing-header block, breaking prompt caching on OpenAI-compatible upstreams (regression in 1.108.x) `llm translation` `claude code` `regression` `domain:llm-translation` 💬3
- [#62581](https://github.com/BerriAI/litellm/issues/62581) [Bug]: Streamed Gemini calls never use `fallbacks` in the SDK `llm translation` `domain:routing` `provider:gemini` `priority:p2` 💬3
- [#62539](https://github.com/BerriAI/litellm/issues/62539) [Bug]: Messages-to-Chat bridge sends strict: true for schemas OpenAI rejects and ignores strict: false `bug` `llm translation` `domain:llm-translation` `priority:p2` 💬2
- [#62568](https://github.com/BerriAI/litellm/issues/62568) [Bug]: Claude subscription OAuth requests via a wildcard model (anthropic/*) are not exempt from budget reservation, causing phantom BudgetExceededError `bug` `llm translation` `claude code` `priority:p2` 💬2
- [#62600](https://github.com/BerriAI/litellm/issues/62600) [Bug]: latency-based-routing lets requests queue on one deployment while another is idle, because requests in flight are not counted `bug` `domain:routing` `priority:p2` `lift:medium` 💬1
- [#62656](https://github.com/BerriAI/litellm/issues/62656) [Bug]: Responses bridge drops the function call when the model emits a message before it (azure/responses, openai/responses) `llm translation` `domain:llm-translation` `priority:p2` `lift:small` 💬1
- [#62590](https://github.com/BerriAI/litellm/issues/62590) [Feature]: Idempotent named shadow eval API (PUT/GET) and optional config.yaml declaration `llm translation` `domain:routing` `priority:p3` `lift:large` 💬1
- [#62583](https://github.com/BerriAI/litellm/issues/62583) [Feature]: Ollama-compatible inbound API (/api/generate, /api/chat) on proxy `llm translation` `domain:llm-translation` `priority:p3` `lift:large` 💬1
- [#62526](https://github.com/BerriAI/litellm/issues/62526) [Feature]: Set `allow_elicitation` on MCP servers created through the API or the UI `claude code` `priority:p3` `lift:large` `domain:mcp-gateway` 💬1
- [#62500](https://github.com/BerriAI/litellm/issues/62500) [Bug]: Vertex AI Gemini on Proxy 1.92.0 emits a finished choice again in the final include_usage chunk `llm translation` 💬1
- [#62697](https://github.com/BerriAI/litellm/issues/62697) [Bug]: Unknown model name returns 400 instead of OpenAI's 404 model_not_found `llm translation` `domain:llm-translation` `priority:p2` `lift:small`
- [#62712](https://github.com/BerriAI/litellm/issues/62712) [Bug]: 1.108 LTS leaks max_parallel_requests slots when SSE keepalive pings are on - backport request for #48452 and #48628 `llm translation` `priority:p2` `lift:small` `domain:spend-budgets`
- [#62659](https://github.com/BerriAI/litellm/issues/62659) [Bug]: `timeout` is ignored on moderation requests `llm translation` `priority:p2` `lift:small` `domain:non-chat-apis`

#### 🔒 Closed Issues
- [#48145](https://github.com/BerriAI/litellm/issues/48145) [Bug]: JSON-defined openai-like providers lose tools by default if model is not in catalog
- [#37031](https://github.com/BerriAI/litellm/issues/37031) [Bug]: MCP auto-execute (require_approval "never") hijacks client-side tool_use from agentic clients like Claude Code, breaking all non-MCP tools with "Error executing tool"
- [#33967](https://github.com/BerriAI/litellm/issues/33967) [Bug]: custom_openai handler does not forward prompt_tokens_details to client response
- [#42215](https://github.com/BerriAI/litellm/issues/42215) [Bug]: model_info.max_output_tokens leaks between aliases sharing one backend model string — modify_params clamps every alias to the last-registered value
- [#41385](https://github.com/BerriAI/litellm/issues/41385) [Bug]: /v1/responses fallback to OpenAI-compatible deployment that only supports chat completions fails with masked AuthenticationError
- [#32188](https://github.com/BerriAI/litellm/issues/32188) [Bug]: `use_chat_completions_url_for_anthropic_messages` forwards non-spec `thinking_blocks` field to chat/completions upstreams — 400 on strict providers, breaks Claude Code multi-turn
- [#35653](https://github.com/BerriAI/litellm/issues/35653) [Bug]: metric litellm_deployment_state being output with different labels in different paths
- [#62581](https://github.com/BerriAI/litellm/issues/62581) [Bug]: Streamed Gemini calls never use `fallbacks` in the SDK
- [#54411](https://github.com/BerriAI/litellm/issues/54411) [Bug]: MCP tool search results in 500 internal server error (bug or PEBCAK?)
- [#50923](https://github.com/BerriAI/litellm/issues/50923) [Bug]: Bedrock Converse 400 "Cache point cannot be inserted after the preceding content block" when a cache point follows a non-PDF document block
- [#62363](https://github.com/BerriAI/litellm/issues/62363) [Bug]: stream_chunk_builder leaks previous arguments, custom input, and provider_specific_fields when a tool call index is reused
- [#61225](https://github.com/BerriAI/litellm/issues/61225) [Bug]: websearch_interception on Bedrock chat completions does not handle web_search_options or a hosted web_search tool_choice
- [#56865](https://github.com/BerriAI/litellm/issues/56865) [Bug]: OpenAI-compatible streaming emits tool-call deltas after an early finish_reason chunk
- [#57133](https://github.com/BerriAI/litellm/issues/57133) [Bug]: Streamed error bodies reach exception mapping as bytes, so a Gemini 503 wrapping a 429 is reported as 503
- [#43014](https://github.com/BerriAI/litellm/issues/43014) [Bug]: Gemini errors on streaming /v1/chat/completions bypass exception mapping (raw bytes message, no ContextWindowExceededError)
- [#62375](https://github.com/BerriAI/litellm/issues/62375) [Bug]: Helm renders metrics Service names longer than 63 characters
- [#55504](https://github.com/BerriAI/litellm/issues/55504) UI: user detail page returns 404 for user_id containing a space
- [#61471](https://github.com/BerriAI/litellm/issues/61471) [Bug]: Fireworks AI returns <think> tags in content and leaves reasoning_content empty
- [#61222](https://github.com/BerriAI/litellm/issues/61222) [Bug]: Gemini Live drops response.done when turnComplete arrives with audio, and loses usage sent on an audio frame
- [#55988](https://github.com/BerriAI/litellm/issues/55988) [Feature]: Add native Gnani AI Evon v3.5 LLM support
- [#62500](https://github.com/BerriAI/litellm/issues/62500) [Bug]: Vertex AI Gemini on Proxy 1.92.0 emits a finished choice again in the final include_usage chunk
- [#48722](https://github.com/BerriAI/litellm/issues/48722) [Bug]: get_model_info and cost_per_token do not resolve the documented openai/responses/<model> syntax
- [#62309](https://github.com/BerriAI/litellm/issues/62309) [Feature]: Support live streaming for websearch_interception on /v1/messages

### Unsloth (`unslothai/unsloth`)

**Stars:** 86,051 · **Open issues:** 1,151 · **Last push:** <1h ago

On December 31, 2026, Unsloth released version v0.1.944-beta, introducing the Unsloth Creative Studio, a comprehensive interface for generating and editing images, videos, and audio. Key merged features included improved compatibility for MoE training on Linux with Radeon RX 7000 and Ryzen AI cards, which now functions without crashing, and enhancements to backend testing and performance across various models. Notable bug fixes addressed issues with preference resets and the performance of large mixture-of-experts models. However, users reported a significant speed regression following the December 30, 2025 update, highlighting ongoing challenges in system performance.

#### 🚀 New Releases
- [v0.1.944-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.944-beta) Meet Unsloth Creative Studio
- [Windows-signed-files](https://github.com/unslothai/unsloth/releases/tag/Windows-signed-files) Windows: signed library files

#### ✅ Merged PRs
- [#28856](https://github.com/unslothai/unsloth/pull/28856) Studio chat: Create image offers your own LoRA when the model was downloaded with the suggested build
- [#28873](https://github.com/unslothai/unsloth/pull/28873) Radeon RX 7000 and Ryzen AI cards on Linux: MoE training with LoRA no longer crashes with an illegal memory access
- [#28904](https://github.com/unslothai/unsloth/pull/28904) Backend tests: the replanning tests no longer fail on a slow machine
- [#28884](https://github.com/unslothai/unsloth/pull/28884) Resumed runs go on with the rows they had not seen yet, in two more cases
- [#28631](https://github.com/unslothai/unsloth/pull/28631) Fix preference reset after restoring a backup when the settings request fails
- [#28701](https://github.com/unslothai/unsloth/pull/28701) Studio Images: stop saying "Switching models" while a first model downloads
- [#28886](https://github.com/unslothai/unsloth/pull/28886) Running the LoRA cell twice also works for gpt-oss and other MoE models with split experts
- [#28773](https://github.com/unslothai/unsloth/pull/28773) The unsloth chat template and six Ollama templates ask for answers as they were trained
- [#28898](https://github.com/unslothai/unsloth/pull/28898) Studio: embedding training starts from the page with anchor and positive columns, and with models such as bge-small
- [#28860](https://github.com/unslothai/unsloth/pull/28860) Studio: FLUX.2 klein 9B never downloads the 4B file
- [#28869](https://github.com/unslothai/unsloth/pull/28869) Studio: the first start of LTX-2.5 needs about 2.5 GB less RAM while the first prompt is read
- [#28858](https://github.com/unslothai/unsloth/pull/28858) INT8 with tensor parallel: small LoRA updates are no longer rounded away, 5% faster
- [#28872](https://github.com/unslothai/unsloth/pull/28872) Backend tests: a finished call no longer books its tokens in the next test
- [#28882](https://github.com/unslothai/unsloth/pull/28882) Tests: long pipeline and tensor parallel files run in parts that finish, load_in_fp8 layouts test on every CPU
- [#26167](https://github.com/unslothai/unsloth/pull/26167) Uninstall: correct the closing notes about API keys and kept app data
- [#28897](https://github.com/unslothai/unsloth/pull/28897) Linux install on AMD: PyTorch for ROCm 7 is no longer downloaded twice
- [#28887](https://github.com/unslothai/unsloth/pull/28887) NemoChonk-Nano-95B reads long prompts about 1.5x as fast on 24 GB RTX 30 cards
- [#28874](https://github.com/unslothai/unsloth/pull/28874) FP8 checkpoints: small LoRA updates are no longer rounded away
- [#28875](https://github.com/unslothai/unsloth/pull/28875) Mixture-of-experts models: context parallel runs together with several replicas or expert parallel
- [#28883](https://github.com/unslothai/unsloth/pull/28883) Studio Hub: Download on the page of a model's makers opens the window with the builds for this PC
- [#28892](https://github.com/unslothai/unsloth/pull/28892) Fix test on main: the same get_peft_model call twice is accepted
- [#28855](https://github.com/unslothai/unsloth/pull/28855) Backend CI: the slowest test files need a third less time, with the same tests
- [#28741](https://github.com/unslothai/unsloth/pull/28741) Studio update: a working PyTorch is no longer swapped for the one that the newest xformers asks for
- [#28857](https://github.com/unslothai/unsloth/pull/28857) GRPO on two cards: adaptive entropy resumes correctly, and each answer is logged once
- [#28868](https://github.com/unslothai/unsloth/pull/28868) Windows: large mixture-of-experts models that do not fit on the card write 8 to 9 times faster
- [#28871](https://github.com/unslothai/unsloth/pull/28871) Studio: a switch for the audio layers when a LoRA trains on audio
- [#28861](https://github.com/unslothai/unsloth/pull/28861) gpt-oss stored in 4-bit also loads without load_in_4bit = True
- [#28870](https://github.com/unslothai/unsloth/pull/28870) LoRA on MoE experts: small updates are no longer rounded away on Radeon and with several LoRAs in one run
- [#28880](https://github.com/unslothai/unsloth/pull/28880) Linux install on AMD and Intel: PyPI's triton is no longer downloaded and then replaced
- [#28842](https://github.com/unslothai/unsloth/pull/28842) Studio: LTX-2.5 reads a new prompt on the graphics card on PCs with 16 GB of RAM
- [#28881](https://github.com/unslothai/unsloth/pull/28881) Studio: a decimal number that a model writes as text no longer ends the chat with an error
- [#28866](https://github.com/unslothai/unsloth/pull/28866) Studio chat: a model on the disk loads without long waits when Hugging Face refuses, is slow or does not answer
- [#28879](https://github.com/unslothai/unsloth/pull/28879) Distillation: train with a teacher that is spread over two GPUs
- [#28854](https://github.com/unslothai/unsloth/pull/28854) Pipeline parallel on the CPU: Gemma 4 on Transformers 5.5 trains with the right loss, and Gemma 3, Qwen3-VL and Qwen3.5 MoE train on older versions
- [#28688](https://github.com/unslothai/unsloth/pull/28688) Offloaded FP8 / NVFP4 / INT4 layers no longer fill the RAM when unpacked to 16 bit
- [#28758](https://github.com/unslothai/unsloth/pull/28758) Several GPUs: a large LoRA on experts with offload_layers = "auto" no longer runs out of memory
- [#28834](https://github.com/unslothai/unsloth/pull/28834) Studio: a Wan 2.2 GGUF loads on a 16 GB PC with a GTX 10 / 16, RTX 20 or T4 card
- [#28867](https://github.com/unslothai/unsloth/pull/28867) Studio: embedding training uses the Warmup Steps you set, and a run started as QLoRA can be resumed
- [#28044](https://github.com/unslothai/unsloth/pull/28044) Transformers below 5.18: a cached model asks the Hub once instead of 15 times
- [#28877](https://github.com/unslothai/unsloth/pull/28877) Fix Engram table test on main: the load marker gets a real load request
- [#28694](https://github.com/unslothai/unsloth/pull/28694) Installers: a fresh install no longer downloads the newest dependencies that setup then replaces
- [#28862](https://github.com/unslothai/unsloth/pull/28862) Studio: one Qwen4 chat on a nearly free 16 GB card gets the context that two chats share
- [#28780](https://github.com/unslothai/unsloth/pull/28780) Studio: a picture or video load whose download fails keeps the loaded model
- [#28781](https://github.com/unslothai/unsloth/pull/28781) Studio Images: a GGUF model with Precision INT8 or FP8 loads or is refused before the download
- [#28859](https://github.com/unslothai/unsloth/pull/28859) Studio: Qwen4 reads 32K prompts 6 to 10% faster on RX 9000 cards with 8-bit K/V
- [#28863](https://github.com/unslothai/unsloth/pull/28863) Studio on Windows: a model that starts beside another program keeps about 250 MiB more of its expert cache on smaller NVIDIA cards
- [#28849](https://github.com/unslothai/unsloth/pull/28849) Studio tests: the engram load tests pass without another test before them
- [#28771](https://github.com/unslothai/unsloth/pull/28771) Studio Images: SDXL downloads 6.9 instead of 13.9 GB on cards with bf16
- [#28813](https://github.com/unslothai/unsloth/pull/28813) Studio: Qwen4 reads prompts 1.23x to 1.45x as fast on a 12 GB NVIDIA card in a PC with 32 GB of RAM
- [#28752](https://github.com/unslothai/unsloth/pull/28752) FastModel.get_peft_model accepts the same call twice
- [#28847](https://github.com/unslothai/unsloth/pull/28847) Studio: image LoRA trains only the layers whose switches are on
- [#28728](https://github.com/unslothai/unsloth/pull/28728) Tensor parallel without a GPU: the router loss of MoE models is no longer halved
- [#28841](https://github.com/unslothai/unsloth/pull/28841) Frontend CI: the build job takes about 3 minutes less and the Windows job about 5, with the same checks
- [#28845](https://github.com/unslothai/unsloth/pull/28845) Studio: check a model file the chat downloaded itself on Windows against the Hub's checksum
- [#28775](https://github.com/unslothai/unsloth/pull/28775) Studio on Linux: long Qwen4 prompts no longer fill a 16 GB graphics card to the last 129 MiB
- [#28740](https://github.com/unslothai/unsloth/pull/28740) CPU loads stop for a LoRA that fits nothing and for MLX checkpoints, as GPU loads do
- [#28838](https://github.com/unslothai/unsloth/pull/28838) Studio: DPO and KTO runs show their tokens and the right number of steps
- [#28767](https://github.com/unslothai/unsloth/pull/28767) Studio: Qwen4 with a chosen 8-bit K/V cache reads long prompts up to 1.3x as fast on 12 GB RTX 30 cards
- [#28846](https://github.com/unslothai/unsloth/pull/28846) Backend CI: list the citation marker file a test reads, and catch such gaps before a merge
- [#28831](https://github.com/unslothai/unsloth/pull/28831) Studio: GRPO prompts show the text of a `paragraph` column
- [#28843](https://github.com/unslothai/unsloth/pull/28843) Studio: Muse Glimmer 1.5 30B writes up to 1.4x as fast on 24 GB RTX 40 cards
- [#28779](https://github.com/unslothai/unsloth/pull/28779) Vision models merged on Transformers 4 load with their lm_head in every Transformers 5
- [#28837](https://github.com/unslothai/unsloth/pull/28837) Studio: a model starts again with --mlock, --mmap, --no-mmap or --direct-io in the extra arguments
- [#28737](https://github.com/unslothai/unsloth/pull/28737) Qwen3.5 in 4-bit, loaded in float32: training is 3.8 times faster
- [#28760](https://github.com/unslothai/unsloth/pull/28760) Studio: picking 8-bit K/V with Vulkan no longer shrinks the context
- [#28762](https://github.com/unslothai/unsloth/pull/28762) Studio: "Fast FP8" stands only where FP8 or INT8 files are downloaded, and a GTX 10 is offered the GGUF first
- [#28689](https://github.com/unslothai/unsloth/pull/28689) Studio: a vision run decodes its pictures on several threads before training
- [#28784](https://github.com/unslothai/unsloth/pull/28784) Studio: Qwen4 on an RTX 3090 reads prompts 9% to 10% faster, and one chat gets a longer context
- [#28746](https://github.com/unslothai/unsloth/pull/28746) Studio: an edit keeps the model that was picked, and a downloaded Qwen model stays in the list
- [#28726](https://github.com/unslothai/unsloth/pull/28726) Tensor parallel and 4-bit models loaded in float32 keep small LoRA updates
- [#28778](https://github.com/unslothai/unsloth/pull/28778) Free up space no longer offers files that a model in your own folders needs
- [#28742](https://github.com/unslothai/unsloth/pull/28742) MoE models answer for several LoRAs in one generate call
- [#28835](https://github.com/unslothai/unsloth/pull/28835) Tests: a saved torchao layer is only skipped where an old torchao cannot load it again
- [#28783](https://github.com/unslothai/unsloth/pull/28783) Studio: files of a picture or video model are downloaded before another model is unloaded for it
- [#28665](https://github.com/unslothai/unsloth/pull/28665) Studio: GRPO, DPO, ORPO and KTO start from the Train page on a computer with several GPUs
- [#28776](https://github.com/unslothai/unsloth/pull/28776) Studio without PyTorch: each picture of a batch appears as soon as it is done, and Stop keeps the finished ones
- [#28735](https://github.com/unslothai/unsloth/pull/28735) Studio tests: green in one process, on Transformers 5.5.4 and on Windows
- [#28787](https://github.com/unslothai/unsloth/pull/28787) Studio: "Keep model in GPU memory" no longer costs speed on NVIDIA cards when a model does not fit
- [#28769](https://github.com/unslothai/unsloth/pull/28769) Studio: Qwen4 prompts read another 1.07x as fast on Macs with an M5
- [#28738](https://github.com/unslothai/unsloth/pull/28738) Studio on Windows: Auto uses less of the card when RAM plus page file cannot back it
- [#28836](https://github.com/unslothai/unsloth/pull/28836) Studio: four install hints work with an Unsloth folder of its own, and a /content folder alone is not Colab
- [#28786](https://github.com/unslothai/unsloth/pull/28786) Studio: a resumed run in History shows its own steps per second, and a reconnected Live page the right evaluation losses
- [#28747](https://github.com/unslothai/unsloth/pull/28747) import unsloth and the first SFTTrainer start several seconds faster
- [#28766](https://github.com/unslothai/unsloth/pull/28766) Studio: archiving or deleting thousands of chats at once stops every reply that still runs
- [#28695](https://github.com/unslothai/unsloth/pull/28695) NVIDIA, Intel and AWQ checkpoints of Qwen4 and Qwen3.8-Flash-Next load instead of stopping
- [#28720](https://github.com/unslothai/unsloth/pull/28720) torchao INT8 models with quantized activations: LoRA learns in every layer
- [#28725](https://github.com/unslothai/unsloth/pull/28725) Distillation: a resumed run keeps its prompt order
- [#28732](https://github.com/unslothai/unsloth/pull/28732) Studio: training an embedding model with "all-linear" target modules starts again
- [#28770](https://github.com/unslothai/unsloth/pull/28770) torchao INT8 dynamic models of torchao 0.15 to 0.17 answer right in float16 (T4, GTX 16, RTX 20)
- [#28764](https://github.com/unslothai/unsloth/pull/28764) FSDP2: Qwen3.5 and other hybrid models train without padding after a sharded load
- [#28749](https://github.com/unslothai/unsloth/pull/28749) Studio GRPO: the numeric reward compares infinite answers by their sign
- [#28785](https://github.com/unslothai/unsloth/pull/28785) Studio Images: Generate waits for every picture put into the settings panel
- [#28802](https://github.com/unslothai/unsloth/pull/28802) Studio tests: the export check knows the step that rewrites source marks
- [#28777](https://github.com/unslothai/unsloth/pull/28777) Studio tests: the image download queue check follows the new download window
- [#28708](https://github.com/unslothai/unsloth/pull/28708) Studio Images: a setting that needs files you do not have asks first and keeps the loaded model
- [#28408](https://github.com/unslothai/unsloth/pull/28408) Studio: use explicit markers for file citations
- [#28768](https://github.com/unslothai/unsloth/pull/28768) Studio tests: the model picker check no longer depends on line breaks in the source
- [#28706](https://github.com/unslothai/unsloth/pull/28706) Fine-tuning on GTX 10 cards takes half the time, with attention in float32
- [#28761](https://github.com/unslothai/unsloth/pull/28761) Studio: the command of the Triton hint works on the newest AMD cards and with an Unsloth folder of its own
- [#28757](https://github.com/unslothai/unsloth/pull/28757) Tied vision models saved by Transformers 4 keep their lm_head on Transformers 5.0 to 5.15
- [#28765](https://github.com/unslothai/unsloth/pull/28765) Studio tests: the check of the runtime fields knows vision_needs_gpu
- [#28755](https://github.com/unslothai/unsloth/pull/28755) FP8 and INT8 layers saved with torch.save can be loaded again, and two repairs of tests that are red on main
- [#28257](https://github.com/unslothai/unsloth/pull/28257) Studio: don't cite a source whose matching sentence has a different number
- [#28754](https://github.com/unslothai/unsloth/pull/28754) Studio: Qwen4 reads prompts 1.33x to 1.41x as fast on Macs with an M5
- [#28743](https://github.com/unslothai/unsloth/pull/28743) Tests: the SFT router loss test passes again after #28692, and the idle host copy test no longer depends on a timer
- [#28691](https://github.com/unslothai/unsloth/pull/28691) Studio: chat with a safetensors model works on a computer without a GPU, as training and export do
- [#28651](https://github.com/unslothai/unsloth/pull/28651) Olmo 3 gets the right RoPE and Granite 4 without Mamba layers runs on Transformers 5.0 to 5.14
- [#28693](https://github.com/unslothai/unsloth/pull/28693) Studio: the first load of a model no longer waits until its whole file is checked
- [#28748](https://github.com/unslothai/unsloth/pull/28748) Studio: a larger graphics card is no longer offered a smaller picture or video GGUF
- [#28705](https://github.com/unslothai/unsloth/pull/28705) INT4 / INT8 checkpoints and torchao models: small LoRA updates are no longer rounded away
- [#28753](https://github.com/unslothai/unsloth/pull/28753) Studio: the frontend builds again after two changes to the model page met
- [#28750](https://github.com/unslothai/unsloth/pull/28750) Studio tests: the damaged download test really damages the file
- [#28721](https://github.com/unslothai/unsloth/pull/28721) Backend CI: a pull request also runs the tests of a constant that is imported under another name
- [#28724](https://github.com/unslothai/unsloth/pull/28724) Studio: on Windows, a write to a quoted full path in your project folder no longer asks
- [#28711](https://github.com/unslothai/unsloth/pull/28711) Studio: "Keep model in GPU memory" no longer makes the expert cache read a locked model from disk
- [#28553](https://github.com/unslothai/unsloth/pull/28553) Studio: the download window, the Hub and the model lists offer the builds that fit this PC, best first
- [#28716](https://github.com/unslothai/unsloth/pull/28716) Studio: pictures and videos load from disk without waiting when Hugging Face refuses or is slow
- [#28683](https://github.com/unslothai/unsloth/pull/28683) Studio: deleting, moving or archiving thousands of files or chats reaches every one
- [#28712](https://github.com/unslothai/unsloth/pull/28712) Studio: the question before a training run or export is deleted names your own files in that folder
- [#28729](https://github.com/unslothai/unsloth/pull/28729) Studio: compiled INT8 models take 16 rows or fewer too, as Unsloth's do since #28679
- [#28699](https://github.com/unslothai/unsloth/pull/28699) Studio: the lists of downloaded models no longer slow each other down when a page asks for all of them
- [#28736](https://github.com/unslothai/unsloth/pull/28736) CI: a pytest that a test starts runs all of its tests, not one part
- [#28690](https://github.com/unslothai/unsloth/pull/28690) Studio: pictures and videos without the Triton package
- [#28670](https://github.com/unslothai/unsloth/pull/28670) Studio: Qwen3.5-2B writes about 1.3x as fast on AMD with ROCm, the 0.8B on Strix Halo too (their own MTP head stays on)
- [#28676](https://github.com/unslothai/unsloth/pull/28676) Studio: a GTX 10 picked beside a newer NVIDIA card draws with the Vulkan build
- [#28687](https://github.com/unslothai/unsloth/pull/28687) Studio: exporting many character chats at once keeps user and assistant turns alternating
- [#28700](https://github.com/unslothai/unsloth/pull/28700) Offloaded 4-bit models are no longer told that training stays in 16 bit
- [#28727](https://github.com/unslothai/unsloth/pull/28727) Studio Video: Generate waits for a picture put into the settings panel, and references keep their order
- [#28703](https://github.com/unslothai/unsloth/pull/28703) load_in_fp8 reads Qwen3.5 / 3.6 MoE checkpoints with one tensor per expert on Transformers 5.5.2 to 5.6.0
- [#28709](https://github.com/unslothai/unsloth/pull/28709) GRPO shows no KL when none is measured
- [#28680](https://github.com/unslothai/unsloth/pull/28680) Installers: an update minutes after a release gets the release
- [#28718](https://github.com/unslothai/unsloth/pull/28718) Studio GRPO: the numeric reward reads natural logarithms
- [#28714](https://github.com/unslothai/unsloth/pull/28714) Studio: LTX-2.3 and LTX-2.5 are listed on the Video page once they are on the PC, and LTX-2.5 no longer looks unfinished
- [#28722](https://github.com/unslothai/unsloth/pull/28722) Backend tests: the compile cache tag tests pass after unsloth_zoo was imported
- [#28715](https://github.com/unslothai/unsloth/pull/28715) Studio on Windows: no "half the speed" in the notice when a part of the model stays locked in RAM
- [#28723](https://github.com/unslothai/unsloth/pull/28723) Studio: the preview of a saved dataset folder shows its rows
- [#28643](https://github.com/unslothai/unsloth/pull/28643) Muon trains convolutions and one-row gates with AdamW
- [#28717](https://github.com/unslothai/unsloth/pull/28717) Studio: fewer unused downloads of Muse Glimmer's drafter (1.9 GB)
- [#28638](https://github.com/unslothai/unsloth/pull/28638) Studio on Windows: leave space free on the drive with the page file
- [#28697](https://github.com/unslothai/unsloth/pull/28697) Backend CI: move two groups of test files to the lightest job, so fewer jobs hit the 30 minute limit
- [#28674](https://github.com/unslothai/unsloth/pull/28674) Studio wallpaper: dragging a slider no longer restyles a long chat at every step
- [#28673](https://github.com/unslothai/unsloth/pull/28673) Studio Audio: a deleted clip and a refused file say so, and another one can be picked
- [#28672](https://github.com/unslothai/unsloth/pull/28672) Studio: the list of downloaded GGUF models looks for audio models once per repository
- [#28686](https://github.com/unslothai/unsloth/pull/28686) Studio: removing an uploaded folder from a chat, project or knowledge base takes one request
- [#28671](https://github.com/unslothai/unsloth/pull/28671) Studio audio: found models show after about a second, and an open Hub tab asks Hugging Face far less
- [#28710](https://github.com/unslothai/unsloth/pull/28710) Studio: long Qwen4 prompts are read 7% faster on a 12 GB RTX 30 card
- [#28692](https://github.com/unslothai/unsloth/pull/28692) Label smoothing: gradient accumulation and several GPUs no longer multiply the loss and the gradients
- [#28682](https://github.com/unslothai/unsloth/pull/28682) Studio: a downloaded GGUF model is checked right after the download, not at its first load
- [#28702](https://github.com/unslothai/unsloth/pull/28702) Windows with Smart App Control: an update no longer downloads the signed libraries again
- [#28574](https://github.com/unslothai/unsloth/pull/28574) Fix project file imports from older Unsloth installations
- [#28646](https://github.com/unslothai/unsloth/pull/28646) Uploads: a private push stops when the Hub does not answer, and old weights in the repo are named
- [#28634](https://github.com/unslothai/unsloth/pull/28634) Studio Hub: a model and its FP8 files are one row, Delete frees both, and neither name loads it twice
- [#28685](https://github.com/unslothai/unsloth/pull/28685) Without bitsandbytes: 2 to 4 answers at once are faster on RTX 30, RTX 50 and T4 cards
- [#28541](https://github.com/unslothai/unsloth/pull/28541) Studio on Windows: Qwen4 UD-Q4_K_M reads long chats 3 to 8 times faster on a 16 GB Radeon card
- [#28663](https://github.com/unslothai/unsloth/pull/28663) group_by_length: a run resumed in the middle of an epoch no longer repeats and skips rows
- [#28636](https://github.com/unslothai/unsloth/pull/28636) Studio: a joined clip saved as WebM or GIF shows every picture once
- [#28660](https://github.com/unslothai/unsloth/pull/28660) Loading says it when a model has no vision or audio weights, a LoRA fits nothing, or the file is for MLX
- [#28684](https://github.com/unslothai/unsloth/pull/28684) Context parallel RL tests: 27 files of under 15 minutes instead of one of over four hours
- [#28659](https://github.com/unslothai/unsloth/pull/28659) Models saved by a newer Transformers load with the right RoPE on Transformers 4.57.6, and Gemma 4 loads on 5.5
- [#28675](https://github.com/unslothai/unsloth/pull/28675) Studio Export: picked GGUF quants stay when another method is opened
- [#28679](https://github.com/unslothai/unsloth/pull/28679) torchao INT8 models answer and train right in float16 (T4, GTX 16, RTX 20)
- [#28635](https://github.com/unslothai/unsloth/pull/28635) Studio: pictures and videos render faster on GTX 10 cards, with attention in float32
- [#28669](https://github.com/unslothai/unsloth/pull/28669) GGUF push: a wrong token stops before the export, and a failed upload keeps the files
- [#28650](https://github.com/unslothai/unsloth/pull/28650) Compiled layers follow torch's attention switches
- [#28662](https://github.com/unslothai/unsloth/pull/28662) Studio: Qwen4 writes faster on an R9700 and no longer pauses for a moment (ROCm, Linux)
- [#28678](https://github.com/unslothai/unsloth/pull/28678) UNSLOTH_LORA_BASE_INT8=1 no longer turns the automatic int8 base of a 4-bit model off
- [#28664](https://github.com/unslothai/unsloth/pull/28664) Studio: Granite Speech learns the first word of every recording, also in batches of several
- [#28626](https://github.com/unslothai/unsloth/pull/28626) Studio Hub: LTX-2.3 and LTX-2.5 show their full size, also the text encoder from another repository
- [#28647](https://github.com/unslothai/unsloth/pull/28647) Qwen3.5 / 3.6 MoE checkpoints with one tensor per expert load on Transformers 5.5.2 to 5.6.0
- [#28681](https://github.com/unslothai/unsloth/pull/28681) generate(adapter_names = [...]): Qwen3.5 runs one mixed batch again, up to 37% faster on an RTX 3060
- [#28666](https://github.com/unslothai/unsloth/pull/28666) Studio: deleting many chats with their files reads the message history once, not once per chat
- [#28639](https://github.com/unslothai/unsloth/pull/28639) Mistral 7B v0.3 loads again on Colab with sentencepiece 0.2.3
- [#28658](https://github.com/unslothai/unsloth/pull/28658) Data Recipes: reopening a recipe keeps the blocks that were not finished
- [#28657](https://github.com/unslothai/unsloth/pull/28657) Studio: the slow mode notice says when Unsloth itself holds the RAM
- [#28656](https://github.com/unslothai/unsloth/pull/28656) Studio: evaluation on a saved dataset uses its validation or test split, not the training rows
- [#28667](https://github.com/unslothai/unsloth/pull/28667) Studio: checking a Python or Terminal call before its approval card no longer pauses other chats
- [#28641](https://github.com/unslothai/unsloth/pull/28641) Studio: GRPO shows the model the answer options that have their own columns
- [#28571](https://github.com/unslothai/unsloth/pull/28571) Studio: follow script paths with one small walker
- [#28605](https://github.com/unslothai/unsloth/pull/28605) Studio: Qwen4 reads prompts up to 17% faster on 32 GB RTX 50 cards under Linux
- [#28677](https://github.com/unslothai/unsloth/pull/28677) Studio: an old processor is named when the audio runtime cannot start on it
- [#28637](https://github.com/unslothai/unsloth/pull/28637) Int8 base of offloaded layers: a full card reported by the driver no longer stops training
- [#28649](https://github.com/unslothai/unsloth/pull/28649) Packed GGUF models: the trial of kept outputs no longer compiles the layers a second time
- [#28611](https://github.com/unslothai/unsloth/pull/28611) Studio: settings that the native engine does not use are greyed and named
- [#28610](https://github.com/unslothai/unsloth/pull/28610) Studio: the native image engine uses its Vulkan build when the NVIDIA driver is older than 550
- [#28648](https://github.com/unslothai/unsloth/pull/28648) GPT-OSS 4-bit: LoRA for some layers leaves the experts of the other layers alone
- [#28652](https://github.com/unslothai/unsloth/pull/28652) 4-bit training: ask the driver for free memory less often while there is plenty
- [#28640](https://github.com/unslothai/unsloth/pull/28640) Studio: GRPO evaluation only uses problems the model does not train on
- [#28661](https://github.com/unslothai/unsloth/pull/28661) Studio with Vulkan: faster Qwen4 prompts on Strix Halo
- [#28653](https://github.com/unslothai/unsloth/pull/28653) Linux: UNSLOTH_FULL_CLOCK=1 keeps the full processor clock while training
- [#28632](https://github.com/unslothai/unsloth/pull/28632) Studio tests: the slowest backend test files need a quarter less CPU time, with the same launch plans
- [#28655](https://github.com/unslothai/unsloth/pull/28655) Studio: the sandbox and screen capture keep working when over 1,024 files are open
- [#28618](https://github.com/unslothai/unsloth/pull/28618) Studio: Muse Glimmer reads long prompts 12% faster on RTX 30 cards with 12 GB and few processor cores
- [#28529](https://github.com/unslothai/unsloth/pull/28529) Studio: a full RX 9070 or R9700 no longer ends the server at the second picture
- [#28644](https://github.com/unslothai/unsloth/pull/28644) Windows installer: the signed library copies are in place before PyTorch is loaded
- [#28645](https://github.com/unslothai/unsloth/pull/28645) Studio: an open tool question no longer holds up other requests
- [#28642](https://github.com/unslothai/unsloth/pull/28642) Studio: Sesame CSM rows without a speaker train as speaker 0 instead of being skipped
- [#17575](https://github.com/unslothai/unsloth/pull/17575) ROCm: compiled flash attention trains again on torch 2.7 - 2.11 (stride 23808==256)
- [#28575](https://github.com/unslothai/unsloth/pull/28575) Pipeline parallel: MoE models train with tensor parallel or FSDP2, router loss included
- [#28600](https://github.com/unslothai/unsloth/pull/28600) Training without a GPU: label smoothing scores the next token for vision models and NemoChonk
- [#28522](https://github.com/unslothai/unsloth/pull/28522) Triton kernels also run without a C compiler, and when Windows refuses Triton's helper
- [#28629](https://github.com/unslothai/unsloth/pull/28629) Studio tests: the test of the second placement try runs without diffusers, as in CI
- [#28619](https://github.com/unslothai/unsloth/pull/28619) Tensor parallel: a resumed run keeps its prompt order with TRL 1.21
- [#28623](https://github.com/unslothai/unsloth/pull/28623) Export: the check for old int8 settings no longer imports torchao for other settings
- [#28560](https://github.com/unslothai/unsloth/pull/28560) Studio: a GTX 10 beside an RTX card no longer costs GGUF models the graphics card
- [#28633](https://github.com/unslothai/unsloth/pull/28633) Studio Video and Images: an automatic size leaves with what set it, and a saved MP4 finds its own GGUF
- [#28613](https://github.com/unslothai/unsloth/pull/28613) Core repo tests CI: the rest shards need a quarter less time, with the same tests
- [#28573](https://github.com/unslothai/unsloth/pull/28573) Qwen3.5 / 3.6 checkpoints saved by Transformers 5.4 and 5.5 load with their vision weights
- [#28627](https://github.com/unslothai/unsloth/pull/28627) Tests: the picture time check follows the Images page, which opens on the grid again
- [#28620](https://github.com/unslothai/unsloth/pull/28620) CI: the zoo test runner starts again, and four backend tests pass in a process of their own
- [#28621](https://github.com/unslothai/unsloth/pull/28621) Studio: Gemma 4 26B-A4B and Qwen3-30B-A3B LoRA at rank 16 on two 24 GB GPUs trains with expert parallel instead of offloaded layers
- [#28577](https://github.com/unslothai/unsloth/pull/28577) Studio: Diffusers models load again on Linux when Triton cannot build, and GGUF pictures render on GTX 10
- [#28625](https://github.com/unslothai/unsloth/pull/28625) Studio, Qwen4 on 24 GB RTX 30: the faster writing steps only for the launch that was measured
- [#28602](https://github.com/unslothai/unsloth/pull/28602) LoRA with layers on disk also works with compressed-tensors 0.19
- [#28565](https://github.com/unslothai/unsloth/pull/28565) Desktop: a 4K window at 150% scaling on Linux is fast again
- [#28593](https://github.com/unslothai/unsloth/pull/28593) offload_layers: no more wrong results on a split model or a GPU other than 0, and GRPO on two GPUs no longer stops
- [#28587](https://github.com/unslothai/unsloth/pull/28587) Studio Video: LTX-2.3 downloads only the files its load opens, and FP8 is refused before the download
- [#28561](https://github.com/unslothai/unsloth/pull/28561) Studio: On Device sizes count every file a model uses on this computer
- [#28607](https://github.com/unslothai/unsloth/pull/28607) Embedding models: encode() works for exported INT8 models
- [#28609](https://github.com/unslothai/unsloth/pull/28609) GRPO with large 4-bit MoE models on 12 and 16 GB cards: 26 to 30% shorter steps
- [#28606](https://github.com/unslothai/unsloth/pull/28606) Tests: the AppImage download check picks the GGUF row of FLUX.2 klein 4B
- [#28616](https://github.com/unslothai/unsloth/pull/28616) Security audit: re-pin reviewed unsloth-zoo 2026.12.15 sites in the package scan baseline
- [#28512](https://github.com/unslothai/unsloth/pull/28512) Studio: the list of a chat's files opens and searches faster with over a thousand files
- [#28617](https://github.com/unslothai/unsloth/pull/28617) Studio tests: green after a CPU render in another test, and on macOS
- [#28598](https://github.com/unslothai/unsloth/pull/28598) Training no longer slows down when Python's call stack ends at an unlucky depth
- [#28612](https://github.com/unslothai/unsloth/pull/28612) Docker: a release image is built from the release tag, not from a branch with a similar name
- [#28614](https://github.com/unslothai/unsloth/pull/28614) Studio: Muse Glimmer writes 2.2 times as fast on a 24 GB RTX 40 card that also drives a desktop
- [#28608](https://github.com/unslothai/unsloth/pull/28608) Studio: the slowdown notice also for Radeon cards and Unsloth's own voice model (Windows)
- [#28585](https://github.com/unslothai/unsloth/pull/28585) Studio: Generate and Queue pressed while a picture loads are remembered on the Video page too
- [#28589](https://github.com/unslothai/unsloth/pull/28589) Studio: a broken PDF no longer stays locked on Windows after it was refused
- [#28557](https://github.com/unslothai/unsloth/pull/28557) Studio: a picture or clip does not wait minutes for weights to page-lock, and page-locking stays quick in fragmented RAM
- [#28595](https://github.com/unslothai/unsloth/pull/28595) torchao INT8 models train with LoRA on NVIDIA GPUs, and their adapters save
- [#28514](https://github.com/unslothai/unsloth/pull/28514) Studio Video: LTX-2.5 and LTX-2 load with Memory Low VRAM or Balanced on every card that loads them on Auto
- [#28528](https://github.com/unslothai/unsloth/pull/28528) Studio: join clips into one video on the Video page and in the Library
- [#28570](https://github.com/unslothai/unsloth/pull/28570) Studio Hub: your own picture, video and sound files show what they are and have a Run button
- [#28596](https://github.com/unslothai/unsloth/pull/28596) Studio: a chat keeps Thinking off when the server loads its model again
- [#28579](https://github.com/unslothai/unsloth/pull/28579) Qwen3.5, Qwen4 and Qwen3-Next: the first training step no longer compiles every attention layer again
- [#28543](https://github.com/unslothai/unsloth/pull/28543) Studio: the native engine uses its Vulkan build on a GTX 10 or older
- [#28594](https://github.com/unslothai/unsloth/pull/28594) Quantized uploads to Hugging Face work again, for language and embedding models
- [#28576](https://github.com/unslothai/unsloth/pull/28576) Studio Video: Restore and model switches tell the two MiniMax-H3 modes and the checkpoints of one repository apart
- [#28520](https://github.com/unslothai/unsloth/pull/28520) Studio: pictures for Muse Glimmer stay on the graphics card on small RTX 30 cards (Linux)
- [#28554](https://github.com/unslothai/unsloth/pull/28554) Tests: multi-process tests run with Studio's PEFT and torchao versions
- [#28526](https://github.com/unslothai/unsloth/pull/28526) Studio loads the FastWan 2.2 5B GGUF files: a clip in 3 steps
- [#28604](https://github.com/unslothai/unsloth/pull/28604) CI: the image model size test clicks the GGUF row
- [#28581](https://github.com/unslothai/unsloth/pull/28581) Studio: Gemma-4-12B gets 15% more context for three chats on 12 GB NVIDIA cards under Linux
- [#28582](https://github.com/unslothai/unsloth/pull/28582) Studio tests: the wide-prompt test knows that a context set by hand now gets a micro-batch of 1,024 on a 24 GB RTX 40 card
- [#28550](https://github.com/unslothai/unsloth/pull/28550) GRPO with vLLM and tensor parallel refuses an evaluation batch of half a prompt group
- [#28588](https://github.com/unslothai/unsloth/pull/28588) Studio: speech training keeps speaker 0
- [#28542](https://github.com/unslothai/unsloth/pull/28542) Pipeline parallel: full finetuning of DeepSeek-V4.1 saves every engram table
- [#28603](https://github.com/unslothai/unsloth/pull/28603) Installers: pin unsloth>=2026.12.18 and unsloth-zoo>=2026.12.15
- [#28601](https://github.com/unslothai/unsloth/pull/28601) Release Desktop: allow publishing to a prerelease
- [#28432](https://github.com/unslothai/unsloth/pull/28432) Usage popup for tokens and cost, and opt-in background Monitor history
- [#28590](https://github.com/unslothai/unsloth/pull/28590) Unsloth: stop GGUF loads on checksum read errors or mismatched snapshot links
- [#28586](https://github.com/unslothai/unsloth/pull/28586) Studio: pictures and videos keep their fast kernels on Linux without a C compiler, and when Windows refuses Triton's helper
- [#28583](https://github.com/unslothai/unsloth/pull/28583) Studio: a short question for PyTorch, and the full list of image and video models without it
- [#28517](https://github.com/unslothai/unsloth/pull/28517) Studio: surface audio sub-modes with intent strip and quick switcher
- [#28564](https://github.com/unslothai/unsloth/pull/28564) INT8 models with layers on disk load on Transformers 5
- [#28547](https://github.com/unslothai/unsloth/pull/28547) 16-bit linears of offloaded layers can train in int8 (opt-in): up to 7% faster steps, same memory
- [#28558](https://github.com/unslothai/unsloth/pull/28558) Studio images and video: open on the grid again, click pictures on every tab, and Meet Unsloth Creative Studio
- [#28533](https://github.com/unslothai/unsloth/pull/28533) CI tests no longer depend on test order, free memory or the Hub
- [#28569](https://github.com/unslothai/unsloth/pull/28569) Studio images and video: the step count of a running picture is large again, with the time left under it
- [#28546](https://github.com/unslothai/unsloth/pull/28546) Backend CI: a pull request runs only the test files its change can affect
- [#28519](https://github.com/unslothai/unsloth/pull/28519) Studio Video: MiniMax-H3 settings that can never draw on this card are refused before the download
- [#28493](https://github.com/unslothai/unsloth/pull/28493) Studio images: Select model lists the models of connected computers
- [#28505](https://github.com/unslothai/unsloth/pull/28505) Studio Video: a very tall or wide start picture is refused instead of cut to a landscape strip, and a new model keeps the picture and the length
- [#28492](https://github.com/unslothai/unsloth/pull/28492) Studio without PyTorch: with two different NVIDIA cards, pictures and video go to the faster one
- [#28513](https://github.com/unslothai/unsloth/pull/28513) Studio: check a dataset path without a drive letter like one with it
- [#28538](https://github.com/unslothai/unsloth/pull/28538) INT4 and NVFP4 layers on disk are read right on Transformers 5.5 too
- [#28562](https://github.com/unslothai/unsloth/pull/28562) Studio video API: a video is never created after it completed
- [#28552](https://github.com/unslothai/unsloth/pull/28552) NVFP4 models with small weights load right in float16 on Transformers 4
- [#28551](https://github.com/unslothai/unsloth/pull/28551) Embedding models: a quantized or merged export of a LoRA no longer applies the LoRA twice
- [#28440](https://github.com/unslothai/unsloth/pull/28440) Studio: fewer downloads that the load then does not use, and fewer wrong refusals
- [#28507](https://github.com/unslothai/unsloth/pull/28507) Studio: the Model Hub and the video search handle every Unsloth picture and video model
- [#28483](https://github.com/unslothai/unsloth/pull/28483) Studio: new chats in a project start with the project's own apps
- [#28559](https://github.com/unslothai/unsloth/pull/28559) Studio: a message closed as soon as it opens no longer stays on screen
- [#28390](https://github.com/unslothai/unsloth/pull/28390) Studio: keep sidebar sections when importing from another install
- [#28555](https://github.com/unslothai/unsloth/pull/28555) Studio: Qwen4 with a context set by hand reads prompts 1.3x as fast on a 24 GB RTX 40
- [#28537](https://github.com/unslothai/unsloth/pull/28537) Studio: Gemma-4-12B keeps its longer context with --metrics, and tests that are red on main
- [#28487](https://github.com/unslothai/unsloth/pull/28487) Studio: images and videos use the normal allocator when an NVIDIA vGPU refuses CUDA virtual memory
- [#28563](https://github.com/unslothai/unsloth/pull/28563) Studio on Linux: a PC with an NVIDIA driver older than 550 uses its graphics card through Vulkan
- [#28556](https://github.com/unslothai/unsloth/pull/28556) Node and Lemonade update checks open an issue instead of a pull request
- [#28491](https://github.com/unslothai/unsloth/pull/28491) Studio: Set up Restyle frees the 33 GB it downloaded, and can be finished after Studio was closed
- [#28400](https://github.com/unslothai/unsloth/pull/28400) NemoChonk: training works with the layers split over two GPUs
- [#28545](https://github.com/unslothai/unsloth/pull/28545) Without bitsandbytes: 4-bit layers made from float32 weights use the fast kernel
- [#28544](https://github.com/unslothai/unsloth/pull/28544) Packed GGUF models with every layer on the card train about 20% faster
- [#28549](https://github.com/unslothai/unsloth/pull/28549) Tests: the chat start-up test follows the file access that Studio keeps per model load
- [#28398](https://github.com/unslothai/unsloth/pull/28398) DoRA trains under tensor parallel
- [#28540](https://github.com/unslothai/unsloth/pull/28540) Studio: a menu or dialog over a big Library no longer restyles every card
- [#27985](https://github.com/unslothai/unsloth/pull/27985) Inkling 2: training on long rows or large batches no longer crashes past 2^31 bias elements
- [#28077](https://github.com/unslothai/unsloth/pull/28077) Studio: check GGUF files before loading them
- [#28539](https://github.com/unslothai/unsloth/pull/28539) Studio tests: the knowledge base source test knows the page fields that Deep research uses
- [#28475](https://github.com/unslothai/unsloth/pull/28475) Studio: a picture or video model whose weights lie in its FP8 repository is listed as downloaded
- [#28258](https://github.com/unslothai/unsloth/pull/28258) Studio: import empty projects, project memories and generated chat files
- [#28486](https://github.com/unslothai/unsloth/pull/28486) Studio: recover when a Vulkan GPU is lost and llama-server stays up
- [#28530](https://github.com/unslothai/unsloth/pull/28530) Studio: match Firefox for Android system bars to the theme in the installed app
- [#28476](https://github.com/unslothai/unsloth/pull/28476) Studio: show question cards with a longer question and context
- [#28402](https://github.com/unslothai/unsloth/pull/28402) Studio: small repairs for edits, clips, renamed files, chat tools and saved prompts
- [#27943](https://github.com/unslothai/unsloth/pull/27943) Studio: ask before Python opens or moves files elsewhere, also in a function or loop
- [#28471](https://github.com/unslothai/unsloth/pull/28471) Studio: our FP8 repositories can be picked, and load the model they belong to
- [#28535](https://github.com/unslothai/unsloth/pull/28535) Studio audio: a quieter demo song
- [#28045](https://github.com/unslothai/unsloth/pull/28045) Colab and Kaggle: the tokenizer of a model is no longer downloaded twice
- [#28532](https://github.com/unslothai/unsloth/pull/28532) Studio browser: Edit bookmark in the right-click menu keeps its editor open
- [#28523](https://github.com/unslothai/unsloth/pull/28523) Train every batch, in one order, when parallel ranks share the rows of a rollout
- [#28534](https://github.com/unslothai/unsloth/pull/28534) Issue template: a short form with four fields
- [#28503](https://github.com/unslothai/unsloth/pull/28503) Windows with Smart App Control: PyTorch loads when a large library behind the named one is refused
- [#28518](https://github.com/unslothai/unsloth/pull/28518) FP8, NVFP4, INT8 and INT4 models that do not fit on the GPU answer correctly again
- [#28511](https://github.com/unslothai/unsloth/pull/28511) DPO: full finetuning of DeepSeek-V4.1 can load its reference model
- [#28429](https://github.com/unslothai/unsloth/pull/28429) Studio: the Hub draws only what changed
- [#28410](https://github.com/unslothai/unsloth/pull/28410) Studio: match Claude’s saved tool calls to the current chat branch
- [#28485](https://github.com/unslothai/unsloth/pull/28485) Studio chat: a stop just before a picture or clip is obeyed, and a CI filter that is red on main
- [#28443](https://github.com/unslothai/unsloth/pull/28443) Studio without PyTorch: Wan clips made with few steps are no longer pale and blurred
- [#28256](https://github.com/unslothai/unsloth/pull/28256) Studio: respect restored preferences and don't overwrite newer global prompt edits
- [#28417](https://github.com/unslothai/unsloth/pull/28417) Studio: name a damaged GGUF file instead of loading it
- [#28496](https://github.com/unslothai/unsloth/pull/28496) FSDP2: full finetuning no longer writes a tied output layer twice
- [#28515](https://github.com/unslothai/unsloth/pull/28515) Studio: the model list shows its rows sooner, and typing or scrolling redraws only what changed
- [#28412](https://github.com/unslothai/unsloth/pull/28412) Studio: improve how chat extracts content from web pages
- [#28509](https://github.com/unslothai/unsloth/pull/28509) CrisperWhisper: fillers like [UM] and the language tokens are trained and transcribed correctly
- [#28525](https://github.com/unslothai/unsloth/pull/28525) Studio: picking a GGUF model asks Hugging Face for its file list once
- [#28497](https://github.com/unslothai/unsloth/pull/28497) DDP: full finetuning of DeepSeek-V4.1, Trinity and other MoE models no longer stops at the second step
- [#28464](https://github.com/unslothai/unsloth/pull/28464) Studio: update managed Node to 24.24.0
- [#28423](https://github.com/unslothai/unsloth/pull/28423) Mixture-of-experts models: 4-bit LoRA, DPO and GRPO with context and pipeline parallel

#### 🐛 New Issues
- [#28524](https://github.com/unslothai/unsloth/issues/28524) [Bug/Question] Loading models splits into SSD?!. `feature request` `bug` 💬14
- [#28774](https://github.com/unslothai/unsloth/issues/28774) [Bug] Severe speed regression after installing update 30/12/2025. (RTX3060) `bug` 💬3
- [#28478](https://github.com/unslothai/unsloth/issues/28478) [Feature] Studio: Protect prompt/KV cache on active long-context chats from mid-session setting and tool-list mutations 💬2
- [#28668](https://github.com/unslothai/unsloth/issues/28668) [Bug] Multiple inflight and queued but only 1 slot being used `bug` 💬1
- [#28654](https://github.com/unslothai/unsloth/issues/28654) [Bug] Embedding Models's Quants Not Recogonising `bug`
- [#28484](https://github.com/unslothai/unsloth/issues/28484) [Bug] Linux AppImage: slow UI at 150% scaling on Wayland (4K), new frame buffer allocated every frame `feature request` `bug` 💬1
- [#28437](https://github.com/unslothai/unsloth/issues/28437) [Bug] Please fill in your issue title here. `feature request` `bug` 💬1
- [#28896](https://github.com/unslothai/unsloth/issues/28896) [Feature] Basalt-optimised Qwen4-35B quants `feature request`
- [#28864](https://github.com/unslothai/unsloth/issues/28864) [Feature] 3D model generation in Studio's creative studio (text/image-to-3D, ComfyUI-like) `feature request`
- [#28756](https://github.com/unslothai/unsloth/issues/28756) [Bug] Model selector/recognition bugged with multiple download folders - 0.1.944 `bug`
- [#28751](https://github.com/unslothai/unsloth/issues/28751) [Studio] Thank you for adding YuE2-RS-FTW-4.6B, and a small request: author and licence in the picker
- [#28704](https://github.com/unslothai/unsloth/issues/28704) [UI] Imported assistants silently carry multiple greetings; the assistant editor can't add them and the opener isn't obvious
- [#28698](https://github.com/unslothai/unsloth/issues/28698) [Feature] Let the user set primary GPU `feature request`
- [#28572](https://github.com/unslothai/unsloth/issues/28572) [Bug] Looping only with API + Browser `bug`
- [#28599](https://github.com/unslothai/unsloth/issues/28599) Studio: update Lemonade and FastFlowLM pins (lemonade: 2026.44.1 -> 2026.52.0, fastflowlm: v1.0.17 -> v1.0.18)

#### 🔒 Closed Issues
- [#23735](https://github.com/unslothai/unsloth/issues/23735) [Bug] Qwen4-35B-A3B prompt processing -18-22% regression on RX 7900 XT/XTX (gfx1100) since b13121-mix-3cb2ae4 — cliff isolated to libllama x CUDA-pin interaction
- [#20432](https://github.com/unslothai/unsloth/issues/20432) [Bug] Unsloth v0.1.926-beta: llama-server crashes with 0xC0000374 (exit code 3221226356) on ROCm backend (AMD Radeon 890M)
- [#20563](https://github.com/unslothai/unsloth/issues/20563) [Bug] Keep multiple models loaded never keeps a model beside chat on AMD unified-memory APUs (Linux)
- [#24597](https://github.com/unslothai/unsloth/issues/24597) [Bug] llama.cpp gives error when trying to load Qwen4-35B-A3B (either Q6 or Q8) on ROCm
- [#20560](https://github.com/unslothai/unsloth/issues/20560) [Bug] Studio: Android status/navigation bars stay white in dark mode when installed as a web app
- [#11498](https://github.com/unslothai/unsloth/issues/11498) [Bug] AMD: QLoRA training in Unsloth Studio hangs and resets the RX 7900 XTX on Linux
- [#24867](https://github.com/unslothai/unsloth/issues/24867) [Bug] Unsloth not loading anything on GPU
- [#23195](https://github.com/unslothai/unsloth/issues/23195) [Bug] Fully updated doesnt reflect
- [#24711](https://github.com/unslothai/unsloth/issues/24711) [Bug] Studio Remote Access: misleading shutdown errors, missing browser retries and intermittent empty conversation lists
- [#27739](https://github.com/unslothai/unsloth/issues/27739) [Bug] Desktop app lags on very long conversations, WebKitWebProcess ~100% CPU
- [#25596](https://github.com/unslothai/unsloth/issues/25596) Unsloth llama.cpp much slower than upstream on `q4_0` KV cache (Windows Vulkan)
- [#24899](https://github.com/unslothai/unsloth/issues/24899) [Bug] Vulkan llama-server aborts (GGML_ASSERT maxComputeWorkGroupCount, ggml-vulkan-common.h:299) on ~300K+ token prompts - Intel Arc B70, Studio build b13171
- [#28333](https://github.com/unslothai/unsloth/issues/28333) [Bug] Remote Unsloth connections don't list their models in Create Images unless the remote model is already loaded
- [#26685](https://github.com/unslothai/unsloth/issues/26685) [Feature] Load/unload models of added Model Providers (e.g. a llama-swap router) from the UI
- [#17970](https://github.com/unslothai/unsloth/issues/17970) [Feature] Auto-enable / disable MCP servers per project / workspace
- [#21549](https://github.com/unslothai/unsloth/issues/21549) [Bug] Auto or any other option that has mmap causes unsloth to not use RAM at all for Qwen4 31B-A3B
- [#25055](https://github.com/unslothai/unsloth/issues/25055) [Bug] Desktop: Disabling Vision still triggers smaller mmproj download, blocking model startup
- [#20277](https://github.com/unslothai/unsloth/issues/20277) [Bug] error loading model: tensor 'blk.0.attn_qkv.weight' of type nvfp4 requires a weight scale, but 'blk.0.attn_qkv.scale' is missing; re-convert the model
- [#22880](https://github.com/unslothai/unsloth/issues/22880) [Bug] I Updated and everything broke
- [#27699](https://github.com/unslothai/unsloth/issues/27699) [Bug] [Studio Bug] NemoChonk-Nano-95B-A7B-Preview vision: every image request fails with non-finite logits ("corrupted output, cache reset"); retries then fail with Jinja 500 "reasoning_effort must be low, high or max"
- [#24596](https://github.com/unslothai/unsloth/issues/24596) Feature request: native managed HRX-Loom inference engine for AMD Strix Halo
- [#21809](https://github.com/unslothai/unsloth/issues/21809) 6 v100 GPU (16g) only use 3 cards
- [#28213](https://github.com/unslothai/unsloth/issues/28213) [Bug] WinPS install/upgrade fails because "SSL: CERTIFICATE_VERIFY_FAILED"
- [#22973](https://github.com/unslothai/unsloth/issues/22973) [Bug] Qwen4-35B-A3B GGUF merged export fails on PLE/ngram embedding tensor mapping after successful AMD QLoRA training
- [#19908](https://github.com/unslothai/unsloth/issues/19908) Windows Desktop v0.1.925-beta: install.ps1 HashMismatch
- [#21947](https://github.com/unslothai/unsloth/issues/21947) [Bug] Studio fine-tuning queue starts cancelled head job solo when batched start falls back
- [#23177](https://github.com/unslothai/unsloth/issues/23177) [Bug] Reduced context window with Inkling-2-Mini after update to `v0.1.934-beta`, despite using same model and quant settings
- [#20796](https://github.com/unslothai/unsloth/issues/20796) [Feature] Bring Unsloth's MTP speedup to Apple Silicon via MTPLX
- [#25248](https://github.com/unslothai/unsloth/issues/25248) unsloth/Qwen4-35B-A3B-GGUF 可以进行多模型lora微调吗？如何做？
- [#22200](https://github.com/unslothai/unsloth/issues/22200) 今天新下载的unsloth/Qwen4-35B-A3B-GGUF，unsloth加载时，老报错，log如下
- [#28279](https://github.com/unslothai/unsloth/issues/28279) [Bug] Studio /v1/models periodically takes 3-21 seconds to respond due to apparent synchronous catalog refresh
- [#25788](https://github.com/unslothai/unsloth/issues/25788) [Bug] Studio Monitor shows generation from all models under the primary model’s name
- [#28335](https://github.com/unslothai/unsloth/issues/28335) [Bug] claude desktop doesn't launch
- [#27594](https://github.com/unslothai/unsloth/issues/27594) Tests: test_every_whole_model_export_is_guarded fails on main since #26994
- [#23002](https://github.com/unslothai/unsloth/issues/23002) [Bug] GRPO crashes with `shape mismatch` in micro-batch scoring `_merge` (2026.12.x, PrefixGrouper on) — fixed by #20391
- [#23703](https://github.com/unslothai/unsloth/issues/23703) [Bug] Scheduled tasks don't use the MCP tools selected if they have been unchecked in the "main" UI
- [#27484](https://github.com/unslothai/unsloth/issues/27484) [Bug] Core and Studio declare Apache-2.0 in generated Hub model cards without a publisher choice
- [#25592](https://github.com/unslothai/unsloth/issues/25592) [Bug] Studio Monitor labels running GGUF requests as queued and hides partial rate coverage
- [#28437](https://github.com/unslothai/unsloth/issues/28437) [Bug] Please fill in your issue title here.

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,288 · **Open issues:** 451 · **Last push:** 3h ago

On December 31, 2026, AIBrix saw several important developments, highlighted by the merging of key pull requests such as #4083, which introduced a standalone TEPD sample utilizing the llm-d Linked Router, and #4113, which enhanced the Gateway by measuring pod metrics fetch and refresh durations. Additional improvements were made with #4125, consolidating files in pkg/metrics, and #4118, which fixed a bug related to the metadata-service image for the GPU optimizer. New issues emerged, notably #4123, which proposes the option to use KiviDB as the metadata store, echoing features seen in valkey.yaml. Overall, the day was productive with impactful contributions to documentation and performance enhancements.

#### ✅ Merged PRs
- [#4083](https://github.com/vllm-project/aibrix/pull/4083) [Docs] Add a standalone TEPD sample with llm-d Linked Router
- [#4127](https://github.com/vllm-project/aibrix/pull/4127) [Misc] Move the discovery checker and output predictor out of pkg/cache
- [#4094](https://github.com/vllm-project/aibrix/pull/4094) [Feat] Add a cross-node NIXL example for vLLM-Omni on StormService
- [#4125](https://github.com/vllm-project/aibrix/pull/4125) [Misc] Consolidate the files in pkg/metrics
- [#4113](https://github.com/vllm-project/aibrix/pull/4113) [Feat][Gateway] Measure pod metrics fetch and refresh durations
- [#4118](https://github.com/vllm-project/aibrix/pull/4118) [Bug][Helm] Use the metadata-service image for the GPU optimizer
- [#4119](https://github.com/vllm-project/aibrix/pull/4119) [Docs] Fix typos in GCP Terraform docs (recieve, rquired)
- [#4106](https://github.com/vllm-project/aibrix/pull/4106) [Bug][Gateway] Send transfer_id on both PD legs for vLLM push mode

#### 🐛 New Issues
- [#4123](https://github.com/vllm-project/aibrix/issues/4123) Option to use KiviDB as the metadata store, like valkey.yaml `area/gateway` `triage/accepted` `kind/misc` 💬4
- [#4120](https://github.com/vllm-project/aibrix/issues/4120) [Perf][Gateway] Avoid unnecessary prompt construction and tokenization for session-affinity `area/gateway` `kind/misc` 💬2
- [#4109](https://github.com/vllm-project/aibrix/issues/4109) [Bug][Gateway] A request the gateway refuses after the headers stage (model RPS 429, no ready pod 503) keeps the user's RPM slot `kind/bug` `area/gateway` `area/website` `area/orchestration` 💬2
- [#4111](https://github.com/vllm-project/aibrix/issues/4111) [Bug] KPA/APA collect metrics from terminating pods, so a rolling update scales the workload up `kind/bug` `area/testing` `area/orchestration` 💬2
- [#4110](https://github.com/vllm-project/aibrix/issues/4110) [Bug] Reverting an InPlaceIfPossible image mid-update leaves the pod on the new image and counts it as updated `kind/bug` `triage/accepted` `area/testing` `area/orchestration` 💬2
- [#4126](https://github.com/vllm-project/aibrix/issues/4126) [Bug] GPU optimizer suggests 0 replicas when Redis is unreachable, although requests keep coming `kind/bug` `area/gateway` 💬1

#### 🔒 Closed Issues
- [#4109](https://github.com/vllm-project/aibrix/issues/4109) [Bug][Gateway] A request the gateway refuses after the headers stage (model RPS 429, no ready pod 503) keeps the user's RPM slot

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 7,059 · **Open issues:** 943 · **Last push:** 1h ago

On December 31, 2026, there were no new releases for Semantic Router, but several important changes were merged, including a documentation update for d3.1-nano as a state-once Decision 3.0 size, and a fix to prevent the model runtime from maintaining a causal mask for every input length. Other notable merges addressed issues such as bounding the scans in the routing-memory API and refreshing archived replay records when the Router updates them. A significant new issue raised was #10793, concerning an error in the Router Contracts that results in "Argument list too long" errors when dependencies are not properly managed. Overall, it was a day of routine maintenance with some impactful improvements aimed at enhancing system performance and stability.

#### ✅ Merged PRs
- [#8694](https://github.com/vllm-project/semantic-router/pull/8694) [Docs] Document d3.1-nano as a state-once Decision 3.0 size
- [#10853](https://github.com/vllm-project/semantic-router/pull/10853) [CI/Build] Keep core test names within Linux's argument limit
- [#10556](https://github.com/vllm-project/semantic-router/pull/10556) [Bug] Model runtime: stop keeping a causal mask for every input length
- [#10434](https://github.com/vllm-project/semantic-router/pull/10434) [Bug] Bound the scans the routing-memory API keeps
- [#9808](https://github.com/vllm-project/semantic-router/pull/9808) [Bug] Refresh archived replay records when the Router updates them
- [#6388](https://github.com/vllm-project/semantic-router/pull/6388) [Feature] Hold session token reservations in the shared Redis store

#### 🐛 New Issues
- [#10793](https://github.com/vllm-project/semantic-router/issues/10793) [CI/Build] Router Contracts stops with "Argument list too long" when a change is outside the dependencies of pkg/extproc `bug` `accepted` `wg/evaluation-quality` 💬7
- [#10851](https://github.com/vllm-project/semantic-router/issues/10851) [Bug] Builder appends a new signal to a recipe comment, producing invalid DSL `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬4
- [#10839](https://github.com/vllm-project/semantic-router/issues/10839) [Bug] Dashboard CORS handling drops Vary: Accept-Encoding from gzipped answers `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬3
- [#10778](https://github.com/vllm-project/semantic-router/issues/10778) [Bug] Live streaming through StreamEngine skips ReconcileUsageTotals `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#10827](https://github.com/vllm-project/semantic-router/issues/10827) [Bug] The config schema's `$id` address answers 404 `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬3
- [#10814](https://github.com/vllm-project/semantic-router/issues/10814) [Bug] ChatUsageStreamFilter rejects a repeated [DONE] sentinel as stream_event_after_terminal `accepted` `wg/data-plane-networking` 💬2
- [#10858](https://github.com/vllm-project/semantic-router/issues/10858) [Feature] Add routing status and preview commands to the Hermes plugin `enhancement` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬2
- [#10847](https://github.com/vllm-project/semantic-router/issues/10847) [Bug] The DSL rejects a bm25_threshold above 1 that config validation and the runtime accept `bug` `accepted` `in-progress` `wg/mom-routing` 💬2
- [#10816](https://github.com/vllm-project/semantic-router/issues/10816) [Bug] Model runtime: a damaged PNG returns 500 on /v1/embeddings and MOBIUS decisions `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#10898](https://github.com/vllm-project/semantic-router/issues/10898) [Feature] Support cross-namespace Service backends in IntelligentPool `needs-acceptance` `wg/enterprise-environment`
- [#10901](https://github.com/vllm-project/semantic-router/issues/10901) [Bug] DSL drops a workflow role's access_list, so the role reads every earlier step's output `needs-acceptance` `wg/mom-routing`
- [#10896](https://github.com/vllm-project/semantic-router/issues/10896) [CI/Build] The guard's re-read "at once" test fails on a busy runner although the sending order is right `needs-acceptance` `wg/router-models-inference-runtime`
- [#10883](https://github.com/vllm-project/semantic-router/issues/10883) [Bug] CI skips Router migration checks for changes to agent replay configs `bug` `needs-acceptance` `wg/evaluation-quality`
- [#10873](https://github.com/vllm-project/semantic-router/issues/10873) [Bug] Reasoning benchmarks take answer letters from ordinary words in multiple-choice replies `bug` `needs-acceptance` `wg/evaluation-quality`
- [#10871](https://github.com/vllm-project/semantic-router/issues/10871) [Bug] Dashboard JSON error answers go out as text/plain `needs-acceptance` `wg/developer-experience-ecosystem`
- [#10863](https://github.com/vllm-project/semantic-router/issues/10863) [Bug] A paused workflow fails with a 500 when the client resumes it with a smaller output limit `needs-acceptance` `wg/mom-routing`

#### 🔒 Closed Issues
- [#8129](https://github.com/vllm-project/semantic-router/issues/8129) [Bug] Operator leaves retired ServiceAccounts after switching accounts
- [#10793](https://github.com/vllm-project/semantic-router/issues/10793) [CI/Build] Router Contracts stops with "Argument list too long" when a change is outside the dependencies of pkg/extproc
- [#9277](https://github.com/vllm-project/semantic-router/issues/9277) [Feature] Support weighted entrypoint traffic splitting with session stickiness and recipe-level RSI canary
- [#10297](https://github.com/vllm-project/semantic-router/issues/10297) [Refactor] Share latest-request handling between the Dashboard user list and audit log
- [#10093](https://github.com/vllm-project/semantic-router/issues/10093) [Bug] The routing-memory API keeps a scan for every since it is asked for
- [#10406](https://github.com/vllm-project/semantic-router/issues/10406) [Bug] The docs example for overriding a built-in model card makes an empty custom model
- [#10296](https://github.com/vllm-project/semantic-router/issues/10296) [Refactor] Share request checks across Recipe activation, deactivation and preview handlers
- [#8678](https://github.com/vllm-project/semantic-router/issues/8678) [Feature] Document d3.1-nano
- [#9780](https://github.com/vllm-project/semantic-router/issues/9780) [Bug] RSI's replay archive misses outcomes the Router adds after its first read
- [#10430](https://github.com/vllm-project/semantic-router/issues/10430) [Bug] Model runtime: causal mask cache is never freed, so GPU memory grows with each new input length
- [#10190](https://github.com/vllm-project/semantic-router/issues/10190) [Bug] Keep replica readiness metrics accurate across runtime configuration reloads
- [#8552](https://github.com/vllm-project/semantic-router/issues/8552) [Feature] Add an opt-in batch_invariant engine argument
- [#10443](https://github.com/vllm-project/semantic-router/issues/10443) [Bug] Builder shows "Saved" when an edit was not written to the DSL
- [#9321](https://github.com/vllm-project/semantic-router/issues/9321) [Feature] Serve d3-nano BF16 and Q4_K_M on the llama.cpp engine
- [#10605](https://github.com/vllm-project/semantic-router/issues/10605) [Bug] CLI duration validation differs from Router for fractional nanoseconds and non-ASCII digits
- [#10481](https://github.com/vllm-project/semantic-router/issues/10481) [CI/Build] The live RSI loop's 58 tests are skipped in CI
- [#10483](https://github.com/vllm-project/semantic-router/issues/10483) [Feature] Model runtime: keep BF16 weights on a CPU without the memory for FP32

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*