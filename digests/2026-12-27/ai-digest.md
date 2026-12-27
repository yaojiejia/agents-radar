# 📡 AI Ecosystem Digest — 2026-12-27

> Generated 2026-12-27 02:17 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 160,586 | 20 | 1 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 140,158 | 20 | 1 | 25 | 2 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,287 | 0 | 0 | 0 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,613 | 3 | 3 | 0 | 0 |
| [OpenCode](https://github.com/anomalyco/opencode) | 236,640 | 29 | 15 | 4 | 1 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,605 | 19 | 24 | 6 | 4 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,876 | 174 | 114 | 128 | 0 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 276,470 | 17 | 1 | 2 | 2 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,665 | 45 | 6 | 18 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,230 | 32 | 131 | 42 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 140,866 | 23 | 15 | 8 | 6 |
| [Ollama](https://github.com/ollama/ollama) | 191,529 | 5 | 2 | 2 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 66,195 | 4 | 3 | 62 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 85,357 | 23 | 5 | 364 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,275 | 4 | 0 | 4 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,951 | 26 | 17 | 11 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** released versions [rust-v0.181.0-alpha.24](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.24) and [rust-v0.181.0-alpha.23](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.23).  
- **Qwen Code** announced several releases including [desktop-v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.32.0) and [sdk-typescript-v0.1.62](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.62).  
- **OpenClaw** saw significant interest with the new issue [#233548](https://github.com/openclaw/openclaw/issues/233548) receiving 6 comments regarding a feature clarification on native node exec auto-review.  
- The new issue in **vLLM** related to arguments being cut in deepseek versions [#78051](https://github.com/vllm-project/vllm/issues/78051) drew attention with 8 comments.  
- **Hermes Agent** encountered a potential data integrity issue in [#176819](https://github.com/NousResearch/hermes-agent/issues/176819), with 4 comments regarding duplicate rows in session history.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 160,586 · **Open issues:** 12,637 · **Last push:** <1h ago

On December 27, 2026, there were no new releases or merged pull requests for Claude Code, indicating a day of routine maintenance. Among the new issues reported, the most significant concern is issue #120775, which highlights a bug causing the model to over-correct female characters by stripping their feminine proportions to resemble masculine builds. Other notable issues include #120785, where cross-session messages marked as 'queued' are lost when the target session is archived, and #120797, which proposes a feature for a unified conversation experience combining both Chat and Code, allowing Claude to choose the appropriate tools.

#### 🐛 New Issues
- [#120775](https://github.com/anthropics/claude-code/issues/120775) [Bug] Over-corrects on female characters: feminine proportions stripped to masculine builds `bug` `platform:macos` `area:model` 💬2
- [#120773](https://github.com/anthropics/claude-code/issues/120773) Ultracode drives large unasked agent runs; model overstates what was checked and saves it to memory `bug` `platform:macos` `area:model` `area:agents` 💬1
- [#120791](https://github.com/anthropics/claude-code/issues/120791) No way to report a bad reply in desktop app projects; session called unverified work finished 💬1
- [#120785](https://github.com/anthropics/claude-code/issues/120785) Desktop app: cross-session message reported 'queued' is silently lost when the target is archived; and a ~30 min delay to a busy session `bug` `platform:windows` `area:desktop` 💬1
- [#120782](https://github.com/anthropics/claude-code/issues/120782) Desktop app: plugin MCP server reported connected, then its tool listing fails for the whole session (3 sightings, intermittent) `bug` `platform:windows` `area:mcp` `area:plugins` 💬1
- [#120781](https://github.com/anthropics/claude-code/issues/120781) [Desktop app, Code tab] Let users rename project groups in the sidebar (display name only) and move sessions between projects `enhancement` `platform:windows` `area:desktop` 💬1
- [#120780](https://github.com/anthropics/claude-code/issues/120780) [BUG] Desktop: under Remote Control, a session started by another session can neither start nor propose a session `bug` `platform:windows` `area:desktop` 💬1
- [#120797](https://github.com/anthropics/claude-code/issues/120797) [FEATURE] Desktop: one conversation for Chat and Code, with Claude choosing the tools `enhancement` `platform:windows` `area:desktop`
- [#120796](https://github.com/anthropics/claude-code/issues/120796) It isn't exactly clear why sometimes Claude creates a new thread versus when he… `enhancement` `user-experience`
- [#120795](https://github.com/anthropics/claude-code/issues/120795) [BUG] Plan sidebar: clicking "Start" to approve a plan made Claude write code without being asked `bug` `platform:macos` `area:tui` `area:plugins`
- [#120794](https://github.com/anthropics/claude-code/issues/120794) [BUG] Scheduled tasks: "Pull request opened" still never fires for draft pull requests, even with "Is draft equals True" `bug` `has repro` `area:routines` `github-integration`
- [#120793](https://github.com/anthropics/claude-code/issues/120793) [Bug] Safeguards Triggered on C++ Binary Hardening/DSP Request `bug` `platform:macos` `area:model`
- [#120792](https://github.com/anthropics/claude-code/issues/120792) [MODEL] When a rule is no longer wanted, Claude rewrites it, often into its opposite, instead of deleting it `bug` `platform:windows` `area:model` `area:desktop`
- [#120790](https://github.com/anthropics/claude-code/issues/120790) Teamプランの組織で、新しい版のプロジェクトがすべて応答しません。メッセージを送ると一瞬動きますが、返事が来ず、スレッドも作られません。Cloud sess… `duplicate` `area:cowork`
- [#120789](https://github.com/anthropics/claude-code/issues/120789) [Bug] False positive: general harms classifier flags benign game dev chat `bug` `platform:windows` `area:model`
- [#120786](https://github.com/anthropics/claude-code/issues/120786) model repeatedly reverted from Opus 5.6 to Opus 4.8 or 5 `bug` `area:model`
- [#120788](https://github.com/anthropics/claude-code/issues/120788) [MODEL] Claude reports work as done after checking only part of it `bug` `platform:linux` `area:model`
- [#120787](https://github.com/anthropics/claude-code/issues/120787) [FEATURE] Claude Duet: show and use a Code session's Browser pane inside Duet, so sign-ins can be finished there `enhancement` `platform:macos` `area:desktop`
- [#120784](https://github.com/anthropics/claude-code/issues/120784) [BUG] Usage requests time out when IPv4 stalls briefly and IPv6 is unreachable `bug` `platform:linux` `area:api` `area:networking`
- [#120783](https://github.com/anthropics/claude-code/issues/120783) [FEATURE] Let cloud sessions manage a PR I opened from my fork to an upstream repo `enhancement` `area:claude-code-web` `github-integration`

#### 🔒 Closed Issues
- [#114728](https://github.com/anthropics/claude-code/issues/114728) Claude desktop on macOS (Darwin 27.2): the window randomly shrinks and won't zo…

### OpenAI Codex (`openai/codex`)

**Stars:** 140,158 · **Open issues:** 31,159 · **Last push:** <1h ago

On December 27, 2026, OpenAI Codex released two new versions: rust-v0.181.0-alpha.24 and rust-v0.181.0-alpha.23. Key updates included the addition of `Thread.queueContext()` in the TypeScript SDK and the exposure of structured turn failures in the Python SDK through merged pull requests. Notable fixes included ensuring that the TypeScript SDK preserves final answers and tool states across turns, as well as improvements to command session management. Among new issues, a significant concern was raised regarding GPT-6.2 Sol consuming usage limits much faster than before, prompting user complaints about usage limits despite quotas appearing normal.

#### 🚀 New Releases
- [rust-v0.181.0-alpha.24](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.24) 0.181.0-alpha.24
- [rust-v0.181.0-alpha.23](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.23) 0.181.0-alpha.23

#### ✅ Merged PRs
- [#71015](https://github.com/openai/codex/pull/71015) Add `Thread.queueContext()` to the TypeScript SDK
- [#71014](https://github.com/openai/codex/pull/71014) Expose structured turn failures in the Python SDK
- [#71013](https://github.com/openai/codex/pull/71013) Register dynamic tools when the TypeScript SDK resumes a thread
- [#71012](https://github.com/openai/codex/pull/71012) Preserve turn error classifications in the TypeScript SDK
- [#71011](https://github.com/openai/codex/pull/71011) Keep TypeScript SDK cell requests pending across invalid `wait` calls
- [#71010](https://github.com/openai/codex/pull/71010) Test tenant isolation on cold thread resume in the Python SDK
- [#71006](https://github.com/openai/codex/pull/71006) Show positive balances below one credit as `<1 credit` in `/status`
- [#71004](https://github.com/openai/codex/pull/71004) Test partial title matching in the Python SDK’s `thread_list`
- [#71003](https://github.com/openai/codex/pull/71003) Escape DEL in TOML config overrides generated by the TypeScript SDK
- [#71002](https://github.com/openai/codex/pull/71002) Fix server version parsing in the Python SDK
- [#71001](https://github.com/openai/codex/pull/71001) Keep Python SDK retry delays within `max_delay_s` even with jitter
- [#71000](https://github.com/openai/codex/pull/71000) Recover missed final answers for late Python SDK turn subscribers
- [#70998](https://github.com/openai/codex/pull/70998) Wait for `turn/started` in Python SDK turn control examples
- [#70989](https://github.com/openai/codex/pull/70989) Reveal the current TUI sidebar folder in the system file manager
- [#70985](https://github.com/openai/codex/pull/70985) Launch the TypeScript SDK app server from the caller’s directory
- [#70987](https://github.com/openai/codex/pull/70987) Preserve App Server tool state across turns in the TypeScript SDK
- [#70986](https://github.com/openai/codex/pull/70986) Preserve matching API keys for TypeScript SDK helpers and MCP servers
- [#70984](https://github.com/openai/codex/pull/70984) Keep command sessions alive across TypeScript SDK turns
- [#70980](https://github.com/openai/codex/pull/70980) Guard workspace logins against inherited API keys in the TypeScript SDK
- [#70978](https://github.com/openai/codex/pull/70978) Expose typed turn notifications in the TypeScript SDK
- [#70979](https://github.com/openai/codex/pull/70979) Preserve TypeScript SDK permissions across symlinks and thread resumes
- [#70977](https://github.com/openai/codex/pull/70977) Preserve final answers and streamed item state in the TypeScript SDK
- [#70974](https://github.com/openai/codex/pull/70974) Keep Markdown rendered for line-only jumps in the TUI sidebar
- [#70850](https://github.com/openai/codex/pull/70850) Use `ExtensionMetrics` for the web search payload size histogram
- [#70849](https://github.com/openai/codex/pull/70849) Fix a race in the Sixel preview tests

#### 🐛 New Issues
- [#70915](https://github.com/openai/codex/issues/70915) Giving Cyber security issues for my POS App code reviews `bug` `code-review` `app` `safety-check` 💬1
- [#71016](https://github.com/openai/codex/issues/71016) “At 09:52 Beijing time, the Mac desktop app established a real-time connection, but the voice session timed out during startup. The issue is still reproducible after switching nodes.” `bug` `app` `connectivity` 💬1
- [#70829](https://github.com/openai/codex/issues/70829) [BUG] Codex CLI TUI status bar shows stale Git branch after checkout on Windows `bug` `windows-os` `TUI` `CLI` 💬1
- [#71008](https://github.com/openai/codex/issues/71008) GPT-6.2 Sol consumes the 5-hour usage limit 4–9 times faster than before `bug` `rate-limits` `app` 💬1
- [#71005](https://github.com/openai/codex/issues/71005) Fast can turn itself back on after the next message in the same thread while reasoning effort stays selected `bug` `session` 💬1
- [#70996](https://github.com/openai/codex/issues/70996) [Windows Remote Control] Live updates resume after WebSocket close 4000, but Steer with an image stays unconfirmed `bug` `windows-os` `app` `connectivity` 💬1
- [#70988](https://github.com/openai/codex/issues/70988) [Windows Desktop] Frequent os error 10054 (remote host closed connection) on gpt-6.3-astra with ultra reasoning; switching to gpt-6.2-sol resolves it `bug` `windows-os` `app` `connectivity` 💬1
- [#71019](https://github.com/openai/codex/issues/71019) [Windows][Skydive] Input interruptions while hands-off persist after desktop restart `bug` `windows-os` `app` `computer-use`
- [#71017](https://github.com/openai/codex/issues/71017) Usage limit exceeded despite both 5-hour and weekly quotas showing 100% remaining `bug` `rate-limits` `app`
- [#71009](https://github.com/openai/codex/issues/71009) ChatGPT Sites: saved release fails activation with Unauthorized while previous release remains live `bug` `auth`
- [#71007](https://github.com/openai/codex/issues/71007) Add a hands-free emergency stop to Skydive on Windows `enhancement` `windows-os` `computer-use`
- [#70999](https://github.com/openai/codex/issues/70999) [Windows][Projects] Adding a local folder silently changes "Project-only" memory to "Open" at project creation `bug` `windows-os` `sandbox` `app`
- [#70993](https://github.com/openai/codex/issues/70993) [Accessibility][macOS CLI] VoiceOver loses its reading position in asynchronous question editor while Codex continues working `bug` `TUI` `CLI`
- [#70995](https://github.com/openai/codex/issues/70995) Codex Remote loses visible final-answer text from saved history after a steer `bug` `app` `app-server` `remote`
- [#70992](https://github.com/openai/codex/issues/70992) Clarify completion, waiting, and tool authority in bundled Codex prompts `enhancement` `model-behavior` `CLI` `tool-calls`
- [#70991](https://github.com/openai/codex/issues/70991) [macOS][Skydive] Microphone stays active indefinitely after Skydive is closed (stuck replayd capture stream) `bug` `app` `computer-use`
- [#70990](https://github.com/openai/codex/issues/70990) [Linux/X11] ChatGPT desktop 26.1218.51550 crashes with SIGTRAP (trap int3) when opening detached window during Instagram login in built-in browser `bug` `app` `browser`
- [#70983](https://github.com/openai/codex/issues/70983) Remote Control between Windows PCs: prefer a direct LAN connection and preserve pending Steer messages across handoffs `enhancement` `windows-os` `app` `connectivity`
- [#70982](https://github.com/openai/codex/issues/70982) Customize the Codex desktop interface through a dedicated chat with preview and undo `enhancement` `app` `config`
- [#70981](https://github.com/openai/codex/issues/70981) Windows sandbox — CreateProcessAsUserW failed: 5 (Access is denied) — CLI 0.180.0 `bug` `windows-os` `sandbox` `CLI`

#### 🔒 Closed Issues
- [#70915](https://github.com/openai/codex/issues/70915) Giving Cyber security issues for my POS App code reviews

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,613 · **Open issues:** 2,267 · **Last push:** 1d ago

On December 27, 2026, there were no new releases or merged pull requests for GitHub Copilot CLI, indicating a routine maintenance day. However, three new issues were reported, with notable interest surrounding issue #5862, which addresses a problem where the agent fails to move during development. Additionally, issue #5861 discusses improvements for the Issues Tab, while issue #5859 proposes a feature that would allow users to open the current file in an external editor and easily return to the review process. These discussions highlight ongoing development needs and feature requests from the community.

#### 🐛 New Issues
- [#5862](https://github.com/github/copilot-cli/issues/5862) Agent não sai do lugar com o desenvolvimento `triage`
- [#5861](https://github.com/github/copilot-cli/issues/5861) The Issues Tab `triage`
- [#5859](https://github.com/github/copilot-cli/issues/5859) `/diff`: open the current file in an external editor and return to the review `triage`

#### 🔒 Closed Issues
- [#5427](https://github.com/github/copilot-cli/issues/5427) Concise transcript "N commands" groups render full untruncated command text when collapsed
- [#5679](https://github.com/github/copilot-cli/issues/5679) [Windows] PowerShell ConstrainedLanguage mode (WDAC/AppLocker): wrapper forces exitCode=1 on every succeeding command ($host.SetShouldExit) and aborts before execution when initScripts are present ($Error.RemoveAt)
- [#5735](https://github.com/github/copilot-cli/issues/5735) Resumed sessions get stuck with HTTP 400 after Responses replay strips a required program item ID

### OpenCode (`anomalyco/opencode`)

**Stars:** 236,640 · **Open issues:** 4,032 · **Last push:** 1h ago

On December 27, 2026, OpenCode released version cli-rs-v0.1.0-preview.10 of `opencode-native`, a new terminal client developed in Rust that mirrors the functionality of the existing TUI. Key merged changes included a fix for moving session automations between projects (#72715), an enhancement enabling HTTP/2 negotiation on the default reqwest transport (#76494), and the removal of the Google AI Ultra banner from the homepage (#76478). Notably, the new issue #76457 called for support for Fast Search in the built-in Perplexity web search provider, highlighting ongoing demand for enhanced search capabilities. Other significant reported issues involve unexpected behavior in session management and translation inconsistencies in the macOS application.

#### 🚀 New Releases
- [cli-rs-v0.1.0-preview.10](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.10) opencode-native 0.1.0-preview.10

#### ✅ Merged PRs
- [#72715](https://github.com/anomalyco/opencode/pull/72715) fix(core): move a session's automations with it to another project
- [#76494](https://github.com/anomalyco/opencode/pull/76494) feat(ai-rs): enable HTTP/2 negotiation on default reqwest transport
- [#76489](https://github.com/anomalyco/opencode/pull/76489) fix(ai): revert ending Anthropic replies at message_stop
- [#76478](https://github.com/anomalyco/opencode/pull/76478) feat(site): remove the Google AI Ultra banner from the homepage

#### 🐛 New Issues
- [#76457](https://github.com/anomalyco/opencode/issues/76457) [FEATURE]: Support Fast Search in the built-in Perplexity web search provider `pending close` `triaging` `type/feature` `area/plugins` 💬6
- [#76454](https://github.com/anomalyco/opencode/issues/76454) Приложение 2.6.7 (macOS): длинные сообщения помощника показываются в английском переводе, короткие — по-русски [Desktop app 2.6.7: long assistant messages shown machine-translated to English] `triaging` `type/bug` `area/desktop` `version/v2` 💬4
- [#76476](https://github.com/anomalyco/opencode/issues/76476) [FEATURE]: mini: add slash commands for Ctrl+P actions `pending close` `triaging` `type/feature` `area/tui` 💬4
- [#76405](https://github.com/anomalyco/opencode/issues/76405) check whether their free access `pending close` `triaging` `type/feature` `area/desktop` 💬4
- [#76406](https://github.com/anomalyco/opencode/issues/76406) "edit" tool brittle causing models to escape to Python or sed to edit files `triaging` `type/bug` `area/core` `version/v2` 💬4
- [#76431](https://github.com/anomalyco/opencode/issues/76431) Interrupted session continues retrying in-flight LLM request indefinitely in opencode-cli serve `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬4
- [#76390](https://github.com/anomalyco/opencode/issues/76390) [FEATURE]: permissions: let MCP tool annotations (destructiveHint / idempotentHint) drive the confirmation prompt `type/feature` `area/core` `version/v2` `platform/windows` 💬3
- [#76486](https://github.com/anomalyco/opencode/issues/76486) console: enabled NVIDIA BYOK image models return disabled in /api/v2/config `type/bug` `area/providers` `version/v2` 💬3
- [#76483](https://github.com/anomalyco/opencode/issues/76483) cli: opencode stats prints 1000k instead of 1m `type/bug` `status/repro-simulated` `area/cli` `version/v2` 💬2
- [#76488](https://github.com/anomalyco/opencode/issues/76488) Ending Anthropic Messages streams at message_stop drops HTTP/1.1 keep-alive `status/repro-simulated` 💬2
- [#76481](https://github.com/anomalyco/opencode/issues/76481) core: automation times ending in GMT are read in the automation's time zone `reproduced` `type/bug` `area/core` `version/v2` 💬2
- [#76479](https://github.com/anomalyco/opencode/issues/76479) codemode: tool signature is unknown when the input schema has anyOf of required `type/bug` `status/repro-simulated` `area/mcp` `version/v2` 💬2
- [#76451](https://github.com/anomalyco/opencode/issues/76451) [FEATURE]: Mirror conversations across devices signed in with the same account `type/feature` `area/sessions-storage` `version/v2` `platform/windows` 💬2
- [#76408](https://github.com/anomalyco/opencode/issues/76408) Standalone runs return provider.no-route for DeepSeek Flash and Pro on v2.6.7 `type/bug` `area/cli` `version/v2` `platform/macos` 💬2
- [#76465](https://github.com/anomalyco/opencode/issues/76465) Archived sessions (opencode run --archived) still send push notifications to the phone `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#76459](https://github.com/anomalyco/opencode/issues/76459) desktop: line comments on Git changes fail when diff.mnemonicPrefix=true `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#76505](https://github.com/anomalyco/opencode/issues/76505) Unable to clear old subagents. `type/bug` `area/core` `version/v2` `platform/macos` 💬1
- [#76501](https://github.com/anomalyco/opencode/issues/76501) [FEATURE]: Desktop: show estimated prompt cache lifetime next to context usage `type/feature` `area/desktop` `version/v2` 💬1
- [#76498](https://github.com/anomalyco/opencode/issues/76498) [FEATURE]: Windows level sandbox `type/feature` `area/core` `platform/windows` 💬1
- [#76495](https://github.com/anomalyco/opencode/issues/76495) Claude Haiku 5.5 — Invalid thinking signature on second request in fresh Go Plus session `type/bug` `area/providers` `inference/go` `version/v2` 💬1
- [#76492](https://github.com/anomalyco/opencode/issues/76492) [Bug]: Web UI shows the same session twice in the tab strip when the server is opened under two URLs (2.6.7) `type/bug` `area/web` `version/v2` `platform/linux` 💬1
- [#76485](https://github.com/anomalyco/opencode/issues/76485) crash `type/bug` 💬1
- [#76477](https://github.com/anomalyco/opencode/issues/76477) websearch: "random" does not fail over on HTTP 500, and the session stays on the failing provider `type/bug` `area/core` `version/v2` `platform/macos` 💬1
- [#76474](https://github.com/anomalyco/opencode/issues/76474) [反馈] 桌面端权限弹窗：正文未汉化 `type/bug` `area/desktop` `version/v2` `platform/macos` 💬1
- [#76473](https://github.com/anomalyco/opencode/issues/76473) desktop: pending messages have no visible actions, so Move to queue is only on right-click `type/feature` `area/desktop` `version/v2` 💬1
- [#76471](https://github.com/anomalyco/opencode/issues/76471) Two sessions created on diff devices in the same project do not group together in sidebar. `triaging` `type/bug` `area/desktop` `version/v2` 💬1
- [#76464](https://github.com/anomalyco/opencode/issues/76464) desktop: Right Alt on Korean layout opens the app menu instead of only toggling Han/Eng `type/bug` `area/desktop` `version/v2` `platform/windows` 💬1
- [#76463](https://github.com/anomalyco/opencode/issues/76463) V1: a deny rule added to opencode.json does not apply to the open session `type/bug` `area/core` `version/v1` `platform/linux` 💬1
- [#76462](https://github.com/anomalyco/opencode/issues/76462) [Nix] v2.6.7 release tag is unbuildable for both CLI and desktop — release tags ship stale hashes `reproduced` `type/bug` `area/install-upgrade` `version/v2` 💬1

#### 🔒 Closed Issues
- [#76221](https://github.com/anomalyco/opencode/issues/76221) [Bug] Session fails with "Upstream response was not valid JSON" during a model request
- [#76457](https://github.com/anomalyco/opencode/issues/76457) [FEATURE]: Support Fast Search in the built-in Perplexity web search provider
- [#76454](https://github.com/anomalyco/opencode/issues/76454) Приложение 2.6.7 (macOS): длинные сообщения помощника показываются в английском переводе, короткие — по-русски [Desktop app 2.6.7: long assistant messages shown machine-translated to English]
- [#76405](https://github.com/anomalyco/opencode/issues/76405) check whether their free access
- [#76406](https://github.com/anomalyco/opencode/issues/76406) "edit" tool brittle causing models to escape to Python or sed to edit files
- [#72708](https://github.com/anomalyco/opencode/issues/72708) automation: session.move to another project leaves the session's code automations behind; they pause on their next run
- [#76488](https://github.com/anomalyco/opencode/issues/76488) Ending Anthropic Messages streams at message_stop drops HTTP/1.1 keep-alive
- [#76408](https://github.com/anomalyco/opencode/issues/76408) Standalone runs return provider.no-route for DeepSeek Flash and Pro on v2.6.7
- [#76505](https://github.com/anomalyco/opencode/issues/76505) Unable to clear old subagents.
- [#76498](https://github.com/anomalyco/opencode/issues/76498) [FEATURE]: Windows level sandbox
- [#76492](https://github.com/anomalyco/opencode/issues/76492) [Bug]: Web UI shows the same session twice in the tab strip when the server is opened under two URLs (2.6.7)
- [#76485](https://github.com/anomalyco/opencode/issues/76485) crash
- [#76477](https://github.com/anomalyco/opencode/issues/76477) websearch: "random" does not fail over on HTTP 500, and the session stays on the failing provider
- [#76474](https://github.com/anomalyco/opencode/issues/76474) [反馈] 桌面端权限弹窗：正文未汉化
- [#76463](https://github.com/anomalyco/opencode/issues/76463) V1: a deny rule added to opencode.json does not apply to the open session

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,605 · **Open issues:** 2,584 · **Last push:** <1h ago

On December 27, 2026, Qwen Code released version 0.32.0, introducing a breaking change where the serve functionality now preserves relative imports and runs Skills from installed paths, enhancing discovery and permissions. Additionally, the nightly build v0.32.0-nightly.20261226.5f94f7f4 addressed several testing improvements, such as conflict recovery classification. Significant merged features included the addition of a Personal Worker directory browser for workspace creation and new CLI commands for worker roots/service and loopback SSH tunnel pairing. A notable issue raised today involves the ACP child timing out during the session load, highlighting potential session initialization concerns.

#### 🚀 New Releases
- [v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0) Release v0.32.0
- [v0.32.0-nightly.20261226.5f94f7f4](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0-nightly.20261226.5f94f7f4) Release v0.32.0-nightly.20261226.5f94f7f4
- [sdk-typescript-v0.1.62](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.62) SDK TypeScript Release v0.1.62
- [desktop-v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.32.0) Qwen Code Desktop v0.32.0

#### ✅ Merged PRs
- [#22603](https://github.com/QwenLM/qwen-code/pull/22603) fix(serve): restore cold worktree parents before sub-session completion delivery
- [#22632](https://github.com/QwenLM/qwen-code/pull/22632) feat(managed-agent): add Personal Worker directory browser to workspace creation dialog
- [#22634](https://github.com/QwenLM/qwen-code/pull/22634) feat(worker,web-shell): add worker roots/service CLI commands and loopback SSH tunnel pairing guidance
- [#22644](https://github.com/QwenLM/qwen-code/pull/22644) fix(core): stop what a managed Shell command leaves holding its output
- [#22648](https://github.com/QwenLM/qwen-code/pull/22648) fix(serve): Keep asking for a tool after a lost status read
- [#22651](https://github.com/QwenLM/qwen-code/pull/22651) fix(managed-agent): Stop a rename from asking a Harness to claim the Session

#### 🐛 New Issues
- [#22610](https://github.com/QwenLM/qwen-code/issues/22610) bug(daemon/desktop): ACP child never receives the initialize request — session load 504 "AcpSessionBridge initialize timed out" (child idles in kevent; CLI serve unaffected) `priority/P1` `type/bug` `category/core` `scope/session-management` 💬4
- [#22665](https://github.com/QwenLM/qwen-code/issues/22665) A deny rule added to settings.json during a session is silently ignored until restart `priority/P2` `type/bug` `category/configuration` `scope/settings` 💬3
- [#22638](https://github.com/QwenLM/qwen-code/issues/22638) Managed Agent: renaming a Session with no Turn can repeatedly consume a Harness claim slot `priority/P2` `type/bug` `scope/session-management` `managed-agent-server` 💬2
- [#22667](https://github.com/QwenLM/qwen-code/issues/22667) Support per-invocation reasoning effort selection in headless CLI mode `priority/P3` `status/needs-triage` `type/feature-request` `category/cli` 💬2
- [#22653](https://github.com/QwenLM/qwen-code/issues/22653) Managed Agent: Support Plan mode in Hosted Sessions with Hooks or MCP `priority/P1` `type/feature-request` `scope/session-management` `status/ready-for-human` 💬2
- [#22652](https://github.com/QwenLM/qwen-code/issues/22652) Managed Agent: Allow manual context compression after idle suspension `priority/P1` `status/needs-triage` `type/feature-request` `scope/session-management` 💬2
- [#22639](https://github.com/QwenLM/qwen-code/issues/22639) Managed Agent: recovery reports nextTurnAllowed=false after the first Turn times out before a Harness claim `priority/P2` `type/bug` `managed-agent-server` 💬2
- [#22650](https://github.com/QwenLM/qwen-code/issues/22650) Managed Agent: a timed-out MCP read of a Session with no Turn can repeatedly consume a Harness claim slot `priority/P2` `type/bug` `scope/session-management` `status/ready-for-human` 💬2
- [#22647](https://github.com/QwenLM/qwen-code/issues/22647) Managed Agent: Hosted read_file rejects the path advertised for a truncated tool result `priority/P1` `type/bug` `category/tools` `area: managed` 💬2
- [#22636](https://github.com/QwenLM/qwen-code/issues/22636) Bug: lightweightReplayConfigCache (daemon-transcript-replay) omits usageStatisticsEnabled and modelCatalogRefreshEnabled `priority/P2` `type/bug` `category/telemetry` `scope/data-privacy` 💬2
- [#22596](https://github.com/QwenLM/qwen-code/issues/22596) [Bug] /compress-fast always uses 1600 tokens per image regardless of imageTokenEstimate `priority/P2` `type/bug` `category/core` `scope/token-management` 💬2
- [#22614](https://github.com/QwenLM/qwen-code/issues/22614) Private security report sent on 20 Dec, no reply yet: asking for a receipt confirmation and how to submit the fix `priority/P2` `type/question` `category/security` `scope/vulnerability` 💬2
- [#22601](https://github.com/QwenLM/qwen-code/issues/22601) Web Shell preview blocks the Vite harness WebSocket on port 24678 `priority/P3` `type/bug` `scope/testing` `scope/web-shell` 💬2
- [#22584](https://github.com/QwenLM/qwen-code/issues/22584) bug(core): Idle microcompaction undercounts retained media when user and tool images are mixed `priority/P3` `type/bug` `category/core` `scope/token-management` 💬2
- [#22645](https://github.com/QwenLM/qwen-code/issues/22645) Main CI failed: E2E Tests — interactive/workflow-completion.test.ts > … > delivers 'WORKFLOW_COLLECTION_RESULT_12176' once `status/needs-triage` `type/bug` 💬1
- [#22611](https://github.com/QwenLM/qwen-code/issues/22611) Main CI failed: Qwen Code CI — src/agents/team/team-manager.safeguards.test.ts > … > does not force-stop a teammate that responds with shutd… `status/needs-triage` `type/bug` 💬1
- [#22568](https://github.com/QwenLM/qwen-code/issues/22568) Main CI failed: Qwen Code CI — src/managed-local-storage-doctor.test.ts > … > supports verified non-destructive restore of database + state/… `status/needs-triage` `type/bug` 💬1
- [#22668](https://github.com/QwenLM/qwen-code/issues/22668) Main CI failed: Qwen Code CI — src/managed-runtime-session-worker.post-hook.process.test.ts > … > reports an unknown outcome with a settled … (+2 more) `status/needs-triage` `type/bug`
- [#22590](https://github.com/QwenLM/qwen-code/issues/22590) Main CI failed: Managed Agent gate — HostedExternalWorkerRestartIT.mcpAndHookSessionContinuesAndClosesOnARestartedExternalWorker(boolean)[2] `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-27)
- [#20783](https://github.com/QwenLM/qwen-code/issues/20783) Main CI failed: E2E Tests — no test identified (latest: 2026-12-26)
- [#17734](https://github.com/QwenLM/qwen-code/issues/17734) Main CI failed: Managed Agent loop verification — no test identified (latest: 2026-12-26)
- [#21246](https://github.com/QwenLM/qwen-code/issues/21246) Main CI failed: Managed Agent gate — ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch (+1 more)
- [#21381](https://github.com/QwenLM/qwen-code/issues/21381) Main CI failed: Managed Agent gate — no test identified (latest: 2026-12-26)
- [#21296](https://github.com/QwenLM/qwen-code/issues/21296) Main CI failed: Managed Agent gate — HostedAutomationFaultGatesIT.fg11bHarnessStoreFaultsNeverRunTwiceOnMySql (+1 more)
- [#22449](https://github.com/QwenLM/qwen-code/issues/22449) Main CI failed: Managed Agent gate — HostedAutomationSpringCrashIT.fg11f2PublisherDeathBeforeWriteRefusesOnMySql
- [#14674](https://github.com/QwenLM/qwen-code/issues/14674) Managed Agent: follow-ups from Hosted Session journal lease recovery (#13650, #14570)
- [#14392](https://github.com/QwenLM/qwen-code/issues/14392) Tiered Java CI gates for pull requests and main pushes, keeping the nightly full suite
- [#22357](https://github.com/QwenLM/qwen-code/issues/22357) Managed Agent: a recovery-blocked Turn can stay active indefinitely even when event pushes succeed
- [#14127](https://github.com/QwenLM/qwen-code/issues/14127) Deferred review findings from PR #13902: feat: project agent identity and Agent Team delivery onto the client surface
- [#22610](https://github.com/QwenLM/qwen-code/issues/22610) bug(daemon/desktop): ACP child never receives the initialize request — session load 504 "AcpSessionBridge initialize timed out" (child idles in kevent; CLI serve unaffected)
- [#14426](https://github.com/QwenLM/qwen-code/issues/14426) Deferred review findings from PR #14385: feat(ci): compile the Java modules on pull requests and on pushes to main
- [#14455](https://github.com/QwenLM/qwen-code/issues/14455) Memory index: a title that fills the line budget still drops the description hook
- [#13413](https://github.com/QwenLM/qwen-code/issues/13413) bug(hosted): a transient Managed Session Store outage permanently stops Session log writes, wedging the running Turn
- [#22496](https://github.com/QwenLM/qwen-code/issues/22496) Main CI failed: Qwen Code CI — src/tools/mcp-client-manager.bundled-generated-ui.test.ts > … > executes a real bundled integrations/generate…
- [#22174](https://github.com/QwenLM/qwen-code/issues/22174) Main CI failed: tui-parity — installed/npm-opentui.test.ts [ installed/npm-opentui.test.ts ]
- [#22638](https://github.com/QwenLM/qwen-code/issues/22638) Managed Agent: renaming a Session with no Turn can repeatedly consume a Harness claim slot
- [#22639](https://github.com/QwenLM/qwen-code/issues/22639) Managed Agent: recovery reports nextTurnAllowed=false after the first Turn times out before a Harness claim
- [#22650](https://github.com/QwenLM/qwen-code/issues/22650) Managed Agent: a timed-out MCP read of a Session with no Turn can repeatedly consume a Harness claim slot
- [#22645](https://github.com/QwenLM/qwen-code/issues/22645) Main CI failed: E2E Tests — interactive/workflow-completion.test.ts > … > delivers 'WORKFLOW_COLLECTION_RESULT_12176' once
- [#22611](https://github.com/QwenLM/qwen-code/issues/22611) Main CI failed: Qwen Code CI — src/agents/team/team-manager.safeguards.test.ts > … > does not force-stop a teammate that responds with shutd…
- [#22568](https://github.com/QwenLM/qwen-code/issues/22568) Main CI failed: Qwen Code CI — src/managed-local-storage-doctor.test.ts > … > supports verified non-destructive restore of database + state/…
- [#22590](https://github.com/QwenLM/qwen-code/issues/22590) Main CI failed: Managed Agent gate — HostedExternalWorkerRestartIT.mcpAndHookSessionContinuesAndClosesOnARestartedExternalWorker(boolean)[2]

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#525](https://github.com/anthropics/skills/pull/525) Add pyxel skill for retro game development
- [#2019](https://github.com/anthropics/skills/pull/2019) fix(xlsx): resolve worksheet-scoped defined names and aliases in external_links_at_risk

_Quiet today: Gemini CLI_

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 396,876 · **Open issues:** 10,311 · **Last push:** <1h ago

On December 27, 2026, OpenClaw saw no new releases, but several significant fixes were merged to enhance its functionality and usability. Notable changes included a fix to stop the Control UI tabs from getting stuck on outdated versions after updates and an update to ensure that notifications for reviews are displayed correctly per individual. The system also improved compatibility for plugin command arguments on Windows and optimized the handling of background model usage traces. Among the newly reported issues, a bug related to the Gateway diagnostics export that silently overwrites files when an output path ends with a trailing slash on POSIX systems has drawn attention.

#### ✅ Merged PRs
- [#233782](https://github.com/openclaw/openclaw/pull/233782) fix(ui): stop open Control UI tabs from getting stuck on the old version after an update
- [#233775](https://github.com/openclaw/openclaw/pull/233775) fix(test): keep the sidebar reload check from blocking itself
- [#233770](https://github.com/openclaw/openclaw/pull/233770) fix: keep an on-exit automation's working directory when you edit its command
- [#233734](https://github.com/openclaw/openclaw/pull/233734) fix: show one Notifications row per person when several messages wait for review
- [#232605](https://github.com/openclaw/openclaw/pull/232605) fix: apply new A2A agent routes without a Gateway restart
- [#233685](https://github.com/openclaw/openclaw/pull/233685) fix: keep cron announcements and background model usage in their traces
- [#233545](https://github.com/openclaw/openclaw/pull/233545) fix: show command output recovered after a restart as a collapsed, readable block
- [#233326](https://github.com/openclaw/openclaw/pull/233326) fix: let Windows contributors check docs formatting without exceeding the command line limit
- [#233715](https://github.com/openclaw/openclaw/pull/233715) fix: keep plugin data from before a compaction in subagent forks
- [#233741](https://github.com/openclaw/openclaw/pull/233741) fix(test): wait for iOS gateway setup to close before checking touch readiness
- [#233769](https://github.com/openclaw/openclaw/pull/233769) fix: pass plugin command arguments and input on Windows MXC
- [#233772](https://github.com/openclaw/openclaw/pull/233772) fix(ci): advance the sidebar reload clock while waiting for rows
- [#232894](https://github.com/openclaw/openclaw/pull/232894) fix: keep GPT replies as short through ClawRouter as with a direct OpenAI key
- [#233765](https://github.com/openclaw/openclaw/pull/233765) chore(i18n): refresh native locales
- [#233729](https://github.com/openclaw/openclaw/pull/233729) chore(i18n): refresh native locales
- [#233724](https://github.com/openclaw/openclaw/pull/233724) fix: tell Mac users when their account has too many devices
- [#233219](https://github.com/openclaw/openclaw/pull/233219) fix: keep QQBot group tools blocked when their policy can't be converted
- [#233737](https://github.com/openclaw/openclaw/pull/233737) fix(fal): omit unsupported image format overrides for Krea 2
- [#233738](https://github.com/openclaw/openclaw/pull/233738) refactor(xiaomi): derive MiMo reasoning defaults from agent profiles
- [#233736](https://github.com/openclaw/openclaw/pull/233736) fix(gateway): suppress truncated composer suggestions
- [#233058](https://github.com/openclaw/openclaw/pull/233058) fix: check the page before repeating a timed-out browser action
- [#233742](https://github.com/openclaw/openclaw/pull/233742) fix: stop telling people to restart the Gateway after changing session discovery
- [#233739](https://github.com/openclaw/openclaw/pull/233739) fix(ci): align palette E2E fixtures with search contracts
- [#233728](https://github.com/openclaw/openclaw/pull/233728) fix(ios): keep the full code of a stopped reply in the open pane
- [#233731](https://github.com/openclaw/openclaw/pull/233731) fix(ci): remove the unused palette filter re-export
- [#229033](https://github.com/openclaw/openclaw/pull/229033) fix: keep recovery kit controls clear of member devices
- [#233536](https://github.com/openclaw/openclaw/pull/233536) fix(android): show when chat is waiting for subagents
- [#228999](https://github.com/openclaw/openclaw/pull/228999) fix: keep worktree repositories visible before deletion
- [#233668](https://github.com/openclaw/openclaw/pull/233668) fix: keep pasted text after recalling /help in Web Chat
- [#233727](https://github.com/openclaw/openclaw/pull/233727) ci: update Windows link diagnostic artifact uploads
- [#229089](https://github.com/openclaw/openclaw/pull/229089) fix: keep the selected secret name visible when editing allowed hosts
- [#229049](https://github.com/openclaw/openclaw/pull/229049) fix: keep portal previews visible when scrolling the app list
- [#233525](https://github.com/openclaw/openclaw/pull/233525) fix(sessions): check a waiting message again when its turn starts
- [#224354](https://github.com/openclaw/openclaw/pull/224354) fix(ui): keep Send available while the previous message is uploading
- [#233725](https://github.com/openclaw/openclaw/pull/233725) fix(ci): count PostgreSQL spans after the naming update
- [#229046](https://github.com/openclaw/openclaw/pull/229046) fix: keep Agent Files controls visible on phones
- [#233553](https://github.com/openclaw/openclaw/pull/233553) fix: reduce timeouts opening long Claude CLI chats
- [#233707](https://github.com/openclaw/openclaw/pull/233707) test(daemon): run native launchd tests in macOS CI
- [#223124](https://github.com/openclaw/openclaw/pull/223124) fix(chat): keep leading punctuation in chat instead of treating it as Bash
- [#233621](https://github.com/openclaw/openclaw/pull/233621) fix: keep Enter from steering a newer queued message first
- [#233651](https://github.com/openclaw/openclaw/pull/233651) feat(ios): keep the chat open beside widgets, code and diagrams on iPhone Duo
- [#233563](https://github.com/openclaw/openclaw/pull/233563) feat: find archived chats by message and rank closer word matches first
- [#227835](https://github.com/openclaw/openclaw/pull/227835) docs(models): document --status-json, --status-plain, and --agent on bare openclaw models
- [#233485](https://github.com/openclaw/openclaw/pull/233485) feat(ios): the agent's avatar melts into the Dynamic Island as you scroll its profile
- [#233649](https://github.com/openclaw/openclaw/pull/233649) fix: keep the system CA setting when a node service is reinstalled
- [#233705](https://github.com/openclaw/openclaw/pull/233705) fix(ci): recreate the restore-conflict fixture parent
- [#232294](https://github.com/openclaw/openclaw/pull/232294) feat: keep saved automations up to date when you mention a change of plans
- [#231576](https://github.com/openclaw/openclaw/pull/231576) feat(database): limit how many Doctor server recovery captures PostgreSQL keeps
- [#232103](https://github.com/openclaw/openclaw/pull/232103) fix(id-cli): refuse `id rebind` prompt when stdin is not a terminal
- [#233688](https://github.com/openclaw/openclaw/pull/233688) chore(ci): refresh Rust cache for native checks
- [#233683](https://github.com/openclaw/openclaw/pull/233683) fix(ci): preserve settled Home position in the split test
- [#233581](https://github.com/openclaw/openclaw/pull/233581) fix(ios): stop saying a chat couldn’t load while the app reconnects
- [#233673](https://github.com/openclaw/openclaw/pull/233673) fix(ui): verify Lobsterdex card positions across visit updates
- [#233513](https://github.com/openclaw/openclaw/pull/233513) fix(ios): keep the last message visible when a pill appears above the composer
- [#233473](https://github.com/openclaw/openclaw/pull/233473) fix(deps): use supported Glob in npm cache tooling
- [#233541](https://github.com/openclaw/openclaw/pull/233541) fix: show the expected format when a KEY=VALUE option is mistyped
- [#233589](https://github.com/openclaw/openclaw/pull/233589) fix: show table names in PostgreSQL traces
- [#233540](https://github.com/openclaw/openclaw/pull/233540) fix: keep your place in the chat when you queue a message
- [#233560](https://github.com/openclaw/openclaw/pull/233560) fix(ios): pair simulators in worktrees with long temporary paths
- [#233671](https://github.com/openclaw/openclaw/pull/233671) fix(ui): catch incomplete asset counts in first-visit tests
- [#233532](https://github.com/openclaw/openclaw/pull/233532) improve: wait until the chat layout menu opens to build its actions
- [#233665](https://github.com/openclaw/openclaw/pull/233665) chore: catch regressions in how Stop handles saving and delivered subagent results
- [#233420](https://github.com/openclaw/openclaw/pull/233420) fix: tell people why their browser couldn't be set up for remote access
- [#233670](https://github.com/openclaw/openclaw/pull/233670) fix(daemon): check macOS service membership one process at a time
- [#233634](https://github.com/openclaw/openclaw/pull/233634) improve(ui): tie the captured browser error to the Enter request
- [#233674](https://github.com/openclaw/openclaw/pull/233674) fix: tell a parent agent plainly why its stalled helper stopped
- [#233675](https://github.com/openclaw/openclaw/pull/233675) fix: say a reply ran out of time instead of stalling
- [#233125](https://github.com/openclaw/openclaw/pull/233125) improve(ui): show only new requests on the Notifications badge
- [#233616](https://github.com/openclaw/openclaw/pull/233616) improve(cli): verify which subagent a local run reports as cancelled
- [#185921](https://github.com/openclaw/openclaw/pull/185921) feat(tui): add screen reader mode
- [#233546](https://github.com/openclaw/openclaw/pull/233546) fix: keep failed chat-learning runs out of time and token estimates
- [#233235](https://github.com/openclaw/openclaw/pull/233235) fix(models): honor --json for fallback write commands
- [#233664](https://github.com/openclaw/openclaw/pull/233664) fix(ui): count every chat send in the model picker test
- [#233666](https://github.com/openclaw/openclaw/pull/233666) docs: say which finished subagents are kept after a Stop
- [#233334](https://github.com/openclaw/openclaw/pull/233334) docs(onboard): clarify quickstart keeps token, password, or trusted-proxy auth, not explicit none
- [#233635](https://github.com/openclaw/openclaw/pull/233635) improve(agents): verify the content counted by prompt budgets
- [#233413](https://github.com/openclaw/openclaw/pull/233413) fix: keep a direct WebRTC Talk call quiet when Stop cancels its lookup
- [#233662](https://github.com/openclaw/openclaw/pull/233662) test(update): let the update failure tests run on their own
- [#233629](https://github.com/openclaw/openclaw/pull/233629) fix(test): stop the case agent isolation check from failing on turn order
- [#233658](https://github.com/openclaw/openclaw/pull/233658) fix(ci): restore the dependency check for reminder offers
- [#233278](https://github.com/openclaw/openclaw/pull/233278) fix(plugins): reject empty --root and --entry in plugins validate
- [#233630](https://github.com/openclaw/openclaw/pull/233630) improve(ui): verify which service worker controls the reloaded tab
- [#233608](https://github.com/openclaw/openclaw/pull/233608) fix(update): recognize an npm install when another npm is beside Node
- [#233590](https://github.com/openclaw/openclaw/pull/233590) fix(telegram): keep who can use your bot in groups the same when Doctor restores paired people
- [#233598](https://github.com/openclaw/openclaw/pull/233598) fix: say why a chat stopped when another chat started the turn
- [#233641](https://github.com/openclaw/openclaw/pull/233641) fix: save the Stop and reconnect proof video
- [#233633](https://github.com/openclaw/openclaw/pull/233633) chore(ci): update Python setup to 7.1.0
- [#233639](https://github.com/openclaw/openclaw/pull/233639) fix: make a retried Stop or reset wait for subagent results still being saved
- [#233640](https://github.com/openclaw/openclaw/pull/233640) fix: clean up self-deleting subagents after Stop when their results already arrived
- [#233587](https://github.com/openclaw/openclaw/pull/233587) feat: let people who search past chats switch to Knowledge
- [#233614](https://github.com/openclaw/openclaw/pull/233614) improve(ui): distinguish a new chat send from its reconnect retry
- [#233393](https://github.com/openclaw/openclaw/pull/233393) fix: start new threads quickly from very long chats
- [#233601](https://github.com/openclaw/openclaw/pull/233601) improve(ui): verify which Gateway request resolves a wait and why it times out
- [#233612](https://github.com/openclaw/openclaw/pull/233612) fix(ci): keep chat adoption helpers private
- [#232209](https://github.com/openclaw/openclaw/pull/232209) feat: offer reminders in chat when you mention a trip, deadline or price
- [#228198](https://github.com/openclaw/openclaw/pull/228198) fix: skip oversized legacy Git launchers before reading them
- [#222902](https://github.com/openclaw/openclaw/pull/222902) fix: keep the sidebar chat you point at in place during live updates
- [#233002](https://github.com/openclaw/openclaw/pull/233002) fix(diagnostics-otel): OTel traces label tool-call turns with the standard tool_call finish reason
- [#233625](https://github.com/openclaw/openclaw/pull/233625) fix(test): wait for the comment preview to open before clicking Edit or Delete
- [#233627](https://github.com/openclaw/openclaw/pull/233627) fix(test): stop the login gate test from missing the incompatible versions message
- [#233092](https://github.com/openclaw/openclaw/pull/233092) fix(cli): reject blank --version on skills library import
- [#233615](https://github.com/openclaw/openclaw/pull/233615) fix(test): keep the hourly Knowledge test job from running out of memory
- [#233418](https://github.com/openclaw/openclaw/pull/233418) fix(google): keep Gemini CLI chats going when tools are limited
- [#233594](https://github.com/openclaw/openclaw/pull/233594) improve(ui): tie a saved chat error to the send that failed
- [#231388](https://github.com/openclaw/openclaw/pull/231388) fix: keep automations listed while the Gateway is disconnected
- [#233346](https://github.com/openclaw/openclaw/pull/233346) fix: show when chat is restoring an earlier send
- [#233091](https://github.com/openclaw/openclaw/pull/233091) fix(channels): reject blank --channel in channels resolve before selection
- [#233606](https://github.com/openclaw/openclaw/pull/233606) test(ui): activate offline Stop without the pointer guard
- [#224304](https://github.com/openclaw/openclaw/pull/224304) fix: keep large forked histories from interrupting session creation
- [#233561](https://github.com/openclaw/openclaw/pull/233561) fix(linux): update the desktop runtime to patched glib
- [#233622](https://github.com/openclaw/openclaw/pull/233622) chore(i18n): refresh native locales
- [#233586](https://github.com/openclaw/openclaw/pull/233586) improve(ui): keep fake microphone tests independent of audio hardware
- [#191316](https://github.com/openclaw/openclaw/pull/191316) fix(android): say when a chat file is outside the allowlist
- [#233582](https://github.com/openclaw/openclaw/pull/233582) improve(ui): explain why an offline draft did not commit
- [#233576](https://github.com/openclaw/openclaw/pull/233576) fix: show new join requests without reloading Remote access
- [#232667](https://github.com/openclaw/openclaw/pull/232667) fix: honor explicit Full access for Codex session sends
- [#233388](https://github.com/openclaw/openclaw/pull/233388) fix: stop the voice mid-answer when you press Stop in a Talk call
- [#233436](https://github.com/openclaw/openclaw/pull/233436) fix: return JSON when changing model auth order
- [#231411](https://github.com/openclaw/openclaw/pull/231411) fix: run every first message sent together to a new chat
- [#233480](https://github.com/openclaw/openclaw/pull/233480) improve(cli): catch misleading advice in update preview tests
- [#232962](https://github.com/openclaw/openclaw/pull/232962) fix(doctor): keep the selected profile in command owner bootstrap hints
- [#233274](https://github.com/openclaw/openclaw/pull/233274) build(deps): bump glob from 13.0.6 to 13.0.7
- [#233012](https://github.com/openclaw/openclaw/pull/233012) fix(plugins): reject blank --root in plugins lint and pack
- [#233575](https://github.com/openclaw/openclaw/pull/233575) test: expect background commands to read as running in session history
- [#231403](https://github.com/openclaw/openclaw/pull/231403) fix: keep split chats still when Main is one of them
- [#233435](https://github.com/openclaw/openclaw/pull/233435) fix(deps): use patched Axios in Feishu and Teams
- [#233562](https://github.com/openclaw/openclaw/pull/233562) chore(i18n): refresh native locales
- [#233551](https://github.com/openclaw/openclaw/pull/233551) chore: test Playwright callbacks when host string compilation is disabled

#### 🐛 New Issues
- [#233548](https://github.com/openclaw/openclaw/issues/233548) [Feature/clarification] Supported least-privilege native node exec auto-review for headless System-origin runs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬6
- [#233391](https://github.com/openclaw/openclaw/issues/233391) [Bug]: Saving one short message in a long chat re-reads the whole chat window while every other chat of that agent waits to save `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬6
- [#233187](https://github.com/openclaw/openclaw/issues/233187) models fallbacks and image-fallbacks write commands do not honor --json `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#233445](https://github.com/openclaw/openclaw/issues/233445) [Bug]: Defender flags openclaw-2026.12.21.tgz as Trojan:Script/Wacatac.H!ml (possible false positive) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-info` 💬3
- [#233515](https://github.com/openclaw/openclaw/issues/233515) [Bug]: macOS npm global install converted to managed git-install release keeps Install: unknown and update --dry-run refuses (installation-unclassified), real update works `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬3
- [#233442](https://github.com/openclaw/openclaw/issues/233442) Control UI optimistically steers server text slash commands above live replies even though Gateway unconditionally queues them `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#233509](https://github.com/openclaw/openclaw/issues/233509) Mattermost inbound stuck forever: "Parent fork target already contains another transcript" blocks the agent's channel lane `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#233190](https://github.com/openclaw/openclaw/issues/233190) models auth order set and clear do not honor --json unlike order get `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#233511](https://github.com/openclaw/openclaw/issues/233511) [Bug]: backup sqlite create refuses agent databases whose foreign_key_check fails due to cold-archived transcripts `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:other` 💬3
- [#233451](https://github.com/openclaw/openclaw/issues/233451) [Bug]: Gateway diagnostics export silently overwrites an existing regular file when --output ends with a trailing slash on POSIX `bug` `no-stale` `bug:behavior` `P1` 💬3
- [#233689](https://github.com/openclaw/openclaw/issues/233689) [Bug]: `@openclaw/acpx` Antigravity error parser misses `agy` 1.6.1 `⚠ agent executor error:` and multi-line retry-exhaustion notices, skipping retry and model fallback `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#233677](https://github.com/openclaw/openclaw/issues/233677) Restore split puts the chat in the narrow side panel after a dashboard opens full size `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#233646](https://github.com/openclaw/openclaw/issues/233646) [Bug]: macOS gateway stop refuses under load because the service membership check gives ps only 2 seconds `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#233549](https://github.com/openclaw/openclaw/issues/233549) [Bug]: doctor --fix livelocks on its own sqlite-maintenance state lock (2026.12.21, Linux) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#233441](https://github.com/openclaw/openclaw/issues/233441) Control UI "Last updated" sidebar appends new lineageRoot sessions at the bottom and discards in-flight paged roster reads `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#233434](https://github.com/openclaw/openclaw/issues/233434) [Feature]: Allow turn-instruction references after marker-free thinking + text replies `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬2
- [#233489](https://github.com/openclaw/openclaw/issues/233489) [Bug]: Apple app does not display assistant-sent images or voice/audio files `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬2
- [#233470](https://github.com/openclaw/openclaw/issues/233470) [Bug]: Windows MSIX Gateway computer use unavailable due to job-admission-failed `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬2
- [#233471](https://github.com/openclaw/openclaw/issues/233471) [Bug]: MCP Events webhook subscriptions send no Mcp-Param headers and keep event types with invalid x-mcp-header `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬2
- [#233327](https://github.com/openclaw/openclaw/issues/233327) [Bug]: PostgreSQL agent database is not reopened after "schema admission changed; reopen the database" `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬2
- [#233403](https://github.com/openclaw/openclaw/issues/233403) [Bug]: Branch list of a long chat times out on every retry, because the Gateway throws the unfinished scan away `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#233367](https://github.com/openclaw/openclaw/issues/233367) [Bug]: Same-session cron message(action="send") omits delivery-mirror closing transcript entry, leaving turn unclosed and causing next user message to repeat the cron reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#233295](https://github.com/openclaw/openclaw/issues/233295) [Bug]: Collapsed sidebar group opens again after a quick page reload `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#233231](https://github.com/openclaw/openclaw/issues/233231) Slack: support explicit owner-authorized reads of joined channels independently of inbound activation allowlist `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#233260](https://github.com/openclaw/openclaw/issues/233260) [Bug]: Windows: gateway start/restart opens a blank console window because the release launcher forks without windowsHide `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#233792](https://github.com/openclaw/openclaw/issues/233792) [Docs Bug]: Open WebUI setup leaves out the settings that stop it from filling OpenClaw with extra chats `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#233796](https://github.com/openclaw/openclaw/issues/233796) ACP turn cancelled at the 300-second timeout while the backend was still active `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#233791](https://github.com/openclaw/openclaw/issues/233791) [Bug]: On a phone, Back leaves your chat instead of closing the menu, and the menu stays open `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233790](https://github.com/openclaw/openclaw/issues/233790) [Bug]: /v1/chat/completions adds the whole conversation again with every message in a continued chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#233789](https://github.com/openclaw/openclaw/issues/233789) [Bug]: A picture sent through /v1/chat/completions shows the question twice in the chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233788](https://github.com/openclaw/openclaw/issues/233788) [Bug]: Search shows an excerpt that stops before the word you searched for `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233774](https://github.com/openclaw/openclaw/issues/233774) Scheduled CI: dashboard sidebar reload check can time out `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233684](https://github.com/openclaw/openclaw/issues/233684) [Bug]: Background model usage and cron announcements can appear outside the run that caused them `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233740](https://github.com/openclaw/openclaw/issues/233740) iOS release qualification can fail during gateway setup dismissal `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233766](https://github.com/openclaw/openclaw/issues/233766) [Bug]: PostgreSQL sessions of a Gateway that lost its network stay idle in transaction for about 2 hours `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233760](https://github.com/openclaw/openclaw/issues/233760) [Bug]: claude-cli subagent completions skip the session's stored tool allowlist and reset it every time (prompt-tools) `bug` `no-stale` `bug:behavior` `P1` 💬1
- [#233757](https://github.com/openclaw/openclaw/issues/233757) [Bug]: Accented letters turn into � in Windows command output on code pages 437, 850, 852 and 857 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233733](https://github.com/openclaw/openclaw/issues/233733) [Bug]: After /reset, the old conversation comes back as a separate chat under Claude Code `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233359](https://github.com/openclaw/openclaw/issues/233359) [Bug]: Feishu config validation rejects documented markdown.tables while accepting unread mode/tableMode `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233754](https://github.com/openclaw/openclaw/issues/233754) Gateway fails to start on Windows 11 26H2 (build 26300): "filesystem did not enforce the private directory DACL" `bug` `regression` `P1` `clawsweeper:no-new-fix-pr` 💬1
- [#233753](https://github.com/openclaw/openclaw/issues/233753) [Feature]: Prepare bounded session history when an authenticated client reopens a conversation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233750](https://github.com/openclaw/openclaw/issues/233750) Control UI session deletion test can time out before sending the request `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233749](https://github.com/openclaw/openclaw/issues/233749) [Bug]: iPhone shows the model late when reopening a saved chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233743](https://github.com/openclaw/openclaw/issues/233743) [Bug]: Android Overview says to review the Gateway when the problem is somewhere else `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233720](https://github.com/openclaw/openclaw/issues/233720) [Bug]: Plugin session forks on Claude CLI chats run at a different effort, so they miss the chat's cached messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233696](https://github.com/openclaw/openclaw/issues/233696) [Bug]: Device details cover Clear recovery kit in Remote access `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233370](https://github.com/openclaw/openclaw/issues/233370) [Bug]: Android chat looks finished while a subagent is still working `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233730](https://github.com/openclaw/openclaw/issues/233730) Ollama vision models report 'model does not support images' despite correct capabilities `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#233695](https://github.com/openclaw/openclaw/issues/233695) [Bug]: Worktrees with the same name look identical on phones `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233694](https://github.com/openclaw/openclaw/issues/233694) [Bug]: Long secret names are cut off when editing allowed hosts on phones `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233698](https://github.com/openclaw/openclaw/issues/233698) [Bug]: Portal preview is off screen after selecting an app low in the list `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233693](https://github.com/openclaw/openclaw/issues/233693) [Bug]: Save is cut off in Agents > Files on phones `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233722](https://github.com/openclaw/openclaw/issues/233722) Checking or activating a saved model sign-in requires stopping the Gateway `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#233657](https://github.com/openclaw/openclaw/issues/233657) Dependency check fails on the reminder offers heading `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233717](https://github.com/openclaw/openclaw/issues/233717) [Bug]: Native Codex omits channel messageToolHints from model requests even when the message tool is available `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233714](https://github.com/openclaw/openclaw/issues/233714) [Bug]: Recent sessions on New Session lists other people’s chats `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#233704](https://github.com/openclaw/openclaw/issues/233704) [Bug]: DM access request filter shows identical choices for accounts with the same name `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233702](https://github.com/openclaw/openclaw/issues/233702) [Bug]: Review requests in Channels leaves keyboard focus outside the request list `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233701](https://github.com/openclaw/openclaw/issues/233701) [Bug]: Cancelling provider sign-in loses keyboard focus `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233700](https://github.com/openclaw/openclaw/issues/233700) [Bug]: Cancelling a suggested plugin prompt loses keyboard focus `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233699](https://github.com/openclaw/openclaw/issues/233699) [Bug]: Returning from an installed plugin's details loses your place in the list `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233719](https://github.com/openclaw/openclaw/issues/233719) iOS: the chat title shows twice when the details page scrolls `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233686](https://github.com/openclaw/openclaw/issues/233686) [Bug]: Gateway HTTP and CLI requests lose the caller’s trace, and unresolved parents look like roots `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#233713](https://github.com/openclaw/openclaw/issues/233713) [Bug]: Stop does nothing while a chat message still says “Sending…” `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233709](https://github.com/openclaw/openclaw/issues/233709) [Bug]: Wide empty margins squeeze a chat's Dashboard in the Android app `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233712](https://github.com/openclaw/openclaw/issues/233712) [Feature]: Delete a chat in one step in the Android app `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233706](https://github.com/openclaw/openclaw/issues/233706) memory_search hangs forever when an extraPath is in a macOS TCC-protected folder (watcher-ready await has no timeout) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233465](https://github.com/openclaw/openclaw/issues/233465) iOS: the agent profile avatar blurs and gets cut off behind the Dynamic Island when scrolling `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#233692](https://github.com/openclaw/openclaw/issues/233692) [Bug]: Pull request links are cut off in Activity on phones `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233697](https://github.com/openclaw/openclaw/issues/233697) [Bug]: Permission statuses break across several lines beside a wide sidebar `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233703](https://github.com/openclaw/openclaw/issues/233703) [Bug]: Workboard shows identical choices for agents with the same name `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233490](https://github.com/openclaw/openclaw/issues/233490) iOS: pull request sheet shows only a spinner until every detail arrives `app: ios` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#233691](https://github.com/openclaw/openclaw/issues/233691) [Bug]: Shared project names disappear on phones `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233512](https://github.com/openclaw/openclaw/issues/233512) [Bug]: iOS chat pill can cover the last message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233498](https://github.com/openclaw/openclaw/issues/233498) Queueing a message moves the chat to the newest message while you read earlier ones `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233555](https://github.com/openclaw/openclaw/issues/233555) iOS: Simulator pairing fails at Continue with a long temporary directory path `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#233585](https://github.com/openclaw/openclaw/issues/233585) [Feature]: distinguish model startup from generation time in traces `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#233680](https://github.com/openclaw/openclaw/issues/233680) [Bug]: macOS reports credential recovery and quits without naming the profile whose Gateway ownership check failed `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#233559](https://github.com/openclaw/openclaw/issues/233559) [Bug]: iOS chat is slow to catch up when you return to the app `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#233679](https://github.com/openclaw/openclaw/issues/233679) Audit retention trim holds the state database write lock for seconds to a minute at the 100,000-row cap `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#233332](https://github.com/openclaw/openclaw/issues/233332) [Docs Bug]: onboard quickstart claims it keeps existing auth settings, but explicit auth.mode none is rewritten `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233628](https://github.com/openclaw/openclaw/issues/233628) [Bug]: Case agent isolation test fails intermittently on main `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233663](https://github.com/openclaw/openclaw/issues/233663) [Bug]: Built-in model catalogs try direct connections on HTTPS_PROXY-only networks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#233656](https://github.com/openclaw/openclaw/issues/233656) [Bug]: Android app opens links to your other chats in the browser instead of the app `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233277](https://github.com/openclaw/openclaw/issues/233277) plugins validate treats blank --root and --entry as omitted and validates the current directory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#233618](https://github.com/openclaw/openclaw/issues/233618) [Bug]: Changing the default effort takes 4 seconds or more with an external search plugin set up `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#233650](https://github.com/openclaw/openclaw/issues/233650) [Docs Bug]: Ollama setup doc overstates when non-interactive setup stops without a chat model `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233638](https://github.com/openclaw/openclaw/issues/233638) [Bug]: Tapping a settings page shows nothing, or the old page again, until the new page has loaded `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233636](https://github.com/openclaw/openclaw/issues/233636) [Bug]: `sandbox recreate` in a non-interactive shell opens the clack confirm prompt and exits 13 with no remedy `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233645](https://github.com/openclaw/openclaw/issues/233645) [Bug]: backup restore writes a client credential receipt the Gateway rejects ("invalid relative source identity"), causing a crash loop doctor cannot repair `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` `impact:crash-loop` 💬1
- [#233617](https://github.com/openclaw/openclaw/issues/233617) Permissions menu offers modes that ACP agents can't run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#233648](https://github.com/openclaw/openclaw/issues/233648) [Bug]: Settings > Plugins flashes coloured letters before every plugin logo `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233631](https://github.com/openclaw/openclaw/issues/233631) [Docs Bug]: Clarify GPT-Live 1.2 Codex support with ChatGPT sign-in `bug` `docs` `P2` `clawsweeper:source-repro` 💬1
- [#233568](https://github.com/openclaw/openclaw/issues/233568) Control UI: messages appear in the conversation before the agent reads them `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233624](https://github.com/openclaw/openclaw/issues/233624) Control UI E2E test for retained comments fails intermittently after Delete comment `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#233626](https://github.com/openclaw/openclaw/issues/233626) Login gate test sometimes misses the incompatible versions message `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233620](https://github.com/openclaw/openclaw/issues/233620) [Bug]: Settings > Models ignores your next choice while the previous one is still saving `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233613](https://github.com/openclaw/openclaw/issues/233613) Knowledge tests leave storage workers running and can exhaust the CI runner's memory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233611](https://github.com/openclaw/openclaw/issues/233611) Scheduled dependency check fails on two unused chat session exports `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#233599](https://github.com/openclaw/openclaw/issues/233599) [Bug]: An authorized Codex thread read fails above 20 MiB even when requesting one item `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233299](https://github.com/openclaw/openclaw/issues/233299) Workspace lockfile resolves a Hono version with open security advisories `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#233603](https://github.com/openclaw/openclaw/issues/233603) [Bug]: Checking Codex Computer Use starts unrelated MCP servers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233596](https://github.com/openclaw/openclaw/issues/233596) [Bug]: A provider base URL without /v1 ends in "Check your connection" after more than a minute of retries `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233579](https://github.com/openclaw/openclaw/issues/233579) [Bug]: Background Skill Workshop reviews inherit the 48-hour default agent timeout `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#233569](https://github.com/openclaw/openclaw/issues/233569) [Bug]: path set silently rounds newly written JSON integer IDs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233574](https://github.com/openclaw/openclaw/issues/233574) Session history test fails for commands left running in the background `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233573](https://github.com/openclaw/openclaw/issues/233573) [Bug]: cron payload.timeoutSeconds is ignored for systemEvent jobs — hard 600s ceiling applies silently `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233572](https://github.com/openclaw/openclaw/issues/233572) [Bug]: Matrix silently ignores top-level dmPolicy/allowFrom — falls back to pairing with no warning 💬1
- [#233571](https://github.com/openclaw/openclaw/issues/233571) [Bug]: Matrix shared-DM-session notice recommends /focus, which is unavailable on Matrix `impact:ux-friction` 💬1
- [#233558](https://github.com/openclaw/openclaw/issues/233558) [Bug]: Sandbox subprocess cleanup returns exit 0 when child unsets CODEX_SANDBOX_EXEC_ID `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#233566](https://github.com/openclaw/openclaw/issues/233566) [Bug]: Global npm install of OpenClaw 2026.12.21 resolves fast-deep-equal 3.1.3 for Ajv 8.21.0 (requires ^3.1.5) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233234](https://github.com/openclaw/openclaw/issues/233234) [Bug]: Voice Call install on a running Gateway fails to open its call record store ("runtime is no longer active") `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233246](https://github.com/openclaw/openclaw/issues/233246) [Bug]: Plugin guidance is missing from an ACP agent's saved chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233241](https://github.com/openclaw/openclaw/issues/233241) [Bug]: Plugin guidance is lost when the chat is being compacted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233371](https://github.com/openclaw/openclaw/issues/233371) [Bug]: Android chat text jumps when you scroll back to a picture you have already seen `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233521](https://github.com/openclaw/openclaw/issues/233521) Control UI chat startup exceeds its JavaScript size limit after the working indicator fix `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#233385](https://github.com/openclaw/openclaw/issues/233385) [Bug]: Android app jumps away from what you are reading when an answer finishes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233557](https://github.com/openclaw/openclaw/issues/233557) [Feature]: iOS: copy a chat's session link, ID and key `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#233537](https://github.com/openclaw/openclaw/issues/233537) Control UI test for opening replied-to messages fails intermittently on main `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233550](https://github.com/openclaw/openclaw/issues/233550) [Bug]: Hard-coded 100 ms "slow database statement" warning floods the log on a healthy Gateway (no config knob) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233494](https://github.com/openclaw/openclaw/issues/233494) [Bug]: iOS saved chats are empty and locked while the Gateway is unreachable `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233452](https://github.com/openclaw/openclaw/issues/233452) [Bug]: Moving a one-time reminder after temporary errors turns it off at its new time `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233535](https://github.com/openclaw/openclaw/issues/233535) [Bug]: Long Claude CLI conversations time out even when opening only the last five messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#233533](https://github.com/openclaw/openclaw/issues/233533) [Bug]: OpenRouter fallback returns non-visible-output - reasoning models leave delta.content empty, and a configured models[] entry drops the provider baseUrl `P2` `clawsweeper:needs-info` `impact:auth-provider` `issue-rating: 🦪 silver shellfish` 💬1
- [#233528](https://github.com/openclaw/openclaw/issues/233528) Offline message recovery test fails intermittently in Control UI CI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233520](https://github.com/openclaw/openclaw/issues/233520) [Feature]: Choose the audio output device for Talk on macOS `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233468](https://github.com/openclaw/openclaw/issues/233468) [Feature]: Open All models at full height in the iPhone model picker `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233493](https://github.com/openclaw/openclaw/issues/233493) Temp/staging filenames embed the full target name, so archive publish fails ENAMETOOLONG on filesystems with NAME_MAX < 255 (eCryptfs: 143) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233438](https://github.com/openclaw/openclaw/issues/233438) [Feature]: Keep iOS sidebar search within reach and stop it opening while scrolling `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233351](https://github.com/openclaw/openclaw/issues/233351) [Bug]: Double-clicking Send in the Control UI cancels the message you just sent `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233477](https://github.com/openclaw/openclaw/issues/233477) [Bug]: A phone alert between two chat turns makes the next turn rebuild the system prompt and lose the prompt cache `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233478](https://github.com/openclaw/openclaw/issues/233478) iOS screenshot test intermittently can't tell whether protected question text is tappable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#233469](https://github.com/openclaw/openclaw/issues/233469) [Bug]: Registering class-based async database resources breaks agent deletion preparation and leaves SQLite connections open `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#233457](https://github.com/openclaw/openclaw/issues/233457) [Bug]: Gateway main thread stalls for up to 1.6 s in log redaction when logging.redactPatterns has one entry `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233447](https://github.com/openclaw/openclaw/issues/233447) [Bug]: loadCostUsageSummary() uses pricing from the wrong state directory, reporting $3 instead of $27 `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#233443](https://github.com/openclaw/openclaw/issues/233443) process(action="kill") on a finished session skips acknowledgeNotifyOnExitFrom, and restart-recovered legacy-owed-exec-result notices render uncollapsed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233353](https://github.com/openclaw/openclaw/issues/233353) [Bug]: Android double tap on Send cancels your message or opens Talk `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233439](https://github.com/openclaw/openclaw/issues/233439) Control UI chat jumps reader position on stream-to-final handoff and auto-scrolls detached readers to the bottom `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233440](https://github.com/openclaw/openclaw/issues/233440) Dashboard auto-title holds titlePending across retryAfter and hides first-message fallback titles behind a blank skeleton `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233397](https://github.com/openclaw/openclaw/issues/233397) [Bug]: Google streaming emits text after Agent.abort() and modifies the aborted assistant message `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#233426](https://github.com/openclaw/openclaw/issues/233426) [Bug]: /context detail and /context map leave out tool descriptions, so known prompt text is shown as untracked overhead `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233382](https://github.com/openclaw/openclaw/issues/233382) [Bug]: Error for a chat that no longer fits the model says "Use [path] detail" instead of "Use /context detail" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233400](https://github.com/openclaw/openclaw/issues/233400) [Bug]: openclaw sandbox recreate with a blank --agent or --session bypasses scope exclusivity and can remove all containers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233398](https://github.com/openclaw/openclaw/issues/233398) [Bug]: openclaw plugins marketplace refresh with blank --expected-sha256 silently disables checksum pinning and exits 0 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#233337](https://github.com/openclaw/openclaw/issues/233337) Discord /fork refuses linked operators with "Your role on this Gateway does not include this agent" (sender profile not resolved) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#233396](https://github.com/openclaw/openclaw/issues/233396) Let agents listen to OGG/Opus voice notes with read `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233389](https://github.com/openclaw/openclaw/issues/233389) Android Gateway trust test fails intermittently on a busy machine `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233372](https://github.com/openclaw/openclaw/issues/233372) [Bug]: Android chat repeats the time under every note the agent writes while it works `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233381](https://github.com/openclaw/openclaw/issues/233381) [Bug]: memory-wiki writeGuardedVaultPage re-unlinks hardlinked page on retry and loses page data `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#233374](https://github.com/openclaw/openclaw/issues/233374) [Bug]: Finishing an earlier model check can undo a newer session choice `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233355](https://github.com/openclaw/openclaw/issues/233355) Android unit tests sometimes hang until CI cancels the job `app: android` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233311](https://github.com/openclaw/openclaw/issues/233311) Subagent completion drops earlier tasks on a reused child session during live batch selection `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233365](https://github.com/openclaw/openclaw/issues/233365) [Bug]: Android app shows what the agent wrote before your message below it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233360](https://github.com/openclaw/openclaw/issues/233360) [Bug]: Android chat says “Tool details” or “ToolSearch, Exec, Read ×2” instead of what the agent did `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233358](https://github.com/openclaw/openclaw/issues/233358) [Bug]: Android covers the chat with an error panel every time the Gateway restarts `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233366](https://github.com/openclaw/openclaw/issues/233366) [Bug]: Classic onboarding silently drops models concurrently added to the same provider, even after a Gateway restart `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#233352](https://github.com/openclaw/openclaw/issues/233352) [Bug]: Android chat keeps the keyboard open after you send a message, so it covers half of the answer `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233349](https://github.com/openclaw/openclaw/issues/233349) [Bug]: OpenClaw can count one Responses request twice when recovering an async tool call `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233335](https://github.com/openclaw/openclaw/issues/233335) [Bug]: importing @openclaw/ai loads the reasoning parser before any model request `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233318](https://github.com/openclaw/openclaw/issues/233318) Control UI browser tests fail on main after the fake clock moves forward `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233331](https://github.com/openclaw/openclaw/issues/233331) [Docs Bug]: onboarding says automatic setup tries at most four detected connections, but runtime caps at three `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233324](https://github.com/openclaw/openclaw/issues/233324) [Bug]: config get rejects old agents.list[0] paths that config set and unset accept `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233314](https://github.com/openclaw/openclaw/issues/233314) OpenAI model guide omits the GPT-6.3 Astra model ID and Codex requirement `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#233224](https://github.com/openclaw/openclaw/issues/233224) Telegram Stop test fails on slow CI runners while the next message is still being processed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233307](https://github.com/openclaw/openclaw/issues/233307) [Feature]: Chats in search should have the same right-click menu and drag as in the sidebar `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233275](https://github.com/openclaw/openclaw/issues/233275) Bedrock prefix stability check rejects append-only final user content `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#233290](https://github.com/openclaw/openclaw/issues/233290) Scheduled one-shot automation test misses a refused late command result `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233293](https://github.com/openclaw/openclaw/issues/233293) [Bug]: Android app stays disconnected if the Gateway is unreachable for a moment at startup `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233298](https://github.com/openclaw/openclaw/issues/233298) [Bug]: Android app forgets collapsed session groups after a restart `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233296](https://github.com/openclaw/openclaw/issues/233296) [Bug]: Opening a nested session permanently opens its collapsed sidebar group `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233287](https://github.com/openclaw/openclaw/issues/233287) Side chat: narrowing the window while typing moves the rest of the message to the main chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233279](https://github.com/openclaw/openclaw/issues/233279) [Feature]: Surface available Codex banked rate-limit resets in usage and limit errors `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#233226](https://github.com/openclaw/openclaw/issues/233226) Saving a goal that is too long can lock the chat composer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233268](https://github.com/openclaw/openclaw/issues/233268) Git worker lifecycle tests intermittently fail while cloning their fixture repository `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1

#### 🔒 Closed Issues
- [#150238](https://github.com/openclaw/openclaw/issues/150238) [Feature]: Add a supported context budget / skip policy for Skill Workshop Experience Review on oversized sessions
- [#212013](https://github.com/openclaw/openclaw/issues/212013) [Feature]: Gateway setting for the agent or session that forwarded phone notifications go to
- [#152992](https://github.com/openclaw/openclaw/issues/152992) [Windows] openclaw update always fails at candidate snapshot: mkdir ENOENT on a path containing an illegal question-mark
- [#9637](https://github.com/openclaw/openclaw/issues/9637) Add accessibility config option to disable emojis and unicode symbols in TUI
- [#232579](https://github.com/openclaw/openclaw/issues/232579) [Bug]: A2A keeps routing with old bindings after a config hot reload until a Gateway restart
- [#209018](https://github.com/openclaw/openclaw/issues/209018) [Bug] decision_evaluate: typesafe model rejects images over ~150 KB as unsupported-input while schema advertises 4 MiB
- [#219532](https://github.com/openclaw/openclaw/issues/219532) Bug: WhatsApp allowFrom changes require gateway restart for outbound messages
- [#219422](https://github.com/openclaw/openclaw/issues/219422) [Bug]: iOS shows “Couldn’t load this chat.” on return from background even though the chat works
- [#233187](https://github.com/openclaw/openclaw/issues/233187) models fallbacks and image-fallbacks write commands do not honor --json
- [#233515](https://github.com/openclaw/openclaw/issues/233515) [Bug]: macOS npm global install converted to managed git-install release keeps Install: unknown and update --dry-run refuses (installation-unclassified), real update works
- [#233190](https://github.com/openclaw/openclaw/issues/233190) models auth order set and clear do not honor --json unlike order get
- [#232066](https://github.com/openclaw/openclaw/issues/232066) [Bug]: `openclaw update` and `openclaw update status` report plain success when an installed plugin fails to load on the new release
- [#218522](https://github.com/openclaw/openclaw/issues/218522) CLI and RPC steering fails on an active chat turn with a delivery-mode mismatch error
- [#218447](https://github.com/openclaw/openclaw/issues/218447) Plugins never receive turn-finalization hooks on ACP sessions
- [#218241](https://github.com/openclaw/openclaw/issues/218241) Aborting a session run silently drops queued follow-up messages that were reported as started
- [#217411](https://github.com/openclaw/openclaw/issues/217411) Expired or failed-refresh OAuth profiles abort the turn instead of failing over to backup models
- [#214973](https://github.com/openclaw/openclaw/issues/214973) Scheduled dependency checks report five unused exports on main
- [#233646](https://github.com/openclaw/openclaw/issues/233646) [Bug]: macOS gateway stop refuses under load because the service membership check gives ps only 2 seconds
- [#227463](https://github.com/openclaw/openclaw/issues/227463) PR worktree containment tests recreate the same sibling commit for every case
- [#223041](https://github.com/openclaw/openclaw/issues/223041) Measure moving a live chat between groups without interrupting the conversation
- [#231577](https://github.com/openclaw/openclaw/issues/231577) Two quick messages to an existing chat right after the Gateway starts both disappear without a reply
- [#231637](https://github.com/openclaw/openclaw/issues/231637) Control UI repeats “Replying to” directly below the question
- [#233471](https://github.com/openclaw/openclaw/issues/233471) [Bug]: MCP Events webhook subscriptions send no Mcp-Param headers and keep event types with invalid x-mcp-header
- [#231370](https://github.com/openclaw/openclaw/issues/231370) [Bug]: Automatic compaction retries only the rate-limited model and ignores configured fallbacks
- [#233147](https://github.com/openclaw/openclaw/issues/233147) Bare `<|DSML|invoke>` blocks and orphan DSML tags still reach delivered replies on 2026.12.21
- [#232863](https://github.com/openclaw/openclaw/issues/232863) [Bug]: After my laptop wakes from sleep, web chat stays frozen for about 15 seconds before it reconnects
- [#233774](https://github.com/openclaw/openclaw/issues/233774) Scheduled CI: dashboard sidebar reload check can time out
- [#233684](https://github.com/openclaw/openclaw/issues/233684) [Bug]: Background model usage and cron announcements can appear outside the run that caused them
- [#233740](https://github.com/openclaw/openclaw/issues/233740) iOS release qualification can fail during gateway setup dismissal
- [#233696](https://github.com/openclaw/openclaw/issues/233696) [Bug]: Device details cover Clear recovery kit in Remote access
- [#233370](https://github.com/openclaw/openclaw/issues/233370) [Bug]: Android chat looks finished while a subagent is still working
- [#233695](https://github.com/openclaw/openclaw/issues/233695) [Bug]: Worktrees with the same name look identical on phones
- [#233694](https://github.com/openclaw/openclaw/issues/233694) [Bug]: Long secret names are cut off when editing allowed hosts on phones
- [#233698](https://github.com/openclaw/openclaw/issues/233698) [Bug]: Portal preview is off screen after selecting an app low in the list
- [#224341](https://github.com/openclaw/openclaw/issues/224341) [Bug]: Control UI hides or disables Send while the previous photo is still uploading
- [#233693](https://github.com/openclaw/openclaw/issues/233693) [Bug]: Save is cut off in Agents > Files on phones
- [#233657](https://github.com/openclaw/openclaw/issues/233657) Dependency check fails on the reminder offers heading
- [#223112](https://github.com/openclaw/openclaw/issues/223112) [Bug]: Leading chat punctuation can trigger a Bash-disabled notice
- [#223111](https://github.com/openclaw/openclaw/issues/223111) [Bug]: Chat treats leading punctuation like !?? as a Bash command
- [#227834](https://github.com/openclaw/openclaw/issues/227834) docs(models): document --status-json, --status-plain, and --agent on bare openclaw models
- [#233465](https://github.com/openclaw/openclaw/issues/233465) iOS: the agent profile avatar blurs and gets cut off behind the Dynamic Island when scrolling
- [#232102](https://github.com/openclaw/openclaw/issues/232102) `openclaw id rebind` opens a hidden prompt and exits 13 when stdin is not a terminal
- [#233512](https://github.com/openclaw/openclaw/issues/233512) [Bug]: iOS chat pill can cover the last message
- [#233498](https://github.com/openclaw/openclaw/issues/233498) Queueing a message moves the chat to the newest message while you read earlier ones
- [#233555](https://github.com/openclaw/openclaw/issues/233555) iOS: Simulator pairing fails at Continue with a long temporary directory path
- [#233332](https://github.com/openclaw/openclaw/issues/233332) [Docs Bug]: onboard quickstart claims it keeps existing auth settings, but explicit auth.mode none is rewritten
- [#233628](https://github.com/openclaw/openclaw/issues/233628) [Bug]: Case agent isolation test fails intermittently on main
- [#233277](https://github.com/openclaw/openclaw/issues/233277) plugins validate treats blank --root and --entry as omitted and validates the current directory
- [#222634](https://github.com/openclaw/openclaw/issues/222634) Keep the intended sidebar chat selectable while live activity changes the session order
- [#233001](https://github.com/openclaw/openclaw/issues/233001) [Bug]: OTel gen_ai.output.messages reports tool-call turns with finish_reason "toolUse" instead of "tool_call"
- [#233624](https://github.com/openclaw/openclaw/issues/233624) Control UI E2E test for retained comments fails intermittently after Delete comment
- [#233626](https://github.com/openclaw/openclaw/issues/233626) Login gate test sometimes misses the incompatible versions message
- [#233090](https://github.com/openclaw/openclaw/issues/233090) [Bug]: skills library import accepts blank --version, bypassing --version requires --clawhub and silently importing latest
- [#233613](https://github.com/openclaw/openclaw/issues/233613) Knowledge tests leave storage workers running and can exhaust the CI runner's memory
- [#231387](https://github.com/openclaw/openclaw/issues/231387) [Bug]: Automations page says "No automations yet" while disconnected
- [#233089](https://github.com/openclaw/openclaw/issues/233089) [Bug]: channels resolve with a blank --channel silently falls back to automatic channel selection
- [#224303](https://github.com/openclaw/openclaw/issues/224303) Creating a session with a large forked history can exhaust the SQLite worker
- [#232657](https://github.com/openclaw/openclaw/issues/232657) Codex asks again before sending a session message after explicit Full access
- [#232961](https://github.com/openclaw/openclaw/issues/232961) [Bug]: Doctor command-owner hints and chat owner hint drop an explicit --profile default
- [#233011](https://github.com/openclaw/openclaw/issues/233011) [Bug]: plugins lint and pack treat blank --root as omitted and inspect or pack the current directory
- [#233574](https://github.com/openclaw/openclaw/issues/233574) Session history test fails for commands left running in the background
- [#231402](https://github.com/openclaw/openclaw/issues/231402) Home sidebar repeats the main session and shifts the layout in split view
- [#233572](https://github.com/openclaw/openclaw/issues/233572) [Bug]: Matrix silently ignores top-level dmPolicy/allowFrom — falls back to pairing with no warning
- [#233571](https://github.com/openclaw/openclaw/issues/233571) [Bug]: Matrix shared-DM-session notice recommends /focus, which is unavailable on Matrix
- [#233234](https://github.com/openclaw/openclaw/issues/233234) [Bug]: Voice Call install on a running Gateway fails to open its call record store ("runtime is no longer active")
- [#231123](https://github.com/openclaw/openclaw/issues/231123) [Bug]: Paused chat messages can only be cleared when history fails to load
- [#233371](https://github.com/openclaw/openclaw/issues/233371) [Bug]: Android chat text jumps when you scroll back to a picture you have already seen
- [#233521](https://github.com/openclaw/openclaw/issues/233521) Control UI chat startup exceeds its JavaScript size limit after the working indicator fix
- [#233385](https://github.com/openclaw/openclaw/issues/233385) [Bug]: Android app jumps away from what you are reading when an answer finishes
- [#233537](https://github.com/openclaw/openclaw/issues/233537) Control UI test for opening replied-to messages fails intermittently on main
- [#220237](https://github.com/openclaw/openclaw/issues/220237) iPhone tool details do not show how each step ended or how long it took
- [#231372](https://github.com/openclaw/openclaw/issues/231372) Chat loses the recovery instructions when a session worktree is unavailable
- [#224242](https://github.com/openclaw/openclaw/issues/224242) Control UI can lose clicks when lists refresh between press and release
- [#233452](https://github.com/openclaw/openclaw/issues/233452) [Bug]: Moving a one-time reminder after temporary errors turns it off at its new time
- [#233528](https://github.com/openclaw/openclaw/issues/233528) Offline message recovery test fails intermittently in Control UI CI
- [#220171](https://github.com/openclaw/openclaw/issues/220171) iOS chat: long code, JSON and wide diagrams are hard to read
- [#231114](https://github.com/openclaw/openclaw/issues/231114) [Bug]: A slow worktree source check stops an accepted session without explaining why
- [#231098](https://github.com/openclaw/openclaw/issues/231098) [Bug]: Messages written offline show a busy error after reconnecting
- [#219124](https://github.com/openclaw/openclaw/issues/219124) [Bug]: A trailing space resets the selected chat in the Control UI command palette
- [#232581](https://github.com/openclaw/openclaw/issues/232581) [Bug]: sessions cleanup reports success when session removal fails
- [#232925](https://github.com/openclaw/openclaw/issues/232925) [Bug]: Talk says nothing when you ask by voice while a typed task is running ("OpenClaw finished with no text")
- [#231117](https://github.com/openclaw/openclaw/issues/231117) [Bug]: A message sent with Steer as a reply finishes can go unanswered
- [#232358](https://github.com/openclaw/openclaw/issues/232358) [Bug]: A later cron run cannot message an open session spawned by an earlier run
- [#231548](https://github.com/openclaw/openclaw/issues/231548) [Bug]: First chat message can show “Not sent” after saving appearance preferences
- [#233468](https://github.com/openclaw/openclaw/issues/233468) [Feature]: Open All models at full height in the iPhone model picker
- [#232888](https://github.com/openclaw/openclaw/issues/232888) [Bug]: Close can miss a click or tap while a Control UI dialog opens
- [#231077](https://github.com/openclaw/openclaw/issues/231077) iOS: saved conversation disappears briefly while the app connects on a cold open
- [#230815](https://github.com/openclaw/openclaw/issues/230815) iOS app shows an empty chat screen for seconds after a cold open
- [#233438](https://github.com/openclaw/openclaw/issues/233438) [Feature]: Keep iOS sidebar search within reach and stop it opening while scrolling
- [#233041](https://github.com/openclaw/openclaw/issues/233041) [Bug]: PostgreSQL counts successful read-only snapshots as rollbacks
- [#231449](https://github.com/openclaw/openclaw/issues/231449) Control UI: inactive chats in split view look faded
- [#229324](https://github.com/openclaw/openclaw/issues/229324) [Bug]: Control UI chat shifts before tool activity appears and the working indicator bounces
- [#233351](https://github.com/openclaw/openclaw/issues/233351) [Bug]: Double-clicking Send in the Control UI cancels the message you just sent
- [#229395](https://github.com/openclaw/openclaw/issues/229395) iOS: Tappable links blend into chat messages
- [#231455](https://github.com/openclaw/openclaw/issues/231455) Home sidebar messages don't tell the agent which page is open
- [#220168](https://github.com/openclaw/openclaw/issues/220168) iOS chat: wide tables don't show that more columns follow
- [#231809](https://github.com/openclaw/openclaw/issues/231809) Live Decision test failures do not show the model's answers
- [#233353](https://github.com/openclaw/openclaw/issues/233353) [Bug]: Android double tap on Send cancels your message or opens Talk
- [#198160](https://github.com/openclaw/openclaw/issues/198160) [Bug]: last-known-good size-drop check counts whitespace; a re-indented config permanently blocks all later writes (no way to reset the baseline)
- [#233389](https://github.com/openclaw/openclaw/issues/233389) Android Gateway trust test fails intermittently on a busy machine
- [#233355](https://github.com/openclaw/openclaw/issues/233355) Android unit tests sometimes hang until CI cancels the job
- [#233311](https://github.com/openclaw/openclaw/issues/233311) Subagent completion drops earlier tasks on a reused child session during live batch selection
- [#233335](https://github.com/openclaw/openclaw/issues/233335) [Bug]: importing @openclaw/ai loads the reasoning parser before any model request
- [#232852](https://github.com/openclaw/openclaw/issues/232852) Mobile chat can fetch another preview after the full image has downloaded
- [#233318](https://github.com/openclaw/openclaw/issues/233318) Control UI browser tests fail on main after the fake clock moves forward
- [#233224](https://github.com/openclaw/openclaw/issues/233224) Telegram Stop test fails on slow CI runners while the next message is still being processed
- [#205660](https://github.com/openclaw/openclaw/issues/205660) [Bug]: Cron jobs that target a conversation (session:<key>) end their turn on the first message-tool send; isolated jobs to the same target do not
- [#233275](https://github.com/openclaw/openclaw/issues/233275) Bedrock prefix stability check rejects append-only final user content
- [#232211](https://github.com/openclaw/openclaw/issues/232211) openclaw plugins install <typo> exits with "Package not found on ClawHub." and no next step
- [#233290](https://github.com/openclaw/openclaw/issues/233290) Scheduled one-shot automation test misses a refused late command result
- [#233287](https://github.com/openclaw/openclaw/issues/233287) Side chat: narrowing the window while typing moves the rest of the message to the main chat
- [#232143](https://github.com/openclaw/openclaw/issues/232143) [Docs Bug]: Node recovery steps say update then restart, which the updater refuses while the node service runs
- [#233226](https://github.com/openclaw/openclaw/issues/233226) Saving a goal that is too long can lock the chat composer
- [#233268](https://github.com/openclaw/openclaw/issues/233268) Git worker lifecycle tests intermittently fail while cloning their fixture repository

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 276,470 · **Open issues:** 59,226 · **Last push:** <1h ago

On December 26, 2026, Hermes Agent released two canary versions, canary.20261226T205946Z-v1.1.1 and canary.20261226T064437Z-v1.1.1, both featuring updates for macOS on Apple Silicon. Significant refactorings included the retirement of micro-compaction in PR #176907, and the consolidation of various compaction-related functions into a single attempt in PR #176915. Among the new issues, a particularly noteworthy one, #176819, highlights a bug where the session history is being re-inserted with duplicate rows after a session reload, which has drawn attention due to its potential impact on data integrity. Other notable bugs involve secret redaction issues with Cloudflare tokens and Markdown formatting inconsistencies in mobile versions.

#### 🚀 New Releases
- [canary.20261226T205946Z-v1.1.1](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261226T205946Z-v1.1.1) Hermes Agent canary canary.20261226T205946Z-v1.1.1
- [canary.20261226T064437Z-v1.1.1](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261226T064437Z-v1.1.1) Hermes Agent canary canary.20261226T064437Z-v1.1.1

#### ✅ Merged PRs
- [#176907](https://github.com/NousResearch/hermes-agent/pull/176907) refactor(compaction): retire micro-compaction (compression.micro_compact)
- [#176915](https://github.com/NousResearch/hermes-agent/pull/176915) refactor(compaction): collapse attempt/budget/window/tail/durable/refill into agent.compaction.attempt

#### 🐛 New Issues
- [#176819](https://github.com/NousResearch/hermes-agent/issues/176819) state.db: whole session history re-inserted as duplicate rows (same message_uid AND timestamp) after session reload `type/bug` `comp/gateway` `P2` `area/sessions` 💬4
- [#176977](https://github.com/NousResearch/hermes-agent/issues/176977) [Bug]: Secret redaction doesn't recognise Cloudflare's prefixed API tokens (cfat_, cfut_, cfk_, cfast_) `type/security` `comp/agent` `area/auth` `P3` 💬3
- [#177023](https://github.com/NousResearch/hermes-agent/issues/177023) [Bug][Mobile iOS]: Markdown italic is stripped and unstyled when chat font is SF Rounded (no italic face) `type/bug` `P3` 💬2
- [#176799](https://github.com/NousResearch/hermes-agent/issues/176799) [Bug]: pre-push timeout raises uncaught TimeoutExpired and leaves descendant check processes running `type/bug` `P2` `os/windows` 💬2
- [#176729](https://github.com/NousResearch/hermes-agent/issues/176729) gateway: loop liveness watchdog is a Python thread and cannot fire while the GIL is held; SIGUSR2 dump drops MainThread past 100 threads `type/bug` `comp/gateway` `P2` 💬2
- [#176993](https://github.com/NousResearch/hermes-agent/issues/176993) [Bug]: Desktop shows the steps of a running turn twice after switching back to the chat (notice-opened or corrected turns) `type/bug` `tool/file` `P2` `comp/desktop` 💬2
- [#176992](https://github.com/NousResearch/hermes-agent/issues/176992) [Bug]: `/context`, `/usage` and `/status` show a far too small context after a local chat is closed and reopened `type/bug` `comp/gateway` `P2` `area/billing` 💬2
- [#176990](https://github.com/NousResearch/hermes-agent/issues/176990) Every hermes kanban process repeats a full integrity_check and three table scans on first open `type/perf` `comp/cli` `comp/plugins` `P2` 💬2
- [#177037](https://github.com/NousResearch/hermes-agent/issues/177037) [Bug]: Auth health monitor re-sends a rejected Codex refresh token every 2 minutes `type/bug` `comp/cli` `provider/openai` `area/auth` 💬1
- [#176991](https://github.com/NousResearch/hermes-agent/issues/176991) [Bug]: `hermes update` lists plugin updates for plugins that are already at the newest catalog pin `type/bug` `comp/cli` `P2` `area/install-update` 💬1
- [#177046](https://github.com/NousResearch/hermes-agent/issues/177046) [Bug][Mobile Android]: Choose Workspace omits existing folderless Projects when starting a new chat `type/bug` `P2`
- [#177045](https://github.com/NousResearch/hermes-agent/issues/177045) Secret redaction masks the values of secret-keyword-named assignments in source code written via write_file/execute_code, corrupting files on disk `type/bug` `comp/agent` `tool/file` `tool/code-exec`
- [#177044](https://github.com/NousResearch/hermes-agent/issues/177044) Delivery failure classifier treats HTTP 503 Service Unavailable as unknown `type/bug` `comp/gateway` `P2`
- [#177043](https://github.com/NousResearch/hermes-agent/issues/177043) Relay adapter drops permanent and retry_after when converting send results `type/bug` `comp/gateway` `P2`
- [#177009](https://github.com/NousResearch/hermes-agent/issues/177009) Finding from a public benchmark: Hermes emitted tool-call-shaped text instead of invoking tools (Fixture C, both MCP stacks) `type/bug` `comp/agent` `tool/browser` `tool/mcp`
- [#177007](https://github.com/NousResearch/hermes-agent/issues/177007) [Feature]: Folders / collapsible groups for profiles in Desktop & Web Dashboard `type/feature` `P3` `comp/desktop` `area/profiles`
- [#176909](https://github.com/NousResearch/hermes-agent/issues/176909) [Feature]: Hermes Mobile — reach a self-hosted gateway without a VPN or public hostname `type/feature` `comp/gateway` `P3` `area/sessions`

#### 🔒 Closed Issues
- [#169310](https://github.com/NousResearch/hermes-agent/issues/169310) [Bug]: HUD surface note never reaches the model on desktop sessions — gateway path misses the deferred-tools fix from #127701

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,665 · **Open issues:** 14,415 · **Last push:** 2h ago

On December 27, 2026, vLLM did not release any new versions, but several notable improvements were merged into the codebase. Among the enhancements, PR #57789 introduces key support for state snapshots, while PR #77771 allows the export of intermediate hidden states through auxiliary objects, enhancing model interpretability. Bug fixes abound as well, including #72843 addressing issues with zero ReplaySSM trackers and #77285 ensuring the stability of clamped ReLU2 MoE constants during weight reloads. Notably, a high-priority bug was opened concerning deepseek_v3, where string arguments were being erroneously cut when they contained tool-call markers, indicating ongoing challenges with intricate argument handling in the Python frontend.

#### ✅ Merged PRs
- [#76448](https://github.com/vllm-project/vllm/pull/76448) [Rust Frontend] Match Python's log stream, colors and startup warnings
- [#77844](https://github.com/vllm-project/vllm/pull/77844) [XPU][CI] Skip MRV2 mamba prefix cache tests in Intel E2E Core
- [#69638](https://github.com/vllm-project/vllm/pull/69638) [Perf][Core] Append each step's detokenized text once
- [#57789](https://github.com/vllm-project/vllm/pull/57789) [Feature][KVEvents] Add state snapshots support
- [#72843](https://github.com/vllm-project/vllm/pull/72843) [Bugfix][Mamba] Zero ReplaySSM trackers on detached prefill checkpoints
- [#77285](https://github.com/vllm-project/vllm/pull/77285) [Bugfix][RL] Keep CuTe-DSL clamped ReLU2 MoE constants in place across weight reloads
- [#76867](https://github.com/vllm-project/vllm/pull/76867) [Bugfix][ROCm][MoE] Keep expert 0's output when a token also selects a zero expert
- [#72178](https://github.com/vllm-project/vllm/pull/72178) [Bugfix][ROCm] Keep HIPBMM FP8 eligible with --linear-backend aiter
- [#77771](https://github.com/vllm-project/vllm/pull/77771) [Feature] Export intermediate hidden states through auxiliary objects
- [#58013](https://github.com/vllm-project/vllm/pull/58013) [Perf][Attention] FA2: split mixed prefill/decode batches into two calls
- [#77535](https://github.com/vllm-project/vllm/pull/77535) [Bugfix][RL] Respect host pinning support in auxiliary output copies
- [#78001](https://github.com/vllm-project/vllm/pull/78001) [Bugfix][RL][DSv4] Only record loaded_params when EP rank writes expert shard
- [#77968](https://github.com/vllm-project/vllm/pull/77968) [Bugfix][RL][ROCm] Refill amd_kernels handles and derived tensors in place on direct reload
- [#75261](https://github.com/vllm-project/vllm/pull/75261) [ROCm][Ergo] moe_router without the expert sort; router and boundary routes up to the amd_kernels entry's rows
- [#75274](https://github.com/vllm-project/vllm/pull/75274) [ROCm][Ergo] Pass the strided q to amd_kernels verify_fp8kv; warm up the 32-64-request combine
- [#77789](https://github.com/vllm-project/vllm/pull/77789) [Core][LoRA] Add lora_version to prefix-cache keys
- [#67908](https://github.com/vllm-project/vllm/pull/67908) [Quantization][Online] Allow OOT platforms to customize draft LM head quantization
- [#77549](https://github.com/vllm-project/vllm/pull/77549) [Bugfix][Multimodal] Clone shared-storage encoder outputs before caching

#### 🐛 New Issues
- [#78051](https://github.com/vllm-project/vllm/issues/78051) [Bug]: deepseek_v3 and deepseek_v31 (Python frontend): arguments are cut when a string argument contains one of the tool-call markers `tool-calling` `deepseek` 💬8
- [#78130](https://github.com/vllm-project/vllm/issues/78130) [Bug]: `--lora-dtype float16` on a bfloat16 model crashes at startup with a bare `AssertionError` in `_lora_shrink` 💬5
- [#78039](https://github.com/vllm-project/vllm/issues/78039) [Bug]: minimax_m3 (Python parser) drops a string argument that contains `]<]minimax[>[` `tool-calling` `minimax` 💬5
- [#78016](https://github.com/vllm-project/vllm/issues/78016) [Bug]: GLM-5.3-Flash TP8+MTP fails to start on H20 (SM90) with v0.36.0: CUDA_ERROR_INVALID_CLUSTER_SIZE during CUDA graph capture `glm` 💬3
- [#78078](https://github.com/vllm-project/vllm/issues/78078) [Bug]: PLaMo3 skips the tool argument mask when a tool call ends reasoning `bug` `structured-output` `tool-calling` 💬3
- [#78060](https://github.com/vllm-project/vllm/issues/78060) [Bug]: hy_v3 (Python parser) drops or cuts a string argument that contains `</tool_call:opensource>` `tool-calling` 💬3
- [#77982](https://github.com/vllm-project/vllm/issues/77982) [Bug]: hunyuan_a13b loses the tool call without streaming when a string argument contains `</tool_calls>` `tool-calling` 💬3
- [#78108](https://github.com/vllm-project/vllm/issues/78108) [Bug]: Watchdog termination dumps are skipped when timeout monitoring is disabled `bug` 💬2
- [#78070](https://github.com/vllm-project/vllm/issues/78070) [Bug]: Wrong KV cache coordinator selected when no group is prefix-cacheable 💬2
- [#78084](https://github.com/vllm-project/vllm/issues/78084) [Bug]: fused_add_layer_norm returns zeros with a zero residual and large FP32 input `bug` 💬1
- [#77994](https://github.com/vllm-project/vllm/issues/77994) [Bug]: Triton `unified_attention` zeroes valid future `V` rows in non-causal and `per_seq_causal` sliding-window attention 💬1
- [#78089](https://github.com/vllm-project/vllm/issues/78089) [Bug]: fused_qk_rmsnorm_rope_gate loses the BF16 key with identity RoPE `bug` 💬1
- [#78088](https://github.com/vllm-project/vllm/issues/78088) [Bug]: fused_pre_fc_norms zeros both halves of the output for large FP32 inputs `bug` 💬1
- [#78091](https://github.com/vllm-project/vllm/issues/78091) [Bug]: Ergo _residual_norm_kernel writes a zero next input for finite FP32 residuals `bug` 💬1
- [#78126](https://github.com/vllm-project/vllm/issues/78126) [Bug]: FP8 MoE + `--enable-lora` crashes at startup in the new Triton MoE warmup: `AssertionError: Unsupported lhs dtype fp8e4nv` `quantization` 💬1
- [#78114](https://github.com/vllm-project/vllm/issues/78114) [Perf][CUDA Graph] Make piecewise CUDA graph padding and replay-window boundaries consistent 💬1
- [#78104](https://github.com/vllm-project/vllm/issues/78104) [RFC]: Native Loop Transformer Support in vLLM (from vLLM-RLT)
- [#78092](https://github.com/vllm-project/vllm/issues/78092) [Bug][ROCm]: Padded decode rows run on real experts with AITER and slow down rank 0 `rocm` 💬1
- [#78049](https://github.com/vllm-project/vllm/issues/78049) [Bug]: SharedExperts, Flint, and Qwen4Exp can free shared-expert outputs too early with cudaMallocAsync `qwen` 💬1
- [#78020](https://github.com/vllm-project/vllm/issues/78020) [Bug]: Mooncake Store rank-local hits can restore misordered KV across kernel block sizes 💬1
- [#78002](https://github.com/vllm-project/vllm/issues/78002) [Bug][V2] draft_tensor_parallel_size is silently ignored for DFlash/DFlash2 and DSpark drafts 💬1
- [#78159](https://github.com/vllm-project/vllm/issues/78159) [Bug]: Tool-call parser failures are counted as no_tool_call in vllm:tool_call_parser_invocations_total `bug` `tool-calling`
- [#78158](https://github.com/vllm-project/vllm/issues/78158) [Bug]: Rust frontend drops connections at the --shutdown-timeout deadline instead of returning an error `bug` `rust`
- [#78125](https://github.com/vllm-project/vllm/issues/78125) [Feature Request]: [Rust Frontend] Support image and video input for Muse Glimmer (muse_glimmer) `rust`
- [#78102](https://github.com/vllm-project/vllm/issues/78102) [Feature][Rust Frontend]: Add the `granite` tool parser `tool-calling` `rust`
- [#77974](https://github.com/vllm-project/vllm/issues/77974) [Feature]: Expose opt-in Mooncake Store lookup metadata for native gRPC discovery
- [#78093](https://github.com/vllm-project/vllm/issues/78093) [Performance]: Async prefill can split a backlog into small batches while final results hold active slots
- [#78090](https://github.com/vllm-project/vllm/issues/78090) [Bug]: fused_post_expert_finalize produces zeros for two large finite FP32 routes `bug`
- [#78063](https://github.com/vllm-project/vllm/issues/78063) [Bug]: Rust frontend rewrites `.jinja` chat templates when loading them, which corrupts multi-line tool arguments (LFM2) and drops newlines from the prompt `tool-calling` `rust`
- [#77985](https://github.com/vllm-project/vllm/issues/77985) [Feature]: Expose effective scheduler prefix-cache policy to KV event consumers `scheduler`
- [#78056](https://github.com/vllm-project/vllm/issues/78056) [Feature]: [KV Offload] Pass the prefix caching hash algorithm to offloading specs `kv-cache-manager`
- [#78052](https://github.com/vllm-project/vllm/issues/78052) [Bug]: /v1/realtime reports a partial transcript as complete after an engine abort
- [#78029](https://github.com/vllm-project/vllm/issues/78029) [Bug]: JinaVLMultiModalProcessor blindly reverses all images, silently permuting multi-image inputs and inverting rerank scores `multi-modality` `pooling`
- [#78026](https://github.com/vllm-project/vllm/issues/78026) [Bug]: TritonAttentionImpl advertises fused FP8 output quantization for `int4_per_token_head` KV cache, clipping unnormalized Hadamard-rotated outputs before inverse RHT `quantization`
- [#78019](https://github.com/vllm-project/vllm/issues/78019) [RFC]: Fault-Tolerant Scale-Up and Whole-Node Replacement for External Elastic EP `RFC`
- [#78011](https://github.com/vllm-project/vllm/issues/78011) [Bug]: Qwen3-Next GDN LoRA loads incorrect B rows with tensor parallelism `qwen`
- [#78006](https://github.com/vllm-project/vllm/issues/78006) [Bug]: Mooncake Store lookup can miss or overcount hybrid KV when a PP stage has an empty cache group
- [#77989](https://github.com/vllm-project/vllm/issues/77989) [Bug]: Zamba2 with a Zamba2 draft model does not start (`ValueError: Duplicate layer name: 2.mixer`) `bug` `speculative-decoding` `quantization`
- [#77987](https://github.com/vllm-project/vllm/issues/77987) [Bug]: Transformers backend sets off-by-one bidirectional sliding window for `EncoderOnlyAttention` models (e.g. `UltraBERT`)
- [#77977](https://github.com/vllm-project/vllm/issues/77977) [Feature]: Add an opt-in UTF-8 validity logits processor example for ByteLevel BPE with speculative decoding `speculative-decoding`
- [#77976](https://github.com/vllm-project/vllm/issues/77976) [RFC]: Bound HiSparse import restore batches and track completion by participating rank
- [#77975](https://github.com/vllm-project/vllm/issues/77975) [Bug]: [Crash] Scheduler preempts running requests and raises RuntimeError even with async_scheduling=False `bug` `scheduler`
- [#77971](https://github.com/vllm-project/vllm/issues/77971) [Bug]: Fully sharded MoE LoRA drops contributions across DP ranks with EP disabled
- [#77970](https://github.com/vllm-project/vllm/issues/77970) [Bug]: functiongemma streaming returns broken arguments when a string argument contains `<start_function_call>` or `<end_function_call>` `tool-calling`
- [#77965](https://github.com/vllm-project/vllm/issues/77965) [Bug]: Ovis1.6 and Ovis2 fail on a request with two images that split into different numbers of tiles

#### 🔒 Closed Issues
- [#51884](https://github.com/vllm-project/vllm/issues/51884) [Bug]: FP8 block-scaled weights fail on sm120 (RTX 5090) — DeepGEMM "Unknown SF transformation" during process_weights_after_loading
- [#69554](https://github.com/vllm-project/vllm/issues/69554) [Bug]: P2P KV offload: a batched-prompt request with one shared transfer ID kills EngineCore
- [#70490](https://github.com/vllm-project/vllm/issues/70490) [Bugfix][Anthropic] /v1/messages drops the system prompt when the billing header shares its text block
- [#78159](https://github.com/vllm-project/vllm/issues/78159) [Bug]: Tool-call parser failures are counted as no_tool_call in vllm:tool_call_parser_invocations_total
- [#72842](https://github.com/vllm-project/vllm/issues/72842) [Bug]: Detached prefill checkpoints leave stale ReplaySSM trackers on recycled Mamba2 and GDN pages
- [#77985](https://github.com/vllm-project/vllm/issues/77985) [Feature]: Expose effective scheduler prefix-cache policy to KV event consumers

### SGLang (`sgl-project/sglang`)

**Stars:** 40,230 · **Open issues:** 9,470 · **Last push:** <1h ago

December 27, 2026, was a routine day for SGLang with no new releases. However, significant progress was made with several merged pull requests that enhance performance and fix issues, including #61991, which utilizes encode_ipc_fields in tests for better IPC handling, and #61552, which adds new backends for the MLU MoE runner. Notably, the bug report #61715 highlights an issue with Absorbed-MLA KV-B LoRA intermediates not respecting a specific configuration option, indicating a critical area for future debugging. Other bugs related to closing tags in string arguments (#61781 and #61762) suggest ongoing challenges with text parsing functionality.

#### ✅ Merged PRs
- [#58953](https://github.com/sgl-project/sglang/pull/58953) [Perf] [AMD] inkling2: Balance long-KV verify attention on gfx950
- [#61991](https://github.com/sgl-project/sglang/pull/61991) [Fix] test: Use encode_ipc_fields/decode_ipc_fields in test_paired_shm_cache
- [#55901](https://github.com/sgl-project/sglang/pull/55901) [Perf] [AMD] inkling2: Run NVFP4 and MXFP8 experts on AITER's fused MoE, with a fused decode front
- [#56348](https://github.com/sgl-project/sglang/pull/56348) [Perf] [AMD] quark: Build the W4A16 MoE expert routing in one Triton kernel
- [#61951](https://github.com/sgl-project/sglang/pull/61951) [Refactor] model_executor: Derive CUDA graph usage from live graph runners
- [#60534](https://github.com/sgl-project/sglang/pull/60534) [Perf] deepseek-v4.1: Enable --mm-enable-dp-encoder for data-parallel image encoding
- [#61966](https://github.com/sgl-project/sglang/pull/61966) [Perf] scheduler: Carry leader monotonic clock in RequestReceiver headers
- [#61552](https://github.com/sgl-project/sglang/pull/61552) [Feat] [MLU] moe: Add runner and all-to-all backends
- [#59355](https://github.com/sgl-project/sglang/pull/59355) [Fix] cli: Honor model_path from --config in generate dispatch
- [#58389](https://github.com/sgl-project/sglang/pull/58389) [Fix] kda: Guard FlashInfer and tree/NGRAM verify under ReplaySSM spec
- [#55690](https://github.com/sgl-project/sglang/pull/55690) [Fix] attention: Let torch_native and flex_attention start on CUDA GPUs
- [#54126](https://github.com/sgl-project/sglang/pull/54126) [Fix] [AMD] minimax: Enable plain TP8 for MiniMax-M3.1 Quark export
- [#47872](https://github.com/sgl-project/sglang/pull/47872) [Perf] [AMD] dsa: Opt-in single-pass Triton top-k for long-context decode rows
- [#47276](https://github.com/sgl-project/sglang/pull/47276) [Perf] [AMD] dsa: Faster gfx950 fused indexer logits and top-k for MTP verify rows
- [#59215](https://github.com/sgl-project/sglang/pull/59215) [Refactor] multimodal: Remove PickleWrapper from scheduler MessagePack IPC
- [#61320](https://github.com/sgl-project/sglang/pull/61320) [Chore] diffusion: Retire three deprecated no-op CLI flags
- [#59024](https://github.com/sgl-project/sglang/pull/59024) [Fix] sglang-processor: Guard split_continuation and promote reasoning alias across model Jinja renderers
- [#61138](https://github.com/sgl-project/sglang/pull/61138) [Fix] nano_nemotron_vl: Batch audio requests with different frame counts
- [#61148](https://github.com/sgl-project/sglang/pull/61148) [Fix] multimodal: Bound VLM dynamic VRAM growth under high concurrency
- [#57950](https://github.com/sgl-project/sglang/pull/57950) [Perf] [AMD] kimi-k3.1: Enable top-k v2 by default on HIP
- [#61950](https://github.com/sgl-project/sglang/pull/61950) [Refactor] model_runner: Borrow target KV pool natively in draft runners
- [#61788](https://github.com/sgl-project/sglang/pull/61788) [Test] [AMD] quark: Import the token dispatcher before the test stubs aiter modules
- [#55954](https://github.com/sgl-project/sglang/pull/55954) [Perf] [AMD] dsa: Read a DCP local top-k row once and finish the select in LDS
- [#51015](https://github.com/sgl-project/sglang/pull/51015) [Fix] [AMD] moe: Fix wrong output of GLM Gluon EP>1 MoE on 32K prefill
- [#50333](https://github.com/sgl-project/sglang/pull/50333) [Fix] MMMU: Fail when a subject fails to load; parse options without eval
- [#48093](https://github.com/sgl-project/sglang/pull/48093) [Perf] [AMD] dsv4: Cut HIP prefill and verify host overhead
- [#47719](https://github.com/sgl-project/sglang/pull/47719) [Fix] [AMD] kernels: Fix ROCm 7.0 mHC compilation and FP32 GEMM
- [#54949](https://github.com/sgl-project/sglang/pull/54949) [Feat] scheduler: Prefill chunk sharing, and a small class and age caps for shortest-prefill-first
- [#59018](https://github.com/sgl-project/sglang/pull/59018) [Refactor] sglang-processor: Extract shared chat protocol and model-Jinja render helpers
- [#44541](https://github.com/sgl-project/sglang/pull/44541) [Fix] [AMD] tilelang: Zero masked KV loads in the BF16 sparse MLA decode kernel
- [#34641](https://github.com/sgl-project/sglang/pull/34641) [Fix] [AMD] mooncake: Cap free GPU memory to guard against KFD PeerDirect accounting corruption
- [#60828](https://github.com/sgl-project/sglang/pull/60828) [Feat] mem_cache: Keep mid-prompt chunk checkpoints' SWA windows device-only under L1-only interior points
- [#60653](https://github.com/sgl-project/sglang/pull/60653) [Feat] mem_cache: Keep SWA interior resume points device-only (L1) during L3 backups
- [#60652](https://github.com/sgl-project/sglang/pull/60652) [Feat] mem_cache: Keep SWA interior resume points across chunks and optimistic prefill
- [#61825](https://github.com/sgl-project/sglang/pull/61825) [Refactor] spec: Remove `EagleDraftWorkerBase` and unify draft runner metrics
- [#61698](https://github.com/sgl-project/sglang/pull/61698) [Feat] rust-server: Apply /configure_logging at runtime and write replayable request dumps that keep their media
- [#37208](https://github.com/sgl-project/sglang/pull/37208) [Perf] scheduler: Order the merged decode batch longest KV first on SM103 trtllm_mha
- [#32795](https://github.com/sgl-project/sglang/pull/32795) [Feat] attention: Support DCP decode in TRTLLM MHA
- [#51752](https://github.com/sgl-project/sglang/pull/51752) [Fix] spec: DSpark simulated acceptance corrects the stop token for the forced draft tokens
- [#41992](https://github.com/sgl-project/sglang/pull/41992) [Fix] disaggregation: Slice appended hybrid draft KV across heterogeneous TP
- [#58072](https://github.com/sgl-project/sglang/pull/58072) [Test] processor: Cover DeepSeek-V4-Flash-0731 forced and strict tool calls in its OpenAI parity fixture
- [#61879](https://github.com/sgl-project/sglang/pull/61879) [Refactor] layers: Unify native and training-free decoder loop execution

#### 🐛 New Issues
- [#61715](https://github.com/sgl-project/sglang/issues/61715) [Bug] Absorbed-MLA KV-B LoRA intermediates ignore SGLANG_OPT_LORA_OVERLAP_MAIN_ALLOC 💬3
- [#61781](https://github.com/sgl-project/sglang/issues/61781) [Bug] gigachat4 / gigachat35: closing tags inside a string argument drop the argument or the whole tool call 💬2
- [#61762](https://github.com/sgl-project/sglang/issues/61762) [Bug] dots: `</invoke>` or `</dots_function_call>` inside a string argument drops the argument or the whole call 💬2
- [#61960](https://github.com/sgl-project/sglang/issues/61960) [Bug] Race in the KDA prefill kernel can cause a deadlock 💬1
- [#61889](https://github.com/sgl-project/sglang/issues/61889) [Bug] Scheduler dies with AssertionError when a request with logprobs is retracted under --enable-mixed-chunk 💬1
- [#61822](https://github.com/sgl-project/sglang/issues/61822) [Bug] DeepSeek-V4 hoisted Engram KV can be freed before the gate finishes with cudaMallocAsync 💬1
- [#61904](https://github.com/sgl-project/sglang/issues/61904) [Bug] Shared-memory cleanup worker exits and abandons queued removals when feature demotion fails 💬1
- [#61866](https://github.com/sgl-project/sglang/issues/61866) [Bug] BCG leaves the recorder active if the first capture_begin() fails 💬1
- [#61840](https://github.com/sgl-project/sglang/issues/61840) [Bug] speculative: STANDALONE with a Qwen3.5 draft loads the draft as an MTP head and crashes at start-up 💬1
- [#61794](https://github.com/sgl-project/sglang/issues/61794) [Bug] iquest_q1: the tool call is lost when a string argument contains `</iquest_tool_call>` 💬1
- [#61988](https://github.com/sgl-project/sglang/issues/61988) [Bug] GLM-5.4 NVFP4, pipeline-parallel on GB300: decode output garbles past ~4K context with decode CUDA graphs (correct with --disable-decode-cuda-graph)
- [#61792](https://github.com/sgl-project/sglang/issues/61792) [Bug] sgl-router: cache-aware sends all tied prefix-holder traffic to one engine until the next load report
- [#61898](https://github.com/sgl-project/sglang/issues/61898) [Bug] parser: InklingDetector.finish drops trailing partial control-token text in streaming
- [#61880](https://github.com/sgl-project/sglang/issues/61880) [Feature] Reduce CPU validation overhead for long input_ids arrays on /generate
- [#61878](https://github.com/sgl-project/sglang/issues/61878) [Feature] Document the numerical range of native BF16 rmsnorm_scale and consider an opt-in scaled path
- [#61872](https://github.com/sgl-project/sglang/issues/61872) [Bug] ergo_norm_residual_norm returns zero next-layer inputs for finite FP32 residuals
- [#61864](https://github.com/sgl-project/sglang/issues/61864) [Bug] MiniCPM-o image benchmark fails with --image-count > 1
- [#61858](https://github.com/sgl-project/sglang/issues/61858) [RFC] Experimental Rust Scheduler Backend for SGLang
- [#61831](https://github.com/sgl-project/sglang/issues/61831) [Feature] Record the workload seed in server_traffic JSONL results
- [#61826](https://github.com/sgl-project/sglang/issues/61826) [Bug] TRITON_PTXAS_PATH in the v1.0.1 image makes Triton prefill up to 4.9x slower on A100
- [#61812](https://github.com/sgl-project/sglang/issues/61812) [Bug] k2_horizon: without streaming, the tool call is lost when the reply also mentions `<ifm|tool_calls>`
- [#61809](https://github.com/sgl-project/sglang/issues/61809) [Bug] spec: DSPARK STS data collection ignores compact verify mode (padded rows corrupt the prefix label)
- [#61805](https://github.com/sgl-project/sglang/issues/61805) [Bug] scheduler: waiting-queue timeout poll re-aborts queued error stubs, replacing their error with a 503
- [#61800](https://github.com/sgl-project/sglang/issues/61800) [Bug] function_call: MinimaxM3Detector streams tool calls for tools absent from the request
- [#61799](https://github.com/sgl-project/sglang/issues/61799) [Bug] `TRTLLMHAAttnBackend` silently ignores `layer.logit_cap` on Blackwell SM100 (default backend for Gemma-2)
- [#61790](https://github.com/sgl-project/sglang/issues/61790) [Bug] [NPU] sampling: assert failure when a mask request uses plain temperature sampling
- [#61770](https://github.com/sgl-project/sglang/issues/61770) [Bug] cohere_command4: `<|END_ACTION|>` inside a string argument silently cuts the argument
- [#61743](https://github.com/sgl-project/sglang/issues/61743) [Bug] hunyuan: `</tool_call>` inside a string argument silently cuts or drops the argument
- [#61742](https://github.com/sgl-project/sglang/issues/61742) [Bug] `TorchNativeAttnBackend` ignores `k_scale` and `v_scale` on FP8 KV-cache writes and reads, corrupting decoded outputs on static-scaled FP8 KV checkpoints
- [#61718](https://github.com/sgl-project/sglang/issues/61718) [Bug] step3: closing markers inside a string argument drop the argument or the whole tool call
- [#61716](https://github.com/sgl-project/sglang/issues/61716) [Bug] FLUX 3 video VAE RotaryPositionEmbedding3D returns stale RoPE tables after in-place state_dict loading
- [#61707](https://github.com/sgl-project/sglang/issues/61707) [Bug] Split prefill trtllm_mla/flashmla bypasses MLA validation and page-size snap

#### 🔒 Closed Issues
- [#43412](https://github.com/sgl-project/sglang/issues/43412) Speculative decoding crashes server on first non-greedy request: flashinfer verify-sampling op JIT fails (bundled cccl vs pip cu13 toolkit) and kills the process tree
- [#8496](https://github.com/sgl-project/sglang/issues/8496) [Tracking] Improve Multimodal CI coverage
- [#39300](https://github.com/sgl-project/sglang/issues/39300) [Bug] Non-causal sliding-window attention is ignored in TorchNativeAttnBackend
- [#35291](https://github.com/sgl-project/sglang/issues/35291) [Bug] MLA + fp8 KV: fa3 and flashinfer_mla dequantise the ENTIRE per-layer KV pool every layer, every forward (43.7% of a decode step on DeepSeek-R1 / 8xH200)
- [#57735](https://github.com/sgl-project/sglang/issues/57735) [Bug] grammar/bitmask_ops: ignored row strides corruption, signed int32 >2 GiB overflow (CUDA IMA), unguarded negative/OOB indices, and float64 num_warps=64 launch crash
- [#60224](https://github.com/sgl-project/sglang/issues/60224) [Bug] get_cutlass_w4a8_moe_mm_data performs no validation: blind int32 casts and 3*num_experts writes into caller buffers (type-confusion + OOB write)
- [#59541](https://github.com/sgl-project/sglang/issues/59541) [Bug] Default `attention_backend` auto-selects `flashinfer` for `head_dim=32` models (`BAAI/bge-small-en-v1.5`), crashing on first `encode()` with `FlashInfer Internal Error` + `SIGQUIT`
- [#56136](https://github.com/sgl-project/sglang/issues/56136) [Bug] NGRAM JIT fails to compile: `size_t` is not declared in `result.h`
- [#53828](https://github.com/sgl-project/sglang/issues/53828) [Bug] Non-positive `--page-size` bypasses validation and crashes startup internally
- [#61255](https://github.com/sgl-project/sglang/issues/61255) [Bug] fused_k_indexer_norm_rope_store: out-of-range out_cache_loc writes a full page past the cache
- [#60743](https://github.com/sgl-project/sglang/issues/60743) [Bug] [CPU] shm_allgather indexes result_shape with an unvalidated dim
- [#60683](https://github.com/sgl-project/sglang/issues/60683) [Bug] [CPU] bmm_cpu does not check the output third dimension
- [#46310](https://github.com/sgl-project/sglang/issues/46310) [Performance] DeepSeek-V4.1-Flash-1017 on 8x H20-3e: SGLang vs DeepInfer #92 measurements and profiling
- [#46763](https://github.com/sgl-project/sglang/issues/46763) [Bug] Mooncake PD disaggregation: DSA_TAIL raises "DSA tail slot index missing" when Prefill/Decode seq_len diverge on last_chunk
- [#46588](https://github.com/sgl-project/sglang/issues/46588) [Roadmap] TDX/CC Prefill–Decode Disaggregation
- [#40082](https://github.com/sgl-project/sglang/issues/40082) [Bug] developer messages are silently dropped by chat templates without role support
- [#48483](https://github.com/sgl-project/sglang/issues/48483) [Bug] [AMD] moe: GLM Gluon EP>1 32K prefill reads codes past the 2-GiB buffer-op window
- [#60733](https://github.com/sgl-project/sglang/issues/60733) [Bug] [CPU] int8_scaled_mm(_with_quant) divides by zero on a zero-width activation
- [#60261](https://github.com/sgl-project/sglang/issues/60261) [Bug] SAIL masked SiLU FP8 quantization writes only one scale per multi-group block
- [#57739](https://github.com/sgl-project/sglang/issues/57739) [Bug] quantization/awq_triton: silent ~50% weight corruption when block_size_y > group_size, ignored strides (66 memcheck OOB reads), int32 >2 GiB overflow (CUDA IMA), and gridDim.y > 65535 crash
- [#57599](https://github.com/sgl-project/sglang/issues/57599) [Bug] speculative/cache_locs: int32 offset overflows (CUDA IMA on >2^31 tables), topk>128 truncation, strided view bug, empty-batch crash, and Triton 3.3.0 compile error
- [#58157](https://github.com/sgl-project/sglang/issues/58157) [Bug] Incomplete int64 widening in subblock_sparse _score_kernel: Q/K/O offsets still overflow signed int32
- [#58142](https://github.com/sgl-project/sglang/issues/58142) [Bug] Signed int32 pointer-offset overflow in _mhc_mix_output_kernel (magi2_preview.py)
- [#58140](https://github.com/sgl-project/sglang/issues/58140) [Bug] Signed int32 pointer-offset overflow in fused QK Gemma RMSNorm Triton kernels (qk_norm.py)
- [#58139](https://github.com/sgl-project/sglang/issues/58139) [Bug] Signed int32 pointer-offset overflow in _situ_and_mul_kernel (fused_marlin_moe.py)
- [#56403](https://github.com/sgl-project/sglang/issues/56403) [Bug] fused_rmsnorm, fused_dual_residual_rmsnorm, and gelu_and_mul_triton ignore input strides/contiguity (wrong results on strided/transposed views, OOB reads on expanded views)
- [#60223](https://github.com/sgl-project/sglang/issues/60223) [Bug] flash_attn_with_kvcache (paged, ver=2) does not validate page_table width/ids against cache_seqlens — illegal-address crash or silently wrong attention output
- [#58443](https://github.com/sgl-project/sglang/issues/58443) [Bug] get_scheduler_metadata silently accepts negative cache_seqlens at plan time
- [#54057](https://github.com/sgl-project/sglang/issues/54057) [Bug] gelu_and_mul / gelu_tanh_and_mul / silu_and_mul in sgl_kernel crash the process with SIGFPE on zero-size last dim
- [#60039](https://github.com/sgl-project/sglang/issues/60039) [Bug] `sgl_kernel.causal_conv1d_fwd` and `causal_conv1d_update` silently poison the CUDA stream (`cudaErrorInvalidValue`) on empty batches (`batch_size == 0`)
- [#60038](https://github.com/sgl-project/sglang/issues/60038) [Bug] Default `flashinfer` attention backend silently emits `NaN` logits and garbage tokens for non-power-of-two `head_dim` (`80`, `96`) on `sm_89`
- [#57618](https://github.com/sgl-project/sglang/issues/57618) [Bug] Negative speculative_num_draft_tokens reaches tensor allocation and crashes Engine startup
- [#57157](https://github.com/sgl-project/sglang/issues/57157) [Bug] Default overlap scheduler corrupts `repetition_penalty`, `presence_penalty`, and `frequency_penalty` by penalizing `origin_input_ids[-1]` (last prompt token) on the first decode step
- [#54287](https://github.com/sgl-project/sglang/issues/54287) [Bug] Empty decode CUDA graph batch-size list raises an uninformative max() error during argument resolution
- [#53827](https://github.com/sgl-project/sglang/issues/53827) [Bug] `--ep-size` accepts zero or values larger than TP, then crashes rank derivation with `ZeroDivisionError`
- [#60745](https://github.com/sgl-project/sglang/issues/60745) [Bug] [CPU] weight_packed_linear divides by zero when K=0
- [#60680](https://github.com/sgl-project/sglang/issues/60680) [Bug] [CPU] store_cache_cpu writes into a zero-page KV cache
- [#46508](https://github.com/sgl-project/sglang/issues/46508) [Bug][MUSA] fa3: scheduler metadata is computed from the draft backend under speculative decoding, hanging when the radix cache hits
- [#46829](https://github.com/sgl-project/sglang/issues/46829) [Bug] ROCm absorb-BMM hand config aborts Triton compilation at M=256 on gfx950
- [#46799](https://github.com/sgl-project/sglang/issues/46799) [Bug] hicache: Host cache initialization fails in TDX/CC when cudaHostRegister is unavailable
- [#46793](https://github.com/sgl-project/sglang/issues/46793) [Bug] FlashInfer backend: Triton fallback in `_safe_merge_state` treats base-2 LSE as natural log
- [#45034](https://github.com/sgl-project/sglang/issues/45034) [Bug] [XPU] DSpark drafts all rejected under full decode graph with TP=2: TP ranks diverge on draft graph replay
- [#46732](https://github.com/sgl-project/sglang/issues/46732) [Feature] Installing the required packages supports a certain range.
- [#46715](https://github.com/sgl-project/sglang/issues/46715) [Feature] [Model Support] Native SGLang Support for MemT-1.0 (Nano and Flash)
- [#60365](https://github.com/sgl-project/sglang/issues/60365) [Bug] `fused_sigmoid_mul` mishandles strided inputs and overwrites neighboring columns
- [#60364](https://github.com/sgl-project/sglang/issues/60364) [Bug] `FusedRMSNormGated` mishandles strided inputs and overwrites sibling columns of `x`
- [#60362](https://github.com/sgl-project/sglang/issues/60362) [Bug] `fused_engram_gate` can produce incorrect outputs for non-contiguous 1D `input_ids`
- [#60265](https://github.com/sgl-project/sglang/issues/60265) [Bug] _mhc_combine_kernel uses 32-bit pid_m row indexing
- [#60264](https://github.com/sgl-project/sglang/issues/60264) [Bug] Triton token filtering disagrees with the Torch implementation on strided vocabulary masks
- [#60262](https://github.com/sgl-project/sglang/issues/60262) [Bug] Diffusion varlen pack and scatter operators ignore non-contiguous index strides
- [#60059](https://github.com/sgl-project/sglang/issues/60059) [Bug] `ggml_dequantize` narrows `m * n` from `int64_t` to `int` and wraps 32-bit block offsets in `dequantize.cuh`
- [#57741](https://github.com/sgl-project/sglang/issues/57741) [Bug] lora/embedding_lora_a: unguarded adapter/token/extra indices & unclamped rank_val row corruption (276 memcheck errors), int32 >2 GiB overflow (CUDA IMA), and gridDim.y > 65535 crash
- [#57733](https://github.com/sgl-project/sglang/issues/57733) [Bug] lora/chunked_embedding_lora_a: unused vocab_size OOB read (CUDA IMA), unguarded negative lora_index, signed int32 >2 GiB overflow, and unclamped rank_val row corruption
- [#57732](https://github.com/sgl-project/sglang/issues/57732) [Bug] dsa/transform_index: OOB topk_indices >= width read, gridDim.y >= 65536 crash, signed int32 >2 GiB overflow (CUDA IMA), strided topk=2048 corruption, and zero-topk compile crash
- [#57591](https://github.com/sgl-project/sglang/issues/57591) [Bug] mla_kv_pack_quantize_fp8: unclamped FP8 cast, signed int32 offset overflow, non-power-of-2 dim crash, empty input, and unvalidated output buffers
- [#57321](https://github.com/sgl-project/sglang/issues/57321) [Bug] fused_moe_router (`moe/router.py`): topk>2 crash, non-pow2 experts compile error, hardcoded stride OOB/corruption, -inf NaN, and int32 offset overflow
- [#57300](https://github.com/sgl-project/sglang/issues/57300) [Bug] DSV4 fused Triton sparse MLA decode kernels crash on topk_length=None, total_tokens >= 65536, empty batches, >2GB KV cache on CUDA, and perform OOB global reads on invalid indices
- [#57269](https://github.com/sgl-project/sglang/issues/57269) [Bug] fp8_kernel.py: 3D column-major scale crash/corruption and int32 offset overflows in MLA/block/group-dequant FP8 kernels
- [#61128](https://github.com/sgl-project/sglang/issues/61128) [Bug] inkling2 gate_sink / combine_gate_sink: signed int32 pointer-offset overflow and unchecked inner strides
- [#58104](https://github.com/sgl-project/sglang/issues/58104) [Bug] Tracker: Signed int32 pointer-offset overflow across Triton kernels
- [#56681](https://github.com/sgl-project/sglang/issues/56681) [Bug] denoiser_statistics: in-range -inf logits produce NaN entropy in _denoiser_partial_statistics and eager fallback
- [#56680](https://github.com/sgl-project/sglang/issues/56680) [Bug] page2d_cos_sin (_cos_sin_2d_kernel): OOB read past inv_page on non-power-of-2 dim, unchecked strides, and negative page_pos modulo mismatch
- [#56260](https://github.com/sgl-project/sglang/issues/56260) [Bug] `attn_residual.py`: `_mix_fused` / `_aggregate` silently drops tail columns when `H % 1024 != 0` (and writes nothing when `H < 1024`)
- [#56045](https://github.com/sgl-project/sglang/issues/56045) [Bug] `wide_row_softmax_triton` (& `uno_tree._candidate_lse_partials_kernel`): all-`-inf` block NaN poisoning and hardcoded `logits` row stride
- [#60228](https://github.com/sgl-project/sglang/issues/60228) [Bug] minimax_m2 rms_sumsq_serial / rms_apply_serial: inner-stride and scale strides unhandled; rms_apply writes its contiguous output using x1's row stride (out-of-buffer writes)
- [#60227](https://github.com/sgl-project/sglang/issues/60227) [Bug] triton_qk_rmsnorm passes q_weight/k_weight raw with no contiguity handling while inputs are normalized — silently wrong norm on non-contiguous weights
- [#60226](https://github.com/sgl-project/sglang/issues/60226) [Bug] MUSA triton topk_softmax / topk_sigmoid silently corrupt MoE routing on non-contiguous inputs and write outside strided output views
- [#60225](https://github.com/sgl-project/sglang/issues/60225) [Bug] torch.ops.sgl_kernel.top_p_renorm_probs validates probs contiguity but not the output tensor — strided out silently writes the result outside the caller's view
- [#60222](https://github.com/sgl-project/sglang/issues/60222) [Bug] transfer_kv family: host SIGFPE on empty indices / block_quota<=0 / num_warps=0 across 10 variants; page indices have no bounds check (silent OOB write + read)
- [#54376](https://github.com/sgl-project/sglang/issues/54376) [Bug] moe_align_block_size with block_size == 0 hangs the GPU indefinitely (device-side division by zero)
- [#54058](https://github.com/sgl-project/sglang/issues/54058) [Bug] sgl_per_token_group_quant_fp8 crashes with SIGFPE when group_size == 0 — division runs before the divisibility check
- [#52833](https://github.com/sgl-project/sglang/issues/52833) Out-of-vocab or negative token ids in custom_logit_processor / token_ids_logprobs crash the engine or silently mis-ban tokens
- [#61295](https://github.com/sgl-project/sglang/issues/61295) [Bug] `--schedule-policy priority` is listed in `ServerArgs` choices but rejected as unknown in `SchedulePolicy`
- [#60042](https://github.com/sgl-project/sglang/issues/60042) [Bug] `sglang.kernels.ops.sampling` `argmax_jit.can_argmax()` misses `batch_size` grid cap and `softmax()` mis-broadcasts 1D `temperatures`
- [#60034](https://github.com/sgl-project/sglang/issues/60034) [Bug] `sgl_kernel.apply_token_bitmask_inplace_cuda` terminates the process with `SIGFPE` on empty batch (`batch_size=0`) or empty `indices=[]`
- [#59548](https://github.com/sgl-project/sglang/issues/59548) [Bug] `sgl_kernel.fp8_scaled_mm`, `int8_scaled_mm`, `moe_sum_reduce`, and `fused_qk_norm_rope` crash or poison CUDA stream on empty (`M == 0`) batches
- [#59543](https://github.com/sgl-project/sglang/issues/59543) [Bug] `Gemma3RMSNorm.forward_cuda()` places `x.numel() == 0` guard after 2D/residual dispatch (dead code), and `GemmaRMSNorm` omits it — crashing with `CUDA_LAUNCH_INVALID_CONFIG` on empty batches
- [#59542](https://github.com/sgl-project/sglang/issues/59542) [Bug] `flashinfer_backend._safe_merge_state()` dispatches `head_dim=96` (`Phi-3.5-mini-instruct`) and `head_dim=80` (`StableLM-3B`) to FlashInfer `MergeState`, crashing with `Unsupported head_dim` + `SIGQUIT` on prefix-cache / chunked-prefill hits
- [#58653](https://github.com/sgl-project/sglang/issues/58653) [Bug] `RotaryEmbedding.forward_cuda` and `forward_native` crash with `RuntimeError` on empty (`0`-token) batches due to ambiguous `view(0, -1, head_size)`
- [#55869](https://github.com/sgl-project/sglang/issues/55869) [Bug] Empty model_loader_extra_config survives normalization and crashes DefaultModelLoader
- [#55868](https://github.com/sgl-project/sglang/issues/55868) [Bug] attn_cp_size=0 passes ServerArgs validation and causes division by zero in rank derivation
- [#54852](https://github.com/sgl-project/sglang/issues/54852) [Bug] Invalid `--log-level` raises `AttributeError: module 'logging' has no attribute ...` instead of a validation error
- [#61262](https://github.com/sgl-project/sglang/issues/61262) [Bug] [CPU] fused_linear_sigmoid_mul silently mis-reads a strided post_mul_mat
- [#61259](https://github.com/sgl-project/sglang/issues/61259) [Bug] assign_req_to_token_pool_cpu: duplicate req_pool_indices silently overwrite another request’s KV row
- [#61256](https://github.com/sgl-project/sglang/issues/61256) [Bug] fused_q_indexer_rope_first_quant: out-of-range positions read past cos_sin_cache
- [#61254](https://github.com/sgl-project/sglang/issues/61254) [Bug] mask_topk_ids: negative num_token_non_padded is cast to uint32 and silently disables the padding mask
- [#61025](https://github.com/sgl-project/sglang/issues/61025) [Bug] fused_qk_gemma_rmsnorm_cpu divides by zero when head_dim=0
- [#60748](https://github.com/sgl-project/sglang/issues/60748) [Bug] [CPU] fused_qk_norm_rope_cpu indexes cos_sin_cache with unvalidated position_ids
- [#60747](https://github.com/sgl-project/sglang/issues/60747) [Bug] [CPU] fused_qk_gemma_rmsnorm_with_gate_cpu divides by head_dim before checking it
- [#60744](https://github.com/sgl-project/sglang/issues/60744) [Bug] [CPU] CPU activation ops divide by a zero-width last dimension before any guard
- [#60742](https://github.com/sgl-project/sglang/issues/60742) [Bug] [CPU] FP8 MoE scale checks divide by zero block_size_N
- [#60741](https://github.com/sgl-project/sglang/issues/60741) [Bug] [CPU] qkv_proj_with_rope_fused_weight reads an empty cos/sin cache
- [#60740](https://github.com/sgl-project/sglang/issues/60740) [Bug] [CPU] qkv_proj_with_rope_fused_weight divides by zero on q_lora_rank=0
- [#60739](https://github.com/sgl-project/sglang/issues/60739) [Bug] [CPU] qkv_proj_with_rope reads an empty cos/sin cache
- [#60738](https://github.com/sgl-project/sglang/issues/60738) [Bug] [CPU] qkv_proj_with_rope divides by a zero FP8 block size
- [#60737](https://github.com/sgl-project/sglang/issues/60737) [Bug] [CPU] mxfp4_w4a8_scaled_mm_cpu divides by zero on a zero-width activation
- [#60736](https://github.com/sgl-project/sglang/issues/60736) [Bug] [CPU] mxfp4_scaled_mm_cpu divides by zero on a zero-width activation
- [#60735](https://github.com/sgl-project/sglang/issues/60735) [Bug] [CPU] multimodal_rotary_embedding reads an empty cos/sin cache
- [#60734](https://github.com/sgl-project/sglang/issues/60734) [Bug] [CPU] int8_scaled_mm_with_quant divides by zero on K=0
- [#60732](https://github.com/sgl-project/sglang/issues/60732) [Bug] [CPU] int4_scaled_mm_cpu divides K by zero weight-metadata groups
- [#60731](https://github.com/sgl-project/sglang/issues/60731) [Bug] [CPU] convert_weight_packed_scale_zp / int4 GEMM on int4_scaled_mm scales G=0
- [#60730](https://github.com/sgl-project/sglang/issues/60730) [Bug] [CPU] fused_sigmoid_gating_delta_rule_update_cpu divides by zero on zero heads
- [#60729](https://github.com/sgl-project/sglang/issues/60729) [Bug] [CPU] fused_linear_sigmoid_mul divides by zero on zero feature width
- [#60728](https://github.com/sgl-project/sglang/issues/60728) [Bug] [CPU] fused_input_proj_cpu divides by zero K
- [#60727](https://github.com/sgl-project/sglang/issues/60727) [Bug] [CPU] fused_experts_cpu divides by zero on FP8 block_size=0
- [#60726](https://github.com/sgl-project/sglang/issues/60726) [Bug] [CPU] fp8_scaled_mm_cpu divides by zero on a zero-width block-scaled activation
- [#60725](https://github.com/sgl-project/sglang/issues/60725) [Bug] [CPU] fp8_scaled_mm_cpu divides by a zero block_size without validation
- [#60724](https://github.com/sgl-project/sglang/issues/60724) [Bug] [CPU] flash_attn_varlen_func divides by zero on num_heads_kv=0
- [#60721](https://github.com/sgl-project/sglang/issues/60721) [Bug] [CPU] extend_attention_cpu divides by zero on num_heads_kv=0
- [#60710](https://github.com/sgl-project/sglang/issues/60710) [Bug] [CPU] fp8_per_tensor_scaled_mm_cpu divides by zero on a zero-width activation
- [#60709](https://github.com/sgl-project/sglang/issues/60709) [Bug] [CPU] convert_weight_packed_scale_zp divides by zero K
- [#60708](https://github.com/sgl-project/sglang/issues/60708) [Bug] [CPU] conv3d_embed_cpu divides by zero on zero input channels
- [#60707](https://github.com/sgl-project/sglang/issues/60707) [Bug] [CPU] chunk_gated_delta_rule_cpu divides by zero on zero heads
- [#60706](https://github.com/sgl-project/sglang/issues/60706) [Bug] [CPU] build_tree_kernel_efficient_cpu divides by zero topk
- [#60705](https://github.com/sgl-project/sglang/issues/60705) [Bug] [CPU] apply_rotary_emb reads an empty cos/sin cache
- [#60704](https://github.com/sgl-project/sglang/issues/60704) [Bug] [CPU] fused_experts_cpu divides by zero on zero-width K/N dimensions
- [#60686](https://github.com/sgl-project/sglang/issues/60686) [Bug] [CPU] int4_scaled_mm_cpu accepts an empty packed weight
- [#60685](https://github.com/sgl-project/sglang/issues/60685) [Bug] [CPU] shm_allgather_into_tensor ignores the output tensor capacity
- [#60684](https://github.com/sgl-project/sglang/issues/60684) [Bug] [CPU] decode/extend attention CPU wrappers do not validate output capacity
- [#60675](https://github.com/sgl-project/sglang/issues/60675) [Bug] [CPU] RoPE CPU entry points use unvalidated positions as cache rows
- [#60674](https://github.com/sgl-project/sglang/issues/60674) [Bug] [CPU] shm_alltoall writes into an output tensor without checking its capacity
- [#60672](https://github.com/sgl-project/sglang/issues/60672) [Bug] [CPU] fused_experts_cpu indexes the MoE histogram with unvalidated expert ids
- [#60668](https://github.com/sgl-project/sglang/issues/60668) [Bug] [CPU] store_cache_cpu writes outside the KV cache for out-of-range page indices
- [#60394](https://github.com/sgl-project/sglang/issues/60394) [Bug] [CPU] qkv_proj_with_rope divides by zero when num_heads=0 or rotary_dim=0
- [#60393](https://github.com/sgl-project/sglang/issues/60393) [Bug] [CPU] decode/extend/flash_attn CPU launchers divide by zero when num_heads_kv=0
- [#60392](https://github.com/sgl-project/sglang/issues/60392) [Bug] [CPU] fused_qkvzba_split_reshape_cat_cpu divides by zero when num_heads_qk=0
- [#60391](https://github.com/sgl-project/sglang/issues/60391) [Bug] [CPU] image_preprocess_cpu divides by zero when patch_size=0
- [#47607](https://github.com/sgl-project/sglang/issues/47607) [Test] Cover model-loader extra config validation
- [#47594](https://github.com/sgl-project/sglang/issues/47594) [Test] Add CPU unit coverage for MTP weight filtering
- [#54260](https://github.com/sgl-project/sglang/issues/54260) [Bug] sglang generate --config rejects a model_path supplied only in the config
- [#61858](https://github.com/sgl-project/sglang/issues/61858) [RFC] Experimental Rust Scheduler Backend for SGLang

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 140,866 · **Open issues:** 3,494 · **Last push:** 1h ago

On December 27, 2026, the llama.cpp project released several new versions, including b13726, which addressed an issue with the directly called clCreateBufferWithProperties in Conv3D_GMEM, and b13725, which fixed early termination in the --moe-cache-fit option. Noteworthy merged features include a fix for F16 KV decoding on Xe2 utilizing DPAS in b13724, enhancements in the GATED_DELTA_NET with subgroup reductions in b13723, and optimizations for granite models by skipping unnecessary residual and embedding scales. A particularly significant new issue reported involved a GLM-5.4 evaluation bug leading to an abort on the first request due to a null layer input tensor. Overall, the day saw key improvements and bug fixes that enhance performance and user experience.

#### 🚀 New Releases
- [b13726](https://github.com/ggml-org/llama.cpp/releases/tag/b13726) b13726
- [b13725](https://github.com/ggml-org/llama.cpp/releases/tag/b13725) b13725
- [b13724](https://github.com/ggml-org/llama.cpp/releases/tag/b13724) b13724
- [b13723](https://github.com/ggml-org/llama.cpp/releases/tag/b13723) b13723
- [b13722](https://github.com/ggml-org/llama.cpp/releases/tag/b13722) b13722
- [b13721](https://github.com/ggml-org/llama.cpp/releases/tag/b13721) b13721

#### ✅ Merged PRs
- [#35899](https://github.com/ggml-org/llama.cpp/pull/35899) opencl : avoid direct clCreateBufferWithProperties call in Conv3D_GMEM
- [#35961](https://github.com/ggml-org/llama.cpp/pull/35961) common : fix --moe-cache-fit giving up early
- [#35447](https://github.com/ggml-org/llama.cpp/pull/35447) sycl: use DPAS for F16 KV decode on Xe2 at head size 128
- [#35618](https://github.com/ggml-org/llama.cpp/pull/35618) vulkan: use one subgroup reduction per token in GATED_DELTA_NET
- [#35790](https://github.com/ggml-org/llama.cpp/pull/35790) models(granite): skip residual scale = 1.0f
- [#35073](https://github.com/ggml-org/llama.cpp/pull/35073) sycl: enable XMX ESIMD kernels on Panther Lake and Wildcat Lake
- [#35122](https://github.com/ggml-org/llama.cpp/pull/35122) sycl: remove the buffer reset hook
- [#35355](https://github.com/ggml-org/llama.cpp/pull/35355) sycl: wrap the sequence index in the FA mask scan for shared masks

#### 🐛 New Issues
- [#35931](https://github.com/ggml-org/llama.cpp/issues/35931) Eval bug: GLM-5.4 (glm-loop) + --spec-type draft-dflash2 aborts on first request: "layer input tensor is null" 💬3
- [#35947](https://github.com/ggml-org/llama.cpp/issues/35947) json-schema-to-grammar: format="time" / "date-time" hardcodes [0-9]{3} fractional seconds and rejects valid RFC 3339 timestamps 💬2
- [#35950](https://github.com/ggml-org/llama.cpp/issues/35950) Misc. bug: conversion fails when the model card lists Norwegian `bug-unconfirmed` 💬1
- [#35937](https://github.com/ggml-org/llama.cpp/issues/35937) Feature Request: Stand-alone container image for Llama chat UI `enhancement`
- [#35932](https://github.com/ggml-org/llama.cpp/issues/35932) Eval bug: `llama_model_minicpm` fallback `f_logit_scale = 256.0f / n_embd` is inverted by `llama_model_granite::graph`, inflating logits by `(n_embd / 256)^2` (`36x`–`81x`) on legacy MiniCPM GGUFs 💬1
- [#36007](https://github.com/ggml-org/llama.cpp/issues/36007) Misc. bug: Mistral/NemoChonk tokenizer parses literal "[ARGS]" in plain text as control token 32 unless --no-parse-special is used
- [#36006](https://github.com/ggml-org/llama.cpp/issues/36006) vulkan: MMVQ being disabled on all ARM vulkan devices and slowed down token generation by 22% `bug-unconfirmed`
- [#35999](https://github.com/ggml-org/llama.cpp/issues/35999) Compile bug: OpenCL does not build with GGML_OPENCL_USE_ADRENO_KERNELS=OFF
- [#35954](https://github.com/ggml-org/llama.cpp/issues/35954) sycl : plan for faster Qwen4 MoE inference on Arc Pro B70
- [#35988](https://github.com/ggml-org/llama.cpp/issues/35988) Misc. bug: JSON schema grammar refuses a key when it is in the beginning of a listed key `bug-unconfirmed`
- [#35977](https://github.com/ggml-org/llama.cpp/issues/35977) Misc. bug: metal : wrong results when the graph reorder separates nodes that have a fusion alloc dep
- [#35971](https://github.com/ggml-org/llama.cpp/issues/35971) json-schema-to-grammar: `format="ipv4"` is silently ignored and falls back to unconstrained `string` (accepts `"256.0.0.1"`, `"not-an-ip"`)
- [#35969](https://github.com/ggml-org/llama.cpp/issues/35969) json-schema-to-grammar: `STRING_FORMAT_RULES["date"]` accepts impossible calendar dates (`"2025-02-30"`, `"2025-02-31"`, `"2025-04-31"`)
- [#35968](https://github.com/ggml-org/llama.cpp/issues/35968) json-schema: `type: "number"` silently ignores `minimum`, `maximum`, `exclusiveMinimum`, and `exclusiveMaximum`
- [#35967](https://github.com/ggml-org/llama.cpp/issues/35967) json-schema-to-grammar: `_visit_pattern()` throws `unsupported_pattern` on `\d` and silently falls back to unconstrained `string`
- [#35962](https://github.com/ggml-org/llama.cpp/issues/35962) Misc. bug: mtmd: LFM3-VL can go over --image-max-tokens on very thin images
- [#35944](https://github.com/ggml-org/llama.cpp/issues/35944) json-schema: $ref returns immediately and silently drops Draft 2019-09/2020-12 sibling keywords
- [#35943](https://github.com/ggml-org/llama.cpp/issues/35943) json-schema: build_integer() silently ignores exclusiveMinimum/exclusiveMaximum when minimum/maximum is also present
- [#35942](https://github.com/ggml-org/llama.cpp/issues/35942) json-schema-to-grammar: _not_strings() allows unescaped control characters and invalid escapes in additionalProperties keys (invalid JSON)
- [#35941](https://github.com/ggml-org/llama.cpp/issues/35941) Eval bug: DistilBertForSequenceClassification silently applies `tanh` instead of `ReLU` in the classification head (`--pooling rank`), corrupting logits and inverting rank order
- [#35940](https://github.com/ggml-org/llama.cpp/issues/35940) Eval bug: T5 v1.0 models with tied embeddings omit `d_model ** -0.5` decoder output scaling, magnifying logits by `sqrt(d_model)` (22.63x on t5-small)
- [#35930](https://github.com/ggml-org/llama.cpp/issues/35930) Eval bug: `llama_kv_cache::build_rope_shift` re-applies `rp.attn_factor` on every KV context shift, causing exponential key-norm compounding (`mscale^(N+1)`)
- [#35923](https://github.com/ggml-org/llama.cpp/issues/35923) Misc. bug: Vulkan: emulated coopmat on Intel Tiger Lake iGPU (Iris Xe, Mesa ANV) - prefill up to 19x slower, decode device-lost (Muse-Glimmer-30B), CPU repack assert (Cyber-Tiel-35B); GGML_VK_DISABLE_COOPMAT=1 restores speed

#### 🔒 Closed Issues
- [#28990](https://github.com/ggml-org/llama.cpp/issues/28990) Feature Request: Performance Improvements on SYCL
- [#31351](https://github.com/ggml-org/llama.cpp/issues/31351) Misc. bug: router memory measurement leaves out the draft model
- [#30006](https://github.com/ggml-org/llama.cpp/issues/30006) [Vulkan][Mali] Mali-G925: coopmat is a ~2.4x prefill pessimization (GGML_VK_DISABLE_COOPMAT=1 gives 2.36x)
- [#32062](https://github.com/ggml-org/llama.cpp/issues/32062) CUDA backend: fatal CUDA error + NVIDIA driver reset (nvlddmkm Event 153) during sustained batched prompt processing while an NVENC encoder shares the GPU — Vulkan build is stable at the same VRAM footprint (depth-dependent)
- [#32070](https://github.com/ggml-org/llama.cpp/issues/32070) Eval bug: LFM2-VL-1.6B: Slow image processing and image context retention on Android (Galaxy S24)
- [#35420](https://github.com/ggml-org/llama.cpp/issues/35420) [Bug] ggml_ssm_scan: unvalidated ids tensor reads out-of-bounds state memory (silent garbage / SIGSEGV), and B/C with ne[1]==0 crashes the CPU kernel at its own nh % n_group guard (SIGFPE)
- [#35414](https://github.com/ggml-org/llama.cpp/issues/35414) [Bug] ggml_mul_mat with quantized src0 and K not a multiple of the block size silently computes wrong results (rel err ~1.0); the only guard that fires is an accidental transposition abort
- [#35412](https://github.com/ggml-org/llama.cpp/issues/35412) [Bug] ggml_quantize_chunk: n_per_row == 0 crashes with SIGFPE (the guard expression itself divides by zero); non-multiple n_per_row silently writes fewer bytes than the returned row_size
- [#35479](https://github.com/ggml-org/llama.cpp/issues/35479) Eval bug: vram over usage
- [#35419](https://github.com/ggml-org/llama.cpp/issues/35419) [Bug] ggml_im2col with stride s0 == 0 crashes with SIGFPE — the output-size division runs before the OW > 0 assert can reject it
- [#35418](https://github.com/ggml-org/llama.cpp/issues/35418) [Bug] ggml_arange with step == 0 silently builds a tensor with ne[0] = INT64_MIN (ceilf(inf) -> int64 UB); only stop > start is checked
- [#35417](https://github.com/ggml-org/llama.cpp/issues/35417) [Bug] ggml_rope_ext with a zero-width input (ne[0] == 0) segfaults in the compute graph; the kernel's own n_dims <= ne0 assert never gets a chance
- [#35416](https://github.com/ggml-org/llama.cpp/issues/35416) [Bug] ggml_flash_attn_ext with k/v head-count dimension == 0 crashes with SIGFPE inside the ggml_can_mul_mat divisibility check
- [#35415](https://github.com/ggml-org/llama.cpp/issues/35415) [Bug] ggml_mul_mat_id does not bound-check expert ids: out-of-range ids silently produce garbage output and read at id-controlled offsets (SIGSEGV at large ids)
- [#35605](https://github.com/ggml-org/llama.cpp/issues/35605) JavaCPP full Java binding for llama.cpp v1.2.0 (CUDA GPU inference, examples & stress suite) — donated to bytedeco/llama.cpp-java

### Ollama (`ollama/ollama`)

**Stars:** 191,529 · **Open issues:** 5,378 · **Last push:** 2h ago

On December 27, 2026, there were no new releases for Ollama, but several important developments occurred in the merged pull requests. Notably, PR #20588 enhances the anthropic model by implementing an `end_turn` feature for handling unknown stop reasons, while PR #20924 extends the timeout for the Codex restore test to improve reliability. A significant new issue reported is #20936, which indicates that the `ollama launch pi --model <model>` command no longer prompts users to download a missing model, suggesting a regression that may affect newcomers to the platform. Other issues include problems with account login and model integration, highlighting areas requiring urgent attention.

#### ✅ Merged PRs
- [#20588](https://github.com/ollama/ollama/pull/20588) anthropic: use end_turn for unknown stop reasons
- [#20924](https://github.com/ollama/ollama/pull/20924) launch: give the Codex restore timeout test more time

#### 🐛 New Issues
- [#20936](https://github.com/ollama/ollama/issues/20936) `ollama launch pi --model <model>` no longer offers to download a missing model 💬3
- [#20938](https://github.com/ollama/ollama/issues/20938) glm-ocr loops until 16384 tokens / HTTP 500 "token repeat limit reached" on 0.40.26 (Windows 11, RTX 5060 Ti); works on 0.34.0 `bug` 💬2
- [#20934](https://github.com/ollama/ollama/issues/20934) Account login is no longer working
- [#20945](https://github.com/ollama/ollama/issues/20945) OpenClaw Integration: Vision models report 'does not support images' despite correct capabilities
- [#20928](https://github.com/ollama/ollama/issues/20928) ollama create --combine silently ignores --draft-quantize `bug`

#### 🔒 Closed Issues
- [#20938](https://github.com/ollama/ollama/issues/20938) glm-ocr loops until 16384 tokens / HTTP 500 "token repeat limit reached" on 0.40.26 (Windows 11, RTX 5060 Ti); works on 0.34.0
- [#20934](https://github.com/ollama/ollama/issues/20934) Account login is no longer working

### LiteLLM (`BerriAI/litellm`)

**Stars:** 66,195 · **Open issues:** 6,524 · **Last push:** <1h ago

Today in the LiteLLM ecosystem, there were no new releases, but several significant bug fixes were merged. Noteworthy changes include fixes to the router for better handling of team-model affinity after admin failover, and adjustments to the guardrails that ensure proper masking of content after escaped line breaks. Additionally, a fix was implemented that allows Claude Opus 5.6 tool conversations to maintain continuity by preventing premature termination with a 400 error. On the issue front, a critical bug was reported regarding the 1.114+ /user/daily/activity/aggregated endpoint, which returns a 500 error when queried for periods of 30 or more days under specific database conditions.

#### ✅ Merged PRs
- [#61868](https://github.com/BerriAI/litellm/pull/61868) fix(router): stop logging a failed context window fallback on streamed /v1/messages as a success
- [#61874](https://github.com/BerriAI/litellm/pull/61874) fix(guardrails): run after-delivery guardrails and Presidio masking on a cached streamed text completion
- [#61870](https://github.com/BerriAI/litellm/pull/61870) fix(responses): keep Claude Opus 5.6 tool conversations on a Bedrock inference profile ARN from stopping with a 400
- [#61875](https://github.com/BerriAI/litellm/pull/61875) test(databricks): give the megabyte model name request room past the 15 second client timeout
- [#61873](https://github.com/BerriAI/litellm/pull/61873) fix(proxy): keep the DeepSeek V4.1 thinking prompt out of counts when the host reads thinking as off
- [#61872](https://github.com/BerriAI/litellm/pull/61872) fix(guardrails): mask values that follow an escaped line break in the content filter
- [#61867](https://github.com/BerriAI/litellm/pull/61867) fix(types): give a streaming text completion chunk built from no choices one blank choice again
- [#61777](https://github.com/BerriAI/litellm/pull/61777) fix(router): keep team-model affinity after admin failover and in mixed shared/team groups
- [#60839](https://github.com/BerriAI/litellm/pull/60839) fix(router): run the context window fallback when a streamed /v1/messages request overflows before content
- [#61774](https://github.com/BerriAI/litellm/pull/61774) fix(proxy): check pass-through prompts when a User-Agent tag picks the during-call step
- [#61773](https://github.com/BerriAI/litellm/pull/61773) fix(router): send traffic to a timed-out deployment again after the latency window with Redis
- [#61772](https://github.com/BerriAI/litellm/pull/61772) fix(proxy): show every disabled LDAP user across deactivation preview runs, not the same 200
- [#61771](https://github.com/BerriAI/litellm/pull/61771) fix(ui): wrap long authors in the agent change request list so the date stays in view
- [#61770](https://github.com/BerriAI/litellm/pull/61770) fix(bedrock): keep tool_choice for functions in additional_tools when web_search is dropped on the Responses API
- [#61766](https://github.com/BerriAI/litellm/pull/61766) fix(bedrock): answer India GPT-5.6 Luna and Terra deployments named by ARN again
- [#61764](https://github.com/BerriAI/litellm/pull/61764) fix(router): finish a /v1/responses stream cut after text on the only deployment left
- [#61763](https://github.com/BerriAI/litellm/pull/61763) fix(fireworks_ai): bill the model that answered a stopped stream on a custom FireRouter name
- [#61759](https://github.com/BerriAI/litellm/pull/61759) fix(cost): bill an image on a Vertex AI base_model at the Vertex AI price again
- [#61758](https://github.com/BerriAI/litellm/pull/61758) fix(cli): keep lite opencode answering when OPENCODE_CONFIG_CONTENT is already set
- [#61757](https://github.com/BerriAI/litellm/pull/61757) fix(proxy): keep a model listed when a same-named team alias points at a deleted team model
- [#61756](https://github.com/BerriAI/litellm/pull/61756) fix(gemini): return the song again for image detail original on Lyria and Omni models
- [#61754](https://github.com/BerriAI/litellm/pull/61754) fix(router): keep the long-context cache rates in model info when billing still uses the cost map
- [#61753](https://github.com/BerriAI/litellm/pull/61753) fix(interactions): give response header callbacks the provider name on streamed Router interactions
- [#61749](https://github.com/BerriAI/litellm/pull/61749) fix(ui): lock OAuth token fields for MCP roles and show prefixed saved tools as on
- [#61851](https://github.com/BerriAI/litellm/pull/61851) fix(responses): leave silent_model copies out of the conversation replayed from a session
- [#61861](https://github.com/BerriAI/litellm/pull/61861) fix(bedrock): answer resends of Claude turns that think after text on Converse streams, with no empty message on JSON answers
- [#61865](https://github.com/BerriAI/litellm/pull/61865) fix(proxy): charge a tag created during a customer organization's batch or background job
- [#61858](https://github.com/BerriAI/litellm/pull/61858) fix(proxy): search and memory follow a hook's tag again for wildcard aliases and backup models
- [#61863](https://github.com/BerriAI/litellm/pull/61863) fix(proxy): keep audit entries when a worker restarts during many separate changes with tracing on
- [#61856](https://github.com/BerriAI/litellm/pull/61856) fix(model_info): keep Hugging Face listings fast while model details refresh in the background
- [#61853](https://github.com/BerriAI/litellm/pull/61853) fix(proxy): bill a refused background Responses stream once, read back or not
- [#61855](https://github.com/BerriAI/litellm/pull/61855) fix(gemini): stream every search citation on the answer it supports when Gemini plans first
- [#61854](https://github.com/BerriAI/litellm/pull/61854) fix(proxy): show the admin's successor on a model group's regional Bedrock retirement alerts and emails
- [#61848](https://github.com/BerriAI/litellm/pull/61848) fix(responses): keep streaming Claude's answer live in Codex when a web search finishes after text started
- [#61857](https://github.com/BerriAI/litellm/pull/61857) fix(compression): keep the opening request and answer over-window sessions as before #61439
- [#61849](https://github.com/BerriAI/litellm/pull/61849) fix(decisions): point a question at its image when Japanese, Chinese, Korean or Thai text follows the image name
- [#61859](https://github.com/BerriAI/litellm/pull/61859) fix(responses): moving a Claude 4.x tool conversation with a used remote MCP step to Claude 5.6 returns 200 again
- [#61852](https://github.com/BerriAI/litellm/pull/61852) fix(ui): let a click finish before the agent change form shows a field error
- [#61845](https://github.com/BerriAI/litellm/pull/61845) test(e2e): pin the person in the Together json_schema test so the reply cannot run past max_tokens
- [#61850](https://github.com/BerriAI/litellm/pull/61850) test(integration): hold the reset lease in the stale zero reset test so the gateway's own sweep cannot zero the row first
- [#61847](https://github.com/BerriAI/litellm/pull/61847) fix(soniox): stop charging the prompt for realtime sessions closed before Soniox processes audio
- [#61846](https://github.com/BerriAI/litellm/pull/61846) fix(guardrails): name the guardrail when Lakera returns an error with no body
- [#61844](https://github.com/BerriAI/litellm/pull/61844) fix(terraform): let removed model blocks and imports finish when a model's access groups cannot be read
- [#61747](https://github.com/BerriAI/litellm/pull/61747) fix(soniox): count realtime prompt and context cost in spend and budgets, and accept null context sections
- [#61709](https://github.com/BerriAI/litellm/pull/61709) fix(responses): keep text and reasoning items separate when reasoning streams after text
- [#61750](https://github.com/BerriAI/litellm/pull/61750) fix(auto_router): record no savings figure for a /v1/messages turn that resumes a paused answer
- [#61748](https://github.com/BerriAI/litellm/pull/61748) fix(proxy): order a Codex catalog alias by the codex_priority of the wildcard route serving its target
- [#61745](https://github.com/BerriAI/litellm/pull/61745) fix(code_interpreter): keep saved session files when other sandboxes have expired
- [#61842](https://github.com/BerriAI/litellm/pull/61842) test(integration): size the two-worker OTel excluded services test timeouts from the measured boot budget
- [#61840](https://github.com/BerriAI/litellm/pull/61840) fix(artifacts): return the artifact list instead of a 500 in PgBouncer mode
- [#61730](https://github.com/BerriAI/litellm/pull/61730) fix(cost-map): rolling model metadata audit (2026-12-26)
- [#61837](https://github.com/BerriAI/litellm/pull/61837) fix(otel): record gen_ai.response.finish_reasons as a string array
- [#61825](https://github.com/BerriAI/litellm/pull/61825) fix(usage): load 30+ day user activity reports in pgbouncer mode
- [#61829](https://github.com/BerriAI/litellm/pull/61829) test(migrations): make the request log scan timeout test deterministic
- [#61813](https://github.com/BerriAI/litellm/pull/61813) fix(responses): answer Claude follow-ups whose thinking steps had silent searches between them
- [#60935](https://github.com/BerriAI/litellm/pull/60935) fix(proxy): stop reinstalling memory cleanup triggers on every db push boot
- [#61820](https://github.com/BerriAI/litellm/pull/61820) test(memory): revoke JWT team access with tokens that carry no team claim
- [#61809](https://github.com/BerriAI/litellm/pull/61809) fix(cost-map): send low, medium and high effort to OpenCode Go models again
- [#61805](https://github.com/BerriAI/litellm/pull/61805) fix(mcp): keep a role's saved toolset tools in the Edit Toolset picker
- [#61808](https://github.com/BerriAI/litellm/pull/61808) fix(cli): let lite copilot resume sessions on models past the first 50
- [#61806](https://github.com/BerriAI/litellm/pull/61806) fix(nebius): keep uncatalogued models answering any reasoning_effort when drop_params is on
- [#61751](https://github.com/BerriAI/litellm/pull/61751) test(helicone): check completions return before Helicone answers instead of timing them

#### 🐛 New Issues
- [#61803](https://github.com/BerriAI/litellm/issues/61803) [Bug]: 1.114+ /user/daily/activity/aggregated returns 500 for ranges of 30+ days when database_disable_prepared_statements: true (pgbouncer mode) `bug` `regression` `priority:p0` `lift:small` 💬5
- [#61835](https://github.com/BerriAI/litellm/issues/61835) [Bug]: One request OpenRouter has no provider for cools the deployment down for every caller `llm translation` `domain:routing` `provider:openrouter` `priority:p2` 💬1
- [#61828](https://github.com/BerriAI/litellm/issues/61828) [Bug]: /v1/messages to OpenAI-compatible chat model drops tool_reference results — Claude Code ToolSearch appears empty `llm translation` `claude code` `domain:llm-translation` `priority:p2` 💬1
- [#61790](https://github.com/BerriAI/litellm/issues/61790) [Bug]: OTel callback records gen_ai.response.finish_reasons as a JSON string instead of string[] `bug` `priority:p2` `lift:small` `domain:observability` 💬1

#### 🔒 Closed Issues
- [#61803](https://github.com/BerriAI/litellm/issues/61803) [Bug]: 1.114+ /user/daily/activity/aggregated returns 500 for ranges of 30+ days when database_disable_prepared_statements: true (pgbouncer mode)
- [#61565](https://github.com/BerriAI/litellm/issues/61565) [Bug]: Keep text segments separate across reasoning in Responses streams
- [#61790](https://github.com/BerriAI/litellm/issues/61790) [Bug]: OTel callback records gen_ai.response.finish_reasons as a JSON string instead of string[]

### Unsloth (`unslothai/unsloth`)

**Stars:** 85,357 · **Open issues:** 1,162 · **Last push:** <1h ago

On December 27, 2026, there were no new releases for Unsloth, but significant progress was made with the merging of 27 pull requests. Key enhancements included improvements to the Studio environment, such as the resolution of training issues with vision models noted in pull request #27258, and the refinement of comment limits in various files to ensure better readability and maintainability. Additionally, the merging of pull request #27221 for the NemoChonk module improved training speeds by 8 to 10%. Noteworthy new issues emerged, particularly the bug reported in issue #27081 which indicated that Unsloth crashes on Windows during Qlora training, drawing attention to the stability of the application under certain conditions.

#### ✅ Merged PRs
- [#27272](https://github.com/unslothai/unsloth/pull/27272) GRPO on several GPUs with FSDP2 and no vLLM: FastModel no longer crashes
- [#27276](https://github.com/unslothai/unsloth/pull/27276) Comments in five Studio backend files fit the per-file limit
- [#27277](https://github.com/unslothai/unsloth/pull/27277) Comments in three new test files fit the per-file limit
- [#26062](https://github.com/unslothai/unsloth/pull/26062) Refactor: resolve models and LoRA bases the same way in FastLanguageModel and FastModel
- [#27258](https://github.com/unslothai/unsloth/pull/27258) DPO on a vision model with a plain tokenizer trains again with TRL 0.22 to 0.28
- [#27270](https://github.com/unslothai/unsloth/pull/27270) Studio: Gemma 4 keeps its context where MTP, a draft length or a micro-batch is chosen by hand
- [#26059](https://github.com/unslothai/unsloth/pull/26059) Studio refactor: share one way to run nvidia-smi
- [#27245](https://github.com/unslothai/unsloth/pull/27245) Two and more GPUs: int8 by name with pipeline parallel, 4-bit / FP8 / NVFP4 MoE models with expert plus context parallel
- [#27263](https://github.com/unslothai/unsloth/pull/27263) CI, Docker and scripts: help texts within the comment limit
- [#27261](https://github.com/unslothai/unsloth/pull/27261) Tests: shorter help texts, no markers for lint rules that are off
- [#27260](https://github.com/unslothai/unsloth/pull/27260) Frontend: one lint setting instead of 940 per-line markers
- [#27262](https://github.com/unslothai/unsloth/pull/27262) Studio backend and CLI: the last files above the comment limit
- [#27251](https://github.com/unslothai/unsloth/pull/27251) Studio: move the sd.cpp pin to the December 26 build (pictures without a graphics card decode 2 to 3 times faster)
- [#27265](https://github.com/unslothai/unsloth/pull/27265) offload_layers: the trial that picks the faster order of gradient accumulation also ends when micro-batches run in groups
- [#27201](https://github.com/unslothai/unsloth/pull/27201) Studio: Qwen-Image-2.1 edits are no longer refused for system memory that a container still has
- [#27224](https://github.com/unslothai/unsloth/pull/27224) Pipeline parallel: full finetuning of models with tied embeddings
- [#27214](https://github.com/unslothai/unsloth/pull/27214) Studio: one of our own quantized files loads from a folder too
- [#27249](https://github.com/unslothai/unsloth/pull/27249) Studio: after a compaction of a long chat the next questions no longer wait 5 seconds each
- [#27255](https://github.com/unslothai/unsloth/pull/27255) Studio: an extra argument such as --metrics no longer costs the drafter, the expert cache or context
- [#27254](https://github.com/unslothai/unsloth/pull/27254) Studio: with several slots, a context set by hand to Auto's own value keeps Auto's prompt settings
- [#27256](https://github.com/unslothai/unsloth/pull/27256) Studio: chats stay parked where the usual share of RAM just misses their full context
- [#27233](https://github.com/unslothai/unsloth/pull/27233) Studio on Windows: Ryzen PCs with 24 to 64 GB of RAM load more GGUF picture models
- [#27221](https://github.com/unslothai/unsloth/pull/27221) NemoChonk: packed training is 8 to 10% faster, padding no longer goes through the experts
- [#27248](https://github.com/unslothai/unsloth/pull/27248) Studio: a question that was edited or asked again is looked up in the earlier chat too
- [#27250](https://github.com/unslothai/unsloth/pull/27250) Studio: Gemma-4-26B and Qwen3.6-35B get the expert cache with a little less free memory on the card
- [#27187](https://github.com/unslothai/unsloth/pull/27187) Studio: pressing Load again for the image or video model that is already loaded keeps it
- [#27252](https://github.com/unslothai/unsloth/pull/27252) Comments in three more Studio backend files fit the per-file limit
- [#27253](https://github.com/unslothai/unsloth/pull/27253) Comments in the GGUF LoRA kernel test fit the per-file limit
- [#26064](https://github.com/unslothai/unsloth/pull/26064) Studio refactor: turn training settings into trainer arguments in one place
- [#27209](https://github.com/unslothai/unsloth/pull/27209) Studio: the full LTX-2.3 video model starts at 30 steps, a quarter less waiting
- [#27237](https://github.com/unslothai/unsloth/pull/27237) Comments in three new frontend files fit the per-file limit
- [#27246](https://github.com/unslothai/unsloth/pull/27246) Studio: after a compaction, a failed command is listed with its own error
- [#26846](https://github.com/unslothai/unsloth/pull/26846) Studio GRPO: ignore the exponent of a unit in numeric rewards
- [#27242](https://github.com/unslothai/unsloth/pull/27242) GGUF models: one-launch products only where they write faster (Qwen3.8, NemoChonk on RTX 40 and 50)
- [#27244](https://github.com/unslothai/unsloth/pull/27244) Studio tests: the test for missing experts on the CPU also runs on Windows
- [#27199](https://github.com/unslothai/unsloth/pull/27199) Studio: a fast MiniMax-H3 LoRA sets its own steps, motion shift and sampler
- [#27234](https://github.com/unslothai/unsloth/pull/27234) Studio: a search without a hit is no failed command
- [#27241](https://github.com/unslothai/unsloth/pull/27241) Studio: three models write 1.3 to 1.8 times as fast on a full 32 GB RTX 50 in WSL2
- [#27202](https://github.com/unslothai/unsloth/pull/27202) Studio: a LoRA on FLUX.2 klein no longer downloads the full 7.4 GB model
- [#27236](https://github.com/unslothai/unsloth/pull/27236) Studio: loading a model again with the same settings no longer restarts it when one slot was set by hand
- [#26067](https://github.com/unslothai/unsloth/pull/26067) Studio refactor: share one reader for GGUF file headers
- [#27239](https://github.com/unslothai/unsloth/pull/27239) One test helper drops a comment over the per-file limit
- [#27238](https://github.com/unslothai/unsloth/pull/27238) Comments in three Studio backend files fit the per-file limit
- [#27230](https://github.com/unslothai/unsloth/pull/27230) Studio: a question about several early facts of a compacted chat is looked up too
- [#27219](https://github.com/unslothai/unsloth/pull/27219) Studio: a long list of tool calls ends after one window instead of running on (MLX and transformers)
- [#25449](https://github.com/unslothai/unsloth/pull/25449) Studio: mask the whole URL login when a password contains "@"
- [#27191](https://github.com/unslothai/unsloth/pull/27191) Studio: MiniMax-H3-Image says before the download that it cannot use a DoRA, LoKr or LoHa file
- [#26462](https://github.com/unslothai/unsloth/pull/26462) NEFTune: the same noise with context parallelism as on one GPU
- [#27217](https://github.com/unslothai/unsloth/pull/27217) Comments in training and kernel files fit the per-file limit
- [#27218](https://github.com/unslothai/unsloth/pull/27218) Comments in CI and build files fit the per-file limit
- [#27216](https://github.com/unslothai/unsloth/pull/27216) Comments in Studio backend files fit the per-file limit
- [#27213](https://github.com/unslothai/unsloth/pull/27213) Comments in test files fit the per-file limit
- [#27215](https://github.com/unslothai/unsloth/pull/27215) Comments in frontend files fit the per-file limit
- [#26058](https://github.com/unslothai/unsloth/pull/26058) Studio refactor: share one load and save hook across Settings rows
- [#27229](https://github.com/unslothai/unsloth/pull/27229) studio: Qwen4-35B-A3B gets a 65,536 token context on 12 GB NVIDIA cards in PCs with 32 GB of RAM
- [#26054](https://github.com/unslothai/unsloth/pull/26054) Studio refactor: share one info hint across training and export settings
- [#27135](https://github.com/unslothai/unsloth/pull/27135) Studio: FLUX.3 klein edits at 1024 px work again on 12 GB cards
- [#27223](https://github.com/unslothai/unsloth/pull/27223) Studio: Qwen4 writes about 1.17x as fast on a 16 GB RTX 50 card in an older PC (PCIe 3)
- [#27228](https://github.com/unslothai/unsloth/pull/27228) Tests of the hidden states fallback use a model that ignores the request
- [#27227](https://github.com/unslothai/unsloth/pull/27227) Studio: after several compactions your rules and corrections stay, answered requests go first
- [#27184](https://github.com/unslothai/unsloth/pull/27184) Studio: Qwen-Image files with a speed LoRA inside start with the steps their name states
- [#27225](https://github.com/unslothai/unsloth/pull/27225) DPO and KTO can start from a trained gpt-oss adapter again
- [#26056](https://github.com/unslothai/unsloth/pull/26056) Studio refactor: draw Recommended and search results in the model picker with one row
- [#27183](https://github.com/unslothai/unsloth/pull/27183) Studio: LoRA files that spell layer names another way load with every layer
- [#27226](https://github.com/unslothai/unsloth/pull/27226) Studio in WSL2: every question to the card finds nvidia-smi
- [#27118](https://github.com/unslothai/unsloth/pull/27118) Tests: the Windows bitsandbytes test asks for a real card, so the skip guard check passes again
- [#27092](https://github.com/unslothai/unsloth/pull/27092) Desktop: one version comparison and one confirm dialog instead of ten copies
- [#27179](https://github.com/unslothai/unsloth/pull/27179) Studio: MiniMax-H3 GGUF video stays on a Radeon card after the first load in a PC with 32 GB of RAM
- [#25312](https://github.com/unslothai/unsloth/pull/25312) Studio GRPO: read mixed numbers in numeric rewards
- [#27222](https://github.com/unslothai/unsloth/pull/27222) NemoChonk: training steps up to 5% faster, with less GPU memory
- [#27212](https://github.com/unslothai/unsloth/pull/27212) Studio: raise Max Tool Calls Per Message is said only when that limit was reached
- [#27169](https://github.com/unslothai/unsloth/pull/27169) Studio: a FLUX.2 klein file gets the text encoder of its own size, whatever its name says
- [#27211](https://github.com/unslothai/unsloth/pull/27211) GRPO on a packed GGUF needs up to 1.8 GiB less GPU memory
- [#27198](https://github.com/unslothai/unsloth/pull/27198) Context parallel GRPO generates with vLLM
- [#27205](https://github.com/unslothai/unsloth/pull/27205) Studio: Qwen4 reads long prompts 1.3 to 1.7x as fast on a 16 GB RTX 50 card in an older PC (PCIe 3)
- [#27182](https://github.com/unslothai/unsloth/pull/27182) Studio: picture model files with a layer prefix load, unreadable formats are refused before the download
- [#27021](https://github.com/unslothai/unsloth/pull/27021) Studio: two graphics cards no longer draw slower than one when the image model fits on one of them
- [#27208](https://github.com/unslothai/unsloth/pull/27208) Studio: say that an image GGUF cannot run on this PC before it is downloaded
- [#27197](https://github.com/unslothai/unsloth/pull/27197) Text training of Qwen3.5: up to 9% faster steps and 7% less memory
- [#27206](https://github.com/unslothai/unsloth/pull/27206) Studio: a PC without a graphics card keeps two long chats instead of four short ones
- [#27161](https://github.com/unslothai/unsloth/pull/27161) Studio: a new LoRA strength runs at once on cards that stream the image model
- [#27192](https://github.com/unslothai/unsloth/pull/27192) Studio tests: the page-lock guards run in CI and know the Strix Halo upload buffer
- [#27204](https://github.com/unslothai/unsloth/pull/27204) Backend CI: list unsloth/disk_utils.py, which a Studio export test reads
- [#27071](https://github.com/unslothai/unsloth/pull/27071) Studio: setting by hand what Auto would choose no longer starts a worse launch than Auto
- [#27119](https://github.com/unslothai/unsloth/pull/27119) Pipeline parallel for Qwen3-Next, Qwen3.5 MoE text models and Muse Spark
- [#27130](https://github.com/unslothai/unsloth/pull/27130) Studio: the Images page recommends a GGUF that fits the graphics card when only Vulkan can use it
- [#26237](https://github.com/unslothai/unsloth/pull/26237) Studio: a connected model picked mid-load keeps its toggles and thinking
- [#27142](https://github.com/unslothai/unsloth/pull/27142) Studio: MiniMax-H3 LoRAs that change the modulation layers run on the INT8 model
- [#26554](https://github.com/unslothai/unsloth/pull/26554) w4a16 exports keep the scales of a base that already was INT4
- [#25774](https://github.com/unslothai/unsloth/pull/25774) Studio: better answers, citations and knowledge base tools for chat with files
- [#27138](https://github.com/unslothai/unsloth/pull/27138) Studio: LightX2V's Turbo LoRAs for MiniMax-H3 video no longer load 16 times too strong
- [#27174](https://github.com/unslothai/unsloth/pull/27174) Studio: a declined tool call keeps its arguments while the window has room
- [#26762](https://github.com/unslothai/unsloth/pull/26762) Studio RAG: read cell-linked chart and axis titles in PowerPoint uploads
- [#25311](https://github.com/unslothai/unsloth/pull/25311) Studio GRPO: read LaTeX fractions without braces
- [#27148](https://github.com/unslothai/unsloth/pull/27148) Studio: Qwen3.5-9B and 4B write JSON answers faster (9B: 12% on an RTX 4090)
- [#25217](https://github.com/unslothai/unsloth/pull/25217) Studio GRPO: apply the tiny-answer tolerance to e notation
- [#27188](https://github.com/unslothai/unsloth/pull/27188) Studio: Qwen4 UD-Q4_K_XL reads prompts about 7% faster on Windows with a 16 GB RTX 50
- [#27185](https://github.com/unslothai/unsloth/pull/27185) Tests: the segmenter tests no longer leave timers that slow down later tests
- [#27158](https://github.com/unslothai/unsloth/pull/27158) Comments in test files say the same in fewer words
- [#27157](https://github.com/unslothai/unsloth/pull/27157) Comments in Studio backend files say the same in fewer words
- [#27160](https://github.com/unslothai/unsloth/pull/27160) Comments in CI and build files say the same in fewer words
- [#27159](https://github.com/unslothai/unsloth/pull/27159) Comments in training and kernel files say the same in fewer words
- [#27156](https://github.com/unslothai/unsloth/pull/27156) Comments in frontend files say the same in fewer words
- [#26441](https://github.com/unslothai/unsloth/pull/26441) Ollama Gemma 3 and 3n templates: put the system prompt in the first user turn
- [#27131](https://github.com/unslothai/unsloth/pull/27131) Studio: four Qwen-Image-2.1 pictures in INT8 appear one by one, equal to single pictures
- [#27137](https://github.com/unslothai/unsloth/pull/27137) GGUF models with a LoRA write up to 1.8 times as fast on RTX 30, 40 and 50 cards (Gemma 4, Qwen4): faster GRPO rollouts
- [#24917](https://github.com/unslothai/unsloth/pull/24917) Studio: sd.cpp image generation respects the VRAM Budget
- [#27175](https://github.com/unslothai/unsloth/pull/27175) Studio: Qwen4 UD-Q4_K_XL on a 32 GB RTX 50 no longer writes at 0.6 times its speed in WSL2
- [#27164](https://github.com/unslothai/unsloth/pull/27164) GGUF files carry the repo's name inside, not a temporary folder name
- [#24981](https://github.com/unslothai/unsloth/pull/24981) GRPO: exclude constant weighted rewards despite float32 mean rounding
- [#27178](https://github.com/unslothai/unsloth/pull/27178) Core tests: a fifth rest shard, so that runs are not cut off by their time limit
- [#27165](https://github.com/unslothai/unsloth/pull/27165) Qwen4-35B-A3B trained on danielhanchen's 4-bit repository can export merged 16-bit weights
- [#26461](https://github.com/unslothai/unsloth/pull/26461) KTO: shuffle the training rows once on TRL below 1.20
- [#27173](https://github.com/unslothai/unsloth/pull/27173) Studio: a question in a long compacted chat goes out sooner, each earlier turn is cleaned once
- [#27155](https://github.com/unslothai/unsloth/pull/27155) load_in_fp8: mixture-of-experts models need about 30% less GPU memory, with their experts in FP8 too
- [#26966](https://github.com/unslothai/unsloth/pull/26966) Mistral format loading: ask the Hub for each tokenizer file once
- [#27163](https://github.com/unslothai/unsloth/pull/27163) Studio: a question link opened from a Temporary chat stays temporary
- [#25132](https://github.com/unslothai/unsloth/pull/25132) SyntheticDataKit: keep chunk files identical to the source text
- [#27171](https://github.com/unslothai/unsloth/pull/27171) Tests: three Studio backend tests that are red without a fault of the pull request
- [#27170](https://github.com/unslothai/unsloth/pull/27170) Studio on Windows: a Radeon with one chat slot no longer reads a long chat again after a title or a second chat
- [#26759](https://github.com/unslothai/unsloth/pull/26759) Studio: 4-bit GGUFs of FLUX.1 dev and Kontext, Qwen-Image and the FLUX.2 klein base models multiply in INT8 on NVIDIA cards
- [#27162](https://github.com/unslothai/unsloth/pull/27162) Studio: a cut sed read goes on in the file it read, not in the saved output
- [#27139](https://github.com/unslothai/unsloth/pull/27139) Studio on Windows: GGUF pictures are 1.2 to 1.4 times as fast on a Ryzen's own Radeon
- [#26980](https://github.com/unslothai/unsloth/pull/26980) torchao's 8-bit and 4-bit AdamW train with FSDP2 CPU offload
- [#27166](https://github.com/unslothai/unsloth/pull/27166) Studio: Qwen4 UD-IQ3_XXS reads prompts about 20% faster on Windows with a 16 GB RTX 50
- [#27053](https://github.com/unslothai/unsloth/pull/27053) Studio: DoRA files give the right picture on INT8 and GGUF image models
- [#27167](https://github.com/unslothai/unsloth/pull/27167) Studio: Qwen4 reads prompts about 1.4x faster on an R9700 when another program holds some of its memory
- [#27103](https://github.com/unslothai/unsloth/pull/27103) RTX Spark on Windows: training no longer fills the memory of the whole PC
- [#27047](https://github.com/unslothai/unsloth/pull/27047) Tensor parallel on gpt-oss, DeepSeek V3 and OLMoE attention
- [#26970](https://github.com/unslothai/unsloth/pull/26970) SyntheticDataKit: the vLLM server stops when Python ends, however it ends
- [#27140](https://github.com/unslothai/unsloth/pull/27140) gpt-oss GRPO: the training part of a step takes a third less time on long rows (RTX 30 and newer)
- [#27153](https://github.com/unslothai/unsloth/pull/27153) CI: new version-compat suites run without being added to a list
- [#27141](https://github.com/unslothai/unsloth/pull/27141) Studio: attached documents added at the same moment are listed newest first; picker test follows #27015
- [#27074](https://github.com/unslothai/unsloth/pull/27074) Studio: larger and longer MiniMax-H3 INT8 clips on 16 GB NVIDIA cards in a Linux PC with 32 GB of RAM
- [#26537](https://github.com/unslothai/unsloth/pull/26537) Studio: files over the size limit no longer slow linked folders and hold up chat
- [#27154](https://github.com/unslothai/unsloth/pull/27154) FP8, NVFP4 and INT8 exports of Muse Glimmer, DeepSeek-V4.1, Mixtral and other MoE models load again
- [#27016](https://github.com/unslothai/unsloth/pull/27016) Studio: menus no longer restyle the whole page in the Linux and Mac apps
- [#24299](https://github.com/unslothai/unsloth/pull/24299) Studio RAG: preserve digits after Unicode fallbacks in RTF files
- [#26796](https://github.com/unslothai/unsloth/pull/26796) Studio: an early fact is found again for later questions of a compacted chat too
- [#27145](https://github.com/unslothai/unsloth/pull/27145) Studio with Vulkan: dictation and embeddings answer sooner after a start, their translated shaders are kept
- [#27110](https://github.com/unslothai/unsloth/pull/27110) Studio: MiniMax-H3 GGUF starts with Q4_K on a Radeon PC that has room for it
- [#26770](https://github.com/unslothai/unsloth/pull/26770) Studio: an assistant's chat shows the model that answers in the composer
- [#27146](https://github.com/unslothai/unsloth/pull/27146) Studio: Qwen4 UD-Q4_K_XL on a 24 GB RTX 30 card reads prompts of 8K to 32K tokens 19 to 23% faster and leaves 98 MiB more video memory free (Linux)
- [#27056](https://github.com/unslothai/unsloth/pull/27056) DeepSeek-V4.1 on the CPU: LoRA on NVFP4, MXFP8, FP8 and MXFP4 experts now trains
- [#27072](https://github.com/unslothai/unsloth/pull/27072) Studio: Z-Image-Turbo pictures are ready sooner on a Windows PC with a Ryzen AI Max, with the same pixels
- [#23204](https://github.com/unslothai/unsloth/pull/23204) fix(studio): keep OpenCode tool error messages on import
- [#27147](https://github.com/unslothai/unsloth/pull/27147) Studio: Qwen4 UD-IQ3_XXS on a 16 GB RTX 40 card with a desktop reads prompts 9 to 19% faster and keeps 256 MiB of video memory free
- [#27070](https://github.com/unslothai/unsloth/pull/27070) Studio on a Mac: Stop during a model load no longer waits for all weights
- [#27099](https://github.com/unslothai/unsloth/pull/27099) Desktop: the AppImage no longer crashes or crawls on NVIDIA Wayland
- [#26812](https://github.com/unslothai/unsloth/pull/26812) Keep non-SiLU activations when applying LoRA to Llama MLPs
- [#27024](https://github.com/unslothai/unsloth/pull/27024) Expert parallel inside pipeline stages: ep=2,pp=2 trains Qwen3-MoE, Qwen4 and Gemma 4 (SFT and GRPO)
- [#27063](https://github.com/unslothai/unsloth/pull/27063) Studio: the blurred chat wallpaper no longer disappears in the Linux AppImage
- [#27134](https://github.com/unslothai/unsloth/pull/27134) GRPO on mixture-of-experts models: evaluation no longer drops the replayed expert choices
- [#27133](https://github.com/unslothai/unsloth/pull/27133) Tests: diffusers cases run where diffusers is installed, and the layout test uses the real layout
- [#27116](https://github.com/unslothai/unsloth/pull/27116) MCP: a load plan asks for the list of GGUF variants once instead of up to four times
- [#27127](https://github.com/unslothai/unsloth/pull/27127) Shorter comments in Studio backend and installer files that were above the comment target
- [#27055](https://github.com/unslothai/unsloth/pull/27055) Studio: LoRA files that an image model cannot load say why in plain words
- [#25473](https://github.com/unslothai/unsloth/pull/25473) Studio: the Markdown validator reads code fences inside lists and quotes
- [#26841](https://github.com/unslothai/unsloth/pull/26841) FastModel on a GGUF: small LoRA updates are no longer lost to rounding
- [#26513](https://github.com/unslothai/unsloth/pull/26513) Studio: Qwen4 on a 24 GB NVIDIA card gets 9% more context at the same speed (Linux)
- [#27007](https://github.com/unslothai/unsloth/pull/27007) Studio: MiniMax-H3 GGUF videos use the graphics card when PyTorch is CPU-only (Vulkan)
- [#24985](https://github.com/unslothai/unsloth/pull/24985) Decode LoRA cast cache: refresh after `.data` writes (PEFT hotswap_adapter)
- [#24870](https://github.com/unslothai/unsloth/pull/24870) Fix text-only loads that infer decoder keys from a stale shard index
- [#27132](https://github.com/unslothai/unsloth/pull/27132) Six tests that are red on main; models without 512-wide heads skip a kernel import
- [#27107](https://github.com/unslothai/unsloth/pull/27107) Tests: core tests no longer wait for the Hugging Face request limit
- [#27126](https://github.com/unslothai/unsloth/pull/27126) Shorter comments in test files that were above the comment target
- [#27114](https://github.com/unslothai/unsloth/pull/27114) Gemma 4 FP8 checkpoints: load_in_4bit = True gives a 4-bit model
- [#27128](https://github.com/unslothai/unsloth/pull/27128) Shorter comments in training and kernel files that were above the comment target
- [#27125](https://github.com/unslothai/unsloth/pull/27125) Studio: on Radeon cards under Windows a long chat keeps up to 1 GB less freed video memory
- [#27111](https://github.com/unslothai/unsloth/pull/27111) Studio: Qwen4 UD-Q4_K_XL keeps 256 MiB of video memory free on RTX 40 cards that also run a desktop, and reads prompts 8 to 13% faster
- [#27091](https://github.com/unslothai/unsloth/pull/27091) Studio: SDXL training goes on without torch.compile when Windows blocks Triton, instead of stopping at step 0
- [#27102](https://github.com/unslothai/unsloth/pull/27102) Studio: one request to Hugging Face instead of one per weight file before a saved quantized model is reused
- [#27080](https://github.com/unslothai/unsloth/pull/27080) Vision training: saving a checkpoint no longer keeps a copy of the processor in memory
- [#27090](https://github.com/unslothai/unsloth/pull/27090) NVFP4 kernels: repeated launches cost less CPU time (training 3 to 4% faster on a small model, decoding without CUDA graphs 8%)
- [#24971](https://github.com/unslothai/unsloth/pull/24971) FastSentenceTransformer: keep the Normalize module of EmbeddingGemma and Qwen3-Embedding
- [#27098](https://github.com/unslothai/unsloth/pull/27098) Studio: watching a training run redraws only the charts that changed
- [#27123](https://github.com/unslothai/unsloth/pull/27123) Shorter comments in frontend files that were above the comment target
- [#27124](https://github.com/unslothai/unsloth/pull/27124) Shorter comments in CI and build files that were above the comment target
- [#27096](https://github.com/unslothai/unsloth/pull/27096) Studio: two tool calls at once in a new chat no longer fail with ('owner', ...)
- [#27097](https://github.com/unslothai/unsloth/pull/27097) Tests: run two new version suites on pull requests and scope the WSL detector check
- [#27015](https://github.com/unslothai/unsloth/pull/27015) Studio: Ryzen PCs with 16 GB of RAM can make pictures
- [#26884](https://github.com/unslothai/unsloth/pull/26884) Studio: fit an oversized DiffusionGemma GGUF to a Vulkan GPU too
- [#27100](https://github.com/unslothai/unsloth/pull/27100) Studio: watching a long training run no longer downloads its whole history every few seconds
- [#26971](https://github.com/unslothai/unsloth/pull/26971) unsloth-cli.py: several GGUF types share one merge and one conversion
- [#27109](https://github.com/unslothai/unsloth/pull/27109) Studio: a new tool call no longer changes the front of a compacted chat's prompt
- [#27079](https://github.com/unslothai/unsloth/pull/27079) DPO and KTO: a second trainer on the same LoRA model no longer stops with "ref already exists"
- [#26182](https://github.com/unslothai/unsloth/pull/26182) Studio GRPO: keep choice labels when the context mentions every option
- [#27108](https://github.com/unslothai/unsloth/pull/27108) Tests: Temporary chat queue and resumed 8-bit optimizer tests follow the current code
- [#24112](https://github.com/unslothai/unsloth/pull/24112) Studio: keep visible text input values in indexed HTML
- [#26879](https://github.com/unslothai/unsloth/pull/26879) Studio: fix Edit and Reference with Qwen-Image-2.1 on RTX 20 cards when RAM is short
- [#27028](https://github.com/unslothai/unsloth/pull/27028) Studio: a new installation starts its first model download sooner and imports diffusers beside it
- [#27089](https://github.com/unslothai/unsloth/pull/27089) Studio: Qwen4 writes about 12% faster on an R9700 under Linux
- [#27039](https://github.com/unslothai/unsloth/pull/27039) Studio: the list of downloaded models looks each file up once instead of up to 27 times
- [#24366](https://github.com/unslothai/unsloth/pull/24366) Studio GRPO: read LaTeX digit-group commas in numeric rewards
- [#26465](https://github.com/unslothai/unsloth/pull/26465) Clef training: every question of a step weighs the same with gradient accumulation
- [#27101](https://github.com/unslothai/unsloth/pull/27101) Tests: the queued attachment checks have their chat settings stand-in again
- [#25528](https://github.com/unslothai/unsloth/pull/25528) Studio: the Claude Desktop profile forces third-party mode
- [#24814](https://github.com/unslothai/unsloth/pull/24814) Studio: keep typed page text when OCR only contains it as a substring
- [#26506](https://github.com/unslothai/unsloth/pull/26506) Studio GRPO: read exponents on leading-dot decimals
- [#27065](https://github.com/unslothai/unsloth/pull/27065) Studio: pictures in PDFs show in the Linux AppImage
- [#27087](https://github.com/unslothai/unsloth/pull/27087) Studio: NemoChonk writes 4 to 5% faster on a 32 GB NVIDIA card under Linux
- [#27094](https://github.com/unslothai/unsloth/pull/27094) Studio: update notices no longer lie over the Send button of the chat input
- [#27088](https://github.com/unslothai/unsloth/pull/27088) Studio: a double click on Clear in Settings no longer empties a second cache, and Free is right at once
- [#27057](https://github.com/unslothai/unsloth/pull/27057) gpt-oss trains up to 16% faster in 4 bit: Unsloth now measures right how many layers fit in free memory
- [#27082](https://github.com/unslothai/unsloth/pull/27082) GRPO on 12 GB cards: 11% shorter steps with Qwen4-35B-A3B
- [#27084](https://github.com/unslothai/unsloth/pull/27084) Tests: the diffusion backend job is green again without diffusers and on CPUs with AMX
- [#27060](https://github.com/unslothai/unsloth/pull/27060) GRPO and RLOO with vLLM: a LoRA that you load again is now used for the answers
- [#27058](https://github.com/unslothai/unsloth/pull/27058) Studio: Qwen3.6-35B keeps enough video memory free on 10, 11, 12 and 16 GB NVIDIA cards
- [#27086](https://github.com/unslothai/unsloth/pull/27086) Studio: Qwen4 on RTX 30 cards keeps its old writing kernels until a slowdown of long prompts is explained
- [#27036](https://github.com/unslothai/unsloth/pull/27036) get_peft_model no longer searches everything you imported for garbage several times
- [#27048](https://github.com/unslothai/unsloth/pull/27048) Studio: Cancel during a model load also stops while the model is converted to INT8 or FP8
- [#27069](https://github.com/unslothai/unsloth/pull/27069) Tests: the AMD bitsandbytes floor is read from install.sh
- [#26954](https://github.com/unslothai/unsloth/pull/26954) Pipeline parallel trains and saves fully finetuned models
- [#27068](https://github.com/unslothai/unsloth/pull/27068) Library: a file that finishes saving while its folder is moved no longer stays behind
- [#27041](https://github.com/unslothai/unsloth/pull/27041) Studio: when memory runs out, a tool ends before Studio and the model server
- [#27050](https://github.com/unslothai/unsloth/pull/27050) GPT-OSS: save_method = "mxfp4" writes the 4-bit format of GPT-OSS again
- [#27062](https://github.com/unslothai/unsloth/pull/27062) Studio: faster NPU starts and loads, and quicker port, recipe and cache checks
- [#27011](https://github.com/unslothai/unsloth/pull/27011) Studio on a Ryzen AI Max: after a 16-bit image model, the next start skips the checks it does not need
- [#23335](https://github.com/unslothai/unsloth/pull/23335) Engines: refuse incompatible quantized checkpoints before unloading
- [#27064](https://github.com/unslothai/unsloth/pull/27064) load_in_fp8: the first load of OLMoE, Qwen3 MoE and Qwen4 works on cards that just fit the 16-bit model
- [#26999](https://github.com/unslothai/unsloth/pull/26999) Studio: two cards share a denoiser step only when that is faster
- [#26545](https://github.com/unslothai/unsloth/pull/26545) Studio: a new LoRA strength on an LTX or Wan video GGUF no longer loads the model again
- [#27038](https://github.com/unslothai/unsloth/pull/27038) Windows no longer needs bitsandbytes: 4-bit, 8-bit and 8-bit optimizers run on Unsloth's own code
- [#27043](https://github.com/unslothai/unsloth/pull/27043) Muse Glimmer trains up to 34% faster per step
- [#27034](https://github.com/unslothai/unsloth/pull/27034) DPO and KTO: resuming from a checkpoint that was loaded as the model keeps the original reference
- [#26828](https://github.com/unslothai/unsloth/pull/26828) Studio: keep Memory off for an unsent chat
- [#27032](https://github.com/unslothai/unsloth/pull/27032) Memory no longer jumps in the middle of training after an evaluation (GRPO, RLOO) or after generating samples
- [#26814](https://github.com/unslothai/unsloth/pull/26814) [Studio] Fix GRPO dropping answers when Parquet fills missing fields with null
- [#27051](https://github.com/unslothai/unsloth/pull/27051) Studio: Qwen4 reads long prompts 12 to 23% faster on RTX 40 cards and writes a little faster on RTX 30 and RTX 40
- [#27003](https://github.com/unslothai/unsloth/pull/27003) Studio: a plain picture after an edit no longer fails with Qwen-Image-2.1 on smaller cards
- [#27040](https://github.com/unslothai/unsloth/pull/27040) Studio on RTX Spark (Windows): count the 64 GB of GPU memory as GPU memory, not as RAM
- [#27049](https://github.com/unslothai/unsloth/pull/27049) Tests: scripted clocks only answer the test's own thread, and the light LoRA rounding test averages many draws
- [#27059](https://github.com/unslothai/unsloth/pull/27059) Studio: Gemma-4-26B and Inkling 2 write faster after a long prompt on Radeon
- [#26943](https://github.com/unslothai/unsloth/pull/26943) Studio: loop guard sampling for the smallest quants of Qwen3.5, 3.6 and 3.8 too
- [#27061](https://github.com/unslothai/unsloth/pull/27061) Tests: the Studio type check passes on main again
- [#26927](https://github.com/unslothai/unsloth/pull/26927) Studio: a 12 GB card keeps part of the text encoder on the card (FLUX.2 klein 4B, Z-Image-Turbo)
- [#27004](https://github.com/unslothai/unsloth/pull/27004) Studio: outline sliders, the colour picker and project renames no longer lag
- [#24618](https://github.com/unslothai/unsloth/pull/24618) Studio RAG: resolve PowerPoint speaker notes by relationship type
- [#25900](https://github.com/unslothai/unsloth/pull/25900) fix(studio): preserve structured ShareGPT content parts
- [#24593](https://github.com/unslothai/unsloth/pull/24593) Studio: validate nested NumPy values as JSON
- [#26852](https://github.com/unslothai/unsloth/pull/26852) Studio: Deep research reads the file chat just made
- [#27030](https://github.com/unslothai/unsloth/pull/27030) Studio: check a managed account's share paths before touching them
- [#26983](https://github.com/unslothai/unsloth/pull/26983) Studio: MiniMax-H3 GGUF video runs on Radeon cards in a PC with 32 GB of RAM
- [#26810](https://github.com/unslothai/unsloth/pull/26810) Studio: keep the question when Temporary chat is turned on, and don't store it
- [#26939](https://github.com/unslothai/unsloth/pull/26939) Studio: MiniMax-H3 videos are ready at least 15 s sooner on Ryzen AI Max, on Linux and Windows
- [#26986](https://github.com/unslothai/unsloth/pull/26986) LoRA on FP8 and INT4 models: small updates are no longer lost to rounding
- [#26985](https://github.com/unslothai/unsloth/pull/26985) Radeon: gpt-oss and other GGUF models write answers faster, the output layer up to 60 times
- [#26898](https://github.com/unslothai/unsloth/pull/26898) Studio: screen the commands git options run in Terminal
- [#25225](https://github.com/unslothai/unsloth/pull/25225) Studio GRPO: keep the minus before a currency symbol on fractions
- [#27037](https://github.com/unslothai/unsloth/pull/27037) Tests: the connector sign-in step no longer races with the page's last picked apps
- [#27002](https://github.com/unslothai/unsloth/pull/27002) Studio: shorter code for keeping earlier thinking, same prompts
- [#27026](https://github.com/unslothai/unsloth/pull/27026) 8-bit Lion no longer moves weights whose gradient is exactly -0.0
- [#27014](https://github.com/unslothai/unsloth/pull/27014) Saving a fine-tuned GGUF as merged_16bit needs half the disk space
- [#27017](https://github.com/unslothai/unsloth/pull/27017) Tests follow today's Studio changes, and full deps runs every updater step
- [#27031](https://github.com/unslothai/unsloth/pull/27031) Studio: keep the owner's Terminal command off the process list when other accounts exist
- [#26885](https://github.com/unslothai/unsloth/pull/26885) Studio: shorten the code that finds named lines of an attached file
- [#27027](https://github.com/unslothai/unsloth/pull/27027) Recipe Studio: keep credentials out of copied recipes
- [#27029](https://github.com/unslothai/unsloth/pull/27029) Studio NPU: use the runtime's port only when our own process listens on it
- [#27018](https://github.com/unslothai/unsloth/pull/27018) Tests: every chat template of our models has to keep the text of a training row
- [#26684](https://github.com/unslothai/unsloth/pull/26684) Studio: say when the macOS firewall blocks LAN access, and how to allow it
- [#26897](https://github.com/unslothai/unsloth/pull/26897) Studio: thin toasts on a phone, with the full text on a tap
- [#24374](https://github.com/unslothai/unsloth/pull/24374) Studio: read spreadsheet numbers to the 15 digits Excel shows
- [#26666](https://github.com/unslothai/unsloth/pull/26666) Fix drag reordering for quant-pinned Hub favorites
- [#26917](https://github.com/unslothai/unsloth/pull/26917) Studio: resume an interrupted reply that used tools
- [#17393](https://github.com/unslothai/unsloth/pull/17393) ROCm installs: pin the flash-attn archive by sha256 and take bitsandbytes from PyPI
- [#27025](https://github.com/unslothai/unsloth/pull/27025) unsloth start: keep API keys out of the process list and away from unverified servers
- [#27006](https://github.com/unslothai/unsloth/pull/27006) Studio: Qwen4 UD-Q4_K_XL is faster on NVIDIA cards with about 10 to 11 GB free (Linux)
- [#27022](https://github.com/unslothai/unsloth/pull/27022) Tests: six checks follow the Studio changes that met on main today
- [#27010](https://github.com/unslothai/unsloth/pull/27010) load_in_fp8: old converted copies no longer pile up on the disk
- [#27023](https://github.com/unslothai/unsloth/pull/27023) Studio: a temporary chat left right after sending takes its tool outputs with it too
- [#26933](https://github.com/unslothai/unsloth/pull/26933) Muse and Inkling: training single token rows no longer breaks the model's input
- [#26959](https://github.com/unslothai/unsloth/pull/26959) gpt-oss and DeepSeek-V4.1: every pass adds up a norm in the same block size
- [#26692](https://github.com/unslothai/unsloth/pull/26692) Studio: trust folders of up to 100,000 files, and say which file stops a folder
- [#26899](https://github.com/unslothai/unsloth/pull/26899) Studio: run speech-to-text models too big for the GPU, and open them on Transcribe
- [#26990](https://github.com/unslothai/unsloth/pull/26990) 4-bit GRPO with vLLM: the kernel for shorter steps on a T4 and RTX 50
- [#26829](https://github.com/unslothai/unsloth/pull/26829) Shorter comments in CI workflows, Python scripts and Docker files
- [#26989](https://github.com/unslothai/unsloth/pull/26989) Two and more GPUs: load_in_fp8 with pipeline parallel, int8 with expert parallel, packed GGUF with tp + ep
- [#27000](https://github.com/unslothai/unsloth/pull/27000) Tests: reworded comments no longer break the gfx1033 install check
- [#26974](https://github.com/unslothai/unsloth/pull/26974) Studio: a temporary chat no longer leaves its long tool outputs on disk
- [#26957](https://github.com/unslothai/unsloth/pull/26957) GRPO: about 50 ms less per step, by asking the model fewer questions
- [#27012](https://github.com/unslothai/unsloth/pull/27012) Studio on Windows: a large model that aborts on a smaller PC with shared graphics memory gets a smaller plan at once
- [#26956](https://github.com/unslothai/unsloth/pull/26956) Studio: guided Qwen-Image-2.1 edits at 2048 px fit on one 16 GB card
- [#27009](https://github.com/unslothai/unsloth/pull/27009) Studio: Qwen4 UD-IQ3_XXS keeps at least 256 MiB of video memory free on 16 GB NVIDIA cards
- [#26982](https://github.com/unslothai/unsloth/pull/26982) GRPO: the reasoning setting of each dataset row now reaches the rollouts
- [#27013](https://github.com/unslothai/unsloth/pull/27013) Export to FP8 and NVFP4 without loading the largest tables into memory
- [#26926](https://github.com/unslothai/unsloth/pull/26926) NemoChonk: training no longer builds the logits of every token
- [#26945](https://github.com/unslothai/unsloth/pull/26945) Studio: 16-bit image models run 1.24x to 1.27x faster on RTX 40 cards
- [#26919](https://github.com/unslothai/unsloth/pull/26919) Desktop: Auto GPU rendering uses the GPU on AMD Wayland
- [#26906](https://github.com/unslothai/unsloth/pull/26906) Vision models exported to GGUF open in LM Studio with image support
- [#26804](https://github.com/unslothai/unsloth/pull/26804) Studio on Mac: a second model counts a loaded model that has been idle for 3 minutes
- [#26941](https://github.com/unslothai/unsloth/pull/26941) Studio: cards with 8 to 16 GB read the prompt of FLUX.2 klein 4B and Z-Image as exactly as larger ones
- [#27005](https://github.com/unslothai/unsloth/pull/27005) DeepSeek R1 models: assistant-only training also reads a separate reasoning field
- [#26997](https://github.com/unslothai/unsloth/pull/26997) Recipe Studio: ask before an imported recipe runs its command
- [#26987](https://github.com/unslothai/unsloth/pull/26987) Qwen4 GGUF: exporting a trained LoRA no longer writes a full 16-bit copy of the model first
- [#26792](https://github.com/unslothai/unsloth/pull/26792) Studio: Deep research sees the photo attached to the question
- [#26975](https://github.com/unslothai/unsloth/pull/26975) FP8 and 8-bit LoRA: training no longer stops with out of memory before the first step on a nearly full card
- [#25386](https://github.com/unslothai/unsloth/pull/25386) Bump es-toolkit to 1.54.0 and postcss-selector-parser to 7.2.1 in Studio's frontend and the Docker JupyterLab extension
- [#26993](https://github.com/unslothai/unsloth/pull/26993) Studio: refuse network share paths named in a downloaded model's index files
- [#22561](https://github.com/unslothai/unsloth/pull/22561) Studio: media auto-switch serves models their own page downloaded
- [#26994](https://github.com/unslothai/unsloth/pull/26994) Refuse a private save_pretrained push into an existing public repo
- [#26773](https://github.com/unslothai/unsloth/pull/26773) Studio: show edits in nested folders in the Changes panel
- [#26868](https://github.com/unslothai/unsloth/pull/26868) Studio: Rewind also takes back the file changes of an edited question
- [#26772](https://github.com/unslothai/unsloth/pull/26772) Studio: show all files chat creates in nested folders
- [#27001](https://github.com/unslothai/unsloth/pull/27001) Tests: the chat view switch tests run again
- [#26010](https://github.com/unslothai/unsloth/pull/26010) Studio: Qwen4 keeps more video memory free on 11 GB NVIDIA cards and reads long prompts faster
- [#26960](https://github.com/unslothai/unsloth/pull/26960) FastLanguageModel: load_in_fp8 works with offload_layers, and FP8 conversion fits on small cards
- [#26961](https://github.com/unslothai/unsloth/pull/26961) Studio Audio: hour-long recordings play at once, draw their bars without 2.6 GB of browser memory, and the transcript follows smoothly
- [#26865](https://github.com/unslothai/unsloth/pull/26865) Studio: Cancel during a model load stops between two layers
- [#26978](https://github.com/unslothai/unsloth/pull/26978) Small flash-attn for Windows ARM64, and kernel wheels that run on later NVIDIA Arm chips
- [#26972](https://github.com/unslothai/unsloth/pull/26972) Studio: an update removes the Unsloth and PyTorch versions it replaced from Studio's own download cache
- [#26721](https://github.com/unslothai/unsloth/pull/26721) Studio: make the Word, PDF or Excel file people ask chat for
- [#26741](https://github.com/unslothai/unsloth/pull/26741) Studio: send a queued photo or document after leaving the chat
- [#26992](https://github.com/unslothai/unsloth/pull/26992) Studio: refuse network share paths from tool calls before touching them
- [#25842](https://github.com/unslothai/unsloth/pull/25842) Bump the npm-oxc-validator group in /studio/backend/core/data_recipe/oxc-validator with 3 updates
- [#22518](https://github.com/unslothai/unsloth/pull/22518) Studio on Windows without PyTorch: an AMD GPU shows its memory use, load and temperature
- [#26924](https://github.com/unslothai/unsloth/pull/26924) T4, V100 and RTX 20: packed rows need less memory, and Qwen3 4B QLoRA trains 6% faster
- [#26991](https://github.com/unslothai/unsloth/pull/26991) Studio: keep saved memory away from inference only API keys
- [#26995](https://github.com/unslothai/unsloth/pull/26995) Keep the calibration samples of a compressed export in a private folder
- [#26998](https://github.com/unslothai/unsloth/pull/26998) Studio: a managed account's project Git stays off when it cannot be confined
- [#26675](https://github.com/unslothai/unsloth/pull/26675) Studio: show formulas in Deep research reports as chat replies do
- [#26667](https://github.com/unslothai/unsloth/pull/26667) Studio: keep chat's cache and package files out of the project's commits
- [#26951](https://github.com/unslothai/unsloth/pull/26951) Studio: end a reply that keeps repeating the same text
- [#26672](https://github.com/unslothai/unsloth/pull/26672) Studio: keep prices next to their names when a PDF menu is read
- [#26738](https://github.com/unslothai/unsloth/pull/26738) Studio: each side of a Compare in a project shows the files it wrote
- [#26811](https://github.com/unslothai/unsloth/pull/26811) Studio: warn Docker users when downloaded models are not on a volume
- [#26940](https://github.com/unslothai/unsloth/pull/26940) Studio: a model's size list no longer waits for the other cached models or for slow details
- [#26839](https://github.com/unslothai/unsloth/pull/26839) Studio: Side chat reads the whole attached file
- [#26988](https://github.com/unslothai/unsloth/pull/26988) Studio on Windows: one large model starts on a Strix Halo PC that shares its RAM
- [#26908](https://github.com/unslothai/unsloth/pull/26908) Studio: questions about large spreadsheets and CSV files are answered sooner
- [#26808](https://github.com/unslothai/unsloth/pull/26808) Studio: scrolling on a phone no longer changes sliders
- [#26799](https://github.com/unslothai/unsloth/pull/26799) Studio: let assistants read web pages with local models too
- [#26674](https://github.com/unslothai/unsloth/pull/26674) Studio: keep the line breaks of sums, letters and poems in replies
- [#26669](https://github.com/unslothai/unsloth/pull/26669) Studio: keep a temporary chat temporary, and savable, when it is opened again
- [#26922](https://github.com/unslothai/unsloth/pull/26922) Text-only training of vision models no longer keeps the vision weights on the GPU
- [#26869](https://github.com/unslothai/unsloth/pull/26869) Studio: keep the question when a Deep research plan is stopped
- [#26806](https://github.com/unslothai/unsloth/pull/26806) Studio: new Library notes open ready to write
- [#26953](https://github.com/unslothai/unsloth/pull/26953) GRPO keeps packing known models when its check for mixed rows cannot run
- [#26774](https://github.com/unslothai/unsloth/pull/26774) Studio: don't overwrite newer custom instructions
- [#26981](https://github.com/unslothai/unsloth/pull/26981) Radeon RX 9000 and AI PRO R9700: FastModel writes answers 2 to 8 times faster, a GRPO step on Gemma 4 26B takes half the time
- [#26705](https://github.com/unslothai/unsloth/pull/26705) Stop keeping the Docker container's passwords in background processes
- [#26809](https://github.com/unslothai/unsloth/pull/26809) Studio: offer the changed file after a chat moved into a project
- [#26967](https://github.com/unslothai/unsloth/pull/26967) FastModel on NVFP4 and MXFP4: small LoRA updates are no longer lost to rounding
- [#26878](https://github.com/unslothai/unsloth/pull/26878) Studio: move audio.cpp to the GPU once an AMD host gets Vulkan, and say why it is on the CPU
- [#26925](https://github.com/unslothai/unsloth/pull/26925) Pipeline parallel: 4 to 25% less time per step by cutting batches into fewer pieces
- [#26676](https://github.com/unslothai/unsloth/pull/26676) Studio: keep Arabic, Hebrew and Persian chats in reading order when they are exported
- [#26671](https://github.com/unslothai/unsloth/pull/26671) Studio: Side chat no longer drops the photos and screenshots of the chat it belongs to
- [#26867](https://github.com/unslothai/unsloth/pull/26867) Studio: Qwen4 keeps at least 256 MiB of video memory free on more 10, 12 and 16 GB NVIDIA cards
- [#26979](https://github.com/unslothai/unsloth/pull/26979) Studio on Windows: pictures, embeddings and tools keep the fast cores without a window
- [#26976](https://github.com/unslothai/unsloth/pull/26976) Studio on Windows: the memory in use on an AMD GPU is read without PowerShell
- [#26965](https://github.com/unslothai/unsloth/pull/26965) Studio: a GGUF of Mistral 7B v0.3 keeps your system message after a tool call
- [#26984](https://github.com/unslothai/unsloth/pull/26984) Windows: with Smart App Control on, the web packages run as plain Python
- [#26673](https://github.com/unslothai/unsloth/pull/26673) Studio: keep the column names of sortable tables in web search
- [#26670](https://github.com/unslothai/unsloth/pull/26670) Studio: keep a page typed into when the window gets narrower
- [#26830](https://github.com/unslothai/unsloth/pull/26830) Studio: Deep research reads whole earlier answers, not just their start
- [#26831](https://github.com/unslothai/unsloth/pull/26831) Studio: Deep research reports use whole pages, not just their start
- [#26911](https://github.com/unslothai/unsloth/pull/26911) Studio: dropdowns no longer restyle the whole page in the Linux and Mac apps
- [#26668](https://github.com/unslothai/unsloth/pull/26668) Studio: export chats as PDF when the title or a heading has ü or ğ
- [#26958](https://github.com/unslothai/unsloth/pull/26958) Studio: training on a JSONL file with dates or uneven rows starts without reading every row again
- [#26977](https://github.com/unslothai/unsloth/pull/26977) Put short security reasons and file references back in comments
- [#26866](https://github.com/unslothai/unsloth/pull/26866) Studio: Muse Glimmer reads long prompts faster on NVIDIA cards (Linux)
- [#26973](https://github.com/unslothai/unsloth/pull/26973) float32 models: generating several answers at once is as exact as in PyTorch
- [#26950](https://github.com/unslothai/unsloth/pull/26950) Studio on Linux and Mac: SciPy, scikit-learn, Numba and librosa are installed only when needed (343 MB less on Linux)
- [#26894](https://github.com/unslothai/unsloth/pull/26894) Context and tensor parallel together for DPO, GRPO, packed rows and full finetuning
- [#26244](https://github.com/unslothai/unsloth/pull/26244) fix(studio): persist MCP toggles and app picks for new chats

#### 🐛 New Issues
- [#26801](https://github.com/unslothai/unsloth/issues/26801) [Bug] Remove/Reduce Intrusive Unsloth Popups Info Cards on Mobile `feature request` `bug` 💬3
- [#26955](https://github.com/unslothai/unsloth/issues/26955) Studio: show prompt re-processing progress after a cache eviction so users don't cancel healthy turns 💬1
- [#27193](https://github.com/unslothai/unsloth/issues/27193) [Studio Bug] Intermittent "Error communicating with custom/vllm" during multi-turn agentic tool calling. 💬3
- [#27194](https://github.com/unslothai/unsloth/issues/27194) [Bug] Tool calling incorrectly selects JSON Schema branch with nested anyOf and additionalProperties `feature request` `bug` 💬2
- [#27054](https://github.com/unslothai/unsloth/issues/27054) Browser Use proxy shell breaks relative-link navigation 💬2
- [#27081](https://github.com/unslothai/unsloth/issues/27081) [Bug] Unsloth crashes windows (System freezes) during Qlora training `feature request` `bug` 💬2
- [#27120](https://github.com/unslothai/unsloth/issues/27120) Chat UI reasoning effort setting is ignored for local GGUF models (llama-server launch defaults to `high`) 💬1
- [#27073](https://github.com/unslothai/unsloth/issues/27073) [Feature] Browser panel (web UI) returns Google's fallback page as content for share.google links. 💬1
- [#26794](https://github.com/unslothai/unsloth/issues/26794) [Bug] Flash Speculative Decoding method not loading when selected `feature request` `bug` 💬1
- [#27257](https://github.com/unslothai/unsloth/issues/27257) [Bug] Add the optional universal token usage limiter (high priority) `feature request` `bug`
- [#27190](https://github.com/unslothai/unsloth/issues/27190) [Bug] offload_layers = "auto" overfills a 16 GB card with the Muse Glimmer 30B GGUF, steps are 6 to 12x slower
- [#27113](https://github.com/unslothai/unsloth/issues/27113) [Studio Bug] Cannot resume Qwen4 training from checkpoint-4 due to model provenance attestation `feature request` `bug`
- [#27117](https://github.com/unslothai/unsloth/issues/27117) [Bug] Max-H3-Image GGUF offers no viable engine on Linux/aarch64+CUDA (DGX Spark) `feature request` `bug`
- [#27136](https://github.com/unslothai/unsloth/issues/27136) [Bug] AMD Windows: image generation segfaults Studio server on RX 7600M XT (gfx1102/RDNA 3.5) - no ROCm kernels for this ISA, HSA_OVERRIDE_GFX_VERSION inert on Windows
- [#27151](https://github.com/unslothai/unsloth/issues/27151) [Bug] Personal memory updates invalidate the entire KV cache of unrelated active conversations
- [#27150](https://github.com/unslothai/unsloth/issues/27150) Browser panel tab gets stuck after a failed load: WebView2 "already exists" error, Retry never recovers
- [#27149](https://github.com/unslothai/unsloth/issues/27149) [Bug] Chat image generation sends empty image inputs and fails validation; Images UI works `feature request` `bug`
- [#26964](https://github.com/unslothai/unsloth/issues/26964) [Bug] Fused residual RMSNorm returns all zeros for large finite BF16 and FP32 inputs `feature request` `bug`
- [#27067](https://github.com/unslothai/unsloth/issues/27067) [Bug] fast_qk_norm_rope returns an all-zero BF16 query with identity rotation `feature request` `bug`
- [#27042](https://github.com/unslothai/unsloth/issues/27042) [Bug] API triggered load or switch of Qwen4 35B A3B GGUF on Strata engine fails with HTTP 400 "not a model size Strata knows" `feature request` `bug`
- [#27066](https://github.com/unslothai/unsloth/issues/27066) [Bug] fast_layernorm returns all zeros for large finite FP32 rows `feature request` `bug`
- [#26918](https://github.com/unslothai/unsloth/issues/26918) Update unsloth-bin
- [#26859](https://github.com/unslothai/unsloth/issues/26859) [Bug] Glimmer 1.5 30B GGUF NVFP4 enter endless loop thinking `feature request` `bug`

#### 🔒 Closed Issues
- [#26547](https://github.com/unslothai/unsloth/issues/26547) [Bug] llama-server aborts in llama_draft_head_is_metal() with Qwen3.8 MTP + --split-mode tensor (b13683-mix-ca6b126)
- [#24425](https://github.com/unslothai/unsloth/issues/24425) [Bug] UX Enhancement: treat "interrupted" durable runs as continuable rather than fatal errors
- [#26450](https://github.com/unslothai/unsloth/issues/26450) Should the gpt-oss notebook's explicit markers also train tool calls?
- [#16045](https://github.com/unslothai/unsloth/issues/16045) [Feature] Relegate Holiday Aesthetics to Permanent Option
- [#25136](https://github.com/unslothai/unsloth/issues/25136) [Bug] Auto memory planning keeps GPU-sized context after CPU-only fallback

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,275 · **Open issues:** 458 · **Last push:** 1h ago

On December 27, 2026, there were no new releases for AIBrix. However, significant progress was made with the merging of several pull requests, including the introduction of per-role services for StormService annotations (#3874) and an update to the security reporting process (#4028). Key bug fixes were also addressed, such as rectifying key gateway response buffers to be per request rather than by request ID (#4009) and properly counting requests that were cut off at the drain deadline as shutdown failures (#4020). On the issue tracker, a notable new problem was raised regarding the console leaving created pods running after a SIGTERM during RunPod provisioning (#4026), indicating a potential area for further investigation.

#### ✅ Merged PRs
- [#3874](https://github.com/vllm-project/aibrix/pull/3874) [Feat] Generate per-role Services for StormService annotations
- [#4028](https://github.com/vllm-project/aibrix/pull/4028) [Docs] Update security reporting process
- [#4009](https://github.com/vllm-project/aibrix/pull/4009) [Bug] Key gateway response buffers per request, not by request ID
- [#4020](https://github.com/vllm-project/aibrix/pull/4020) [Bug][Gateway] Count requests cut off at the drain deadline as shutdown failures

#### 🐛 New Issues
- [#4030](https://github.com/vllm-project/aibrix/issues/4030) [Docs] Refactor AIBrix documentation website `kind/feature` `area/website` 💬5
- [#4026](https://github.com/vllm-project/aibrix/issues/4026) [Bug][Batch] Console: SIGTERM during RunPod provisioning leaves the created pods running, and a restart after a job list leaves a finished job's pod running `kind/bug` `area/website` `area/batch` 💬3
- [#4025](https://github.com/vllm-project/aibrix/issues/4025) [Bug] vLLM counters are not read when `/metrics` is OpenMetrics text (vLLM Rust frontend) `kind/bug` `area/gateway` `priority/important-soon` `triage/accepted` 💬1
- [#4024](https://github.com/vllm-project/aibrix/issues/4024) [Bug][Gateway] Requests with "Stream" instead of "stream" are never charged to the user's TPM limit `kind/bug` `area/gateway` `priority/important-soon` `triage/accepted` 💬1

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,951 · **Open issues:** 937 · **Last push:** <1h ago

On December 27, 2026, there were no new releases for Semantic Router. However, several significant updates were merged, including a feature to share state prefix tokenization across decision and span planning (#9903) and improvements to cache management, such as counting provider cache writes without a tier (#10002). Notable bug fixes included addressing issues with stale cached summaries after usage reconciliation (#10164) and ensuring URL citations are retained when rebuilding streamed answers (#10115). Among new issues, the request to count keep_warm's reads as part of the session's prompt cache (#10124) gained attention, indicating ongoing optimizations for session management.

#### ✅ Merged PRs
- [#9903](https://github.com/vllm-project/semantic-router/pull/9903) [Feature] Model runtime: share state prefix tokenization across decision and span planning
- [#10164](https://github.com/vllm-project/semantic-router/pull/10164) [Bug] Refresh cached sr-bench run summaries after usage reconciliation
- [#10002](https://github.com/vllm-project/semantic-router/pull/10002) [Feature] Count provider cache writes without a tier, and chart the writes
- [#10148](https://github.com/vllm-project/semantic-router/pull/10148) [Bug] Send Chat backends no Responses item ids
- [#10143](https://github.com/vllm-project/semantic-router/pull/10143) [CI/Build] Defer Go setup in Dequeue Report until a stale-base check is needed
- [#10128](https://github.com/vllm-project/semantic-router/pull/10128) [Test] Make parallel hybrid RAG race test deterministic
- [#9947](https://github.com/vllm-project/semantic-router/pull/9947) [Test] Fix two flaky tests and run the agent replay tests in CI
- [#10115](https://github.com/vllm-project/semantic-router/pull/10115) [Bug] Keep URL citations when rebuilding a streamed answer
- [#10049](https://github.com/vllm-project/semantic-router/pull/10049) [Bug] Ignore empty reasoning in a streamed Chat answer
- [#10116](https://github.com/vllm-project/semantic-router/pull/10116) [Bug] Ask the shared store again when it fails to keep a session memo
- [#10062](https://github.com/vllm-project/semantic-router/pull/10062) [Bug] Keep the authored provider model order in Kubernetes reconciliation

#### 🐛 New Issues
- [#10124](https://github.com/vllm-project/semantic-router/issues/10124) [Feature] Count keep_warm's reads as use of the session's prompt cache `enhancement` `accepted` `in-progress` `wg/agentic-context` 💬3
- [#10123](https://github.com/vllm-project/semantic-router/issues/10123) [Feature] Compile only the recipes that a config update changes (Phase 1 of #8077) `enhancement` `accepted` `in-progress` `wg/mom-routing` 💬3
- [#10133](https://github.com/vllm-project/semantic-router/issues/10133) [Bug] Dashboard keeps stale sr-bench run costs after usage reconciliation `bug` `accepted` `wg/developer-experience-ecosystem` 💬2
- [#10158](https://github.com/vllm-project/semantic-router/issues/10158) [Bug] Preserve multimodal audio decoding when upgrading datasets `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#10181](https://github.com/vllm-project/semantic-router/issues/10181) [Test] Run all fixture Dashboard Playwright specs in CI `accepted` `wg/evaluation-quality` 💬2
- [#10157](https://github.com/vllm-project/semantic-router/issues/10157) [Bug] Upgrade Transformers across classifier training and model evaluation environments `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#10180](https://github.com/vllm-project/semantic-router/issues/10180) [Bug] Topology recipe switch briefly bounces back to previous `?scope=` recipe during Router transition `accepted` `wg/developer-experience-ecosystem` 💬2
- [#10202](https://github.com/vllm-project/semantic-router/issues/10202) [Bug] Vector store search silently ignores JSON arrays in file_id filters `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#10200](https://github.com/vllm-project/semantic-router/issues/10200) [Bug] Router Memory drops relevant memories when RRF scores are compared with cosine thresholds `bug` `accepted` `in-progress` `wg/agentic-context` 💬2
- [#10201](https://github.com/vllm-project/semantic-router/issues/10201) [Bug] Helm switches the decision model without carrying over its new deployment `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬2
- [#10198](https://github.com/vllm-project/semantic-router/issues/10198) [Bug] A truncated 503 counts twice toward standalone upstream ejection `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#10197](https://github.com/vllm-project/semantic-router/issues/10197) [Bug] multi_factor rejects a model priced exactly at a decimal cost ceiling `bug` `accepted` `in-progress` `wg/mom-routing` 💬2
- [#10156](https://github.com/vllm-project/semantic-router/issues/10156) [Bug] Update datasets and fsspec across training and evaluation environments `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#10189](https://github.com/vllm-project/semantic-router/issues/10189) [Bug] Report waiting jobs consistently in the model runtime queue depth metric `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#10193](https://github.com/vllm-project/semantic-router/issues/10193) [Bug] Keep internal replica names out of deployment inventory after configuration reloads `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#10194](https://github.com/vllm-project/semantic-router/issues/10194) [Bug] Exclude completed forwards from the runtime queue deadline drop metric `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#10190](https://github.com/vllm-project/semantic-router/issues/10190) [Bug] Keep replica readiness metrics accurate across runtime configuration reloads `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#10134](https://github.com/vllm-project/semantic-router/issues/10134) [Bug] Recipe learning counts a failed shadow request against the model that answered `bug` `accepted` `in-progress` `wg/mom-routing` 💬2
- [#10132](https://github.com/vllm-project/semantic-router/issues/10132) [Bug] Dashboard shows the subject cost as the run total when evaluation costs are unknown `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬2
- [#10131](https://github.com/vllm-project/semantic-router/issues/10131) [Bug] Replay PostgreSQL inventory checks depend on the test filename `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#10226](https://github.com/vllm-project/semantic-router/issues/10226) [Bug] Responses requests with instructions fail on Mistral: the Router sends the developer role `needs-acceptance` `wg/data-plane-networking` 💬1
- [#10229](https://github.com/vllm-project/semantic-router/issues/10229) [Feature] Model runtime: serve MOBIUS packages on Qwen3.5 `enhancement` `needs-acceptance` `wg/router-models-inference-runtime`
- [#10211](https://github.com/vllm-project/semantic-router/issues/10211) [Bug] A Workflows turn resumed after a tool call ignores round_timeout_seconds and on_error: skip `bug` `needs-acceptance` `wg/agentic-context`
- [#10203](https://github.com/vllm-project/semantic-router/issues/10203) [Bug] A turn that settles late is missing from the shared session budget `needs-acceptance` `wg/agentic-context`
- [#10199](https://github.com/vllm-project/semantic-router/issues/10199) [Bug] Domain model_scores that name an undeclared model load silently, and static selection falls back to the first modelRef `needs-acceptance` `wg/mom-routing`
- [#10187](https://github.com/vllm-project/semantic-router/issues/10187) [Research] Does switching models after repeated tool failures help a held coding task? `needs-acceptance` `research` `wg/agentic-context`

#### 🔒 Closed Issues
- [#9798](https://github.com/vllm-project/semantic-router/issues/9798) [Bug] TensorRT-LLM streams break: the Router reads the empty reasoning_content in each delta as reasoning
- [#9957](https://github.com/vllm-project/semantic-router/issues/9957) [CI/Build] Defer Go setup in Dequeue Report until a stale-base check is needed
- [#10086](https://github.com/vllm-project/semantic-router/issues/10086) [Bug] Retry shared session memo renewal after a transient store failure
- [#10024](https://github.com/vllm-project/semantic-router/issues/10024) [Bug] Stopping the RSI live loop reports "signal: terminated" as the loop's last error
- [#10133](https://github.com/vllm-project/semantic-router/issues/10133) [Bug] Dashboard keeps stale sr-bench run costs after usage reconciliation
- [#9797](https://github.com/vllm-project/semantic-router/issues/9797) [Bug] Codex and Responses follow-up turns fail on Fireworks, Groq and Mistral: the Router sends item ids on Chat messages
- [#5361](https://github.com/vllm-project/semantic-router/issues/5361) [Feature] Replay recorded agent runs through the Router to see what it holds, switches and learns
- [#9791](https://github.com/vllm-project/semantic-router/issues/9791) [Bug] Router drops url_citation annotations when it rebuilds a streamed answer
- [#9792](https://github.com/vllm-project/semantic-router/issues/9792) [Bug] Kubernetes reconciliation reorders provider models and can change the default upstream cluster
- [#10026](https://github.com/vllm-project/semantic-router/issues/10026) [Bug] CUDA startup fails when Docker supports `--gpus all` but has no named `nvidia` runtime
- [#9832](https://github.com/vllm-project/semantic-router/issues/9832) [Bug] A cancelled call closes a remote deployment's breaker, and a failed hedge replaces the API's refusal
- [#8783](https://github.com/vllm-project/semantic-router/issues/8783) [Bug] Operator selects the metrics port for a multi-port Llama Stack Service
- [#9914](https://github.com/vllm-project/semantic-router/issues/9914) [Bug] Two tests compare values minted per run and fail at random
- [#9924](https://github.com/vllm-project/semantic-router/issues/9924) [CI/Build] Reduce checkout overhead for Community lifecycle and label synchronization jobs
- [#9923](https://github.com/vllm-project/semantic-router/issues/9923) [CI/Build] Limit PR CI Status checkouts to the trusted qualification scripts
- [#9928](https://github.com/vllm-project/semantic-router/issues/9928) [Bug] Update filelock in the Prompt Guard and modality routing training locks
- [#9847](https://github.com/vllm-project/semantic-router/issues/9847) [Bug] cli parse_duration disagrees with Go time.ParseDuration in both directions

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*