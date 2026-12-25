# 📡 AI Ecosystem Digest — 2026-12-25

> Generated 2026-12-25 02:54 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 160,352 | 3 | 41 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 139,941 | 25 | 4 | 21 | 7 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,238 | 0 | 0 | 0 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,612 | 3 | 1 | 0 | 3 |
| [OpenCode](https://github.com/anomalyco/opencode) | 236,044 | 32 | 21 | 16 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,567 | 17 | 23 | 1 | 5 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,752 | 172 | 102 | 155 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 276,006 | 6 | 3 | 1 | 3 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,541 | 65 | 11 | 24 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,181 | 34 | 6 | 25 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 140,585 | 20 | 10 | 27 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 191,304 | 2 | 5 | 2 | 1 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,802 | 21 | 18 | 100 | 2 |
| [Unsloth](https://github.com/unslothai/unsloth) | 85,131 | 21 | 12 | 178 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,270 | 7 | 3 | 4 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,907 | 28 | 18 | 19 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** released multiple versions including rust-v0.181.0-alpha.21 and numerous earlier alpha versions.  
- **Qwen Code** launched v0.31.1 and various nightly builds, enhancing its functionality.  
- **Claude Code** addressed a critical bug with model behaviors in its latest v2.1.358 release.  
- **OpenClaw** identified a bug related to environment variables crashing several commands, generating significant user interest with [this issue](https://github.com/openclaw/openclaw/issues/232033) drawing 4 comments.  
- **OpenAI Codex** raised attention with an issue about model limitations in generating music, accumulating 43 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 160,352 · **Open issues:** 12,675 · **Last push:** 2h ago

On December 25, 2026, Claude Code released version 2.1.358, which includes an enhancement for Windows that improves the auto mode feature by allowing it to check an `rm` command in Git Bash when the target is not fully specified, thus avoiding unnecessary prompts. In terms of issues, several new concerns have been raised, notably issue #120399 regarding the model's tendency to write to temporary directories outside of approved folders, despite existing restrictions. Additionally, issue #120400 highlights a bug in the desktop sidebar concerning an overly complex "Move" submenu, while issue #120398 requests that the Windows native installer add the user's local bin directory to the PATH. Overall, the day was characterized by meaningful updates and the surfacing of relevant user feedback on the platform's functionality.

#### 🚀 New Releases
- [v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) v2.1.358

#### 🐛 New Issues
- [#120399](https://github.com/anthropics/claude-code/issues/120399) Model keeps writing to tmp outside approved folders, despite explicit rules forbidding it 💬1
- [#120400](https://github.com/anthropics/claude-code/issues/120400) [BUG] Desktop sidebar: the "Move" submenu buries filing a session three menus deep to make room for a redundant Move up / Move down `bug`
- [#120398](https://github.com/anthropics/claude-code/issues/120398) Windows native installer should add ~\.local\bin to the user PATH `enhancement` `platform:windows` `area:installation`

#### 🔒 Closed Issues
- [#114078](https://github.com/anthropics/claude-code/issues/114078) VS Code config-cache process starts an MCP OAuth token refresh and exits before saving the new tokens
- [#117717](https://github.com/anthropics/claude-code/issues/117717) [BUG] MCP tool result: structuredContent replaces the text content even without an outputSchema; the result is lost
- [#117193](https://github.com/anthropics/claude-code/issues/117193) /reload-plugins never retries a failed plugin MCP server; the promised 15-minute automatic retry does not happen in the session
- [#115984](https://github.com/anthropics/claude-code/issues/115984) Feature request: hot-reload MCP servers without restarting the session
- [#114732](https://github.com/anthropics/claude-code/issues/114732) Bug: MCP tool approval prompts can't be answered in Claude project threads.
- [#114025](https://github.com/anthropics/claude-code/issues/114025) MCP tools of connected servers become "no longer available" mid-session when another server finishes connecting
- [#113865](https://github.com/anthropics/claude-code/issues/113865) [FEATURE] Opt-in claude.ai connectors per project
- [#113862](https://github.com/anthropics/claude-code/issues/113862) [BUG] `/mcp` re-authenticate revokes the just-saved OAuth token (Google Docs/Drive MCP connectors) → permanent 401 "needs sign-in" loop
- [#113784](https://github.com/anthropics/claude-code/issues/113784) [BUG] Desktop 2.1.334: stdio MCP server (mcp-remote) stays Connected with 23 tools, but its tools are removed from the session ("no longer available") and never re-announced
- [#119242](https://github.com/anthropics/claude-code/issues/119242) Shopify plugin theme_commit reports success but changes never persist to the live theme
- [#119075](https://github.com/anthropics/claude-code/issues/119075) [BUG] Windows: uv-based extension spawns with a visible blank console window on second launch (first launch is hidden)
- [#118469](https://github.com/anthropics/claude-code/issues/118469) Gmail connector hides all automated Anthropic mail, including admin usage notices
- [#118156](https://github.com/anthropics/claude-code/issues/118156) Indeed MCP server: invalid_client / "Client not allowed" after successful OAuth (same pattern as #47185)
- [#117860](https://github.com/anthropics/claude-code/issues/117860) MCP OAuth: concurrent Claude Code sessions reuse a refresh token another session already rotated, so servers with refresh-token reuse detection revoke the whole grant
- [#115796](https://github.com/anthropics/claude-code/issues/115796) MCP OAuth: connect timeout retries an already-completed token refresh with the rotated refresh token, strict servers revoke the grant
- [#115577](https://github.com/anthropics/claude-code/issues/115577) [Model behavior] Agent stalled a simple QA sign-in for ~15 min, routed around a broken MCP via Chrome, and refused to file feedback
- [#115238](https://github.com/anthropics/claude-code/issues/115238) MCP tool arguments typed `["null", "string"]` or `anyOf` string/null are sent as numbers when they look like numbers
- [#114901](https://github.com/anthropics/claude-code/issues/114901) Please enable the Gmail mcp connector to ask for sending email rights in the co…
- [#114070](https://github.com/anthropics/claude-code/issues/114070) Claude builds on untested assumptions about how Claude apps choose MCP connectors, then contradicts itself across sessions
- [#114057](https://github.com/anthropics/claude-code/issues/114057) [FEATURE] Proton Mail connector, like the Gmail connector
- [#114011](https://github.com/anthropics/claude-code/issues/114011) [BUG] HTTP MCP server that is not ready at session start is never retried (ECONNREFUSED sticks for the whole session)
- [#113936](https://github.com/anthropics/claude-code/issues/113936) [FEATURE] An App Store connector: Claude can complain everywhere except the one store that sells Claude
- [#113729](https://github.com/anthropics/claude-code/issues/113729) Il faut que vous vous intégriez à la fois dans la conversation principale du pr…
- [#113668](https://github.com/anthropics/claude-code/issues/113668) deniedMcpServers does not block claude.ai connectors in Claude Desktop Code sessions
- [#113666](https://github.com/anthropics/claude-code/issues/113666) [GitHub integration] Connector not loading in web sessions
- [#119115](https://github.com/anthropics/claude-code/issues/119115) [DOCS]
- [#119028](https://github.com/anthropics/claude-code/issues/119028) Ecosystem: Soloknuckle hooks/MCP hygiene gate for Claude Code
- [#117965](https://github.com/anthropics/claude-code/issues/117965) In chatgpt we can add more than one shopify store with mcp. But its unfortunate…
- [#117539](https://github.com/anthropics/claude-code/issues/117539) [BUG] Cowork/Code shared-pool fails with "sequence item 7: expected str instance, coroutine found" on a large tools/list (Home Assistant MCP, /api/mcp)
- [#117008](https://github.com/anthropics/claude-code/issues/117008) URL elicitation of a tool call retried after step-up re-auth is answered without a dialog ("received during initialization")
- [#116105](https://github.com/anthropics/claude-code/issues/116105) [FEATURE] OTel: names-only option for MCP server/tool and skill names
- [#115958](https://github.com/anthropics/claude-code/issues/115958) [DOCS] `$.mcp.call` in a hooks module can return the `<persisted-output>` stand-in, which the plugin API docs don't mention
- [#115957](https://github.com/anthropics/claude-code/issues/115957) Local MCP connectors launched twice on every app startup (duplicate processes)
- [#115842](https://github.com/anthropics/claude-code/issues/115842) [BUG] Desktop Code tab loads MCP servers from both ~/.claude.json and claude_desktop_config.json, listing every tool twice
- [#115075](https://github.com/anthropics/claude-code/issues/115075) [GitHub integration] Unable to access private repositories despite successful GitHub App installation
- [#114970](https://github.com/anthropics/claude-code/issues/114970) [FEATURE] MCP servers are all spawned at session start, no way to make one start only when it's needed
- [#114747](https://github.com/anthropics/claude-code/issues/114747) [BUG] ToolSearch returns tool_reference without schema; Claude makes zero MCP calls (2.1.327)
- [#114207](https://github.com/anthropics/claude-code/issues/114207) Built-in Plaid plugin is not available in Claude Code sessions in the desktop app
- [#114162](https://github.com/anthropics/claude-code/issues/114162) [Desktop] Project "Custom view" artifacts never get the host tools bridge (capabilities.mcp host servers)
- [#114029](https://github.com/anthropics/claude-code/issues/114029) Locally hosted MCP's can't connect as Projects is on a cloud environment. Big s…
- [#113877](https://github.com/anthropics/claude-code/issues/113877) [BUG] Desktop: Code sessions started from the new-session screen don't get a desktop extension's tools

### OpenAI Codex (`openai/codex`)

**Stars:** 139,941 · **Open issues:** 30,877 · **Last push:** <1h ago

On December 25, 2026, the OpenAI Codex ecosystem saw multiple releases of the rust-v0.181.0-alpha series, with versions 0.181.0-alpha.21 down to 0.181.0-alpha.15 being released, each marking incremental updates and improvements. Significant merged pull requests included enhancements to the MCP executor's handling of oversized replies, a fix for race conditions in directory creation for memory notes, and enhancements for ensuring persistent goal indicators on TUI footers. Additionally, a notable new issue was raised regarding models generating MIDI and music notation without utilizing the "sound" plugin, which has garnered community attention. Overall, the day reflected routine maintenance but highlighted the ongoing discussions around functionality and user experience.

#### 🚀 New Releases
- [rust-v0.181.0-alpha.21](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.21) 0.181.0-alpha.21
- [rust-v0.181.0-alpha.20](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.20) 0.181.0-alpha.20
- [rust-v0.181.0-alpha.19](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.19) 0.181.0-alpha.19
- [rust-v0.181.0-alpha.18](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.18) 0.181.0-alpha.18
- [rust-v0.181.0-alpha.17](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.17) 0.181.0-alpha.17
- [rust-v0.181.0-alpha.16](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.16) 0.181.0-alpha.16
- [rust-v0.181.0-alpha.15](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.15) 0.181.0-alpha.15

#### ✅ Merged PRs
- [#70646](https://github.com/openai/codex/pull/70646) Restrict new rollout logs and the session index to their owner on Unix
- [#70628](https://github.com/openai/codex/pull/70628) Keep MCP executor stdio open after recoverable oversized replies
- [#70622](https://github.com/openai/codex/pull/70622) Avoid quadratic storage when truncating paths in the TUI
- [#70621](https://github.com/openai/codex/pull/70621) Keep persistent goal indicators on one TUI footer row when paging
- [#70618](https://github.com/openai/codex/pull/70618) Notify app-server clients when the default model list changes
- [#70617](https://github.com/openai/codex/pull/70617) Expose the installed package path in plugin summaries
- [#70614](https://github.com/openai/codex/pull/70614) Notify clients of background changes to the non-curated plugin cache
- [#70606](https://github.com/openai/codex/pull/70606) Track model list changes and prevent stale cache loads after denial
- [#70568](https://github.com/openai/codex/pull/70568) Stabilize the MCP catalog prewarm cancellation test
- [#70565](https://github.com/openai/codex/pull/70565) Omit extension metrics when the session has no active exporter
- [#70558](https://github.com/openai/codex/pull/70558) Keep skill metrics tied to the originating turn
- [#70557](https://github.com/openai/codex/pull/70557) Build V2 memory prompts with `PromptFragment::from_fragment`
- [#70556](https://github.com/openai/codex/pull/70556) Read Search MCP settings directly from the step config
- [#70554](https://github.com/openai/codex/pull/70554) Downgrade `etherparse` to `0.15.1` in the Linux sandbox and enable `std`
- [#70552](https://github.com/openai/codex/pull/70552) Hand off the session startup persistence guard without holding a mutex
- [#70550](https://github.com/openai/codex/pull/70550) Reuse the cursor fingerprint when sizing skill read pages
- [#70549](https://github.com/openai/codex/pull/70549) Preserve offline remote environments across worker spawn and resume
- [#70545](https://github.com/openai/codex/pull/70545) Serialize cloud catalog refreshes and snapshots with a semaphore
- [#70544](https://github.com/openai/codex/pull/70544) Fix a race when creating directories for ad hoc memory notes
- [#70541](https://github.com/openai/codex/pull/70541) Use `serialized_json_bytes` to measure skill tool output size
- [#70539](https://github.com/openai/codex/pull/70539) Bind MCP plugin reads and cache entries to the selected filesystem

#### 🐛 New Issues
- [#70477](https://github.com/openai/codex/issues/70477) Models generate MIDI, music notation, or compose music at all without using the "sound" plugin `bug` `model-behavior` `CLI` 💬43
- [#70449](https://github.com/openai/codex/issues/70449) Codex app on Windows: GPT-6.3 Astra Max flags "Hello." as an invalid prompt `bug` `model-behavior` `windows-os` `app` 💬9
- [#70509](https://github.com/openai/codex/issues/70509) [Windows 11 25H2][Desktop build 48034] Custom sidebar section fails to expand or collapse with “Failed to update section” after update `bug` `windows-os` `app` 💬4
- [#70642](https://github.com/openai/codex/issues/70642) [Composer Predictions] Iterative feedback can maintain a third-party dialogue role in ChatGPT — exploratory behavior report `bug` `model-behavior` 💬2
- [#70644](https://github.com/openai/codex/issues/70644) core/exec-server: shell_snapshot and spawn_child_async still use pre_exec on macOS, forcing fork() instead of posix_spawn `bug` `CLI` `tool-calls` `performance` 💬1
- [#70508](https://github.com/openai/codex/issues/70508) False positive cybersecurity detection interrupts legitimate C++ code reviews and testing `bug` `code-review` `CLI` `safety-check` 💬1
- [#70652](https://github.com/openai/codex/issues/70652) ModRetro Chromatic: unresolved write-homebrew reservation permanently blocks subsequent deployment after preview disconnect `bug` `mcp` `tool-calls` `app` 💬1
- [#70651](https://github.com/openai/codex/issues/70651) Weekly premium allowance dropped from 22.8% to 0% after expired Pro subscription and new purchase `bug` `rate-limits` 💬1
- [#70650](https://github.com/openai/codex/issues/70650) [Windows] Skydive freezes during computer control and four PIDs from separate launches appear in registry locks `bug` `windows-os` `app` `computer-use` 💬1
- [#70649](https://github.com/openai/codex/issues/70649) [Codex Cloud] Dropbox download_link prompts again in a new chat after “Always allow” `bug` `codex-web` `sandbox` `tool-calls` 💬1
- [#70647](https://github.com/openai/codex/issues/70647) Codex CLI: Cybersecurity safety check blocks authorized defensive development and /feedback `bug` `CLI` `safety-check` 💬1
- [#70639](https://github.com/openai/codex/issues/70639) Android root module development made Codex flagged as cybersecurity (Rematch) `bug` `CLI` `safety-check` 💬1
- [#70638](https://github.com/openai/codex/issues/70638) Codex CLI shows Daybreak notice during read-only firmware reviews and suppresses verdicts `bug` `code-review` `CLI` `safety-check` 💬1
- [#70629](https://github.com/openai/codex/issues/70629) [Windows] Right-click Paste is grayed out when a Composer Prediction is visible, but Ctrl+V works `bug` `windows-os` `app` 💬1
- [#70633](https://github.com/openai/codex/issues/70633) [Codex App] Cybersecurity warning hid a response during routine programming `bug` `app` `safety-check` 💬1
- [#70654](https://github.com/openai/codex/issues/70654) [Windows] Temporary workaround for secondary project folders being read-only after clean reinstall `bug` `windows-os` `sandbox` `app`
- [#70653](https://github.com/openai/codex/issues/70653) `codex exec` / app-server memory grows with every shell command: full output kept for the whole turn, and output deltas pile up in an unbounded queue `bug` `exec` `CLI` `app-server`
- [#70648](https://github.com/openai/codex/issues/70648) Show the Pro badge on the same row as the display name in the Codex account menu `enhancement` `app`
- [#70645](https://github.com/openai/codex/issues/70645) Windows desktop local agent: localhost audio generation polling blocked by unexpected Visual Studio telemetry `bug` `windows-os` `sandbox` `tool-calls`
- [#70643](https://github.com/openai/codex/issues/70643) [Bug] ChatGPT 6.3 Astra (Light) repeats a bedtime reminder at 09:19 despite verifying UTC+8 time one turn earlier `bug` `model-behavior`
- [#70636](https://github.com/openai/codex/issues/70636) Let a status line provider use four rows when hints are visible `enhancement` `windows-os` `TUI` `CLI`
- [#70625](https://github.com/openai/codex/issues/70625) Empty bundled lifecycle MCP hooks mark otherwise clean threads as memory polluted `bug` `mcp` `app` `hooks`
- [#70635](https://github.com/openai/codex/issues/70635) [Model Behavior] GPT-6.3 Astra refuses to repeat a number I made up `bug` `model-behavior` `context` `app`
- [#70634](https://github.com/openai/codex/issues/70634) Withdrawn `bug` `model-behavior` `context` `app`
- [#70632](https://github.com/openai/codex/issues/70632) Active Goal rejects a follow-up before sending any `turn/steer` request `bug` `app` `app-server`

#### 🔒 Closed Issues
- [#70508](https://github.com/openai/codex/issues/70508) False positive cybersecurity detection interrupts legitimate C++ code reviews and testing
- [#66297](https://github.com/openai/codex/issues/66297) Format inconsistency when focusing on side chat
- [#55232](https://github.com/openai/codex/issues/55232) Deleting an archived Codex session on Windows consistently fails with `Error: failed to delete session`.
- [#70634](https://github.com/openai/codex/issues/70634) Withdrawn

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,612 · **Open issues:** 2,263 · **Last push:** 1h ago

On December 25, 2026, GitHub Copilot CLI released several updates, including v1.0.130-9 and v1.0.130-8, which consisted of various fixes and changes. The notable v1.0.130-7 introduced significant improvements, such as faster startup times when the package cache is empty and reduced AI credit usage for automatic reviews during long CLI sessions with Assisted Permissions. Additionally, key fixes addressed issues with the `copilot mcp list` and `copilot mcp get` commands, ensuring they could locate servers from enterprise-managed plugins even when policies weren't cached. New issues have arisen, including #5852, where the `copilot -p` command fails to emit the expected `assistant.reasoning_delta`, and #5849 notes a serious bug where an agent force-terminated all PowerPoint processes, resulting in lost unsaved work for users.

#### 🚀 New Releases
- [v1.0.130-9](https://github.com/github/copilot-cli/releases/tag/v1.0.130-9) 1.0.130-9
- [v1.0.130-8](https://github.com/github/copilot-cli/releases/tag/v1.0.130-8) 1.0.130-8
- [v1.0.130-7](https://github.com/github/copilot-cli/releases/tag/v1.0.130-7) 1.0.130-7

#### 🐛 New Issues
- [#5852](https://github.com/github/copilot-cli/issues/5852) BYOK: `copilot -p` emits no `assistant.reasoning_delta` for `response.reasoning_text.delta` `triage`
- [#5851](https://github.com/github/copilot-cli/issues/5851) Stable 1.0.129 still emits a reasoning-less synthetic `read_powershell` turn in VS Code Agent Host BYOK and fails DeepSeek thinking requests `triage`
- [#5849](https://github.com/github/copilot-cli/issues/5849) Agent force-killed all PowerPoint processes, causing the user to lose unsaved work `triage`

#### 🔒 Closed Issues
- [#4683](https://github.com/github/copilot-cli/issues/4683) Every shell command emits a spurious error under PowerShell ConstrainedLanguage mode (AppLocker/WDAC): $host.SetShouldExit() is not permitted

### OpenCode (`anomalyco/opencode`)

**Stars:** 236,044 · **Open issues:** 4,008 · **Last push:** <1h ago

On December 25, 2026, there were no new releases for OpenCode. Noteworthy developments included the merging of several significant PRs, such as the addition of rich queued-job progress fields and xai-video telemetry in PR #76059, and the implementation of usage cost estimation along with shared conformance vectors in PR #76062. Additionally, various alignment fixes with TypeScript for the AI response systems were addressed, such as ensuring proper parity with Azure Responses WebSocket in PR #76061 and addressing chat finish details in PR #76053. Among new issues, the most prominent was the report of an agent getting stuck in a thought loop, as detailed in issue #76038, drawing attention to potential implications for model behavior and user experience.

#### ✅ Merged PRs
- [#76062](https://github.com/anomalyco/opencode/pull/76062) feat(ai-rs): estimate usage cost and add shared conformance vectors
- [#76059](https://github.com/anomalyco/opencode/pull/76059) feat(ai-rs): add rich queued-job progress fields and xai-video telemetry
- [#76061](https://github.com/anomalyco/opencode/pull/76061) fix(ai-rs): align Azure Responses WebSocket and compaction with TS
- [#76056](https://github.com/anomalyco/opencode/pull/76056) docs(console): add SubQ Savant 1.4 and 1.5 to Zen models
- [#76053](https://github.com/anomalyco/opencode/pull/76053) fix(ai-rs): align chat finish details, hosted tools, and provider edges with TS
- [#76048](https://github.com/anomalyco/opencode/pull/76048) fix(ai-rs): align compaction, responses, and xai-video parity with TS
- [#76050](https://github.com/anomalyco/opencode/pull/76050) fix(ai-rs): align include_raw, tool dedupe, and edge-case parity with TS
- [#76046](https://github.com/anomalyco/opencode/pull/76046) fix(ai-rs): align provider wiring and handle no_auth with TS
- [#76040](https://github.com/anomalyco/opencode/pull/76040) fix(ai-rs): align core classification, schema, and stream parity with TS
- [#76044](https://github.com/anomalyco/opencode/pull/76044) fix(core): stop prompt-cache warming when session execution fails
- [#76034](https://github.com/anomalyco/opencode/pull/76034) fix(core): match session search directory prefixes with a range query
- [#76035](https://github.com/anomalyco/opencode/pull/76035) refactor(ai-rs): avoid redundant clones and fallback retention on WebSocket turns
- [#76037](https://github.com/anomalyco/opencode/pull/76037) refactor(ai): use structural equality for WebSocket continuation checks
- [#76032](https://github.com/anomalyco/opencode/pull/76032) test(ai): add TS and Rust parity guards and shared conformance vectors
- [#76030](https://github.com/anomalyco/opencode/pull/76030) chore(ai-rs): run check-ai-rs on TS recording and conformance PRs
- [#76018](https://github.com/anomalyco/opencode/pull/76018) fix(core): parse Durable Object SQLite result codes from error messages

#### 🐛 New Issues
- [#75916](https://github.com/anomalyco/opencode/issues/75916) Desktop: Project icons, website favicons and image thumbnails intermittently disappear on macOS `type/bug` `area/desktop` `version/v2` `platform/macos` 💬8
- [#76038](https://github.com/anomalyco/opencode/issues/76038) model: agent gets stuck in thought loop, repeatedly plans tool calls without executing `pending close` `triaging` `type/bug` `area/model-behavior` 💬6
- [#76012](https://github.com/anomalyco/opencode/issues/76012) [FEATURE]: Recode OpenCode so that it accepts a simple local server specifier `triaging` `type/feature` `area/providers` 💬6
- [#75953](https://github.com/anomalyco/opencode/issues/75953) Desktop 2.6.7: plugin VM SliceExceeded kill on session switch - request to symbolize two 250ms windows from a captured WPR trace `triaging` `type/bug` `area/desktop` `version/v2` 💬5
- [#75935](https://github.com/anomalyco/opencode/issues/75935) Auto-accept permissions doesn't apply to the web search provider prompt `type/bug` `area/core` `version/v2` `platform/windows` 💬5
- [#76055](https://github.com/anomalyco/opencode/issues/76055) 뭔데 자꾸 go구독제 할당량은 다끝났는데 계속 go를 키라고 뜨는거죠? `pending close` `triaging` `type/bug` `area/desktop` 💬4
- [#76027](https://github.com/anomalyco/opencode/issues/76027) desktop: Add to section silently drops assignment when target section has no open tabs `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬4
- [#75856](https://github.com/anomalyco/opencode/issues/75856) subagents: reverting a steer message while main model is thinking also stops running subagents `type/bug` `area/core` `version/v2` `platform/macos` 💬4
- [#76057](https://github.com/anomalyco/opencode/issues/76057) desktop (linux): AppImage is missing X-AppImage-Version in its .desktop entry `type/feature` `area/desktop` `version/v2` `platform/linux` 💬3
- [#76005](https://github.com/anomalyco/opencode/issues/76005) Web (Rune): the app re-derives its boot credential with millisecond claims and sends the unverifiable form — every API call fails once the session cookie lapses `triaging` `type/bug` `area/web` `version/v2` 💬2
- [#76047](https://github.com/anomalyco/opencode/issues/76047) ai-rs: compaction, responses, and xai-video parity gaps with @opencode/ai `status/repro-simulated` 💬2
- [#75958](https://github.com/anomalyco/opencode/issues/75958) 2.6.4: the web UI requests POST /api/experimental/client-mcp/token, but the server 404s it (UI/server skew in the same release) `triaging` `type/bug` `area/web` `version/v2` 💬2
- [#76010](https://github.com/anomalyco/opencode/issues/76010) api: voice session expiresAt is in seconds, and the schema names no unit `reproduced` `type/bug` `area/sdk-api` `version/v2` 💬2
- [#76064](https://github.com/anomalyco/opencode/issues/76064) desktop: MiMo, Muse and other models show the provider's logo instead of their maker's `type/bug` `status/repro-simulated` `area/desktop` `inference/free-tier` 💬1
- [#76063](https://github.com/anomalyco/opencode/issues/76063) [FEATURE]: Add Persian language to READMEs file 💬1
- [#76060](https://github.com/anomalyco/opencode/issues/76060) ai-rs: Azure Responses WebSocket and compaction diverge from @opencode/ai `status/repro-simulated` 💬1
- [#76058](https://github.com/anomalyco/opencode/issues/76058) [FEATURE]:添加api，双击选择工作区项目功能 `type/feature` `area/desktop` 💬1
- [#76052](https://github.com/anomalyco/opencode/issues/76052) ai-rs: remaining chat finish, hosted tool, provider, and WebSocket parity gaps with @opencode/ai `reproduced` 💬1
- [#76054](https://github.com/anomalyco/opencode/issues/76054) [BUG] Дублирующаяся загрузка ~/AGENTS.md: блок `Instructions from:` дважды (uppercase + lowercase путь к одному inode) `triaging` `type/bug` `area/core` `version/v2` 💬1
- [#76049](https://github.com/anomalyco/opencode/issues/76049) fix(ai-rs): align include_raw, tool dedupe, and edge-case parity with @opencode/ai `status/repro-simulated` 💬1
- [#76043](https://github.com/anomalyco/opencode/issues/76043) core: stop prompt-cache warming when session execution fails `status/repro-simulated` 💬1
- [#76045](https://github.com/anomalyco/opencode/issues/76045) ai-rs: provider wiring and handle no_auth parity gaps with @opencode/ai `status/repro-simulated` 💬1
- [#76039](https://github.com/anomalyco/opencode/issues/76039) ai-rs: core classification, tool-schema, and stream parity gaps with @opencode/ai `status/repro-simulated` 💬1
- [#76042](https://github.com/anomalyco/opencode/issues/76042) Plan mode guardrails don't block tool calls `type/bug` `area/core` `version/v2` `platform/linux` 💬1
- [#76041](https://github.com/anomalyco/opencode/issues/76041) Preflight error very much does not feel like an error `type/feature` `area/service` `version/v2` `platform/linux` 💬1
- [#76036](https://github.com/anomalyco/opencode/issues/76036) You've used today's free messages. despite not using any messages for days `type/bug` `area/providers` `inference/free-tier` `version/v2` 💬1
- [#76033](https://github.com/anomalyco/opencode/issues/76033) [FEATURE]: Show edit/write diffs under collapsed activity groups at low verbosity `type/feature` `area/tui` `version/v2` 💬1
- [#76031](https://github.com/anomalyco/opencode/issues/76031) test(ai): add automated TS/Rust parity guards and shared conformance vectors 💬1
- [#76022](https://github.com/anomalyco/opencode/issues/76022) opencode-pty: a refused subscribe gets no answer, so the reason is lost `reproduced` `type/bug` `area/service` `version/v2` 💬1
- [#76008](https://github.com/anomalyco/opencode/issues/76008) desktop: Unusual frequent compactions using model Auto of Github Copilot Student Plan `type/bug` `area/providers` `version/v2` `platform/linux` 💬1
- [#76016](https://github.com/anomalyco/opencode/issues/76016) desktop: browser panel crashes when a subagent uses the browser while the sign-in offer is showing `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬1
- [#76011](https://github.com/anomalyco/opencode/issues/76011) api: fs.find returns mixed separators for directories on Windows (src/app\) `type/bug` `status/repro-plausible` `area/sdk-api` `version/v2` 💬1

#### 🔒 Closed Issues
- [#65419](https://github.com/anomalyco/opencode/issues/65419) [FEATURE]: Built-in Antigravity provider over the `antigravity-acp` runtime
- [#75953](https://github.com/anomalyco/opencode/issues/75953) Desktop 2.6.7: plugin VM SliceExceeded kill on session switch - request to symbolize two 250ms windows from a captured WPR trace
- [#75935](https://github.com/anomalyco/opencode/issues/75935) Auto-accept permissions doesn't apply to the web search provider prompt
- [#75586](https://github.com/anomalyco/opencode/issues/75586) desktop: numbered lists with skipped numbers are renumbered (1, 3, 5 shows as 1, 2, 3)
- [#65077](https://github.com/anomalyco/opencode/issues/65077) [FEATURE]: Quote a passage from a subagent view into its own composer, with quote and reply on one line
- [#75856](https://github.com/anomalyco/opencode/issues/75856) subagents: reverting a steer message while main model is thinking also stops running subagents
- [#76005](https://github.com/anomalyco/opencode/issues/76005) Web (Rune): the app re-derives its boot credential with millisecond claims and sends the unverifiable form — every API call fails once the session cookie lapses
- [#76047](https://github.com/anomalyco/opencode/issues/76047) ai-rs: compaction, responses, and xai-video parity gaps with @opencode/ai
- [#75958](https://github.com/anomalyco/opencode/issues/75958) 2.6.4: the web UI requests POST /api/experimental/client-mcp/token, but the server 404s it (UI/server skew in the same release)
- [#76063](https://github.com/anomalyco/opencode/issues/76063) [FEATURE]: Add Persian language to READMEs file
- [#76060](https://github.com/anomalyco/opencode/issues/76060) ai-rs: Azure Responses WebSocket and compaction diverge from @opencode/ai
- [#76058](https://github.com/anomalyco/opencode/issues/76058) [FEATURE]:添加api，双击选择工作区项目功能
- [#76052](https://github.com/anomalyco/opencode/issues/76052) ai-rs: remaining chat finish, hosted tool, provider, and WebSocket parity gaps with @opencode/ai
- [#76049](https://github.com/anomalyco/opencode/issues/76049) fix(ai-rs): align include_raw, tool dedupe, and edge-case parity with @opencode/ai
- [#76043](https://github.com/anomalyco/opencode/issues/76043) core: stop prompt-cache warming when session execution fails
- [#76045](https://github.com/anomalyco/opencode/issues/76045) ai-rs: provider wiring and handle no_auth parity gaps with @opencode/ai
- [#76039](https://github.com/anomalyco/opencode/issues/76039) ai-rs: core classification, tool-schema, and stream parity gaps with @opencode/ai
- [#76042](https://github.com/anomalyco/opencode/issues/76042) Plan mode guardrails don't block tool calls
- [#76036](https://github.com/anomalyco/opencode/issues/76036) You've used today's free messages. despite not using any messages for days
- [#76033](https://github.com/anomalyco/opencode/issues/76033) [FEATURE]: Show edit/write diffs under collapsed activity groups at low verbosity
- [#76031](https://github.com/anomalyco/opencode/issues/76031) test(ai): add automated TS/Rust parity guards and shared conformance vectors

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,567 · **Open issues:** 2,603 · **Last push:** <1h ago

On December 25, 2026, Qwen Code released version v0.31.1, which introduced support for the `--channel` option in local managed mode and enabled MCP event delivery in ACP sessions. Additionally, the nightly build v0.31.1-nightly.20261224.45019275 featured security improvements by separating SDK release builds from publish credentials. A major merged feature included the opt-in elicitation plumbing for MCP, which is currently kept off until the prompt is integrated. Notably, a new issue, #22328, arose from a failure in the Main CI related to the Managed Agent gate, indicating ongoing challenges in stability.

#### 🚀 New Releases
- [v0.31.1](https://github.com/QwenLM/qwen-code/releases/tag/v0.31.1) Release v0.31.1
- [v0.31.1-nightly.20261224.45019275](https://github.com/QwenLM/qwen-code/releases/tag/v0.31.1-nightly.20261224.45019275) Release v0.31.1-nightly.20261224.45019275
- [v0.31.0-nightly.20261224.20d1005c](https://github.com/QwenLM/qwen-code/releases/tag/v0.31.0-nightly.20261224.20d1005c) Release v0.31.0-nightly.20261224.20d1005c
- [sdk-typescript-v0.1.61](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.61) SDK TypeScript Release v0.1.61
- [desktop-v0.31.1](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.31.1) Qwen Code Desktop v0.31.1

#### ✅ Merged PRs
- [#17358](https://github.com/QwenLM/qwen-code/pull/17358) feat(mcp): add opt-in elicitation plumbing and keep it off until the prompt is wired

#### 🐛 New Issues
- [#22328](https://github.com/QwenLM/qwen-code/issues/22328) Main CI failed: Managed Agent gate — RuntimeBrokerReservedExecutionCallIdTest.reservedTerminalHoldNamespaceIsRejectedAtAllToolExecutionEntries `status/needs-triage` `type/bug` 💬4
- [#22251](https://github.com/QwenLM/qwen-code/issues/22251) Swarm: shared-message-board multi-session orchestration (/swarm) with CLI board and Web Shell panel `priority/P2` `type/feature-request` `roadmap/multi-agent` 💬3
- [#22357](https://github.com/QwenLM/qwen-code/issues/22357) Managed Agent: a recovery-blocked Turn can stay active indefinitely even when event pushes succeed `priority/P2` `status/needs-triage` `type/bug` `area: managed` 💬3
- [#22325](https://github.com/QwenLM/qwen-code/issues/22325) Stream-JSON input: a foreground subagent's approval request never reaches the host and the run hangs `priority/P1` `status/needs-triage` `type/bug` `category/cli` 💬3
- [#22381](https://github.com/QwenLM/qwen-code/issues/22381) Subagent approval requests never reach the user in OpenTUI, or over ACP from a nested foreground subagent, and the call waits forever `priority/P1` `type/bug` `category/cli` `scope/interactive` 💬2
- [#22379](https://github.com/QwenLM/qwen-code/issues/22379) Swarm (Phase 2): Web Shell Swarm panel (Overview, Board, Members) and CLI /swarm board `priority/P2` `type/feature-request` `roadmap/multi-agent` `scope/web-shell` 💬2
- [#22378](https://github.com/QwenLM/qwen-code/issues/22378) Swarm (Phase 1): core /swarm runtime, shared message board, wake engine, and read-only snapshot API `priority/P2` `type/feature-request` `category/core` `roadmap/multi-agent` 💬2
- [#22380](https://github.com/QwenLM/qwen-code/issues/22380) Swarm (Phase 3): Graph views (Hive / Mentions) and timeline Replay for Web Shell Swarm panel `priority/P2` `type/feature-request` `category/ui` `roadmap/multi-agent` 💬2
- [#22274](https://github.com/QwenLM/qwen-code/issues/22274) Show delegated sessions in the parent session’s Sources panel `priority/P2` `type/feature-request` `scope/session-management` `scope/web-shell` 💬2
- [#22352](https://github.com/QwenLM/qwen-code/issues/22352) Stream-JSON input: a run whose host does not send `initialize` waits forever when a call needs approval `priority/P2` `type/bug` `scope/non-interactive` 💬2
- [#22351](https://github.com/QwenLM/qwen-code/issues/22351) Stream-JSON input: input that the host changes when it allows a call is ignored, and the original call runs `priority/P1` `type/bug` `category/cli` `scope/non-interactive` 💬2
- [#22358](https://github.com/QwenLM/qwen-code/issues/22358) Managed Agent: concurrent re-attestation can return 409 on hook-status and stall a Hosted Turn `priority/P2` `type/bug` `area: managed` 💬2
- [#22364](https://github.com/QwenLM/qwen-code/issues/22364) 建议为工具调用加入回归测试：拒绝旧执行凭据，识别 SQLite 部分写入 `priority/P3` `type/feature-request` `category/development` `scope/testing` 💬2
- [#22363](https://github.com/QwenLM/qwen-code/issues/22363) Main CI failed: Qwen Code CI — src/managed-runtime/jsonl-import/managed-session-jsonl-import.tool-limits.test.ts > … > reads single oversize… `status/needs-triage` `type/bug` 💬2
- [#22296](https://github.com/QwenLM/qwen-code/issues/22296) Hosted Harness rejects unattached events/push with 404 for a resident Session `priority/P2` `status/needs-triage` `type/bug` `area: managed` 💬2
- [#22295](https://github.com/QwenLM/qwen-code/issues/22295) Concurrent Runtime binding recovery can leave a Hosted Hook stuck in outcome_unknown `priority/P1` `type/bug` `area: managed` 💬2
- [#22372](https://github.com/QwenLM/qwen-code/issues/22372) Main CI failed: Qwen Code CI — components/table-analysis/TableChart.test.tsx > … > draws all-negative bars down from zero at the top `status/needs-triage` `type/bug` 💬1

#### 🔒 Closed Issues
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-24)
- [#17734](https://github.com/QwenLM/qwen-code/issues/17734) Main CI failed: Managed Agent loop verification — no test identified (latest: 2026-12-24)
- [#21246](https://github.com/QwenLM/qwen-code/issues/21246) Main CI failed: Managed Agent gate — ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch (+1 more)
- [#21296](https://github.com/QwenLM/qwen-code/issues/21296) Main CI failed: Managed Agent gate — HostedAutomationFaultGatesIT.fg11bHarnessStoreFaultsNeverRunTwiceOnMySql (+1 more)
- [#21257](https://github.com/QwenLM/qwen-code/issues/21257) Main CI failed: Qwen Code CI — scripts/tests/bench-transcript-index-bloom-limit.test.js > … > accepts a 180,000-UUID session whose sidecar o…
- [#18430](https://github.com/QwenLM/qwen-code/issues/18430) test(managed-agent): add a native minimal example with Dockerized Session verification
- [#14971](https://github.com/QwenLM/qwen-code/issues/14971) ci(sdk-java): follow-ups from #14936 — MariaDB coverage is now unfalsifiable, and stale lane references
- [#17316](https://github.com/QwenLM/qwen-code/issues/17316) feat(mcp): support the elicitation capability in the MCP client
- [#21825](https://github.com/QwenLM/qwen-code/issues/21825) Deleted session cron job's prompt keeps being re-delivered as user turns after notification-queue overflow (0.30.9)
- [#16971](https://github.com/QwenLM/qwen-code/issues/16971) Main CI failed: tui-parity — no test identified (latest: 2026-12-21)
- [#22328](https://github.com/QwenLM/qwen-code/issues/22328) Main CI failed: Managed Agent gate — RuntimeBrokerReservedExecutionCallIdTest.reservedTerminalHoldNamespaceIsRejectedAtAllToolExecutionEntries
- [#21459](https://github.com/QwenLM/qwen-code/issues/21459) mouse wheel and text selection dead on native Windows — mouse events never reach the TUI because ENABLE_MOUSE_INPUT is never set
- [#15120](https://github.com/QwenLM/qwen-code/issues/15120) Deferred review findings from PR #15003: feat(ci): restore a MariaDB leg for the non-Hosted IT family
- [#21810](https://github.com/QwenLM/qwen-code/issues/21810) perf(channels): bound/prune managed GitLab skippedTodos and reduce >10k confirmation-scan budget
- [#22325](https://github.com/QwenLM/qwen-code/issues/22325) Stream-JSON input: a foreground subagent's approval request never reaches the host and the run hangs
- [#20748](https://github.com/QwenLM/qwen-code/issues/20748) deflake: packages/cli/src/serve/server-default-bridge-wiring.test.ts › createServeApp load admission factory injection › uses the injected monitor factory and wires its verdict into admission
- [#14309](https://github.com/QwenLM/qwen-code/issues/14309) fix(serve): await in-flight local runtime teardown during revoke and close
- [#22358](https://github.com/QwenLM/qwen-code/issues/22358) Managed Agent: concurrent re-attestation can return 409 on hook-status and stall a Hosted Turn
- [#22363](https://github.com/QwenLM/qwen-code/issues/22363) Main CI failed: Qwen Code CI — src/managed-runtime/jsonl-import/managed-session-jsonl-import.tool-limits.test.ts > … > reads single oversize…
- [#22296](https://github.com/QwenLM/qwen-code/issues/22296) Hosted Harness rejects unattached events/push with 404 for a resident Session
- [#22295](https://github.com/QwenLM/qwen-code/issues/22295) Concurrent Runtime binding recovery can leave a Hosted Hook stuck in outcome_unknown
- [#22177](https://github.com/QwenLM/qwen-code/issues/22177) Main CI failed: Qwen Code CI — src/hosted-package-preparation.test.ts > … > answers a link failure as such, so the preparation can run elsew… (+4 more)
- [#22176](https://github.com/QwenLM/qwen-code/issues/22176) Main CI failed: SDK Java — ManagedSessionLifecycleTest.completesOnceAnAbandonedWriterLeaseExpires (+3 more)

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#525](https://github.com/anthropics/skills/pull/525) Add pyxel skill for retro game development
- [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing: avoid shell=True in with_server.py

_Quiet today: Gemini CLI_

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 396,752 · **Open issues:** 10,058 · **Last push:** <1h ago

On December 25, 2026, OpenClaw released version 2026.12.21-beta.3, which enhances shell approvals to encompass standalone assignments and arithmetic loops, while also ensuring read-only requests remain consistent across Gateway restarts. Additionally, the earlier v2026.12.20 introduced robust changes with extensive contributions from the community. In terms of merged pull requests, notable improvements include reduced database writes for lease renewals and meeting transcripts, as well as several UI fixes aimed at enhancing user experience across devices. Among the new issues, the bug related to an invalid `OPENCLAW_PROFILE` environment value has gained attention due to its potential to cause crashes in critical commands. Overall, the day saw significant updates and improvements while highlighting ongoing challenges within the platform.

#### 🚀 New Releases
- [v2026.12.21-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.21-beta.3) openclaw 2026.12.21-beta.3
- [v2026.12.20](https://github.com/openclaw/openclaw/releases/tag/v2026.12.20) openclaw 2026.12.20

#### ✅ Merged PRs
- [#232379](https://github.com/openclaw/openclaw/pull/232379) improve: reduce database writes for lease renewals and meeting transcripts
- [#232333](https://github.com/openclaw/openclaw/pull/232333) fix(hooks): honor JSON output when enabling and disabling hooks
- [#228097](https://github.com/openclaw/openclaw/pull/228097) fix(sessions): publish each cold-storage detachment count as it is acknowledged
- [#232434](https://github.com/openclaw/openclaw/pull/232434) fix(ui): keep confirmations and filters in reach on zoomed phones
- [#228133](https://github.com/openclaw/openclaw/pull/228133) fix(cron): fold Greek final sigma in automation and run-history search
- [#227725](https://github.com/openclaw/openclaw/pull/227725) fix(voice-call,gateway): preserve surrogate pairs when truncating strings
- [#232365](https://github.com/openclaw/openclaw/pull/232365) refactor(discord): simplify voice transcript test setup
- [#232427](https://github.com/openclaw/openclaw/pull/232427) docs(backup): say where agent chats are stored and which backups include them
- [#232429](https://github.com/openclaw/openclaw/pull/232429) fix(ui): keep held keys from answering a new prompt
- [#232385](https://github.com/openclaw/openclaw/pull/232385) fix: make Runway Veo videos in 1080p when you ask for it
- [#232344](https://github.com/openclaw/openclaw/pull/232344) refactor(codex): share setup across prompt projection tests
- [#232317](https://github.com/openclaw/openclaw/pull/232317) fix(cli): honor --json for skills install
- [#232394](https://github.com/openclaw/openclaw/pull/232394) fix: let agent commands reach Gemini Live when the secret egress proxy is on
- [#232299](https://github.com/openclaw/openclaw/pull/232299) fix(cli): recognize positional channels after the setup option terminator
- [#232411](https://github.com/openclaw/openclaw/pull/232411) fix(vydra): return the hosted link when a finished video is too large to save
- [#232367](https://github.com/openclaw/openclaw/pull/232367) improve: reduce PostgreSQL writes when refreshing agent cache entries
- [#232416](https://github.com/openclaw/openclaw/pull/232416) fix(cli): explain when saved settings wait for a Gateway restart
- [#232131](https://github.com/openclaw/openclaw/pull/232131) fix: stop commands an automation left running when you delete it
- [#232357](https://github.com/openclaw/openclaw/pull/232357) fix: keep other chats replying while helper results are saved in a long chat
- [#232409](https://github.com/openclaw/openclaw/pull/232409) fix(agents): state the conversation list and session preview limits
- [#232412](https://github.com/openclaw/openclaw/pull/232412) fix(feishu): check that table values fit before writing cells
- [#232338](https://github.com/openclaw/openclaw/pull/232338) refactor: simplify how Gemini CLI tests set up sign-in and isolated prompts
- [#231192](https://github.com/openclaw/openclaw/pull/231192) fix(android): pause progress after chat work finishes
- [#232387](https://github.com/openclaw/openclaw/pull/232387) docs: say that daily and idle resets keep the session id
- [#232392](https://github.com/openclaw/openclaw/pull/232392) fix(cli): keep setup, resume and account hints on the selected profile
- [#232216](https://github.com/openclaw/openclaw/pull/232216) refactor(test): share session and stream setup in Qwen payload tests
- [#232382](https://github.com/openclaw/openclaw/pull/232382) fix: run the skill you named when a numbered command looks similar
- [#232185](https://github.com/openclaw/openclaw/pull/232185) Git: verify full commit refs before accepting staged sources
- [#232285](https://github.com/openclaw/openclaw/pull/232285) fix(webchat): show a link when a finished video is too large to attach
- [#232359](https://github.com/openclaw/openclaw/pull/232359) fix(ci): wait for Activity before testing people hovercards
- [#232351](https://github.com/openclaw/openclaw/pull/232351) fix(cli): show when status reports leave entries out
- [#232355](https://github.com/openclaw/openclaw/pull/232355) fix(ci): keep provider failure reader internal
- [#232342](https://github.com/openclaw/openclaw/pull/232342) fix: keep npm installs from adding two extra OpenTelemetry copies
- [#232257](https://github.com/openclaw/openclaw/pull/232257) fix: let a reconnect restore a device's full access after a read-only command
- [#232343](https://github.com/openclaw/openclaw/pull/232343) fix(telegram): send a refused voice message as a file
- [#232222](https://github.com/openclaw/openclaw/pull/232222) refactor(test): simplify Xiaomi tests for requests with thinking turned off
- [#232300](https://github.com/openclaw/openclaw/pull/232300) fix: clean up old sandboxes that only hold OpenClaw's own Bun cache
- [#231571](https://github.com/openclaw/openclaw/pull/231571) fix(mcp): tolerate string mimeType on text content blocks in compatibility check
- [#232231](https://github.com/openclaw/openclaw/pull/232231) fix: identify which Gateway relayed each Control UI trace
- [#232199](https://github.com/openclaw/openclaw/pull/232199) fix(sessions): append without loading the whole chat
- [#232341](https://github.com/openclaw/openclaw/pull/232341) docs: correct what setup codes grant and when session discovery starts
- [#232306](https://github.com/openclaw/openclaw/pull/232306) fix: answer messages typed while a question is open in Queue mode
- [#232340](https://github.com/openclaw/openclaw/pull/232340) fix(ci): await restored requester wake progress
- [#232331](https://github.com/openclaw/openclaw/pull/232331) fix: keep long MCP reports whole and confirm Stop on slower servers
- [#232335](https://github.com/openclaw/openclaw/pull/232335) fix(telegram): clear download timers when message handling finishes
- [#232215](https://github.com/openclaw/openclaw/pull/232215) refactor: simplify ClawHub discovery pagination and deadline tests
- [#232261](https://github.com/openclaw/openclaw/pull/232261) improve(postgres): reduce WAL and schema creation for recovery copies
- [#232330](https://github.com/openclaw/openclaw/pull/232330) fix(ui): keep message and refresh ages current on Channels
- [#232334](https://github.com/openclaw/openclaw/pull/232334) fix(windows): preserve fast installer handoff exit codes
- [#232329](https://github.com/openclaw/openclaw/pull/232329) docs: explain daily cron jobs when the clocks change
- [#232325](https://github.com/openclaw/openclaw/pull/232325) fix: keep chat work when Windows briefly holds a workspace file
- [#232224](https://github.com/openclaw/openclaw/pull/232224) fix: identify each Gateway and store in PostgreSQL activity
- [#232327](https://github.com/openclaw/openclaw/pull/232327) fix(ui): keep session ages current while the list is open
- [#232223](https://github.com/openclaw/openclaw/pull/232223) refactor(tui): share startup setup and queued stop checks in tests
- [#232320](https://github.com/openclaw/openclaw/pull/232320) fix(voice-call): honor the configured ring timeout on Twilio and Telnyx
- [#231912](https://github.com/openclaw/openclaw/pull/231912) fix: stop reasoning retries that send the same HTTP request
- [#232305](https://github.com/openclaw/openclaw/pull/232305) fix(plugins): preserve post-load inspection regression coverage
- [#232311](https://github.com/openclaw/openclaw/pull/232311) fix(qwen): distinguish account and free quota errors from sign-in failures
- [#232264](https://github.com/openclaw/openclaw/pull/232264) improve: stop hourly disk scans of old sandboxes that cleanup has to keep
- [#231564](https://github.com/openclaw/openclaw/pull/231564) feat: let agents use MCP tools that take minutes to finish
- [#232290](https://github.com/openclaw/openclaw/pull/232290) fix: restart the Gateway faster by not starting a needless database helper process
- [#232303](https://github.com/openclaw/openclaw/pull/232303) fix: keep the plugin tool resolver steps private
- [#232248](https://github.com/openclaw/openclaw/pull/232248) fix: let a stopped chat carry on once its device is back online
- [#232280](https://github.com/openclaw/openclaw/pull/232280) fix: stop saved automations keeping admin access after a sign-in grant is removed
- [#232213](https://github.com/openclaw/openclaw/pull/232213) refactor(telegram): share setup for testing final replies after file delivery
- [#232266](https://github.com/openclaw/openclaw/pull/232266) fix: let people send audio on WhatsApp as a document instead of a voice note
- [#232298](https://github.com/openclaw/openclaw/pull/232298) docs: clarify Gateway isolation, Computer Use and update space
- [#230903](https://github.com/openclaw/openclaw/pull/230903) fix: show one conversation at a time on iPad
- [#232282](https://github.com/openclaw/openclaw/pull/232282) fix: make Seedance 2.6, 2.0 mini, US and reference models on fal accept your video settings
- [#232272](https://github.com/openclaw/openclaw/pull/232272) chore(ci): run Android checks on the runner's preinstalled Java 21
- [#232269](https://github.com/openclaw/openclaw/pull/232269) fix: let automation owners delete an automation and its chat without admin access
- [#232250](https://github.com/openclaw/openclaw/pull/232250) fix(ui): find picker options across character widths
- [#232252](https://github.com/openclaw/openclaw/pull/232252) fix(ui): find log lines across character widths
- [#232245](https://github.com/openclaw/openclaw/pull/232245) fix: keep Gateway health checks responsive while listing tools from large plugins
- [#232277](https://github.com/openclaw/openclaw/pull/232277) fix(anthropic): distinguish exhausted spend limits from throttling
- [#232275](https://github.com/openclaw/openclaw/pull/232275) fix(ui): name the sessions that failed to delete in a batch
- [#232260](https://github.com/openclaw/openclaw/pull/232260) improve: load full sessions faster on PostgreSQL
- [#232273](https://github.com/openclaw/openclaw/pull/232273) fix(ui): keep profile save errors visible through a refresh
- [#232253](https://github.com/openclaw/openclaw/pull/232253) fix(ui): find an agent skill by its emoji or copied title
- [#232256](https://github.com/openclaw/openclaw/pull/232256) fix(ui): show filtered skill counts in Skill workshop
- [#232251](https://github.com/openclaw/openclaw/pull/232251) fix: preserve long isolated completion timeouts
- [#232259](https://github.com/openclaw/openclaw/pull/232259) fix(ui): name configured skills missing from the agent’s inventory
- [#230061](https://github.com/openclaw/openclaw/pull/230061) fix(claude-cli): resume sessions kept in a skill-supplied config directory
- [#232218](https://github.com/openclaw/openclaw/pull/232218) fix: show when automations won't run because scheduling is off
- [#232202](https://github.com/openclaw/openclaw/pull/232202) fix(oc-path): keep comments on Markdown frontmatter block headers
- [#232242](https://github.com/openclaw/openclaw/pull/232242) fix(test): keep the real cursor out of simulated tooltip gestures
- [#230651](https://github.com/openclaw/openclaw/pull/230651) fix(doctor): preserve profile in gateway auth repair hints
- [#232241](https://github.com/openclaw/openclaw/pull/232241) fix(test): build the test-only workers a helper names by path
- [#232240](https://github.com/openclaw/openclaw/pull/232240) fix(status): stop calling automatic model fallbacks pinned sessions
- [#232235](https://github.com/openclaw/openclaw/pull/232235) fix(ui): show session automations under the right agent
- [#232191](https://github.com/openclaw/openclaw/pull/232191) fix(slack): send one message instead of two when replies in threads are off
- [#232236](https://github.com/openclaw/openclaw/pull/232236) fix(cli): show the same agent in cron show and cron list
- [#231639](https://github.com/openclaw/openclaw/pull/231639) fix(android): stop showing queued messages as failed
- [#232217](https://github.com/openclaw/openclaw/pull/232217) fix: make Seedance 2.5 videos on fal work with a chosen resolution, duration and audio
- [#232062](https://github.com/openclaw/openclaw/pull/232062) fix: deliver helper results to an agent that is still resuming after a restart
- [#232228](https://github.com/openclaw/openclaw/pull/232228) fix: preserve long release-check timeout budgets
- [#232225](https://github.com/openclaw/openclaw/pull/232225) fix: keep Deep Research findings when the model explains an audit decision at length
- [#232226](https://github.com/openclaw/openclaw/pull/232226) fix: count all model calls in Copilot reply usage
- [#232210](https://github.com/openclaw/openclaw/pull/232210) fix: keep chat messages in order while an earlier one is starting
- [#232221](https://github.com/openclaw/openclaw/pull/232221) fix(cli): show routing rules for unlisted agents in agents list
- [#232220](https://github.com/openclaw/openclaw/pull/232220) fix(ui): keep multiline arguments intact in MCP and Talk settings
- [#232158](https://github.com/openclaw/openclaw/pull/232158) fix(cli): honor JSON output for skills update
- [#231597](https://github.com/openclaw/openclaw/pull/231597) Infra: preserve operator Docker settings and reject config overrides
- [#232207](https://github.com/openclaw/openclaw/pull/232207) fix: keep the /restart confirmation when an update joins the restart
- [#232205](https://github.com/openclaw/openclaw/pull/232205) fix(cli): skip rewriting an unchanged agent identity
- [#232197](https://github.com/openclaw/openclaw/pull/232197) fix: keep different web searches out of each other's cache
- [#232142](https://github.com/openclaw/openclaw/pull/232142) fix: keep saved knowledge readable after a reboot interrupts an edit
- [#232187](https://github.com/openclaw/openclaw/pull/232187) fix(ios): keep long Live Activity text inside the card
- [#232195](https://github.com/openclaw/openclaw/pull/232195) fix(ui): keep the latest device list in Sessions filters
- [#232190](https://github.com/openclaw/openclaw/pull/232190) fix(ui): keep Logbook generation progress with the selected day
- [#232189](https://github.com/openclaw/openclaw/pull/232189) fix(ui): preserve a newer Sessions selection after archiving
- [#232176](https://github.com/openclaw/openclaw/pull/232176) fix(ui): show missing channel reports as unknown in Agents
- [#232126](https://github.com/openclaw/openclaw/pull/232126) fix(backup): keep the new offsite upload when timestamps tie
- [#232121](https://github.com/openclaw/openclaw/pull/232121) fix: keep agents from using another agent's skill settings or key
- [#232167](https://github.com/openclaw/openclaw/pull/232167) fix(cli): keep all-agent session cleanup JSON grouped for one store
- [#232147](https://github.com/openclaw/openclaw/pull/232147) feat(autoreview): run verified native skills in the sandbox
- [#232096](https://github.com/openclaw/openclaw/pull/232096) fix: keep Claude's internal closing note out of the chat after a reload
- [#232170](https://github.com/openclaw/openclaw/pull/232170) fix(ui): show disconnected accounts accurately in Agents
- [#232171](https://github.com/openclaw/openclaw/pull/232171) fix(ui): show when the core count in Systems is incomplete
- [#231613](https://github.com/openclaw/openclaw/pull/231613) fix: stop a few stuck file reads from freezing every chat
- [#193239](https://github.com/openclaw/openclaw/pull/193239) docs(plugins): warn that discovery instances double-deliver diagnostic events
- [#231259](https://github.com/openclaw/openclaw/pull/231259) fix: warn on install that a Linux Gateway can stop after logout
- [#232156](https://github.com/openclaw/openclaw/pull/232156) fix: make Gateway restarts faster by giving the database read helper its own bundle
- [#232160](https://github.com/openclaw/openclaw/pull/232160) fix(agents): skip compacted history in keep-warm and ACP reads
- [#232155](https://github.com/openclaw/openclaw/pull/232155) fix: show when status cannot read the last restart state
- [#232134](https://github.com/openclaw/openclaw/pull/232134) fix: let every running sub-agent continue after a Gateway restart
- [#232161](https://github.com/openclaw/openclaw/pull/232161) fix: show unknown latency when status has no Gateway timing
- [#232076](https://github.com/openclaw/openclaw/pull/232076) fix: keep a device chat's files when the Gateway stops before they are saved
- [#232154](https://github.com/openclaw/openclaw/pull/232154) fix: tell users when Doctor cannot read the main session transcript
- [#232055](https://github.com/openclaw/openclaw/pull/232055) fix: keep Telegram picker tests from competing for Gateway ports
- [#232119](https://github.com/openclaw/openclaw/pull/232119) fix: keep the chat’s model choice and backups when tasks finish
- [#232050](https://github.com/openclaw/openclaw/pull/232050) fix: make the expected reply unambiguous in the live session wake test
- [#232107](https://github.com/openclaw/openclaw/pull/232107) chore(release): update appcast for 2026.12.20
- [#229159](https://github.com/openclaw/openclaw/pull/229159) fix: keep agent updates in the Discord thread, not its parent channel
- [#231996](https://github.com/openclaw/openclaw/pull/231996) fix(video): keep Qwen unknown-task tests stable on busy workers
- [#231995](https://github.com/openclaw/openclaw/pull/231995) fix: keep worker cache tests stable during workspace dependency changes
- [#231994](https://github.com/openclaw/openclaw/pull/231994) fix: wait for saved notices in workspace omission tests
- [#231993](https://github.com/openclaw/openclaw/pull/231993) fix: wait for profile Reset readiness in the provider refresh test
- [#231992](https://github.com/openclaw/openclaw/pull/231992) fix: keep worker deadlines accurate on stock Bun 1.4
- [#231360](https://github.com/openclaw/openclaw/pull/231360) fix: keep the Gateway answering while a release is published
- [#231202](https://github.com/openclaw/openclaw/pull/231202) fix(cli): restore progress label width after terminal widening
- [#231646](https://github.com/openclaw/openclaw/pull/231646) fix: show the outcome of parallel Claude CLI tool calls in chat history
- [#231200](https://github.com/openclaw/openclaw/pull/231200) fix: stop listing “none” as an embedding provider for keyword-only memory
- [#232129](https://github.com/openclaw/openclaw/pull/232129) perf(backup): cache pages during SQLite source checks
- [#232136](https://github.com/openclaw/openclaw/pull/232136) fix: expect separate worker conflict notices in tests
- [#232036](https://github.com/openclaw/openclaw/pull/232036) fix: let Codex pause for child tasks while another script is running
- [#232128](https://github.com/openclaw/openclaw/pull/232128) fix(cli): keep cron recovery hints on the selected profile or container
- [#179145](https://github.com/openclaw/openclaw/pull/179145) fix: keep memory and context-engine plugin tools working when you switch models
- [#231575](https://github.com/openclaw/openclaw/pull/231575) feat: send the run's trace context to HTTP MCP servers
- [#230804](https://github.com/openclaw/openclaw/pull/230804) fix: open named TUI sessions with the workspace's agent
- [#231088](https://github.com/openclaw/openclaw/pull/231088) fix(onboard): keep reset recovery commands on the selected profile
- [#230840](https://github.com/openclaw/openclaw/pull/230840) fix: keep the current TUI agent when /agent names one that does not exist
- [#232089](https://github.com/openclaw/openclaw/pull/232089) fix(cli): show the IPv6 nameserver on IPv6-only tailnets
- [#218597](https://github.com/openclaw/openclaw/pull/218597) fix: let transcribed voice notes steer a running task
- [#231785](https://github.com/openclaw/openclaw/pull/231785) fix(workboard): avoid scanning card history when opening a chat

#### 🐛 New Issues
- [#232033](https://github.com/openclaw/openclaw/issues/232033) [Bug]: An invalid `OPENCLAW_PROFILE` env value crashes `status`/`doctor`/`config`/`--help` with a raw uncaught exception, while `--profile` gives a clean validation error `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#232254](https://github.com/openclaw/openclaw/issues/232254) [Feature]: Reduce PostgreSQL WAL from shared-state lease renewals `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#232079](https://github.com/openclaw/openclaw/issues/232079) [Bug] Pure NO_REPLY final answer is stripped correctly, but an empty message is still delivered to the channel (group chat) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬3
- [#232077](https://github.com/openclaw/openclaw/issues/232077) deep_research returns 0 findings on Codex models: incomplete replies are hidden, and one bad audit field throws every finding away `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#232141](https://github.com/openclaw/openclaw/issues/232141) [Bug]: Concurrent plugin-generation preparation closes in-flight source capture — "Plugin preparation capture has closed" fails plugin loads and stalls model-runtime publication (2026.12.21-beta.3) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬3
- [#232066](https://github.com/openclaw/openclaw/issues/232066) [Bug]: `openclaw update` and `openclaw update status` report plain success when an installed plugin fails to load on the new release `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#232258](https://github.com/openclaw/openclaw/issues/232258) [Feature]: Avoid a second session-ID index for meeting transcript lookups `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#232255](https://github.com/openclaw/openclaw/issues/232255) [Feature]: Reduce PostgreSQL WAL when refreshing agent cache entries without slowing voice lookups `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#232353](https://github.com/openclaw/openclaw/issues/232353) Scheduled check-dependencies fails on main: unused export readProviderFailure `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬2
- [#232339](https://github.com/openclaw/openclaw/issues/232339) [Bug]: Windows installer can say setup did not start after setup already ran `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬2
- [#232051](https://github.com/openclaw/openclaw/issues/232051) [Bug]: Claude CLI chat history sends thinking signatures and empty thinking steps `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232188](https://github.com/openclaw/openclaw/issues/232188) [Bug]: Control UI chat looks finished while a subagent is still working `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232164](https://github.com/openclaw/openclaw/issues/232164) [Bug]: With the scheduler off (`cron.enabled: false` or `OPENCLAW_SKIP_CRON`), `openclaw automations list` still shows a next run time for every job, and `status`, `health` and Doctor's Cron section do not say scheduling is off `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232071](https://github.com/openclaw/openclaw/issues/232071) [Bug]: iOS Live Activity is clipped and missing from the Lock Screen on iPhone 18 Pro `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `maturity:stable` 💬2
- [#231720](https://github.com/openclaw/openclaw/issues/231720) [Bug]: Control UI freezes on iPhone when tapping the chat model picker before the list appears `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#232101](https://github.com/openclaw/openclaw/issues/232101) Bug: CLI reply-generation failure retries without backoff, paging user ~every 4.5 seconds `P2` `clawsweeper:needs-info` `impact:message-loss` `issue-rating: 🦪 silver shellfish` 💬2
- [#231753](https://github.com/openclaw/openclaw/issues/231753) [Bug]: Looking up one chat’s Workboard cards scans all card, attempt and event rows on PostgreSQL `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#231890](https://github.com/openclaw/openclaw/issues/231890) [Bug]: Updating a Linux node service takes it offline when the Gateway is behind Cloudflare Access `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232078](https://github.com/openclaw/openclaw/issues/232078) [Bug]: Async sessions_send follow-ups to an independent sessions_create session wake its creator with subagent settlement `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232053](https://github.com/openclaw/openclaw/issues/232053) WhatsApp: audio always forced to Ogg/Opus voice note; no ordinary audio or document mode `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#231831](https://github.com/openclaw/openclaw/issues/231831) [Bug]: Windows: session archive snapshot fails on long paths because mkdtemp lacks the long-path prefix `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232015](https://github.com/openclaw/openclaw/issues/232015) [Bug]: `openclaw update --json` reports `confirmedAtMs: null` for successful updates and prints no progress to stderr `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232007](https://github.com/openclaw/openclaw/issues/232007) [Bug]: Apple Watch chat shows raw Markdown in replies (code fences appear as literal backticks) `bug` `no-stale` `bug:behavior` `P3` 💬2
- [#231825](https://github.com/openclaw/openclaw/issues/231825) [Bug]: Linux AppImage Talk fails: bundled GStreamer lacks deinterleave, scaletempo and fakevideosink `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#231988](https://github.com/openclaw/openclaw/issues/231988) [Bug]: With `gateway.reload.mode: "off"`, `openclaw gateway restart` after a saved port change restarts the Gateway on the new port in 4 seconds, then waits 360 seconds on the old port and exits 1 with "Gateway restart timed out" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#231973](https://github.com/openclaw/openclaw/issues/231973) [Bug]: A corrupt `control/services.sqlite` dead-ends `doctor --fix` at `config-machine-state` (blocks all later steps); the hint says rerun, `--session-sqlite recover` finds no target, only manual rm recovers `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#231991](https://github.com/openclaw/openclaw/issues/231991) [Bug]: The message for a blocked `config.apply` write is cut off mid-sentence ("…then retry. If the save...") in the CLI, in `--json` and in the log, so its last sentence, "run openclaw doctor --fix first", never reaches the caller `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#231976](https://github.com/openclaw/openclaw/issues/231976) [Feature]: Let non-admin users generate a personal Setup Code for their own device `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬2
- [#231949](https://github.com/openclaw/openclaw/issues/231949) [Bug]: Usage on phones drops the previous search term when selecting a suggestion after a space `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#231918](https://github.com/openclaw/openclaw/issues/231918) [Bug]: sandbox explain incorrectly reports multiple configured agents after deleting an agent and reusing its session key `bug` `no-stale` `bug:behavior` `P3` 💬2
- [#231900](https://github.com/openclaw/openclaw/issues/231900) [Bug]: Automation run history hides that a timed-out agent turn was waiting for exec approval `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232439](https://github.com/openclaw/openclaw/issues/232439) [Feature]: Support Sign in with ChatGPT on trusted networks that use synthetic DNS addresses `enhancement` `clawsweeper:intake:feature` 💬1
- [#232332](https://github.com/openclaw/openclaw/issues/232332) hooks enable and disable ignore parent --json and reject leaf --json `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232424](https://github.com/openclaw/openclaw/issues/232424) [Bug]: Browser tool types into the wrong field when an old ref is reused `bug` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#232426](https://github.com/openclaw/openclaw/issues/232426) [Bug]: Browser downloads always fail in the Docker sandbox browser: "output directory changed while writing file" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232402](https://github.com/openclaw/openclaw/issues/232402) openclaw mcp unset does not honor --json `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232419](https://github.com/openclaw/openclaw/issues/232419) [Bug]: OpenCode ACP free-tier HTTP 429 does not trigger model fallback `bug` `bug:crash` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#232316](https://github.com/openclaw/openclaw/issues/232316) skills install ignores parent --json and rejects leaf --json `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232393](https://github.com/openclaw/openclaw/issues/232393) [Bug]: Secret egress proxy refuses paths that start with //, so Google's Python SDK can't open Gemini Live `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232421](https://github.com/openclaw/openclaw/issues/232421) [Feature]: Let a plugin save each accepted WhatsApp group message before batching, mention gating and reply dispatch `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#232297](https://github.com/openclaw/openclaw/issues/232297) channels add rejects channel setup flags when positional channel follows -- `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232114](https://github.com/openclaw/openclaw/issues/232114) [Bug]: Deleting an automation leaves its commands running with no way to stop them `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#232406](https://github.com/openclaw/openclaw/issues/232406) [Bug]: Android chat drops the question you answered, and after a restart your answer too `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#232407](https://github.com/openclaw/openclaw/issues/232407) [Feature]: Say how long a question waits for your answer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232404](https://github.com/openclaw/openclaw/issues/232404) [Feature]: Terminal thogeter with OpenClaw `enhancement` 💬1
- [#232399](https://github.com/openclaw/openclaw/issues/232399) mcp doctor reports missing command or TLS file when relative paths traverse a symlinked directory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232398](https://github.com/openclaw/openclaw/issues/232398) [Docs Bug]: Timezones overview omits the per-automation active-hours time zone `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232162](https://github.com/openclaw/openclaw/issues/232162) [Bug]: On a fresh single-user Gateway, scheduled runs are refused `nodes` and `portal` ("needs the Gateway owner's authority") for jobs the owner created, and `openclaw doctor` says of every such job "the creator is not currently an owner" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232395](https://github.com/openclaw/openclaw/issues/232395) [Feature]: Let agent-originated turns request Fast without changing the session preference `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232390](https://github.com/openclaw/openclaw/issues/232390) [Bug]: Tables fall apart in Discord threads, every row breaks in two `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232180](https://github.com/openclaw/openclaw/issues/232180) [Bug]: Chat looks like it is thinking for minutes while the AI service is down `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#232372](https://github.com/openclaw/openclaw/issues/232372) [Bug]: Late Slack answers show up a second time in a nameless chat in the Control UI `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232373](https://github.com/openclaw/openclaw/issues/232373) [Bug]: Android notification stays after you have read the answer in the app `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232377](https://github.com/openclaw/openclaw/issues/232377) [Feature]: Show chats that need you first when the Android app opens `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232371](https://github.com/openclaw/openclaw/issues/232371) [Bug]: Pictures the assistant sends in Telegram show up as a file name in the Control UI `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232374](https://github.com/openclaw/openclaw/issues/232374) [Bug]: Android notifications show raw ** and backticks `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232375](https://github.com/openclaw/openclaw/issues/232375) [Bug]: Half-typed message is lost when you swipe the Android app away `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232369](https://github.com/openclaw/openclaw/issues/232369) [Bug]: Progress updates and pictures jump above earlier text in the Control UI `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#232363](https://github.com/openclaw/openclaw/issues/232363) [Bug]: Android app gives no notification when the assistant asks you a question `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232376](https://github.com/openclaw/openclaw/issues/232376) [Bug]: Android menu stays behind the keyboard, so you see only one chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232368](https://github.com/openclaw/openclaw/issues/232368) [Bug]: Discord threads opened by OpenClaw are all called "#general" in the Control UI and the Android app `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232381](https://github.com/openclaw/openclaw/issues/232381) [Bug]: Your message lands above what a Claude CLI agent wrote before it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232358](https://github.com/openclaw/openclaw/issues/232358) [Bug]: A later cron run cannot message an open session spawned by an earlier run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#232366](https://github.com/openclaw/openclaw/issues/232366) [Bug]: After Stop, the Control UI shows everything the assistant wrote twice `P2` `impact:message-loss` 💬1
- [#232362](https://github.com/openclaw/openclaw/issues/232362) [Bug]: Android marks unseen answers as read, and leaves chats you just read marked as new `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232361](https://github.com/openclaw/openclaw/issues/232361) [Bug]: skills-sh installs and updates reject ClawHub's current "scanned" install response `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#232370](https://github.com/openclaw/openclaw/issues/232370) [Bug]: Clicking Stop twice starts a voice conversation `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232336](https://github.com/openclaw/openclaw/issues/232336) npm installs of main include duplicate OpenTelemetry copies and exceed the installed-entry budget `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232352](https://github.com/openclaw/openclaw/issues/232352) [Feature]: Allow outbound host-local EPUB attachments, with bounded archive checks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#232345](https://github.com/openclaw/openclaw/issues/232345) Dashboard recovery hints drop an explicit --profile default `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232328](https://github.com/openclaw/openclaw/issues/232328) [Feature]: Per-agent required session host placement `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#232326](https://github.com/openclaw/openclaw/issues/232326) [Feature]: Per-account quota reserve for automatic ChatGPT/Codex selection `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232324](https://github.com/openclaw/openclaw/issues/232324) [Feature]: Add a codebase symbol map for repository-aware context `P3` 💬1
- [#232321](https://github.com/openclaw/openclaw/issues/232321) [Bug]: Hovering a large Claude chat before clicking it makes it open slower on servers with less than 8 GB of memory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#232319](https://github.com/openclaw/openclaw/issues/232319) [Feature]: Open a new chat instantly in the Android app, without a loading spinner `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232314](https://github.com/openclaw/openclaw/issues/232314) cron add silently discards --light-context on non-message payloads `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232263](https://github.com/openclaw/openclaw/issues/232263) [Bug]: Worktree cleanup rechecks unchanged sandboxes with unaccepted edits every hour, forever `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232308](https://github.com/openclaw/openclaw/issues/232308) [Bug]: Android builds cannot install the pinned Java toolchain during the Adoptium API outage `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#232301](https://github.com/openclaw/openclaw/issues/232301) setup --baseline creates shared root instead of system agent's inherited workspace `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232302](https://github.com/openclaw/openclaw/issues/232302) [Bug]: Dependency checks fail on an unused plugin tool resolver export `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#232307](https://github.com/openclaw/openclaw/issues/232307) sandbox explain ignores global session sandboxMode override for main aliases `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232243](https://github.com/openclaw/openclaw/issues/232243) [Feature]: Make capabilities consistent when adding, switching or removing providers across OpenClaw `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#232291](https://github.com/openclaw/openclaw/issues/232291) [Feature]: Opt-in hold-to-record voice notes on the iOS mic button `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#232292](https://github.com/openclaw/openclaw/issues/232292) Mobile Control UI: nav drawer stays open over the home chat after tapping the home button in the rail `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232289](https://github.com/openclaw/openclaw/issues/232289) [Bug]: Claude CLI drops your first request after it answers a message you sent mid-task `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232268](https://github.com/openclaw/openclaw/issues/232268) [Bug]: Deleting your own automation without admin access shows an error and leaves its chat behind `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#232278](https://github.com/openclaw/openclaw/issues/232278) [Bug]: Sessions on a worker lose a whole Gateway tool result above 64 KiB ("Worker tool result exceeded the transport contract") `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:data-loss` 💬1
- [#232279](https://github.com/openclaw/openclaw/issues/232279) [Bug]: Sessions on a worker shorten every tool result to 16,000 characters, whatever the model's context window is `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬1
- [#232276](https://github.com/openclaw/openclaw/issues/232276) [Feature]: Private per-run pluginContext on chat.send and sessions.create `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#232270](https://github.com/openclaw/openclaw/issues/232270) One bad tool name in an old message blocks chat compaction `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232174](https://github.com/openclaw/openclaw/issues/232174) [Bug]: Sub-agents start again after Stop is confirmed while the Gateway is still resuming `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#232198](https://github.com/openclaw/openclaw/issues/232198) [Bug]: path set drops comments on Markdown frontmatter block headers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232234](https://github.com/openclaw/openclaw/issues/232234) Title tooltip tests fail intermittently in WebKit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-info` 💬1
- [#232181](https://github.com/openclaw/openclaw/issues/232181) [Bug]: Control UI side panel squeezes the chat to three words per line `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232237](https://github.com/openclaw/openclaw/issues/232237) Long chats can't be read for a while after a plugin asks for a revised answer `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232232](https://github.com/openclaw/openclaw/issues/232232) Cold storage leaves about 2 KB per event in SQLite, so the database keeps growing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232182](https://github.com/openclaw/openclaw/issues/232182) [Bug]: Android app does not show that an answer was stopped `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232178](https://github.com/openclaw/openclaw/issues/232178) [Bug]: Android app cuts off tables with three or more columns `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232233](https://github.com/openclaw/openclaw/issues/232233) Old messages of a chat that is still in use never move to cold storage `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232229](https://github.com/openclaw/openclaw/issues/232229) [Bug]: Talk stops reading a reply aloud when it reaches a table or a lone emoji `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232054](https://github.com/openclaw/openclaw/issues/232054) fal: Seedance 2.5 Flash fails 422 (resolution sent as "720P"); audio not mapped `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#232184](https://github.com/openclaw/openclaw/issues/232184) [Bug]: Android app shows an existing chat as empty and does not try again `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232201](https://github.com/openclaw/openclaw/issues/232201) [Bug]: A newer chat message can be read before an earlier one that has not started yet `bug` `P2` `clawsweeper:source-repro` `impact:session-state` 💬1
- [#232157](https://github.com/openclaw/openclaw/issues/232157) [Bug]: openclaw skills --json update --all exits 0 with empty stdout when no skills are tracked `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232211](https://github.com/openclaw/openclaw/issues/232211) openclaw plugins install <typo> exits with "Package not found on ClawHub." and no next step `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232206](https://github.com/openclaw/openclaw/issues/232206) [Bug]: Windows config validate refuses a healthy Gateway under another account or elevated when WMI does not answer `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#232179](https://github.com/openclaw/openclaw/issues/232179) [Bug]: Control UI: a scheduled job's answer vanishes for a second when the job ends `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#232194](https://github.com/openclaw/openclaw/issues/232194) [Feature]: Set up agent control of the Gateway desktop during onboarding on macOS, Windows and Linux `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#232193](https://github.com/openclaw/openclaw/issues/232193) [Feature]: Opt-in Markdown formatting while typing in the Control UI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232192](https://github.com/openclaw/openclaw/issues/232192) [Docs Bug]: "Where things live on disk" says `doctor --fix` merges an old lowercase `memory.md`, but a workspace with only `memory.md` is left as it is and the file never reaches the model; the page also omits the 4,000-character cap on `USER.md` `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232186](https://github.com/openclaw/openclaw/issues/232186) [Bug]: After onboarding, setting `agents.defaults.workspace` as the FAQ shows does not move the agent: onboarding also saves `agents.entries.main.workspace`, and nothing says the new value is overridden `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232125](https://github.com/openclaw/openclaw/issues/232125) [Bug]: Offsite backup retention can silently delete the newly uploaded archive when timestamps tie `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232166](https://github.com/openclaw/openclaw/issues/232166) sessions cleanup --all-agents --json omits allAgents and stores when only one agent exists `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232175](https://github.com/openclaw/openclaw/issues/232175) [Feature]: Allow disabling the HTTP API session-key override (x-openclaw-session-key) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232074](https://github.com/openclaw/openclaw/issues/232074) [Bug]: Claude CLI chat shows an internal closing note below the answer after a reload `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#232143](https://github.com/openclaw/openclaw/issues/232143) [Docs Bug]: Node recovery steps say update then restart, which the updater refuses while the node service runs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232133](https://github.com/openclaw/openclaw/issues/232133) [Bug]: After a Gateway restart, only some of an agent's running sub-agents continue `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#232151](https://github.com/openclaw/openclaw/issues/232151) [Bug]: Android app takes 30 seconds or more to show new messages after reopening `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232144](https://github.com/openclaw/openclaw/issues/232144) [Bug]: Node service goes offline after install when OPENCLAW_HOME is set `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232139](https://github.com/openclaw/openclaw/issues/232139) [Bug]: doctor keeps warning that device scopes differ after a read-only command reconnects, and reconnecting does not clear it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231812](https://github.com/openclaw/openclaw/issues/231812) ACP chats lose the agent's earlier text when you write while it answers `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232059](https://github.com/openclaw/openclaw/issues/232059) [Bug]: invalid-config repair hints omit the active --profile (copied openclaw doctor --fix rewrites the exported profile) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232084](https://github.com/openclaw/openclaw/issues/232084) channels capabilities crashes when a channel formats a skipped account probe `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232124](https://github.com/openclaw/openclaw/issues/232124) [Feature]: Use a Radeon GPU for local memory embeddings with managed llama.cpp on Linux `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232088](https://github.com/openclaw/openclaw/issues/232088) dns setup prints an IPv4 placeholder on IPv6-only tailnets `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232115](https://github.com/openclaw/openclaw/issues/232115) [Bug]: openclaw resume / silently opens an unrelated session when one recent session exists `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232112](https://github.com/openclaw/openclaw/issues/232112) [Feature]: Allow the Korean GPT-Live voices (haetsal, hanul) on the Codex subscription route `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#232109](https://github.com/openclaw/openclaw/issues/232109) [Bug]: No way back to the main session from the sidebar list when one agent is shown `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232113](https://github.com/openclaw/openclaw/issues/232113) [Feature]: Start/stop a realtime Talk call on macOS from outside the app (headless or wake-word use) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#232102](https://github.com/openclaw/openclaw/issues/232102) `openclaw id rebind` opens a hidden prompt and exits 13 when stdin is not a terminal `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232086](https://github.com/openclaw/openclaw/issues/232086) health reports a channel as healthy when a secondary account is logged out `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231775](https://github.com/openclaw/openclaw/issues/231775) [Feature]: Let plugins continue the active OpenTelemetry trace on HTTP requests `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232095](https://github.com/openclaw/openclaw/issues/232095) [Feature]: Opt-in Web Push and chat-app notifications for completed automations `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#232092](https://github.com/openclaw/openclaw/issues/232092) configure fails to detect a local Gateway using a self-signed TLS certificate `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232082](https://github.com/openclaw/openclaw/issues/232082) [Bug]: TUI re-renders a pre-reset assistant message after the newest reply following an automatic daily reset `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232081](https://github.com/openclaw/openclaw/issues/232081) [Feature]: Optional message timestamps in the terminal UI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#231870](https://github.com/openclaw/openclaw/issues/231870) Dashboard downloads do nothing on iPhone and Android `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#231844](https://github.com/openclaw/openclaw/issues/231844) [Bug]: skills install --as hides an installed skill that has the same name `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#232069](https://github.com/openclaw/openclaw/issues/232069) feat(linux-node): optional capture format and resolution for camera.snap `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232064](https://github.com/openclaw/openclaw/issues/232064) Cron test shard times out in execution-idle.test.ts depending on test file order `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232061](https://github.com/openclaw/openclaw/issues/232061) [Docs Bug]: Every message sent to the model carries the full name of the computer account that runs the Gateway, and no setup or data page says so `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#231979](https://github.com/openclaw/openclaw/issues/231979) [Bug]: Control UI automation creation fails with "original authenticated authority could not be retained" on a trusted-proxy Gateway without an operator access policy `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-info` 💬1
- [#232049](https://github.com/openclaw/openclaw/issues/232049) Exec exit-wake turns start without MCP tools (docs say ordinary turn) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232045](https://github.com/openclaw/openclaw/issues/232045) [Bug]: A message sent while the agent works on another session's task waits until that task ends, even with steering on `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#231961](https://github.com/openclaw/openclaw/issues/231961) [Bug]: Crabbox staging recovery test fails on main after two inspection fixes landed `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#231846](https://github.com/openclaw/openclaw/issues/231846) [Bug]: sessions.compact LLM summarization fails with "Cannot read properties of undefined (reading 'trim')" on an imported legacy session with provider-ambiguous model id (cf. #114656) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#232038](https://github.com/openclaw/openclaw/issues/232038) WebChat hides messages the agent sent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#232040](https://github.com/openclaw/openclaw/issues/232040) [Bug]: Control UI drops and reloads messages when you return to a busy Claude CLI chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232039](https://github.com/openclaw/openclaw/issues/232039) Telegram replies lose runId in message_sent hooks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232031](https://github.com/openclaw/openclaw/issues/232031) Reef shutdown test fails intermittently with a leftover timer `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#232011](https://github.com/openclaw/openclaw/issues/232011) [Bug]: Updating to 2026.12.21-beta.3 leaves a full state database copy that `openclaw update cleanup` keeps protecting as `incomplete-recovery-operation` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#232003](https://github.com/openclaw/openclaw/issues/232003) [Bug]: Sidebar returns to the previous view while the page you picked is loading `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231997](https://github.com/openclaw/openclaw/issues/231997) [Bug]: On a Gateway with no saved token, `openclaw logs` exits 1 with "gateway logs.tail requires credentials" while `openclaw health` and `gateway status` work; the FAQ recovery for a wiped config starts with `openclaw logs --follow` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232000](https://github.com/openclaw/openclaw/issues/232000) Usage-cost background refresh repeatedly hits the fixed 5-minute worker timeout on a large agent store, and the warning names no agent or stage `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#231999](https://github.com/openclaw/openclaw/issues/231999) Test: isolate plugin update larger-explicit from npm child startup latency `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#231960](https://github.com/openclaw/openclaw/issues/231960) [Docs Bug]: Logging FAQ says "Start the Gateway with `--verbose`, then check the log", but the debug detail from `--verbose` goes only to the terminal: the log file and `openclaw logs` stay at `info` `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231983](https://github.com/openclaw/openclaw/issues/231983) [Bug]: Antigravity and Claude CLI deliver replies but skip 73 turns in configured context-engine history `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#231980](https://github.com/openclaw/openclaw/issues/231980) [Bug]: `openclaw update` fails when the shell lacks the `gateway.auth.token` variable, but the prepared release still installs at the next Gateway restart, or the new channel stays saved `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231957](https://github.com/openclaw/openclaw/issues/231957) [Bug]: `openclaw gateway --force` does not replace your own running Gateway: it exits 78 with "Another gateway (pid N) already owns this state directory" before the force step runs, though the docs say it stops whatever uses the port `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231972](https://github.com/openclaw/openclaw/issues/231972) [Feature]: Support owner-scoped cross-chat recall in sandboxed personal agents `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#231974](https://github.com/openclaw/openclaw/issues/231974) [Feature]: Enable self-service Windows Companion sign-in via trusted proxy and browser approval `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#231968](https://github.com/openclaw/openclaw/issues/231968) [Bug]: CLI agent deletion retains 100 SQLite file descriptors and 69.92 MiB after emptying the trash `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#231969](https://github.com/openclaw/openclaw/issues/231969) claude-cli: per-event 64 KiB UTF-8 tail re-truncation blocks the Gateway main thread (non-ASCII output) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231955](https://github.com/openclaw/openclaw/issues/231955) [Bug]: Crabbox staging inspection can return an empty page with no way to continue `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#231944](https://github.com/openclaw/openclaw/issues/231944) [Bug]: online-backup snapshot test times out on Windows CI `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#231942](https://github.com/openclaw/openclaw/issues/231942) Discord voice meeting transcripts omit realtime assistant replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231940](https://github.com/openclaw/openclaw/issues/231940) [Bug]: sandbox explain silently returns identical JSON for deleted and configured agents when using a session key `bug` `no-stale` `bug:behavior` `P3` 💬1
- [#231917](https://github.com/openclaw/openclaw/issues/231917) ACP to Gemini fallback test times out on Node `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#231921](https://github.com/openclaw/openclaw/issues/231921) check-dependencies fails on main: unused export mapThinkingLevelForProvider `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231856](https://github.com/openclaw/openclaw/issues/231856) [Bug]: Control UI chat startup download is over its size limit `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#231882](https://github.com/openclaw/openclaw/issues/231882) [Bug]: Subagents and their result turns lose hosted web search `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#231922](https://github.com/openclaw/openclaw/issues/231922) [Bug]: Automation edit with explicit toolsAllow rejected over unrelated MCP approvals even after disabling server `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-live-repro` 💬1

#### 🔒 Closed Issues
- [#103067](https://github.com/openclaw/openclaw/issues/103067) Centralize chat-session naming; define subagent session lifetime & cross-channel persistence
- [#179685](https://github.com/openclaw/openclaw/issues/179685) [Feature]: IMAP durable processing handoff and inspectable per-message outcomes
- [#177210](https://github.com/openclaw/openclaw/issues/177210) [Bug]: Webchat continuation turn acts on a stale echoed user request from injected runtime context, producing an unrequested duplicate answer
- [#187355](https://github.com/openclaw/openclaw/issues/187355) CLI: `openclaw message send` needs ~17 s even with --dry-run and can keep running for minutes after the Gateway has delivered the message
- [#182834](https://github.com/openclaw/openclaw/issues/182834) [Bug]: Repetition guard (#173844) lets a multi-line loop run to 90% of a 212k-char reply
- [#177100](https://github.com/openclaw/openclaw/issues/177100) [Bug]: Control UI final rendering corrupts PowerShell code containing an Authorization Bearer prefix
- [#187995](https://github.com/openclaw/openclaw/issues/187995) [Bug]: trajectory_runtime_events destroyed by ON DELETE CASCADE with no archive (transcript tables have one)
- [#163993](https://github.com/openclaw/openclaw/issues/163993) 2026.9.7: config patch that changes agents.defaults.model.fallbacks bootstraps every agent runtime (plugins + Codex app-server spawn per agent), ~22 s/agent, looks hung; identical list or model.primary returns in 3 s
- [#186917](https://github.com/openclaw/openclaw/issues/186917) [Bug]: Codex finalization fallback precedes successful deferred sessions_send answer (2026.10.8)
- [#184828](https://github.com/openclaw/openclaw/issues/184828) [Bug]: Local/IP browser-tab previews return INVALID_REQUEST instead of graceful no-preview
- [#232254](https://github.com/openclaw/openclaw/issues/232254) [Feature]: Reduce PostgreSQL WAL from shared-state lease renewals
- [#157003](https://github.com/openclaw/openclaw/issues/157003) fix(ui): sidebar resize handle intercepts native scrollbar dragging
- [#172170](https://github.com/openclaw/openclaw/issues/172170) [Feature]: Reset sidebar width by double-clicking the divider
- [#216455](https://github.com/openclaw/openclaw/issues/216455) [Bug]: diagnostics-otel stop exceeds the 5 s plugin service stop budget when the OTLP collector is unreachable, so plugin reloads fail in drain
- [#223989](https://github.com/openclaw/openclaw/issues/223989) Host compaction: fixed 160k-character input sampling drops history even with large-context summarizers
- [#215120](https://github.com/openclaw/openclaw/issues/215120) Managed project clones download every blob: openclaw/openclaw takes 27 min and 21 GB
- [#226632](https://github.com/openclaw/openclaw/issues/226632) Intermittent initial transcript row timeout in chat-view test
- [#206311](https://github.com/openclaw/openclaw/issues/206311) backup verify: PAX path records containing a newline are mis-parsed, causing "duplicate entry path" or truncated restore names
- [#232258](https://github.com/openclaw/openclaw/issues/232258) [Feature]: Avoid a second session-ID index for meeting transcript lookups
- [#224673](https://github.com/openclaw/openclaw/issues/224673) Update failure: requested (2026.12.1)
- [#231208](https://github.com/openclaw/openclaw/issues/231208) Update failure: requested (2026.12.2)
- [#232255](https://github.com/openclaw/openclaw/issues/232255) [Feature]: Reduce PostgreSQL WAL when refreshing agent cache entries without slowing voice lookups
- [#232353](https://github.com/openclaw/openclaw/issues/232353) Scheduled check-dependencies fails on main: unused export readProviderFailure
- [#232339](https://github.com/openclaw/openclaw/issues/232339) [Bug]: Windows installer can say setup did not start after setup already ran
- [#193726](https://github.com/openclaw/openclaw/issues/193726) CLI runner: apply #36280's skill-key strip to the CLI-backend child
- [#231720](https://github.com/openclaw/openclaw/issues/231720) [Bug]: Control UI freezes on iPhone when tapping the chat model picker before the list appears
- [#231507](https://github.com/openclaw/openclaw/issues/231507) [Feature]: Send trace context to HTTP MCP servers
- [#231753](https://github.com/openclaw/openclaw/issues/231753) [Bug]: Looking up one chat’s Workboard cards scans all card, attempt and event rows on PostgreSQL
- [#223995](https://github.com/openclaw/openclaw/issues/223995) [Docs Bug]: Discord voice decryptionFailureTolerance upstream default is documented as 24 but @discordjs/voice@0.19.2 defaults to 36
- [#231890](https://github.com/openclaw/openclaw/issues/231890) [Bug]: Updating a Linux node service takes it offline when the Gateway is behind Cloudflare Access
- [#215585](https://github.com/openclaw/openclaw/issues/215585) [Docs Bug]: Two pre-PR import checks in the contributor guide point to missing scripts
- [#204186](https://github.com/openclaw/openclaw/issues/204186) path resolve reports JSONL insertion targets that path set refuses
- [#211460](https://github.com/openclaw/openclaw/issues/211460) [Docs Bug]: Automation guides omit completion-bound catch-up pacing
- [#230696](https://github.com/openclaw/openclaw/issues/230696) [Bug]: backup git and backup sqlite use the main agent when --agent is a name like 客服
- [#198612](https://github.com/openclaw/openclaw/issues/198612) [Docs Bug]: BytePlus setup says to restart the Gateway after installing the plugin
- [#231632](https://github.com/openclaw/openclaw/issues/231632) [Bug]: Discord Components v2 button replies deliver successfully but fail transcript mirroring under explicit multi-agent ownership
- [#209419](https://github.com/openclaw/openclaw/issues/209419) [Docs Bug]: Venice provider page shows API keys as vapi_xxxx, but Venice keys don't start with vapi_
- [#164026](https://github.com/openclaw/openclaw/issues/164026) [Bug]: Android explicit Reconnect does not re-enter the existing TLS trust review
- [#232332](https://github.com/openclaw/openclaw/issues/232332) hooks enable and disable ignore parent --json and reject leaf --json
- [#218405](https://github.com/openclaw/openclaw/issues/218405) Cold-storage maintenance omits an acknowledged session detachment when the next candidate fails
- [#227303](https://github.com/openclaw/openclaw/issues/227303) [Bug]: Cron list and run-history --query misses Greek names containing final sigma
- [#232316](https://github.com/openclaw/openclaw/issues/232316) skills install ignores parent --json and rejects leaf --json
- [#232393](https://github.com/openclaw/openclaw/issues/232393) [Bug]: Secret egress proxy refuses paths that start with //, so Google's Python SDK can't open Gemini Live
- [#232297](https://github.com/openclaw/openclaw/issues/232297) channels add rejects channel setup flags when positional channel follows --
- [#232114](https://github.com/openclaw/openclaw/issues/232114) [Bug]: Deleting an automation leaves its commands running with no way to stop them
- [#228346](https://github.com/openclaw/openclaw/issues/228346) [Bug]: Changes badge refresh rescans the whole working tree on large checkouts, then discards the result
- [#232404](https://github.com/openclaw/openclaw/issues/232404) [Feature]: Terminal thogeter with OpenClaw
- [#232366](https://github.com/openclaw/openclaw/issues/232366) [Bug]: After Stop, the Control UI shows everything the assistant wrote twice
- [#232336](https://github.com/openclaw/openclaw/issues/232336) npm installs of main include duplicate OpenTelemetry copies and exceed the installed-entry budget
- [#232263](https://github.com/openclaw/openclaw/issues/232263) [Bug]: Worktree cleanup rechecks unchanged sandboxes with unaccepted edits every hour, forever
- [#231544](https://github.com/openclaw/openclaw/issues/231544) [Feature]: Let agents use MCP tools that take minutes to finish
- [#232302](https://github.com/openclaw/openclaw/issues/232302) [Bug]: Dependency checks fail on an unused plugin tool resolver export
- [#232268](https://github.com/openclaw/openclaw/issues/232268) [Bug]: Deleting your own automation without admin access shows an error and leaves its chat behind
- [#232198](https://github.com/openclaw/openclaw/issues/232198) [Bug]: path set drops comments on Markdown frontmatter block headers
- [#232234](https://github.com/openclaw/openclaw/issues/232234) Title tooltip tests fail intermittently in WebKit
- [#230650](https://github.com/openclaw/openclaw/issues/230650) Doctor gateway-auth lint suggests generating a Gateway token in the default profile when using --profile
- [#229328](https://github.com/openclaw/openclaw/issues/229328) Android: mid-turn steered and queued messages false-timeout while an earlier turn runs (>2m)
- [#232054](https://github.com/openclaw/openclaw/issues/232054) fal: Seedance 2.5 Flash fails 422 (resolution sent as "720P"); audio not mapped
- [#232201](https://github.com/openclaw/openclaw/issues/232201) [Bug]: A newer chat message can be read before an earlier one that has not started yet
- [#232157](https://github.com/openclaw/openclaw/issues/232157) [Bug]: openclaw skills --json update --all exits 0 with empty stdout when no skills are tracked
- [#232125](https://github.com/openclaw/openclaw/issues/232125) [Bug]: Offsite backup retention can silently delete the newly uploaded archive when timestamps tie
- [#232166](https://github.com/openclaw/openclaw/issues/232166) sessions cleanup --all-agents --json omits allAgents and stores when only one agent exists
- [#232074](https://github.com/openclaw/openclaw/issues/232074) [Bug]: Claude CLI chat shows an internal closing note below the answer after a reload
- [#232133](https://github.com/openclaw/openclaw/issues/232133) [Bug]: After a Gateway restart, only some of an agent's running sub-agents continue
- [#229082](https://github.com/openclaw/openclaw/issues/229082) Background exec completions from ACP/native harness MCP loopback land in parent channel instead of Discord auto-thread
- [#231347](https://github.com/openclaw/openclaw/issues/231347) [Bug]: Git update blocks the serving Gateway during publishStaging’s synchronous directory walk
- [#231644](https://github.com/openclaw/openclaw/issues/231644) Android says "tool outcomes unknown" after Claude CLI runs tools in parallel
- [#230790](https://github.com/openclaw/openclaw/issues/230790) [Bug]: openclaw tui --session <name> fails with an internal error once a second agent exists
- [#230820](https://github.com/openclaw/openclaw/issues/230820) [Bug]: /agent with a typo switches the TUI to an agent that does not exist
- [#232088](https://github.com/openclaw/openclaw/issues/232088) dns setup prints an IPv4 placeholder on IPv6-only tailnets
- [#218555](https://github.com/openclaw/openclaw/issues/218555) [Bug]: Voice notes are refused as steering (audio_input_unsupported) and silently held until the turn ends, even though they're already transcribed
- [#228771](https://github.com/openclaw/openclaw/issues/228771) [Bug]: openai-completions fails the turn when a tool call opens with "arguments": null
- [#231775](https://github.com/openclaw/openclaw/issues/231775) [Feature]: Let plugins continue the active OpenTelemetry trace on HTTP requests
- [#231599](https://github.com/openclaw/openclaw/issues/231599) Rolling a full session trace rewrites the retained history on every flush
- [#231870](https://github.com/openclaw/openclaw/issues/231870) Dashboard downloads do nothing on iPhone and Android
- [#231844](https://github.com/openclaw/openclaw/issues/231844) [Bug]: skills install --as hides an installed skill that has the same name
- [#231489](https://github.com/openclaw/openclaw/issues/231489) fix: `channels remove` opens the interactive picker in a non-interactive shell
- [#231551](https://github.com/openclaw/openclaw/issues/231551) fix(models): non-TTY auth refusal suggests a paste-token command that fails without --agent
- [#232064](https://github.com/openclaw/openclaw/issues/232064) Cron test shard times out in execution-idle.test.ts depending on test file order
- [#231979](https://github.com/openclaw/openclaw/issues/231979) [Bug]: Control UI automation creation fails with "original authenticated authority could not be retained" on a trusted-proxy Gateway without an operator access policy
- [#231169](https://github.com/openclaw/openclaw/issues/231169) [Bug]: MCP CLI silently removes tool filters when clearing and setting a replacement in one command
- [#224674](https://github.com/openclaw/openclaw/issues/224674) [Bug]: `automations` add rejects the `planId` + `position` binding and drops `position` silently
- [#231961](https://github.com/openclaw/openclaw/issues/231961) [Bug]: Crabbox staging recovery test fails on main after two inspection fixes landed
- [#231161](https://github.com/openclaw/openclaw/issues/231161) [Bug]: channels capabilities silently ignores --agent when no specific channel is selected
- [#231846](https://github.com/openclaw/openclaw/issues/231846) [Bug]: sessions.compact LLM summarization fails with "Cannot read properties of undefined (reading 'trim')" on an imported legacy session with provider-ambiguous model id (cf. #114656)
- [#231204](https://github.com/openclaw/openclaw/issues/231204) [Bug]: channels logs --channel telegram hides incoming message skip decisions
- [#230367](https://github.com/openclaw/openclaw/issues/230367) [Docs Bug]: Dreaming removal notice says releases after 2026.12.15 lack Dreaming, but 2026.12.17 still ships it
- [#232031](https://github.com/openclaw/openclaw/issues/232031) Reef shutdown test fails intermittently with a leftover timer
- [#192675](https://github.com/openclaw/openclaw/issues/192675) Packaged himalaya skill uses v1 CLI syntax incompatible with Himalaya 2.x
- [#226368](https://github.com/openclaw/openclaw/issues/226368) [Docs Bug]: CONTRIBUTING asks for "Allow edits by maintainers", which a PR from an organization-owned fork cannot offer
- [#232003](https://github.com/openclaw/openclaw/issues/232003) [Bug]: Sidebar returns to the previous view while the page you picked is loading
- [#206031](https://github.com/openclaw/openclaw/issues/206031) [Docs Bug]: The Local CLI TTS example using macOS `say` fails on every synthesis ("Opening output file failed: fmt?")
- [#231960](https://github.com/openclaw/openclaw/issues/231960) [Docs Bug]: Logging FAQ says "Start the Gateway with `--verbose`, then check the log", but the debug detail from `--verbose` goes only to the terminal: the log file and `openclaw logs` stay at `info`
- [#191949](https://github.com/openclaw/openclaw/issues/191949) Docs: say whether archived-session deletion is limited to the creator, like archive
- [#231955](https://github.com/openclaw/openclaw/issues/231955) [Bug]: Crabbox staging inspection can return an empty page with no way to continue
- [#231944](https://github.com/openclaw/openclaw/issues/231944) [Bug]: online-backup snapshot test times out on Windows CI
- [#231024](https://github.com/openclaw/openclaw/issues/231024) [Docs Bug]: Getting started and the iOS page say to open "Nodes" in the dashboard to create a setup code, but the dashboard has no "Nodes" navigation item; the page is Settings → Devices
- [#231917](https://github.com/openclaw/openclaw/issues/231917) ACP to Gemini fallback test times out on Node
- [#231921](https://github.com/openclaw/openclaw/issues/231921) check-dependencies fails on main: unused export mapThinkingLevelForProvider
- [#231856](https://github.com/openclaw/openclaw/issues/231856) [Bug]: Control UI chat startup download is over its size limit
- [#231882](https://github.com/openclaw/openclaw/issues/231882) [Bug]: Subagents and their result turns lose hosted web search
- [#231243](https://github.com/openclaw/openclaw/issues/231243) [Bug]: Recurring automations due during cron service startup silently disappear with skipMissedJobs enabled

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 276,006 · **Open issues:** 58,920 · **Last push:** <1h ago

On December 24, 2026, Hermes Agent released v1.1.1, a patch update that resolves sign-in issues for Hermes Mobile apps with the v1.1.0 gateway and includes 45 pull requests across various platforms, including desktop apps and the Microsoft Store. In a related canary release, version canary.20261224T205128Z-v1.1.1 was also made available. Notably, the merged pull request #175952 introduces a feature that unpacks Linux AppImage updates in the background before restarting. Among the newly reported issues, bug #175915 highlights a persistent black panel, which has attracted significant user attention.

#### 🚀 New Releases
- [v1.1.1](https://github.com/nousresearch/hermes-agent/releases/tag/v1.1.1) Hermes Agent v1.1.1
- [canary.20261224T205128Z-v1.1.1](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261224T205128Z-v1.1.1) Hermes Agent canary canary.20261224T205128Z-v1.1.1
- [canary.20261224T064601Z-v1.1.0](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261224T064601Z-v1.1.0) Hermes Agent canary canary.20261224T064601Z-v1.1.0

#### ✅ Merged PRs
- [#175952](https://github.com/NousResearch/hermes-agent/pull/175952) feat(desktop): unpack Linux AppImage updates in the background, before the restart

#### 🐛 New Issues
- [#175915](https://github.com/NousResearch/hermes-agent/issues/175915) [Bug]: black panel `type/bug` `P2` `comp/dashboard` `area/webapp` 💬7
- [#175996](https://github.com/NousResearch/hermes-agent/issues/175996) [Bug]: CLI: four messages with a wrong path, a wrong hint or raw Markdown `type/bug` `comp/cli` `area/config` `P3` 💬2
- [#176047](https://github.com/NousResearch/hermes-agent/issues/176047) [Feature][Mobile iOS] Support mTLS client certificates for self-hosted servers `type/feature` `area/auth` `P2` 💬1
- [#176116](https://github.com/NousResearch/hermes-agent/issues/176116) [Feature]: Let a clarify question carry files, shown as tappable pills in the question card (mobile + desktop) `type/feature` `comp/gateway` `P3` `comp/tui-gateway` 💬1
- [#176125](https://github.com/NousResearch/hermes-agent/issues/176125) Desktop voice chat: a spoken "don't <label>" can answer a clarify card with <label> `type/bug` `tool/tts` `P3` `comp/desktop` 💬1
- [#176120](https://github.com/NousResearch/hermes-agent/issues/176120) [Bug]: Desktop: new chat in a fresh window sends a stale manual model pick (legacy bare composer scope vs registry scope split) `type/bug` `P2` `comp/desktop` `area/sessions` 💬1

#### 🔒 Closed Issues
- [#18809](https://github.com/NousResearch/hermes-agent/issues/18809) [Bug]: os.walk(followlinks=True) in iter_skill_index_files may infinite-loop on cyclic symlinks
- [#153547](https://github.com/NousResearch/hermes-agent/issues/153547) gateway_state.json records disabled platforms as connected with stale timestamps
- [#69732](https://github.com/NousResearch/hermes-agent/issues/69732) ACP stdio: file tools deadlock on Windows — bash/ASLR probes miss stdin=DEVNULL

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,541 · **Open issues:** 14,138 · **Last push:** <1h ago

On December 25, 2026, there were no new releases for vLLM, but several important updates were merged, including bug fixes addressing issues with streaming calls and memory management across various models. Notably, in PR #77664, a bug was fixed that prevented `<decide_streaming>` from being rejected in Qwen-Audio-Jev decision requests. Additional performance enhancements were implemented in PR #76881, optimizing the memory handling for GLM-5.3-Flash on NVIDIA hardware. The team also tackled issues with the KV Offload mechanism, improving CPU cache checks in PR #77508. Among new issues, the bug #77555 regarding streaming losing tool calls when arguments contain start tags is particularly concerning, as it may disrupt user experience if not addressed promptly.

#### ✅ Merged PRs
- [#77664](https://github.com/vllm-project/vllm/pull/77664) [Bugfix][Frontend] Reject `<decide_streaming>` in Qwen-Audio-Jev decision requests
- [#76881](https://github.com/vllm-project/vllm/pull/76881) [Perf][GLM-5.3-Flash] Avoid materializing K-pool prefill windows on NVIDIA
- [#76579](https://github.com/vllm-project/vllm/pull/76579) [Bugfix][EC] Free Mooncake receive slots of images the engine caches
- [#75528](https://github.com/vllm-project/vllm/pull/75528) [XPU][SP] Probe symmetric memory and fall back from fused all-gather
- [#69788](https://github.com/vllm-project/vllm/pull/69788) [XPU] add e2e spec decode test for XPU
- [#71253](https://github.com/vllm-project/vllm/pull/71253) [CI/Build] Mirror release images to the Hugging Face container registry
- [#77340](https://github.com/vllm-project/vllm/pull/77340) [CI][Mistral5] Add a nightly GSM8K eval for Mistral 5 Nano on one B200
- [#76051](https://github.com/vllm-project/vllm/pull/76051) [Bugfix] Accept inference-tensor weights in InterpolatedPosEmbed cache
- [#75577](https://github.com/vllm-project/vllm/pull/75577) [Model] Remove the remaining GPU<->CPU sync in ERNIE-4.5-VL MoE routing
- [#77508](https://github.com/vllm-project/vllm/pull/77508) [KV Offload] Check CPU cache capacity before tier lookups
- [#77302](https://github.com/vllm-project/vllm/pull/77302) [ROCm][Docker] Set CARGO_HTTP_TIMEOUT for Rust builds
- [#75131](https://github.com/vllm-project/vllm/pull/75131) [Bugfix][TieredOffloading][FS] Fix transfer time computation
- [#77528](https://github.com/vllm-project/vllm/pull/77528) [Bugfix][CI] Pin Muse-Glimmer PPL reference per platform
- [#77570](https://github.com/vllm-project/vllm/pull/77570) [CI][ROCm] Drop the attention backend sweep from online vision scoring tests
- [#73673](https://github.com/vllm-project/vllm/pull/73673) [ROCm] Lower the extensible KV cache margin floor to 1 GiB
- [#77293](https://github.com/vllm-project/vllm/pull/77293) [KV Offload] Stop probing the running lookup batch after cache reset
- [#77329](https://github.com/vllm-project/vllm/pull/77329) [Bugfix][KV Offload] Guard sliding-window chunks against shorter prefix hits
- [#77472](https://github.com/vllm-project/vllm/pull/77472) [Rust Frontend] Match Python on the RL and dev route edge cases
- [#75492](https://github.com/vllm-project/vllm/pull/75492) [Rust Frontend] Support `POST /stage_weights`
- [#74587](https://github.com/vllm-project/vllm/pull/74587) [Bugfix][NIXL] Align unsharded SWA blocks in NIXL pull under DCP
- [#77428](https://github.com/vllm-project/vllm/pull/77428) [CI][CP] Stabilize DeepSeek-V2-Lite context parallel correctness tests
- [#77499](https://github.com/vllm-project/vllm/pull/77499) [Recipe] GLM-5.4: add H200, FP8 default on Hopper, NVFP4 on Blackwell
- [#53465](https://github.com/vllm-project/vllm/pull/53465) [DCP] Add DCP qrep to GLM-5.2 flat model definition
- [#77451](https://github.com/vllm-project/vllm/pull/77451) [Bugfix][Frontend] Emit assistant header for leading system messages in DeepSeek-V4.1

#### 🐛 New Issues
- [#77555](https://github.com/vllm-project/vllm/issues/77555) [Bug]: Streaming loses a tool call when an argument contains the start tag and the whole call arrives in one delta `tool-calling` 💬3
- [#77594](https://github.com/vllm-project/vllm/issues/77594) DeepSeek-V4 sparse attention: 2-6 token prefill tails take the decode path when speculation is on, so first-token logits differ from speculation-off and vary between runs `deepseek` 💬3
- [#77573](https://github.com/vllm-project/vllm/issues/77573) [Bug]: [Model][MoE] BailingMoeV25 defaults score_function to "softmax" even when moe_router_enable_expert_bias=True `bug` 💬2
- [#77437](https://github.com/vllm-project/vllm/issues/77437) [RFC]: auto mode for the Rust client in vllm bench serve `rust` 💬2
- [#77557](https://github.com/vllm-project/vllm/issues/77557) [Bug]: `image_embeds` are stored in the engine's processor cache only: later images fail with HTTP 500, and `"image_embeds": null` with a `uuid` never works `bug` 💬2
- [#77558](https://github.com/vllm-project/vllm/issues/77558) [Bug]: After a client disconnects while its images are preprocessed, the next request with the same images fails with HTTP 500 (P0/P1 cache drift) `bug` 💬2
- [#77463](https://github.com/vllm-project/vllm/issues/77463) [Bug]: mistral tool parser (pre-v11) loses the tool call when an argument contains the text `[TOOL_CALLS]` `tool-calling` `mistral` 💬2
- [#77677](https://github.com/vllm-project/vllm/issues/77677) [Bug]: `concat_and_cache_mla` stores wrong scales for fp16 input with `fp8_ds_mla` `quantization` 💬1
- [#77605](https://github.com/vllm-project/vllm/issues/77605) [Bug]: EC consumer request hangs forever on a connector miss when the item exceeds the encoder compute budget 💬1
- [#77377](https://github.com/vllm-project/vllm/issues/77377) [Bug]: --max-num-queued-reqs returns 503 for n > limit even when the server is idle 💬1
- [#77568](https://github.com/vllm-project/vllm/issues/77568) [Bug]: Gemma4 DSpark drafter silently uses the target's embeddings and lm_head, ~1% acceptance with QAT targets 💬1
- [#77644](https://github.com/vllm-project/vllm/issues/77644) [Bug][Parser] Pre-v11 Mistral streaming silently drops tool-call arguments on chunk boundaries `tool-calling` `mistral` 💬1
- [#77596](https://github.com/vllm-project/vllm/issues/77596) [Bug]: Anthropic /v1/messages silently ignores `thread`, so the SDK Tool Runner fails on its second turn `tool-calling` 💬1
- [#77612](https://github.com/vllm-project/vllm/issues/77612) [Bug]: `--use-replayssm` with a draft model does not start: "--use-replayssm is not supported for architecture 'LlamaForCausalLM'" `bug` `speculative-decoding` `llama` 💬1
- [#77575](https://github.com/vllm-project/vllm/issues/77575) [Bug] [Rust Frontend]: Duplicate tool_call index in one SSE delta when continuous usage is enabled `bug` `tool-calling` `rust` 💬1
- [#77553](https://github.com/vllm-project/vllm/issues/77553) [Bug]: `prompt_embeds` next to an image evict other images from the engine's processor cache only, and later requests fail with HTTP 500 `bug` 💬1
- [#77531](https://github.com/vllm-project/vllm/issues/77531) [Bug]: Direct symmetric-memory DCP kernels `trap` after 1e8 spins; both our cold starts hit `direct DCP A2A timeout` 💬1
- [#77436](https://github.com/vllm-project/vllm/issues/77436) [Bug]: prefill_capacity_bound latches True at max_num_seqs limit, permanently disabling --prefill-schedule-interval and causing 3.45x throughput collapse 💬1
- [#77396](https://github.com/vllm-project/vllm/issues/77396) [Bug]: EP weight filter uses unresolved round_robin placement when FusedMoE falls back to linear `bug` 💬1
- [#77435](https://github.com/vllm-project/vllm/issues/77435) [Bug]: Rust frontend ignores string length bounds in Kimi K3 XTML tool arguments `tool-calling` `rust` `kimi` 💬1
- [#77401](https://github.com/vllm-project/vllm/issues/77401) [Bug][OpenAI] `/v1/chat/completions/batch` forwards `prompt_logprobs` into `SamplingParams` and computes them, then silently drops `prompt_logprobs` and `prompt_token_ids` as `null` 💬1
- [#77397](https://github.com/vllm-project/vllm/issues/77397) [Bug][Parser] `ResponseParser._coerce` skips `"string"` in union tool schemas and silently corrupts string arguments (e.g. `"007"` -> `7`) `tool-calling` 💬1
- [#77408](https://github.com/vllm-project/vllm/issues/77408) [Bug][ROCm][DeepSeek-V4.1] 1214 collapses short-prompt logits to the BOS-only prior `rocm` `deepseek` 💬1
- [#77395](https://github.com/vllm-project/vllm/issues/77395) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM) `rocm` `minimax` 💬1
- [#77703](https://github.com/vllm-project/vllm/issues/77703) [Bug]: UMBP KV transfer namespace lacks physical layout fingerprinting and allows rank spoofing
- [#77473](https://github.com/vllm-project/vllm/issues/77473) [Feature]: Support dynamic speculative decoding for MoE models with data parallelism `speculative-decoding`
- [#77696](https://github.com/vllm-project/vllm/issues/77696) [Bug][Transformers backend] Wrong output when a model passes more KV heads than its config says
- [#77680](https://github.com/vllm-project/vllm/issues/77680) [Bug]: Ergo one-shot all-reduce does not wait for its own multicast copy (same defect as #71964)
- [#77675](https://github.com/vllm-project/vllm/issues/77675) [Bug]: Marlin GEMM on Turing can add a partial sum instead of the bias when `use_fp32_reduce=False` `quantization`
- [#77638](https://github.com/vllm-project/vllm/issues/77638) [Bug][Kimi K3] Native AttnRes kernel reads the residual bank before waiting for the kernel that writes it `kimi`
- [#77633](https://github.com/vllm-project/vllm/issues/77633) [Bug]: `VLLM_MEDIA_CACHE` eviction deletes files the cache did not write, and a subdirectory fails the request
- [#77626](https://github.com/vllm-project/vllm/issues/77626) [Bug]: DCP with FlashAttention 2: a continued long prompt and a shorter new prompt in one step cause an illegal memory access or wrong logprobs
- [#77619](https://github.com/vllm-project/vllm/issues/77619) [Bug]: `AssertionError` in `scatter_states` stops the engine: ReplaySSM with Triton GDN prefill on a model without full-attention layers `bug`
- [#77618](https://github.com/vllm-project/vllm/issues/77618) [Bug]: DCP with FlashAttention 2: output changes when requests decode together, because `varlen_fwd` returns the LSE in the wrong order for GQA/MQA
- [#77613](https://github.com/vllm-project/vllm/issues/77613) [Bug]: Wrong output after a prefix-cache hit with `--block-size 16` on a model with only Gated DeltaNet layers `bug`
- [#77595](https://github.com/vllm-project/vllm/issues/77595) DeepSeek-V4 sparse attention: 2-6 token prefill tails take the decode path when speculation is on, so first-token logits differ from speculation-off and vary between runs `deepseek`
- [#77592](https://github.com/vllm-project/vllm/issues/77592) [Bug]: Adaptive verification reads stale probabilities when dynamic K increases from 2 to 8
- [#77563](https://github.com/vllm-project/vllm/issues/77563) [Bug]: `/pause?mode=wait` does not wait for a running beam search but ends it with HTTP 503 `bug`
- [#77450](https://github.com/vllm-project/vllm/issues/77450) [Bug]: DeepSeek-V4.1 Python encoder omits <｜Assistant｜> header for system-only and leading-system messages `deepseek`
- [#77571](https://github.com/vllm-project/vllm/issues/77571) [Bug]: [Renderer] BaseRenderer.get_dec_start_token_id ignores decoder_start_token_id defined in Hugging Face generation_config.json `bug`
- [#77556](https://github.com/vllm-project/vllm/issues/77556) [Bug]: Rust frontend rejects `"image_url": null` with a `uuid`, the documented way to send a cached image `bug` `rust`
- [#77560](https://github.com/vllm-project/vllm/issues/77560) [Bug]: Rust frontend ignores the orientation of some images, so the model sees them sideways (PNG text chunk, XMP) `bug` `rust`
- [#77566](https://github.com/vllm-project/vllm/issues/77566) [Bug]: [Distributed] init_distributed_environment raises UnboundLocalError for parallel_config under external_launcher with multi-node DP `bug`
- [#77554](https://github.com/vllm-project/vllm/issues/77554) [Bug]: `/inference/v1/generate` with `mm_hashes` only: the engine's processor cache changes its order, the API server's does not, and later requests with images fail with HTTP 500 `bug`
- [#77561](https://github.com/vllm-project/vllm/issues/77561) [Bug]: [Model] Cohere2MoeAttention raises TypeError on None + 1 when sliding window is disabled `bug`
- [#77552](https://github.com/vllm-project/vllm/issues/77552) [Bug]: A request that overtakes a streaming or batch request with the same new image fails with HTTP 500 (P0/P1 cache drift) `bug`
- [#77540](https://github.com/vllm-project/vllm/issues/77540) [Feature]: Expose per-dispatch batch metadata to optional worker-side observers in GPU Model Runner V2 `feature request`
- [#77534](https://github.com/vllm-project/vllm/issues/77534) [RFC]: Folded V-Shaped PP=2 Pipeline (0 -> 1 -> 0) for Looped Transformers
- [#77527](https://github.com/vllm-project/vllm/issues/77527) [Bug]: BitsAndBytes MoE with TP>1 + expert parallel fails to load: expert weights sharded by global TP `bug` `quantization`
- [#77525](https://github.com/vllm-project/vllm/issues/77525) [Bug]:`LLM.generate()` returns the previous call's outputs after an interrupted call `bug`
- [#77507](https://github.com/vllm-project/vllm/issues/77507) [Bug]: phi4_mini_json tool parser returns nothing when streaming `tool-calling`
- [#77498](https://github.com/vllm-project/vllm/issues/77498) [Bug]: k2_horizon tool parser loses the whole call when an argument contains `</ifm|tool_call>` `tool-calling`
- [#77446](https://github.com/vllm-project/vllm/issues/77446) [Platform][Ray DP] Provide an early platform initialization hook for Ray engine actors
- [#77506](https://github.com/vllm-project/vllm/issues/77506) [Doc]: [CPU] int8_scaled_mm_with_quant divides by zero on a zero-width activation with default settings `documentation`
- [#77489](https://github.com/vllm-project/vllm/issues/77489) [Bug]: `muse` parsers lose a streamed tool call when the handoff delta ends inside the next tool header `tool-calling`
- [#77485](https://github.com/vllm-project/vllm/issues/77485) [Bug]: Rust frontend glm47 parser loses the whole tool call when an argument contains `</tool_call>` `tool-calling` `rust` `glm`
- [#77439](https://github.com/vllm-project/vllm/issues/77439) [RFC]: Hybrid models re-encode the whole video for every follow-up question; keep the encoder output tail instead
- [#77399](https://github.com/vllm-project/vllm/issues/77399) [Bug][Parser] `content_parsers._json` accepts non-RFC-8259 `NaN`/`Infinity` constants and emits invalid JSON in `tool_calls.function.arguments` `tool-calling`
- [#77402](https://github.com/vllm-project/vllm/issues/77402) [Bug][Renderer] `/v1/completions/render` accepts out-of-vocabulary token IDs (`HTTP 200`) because `BaseRenderer._process_tokens_async` skips `validate_token_ids`
- [#77404](https://github.com/vllm-project/vllm/issues/77404) [Bug][Frontend] `BaseServing._base_request_id` accepts empty `X-Request-Id: ""` header and produces colliding degenerate request IDs (`"chatcmpl-"`)
- [#77403](https://github.com/vllm-project/vllm/issues/77403) [Bug][Structured Output] `backend_outlines.validate_regex_is_buildable` uses Python `re._parser` and falsely rejects valid Rust `regex-automata` Unicode property escapes (`\p{L}`) `structured-output` `rust`
- [#77400](https://github.com/vllm-project/vllm/issues/77400) [Bug][Renderer] `parse_chat_message_content_mm_part` rejects valid `type="text"` parts carrying an extra `uuid` field with `"Missing 'type' field in multimodal part."` `multi-modality`
- [#77398](https://github.com/vllm-project/vllm/issues/77398) [Bug][V1][Logprobs] `prompt_logprobs` / `echo=True` permanently corrupts multi-byte UTF-8 characters split across prompt positions 0 and 1
- [#77394](https://github.com/vllm-project/vllm/issues/77394) [Bug]: Rust KimiK2ToolParser reuses model-emitted function_index as tool_index, dropping consecutive duplicate-index tool calls and concatenating their arguments `bug` `tool-calling` `rust` `kimi`
- [#77360](https://github.com/vllm-project/vllm/issues/77360) [Bug]: Rust frontend counts a request that ended with a stop string as `finished_reason="length"` when the match is in the engine's last output `bug` `rust`

#### 🔒 Closed Issues
- [#77594](https://github.com/vllm-project/vllm/issues/77594) DeepSeek-V4 sparse attention: 2-6 token prefill tails take the decode path when speculation is on, so first-token logits differ from speculation-off and vary between runs
- [#54260](https://github.com/vllm-project/vllm/issues/54260) [Bug]: PP + async scheduling + spec decode: output_token_ids trim only runs on the last PP rank, desynchronizing the ranks until NCCL deadlocks
- [#64793](https://github.com/vllm-project/vllm/issues/64793) [Bug]: Responses API rejects `developer` role for Mistral Large 4 with --tokenizer-mode mistral
- [#76009](https://github.com/vllm-project/vllm/issues/76009) [Bug]: reshape_and_cache_flash hangs in an infinite loop on the per-head path when num_heads * head_size < 32
- [#77321](https://github.com/vllm-project/vllm/issues/77321) [Bug]: `OffloadingConnector` still stores sliding-window chunks with missing blocks when the window is not a multiple of the chunk size (wrong output)
- [#77318](https://github.com/vllm-project/vllm/issues/77318) [Feature]: Report the KV cache bytes one max_model_len request needs in cache_config_info
- [#77450](https://github.com/vllm-project/vllm/issues/77450) [Bug]: DeepSeek-V4.1 Python encoder omits <｜Assistant｜> header for system-only and leading-system messages
- [#76140](https://github.com/vllm-project/vllm/issues/76140) [Bug]: Mooncake EC waits for local prompt_embeds after the image is ready
- [#76671](https://github.com/vllm-project/vllm/issues/76671) [Performance]: gRPC frontend parses the whole data URI in validate_media_uri
- [#76496](https://github.com/vllm-project/vllm/issues/76496) [Doc]: Document the KV offload transfer and tiering metrics
- [#74133](https://github.com/vllm-project/vllm/issues/74133) [Performance]: reshape_and_cache_flash_kernel launches 75-87.5% idle threads on GQA models and emits 8 IEEE divisions + 8 scalar F2FP per vector on FP8 KV cache

### SGLang (`sgl-project/sglang`)

**Stars:** 40,181 · **Open issues:** 9,378 · **Last push:** <1h ago

On December 25, 2026, there were no new releases for SGLang, but several important pull requests were merged. Notable changes included the introduction of support for BF16 rollouts on the Ascend 950 and enhancements to the Rust TreeCore on XPU hardware. Performance improvements were also made with a new Gluon FP8 MoE kernel optimized for AMD graphics processors. Among the new issues reported, a critical bug emerged where 4 servers with 8× H20 96GB GPUs encountered difficulties launching the GLM-5.4-FP8 model. Overall, the day consisted of routine maintenance with a focus on addressing performance and compatibility issues.

#### ✅ Merged PRs
- [#60638](https://github.com/sgl-project/sglang/pull/60638) [Fix] dsa: Align empty k-pool logits row stride for top-k v2
- [#60764](https://github.com/sgl-project/sglang/pull/60764) [Perf] [AMD] moe: Gluon FP8 MoE kernel for gpt-oss on gfx1250
- [#57273](https://github.com/sgl-project/sglang/pull/57273) [Fix] model-loader: Fail fast when indexed shards are missing from directory listing
- [#60820](https://github.com/sgl-project/sglang/pull/60820) [Feat] [Intel] mem_cache: Enable the Rust TreeCore on XPU
- [#58674](https://github.com/sgl-project/sglang/pull/58674) [Fix] kernels: Keep SmallFieldCopyPlan descriptors on CPU under a CUDA default device
- [#54002](https://github.com/sgl-project/sglang/pull/54002) [Refactor] pd: Move NIXL onto the Transport control plane
- [#60692](https://github.com/sgl-project/sglang/pull/60692) [Feat] [NPU] deepseek-v4: Support BF16 rollouts on Ascend 950
- [#61364](https://github.com/sgl-project/sglang/pull/61364) [Fix] test: Stop patching the env switch #60271 removed from model-data SHM wrap
- [#35304](https://github.com/sgl-project/sglang/pull/35304) [Feat] [XPU] encoder: Support NomicBERT embeddings and InternVL3_5
- [#56043](https://github.com/sgl-project/sglang/pull/56043) [Fix] model_loader: Bound the memory of dummy FP8 weight initialization
- [#37806](https://github.com/sgl-project/sglang/pull/37806) [Feat] model_loader: Auto-enable checkpoint prefetch on network filesystems (NFS/Lustre)
- [#53504](https://github.com/sgl-project/sglang/pull/53504) [Perf] [NVIDIA] dsv41-flash: Gluon paged Indexer kernel that feeds fp4 keys straight to mma_v2
- [#61349](https://github.com/sgl-project/sglang/pull/61349) [Fix] spec: Expose `BaseSpecWorker` resource hooks and fix graph/export bugs
- [#52443](https://github.com/sgl-project/sglang/pull/52443) [Fix] [NPU] mamba: Fix Nemotron-H Mamba2 execution on Ascend
- [#54400](https://github.com/sgl-project/sglang/pull/54400) [Feat] [NPU] deepseek-v4.1: Support interleaved prefill context parallelism
- [#60676](https://github.com/sgl-project/sglang/pull/60676) [Chore] [AMD] amd_march: Rebase onto v1.0.1
- [#59345](https://github.com/sgl-project/sglang/pull/59345) [Perf] mm: Write a request's feature segments in parallel, off the tokenizer loop
- [#61279](https://github.com/sgl-project/sglang/pull/61279) [Doc] docs: Migrate python -m sglang.launch_server examples to sglang serve
- [#61143](https://github.com/sgl-project/sglang/pull/61143) [Perf] vlm: Support FP8 vision encoder quantization across VLM families
- [#61012](https://github.com/sgl-project/sglang/pull/61012) [Feat] diffusion: [sglang-miles] Roll out FLUX.3 Image Klein on the shared rollout controller
- [#52548](https://github.com/sgl-project/sglang/pull/52548) [Fix] DFLASH: rehearse verify sampling on shared logits buffer and improve OOM message
- [#61330](https://github.com/sgl-project/sglang/pull/61330) [CI] cpu-tests: Clean up anti-pattern and hardware-specific CPU unit tests
- [#61315](https://github.com/sgl-project/sglang/pull/61315) [Fix] test: Pass num_tokens in the Mamba2 conv-layout tracking test
- [#61215](https://github.com/sgl-project/sglang/pull/61215) [Feat] parser: Add Hunyuan reasoning and tool-call parser auto-detection
- [#60501](https://github.com/sgl-project/sglang/pull/60501) [Feat] mistral_large_5: Support Mistral 5 (Nano & Flash) on Nemotron Shortcut with Sparse MQA, MX experts & fused kernels

#### 🐛 New Issues
- [#61355](https://github.com/sgl-project/sglang/issues/61355) [Bug] 4 servers with 8× H20 96GB GPUs can't launch GLM-5.4-FP8 💬3
- [#61178](https://github.com/sgl-project/sglang/issues/61178) [Bug] GDN fused decode: AssertionError conv_state_indices.shape == (batch,) on first use (Qwen3.5 hybrid embedding server, v1.0.0) 💬3
- [#61294](https://github.com/sgl-project/sglang/issues/61294) [Bug] `RMSNorm.forward_cuda` omits dtype guard on default path and crashes on `--dtype float32` 💬2
- [#61299](https://github.com/sgl-project/sglang/issues/61299) [Bug] [KV Events] ZmqEventPublisher.offset_endpoint_port corrupts ephemeral port 0 and misclassifies TCP hosts containing "inproc" 💬2
- [#61255](https://github.com/sgl-project/sglang/issues/61255) [Bug] fused_k_indexer_norm_rope_store: out-of-range out_cache_loc writes a full page past the cache 💬2
- [#61250](https://github.com/sgl-project/sglang/issues/61250) [Bug] hash_topk: out-of-range input_id reads past tid2eid (silent wrong routing / CUDA IMA) 💬2
- [#61317](https://github.com/sgl-project/sglang/issues/61317) [Report] Qwen3-8B LoRA r16 on B300: on 1 of 12 synthetic adapters, SGLang LoRA logprobs are ~1.25x further from a float64 reference than vLLM 💬1
- [#61296](https://github.com/sgl-project/sglang/issues/61296) [Bug] Triton `extend_attention_fwd` ignores `dtype` in SM86/SM89 tile heuristic and exceeds 100 KB shared memory on `--dtype float32` 💬1
- [#61210](https://github.com/sgl-project/sglang/issues/61210) IQuestLoopCoder does not use hybrid SWA KV pool for loop-2 sliding-window layers 💬1
- [#61235](https://github.com/sgl-project/sglang/issues/61235) [Bug] qwen3_coder: writing an XML file with `<function>` elements truncates the file, and streaming returns invalid JSON 💬1
- [#61222](https://github.com/sgl-project/sglang/issues/61222) [Bug] deepseekv31: `<｜tool▁call▁end｜>` inside a string argument loses the tool call, and streaming repeats the arguments thousands of times 💬1
- [#61204](https://github.com/sgl-project/sglang/issues/61204) [Bug] HiCache buffer_only skips a failed sliding-window page on later writes 💬1
- [#61365](https://github.com/sgl-project/sglang/issues/61365) [Feature] Guard against generating from a partially prefilled prompt
- [#61340](https://github.com/sgl-project/sglang/issues/61340) [Bug] gpt-oss: `--init-expert-location` with a non-default map gives garbage output, because the MXFP4 loader ignores the map
- [#61326](https://github.com/sgl-project/sglang/issues/61326) [Bug] DP attention: with the prefill CUDA graph, an idle DP rank computes logits for every padded row and runs out of memory on another rank's long prompt
- [#61307](https://github.com/sgl-project/sglang/issues/61307) [Bug] [Multimodal] Multimodal image and audio data: URL loaders unconditionally base64-decode payloads regardless of declared encoding
- [#61304](https://github.com/sgl-project/sglang/issues/61304) [Bug] [Weight Loader] CLIPModel weight-loader monkey patch hardcodes *.bin, breaking safetensors-only CLIP checkpoints
- [#61303](https://github.com/sgl-project/sglang/issues/61303) [Bug] [Multimodal] MiMoProcessor.smart_resize bypasses the 200:1 aspect-ratio limit when min(height, width) < factor
- [#61300](https://github.com/sgl-project/sglang/issues/61300) [Bug] [Storage] Hf3fsUsrBioClient.check uses all() instead of any(), allowing partially invalid batches to bypass bounds checks and overflow shared memory
- [#61295](https://github.com/sgl-project/sglang/issues/61295) [Bug] `--schedule-policy priority` is listed in `ServerArgs` choices but rejected as unknown in `SchedulePolicy`
- [#61293](https://github.com/sgl-project/sglang/issues/61293) [Bug] DeepSeek-only backends (`dsa`, `dsv4`) fail with late bare `AssertionError` after weight loading on non-DeepSeek models
- [#61292](https://github.com/sgl-project/sglang/issues/61292) [Bug] `context_length <= 1` (`0` and `1`) passes `ServerArgs` validation and crashes KV cache initialization
- [#61290](https://github.com/sgl-project/sglang/issues/61290) [Feat][HiSparse] Periodic KV retrieval reuse (retrieve_stride / StrideKV)
- [#61278](https://github.com/sgl-project/sglang/issues/61278) [Feature] [RFC] [HiCache] Pluggable Auxiliary Memory Tier
- [#61269](https://github.com/sgl-project/sglang/issues/61269) [Feature] Expose model role alongside the active ForwardBatch for debugging
- [#61262](https://github.com/sgl-project/sglang/issues/61262) [Bug] [CPU] fused_linear_sigmoid_mul silently mis-reads a strided post_mul_mat
- [#61259](https://github.com/sgl-project/sglang/issues/61259) [Bug] assign_req_to_token_pool_cpu: duplicate req_pool_indices silently overwrite another request’s KV row
- [#61256](https://github.com/sgl-project/sglang/issues/61256) [Bug] fused_q_indexer_rope_first_quant: out-of-range positions read past cos_sin_cache
- [#61254](https://github.com/sgl-project/sglang/issues/61254) [Bug] mask_topk_ids: negative num_token_non_padded is cast to uint32 and silently disables the padding mask
- [#61243](https://github.com/sgl-project/sglang/issues/61243) [Bug] gemma4: `<tool_call|>` inside a string argument cuts the tool call short
- [#61212](https://github.com/sgl-project/sglang/issues/61212) [Tracking] GLM-5.4 MXFP4-FP8 on 8× H20: validated fixes and launch configuration
- [#61180](https://github.com/sgl-project/sglang/issues/61180) [Bug] IQuestLoopCoder fails on loop 2 with Triton and counts KV layers twice
- [#61128](https://github.com/sgl-project/sglang/issues/61128) [Bug] inkling2 gate_sink / combine_gate_sink: signed int32 pointer-offset overflow and unchecked inner strides
- [#61129](https://github.com/sgl-project/sglang/issues/61129) [Bug] BERT reranking can fail with HTTP 500 when batched with plain /encode requests

#### 🔒 Closed Issues
- [#55477](https://github.com/sgl-project/sglang/issues/55477) [Bug] fp4_mx_block16 KV cache decodes about 200x slower than BF16 because each read dequantizes the whole pool
- [#60395](https://github.com/sgl-project/sglang/issues/60395) [Bug] [CPU] conv1d_cpu divides by zero when stride=0
- [#52546](https://github.com/sgl-project/sglang/issues/52546) [Bug] DFLASH: start-up sampling rehearsal OOMs at memory fractions where serving fits
- [#49186](https://github.com/sgl-project/sglang/issues/49186) [Bug] Whisper: fc1/fc2 are built without the quantization config, so a quantized checkpoint transcribes nothing
- [#61204](https://github.com/sgl-project/sglang/issues/61204) [Bug] HiCache buffer_only skips a failed sliding-window page on later writes
- [#54724](https://github.com/sgl-project/sglang/issues/54724) [Bug] DFlashWorkerV2 and DSparkWorkerV2 capture speculative sampling masks from pre-adjust logits/sampling_info

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 140,585 · **Open issues:** 3,407 · **Last push:** 2h ago

On December 25, 2026, llama.cpp released several new versions, most notably b13708, which introduced F16-KV and re-tiled Q8_0 decode arms for fattn-dpas on Xe2, enhancing support for advanced hardware architectures. Additionally, b13707 added the ability to read videos with vllm-d3 in the systemone API, and b13705 introduced F32 POOL_2D support to further optimize processing capabilities. Significant features merged included the addition of Haiku OS support (#33168) and improvements in the quantization functions for RISC-V (#35399). However, the day also saw the emergence of a critical new issue (#35808) related to the Muse Glimmer 1.5 chat_template, which faces performance degradation due to O(N^2) tool_calls lookup times when handling large message counts.

#### 🚀 New Releases
- [b13708](https://github.com/ggml-org/llama.cpp/releases/tag/b13708) b13708
- [b13707](https://github.com/ggml-org/llama.cpp/releases/tag/b13707) b13707
- [b13706](https://github.com/ggml-org/llama.cpp/releases/tag/b13706) b13706
- [b13705](https://github.com/ggml-org/llama.cpp/releases/tag/b13705) b13705
- [b13704](https://github.com/ggml-org/llama.cpp/releases/tag/b13704) b13704
- [b13703](https://github.com/ggml-org/llama.cpp/releases/tag/b13703) b13703
- [b13702](https://github.com/ggml-org/llama.cpp/releases/tag/b13702) b13702
- [b13701](https://github.com/ggml-org/llama.cpp/releases/tag/b13701) b13701
- [b13700](https://github.com/ggml-org/llama.cpp/releases/tag/b13700) b13700
- [b13699](https://github.com/ggml-org/llama.cpp/releases/tag/b13699) b13699

#### ✅ Merged PRs
- [#32486](https://github.com/ggml-org/llama.cpp/pull/32486) sycl: F16-KV and re-tiled Q8_0 decode arms for fattn-dpas on Xe2
- [#26468](https://github.com/ggml-org/llama.cpp/pull/26468) ggml : fuse soft_max sweeps into fewer passes
- [#35240](https://github.com/ggml-org/llama.cpp/pull/35240) server : read videos with vllm-d3 in /v1/systemone
- [#32204](https://github.com/ggml-org/llama.cpp/pull/32204) opencl: add Q8_0 GET_ROWS support
- [#35763](https://github.com/ggml-org/llama.cpp/pull/35763) opencl : add F32 POOL_2D support
- [#33543](https://github.com/ggml-org/llama.cpp/pull/33543) ggml-cpu : make SVE128 q4_K_q8_K (nrc == 2) results match NEON
- [#35399](https://github.com/ggml-org/llama.cpp/pull/35399) riscv: use explicit RMM rounding in quantize_row_q8_0 and quantize_row_q8_1
- [#33168](https://github.com/ggml-org/llama.cpp/pull/33168) build : add Haiku OS support
- [#35380](https://github.com/ggml-org/llama.cpp/pull/35380) mtmd: phonon - space Japanese text, split long text on CJK, Devanagari and Arabic sentence ends
- [#35525](https://github.com/ggml-org/llama.cpp/pull/35525) mtmd : use contiguous strides for pixtral im2col dummy kernel
- [#34451](https://github.com/ggml-org/llama.cpp/pull/34451) server: add embeddings pool span api
- [#35518](https://github.com/ggml-org/llama.cpp/pull/35518) llama : skip startup mmap prefetch when MoE experts are host-resident
- [#35049](https://github.com/ggml-org/llama.cpp/pull/35049) Vulkan: Use device local memory on DGX and RTX Spark
- [#34727](https://github.com/ggml-org/llama.cpp/pull/34727) vulkan : limit large-head scalar attention to four rows on Qualcomm Android drivers
- [#35714](https://github.com/ggml-org/llama.cpp/pull/35714) vocab : expand pre-tokenizer tests
- [#35549](https://github.com/ggml-org/llama.cpp/pull/35549) webgpu : implement cpy_tensor for device-to-device copies
- [#35074](https://github.com/ggml-org/llama.cpp/pull/35074) vulkan: re-enable FA flip and q_in_regs on AMD proprietary driver 26.…
- [#35590](https://github.com/ggml-org/llama.cpp/pull/35590) chat : fix union-typed tool arguments in the Muse parser
- [#35727](https://github.com/ggml-org/llama.cpp/pull/35727) ggml-webgpu : support in-place split GLU
- [#35789](https://github.com/ggml-org/llama.cpp/pull/35789) model : set n_rot for plamo2
- [#35707](https://github.com/ggml-org/llama.cpp/pull/35707) models : add GLM-5.4 text support
- [#35777](https://github.com/ggml-org/llama.cpp/pull/35777) ui: fix skip reasoning after a tool call
- [#35699](https://github.com/ggml-org/llama.cpp/pull/35699) opencl : fix remaining warm program cache misses
- [#35560](https://github.com/ggml-org/llama.cpp/pull/35560) vulkan: add Intel Xe2 int8 coopmat matmul support
- [#34899](https://github.com/ggml-org/llama.cpp/pull/34899) ggml : add HGGC backend
- [#35588](https://github.com/ggml-org/llama.cpp/pull/35588) ui: use the regular MCP sign-in for the Hugging Face MCP server
- [#31485](https://github.com/ggml-org/llama.cpp/pull/31485) opencl : fix Adreno 830 invalid work-group size in q6_K tiled GEMM

#### 🐛 New Issues
- [#35808](https://github.com/ggml-org/llama.cpp/issues/35808) Muse Glimmer 1.5 chat_template has O(N^2) tool_calls lookup (15s/turn at 1,598 msgs) + q4_1 KV missing CUDA FA vector kernel 💬1
- [#35815](https://github.com/ggml-org/llama.cpp/issues/35815) Misc. bug: Qwen3-Coder parser silently drops a tool call when a boolean argument is written True 💬1
- [#35814](https://github.com/ggml-org/llama.cpp/issues/35814) Misc. bug: MiniMax-M3 tool call fails to parse when an argument schema is a free-form object or an array without items 💬1
- [#35796](https://github.com/ggml-org/llama.cpp/issues/35796) server: tools + response_format rejected since #31862, breaking Codex auto-review 💬1
- [#35837](https://github.com/ggml-org/llama.cpp/issues/35837) Eval bug: llama-server scrambles the second image if two images have different shapes (Gemma 4) `bug-unconfirmed`
- [#35835](https://github.com/ggml-org/llama.cpp/issues/35835) Misc. bug: llama-quantize --target-size writes general.file_type = F16 when an output file is given
- [#35834](https://github.com/ggml-org/llama.cpp/issues/35834) Misc. bug: preset.ini examples in docs/preset.md fail with "option 'mmap' not recognized"
- [#35829](https://github.com/ggml-org/llama.cpp/issues/35829) Misc. bug: SYCL: MoE cache direct I/O fails with EFAULT and falls back to mmap
- [#35825](https://github.com/ggml-org/llama.cpp/issues/35825) Eval bug: Vulkan + F16 mmproj: NaN image token from the pixtral graph, then all long requests fail until restart
- [#35803](https://github.com/ggml-org/llama.cpp/issues/35803) Misc. bug: big integers in a tool definition turn negative in the prompt `bug-unconfirmed`
- [#35805](https://github.com/ggml-org/llama.cpp/issues/35805) Eval bug: ROCm: VRAM grows on each HIP graph update
- [#35791](https://github.com/ggml-org/llama.cpp/issues/35791) Misc. bug: mtmd: Program tries to allocate ~3e18 bytes when preproc_image_size of idefics3 mmproj is 1e9 `bug-unconfirmed`
- [#35788](https://github.com/ggml-org/llama.cpp/issues/35788) Misc. bug: mtmd: Program tries to allocate LONG_MAX when directory is given to --audio, on Linux `bug-unconfirmed`
- [#35783](https://github.com/ggml-org/llama.cpp/issues/35783) Misc. bug: mtmd: GGML_ASSERT failure causes an abort when subsampling_factor of parakeet mmproj is not 8 `bug-unconfirmed`
- [#35782](https://github.com/ggml-org/llama.cpp/issues/35782) Eval bug: PLaMo 2 aborts when the context is created (tensor buffer not set)
- [#35775](https://github.com/ggml-org/llama.cpp/issues/35775) Misc. bug: MCP tools visible and called correctly in WebUI, but dispatch fails with "Unknown tool" (regression v1.1.1 → b13683) `bug-unconfirmed`
- [#35752](https://github.com/ggml-org/llama.cpp/issues/35752) Misc. bug: CUDA on Windows reports VRAM used by other processes as free, causing --fit to overfill GPU `bug-unconfirmed`
- [#35765](https://github.com/ggml-org/llama.cpp/issues/35765) Feature Request: [SYCL] Need a simple script to download the SYCL backend binary release package and install locally. `enhancement`
- [#35754](https://github.com/ggml-org/llama.cpp/issues/35754) Compile bug: C++20 build fails on MSVC (char8_t in llama-chat.cpp)
- [#35749](https://github.com/ggml-org/llama.cpp/issues/35749) Misc. bug: ggml-webgpu: SSM_SCAN is wrong without subgroups when d_state is not a power of two

#### 🔒 Closed Issues
- [#35129](https://github.com/ggml-org/llama.cpp/issues/35129) Eval bug: Mistral 5 Nano Flash Attention Multi tilt bug on ROCm after ubatch 64
- [#31472](https://github.com/ggml-org/llama.cpp/issues/31472) spec: draft-dflash/dspark breaks temp-0 output identity on qwen35moe targets, backend-independent (divergence at 100% acceptance)
- [#32587](https://github.com/ggml-org/llama.cpp/issues/32587) Feature Request: server: per-span mean pooling on /embedding with --pooling none (`pool_groups`)
- [#34775](https://github.com/ggml-org/llama.cpp/issues/34775) Feature Request: add a PPU backend for T-Head Zhenwu AI accelerators
- [#31298](https://github.com/ggml-org/llama.cpp/issues/31298) Eval bug: glm-ocr GGUF (Ollama conversion) has no chat_template — default framing causes template-token repetition loops; pass-through template fixes it
- [#31704](https://github.com/ggml-org/llama.cpp/issues/31704) Eval bug: cancelled long embedding is never released — server then serves nothing while /health reports ok
- [#35808](https://github.com/ggml-org/llama.cpp/issues/35808) Muse Glimmer 1.5 chat_template has O(N^2) tool_calls lookup (15s/turn at 1,598 msgs) + q4_1 KV missing CUDA FA vector kernel
- [#32073](https://github.com/ggml-org/llama.cpp/issues/32073) Misc. bug: Skip reasoning doesn't work after tool calls
- [#35398](https://github.com/ggml-org/llama.cpp/issues/35398) RVV Q8_0/Q8_1 quantization uses dynamic frm instead of round-half-away-from-zero
- [#35709](https://github.com/ggml-org/llama.cpp/issues/35709) Feature Request: GLM-5.4 text support

### Ollama (`ollama/ollama`)

**Stars:** 191,304 · **Open issues:** 5,348 · **Last push:** 1h ago

On December 25, 2026, Ollama released version v0.40.26, which introduced more reliable tool calling with Muse Glimmer versions 1.0 and 1.5, as well as faster responses in Claude Code on the MLX runner due to an enhanced prompt cache that retains edits before submission. Additionally, streaming of long responses through the OpenAI-compatible Responses API has been improved, ensuring that the `/v1/chat/completions` endpoint no longer returns errors when a prior tool call is involved. Two merged pull requests addressed the reporting of context limits on the `/v1/messages` endpoint and introduced a retry mechanism for invalid reviewer decisions. A notable new issue has emerged regarding support for the Dory2.0 architecture, specifically with the NVIDIA-Nemotron-Labs-Dory2.0-4B.

#### 🚀 New Releases
- [v0.40.26](https://github.com/ollama/ollama/releases/tag/v0.40.26) v0.40.26

#### ✅ Merged PRs
- [#20774](https://github.com/ollama/ollama/pull/20774) anthropic: report context limits on /v1/messages
- [#20884](https://github.com/ollama/ollama/pull/20884) agent: retry once when the reviewer returns an invalid decision

#### 🐛 New Issues
- [#20873](https://github.com/ollama/ollama/issues/20873) Support Dory2.0 (dory2 architecture): NVIDIA-Nemotron-Labs-Dory2.0-4B
- [#20867](https://github.com/ollama/ollama/issues/20867) decision: /v1/systemone rejects empty state for clef (and other non-vllm-d3 encodings)

#### 🔒 Closed Issues
- [#20818](https://github.com/ollama/ollama/issues/20818) Bug Desc: llama.cpp runner configuration inaccessible and prompt cache exceeds available system memory
- [#19911](https://github.com/ollama/ollama/issues/19911) [Bug]: `/api/chat` with an image returns HTTP 400 when message text contains `[img-`
- [#19792](https://github.com/ollama/ollama/issues/19792) /v1/chat/completions silently ends the stream (no finish_reason, no [DONE]) when the glimmer parser raises mid-generation — clients report "stream ended without reason"
- [#20517](https://github.com/ollama/ollama/issues/20517) MLX runner: DFlash2 models drop the whole prefix cache on any small rewind once the prompt passes the draft's sliding window (qwen4:35b-a3b-dflash2-nvfp4)
- [#20451](https://github.com/ollama/ollama/issues/20451) [Bug] [InferHunt] Glimmer drops namespaced tool calls at implicit assistant message boundaries

### LiteLLM (`BerriAI/litellm`)

**Stars:** 65,802 · **Open issues:** 6,429 · **Last push:** <1h ago

On December 25, 2026, LiteLLM released version 1.115.1, introducing 16 updates including 2 new features and several important fixes. Key changes include enhancements to the cost mapping functionalities and improvements to various model responses, notably ensuring that JSON answers from the Claude model remain intact during processing. Additionally, significant quality-of-life updates were made, such as fixing Azure GPT Live session pricing and refining how cached prompts are priced. A notable new issue was logged regarding the AI Hub generating incorrect Chat Completions examples, signaling potential challenges for model integration going forward.

#### 🚀 New Releases
- [v1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1) v1.115.1
- [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3) v1.114.3

#### ✅ Merged PRs
- [#61582](https://github.com/BerriAI/litellm/pull/61582) fix(cost-map): cap Mistral Large 4 output at the 262,144 tokens Mistral accepts
- [#61563](https://github.com/BerriAI/litellm/pull/61563) fix(mcp): offer a role only the toolset tools it may add
- [#61555](https://github.com/BerriAI/litellm/pull/61555) fix(ollama): price cached prompt tokens at the cached input rate
- [#61573](https://github.com/BerriAI/litellm/pull/61573) fix(cost-map): price Azure gpt-live-1.2 Live sessions
- [#61560](https://github.com/BerriAI/litellm/pull/61560) fix(cli): keep lite copilot working on Mistral Large 4, older Copilot CLIs and --model auto
- [#61569](https://github.com/BerriAI/litellm/pull/61569) feat(cost-map): add Fireworks GLM-5.4 serverless row
- [#61448](https://github.com/BerriAI/litellm/pull/61448) fix(cost-map): rolling model metadata audit (2026-12-24)
- [#61559](https://github.com/BerriAI/litellm/pull/61559) fix(logging): store the served reply in S3 when a logging_only guardrail masks a stream
- [#61562](https://github.com/BerriAI/litellm/pull/61562) fix(cost-map): record 10 second Luma Ray 3.2 text-to-video clips at fal's charge
- [#61558](https://github.com/BerriAI/litellm/pull/61558) test(router_rust): give a sync chat stream that stops for a human time to reach that step before its deadline
- [#61550](https://github.com/BerriAI/litellm/pull/61550) fix(cost-map): route Bedrock India Claude Sonnet 5.6 to InvokeModel so reasoning effort and context management work again
- [#61556](https://github.com/BerriAI/litellm/pull/61556) test(langfuse): check only LiteLLM's own log lines when media Langfuse already holds is linked
- [#61246](https://github.com/BerriAI/litellm/pull/61246) fix(responses): only resend Claude thinking blocks where their place is known
- [#61342](https://github.com/BerriAI/litellm/pull/61342) fix(anthropic): backport #61320 to stable/1.115.x so JSON answers stay whole when Claude thinks after text
- [#61355](https://github.com/BerriAI/litellm/pull/61355) fix(anthropic): backport #61320 and #61365 to stable/1.114.x so JSON answers stay whole when Claude thinks after text
- [#61552](https://github.com/BerriAI/litellm/pull/61552) fix(fal_ai): read a cost map flag to send and bill fractional video durations
- [#61384](https://github.com/BerriAI/litellm/pull/61384) fix(proxy-extras): apply an additive migration again after a killed boot left it unrecorded
- [#57016](https://github.com/BerriAI/litellm/pull/57016) fix(router): drop a retry's /v1/messages message_start in every SSE spelling
- [#61252](https://github.com/BerriAI/litellm/pull/61252) refactor: delete unreferenced functions, classes, modules, and their tests
- [#61526](https://github.com/BerriAI/litellm/pull/61526) feat(cost-map): add OpenCode Console models and refresh OpenCode Go rows
- [#60439](https://github.com/BerriAI/litellm/pull/60439) feat(nebius)!: route the nebius provider to Token Factory and forward reasoning_effort
- [#59945](https://github.com/BerriAI/litellm/pull/59945) fix(responses): route proxy file ids in tool call output parts
- [#60773](https://github.com/BerriAI/litellm/pull/60773) fix(gemini)!: only cap an image size above the model's largest tier when drop_params is on
- [#60805](https://github.com/BerriAI/litellm/pull/60805) feat(model-catalog): accept the dated Claude computer tool version on cost map rows
- [#60756](https://github.com/BerriAI/litellm/pull/60756) fix(cost): bill a deployment's own cache read and write rates above long-context thresholds
- [#61191](https://github.com/BerriAI/litellm/pull/61191) fix(proxy): give guardrails the real request context on pass-through routes
- [#60659](https://github.com/BerriAI/litellm/pull/60659) feat(proxy): deactivate LiteLLM users whose LDAP account is disabled
- [#61514](https://github.com/BerriAI/litellm/pull/61514) fix(bedrock): keep tools let through by allowed_openai_params and drop tool_choice with a dropped web_search on the Responses API
- [#60960](https://github.com/BerriAI/litellm/pull/60960) fix(bedrock): recognize the in. cross-region inference profile prefix and keep in. Claude on its base route
- [#60125](https://github.com/BerriAI/litellm/pull/60125) feat(cost-map): load LITELLM_MODEL_COST_MAP_URL from a local file
- [#61498](https://github.com/BerriAI/litellm/pull/61498) test(cost): add azure gpt-6.2-sol flex cost tracking case and refresh azure gpt-6.1-terra usage blocks
- [#61540](https://github.com/BerriAI/litellm/pull/61540) test(rust): expect the renamed native output opt-out key in the Bedrock Invoke warning
- [#61534](https://github.com/BerriAI/litellm/pull/61534) test(secret_detection): check the sk- separator run is one regex match instead of timing the scan with a 2 second wall clock
- [#61531](https://github.com/BerriAI/litellm/pull/61531) fix(router): pin callers on team models that share a public name
- [#61536](https://github.com/BerriAI/litellm/pull/61536) test(agents): say why a credential api_base registers a Foundry agent that has no address of its own
- [#61539](https://github.com/BerriAI/litellm/pull/61539) fix(cost-map): add two fal_ai MiniMax H3 Max looping video rows and halve Pixelcut Looping Video to Fal's new rate
- [#61538](https://github.com/BerriAI/litellm/pull/61538) fix(cost-map): add the retirement dates Databricks published for DeepSeek V4.1 Flash (1017) and its Fast endpoint
- [#61512](https://github.com/BerriAI/litellm/pull/61512) fix(websearch_interception): run web_search_options and hosted tool_choice searches on chat completions
- [#61535](https://github.com/BerriAI/litellm/pull/61535) test(sagemaker): run the rerank timeout tests on a clock the test controls instead of real one-second replies
- [#61233](https://github.com/BerriAI/litellm/pull/61233) test(integration): expect the context window overflow to be logged with its HTTP status
- [#60640](https://github.com/BerriAI/litellm/pull/60640) test(cost): add tier 1 cost tracking cases for claude-opus-5-6, claude-sonnet-5-6, gpt-6.3-astra, and azure_ai claude-fable-5-2
- [#61247](https://github.com/BerriAI/litellm/pull/61247) fix(proxy): free a finished streamed /v1/messages call without a cleanup pass
- [#61234](https://github.com/BerriAI/litellm/pull/61234) test(integration): expect text_offset 0 on Claude thinking written after text
- [#61532](https://github.com/BerriAI/litellm/pull/61532) test(agent-discovery): expect a credential's api_base to register the project address
- [#59989](https://github.com/BerriAI/litellm/pull/59989) refactor(ui): use the shared components on the agent change request list
- [#61510](https://github.com/BerriAI/litellm/pull/61510) fix(router): merge each worker's latency samples into the shared Redis map
- [#61522](https://github.com/BerriAI/litellm/pull/61522) feat(model-catalog): read the bedrock_supports_converse_unsigned_reasoning_replay cost map field
- [#61518](https://github.com/BerriAI/litellm/pull/61518) fix(router): move a caller's affinity pin off a deleted deployment
- [#61511](https://github.com/BerriAI/litellm/pull/61511) fix(router): stop failover from calling a failed deployment again
- [#61516](https://github.com/BerriAI/litellm/pull/61516) fix(types): add interaction get, delete, and cancel call types
- [#61507](https://github.com/BerriAI/litellm/pull/61507) fix(proxy): keep /key/list pages stable when keys tie on the sort value
- [#61509](https://github.com/BerriAI/litellm/pull/61509) fix(router): stop latency-based-routing from treating rpm: 0 and tpm: 0 as unlimited
- [#61503](https://github.com/BerriAI/litellm/pull/61503) fix(proxy): accept every loadable object type in supported_db_objects
- [#61494](https://github.com/BerriAI/litellm/pull/61494) fix(proxy): list only the team aliases a key can call and read each alias target once
- [#61505](https://github.com/BerriAI/litellm/pull/61505) fix(ui): show a rerank usage example for models with mode rerank
- [#61501](https://github.com/BerriAI/litellm/pull/61501) fix(types): keep a single choice passed to ModelResponseStream without a list
- [#61382](https://github.com/BerriAI/litellm/pull/61382) fix(embeddings): return every embedding response the OpenAI SDK parser returned
- [#53757](https://github.com/BerriAI/litellm/pull/53757) fix(router): check supported endpoints on sync responses, generate_content, and adapter completion calls
- [#61490](https://github.com/BerriAI/litellm/pull/61490) fix(responses): let the cancel watcher's successful reads keep the Redis breaker closed
- [#61484](https://github.com/BerriAI/litellm/pull/61484) fix(fireworks_ai): route and bill router-only short names like glm-5p3-us as Fireworks routers
- [#61483](https://github.com/BerriAI/litellm/pull/61483) fix(guardrails): apply tool_permission code execution rules to tools code execution may call
- [#57302](https://github.com/BerriAI/litellm/pull/57302) fix(gemini): map image detail original to ultra high resolution on Gemini 3+
- [#61477](https://github.com/BerriAI/litellm/pull/61477) feat(model-catalog): read the gemini_ media resolution flags so rows that set them pass the cost map guard
- [#61350](https://github.com/BerriAI/litellm/pull/61350) fix(token_counter): never count less than an assistant turn's reasoning_content
- [#61473](https://github.com/BerriAI/litellm/pull/61473) fix(interactions): send no cost headers at stream open and return Router interaction streams in the hidden params wrapper
- [#61468](https://github.com/BerriAI/litellm/pull/61468) fix(cli): keep lite opencode launching when OPENCODE_CONFIG_CONTENT is already set
- [#61460](https://github.com/BerriAI/litellm/pull/61460) fix(cost-map): cost Azure gpt-5.6-luna priority requests at the priority meters
- [#61469](https://github.com/BerriAI/litellm/pull/61469) fix(credentials): keep Copilot user links and shared media calls working for mixed credentials
- [#61431](https://github.com/BerriAI/litellm/pull/61431) test(messages): expect the retry that clears every thinking block after a second rejection
- [#61416](https://github.com/BerriAI/litellm/pull/61416) fix(roles): keep servers with accounts admin-only
- [#57281](https://github.com/BerriAI/litellm/pull/57281) fix(cost): bill failed calls, finished images, and Together AI calls on a cross-provider base_model like a direct deployment
- [#59970](https://github.com/BerriAI/litellm/pull/59970) test(agents): check what agent change request routes return, and list the missing e2e cells
- [#60837](https://github.com/BerriAI/litellm/pull/60837) fix(router): keep a deployment's own api_key when a request sends a blank one
- [#47939](https://github.com/BerriAI/litellm/pull/47939) fix(bedrock): forward the interleaved-thinking beta on Bedrock Invoke and Converse
- [#61442](https://github.com/BerriAI/litellm/pull/61442) fix(proxy): list a user's teams when their id holds a Unicode line separator
- [#59152](https://github.com/BerriAI/litellm/pull/59152) chore(roles): remove unused code and log a failed tool listing as one line
- [#59076](https://github.com/BerriAI/litellm/pull/59076) feat(soniox)!: let realtime clients set context, diarization, and language identification per session
- [#61446](https://github.com/BerriAI/litellm/pull/61446) fix(bedrock): forward the thinking-token-count beta on Bedrock Invoke for Claude 4.5 and newer
- [#61441](https://github.com/BerriAI/litellm/pull/61441) fix(collector): keep the sidecar of a passwordless database user starting with the pooler on
- [#60374](https://github.com/BerriAI/litellm/pull/60374) fix(code_interpreter): scope session sandboxes to the calling key
- [#58268](https://github.com/BerriAI/litellm/pull/58268) fix(exa): bill reported search costs and retain result fields
- [#61437](https://github.com/BerriAI/litellm/pull/61437) fix(ui): read the bulk user CSV delimiter from the header row
- [#61434](https://github.com/BerriAI/litellm/pull/61434) fix(agents): restore the rest of an agent when a session limit is not a plain number
- [#61417](https://github.com/BerriAI/litellm/pull/61417) feat(ui): let a role add MCP servers
- [#61421](https://github.com/BerriAI/litellm/pull/61421) fix(anthropic): replay an unrun server tool call in the order Claude wrote it
- [#61423](https://github.com/BerriAI/litellm/pull/61423) fix(proxy): keep streams and per-chunk hooks working beside a guardrail
- [#59969](https://github.com/BerriAI/litellm/pull/59969) feat(ui): create and edit roles from the Roles tab
- [#61426](https://github.com/BerriAI/litellm/pull/61426) fix(proxy): cancel the provider batch when LiteLLM cannot save a new managed batch
- [#61419](https://github.com/BerriAI/litellm/pull/61419) fix(bedrock): send only valid adaptive thinking fields on profile ARN retries
- [#58310](https://github.com/BerriAI/litellm/pull/58310) feat(proxy): order the Codex model catalog by model_info.codex_priority
- [#59980](https://github.com/BerriAI/litellm/pull/59980) feat(ui): see and delete roles on the Roles tab
- [#59979](https://github.com/BerriAI/litellm/pull/59979) feat(ui): give and take roles on a user's page
- [#59967](https://github.com/BerriAI/litellm/pull/59967) feat(roles): let a proxy admin create, edit and delete roles
- [#59985](https://github.com/BerriAI/litellm/pull/59985) feat(ui): let a role change and delete MCP servers
- [#61408](https://github.com/BerriAI/litellm/pull/61408) fix(cost): bill a fastest_response winner at the service tier it was sent when a Bedrock attempt dropped it
- [#61413](https://github.com/BerriAI/litellm/pull/61413) fix(auto_router): count the savings baseline for /v1/messages requests that ask for resumption
- [#61395](https://github.com/BerriAI/litellm/pull/61395) fix(control-plane): forward change request routes when the dataplane has them switched on
- [#61394](https://github.com/BerriAI/litellm/pull/61394) fix(bedrock): keep cache points and thinking-first turns accepted by Converse after the written-order change
- [#61403](https://github.com/BerriAI/litellm/pull/61403) fix(guardrails): return masked transcript copies when an extra guardrail scan fails or disagrees
- [#61390](https://github.com/BerriAI/litellm/pull/61390) fix(responses): serve valid WebSocket turns after a rejected non-turn frame or an unechoed stream_id

#### 🐛 New Issues
- [#61335](https://github.com/BerriAI/litellm/issues/61335) [Bug]: AI Hub generates a Chat Completions example for models with mode `rerank` `domain:ui` `priority:p2` `lift:small` 💬4
- [#61508](https://github.com/BerriAI/litellm/issues/61508) [Feature]: Record provider content-filter blocks (finish reason, block source, provider request ID) in spend logs and StandardLoggingPayload `llm translation` `priority:p3` `lift:medium` `domain:observability` 💬3
- [#61479](https://github.com/BerriAI/litellm/issues/61479) [Bug]: latency-based-routing workers overwrite each other's latency samples in Redis 💬3
- [#61520](https://github.com/BerriAI/litellm/issues/61520) [Bug]: Title: Docs: `redact_tokens_in_spend_logs` is documented as on by default, but it is opt-in since #51729 `bug` `llm translation` `priority:p3` `lift:small` 💬2
- [#61470](https://github.com/BerriAI/litellm/issues/61470) [Bug]: Scheduler admits the whole priority queue at once when no deployment is healthy `llm translation` `domain:routing` `priority:p2` `lift:small` 💬2
- [#61420](https://github.com/BerriAI/litellm/issues/61420) [Bug]: Docs/Bug → "agents" missing from documented supported_db_objects values and SupportedDBObjectType enum `bug` `priority:p2` `lift:small` `domain:platform` 💬2
- [#61481](https://github.com/BerriAI/litellm/issues/61481) [Bug]: ModelResponseStream silently discards a single StreamingChoices or dict passed as choices `bug` 💬2
- [#61380](https://github.com/BerriAI/litellm/issues/61380) [Bug]: Responses API stream forwards events after the first terminal event, so a truncated answer also ends as completed `llm translation` `domain:llm-translation` `priority:p2` `lift:small` 💬2
- [#61411](https://github.com/BerriAI/litellm/issues/61411) [Bug]: /key/list repeats some keys and skips others when paging by spend or max_budget `priority:p2` `lift:small` `domain:auth` 💬1
- [#61472](https://github.com/BerriAI/litellm/issues/61472) [Bug]: latency-based-routing treats rpm: 0 and tpm: 0 as unlimited `llm translation` `domain:routing` `priority:p2` `lift:small` 💬1
- [#61432](https://github.com/BerriAI/litellm/issues/61432) [Bug]: supported_db_objects rejects six values that the proxy checks for `bug` `llm translation` `priority:p2` `lift:small` 💬1
- [#61415](https://github.com/BerriAI/litellm/issues/61415) [Feature]: Unused-budget rollover for API keys (budget_rollover) `enhancement` `llm translation` `priority:p3` `lift:large` 💬1
- [#61447](https://github.com/BerriAI/litellm/issues/61447) [Bug]: Bedrock Converse sends Kimi and GLM their own reasoning back as plain answer text `bug` `llm translation` `claude code` `domain:llm-translation` 💬1
- [#61581](https://github.com/BerriAI/litellm/issues/61581) [Feature]: Add Thine to the MCP server discovery list `claude code`
- [#61566](https://github.com/BerriAI/litellm/issues/61566) [Bug]: Preserve reasoning summaries alongside custom tool calls
- [#61565](https://github.com/BerriAI/litellm/issues/61565) [Bug]: Keep text segments separate across reasoning in Responses streams
- [#61488](https://github.com/BerriAI/litellm/issues/61488) [Bug]: Cached streaming chat completions come back without logprobs `llm translation` `domain:llm-translation` `priority:p2` `lift:small`
- [#61497](https://github.com/BerriAI/litellm/issues/61497) [Bug]: Persistent Gateway Chat lacks MCP integrations and per-user OAuth credential management `bug` `llm translation` `domain:ui` `priority:p2`
- [#61524](https://github.com/BerriAI/litellm/issues/61524) [Bug]: block_code_execution turns \n into a line break in text it allows, breaking JSON `llm translation` `domain:guardrails` `priority:p2` `lift:small`
- [#61418](https://github.com/BerriAI/litellm/issues/61418) [Feature]: allow llm_api_routes virtual keys to list skills via /skill-hub/skills `enhancement` `priority:p3` `lift:small` `domain:auth`
- [#61471](https://github.com/BerriAI/litellm/issues/61471) [Bug]: Fireworks AI returns <think> tags in content and leaves reasoning_content empty `domain:llm-translation` `priority:p2` `lift:small`

#### 🔒 Closed Issues
- [#61335](https://github.com/BerriAI/litellm/issues/61335) [Bug]: AI Hub generates a Chat Completions example for models with mode `rerank`
- [#46951](https://github.com/BerriAI/litellm/issues/46951) [Bug]: Key with empty models list bypasses unified access-group restrictions (access_group_ids never consulted)
- [#48678](https://github.com/BerriAI/litellm/issues/48678) [Bug]: Memory grows ~100 MB/min per pod and liveness fails after upgrading v1.105.1 → v1.106.4 (rollback fixes it)
- [#61479](https://github.com/BerriAI/litellm/issues/61479) [Bug]: latency-based-routing workers overwrite each other's latency samples in Redis
- [#60124](https://github.com/BerriAI/litellm/issues/60124) [Feature]: let LITELLM_MODEL_COST_MAP_URL load a local file (file://) for air-gapped proxies
- [#44578](https://github.com/BerriAI/litellm/issues/44578) [Feature]: Better Support for Local Cost Maps and hot reloads of costmap
- [#61184](https://github.com/BerriAI/litellm/issues/61184) [Bug]: Weighted failover calls the primary again after both ordered deployments fail with zero retries
- [#61185](https://github.com/BerriAI/litellm/issues/61185) [Bug]: Ordered fallback sends the same request twice to the secondary when the primary is cooling down
- [#61228](https://github.com/BerriAI/litellm/issues/61228) [Bug]: Getting, deleting or cancelling an interaction returns 500 when a guardrail converts the call type to CallTypes
- [#61420](https://github.com/BerriAI/litellm/issues/61420) [Bug]: Docs/Bug → "agents" missing from documented supported_db_objects values and SupportedDBObjectType enum
- [#61481](https://github.com/BerriAI/litellm/issues/61481) [Bug]: ModelResponseStream silently discards a single StreamingChoices or dict passed as choices
- [#58144](https://github.com/BerriAI/litellm/issues/58144) [Feature]: Let the Codex model catalog list a different order from the other `/v1/models` shapes
- [#61226](https://github.com/BerriAI/litellm/issues/61226) [Bug]: Deployment affinity stops working for a caller when the pinned deployment is recreated under a new id
- [#61411](https://github.com/BerriAI/litellm/issues/61411) [Bug]: /key/list repeats some keys and skips others when paging by spend or max_budget
- [#61472](https://github.com/BerriAI/litellm/issues/61472) [Bug]: latency-based-routing treats rpm: 0 and tpm: 0 as unlimited
- [#61432](https://github.com/BerriAI/litellm/issues/61432) [Bug]: supported_db_objects rejects six values that the proxy checks for
- [#44510](https://github.com/BerriAI/litellm/issues/44510) docs: contributing link in terraform/provider/README.md points at a non-existent path
- [#60338](https://github.com/BerriAI/litellm/issues/60338) [Bug]: GET /team/list?user_id= fetches every team even when the user belongs to none

### Unsloth (`unslothai/unsloth`)

**Stars:** 85,131 · **Open issues:** 1,154 · **Last push:** <1h ago

On December 25, 2026, Unsloth released version v0.1.942-beta, introducing significant enhancements including a Git in Chat feature, a new side panel for file management, and the ability to work within folders while browsing Git history seamlessly. The update also addressed over 200 bug fixes, notably merging several critical improvements such as faster step completions with RX 9000 cards and enhanced performance for GPTQ models under specific conditions. Among the significant merged features, the Studio now boasts improved response times when handling long PDFs and better synchronization of imported chats. However, a new issue has been reported regarding the bug where reopening a saved Side Chat results in a crash in Studio Desktop 0.1.942-beta, highlighting ongoing challenges as development continues.

#### 🚀 New Releases
- [v0.1.942-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.942-beta) Git in Chat + New Side Panel + Folders

#### ✅ Merged PRs
- [#26183](https://github.com/unslothai/unsloth/pull/26183) Studio: Mistral fine-tuning keeps tool calls and the system prompt
- [#26192](https://github.com/unslothai/unsloth/pull/26192) RX 9000 cards: generation uses the whole LoRA, and GRPO steps are 1.3 to 4 times faster
- [#26015](https://github.com/unslothai/unsloth/pull/26015) GPTQ models no longer crash without a C compiler when gptqmodel is imported before Unsloth
- [#26186](https://github.com/unslothai/unsloth/pull/26186) NVFP4 and FP8 checkpoints load again under FSDP2
- [#25730](https://github.com/unslothai/unsloth/pull/25730) Studio: picking an image model no longer freezes other requests while the native engine answers
- [#25719](https://github.com/unslothai/unsloth/pull/25719) Studio: long agent turns start each tool and compact seconds sooner when the context is nearly full
- [#25715](https://github.com/unslothai/unsloth/pull/25715) Studio: keeping imported chats in sync reads only the chats that changed
- [#25725](https://github.com/unslothai/unsloth/pull/25725) Studio: the project git panel answers in a fraction of the time with many remote branches
- [#25755](https://github.com/unslothai/unsloth/pull/25755) Studio: read uploaded and saved H.264 and VP9 clips on several cores (15 s clip to continue: 4.2 to 1.1 s)
- [#25804](https://github.com/unslothai/unsloth/pull/25804) Studio: opening the model picker again no longer redraws every row (about 40% less script time)
- [#25803](https://github.com/unslothai/unsloth/pull/25803) Studio: a tool that prints a lot no longer freezes the chat page (20 s of page work down to 2 s)
- [#25721](https://github.com/unslothai/unsloth/pull/25721) unsloth start: open the agent about a second sooner once the model is loaded
- [#25718](https://github.com/unslothai/unsloth/pull/25718) Studio: a large character library no longer pauses replies when you return to the tab
- [#25717](https://github.com/unslothai/unsloth/pull/25717) Studio: Claude Agent chats no longer start the CLI again for every tool round
- [#25727](https://github.com/unslothai/unsloth/pull/25727) Studio: read a long web PDF once, not again for every part
- [#26188](https://github.com/unslothai/unsloth/pull/26188) Studio: Gemma-4-26B reads 30K prompts about 23% faster on a 12 GB NVIDIA card with more of it in use (Linux)
- [#26180](https://github.com/unslothai/unsloth/pull/26180) Radeon: GRPO with 4-bit models takes 30 to 44% less time per step
- [#26177](https://github.com/unslothai/unsloth/pull/26177) Windows ARM64: a signed pandas, so Smart App Control no longer stops training
- [#26184](https://github.com/unslothai/unsloth/pull/26184) Studio GRPO: use the completion column as the reference answer
- [#25744](https://github.com/unslothai/unsloth/pull/25744) Studio: a reply cut off by the context window goes on with transformers and MLX models
- [#26132](https://github.com/unslothai/unsloth/pull/26132) Studio: with Ministral 3 and similar chat templates, a repeated tool call no longer breaks the chat
- [#26040](https://github.com/unslothai/unsloth/pull/26040) The first load_in_fp8 no longer makes the first training step take minutes
- [#26044](https://github.com/unslothai/unsloth/pull/26044) Generating with changing batch sizes keeps much less GPU memory
- [#26124](https://github.com/unslothai/unsloth/pull/26124) Core repo tests CI: even out the shards so none runs into its time limit
- [#26105](https://github.com/unslothai/unsloth/pull/26105) Studio: the first picture after a start comes about half a second sooner
- [#26151](https://github.com/unslothai/unsloth/pull/26151) Studio: Qwen4 writes about 30% faster where it just fits an NVIDIA card
- [#26172](https://github.com/unslothai/unsloth/pull/26172) ROCm: Gemma-4-12B writes faster after long prompts on a Radeon AI PRO R9700
- [#26166](https://github.com/unslothai/unsloth/pull/26166) Without Triton, a large batch no longer runs out of memory in the loss
- [#26171](https://github.com/unslothai/unsloth/pull/26171) ROCm: Strix Halo reads long Gemma 4 prompts faster on Linux
- [#26152](https://github.com/unslothai/unsloth/pull/26152) load_in_fp8 with Qwen3.8-Flash-Next loads its FP8 repository
- [#26170](https://github.com/unslothai/unsloth/pull/26170) Desktop on Windows: winget uninstall removes the app without waiting for a click
- [#26165](https://github.com/unslothai/unsloth/pull/26165) Studio: a long chat that is compacted in one go can be searched to its end
- [#26154](https://github.com/unslothai/unsloth/pull/26154) Studio: the idle batch speed test keeps its finished rounds when a request interrupts it
- [#26158](https://github.com/unslothai/unsloth/pull/26158) Studio: text quoted in a prompt cannot end its own quote
- [#26168](https://github.com/unslothai/unsloth/pull/26168) Windows: pip install unsloth may take PyArrow 24, for newer datasets and transformers
- [#26163](https://github.com/unslothai/unsloth/pull/26163) Studio UI tests: the /skills draft check waits for the app to start like the other reloads
- [#26149](https://github.com/unslothai/unsloth/pull/26149) Rollouts and generate(): Python no longer waits for the GPU at every token to read the positions and the padding mask
- [#25898](https://github.com/unslothai/unsloth/pull/25898) Muon and Adafactor train under tensor parallel, expert parallel and FSDP2
- [#25999](https://github.com/unslothai/unsloth/pull/25999) GRPO keeps offloaded layers on the graphics card while it writes answers, when they fit without the optimizer
- [#26144](https://github.com/unslothai/unsloth/pull/26144) Studio: Inkling 2 reads long prompts faster on 16 GB NVIDIA cards
- [#26143](https://github.com/unslothai/unsloth/pull/26143) Studio on Strix Halo: chats with Inkling 2, Qwen4, Qwen3.5 and Qwen3.8 answer sooner on Linux
- [#25949](https://github.com/unslothai/unsloth/pull/25949) Finetuning: prepare the next batch in the background while the GPU trains
- [#26150](https://github.com/unslothai/unsloth/pull/26150) Studio: Gemma 4 no longer stops in the middle of a chat on 8 to 16 GB NVIDIA cards (Linux and Windows)
- [#26146](https://github.com/unslothai/unsloth/pull/26146) ROCm: Qwen4 keeps more video memory free in short chats on a Radeon RX 9060 XT 16 GB (Linux)
- [#26148](https://github.com/unslothai/unsloth/pull/26148) Studio: a long chat with tools no longer sends its whole prompt to the tokenizer for every count
- [#26012](https://github.com/unslothai/unsloth/pull/26012) Tests: four faults that turn runs red without a fault in Unsloth
- [#25944](https://github.com/unslothai/unsloth/pull/25944) GRPO and DPO with images: process each distinct image once per step
- [#26071](https://github.com/unslothai/unsloth/pull/26071) Studio: a batch of GGUF images on one graphics card shows each picture as soon as it is done
- [#26099](https://github.com/unslothai/unsloth/pull/26099) Studio: Ryzen AI PCs with 32 GB under Linux load Qwen-Image-2.1, Z-Image-Turbo and FLUX.2 klein
- [#26134](https://github.com/unslothai/unsloth/pull/26134) Studio tests: read the model path fixture as UTF-8 and skip the MOSS check without Diffusers
- [#26032](https://github.com/unslothai/unsloth/pull/26032) offload_layers: generate uses CUDA graphs together with the expert cache, about twice as fast
- [#26141](https://github.com/unslothai/unsloth/pull/26141) 8-bit AdamW on Radeon: one launch for all weights gives the same bits as one per weight
- [#26136](https://github.com/unslothai/unsloth/pull/26136) Windows on AMD: Triton no longer starts the unsigned rocm-sdk.exe
- [#26034](https://github.com/unslothai/unsloth/pull/26034) ROCm: Gemma-3-12B and Gemma-4-26B write faster after long prompts on a Radeon AI PRO R9700
- [#25654](https://github.com/unslothai/unsloth/pull/25654) Studio: document search embeds text 2.6 to 50 times faster with AMD's PyTorch on Linux
- [#26046](https://github.com/unslothai/unsloth/pull/26046) Studio: with tools on, a reply that holds a { no longer ends in an error
- [#25839](https://github.com/unslothai/unsloth/pull/25839) Studio: an automatic search does not repeat a long request
- [#26142](https://github.com/unslothai/unsloth/pull/26142) CI: record the loader call that the INT8 image model loading added
- [#25860](https://github.com/unslothai/unsloth/pull/25860) Studio: INT8 image models load a little sooner on RTX 30 cards
- [#25868](https://github.com/unslothai/unsloth/pull/25868) NemoChonk: train on its GGUF files and export the adapter as GGUF
- [#26139](https://github.com/unslothai/unsloth/pull/26139) RX 9060 XT: training is almost twice as fast with half the memory
- [#26048](https://github.com/unslothai/unsloth/pull/26048) Windows: pip install unsloth takes a PyArrow that Smart App Control knows
- [#26043](https://github.com/unslothai/unsloth/pull/26043) Studio: say when dictation runs on Transformers because whisper.cpp is missing
- [#26038](https://github.com/unslothai/unsloth/pull/26038) Studio: several chats at once no longer crash Qwen4 with DFlash on NVIDIA cards
- [#26036](https://github.com/unslothai/unsloth/pull/26036) Faster attention in training on Radeon
- [#25976](https://github.com/unslothai/unsloth/pull/25976) Block compile on several GPUs: no CheckpointError from a recompile between forward and recompute
- [#26042](https://github.com/unslothai/unsloth/pull/26042) Radeon 4-bit generation: q, k and v use the one-launch kernel again
- [#26096](https://github.com/unslothai/unsloth/pull/26096) Studio: MiniMax-H3 plans a clip's GPU memory with its reference videos
- [#26128](https://github.com/unslothai/unsloth/pull/26128) Studio tests: the fake GPUs of the card choice tests report a real total
- [#26119](https://github.com/unslothai/unsloth/pull/26119) Studio: a request with only its own tools needs no approval stream when auto-switch is on
- [#26094](https://github.com/unslothai/unsloth/pull/26094) Studio on RTX Spark: ready-made INT8 image models load 34 to 46% faster with far less RAM
- [#26068](https://github.com/unslothai/unsloth/pull/26068) Studio: long chats with tools spend less than half the time on their notes after a compaction
- [#26118](https://github.com/unslothai/unsloth/pull/26118) Studio tests: skip the LTX-2 and Wan tests that need Diffusers where it is missing
- [#26104](https://github.com/unslothai/unsloth/pull/26104) Backend CI: even out the test jobs, m-r no longer hits its time limit
- [#26089](https://github.com/unslothai/unsloth/pull/26089) Studio: Macs with 16 to 24 GB run GGUF image models they used to refuse after the download
- [#25414](https://github.com/unslothai/unsloth/pull/25414) Studio: a tool call cut off by the context window goes on where it stopped
- [#25917](https://github.com/unslothai/unsloth/pull/25917) Studio: run MiniMax-H3 GGUF video on Macs with 24 to 36 GB of memory
- [#26087](https://github.com/unslothai/unsloth/pull/26087) Studio: a folder above a local image or video model no longer changes how it is loaded
- [#26055](https://github.com/unslothai/unsloth/pull/26055) Studio: the Library and search stay quick with hundreds of files and thousands of chats
- [#26085](https://github.com/unslothai/unsloth/pull/26085) Studio: Wan 2.2 5B video clips need 1.4 to 2.8 GiB less GPU memory
- [#26116](https://github.com/unslothai/unsloth/pull/26116) Studio: shorter comments and tests for the notes of removed results
- [#26114](https://github.com/unslothai/unsloth/pull/26114) Studio tests: scheduled runs do not time out before the model is asked on a busy runner
- [#25536](https://github.com/unslothai/unsloth/pull/25536) Studio: a failed file edit shows the model the nearest lines of the file
- [#25100](https://github.com/unslothai/unsloth/pull/25100) Studio: show what the cut-off part of a long page says about the request
- [#25485](https://github.com/unslothai/unsloth/pull/25485) Studio: a model that opens several pictures knows which file each one is
- [#25123](https://github.com/unslothai/unsloth/pull/25123) Studio: a long run is not ended after 50 rounds of tool calls
- [#25429](https://github.com/unslothai/unsloth/pull/25429) Studio: say when an edit leaves a Python file that cannot run
- [#25339](https://github.com/unslothai/unsloth/pull/25339) Studio: a long run of spaces in a page or RTF no longer blocks the server
- [#26103](https://github.com/unslothai/unsloth/pull/26103) CI: the contract and installer tests can read the new AMX file
- [#26065](https://github.com/unslothai/unsloth/pull/26065) Studio: on a PC with two different NVIDIA cards, the next image or video model no longer lands on the small one
- [#25950](https://github.com/unslothai/unsloth/pull/25950) Studio: later LTX-2.5 clips are 14% faster on a PC with two T4 cards, the text encoder moves to the second card
- [#26101](https://github.com/unslothai/unsloth/pull/26101) Security lints: main is clean again after the AMX check
- [#26102](https://github.com/unslothai/unsloth/pull/26102) Upload tests: no more aborted connections on Windows
- [#26100](https://github.com/unslothai/unsloth/pull/26100) Tests: the moved chat test waits for every late file, and upload failures log lost requests
- [#25412](https://github.com/unslothai/unsloth/pull/25412) Studio: a step's result stays when its own call or thought fills the window
- [#26053](https://github.com/unslothai/unsloth/pull/26053) Studio: LTX video clips with a start frame need about 2 GiB less GPU memory
- [#26047](https://github.com/unslothai/unsloth/pull/26047) Studio: INT8 images and videos on the L4, RTX 4090 and RTX 6000 Ada start without timing the kernels first, also after a PyTorch update
- [#26097](https://github.com/unslothai/unsloth/pull/26097) Studio: a click or reload while the page starts is no longer undone in Firefox and Safari
- [#26041](https://github.com/unslothai/unsloth/pull/26041) Studio on Windows: four large images render one after the other instead of being refused
- [#26098](https://github.com/unslothai/unsloth/pull/26098) Tests: the LTX-2.5 pin tests no longer leave a thread running into the next test
- [#26093](https://github.com/unslothai/unsloth/pull/26093) Tests: the block compile test turns compiling on, and the resume test's trainer has args
- [#25969](https://github.com/unslothai/unsloth/pull/25969) Studio: MOSS-Image pictures are 1.8 to 2 times faster on a Tesla T4
- [#26092](https://github.com/unslothai/unsloth/pull/26092) Studio tests: Qwen-Image takes native LoRAs now, Qwen-Image-Layered still does not
- [#26090](https://github.com/unslothai/unsloth/pull/26090) Studio tests: a healthy models folder is not given up on a busy runner
- [#25698](https://github.com/unslothai/unsloth/pull/25698) Studio: a continued reply keeps the space or line break it goes on with (transformers, MLX)
- [#26088](https://github.com/unslothai/unsloth/pull/26088) Windows: torch no longer dies on virtual machines that announce AMX without tiles
- [#26019](https://github.com/unslothai/unsloth/pull/26019) Studio: on PCs with little RAM, LTX-2.5 clips with the same prompt and a new seed are done 30 s sooner
- [#25421](https://github.com/unslothai/unsloth/pull/25421) Studio: a page just over its room is no longer cut far below it
- [#25380](https://github.com/unslothai/unsloth/pull/25380) Studio: cut a long web page between lines, not in the middle of one
- [#26009](https://github.com/unslothai/unsloth/pull/26009) Studio: Wan and T5 text encoders no longer keep their 2 GiB word table page-locked
- [#26007](https://github.com/unslothai/unsloth/pull/26007) Studio: 1024 px pictures no longer run out of memory in the last step on 8 GB Radeon cards
- [#26045](https://github.com/unslothai/unsloth/pull/26045) Desktop: the holiday decorations rest while other windows cover the app
- [#26037](https://github.com/unslothai/unsloth/pull/26037) Studio: a network change while the page opens no longer ends in an error or a blank page
- [#26082](https://github.com/unslothai/unsloth/pull/26082) Tests: LTX GGUF videos take LoRAs, and a release step that is repeated may fail once
- [#25962](https://github.com/unslothai/unsloth/pull/25962) Studio: glass looks stop blurring the sidebar again on every frame on scaled screens
- [#26069](https://github.com/unslothai/unsloth/pull/26069) Studio tests: auto-load on an unmeasured platform names what the hardware check finds
- [#26052](https://github.com/unslothai/unsloth/pull/26052) Studio: an imported chat with two replies in a row works with every model
- [#25413](https://github.com/unslothai/unsloth/pull/25413) Studio: a thought or answer cut off by the context window goes on
- [#26073](https://github.com/unslothai/unsloth/pull/26073) Studio tests: hub replay writers no longer expect a record that pruning may remove
- [#26022](https://github.com/unslothai/unsloth/pull/26022) Studio: LTX-2.5 GGUF clips need 0.9 GB less card memory on T4 and RTX 20 cards, later clips are 4% faster with little RAM
- [#25988](https://github.com/unslothai/unsloth/pull/25988) Studio: LoRAs work on Qwen-Image, Qwen-Image-Edit and Krea 2 GGUFs without a graphics card
- [#25985](https://github.com/unslothai/unsloth/pull/25985) Studio: with a LoRA, image models on Radeon cards stay on their fast INT8 files
- [#25909](https://github.com/unslothai/unsloth/pull/25909) Studio: an embedding server that stops responding no longer keeps the GPU busy
- [#26057](https://github.com/unslothai/unsloth/pull/26057) Security audit: re-pin reviewed unsloth-zoo 2026.12.13 sites in the package scan baseline
- [#26023](https://github.com/unslothai/unsloth/pull/26023) Faster start on RTX 50 cards: the second and third run after an install no longer wait for the NVIDIA driver
- [#25916](https://github.com/unslothai/unsloth/pull/25916) Studio: a new LoRA strength on MiniMax-H3 video no longer loads the model again
- [#26020](https://github.com/unslothai/unsloth/pull/26020) Studio: the first three starts after an install are 9 to 15 s faster on RTX 50 cards with new NVIDIA drivers
- [#25484](https://github.com/unslothai/unsloth/pull/25484) Studio: unattended runs no longer stop at a wrong tool name or at a background command
- [#25708](https://github.com/unslothai/unsloth/pull/25708) Studio: read the whole file in Chat with files when it fits the context
- [#26050](https://github.com/unslothai/unsloth/pull/26050) Studio: text after a tool reminder begins a new paragraph
- [#25986](https://github.com/unslothai/unsloth/pull/25986) Studio: an open chat page no longer loads PyTorch into the backend
- [#25952](https://github.com/unslothai/unsloth/pull/25952) Studio: one person's long image queue no longer holds up everybody else
- [#25583](https://github.com/unslothai/unsloth/pull/25583) Studio: a long skill is read in whole lines and with all the room there is
- [#25975](https://github.com/unslothai/unsloth/pull/25975) Packed SFT rows are checked on every model class, so Gemma 3 no longer trains on examples that read each other
- [#26039](https://github.com/unslothai/unsloth/pull/26039) Studio: Gemma-4-26B on a 12 GB card groups its prompts only with its own memory reserve and one chat slot
- [#25481](https://github.com/unslothai/unsloth/pull/25481) Studio: after a compaction every carried line says that the user wrote it
- [#25967](https://github.com/unslothai/unsloth/pull/25967) 4-bit generation with LoRA on Radeon: one GPU launch per layer
- [#26001](https://github.com/unslothai/unsloth/pull/26001) Radeon: 4-bit models generate on rocBLAS
- [#26013](https://github.com/unslothai/unsloth/pull/26013) Windows: PyArrow that Smart App Control does not know yet no longer stops training
- [#25175](https://github.com/unslothai/unsloth/pull/25175) Studio: long runs keep the facts that differ, not the lines every page repeats
- [#25398](https://github.com/unslothai/unsloth/pull/25398) Studio: after a compaction, a remembered fact comes with its later correction
- [#26021](https://github.com/unslothai/unsloth/pull/26021) Studio: Qwen4's lookup table in system RAM no longer takes GPU memory on Strix Halo
- [#26002](https://github.com/unslothai/unsloth/pull/26002) Studio: install whisper.cpp whenever a release fits the installed llama.cpp
- [#26014](https://github.com/unslothai/unsloth/pull/26014) Studio tests: check that the SDXL marker read starts before the load, not how many lines before
- [#26003](https://github.com/unslothai/unsloth/pull/26003) Studio: Qwen4 over Vulkan no longer hangs after a few long prompts on NVIDIA cards
- [#25991](https://github.com/unslothai/unsloth/pull/25991) MoE training: a layer that torch.compile cannot build no longer changes the first loss
- [#25937](https://github.com/unslothai/unsloth/pull/25937) Studio: ControlNet works on GGUF, INT8 and FP8 image models (Qwen-Image, FLUX.1)
- [#25995](https://github.com/unslothai/unsloth/pull/25995) Studio: a reply whose answer stands under its last announcement is finished
- [#26017](https://github.com/unslothai/unsloth/pull/26017) Studio: tools reach a model whose chat template lists them under a name of its own
- [#25997](https://github.com/unslothai/unsloth/pull/25997) NVFP4 GGUF files of dense models, such as Muse Glimmer 30B, load and train packed
- [#25919](https://github.com/unslothai/unsloth/pull/25919) Studio: Qwen-Image-Edit takes three pictures on 8 and 16 GB cards
- [#25979](https://github.com/unslothai/unsloth/pull/25979) Studio: right colours for GGUF pictures that are decoded in tiles (with the next sd.cpp build)
- [#25926](https://github.com/unslothai/unsloth/pull/25926) Data loader workers: gradient checkpointing no longer compiles every kind of layer a second time
- [#25956](https://github.com/unslothai/unsloth/pull/25956) Preference training and GRPO show the model each row's tools
- [#26008](https://github.com/unslothai/unsloth/pull/26008) Tests: the Smart App Control gate test names the encoding of the scripts it reads
- [#26000](https://github.com/unslothai/unsloth/pull/26000) CI: record the loader call that NVFP4 and MXFP4 exports added
- [#25954](https://github.com/unslothai/unsloth/pull/25954) offload_layers = "auto": LoRA on MoE experts makes its own room on small GPUs
- [#25990](https://github.com/unslothai/unsloth/pull/25990) Studio: M5 Max Macs use 12 CPU threads when a MoE model does not fit the GPU memory
- [#25966](https://github.com/unslothai/unsloth/pull/25966) Studio: Gemma-4-26B reads long prompts about 14% faster on Linux with a 12 GB NVIDIA card in use
- [#25965](https://github.com/unslothai/unsloth/pull/25965) Studio: Gemma 4 writes faster on 10 GB NVIDIA cards when the PC has 21.5 to 24 GB of RAM free (Linux)
- [#25885](https://github.com/unslothai/unsloth/pull/25885) Studio: Z-Image LoRA training reads captions longer than 512 tokens to the end
- [#25963](https://github.com/unslothai/unsloth/pull/25963) Qwen4-35B and Qwen3.8-Flash-Next LoRA on RTX cards: all linear attention layers compile
- [#25431](https://github.com/unslothai/unsloth/pull/25431) Studio: a temporary chat remembers what the user said after its window is full
- [#25099](https://github.com/unslothai/unsloth/pull/25099) Studio: make room for new tool results in chats that cannot be compacted
- [#25993](https://github.com/unslothai/unsloth/pull/25993) ROCm: Qwen3.8-27B writes about 11% faster with MTP on a Radeon AI PRO R9700
- [#25051](https://github.com/unslothai/unsloth/pull/25051) Studio: keep what dropped tool results said through every compaction
- [#25994](https://github.com/unslothai/unsloth/pull/25994) Studio: a tool option that a model sends empty or as 0 uses its default
- [#25922](https://github.com/unslothai/unsloth/pull/25922) Studio: a finished answer that opens with an announcement is not asked for again
- [#25998](https://github.com/unslothai/unsloth/pull/25998) Qwen4 without vLLM writes answers faster: GRPO and generate() use recorded decode steps again
- [#25946](https://github.com/unslothai/unsloth/pull/25946) Studio: Gemma 4 keeps more video memory free on 16 GB NVIDIA cards
- [#25996](https://github.com/unslothai/unsloth/pull/25996) Studio GRPO: answers like √2 or π/2 are graded by their value
- [#25955](https://github.com/unslothai/unsloth/pull/25955) Studio: workers keep Triton off once Windows refused it
- [#25987](https://github.com/unslothai/unsloth/pull/25987) Studio: a web page that was shown whole is not read again for other search words
- [#25977](https://github.com/unslothai/unsloth/pull/25977) A refused merged save leaves the adapter in place and creates no Hub repository
- [#25920](https://github.com/unslothai/unsloth/pull/25920) Studio: MiniMax-H3 video is about 13% faster on a Radeon AI PRO R9700
- [#25982](https://github.com/unslothai/unsloth/pull/25982) NVFP4 and MXFP4 exports round and pack much faster on the CPU
- [#25915](https://github.com/unslothai/unsloth/pull/25915) Studio: MiniMax-H3 video runs with the INT8 model on 8 GB NVIDIA cards
- [#25984](https://github.com/unslothai/unsloth/pull/25984) FP8 exports work on a Windows PC without a card

#### 🐛 New Issues
- [#25766](https://github.com/unslothai/unsloth/issues/25766) [Bug] Agent re-answers after final reply when a trailing tool call fires at turn end (v0.1.941) 💬5
- [#25759](https://github.com/unslothai/unsloth/issues/25759) [Bug] Studio llama.cpp update restarts the whole 314 MiB bundle download from zero after any interruption (no HTTP Range resume) 💬2
- [#25927](https://github.com/unslothai/unsloth/issues/25927) [Bug] Reopening a saved Side Chat throws `e.createdAt?.getTime is not a function` in Studio Desktop 0.1.942-beta `feature request` `bug` 💬1
- [#26095](https://github.com/unslothai/unsloth/issues/26095) [Bug] Model Hub → On Device crashes when a cached model has null tags 💬1
- [#26051](https://github.com/unslothai/unsloth/issues/26051) [Feature] Add "Give Answer Now" button to force final answer during extended thinking `feature request`
- [#25930](https://github.com/unslothai/unsloth/issues/25930) [Feature] FermionResearch/Neutrino-2 Unsloth Quantizations Availability `feature request`
- [#26162](https://github.com/unslothai/unsloth/issues/26162) The screenshot can't reach the mouse arrow. `feature request`
- [#26161](https://github.com/unslothai/unsloth/issues/26161) fix(uninstall): closing note says provider API keys are not in studio.db, but they are
- [#26160](https://github.com/unslothai/unsloth/issues/26160) fix(uninstall): macOS run says Desktop's WebView data was removed when the script kept it
- [#26159](https://github.com/unslothai/unsloth/issues/26159) fix(docs): uninstall guide does not say the script and step 2 delete chats, checkpoints and exports
- [#26157](https://github.com/unslothai/unsloth/issues/26157) [Bug] Docs: Homebrew and WinGet commands listed under Unsloth Studio install the Desktop app
- [#26156](https://github.com/unslothai/unsloth/issues/26156) [Bug] Docs: fine-tuning guides still say MLX, AMD and Intel training is "coming this month"
- [#26155](https://github.com/unslothai/unsloth/issues/26155) [Bug] Docs: macOS pages promise Intel Macs training and a Desktop app they cannot use
- [#25881](https://github.com/unslothai/unsloth/issues/25881) Tests error at setup on Apple Silicon: conftest's bitsandbytes reset calls the stub
- [#26035](https://github.com/unslothai/unsloth/issues/26035) [Bug] Wrong warning message about PyTorch version `feature request` `bug`
- [#26133](https://github.com/unslothai/unsloth/issues/26133) [Feature] Custom Launch Commands and Reasoning Effort Controls for External Model Providers `feature request`
- [#25992](https://github.com/unslothai/unsloth/issues/25992) [Feature] add audio.cpp for cuda on arm64 Ubuntu (DGX Spark) `feature request`
- [#25973](https://github.com/unslothai/unsloth/issues/25973) [Bug] Minor UI Bug Regarding The Model Selection Panel `feature request` `bug`
- [#25806](https://github.com/unslothai/unsloth/issues/25806) [Feature] Let an external provider chat hand tasks to the local model
- [#25808](https://github.com/unslothai/unsloth/issues/25808) [Feature] Hy4.1-flash (220B-A12B) `feature request`
- [#25788](https://github.com/unslothai/unsloth/issues/25788) [Bug] Studio Monitor shows generation from all models under the primary model’s name

#### 🔒 Closed Issues
- [#20702](https://github.com/unslothai/unsloth/issues/20702) [Bug] Desktop app on Windows 11 ARM64 (RTX Spark N1X): GPU not detected because Smart App Control blocks NumPy's _umath_linalg .pyd
- [#25581](https://github.com/unslothai/unsloth/issues/25581) [Blocked] Defender calls the 0.1.941 Windows installers a trojan, so Smart App Control refuses them (0.1.940 is clean)
- [#22805](https://github.com/unslothai/unsloth/issues/22805) [Bug] Windows Smart App Control blocks unsigned libtorchaudio.pyd
- [#25268](https://github.com/unslothai/unsloth/issues/25268) Should the exported Ollama Modelfile follow a stock template picked with get_chat_template? (Mistral + chatml)
- [#25444](https://github.com/unslothai/unsloth/issues/25444) [Bug] Studio on Windows: backend leaks about 11 OpenMP threads (libiomp5md.dll) per tool call, memory keeps growing
- [#25364](https://github.com/unslothai/unsloth/issues/25364) [Bug] The Enter key does not work when sending messages on macOS.
- [#25461](https://github.com/unslothai/unsloth/issues/25461) [Bug] Changing project folder fails with UnicodeDecodeError: 'utf-8' codec can't decode byte 0x80 due to .DS_Store files in ~/.unsloth/studio
- [#25927](https://github.com/unslothai/unsloth/issues/25927) [Bug] Reopening a saved Side Chat throws `e.createdAt?.getTime is not a function` in Studio Desktop 0.1.942-beta
- [#25498](https://github.com/unslothai/unsloth/issues/25498) [Bug] Can´t install the new unsloth desktop update
- [#25575](https://github.com/unslothai/unsloth/issues/25575) [Bug] Desktop floods Studio with 401s when signed out
- [#25006](https://github.com/unslothai/unsloth/issues/25006) [Bug] Unsloth Desktop. Power outage during Python tool execution corrupts chats and hangs Desktop
- [#24975](https://github.com/unslothai/unsloth/issues/24975) [Studio][Windows] Backend hangs at startup when a mapped network drive is unreachable (psutil.disk_partitions(all=True))

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,270 · **Open issues:** 461 · **Last push:** <1h ago

On December 25, 2026, AIBrix saw no new releases but made notable progress with several merged pull requests. Key enhancements included the addition of the "Phase 0" dashboard for observability focused on replica imbalance, service level objective attainment, outcome shares, and gateway resources (PR #3996), alongside updates to the documentation for missing gateway environment variables (PR #3986) and a distributed cache warmup example (PR #4005). Several bugs were addressed, including a fix for a paused StormService scale-out issue (PR #3998) and improvements related to the ModelAdapter's retry mechanism (PR #4001). Among new issues, the community focused on expressing gratitude with "AIBrix Wrapped 2026" (issue #4000), and the ongoing need for better workload overviews and dashboard integration (issue #4003) highlighted the communal engagement in the platform's development.

#### ✅ Merged PRs
- [#3996](https://github.com/vllm-project/aibrix/pull/3996) [Feat][Observability] Add Phase 0 dashboard follow-ups for replica imbalance, SLO attainment, outcome shares, and gateway resources
- [#3986](https://github.com/vllm-project/aibrix/pull/3986) [Docs] Document 7 missing gateway environment variables in ENV_VARS.md
- [#4005](https://github.com/vllm-project/aibrix/pull/4005) [Docs][ModelWarmup] Add opt-in JuiceFS distributed cache warmup example
- [#3998](https://github.com/vllm-project/aibrix/pull/3998) [Bug] Split a paused StormService scale-out by the RoleSets each revision has

#### 🐛 New Issues
- [#4000](https://github.com/vllm-project/aibrix/issues/4000) [Community] AIBrix Wrapped 2026 🧱 Thank you to all our contributors! `good first issue` `help wanted` `triage/accepted` `kind/misc` 💬4
- [#4003](https://github.com/vllm-project/aibrix/issues/4003) [Tracking] Add a workload overview and make AIBrix Grafana dashboards easier to import `kind/feature` `area/orchestration` 💬3
- [#4004](https://github.com/vllm-project/aibrix/issues/4004) [Docs][ModelWarmup] Add opt-in JuiceFS distributed cache warmup example and integration guide `triage/accepted` `kind/feature` `area/orchestration` 💬2
- [#4012](https://github.com/vllm-project/aibrix/issues/4012) [Bug] historicalNode replacement affinity blocks InPlaceIfPossible image updates for the whole role `kind/bug` `area/orchestration` 💬1
- [#4002](https://github.com/vllm-project/aibrix/issues/4002) [Bug] prefix-cache-preble: a node split and the background pod sync can crash the gateway with a concurrent map write `kind/bug` `area/gateway` 💬1
- [#4001](https://github.com/vllm-project/aibrix/issues/4001) [Bug] ModelAdapter retry backoff never applies when the pod name is 48 characters or longer `kind/bug` `area/orchestration` 💬1
- [#4013](https://github.com/vllm-project/aibrix/issues/4013) [Bug] Renaming a workload's model label leaves the old HTTPRoute in place

#### 🔒 Closed Issues
- [#3585](https://github.com/vllm-project/aibrix/issues/3585) [Bug] PodAutoscaler reconcile can be starved by unreachable pods, so scaling is skipped
- [#3919](https://github.com/vllm-project/aibrix/issues/3919) [Bug] Scaling out a paused StormService mid-rollout creates more RoleSets than spec.replicas
- [#4004](https://github.com/vllm-project/aibrix/issues/4004) [Docs][ModelWarmup] Add opt-in JuiceFS distributed cache warmup example and integration guide

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,907 · **Open issues:** 942 · **Last push:** <1h ago

On December 25, 2026, there were no new releases for Semantic Router, but several key pull requests were merged, enhancing the platform's functionality and addressing critical bugs. Notable improvements include the feature to keep requested, selected, and gateway-reported models distinct in the Replay process, alongside fixes for issues like session hydration and handling fallback requests. Documentation updates highlighted the scaling and training capabilities of MOBIUS-1, and a bug was resolved to ensure that a positive timeout is never sent to Envoy. Among new issues, the significant bug regarding context compression that rewrites old tool outputs during extended sessions could impact prompt cache effectiveness, indicating a need for prompt attention from developers.

#### ✅ Merged PRs
- [#9952](https://github.com/vllm-project/semantic-router/pull/9952) [Bug] Keep RSI campaigns out of their own source snapshots
- [#9907](https://github.com/vllm-project/semantic-router/pull/9907) [Feature] Keep requested, selected and gateway-reported models apart in Replay
- [#9902](https://github.com/vllm-project/semantic-router/pull/9902) [Bug] Bound session hydration and preserve decisions made during shared loads
- [#9705](https://github.com/vllm-project/semantic-router/pull/9705) [Feature] Surface outcome and per-model error reason breakdowns in Metrics
- [#9548](https://github.com/vllm-project/semantic-router/pull/9548) [Bug] Fall back to Milvus when the hybrid index yields no candidate
- [#8247](https://github.com/vllm-project/semantic-router/pull/8247) [Bug] Eject the first outlier host on a small cluster
- [#10027](https://github.com/vllm-project/semantic-router/pull/10027) [Docs] Highlight MOBIUS-1 scaling, extensions and training in the launch post
- [#9898](https://github.com/vllm-project/semantic-router/pull/9898) [Docs] Feature MOBIUS 1.0 and streamline Latest News in the README
- [#9628](https://github.com/vllm-project/semantic-router/pull/9628) [Bug] Write the response guard note once per choice and move its citations
- [#9550](https://github.com/vllm-project/semantic-router/pull/9550) [Bug] Never send a positive timeout to Envoy as its disabled value
- [#7395](https://github.com/vllm-project/semantic-router/pull/7395) [Bug] Run the checkout's commit images from a source install
- [#9835](https://github.com/vllm-project/semantic-router/pull/9835) [Bug] Fix RSI canary total shadowing, decision diff, and RunOnce timeout
- [#8902](https://github.com/vllm-project/semantic-router/pull/8902) [Bug] Persist vector-store file attachments, reconcile crash state, and reject duplicate attaches
- [#9635](https://github.com/vllm-project/semantic-router/pull/9635) [Bug] Count in-flight requests on the model handling fallback
- [#9417](https://github.com/vllm-project/semantic-router/pull/9417) [Bug] Validate per-model memory budgets in the model runtime
- [#8837](https://github.com/vllm-project/semantic-router/pull/8837) [Bug] Retain a stored Response's request settings and defaults on retrieval
- [#9767](https://github.com/vllm-project/semantic-router/pull/9767) [Test] Cover random selector eligibility and minimum pool rejection
- [#9692](https://github.com/vllm-project/semantic-router/pull/9692) [Bug] Take every FP8 product unscaled on compute capability 12.1
- [#9577](https://github.com/vllm-project/semantic-router/pull/9577) [Bug] Return transient OpenShift platform detection errors during Reconcile

#### 🐛 New Issues
- [#9901](https://github.com/vllm-project/semantic-router/issues/9901) [Bug] Context compression rewrites old tool outputs on every call once a session outgrows the window, which breaks the prompt cache `bug` `accepted` `needs-info` `wg/agentic-context` 💬5
- [#9890](https://github.com/vllm-project/semantic-router/issues/9890) [Feature] Recipes: verify the decision models on NVIDIA GeForce RTX 4090 `enhancement` `community` `accepted` `in-progress` 💬4
- [#9888](https://github.com/vllm-project/semantic-router/issues/9888) [Feature] Recipes: verify the decision models on NVIDIA DGX Spark (GB10) `enhancement` `community` `accepted` `in-progress` 💬3
- [#9886](https://github.com/vllm-project/semantic-router/issues/9886) [Feature] Recipes: verify the decision models on NVIDIA GB300 `enhancement` `community` `accepted` `in-progress` 💬3
- [#9885](https://github.com/vllm-project/semantic-router/issues/9885) [Feature] Recipes: verify the decision models on NVIDIA GB200 `enhancement` `community` `accepted` `in-progress` 💬3
- [#9889](https://github.com/vllm-project/semantic-router/issues/9889) [Feature] Recipes: verify the decision models on NVIDIA L40S `enhancement` `community` `accepted` `in-progress` 💬3
- [#9887](https://github.com/vllm-project/semantic-router/issues/9887) [Feature] Recipes: verify the decision models on NVIDIA RTX PRO 6000 `enhancement` `community` `accepted` `in-progress` 💬3
- [#9884](https://github.com/vllm-project/semantic-router/issues/9884) [Feature] Recipes: verify the decision models on NVIDIA B300 `enhancement` `community` `accepted` `in-progress` 💬3
- [#9883](https://github.com/vllm-project/semantic-router/issues/9883) [Feature] Recipes: verify the decision models on NVIDIA B200 `enhancement` `community` `accepted` `in-progress` 💬3
- [#9881](https://github.com/vllm-project/semantic-router/issues/9881) [Feature] Recipes: verify the decision models on NVIDIA H100 `enhancement` `community` `accepted` `in-progress` 💬3
- [#9882](https://github.com/vllm-project/semantic-router/issues/9882) [Feature] Recipes: verify the decision models on NVIDIA H200 `enhancement` `community` `accepted` `in-progress` 💬3
- [#9977](https://github.com/vllm-project/semantic-router/issues/9977) [Bug] vllm-sr: a host:port endpoint with a trailing slash renders a broken Envoy path rewrite `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#9987](https://github.com/vllm-project/semantic-router/issues/9987) [Feature] Show the providers behind Private Assistant's private routes during setup `enhancement` `accepted` `ready-for-dev` `wg/developer-experience-ecosystem` 💬2
- [#9851](https://github.com/vllm-project/semantic-router/issues/9851) [Feature] Keep requested, selected and gateway-reported models distinct in Replay `enhancement` `accepted` `wg/data-plane-networking` 💬2
- [#9899](https://github.com/vllm-project/semantic-router/issues/9899) [Bug] vllm-sr rsi init's receipt sends start to a workdir that snapshots the project into itself `bug` `accepted` `wg/mom-routing` 💬2
- [#9986](https://github.com/vllm-project/semantic-router/issues/9986) [Feature] Show which routes change when a recipe switches decision models `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#9990](https://github.com/vllm-project/semantic-router/issues/9990) [Feature] Check multi-turn routing with the shipped Software Engineering recipe `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#9992](https://github.com/vllm-project/semantic-router/issues/9992) [Bug] Keep Router recipe links consistent with the decision model picker `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬2
- [#9874](https://github.com/vllm-project/semantic-router/issues/9874) [Bug] Router estimates cache reads at zero cost when cached_input_per_1m is omitted `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#9871](https://github.com/vllm-project/semantic-router/issues/9871) [Bug] A turn's usage is lost when another Router replica records the next turn first `bug` `accepted` `in-progress` `wg/agentic-context` 💬2
- [#9875](https://github.com/vllm-project/semantic-router/issues/9875) [Bug] The output of a stream that is cut short is never charged to its token budget `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#9993](https://github.com/vllm-project/semantic-router/issues/9993) [Bug] MOBIUS-1 fails to load in the CUDA image: the parameter check counts the skipped vision tower `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#10026](https://github.com/vllm-project/semantic-router/issues/10026) [Bug] CUDA startup fails when Docker supports `--gpus all` but has no named `nvidia` runtime `needs-acceptance` `wg/developer-experience-ecosystem`
- [#10024](https://github.com/vllm-project/semantic-router/issues/10024) [Bug] Stopping the RSI live loop reports "signal: terminated" as the loop's last error `needs-acceptance` `wg/mom-routing`
- [#9975](https://github.com/vllm-project/semantic-router/issues/9975) [Feature] Keep a prompt in the provider cache while an agent runs its tools `enhancement` `accepted` `wg/data-plane-networking`
- [#10007](https://github.com/vllm-project/semantic-router/issues/10007) [Bug] Router breaks a streamed web_search_call when it rebuilds the answer: not stored, cached repeat is 502 `needs-acceptance` `wg/data-plane-networking`
- [#9945](https://github.com/vllm-project/semantic-router/issues/9945) [Feature] Conversation facts that tell a new picture from an old one, and a retry from a loop `enhancement` `accepted` `wg/agentic-context`
- [#10005](https://github.com/vllm-project/semantic-router/issues/10005) [Bug] Anthropic's SDK tool runner fails on its first request: the Router refuses message threads `needs-acceptance` `wg/data-plane-networking`

#### 🔒 Closed Issues
- [#8246](https://github.com/vllm-project/semantic-router/issues/8246) [Bug] Outlier detection never ejects when the first ejection exceeds max_ejection_percent
- [#7370](https://github.com/vllm-project/semantic-router/issues/7370) [Bug] A CLI installed from source runs the moving `latest` images, and they reject its config
- [#7275](https://github.com/vllm-project/semantic-router/issues/7275) [Bug] CUDA image: FP8 products fail on GB10 (sm_121): row-wise scaled _scaled_mm needs PyTorch 2.11 cu130
- [#5381](https://github.com/vllm-project/semantic-router/issues/5381) [Bug] Session hydration can exceed the memory cap and overwrite newer state
- [#9416](https://github.com/vllm-project/semantic-router/issues/9416) [Bug] The response guard note repeats in every text block and misplaces the answer's citations
- [#8777](https://github.com/vllm-project/semantic-router/issues/8777) [Bug] Retrieving a stored Response drops request settings and defaults
- [#9851](https://github.com/vllm-project/semantic-router/issues/9851) [Feature] Keep requested, selected and gateway-reported models distinct in Replay
- [#9899](https://github.com/vllm-project/semantic-router/issues/9899) [Bug] vllm-sr rsi init's receipt sends start to a workdir that snapshots the project into itself
- [#9541](https://github.com/vllm-project/semantic-router/issues/9541) [Bug] A hybrid cache lookup returns a miss without querying Milvus when the in-memory index yields no candidate
- [#9403](https://github.com/vllm-project/semantic-router/issues/9403) [Bug] Reject invalid per-model memory budgets in vllm-srun
- [#9538](https://github.com/vllm-project/semantic-router/issues/9538) [Bug] Operator applies non-OpenShift settings when platform detection fails transiently
- [#9150](https://github.com/vllm-project/semantic-router/issues/9150) [Bug] Align recipe-lab signal analysis and session replay with Go Router records
- [#9704](https://github.com/vllm-project/semantic-router/issues/9704) [Feature] Surface outcome and per-model error reason breakdowns in Metrics
- [#9543](https://github.com/vllm-project/semantic-router/issues/9543) [Bug] A sub-millisecond reliability timeout reaches Envoy as a disabled timeout
- [#9629](https://github.com/vllm-project/semantic-router/issues/9629) [Bug] multi_factor doesn't count requests served by a fallback model
- [#9689](https://github.com/vllm-project/semantic-router/issues/9689) [Feature] Recognize Copilot CLI's own turns and compactions from a recorded session
- [#9975](https://github.com/vllm-project/semantic-router/issues/9975) [Feature] Keep a prompt in the provider cache while an agent runs its tools
- [#9945](https://github.com/vllm-project/semantic-router/issues/9945) [Feature] Conversation facts that tell a new picture from an old one, and a retry from a loop

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*