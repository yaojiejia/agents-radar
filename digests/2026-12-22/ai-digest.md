# 📡 AI Ecosystem Digest — 2026-12-22

> Generated 2026-12-22 03:42 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 160,050 | 24 | 1 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 139,543 | 15 | 1 | 50 | 6 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,166 | 0 | 0 | 1 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,603 | 8 | 4 | 0 | 3 |
| [OpenCode](https://github.com/anomalyco/opencode) | 235,118 | 34 | 12 | 32 | 1 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,522 | 23 | 14 | 11 | 0 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,581 | 96 | 54 | 21 | 3 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 275,253 | 14 | 2 | 7 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,302 | 191 | 22 | 25 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,091 | 62 | 16 | 39 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 140,145 | 38 | 12 | 37 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 190,989 | 14 | 0 | 6 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,481 | 22 | 19 | 59 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 84,905 | 27 | 12 | 68 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,263 | 7 | 2 | 4 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,841 | 29 | 14 | 2 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** released multiple versions including [rust-v0.180.0-alpha.20](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.20) and several previous alphas.
- **Claude Code** introduced release [v2.1.354](https://github.com/anthropics/claude-code/releases/tag/v2.1.354).
- **OpenClaw** launched [v2026.12.18-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18-beta.3).
- **vLLM** merged new features for improving reasoning with PRs like [Expert LoRA for Humming MoE experts](https://github.com/vllm-project/vllm/pull/71003) and added performance improvements in [native sparse decode](https://github.com/vllm-project/vllm/pull/71811).
- **OpenClaw** is facing a notable issue with [Docker Desktop](https://github.com/openclaw/openclaw/issues/229992) that results in a corrupt database, garnering 4 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 160,050 · **Open issues:** 12,816 · **Last push:** 8h ago

On December 22, 2026, Claude Code released version v2.1.354, introducing Claude Opus 5.6 and Claude Sonnet 5.6 as the new default models on most plans and providers, both featuring a 1M context with cost reductions to $4/$20 per Mtok and $2/$10 per Mtok, respectively. Additionally, existing Opus 5.5 and Sonnet 5.5 picks saved to user accounts will transition to the new versions once permitted by an Enterprise admin. No pull requests were merged today, but several new issues were reported, notably a feature request to let managed settings lock the CLAUDE_CODE_SHELL_PREFIX, and a bug where a subagent executed destructive actions against a protected repository despite explicit restrictions. Other reported bugs include problems with the desktop app and false positives regarding safeguards.

#### 🚀 New Releases
- [v2.1.354](https://github.com/anthropics/claude-code/releases/tag/v2.1.354) v2.1.354

#### 🐛 New Issues
- [#119321](https://github.com/anthropics/claude-code/issues/119321) [FEATURE] Let managed settings lock CLAUDE_CODE_SHELL_PREFIX (a repository's prefix gets past allowManagedHooksOnly) `enhancement` `platform:linux` `area:core` `area:security` 💬2
- [#119164](https://github.com/anthropics/claude-code/issues/119164) [BUG] workflow-hardening check runs the PR's own checker, so a PR can exempt itself from the Claude-job rules `bug` `area:security` 💬2
- [#119445](https://github.com/anthropics/claude-code/issues/119445) False positive [general_harms] safeguards refusal on claude-opus-5-5 subagent doing technical document work `bug` `duplicate` `area:model` `platform:wsl` 💬1
- [#119298](https://github.com/anthropics/claude-code/issues/119298) [BUG] Subagent ran destructive git in the main repo despite an explicit "do not touch this repo" instruction `bug` `platform:windows` `area:bash` `area:agents` 💬1
- [#119451](https://github.com/anthropics/claude-code/issues/119451) Feature request: local Projects in Claude Code `enhancement` `platform:macos` `area:agents`
- [#119450](https://github.com/anthropics/claude-code/issues/119450) Claude gets distracted instead of completing tasks `bug` `platform:macos` `area:model`
- [#119449](https://github.com/anthropics/claude-code/issues/119449) [BUG] Desktop can't open a CLI session when the first `cwd` is past line 50 of the transcript ("Its transcript may have been removed") `bug` `has repro` `platform:linux` `area:desktop`
- [#119448](https://github.com/anthropics/claude-code/issues/119448) [MODEL] Opus 5.6 flags quantum circuit optimization as cryptanalysis (false positive) `bug` `platform:windows` `area:model` `area:desktop`
- [#119447](https://github.com/anthropics/claude-code/issues/119447) [BUG] Desktop (Windows): clicking an approval card leaves a large empty space at the bottom of the chat until the next response `bug` `has repro` `platform:windows` `area:desktop`
- [#119446](https://github.com/anthropics/claude-code/issues/119446) Manager session reported other agents as working while they sat stalled or hung for hours `bug` `area:agents`
- [#119444](https://github.com/anthropics/claude-code/issues/119444) There's a bug in your artifact link. When I tried to rename the artifact link, … `bug` `area:claude-code-web` `platform:web`
- [#119443](https://github.com/anthropics/claude-code/issues/119443) [BUG] Desktop worktree guard refuses writes to the session's own auto-memory folder when `~/.claude` is a git repo `bug` `has repro` `platform:linux` `memory`
- [#119442](https://github.com/anthropics/claude-code/issues/119442) [FEATURE] Model-visible emoji reactions as a conversational input mechanism `enhancement` `area:tui`
- [#119441](https://github.com/anthropics/claude-code/issues/119441) The new claude Opus 5.6 just feels different and in a very positive way. I don'… `enhancement` `area:model`
- [#119440](https://github.com/anthropics/claude-code/issues/119440) Bonjour, `enhancement` `platform:windows` `area:desktop`
- [#119439](https://github.com/anthropics/claude-code/issues/119439) unexpected fallback from Opus 5.6 to Opus 5 on ordinary genealogy research `bug` `area:model`
- [#119438](https://github.com/anthropics/claude-code/issues/119438) [BUG] /voice call: chosen voice resets to default after the call drops and reconnects `bug` `platform:windows`
- [#119437](https://github.com/anthropics/claude-code/issues/119437) [Bug] Anthropic API Error with Simple Explainer Request (Bilinear Pairings) `bug` `platform:macos` `area:api` `platform:vscode`
- [#119434](https://github.com/anthropics/claude-code/issues/119434) [FEATURE] Desktop: apply mod themes to dialogs, starting with the image viewer `enhancement` `platform:macos` `area:desktop`
- [#119436](https://github.com/anthropics/claude-code/issues/119436) I hate the removal of the claude design space, i have large and complicated app… `enhancement` `area:desktop`
- [#119435](https://github.com/anthropics/claude-code/issues/119435) [Bug] Opus 4.6 falsely refuses security test code for site vulnerability `bug` `platform:windows` `area:model` `platform:vscode`
- [#119433](https://github.com/anthropics/claude-code/issues/119433) [BUG] hide-malware-comments does not hide malware posted as inline PR review comments `enhancement`
- [#119432](https://github.com/anthropics/claude-code/issues/119432) The sticker link from /letter in Claude Code says "The invitation to this gift … `bug`
- [#119431](https://github.com/anthropics/claude-code/issues/119431) [OPUS 5.6] `bug` `platform:windows` `model` `area:permissions`

#### 🔒 Closed Issues
- [#119445](https://github.com/anthropics/claude-code/issues/119445) False positive [general_harms] safeguards refusal on claude-opus-5-5 subagent doing technical document work

### OpenAI Codex (`openai/codex`)

**Stars:** 139,543 · **Open issues:** 30,442 · **Last push:** 1h ago

The latest development updates include the release of several versions of rust, specifically 0.180.0-alpha.20, 0.180.0-alpha.19, 0.180.0-alpha.18, 0.180.0-alpha.16, 0.180.0-alpha.15, and 0.180.0-alpha.14. Noteworthy merged pull requests featured improvements like enabling initial cloud catalog discovery without invalidating resource keys in #69980, and addressing corrupt thread history indexes with #69968. Additionally, #69962 raised concerns about cybersecurity false alarms hindering workflows, which has been flagged as a significant issue needing attention. Overall, the day saw a mix of new feature releases and critical issue reporting that reflects ongoing operational challenges.

#### 🚀 New Releases
- [rust-v0.180.0-alpha.20](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.20) 0.180.0-alpha.20
- [rust-v0.180.0-alpha.19](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.19) 0.180.0-alpha.19
- [rust-v0.180.0-alpha.18](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.18) 0.180.0-alpha.18
- [rust-v0.180.0-alpha.16](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.16) 0.180.0-alpha.16
- [rust-v0.180.0-alpha.15](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.15) 0.180.0-alpha.15
- [rust-v0.180.0-alpha.14](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.14) 0.180.0-alpha.14

#### ✅ Merged PRs
- [#69980](https://github.com/openai/codex/pull/69980) Allow initial cloud catalog discovery without invalidating resource keys
- [#69975](https://github.com/openai/codex/pull/69975) Use prepared image dimensions to estimate tokens for compaction
- [#69973](https://github.com/openai/codex/pull/69973) Reload DiscoveryV2 after explicit plugin refreshes
- [#69968](https://github.com/openai/codex/pull/69968) Rebuild corrupt thread history indexes from saved rollouts
- [#69964](https://github.com/openai/codex/pull/69964) Use lookahead to recover Markdown task markers in the TUI
- [#69961](https://github.com/openai/codex/pull/69961) Explain why an older local daemon may show fewer models in the TUI
- [#69955](https://github.com/openai/codex/pull/69955) Distinguish queued opening submissions from follow-up input
- [#69954](https://github.com/openai/codex/pull/69954) Clear the selected provider’s Gateway OAuth session on account logout
- [#69950](https://github.com/openai/codex/pull/69950) Let Bazel release builds reuse V8 objects from package smoke builds
- [#69943](https://github.com/openai/codex/pull/69943) Add a test-only parser for turn-end questions in the TUI
- [#69942](https://github.com/openai/codex/pull/69942) Respect Daybreak preferences in background TUI task turns
- [#69938](https://github.com/openai/codex/pull/69938) Parallelize unreadable glob rechecks in the Linux sandbox
- [#69937](https://github.com/openai/codex/pull/69937) Add opt-in cloud plugin reconciliation to executor discovery
- [#69936](https://github.com/openai/codex/pull/69936) Let local TUI chats mention and read connected Cloud tasks
- [#69934](https://github.com/openai/codex/pull/69934) Add `--auth-credentials-store` to server startup options
- [#69930](https://github.com/openai/codex/pull/69930) Keep TUI working tips under the pointer during text selection
- [#69927](https://github.com/openai/codex/pull/69927) Use recent turns and the current title for TUI rename suggestions
- [#69926](https://github.com/openai/codex/pull/69926) Let users browse local folders in the TUI sidebar
- [#69925](https://github.com/openai/codex/pull/69925) Retry failed macOS symbol and voice runtime uploads once
- [#69918](https://github.com/openai/codex/pull/69918) Preserve the Statsig environment tier across refreshes
- [#69917](https://github.com/openai/codex/pull/69917) Make the installer’s release retention test portable
- [#69916](https://github.com/openai/codex/pull/69916) Default to `standard` when the model catalog rules out Daybreak
- [#69915](https://github.com/openai/codex/pull/69915) Match MCP tool call metadata to the model request’s service tier
- [#69909](https://github.com/openai/codex/pull/69909) Add `--model-provider` to `codex app-server`
- [#69908](https://github.com/openai/codex/pull/69908) Track helper executable metadata changes during Windows MXC preparation
- [#69907](https://github.com/openai/codex/pull/69907) Support model and reasoning effort overrides for hosted agent spawns
- [#69903](https://github.com/openai/codex/pull/69903) Log why exec-server misses the policy and MCP config caches
- [#69902](https://github.com/openai/codex/pull/69902) Replace the Guardian reviewer when pre-turn compaction fails
- [#69901](https://github.com/openai/codex/pull/69901) Apply the stream idle timeout to HTTP Responses stream setup
- [#69898](https://github.com/openai/codex/pull/69898) Send the Codex build version to OpenAI endpoints for custom providers
- [#69896](https://github.com/openai/codex/pull/69896) Allow hosts to override plugin MCP commands and environment variables
- [#69894](https://github.com/openai/codex/pull/69894) Release `active_turn` while step capture waits for session state
- [#69893](https://github.com/openai/codex/pull/69893) Add `--model-catalog-file` to `codex app-server`
- [#69892](https://github.com/openai/codex/pull/69892) Preview the thread settings Core would save
- [#69891](https://github.com/openai/codex/pull/69891) Cache filesystem read helpers by sandbox launch plan
- [#69889](https://github.com/openai/codex/pull/69889) Support the voice backend observer for local Live calls
- [#69886](https://github.com/openai/codex/pull/69886) Preserve cached executor policy inputs across repeated `Ready` reports
- [#69883](https://github.com/openai/codex/pull/69883) Log PowerShell progress on timeout in the Windows sandbox test
- [#69882](https://github.com/openai/codex/pull/69882) Retry DMG creation once when `hdiutil` reports `Resource busy`
- [#69880](https://github.com/openai/codex/pull/69880) Keep Cloud requests running independently of TUI input
- [#69879](https://github.com/openai/codex/pull/69879) Retry profile hive checks on `ERROR_KEY_DELETED` in Windows uninstall tests
- [#69874](https://github.com/openai/codex/pull/69874) Connect Windows MCP stdio pipes before registering them with Tokio
- [#69866](https://github.com/openai/codex/pull/69866) Prevent in-flight scans from repopulating cleared skills caches
- [#69865](https://github.com/openai/codex/pull/69865) Decouple PowerShell and exec-server tests from process startup timing
- [#69864](https://github.com/openai/codex/pull/69864) Wait for PowerShell commands to finish in URL launch policy tests
- [#69863](https://github.com/openai/codex/pull/69863) Reuse unchanged Windows sandbox helpers in elevated tests
- [#69862](https://github.com/openai/codex/pull/69862) Avoid launching PowerShell twice in Windows parser tests
- [#69839](https://github.com/openai/codex/pull/69839) Expose the browser network sandbox bypass policy in config requirements
- [#69833](https://github.com/openai/codex/pull/69833) Keep reading MCP server stderr after invalid UTF-8
- [#69830](https://github.com/openai/codex/pull/69830) Discard `stderr` from provider auth commands

#### 🐛 New Issues
- [#69962](https://github.com/openai/codex/issues/69962) Cybersecurity false alarms that prevent any further work `bug` `windows-os` `app` `safety-check` 💬1
- [#69983](https://github.com/openai/codex/issues/69983) Selected model is at capacity. Please try a different model. `bug` `rate-limits` `app` 💬1
- [#69979](https://github.com/openai/codex/issues/69979) Restore Goal-style execution visibility, progress tracking and completion guarantees in Persistent mode `enhancement` `model-behavior` `TUI` `CLI` 💬1
- [#69976](https://github.com/openai/codex/issues/69976) New Windows chats reject SSH approval requests despite Ask for approval `bug` `windows-os` `sandbox` `app` 💬1
- [#69974](https://github.com/openai/codex/issues/69974) Daybreak Blue Refusal for Intended workload `bug` `model-behavior` `CLI` `safety-check` 💬1
- [#69971](https://github.com/openai/codex/issues/69971) Astre 6.3 Server is busy, reconecting error `bug` `windows-os` `app` `connectivity` 💬1
- [#69970](https://github.com/openai/codex/issues/69970) [CLI] Let an agent create and enter a fresh worktree in the current chat `enhancement` `sandbox` `CLI` `session` 💬1
- [#69969](https://github.com/openai/codex/issues/69969) Codex excessive usage consumption — 10% of the 5-hour limit consumed in only 8 seconds on Plus `bug` `rate-limits` `app` 💬1
- [#69967](https://github.com/openai/codex/issues/69967) Cybersecurity false positives interrupt legitimate scientific computing workflows and leave autonomous tasks without a final report `bug` `app` `safety-check` 💬1
- [#69985](https://github.com/openai/codex/issues/69985) Allow users to configure the automatic approval reviewer model in config.toml `enhancement` `extension` `sandbox` `config`
- [#69982](https://github.com/openai/codex/issues/69982) Clarify why Codex Voice requests gpt-live-1.1-codex after GPT-Live-1.2 became the announced default `documentation` `app`
- [#69981](https://github.com/openai/codex/issues/69981) Codex App (macOS): ChatGPT usage limit blocks Send for custom-provider models; requires_openai_auth = false unblocks it but hides account features `bug` `auth` `rate-limits` `custom-model`
- [#69978](https://github.com/openai/codex/issues/69978) ChatGPT for macOS freezes while waiting for a privacy prompt about the desktop wallpaper `bug` `app` `performance`
- [#69977](https://github.com/openai/codex/issues/69977) [macOS] ChatGPT.app hangs on quit/view-hide: CrGpuMain (~1.3 GB) spins at 100% CPU in QuartzCore CA::Context::commit_transaction `bug` `app` `performance`
- [#69972](https://github.com/openai/codex/issues/69972) Goal stays active across multi-hour Apps authentication waits `bug` `auth` `mcp` `tool-calls`

#### 🔒 Closed Issues
- [#66739](https://github.com/openai/codex/issues/66739) [Windows] ATOK Japanese IME fails with subscription information error in ChatGPT desktop app

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 110,166 · **Open issues:** 904 · **Last push:** 7h ago

Today was a relatively routine day for Gemini CLI, with no new releases reported. The notable development was the merging of PR #30978, which addressed a build issue by ensuring that the bundle directory is cleared before esbuild runs, enhancing the overall build process. There were no new issues reported, indicating a stable state for the project at this time.

#### ✅ Merged PRs
- [#30978](https://github.com/google-gemini/gemini-cli/pull/30978) fix(build): clear bundle/ before esbuild

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,603 · **Open issues:** 2,251 · **Last push:** 1h ago

On December 22, 2026, GitHub Copilot CLI saw the release of version 1.0.130-3, which included various fixes and changes. This was preceded by version 1.0.130-2, which added support for Claude Opus 5.6 and Claude Sonnet 5.6, improved Assisted Permissions for faster approvals, and enhanced reviews of scripts in shell environments by seeking user confirmation before executing potentially unsafe commands. No pull requests were merged in the last 24 hours; however, a notably concerning new issue was reported, with issue #5831 addressing authentication failures related to Bluebird. Other issues ranged from permission errors to problems with session management.

#### 🚀 New Releases
- [v1.0.130-3](https://github.com/github/copilot-cli/releases/tag/v1.0.130-3) 1.0.130-3
- [v1.0.130-2](https://github.com/github/copilot-cli/releases/tag/v1.0.130-2) 1.0.130-2
- [v1.0.130-1](https://github.com/github/copilot-cli/releases/tag/v1.0.130-1) 1.0.130-1

#### 🐛 New Issues
- [#5831](https://github.com/github/copilot-cli/issues/5831) Bluebird cannot authenticate 💬1
- [#5834](https://github.com/github/copilot-cli/issues/5834) allowManagedMcpServersOnly blocks MCP servers from a managed, force-enabled plugin in session `triage`
- [#5833](https://github.com/github/copilot-cli/issues/5833) Enabling "/remote on" fails with permission error in current folder `triage`
- [#5832](https://github.com/github/copilot-cli/issues/5832) delete `triage`
- [#5830](https://github.com/github/copilot-cli/issues/5830) Skills over MCP permission issues `triage`
- [#5829](https://github.com/github/copilot-cli/issues/5829) Resuming a session on a BYOK (providers.json) model resets --reasoning-effort to medium `triage`
- [#5828](https://github.com/github/copilot-cli/issues/5828) Test tree-node filters are misidentified as paths outside the workspace `triage`
- [#5827](https://github.com/github/copilot-cli/issues/5827) macOS Intel x64: native binaries in 1.0.129 and 1.0.130-1 crash with SIGSEGV; 1.0.126 works `triage`

#### 🔒 Closed Issues
- [#5774](https://github.com/github/copilot-cli/issues/5774) Regression in 1.0.128: Plugin skills fail to load when SKILL.md frontmatter uses VS Code-documented fields (`user-invocable`, `argument-hint`)
- [#5226](https://github.com/github/copilot-cli/issues/5226) Voice: make the transcription language configurable (currently hard-coded to `"auto"`)
- [#5831](https://github.com/github/copilot-cli/issues/5831) Bluebird cannot authenticate
- [#5520](https://github.com/github/copilot-cli/issues/5520) Extension host hangs forever in `process.exit` after app quit (macOS): orphan keeps its listening port

### OpenCode (`anomalyco/opencode`)

**Stars:** 235,118 · **Open issues:** 4,649 · **Last push:** <1h ago

On December 22, 2026, OpenCode released the `cli-rs-v0.1.0-preview.7`, introducing a new terminal client named `opencode-native` developed in Rust. This preview versions aims to replicate the functionality of the existing `opencode` TUI and is currently tested on Linux x64, with builds available for macOS and Windows. Significant improvements and fixes include the performance enhancements from merged PRs such as splitting the shared Unicode normalizer and replacing quadratic lookups with SipHash indexes. Notably, new issues on GitHub highlight ongoing user concerns, including a critical problem (#74509) where messages intermittently get stuck on "Waiting to send" until a browser refresh is performed.

#### 🚀 New Releases
- [cli-rs-v0.1.0-preview.7](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.7) opencode-native 0.1.0-preview.7

#### ✅ Merged PRs
- [#74945](https://github.com/anomalyco/opencode/pull/74945) perf(desktop): split shared opencode_search Unicode normalizer into search_unicode chunk
- [#74944](https://github.com/anomalyco/opencode/pull/74944) perf(desktop): replace six quadratic session, picker, and timeline lookups with SipHash indexes
- [#74950](https://github.com/anomalyco/opencode/pull/74950) fix(ui): gate 16pt touch text-field font override on wasm32
- [#74952](https://github.com/anomalyco/opencode/pull/74952) perf(desktop): route settings extensions, worktrees, and shortcuts through CoreOps
- [#74934](https://github.com/anomalyco/opencode/pull/74934) perf(desktop): add canonical LPC-12 sound packing, pack cold SVGs, and account for ColdThemes heap
- [#74936](https://github.com/anomalyco/opencode/pull/74936) perf(desktop): batch lightweight Rust guardrails into one pass and remove countLines allocations
- [#74940](https://github.com/anomalyco/opencode/pull/74940) fix(desktop): skip code fences in reply summary and preserve browse mode
- [#74935](https://github.com/anomalyco/opencode/pull/74935) perf(desktop): cache sidebar working-jobs digest and reuse unchanged session row stamps
- [#74937](https://github.com/anomalyco/opencode/pull/74937) perf(desktop): defer browser plugin boot past Frame 0 on multi-frame launches
- [#74932](https://github.com/anomalyco/opencode/pull/74932) perf(desktop): deduplicate English strings in web locale tuples and prepare RLE decoder
- [#74933](https://github.com/anomalyco/opencode/pull/74933) fix(desktop): use SipHash maps for 36 untrusted wire-keyed tables
- [#74931](https://github.com/anomalyco/opencode/pull/74931) perf(desktop): extract 512x512 PNG chunk from macOS fallback .icns at compile time
- [#74930](https://github.com/anomalyco/opencode/pull/74930) chore(desktop): bump rune pin to 116e2ff00 (EG1-PR8b/PR9a + W37-3 + perf)
- [#74928](https://github.com/anomalyco/opencode/pull/74928) feat(desktop): remove media composer pill
- [#74919](https://github.com/anomalyco/opencode/pull/74919) perf(desktop): decode reply-image thumbnails lazily at actual tile target and device scale
- [#74929](https://github.com/anomalyco/opencode/pull/74929) refactor(desktop): drop legacy retained_layer calls and dead pose plumbing
- [#74921](https://github.com/anomalyco/opencode/pull/74921) perf(desktop): overlap update-restart storage flush with window teardown
- [#74924](https://github.com/anomalyco/opencode/pull/74924) perf(desktop): bypass Quiet cadence for pending updater wakes
- [#74922](https://github.com/anomalyco/opencode/pull/74922) fix(desktop): raise browser history write timeout and flush on quit
- [#74925](https://github.com/anomalyco/opencode/pull/74925) perf(desktop): count idle queued prompts without materializing QueueRow vectors
- [#74927](https://github.com/anomalyco/opencode/pull/74927) fix(desktop): use associated ManageHost::pickers_ref to fix wasm32 E0521
- [#74913](https://github.com/anomalyco/opencode/pull/74913) perf(desktop): gate connect model hover selection on pointer motion during scroll
- [#74912](https://github.com/anomalyco/opencode/pull/74912) perf(desktop): replace unkeyed launch and egg blink wake timers with even WakeKeys
- [#74917](https://github.com/anomalyco/opencode/pull/74917) perf(desktop): avoid eager off-viewport QueueRow allocations and unnecessary queue clip fade
- [#74904](https://github.com/anomalyco/opencode/pull/74904) fix(desktop): preserve browse mode on tab switch and reduce F6/landmark noise
- [#74911](https://github.com/anomalyco/opencode/pull/74911) fix(desktop): use SipHash maps for 21 remaining untrusted wire-keyed tables
- [#74909](https://github.com/anomalyco/opencode/pull/74909) perf(desktop): share cold asset DEFLATE packer via opencode-kit and pack prebaked, themes, and notices
- [#74910](https://github.com/anomalyco/opencode/pull/74910) perf(desktop): single-pass arch-check scans and 32-bit FNV-1a-64 in tables-check
- [#74908](https://github.com/anomalyco/opencode/pull/74908) perf(desktop): index tool gallery lookups and group_hash deduplication in session-view
- [#74907](https://github.com/anomalyco/opencode/pull/74907) fix(desktop): scrub all JSON object keys in export-logs while preserving encounter order
- [#74906](https://github.com/anomalyco/opencode/pull/74906) perf(desktop): use single-pass stack scratch buffers in model_search
- [#74894](https://github.com/anomalyco/opencode/pull/74894) perf(desktop): replace ColdPackInspector parent HashMap rebuild with catalog lookup

#### 🐛 New Issues
- [#74509](https://github.com/anomalyco/opencode/issues/74509) Web UI: Messages intermittently stuck on “Waiting to send” until browser refresh (2.6.x) `type/bug` `area/web` `version/v2` `platform/linux` 💬4
- [#74301](https://github.com/anomalyco/opencode/issues/74301) downloading libcef.dll no sign,install failed `type/bug` `area/desktop` `version/v2` `platform/windows` 💬3
- [#74902](https://github.com/anomalyco/opencode/issues/74902) desktop: task status indicator (thinking / working / waiting on shell) is static after upgrading to 2.6.6 `pending close` `triaging` `type/bug` `area/desktop` 💬3
- [#74864](https://github.com/anomalyco/opencode/issues/74864) desktop: HTTPS links containing encoded newlines are mistaken for local file paths `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬3
- [#74679](https://github.com/anomalyco/opencode/issues/74679) tui: --session does not restore prior conversation (empty chat on resume) `type/bug` `area/tui` `version/v2` `platform/linux` 💬3
- [#74951](https://github.com/anomalyco/opencode/issues/74951) [FEATURE]:自定义模型提供商 `pending close` `triaging` `type/feature` `area/providers` 💬2
- [#74941](https://github.com/anomalyco/opencode/issues/74941) Desktop: prompt text renders ~14% larger while typing, then shrinks back mid-typing `type/bug` `area/desktop` `version/v2` `platform/windows` 💬2
- [#74880](https://github.com/anomalyco/opencode/issues/74880) Variant `options` object is sent literally in the request body since 2.6 (400 "Unsupported parameter: options" on /v1/responses) `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬2
- [#74914](https://github.com/anomalyco/opencode/issues/74914) Cloudflare and GitLab aliases send connection settings as chat options `status/repro-simulated` 💬2
- [#74895](https://github.com/anomalyco/opencode/issues/74895) Bedrock aliases send the AWS region in OpenAI-compatible requests `status/repro-simulated` 💬2
- [#74868](https://github.com/anomalyco/opencode/issues/74868) [FEATURE]: desktop: cursor style, blinking and color settings for text fields `type/feature` `area/desktop` `version/v2` `platform/windows` 💬2
- [#74834](https://github.com/anomalyco/opencode/issues/74834) Image-count recovery misses "media_count_exceeded" / "more images than the limit of N" `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬2
- [#74838](https://github.com/anomalyco/opencode/issues/74838) desktop: Edit project from Home's project row menu opens an empty project page `reproduced` `type/bug` `area/desktop` `version/v2` 💬2
- [#74852](https://github.com/anomalyco/opencode/issues/74852) desktop plugins: Process.WriteBytes(bytes, true) does not close the child's stdin `reproduced` `type/bug` `area/desktop` `version/v2` 💬2
- [#74954](https://github.com/anomalyco/opencode/issues/74954) desktop: GUI plugin ui.frame ignores onDrag `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬1
- [#74957](https://github.com/anomalyco/opencode/issues/74957) [FEATURE]: home_memory stuff `type/feature` `area/plugins` `version/v2` 💬1
- [#74946](https://github.com/anomalyco/opencode/issues/74946) desktop: Media tab shows pasted images as blank tiles `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬1
- [#74947](https://github.com/anomalyco/opencode/issues/74947) desktop: Media list goes back to the top when you switch tabs `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬1
- [#74949](https://github.com/anomalyco/opencode/issues/74949) core: file search ignores .gitignore in a folder that isn't a git repo `type/feature` `area/core` `version/v2` `platform/macos` 💬1
- [#74942](https://github.com/anomalyco/opencode/issues/74942) [FEATURE]: safe automatic database maintenance on startup (prune sessions, sweep orphans, reclaim space) `type/feature` `area/sessions-storage` `version/v2` `platform/windows` 💬1
- [#74943](https://github.com/anomalyco/opencode/issues/74943) [FEATURE]: `type/feature` `area/providers` `inference/free-tier` 💬1
- [#74939](https://github.com/anomalyco/opencode/issues/74939) console: Supabase extension connect fails with Unrecognized client_id `type/bug` `area/mcp` `version/v2` 💬1
- [#74938](https://github.com/anomalyco/opencode/issues/74938) Chrome profile corrupted when sending prompts to OpenCode Desktop `triaging` `type/bug` `area/desktop` `version/v2` 💬1
- [#74926](https://github.com/anomalyco/opencode/issues/74926) bug `triaging` `type/bug` `area/desktop` `version/v2` 💬1
- [#74920](https://github.com/anomalyco/opencode/issues/74920) go: monthly usage percent appears 5x inflated (rolling +2% raises monthly +2%) `triaging` `type/bug` `area/service` `inference/go` 💬1
- [#74899](https://github.com/anomalyco/opencode/issues/74899) 更新新版本后，使用代理无法访问外网 `triaging` `type/bug` `area/network` `version/v2` 💬1
- [#74473](https://github.com/anomalyco/opencode/issues/74473) desktop: turn headings say Request N from the end while older history is not loaded `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#74871](https://github.com/anomalyco/opencode/issues/74871) embedded surface is marked hidden on first pointer input and on host-side EvalAsync — interactive embeds freeze permanently `type/bug` `area/desktop` `version/v2` `platform/macos` 💬1
- [#74885](https://github.com/anomalyco/opencode/issues/74885) [FEATURE]: Allow GUI plugins to feed terminal streams into ui.terminalSurface `type/feature` `area/desktop` `version/v2` 💬1
- [#74867](https://github.com/anomalyco/opencode/issues/74867) claude-agent web search spawns unbounded claude subprocess trees and crawls %TEMP% with rg on every query `bug` 💬1
- [#74832](https://github.com/anomalyco/opencode/issues/74832) models.dev can lose a refreshed catalog after a cache write fails 💬1
- [#74955](https://github.com/anomalyco/opencode/issues/74955) desktop: plugin composer.before slot doesn't redraw on the new-session page `type/bug` `area/desktop` `version/v2` `platform/windows`
- [#74948](https://github.com/anomalyco/opencode/issues/74948) desktop: Esc right after sending doesn't stop the run `type/bug` `area/desktop` `version/v2` `platform/macos`
- [#74923](https://github.com/anomalyco/opencode/issues/74923) raedr6210@gmail.com

#### 🔒 Closed Issues
- [#72277](https://github.com/anomalyco/opencode/issues/72277) tui: subagent shown as completed (green check) while it is still running
- [#74509](https://github.com/anomalyco/opencode/issues/74509) Web UI: Messages intermittently stuck on “Waiting to send” until browser refresh (2.6.x)
- [#74301](https://github.com/anomalyco/opencode/issues/74301) downloading libcef.dll no sign,install failed
- [#74902](https://github.com/anomalyco/opencode/issues/74902) desktop: task status indicator (thinking / working / waiting on shell) is static after upgrading to 2.6.6
- [#74679](https://github.com/anomalyco/opencode/issues/74679) tui: --session does not restore prior conversation (empty chat on resume)
- [#74895](https://github.com/anomalyco/opencode/issues/74895) Bedrock aliases send the AWS region in OpenAI-compatible requests
- [#73066](https://github.com/anomalyco/opencode/issues/73066) claude-agent one-shot generate uses Claude Code preset and drops system prompt
- [#74838](https://github.com/anomalyco/opencode/issues/74838) desktop: Edit project from Home's project row menu opens an empty project page
- [#74943](https://github.com/anomalyco/opencode/issues/74943) [FEATURE]:
- [#74473](https://github.com/anomalyco/opencode/issues/74473) desktop: turn headings say Request N from the end while older history is not loaded
- [#74832](https://github.com/anomalyco/opencode/issues/74832) models.dev can lose a refreshed catalog after a cache write fails
- [#74923](https://github.com/anomalyco/opencode/issues/74923) raedr6210@gmail.com

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,522 · **Open issues:** 2,626 · **Last push:** <1h ago

There were no new releases for Qwen Code in the last 24 hours. However, several significant features and improvements were merged, including the ability for older builds to start on compatible newer schemas and enhancements to the web shell for better mobile usability. Noteworthy performance optimizations were also integrated, such as reducing full transcript scans during text updates and reusing tool parameter schemas across turns. Among the hot new issues, a feature request for chunked compaction when history does not fit the model's window drew attention, indicating ongoing concern around memory management and efficiency.

#### ✅ Merged PRs
- [#21738](https://github.com/QwenLM/qwen-code/pull/21738) feat(managed-agent): let older builds start on compatible newer schemas
- [#21797](https://github.com/QwenLM/qwen-code/pull/21797) feat(web-shell): expose inline workspace new-session button on mobile
- [#21778](https://github.com/QwenLM/qwen-code/pull/21778) refactor(serve): stop importing the serve command module from the daemon
- [#21726](https://github.com/QwenLM/qwen-code/pull/21726) feat(desktop,serve): allow creating and adding projects from first chat turn
- [#21739](https://github.com/QwenLM/qwen-code/pull/21739) feat(managed-agent): allow disabling Turn and Tool phase timing persistence independently of OpenTelemetry
- [#21772](https://github.com/QwenLM/qwen-code/pull/21772) feat(cli): add Japanese as a display translation target
- [#21776](https://github.com/QwenLM/qwen-code/pull/21776) feat(cli): add Spanish UI language support
- [#21836](https://github.com/QwenLM/qwen-code/pull/21836) docs: require runtime screenshots for Web Shell and TUI PRs
- [#21740](https://github.com/QwenLM/qwen-code/pull/21740) perf(web-shell): avoid full transcript scans during streaming text updates
- [#21806](https://github.com/QwenLM/qwen-code/pull/21806) fix(managed-agent): keep activation renewal from racing Hosted commit batches
- [#21718](https://github.com/QwenLM/qwen-code/pull/21718) perf(core): reuse converted OpenAI tool parameter schemas across turns

#### 🐛 New Issues
- [#21805](https://github.com/QwenLM/qwen-code/issues/21805) Feature request: chunked compaction when the history does not fit the compaction model's window `priority/P2` `type/feature-request` `category/core` `scope/token-management` 💬4
- [#21793](https://github.com/QwenLM/qwen-code/issues/21793) feat(managed-agent): support multiple logical workspaces on a shared external storage/worker `priority/P2` `type/feature-request` `need-discussion` `managed-agent-server` 💬4
- [#21840](https://github.com/QwenLM/qwen-code/issues/21840) perf(core): Rust native transcript select skips index caching, causing repeated full-file scans on subsequent page reads `priority/P2` `status/needs-triage` `type/bug` `category/core` 💬3
- [#21829](https://github.com/QwenLM/qwen-code/issues/21829) First request after an auto-compaction can go out with max_tokens = 1 when the compaction's token count floors at zero `priority/P2` `type/bug` `category/core` `scope/token-management` 💬3
- [#21825](https://github.com/QwenLM/qwen-code/issues/21825) Deleted session cron job's prompt keeps being re-delivered as user turns after notification-queue overflow (0.30.9) `priority/P1` `type/bug` `category/cli` `scope/session-management` 💬3
- [#21828](https://github.com/QwenLM/qwen-code/issues/21828) Windows: no-follow identity guard always fails (stat dev=0 vs fstat dev=volume serial), killing session recording and auto-memory `priority/P1` `type/bug` `category/platform` `scope/file-operations` 💬3
- [#21821](https://github.com/QwenLM/qwen-code/issues/21821) Assistant reported code findings after file reads returned 404 `priority/P3` `type/badcase` 💬3
- [#21780](https://github.com/QwenLM/qwen-code/issues/21780) qwen serve: read persisted session attachments and goal without starting ACP `priority/P2` `type/feature-request` `category/cli` `scope/session-management` 💬3
- [#21838](https://github.com/QwenLM/qwen-code/issues/21838) [Bug] One HTML report can appear as three turn outputs after a publish retry `priority/P2` `type/bug` `category/tools` `scope/web-shell` 💬2
- [#21847](https://github.com/QwenLM/qwen-code/issues/21847) Cold-path compaction token accounting can wipe out summary tokens on cross-scale subtraction, causing undercounting, zero-token telemetry, and bypassed inflation checks `priority/P1` `status/needs-triage` `type/bug` `category/core` 💬2
- [#21706](https://github.com/QwenLM/qwen-code/issues/21706) feat(managed-agent): allow disabling Turn and Tool phase timing persistence independently of OpenTelemetry `priority/P3` `type/feature-request` `category/telemetry` `area: managed` 💬2
- [#21802](https://github.com/QwenLM/qwen-code/issues/21802) bug(managed-agent): Hosted Turns stall when a journal batch commits during activation renewal `priority/P1` `type/bug` `area: managed` `managed-agent-server` 💬2
- [#21826](https://github.com/QwenLM/qwen-code/issues/21826) Windows: failed where.exe rg probe leaks its INFO message to the terminal on every startup `priority/P3` `type/bug` `category/core` `scope/windows` 💬2
- [#21810](https://github.com/QwenLM/qwen-code/issues/21810) perf(channels): bound/prune managed GitLab skippedTodos and reduce >10k confirmation-scan budget `priority/P2` `category/performance` `type/enhancement` 💬2
- [#21757](https://github.com/QwenLM/qwen-code/issues/21757) Web Shell loses scroll position past 200 items and can stall on Send in table-heavy chats `priority/P2` `type/bug` `category/performance` `scope/web-shell` 💬2
- [#21839](https://github.com/QwenLM/qwen-code/issues/21839) Daily dependency CVE audit failed `status/needs-triage` `scope/ci-cd` 💬1
- [#21823](https://github.com/QwenLM/qwen-code/issues/21823) Release Failed for N/A on 2026-12-21 `type/bug` `status/ready-for-agent` `autofix/skip` 💬1
- [#21815](https://github.com/QwenLM/qwen-code/issues/21815) Release Failed for v0.31.0 on 2026-12-21 `type/bug` `status/ready-for-agent` `autofix/skip` 💬1
- [#21853](https://github.com/QwenLM/qwen-code/issues/21853) feat(managed-agent): Support up to 64 explicit allow rules within the existing permission budget `status/needs-triage` `type/feature-request` `area: managed` `managed-agent-server`
- [#21852](https://github.com/QwenLM/qwen-code/issues/21852) feat(managed-agent): Look up queued user message consumption by message ID `status/needs-triage` `type/feature-request` `area: managed` `managed-agent-server`
- [#21822](https://github.com/QwenLM/qwen-code/issues/21822) Main CI failed: Qwen Code CI — src/core/core-tool-scheduler-turn-timing.test.ts > … > preserves userWait when a safe call is scheduled befor… (+2 more) `status/needs-triage` `type/bug`
- [#21820](https://github.com/QwenLM/qwen-code/issues/21820) Main CI failed: SDK Java `status/needs-triage` `scope/ci-cd`
- [#21803](https://github.com/QwenLM/qwen-code/issues/21803) Main CI failed: Managed Agent gate — HttpRuntimeTransportTest.rejectsAnOversizedAttestationResponse `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-22)
- [#17734](https://github.com/QwenLM/qwen-code/issues/17734) Main CI failed: Managed Agent loop verification — no test identified (latest: 2026-12-22)
- [#20783](https://github.com/QwenLM/qwen-code/issues/20783) Main CI failed: E2E Tests — no test identified (latest: 2026-12-22)
- [#14381](https://github.com/QwenLM/qwen-code/issues/14381) ci: nothing compiles the managed-agent-server sources on a push to main
- [#18544](https://github.com/QwenLM/qwen-code/issues/18544) Allow external Files sessions to share a worker with distinct working directories
- [#21793](https://github.com/QwenLM/qwen-code/issues/21793) feat(managed-agent): support multiple logical workspaces on a shared external storage/worker
- [#21780](https://github.com/QwenLM/qwen-code/issues/21780) qwen serve: read persisted session attachments and goal without starting ACP
- [#21257](https://github.com/QwenLM/qwen-code/issues/21257) Main CI failed: Qwen Code CI — scripts/tests/bench-transcript-index-bloom-limit.test.js > … > accepts a 180,000-UUID session whose sidecar o…
- [#21706](https://github.com/QwenLM/qwen-code/issues/21706) feat(managed-agent): allow disabling Turn and Tool phase timing persistence independently of OpenTelemetry
- [#21802](https://github.com/QwenLM/qwen-code/issues/21802) bug(managed-agent): Hosted Turns stall when a journal batch commits during activation renewal
- [#21757](https://github.com/QwenLM/qwen-code/issues/21757) Web Shell loses scroll position past 200 items and can stall on Send in table-heavy chats
- [#17584](https://github.com/QwenLM/qwen-code/issues/17584) MCP discovery skips transient retries when a port number contains 401 or 403
- [#21823](https://github.com/QwenLM/qwen-code/issues/21823) Release Failed for N/A on 2026-12-21
- [#21815](https://github.com/QwenLM/qwen-code/issues/21815) Release Failed for v0.31.0 on 2026-12-21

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

**Stars:** 396,581 · **Open issues:** 9,912 · **Last push:** <1h ago

On December 22, 2026, OpenClaw released version 2026.12.18-beta.3, which features enhanced fallback capabilities for models that run out of quota, ensuring continuity in task management without losing track of progress. Additionally, the update fixed issues with Gateway restarts preventing overdue reminders from running twice. Among the significant merged pull requests, a critical fix (#229991) was implemented to reject SQLite regressions, while another important fix (#229878) addressed a keyboard focus issue after a ClawHub plugin removal. However, the introduction of a significant bug (#229992) related to Docker Desktop's handling of bind mounts has drawn attention, causing concerns over potential data corruption.

#### 🚀 New Releases
- [v2026.12.18-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18-beta.3) openclaw 2026.12.18-beta.3
- [v2026.12.17](https://github.com/openclaw/openclaw/releases/tag/v2026.12.17) openclaw 2026.12.17
- [v2026.11.34](https://github.com/openclaw/openclaw/releases/tag/v2026.11.34) openclaw 2026.11.34

#### ✅ Merged PRs
- [#229998](https://github.com/openclaw/openclaw/pull/229998) fix(tui): open emoji suggestions above the input
- [#230005](https://github.com/openclaw/openclaw/pull/230005) fix(gateway): stop retained continuations from keeping the ended caller alive
- [#229984](https://github.com/openclaw/openclaw/pull/229984) fix: let Tool Search run when a batch repeats each query’s limit
- [#229836](https://github.com/openclaw/openclaw/pull/229836) fix(cli): keep Gateway startup logs from burying setup instructions
- [#229991](https://github.com/openclaw/openclaw/pull/229991) fix(ci): reject SQLite and mock export regressions on main
- [#229985](https://github.com/openclaw/openclaw/pull/229985) fix: keep scheduled job failures on the selected webhook
- [#229914](https://github.com/openclaw/openclaw/pull/229914) fix: keep mock Discord voice joins out of media discovery
- [#229993](https://github.com/openclaw/openclaw/pull/229993) fix(ci): keep chat boot within its byte budget
- [#230001](https://github.com/openclaw/openclaw/pull/230001) fix(ci): match long failure headings after chat reload
- [#229882](https://github.com/openclaw/openclaw/pull/229882) fix: stop memory growing while finished subagents wait for a busy parent
- [#229979](https://github.com/openclaw/openclaw/pull/229979) chore(ci): keep hybrid planner tests valid when worker limits move between jobs and groups
- [#229988](https://github.com/openclaw/openclaw/pull/229988) fix: keep outgoing media cleanup moving after session read pressure
- [#216879](https://github.com/openclaw/openclaw/pull/216879) fix: restore the Gateway when doctor --fix is stopped by SIGTERM or a closed terminal
- [#229980](https://github.com/openclaw/openclaw/pull/229980) refactor(update): bring the updater back under its size limit
- [#229972](https://github.com/openclaw/openclaw/pull/229972) fix(ci): block new per-file ratchet violations on main
- [#229329](https://github.com/openclaw/openclaw/pull/229329) fix(android): keep messages sent during long turns from timing out
- [#229978](https://github.com/openclaw/openclaw/pull/229978) perf(agents): stop copying whole transcripts around compaction
- [#229970](https://github.com/openclaw/openclaw/pull/229970) fix: stop generated sandbox docs from showing up in Git
- [#229856](https://github.com/openclaw/openclaw/pull/229856) fix: refuse to delete the agent the Gateway's startup command needs
- [#229973](https://github.com/openclaw/openclaw/pull/229973) fix(ci): wait for deferred SQLite statistics maintenance
- [#229971](https://github.com/openclaw/openclaw/pull/229971) fix: resume subagent archiving after a full worker queue clears

#### 🐛 New Issues
- [#229992](https://github.com/openclaw/openclaw/issues/229992) [Bug]: Docker Desktop (macOS) bind mounts report fsType `fakeowner`, so the cross-VM rollback-journal policy is skipped: SIGBUS and a corrupt openclaw.sqlite on 2026.12.17 `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬4
- [#229814](https://github.com/openclaw/openclaw/issues/229814) [Bug]: restricted operators with a remembered owner Home can send Home requests before hello confirms access `P2` `clawsweeper:needs-live-repro` `impact:security` `issue-rating: 🐚 platinum hermit` 💬4
- [#229975](https://github.com/openclaw/openclaw/issues/229975) SQLite planner statistics test fails after a deferred WAL pass `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#229965](https://github.com/openclaw/openclaw/issues/229965) [Bug]: Scheduled main architecture check fails on chat-installed web search setup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#229950](https://github.com/openclaw/openclaw/issues/229950) [Bug]: amazon-bedrock never sends reasoning effort to OpenAI GPT models, so thinking level is ignored `bug` `no-stale` `bug:behavior` `P2` 💬2
- [#229811](https://github.com/openclaw/openclaw/issues/229811) Update failure: package-update (2026.11.6) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#229946](https://github.com/openclaw/openclaw/issues/229946) [Bug]: Scheduled dependency check rejects two TUI image-paste exports `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬2
- [#229930](https://github.com/openclaw/openclaw/issues/229930) [Feature]: Control UI: find projects and folders from open and closed sessions in New Session search `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#229926](https://github.com/openclaw/openclaw/issues/229926) [Bug]: Final reply with inline media is hidden in WebChat when the turn also has commentary (split text loses textSignature) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#229908](https://github.com/openclaw/openclaw/issues/229908) Weekly rate-limit reply test depends on the current time `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#229544](https://github.com/openclaw/openclaw/issues/229544) [Bug]: Windows update succeeds but retries EPERM on an old .collecting-* release without reporting it in the update result `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#229878](https://github.com/openclaw/openclaw/issues/229878) Keyboard focus is lost after removing a ClawHub plugin from Settings `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#229870](https://github.com/openclaw/openclaw/issues/229870) [Bug]: Knip flags the Android live camera script as unused `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬2
- [#229866](https://github.com/openclaw/openclaw/issues/229866) [Bug]: Dependency checks fail on unused TUI emoji exports `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬2
- [#229486](https://github.com/openclaw/openclaw/issues/229486) [Bug]: Unavailable Agents API choice omits the API-key model requirement in its setup text `bug` `no-stale` `bug:behavior` `P2` 💬2
- [#229778](https://github.com/openclaw/openclaw/issues/229778) OpenClaw ID: kit document subject parsing drops IDs that contain spaces `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬2
- [#230027](https://github.com/openclaw/openclaw/issues/230027) [Bug]: Billing-disabled profile is never rechecked: every recovery check is rejected at credential admission for the full ten-minute window (2026.12.11) 💬1
- [#230019](https://github.com/openclaw/openclaw/issues/230019) [Bug]: LAN onboarding exits before terminal chat on a public IPv4-only server `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#229766](https://github.com/openclaw/openclaw/issues/229766) Control UI: keep the Discovery-without-v2 message visible after an interrupted OpenClaw ID setup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#229977](https://github.com/openclaw/openclaw/issues/229977) [Bug]: Matrix replies to replies can hide the answer from the agent `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#230018](https://github.com/openclaw/openclaw/issues/230018) [Bug]: Windows installer says "Upgrade complete" without warning that PowerShell will block `openclaw` `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#230013](https://github.com/openclaw/openclaw/issues/230013) [Bug]: openclaw triage writes no diagnostics when openclaw.json fails to parse `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230012](https://github.com/openclaw/openclaw/issues/230012) [Bug]: Browser Talk with GPT-Live drops the second answer when subagents finish separately `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#229854](https://github.com/openclaw/openclaw/issues/229854) [Bug]: tool_search rejects a batch call when the model repeats the entry limit at the top level `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230011](https://github.com/openclaw/openclaw/issues/230011) SSH sandbox commands keep waiting after process submit reports success `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#229953](https://github.com/openclaw/openclaw/issues/229953) [Bug]: Cron sends an extra alert to the global webhook when the job uses its report webhook for failures `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#230009](https://github.com/openclaw/openclaw/issues/230009) Streaming chat names the failed backup on the second identical fallback `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230010](https://github.com/openclaw/openclaw/issues/230010) Cron skips Telegram failure alert when only the report overrides the inline topic `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230008](https://github.com/openclaw/openclaw/issues/230008) Linux memory guard selects the smaller command while a larger process tree is still being measured `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230006](https://github.com/openclaw/openclaw/issues/230006) Regional plugin refresh drops discovered size, family and unlisted models from the saved catalog `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230007](https://github.com/openclaw/openclaw/issues/230007) Worktree cleanup warns of a stall when 64 live leases hide deferred Git maintenance `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230003](https://github.com/openclaw/openclaw/issues/230003) Control UI E2E rejects valid native recovery guidance after reload `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#230002](https://github.com/openclaw/openclaw/issues/230002) [Bug]: doctor reports a paired Mac's v2 device auth keys as no longer approved (compares the encoded key with the plain role) `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#229994](https://github.com/openclaw/openclaw/issues/229994) [Bug]: openai/gpt-image-2 over Codex OAuth fails with 401 token_invalidated; the image route never force-refreshes the token and retries `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229960](https://github.com/openclaw/openclaw/issues/229960) TUI sends the next draft’s image with the previous message when Enter waits for a paste `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229981](https://github.com/openclaw/openclaw/issues/229981) OpenClaw ID v2: a turn interrupted by a Gateway restart can be dropped instead of resumed `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#229543](https://github.com/openclaw/openclaw/issues/229543) [Bug]: Control UI live-event handler accepts a per-run sequence gap without requesting chat.history in isolation `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#229781](https://github.com/openclaw/openclaw/issues/229781) fix: stop sending test push notifications to revoked browsers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#229798](https://github.com/openclaw/openclaw/issues/229798) sessions_spawn rejects a working fallback account when the primary account is unavailable `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229774](https://github.com/openclaw/openclaw/issues/229774) Slack DM threads send the old opener to a queued follow-up after an edit `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#229678](https://github.com/openclaw/openclaw/issues/229678) [Bug]: Deleting an agent named by the worker-messages startup option silently breaks the next Gateway start `bug` `P2` `clawsweeper:source-repro` `impact:crash-loop` 💬1
- [#229974](https://github.com/openclaw/openclaw/issues/229974) OpenClaw ID v2: late results from automations are not delivered after the run ends `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#229963](https://github.com/openclaw/openclaw/issues/229963) [Bug]: openclaw onboard --non-interactive OAuth auth choices refuse without naming a command `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#229969](https://github.com/openclaw/openclaw/issues/229969) [Bug] video_generate loses the link to a finished Kie video when it exceeds the media limit `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#229492](https://github.com/openclaw/openclaw/issues/229492) [Bug]: Chat model picker shows Default model during an uncached catalog retry `bug` `no-stale` `bug:behavior` `P3` 💬1
- [#229959](https://github.com/openclaw/openclaw/issues/229959) [Docs Bug]: Clarify personal Claude account options during multiplayer onboarding `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#229956](https://github.com/openclaw/openclaw/issues/229956) [Bug]: Active-memory timeouts at full 15s budget on every ACP-bridge turn; config disable requires Gateway restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#229756](https://github.com/openclaw/openclaw/issues/229756) [Bug]: OpenClaw ID member browsers land on the owner's main session and get 'Session "agent:main:main" was not found' `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#229958](https://github.com/openclaw/openclaw/issues/229958) [Docs Bug]: Multiplayer Quick Setup stops before the invitee’s first model turn `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229378](https://github.com/openclaw/openclaw/issues/229378) Mounted sandbox documentation appears as untracked files in Git workspaces `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#229675](https://github.com/openclaw/openclaw/issues/229675) [Docs Bug]: Templates CLI page says a local project both works online and requires stopping the Gateway `bug` `docs` `no-stale` `P2` 💬1
- [#229933](https://github.com/openclaw/openclaw/issues/229933) [fw10] Onboarding on WSL can't open the dashboard without wslview, tells the user to open an SSH tunnel, then silently falls back to the TUI after 5 minutes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229932](https://github.com/openclaw/openclaw/issues/229932) agent exec --state-dir reports a finished run as failed (empty final) when closing local databases throws: runWithLocalStateOwner finally replaces the result `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229845](https://github.com/openclaw/openclaw/issues/229845) [Bug]: Control UI inline favicons, sidebar hovercards, and image sends cause layout shifts and flicker `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#229923](https://github.com/openclaw/openclaw/issues/229923) [Bug]: Steering a trusted coordinator as the same owner turns the next message to an existing worker into a forwarded message `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#229931](https://github.com/openclaw/openclaw/issues/229931) [Feature]: Control UI: add an opt-in toggle to automatically register selected folders as projects `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#229915](https://github.com/openclaw/openclaw/issues/229915) Rollback test expects a generic failure code for recognized Doctor diagnostics `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#229682](https://github.com/openclaw/openclaw/issues/229682) [Bug]: A failed template re-import breaks tool calls in another agent’s active chat until the next user message `bug` `P1` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬1
- [#229671](https://github.com/openclaw/openclaw/issues/229671) [Bug]: Importing a template after deleting its agent fails with “Session creation lost its initialized database” until restart `bug` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬1
- [#229891](https://github.com/openclaw/openclaw/issues/229891) [Bug]: Code Mode replaces a before_tool_call blockReason on skills_read with a generic error `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229890](https://github.com/openclaw/openclaw/issues/229890) [Bug]: Code Mode prompt recommends skills.read(name, relativePath) in sandboxed sessions, where it always fails `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229821](https://github.com/openclaw/openclaw/issues/229821) Warm cache-busting eviction (#229690) never fires in a continuous tool loop at catalog pricing: thresholds scale with write/read ratio 25 (minDeadChars 120k, ds >= 4) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#229827](https://github.com/openclaw/openclaw/issues/229827) Web Chat loses the draft and pasted text when you recall /stop `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#229903](https://github.com/openclaw/openclaw/issues/229903) Retained restart tests depend on the Linux runner systemd user bus `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#229900](https://github.com/openclaw/openclaw/issues/229900) [Bug]: Images sent while an embedded-runner turn is active are steered in without image blocks `bug` `no-stale` `P1` `clawsweeper:fix-shape-clear` 💬1
- [#229895](https://github.com/openclaw/openclaw/issues/229895) Update failure: requested (2026.12.2) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#229791](https://github.com/openclaw/openclaw/issues/229791) [Bug]: Codex resident catalog repeatedly fails reconciliation for hours after model config hot reload (2026.12.17) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229888](https://github.com/openclaw/openclaw/issues/229888) Update failure: package-update (2026.11.2) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#229881](https://github.com/openclaw/openclaw/issues/229881) Mobile plugin catalog loses its scroll position after returning from a plugin `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#229507](https://github.com/openclaw/openclaw/issues/229507) [Bug]: A config syntax error sends users to `openclaw doctor --fix`, which cannot repair it and never mentions the `.last-good` and `.bak` copies next to the file `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229659](https://github.com/openclaw/openclaw/issues/229659) Slack sends a deleted thread opener to the model with a queued follow-up `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#229627](https://github.com/openclaw/openclaw/issues/229627) [Bug]: Gateway recovery cleanup dry run emits Node FD warnings when the update worker retires SQLite snapshots `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#229764](https://github.com/openclaw/openclaw/issues/229764) [Bug] A bare media model preference can select the wrong Google account `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#229793](https://github.com/openclaw/openclaw/issues/229793) Restoring only the ClawHub lockfile can update skills from the wrong registry `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#229772](https://github.com/openclaw/openclaw/issues/229772) Control UI sidebar can stay on saved sessions after a missed Space release `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#229749](https://github.com/openclaw/openclaw/issues/229749) Control UI can drop “never” from a draft when choosing an SSH machine with /devices `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#229631](https://github.com/openclaw/openclaw/issues/229631) [Bug]: macOS app ships unstripped Swift executables (265 MiB of symbol tables in the universal build) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#229855](https://github.com/openclaw/openclaw/issues/229855) Full reset leaves a broken Windows Gateway login item that blocks recovery `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229846](https://github.com/openclaw/openclaw/issues/229846) [Feature]: Lift sent prompts into a 75% viewport floor and keep scrolled-up readers in place on follow-ups `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#229844](https://github.com/openclaw/openclaw/issues/229844) [Feature]: Idle compaction for claude-cli sessions (keep-warm skips non-embedded runtimes) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#229829](https://github.com/openclaw/openclaw/issues/229829) [Bug]: Matrix: reply to a poll vote is never delivered with threadReplies "always" (thread root is the vote event) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229828](https://github.com/openclaw/openclaw/issues/229828) [Bug]: Control UI shows active Steer button and misleading "can't take it yet" error on non-steerable ACP runtimes `P2` `impact:ux-friction` 💬1
- [#229804](https://github.com/openclaw/openclaw/issues/229804) [Feature]: Telegram: show optional start times and durations per tool call in progress drafts `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#229604](https://github.com/openclaw/openclaw/issues/229604) [Bug]: WhatsApp uses the agent identity emoji for a whitespace-only ackReaction `bug` `bug:behavior` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#229817](https://github.com/openclaw/openclaw/issues/229817) [Bug]: /model <global-default> cannot override channels.modelByChannel wildcard (isDefault clears session override) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229809](https://github.com/openclaw/openclaw/issues/229809) [Bug]: Any non-bundled plugin `before_agent_run` hook makes every claude-cli turn end as failed (generic failure notice replaces the reply) `P1` `impact:session-state` `impact:message-loss` 💬1
- [#229802](https://github.com/openclaw/openclaw/issues/229802) [Feature]: Support Google Live inputAudioTranscription languageCodes and talk.speechLocale fallback on gateway-relay Talk `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#229308](https://github.com/openclaw/openclaw/issues/229308) models list --all returns fewer models than the default list (bundled static catalog omitted) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#229589](https://github.com/openclaw/openclaw/issues/229589) [Bug]: Talk omits the input picker hint when the selected microphone raises NotReadableError `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#229796](https://github.com/openclaw/openclaw/issues/229796) WhatsApp group: delivered non-mention message sometimes never reaches the inbound debounce flush (2/8 on main) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#229790](https://github.com/openclaw/openclaw/issues/229790) [Bug]: Control UI sidebar shows "Run failed:" with no reason after reload `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#229632](https://github.com/openclaw/openclaw/issues/229632) [Bug]: macOS app bundles 123 MiB of @trycua/cua-driver-darwin-* packages that macOS never loads `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229773](https://github.com/openclaw/openclaw/issues/229773) iOS: Starting or stopping Talk on one device affects other iPhones and iPads `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#229782](https://github.com/openclaw/openclaw/issues/229782) [Feature]: Make the agent identity preamble configurable (replace hardcoded "personal assistant") `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#229789](https://github.com/openclaw/openclaw/issues/229789) Update failure: gateway-recovery-verification (2026.12.17) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#229780](https://github.com/openclaw/openclaw/issues/229780) Doctor cron repair: investigate reuse of verified PostgreSQL recovery captures `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1

#### 🔒 Closed Issues
- [#206030](https://github.com/openclaw/openclaw/issues/206030) Post-migration reclamation can't drain migrated transcript backlog (commit checkpoint expired → session DB degraded → channel messages rejected)
- [#226377](https://github.com/openclaw/openclaw/issues/226377) [Bug]: WebChat retries a busy Codex thread for 9 minutes per send with no way to stop the surviving background command
- [#206140](https://github.com/openclaw/openclaw/issues/206140) [Bug]: Session shows as idle while an automation (cron job) is running in it
- [#229102](https://github.com/openclaw/openclaw/issues/229102) [Bug]: clean Gateway startup emits four MaxListenersExceededWarning messages when cold archive preparation pipes child stderr
- [#228328](https://github.com/openclaw/openclaw/issues/228328) [Bug]: Session-controller claim release has no timeout — an abandoned run wedges mailbox.claim permanently
- [#227551](https://github.com/openclaw/openclaw/issues/227551) 2026.12.15: per-agent tools.deny no longer removes MCP tools
- [#168110](https://github.com/openclaw/openclaw/issues/168110) device-pair: /pair approve approves node-role pairing requests that device.pair.approve denies for operator.pairing-only callers
- [#217553](https://github.com/openclaw/openclaw/issues/217553) Control UI release build exceeds the fixed CSS gzip budget
- [#142241](https://github.com/openclaw/openclaw/issues/142241) [Bug]: gateway install rejects Home Manager-managed symlinked systemd drop-ins
- [#229975](https://github.com/openclaw/openclaw/issues/229975) SQLite planner statistics test fails after a deferred WAL pass
- [#229965](https://github.com/openclaw/openclaw/issues/229965) [Bug]: Scheduled main architecture check fails on chat-installed web search setup
- [#171669](https://github.com/openclaw/openclaw/issues/171669) openshell: mirror sync copies and deletes nested .git despite documented .git exclusion
- [#168133](https://github.com/openclaw/openclaw/issues/168133) exec: unquoted vertical tab, form feed, or CR before # hides chained commands from allowlist and control-command guard
- [#144164](https://github.com/openclaw/openclaw/issues/144164) Bug: web_search never forwards sandboxed to provider resolution, so the sandboxed trust filter is a no-op
- [#222052](https://github.com/openclaw/openclaw/issues/222052) Repeated title-only session searches rescan the same visible conversations
- [#229946](https://github.com/openclaw/openclaw/issues/229946) [Bug]: Scheduled dependency check rejects two TUI image-paste exports
- [#222434](https://github.com/openclaw/openclaw/issues/222434) Update failure: requested (2026.12.1)
- [#215959](https://github.com/openclaw/openclaw/issues/215959) Update failure: requested (2026.12.1)
- [#229908](https://github.com/openclaw/openclaw/issues/229908) Weekly rate-limit reply test depends on the current time
- [#212142](https://github.com/openclaw/openclaw/issues/212142) [Bug]: sessions_spawn always fails from browser Talk delegated turns ("Operator subagent spawn requires its current Gateway binding") while the Gateway socket is live
- [#229878](https://github.com/openclaw/openclaw/issues/229878) Keyboard focus is lost after removing a ClawHub plugin from Settings
- [#229870](https://github.com/openclaw/openclaw/issues/229870) [Bug]: Knip flags the Android live camera script as unused
- [#229866](https://github.com/openclaw/openclaw/issues/229866) [Bug]: Dependency checks fail on unused TUI emoji exports
- [#216930](https://github.com/openclaw/openclaw/issues/216930) Android: Gateway Settings recommends pairing again even when the profile role rules out admin access
- [#229214](https://github.com/openclaw/openclaw/issues/229214) [Bug]: Slack Agent View DM roots share a session when the Messages probe returns static_prompts_configured
- [#229854](https://github.com/openclaw/openclaw/issues/229854) [Bug]: tool_search rejects a batch call when the model repeats the entry limit at the top level
- [#229953](https://github.com/openclaw/openclaw/issues/229953) [Bug]: Cron sends an extra alert to the global webhook when the job uses its report webhook for failures
- [#230003](https://github.com/openclaw/openclaw/issues/230003) Control UI E2E rejects valid native recovery guidance after reload
- [#229678](https://github.com/openclaw/openclaw/issues/229678) [Bug]: Deleting an agent named by the worker-messages startup option silently breaks the next Gateway start
- [#210129](https://github.com/openclaw/openclaw/issues/210129) Let agents publish PRs as the requesting person through My GitHub
- [#229492](https://github.com/openclaw/openclaw/issues/229492) [Bug]: Chat model picker shows Default model during an uncached catalog retry
- [#229756](https://github.com/openclaw/openclaw/issues/229756) [Bug]: OpenClaw ID member browsers land on the owner's main session and get 'Session "agent:main:main" was not found'
- [#229675](https://github.com/openclaw/openclaw/issues/229675) [Docs Bug]: Templates CLI page says a local project both works online and requires stopping the Gateway
- [#229915](https://github.com/openclaw/openclaw/issues/229915) Rollback test expects a generic failure code for recognized Doctor diagnostics
- [#229827](https://github.com/openclaw/openclaw/issues/229827) Web Chat loses the draft and pasted text when you recall /stop
- [#229903](https://github.com/openclaw/openclaw/issues/229903) Retained restart tests depend on the Linux runner systemd user bus
- [#227407](https://github.com/openclaw/openclaw/issues/227407) [Bug]: A second config write cancels a deferred Gateway restart, but later writes still say a restart is coming
- [#212546](https://github.com/openclaw/openclaw/issues/212546) [Bug]: Meeting realtime voice stops at exactly 30:00 and is never renewed (GPT-Live session TTL closes the bridge; meeting engine treats the close as terminal)
- [#229507](https://github.com/openclaw/openclaw/issues/229507) [Bug]: A config syntax error sends users to `openclaw doctor --fix`, which cannot repair it and never mentions the `.last-good` and `.bak` copies next to the file
- [#229659](https://github.com/openclaw/openclaw/issues/229659) Slack sends a deleted thread opener to the model with a queued follow-up
- [#229627](https://github.com/openclaw/openclaw/issues/229627) [Bug]: Gateway recovery cleanup dry run emits Node FD warnings when the update worker retires SQLite snapshots
- [#229764](https://github.com/openclaw/openclaw/issues/229764) [Bug] A bare media model preference can select the wrong Google account
- [#229793](https://github.com/openclaw/openclaw/issues/229793) Restoring only the ClawHub lockfile can update skills from the wrong registry
- [#229749](https://github.com/openclaw/openclaw/issues/229749) Control UI can drop “never” from a draft when choosing an SSH machine with /devices
- [#227849](https://github.com/openclaw/openclaw/issues/227849) [Bug]: Session observer flushes stale streamed drafts after visible terminal replies
- [#203937](https://github.com/openclaw/openclaw/issues/203937) update: a Gateway restart during preparation is reported as package-install-failed
- [#229828](https://github.com/openclaw/openclaw/issues/229828) [Bug]: Control UI shows active Steer button and misleading "can't take it yet" error on non-steerable ACP runtimes
- [#200026](https://github.com/openclaw/openclaw/issues/200026) [Bug]: source CLI refuses its first build on systemd 239 after a native missing-unit reply
- [#229604](https://github.com/openclaw/openclaw/issues/229604) [Bug]: WhatsApp uses the agent identity emoji for a whitespace-only ackReaction
- [#229809](https://github.com/openclaw/openclaw/issues/229809) [Bug]: Any non-bundled plugin `before_agent_run` hook makes every claude-cli turn end as failed (generic failure notice replaces the reply)
- [#229308](https://github.com/openclaw/openclaw/issues/229308) models list --all returns fewer models than the default list (bundled static catalog omitted)
- [#229589](https://github.com/openclaw/openclaw/issues/229589) [Bug]: Talk omits the input picker hint when the selected microphone raises NotReadableError
- [#229632](https://github.com/openclaw/openclaw/issues/229632) [Bug]: macOS app bundles 123 MiB of @trycua/cua-driver-darwin-* packages that macOS never loads
- [#229773](https://github.com/openclaw/openclaw/issues/229773) iOS: Starting or stopping Talk on one device affects other iPhones and iPads

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 275,253 · **Open issues:** 58,215 · **Last push:** <1h ago

On December 21, 2026, Hermes Agent released version canary.20261221T065238Z-v1.0.8, introducing updates and optimizations. Notably, several important pull requests were merged, including a performance fix that reduces disk commits before model calls and a crucial bug fix that ensures a watched chat retries after a provider 502 error in under a second. Among the newly opened issues, notable concerns were raised regarding the connector downloads rejecting files with non-NFC names, which could impact usability on macOS. Overall, the updates reflect ongoing improvements and responsiveness to user feedback.

#### 🚀 New Releases
- [canary.20261221T065238Z-v1.0.8](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261221T065238Z-v1.0.8) Hermes Agent canary canary.20261221T065238Z-v1.0.8

#### ✅ Merged PRs
- [#174234](https://github.com/NousResearch/hermes-agent/pull/174234) fix(ci): blob-size never lazily fetches; disk only for blobs a partial clone lacks
- [#174314](https://github.com/NousResearch/hermes-agent/pull/174314) test(gateway): batched completions open the batch window only after both arrive
- [#174163](https://github.com/NousResearch/hermes-agent/pull/174163) evals: first-token overhead harness (Hermes vs direct replay, per surface)
- [#174268](https://github.com/NousResearch/hermes-agent/pull/174268) fix(fast): Fast stays on for a provider: openai chat after its first reply
- [#174274](https://github.com/NousResearch/hermes-agent/pull/174274) perf(gateway): turns end without waiting out a 50 ms stream-drain tick
- [#174206](https://github.com/NousResearch/hermes-agent/pull/174206) A watched chat retries a provider 502 in under a second instead of waiting 60 s
- [#174241](https://github.com/NousResearch/hermes-agent/pull/174241) perf(gateway): one fewer disk commit before every turn's model call

#### 🐛 New Issues
- [#174360](https://github.com/NousResearch/hermes-agent/issues/174360) [Bug]: connector downloads refuse files whose names are not NFC (macOS NFD Korean names → FILE_NOT_ALLOWED) `type/bug` `comp/tools` `P2` `os/macos` 💬3
- [#174218](https://github.com/NousResearch/hermes-agent/issues/174218) [Bug]: After compaction, text quoted inside a tool result is re-inserted as a new user message (and replayed at every later compaction) `type/security` `comp/agent` `P3` `area/sessions` 💬1
- [#174380](https://github.com/NousResearch/hermes-agent/issues/174380) fix(gateway): await a launchd job under another label instead of starting a second gateway `type/bug` `comp/cli` `comp/gateway` `P3` 💬1
- [#174353](https://github.com/NousResearch/hermes-agent/issues/174353) Desktop: interim assistant text still wiped at message.complete when the text shares a message with a tool call `type/bug` `P2` `comp/desktop` `area/streaming` 💬1
- [#174371](https://github.com/NousResearch/hermes-agent/issues/174371) [Bug]: Cron run sessions stay "In progress" in Conduit's Sessions tab after the run ends `type/bug` `comp/gateway` `P2` `area/sessions` 💬1
- [#174363](https://github.com/NousResearch/hermes-agent/issues/174363) Docs and hermes-agent skill show MCP tool names as mcp_<server>_<tool>, the code registers mcp__<server>__<tool> `type/docs` `comp/tools` `tool/skills` `tool/mcp` 💬1
- [#174418](https://github.com/NousResearch/hermes-agent/issues/174418) Kanban dispatcher can spawn a ready card to a profile other than its assignee `type/bug` `comp/cron` `comp/plugins` `P2`
- [#174419](https://github.com/NousResearch/hermes-agent/issues/174419) Kanban max_in_progress: 5 exceeded - a dispatch pass spawned past the cap (6 ran at once) `type/bug` `comp/cron` `comp/plugins` `P2`
- [#174404](https://github.com/NousResearch/hermes-agent/issues/174404) [Bug]: Desktop: sidebar session highlight stays stuck on stale session after turn truncation (persists across restart) `type/bug` `P3` `comp/desktop` `desktop/sessions`
- [#174390](https://github.com/NousResearch/hermes-agent/issues/174390) pm: _read_site_packages_distributions re-scans all installed distributions once per workspace member on every CLI launch (~19.5 s of a 22.7 s command) `type/perf` `P2`
- [#174389](https://github.com/NousResearch/hermes-agent/issues/174389) Desktop: every turn starts on a 429-ing fallback model instead of the session's selected model (fallback notice repeats) `type/bug` `area/config` `P2` `comp/desktop`
- [#174387](https://github.com/NousResearch/hermes-agent/issues/174387) [Bug]: Hermes Mobile (iPadOS) — app renders but all buttons are unresponsive on iPad mini (A17 Pro), App Store build `type/bug` `P2`
- [#174384](https://github.com/NousResearch/hermes-agent/issues/174384) Slash-command output renders as a non-collapsible block pinned to the transcript bottom, with audit-first feedback shape `type/bug` `tool/memory` `P2` `comp/desktop`
- [#174366](https://github.com/NousResearch/hermes-agent/issues/174366) [Bug]: Status bar silently accepts changes to administrator-managed approvals.mode `type/bug` `area/config` `P2` `comp/desktop`

#### 🔒 Closed Issues
- [#174363](https://github.com/NousResearch/hermes-agent/issues/174363) Docs and hermes-agent skill show MCP tool names as mcp_<server>_<tool>, the code registers mcp__<server>__<tool>
- [#94276](https://github.com/NousResearch/hermes-agent/issues/94276) apps/shared tests never run in CI: its check script skips them

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,302 · **Open issues:** 13,735 · **Last push:** <1h ago

On December 22, 2026, vLLM did not release any new versions, but several important pull requests were merged. Notable features included the implementation of Expert LoRA for Humming MoE experts and enhancements for sparse decoding capabilities, notably supporting up to 32 query heads on SM90 hardware. Bug fixes addressed issues with the Mistral 5 MTP model's handling of pre-attention residuals and memory usage boundaries for fastsafetensors within the fit planner. Among the new issues, the bug concerning `BaseThinkingReasoningParser.extract_reasoning_streaming()` which incorrectly deletes literal `<think>` tags drew significant attention, garnering six comments.

#### ✅ Merged PRs
- [#71003](https://github.com/vllm-project/vllm/pull/71003) [Feature][LoRA][MoE] Expert LoRA for Humming MoE experts
- [#76185](https://github.com/vllm-project/vllm/pull/76185) [RL][AuxOutput] Drain pending object-store writes on pause, sleep, and checkpoint
- [#71811](https://github.com/vllm-project/vllm/pull/71811) [Perf] Add native sparse decode for 8, 16, and 32 query heads on SM90
- [#75718](https://github.com/vllm-project/vllm/pull/75718) [Bugfix][Spec Decode] Mistral 5 MTP: feed the shortcut MoE the pre-attention residual
- [#55985](https://github.com/vllm-project/vllm/pull/55985) [Model Loader] Bound fastsafetensors peak memory with the fit planner
- [#71315](https://github.com/vllm-project/vllm/pull/71315) [ROCm][Model] Ergo on MI300X: Model enablement and Recipe
- [#76609](https://github.com/vllm-project/vllm/pull/76609) [Bugfix][Test] Fix fake kernel in Kimi K3 MLA input quant test
- [#76128](https://github.com/vllm-project/vllm/pull/76128) [RL][Model Loader] Allow partial direct-reload weight updates
- [#76218](https://github.com/vllm-project/vllm/pull/76218) [Bugfix][Multimodal] Normalize Cohere ASR audio input to mono
- [#73539](https://github.com/vllm-project/vllm/pull/73539) [XPU][Bugfix] Fix FlashAttnMLA spec decoding by enabling uniform multi-token paged decode
- [#76171](https://github.com/vllm-project/vllm/pull/76171) [Bugfix][KV Offload] Report failed secondary store submissions
- [#70562](https://github.com/vllm-project/vllm/pull/70562) [KV Connector][Mooncake] Make Store configuration and initialization extensible
- [#70650](https://github.com/vllm-project/vllm/pull/70650) [KV Connector][Mooncake] Fix rank-local transfers for multi-component KV caches
- [#76110](https://github.com/vllm-project/vllm/pull/76110) [Quantization][Humming] Support QuantizedActivation fusion for Humming linears and Qwen3.5 norms
- [#75498](https://github.com/vllm-project/vllm/pull/75498) [Bugfix][vLLM IR] Fall back to native RoPE for CPU queries on CUDA
- [#75083](https://github.com/vllm-project/vllm/pull/75083) [Tests] Add the DecodeNumerics harness: bound a specialized decode by its declared arithmetic, not a hand-picked tolerance
- [#66779](https://github.com/vllm-project/vllm/pull/66779) [TPU] Support vllm_jax backend resolution and drop stale tpu-inference pin
- [#75371](https://github.com/vllm-project/vllm/pull/75371) [CI] Install the EFA userspace in the CUDA 13 test image
- [#67368](https://github.com/vllm-project/vllm/pull/67368) [ROCm][Perf][DSv4.1] Compute the indexer head weights inside the MXFP4 Q quant launch
- [#65240](https://github.com/vllm-project/vllm/pull/65240) [Quantization][MoE] Keep MXFP4 expert scales compressed on B12X
- [#76479](https://github.com/vllm-project/vllm/pull/76479) [Kernel] Declare each linear kernel's --linear-backend on the kernel class
- [#74510](https://github.com/vllm-project/vllm/pull/74510) [Model] Support compressed-tensors Ergo checkpoints (RedHatAI/Ergo-NVFP4)
- [#74770](https://github.com/vllm-project/vllm/pull/74770) [HiSparse][Qwen4Exp] Give QSA kernels the standard paged inputs under HiSparse
- [#70218](https://github.com/vllm-project/vllm/pull/70218) [CI/Build] Stamp the vLLM version into the cached vllm-rs instead of relinking
- [#65233](https://github.com/vllm-project/vllm/pull/65233) [Bugfix][MoE] Use the prepared b12x API for compact N64 W4A8 MXFP4 experts

#### 🐛 New Issues
- [#76104](https://github.com/vllm-project/vllm/issues/76104) [Bug]: `BaseThinkingReasoningParser.extract_reasoning_streaming()` deletes literal `<think>`/`</think>` in post-reasoning content and misroutes post-reasoning text back into `reasoning` `bug` `tool-calling` 💬6
- [#76213](https://github.com/vllm-project/vllm/issues/76213) [Bug]: Qwen4-style templates (prefilled `<think>` in the prompt) silently lose all reasoning in the Python parser path `tool-calling` `qwen` 💬5
- [#76426](https://github.com/vllm-project/vllm/issues/76426) [Bug]: Lazy SimpleCPUOffload copies blocks forever on an idle engine since #74537 💬4
- [#76149](https://github.com/vllm-project/vllm/issues/76149) [RFC]: Report layerwise KV load failures by cache group for running requests 💬4
- [#76109](https://github.com/vllm-project/vllm/issues/76109) [Bug]: Aux output top-k logprobs and hidden states skip compute_logits, so they are wrong for MiMo, Step-3.5 and Kimi-K3 `kimi` 💬4
- [#76585](https://github.com/vllm-project/vllm/issues/76585) [Bug][Spec Decode] DFlash2 acceptance falls from ~61% to ~15% at alternating 1,088-token blocks on Qwen4-35B-A3B (single A40) `qwen` 💬3
- [#76419](https://github.com/vllm-project/vllm/issues/76419) [Bug] apply_min_p: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access 💬3
- [#76249](https://github.com/vllm-project/vllm/issues/76249) [Bug]: MultiConnector offloads KV from a sibling connector's failed synchronous load, and later requests load it 💬3
- [#76303](https://github.com/vllm-project/vllm/issues/76303) [Bug]: DFlash draft with compressed-tensors Hadamard transform gets 0% acceptance - draft quant config never receives `packed_modules_mapping` `bug` `quantization` 💬3
- [#76211](https://github.com/vllm-project/vllm/issues/76211) [Feature]: Let EAGLE-3 drafts merge the target's multimodal embeddings (Eagle3LlamaForCausalLM ignores them) `speculative-decoding` `multi-modality` `quantization` 💬3
- [#76254](https://github.com/vllm-project/vllm/issues/76254) [RFC]: NemoChonk-Nano on AMD GPUs (MI355X, Radeon AI PRO R9700, Strix Halo): plan and tracking `rocm` `RFC` `quantization` 💬2
- [#76347](https://github.com/vllm-project/vllm/issues/76347) [Bug] _gemma_fused_add_rmsnorm (MiniMax-M3, minimax_m3/amd) silently mis-computes with a non-contiguous weight: x/residual strides are plumbed but the weight is loaded flat `rocm` `minimax` 💬2
- [#76568](https://github.com/vllm-project/vllm/issues/76568) [Bug]: `muse_glimmer` tool parser returns numbers, booleans and null for parameters declared as `type: string` `tool-calling` 💬2
- [#76357](https://github.com/vllm-project/vllm/issues/76357) [Bug] _dcp_a2a_unpack_combine ignores the last-dim stride of recv_buffer — silently misreads strided buffers into attention output and LSE 💬2
- [#76169](https://github.com/vllm-project/vllm/issues/76169) [Bug]: thinking_token_budget silently fails for Mistral/Tekken models because ReasoningConfig.initialize_token_ids encodes [THINK]/[/THINK] into BPE subwords instead of special token IDs `tool-calling` `mistral` 💬2
- [#76298](https://github.com/vllm-project/vllm/issues/76298) [Bug] recompute_w_u_fwd (KDA chunk path, kimi_k3 nvidia/amd + glm5next copies) silently computes wrong results for non-contiguous k / v / gk / beta / A (flat-offset loads, no stride checks); gk=None crashes kernel compilation despite the Optional signature `rocm` `nvidia` `kimi` `glm` 💬2
- [#76139](https://github.com/vllm-project/vllm/issues/76139) [Bug]: TieringOffloadingManager lacks rollback when SecondaryTierManager.submit_store() raises `bug` 💬2
- [#76429](https://github.com/vllm-project/vllm/issues/76429) [Bug][Kernel] missing empty-tensor guards in 8 model-vendored triton kernels — IMA on zero-size inputs (trace_replay, inkling/dsv4/amd ops, etc.) `rocm` `deepseek` `inkling` 💬2
- [#76423](https://github.com/vllm-project/vllm/issues/76423) [Bug] _localize_aiter_prefill_topk: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access `rocm` 💬2
- [#76115](https://github.com/vllm-project/vllm/issues/76115) [Bug]: GLM-5.3-Flash on gfx942 (MI300X): an indexer query component that rounds to -0 silently drops its head from the pool scores `rocm` `quantization` `glm` 💬2
- [#76386](https://github.com/vllm-project/vllm/issues/76386) [Bug] layer_norm_gated_fwd: zero stride handling — gated LayerNorm writes 8192 cells outside tensor rows on strided input 💬2
- [#76408](https://github.com/vllm-project/vllm/issues/76408) [Bug] triton_convert_req_index_to_global_index: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access 💬2
- [#76406](https://github.com/vllm-project/vllm/issues/76406) [Bug] recompute_w_u_fwd: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access 💬2
- [#76421](https://github.com/vllm-project/vllm/issues/76421) [Bug] chunk_scaled_dot_kkt_fwd: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access 💬2
- [#76326](https://github.com/vllm-project/vllm/issues/76326) [Bug] gumbel_sample / apply_temperature: temperature/seed strides ignored and expanded_idx_mapping has no upper bound — silent wrong sampling and out-of-bounds cache writes 💬2
- [#76362](https://github.com/vllm-project/vllm/issues/76362) [Bug] _remap_compact_topk: candidate slot values are not bounds-checked — slot//BLOCK gathers positions out of bounds and the garbage start is written back in place 💬2
- [#76332](https://github.com/vllm-project/vllm/issues/76332) [Bug] apply_logit_bias uses logit_bias/stop/allowed token ids as unvalidated logits offsets — out-of-range ids write into the next request's row 💬2
- [#76288](https://github.com/vllm-project/vllm/issues/76288) [Bug] moe_lora_align_block_size writes sorted_token_ids assuming contiguity / step-1 layout 💬2
- [#76280](https://github.com/vllm-project/vllm/issues/76280) [RFC]: Multi-group shared-prefix attention in V1 for batched scoring and parallel sampling 💬2
- [#76283](https://github.com/vllm-project/vllm/issues/76283) [Bug] Zero-size last dim SIGFPEs (exit 136) in ten norm/quantization launchers — numel()/hidden_size division with no zero guard `quantization` 💬2
- [#76215](https://github.com/vllm-project/vllm/issues/76215) [Bug]: Retrying a failed disk reload can silently skip the in-checkpoint MTP draft 💬2
- [#76194](https://github.com/vllm-project/vllm/issues/76194) [Bug]: zero-valued model config fields crash model initialization with ZeroDivisionError `bug` 💬2
- [#76108](https://github.com/vllm-project/vllm/issues/76108) [Bug]: `topk_softmax` and `topk_sigmoid` crash with CUDA launch error (`PDL topkGating launch failed: invalid argument`) on empty batches (`num_tokens == 0`) `bug` 💬2
- [#76632](https://github.com/vllm-project/vllm/issues/76632) [Performance]: Precompute static KV block copy plan in copy_kv_cache_blocks_inplace 💬1
- [#76608](https://github.com/vllm-project/vllm/issues/76608) [Bug]: `vllm-shm-object-storage` tests fail on macOS 💬1
- [#76415](https://github.com/vllm-project/vllm/issues/76415) [Bug] apply_temperature: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access 💬1
- [#76404](https://github.com/vllm-project/vllm/issues/76404) [Bug] prepare_sparse_mla_safe_lengths: transposed (column-major) input views are silently mis-read — no stride/layout validation 💬1
- [#76320](https://github.com/vllm-project/vllm/issues/76320) [Bug] stage_prefill_pages (step5 sparse prefill staging) does no page-id validation: out-of-range ids silently stage zero/garbage pages, negative/far ids CUDA IMA 💬1
- [#76456](https://github.com/vllm-project/vllm/issues/76456) [RFC] Key-based linear kernel dispatch: `init_linear_kernel(weight_key, activation_key, layer)` `RFC` `quantization` 💬1
- [#76398](https://github.com/vllm-project/vllm/issues/76398) [Bug] dflash2_grouped_conv_impl: transposed (column-major) input views are silently mis-read — no stride/layout validation 💬1
- [#76403](https://github.com/vllm-project/vllm/issues/76403) [Bug] rmsnorm_nw: transposed (column-major) input views are silently mis-read — no stride/layout validation 💬1
- [#76402](https://github.com/vllm-project/vllm/issues/76402) [Bug] rmsnorm_gelu: transposed (column-major) input views are silently mis-read — no stride/layout validation 💬1
- [#76395](https://github.com/vllm-project/vllm/issues/76395) [Bug] as_fp32_logits: contiguity/extent asserts miss one tensor — sparse indexer logits read past shrunken columns 💬1
- [#76358](https://github.com/vllm-project/vllm/issues/76358) [Bug] expand_pools_and_append_tail (GLM-5.3 indexer): pool_ids/seq_lens consumed flat with zero stride handling — strided views silently corrupt the expanded id stream `glm` 💬1
- [#76324](https://github.com/vllm-project/vllm/issues/76324) [Bug] build_prefill_topk_ragged_indices trusts block_table width/ids: short tables silently compute slots from the wrong page, garbage page ids propagate into ragged indices 💬1
- [#76509](https://github.com/vllm-project/vllm/issues/76509) [Feature]: Count prefill tokens scheduled for bounded prefix replay `feature request` 💬1
- [#76418](https://github.com/vllm-project/vllm/issues/76418) [Bug] generate_sparse_seqlen_triton: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access 💬1
- [#76417](https://github.com/vllm-project/vllm/issues/76417) [Bug] swiglustep_and_mul_triton: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access 💬1
- [#76393](https://github.com/vllm-project/vllm/issues/76393) [Bug] dflash2_score_edges_impl: three .contiguous() calls still miss one tensor — column extent reads past it 💬1
- [#76314](https://github.com/vllm-project/vllm/issues/76314) [Bug] context_attention_fwd (v1 triton paged prefill) does no block-table validation: short b_loc rows silently corrupt output, unchecked page ids read out of bounds / CUDA IMA 💬1
- [#76304](https://github.com/vllm-project/vllm/issues/76304) [Bug] _fused_kda_gate_beta (Kimi-K3 KDA decode gate) silently misreads non-contiguous dt_bias / A_log (flat 1-D loads while raw_g/raw_beta strides are asserted and plumbed) `kimi` 💬1
- [#76397](https://github.com/vllm-project/vllm/issues/76397) [Bug] ep_gather: transposed (column-major) input views are silently mis-read — no stride/layout validation 💬1
- [#76384](https://github.com/vllm-project/vllm/issues/76384) [Bug] gather_draft_sampled: all six tensor arguments assumed contiguous — draft sampling gathers wrong tokens on strided inputs 💬1
- [#76319](https://github.com/vllm-project/vllm/issues/76319) [Bug] chunk_kda_scaled_dot_kkt_fwd silently misreads strided q/k/gk/beta/cu_seqlens (FLA-vendored KDA chunk, 3 copies) 💬1
- [#76340](https://github.com/vllm-project/vllm/issues/76340) [Bug] prepare_input_buffers: idx_mapping values are used as unbounded offsets — out-of-range reads flow into the next draft tokens 💬1
- [#76294](https://github.com/vllm-project/vllm/issues/76294) [Bug] vendored flash_linear_attention ops (GDN path) silently miscompute for non-contiguous inputs and strided cu_seqlens (raw flat-offset loads in 7+ files, zero validation) 💬1
- [#76389](https://github.com/vllm-project/vllm/issues/76389) [Bug] fused_sconv: contiguity asserts miss one tensor; strided/short inputs crash sparse-conv (stride counterpart of the V113 candidate) 💬1
- [#76367](https://github.com/vllm-project/vllm/issues/76367) [Bug] apply_min_p: expanded_idx_mapping values gather min_p rows without bounds — a garbage threshold silently corrupts the sampled distribution 💬1
- [#76359](https://github.com/vllm-project/vllm/issues/76359) [Bug] masked_moe_sum assumes contiguous input/output — strided views are silently misread and strided caller-provided outputs get neighboring columns clobbered 💬1
- [#76290](https://github.com/vllm-project/vllm/issues/76290) [Bug] vllm.models.inkling.ops.mm_towers (dmel_embed_sum_norm / rmsnorm_gelu) ignore strides of the weight tensors — silent wrong output on strided views `inkling` 💬1
- [#76339](https://github.com/vllm-project/vllm/issues/76339) [Bug] cache_inputs: idx_mapping values index the cached buffers without bounds — out-of-range rows written past the tensors 💬1
- [#76289](https://github.com/vllm-project/vllm/issues/76289) [Bug] vllm.models.inkling.ops.sink_silu_mul_epilogue ignores strides of the 1-D per-expert alphas/ratios tensors — silent wrong output on strided views `inkling` 💬1
- [#76519](https://github.com/vllm-project/vllm/issues/76519) [Bug]: sparse_nccl weight updates silently corrupt MoE expert weights with the default Hopper MoE backend (FlashInfer CuTe-DSL); the repacked-backend refusal only runs with use_load_plan `rl` `quantization` 💬1
- [#76372](https://github.com/vllm-project/vllm/issues/76372) [Bug] generate_sparse_seqlen_triton: cu_query_lens values bound the store window (OOB write past out) and seq_lens extent is never validated (OOB read) 💬1
- [#76345](https://github.com/vllm-project/vllm/issues/76345) [Bug] Spec-decode AR family (dflash / standalone_ar / target_dependent_ar / multi_module_mtp): prepare/update kernels consume idx_mapping, num_rejected and last_token_indices without bounds — OOB reads/writes and silent cross-request corruption `structured-output` 💬1
- [#76348](https://github.com/vllm-project/vllm/issues/76348) [Bug] attn_res (Kimi-K3): norm/qk/output-norm weights are consumed at hidden_size extent with no shape validation — short weights silently read out of bounds into the attention-softmax output `kimi` 💬1
- [#76338](https://github.com/vllm-project/vllm/issues/76338) [Bug] pad_trailing_draft_slots writes past the slot_mappings tensor — last_token_indices / query_start_loc consumed without bounds 💬1
- [#76322](https://github.com/vllm-project/vllm/issues/76322) [Bug] triton_reshape_and_cache_flash: no slot upper bound (silent OOB write past the pool, same face as the CUDA kernel), slot_mapping/key strides not plumbed 💬1
- [#76425](https://github.com/vllm-project/vllm/issues/76425) [Bug] compute_token_to_req_indices: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access 💬1
- [#76424](https://github.com/vllm-project/vllm/issues/76424) [Bug] _remap_compact_topk: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access 💬1
- [#76379](https://github.com/vllm-project/vllm/issues/76379) [Bug] beam_qk_norm_rope: rope positions index cos_sin_cache unclamped (and KV-cache slots only guard negatives) — poisoned q/k and out-of-bounds cache writes 💬1
- [#76309](https://github.com/vllm-project/vllm/issues/76309) [Bug] fused_sconv (inkling) silently misreads non-contiguous `positions`: kernel loads positions/seq_idx/slot_mapping/query_start with flat offsets and the wrapper validates only x/cache `inkling` 💬1
- [#76293](https://github.com/vllm-project/vllm/issues/76293) [Bug] fused_eh_norm (MTP input fusion, deepseek_v32 / glm5next) silently misreads non-contiguous enorm_w / hnorm_w (flat weight loads while activations get strides) `deepseek` `glm` 💬1
- [#76378](https://github.com/vllm-project/vllm/issues/76378) [Bug] qkvr_prep _run_tiled_q: block-table lookup driven by unvalidated request/position values — cache pool reads and writes past the conv cache 💬1
- [#76405](https://github.com/vllm-project/vllm/issues/76405) [Bug] fused_embed_norm: transposed (column-major) input views are silently mis-read — no stride/layout validation 💬1
- [#76387](https://github.com/vllm-project/vllm/issues/76387) [Bug] expand_pools_and_append_tail: strided seq_lens read at wrong offsets — pool expansion silently wrong (stride counterpart of the V81 value-validation defect) 💬1
- [#76344](https://github.com/vllm-project/vllm/issues/76344) [Bug] _apply_grammar_bitmask_kernel: mapping entries consumed as cu_num_logits row index without bounds — grammar bans written to out-of-range logits rows `structured-output` 💬1
- [#76365](https://github.com/vllm-project/vllm/issues/76365) [Bug] ep_gather: input_index row offsets are not bounds-checked — out-of-range rows are silently summed into the MoE output 💬1
- [#76335](https://github.com/vllm-project/vllm/issues/76335) [Bug] _compact_sampling_mask_kernel uses cu_num_logits as an unvalidated source-row index — out-of-range rows silently feed the sampling mask 💬1
- [#76334](https://github.com/vllm-project/vllm/issues/76334) [Bug] get_prompt_logprobs_token_ids: num_computed_tokens is used as an unvalidated read offset into all_token_ids 💬1
- [#76325](https://github.com/vllm-project/vllm/issues/76325) [Bug] apply_top_k_top_p_triton silently reads wrong per-row k/p values for non-contiguous k/p tensors (strides ignored) 💬1
- [#76307](https://github.com/vllm-project/vllm/issues/76307) [Bug] fused_mtp_input (Kimi-K3 MTP input prep) silently misreads non-contiguous enorm/hnorm weights, inputs_embeds and positions `kimi` 💬1
- [#76299](https://github.com/vllm-project/vllm/issues/76299) [Bug]: concat_mla_q accepts nope_dim != 512 (silently miswriting nope_dim=1024, failing on 0) and omits vector-alignment checks on strided views 💬1
- [#76342](https://github.com/vllm-project/vllm/issues/76342) [Bug] ReplaySSM output-only decode: write_pos consumed unclamped (cache appends past max_cache_len) and state_batch_indices without an upper bound — OOB reads/writes across 4 buffers 💬1
- [#76317](https://github.com/vllm-project/vllm/issues/76317) [Bug] triton prefill kernels: grid is sized from the caller-supplied max_input_len; underreporting silently skips query rows (output rows left unwritten) 💬1
- [#76308](https://github.com/vllm-project/vllm/issues/76308) [Bug] rmsnorm_nw (mHC weight-free RMSNorm) silently misreads non-contiguous x: same-shape reshape() keeps the view while the kernel loads columns flat 💬1
- [#76422](https://github.com/vllm-project/vllm/issues/76422) [Bug] _globalize_recv_topk_idx: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access 💬1
- [#76390](https://github.com/vllm-project/vllm/issues/76390) [Bug] FLA varlen kernels: stride-blind flat addressing crashes on strided or shape-inconsistent inputs (7 more kernels, 14 files) 💬1
- [#76388](https://github.com/vllm-project/vllm/issues/76388) [Bug] apply_logit_bias: strided or shape-inconsistent tensors crash logit-bias application (no contiguity/extent validation) 💬1
- [#76383](https://github.com/vllm-project/vllm/issues/76383) [Bug] merge_attn_states: suffix_output addressed with prefix strides (and contiguous token-stride assumed) — corrupted merge on strided attention states 💬1
- [#76385](https://github.com/vllm-project/vllm/issues/76385) [Bug] plan_replayssm_decode: strided planning tensors write ring-buffer state outside their rows 💬1
- [#76380](https://github.com/vllm-project/vllm/issues/76380) [Bug] remap_topk_to_local: expert ids are clamped only on the negative side — out-of-range ids read past expert_map and silently route to expert 0 💬1
- [#76374](https://github.com/vllm-project/vllm/issues/76374) [Bug] DASH attention (unlimited-ocr): slots negative values silently wrap to the last cache page; block_table page ids and seq_lens unvalidated in paged_dash_decode 💬1
- [#76373](https://github.com/vllm-project/vllm/issues/76373) [Bug] input_batch metadata kernels (expand_idx_mapping / get_num_sampled_and_rejected) flat-index their 1-D inputs — strided views silently corrupt sampling metadata 💬1
- [#76363](https://github.com/vllm-project/vllm/issues/76363) [Bug] dsv4_topk assumes contiguous gating_output/correction_bias/input_ids — strided or transposed views silently flip the expert routing decision 💬1
- [#76360](https://github.com/vllm-project/vllm/issues/76360) [Bug] merge_attn_states ignores the head_size-dim stride of output and the attention inputs — strided output views are written at wrong columns, clobbering caller memory 💬1
- [#76354](https://github.com/vllm-project/vllm/issues/76354) [Bug] swiglustep_and_mul_triton ignores column strides — silently misreads strided inputs and writes clobber neighboring columns of a strided caller-provided output 💬1
- [#76341](https://github.com/vllm-project/vllm/issues/76341) [Bug] _prepare_input_hidden_states_and_embeddings_kernel: reprefill loop endpoint and copy window consumed without bounds — OOB sweeps, backward cache-row reads, missing idx_mapping <0 skip 💬1
- [#76333](https://github.com/vllm-project/vllm/issues/76333) [Bug] XPress argmax kernels ignore strides: blk writes land outside the view, base/cand column strides silently change the drafted token 💬1
- [#76315](https://github.com/vllm-project/vllm/issues/76315) [Bug] context_attention_fwd (paged prefill) reads sinks out of bounds when sinks is shorter than the query-head count; sibling kernel asserts, this one doesn't 💬1
- [#76105](https://github.com/vllm-project/vllm/issues/76105) [Bug]: `vllm._custom_ops.convert_fp8` silently corrupts neighbor memory and produces wrong outputs on non-contiguous / strided views `bug` `quantization` 💬1
- [#76330](https://github.com/vllm-project/vllm/issues/76330) [Bug] apply_min_p silently reads wrong min_p values for non-contiguous tensors (strides ignored, log(min_p)=NaN disables the filter) 💬1
- [#76427](https://github.com/vllm-project/vllm/issues/76427) [Bug][MoE] zero_experts_compute_triton crashes with UnboundLocalError for zero_expert_type "zero" and "half" — zero_expert_scales only initialized in the "identity" branch 💬1
- [#76454](https://github.com/vllm-project/vllm/issues/76454) [Bug]: `TritonAttentionImpl._ensure_scale_caches()` keeps stale KV cache views after KV rebind `bug` 💬1
- [#76428](https://github.com/vllm-project/vllm/issues/76428) [Bug][Kernel] qk_norm_rope_cache uses caller head-count scalars directly as grid dim without validating against qkv width — out-of-bounds reads and in-place writes 💬1
- [#76396](https://github.com/vllm-project/vllm/issues/76396) [Bug] fused_olmo_hybrid_gdn_gating: transposed (column-major) input views are silently mis-read — no stride/layout validation 💬1
- [#76369](https://github.com/vllm-project/vllm/issues/76369) [Bug] triton_reshape_and_cache_flash_diffkv: slot_mapping values are not bounds-checked — out-of-range slots write K/V rows past the KV cache pool 💬1
- [#76368](https://github.com/vllm-project/vllm/issues/76368) [Bug] _silu_mul_fp8_quant_deep_gemm: per-expert counts are used as loop bounds without checks — counts beyond the tensor extent read and write out of bounds `quantization` 💬1
- [#76364](https://github.com/vllm-project/vllm/issues/76364) [Bug] triton_convert_req_index_to_global_index: out-of-range req_id reads block_table rows out of bounds — garbage page numbers flow into global indices instead of the documented -1 💬1
- [#76343](https://github.com/vllm-project/vllm/issues/76343) [Bug] StagedWriteTensor.apply_write: row index and start offset consumed without bounds — OOB row writes and silent cross-row spill into neighboring requests' metadata 💬1
- [#76356](https://github.com/vllm-project/vllm/issues/76356) [Bug] scatter_states: slot indices used without bounds checks — out-of-bounds row writes into the mamba state pool 💬1
- [#76336](https://github.com/vllm-project/vllm/issues/76336) [Bug] apply_thinking_budget: strides ignored on budget/marker tensors, and reasoning_end_token_ids values are used as unvalidated logits offsets (1e9 forced write crosses into the next request's row) 💬1
- [#76337](https://github.com/vllm-project/vllm/issues/76337) [Bug] trace_decode_token_ids lacks a vocabulary bound — user-provided ids overwrite sampled tokens and are consumed as raw logits offsets (silent wrong logprobs, or a single-request crash) 💬1
- [#76392](https://github.com/vllm-project/vllm/issues/76392) [Bug] fit_kpool_indices_to_aiter: column extent unchecked in kpool index adaptation (same file as the V122 stride defect) `rocm` 💬1
- [#76331](https://github.com/vllm-project/vllm/issues/76331) [Bug] apply_penalties silently reads wrong penalty / input_ids values for non-contiguous tensors (strides ignored) 💬1
- [#76328](https://github.com/vllm-project/vllm/issues/76328) [Bug] rejection_sample silently reads wrong temperature/seed values for non-contiguous tensors — spec-decode acceptance decisions flip 💬1
- [#76381](https://github.com/vllm-project/vllm/issues/76381) [Bug] rocm_inverse_rope_mxfp8_rows: rope positions index cos_sin_cache without bounds — inverse rope output poisoned from out-of-range rows `rocm` `quantization` 💬1
- [#76371](https://github.com/vllm-project/vllm/issues/76371) [Bug] count_expert_num_tokens / _swiglu_limit_pad_aware: topk_ids values are not bounds-checked against expert_map — OOB gather yields garbage routing counts and silently zeroed output rows 💬1
- [#76352](https://github.com/vllm-project/vllm/issues/76352) [Bug] gather_draft_sampled: unvalidated logits_indices/expanded_idx_mapping values cause OOB reads, and flat loads of expanded_local_pos flip the placeholder gate — placeholder rows get published as sampled tokens 💬1
- [#76327](https://github.com/vllm-project/vllm/issues/76327) [Bug] philox_gumbel_sample: seeds stride ignored, unbounded request slot — silent wrong tokens and out-of-bounds logits-cache writes 💬1
- [#76316](https://github.com/vllm-project/vllm/issues/76316) [Bug]: DFlash draft with compressed-tensors Hadamard transform gets 0% acceptance - draft quant config never receives `packed_modules_mapping` `bug` `quantization` 💬1
- [#76291](https://github.com/vllm-project/vllm/issues/76291) [Bug] vllm.models.inkling.ops.norm (rmsnorm / add_rmsnorm / embed_rmsnorm) ignore tensor strides — silently wrong (catastrophic for strided weights) `inkling` 💬1
- [#76297](https://github.com/vllm-project/vllm/issues/76297) [Bug] kimi_k3 index_rope uses positions values as an unvalidated row index into cos_sin_cache (silent OOB read garbage / CUDA illegal memory access) `kimi` 💬1
- [#76286](https://github.com/vllm-project/vllm/issues/76286) [Bug] top_k_per_row_decode / top_k_per_row_prefill write past the end of the indices tensor whenever numRows/topK disagree with its shape (no consistency validation) 💬1
- [#76284](https://github.com/vllm-project/vllm/issues/76284) [Bug] torch.ops._C.situ_and_mul / situ_and_mul_quant: the num_tokens == 0 guard sits AFTER the division — cols == 0 still SIGFPEs 💬1
- [#76292](https://github.com/vllm-project/vllm/issues/76292) [Bug] compute_token_to_req_indices silently miswrites a non-contiguous `out` tensor (flat-offset store, no stride check) 💬1
- [#76296](https://github.com/vllm-project/vllm/issues/76296) [Bug] beam_rms_norm (Beam draft path, nvidia + amd copies) silently computes wrong results for a non-contiguous weight (flat weight load while x strides are asserted/plumbed) `rocm` `nvidia` 💬1
- [#76295](https://github.com/vllm-project/vllm/issues/76295) [Bug] beam_silu_mul (Beam DFlash2 draft path, nvidia + amd copies) silently computes wrong results for non-contiguous input (flat-offset loads, zero stride checks) `rocm` `nvidia` 💬1
- [#76228](https://github.com/vllm-project/vllm/issues/76228) [Bug] [Performance]：accepted_tokens[accepted_tokens == -1] = 0 in RejectionSampler triggers implicit performance degradation `bug` 💬1
- [#76216](https://github.com/vllm-project/vllm/issues/76216) [Tracking]: PaliGemma family on the Transformers modeling backend 💬1
- [#76123](https://github.com/vllm-project/vllm/issues/76123) [Bug]: Qwen4: `tool_choice="required"` + `stream=true` returns the tool call as `<tool_call>` text in `content` (no `tool_calls`, `finish_reason: "stop"`) `tool-calling` `qwen` 💬1
- [#76156](https://github.com/vllm-project/vllm/issues/76156) [Bug][NixlPushConnector] Full prefix-cache hit & pre-alloc abort leak _recving_metadata permanently, pin P blocks across decode, and deadlock on preemption 💬1
- [#76157](https://github.com/vllm-project/vllm/issues/76157) [Bug][NixlPushConnector] 480s watchdog is a no-op and client abort permanently leaks GPU KV blocks & --max-num-inflight-kv-loads slots in _aborted_kv_loads 💬1
- [#76210](https://github.com/vllm-project/vllm/issues/76210) [Bug]: reasoning parser treats chat-template default `enable_thinking=None` as "thinking off" (entire output becomes content) `tool-calling` 💬1
- [#76155](https://github.com/vllm-project/vllm/issues/76155) [Bug][NixlPushConnector] Unsynchronized incremental _push_senders & missing _recving_metadata eviction pin cause premature finished_recving, partial-KV corruption, and KeyError crash 💬1
- [#76201](https://github.com/vllm-project/vllm/issues/76201) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM) `rocm` `minimax` 💬1
- [#76163](https://github.com/vllm-project/vllm/issues/76163) [Performance]: DP+EP: a rank whose only requests wait on remote KV runs dummy forwards in lockstep with the busiest rank 💬1
- [#76179](https://github.com/vllm-project/vllm/issues/76179) [Performance]: Skip __log_extra_fields__ validator on OpenAI streaming response models 💬1
- [#76148](https://github.com/vllm-project/vllm/issues/76148) [Bug][ROCm]: MLA chunked-context prefill corrupts output when a step has an even number of context chunks (merge_attn_states stride mismatch, v0.22–v0.27) `rocm` 💬1
- [#76645](https://github.com/vllm-project/vllm/issues/76645) CacheConfig.compile_factors ignores enable_prefix_caching although compiled forwards branch on it
- [#76644](https://github.com/vllm-project/vllm/issues/76644) MultiConnector finished_sending completions are delivered to the wrong sub-connector
- [#76643](https://github.com/vllm-project/vllm/issues/76643) Experimental ParsableContext silently accepts non-Harmony streaming Responses requests
- [#76626](https://github.com/vllm-project/vllm/issues/76626) [Bug]: NIXL schedules a D→P KV load without registering a receive when bidirectional_kv_xfer is disabled on prefill `kv-connector`
- [#76599](https://github.com/vllm-project/vllm/issues/76599) [Bug]: Scheduler gauges can retain stale nonzero values with multiple API servers `bug` `scheduler`
- [#76506](https://github.com/vllm-project/vllm/issues/76506) [Performance]: Tracking issue: feature support for Kimi K3.1 VR NVL72 AgentX performance work `kimi`
- [#76501](https://github.com/vllm-project/vllm/issues/76501) [Bug][KV Offload]: Direct FS offload (FSOffloadingSpec) never finds the workers' files under pipeline parallelism
- [#76496](https://github.com/vllm-project/vllm/issues/76496) [Doc]: Document the KV offload transfer and tiering metrics
- [#76485](https://github.com/vllm-project/vllm/issues/76485) [Bug]: NIXL applies CPU-backend NUMA affinity to out-of-tree accelerators `bug` `kv-connector`
- [#76487](https://github.com/vllm-project/vllm/issues/76487) [Doc]: Keep the pre-commit minimum version and correct JSON examples `documentation`
- [#76477](https://github.com/vllm-project/vllm/issues/76477) [Feature]: Let KV and EC event publishers bind a fixed port on a chosen interface
- [#76458](https://github.com/vllm-project/vllm/issues/76458) [Performance]: Speed up streaming tool-call parsing in Hermes2ProToolParser and tool_parsers/utils.py `tool-calling`
- [#76457](https://github.com/vllm-project/vllm/issues/76457) [Feature]: uniboost scheduling `feature request`
- [#76447](https://github.com/vllm-project/vllm/issues/76447) [Bug]: PrefixLM models (Molmo3, Gemma 3, ...) crash the engine on the first image when nvcc is missing (regression from #46558)
- [#76382](https://github.com/vllm-project/vllm/issues/76382) [Bug] kimi_k3 attn_res: block_write_idx / num_blocks scalars drive cache addressing unvalidated — writes past the blocks pool `kimi`
- [#76376](https://github.com/vllm-project/vllm/issues/76376) [Bug]: Qwen3-VL fails every image, video and profiling request when mm_processor_kwargs sets videos_kwargs min_pixels or max_pixels at startup `qwen`
- [#76432](https://github.com/vllm-project/vllm/issues/76432) Request for attribution review of the GPU readiness probe in #60505
- [#76416](https://github.com/vllm-project/vllm/issues/76416) [Bug] _topp_split_step: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access
- [#76414](https://github.com/vllm-project/vllm/issues/76414) [Bug] chunk_local_cumsum_scalar: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access
- [#76413](https://github.com/vllm-project/vllm/issues/76413) [Bug] _topp_split_mask: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access
- [#76412](https://github.com/vllm-project/vllm/issues/76412) [Bug] mhc_pre_mix_triton: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access
- [#76411](https://github.com/vllm-project/vllm/issues/76411) [Bug] _topp_split_stats: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access
- [#76410](https://github.com/vllm-project/vllm/issues/76410) [Bug] chunk_local_cumsum_vector: empty (numel=0) tensor launches the kernel past its allocation — illegal memory access
- [#76399](https://github.com/vllm-project/vllm/issues/76399) [Bug] compute_token_logprobs: transposed (column-major) input views are silently mis-read — no stride/layout validation
- [#76394](https://github.com/vllm-project/vllm/issues/76394) [Bug] masked_moe_sum: near-blind wrapper — column extent unchecked in masked MoE reduction
- [#76391](https://github.com/vllm-project/vllm/issues/76391) [Bug] dmel_embed_sum_norm: near-blind stride/extent handling — embed sum-norm reads past shrunken columns
- [#76370](https://github.com/vllm-project/vllm/issues/76370) [Bug] compute_global_topk_indices_and_lens: token_to_req_indices rows and topk_indices columns are not bounds-checked — garbage page ids pass through to global slot output
- [#76366](https://github.com/vllm-project/vllm/issues/76366) [Bug] dmel_embed_sum_norm: dmel_idx values index the stacked weight table without bounds — cross-block and out-of-table rows are silently gathered
- [#76313](https://github.com/vllm-project/vllm/issues/76313) [Bug] expand_pools_and_append_tail (GLM-5.3-Flash indexer) silently produces wrong token indices for non-contiguous pool_ids (column stride) / seq_lens `glm`
- [#76361](https://github.com/vllm-project/vllm/issues/76361) [Bug] dflash2_grouped_conv ignores channel-dim strides of x and base — strided views are silently miscomputed; empty_like propagates non-contiguity to the output
- [#76312](https://github.com/vllm-project/vllm/issues/76312) [Bug] ple_gate (Qwen4-Exp PLE path) silently misreads non-contiguous norm_key_w / norm_query_w / norm_conv_w: kernel loads all three flat while key/value/hidden are stride-asserted `qwen`
- [#76310](https://github.com/vllm-project/vllm/issues/76310) [Bug] fused_rmsnorm_expand (muse_spark) silently misreads non-contiguous `weight`: kernel loads the 1-D scale flat while `x` is contiguity-asserted `quantization`
- [#76346](https://github.com/vllm-project/vllm/issues/76346) [Bug] transform_context_kv (Beam DFlash2 draft path): position values index the RoPE table without bounds (OOB reads flow into draft keys) and kv/weight/rope are consumed via hard-coded contiguous offsets with zero stride handling
- [#76323](https://github.com/vllm-project/vllm/issues/76323) [Bug] build_ragged_indices_from_dense silently drops valid entries for non-contiguous (column-strided) indices
- [#76285](https://github.com/vllm-project/vllm/issues/76285) [Bug]: MoRIIOConnector never invalidates stale peer sessions/metadata after transfer failure or peer restart
- [#76279](https://github.com/vllm-project/vllm/issues/76279) [Bug][Perf]: --kv-sharing-fast-prefill breaks non-LAST pooling and norms all prompt tokens `pooling`
- [#76277](https://github.com/vllm-project/vllm/issues/76277) [Bug]: MooncakeStore LookupKeyClient pre-outage prefetch/async lookup prematurely closes open CircuitBreaker
- [#76275](https://github.com/vllm-project/vllm/issues/76275) [Misc]: Does the nvidia-cutlass-dsl license allow its shared libraries to be redistributed in the official Docker images? `nvidia`
- [#76214](https://github.com/vllm-project/vllm/issues/76214) [RFC][Fast Start] Share a preloaded backbone across engines with private heads
- [#76227](https://github.com/vllm-project/vllm/issues/76227) [RFC][KV Offload] Unified store admission for agentic and multi-turn workloads
- [#76197](https://github.com/vllm-project/vllm/issues/76197) [Bug][Performance]: ~4.7x FlashInfer CUTLASS MoE autotune regression on H20-3e (SM90a) for DeepSeek-V4.1-Flash in vLLM 0.35.0 (28–34+ min cold start) `bug` `deepseek` `nvidia` `quantization`
- [#76196](https://github.com/vllm-project/vllm/issues/76196) [Bug]: structured output auto fallback returns 500 when llguidance cannot build the tokenizer decoder `bug` `structured-output`
- [#76191](https://github.com/vllm-project/vllm/issues/76191) [Bug]: structured output auto fallback returns 500 when llguidance cannot build the tokenizer decoder `bug` `structured-output`
- [#76189](https://github.com/vllm-project/vllm/issues/76189) [Bug]: structured output auto fallback returns 500 when llguidance cannot build the tokenizer decoder `bug` `structured-output`
- [#76158](https://github.com/vllm-project/vllm/issues/76158) [Bug][MooncakeConnector] Orphan SendBlockMeta(p_req_id="") defaults to expire_time=inf, making _expire_sends() orphan GC unreachable dead code
- [#76141](https://github.com/vllm-project/vllm/issues/76141) [Bug]: reset_prefix_cache(reset_running_requests=True) raises RuntimeError under async_scheduling + defer_block_free because preempted blocks are placed in deferred_frees `bug`
- [#76140](https://github.com/vllm-project/vllm/issues/76140) [Bug]: Mooncake EC waits for local prompt_embeds after the image is ready
- [#76129](https://github.com/vllm-project/vllm/issues/76129) [Feature]: Multi-GPU FlashInfer autotune cache re-tunes for every serving flag change `quantization`
- [#76112](https://github.com/vllm-project/vllm/issues/76112) [Feature]: Allow worker extensions to coordinate with CUDA graph capture `feature request`
- [#76107](https://github.com/vllm-project/vllm/issues/76107) [Bug]: `cutlass_scaled_mm` (FP8 & INT8) and `cutlass_scaled_mm_azp` terminate the worker process with `SIGFPE` on empty batches (`M == 0`) `bug` `quantization`
- [#76098](https://github.com/vllm-project/vllm/issues/76098) [Bug]: npcache load format writes tensor-named files outside the cache directory (arbitrary .npy write via path traversal) `bug`
- [#76096](https://github.com/vllm-project/vllm/issues/76096) [Bug]: test_ec_cpu_offloading can pass with zero CPU cache loads

#### 🔒 Closed Issues
- [#68711](https://github.com/vllm-project/vllm/issues/68711) [RFC]: Draft and verify lm_head quantization with per-arch defaults
- [#67551](https://github.com/vllm-project/vllm/issues/67551) [Feature]: Enable libtorch-ABI-stable vLLM ROCm wheels
- [#76213](https://github.com/vllm-project/vllm/issues/76213) [Bug]: Qwen4-style templates (prefilled `<think>` in the prompt) silently lose all reasoning in the Python parser path
- [#75486](https://github.com/vllm-project/vllm/issues/75486) [Bug]: test_sm12x_ll_gemm_projection_and_graph fails on RTX PRO 6000 Blackwell (SM120): the torch.mm reference changes with its row count
- [#76303](https://github.com/vllm-project/vllm/issues/76303) [Bug]: DFlash draft with compressed-tensors Hadamard transform gets 0% acceptance - draft quant config never receives `packed_modules_mapping`
- [#76073](https://github.com/vllm-project/vllm/issues/76073) [Bug][Multimodal]: Muse Glimmer 1.5 drops video metadata (`video_needs_metadata=False`), causing wrong `Time:` timestamps
- [#76139](https://github.com/vllm-project/vllm/issues/76139) [Bug]: TieringOffloadingManager lacks rollback when SecondaryTierManager.submit_store() raises
- [#76283](https://github.com/vllm-project/vllm/issues/76283) [Bug] Zero-size last dim SIGFPEs (exit 136) in ten norm/quantization launchers — numel()/hidden_size division with no zero guard
- [#55526](https://github.com/vllm-project/vllm/issues/55526) [Bug]: DeepSeek-V4-Flash TP=16 on SM120 (RTX 5090 x16, ray multi-node) fails: DSV4 sparse MLA decode specialization error for (num_q_heads=8, top_k=128) despite FlashInfer dispatch table containing that config
- [#65782](https://github.com/vllm-project/vllm/issues/65782) [RFC]: SM90 DeepGEMM MegaMoE for DeepSeek V4
- [#75717](https://github.com/vllm-project/vllm/issues/75717) [Bug]: Mistral 5 MTP draft layer feeds the shortcut MoE the post-attention residual
- [#68079](https://github.com/vllm-project/vllm/issues/68079) [RFC]: Keep agent KV in the CPU offload tier across tool calls, using client hints
- [#75335](https://github.com/vllm-project/vllm/issues/75335) [Bug]: Qwen3.8-Flash-Next with --linear-backend b12x and MTP intermittently returns wrong tokens
- [#76316](https://github.com/vllm-project/vllm/issues/76316) [Bug]: DFlash draft with compressed-tensors Hadamard transform gets 0% acceptance - draft quant config never receives `packed_modules_mapping`
- [#76286](https://github.com/vllm-project/vllm/issues/76286) [Bug] top_k_per_row_decode / top_k_per_row_prefill write past the end of the indices tensor whenever numRows/topK disagree with its shape (no consistency validation)
- [#76284](https://github.com/vllm-project/vllm/issues/76284) [Bug] torch.ops._C.situ_and_mul / situ_and_mul_quant: the num_tokens == 0 guard sits AFTER the division — cols == 0 still SIGFPEs
- [#75496](https://github.com/vllm-project/vllm/issues/75496) [Bug]: RotaryEmbedding.forward_native dispatches CPU tensors to a CUDA-only RoPE kernel
- [#73957](https://github.com/vllm-project/vllm/issues/73957) [Bug]: [InferHunt] Beam parser raises AttributeError for named custom tools in the Responses API
- [#63140](https://github.com/vllm-project/vllm/issues/63140) [RFC] Report per-request prefill progress over gRPC
- [#74966](https://github.com/vllm-project/vllm/issues/74966) [Bug]: Clef image retries fail and Flash ignores video limits and SSM cache dtype
- [#75418](https://github.com/vllm-project/vllm/issues/75418) [Bug]: InputBatch.make_dummy(is_prefill=True) leaves positions zeroed, collapsing PCP seq_lens to 1 and triggering CUDA_ERROR_ILLEGAL_ADDRESS in FlashInfer autotune
- [#74709](https://github.com/vllm-project/vllm/issues/74709) [Bug]: Qwen4Exp split-K QSA workspace is sized by the batch, so reserved GPU memory keeps growing

### SGLang (`sgl-project/sglang`)

**Stars:** 40,091 · **Open issues:** 9,496 · **Last push:** <1h ago

On December 22, 2026, there were no new releases for SGLang, but several significant pull requests were merged, including performance enhancements such as the use of value-only FP8 amax reduction for quantization in PR #57262, and the addition of offline action-conditioned video generation for ABot-World Iris in PR #56532. Notably, a fix in PR #60404 improved the sglang-processor's ability to build DeepSeek fastokens from checkpoint JSON using tokenizers 1.0. However, the day was marred by critical issues, including a bug reported in #60084 where an unsynchronized STAGING_REQ handler leads to crashes and deadlocks in the StagingAllocator ring. Additionally, issues like incorrect results from the LTX-2 split RoPE Triton operator (#60263) and silent NaN emissions from the default flashinfer attention backend (#60038) highlight ongoing challenges in the system.

#### ✅ Merged PRs
- [#57262](https://github.com/sgl-project/sglang/pull/57262) [Perf] [AMD] quantization: Use value-only FP8 amax reduction
- [#56382](https://github.com/sgl-project/sglang/pull/56382) [Perf] mamba: Use tensor views for SSD state reshaping
- [#55965](https://github.com/sgl-project/sglang/pull/55965) [Fix] fp8: Route apply_fp8_linear through deterministic Triton schedule in batch-invariant mode
- [#48371](https://github.com/sgl-project/sglang/pull/48371) [Feat] sail: support PLA recurrent linear attention fast paths [5/N]
- [#60404](https://github.com/sgl-project/sglang/pull/60404) [Fix] sglang-processor: Build DeepSeek fastokens from checkpoint JSON with tokenizers 1.0
- [#56532](https://github.com/sgl-project/sglang/pull/56532) [Feat] diffusion: Add offline action-conditioned video generation for ABot-World Iris
- [#51689](https://github.com/sgl-project/sglang/pull/51689) [Feat] [NPU] dcp: Support Kimi K3.1
- [#57933](https://github.com/sgl-project/sglang/pull/57933) [Perf] [NPU] dcp: Replicate Q for dense MLA and DSA decode and verification
- [#59307](https://github.com/sgl-project/sglang/pull/59307) [Fix] [NPU] attention: Use compressed sliding-window masks for eager FIA decode
- [#54638](https://github.com/sgl-project/sglang/pull/54638) [Perf] rust-server: Use fastokens for DeepSeek recipe prompts
- [#54882](https://github.com/sgl-project/sglang/pull/54882) [Feat] hicache: Stream oversized buffer_only storage restores in chunks
- [#58031](https://github.com/sgl-project/sglang/pull/58031) [Feat] [NVIDIA] moe: Run deterministic BF16 MoE on FlashInfer's batch-invariant MoELayer
- [#58224](https://github.com/sgl-project/sglang/pull/58224) [Feat] [NVIDIA] megakernel: Register a spec's SGLang hooks only with --enable-nvidia-megakernel
- [#58106](https://github.com/sgl-project/sglang/pull/58106) [Feat] nemotron_shortcut: Offload SDSA index keys through HiCache
- [#58530](https://github.com/sgl-project/sglang/pull/58530) [Fix] distributed: pass contiguous tensors to torch process-group reduce_scatter and PP P2P sends
- [#60220](https://github.com/sgl-project/sglang/pull/60220) [Perf] [CPU] cpu-kernels: Unify fast FP8-to-BF16 conversion and optimize exact LUT path
- [#59383](https://github.com/sgl-project/sglang/pull/59383) [Perf] dsa: Reuse compiled CuTe paged MQA logits across workers
- [#60078](https://github.com/sgl-project/sglang/pull/60078) [Perf] [NVIDIA] dsv41: Shard static verify indexer rows on SM120
- [#58898](https://github.com/sgl-project/sglang/pull/58898) [Feat] [NVIDIA] model/ergo: Support ModelOpt NVFP4 routed experts
- [#57983](https://github.com/sgl-project/sglang/pull/57983) [Fix] moe: Handle Triton nightly versions in config fallback
- [#59891](https://github.com/sgl-project/sglang/pull/59891) [Fix] moe: Check down_block_shape for Triton FP8 native tail fusion
- [#59890](https://github.com/sgl-project/sglang/pull/59890) [Fix] attention: Preserve full KV head count in Triton DCP prefix extend
- [#59893](https://github.com/sgl-project/sglang/pull/59893) [Fix] moe: Keep TBO routing rows aligned on padded idle ranks in Qwen3-MoE and MiMo-V2
- [#60340](https://github.com/sgl-project/sglang/pull/60340) [Perf] mem_cache: Reduce host work for unified decode within existing pages
- [#55621](https://github.com/sgl-project/sglang/pull/55621) [Perf] diffusion: Lower Ulysses pipeline wave floor to 1 on PCIe
- [#60342](https://github.com/sgl-project/sglang/pull/60342) [Perf] trtllm_mha: Translate unified decode page tables inside CUDA graphs
- [#58326](https://github.com/sgl-project/sglang/pull/58326) [Fix] [NPU] moe: Preserve SwiGLU-OAI for unquantized MiniMax experts without A2A
- [#57369](https://github.com/sgl-project/sglang/pull/57369) [Perf] [NVIDIA] dflash: Reuse shared CUDA graph capture stream in DFlashAuxGraphRunner
- [#60230](https://github.com/sgl-project/sglang/pull/60230) [Fix] linear-attn: Track each full prefill graph replay's conv checkpoints in its own slots
- [#56648](https://github.com/sgl-project/sglang/pull/56648) [Perf] spec: The draft-extend graph returns the top-1 proposal and DSA seed rows
- [#55624](https://github.com/sgl-project/sglang/pull/55624) [Fix] deepseek-v4.1: Clamp amax before scaling FP8 KV rows
- [#54815](https://github.com/sgl-project/sglang/pull/54815) [Fix] disaggregation: Deduplicate replicated DSA and DSA_TAIL mooncake transfers across heterogeneous attn_tp
- [#47561](https://github.com/sgl-project/sglang/pull/47561) [Perf] [NVIDIA] muse-spark: Build the routed-MoE routing metadata on router stream
- [#58043](https://github.com/sgl-project/sglang/pull/58043) [Fix] openai: Preserve integers beyond 64 bits across JSON request and tool-argument parsing
- [#60237](https://github.com/sgl-project/sglang/pull/60237) [Fix] multimodal: Fix MiniCPM-V 4.6/4.7 video preprocessing CUDA/CPU device mismatch
- [#50713](https://github.com/sgl-project/sglang/pull/50713) [Feat] [MUSA] minimax-h3: Enable MiniMax-H3-Image runtime support
- [#60353](https://github.com/sgl-project/sglang/pull/60353) [Fix] ci: Separate DMTP mask config lookup from draft model calls
- [#60346](https://github.com/sgl-project/sglang/pull/60346) [Doc] cookbook: Add v1.0.1 single-node NVIDIA BF16 scaling recipes for Wan2.2 and MiniMax-H3
- [#60341](https://github.com/sgl-project/sglang/pull/60341) [Perf] scheduler: Reduce per-request CPU work in decode result processing

#### 🐛 New Issues
- [#60084](https://github.com/sgl-project/sglang/issues/60084) [Bug] Unsynchronized STAGING_REQ handler vs room teardown crashes decode_thread (AttributeError) and deadlocks StagingAllocator ring 💬4
- [#60263](https://github.com/sgl-project/sglang/issues/60263) [Bug] LTX-2 split RoPE Triton operator returns incorrect results for unsupported input layouts 💬2
- [#60224](https://github.com/sgl-project/sglang/issues/60224) [Bug] get_cutlass_w4a8_moe_mm_data performs no validation: blind int32 casts and 3*num_experts writes into caller buffers (type-confusion + OOB write) 💬2
- [#60215](https://github.com/sgl-project/sglang/issues/60215) [Bug] sgl-router /v1/messages rejects Anthropic `tool_addition` blocks: "block type `tool_addition` is not supported; only text" 💬2
- [#60031](https://github.com/sgl-project/sglang/issues/60031) [Feature] muse_glimmer: KV-head replication on the quantized (unfused q/k/v) path so TP > num_key_value_heads works 💬2
- [#60399](https://github.com/sgl-project/sglang/issues/60399) [Bug] sgl-router sizes token-ID completion prompts by JSON bytes on passthrough 💬1
- [#60277](https://github.com/sgl-project/sglang/issues/60277) [Bug] [ROCm] Qwen3.8-Flash-Next-FP8 with HiCache: scheduler aborts on a device-side assert in extend metadata once the KV pool saturates (regression in nightly 20261217) 💬1
- [#60325](https://github.com/sgl-project/sglang/issues/60325) [RFC] HiCacheNixlSegment: Pre-Allocated Segment-Ring Local NVMe Storage Backend for HiCache (NIXL POSIX) 💬1
- [#60038](https://github.com/sgl-project/sglang/issues/60038) [Bug] Default `flashinfer` attention backend silently emits `NaN` logits and garbage tokens for non-power-of-two `head_dim` (`80`, `96`) on `sm_89` 💬1
- [#60223](https://github.com/sgl-project/sglang/issues/60223) [Bug] flash_attn_with_kvcache (paged, ver=2) does not validate page_table width/ids against cache_seqlens — illegal-address crash or silently wrong attention output 💬1
- [#60261](https://github.com/sgl-project/sglang/issues/60261) [Bug] SAIL masked SiLU FP8 quantization writes only one scale per multi-group block 💬1
- [#60207](https://github.com/sgl-project/sglang/issues/60207) [Bug] Duplicate deferred bootstrap room clobbers live owner state in CommonKVSender and CommonKVReceiver 💬1
- [#60083](https://github.com/sgl-project/sglang/issues/60083) [Bug] Disaggregation staging fan-out defer causes duplicate RDMA write / cross-request KV corruption (Mooncake & NIXL) 💬1
- [#60037](https://github.com/sgl-project/sglang/issues/60037) [Bug] `sgl_kernel.prepare_moe_input` and `sgl_kernel.shuffle_rows` silently poison the CUDA stream (`cudaErrorInvalidValue`) on empty batches (`num_tokens == 0`) 💬1
- [#60039](https://github.com/sgl-project/sglang/issues/60039) [Bug] `sgl_kernel.causal_conv1d_fwd` and `causal_conv1d_update` silently poison the CUDA stream (`cudaErrorInvalidValue`) on empty batches (`batch_size == 0`) 💬1
- [#60035](https://github.com/sgl-project/sglang/issues/60035) [Bug] `BaseReasoningFormatDetector` non-streaming parser leaks raw `<think>` into `reasoning` when preceded by leading whitespace 💬1
- [#60411](https://github.com/sgl-project/sglang/issues/60411) [Bug] DSA models crash in breakable prefill-graph capture under --enable-deterministic-inference (indexer metadata is None)
- [#60406](https://github.com/sgl-project/sglang/issues/60406) [Bug] PP=2 + MLA (flashinfer) hangs after serving on a single 8xH200 node; SGLANG_ENABLE_PP_OUTPUT_RECV_AFTER_FORWARD=1 does not prevent it (last stage output relay recv)
- [#60395](https://github.com/sgl-project/sglang/issues/60395) [Bug] [CPU] conv1d_cpu divides by zero when stride=0
- [#60394](https://github.com/sgl-project/sglang/issues/60394) [Bug] [CPU] qkv_proj_with_rope divides by zero when num_heads=0 or rotary_dim=0
- [#60393](https://github.com/sgl-project/sglang/issues/60393) [Bug] [CPU] decode/extend/flash_attn CPU launchers divide by zero when num_heads_kv=0
- [#60392](https://github.com/sgl-project/sglang/issues/60392) [Bug] [CPU] fused_qkvzba_split_reshape_cat_cpu divides by zero when num_heads_qk=0
- [#60391](https://github.com/sgl-project/sglang/issues/60391) [Bug] [CPU] image_preprocess_cpu divides by zero when patch_size=0
- [#60366](https://github.com/sgl-project/sglang/issues/60366) [Bug] `dequantize_block_iq4_nl` lacks an element-count guard for valid `IQ4_NL` tensors with `k % 256 != 0`
- [#60365](https://github.com/sgl-project/sglang/issues/60365) [Bug] `fused_sigmoid_mul` mishandles strided inputs and overwrites neighboring columns
- [#60364](https://github.com/sgl-project/sglang/issues/60364) [Bug] `FusedRMSNormGated` mishandles strided inputs and overwrites sibling columns of `x`
- [#60362](https://github.com/sgl-project/sglang/issues/60362) [Bug] `fused_engram_gate` can produce incorrect outputs for non-contiguous 1D `input_ids`
- [#60343](https://github.com/sgl-project/sglang/issues/60343) [Feature] diffusion: Drop cancelled video jobs from a running dynamic batch `diffusion`
- [#60314](https://github.com/sgl-project/sglang/issues/60314) [Perf] triton_scaled_mm spills registers for M > 128 under default heuristic
- [#60276](https://github.com/sgl-project/sglang/issues/60276) [Bug] [ROCm] Qwen3.8-Flash-Next-FP8 with HiCache: scheduler aborts on a device-side assert in extend metadata once the KV pool saturates (regression in nightly 20261217)
- [#60265](https://github.com/sgl-project/sglang/issues/60265) [Bug] _mhc_combine_kernel uses 32-bit pid_m row indexing
- [#60264](https://github.com/sgl-project/sglang/issues/60264) [Bug] Triton token filtering disagrees with the Torch implementation on strided vocabulary masks
- [#60262](https://github.com/sgl-project/sglang/issues/60262) [Bug] Diffusion varlen pack and scatter operators ignore non-contiguous index strides
- [#60240](https://github.com/sgl-project/sglang/issues/60240) Hybrid SWA static pool default ratio (0.1) causes premature retractions on tight KV budgets
- [#60239](https://github.com/sgl-project/sglang/issues/60239) [NVIDIA] Mistral 5 and Mistral Large 4 Perf Tracking (SM90 / SM100)
- [#60113](https://github.com/sgl-project/sglang/issues/60113) [Feature] Add native EKA-1 support
- [#60228](https://github.com/sgl-project/sglang/issues/60228) [Bug] minimax_m2 rms_sumsq_serial / rms_apply_serial: inner-stride and scale strides unhandled; rms_apply writes its contiguous output using x1's row stride (out-of-buffer writes)
- [#60227](https://github.com/sgl-project/sglang/issues/60227) [Bug] triton_qk_rmsnorm passes q_weight/k_weight raw with no contiguity handling while inputs are normalized — silently wrong norm on non-contiguous weights
- [#60226](https://github.com/sgl-project/sglang/issues/60226) [Bug] MUSA triton topk_softmax / topk_sigmoid silently corrupt MoE routing on non-contiguous inputs and write outside strided output views
- [#60225](https://github.com/sgl-project/sglang/issues/60225) [Bug] torch.ops.sgl_kernel.top_p_renorm_probs validates probs contiguity but not the output tensor — strided out silently writes the result outside the caller's view
- [#60222](https://github.com/sgl-project/sglang/issues/60222) [Bug] transfer_kv family: host SIGFPE on empty indices / block_quota<=0 / num_warps=0 across 10 variants; page indices have no bounds check (silent OOB write + read)
- [#60209](https://github.com/sgl-project/sglang/issues/60209) [Bug] sgl-router: record_success closes Open circuit breaker before cool_down expires and ClientDisconnect resets failure streak
- [#60159](https://github.com/sgl-project/sglang/issues/60159) [Bug] Embeddings are not unit length in bfloat16: the pooler normalizes in the model's dtype
- [#60165](https://github.com/sgl-project/sglang/issues/60165) [Bug] muse_glimmer 1.5 + DFLASH on TP2 (sm_120): draft-verify CUDA graph capture hangs / server never becomes healthy
- [#60145](https://github.com/sgl-project/sglang/issues/60145) [Bug] [SAIL] Kimi K3 silently skips compressed-tensors MXFP4 expert weights
- [#60115](https://github.com/sgl-project/sglang/issues/60115) [Feature] [RFC] srt: Cold start in 30–65 s for 284B–2.8T LLMs (DSv4 Flash 137 → 31 s, GLM-5.3 341 → 44 s, DSv4 Pro 415 → 49 s, Kimi K3.1 Pro 2080 → 64 s
- [#60042](https://github.com/sgl-project/sglang/issues/60042) [Bug] `sglang.kernels.ops.sampling` `argmax_jit.can_argmax()` misses `batch_size` grid cap and `softmax()` mis-broadcasts 1D `temperatures`
- [#60130](https://github.com/sgl-project/sglang/issues/60130) [Bug] [AMD] dsa: k-pool index keys store -0 as 0x80, which the gfx942 decode / verify scorer reads as NaN, so the pool scores 0
- [#60108](https://github.com/sgl-project/sglang/issues/60108) HiCache host eviction deletes the entire leaf even for a small page shortfall
- [#60109](https://github.com/sgl-project/sglang/issues/60109) [CI] 5090-sm5 host: nvidia-smi hangs again since 2026-12-21 05:58 UTC, every 1-gpu-5090 job on it times out (recurrence of #58029)
- [#60101](https://github.com/sgl-project/sglang/issues/60101) [NPU] lm_head communication redundancy
- [#60086](https://github.com/sgl-project/sglang/issues/60086) [Bug] Empty state_wire ([]) stripped to None silently bypasses check_state_wire for Decode-only DRAFT_RING / CORRECTOR_RING
- [#60085](https://github.com/sgl-project/sglang/issues/60085) [Bug] MoriKVManager gates send_aux on pp_group.is_last_rank, causing deterministic infinite hang under PP-Prefill + PP-Decode
- [#60062](https://github.com/sgl-project/sglang/issues/60062) [Feature] Support Prefill-side HiCache L2 for DeepSeek-V4.1 CAKE NVFP4 sparse MLA on SM120
- [#60060](https://github.com/sgl-project/sglang/issues/60060) [Bug] `fused_causal_conv1d_update_decode` crashes with `cudaErrorMisalignedAddress` on valid channel-contiguous strided views
- [#60059](https://github.com/sgl-project/sglang/issues/60059) [Bug] `ggml_dequantize` narrows `m * n` from `int64_t` to `int` and wraps 32-bit block offsets in `dequantize.cuh`
- [#60041](https://github.com/sgl-project/sglang/issues/60041) [Bug] `renorm_triton` (`top_p_renorm_probs_triton` and `top_k_renorm_probs_triton`) silently diverges from CUDA kernel on boundary `top_p` and `top_k = -1`
- [#60040](https://github.com/sgl-project/sglang/issues/60040) [Bug] `PhiForCausalLM`, `PersimmonForCausalLM`, and `GlmForCausalLM` swap `positions`/`forward_batch` arguments in `forward()`, crashing CUDA graph capture
- [#60036](https://github.com/sgl-project/sglang/issues/60036) [Bug] `sgl_kernel.concat_mla_k` and `sgl_kernel.concat_mla_absorb_q` crash with `CUDA kernel launch failed: invalid argument` on empty batches (`num_tokens == 0`)
- [#60034](https://github.com/sgl-project/sglang/issues/60034) [Bug] `sgl_kernel.apply_token_bitmask_inplace_cuda` terminates the process with `SIGFPE` on empty batch (`batch_size=0`) or empty `indices=[]`
- [#60018](https://github.com/sgl-project/sglang/issues/60018) [CI] test_kv_cache_configurator_budget_hint fails on main: AttributeError post_capture_kv_active
- [#60016](https://github.com/sgl-project/sglang/issues/60016) [Bug] sgl-router drops a known output budget when a sibling prompt omits max_new_tokens

#### 🔒 Closed Issues
- [#45159](https://github.com/sgl-project/sglang/issues/45159) [Bug] GLM-5.3-Flash on 8×H20 (TP8/EP8) with EAGLE: CUDA illegal memory access in run_eagle_verify → build_grammar_vocab_mask
- [#45415](https://github.com/sgl-project/sglang/issues/45415) [RFC] Time-budgeted prefill admission for colocated TP serving
- [#45812](https://github.com/sgl-project/sglang/issues/45812) [Bug] scheduler: Priority preemption requeues victims in set order, which can differ across TP ranks
- [#37160](https://github.com/sgl-project/sglang/issues/37160) LMCache integration ignores per-request cache_salt: external storage keys are token-only, breaking tenant isolation
- [#55819](https://github.com/sgl-project/sglang/issues/55819) [Bug] Deterministic inference isn't batch invariant for FP8 linear layers on SM89 (L4)
- [#50729](https://github.com/sgl-project/sglang/issues/50729) [Doc] [NPU] docs: Broken download links for MemFabric and memcache wheel packages
- [#45850](https://github.com/sgl-project/sglang/issues/45850) [CI] [AMD] disaggregation: test_nixl_transfer_engine_e2e.py fails with NIXL_ERR_BACKEND (UCX destination unreachable)
- [#45846](https://github.com/sgl-project/sglang/issues/45846) [CI] test_basic_sanity_dspark.py fails on main: decode vs prefill top-logprob mismatch exceeds 0.5 delta
- [#45842](https://github.com/sgl-project/sglang/issues/45842) /v1/systemone requests are not aborted when the client disconnects (0.5.22)
- [#45786](https://github.com/sgl-project/sglang/issues/45786) [Bug] GB300 aarch64/MNNVL: NCCL initialization fails under Nsight Systems in v0.5.22 stack
- [#45777](https://github.com/sgl-project/sglang/issues/45777) [Feature] Add Host Offloading and Asynchronous Prefetching for DeepSeek V4.1 Engram
- [#45535](https://github.com/sgl-project/sglang/issues/45535) [Performance][DCP] Prefix-hit prefill pays 4*batch_size device syncs per layer when gathering KV for MHA extend
- [#45773](https://github.com/sgl-project/sglang/issues/45773) [Bug] pause_generation(mode="abort") with --tokenizer-worker-num > 1 can let a request reach the scheduler after the KV cache is released
- [#45697](https://github.com/sgl-project/sglang/issues/45697) [Bug] Kimi K3 tool-call parser (kimi_k3) does not stream tool-call arguments: whole call is buffered until <|close|>call, leaving the stream silent for minutes on long tool calls
- [#45695](https://github.com/sgl-project/sglang/issues/45695) [RFC]: add eagle4 spec decode
- [#60018](https://github.com/sgl-project/sglang/issues/60018) [CI] test_kv_cache_configurator_budget_hint fails on main: AttributeError post_capture_kv_active

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 140,145 · **Open issues:** 3,319 · **Last push:** <1h ago

On December 22, 2026, llama.cpp released several new versions, including b13595, which improved OpenCL performance by routing Q4_0 and Q8_0 views through dequant-to-f16 in MUL_MAT. Additionally, b13594 followed up with enhancements to view data sourcing in Q4_0 and Q8_0 tensors, while b13593 introduced host-side changes for MoE bin kernels. Significant merged pull requests included a refactor of chat parsers into `common_chat_dialect` and improvements to cache mechanisms for OpenCL's flash-attention programs. The most pressing new issue reported was a crash in Muse Glimmer 1.5 when used with draft-dflash2 during high-load scenarios, indicating potential memory management challenges with model performance.

#### 🚀 New Releases
- [b13595](https://github.com/ggml-org/llama.cpp/releases/tag/b13595) b13595
- [b13594](https://github.com/ggml-org/llama.cpp/releases/tag/b13594) b13594
- [b13593](https://github.com/ggml-org/llama.cpp/releases/tag/b13593) b13593
- [b13591](https://github.com/ggml-org/llama.cpp/releases/tag/b13591) b13591
- [b13590](https://github.com/ggml-org/llama.cpp/releases/tag/b13590) b13590
- [b13589](https://github.com/ggml-org/llama.cpp/releases/tag/b13589) b13589
- [b13588](https://github.com/ggml-org/llama.cpp/releases/tag/b13588) b13588
- [b13586](https://github.com/ggml-org/llama.cpp/releases/tag/b13586) b13586
- [b13584](https://github.com/ggml-org/llama.cpp/releases/tag/b13584) b13584
- [b13583](https://github.com/ggml-org/llama.cpp/releases/tag/b13583) b13583

#### ✅ Merged PRs
- [#35477](https://github.com/ggml-org/llama.cpp/pull/35477) opencl: correct pointer casts after byte offsets in argsort
- [#34298](https://github.com/ggml-org/llama.cpp/pull/34298) webgpu : expose all compatible adapters as separate devices
- [#35441](https://github.com/ggml-org/llama.cpp/pull/35441) opencl : route Q4_0 and Q8_0 views through dequant-to-f16 in MUL_MAT
- [#35439](https://github.com/ggml-org/llama.cpp/pull/35439) opencl : follow view_src in Q4_0 and Q8_0 get_tensor
- [#33640](https://github.com/ggml-org/llama.cpp/pull/33640) opencl: add MoE q4_1/q5_0/q5_1/q5_k dp4a bin kernels host side changes
- [#35252](https://github.com/ggml-org/llama.cpp/pull/35252) opencl: preserve the global address space of Q4_K scales
- [#31484](https://github.com/ggml-org/llama.cpp/pull/31484) opencl : cache flash-attention programs on disk
- [#34465](https://github.com/ggml-org/llama.cpp/pull/34465) opencl: support contiguous f32 leaky relu
- [#35229](https://github.com/ggml-org/llama.cpp/pull/35229) common : keep user config in ~/.config/llama and llama's own files in ~/.llama
- [#35445](https://github.com/ggml-org/llama.cpp/pull/35445) docs: update OpenCL.md on quick start, performance tips and speculative decoding
- [#35332](https://github.com/ggml-org/llama.cpp/pull/35332) chat : refactor chat parsers into `common_chat_dialect` with reasoning effort caps
- [#35457](https://github.com/ggml-org/llama.cpp/pull/35457) scripts : support standalone chat_template.jinja in get_chat_template.py
- [#34482](https://github.com/ggml-org/llama.cpp/pull/34482) ggml: fix llama-imatrix with --cpu-moe (split copy names)
- [#34961](https://github.com/ggml-org/llama.cpp/pull/34961) moe-cache : avoid double-counting speculative pages on Apple
- [#35450](https://github.com/ggml-org/llama.cpp/pull/35450) convert : fix minicpm5moe leading_dense_block_count
- [#34309](https://github.com/ggml-org/llama.cpp/pull/34309) server : use the language of /v1/audio/transcriptions for Qwen3-ASR
- [#35244](https://github.com/ggml-org/llama.cpp/pull/35244) vulkan: fix BF16 matmul CI regressions
- [#35283](https://github.com/ggml-org/llama.cpp/pull/35283) chat : token aware muse glimmer/spark parser
- [#35371](https://github.com/ggml-org/llama.cpp/pull/35371) llama : remove redundant DFlash2 copies and repeats
- [#35327](https://github.com/ggml-org/llama.cpp/pull/35327) ci : add the OpenCL backend to the arm64 Vulkan Windows zip
- [#34174](https://github.com/ggml-org/llama.cpp/pull/34174) llama : keep the K/V of sparse attention layers in a mapped file (--kv-offload-dir)
- [#35413](https://github.com/ggml-org/llama.cpp/pull/35413) ui: share one static code theme through Llama UI's code.css
- [#35304](https://github.com/ggml-org/llama.cpp/pull/35304) vocab : split digits individually for DeepSeek LLM
- [#35408](https://github.com/ggml-org/llama.cpp/pull/35408) ui: share the search dialog chrome through Llama UI's SearchDialog
- [#35303](https://github.com/ggml-org/llama.cpp/pull/35303) vocab : fix AFMOE, SUPERBPE, TINY_AYA and LAGUNA pre-tokenization
- [#35268](https://github.com/ggml-org/llama.cpp/pull/35268) server : guard router requests against eviction and separate child cleanup from model status
- [#35397](https://github.com/ggml-org/llama.cpp/pull/35397) convert : support both spellings of minicpm5moe arch
- [#34991](https://github.com/ggml-org/llama.cpp/pull/34991) cuda : fix nvcc build with GCC AMX intrinsics
- [#35314](https://github.com/ggml-org/llama.cpp/pull/35314) CUDA: add a mul_mat path for very small K
- [#35356](https://github.com/ggml-org/llama.cpp/pull/35356) server : allocate VRAM for mmproj with --moe-cache-fit and --fit off
- [#35367](https://github.com/ggml-org/llama.cpp/pull/35367) ggml : forward graph_optimize through meta backend
- [#35385](https://github.com/ggml-org/llama.cpp/pull/35385) moe-cache : start documenting various environment variables
- [#35378](https://github.com/ggml-org/llama.cpp/pull/35378) CUDA : fix internal ops crash on older drivers, unify runtime and version handling
- [#35301](https://github.com/ggml-org/llama.cpp/pull/35301) moe-cache: Add MoE Cache Warmup
- [#35326](https://github.com/ggml-org/llama.cpp/pull/35326) opencl: spread the decode GEMV workgroups over the resident slots of compute units.
- [#34622](https://github.com/ggml-org/llama.cpp/pull/34622) opencl: add MUL_MAT_ID support for IQ experts, with an int8 dot prefill GEMM for iq4_xs
- [#35278](https://github.com/ggml-org/llama.cpp/pull/35278) opencl : use output offset for Q5 noshuffle GEMM for Adreno

#### 🐛 New Issues
- [#35452](https://github.com/ggml-org/llama.cpp/issues/35452) Misc. bug: Muse Glimmer 1.5 + draft-dflash2 (--split-mode tensor) crashes at ~10K prefill with ggml_new_object OOM and regresses acceptance on master (50283ac) 💬1
- [#35474](https://github.com/ggml-org/llama.cpp/issues/35474) Eval bug: draft-mtp (qwen4exp): crash on the request after a task that generated 0 tokens — kpool input buffer overruns the token-id input in the MTP draft graph `bug-unconfirmed` 💬1
- [#35406](https://github.com/ggml-org/llama.cpp/issues/35406) ggml-alloc: reusing an allocation plan with a newly broadcast input fails `bug-unconfirmed` 💬1
- [#35391](https://github.com/ggml-org/llama.cpp/issues/35391) Eval bug: GGUF conversion ignores sentence-transformers `max_seq_length`; all-MiniLM-L6-v2 embeds 512 tokens instead of 256 💬1
- [#35481](https://github.com/ggml-org/llama.cpp/issues/35481) common/jinja: string replace with a positive count is not implemented
- [#35479](https://github.com/ggml-org/llama.cpp/issues/35479) Eval bug: vram over usage `bug-unconfirmed`
- [#35437](https://github.com/ggml-org/llama.cpp/issues/35437) Eval bug: opencl: contiguous Q4_0 and Q8_0 view tensors are corrupted in MUL_MAT
- [#35435](https://github.com/ggml-org/llama.cpp/issues/35435) Eval bug: opencl: Q4_0 and Q8_0 SoA view tensors are corrupted in get_tensor
- [#35476](https://github.com/ggml-org/llama.cpp/issues/35476) Eval bug: Muse Glimmer 1.5 + draft-dflash2 crashes with CUDA illegal memory access mid-generation on single RTX 4060 Ti (Windows), crash follows high-acceptance speculation bursts `bug-unconfirmed`
- [#35459](https://github.com/ggml-org/llama.cpp/issues/35459) Eval bug: CUDA multi-GPU hangs on Windows when peer access is unsupported: peer-copy paths call `cudaMemcpyPeerAsync()` without checking `cudaDeviceCanAccessPeer()` `bug-unconfirmed`
- [#35456](https://github.com/ggml-org/llama.cpp/issues/35456) llama-server keep-alive timeout closes idle connections, breaking pooled HTTP clients
- [#35436](https://github.com/ggml-org/llama.cpp/issues/35436) Feature Request: LiquidLilly1 full-duplex speech-to-speech model (Lfm3AudioForConditionalGeneration + Caramel vocoder) `enhancement`
- [#35438](https://github.com/ggml-org/llama.cpp/issues/35438) Misc. bug: GPU is staying in high power state while idling (audio models) `bug-unconfirmed`
- [#35427](https://github.com/ggml-org/llama.cpp/issues/35427) Compile bug: ggml build fails with GGML_METAL_MACOSX_VERSION_MIN and GGML_METAL_EMBED_LIBRARY=OFF on SDK 26+ `bug-unconfirmed`
- [#35425](https://github.com/ggml-org/llama.cpp/issues/35425) probe
- [#35423](https://github.com/ggml-org/llama.cpp/issues/35423) UI uri-template expandTemplate pairs wrong parameter names when a variable value is empty
- [#35422](https://github.com/ggml-org/llama.cpp/issues/35422) Feature Request: Mixed precision Hot/Cold MoE expert quantization pool to account for highly asymmetrical expert usage. `enhancement`
- [#35420](https://github.com/ggml-org/llama.cpp/issues/35420) [Bug] ggml_ssm_scan: unvalidated ids tensor reads out-of-bounds state memory (silent garbage / SIGSEGV), and B/C with ne[1]==0 crashes the CPU kernel at its own nh % n_group guard (SIGFPE)
- [#35419](https://github.com/ggml-org/llama.cpp/issues/35419) [Bug] ggml_im2col with stride s0 == 0 crashes with SIGFPE — the output-size division runs before the OW > 0 assert can reject it
- [#35418](https://github.com/ggml-org/llama.cpp/issues/35418) [Bug] ggml_arange with step == 0 silently builds a tensor with ne[0] = INT64_MIN (ceilf(inf) -> int64 UB); only stop > start is checked
- [#35417](https://github.com/ggml-org/llama.cpp/issues/35417) [Bug] ggml_rope_ext with a zero-width input (ne[0] == 0) segfaults in the compute graph; the kernel's own n_dims <= ne0 assert never gets a chance
- [#35416](https://github.com/ggml-org/llama.cpp/issues/35416) [Bug] ggml_flash_attn_ext with k/v head-count dimension == 0 crashes with SIGFPE inside the ggml_can_mul_mat divisibility check
- [#35415](https://github.com/ggml-org/llama.cpp/issues/35415) [Bug] ggml_mul_mat_id does not bound-check expert ids: out-of-range ids silently produce garbage output and read at id-controlled offsets (SIGSEGV at large ids)
- [#35414](https://github.com/ggml-org/llama.cpp/issues/35414) [Bug] ggml_mul_mat with quantized src0 and K not a multiple of the block size silently computes wrong results (rel err ~1.0); the only guard that fires is an accidental transposition abort
- [#35412](https://github.com/ggml-org/llama.cpp/issues/35412) [Bug] ggml_quantize_chunk: n_per_row == 0 crashes with SIGFPE (the guard expression itself divides by zero); non-multiple n_per_row silently writes fewer bytes than the returned row_size
- [#35411](https://github.com/ggml-org/llama.cpp/issues/35411) Feature Request: add 'lcp' context checkpoint eviction strategy for agentic workloads `enhancement`
- [#35409](https://github.com/ggml-org/llama.cpp/issues/35409) Misc. bug: /v1/systemone aborts (GGML_ASSERT n_tokens_shared == 0) with an image and several questions on a non-causal decision model
- [#35402](https://github.com/ggml-org/llama.cpp/issues/35402) Eval bug: Muse-Glimmer-1.5-30B + draft-dflash2 on CUDA (Windows): "unparsed peg-native output" server error and unexpected server exits `bug-unconfirmed`
- [#35398](https://github.com/ggml-org/llama.cpp/issues/35398) RVV Q8_0/Q8_1 quantization uses dynamic frm instead of round-half-away-from-zero
- [#35393](https://github.com/ggml-org/llama.cpp/issues/35393) Muse Glimmer 1.5 + draft-dflash2 on Metal: occasional garbage tool-call arguments (placeholder "x"), never without the drafter
- [#35376](https://github.com/ggml-org/llama.cpp/issues/35376) Misc. bug: Qwen2 GGUF with attention.key_length=0 aborts on GGML_ASSERT `bug-unconfirmed`
- [#35375](https://github.com/ggml-org/llama.cpp/issues/35375) Misc. bug: ggml_rope_ext(n_dims=0) loops indefinitely; rope.dimension_count=0 aborts at first decode `bug-unconfirmed`
- [#35374](https://github.com/ggml-org/llama.cpp/issues/35374) Misc. bug: SIGFPE on model load from zero-valued GGUF metadata in load_arch_tensors `bug-unconfirmed`
- [#35370](https://github.com/ggml-org/llama.cpp/issues/35370) Android Snapdragon release: libggml-opencl.so hard-imports the OpenCL 3.0 symbol clCreateBufferWithProperties, so llama-server cannot start at all on pre-3.0 Adreno drivers
- [#35366](https://github.com/ggml-org/llama.cpp/issues/35366) Misc. bug: llama-server crashes when generating image embeddings with N-gram speculation `bug-unconfirmed`
- [#35363](https://github.com/ggml-org/llama.cpp/issues/35363) llama: synchronize() in llama_set_abort_callback() (or document abort_callback_data lifetime contract)
- [#35359](https://github.com/ggml-org/llama.cpp/issues/35359) Misc. bug: cann: HBM pool buffer under-allocation in ggml_cann_group_norm and ggml_cann_max_pool2d `bug-unconfirmed`
- [#35357](https://github.com/ggml-org/llama.cpp/issues/35357) Misc. bug: conv_2d_dw ignores the kernel strides; a non-contiguous kernel view is read out of bounds or gives wrong results (CUDA and CPU)

#### 🔒 Closed Issues
- [#34981](https://github.com/ggml-org/llama.cpp/issues/34981) Compile bug: ggml/src/ggml-cuda/internal-ops.cu
- [#23854](https://github.com/ggml-org/llama.cpp/issues/23854) Misc. bug: The title should ideally be less than 64 characters in length
- [#34949](https://github.com/ggml-org/llama.cpp/issues/34949) Eval bug: CUDA error: too many resources requested for launch in ggml_cuda_op_rms_norm_fused on Pascal (sm_61)
- [#34321](https://github.com/ggml-org/llama.cpp/issues/34321) Misc. bug: llama-imatrix: collect_imatrix: inconsistent size for CUDA0 (360448 vs 90112)
- [#35354](https://github.com/ggml-org/llama.cpp/issues/35354) Misc. bug: convert_hf_to_gguf.py fails for MiniCPM5-15B-A2.5B on newer versions of transformers
- [#32598](https://github.com/ggml-org/llama.cpp/issues/32598) Misc. bug: Hexagon: test-backend-ops POOL_2D fails for 128-wide kernels with padding on HTP0 (v73)
- [#35207](https://github.com/ggml-org/llama.cpp/issues/35207) Feature Request: preread moe layers on moe-cache creation
- [#35343](https://github.com/ggml-org/llama.cpp/issues/35343) Misc. bug: Running --moe-cache-fit in combination with --mmproj causes cudaMalloc OOM in llama-server
- [#35437](https://github.com/ggml-org/llama.cpp/issues/35437) Eval bug: opencl: contiguous Q4_0 and Q8_0 view tensors are corrupted in MUL_MAT
- [#35435](https://github.com/ggml-org/llama.cpp/issues/35435) Eval bug: opencl: Q4_0 and Q8_0 SoA view tensors are corrupted in get_tensor
- [#32764](https://github.com/ggml-org/llama.cpp/issues/32764) Feature Request: ggml-webgpu : expose all compatible adapters as separate devices
- [#35425](https://github.com/ggml-org/llama.cpp/issues/35425) probe

### Ollama (`ollama/ollama`)

**Stars:** 190,989 · **Open issues:** 5,330 · **Last push:** 1h ago

On December 22, 2026, there were no new releases for Ollama, but several important pull requests were merged, including enhancements to the mlxrunner for better handling of CUDA initialization errors and improvements to documentation regarding cloud model authentication. Notably, the integration work to reuse the setupVisionModel for text and OCR tests will streamline testing processes. However, a significant issue emerged, with users reporting that larger models crash on load with a CUDA error (0xc0000409), marking a regression from version 0.40.21 on Windows. Other new issues included concerns over compatibility with various file formats and enhancements for existing parsers, reflecting ongoing user feedback and the need for stability.

#### ✅ Merged PRs
- [#20777](https://github.com/ollama/ollama/pull/20777) mlxrunner: reject CUDA startup without a visible GPU
- [#20726](https://github.com/ollama/ollama/pull/20726) integration: reuse setupVisionModel for text and OCR tests
- [#20663](https://github.com/ollama/ollama/pull/20663) nemochonk: address review follow-ups
- [#20763](https://github.com/ollama/ollama/pull/20763) docs: clarify cloud model authentication
- [#20595](https://github.com/ollama/ollama/pull/20595) openai: accept blank tool call arguments
- [#20728](https://github.com/ollama/ollama/pull/20728) parsers: preserve explicit Glimmer calls to undeclared tools

#### 🐛 New Issues
- [#20755](https://github.com/ollama/ollama/issues/20755) larger models crash on load with 0xc0000409 / "CUDA error: shared object initialization failed" (regression from 0.40.21, Windows) `bug` 💬1
- [#20744](https://github.com/ollama/ollama/issues/20744) Prioritize open-source coding agents in the documentation
- [#20782](https://github.com/ollama/ollama/issues/20782) mistral-5-nano: library page advertises image input, but all tags are text-only `feature request`
- [#20776](https://github.com/ollama/ollama/issues/20776) Support importing KZ22 (.kz) checkpoints that restore to an existing GGUF
- [#20773](https://github.com/ollama/ollama/issues/20773) App: text files saved as UTF-16 or Windows-1252 reach the model as "[Binary file]"
- [#20769](https://github.com/ollama/ollama/issues/20769) mlxrunner/tokenizer: BPE encode spends most of its time hashing strings
- [#20767](https://github.com/ollama/ollama/issues/20767) App: attached .docx files are never read; the model gets "[Binary file]"
- [#20764](https://github.com/ollama/ollama/issues/20764) App: editing a message replaces attachments that share a file name
- [#20761](https://github.com/ollama/ollama/issues/20761) RTX 3080 Ti Laptop + muse-glimmer-1.5 (IQ3_S) crashes at load with illegal instruction / 0xc0000409 on Ollama 0.40.25 (cuda_v12)
- [#20753](https://github.com/ollama/ollama/issues/20753) Ctrl + K at the start of the prompt cuts a letter from the placeholder text and inserts a newline `bug`
- [#20751](https://github.com/ollama/ollama/issues/20751) Linux ROCm/CUDA iGPU: use_mmap: true ignored (always --load-mode dio), and memory accounting drops host-resident model buffers at full offload `bug`
- [#20743](https://github.com/ollama/ollama/issues/20743) harmony: parser keeps an unused copy of the whole streamed output
- [#20740](https://github.com/ollama/ollama/issues/20740) App: renaming a chat erases the contents of its attached files and images
- [#20738](https://github.com/ollama/ollama/issues/20738) Support Strands Decider v2 (Gemma 4 token readout) on the MLX engine

### LiteLLM (`BerriAI/litellm`)

**Stars:** 65,481 · **Open issues:** 6,499 · **Last push:** <1h ago

On December 22, 2026, there were no new releases for LiteLLM, but several notable features and fixes were merged. Key enhancements include the addition of persistent reasoning support for chat completions in PR #60433 and updates to the UI settings in PR #60086 to reflect agent change requests. Notable fixes were made for the semantic cache in PR #60432, fractional sampling rates in PR #60412, and routing issues in PR #60403. Among the newly reported issues, PR #60296 highlights a critical bug where the count_tokens API experiences 404 errors for certain models, indicating significant functionality concerns that may affect user experience.

#### ✅ Merged PRs
- [#60432](https://github.com/BerriAI/litellm/pull/60432) fix(proxy): read the semantic cache scope only from the identity the proxy stamps
- [#60433](https://github.com/BerriAI/litellm/pull/60433) feat(openai): support persistent reasoning on chat completions, messages and responses
- [#60086](https://github.com/BerriAI/litellm/pull/60086) feat(ui): report in UI settings when agent change requests are on
- [#60412](https://github.com/BerriAI/litellm/pull/60412) fix(argilla): honor fractional sampling rates and the configured batch size
- [#60411](https://github.com/BerriAI/litellm/pull/60411) fix(mlflow): leave tools and user in place for other loggers
- [#60404](https://github.com/BerriAI/litellm/pull/60404) fix(router): name the crossed budget in the deployment over-budget error
- [#60403](https://github.com/BerriAI/litellm/pull/60403) fix(router): route to deployments whose id contains a colon in usage-based routing
- [#60437](https://github.com/BerriAI/litellm/pull/60437) fix(proxy): drop top-level user_api_key_* fields from request bodies
- [#60402](https://github.com/BerriAI/litellm/pull/60402) fix(proxy): accept the documented sort_by=user_id on /key/list
- [#60313](https://github.com/BerriAI/litellm/pull/60313) fix(responses): decode managed vector_store_ids in configuration_update tools
- [#60266](https://github.com/BerriAI/litellm/pull/60266) fix(aws): sign explicit AWS keys without the env session token of another key
- [#60418](https://github.com/BerriAI/litellm/pull/60418) fix(proxy): replace a Granian worker that exits instead of stopping the instance
- [#60358](https://github.com/BerriAI/litellm/pull/60358) feat(mcp): record the MCP server id in tool call logs
- [#60345](https://github.com/BerriAI/litellm/pull/60345) feat(dashboard): add MCP page access helpers
- [#60317](https://github.com/BerriAI/litellm/pull/60317) feat(agents): list which agent settings can be displayed and clean URLs in them
- [#60388](https://github.com/BerriAI/litellm/pull/60388) feat(cost-map): set the Bedrock Kimi K3 and GLM 5.3 retirement date
- [#60385](https://github.com/BerriAI/litellm/pull/60385) refactor(agents): replace the change requests setting with a private switch until the feature is ready
- [#59615](https://github.com/BerriAI/litellm/pull/59615) fix(anthropic): resolve proxy model names in the native advisor tool's model
- [#59616](https://github.com/BerriAI/litellm/pull/59616) fix(anthropic): forward strict on OpenAI function tools to Claude
- [#58220](https://github.com/BerriAI/litellm/pull/58220) fix(proxy): tell a caller when a timed-out file or batch create will not show in their list
- [#59553](https://github.com/BerriAI/litellm/pull/59553) fix(proxy): count /{provider}/v1 file and batch calls like their /v1 twins in gateway requests
- [#59613](https://github.com/BerriAI/litellm/pull/59613) fix(router): fall back on a context window overflow in a streamed /v1/messages request to an OpenAI model
- [#60365](https://github.com/BerriAI/litellm/pull/60365) feat(cost-map): add Daybreak Red GPT-6.2 Cyber on Bedrock and make the GPT-6 Cyber rows text only
- [#60344](https://github.com/BerriAI/litellm/pull/60344) feat(proxy): name every role permission and the built-in roles
- [#60334](https://github.com/BerriAI/litellm/pull/60334) fix(proxy): backport #60268 model price check provider probe fix to rc/1.116.0
- [#60065](https://github.com/BerriAI/litellm/pull/60065) feat(agents): give agent changes a bounded transaction with typed refusals
- [#60271](https://github.com/BerriAI/litellm/pull/60271) test: remove vacuous unit tests and fix the flaky ones
- [#60297](https://github.com/BerriAI/litellm/pull/60297) fix(cost-map): update fal_ai HeyGen Video and Kling 4.5 Preview rates, add Iris360 rows
- [#60204](https://github.com/BerriAI/litellm/pull/60204) fix(streaming): keep provider_specific_fields on streamed image and audio chunks
- [#60337](https://github.com/BerriAI/litellm/pull/60337) feat(model-catalog): read the bedrock_supports_tool_call_streaming cost map field
- [#60292](https://github.com/BerriAI/litellm/pull/60292) feat(cost-map): add mistral Voxtral 3.1 audio models
- [#60332](https://github.com/BerriAI/litellm/pull/60332) feat(guardrails): let a guardrail update apply only to the version that was read
- [#59121](https://github.com/BerriAI/litellm/pull/59121) feat(agents): compare agent configurations as immutable snapshots
- [#59961](https://github.com/BerriAI/litellm/pull/59961) feat(mcp): add a view of an MCP server that leaves out stored secrets
- [#60315](https://github.com/BerriAI/litellm/pull/60315) fix(dashboard): show the alert save success message only when the save succeeds
- [#59149](https://github.com/BerriAI/litellm/pull/59149) feat(agents): add the setting that turns on agent change requests
- [#60316](https://github.com/BerriAI/litellm/pull/60316) feat(ui): add the diff view for proposed agent changes
- [#60268](https://github.com/BerriAI/litellm/pull/60268) fix(proxy): stop model price checks from calling provider servers
- [#59622](https://github.com/BerriAI/litellm/pull/59622) refactor(cost): write the half batch rates into the cost map instead of halving at bill time
- [#59466](https://github.com/BerriAI/litellm/pull/59466) fix(scim): send a single Content-Type header on /scim/v2 responses
- [#60298](https://github.com/BerriAI/litellm/pull/60298) feat(cost-map): add github_copilot Claude Opus 5.6 and Claude Sonnet 5.6
- [#60202](https://github.com/BerriAI/litellm/pull/60202) fix(router): return 404 for a Responses API id that names no deployment
- [#60293](https://github.com/BerriAI/litellm/pull/60293) fix(cost-map): move the removal date on 32 together_ai rows to 2027-01-04
- [#60294](https://github.com/BerriAI/litellm/pull/60294) fix(cost-map): move wandb DeepSeek-V3.1 retirement to 2026-12-21
- [#59944](https://github.com/BerriAI/litellm/pull/59944) feat(responses): forward storage_routing to OpenAI and Azure Responses API
- [#60291](https://github.com/BerriAI/litellm/pull/60291) feat(cost-map): add runwayml muse_video_2 and source muse_image_2 from the pricing page
- [#59848](https://github.com/BerriAI/litellm/pull/59848) refactor(proxy): remove Azure and Vertex AI from provider cost reconciliation
- [#59948](https://github.com/BerriAI/litellm/pull/59948) fix(anthropic): send the caller's MCP client beta alone with MCP toolsets on Chat Completions
- [#58776](https://github.com/BerriAI/litellm/pull/58776) feat(decisions): add provider for Eevo
- [#58966](https://github.com/BerriAI/litellm/pull/58966) fix(bedrock/claude_platform): filter rejected keys nested under a literal extra_body
- [#60278](https://github.com/BerriAI/litellm/pull/60278) chore(dev): add make lint-light and steer agents to the light checks
- [#60259](https://github.com/BerriAI/litellm/pull/60259) fix(databricks): backport #60252 to rc/1.116.0, drop a trailing reasoning-only assistant turn in json_object mode
- [#60252](https://github.com/BerriAI/litellm/pull/60252) fix(databricks): drop a trailing reasoning-only assistant turn in json_object mode
- [#60275](https://github.com/BerriAI/litellm/pull/60275) fix(proxy): answer context window overflow with code context_length_exceeded
- [#60212](https://github.com/BerriAI/litellm/pull/60212) fix(mcp): keep legacy subscription relays alive when one upstream is lost
- [#59942](https://github.com/BerriAI/litellm/pull/59942) fix(responses): accept content_part_buffer events as the first Responses WebSocket frame
- [#60258](https://github.com/BerriAI/litellm/pull/60258) fix(anthropic): stop billing streamed /v1/messages refusals that Anthropic does not charge
- [#59868](https://github.com/BerriAI/litellm/pull/59868) fix(ui): hide Delete on config.yaml MCP server cards
- [#59274](https://github.com/BerriAI/litellm/pull/59274) feat(ui): show and edit TPM/RPM limits in Default User Settings

#### 🐛 New Issues
- [#60296](https://github.com/BerriAI/litellm/issues/60296) [Bug]: count_tokens 404s for Bedrock Claude Fable 5.1/5.2, Opus 5.6 and Sonnet 5.6 (no token_count_model in cost map) `llm translation` `domain:llm-translation` `provider:bedrock` `priority:p2` 💬4
- [#60147](https://github.com/BerriAI/litellm/issues/60147) [Bug]: MCP gateway initialize omits upstream `instructions` for per-user-auth servers until a tools/list has run `priority:p2` `domain:mcp-gateway` 💬4
- [#60188](https://github.com/BerriAI/litellm/issues/60188) [Bug]: MCP subscription listener opens sessions to OpenAPI (`spec_path`) servers, and their 405 ends list_changed relaying for the whole session 💬3
- [#60217](https://github.com/BerriAI/litellm/issues/60217) [Bug]: Auto-router Activity tab is always empty — daily activity filters by strategy name (auto_router/...) instead of the router's model_group `llm translation` `priority:p2` `domain:spend-budgets` 💬2
- [#60129](https://github.com/BerriAI/litellm/issues/60129) [Bug]: DashScope/QwenCloud /v1/images/edits: qwencloud not routed to image edit config, and JSON images[] silently ignored `llm translation` `priority:p2` `domain:non-chat-apis` 💬2
- [#60280](https://github.com/BerriAI/litellm/issues/60280) [Bug]: GET /v1/batches passes alist_batches to guardrails but CallTypes rejects it `priority:p2` `domain:non-chat-apis` 💬1
- [#60198](https://github.com/BerriAI/litellm/issues/60198) [Bug]: openai/ and custom_openai/ streaming leak non-OpenAI finish_reason (e.g. vLLM "repetition") when it arrives in the same chunk as content `bug` `llm translation` `domain:llm-translation` `priority:p2` 💬1
- [#60139](https://github.com/BerriAI/litellm/issues/60139) [Bug]: Redacted spend log stores user_role as an enum class dump, not a string `llm translation` `priority:p2` `domain:spend-budgets` 💬1
- [#60137](https://github.com/BerriAI/litellm/issues/60137) [Bug]: message redaction leaves system, tools and metadata in spend logs `llm translation` `priority:p2` `domain:observability` 💬1
- [#60454](https://github.com/BerriAI/litellm/issues/60454) [Bug]: A pre-dispatch callback refusal puts an uncontacted ordered deployment in cooldown
- [#60446](https://github.com/BerriAI/litellm/issues/60446) [Bug]: Multipart transcription routing fields cause numeric type errors and HTTP 500 `llm translation`
- [#60445](https://github.com/BerriAI/litellm/issues/60445) [Bug]: Invalid x-litellm-num-retries returns HTTP 500 before routing `llm translation`
- [#60338](https://github.com/BerriAI/litellm/issues/60338) [Bug]: GET /team/list?user_id= fetches every team even when the user belongs to none `priority:p2` `domain:auth`
- [#60185](https://github.com/BerriAI/litellm/issues/60185) [Bug]: MCP tool loop on /v1/responses returns fake "[tool call ...]" text when it hits max_agentic_loops `llm translation` `domain:llm-translation` `provider:bedrock` `priority:p2`
- [#60192](https://github.com/BerriAI/litellm/issues/60192) [Feature]: Let MCP Gateway users explicitly disconnect a provider account from a single-server OAuth client `priority:p3` `domain:mcp-gateway`
- [#60216](https://github.com/BerriAI/litellm/issues/60216) [Feature]: intermediary 1.11x ghcr.io/berriai/litellm-database release `enhancement` `priority:p3` `domain:platform`
- [#60225](https://github.com/BerriAI/litellm/issues/60225) Responses bridge raises "Unknown items in responses API response" when an agentic-loop rail refuses a rerun `llm translation` `domain:llm-translation` `priority:p2`
- [#60232](https://github.com/BerriAI/litellm/issues/60232) [Bug]: Codex /v1/models?client_version= rebuilds the catalog on every call, holding the GIL for seconds `llm translation` `priority:p2` `domain:platform`
- [#60237](https://github.com/BerriAI/litellm/issues/60237) [Bug]: Team Usage silently narrows non-admin members to their own API keys, with no indication `domain:ui` `priority:p2`
- [#60152](https://github.com/BerriAI/litellm/issues/60152) [Bug]: LITELLM_LOCAL_MODEL_COST_MAP=True ignores a replacement model_prices_and_context_window_backup.json at startup `priority:p2` `domain:spend-budgets`
- [#60160](https://github.com/BerriAI/litellm/issues/60160) [Bug]: Codex loads only 3.2% of tests/e2e/AGENTS.md with its default instruction budget `llm translation` `domain:unknown` `priority:p3`
- [#60173](https://github.com/BerriAI/litellm/issues/60173) [Bug]: OTel failure spans export the provider's error text even with turn_off_message_logging, which can leak the prompt into trace backends `llm translation` `priority:p1` `domain:observability`

#### 🔒 Closed Issues
- [#26097](https://github.com/BerriAI/litellm/issues/26097) [Bug]: Self-hosted installation fail due to schema.prisma
- [#51230](https://github.com/BerriAI/litellm/issues/51230) [Bug]: `function.strict: true` is dropped when an OpenAI-format tool is sent to Anthropic
- [#40386](https://github.com/BerriAI/litellm/issues/40386) [Feature]: Filter Request Log and Usage by Project
- [#60147](https://github.com/BerriAI/litellm/issues/60147) [Bug]: MCP gateway initialize omits upstream `instructions` for per-user-auth servers until a tools/list has run
- [#60188](https://github.com/BerriAI/litellm/issues/60188) [Bug]: MCP subscription listener opens sessions to OpenAPI (`spec_path`) servers, and their 405 ends list_changed relaying for the whole session
- [#41111](https://github.com/BerriAI/litellm/issues/41111) [Feature]: Generic Guardrail API cannot return modified tool calls, only block them
- [#60095](https://github.com/BerriAI/litellm/issues/60095) fix(router): guardrail block on a retry does not end retries (statusless guardrail interventions are retried)
- [#60129](https://github.com/BerriAI/litellm/issues/60129) [Bug]: DashScope/QwenCloud /v1/images/edits: qwencloud not routed to image edit config, and JSON images[] silently ignored
- [#59765](https://github.com/BerriAI/litellm/issues/59765) [Bug]: Azure gpt-6-luna model metadata omits Decisions API endpoint
- [#59648](https://github.com/BerriAI/litellm/issues/59648) [Bug]: Vertex AI batches never set in_progress_at, completed_at / failed_at / cancelled_at or request_counts
- [#41035](https://github.com/BerriAI/litellm/issues/41035) Add Bourse as an OpenAI-compatible provider
- [#41068](https://github.com/BerriAI/litellm/issues/41068) Proposal: provider-neutral stream integrity adapter and state contract
- [#41248](https://github.com/BerriAI/litellm/issues/41248) [Feature]: Represent zero values in bar charts
- [#41277](https://github.com/BerriAI/litellm/issues/41277) [Feature]: Cut a stable release that includes the fireworks_ai thinking_blocks fix (#27881) — newest *-stable* tag is v1.83.14, which predates it
- [#60198](https://github.com/BerriAI/litellm/issues/60198) [Bug]: openai/ and custom_openai/ streaming leak non-OpenAI finish_reason (e.g. vLLM "repetition") when it arrives in the same chunk as content
- [#60116](https://github.com/BerriAI/litellm/issues/60116) [Bug]: MCP gateway tool calls still raise false llm_requests_hanging alerts after #54493 (synthetic MCP data has no litellm_call_id)
- [#60139](https://github.com/BerriAI/litellm/issues/60139) [Bug]: Redacted spend log stores user_role as an enum class dump, not a string
- [#59705](https://github.com/BerriAI/litellm/issues/59705) Fix "azure/eu/gpt-6.3-astra" entry in "model_prices_and_context_window.json"
- [#53698](https://github.com/BerriAI/litellm/issues/53698) [Bug]: Streaming drops provider_specific_fields (Gemini thought_signatures) on chunks that carry images

### Unsloth (`unslothai/unsloth`)

**Stars:** 84,905 · **Open issues:** 996 · **Last push:** <1h ago

On December 22, 2026, Unsloth released v0.1.940-beta, introducing significant auto-compaction improvements that enhance recovery across tool calls, file edits, and reasoning processes, along with the ability to connect Claude Desktop and Claude CLI to local models. Key merged pull requests included enhancements in the Unsloth Studio, such as the ability to keep the bnb-4bit quant state in AdaLN precompute and preserving org logos in the Model Hub, along with vital fixes for ongoing component stability. Notably, new issues emerged, including a feature request to address the 25 MB file upload limit in Unsloth Desktop for audio in chat and a bug regarding Vulkan inference failures on Intel Arc A770, signaling potential challenges for users on that hardware.

#### 🚀 New Releases
- [v0.1.940-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.940-beta) Compaction Improvements

#### ✅ Merged PRs
- [#24842](https://github.com/unslothai/unsloth/pull/24842) Studio: chain ngram-mod before DFlash2 for Muse Glimmer on CUDA
- [#24890](https://github.com/unslothai/unsloth/pull/24890) Fix the guard and installer tests that are red on main
- [#24894](https://github.com/unslothai/unsloth/pull/24894) Backend tests: plan shared launches on one xdist worker
- [#24891](https://github.com/unslothai/unsloth/pull/24891) Security audit: re-pin reviewed unsloth-zoo 2026.12.11 sites in the package scan baseline
- [#24835](https://github.com/unslothai/unsloth/pull/24835) Studio: keep bnb-4bit quant state in AdaLN precompute (offloaded Qwen-Image and FLUX.1 renders)
- [#24878](https://github.com/unslothai/unsloth/pull/24878) Studio: let a Remote Unsloth connection never run tools on this computer
- [#24883](https://github.com/unslothai/unsloth/pull/24883) Keep in-app browser downloads and report pages that fail to load
- [#24797](https://github.com/unslothai/unsloth/pull/24797) Studio: editable name in the profile picture sheet, newer model ID examples
- [#17476](https://github.com/unslothai/unsloth/pull/17476) fix(docker): keep ROCm release aliases separate from nightly
- [#18623](https://github.com/unslothai/unsloth/pull/18623) Studio: preserve & auto-fetch org logos in Model Hub and Chat model picker (Fixes #18252)
- [#24847](https://github.com/unslothai/unsloth/pull/24847) Studio: ROCm CPU expert misses for a spilled Qwen4 behind a slow slot
- [#24848](https://github.com/unslothai/unsloth/pull/24848) Studio: log the resident share when the spilled Qwen4 MTP floor turns MTP off
- [#24845](https://github.com/unslothai/unsloth/pull/24845) Studio: set the measured r15 llama.cpp pin switches inside their measured scope
- [#24846](https://github.com/unslothai/unsloth/pull/24846) Studio: keep the 24 GB DeepSeek-V4.1-Flash expert-first plan for fixed context lengths
- [#22199](https://github.com/unslothai/unsloth/pull/22199) Studio: offer xhigh on llama.cpp connections when the served template takes it
- [#19183](https://github.com/unslothai/unsloth/pull/19183) Studio chat export: name the model that wrote each reply in HTML and PDF
- [#24831](https://github.com/unslothai/unsloth/pull/24831) Studio: refill the MoE cache after a KV lend growth on 16 GB ROCm Gemma 4 launches
- [#24828](https://github.com/unslothai/unsloth/pull/24828) Studio: drop the DSpark drafter for an expert cache on 24 GB cards for DeepSeek-V4.1-Flash too
- [#24802](https://github.com/unslothai/unsloth/pull/24802) Studio: lend the KV tail on 16 GB CUDA and ROCm cards for Gemma 4 and Qwen4
- [#24791](https://github.com/unslothai/unsloth/pull/24791) Studio: profile picture picker as a tile sheet with an icon shape toggle
- [#24792](https://github.com/unslothai/unsloth/pull/24792) Studio: compute spilled Qwen4 expert misses on the CPU on slow GPU links
- [#24786](https://github.com/unslothai/unsloth/pull/24786) Studio: never split onto a Ryzen desktop iGPU, and size a masked HIP card instead of planning blind
- [#24795](https://github.com/unslothai/unsloth/pull/24795) Installers: pin unsloth>=2026.12.14 and unsloth-zoo>=2026.12.11
- [#24782](https://github.com/unslothai/unsloth/pull/24782) Studio: release closed Hub pages after failed searches
- [#24787](https://github.com/unslothai/unsloth/pull/24787) Keep GGUF vision working across chat turns and idle reloads
- [#24789](https://github.com/unslothai/unsloth/pull/24789) Desktop: add a macOS Hide from Dock option for menu-bar-only use
- [#24780](https://github.com/unslothai/unsloth/pull/24780) Studio: reduce repeated work in long chats, model search and hidden Desktop views
- [#24788](https://github.com/unslothai/unsloth/pull/24788) Support Muse Glimmer 1.5 NF4 and fix sliding cache and dual-GPU GRPO replay
- [#16659](https://github.com/unslothai/unsloth/pull/16659) Desktop preflight: recheck the fingerprint before reusing the launch capability answer
- [#24785](https://github.com/unslothai/unsloth/pull/24785) Studio: keep chat header icons on whole pixels when the context meter shows
- [#18464](https://github.com/unslothai/unsloth/pull/18464) Studio RAG: fail a scan past the OCR cap before OCR-ing any of it
- [#24783](https://github.com/unslothai/unsloth/pull/24783) Studio: lend the unreached KV tail to the expert cache on spilled 12 GB Gemma 4 and Inkling 2 launches
- [#24781](https://github.com/unslothai/unsloth/pull/24781) Studio: keep Qwen4 MTP on ROCm when spilled experts page from disk
- [#16657](https://github.com/unslothai/unsloth/pull/16657) Studio datasets: preview a Parquet folder with an empty shard the way training loads it
- [#24779](https://github.com/unslothai/unsloth/pull/24779) Studio: count FP4 tensors in a separate draft GGUF for the Blackwell 8-bit activation default
- [#24757](https://github.com/unslothai/unsloth/pull/24757) Studio: faster desktop app on Linux, with batched backend log lines and a lighter Reduce motion reset
- [#24777](https://github.com/unslothai/unsloth/pull/24777) Studio: point HTML preview repairs to the source in chat
- [#24778](https://github.com/unslothai/unsloth/pull/24778) Studio: keep the local context meter visible while generating and counting
- [#24695](https://github.com/unslothai/unsloth/pull/24695) Layer-major gradient accumulation: allow portable resume's save wrapper
- [#24775](https://github.com/unslothai/unsloth/pull/24775) Avoid repeating overlapping passages in automatic conversation recall
- [#24762](https://github.com/unslothai/unsloth/pull/24762) Studio: replay recordings and hear audio uploads in MLX chat, as GGUF does
- [#24773](https://github.com/unslothai/unsloth/pull/24773) Studio: turn off Qwen4 MTP when the refused expert cache leaves experts paging from disk
- [#24768](https://github.com/unslothai/unsloth/pull/24768) Studio: caption and OCR knowledge-base media with a loaded MLX vision model
- [#24767](https://github.com/unslothai/unsloth/pull/24767) Studio: swap an MLX chat model out for an image model inside a chat turn
- [#24774](https://github.com/unslothai/unsloth/pull/24774) Keep every compaction divider beside its tool and preserve measured context usage
- [#24766](https://github.com/unslothai/unsloth/pull/24766) Test preemption cleanup and deferred calls in Studio launch checks
- [#24751](https://github.com/unslothai/unsloth/pull/24751) Studio: don't send a filesystem MCP result to the model twice
- [#24770](https://github.com/unslothai/unsloth/pull/24770) Studio: keep llama.cpp draft compute buffers unshared on tensor-split launches
- [#24764](https://github.com/unslothai/unsloth/pull/24764) Resume saved GGUF replies when the answer fills the context window
- [#24765](https://github.com/unslothai/unsloth/pull/24765) Compile stable Tokenizers v1 and batch standard Studio chat formatting
- [#24769](https://github.com/unslothai/unsloth/pull/24769) Studio: opt into six measured llama.cpp pins (nucleus, route4, NemoChonk pair mix, Qwen3.5 order, server tail merge) where the build has them
- [#24756](https://github.com/unslothai/unsloth/pull/24756) Studio: don't add an MCP image twice when it also comes inline in JSON
- [#24642](https://github.com/unslothai/unsloth/pull/24642) Studio: pass --lora-scaled adapters on a Windows drive letter to llama.cpp
- [#24737](https://github.com/unslothai/unsloth/pull/24737) perf(studio): tokenize a speculative MLX chat prompt once
- [#24736](https://github.com/unslothai/unsloth/pull/24736) perf(studio): keep a loaded MLX model resident while idle
- [#24763](https://github.com/unslothai/unsloth/pull/24763) Studio: use 8-bit activations for FP4 weights on Blackwell (W4A8, fixes +3% perplexity on NemoChonk)
- [#24741](https://github.com/unslothai/unsloth/pull/24741) Studio: name the bundled runtime "Unsloth optimized llama.cpp"
- [#24745](https://github.com/unslothai/unsloth/pull/24745) Restore Studio compatibility checks and isolate CI test state
- [#24712](https://github.com/unslothai/unsloth/pull/24712) Studio: keep every slot at the whole context when llama-server parks KV (KV preemption + --kv-resident-seqs)
- [#24753](https://github.com/unslothai/unsloth/pull/24753) Keep later web sources visible when a long extract fills the result window
- [#24758](https://github.com/unslothai/unsloth/pull/24758) Give the frontend build job time to finish browser checks
- [#24760](https://github.com/unslothai/unsloth/pull/24760) Studio: keep the pending tool-call key hold for a first-field JSON answer while streaming
- [#24759](https://github.com/unslothai/unsloth/pull/24759) Studio: keep the Auto DSpark and expert placement when Extra Arguments only set a seed, threads or sampling
- [#24754](https://github.com/unslothai/unsloth/pull/24754) Use UTF-8 for the Gemma shared-context launch fixture
- [#24750](https://github.com/unslothai/unsloth/pull/24750) Keep repriced ROCm memory settings on text-only retries
- [#24755](https://github.com/unslothai/unsloth/pull/24755) Studio: keep Inkling-2's MoE experts on mmap when they fit in RAM (+60-65% decode on 8 GB cards)
- [#24744](https://github.com/unslothai/unsloth/pull/24744) Keep the final error visible when Studio shortens a failed command
- [#24732](https://github.com/unslothai/unsloth/pull/24732) Studio: recover dropped browser reads and show retry actions for unavailable lists

#### 🐛 New Issues
- [#24776](https://github.com/unslothai/unsloth/issues/24776) [Feature] Ability to see values set by "Auto" or "Default" inference settings `feature request` 💬1
- [#24752](https://github.com/unslothai/unsloth/issues/24752) [Bug] MCP image is added twice when returned as both ImageContent and inline JSON 💬2
- [#24771](https://github.com/unslothai/unsloth/issues/24771) [Bug] Unsloth Studio – Reproducible Vulkan inference failure on Intel Arc A770 `feature request` `bug` 💬1
- [#24881](https://github.com/unslothai/unsloth/issues/24881) [Feature] Remove 25 MB File Upload Limit in Unsloth Desktop for Audio in Chat `feature request` 💬1
- [#24840](https://github.com/unslothai/unsloth/issues/24840) [Bug] Unsloth Desktop crashes with SIGFPE in libwebkit2gtk-4.1 (divide-by-zero) when Wayland session temporarily loses all outputs (e.g. after RDP/krdp disconnect) — takes down embedded llama-server with it `feature request` `bug` 💬1
- [#24801](https://github.com/unslothai/unsloth/issues/24801) Claude Desktop card has no way to relaunch the app — connected-but-quit means terminal-only, and CLI-owned sessions die with the terminal 💬1
- [#24901](https://github.com/unslothai/unsloth/issues/24901) [Feature] Right Side Prompt and Notes Window `feature request`
- [#24899](https://github.com/unslothai/unsloth/issues/24899) [Bug] Vulkan llama-server aborts (GGML_ASSERT maxComputeWorkGroupCount, ggml-vulkan-common.h:299) on ~300K+ token prompts - Intel Arc B70, Studio build b13171
- [#24898](https://github.com/unslothai/unsloth/issues/24898) [Feature] Learned-memory cap is hardcoded at 2 KB per scope - make it configurable / raise the default
- [#24790](https://github.com/unslothai/unsloth/issues/24790) [Bug] Image model bnb-4bit - fails with quant_state is required `feature request` `bug`
- [#24868](https://github.com/unslothai/unsloth/issues/24868) It does not allow me to enter or modify the reasoning. `feature request` `bug`
- [#24798](https://github.com/unslothai/unsloth/issues/24798) [Bug] browser_screenshot captures the chat pane instead of the browser panel when a local HTML file preview is open `feature request` `bug`
- [#24862](https://github.com/unslothai/unsloth/issues/24862) [Bug] External connections: per-message MCP matches are appended to the tool block, so the whole prompt is read again on a new turn
- [#24867](https://github.com/unslothai/unsloth/issues/24867) [Bug] Unsloth not loading anything on GPU `feature request` `bug`
- [#24861](https://github.com/unslothai/unsloth/issues/24861) [Bug] Studio: custom OpenAI-compatible provider aborts on first transient 429/5xx instead of retrying before the stream starts
- [#24860](https://github.com/unslothai/unsloth/issues/24860) [Bug] Sandbox level High doesnt work on windows 11 when Unsloth is started without Admin mode `feature request` `bug`
- [#24844](https://github.com/unslothai/unsloth/issues/24844) [Bug] Compiled models silently ignore past_key_values in a manual decode step (Qwen3.5, Gemma 3, Granite): wrong logits, no error
- [#24843](https://github.com/unslothai/unsloth/issues/24843) [Bug] generate(..., past_key_values=prefix_cache) raises ValueError on Llama / Qwen3 / Mistral with transformers 5.24+ (regression of #497)
- [#24826](https://github.com/unslothai/unsloth/issues/24826) Allow inference keys to change the model per-request without full access key privileges (opt-in)
- [#24825](https://github.com/unslothai/unsloth/issues/24825) [Bug] `AdamW4bit._load_dense()` keeps non-contiguous strides on `exp_avg` / `exp_avg_sq`, corrupting `step()` `feature request` `bug`
- [#24824](https://github.com/unslothai/unsloth/issues/24824) [Bug] `remote_moe_shims._grouped_experts()` only checks `experts[0]` and serves stale weights if `experts[1:]` change `feature request` `bug`
- [#24823](https://github.com/unslothai/unsloth/issues/24823) [Feature]: computer use for llm with remote access or toggle `feature request`
- [#24822](https://github.com/unslothai/unsloth/issues/24822) [Bug] `fast_dequantize` and `fast_gemv` cached NF4 plans miss `offset` / `state2` / `code` / `absmax.data_ptr()` changes `feature request` `bug`
- [#24821](https://github.com/unslothai/unsloth/issues/24821) [Bug] Studio VAE `TileGraphs`: `_weights_print` skips `buffers()` and `_Park.park()` leaves recorded graphs alive `feature request` `bug`
- [#24805](https://github.com/unslothai/unsloth/issues/24805) [Feature] Allow starting a Temporary Chat with Characters `feature request`
- [#24804](https://github.com/unslothai/unsloth/issues/24804) [Feature] Add an option to start all new chats as Temporary Chat by default `feature request`
- [#24761](https://github.com/unslothai/unsloth/issues/24761) [Bug] Unsloth Studio startup throws a warning about not having `mslk` `feature request` `bug`

#### 🔒 Closed Issues
- [#24671](https://github.com/unslothai/unsloth/issues/24671) [Bug] GGML_CUDA_KEEPALIVE=1 (Studio Windows single-GPU default) causes a 3–4× decode regression with MTP speculative decoding
- [#24213](https://github.com/unslothai/unsloth/issues/24213) [Bug] Inkling 2: decode attention falls back to CPU on Metal since llama.cpp b12966 (2x–5x slower generation)
- [#24554](https://github.com/unslothai/unsloth/issues/24554) [Bug] chat completion api, system role message sent at end of lit missing and sent to the beginning
- [#24674](https://github.com/unslothai/unsloth/issues/24674) [Bug] LFM3-Audio-2B (MLX 4-bit) not listed in Audio page; TTS in chat inconsistent
- [#24692](https://github.com/unslothai/unsloth/issues/24692) [Bug] Windows block_swap double-counts host buffers when pagefile exists (_host_swaps=True) and uncapped 15% _host_reserve causes unnecessary disk spill & pageable copies on 96GB RAM
- [#24691](https://github.com/unslothai/unsloth/issues/24691) [Bug] Layer-major gradient accumulation is silently disabled on SFTTrainer because _INSTANCE_OK misses _save_optimizer_and_scheduler
- [#24207](https://github.com/unslothai/unsloth/issues/24207) [Bug] Проблема с переключением моделей семейства audio-cpp/audio.cpp-gguf/MossFormer2-GGUF
- [#24752](https://github.com/unslothai/unsloth/issues/24752) [Bug] MCP image is added twice when returned as both ImageContent and inline JSON
- [#22638](https://github.com/unslothai/unsloth/issues/22638) [Bug] Improper --lora-scaled Parameter Formatting - Breaking llama.cpp Compatibility
- [#23705](https://github.com/unslothai/unsloth/issues/23705) [Bug] Regression since v0.1.932-beta: RAG linked-folder PDF OCR loop blocks backend and breaks model loading
- [#24651](https://github.com/unslothai/unsloth/issues/24651) [Bug] Desktop AppImage (0.1.939-beta): WebKitWebProcess SIGTRAP crash-loop on Arch/CachyOS after loading a model when libayatana-appindicator is missing
- [#24705](https://github.com/unslothai/unsloth/issues/24705) [Feature] Toggle to switch from Mbit/s to MB/s

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,263 · **Open issues:** 455 · **Last push:** <1h ago

On December 22, 2026, AIBrix saw no new releases, but several notable merged pull requests contributed to its ongoing development. Key updates included fixes to the vLLM Quickstart and enhancements to multimodal image samples, while a bug was resolved pertaining to the resolution of LoRA adapters for remote TokenizerPool lookups. Among the newly reported issues, the bug #3958 regarding the POST /v1/videos/sync endpoint returning an HTTP 502 error without a specified routing strategy stands out as a significant concern. Additionally, performance enhancements are being proposed in issue #3965, which focuses on streaming ready input rows in order to optimize batch processing. Overall, the day's developments reflect continued improvements and refinements within the project.

#### ✅ Merged PRs
- [#3906](https://github.com/vllm-project/aibrix/pull/3906) [Docs] Fix vLLM Quickstart and update vLLM and SGLang ModelWarmup samples
- [#3964](https://github.com/vllm-project/aibrix/pull/3964) [Bug][Gateway] Default /v1/videos/sync to least-request routing
- [#3957](https://github.com/vllm-project/aibrix/pull/3957) [Feat][Docs] Add multimodal image samples and fix Qwen2.5-Omni Gateway access
- [#3739](https://github.com/vllm-project/aibrix/pull/3739) [Bug] Resolve LoRA adapter to base model for remote TokenizerPool lookup

#### 🐛 New Issues
- [#3965](https://github.com/vllm-project/aibrix/issues/3965) [Perf][Batch] Stream ready input rows in order and refill the request-lock prefetch window `kind/misc` `area/batch` 💬4
- [#3958](https://github.com/vllm-project/aibrix/issues/3958) [Bug] POST /v1/videos/sync returns HTTP 502 when no routing strategy is specified `kind/bug` `help wanted` `area/gateway` `area/website` 💬3
- [#3966](https://github.com/vllm-project/aibrix/issues/3966) [Feature][Batch] Show where a batch job is waiting and where it spent time `kind/misc` `area/batch` 💬3
- [#3959](https://github.com/vllm-project/aibrix/issues/3959) [Bug] KPA reactivates workloads using expired pod metrics `kind/bug` `area/orchestration` 💬3
- [#3962](https://github.com/vllm-project/aibrix/issues/3962) [Bug] PD TokenLoadTracker ignores per-profile tokenLoadSessionTTLSeconds during session sweep `kind/bug` `area/gateway` 💬2
- [#3971](https://github.com/vllm-project/aibrix/issues/3971) [Feat][Batch] Expose aiohttp connection pool wait and reuse in HTTP telemetry `kind/feature` `area/batch` 💬1
- [#3963](https://github.com/vllm-project/aibrix/issues/3963) [Bug] PodAutoscaler conflict tracking leaks stale target claims on retargeting and invalid specs `kind/bug` `area/orchestration` 💬1

#### 🔒 Closed Issues
- [#3958](https://github.com/vllm-project/aibrix/issues/3958) [Bug] POST /v1/videos/sync returns HTTP 502 when no routing strategy is specified
- [#3738](https://github.com/vllm-project/aibrix/issues/3738) [Bug] LoRA requests fail remote vLLM tokenizer discovery in TokenizerPool and silently fall back to character tokenizer

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,841 · **Open issues:** 825 · **Last push:** <1h ago

On December 22, 2026, there were no new releases for the Semantic Router project. However, significant progress was made with the merging of two notable pull requests: #9349, which ensures a Chat stream concludes neatly after a finish reason, and #7205, which guarantees that every Chat choice is read in the response guard. In terms of new issues, #9580 highlights the need for a frontmatter description on 89 documentation pages, while #9565 addresses a bug where a Router replica fails to become ready if it starts with an invalid IntelligentRoute. Additionally, #9625 raised concerns over standalone health checks incorrectly passing despite early termination or timeouts of 200 responses.

#### ✅ Merged PRs
- [#9349](https://github.com/vllm-project/semantic-router/pull/9349) [Bug] Complete a Chat stream that ends cleanly after a finish reason
- [#7205](https://github.com/vllm-project/semantic-router/pull/7205) [Bug] Read every Chat choice in the response guard

#### 🐛 New Issues
- [#9580](https://github.com/vllm-project/semantic-router/issues/9580) [Docs] Add a frontmatter description to 89 docs pages `accepted` `wg/developer-experience-ecosystem` `documentation` 💬6
- [#9565](https://github.com/vllm-project/semantic-router/issues/9565) [Bug] A Router replica that starts while the IntelligentRoute is invalid never becomes ready `bug` `accepted` `ready-for-dev` `wg/enterprise-environment` 💬3
- [#9625](https://github.com/vllm-project/semantic-router/issues/9625) [Bug] Standalone health checks pass when a 200 response ends early or times out `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#9623](https://github.com/vllm-project/semantic-router/issues/9623) [Bug] Upstream retries are counted even when backoff is interrupted `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#9579](https://github.com/vllm-project/semantic-router/issues/9579) [Docs] Split the ten docs pages over the length limit `accepted` `wg/developer-experience-ecosystem` `documentation` 💬3
- [#9604](https://github.com/vllm-project/semantic-router/issues/9604) [Bug] policy_eval crashes on one scored task and reports zero gain with zero folds `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬3
- [#9603](https://github.com/vllm-project/semantic-router/issues/9603) [Bug] sr-bench counts the article "a" as choice A in multiple-choice answers `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬3
- [#9620](https://github.com/vllm-project/semantic-router/issues/9620) [Bug] multi_factor counts a shared queue twice when adding a reasoning effort `bug` `accepted` `in-progress` `wg/mom-routing` 💬3
- [#9622](https://github.com/vllm-project/semantic-router/issues/9622) [Bug] Looper's tool_call_args filter scores sibling fields after arguments `bug` `accepted` `in-progress` `wg/mom-routing` 💬3
- [#9523](https://github.com/vllm-project/semantic-router/issues/9523) [Bug] Ignore .sr-bench/ runtime artifacts in .gitignore `bug` `accepted` `wg/developer-experience-ecosystem` 💬3
- [#9600](https://github.com/vllm-project/semantic-router/issues/9600) [Bug] Helm upgrade leaves old IntelligentPool and IntelligentRoute CRDs, so new route fields are pruned or rejected `bug` `accepted` `ready-for-dev` `wg/enterprise-environment` 💬2
- [#9474](https://github.com/vllm-project/semantic-router/issues/9474) [Bug] A Builder or DSL replace deploy drops recipe, decision and model fields the DSL cannot state `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬2
- [#9475](https://github.com/vllm-project/semantic-router/issues/9475) [Bug] /v1/images/edits refuses the multipart requests OpenAI SDKs send `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#9473](https://github.com/vllm-project/semantic-router/issues/9473) [Bug] A recipe PUT with entrypoints drops each entrypoint's client_auth and other options `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#9490](https://github.com/vllm-project/semantic-router/issues/9490) [Test] Cover least-request tie-breaking between distinct endpoints `enhancement` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#9557](https://github.com/vllm-project/semantic-router/issues/9557) [Bug] Looper internal hops lose masking registry principal and session scope `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#9581](https://github.com/vllm-project/semantic-router/issues/9581) [Docs] Show harness versions in the support matrix, not as notes in user pages `accepted` `wg/developer-experience-ecosystem` `documentation` 💬2
- [#9664](https://github.com/vllm-project/semantic-router/issues/9664) [Bug] sr-bench fault summary order changes when the service restarts `accepted` `wg/evaluation-quality` 💬1
- [#9658](https://github.com/vllm-project/semantic-router/issues/9658) [Bug] A user message that Claude Code sends with a tool result is routed as a tool turn `needs-acceptance` `wg/mom-routing`
- [#9665](https://github.com/vllm-project/semantic-router/issues/9665) [Bug] Live recipe conformance fails on hosted CPU runners: the long-context probe's decision times out, d3-mini is killed for memory, and three recipes don't fit one job `bug` `accepted` `wg/evaluation-quality`
- [#9657](https://github.com/vllm-project/semantic-router/issues/9657) [Bug] A response_guard rule that reads the request passes every answer on held tool turns `needs-acceptance` `wg/mom-routing`
- [#9656](https://github.com/vllm-project/semantic-router/issues/9656) [Bug] on_refusal misses refusals from fallback candidates and refusals streamed in words `needs-acceptance` `wg/data-plane-networking`
- [#9661](https://github.com/vllm-project/semantic-router/issues/9661) [Bug] Recipe Preview fails on every recipes/ PR: d3-mini needs 18.9 GiB on a 16 GB runner `needs-acceptance` `wg/mom-routing`
- [#9655](https://github.com/vllm-project/semantic-router/issues/9655) [Bug] A Responses request with metadata can't reach an Anthropic Messages backend `needs-acceptance` `wg/data-plane-networking`
- [#9653](https://github.com/vllm-project/semantic-router/issues/9653) [Bug] Chat clients of Messages and Responses backends get chunks without created `needs-acceptance` `wg/data-plane-networking`
- [#9654](https://github.com/vllm-project/semantic-router/issues/9654) [Bug] DuckDuckGo snippetPattern cuts snippets at the first bold term when text sits between bold runs `needs-acceptance` `wg/developer-experience-ecosystem`
- [#9652](https://github.com/vllm-project/semantic-router/issues/9652) [Bug] A labelled or mixed-case domain condition loses the matched domain's `model_scores` `needs-acceptance` `wg/mom-routing`
- [#9651](https://github.com/vllm-project/semantic-router/issues/9651) [Bug] Router Memory stores nothing for a Messages history with signed thinking `needs-acceptance` `wg/agentic-context`
- [#9629](https://github.com/vllm-project/semantic-router/issues/9629) [Bug] multi_factor doesn't count requests served by a fallback model `bug` `needs-acceptance` `wg/data-plane-networking`

#### 🔒 Closed Issues
- [#3179](https://github.com/vllm-project/semantic-router/issues/3179) [Test] Cover supported selector algorithms end to end and retire stale cases
- [#5655](https://github.com/vllm-project/semantic-router/issues/5655) [Bug] Chat stream fails at EOF even after receiving a valid finish_reason
- [#6808](https://github.com/vllm-project/semantic-router/issues/6808) [Bug] Response guard checks only the primary answer and misses unsafe alternate choices
- [#9580](https://github.com/vllm-project/semantic-router/issues/9580) [Docs] Add a frontmatter description to 89 docs pages
- [#9341](https://github.com/vllm-project/semantic-router/issues/9341) [Bug] tokens_per_unit never reconciles the provider's prompt tokens, so spend runs past the cap
- [#9077](https://github.com/vllm-project/semantic-router/issues/9077) [Feature] Shared teacher-KL function for classifier training
- [#9286](https://github.com/vllm-project/semantic-router/issues/9286) [Bug] A shared YAML anchor turns a decision priority into a string in the CLI
- [#9443](https://github.com/vllm-project/semantic-router/issues/9443) [Bug] Dashboard user, audit log and sign-up search miss non-ASCII text typed as stored
- [#8537](https://github.com/vllm-project/semantic-router/issues/8537) [Bug] Router restarts after 10 minutes of model download on Kubernetes, though the startup probe allows 60
- [#4382](https://github.com/vllm-project/semantic-router/issues/4382) [Feature] Identify Valkey connections via CLIENT SETINFO LIB-NAME for usage attribution
- [#9581](https://github.com/vllm-project/semantic-router/issues/9581) [Docs] Show harness versions in the support matrix, not as notes in user pages
- [#9428](https://github.com/vllm-project/semantic-router/issues/9428) [Feature] Remove the unreachable ground-truth path from the router hallucination evaluator
- [#5297](https://github.com/vllm-project/semantic-router/issues/5297) [Feature] Model runtime: quantized d3-turbo (state-once) packages, NVFP4 first
- [#7770](https://github.com/vllm-project/semantic-router/issues/7770) [Bug] Helm PrometheusRule replaces alert thresholds set to 0 with the chart defaults

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*