# 📡 AI Ecosystem Digest — 2026-12-29

> Generated 2026-12-29 04:34 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 160,840 | 23 | 0 | 1 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 140,483 | 20 | 1 | 1 | 2 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,372 | 0 | 0 | 0 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,614 | 5 | 0 | 0 | 2 |
| [OpenCode](https://github.com/anomalyco/opencode) | 237,325 | 30 | 17 | 22 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,659 | 20 | 14 | 1 | 4 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 397,004 | 192 | 268 | 174 | 4 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 277,031 | 15 | 18 | 1 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,788 | 47 | 22 | 19 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,284 | 31 | 70 | 41 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 141,118 | 11 | 22 | 51 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 191,772 | 5 | 2 | 4 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 66,322 | 18 | 13 | 84 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 85,639 | 22 | 17 | 207 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,281 | 13 | 4 | 16 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 7,002 | 22 | 16 | 1 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** has released two new versions: [rust-v0.181.0-alpha.34](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34) and [rust-v0.181.0-alpha.33](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.33).
- **Qwen Code** introduced multiple releases, including [sdk-typescript-v0.1.64](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.64) and [bun-aot-preview-v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/bun-aot-preview-v0.32.0).
- **vlLM** merged crucial bug fixes ([#77660](https://github.com/vllm-project/vllm/pull/77660), [#78472](https://github.com/vllm-project/vllm/pull/78472), [#78596](https://github.com/vllm-project/vllm/pull/78596)) addressing issues related to file naming and memory management.
- An issue in **vLLM** regarding `--enable-lora` crashes at startup garnered significant attention, with [8 comments](https://github.com/vllm-project/vllm/issues/78469).
- In **OpenClaw**, two new issues about chat message handling and memory management have emerged, each drawing [5 comments](https://github.com/openclaw/openclaw/issues/234659) and [5 comments](https://github.com/openclaw/openclaw/issues/234705), respectively.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 160,840 · **Open issues:** 12,783 · **Last push:** 3h ago

On December 29, 2026, there were no new releases for Claude Code. A significant merged pull request was #116004, which introduced checks for flag values in gh.sh, enhancing the stability and reliability of the script. Among the newly reported issues, the bug #121213 highlighted a TLS handshake failure preventing access to the desktop app and claude.ai from Kyiv, raising concerns about connectivity and security. Other notable bugs include #121208, which reported that Claude Code 2.1.358 fails to respect the custom API gateway settings, and #121218, where the desktop version on macOS continues to retain keyboard focus after switching Spaces, impacting user experience. Overall, today's activity largely revolved around bug reporting and addressing usability issues.

#### ✅ Merged PRs
- [#116004](https://github.com/anthropics/claude-code/pull/116004) Check flag values in gh.sh

#### 🐛 New Issues
- [#121213](https://github.com/anthropics/claude-code/issues/121213) [BUG] Desktop app and claude.ai unreachable from Kyiv: TLS handshake_failure at Cloudflare KBP, no certificate sent `bug` `platform:linux` `area:networking` 💬3
- [#121218](https://github.com/anthropics/claude-code/issues/121218) [BUG] Desktop (macOS): Claude keeps keyboard focus after switching to another Space `invalid` `platform:macos` 💬2
- [#121208](https://github.com/anthropics/claude-code/issues/121208) [BUG] Claude Code 2.1.358 phones home to api.anthropic.com even when ANTHROPIC_BASE_URL points to your own gateway — event_logging + GrowthBook go direct; per-request device_id/cwd/git metadata cannot be disabled `bug` `has repro` `platform:windows` `area:core` 💬1
- [#121229](https://github.com/anthropics/claude-code/issues/121229) [FEATURE] Name the previous session in SessionStart input after /clear and /background `enhancement` `platform:linux` `area:hooks` 💬1
- [#121216](https://github.com/anthropics/claude-code/issues/121216) Feature request: sharing for the new Projects (beta). `enhancement` 💬1
- [#121234](https://github.com/anthropics/claude-code/issues/121234) [GitHub integration] `bug` `needs-info` `github-integration`
- [#121185](https://github.com/anthropics/claude-code/issues/121185) Regression since 21 Dec 2026: Claude in Chrome / Cowork refuses to read a family member's account even with the owner's signed consent (unannounced) `bug` `platform:windows` `area:model` `model`
- [#121233](https://github.com/anthropics/claude-code/issues/121233) [BUG] "Changed on disk" notice doesn't recognize changes made by Claude's own Bash commands `duplicate` `platform:linux` `area:tools` `area:bash`
- [#121232](https://github.com/anthropics/claude-code/issues/121232) [FEATURE] CLI: bring /btw up to par with the desktop side chat (file edits, subagents, follow-up turns) `enhancement` `platform:macos` `area:tui`
- [#121231](https://github.com/anthropics/claude-code/issues/121231) Projects: please allow opening two threads side by side in one window (split vi… `enhancement`
- [#121230](https://github.com/anthropics/claude-code/issues/121230) [DOCS] Document rewakeSummary and rewakeMessage for asyncRewake hooks `documentation` `enhancement` `platform:linux` `area:hooks`
- [#121228](https://github.com/anthropics/claude-code/issues/121228) [BUG] An asyncRewake hook killed at its timeout leaves no trace `bug` `has repro` `platform:linux` `area:hooks`
- [#121227](https://github.com/anthropics/claude-code/issues/121227) [MODEL] Unattended routines built by Claude failed silently for weeks; Claude (Opus 5.6) did not notice until the user complained `bug` `platform:windows` `area:model` `area:desktop`
- [#121226](https://github.com/anthropics/claude-code/issues/121226) [GitHub integration] `bug` `needs-info` `github-integration`
- [#121225](https://github.com/anthropics/claude-code/issues/121225) out of RAM. `bug` `perf:memory` `needs-info`
- [#121224](https://github.com/anthropics/claude-code/issues/121224) Add a keyboard shortcut to switch between Claude and Claude Code `enhancement` `platform:macos` `area:desktop`
- [#121223](https://github.com/anthropics/claude-code/issues/121223) [BUG] Desktop: a custom sidebar section still counts deleted and archived sessions, so an empty-looking section reports "27 sessions" `bug` `platform:macos` `area:desktop`
- [#121222](https://github.com/anthropics/claude-code/issues/121222) /plugin command fails with "Invalid schema: plugins.301.source: Invalid input"] `bug` `platform:macos` `area:plugins`
- [#121221](https://github.com/anthropics/claude-code/issues/121221) Subject: No way to change an account's email or move history between my own accounts `enhancement` `area:auth`
- [#121220](https://github.com/anthropics/claude-code/issues/121220) I was approved for LSVP. As for my knowledge grant has been applied. I am using… `bug` `area:model`
- [#121219](https://github.com/anthropics/claude-code/issues/121219) In Projects threads, Claude posts the decision card before the reply that expla… `bug` `area:ui`
- [#121217](https://github.com/anthropics/claude-code/issues/121217) 送出意見回饋後，按「前往 GitHub 繼續」，GitHub 頁面無法正常開啟。 `bug`
- [#121215](https://github.com/anthropics/claude-code/issues/121215) Terminal UI: failures the agent can handle itself still draw the user's attention `enhancement` `platform:macos` `area:tui`

### OpenAI Codex (`openai/codex`)

**Stars:** 140,483 · **Open issues:** 31,493 · **Last push:** 10h ago

On December 29, 2026, OpenAI released two new versions of Rust, namely 0.181.0-alpha.34 and 0.181.0-alpha.33. A significant merged pull request, #71323, addressed an important usability improvement by ensuring that the cursor position is preserved when a late `/rename` suggestion is presented. Among the new issues, the most pressing concern is #71326, where users report that the Codex 5-hour usage limit seems to deplete significantly faster since December 23 on Plus subscriptions, raising alarms about consumption rates and user experience. Other notable issues include complaints about excessive Codex usage compared to Claude Code and bugs affecting project chat creation and Codex CLI functionality.

#### 🚀 New Releases
- [rust-v0.181.0-alpha.34](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34) 0.181.0-alpha.34
- [rust-v0.181.0-alpha.33](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.33) 0.181.0-alpha.33

#### ✅ Merged PRs
- [#71323](https://github.com/openai/codex/pull/71323) Preserve the cursor position when a late `/rename` suggestion arrives

#### 🐛 New Issues
- [#71326](https://github.com/openai/codex/issues/71326) Codex 5-hour usage limit is depleted much faster since December 23 on Plus `bug` `rate-limits` `app` 💬4
- [#71480](https://github.com/openai/codex/issues/71480) App-server resends 23 minutes of audio on each turn/steer after hitting the 64 MiB limit `bug` `CLI` `context` `app-server` 💬2
- [#71479](https://github.com/openai/codex/issues/71479) Excessive Codex usage consumption compared to Claude Code despite extensive optimization `enhancement` `rate-limits` `CLI` `context` 💬2
- [#71494](https://github.com/openai/codex/issues/71494) [Bug] Cybersecurity false positive during routine code review renders the entire Codex session unusable and wastes usage quota `bug` `code-review` `CLI` `safety-check` 💬1
- [#71490](https://github.com/openai/codex/issues/71490) [Dots][Codex Desktop] Native project chat creation does not expose GPT-6.3 Astra Persistent reasoning `bug` `app` `app-server` `dots` 💬1
- [#71487](https://github.com/openai/codex/issues/71487) [Pro 100] Weekly quota oscillates 48% → 100% → 48% → 100% with reset timestamp reverting (direct RPC telemetry) `bug` `rate-limits` `CLI` `app-server` 💬1
- [#71482](https://github.com/openai/codex/issues/71482) GPT-6 models reject harmless prompts across Codex and ChatGPT despite active Pro subscription `bug` `model-behavior` `app` 💬1
- [#71498](https://github.com/openai/codex/issues/71498) Message Edit button missing in newly created desktop and web conversations after Chat/Work merge `bug` `app` `session`
- [#71497](https://github.com/openai/codex/issues/71497) Codex CLI 0.180.0 on Linux x86-64: native code-mode host SIGTRAP during full noninteractive tool sessions `bug` `exec` `CLI` `tool-calls`
- [#71496](https://github.com/openai/codex/issues/71496) [Linux] Remote Control authorization fails on eCryptfs encrypted home directories due to unsupported RENAME_NOREPLACE `bug` `auth` `app` `remote`
- [#71495](https://github.com/openai/codex/issues/71495) Codex account deactivated during fictional adult character mod development — hoping for a human review `bug` `auth`
- [#71493](https://github.com/openai/codex/issues/71493) [Dots][Dotmail] Support transferring an existing address between verified ChatGPT accounts `enhancement` `dots`
- [#71492](https://github.com/openai/codex/issues/71492) takes many time while running easy task `bug` `windows-os` `sandbox` `CLI`
- [#71489](https://github.com/openai/codex/issues/71489) Tell hooks which thread was replaced by /new or /clear `enhancement` `CLI` `hooks` `session`
- [#71488](https://github.com/openai/codex/issues/71488) Why does OpenAI have bots on this forum, pretending to be human? `bug`
- [#71486](https://github.com/openai/codex/issues/71486) CLI TUI: keep the parent conversation visible beside `/side` chats in Scrollback mode `enhancement` `TUI` `CLI`
- [#71484](https://github.com/openai/codex/issues/71484) Desktop app: Option to scroll back to my latest prompt when a long response finishes `enhancement` `app`
- [#71471](https://github.com/openai/codex/issues/71471) [ChatGPT Work] Mobile-started Astra Pro task floods chat with progress updates, then hits the conversation limit `bug` `model-behavior` `context` `session`
- [#71483](https://github.com/openai/codex/issues/71483) macOS: Finder shows December 31, 1979 as the modification date for ChatGPT.app `bug` `app`
- [#71481](https://github.com/openai/codex/issues/71481) [ChatGPT Work] Skill Creator validates locally but cannot save a personal skill on Windows; Cloud can read the Skills remote in the same thread `bug` `windows-os` `sandbox` `skills`

#### 🔒 Closed Issues
- [#54526](https://github.com/openai/codex/issues/54526) Remote access remains available to account A after desktop switches to account B

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,614 · **Open issues:** 2,274 · **Last push:** 3h ago

On December 29, 2026, GitHub Copilot CLI released two updates: v1.0.130-15 fixed a handle for server-recognized responses in WebSocket-enabled models, preventing failures due to 400 internal server errors, while v1.0.130-14 corrected issues with inline shell command output in Zed and allowed restoration of unanswered prompts with a double Esc key press. No pull requests were merged today, but several new issues were reported, including #5872, which highlights a problem where disabling for a user on an account-provided WorkIQ MCP server shows success without saving, as well as #5869, which points out that version 1.0.129 omits model choices in ACP sessions.

#### 🚀 New Releases
- [v1.0.130-15](https://github.com/github/copilot-cli/releases/tag/v1.0.130-15) 1.0.130-15
- [v1.0.130-14](https://github.com/github/copilot-cli/releases/tag/v1.0.130-14) 1.0.130-14

#### 🐛 New Issues
- [#5872](https://github.com/github/copilot-cli/issues/5872) "Disable for user" on account-provided WorkIQ MCP server reports success but is not saved `triage`
- [#5871](https://github.com/github/copilot-cli/issues/5871) /model caps reasoning effort at High after switching from a model not in the catalog `triage`
- [#5869](https://github.com/github/copilot-cli/issues/5869) Copilot CLI 1.0.129 omits model choices from ACP session/new `triage`
- [#5868](https://github.com/github/copilot-cli/issues/5868) Managed Slack connector is disabled in native Copilot SDK sessions `triage`
- [#5867](https://github.com/github/copilot-cli/issues/5867) Skills worked in 1.0.127; another loading regression remains in 1.0.129 after the fix for #5774 `triage`

### OpenCode (`anomalyco/opencode`)

**Stars:** 237,325 · **Open issues:** 3,749 · **Last push:** <1h ago

On December 29, 2026, OpenCode saw no new releases, but several significant pull requests were merged. Notable changes include the fix in #77052 to treat models without per-token text pricing as unpriced, and the implementation of default execution permissions for the explore agent in #77063. Additional refactors helped streamline core functionalities such as omitting the queue from session prompt metadata and renaming various elements within the AI module. A pressing issue arose with #76989, where background scripts remained active indefinitely even after halted execution, highlighting a critical area for further investigation.

#### ✅ Merged PRs
- [#77052](https://github.com/anomalyco/opencode/pull/77052) fix(core): treat models without per-token text pricing as unpriced
- [#77063](https://github.com/anomalyco/opencode/pull/77063) feat(core): allow execute on the explore agent by default
- [#77059](https://github.com/anomalyco/opencode/pull/77059) refactor(core): omit queue from session.prompt permission metadata
- [#77055](https://github.com/anomalyco/opencode/pull/77055) fix(app): say Free usage limit reached instead of OpenCode Go is active
- [#77058](https://github.com/anomalyco/opencode/pull/77058) refactor(ai): remove public @opencode/ai/testing export
- [#77057](https://github.com/anomalyco/opencode/pull/77057) refactor(ai-rs): remove public testing feature
- [#77053](https://github.com/anomalyco/opencode/pull/77053) refactor(ai): move collect onto loop stream and unify Options names
- [#77054](https://github.com/anomalyco/opencode/pull/77054) refactor(ai-rs): rename LoopResponse, agent_loop, interactions, and Options types
- [#77048](https://github.com/anomalyco/opencode/pull/77048) fix(core): assert permissions on mutating opencode.session tools
- [#77050](https://github.com/anomalyco/opencode/pull/77050) fix(core): check external_directory in session.create
- [#77047](https://github.com/anomalyco/opencode/pull/77047) fix(desktop): bump rune to 68bbb641cc for composer overlay layout fix
- [#77044](https://github.com/anomalyco/opencode/pull/77044) fix(core): require edit permission for worktree_create
- [#75987](https://github.com/anomalyco/opencode/pull/75987) fix(core): claim pending permission before publishing reply
- [#77038](https://github.com/anomalyco/opencode/pull/77038) refactor(ai): default Model to language and drop model aliases
- [#77016](https://github.com/anomalyco/opencode/pull/77016) feat(core): include attached client MCP servers in MCP skills
- [#75927](https://github.com/anomalyco/opencode/pull/75927) fix(core): report finished jobs and idle subagents in cancel tool
- [#76980](https://github.com/anomalyco/opencode/pull/76980) fix(core): don't auto-background Code Mode while awaiting permission
- [#77033](https://github.com/anomalyco/opencode/pull/77033) fix(desktop): keep full-text session search matches past 400 bytes
- [#77027](https://github.com/anomalyco/opencode/pull/77027) feat(core): document serialized concurrent edits in edit tool
- [#77029](https://github.com/anomalyco/opencode/pull/77029) feat(desktop): center overflowing Markdown tables by default
- [#77024](https://github.com/anomalyco/opencode/pull/77024) fix(desktop): keep web replies unread while the page is hidden or unfocused
- [#77022](https://github.com/anomalyco/opencode/pull/77022) fix(desktop): remove Script failed badge from timeline activity headers

#### 🐛 New Issues
- [#76989](https://github.com/anomalyco/opencode/issues/76989) codemode: background scripts remain running indefinitely, including after interrupted execution `type/bug` `area/core` `version/v2` `platform/wsl` 💬5
- [#76942](https://github.com/anomalyco/opencode/issues/76942) web.ps1 companion builds drop caller-provided rustc --sysroot `pending close` `triaging` `type/feature` `area/desktop` 💬4
- [#76794](https://github.com/anomalyco/opencode/issues/76794) [FEATURE]: Identify changed session transcripts in bulk after reconnecting `type/feature` `area/sdk-api` `version/v2` 💬3
- [#76973](https://github.com/anomalyco/opencode/issues/76973) erver hangs / ECONNREFUSED and "Connection lost" on Windows 11 Home 26H2 (v2.6.7) `type/bug` `area/service` `inference/go` `version/v2` 💬3
- [#77040](https://github.com/anomalyco/opencode/issues/77040) desktop: ui.codeView panics inside a plugin AddFileViewer (2.6.7) `type/bug` `status/repro-plausible` `area/plugins` `version/v2` 💬2
- [#77026](https://github.com/anomalyco/opencode/issues/77026) Desktop session search (Cmd+Shift+F) silently drops full-text matches past the first 400 bytes of a message `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#77023](https://github.com/anomalyco/opencode/issues/77023) Desktop rejects agent-generated mailto links with multiline bodies `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#77018](https://github.com/anomalyco/opencode/issues/77018) Permission.reply("reject") cascades to unrelated sourceless requests, and empty resources: [] evaluates to "allow" `reproduced` `type/bug` `area/core` `version/v2` 💬2
- [#76951](https://github.com/anomalyco/opencode/issues/76951) old session not recovering `triaging` `type/bug` `area/sessions-storage` `platform/windows` 💬2
- [#77003](https://github.com/anomalyco/opencode/issues/77003) ACP (v2): session/load and session/resume never unregister removed mcpServers `reproduced` `type/bug` `area/ide-acp` `version/v2` 💬2
- [#77002](https://github.com/anomalyco/opencode/issues/77002) ACP (v2): revoking symlinked additionalDirectories leaks permanent external_directory allow rules `reproduced` `type/bug` `area/ide-acp` `version/v2` 💬2
- [#76959](https://github.com/anomalyco/opencode/issues/76959) [FEATURE]: Restore Inbox as an optional Desktop layout alongside Tabs and Sidebar `type/feature` `area/desktop` `version/v2` `platform/windows` 💬2
- [#76997](https://github.com/anomalyco/opencode/issues/76997) tui: typedSkillMentions (#71331) attaches skills mentioned inside fenced code blocks `type/bug` `status/repro-simulated` `area/tui` `version/v2` 💬2
- [#76996](https://github.com/anomalyco/opencode/issues/76996) tui: stale @skill chip suppresses a longer typed @skill-id and attaches the wrong skill `type/bug` `status/repro-simulated` `area/tui` `version/v2` 💬2
- [#76991](https://github.com/anomalyco/opencode/issues/76991) stuck on working `type/bug` `area/model-behavior` `version/v1` `platform/windows` 💬2
- [#77064](https://github.com/anomalyco/opencode/issues/77064) [FEATURE]: Support standard Google account OAuth sign-in in Connect (beyond API key and Google AI Ultra) `type/feature` `area/auth` `version/v2` 💬1
- [#77051](https://github.com/anomalyco/opencode/issues/77051) quota issue. `type/bug` `area/providers` `inference/free-tier` `version/v2` 💬1
- [#77049](https://github.com/anomalyco/opencode/issues/77049) OpenAI: Daily HTTP 400 Bad Request requires reconnecting ChatGPT account `type/bug` `area/auth` `version/v2` `platform/windows` 💬1
- [#77043](https://github.com/anomalyco/opencode/issues/77043) pair --remote: pairing links lack the relay port for self-hosted OpenTunnel relays on non-443 ports `type/feature` `area/cli` `version/v2` `platform/windows` 💬1
- [#77041](https://github.com/anomalyco/opencode/issues/77041) Integration gateway loses upstream MCP session state between tool calls (PostHog switch-project does not persist) `type/bug` `area/mcp` `version/v2` `platform/macos` 💬1
- [#77039](https://github.com/anomalyco/opencode/issues/77039) [FEATURE]: Let grep return complete matching lines on request `type/feature` `area/core` `version/v2` 💬1
- [#77035](https://github.com/anomalyco/opencode/issues/77035) [FEATURE]: skills 内置创建器与校验，保证生成的 SKILL.md 默认合规 `type/feature` `area/plugins` `version/v2` 💬1
- [#77032](https://github.com/anomalyco/opencode/issues/77032) Scheduled automation child hangs on SQLite "database or disk is full" and is not marked failed `triaging` `type/bug` `area/sessions-storage` `version/v2` 💬1
- [#77031](https://github.com/anomalyco/opencode/issues/77031) worktree_create: background completion resets the worktree and can wipe edits; avoid copying target/ `severity:high` `type/bug` `status/repro-simulated` `area/core` 💬1
- [#77014](https://github.com/anomalyco/opencode/issues/77014) web: a hidden page marks new replies as seen, so other clients get no unread dot `type/bug` `area/web` `version/v2` `platform/macos` 💬1
- [#77019](https://github.com/anomalyco/opencode/issues/77019) [FEATURE]: Keep foreground plugin tool results tied to the workspace that requested them `type/feature` `area/plugins` `version/v2` 💬1
- [#77006](https://github.com/anomalyco/opencode/issues/77006) [FEATURE]: Configurable media ingestion byte limit in opencode.json `type/feature` `area/core` `version/v2` 💬1
- [#76995](https://github.com/anomalyco/opencode/issues/76995) desktop: auto-accept permission reply times out ("Request failed" toast), request stays pending with approval dock hidden `type/bug` `area/desktop` `inference/go` `version/v2` 💬1
- [#76993](https://github.com/anomalyco/opencode/issues/76993) [FEATURE]: Let desktop plugins show a session in a side panel, like /btw does `type/feature` `area/plugins` `version/v2` 💬1
- [#76990](https://github.com/anomalyco/opencode/issues/76990) [FEATURE]: don't hold the first message for an MCP server that failed last time `type/feature` `area/mcp` `version/v2` `platform/windows` 💬1

#### 🔒 Closed Issues
- [#52266](https://github.com/anomalyco/opencode/issues/52266) Windows: every spawned console process flashes a black window (git.exe ~1/sec on v2.0.20) — re-report of #22414, #31629
- [#59259](https://github.com/anomalyco/opencode/issues/59259) v2: restoring `todowrite` (#56947) left its prompt guidance behind, so models ignore it when enabled
- [#76942](https://github.com/anomalyco/opencode/issues/76942) web.ps1 companion builds drop caller-provided rustc --sysroot
- [#64162](https://github.com/anomalyco/opencode/issues/64162) plan mode: worktree_create bypasses read-only restriction
- [#75925](https://github.com/anomalyco/opencode/issues/75925) core: cancel tool reports just-finished jobs and idle child subagents as missing
- [#77026](https://github.com/anomalyco/opencode/issues/77026) Desktop session search (Cmd+Shift+F) silently drops full-text matches past the first 400 bytes of a message
- [#76951](https://github.com/anomalyco/opencode/issues/76951) old session not recovering
- [#76991](https://github.com/anomalyco/opencode/issues/76991) stuck on working
- [#77064](https://github.com/anomalyco/opencode/issues/77064) [FEATURE]: Support standard Google account OAuth sign-in in Connect (beyond API key and Google AI Ultra)
- [#67851](https://github.com/anomalyco/opencode/issues/67851) error
- [#77051](https://github.com/anomalyco/opencode/issues/77051) quota issue.
- [#77041](https://github.com/anomalyco/opencode/issues/77041) Integration gateway loses upstream MCP session state between tool calls (PostHog switch-project does not persist)
- [#77039](https://github.com/anomalyco/opencode/issues/77039) [FEATURE]: Let grep return complete matching lines on request
- [#77032](https://github.com/anomalyco/opencode/issues/77032) Scheduled automation child hangs on SQLite "database or disk is full" and is not marked failed
- [#77031](https://github.com/anomalyco/opencode/issues/77031) worktree_create: background completion resets the worktree and can wipe edits; avoid copying target/
- [#77014](https://github.com/anomalyco/opencode/issues/77014) web: a hidden page marks new replies as seen, so other clients get no unread dot
- [#76995](https://github.com/anomalyco/opencode/issues/76995) desktop: auto-accept permission reply times out ("Request failed" toast), request stays pending with approval dock hidden

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,659 · **Open issues:** 2,620 · **Last push:** <1h ago

On December 29, 2026, Qwen Code released the TypeScript SDK version 0.1.64, which bundles CLI version 0.34.0, along with additional updates including v0.34.0 and a nightly release v0.32.0-nightly. Key features in these releases include the ability for `create_sub_session` to specify reasoning effort and caching of verified workspace pull request lists. Significant merged pull requests include the enhancement of the managed agent and web shell that supports mid-turn "Send now" functionality for queued messages. Notably, new issues have emerged, especially #22987, which concerns an update error that causes the updater to hang.

#### 🚀 New Releases
- [sdk-typescript-v0.1.64](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.64) SDK TypeScript Release v0.1.64
- [v0.34.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.34.0) Release v0.34.0
- [v0.32.0-nightly.20261228.ee82e1d0](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0-nightly.20261228.ee82e1d0) Release v0.32.0-nightly.20261228.ee82e1d0
- [bun-aot-preview-v0.32.0](https://github.com/QwenLM/qwen-code/releases/tag/bun-aot-preview-v0.32.0) Qwen Code Bun AOT Preview bun-aot-preview-v0.32.0

#### ✅ Merged PRs
- [#22951](https://github.com/QwenLM/qwen-code/pull/22951) feat(managed-agent,web-shell): support mid-turn Send now for queued messages

#### 🐛 New Issues
- [#22987](https://github.com/QwenLM/qwen-code/issues/22987) 反馈这个更新器卡死的问题 `priority/P2` `type/bug` `category/platform` `scope/installation` 💬4
- [#22876](https://github.com/QwenLM/qwen-code/issues/22876) refactor(core): break the 214-file runtime circular dependency cycle in packages/core `priority/P2` `type/feature-request` `category/core` `category/performance` 💬4
- [#23011](https://github.com/QwenLM/qwen-code/issues/23011) bug(memory): buildRememberSystemPrompt embeds WHAT_NOT_TO_SAVE_SECTION, causing explicit remember to refuse with remember_no_update `priority/P2` `type/bug` `category/core` `scope/memory` 💬3
- [#22879](https://github.com/QwenLM/qwen-code/issues/22879) perf(managed-agent): coalesce 25-40 serial transactions:commit round trips before first LLM request `status/in-review` `priority/P1` `category/performance` `scope/latency` 💬3
- [#22893](https://github.com/QwenLM/qwen-code/issues/22893) Web Shell: Show context compaction, model switches, and Thinking Effort changes as chat dividers `priority/P3` `status/needs-triage` `type/feature-request` `category/ui` 💬3
- [#22947](https://github.com/QwenLM/qwen-code/issues/22947) Managed Agent: support mid-turn "Send now" for queued user messages `priority/P3` `type/feature-request` `scope/web-shell` `area: managed` 💬3
- [#23008](https://github.com/QwenLM/qwen-code/issues/23008) ci(telemetry): disable default usage statistics reporting across integration/E2E test harnesses and CI workflows `priority/P3` `status/needs-triage` `type/bug` `category/telemetry` 💬3
- [#22978](https://github.com/QwenLM/qwen-code/issues/22978) Windows nightly: the CLI suite stops at its first failure (61 of 1,215 files ran), and the job has hit its 120-minute limit every night since Dec 25 `priority/P2` `type/bug` `category/development` `status/ready-for-human` 💬3
- [#22985](https://github.com/QwenLM/qwen-code/issues/22985) Web Shell Managed Host Build runs out of heap on the ephemeral runner pool (fork pull requests) `priority/P2` `type/bug` `category/development` `scope/ci-cd` 💬3
- [#22878](https://github.com/QwenLM/qwen-code/issues/22878) perf(managed-agent): avoid synchronous cold extension package upload and activation on first prompt `priority/P1` `category/performance` `scope/latency` `type/enhancement` 💬3
- [#22980](https://github.com/QwenLM/qwen-code/issues/22980) deflake: packages/serve/src/inbox/readonly-diagnosis.forbidden-tool.process.test.ts › bundled daemon HTTP E2E for V2-F diagnose_pr_readonly › fails closed without completedTurn proof or retry when worker model requests run_shell_command `type/bug` `scope/testing` `status/ready-for-agent` `autofix/in-progress` 💬3
- [#23024](https://github.com/QwenLM/qwen-code/issues/23024) feat(managed-agent): expose the native workspace file routes on the Managed Runtime Worker `priority/P2` `status/needs-triage` `type/feature-request` `category/integration` 💬2
- [#22914](https://github.com/QwenLM/qwen-code/issues/22914) perf(managed-agent): workspace-scoped immutable extension snapshot mount & worker local session init (<=500ms pre-model TTFT) `priority/P2` `category/performance` `scope/latency` `type/enhancement` 💬2
- [#23017](https://github.com/QwenLM/qwen-code/issues/23017) bug(core): Image replay can omit or misorder recently reread images `priority/P2` `type/bug` `category/core` 💬2
- [#22996](https://github.com/QwenLM/qwen-code/issues/22996) bug(serve): uncaught IPC write EPIPE in sendChannelLoopMcpControlResult crashes the qwen serve daemon `priority/P1` `type/bug` `category/core` `daemon` 💬2
- [#22977](https://github.com/QwenLM/qwen-code/issues/22977) bug(core): getFileReadDefaultPermission rejects read_file for companion files inside symlinked user skills (~/.agents/skills/<name>) `priority/P2` `type/bug` `category/tools` `scope/file-operations` 💬2
- [#23034](https://github.com/QwenLM/qwen-code/issues/23034) Main CI failed: Qwen Code CI — src/core/client.deferred-git-status.test.ts > … > does not block startChat() on a slow git probe and splices … (+1 more) `status/needs-triage` `type/bug`
- [#23021](https://github.com/QwenLM/qwen-code/issues/23021) read_file: oversized single lines can never be fully read, and normal-mode paging silently drops the clipped tail of a line `status/needs-triage` `type/bug`
- [#22952](https://github.com/QwenLM/qwen-code/issues/22952) Main CI failed: Desktop Checks — Desktop Checks > … > Run desktop tests (+2 more) `status/needs-triage` `type/bug`
- [#22976](https://github.com/QwenLM/qwen-code/issues/22976) Main CI failed: SDK Java — HostedHookReplyLossFaultGatesIT.fg13aHttpReplyLossStaysUnknownAndIsNeverResentOnMySql `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-29)
- [#21246](https://github.com/QwenLM/qwen-code/issues/21246) Main CI failed: Managed Agent gate — ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch (+1 more)
- [#13951](https://github.com/QwenLM/qwen-code/issues/13951) CI: Integration Tests (no-AK, No Sandbox) fails at Checkout with "fatal: pack has 1 unresolved delta"
- [#22987](https://github.com/QwenLM/qwen-code/issues/22987) 反馈这个更新器卡死的问题
- [#14324](https://github.com/QwenLM/qwen-code/issues/14324) Web Shell ignores ui.customWittyPhrases and ui.accessibility.enableLoadingPhrases - no supported way to disable loading phrases in the browser
- [#23011](https://github.com/QwenLM/qwen-code/issues/23011) bug(memory): buildRememberSystemPrompt embeds WHAT_NOT_TO_SAVE_SECTION, causing explicit remember to refuse with remember_no_update
- [#22893](https://github.com/QwenLM/qwen-code/issues/22893) Web Shell: Show context compaction, model switches, and Thinking Effort changes as chat dividers
- [#22947](https://github.com/QwenLM/qwen-code/issues/22947) Managed Agent: support mid-turn "Send now" for queued user messages
- [#14536](https://github.com/QwenLM/qwen-code/issues/14536) ci(java-report): replace paged PR lookup with commit-associated pulls endpoint
- [#22985](https://github.com/QwenLM/qwen-code/issues/22985) Web Shell Managed Host Build runs out of heap on the ephemeral runner pool (fork pull requests)
- [#22878](https://github.com/QwenLM/qwen-code/issues/22878) perf(managed-agent): avoid synchronous cold extension package upload and activation on first prompt
- [#22980](https://github.com/QwenLM/qwen-code/issues/22980) deflake: packages/serve/src/inbox/readonly-diagnosis.forbidden-tool.process.test.ts › bundled daemon HTTP E2E for V2-F diagnose_pr_readonly › fails closed without completedTurn proof or retry when worker model requests run_shell_command
- [#22726](https://github.com/QwenLM/qwen-code/issues/22726) Windows: moving a session to a workspace with no saved sessions never finishes (endless loop in moveSessionsToProject)
- [#22668](https://github.com/QwenLM/qwen-code/issues/22668) Main CI failed: Qwen Code CI — src/managed-runtime-session-worker.post-hook.process.test.ts > … > reports an unknown outcome with a settled … (+2 more)

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#525](https://github.com/anthropics/skills/pull/525) Add pyxel skill for retro game development
- [#2045](https://github.com/anthropics/skills/pull/2045) webapp-testing: stop orphaning dev servers (kill the process group)

_Quiet today: Gemini CLI_

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 397,004 · **Open issues:** 10,228 · **Last push:** <1h ago

On December 29, 2026, OpenClaw released version 2026.12.24-beta.3, which addresses key issues such as ensuring that reconnecting on a shared Gateway clears previous account chats and allowing replies to messages sent as part of a conversation to be promptly answered. Significant merged pull requests include fixes for retaining GitHub preview instructions, preserving UTF-8 boundaries in error snippets, and improvements to chat interface behaviors across various platforms. The new issue #234659 highlights a bug where chat messages following phone alerts fail to utilize the prompt cache, marking a notable concern for future updates.

#### 🚀 New Releases
- [v2026.12.24-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.24-beta.3) openclaw 2026.12.24-beta.3
- [v2026.12.24-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.24-beta.2) openclaw 2026.12.24-beta.2
- [v2026.12.22](https://github.com/openclaw/openclaw/releases/tag/v2026.12.22) openclaw 2026.12.22
- [v2026.11.35](https://github.com/openclaw/openclaw/releases/tag/v2026.11.35) openclaw 2026.11.35

#### ✅ Merged PRs
- [#231531](https://github.com/openclaw/openclaw/pull/231531) fix(ui): keep GitHub preview instructions when OpenClaw needs attention
- [#235266](https://github.com/openclaw/openclaw/pull/235266) fix: switch runtimes when changing models within the same provider
- [#235226](https://github.com/openclaw/openclaw/pull/235226) fix(ai): preserve UTF-8 boundaries in truncated provider error snippets
- [#235212](https://github.com/openclaw/openclaw/pull/235212) docs: say what to do when openclaw isn't found on the Raspberry Pi
- [#235292](https://github.com/openclaw/openclaw/pull/235292) improve: spend less time preparing compiled workers for Vitest
- [#235295](https://github.com/openclaw/openclaw/pull/235295) fix(test): target the destination chat composer in timing E2E
- [#235290](https://github.com/openclaw/openclaw/pull/235290) fix: do not guess the unit of a shell command timeout
- [#235100](https://github.com/openclaw/openclaw/pull/235100) fix: explain why the Gateway refuses a misplaced agent folder
- [#235210](https://github.com/openclaw/openclaw/pull/235210) fix(knowledge): keep unfinished conversations from yesterday eligible after midnight
- [#235277](https://github.com/openclaw/openclaw/pull/235277) fix(googlechat): refuse service account JSON that can't be read
- [#235285](https://github.com/openclaw/openclaw/pull/235285) refactor(test): consolidate package acceptance workflow checks
- [#235268](https://github.com/openclaw/openclaw/pull/235268) refactor(qa): remove checks already enforced by scenario waits and selectors
- [#235261](https://github.com/openclaw/openclaw/pull/235261) refactor(sessions): share transcript column references and pending input cleanup
- [#234950](https://github.com/openclaw/openclaw/pull/234950) fix: stop remote background commands when you reset or unlink your claw
- [#235222](https://github.com/openclaw/openclaw/pull/235222) improve(chat): skip long-code highlighting setup in text-only chats
- [#234710](https://github.com/openclaw/openclaw/pull/234710) fix(ios): show Claude CLI progress notes once when you return to a chat
- [#235127](https://github.com/openclaw/openclaw/pull/235127) fix: avoid an eight-second stall on the next Claude Code call on Windows
- [#235265](https://github.com/openclaw/openclaw/pull/235265) refactor(discord): remove repeated test setup and coverage
- [#235224](https://github.com/openclaw/openclaw/pull/235224) fix: show one agent icon per turn when a chat pauses or is steered
- [#235209](https://github.com/openclaw/openclaw/pull/235209) fix(knowledge): advance conversation checkpoints past oversized messages
- [#235258](https://github.com/openclaw/openclaw/pull/235258) refactor(test): consolidate plugin allowlist coverage and fixture checks
- [#235123](https://github.com/openclaw/openclaw/pull/235123) refactor(perf): share mock text response events across gateway benchmarks
- [#235247](https://github.com/openclaw/openclaw/pull/235247) refactor(qa): remove checks already guaranteed by scenario waits
- [#235166](https://github.com/openclaw/openclaw/pull/235166) refactor(scripts): share benchmark option and split flag validation
- [#235232](https://github.com/openclaw/openclaw/pull/235232) fix: let chats continue after a stalled workspace lookup is stopped
- [#235242](https://github.com/openclaw/openclaw/pull/235242) fix: stop resending the whole chat after a long break
- [#235246](https://github.com/openclaw/openclaw/pull/235246) refactor(test): remove unused setup and logging from agent tests
- [#235243](https://github.com/openclaw/openclaw/pull/235243) fix: show nothing extra when a chat has no response to another session
- [#235180](https://github.com/openclaw/openclaw/pull/235180) fix: run shell commands when a model uses common parameter names
- [#235192](https://github.com/openclaw/openclaw/pull/235192) fix: answer chat messages sent while a helper reports back
- [#235182](https://github.com/openclaw/openclaw/pull/235182) fix(cli): reject hooks.status replies without a hooks array
- [#235211](https://github.com/openclaw/openclaw/pull/235211) improve: exercise Send-to-Stop timing without sleeping in browser tests
- [#235240](https://github.com/openclaw/openclaw/pull/235240) fix(test): restore Python coverage for Git partial clones
- [#235231](https://github.com/openclaw/openclaw/pull/235231) refactor(agents): reuse provider resolution inputs and profile checks
- [#235241](https://github.com/openclaw/openclaw/pull/235241) chore(i18n): refresh native locales
- [#235228](https://github.com/openclaw/openclaw/pull/235228) fix: keep questions sent with /help in web chat
- [#235187](https://github.com/openclaw/openclaw/pull/235187) revert: announce when Wear OS reads only the start of a reply
- [#235110](https://github.com/openclaw/openclaw/pull/235110) fix: find chats after switching memory search to chats only
- [#235007](https://github.com/openclaw/openclaw/pull/235007) fix(cli): emit structured JSON error when templates add cannot read MCP config
- [#235207](https://github.com/openclaw/openclaw/pull/235207) refactor(perf): reuse route request deltas and progress fixtures
- [#235047](https://github.com/openclaw/openclaw/pull/235047) fix: stop repeating the same tool permission advice in the log on every message
- [#235205](https://github.com/openclaw/openclaw/pull/235205) fix(cli): reject invalid local agent timeouts before opening state
- [#235202](https://github.com/openclaw/openclaw/pull/235202) fix: keep parent execution in hidden subagent audit records
- [#235204](https://github.com/openclaw/openclaw/pull/235204) refactor(test): remove unreachable Gateway probe retries and retired fixture setup
- [#231131](https://github.com/openclaw/openclaw/pull/231131) fix(chat): show what a chat did about a message from another session
- [#235133](https://github.com/openclaw/openclaw/pull/235133) fix(ci): finish failed ClawHub authorization without delaying recovery
- [#235101](https://github.com/openclaw/openclaw/pull/235101) refactor(perf): build empty-source fork fixtures without Python
- [#235149](https://github.com/openclaw/openclaw/pull/235149) improve: avoid recompressing assets in Control UI browser tests
- [#235104](https://github.com/openclaw/openclaw/pull/235104) fix: stop reporting routine node-only update notices as errors
- [#231511](https://github.com/openclaw/openclaw/pull/231511) fix: show the Node.js warning once in text update previews
- [#234963](https://github.com/openclaw/openclaw/pull/234963) fix(geolocation): require operator.read on lookup HTTP route
- [#235184](https://github.com/openclaw/openclaw/pull/235184) fix: keep long chats replying when strict prompt checks are enabled
- [#234805](https://github.com/openclaw/openclaw/pull/234805) refactor: reuse foreground setup in chat reconnect tests
- [#235191](https://github.com/openclaw/openclaw/pull/235191) refactor(test): remove the retired cloud-worker checkpoint scenario from the mock provider
- [#233642](https://github.com/openclaw/openclaw/pull/233642) fix(openshell): enforce mirror exclusions in the file bridge
- [#235194](https://github.com/openclaw/openclaw/pull/235194) fix(line): keep the main bot's login when you add another bot
- [#235070](https://github.com/openclaw/openclaw/pull/235070) fix: warn when a chat summary had to cut your messages
- [#235157](https://github.com/openclaw/openclaw/pull/235157) fix: start a new chat with plain /new right after a reply finishes
- [#235190](https://github.com/openclaw/openclaw/pull/235190) refactor(perf): share fresh setup across session and Gateway benchmarks
- [#234936](https://github.com/openclaw/openclaw/pull/234936) refactor: run transcript paint analysis with Node
- [#234912](https://github.com/openclaw/openclaw/pull/234912) feat: open a saved chat reference in its own plugin panel
- [#235022](https://github.com/openclaw/openclaw/pull/235022) fix(doctor): keep the selected profile in TOOLS.md repair hints
- [#235119](https://github.com/openclaw/openclaw/pull/235119) fix(ci): bound stalled ClawHub package checkouts
- [#235122](https://github.com/openclaw/openclaw/pull/235122) fix: keep the original watch message retryable when an edited copy never reaches the phone
- [#235108](https://github.com/openclaw/openclaw/pull/235108) fix: show each missing plugin path once in config validation
- [#235141](https://github.com/openclaw/openclaw/pull/235141) fix(test): keep macOS dashboard reconnect checks off the main actor
- [#235179](https://github.com/openclaw/openclaw/pull/235179) refactor(ci): share Linux shell setup across Crabbox hydration jobs
- [#230348](https://github.com/openclaw/openclaw/pull/230348) fix(cli): preserve profile and container in completion cache hints
- [#235094](https://github.com/openclaw/openclaw/pull/235094) fix: keep pasted text in Web Chat when /clear is cancelled
- [#235090](https://github.com/openclaw/openclaw/pull/235090) fix: deliver files that sandboxed automations create to Telegram and other channels
- [#234974](https://github.com/openclaw/openclaw/pull/234974) fix(exec): preserve shell arguments when reviewing and approving commands
- [#235178](https://github.com/openclaw/openclaw/pull/235178) chore(i18n): refresh native locales
- [#234900](https://github.com/openclaw/openclaw/pull/234900) fix: keep files readable after path set edits
- [#235160](https://github.com/openclaw/openclaw/pull/235160) refactor(perf): share managed Git benchmark timing and fixture setup
- [#235168](https://github.com/openclaw/openclaw/pull/235168) fix(ci): validate the macOS smoke test separately
- [#234970](https://github.com/openclaw/openclaw/pull/234970) fix(cli): show missing-provider and disabled guidance for infer video describe
- [#235146](https://github.com/openclaw/openclaw/pull/235146) refactor(lint): share expression handling across three boundary rules
- [#222859](https://github.com/openclaw/openclaw/pull/222859) improve(ui): show the conversation sooner on slow connections
- [#235115](https://github.com/openclaw/openclaw/pull/235115) refactor(ci): share Periphery report generation across macOS and iOS
- [#235132](https://github.com/openclaw/openclaw/pull/235132) fix(tui): return thinking choices after local session changes
- [#235065](https://github.com/openclaw/openclaw/pull/235065) fix: show a queued Claude CLI message once after a long wait
- [#235086](https://github.com/openclaw/openclaw/pull/235086) fix(cli): respect shorter timeouts in Gateway status and update repair
- [#235004](https://github.com/openclaw/openclaw/pull/235004) fix: stop slow PostgreSQL disks from blocking a chat until restart
- [#235120](https://github.com/openclaw/openclaw/pull/235120) fix(ios): show short token numbers on the Usage page
- [#207123](https://github.com/openclaw/openclaw/pull/207123) fix: announce when Wear OS reads only the start of a reply
- [#235071](https://github.com/openclaw/openclaw/pull/235071) fix: let a chat take new messages when a reply stuck in cancellable setup is stopped
- [#235093](https://github.com/openclaw/openclaw/pull/235093) fix: keep unread command results when a chat reset fails
- [#235095](https://github.com/openclaw/openclaw/pull/235095) fix: keep agent commands in other sessions responsive near the shared memory limit
- [#235131](https://github.com/openclaw/openclaw/pull/235131) refactor(ci): share maintainer labeling and stale PR limit cleanup
- [#234153](https://github.com/openclaw/openclaw/pull/234153) fix: keep the half-written reply when a stalled chat is stopped
- [#235114](https://github.com/openclaw/openclaw/pull/235114) fix(tui): show the saved session model first in the local picker
- [#231115](https://github.com/openclaw/openclaw/pull/231115) fix(pr): let concurrent reviews wait for a live dependency cache owner
- [#231669](https://github.com/openclaw/openclaw/pull/231669) fix(pr): explain how to recover from strict mainline drift
- [#235103](https://github.com/openclaw/openclaw/pull/235103) refactor(perf): share fresh inputs across benchmark drivers
- [#223484](https://github.com/openclaw/openclaw/pull/223484) fix(ui): load agent names and avatars without refreshing the New Session draft
- [#231378](https://github.com/openclaw/openclaw/pull/231378) test: exercise spawn broker fallback on smaller hosts
- [#235097](https://github.com/openclaw/openclaw/pull/235097) fix: show paused heartbeats as paused in health
- [#231777](https://github.com/openclaw/openclaw/pull/231777) fix: stop Control UI tests from failing when a module loads slowly in CI
- [#235066](https://github.com/openclaw/openclaw/pull/235066) docs: clarify how agents handle plugin updates and install requests
- [#207201](https://github.com/openclaw/openclaw/pull/207201) fix: honor named voices in macOS Talk replies
- [#231381](https://github.com/openclaw/openclaw/pull/231381) fix: recognize injected messages in the branch demand benchmark
- [#234719](https://github.com/openclaw/openclaw/pull/234719) fix(acpx): discover Antigravity installed after Gateway startup
- [#220047](https://github.com/openclaw/openclaw/pull/220047) fix: show replies to another session like the messages it sends
- [#234962](https://github.com/openclaw/openclaw/pull/234962) refactor(perf): measure macOS app replacement CPU without Python
- [#235087](https://github.com/openclaw/openclaw/pull/235087) fix: send images with /btw and /side in web chat
- [#234890](https://github.com/openclaw/openclaw/pull/234890) fix: show which question a reply answers in main chats
- [#234492](https://github.com/openclaw/openclaw/pull/234492) fix: keep a resumed agent waiting for its helpers after a command finishes
- [#232833](https://github.com/openclaw/openclaw/pull/232833) fix: keep scheduled jobs failed after a denied command and model retry
- [#207225](https://github.com/openclaw/openclaw/pull/207225) fix: keep storage initialization on the selected profile
- [#221656](https://github.com/openclaw/openclaw/pull/221656) improve: halve the wait for PR host tooling timeout checks
- [#207149](https://github.com/openclaw/openclaw/pull/207149) fix: open the exact saved conversation when resuming by key
- [#235054](https://github.com/openclaw/openclaw/pull/235054) fix: show dated choices when a meeting ID matches several transcripts
- [#234913](https://github.com/openclaw/openclaw/pull/234913) fix(ios): open a chat from the sidebar without the half-second freeze
- [#234935](https://github.com/openclaw/openclaw/pull/234935) fix(sessions): reject malformed trajectory archive status replies
- [#234254](https://github.com/openclaw/openclaw/pull/234254) fix(agents): make the progress card before multi-step work starts
- [#235079](https://github.com/openclaw/openclaw/pull/235079) refactor: remove duplicate database worker checks and cleanup
- [#219895](https://github.com/openclaw/openclaw/pull/219895) improve(cli): catch wrong docs links in search and help tests
- [#235082](https://github.com/openclaw/openclaw/pull/235082) refactor: avoid building unused GitHub App installation details
- [#234981](https://github.com/openclaw/openclaw/pull/234981) chore(install): verify published upgrades without Python on native Linux
- [#235078](https://github.com/openclaw/openclaw/pull/235078) fix(onnx): pass typed lint for the GLiClass exporter
- [#231158](https://github.com/openclaw/openclaw/pull/231158) fix: keep isolated tests independent of the shell's Gateway profile
- [#235048](https://github.com/openclaw/openclaw/pull/235048) fix(cli): show the owning agent’s model in session cleanup previews
- [#206394](https://github.com/openclaw/openclaw/pull/206394) fix: identify the session by name before deleting it
- [#207174](https://github.com/openclaw/openclaw/pull/207174) fix: keep backup retries on the requested operation
- [#234742](https://github.com/openclaw/openclaw/pull/234742) fix(cli): reject malformed system event wake responses
- [#234873](https://github.com/openclaw/openclaw/pull/234873) fix(workboard): keep claimed cards running between worker turns
- [#229523](https://github.com/openclaw/openclaw/pull/229523) fix: show your agent's portrait beside its chat replies on iPad
- [#235069](https://github.com/openclaw/openclaw/pull/235069) refactor: remove duplicate checks in filename, OC Path and session lookups
- [#235037](https://github.com/openclaw/openclaw/pull/235037) test(qa): isolate exact replies from live session instructions
- [#235072](https://github.com/openclaw/openclaw/pull/235072) refactor(test): reuse source package aliases in the Vitest resolver
- [#230607](https://github.com/openclaw/openclaw/pull/230607) test: keep Telegram offsets unconfirmed after an uncertain spool write
- [#234939](https://github.com/openclaw/openclaw/pull/234939) refactor(qa): verify Telegram recorder receipts before leasing a test user
- [#235055](https://github.com/openclaw/openclaw/pull/235055) refactor: remove redundant checks from Doctor and plugin startup
- [#230711](https://github.com/openclaw/openclaw/pull/230711) fix(doctor): preserve profile in shell completion repair hints
- [#235059](https://github.com/openclaw/openclaw/pull/235059) refactor(channels): remove redundant input checks in channel plugins
- [#233818](https://github.com/openclaw/openclaw/pull/233818) fix: keep your place in the chat after visiting another page
- [#234952](https://github.com/openclaw/openclaw/pull/234952) fix: keep recent tool results when chat summaries need a retry
- [#234712](https://github.com/openclaw/openclaw/pull/234712) fix(install): tell users to install curl/wget and rerun when no downloader is found
- [#235036](https://github.com/openclaw/openclaw/pull/235036) fix(ci): serialize the recording caption browser test
- [#235011](https://github.com/openclaw/openclaw/pull/235011) fix(tui): keep attachment cues beside sent messages
- [#235053](https://github.com/openclaw/openclaw/pull/235053) improve: recommend Claude Opus and Sonnet 5.6
- [#234995](https://github.com/openclaw/openclaw/pull/234995) fix: keep long chats going when their summary request is too big
- [#235044](https://github.com/openclaw/openclaw/pull/235044) fix(tui): show the selected agent’s model for empty local sessions
- [#235043](https://github.com/openclaw/openclaw/pull/235043) fix: keep the selected agent during setup memory import
- [#235049](https://github.com/openclaw/openclaw/pull/235049) fix(slack): respect text limits when a slash reply table falls back to text
- [#234731](https://github.com/openclaw/openclaw/pull/234731) refactor(core): remove duplicate config, mailbox and logging checks
- [#234730](https://github.com/openclaw/openclaw/pull/234730) refactor(extensions): remove duplicate checks in channel and plugin workflows
- [#234927](https://github.com/openclaw/openclaw/pull/234927) fix: speed up searches for idle sessions in large lists
- [#235024](https://github.com/openclaw/openclaw/pull/235024) improve: log why a chat's provider token count is not reused
- [#234840](https://github.com/openclaw/openclaw/pull/234840) refactor(ci): run the composite action input check with Node
- [#234679](https://github.com/openclaw/openclaw/pull/234679) fix(install): tell users how to install a missing required binary
- [#235040](https://github.com/openclaw/openclaw/pull/235040) fix: prevent timing failures in release tests for IPC, launcher crashes and chat
- [#234901](https://github.com/openclaw/openclaw/pull/234901) fix: stop suggesting an immediate Auto Review retry while the last one is stopping
- [#234888](https://github.com/openclaw/openclaw/pull/234888) fix(cli): reject users.list replies without a profiles array
- [#234953](https://github.com/openclaw/openclaw/pull/234953) refactor(install): serve smoke test tarballs with Node
- [#234556](https://github.com/openclaw/openclaw/pull/234556) fix(ios): restore a failed attachment without restarting typing
- [#235028](https://github.com/openclaw/openclaw/pull/235028) fix: show unlimited capacity in System busyness without a 16-digit limit
- [#232693](https://github.com/openclaw/openclaw/pull/232693) fix(agents): escape TOML control characters in inline config overrides
- [#234988](https://github.com/openclaw/openclaw/pull/234988) feat(onnx): export GLiClass Instruct models without Python
- [#235027](https://github.com/openclaw/openclaw/pull/235027) fix: report a logged-out secondary account in channel health
- [#235026](https://github.com/openclaw/openclaw/pull/235026) fix: keep longer file reads on workers with large model context windows
- [#234979](https://github.com/openclaw/openclaw/pull/234979) fix: keep long chats replying when their saved history gets large
- [#234292](https://github.com/openclaw/openclaw/pull/234292) docs(tui): clarify how much history the TUI can load
- [#234914](https://github.com/openclaw/openclaw/pull/234914) fix: stop listing bundle commands under a name a plugin command runs
- [#234910](https://github.com/openclaw/openclaw/pull/234910) docs: list which channels support each streaming preview setting
- [#234666](https://github.com/openclaw/openclaw/pull/234666) fix(test): keep Solid lint cleanup from breaking worker scheduling tests
- [#234996](https://github.com/openclaw/openclaw/pull/234996) improve: distinguish ClawHub install offers from requested updates
- [#234985](https://github.com/openclaw/openclaw/pull/234985) refactor(dev): run the Linux X11 proof fixture without Python
- [#234882](https://github.com/openclaw/openclaw/pull/234882) fix: inherit X polling intervals without changing event modes
- [#235019](https://github.com/openclaw/openclaw/pull/235019) test(gateway): wait for paired exits before grouping sender results
- [#235010](https://github.com/openclaw/openclaw/pull/235010) fix(ui): keep captions when recordings are unavailable
- [#235013](https://github.com/openclaw/openclaw/pull/235013) fix: tell same-name agents apart in Workboard filters
- [#234891](https://github.com/openclaw/openclaw/pull/234891) fix: keep Run now from failing right after a Gateway restart
- [#234931](https://github.com/openclaw/openclaw/pull/234931) fix(autoreview): keep large budgets from expiring immediately

#### 🐛 New Issues
- [#234659](https://github.com/openclaw/openclaw/issues/234659) [Bug]: Chat message after a run of phone alerts misses the prompt cache for the whole chat, because the chat's last cache marker is over 20 blocks back `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬5
- [#234705](https://github.com/openclaw/openclaw/issues/234705) [Feature]: Memory Fuse — a memory governor over six lenses, with semantic recall, the gradation layer, and Dreaming restored `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬5
- [#234951](https://github.com/openclaw/openclaw/issues/234951) Settings > Roles shows 0 roles when the page is opened directly or reloaded `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#234938](https://github.com/openclaw/openclaw/issues/234938) [Bug]: /reset leaves session at thinking=off despite model compat.defaultThinkingLevel=high; UI picker out of sync, slider off→on required to re-apply `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬4
- [#234954](https://github.com/openclaw/openclaw/issues/234954) [Bug]: tts.speak is subject to the 60s first-reply timeout — long webchat TTS reads close the socket with code 4000 "gateway first reply timeout" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#235023](https://github.com/openclaw/openclaw/issues/235023) [Bug]: Control UI silently drops image attachments with /btw and /side `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬3
- [#235038](https://github.com/openclaw/openclaw/issues/235038) [Bug]: Exec approvals fail closed with "Shared-state read scope is closing or closed" while the approvals store itself is healthy `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬3
- [#234657](https://github.com/openclaw/openclaw/issues/234657) [Bug]: automations.add rejects explicit exec/process selection with unrelated interactive MCP diagnostics `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬3
- [#235262](https://github.com/openclaw/openclaw/issues/235262) [Feature]: Apply Full access to a verified owner's turn without changing the session `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#235259](https://github.com/openclaw/openclaw/issues/235259) [Bug]: When a model provider's address cannot be reached, the error sends you to `openclaw logs`, but the log names neither the address nor the reason `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#235063](https://github.com/openclaw/openclaw/issues/235063) [Bug]: The first MCP tool call after a server restart can fail with a stale session ID `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#235005](https://github.com/openclaw/openclaw/issues/235005) [Bug]: Sandbox-generated files cannot be delivered through Telegram cron announcements, and message tool unavailable despite explicit permissions `bug` `no-stale` `bug:behavior` `P2` 💬2
- [#235058](https://github.com/openclaw/openclaw/issues/235058) [Bug]: Successful node-only npm update logs recovery instructions and the expected Gateway skip as ERROR `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#235057](https://github.com/openclaw/openclaw/issues/235057) [Bug]: config validate repeats one missing plugin path warning per distinct agent workspace `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#235112](https://github.com/openclaw/openclaw/issues/235112) Control UI: chat command and skill menus lag with large skill catalogs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#234986](https://github.com/openclaw/openclaw/issues/234986) [Bug]: A message that waits more than 5 minutes in queue shows up twice in Claude CLI chat history `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#235091](https://github.com/openclaw/openclaw/issues/235091) [Bug]: Chat says “The request took too long” for a plain AbortError with no timeout `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬2
- [#235105](https://github.com/openclaw/openclaw/issues/235105) [Bug]: Control UI reprocesses completed paragraphs after a less-than comparison in a streamed reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#235042](https://github.com/openclaw/openclaw/issues/235042) [Bug]: Codex dynamic tool watchdog ignores tools.exec.timeoutSec for non-node exec calls and falls back to hardcoded 90s (CODEX_DYNAMIC_TOOL_TIMEOUT_MS) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#235033](https://github.com/openclaw/openclaw/issues/235033) [Bug] Codex plugin hard-fails every turn when a bound thread's rollout file is missing (no auto-rotate, no repair path) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬2
- [#234991](https://github.com/openclaw/openclaw/issues/234991) [Bug]: Control UI read-aloud throws "TypeError: e is not a string" in speech-playback queue and never sends tts.speak; /control-ui-config.json fetched without bearer (401) after gateway restart `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬2
- [#234650](https://github.com/openclaw/openclaw/issues/234650) [Bug]: cannot start gateway after openclaw update `bug` `bug:crash` `P2` `clawsweeper:needs-info` 💬2
- [#234892](https://github.com/openclaw/openclaw/issues/234892) Knip reports Android snooze diagnostics as unused `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#234806](https://github.com/openclaw/openclaw/issues/234806) [Bug]: Model-serialized text tool calls escape recovery when thinking blocks present; serialized text also renders as assistant prose `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-live-repro` 💬2
- [#234843](https://github.com/openclaw/openclaw/issues/234843) [Bug]: exec in a Docker or Podman sandbox puts the Gateway's PATH ahead of the container's, so commands can run the wrong tool version `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#234541](https://github.com/openclaw/openclaw/issues/234541) [Bug]: Android opens a chat at old messages, then jumps to the newest `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#234812](https://github.com/openclaw/openclaw/issues/234812) Feature request: arm a revision-bound rollback before a channel-affecting config.patch takes effect `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#234635](https://github.com/openclaw/openclaw/issues/234635) Issue on docs 💬2
- [#234616](https://github.com/openclaw/openclaw/issues/234616) [Bug]: Bun trigger-handling fails before checking native auth profile overrides `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#235301](https://github.com/openclaw/openclaw/issues/235301) [Docs Bug]: Markdown example links the period and misses the first letter of “docs” `bug` `docs` `clawsweeper:intake:docs` 💬1
- [#235304](https://github.com/openclaw/openclaw/issues/235304) [fw10] Running "openclaw onboard" again and skipping AI says "Connect AI before opening chat" on a working install `clawsweeper:intake:bug` 💬1
- [#235307](https://github.com/openclaw/openclaw/issues/235307) [fw10] Quick start doesn't mention the license, or what OpenClaw sends by default `clawsweeper:intake:docs` 💬1
- [#235308](https://github.com/openclaw/openclaw/issues/235308) [Bug]: sessions.create({ fork: true, forkFrom: "last-completed" }) OOM-kills the 512 MB SQLite worker on compacted large parent transcripts, taking down concurrent turns 💬1
- [#235306](https://github.com/openclaw/openclaw/issues/235306) [fw10] Over SSH, setup waits five minutes for a browser, then opens the terminal chat without having said it would 💬1
- [#235305](https://github.com/openclaw/openclaw/issues/235305) [fw10] Setup asks "Keep OpenClaw running in the background?" without saying that this installs the Gateway service `clawsweeper:intake:feature` 💬1
- [#235225](https://github.com/openclaw/openclaw/issues/235225) fix(ai): truncated provider error snippets emit U+FFFD when UTF-8 spans the 8 KiB cap `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235300](https://github.com/openclaw/openclaw/issues/235300) [Bug]: [Windows] Each `claude auth status` probe blocks the Gateway main thread for about 2.2 s `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#235185](https://github.com/openclaw/openclaw/issues/235185) [fw10] Raspberry Pi guide: "openclaw onboard" fails with "command not found" right after the install step `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235294](https://github.com/openclaw/openclaw/issues/235294) Control UI timing E2E can select the previous chat composer `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#235281](https://github.com/openclaw/openclaw/issues/235281) [Bug]: Reloading chat during tool use can split one reply across two agent avatars `P3` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#235272](https://github.com/openclaw/openclaw/issues/235272) [Bug]: Queued Control UI messages are lost when the browser closes before the Gateway returns `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#235275](https://github.com/openclaw/openclaw/issues/235275) openclaw infer tts status accepts malformed Gateway tts.status replies without failing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234547](https://github.com/openclaw/openclaw/issues/234547) [Bug]: iPhone shows a Claude CLI agent's progress notes twice when you return to its chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235274](https://github.com/openclaw/openclaw/issues/235274) [Bug]: openclaw agent gets no answer after a chat's queue stops, until someone sends a chat message (2026.12.24-beta.3) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235270](https://github.com/openclaw/openclaw/issues/235270) [Bug]: node install --force suggests the wrong config path when the node service uses a relative one (2026.12.24-beta.3) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235264](https://github.com/openclaw/openclaw/issues/235264) [Docs Bug]: The Control UI pairing page says an unapproved browser shows `disconnected (1008): pairing required`, but the UI shows "Approve this browser" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235252](https://github.com/openclaw/openclaw/issues/235252) Mobile Control UI keeps the old chat name after reconnecting until the session drawer opens `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235260](https://github.com/openclaw/openclaw/issues/235260) [Bug]: Personal theme mode control does not switch modes in LibreWolf `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:ux-friction` 💬1
- [#235256](https://github.com/openclaw/openclaw/issues/235256) [Bug]: openclaw id reset without --yes on non-interactive stdin prints the prompt then fails with a generic CLI error `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235253](https://github.com/openclaw/openclaw/issues/235253) [Bug]: After `openclaw update`, `openclaw gateway run` with an invalid config no longer exits with code 78: it prints the error and starts again, for ever `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235244](https://github.com/openclaw/openclaw/issues/235244) [Bug]: `openclaw plugins uninstall` reports the plugin's directory removed but leaves a 60 MB copy after a `--force` reinstall `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#235181](https://github.com/openclaw/openclaw/issues/235181) openclaw hooks report commands leak raw TypeError on malformed Gateway hooks.status replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235239](https://github.com/openclaw/openclaw/issues/235239) Git wrapper integration test stops before checking partial-clone fetches `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235235](https://github.com/openclaw/openclaw/issues/235235) iOS: returning to the app on a slow connection delays new chats in the sidebar `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235221](https://github.com/openclaw/openclaw/issues/235221) Claude CLI loses the first turn when the OpenClaw MCP connection fails during startup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235229](https://github.com/openclaw/openclaw/issues/235229) [Bug]: openclaw --profile work doctor retained-model warnings drop --profile from the retry command `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235009](https://github.com/openclaw/openclaw/issues/235009) [Bug]: iOS chat shows raw [chat.history omitted: message too large] for a rejected oversized node_exec call `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235220](https://github.com/openclaw/openclaw/issues/235220) [Bug]: video_generate completion never wakes requester when generated-media Slack upload dead-letters (too-large); retries self-collide `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#235214](https://github.com/openclaw/openclaw/issues/235214) [Bug]: Chat can repeat streamed text and lose the selection when a tool starts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#235218](https://github.com/openclaw/openclaw/issues/235218) [Bug]: Workboard loses an unsent Activity note when the Control UI reconnects `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235217](https://github.com/openclaw/openclaw/issues/235217) computer tool: coordinate actions always fail on claude-cli runtime ("no screenshot of this computer has been taken yet") `P2` `impact:session-state` 💬1
- [#235035](https://github.com/openclaw/openclaw/issues/235035) [Bug]: A read-only agent gets the same log warning about 11 times per message, and it advises to add write access `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235200](https://github.com/openclaw/openclaw/issues/235200) Hidden subagent audit records lose the parent execution `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235164](https://github.com/openclaw/openclaw/issues/235164) [Bug]: Android app waits several seconds to reconnect after traffic moves from stalled Wi-Fi to mobile data `bug` `app: android` `no-stale` `P2` 💬1
- [#235006](https://github.com/openclaw/openclaw/issues/235006) CLI: openclaw templates add --dry-run --json exits 1 with empty stdout when MCP config cannot be read `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235189](https://github.com/openclaw/openclaw/issues/235189) [Feature]: Enforce workspace-only file access for restricted Antigravity chats via ACPX `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#235188](https://github.com/openclaw/openclaw/issues/235188) [fw10] Agent says its new name is saved, but only IDENTITY.md changes and the status line still says "Molty" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#235177](https://github.com/openclaw/openclaw/issues/235177) [Bug]: Web chat drops the selected quote when sending /new with a question `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235140](https://github.com/openclaw/openclaw/issues/235140) macOS Dashboard reconnect test can count an extra socket `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235128](https://github.com/openclaw/openclaw/issues/235128) check-dependencies fails on main and on unrelated pull requests `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234895](https://github.com/openclaw/openclaw/issues/234895) [Bug]: path set can append a JSONL record that makes the entire file unreadable by OC Path `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235167](https://github.com/openclaw/openclaw/issues/235167) macOS CI package-script validation fails on main `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235170](https://github.com/openclaw/openclaw/issues/235170) [Bug]: A delegated agent can miss a finished command when it waits for a helper `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235171](https://github.com/openclaw/openclaw/issues/235171) [Bug]: openclaw id unlink without --yes on non-interactive stdin prints the prompt then fails with a generic CLI error `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235162](https://github.com/openclaw/openclaw/issues/235162) [Bug]: Web chat drops quoted replies when sending /btw or /side questions `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#234969](https://github.com/openclaw/openclaw/issues/234969) cli: infer video describe falls back to generic error when provider is missing or disabled `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235151](https://github.com/openclaw/openclaw/issues/235151) Avoid repeated native PR review setup and dependency preparation `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#235126](https://github.com/openclaw/openclaw/issues/235126) Side questions lose file text and quoted replies with /btw and /side `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235159](https://github.com/openclaw/openclaw/issues/235159) Web Chat drops the reply quote when you type a local command `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235155](https://github.com/openclaw/openclaw/issues/235155) [Bug]: Command and script cron output announced into an existing chat is replayed to the model as its own message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#235153](https://github.com/openclaw/openclaw/issues/235153) [Bug]: Android chat text jumps when attached images first load `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#235144](https://github.com/openclaw/openclaw/issues/235144) Chat pauses when switching between large Markdown previews in Files `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235137](https://github.com/openclaw/openclaw/issues/235137) Cold git show repeats shared-clone configuration lookup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235134](https://github.com/openclaw/openclaw/issues/235134) [Bug]: Doctor project clone shape hints omit the selected profile or container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235121](https://github.com/openclaw/openclaw/issues/235121) Web chat leaves files behind when sending a question with /btw or /side `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#235117](https://github.com/openclaw/openclaw/issues/235117) openclaw automations scratch accepts malformed Gateway cron.scratch.get replies without failing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235107](https://github.com/openclaw/openclaw/issues/235107) [Bug]: Pressing End in a long Control UI chat can take several seconds to show the latest message `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#235102](https://github.com/openclaw/openclaw/issues/235102) [Bug]: Numbered lists are renumbered in channel messages, so option 27 shows as 3 `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234905](https://github.com/openclaw/openclaw/issues/234905) Remove the Python requirement from first-party tooling and images `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#235062](https://github.com/openclaw/openclaw/issues/235062) [Bug]: Android can show a different emoji in a tool preview after reopening a chat `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#235098](https://github.com/openclaw/openclaw/issues/235098) [Bug]: Android repeats shared text when reopening an edited draft from Recents `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234491](https://github.com/openclaw/openclaw/issues/234491) A delegated agent can stop waiting for its helpers when its own command finishes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235085](https://github.com/openclaw/openclaw/issues/235085) [Bug]: Toggling one file in a large session diff slows down Changes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234934](https://github.com/openclaw/openclaw/issues/234934) CLI: sessions export-trajectories --status accepts malformed Gateway status replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235084](https://github.com/openclaw/openclaw/issues/235084) [Feature]: Handle blank CLI option values in one place `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235077](https://github.com/openclaw/openclaw/issues/235077) ONNX GLiClass exporter fails typed lint on main `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235080](https://github.com/openclaw/openclaw/issues/235080) [Bug]: Opening agent files after a restart stalls other Gateway clients `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#235076](https://github.com/openclaw/openclaw/issues/235076) Subagent stays running and the parent misses its reply after the disk fills up `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234741](https://github.com/openclaw/openclaw/issues/234741) system event reports success when Gateway wake response lacks a boolean ok field `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235083](https://github.com/openclaw/openclaw/issues/235083) [Bug]: Custom Responses endpoints receive Chat Completions audio instead of audio_url `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234767](https://github.com/openclaw/openclaw/issues/234767) [Bug]: Workboard lifecycle treats ordinary turn end (run settle ok) as card completion - running card flips to review mid-task despite live claim `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235039](https://github.com/openclaw/openclaw/issues/235039) iPad chat shows a different avatar beside replies than in the header `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235067](https://github.com/openclaw/openclaw/issues/235067) CLI: openclaw health accepts malformed Gateway replies without a sessions.recent array `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234711](https://github.com/openclaw/openclaw/issues/234711) [Bug]: installer exits with bare 'Missing downloader (curl or wget required)' and no next step `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234922](https://github.com/openclaw/openclaw/issues/234922) [Bug]: host=node exec with nonInteractiveApproval denies with approval_required before running auto-review `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#235045](https://github.com/openclaw/openclaw/issues/235045) decodeDataUrl counts base64 line breaks toward maxBytes size limit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234926](https://github.com/openclaw/openclaw/issues/234926) [Bug]: Repeated searches for idle sessions slow down on large session lists `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234678](https://github.com/openclaw/openclaw/issues/234678) [Bug]: install-cli.sh --node-only exits with bare 'Missing required binary: tar' and no next step `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234960](https://github.com/openclaw/openclaw/issues/234960) [Bug]: 2026.12.22: sandboxed agents cannot read skills outside their workspace (listed at /agent/skills/<name> but missing in the container; skills.read fails with an empty error) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#234887](https://github.com/openclaw/openclaw/issues/234887) CLI: openclaw users list reports empty or malformed output when users.list omits profiles array `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234531](https://github.com/openclaw/openclaw/issues/234531) iOS: A failed attachment sends extra typing updates while previewing a previous message `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234833](https://github.com/openclaw/openclaw/issues/234833) claude-cli on Windows: model-discovery probe is SIGKILLed right after initialize, killing Claude Code mid-OAuth-refresh and wiping the native login `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#235030](https://github.com/openclaw/openclaw/issues/235030) [Feature]: Make the Control UI terminal 16 MiB upload limit configurable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235032](https://github.com/openclaw/openclaw/issues/235032) [Bug]: After /new or a daily reset, each reply in a long chat can still wait 1 to 2 seconds while the old history is read again `P2` `impact:other` 💬1
- [#235018](https://github.com/openclaw/openclaw/issues/235018) Shared agent-exec memory.high equals the sampler budget, so one session can stall every exec before memory-limit fires `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#235016](https://github.com/openclaw/openclaw/issues/235016) [Bug]: An immediate MCP tool call fails while OpenClaw replaces an expired Streamable HTTP session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235014](https://github.com/openclaw/openclaw/issues/235014) [Bug]: Automation owners cannot save prompt edits or recover jobs bound to the built-in Gateway account `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234593](https://github.com/openclaw/openclaw/issues/234593) openclaw nodes camera snap and clip silently ignore explicit blank --device-id and capture from the default camera `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#235001](https://github.com/openclaw/openclaw/issues/235001) Scheduled dependency check reports a used Knip export as unused `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234948](https://github.com/openclaw/openclaw/issues/234948) Provider usage reset countdown differs between Control UI panel and CLI (future direction) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234989](https://github.com/openclaw/openclaw/issues/234989) [Bug]: A chat can stay stuck for 20 minutes after a queued background reply stalls before starting `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#234854](https://github.com/openclaw/openclaw/issues/234854) Scheduled Knip check treats the agent selection retention command as unused `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234484](https://github.com/openclaw/openclaw/issues/234484) [Bug]: Configured plugin load path repair hint omits the active --profile / --container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#234976](https://github.com/openclaw/openclaw/issues/234976) Control UI startup document exceeds the gzip limit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#234971](https://github.com/openclaw/openclaw/issues/234971) Knip reports an unused OpenShell workspace-root export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234957](https://github.com/openclaw/openclaw/issues/234957) Memory session scheduling test can count two passes at the retry deadline `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#234945](https://github.com/openclaw/openclaw/issues/234945) [Bug]: After a Gateway crash, a subagent result the parent already read is marked discarded, with a note that it was not delivered `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234946](https://github.com/openclaw/openclaw/issues/234946) [Feature]: Complete skills and agent names in the TUI and highlight chat references `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234924](https://github.com/openclaw/openclaw/issues/234924) System Agent first-run smoke rejects the supported Claude CLI default `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234923](https://github.com/openclaw/openclaw/issues/234923) [Bug]: Saved transcript size forces cold compaction and can leave a working chat unable to reply `bug` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#234907](https://github.com/openclaw/openclaw/issues/234907) Gateway test intermittently sees only one queued background result `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234903](https://github.com/openclaw/openclaw/issues/234903) CLI installer PATH handoff test depends on the runner's Bash login profile `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234614](https://github.com/openclaw/openclaw/issues/234614) openclaw directory peers list and groups list silently return unfiltered results when --query is explicitly blank `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234718](https://github.com/openclaw/openclaw/issues/234718) [Docs Bug]: Troubleshooting's "Exec suddenly asks for approval" uses `tools.exec.security` / `tools.exec.ask`, which Doctor moves to `tools.exec.mode` and `config set` then rejects; "Check the tool profile" lists commands that never show it `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#234858](https://github.com/openclaw/openclaw/issues/234858) Feature: optional retention policy for agent-scoped codex-home/sessions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234857](https://github.com/openclaw/openclaw/issues/234857) Feature: configurable recencyHalfLifeDays and evergreen non-decaying paths in memory-core `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234852](https://github.com/openclaw/openclaw/issues/234852) CLI: infer tts providers --gateway treats malformed Gateway replies as an empty provider list `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234847](https://github.com/openclaw/openclaw/issues/234847) Supported cleanup for a committed prepared-release rollback set `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234835](https://github.com/openclaw/openclaw/issues/234835) Chat position rail check intermittently stays on the jump target `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#234839](https://github.com/openclaw/openclaw/issues/234839) Discord RestScheduler reverses HTTP 429 retry order and starves shorter cross-bucket drain waits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234708](https://github.com/openclaw/openclaw/issues/234708) backup verify and backup restore report success for archives whose manifest declares zero assets `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234830](https://github.com/openclaw/openclaw/issues/234830) [Feature]: Show typing on turns woken by a finished background command `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#234819](https://github.com/openclaw/openclaw/issues/234819) [Bug]: Doctor archive read-cache repair hint drops the selected profile or container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234823](https://github.com/openclaw/openclaw/issues/234823) [Bug]: Doctor legacy model migration hint drops the selected profile or container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234821](https://github.com/openclaw/openclaw/issues/234821) [Bug]: Doctor retired workspaces state repair hint drops the selected profile or container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234818](https://github.com/openclaw/openclaw/issues/234818) [Feature]: Hide automation-only report threads in the sidebar until a person replies `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234780](https://github.com/openclaw/openclaw/issues/234780) [Bug]: Browser downloads always fail when an attach-only CDP browser does not share the Gateway's filesystem (remote Chrome over SSH, snap Chromium) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234807](https://github.com/openclaw/openclaw/issues/234807) [Bug]: Docker sandbox containers cannot exec on AppArmor-confined docker hosts — hardcoded `--security-opt no-new-privileges` (fresh report per #43996 closure note) `security` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#234772](https://github.com/openclaw/openclaw/issues/234772) [Bug]: extended-stable 2026.11.35 still rejects image-generation models in mediaModels (fix #210994 not backported), refusing updates at candidate admission `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#234785](https://github.com/openclaw/openclaw/issues/234785) [Feature]: A task list the user can see `clawsweeper:bulk-filed` 💬1
- [#234786](https://github.com/openclaw/openclaw/issues/234786) [Feature]: A "working" line in the chat while the agent is busy `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234790](https://github.com/openclaw/openclaw/issues/234790) [Feature]: Save long command output to a file automatically `clawsweeper:bulk-filed` 💬1
- [#234791](https://github.com/openclaw/openclaw/issues/234791) [Feature]: Tell the agent when a waiting message was cancelled `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234788](https://github.com/openclaw/openclaw/issues/234788) [Feature]: Say when the chat was compacted `clawsweeper:bulk-filed` 💬1
- [#234789](https://github.com/openclaw/openclaw/issues/234789) [Feature]: Let the agent check what the chat window shows `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234784](https://github.com/openclaw/openclaw/issues/234784) [Feature]: Edit or replace a message I already sent `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234792](https://github.com/openclaw/openclaw/issues/234792) [Bug]: The newest workspace rules in AGENTS.md are cut off at session start, so the agent forgets them `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234787](https://github.com/openclaw/openclaw/issues/234787) [Feature]: Tell the user when the agent stops without a reply `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234781](https://github.com/openclaw/openclaw/issues/234781) Telegram topic reactions stop working after a wake, restart, or subagent reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234773](https://github.com/openclaw/openclaw/issues/234773) Bug: MiniMax usage always shows "100% left": fetcher calls a deprecated endpoint `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234619](https://github.com/openclaw/openclaw/issues/234619) [Bug]: install.sh gives no next step when Git package-manager detection fails `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234692](https://github.com/openclaw/openclaw/issues/234692) CLI: openclaw message timeout accepts conflicting --duration-min and --until flags `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234734](https://github.com/openclaw/openclaw/issues/234734) Scheduled dependency check fails on a Mattermost setup export `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234764](https://github.com/openclaw/openclaw/issues/234764) [Bug]: parseMentionPrefixOrAtUserTarget rejects mixed-case user:/channel:/discord:/slack: prefixes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234762](https://github.com/openclaw/openclaw/issues/234762) config paths printed for empty or whitespace-only keys cannot be parsed back `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234723](https://github.com/openclaw/openclaw/issues/234723) [Bug]: Implicit idle reset rotates lifecycleRevision without rebinding acp_sessions, so a persistent ACP session fails with "ACP metadata is missing" `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234744](https://github.com/openclaw/openclaw/issues/234744) [Feature]: Cap total subagent launches across one task `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234746](https://github.com/openclaw/openclaw/issues/234746) [Feature]: Limit simultaneous subagents across one task tree `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234748](https://github.com/openclaw/openclaw/issues/234748) [Bug]: --profile work update recovery hint omits the selected profile `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234721](https://github.com/openclaw/openclaw/issues/234721) Systemd account lookup deadline test fails intermittently on busy CI runners `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234732](https://github.com/openclaw/openclaw/issues/234732) Feature request: supervised handoff for an approved plugin maintenance plan `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234724](https://github.com/openclaw/openclaw/issues/234724) [Bug]: Scheduled automations fail permanently after host sleep interrupts model runtime recovery `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234715](https://github.com/openclaw/openclaw/issues/234715) [Docs Bug]: No Android counterpart to the ios-e2e maintainer skill `bug` `docs` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#234628](https://github.com/openclaw/openclaw/issues/234628) [Bug]: OpenClaw ID can't publish or add devices after the computer's clock was ahead `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234642](https://github.com/openclaw/openclaw/issues/234642) openclaw logs silently falls back to local log files when --url is explicitly blank `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234640](https://github.com/openclaw/openclaw/issues/234640) Knip fails on unused Remote access exports `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234699](https://github.com/openclaw/openclaw/issues/234699) [Feature]: mcp-events: support servers that advertise events via `initialize` (pre-2026-07-28) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234693](https://github.com/openclaw/openclaw/issues/234693) [Bug]: Invalid-config Fix/Inspect and status recovery hints omit the explicit --profile default `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234682](https://github.com/openclaw/openclaw/issues/234682) [Bug]: Android chat omits Copy code button for short fenced code blocks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234668](https://github.com/openclaw/openclaw/issues/234668) [Feature]: Leave a short notice in the Matrix chat when an approval card expires `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234672](https://github.com/openclaw/openclaw/issues/234672) Track remote origin of paired-computer commands for reset and unlink `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234637](https://github.com/openclaw/openclaw/issues/234637) [Feature]: Tell chat apps which saved message each part of a live answer belongs to `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234658](https://github.com/openclaw/openclaw/issues/234658) [Bug]: install-cli gives no next step when Node download verification fails `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234653](https://github.com/openclaw/openclaw/issues/234653) [Bug]: install.sh gives no next step when pnpm provisioning fails `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234647](https://github.com/openclaw/openclaw/issues/234647) Warm chat reload visibility test flakes in WebKit `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234651](https://github.com/openclaw/openclaw/issues/234651) Hourly CI admission test selects the manual ARM64 sandbox job `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#234644](https://github.com/openclaw/openclaw/issues/234644) [Bug]: install-cli.sh exits silently with no next step when pnpm provisioning fails during a git install `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234632](https://github.com/openclaw/openclaw/issues/234632) [Bug]: resolveHttpContentEncodings gives omitted identity q=1, overriding weighted Accept-Encoding compression `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234625](https://github.com/openclaw/openclaw/issues/234625) Knip reports the Testbox shell helper as unused `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234622](https://github.com/openclaw/openclaw/issues/234622) [Bug]: ClickClack rejects the cc: and clickclack: target prefixes it declares itself `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#235310](https://github.com/openclaw/openclaw/issues/235310) [Bug]: Android keeps retrying the old IP address of a discovered Gateway
- [#235309](https://github.com/openclaw/openclaw/issues/235309) [Bug]: screen tool cannot focus sessions from a browser Talk consult turn, or another agent's session

#### 🔒 Closed Issues
- [#204701](https://github.com/openclaw/openclaw/issues/204701) backup git create: configurable git timeout + table-level exclusions (hardcoded 120s GIT_TIMEOUT_MS causes recurring scheduled-backup failures)
- [#202954](https://github.com/openclaw/openclaw/issues/202954) [Bug]: auto-update campaign re-fails every ~2h with managed-service-stop-failed ("Gateway process changed during maintenance drain") on stable systemd user install; one dual-PID gateway cgroup observed
- [#203476](https://github.com/openclaw/openclaw/issues/203476) [Bug]: Browser extension creates a new saved "OpenClaw" tab group on every job (Brave/Chrome saved tab groups)
- [#203326](https://github.com/openclaw/openclaw/issues/203326) [Bug]: Talk realtime consults fail with "No route-compatible authentication source is configured for openai" when OpenAI is only available via Codex subscription OAuth
- [#203191](https://github.com/openclaw/openclaw/issues/203191) [Bug]: iOS app dream diary (Traumtagebuch) text does not wrap or scroll horizontally, cutting off text
- [#205076](https://github.com/openclaw/openclaw/issues/205076) [Bug]: Scheduled jobs stop doing work and repeatedly send errors when one OpenAI account hits its quota
- [#204769](https://github.com/openclaw/openclaw/issues/204769) [Bug]: doctor --lint --all reports a false core/doctor/device-pairing "Client credential migration is incomplete or stale" (reads the isolated state snapshot)
- [#204682](https://github.com/openclaw/openclaw/issues/204682) [Bug]: Automatic goal continuation never fires on the `openclaw` harness — `continuationTurns` stays 0 across four sessions
- [#204197](https://github.com/openclaw/openclaw/issues/204197) [Bug]: Codex supervision read cannot narrow completed-result recovery before dynamic output truncation
- [#204150](https://github.com/openclaw/openclaw/issues/204150) [Bug]: doctor --fix can never remove retained update runtimes: the process census counts doctor's own child processes as holders (macOS, 2026.11.7)
- [#204076](https://github.com/openclaw/openclaw/issues/204076) Loop detectors are structurally blind to "distinct side effect per call" loops — cron agentTurn delivered 8 unwanted Telegram cards in 26 minutes despite warnings and working content dedupe
- [#204014](https://github.com/openclaw/openclaw/issues/204014) Update failure: package-update (2026.11.1)
- [#205064](https://github.com/openclaw/openclaw/issues/205064) [Feature]: Configurable resolution/quality for computer-tool screenshots (hard-coded 1280 px / JPEG 0.85 cap)
- [#204744](https://github.com/openclaw/openclaw/issues/204744) Per-turn chat-send overhead: snapshot phase bimodal (2-35 ms vs ~1.2 s), plus 360 ms of Docker chatter per turn
- [#204523](https://github.com/openclaw/openclaw/issues/204523) [Feature]: User-facing document knowledge base with RAG retrieval
- [#204233](https://github.com/openclaw/openclaw/issues/204233) Windows: gateway install --force leaves a logon task pointed at a missing openclaw-gateway-recovery.exe
- [#203913](https://github.com/openclaw/openclaw/issues/203913) Update failure: [redacted-command] (2026.11.6)
- [#203776](https://github.com/openclaw/openclaw/issues/203776) [Bug]: Codex Doctor refuses sidecar migration when plugin state changes
- [#203775](https://github.com/openclaw/openclaw/issues/203775) [Feature]: Focus Week 5: a desktop lobster on macOS that shows what your agents are doing
- [#203473](https://github.com/openclaw/openclaw/issues/203473) [Bug]: Secrets egress proxy stalls chunked HTTP responses after 64 KiB
- [#202264](https://github.com/openclaw/openclaw/issues/202264) Update failure: invalid-config (2026.11.2)
- [#202121](https://github.com/openclaw/openclaw/issues/202121) Update failure: candidate-doctor (2026.11.4)
- [#202079](https://github.com/openclaw/openclaw/issues/202079) Update failure: package-update (2026.11.1)
- [#204968](https://github.com/openclaw/openclaw/issues/204968) Doctor keeps reporting historical_transcript_deferred for archive-tier copies that no longer exist (2026.11.8), with no way to acknowledge them
- [#204941](https://github.com/openclaw/openclaw/issues/204941) Update failure: package-update (2026.11.1)
- [#204897](https://github.com/openclaw/openclaw/issues/204897) [Bug]: Sign in with ChatGPT requests from isolated cron runs fall back for minutes after Gateway startup (OAUTH_PROVIDER_CONFIGURED_UNAVAILABLE, fallback reason=unknown)
- [#204895](https://github.com/openclaw/openclaw/issues/204895) [Feature]: Google Cloud Storage provider for storage locations (`gcs`)
- [#204839](https://github.com/openclaw/openclaw/issues/204839) [Bug]: Codex follow-ups fail while workers hold a thread with a symlinked home
- [#204771](https://github.com/openclaw/openclaw/issues/204771) [Bug]: Tool-call argument buffer overflow (256KB, OpenAI-completions transport) is misclassified as context overflow, surfacing misleading auto-compaction-failure message
- [#204681](https://github.com/openclaw/openclaw/issues/204681) Update failure: package-backup-retention (2026.11.8)
- [#204614](https://github.com/openclaw/openclaw/issues/204614) [Feature]: Localize browser Web Push notification text (hardcoded English)
- [#204612](https://github.com/openclaw/openclaw/issues/204612) database port --rollback fails with OWNER_UNAVAILABLE after a completed port (state sqlite replaced by anchor stub)
- [#204309](https://github.com/openclaw/openclaw/issues/204309) Update leaves .openclaw.package-backup-*.databases snapshots (7 GB each) forever; update.cleanup does not cover them
- [#204307](https://github.com/openclaw/openclaw/issues/204307) [Feature]: Add GitHub Copilot as a native image-generation provider
- [#204213](https://github.com/openclaw/openclaw/issues/204213) [Feature]: Codex supervision needs owner-guarded existing-native-client-only recovery
- [#234938](https://github.com/openclaw/openclaw/issues/234938) [Bug]: /reset leaves session at thinking=off despite model compat.defaultThinkingLevel=high; UI picker out of sync, slider off→on required to re-apply
- [#204079](https://github.com/openclaw/openclaw/issues/204079) Update failure: package-update (2026.11.1)
- [#203886](https://github.com/openclaw/openclaw/issues/203886) [Bug]: New-session microphone starts dictation instead of voice conversation
- [#203566](https://github.com/openclaw/openclaw/issues/203566) Make the outbound media staging TTL configurable (allow keeping staged files)
- [#203393](https://github.com/openclaw/openclaw/issues/203393) Update failure: package-update (2026.11.1)
- [#203390](https://github.com/openclaw/openclaw/issues/203390) Update finalization can abandon silently with no owner-facing alert (gateway serves new build while update run is recorded abandoned)
- [#201521](https://github.com/openclaw/openclaw/issues/201521) Sessions sidebar UX: hidden Home-linked dashboard sessions, sticky agent roster, missing "All owners" (2026.11.5)
- [#203333](https://github.com/openclaw/openclaw/issues/203333) OpenClaw update failure - 2026.10.3 to 2026.11.6
- [#203286](https://github.com/openclaw/openclaw/issues/203286) Update failure: package-update (2026.11.2)
- [#203200](https://github.com/openclaw/openclaw/issues/203200) Update failure: gateway-stop-unverified (2026.11.5)
- [#203179](https://github.com/openclaw/openclaw/issues/203179) [Bug]: session_status reports API-key auth after switching a Codex subscription session to GPT-6.2 Astra
- [#203153](https://github.com/openclaw/openclaw/issues/203153) Update failure: package-update (2026.11.1)
- [#203059](https://github.com/openclaw/openclaw/issues/203059) Update failure: invalid-config (2026.10.4)
- [#203021](https://github.com/openclaw/openclaw/issues/203021) [Bug]: Skill Workshop background experience review always fails "Unknown model: openai_https/…" — catalog has no openai_https provider
- [#202888](https://github.com/openclaw/openclaw/issues/202888) Update failure: package-update (2026.11.1)
- [#202811](https://github.com/openclaw/openclaw/issues/202811) Update failure: candidate-doctor (2026.11.5)
- [#202642](https://github.com/openclaw/openclaw/issues/202642) Update failure: original-managed-service-compensation (2026.11.5)
- [#202633](https://github.com/openclaw/openclaw/issues/202633) Update failure: gateway-recovery-verification (2026.11.5)
- [#202611](https://github.com/openclaw/openclaw/issues/202611) Update failure: candidate-doctor (2026.11.3)
- [#202302](https://github.com/openclaw/openclaw/issues/202302) Update failure: candidate-doctor (2026.11.4)
- [#202228](https://github.com/openclaw/openclaw/issues/202228) Update failure: gateway-recovery-verification (2026.11.3)
- [#202151](https://github.com/openclaw/openclaw/issues/202151) [Feature]: Pick a new progress label each time a status starts (random from the pool, or a hook)
- [#202123](https://github.com/openclaw/openclaw/issues/202123) [Feature]: Use GPT-Live-1.1 with an OpenAI API key
- [#202034](https://github.com/openclaw/openclaw/issues/202034) [Bug]: doctor's session store owner restore command breaks for numeric agent IDs (value parsed as number)
- [#205038](https://github.com/openclaw/openclaw/issues/205038) [Docs/UX]: Surface local artifact format and SHA-256 contract before plugin activation approval
- [#205034](https://github.com/openclaw/openclaw/issues/205034) [Feature]: Durable owner-action blockers and notification coalescing across scheduled agent runs
- [#205031](https://github.com/openclaw/openclaw/issues/205031) Update failure: [redacted-command] (2026.9.4)
- [#204981](https://github.com/openclaw/openclaw/issues/204981) Update failure: global-install-failed (2026.9.4)
- [#204975](https://github.com/openclaw/openclaw/issues/204975) Update failure: gateway-recovery-verification (2026.10.7)
- [#204966](https://github.com/openclaw/openclaw/issues/204966) Provider usage: no Anthropic usage windows when Claude is authenticated via the claude-cli runtime
- [#204945](https://github.com/openclaw/openclaw/issues/204945) [Bug]: Codex supervision cannot locate threads in their originating history home
- [#204766](https://github.com/openclaw/openclaw/issues/204766) Startup safety refusal restarts the gateway in silence for hours (no alert, no surfaced exit)
- [#204708](https://github.com/openclaw/openclaw/issues/204708) Chat snapshot cache (IndexedDB) has no content-level invalidation → unresponsive Control UI tab after out-of-band transcript row deletion
- [#204680](https://github.com/openclaw/openclaw/issues/204680) [Feature]: Let plugins read Codex's default model
- [#204645](https://github.com/openclaw/openclaw/issues/204645) update_goal allows premature 'complete' and completed goals cannot be reopened
- [#204627](https://github.com/openclaw/openclaw/issues/204627) Update failure: gateway-recovery-verification (2026.10.4)
- [#204624](https://github.com/openclaw/openclaw/issues/204624) [Feature]: Configurable chat history window and automatic warming of recent conversations in the Control UI
- [#204565](https://github.com/openclaw/openclaw/issues/204565) [Feature]: Persistently opt out of automatic shell completion installation
- [#204560](https://github.com/openclaw/openclaw/issues/204560) Update failure: invalid-config (2026.11.7)
- [#204553](https://github.com/openclaw/openclaw/issues/204553) Slack: render Markdown lists as native rich_text_list blocks (nested bullets)
- [#204514](https://github.com/openclaw/openclaw/issues/204514) [Feature]: Per-edit checkpoints with undo for agent file changes
- [#204453](https://github.com/openclaw/openclaw/issues/204453) sessions.reset on sqlite-era stores deletes legacy sessions.json; portal plugin readers ENOENT-loop and the context gauge freezes
- [#204441](https://github.com/openclaw/openclaw/issues/204441) Update failure: update-recovery-pending (2026.11.5)
- [#204412](https://github.com/openclaw/openclaw/issues/204412) [Bug]: macOS place picker shows "No folders match your search." when a non-admin types an existing folder path in the other Unicode form
- [#204321](https://github.com/openclaw/openclaw/issues/204321) Update failure: package-update (2026.11.7)
- [#204317](https://github.com/openclaw/openclaw/issues/204317) [Bug]: Scheduled Telegram final delivered text-only while automatic TTS works for adjacent replies (2026.11.3)
- [#204294](https://github.com/openclaw/openclaw/issues/204294) [Feature]: Expose per-call evidence for host-prepared isolated completions
- [#204284](https://github.com/openclaw/openclaw/issues/204284) Update failure: requested (2026.11.6)
- [#204282](https://github.com/openclaw/openclaw/issues/204282) Update failure: requested (2026.11.6)
- [#204245](https://github.com/openclaw/openclaw/issues/204245) [Bug]: native Codex caller lacks registered recovery reader and tool-search access in searchable mode (2026.11.3)
- [#204242](https://github.com/openclaw/openclaw/issues/204242) Update failure: package-doctor (2026.11.4)
- [#204240](https://github.com/openclaw/openclaw/issues/204240) Update failure: global-install-failed (2026.9.4)
- [#204236](https://github.com/openclaw/openclaw/issues/204236) [Feature]: Say how big an oversized reply attachment was and what the limit is
- [#204218](https://github.com/openclaw/openclaw/issues/204218) Control UI: optionally send text messages already in the browser queue together
- [#235023](https://github.com/openclaw/openclaw/issues/235023) [Bug]: Control UI silently drops image attachments with /btw and /side
- [#204195](https://github.com/openclaw/openclaw/issues/204195) [Feature]: Add bf16.ai uncensored LLM provider plugin
- [#204185](https://github.com/openclaw/openclaw/issues/204185) Add Hungarian (hu) Control UI locale
- [#204147](https://github.com/openclaw/openclaw/issues/204147) [Bug]: plugins list tool drops Gateway generation and per-plugin runtime before budgeting
- [#204137](https://github.com/openclaw/openclaw/issues/204137) [Bug]: Transparent-background OpenAI images use gpt-image-1.5, which stops working on December 1, 2026
- [#204104](https://github.com/openclaw/openclaw/issues/204104) Control UI Browser panel: press-and-hold is sent as a single click, so "Press & Hold" bot checks can't be completed
- [#204100](https://github.com/openclaw/openclaw/issues/204100) Update failure: gateway-recovery-verification (2026.9.7)
- [#204058](https://github.com/openclaw/openclaw/issues/204058) Resume an existing managed session from a different local clone
- [#204041](https://github.com/openclaw/openclaw/issues/204041) [Feature]: `tts.speak` should read a reply in its agent's voice (optional `sessionKey`)
- [#204010](https://github.com/openclaw/openclaw/issues/204010) Denied exec approval fallback sends raw English status to the main session's external channel
- [#203997](https://github.com/openclaw/openclaw/issues/203997) acpx: per-session JSON transcript files grow unbounded (~2.3GB single session observed), no retention for ~/.openclaw/acpx/sessions and npm/projects dirs
- [#203996](https://github.com/openclaw/openclaw/issues/203996) backup create --verify exits 1 with "Could not determine whether backup files are SQLite databases" while gateway is serving
- [#203960](https://github.com/openclaw/openclaw/issues/203960) [Feature]: Control UI: focus the Home composer when opening the Home side panel with Cmd/Ctrl+Shift+H
- [#203939](https://github.com/openclaw/openclaw/issues/203939) [Bug]: node directory listing follows pages with no total budget
- [#203910](https://github.com/openclaw/openclaw/issues/203910) [Bug]: "Plugin preparation callback timed out" (hard-coded 15s) leaves large local plugins unregistered — no automatic retry
- [#203909](https://github.com/openclaw/openclaw/issues/203909) Investigate repeated plugin capability resolution during WebSocket reconnects (cache generation/invalidation)
- [#203906](https://github.com/openclaw/openclaw/issues/203906) MCP Apps widget never loads: sandbox-proxy-ready fires but sandbox-resource-loaded never arrives (2026.11.6, macOS)
- [#203905](https://github.com/openclaw/openclaw/issues/203905) memory-core: dreaming.enabled silently reverts to false on restart (job removed, not just disabled)
- [#203899](https://github.com/openclaw/openclaw/issues/203899) Update failure: package-doctor (2026.10.5)
- [#203890](https://github.com/openclaw/openclaw/issues/203890) Update failure: candidate-doctor (2026.9.8)
- [#203863](https://github.com/openclaw/openclaw/issues/203863) Update failure: reconcile:abandoned (2026.11.6)
- [#203837](https://github.com/openclaw/openclaw/issues/203837) Update failure: package-doctor (2026.10.1)
- [#203805](https://github.com/openclaw/openclaw/issues/203805) Update failure: package-update (2026.10.10)
- [#203785](https://github.com/openclaw/openclaw/issues/203785) [Feature]: Focus Week 5: verify and fix the open P0 issues on the first-run path
- [#203783](https://github.com/openclaw/openclaw/issues/203783) [Feature]: Focus Week 5: OpenClaw's agents know OpenClaw
- [#203614](https://github.com/openclaw/openclaw/issues/203614) Update failure: gateway-recovery-verification (2026.9.36)
- [#203550](https://github.com/openclaw/openclaw/issues/203550) [Bug]: skill_workshop proposal_apply returns applied receipts describing a byte-state the deployed file never carried
- [#203549](https://github.com/openclaw/openclaw/issues/203549) [Bug]: automation fires use the stale pre-edit payload when a fire races an in-flight edit
- [#203547](https://github.com/openclaw/openclaw/issues/203547) [Bug]: error-disabled automation jobs invisible in default list, no tombstone after delete, fail-closed delivery swallows reports silently
- [#203546](https://github.com/openclaw/openclaw/issues/203546) [Bug]: automations accept invalid code-trigger signatures at add time and then fail evals silently and forever
- [#203545](https://github.com/openclaw/openclaw/issues/203545) [Bug]: cleanup=delete leaves the deliverable's final reply permanently unreachable from the requesting agent
- [#203543](https://github.com/openclaw/openclaw/issues/203543) [Feature]: Scope Active Memory to exact session keys
- [#203480](https://github.com/openclaw/openclaw/issues/203480) [Feature]: Gateway heap recommendation should use the service cgroup limit (systemd MemoryMax), not the CLI process
- [#203405](https://github.com/openclaw/openclaw/issues/203405) [Bug]: claude-cli: a turn queued behind a fresh session's first turn starts a second fresh native session instead of resuming it
- [#203385](https://github.com/openclaw/openclaw/issues/203385) [Feature]: Show last inbound and outbound activity in Channels account details
- [#203378](https://github.com/openclaw/openclaw/issues/203378) Replayed inter-session messages should carry original sentAt/acceptedAt metadata
- [#203367](https://github.com/openclaw/openclaw/issues/203367) Update failure: update (2026.11.5)
- [#227285](https://github.com/openclaw/openclaw/issues/227285) memory-wiki: wiki get fails or returns wrong page for literal claim:-prefixed compiled claim IDs
- [#232051](https://github.com/openclaw/openclaw/issues/232051) [Bug]: Claude CLI chat history sends thinking signatures and empty thinking steps
- [#221812](https://github.com/openclaw/openclaw/issues/221812) Control UI: editing an enabled cron job resets consecutiveErrors and scheduleErrorCount
- [#203361](https://github.com/openclaw/openclaw/issues/203361) Isolated automations accumulate unbounded session windows, and an oversized automation history cannot be deleted (2026.11.6)
- [#203261](https://github.com/openclaw/openclaw/issues/203261) [Bug]: skill loader substitutes invocation arguments for literal $0/$1/$2 in SKILL.md body text — silently corrupts dollar amounts, regexes and code samples with no diagnostic
- [#203224](https://github.com/openclaw/openclaw/issues/203224) [Bug]: --skip-ui opens recovery chat after guided onboarding setup fails
- [#203219](https://github.com/openclaw/openclaw/issues/203219) Browser Talk returns 401 when an OAuth proxy rewrites Authorization
- [#203061](https://github.com/openclaw/openclaw/issues/203061) [Bug]: memory_search cuts every hit's snippet to 700 characters while the index stores chunks up to 1,600, so a fact in a chunk's second half is invisible to a consumer that reads only the snippet
- [#203051](https://github.com/openclaw/openclaw/issues/203051) [Bug]: Official Omarchy bar plugin repeatedly disconnects and leaves refresh or prompt acceptance unresolved
- [#202990](https://github.com/openclaw/openclaw/issues/202990) [Bug]: openclaw skills list ends with "passive skills refresh failed: worker task pool closed"
- [#202910](https://github.com/openclaw/openclaw/issues/202910) Realtime voice: consultPolicy "substantive" tells GPT-Live to call a tool it lacks (Voice Call) and is rejected by Discord
- [#202820](https://github.com/openclaw/openclaw/issues/202820) [Feature]: Filter automation run history by completion status
- [#202814](https://github.com/openclaw/openclaw/issues/202814) Memory import: allow choosing which Claude Code auto-memory collection(s) to import (the 2000-file cap counts every project)
- [#202804](https://github.com/openclaw/openclaw/issues/202804) [Feature]: Filter automation run history by time window
- [#202796](https://github.com/openclaw/openclaw/issues/202796) [Feature]: Copy a link to a saved automation from its action menu
- [#202787](https://github.com/openclaw/openclaw/issues/202787) [Feature]: List archived sessions from the CLI
- [#202779](https://github.com/openclaw/openclaw/issues/202779) [Feature]: Show what a backup contains in `openclaw backup verify`
- [#202728](https://github.com/openclaw/openclaw/issues/202728) [Bug]: Profile avatar upload silently does nothing in Control UI (2026.11.6); no users.setAvatar request sent
- [#202695](https://github.com/openclaw/openclaw/issues/202695) [Feature]: Tell saved model accounts apart: show the plan and let me rename them
- [#202665](https://github.com/openclaw/openclaw/issues/202665) Wide-area DNS discovery publishes an invalid label for long hostnames
- [#202662](https://github.com/openclaw/openclaw/issues/202662) llama-cpp discovery marks thinking models as non-reasoning when the template lacks reasoning_effort
- [#202638](https://github.com/openclaw/openclaw/issues/202638) [Bug]: Codex terminal view copies one character instead of the full link
- [#202635](https://github.com/openclaw/openclaw/issues/202635) [Bug]: Meme Maker PNG output ignores system Chromium on Linux
- [#202625](https://github.com/openclaw/openclaw/issues/202625) [Feature]: Allow pinning native Codex sessions
- [#202543](https://github.com/openclaw/openclaw/issues/202543) [Bug]: memory_search offers corpus=sessions to an agent that cannot search sessions, and its unavailable result's operator advice reaches the end user
- [#202498](https://github.com/openclaw/openclaw/issues/202498) [Feature]: Decision-model gate for replying to unmentioned group messages
- [#202457](https://github.com/openclaw/openclaw/issues/202457) Update failure: gateway-recovery-verification (2026.10.7)
- [#202413](https://github.com/openclaw/openclaw/issues/202413) Update failure: update (2026.11.5)
- [#202367](https://github.com/openclaw/openclaw/issues/202367) Update failure: update (2026.11.10-beta.1)
- [#202201](https://github.com/openclaw/openclaw/issues/202201) Gateway agent accepts unknown sessionId with createSessionIfMissing: false for CLI clients
- [#202179](https://github.com/openclaw/openclaw/issues/202179) Discord realtime voice on GA OpenAI models needs a Platform API key even when signed in with ChatGPT
- [#202165](https://github.com/openclaw/openclaw/issues/202165) Realtime voice token usage is never recorded in session usage or cost reports
- [#202163](https://github.com/openclaw/openclaw/issues/202163) [Feature]: Install guide for Control Plane
- [#202161](https://github.com/openclaw/openclaw/issues/202161) CLI-provider candidate in a cron agentTurn falls through to the OpenAI-completions stub (TypeError), masking the first-hop error
- [#226207](https://github.com/openclaw/openclaw/issues/226207) [Bug]: config set provider builder silently discards incompatible --provider-* flags
- [#202137](https://github.com/openclaw/openclaw/issues/202137) Feature: configurable retention for generated + received chat media (media/outgoing grows unbounded)
- [#202054](https://github.com/openclaw/openclaw/issues/202054) [Feature]: Discord should notify the chat when an agent run fails (errorPolicy parity with Telegram)
- [#202025](https://github.com/openclaw/openclaw/issues/202025) [Bug]: uninstall --all leaves the node host service (openclaw node install) registered
- [#202007](https://github.com/openclaw/openclaw/issues/202007) [Bug]: status and status --deep show a green "Plugin compatibility: none" without running the check
- [#202003](https://github.com/openclaw/openclaw/issues/202003) [Bug]: models auth login-github-copilot --yes still asks "Re-run login?" (default No), so the flag does nothing
- [#235058](https://github.com/openclaw/openclaw/issues/235058) [Bug]: Successful node-only npm update logs recovery instructions and the expected Gateway skip as ERROR
- [#235057](https://github.com/openclaw/openclaw/issues/235057) [Bug]: config validate repeats one missing plugin path warning per distinct agent workspace
- [#235112](https://github.com/openclaw/openclaw/issues/235112) Control UI: chat command and skill menus lag with large skill catalogs
- [#222625](https://github.com/openclaw/openclaw/issues/222625) Control UI should reuse a confirmed command list when opening another active chat
- [#234986](https://github.com/openclaw/openclaw/issues/234986) [Bug]: A message that waits more than 5 minutes in queue shows up twice in Claude CLI chat history
- [#235105](https://github.com/openclaw/openclaw/issues/235105) [Bug]: Control UI reprocesses completed paragraphs after a less-than comparison in a streamed reply
- [#231776](https://github.com/openclaw/openclaw/issues/231776) Control UI tests fail intermittently in checks-ui
- [#206624](https://github.com/openclaw/openclaw/issues/206624) [Bug]: macOS Talk drops voice directives with short voice names such as `nova` before they reach the Gateway
- [#234466](https://github.com/openclaw/openclaw/issues/234466) [Bug]: Transcript commands hide dated choices for a repeated meeting ID
- [#234421](https://github.com/openclaw/openclaw/issues/234421) Sessions shows an internal key instead of the conversation name before deletion
- [#234465](https://github.com/openclaw/openclaw/issues/234465) [Bug]: Resume can open the wrong conversation for an exact saved key
- [#235033](https://github.com/openclaw/openclaw/issues/235033) [Bug] Codex plugin hard-fails every turn when a bound thread's rollout file is missing (no auto-rotate, no repair path)
- [#234991](https://github.com/openclaw/openclaw/issues/234991) [Bug]: Control UI read-aloud throws "TypeError: e is not a string" in speech-playback queue and never sends tts.speak; /control-ui-config.json fetched without bearer (401) after gateway restart
- [#234650](https://github.com/openclaw/openclaw/issues/234650) [Bug]: cannot start gateway after openclaw update
- [#234044](https://github.com/openclaw/openclaw/issues/234044) agents: compaction failover drops CheckpointSummaryError provider failures
- [#234892](https://github.com/openclaw/openclaw/issues/234892) Knip reports Android snooze diagnostics as unused
- [#225681](https://github.com/openclaw/openclaw/issues/225681) [Bug]: Windows stale-owner recovery from #218187 cannot complete inside the 1000 ms inspection budget — gateway still blocks after PID reuse (2026.12.13)
- [#234635](https://github.com/openclaw/openclaw/issues/234635) Issue on docs
- [#234616](https://github.com/openclaw/openclaw/issues/234616) [Bug]: Bun trigger-handling fails before checking native auth profile overrides
- [#235225](https://github.com/openclaw/openclaw/issues/235225) fix(ai): truncated provider error snippets emit U+FFFD when UTF-8 spans the 8 KiB cap
- [#235185](https://github.com/openclaw/openclaw/issues/235185) [fw10] Raspberry Pi guide: "openclaw onboard" fails with "command not found" right after the install step
- [#235294](https://github.com/openclaw/openclaw/issues/235294) Control UI timing E2E can select the previous chat composer
- [#234547](https://github.com/openclaw/openclaw/issues/234547) [Bug]: iPhone shows a Claude CLI agent's progress notes twice when you return to its chat
- [#235181](https://github.com/openclaw/openclaw/issues/235181) openclaw hooks report commands leak raw TypeError on malformed Gateway hooks.status replies
- [#235239](https://github.com/openclaw/openclaw/issues/235239) Git wrapper integration test stops before checking partial-clone fetches
- [#235217](https://github.com/openclaw/openclaw/issues/235217) computer tool: coordinate actions always fail on claude-cli runtime ("no screenshot of this computer has been taken yet")
- [#235035](https://github.com/openclaw/openclaw/issues/235035) [Bug]: A read-only agent gets the same log warning about 11 times per message, and it advises to add write access
- [#235200](https://github.com/openclaw/openclaw/issues/235200) Hidden subagent audit records lose the parent execution
- [#231476](https://github.com/openclaw/openclaw/issues/231476) [Bug]: Text update dry-run prints the same Node.js security advisory twice on stdout
- [#235006](https://github.com/openclaw/openclaw/issues/235006) CLI: openclaw templates add --dry-run --json exits 1 with empty stdout when MCP config cannot be read
- [#235140](https://github.com/openclaw/openclaw/issues/235140) macOS Dashboard reconnect test can count an extra socket
- [#234895](https://github.com/openclaw/openclaw/issues/234895) [Bug]: path set can append a JSONL record that makes the entire file unreadable by OC Path
- [#230347](https://github.com/openclaw/openclaw/issues/230347) Completion install suggests writing the cache to the wrong profile
- [#235167](https://github.com/openclaw/openclaw/issues/235167) macOS CI package-script validation fails on main
- [#234969](https://github.com/openclaw/openclaw/issues/234969) cli: infer video describe falls back to generic error when provider is missing or disabled
- [#231109](https://github.com/openclaw/openclaw/issues/231109) [Bug]: Concurrent scripts/pr commands can lose dependency setup while the cache is busy
- [#231668](https://github.com/openclaw/openclaw/issues/231668) Strict mainline drift checks recommend a command that leaves the PR base unchanged
- [#222989](https://github.com/openclaw/openclaw/issues/222989) Loading agent names in New Session refreshes the whole draft
- [#231376](https://github.com/openclaw/openclaw/issues/231376) [Bug]: Spawn broker fallback tests fail on hosts with less than 8 GiB of memory
- [#235062](https://github.com/openclaw/openclaw/issues/235062) [Bug]: Android can show a different emoji in a tool preview after reopening a chat
- [#231377](https://github.com/openclaw/openclaw/issues/231377) [Bug]: The branch-demand benchmark times out on a visible injected message
- [#220044](https://github.com/openclaw/openclaw/issues/220044) Control UI shows replies to another session's request as messages for the reader
- [#234491](https://github.com/openclaw/openclaw/issues/234491) A delegated agent can stop waiting for its helpers when its own command finishes
- [#232793](https://github.com/openclaw/openclaw/issues/232793) [Bug]: Scheduled job reports ok after a denied command if a model request is retried in the same run
- [#234443](https://github.com/openclaw/openclaw/issues/234443) Storage initialization instructions can target the wrong profile
- [#221654](https://github.com/openclaw/openclaw/issues/221654) PR host tooling tests wait for two independent launcher deadlines in sequence
- [#234934](https://github.com/openclaw/openclaw/issues/234934) CLI: sessions export-trajectories --status accepts malformed Gateway status replies
- [#219893](https://github.com/openclaw/openclaw/issues/219893) CLI tests miss incorrect documentation link destinations in search and help
- [#235077](https://github.com/openclaw/openclaw/issues/235077) ONNX GLiClass exporter fails typed lint on main
- [#231157](https://github.com/openclaw/openclaw/issues/231157) Isolated tests inherit OPENCLAW_PROFILE from the calling shell
- [#234741](https://github.com/openclaw/openclaw/issues/234741) system event reports success when Gateway wake response lacks a boolean ok field
- [#234428](https://github.com/openclaw/openclaw/issues/234428) Backup restore suggests verification when the archive path is wrong
- [#234767](https://github.com/openclaw/openclaw/issues/234767) [Bug]: Workboard lifecycle treats ordinary turn end (run settle ok) as card completion - running card flips to review mid-task despite live claim
- [#235039](https://github.com/openclaw/openclaw/issues/235039) iPad chat shows a different avatar beside replies than in the header
- [#230710](https://github.com/openclaw/openclaw/issues/230710) [Bug]: doctor shell-completion repair hints omit the selected profile or container
- [#233810](https://github.com/openclaw/openclaw/issues/233810) [Bug]: Chat reopens at the top after visiting another page in the Mac app
- [#234711](https://github.com/openclaw/openclaw/issues/234711) [Bug]: installer exits with bare 'Missing downloader (curl or wget required)' and no next step
- [#234926](https://github.com/openclaw/openclaw/issues/234926) [Bug]: Repeated searches for idle sessions slow down on large session lists
- [#234678](https://github.com/openclaw/openclaw/issues/234678) [Bug]: install-cli.sh --node-only exits with bare 'Missing required binary: tar' and no next step
- [#234887](https://github.com/openclaw/openclaw/issues/234887) CLI: openclaw users list reports empty or malformed output when users.list omits profiles array
- [#234531](https://github.com/openclaw/openclaw/issues/234531) iOS: A failed attachment sends extra typing updates while previewing a previous message
- [#235032](https://github.com/openclaw/openclaw/issues/235032) [Bug]: After /new or a daily reset, each reply in a long chat can still wait 1 to 2 seconds while the old history is read again
- [#223534](https://github.com/openclaw/openclaw/issues/223534) System busyness shows a 16-digit limit for unlimited lanes
- [#232086](https://github.com/openclaw/openclaw/issues/232086) health reports a channel as healthy when a secondary account is logged out
- [#232279](https://github.com/openclaw/openclaw/issues/232279) [Bug]: Sessions on a worker shorten every tool result to 16,000 characters, whatever the model's context window is
- [#227218](https://github.com/openclaw/openclaw/issues/227218) `infer --agent` with an unrepresentable id silently inspects `main`
- [#234593](https://github.com/openclaw/openclaw/issues/234593) openclaw nodes camera snap and clip silently ignore explicit blank --device-id and capture from the default camera
- [#234021](https://github.com/openclaw/openclaw/issues/234021) [Bug]: gateway usage-cost with a blank --agent silently reports the default agent
- [#235001](https://github.com/openclaw/openclaw/issues/235001) Scheduled dependency check reports a used Knip export as unused
- [#234948](https://github.com/openclaw/openclaw/issues/234948) Provider usage reset countdown differs between Control UI panel and CLI (future direction)
- [#233020](https://github.com/openclaw/openclaw/issues/233020) [Bug]: Doctor memory search recovery hints omit the selected --profile / --container
- [#234854](https://github.com/openclaw/openclaw/issues/234854) Scheduled Knip check treats the agent selection retention command as unused
- [#234484](https://github.com/openclaw/openclaw/issues/234484) [Bug]: Configured plugin load path repair hint omits the active --profile / --container
- [#234971](https://github.com/openclaw/openclaw/issues/234971) Knip reports an unused OpenShell workspace-root export
- [#234957](https://github.com/openclaw/openclaw/issues/234957) Memory session scheduling test can count two passes at the retry deadline
- [#234924](https://github.com/openclaw/openclaw/issues/234924) System Agent first-run smoke rejects the supported Claude CLI default
- [#232399](https://github.com/openclaw/openclaw/issues/232399) mcp doctor reports missing command or TLS file when relative paths traverse a symlinked directory
- [#234907](https://github.com/openclaw/openclaw/issues/234907) Gateway test intermittently sees only one queued background result
- [#234903](https://github.com/openclaw/openclaw/issues/234903) CLI installer PATH handoff test depends on the runner's Bash login profile
- [#234614](https://github.com/openclaw/openclaw/issues/234614) openclaw directory peers list and groups list silently return unfiltered results when --query is explicitly blank
- [#234718](https://github.com/openclaw/openclaw/issues/234718) [Docs Bug]: Troubleshooting's "Exec suddenly asks for approval" uses `tools.exec.security` / `tools.exec.ask`, which Doctor moves to `tools.exec.mode` and `config set` then rejects; "Check the tool profile" lists commands that never show it
- [#234835](https://github.com/openclaw/openclaw/issues/234835) Chat position rail check intermittently stays on the jump target
- [#234708](https://github.com/openclaw/openclaw/issues/234708) backup verify and backup restore report success for archives whose manifest declares zero assets
- [#234785](https://github.com/openclaw/openclaw/issues/234785) [Feature]: A task list the user can see
- [#234790](https://github.com/openclaw/openclaw/issues/234790) [Feature]: Save long command output to a file automatically
- [#234788](https://github.com/openclaw/openclaw/issues/234788) [Feature]: Say when the chat was compacted
- [#234619](https://github.com/openclaw/openclaw/issues/234619) [Bug]: install.sh gives no next step when Git package-manager detection fails
- [#234734](https://github.com/openclaw/openclaw/issues/234734) Scheduled dependency check fails on a Mattermost setup export
- [#234060](https://github.com/openclaw/openclaw/issues/234060) [Bug]: models set remedy hints omit the active --profile, so following them edits the default profile's config
- [#234721](https://github.com/openclaw/openclaw/issues/234721) Systemd account lookup deadline test fails intermittently on busy CI runners
- [#234628](https://github.com/openclaw/openclaw/issues/234628) [Bug]: OpenClaw ID can't publish or add devices after the computer's clock was ahead
- [#234642](https://github.com/openclaw/openclaw/issues/234642) openclaw logs silently falls back to local log files when --url is explicitly blank
- [#234640](https://github.com/openclaw/openclaw/issues/234640) Knip fails on unused Remote access exports
- [#233478](https://github.com/openclaw/openclaw/issues/233478) iOS screenshot test intermittently can't tell whether protected question text is tappable
- [#227890](https://github.com/openclaw/openclaw/issues/227890) [Bug]: Image inspection cannot open a local screenshot that read finds with the same name
- [#233349](https://github.com/openclaw/openclaw/issues/233349) [Bug]: OpenClaw can count one Responses request twice when recovering an async tool call
- [#228140](https://github.com/openclaw/openclaw/issues/228140) [Bug]: Usage still shows All after the end date changes to yesterday
- [#234647](https://github.com/openclaw/openclaw/issues/234647) Warm chat reload visibility test flakes in WebKit
- [#234651](https://github.com/openclaw/openclaw/issues/234651) Hourly CI admission test selects the manual ARM64 sandbox job
- [#216888](https://github.com/openclaw/openclaw/issues/216888) [Bug]: Codex harness drops workspace AGENTS.md when a managed GitHub identity (tools.github) is configured
- [#234155](https://github.com/openclaw/openclaw/issues/234155) [Docs Bug]: The memory FAQ's two commands stop a new user: `openclaw memory status --deep` is refused while the Gateway runs, and `memory.search.provider: "local"` alone leaves search keyword-only
- [#234625](https://github.com/openclaw/openclaw/issues/234625) Knip reports the Testbox shell helper as unused

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 277,031 · **Open issues:** 58,489 · **Last push:** <1h ago

On December 28, 2026, Hermes Agent released the canary version v1.1.2, aimed at enhancing user experience on macOS, particularly for Apple Silicon architecture. A significant merged pull request addressed long-message splits, ensuring that emoji sequences and accented letters remain intact. Among the new issues reported, #178215 highlights a bug in the Desktop version where the voice note player momentarily appears but disappears if the reply lacks a MEDIA: line, which could disrupt user interaction. Another notable bug (#178740) indicates that speech input from Hermes Mobile consistently translates to English text, prompting immediate attention from the development team.

#### 🚀 New Releases
- [canary.20261228T065539Z-v1.1.2](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261228T065539Z-v1.1.2) Hermes Agent canary canary.20261228T065539Z-v1.1.2

#### ✅ Merged PRs
- [#117735](https://github.com/NousResearch/hermes-agent/pull/117735) fix(gateway): long-message splits no longer tear emoji sequences and accented letters apart (port openclaw#151959)

#### 🐛 New Issues
- [#178215](https://github.com/NousResearch/hermes-agent/issues/178215) [Bug]: Desktop: voice note player appears, then disappears, when the reply omits the MEDIA: line `type/bug` `comp/cli` `comp/gateway` `tool/tts` 💬3
- [#178298](https://github.com/NousResearch/hermes-agent/issues/178298) Test whether frontier models do better with a much shorter Hermes prompt and fewer tools (Freehand: +5.1 points at 45% lower cost) `type/feature` `comp/agent` `P3` `area/billing` 💬1
- [#178740](https://github.com/NousResearch/hermes-agent/issues/178740) [Bug]: Sending speech from Hermes Mobile always result in English text `type/bug` `comp/cli` `tool/tts` `area/config`
- [#178749](https://github.com/NousResearch/hermes-agent/issues/178749) [Bug]: Answering a mid-turn steer in text can end the turn and drop the unfinished task
- [#178747](https://github.com/NousResearch/hermes-agent/issues/178747) Atomic goal migration: migrate_goal_to_session can leave two active goals
- [#178745](https://github.com/NousResearch/hermes-agent/issues/178745) Desktop: add a setting to disable dock/taskbar bounce (flashFrame) on native notifications
- [#178728](https://github.com/NousResearch/hermes-agent/issues/178728) [Feature]: Hermes Mobile: official Android build without Google Play (1.0.0 is blocked at launch by the Play licence check) `type/feature` `P2`
- [#178721](https://github.com/NousResearch/hermes-agent/issues/178721) [Bug][Desktop] Editing the active remote gateway URL saves the new address but traffic stays on the old route until relaunch `type/bug` `area/config` `P2` `comp/desktop`
- [#178720](https://github.com/NousResearch/hermes-agent/issues/178720) [Bug]: Webapp on a phone: tapping an agent whose chat is already open leaves the Chats drawer covering it `type/bug` `P2` `comp/dashboard` `area/sessions`
- [#178717](https://github.com/NousResearch/hermes-agent/issues/178717) [Feature]: Verify Jira Cloud webhook signatures (`X-Hub-Signature`) and allow `signature: jira` `type/security` `comp/gateway` `platform/webhook` `area/auth`
- [#178710](https://github.com/NousResearch/hermes-agent/issues/178710) [Bug]: Telegram: built-in command replies show literal _underscores_ and an unclosed ** (/busy) `type/bug` `comp/plugins` `tool/file` `platform/telegram`
- [#178709](https://github.com/NousResearch/hermes-agent/issues/178709) macOS: api_server stays down after restart when bound to a Tailscale IP (TIME_WAIT rebind fix is skipped) `type/bug` `comp/gateway` `P3` `os/macos`
- [#178708](https://github.com/NousResearch/hermes-agent/issues/178708) [Feature]: Compact accessibility snapshot with a diff for browser_exec `type/feature` `comp/tools` `tool/browser` `P3`
- [#178687](https://github.com/NousResearch/hermes-agent/issues/178687) [Bug]: Local OpenAI-compatible gateway — picker lists every model twice, the suffixed row loses the model name, and spaced ids cannot be switched `type/bug` `tool/file` `P2` `comp/desktop`
- [#178680](https://github.com/NousResearch/hermes-agent/issues/178680) [Bug]: Agent refuses to schedule a job the user explicitly asks for again, because an unanswered schedule card said "Do not retry it" `type/bug` `comp/tools` `P2`

#### 🔒 Closed Issues
- [#177045](https://github.com/NousResearch/hermes-agent/issues/177045) Secret redaction masks the values of secret-keyword-named assignments in source code written via write_file/execute_code, corrupting files on disk
- [#161421](https://github.com/NousResearch/hermes-agent/issues/161421) [Bug]: `hermes config show` prints "Target ratio: N% of threshold preserved" even when tail_mode=lean ignores it
- [#162496](https://github.com/NousResearch/hermes-agent/issues/162496) hermes doctor: cross-spawn (critical, root) and react-router (2 high, web) npm advisories remain unpatched — minimatch tracked in #158153
- [#126498](https://github.com/NousResearch/hermes-agent/issues/126498) [Bug]: re-running hermes setup on an Anthropic or custom-endpoint install resets agent.max_turns and compression to first-install defaults
- [#47735](https://github.com/NousResearch/hermes-agent/issues/47735) [Bug]: Fresh install defaults to stale Claude model without verified Anthropic credentials
- [#89001](https://github.com/NousResearch/hermes-agent/issues/89001) maleware
- [#162724](https://github.com/NousResearch/hermes-agent/issues/162724) ui-tui workspace: ws 8.22.0 carries a high advisory (GHSA-37g9-w4hg-h9qr); #162615 only fixes the WhatsApp bridge lockfile
- [#171093](https://github.com/NousResearch/hermes-agent/issues/171093) Desktop: cold boot sits on "Loading the desktop app…" for 1–2+ min — boot markers stop at a fleet-roster timeout and never reach runtime.external (backend is healthy)
- [#51212](https://github.com/NousResearch/hermes-agent/issues/51212) [SECURITY CVE] 24 CRITICAL + 206 HIGH vulnerabilities in hermes-agent:v2026.5.16 production image
- [#98835](https://github.com/NousResearch/hermes-agent/issues/98835) [P2] smart_model_routing config key is unwired dead code
- [#13024](https://github.com/NousResearch/hermes-agent/issues/13024) [Bug]: setup wizard misclassifies many configured providers as first-time installs
- [#143061](https://github.com/NousResearch/hermes-agent/issues/143061) pm-staged node 26.7.0 and npm 12.0.2 bundle npm modules with fixable high CVEs
- [#175613](https://github.com/NousResearch/hermes-agent/issues/175613) [Bug]: Android app 1.0.0 renders only 5 of 11 profiles — GET /api/profiles returns all 11 with no query params
- [#82377](https://github.com/NousResearch/hermes-agent/issues/82377) [Bug]: MCP EventBridge misses messages committed only to SQLite WAL
- [#166466](https://github.com/NousResearch/hermes-agent/issues/166466) [Bug]: BlueBubbles: a service-prefixed DM GUID (iMessage;-; / SMS;-;) is sent unchanged and never reaches the chat on macOS 26
- [#177414](https://github.com/NousResearch/hermes-agent/issues/177414) [Bug]: first-time setup pins agent.max_turns to 150, overriding the unlimited default
- [#163949](https://github.com/NousResearch/hermes-agent/issues/163949) deps: 0.19.0 pins vulnerable certifi/PyJWT/cryptography/Pillow; fix on main is unreleased and Dependabot backtracks to 0.16.0
- [#163135](https://github.com/NousResearch/hermes-agent/issues/163135) Secrets: in Docker mode the agent shares uid 10000 with the gateway, so the .env read block cannot hold

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,788 · **Open issues:** 14,701 · **Last push:** <1h ago

On December 29, 2026, there were no new releases for vLLM. However, several significant merged pull requests included bug fixes like #77660, which addressed naming stored files by pipeline layer split, and #78472, which improved the performance of MXFP4 experts in MegaMoE. Recipe updates such as #78189 introduced a deployment recipe for PaddleOCR-VL-1.8, while documentation and CI enhancements were made to resolve various issues. Among the newly reported problems, issue #78469 stood out, as it describes a crash at startup when using the `--enable-lora` flag in conjunction with `--offload-group-size`, highlighting an illegal memory access in `_lora_expand`.

#### ✅ Merged PRs
- [#77660](https://github.com/vllm-project/vllm/pull/77660) [Bugfix][KV Offload] Name stored files by the pipeline layer split
- [#78472](https://github.com/vllm-project/vllm/pull/78472) [Bugfix][MoE] Run MXFP4 experts as stored in FlashInfer CuTeDSL MegaMoE and support SiTU
- [#78596](https://github.com/vllm-project/vllm/pull/78596) [Bugfix][AuxOutput] Keep the rows of a partial first block until they are emitted
- [#78430](https://github.com/vllm-project/vllm/pull/78430) [Recipe] Fix full-page parsing setup for PaddleOCR-VL 1.5 and 1.6
- [#78189](https://github.com/vllm-project/vllm/pull/78189) [Recipe] Add a deployment recipe for PaddleOCR-VL-1.8
- [#75775](https://github.com/vllm-project/vllm/pull/75775) [Doc] Fix register_oot examples that raise TypeError
- [#69501](https://github.com/vllm-project/vllm/pull/69501) [Bugfix][ROCm] Pad K to 64 in the hipBLASLt per-token FP8 linear kernel
- [#78542](https://github.com/vllm-project/vllm/pull/78542) [CI] Fix render local file test on the Rust frontend after #75470
- [#76268](https://github.com/vllm-project/vllm/pull/76268) [Bugfix][XPU] Respect packed zero-point layout in the Torch INT4 linear kernel
- [#67507](https://github.com/vllm-project/vllm/pull/67507) [ROCm][Bugfix][Kimi-K3.1] Let the DSpark draft start on gfx942 (label fused MLA fp8 outputs as e4m3fnuz)
- [#78584](https://github.com/vllm-project/vllm/pull/78584) [KV Connector][MooncakeStore] Add opt-in canonical_kv for only_restores_canonical_kv
- [#73301](https://github.com/vllm-project/vllm/pull/73301) [MM] Support device-side image normalization for Kimi-VL
- [#78564](https://github.com/vllm-project/vllm/pull/78564) [Bugfix][KV Connector] Avoid unbounded padding and scan in KV checksum chunking
- [#71836](https://github.com/vllm-project/vllm/pull/71836) [Feature][AuxOutput] Return routed experts with prefill context parallelism
- [#78135](https://github.com/vllm-project/vllm/pull/78135) [Mamba][ReplaySSM] Persistent grid for prefix materialization (tuned on GB300)
- [#76965](https://github.com/vllm-project/vllm/pull/76965) [ROCm][Model][Perf] Use AITER's custom all-reduce for Ergo on gfx1250
- [#77578](https://github.com/vllm-project/vllm/pull/77578) [KVConnector][PD] Allow NIXL pull with DCP smaller than TP
- [#73874](https://github.com/vllm-project/vllm/pull/73874) [Bugfix][Attention] Cast max_query_len to Python int and window_segme…
- [#75559](https://github.com/vllm-project/vllm/pull/75559) [Bugfix][Benchmark] Fix padding for mixed-length Hugging Face throughput batches

#### 🐛 New Issues
- [#78469](https://github.com/vllm-project/vllm/issues/78469) [Bug]: `--enable-lora` with `--offload-group-size` crashes at startup: illegal memory access in `_lora_expand` 💬8
- [#78392](https://github.com/vllm-project/vllm/issues/78392) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM) `rocm` `minimax` 💬4
- [#78563](https://github.com/vllm-project/vllm/issues/78563) [Bug][Rust Frontend]: earlier reasoning is dropped for chat templates that read `message.thinking` (LFM2.5-230M-Base, llm-jp-4) `tool-calling` `rust` 💬4
- [#78387](https://github.com/vllm-project/vllm/issues/78387) [Bug]: Several tool parsers return a wrong result when "arguments" comes before "name" `tool-calling` 💬4
- [#78557](https://github.com/vllm-project/vllm/issues/78557) [Bug][Rust Frontend]: K-EXAONE loses the reasoning of earlier tool-call steps because string content reaches the template as a list of parts `tool-calling` `rust` 💬3
- [#78482](https://github.com/vllm-project/vllm/issues/78482) [Bug]: RotaryEmbedding._match_cos_sin_cache_dtype permanently downcasts FP32 cos_sin_cache (and forward_cuda triggers it on device mismatch) 💬3
- [#78561](https://github.com/vllm-project/vllm/issues/78561) [Bug]: NIXL _apply_prefix_caching shifts non-Mamba KV blocks when D loads fewer blocks than P due to deeper MTP `bug` `kv-connector` 💬2
- [#78560](https://github.com/vllm-project/vllm/issues/78560) [Bug]: NixlPushConnector with mamba_checkpoint_backoff=true silently misaligns state when P and D have different checkpoint alignments `bug` 💬2
- [#78556](https://github.com/vllm-project/vllm/issues/78556) [Bug]: Streaming requests rejected by --max-num-queued-reqs can return 200 with the error in the stream `bug` 💬2
- [#78530](https://github.com/vllm-project/vllm/issues/78530) [Bug]: Top-level `vllm.platforms.rocm` import in `kimi_k3/amd/ops/attn_res.py` crashes on non-CUDA/non-ROCm environments `bug` `rocm` `kimi` 💬2
- [#78457](https://github.com/vllm-project/vllm/issues/78457) [RFC]: Allocate ReplaySSM rings per request from the shared KV cache pool `RFC` 💬2
- [#78468](https://github.com/vllm-project/vllm/issues/78468) [Bug]: `_selective_scan_update_kernel` in `mamba_ssm.py` casts `state_batch_idx` to `int64` in the indexed branch but leaves `pid_b` as `int32` in the `else` branch `bug` `rocm` 💬2
- [#78627](https://github.com/vllm-project/vllm/issues/78627) [Bug]: Qwen4 HC Triton fast path silently skips LoRA updates on SM8x GPUs `bug` `qwen` 💬1
- [#78522](https://github.com/vllm-project/vllm/issues/78522) [Bug]: CUTLASS block FP8 accepts N=130 but the Triton fallback rejects the scales `bug` `nvidia` `quantization` 💬1
- [#78588](https://github.com/vllm-project/vllm/issues/78588) [Bug][Ascend][GLM-5.4] layerwise MemCache 模式下长请求因 partial block GVA 无效(-3102)导致 Layerwise transfer failed 崩溃 `glm` 💬1
- [#78553](https://github.com/vllm-project/vllm/issues/78553) [Bug]: GLM-5.3-Flash fails to start on H200 NVL TP4 when auto decode selects fused mHC without NVLink multicast `glm` 💬1
- [#78570](https://github.com/vllm-project/vllm/issues/78570) [vLLM/ROCm] VLLM_WORKER_SHUTDOWN_TIMEOUT_SECONDS=5s default kills workers mid-VRAM-release, causing 20-35 min KFD boot wedges on MI300X `rocm` 💬1
- [#78569](https://github.com/vllm-project/vllm/issues/78569) [vLLM] OffloadingConnector CPU tier: async loads lose the race to prefill recompute; sync_load_budget_bytes fixes it but defaults to 0 `rocm` 💬1
- [#78567](https://github.com/vllm-project/vllm/issues/78567) [vLLM/ROCm] TP8 rank desync deadlock under concurrent long prefills; RCCL has no collective timeout `rocm` 💬1
- [#78544](https://github.com/vllm-project/vllm/issues/78544) [CI Failure]: CPU-Language Generation and Pooling Model Tests - pooling/test_embedding.py fails on aicf-hf-cicd-01 (incomplete model cache) `ci-failure` `pooling` 💬1
- [#78549](https://github.com/vllm-project/vllm/issues/78549) [Bug]: Ministral 3 / Devstral 2 FP8 fails to load with `--load-format safetensors`: no parameter named `activation_scale` `mistral` 💬1
- [#78526](https://github.com/vllm-project/vllm/issues/78526) [RFC]: Muse-Glimmer-1.5-30B (+ DFlash2) on AMD GPUs (MI355X, Radeon AI PRO R9700, RX 7900 XTX, Strix Halo): plan and tracking `rocm` `RFC` `quantization` 💬1
- [#78474](https://github.com/vllm-project/vllm/issues/78474) [Feature]: [KV Offload] Reuse GPU attention blocks when CPU holds the missing recurrent states 💬1
- [#78489](https://github.com/vllm-project/vllm/issues/78489) [Bug]: KV checksum mismatch in the PLE short-conv state for TP2 → TP2 P/D with Qwen3.8-Flash-Next `bug` `qwen` 💬1
- [#78438](https://github.com/vllm-project/vllm/issues/78438) [Performance]: AscendStore: avoid cross-node KV replication blocking request scheduling `performance` 💬1
- [#78401](https://github.com/vllm-project/vllm/issues/78401) [Bug]: GLM-5.4 NVFP4 on 4x NVIDIA B200 (TP4): stray tokens and runaway loops in output, script linked `bug` `nvidia` `glm` 💬1
- [#78404](https://github.com/vllm-project/vllm/issues/78404) [Bug]: Streamlit shows reasoning from another chat when switching sessions `rocm` `tool-calling` 💬1
- [#78399](https://github.com/vllm-project/vllm/issues/78399) [Bug]: Structured output + speculative decoding can mask valid tokens: stale llguidance mask after rollback (needs llguidance >= 1.10.0) `structured-output` `speculative-decoding` 💬1
- [#78631](https://github.com/vllm-project/vllm/issues/78631) [Bug]: Qwen4 QSA fails to propagate legacy FP8 kv_scale to v_scale `bug` `qwen` `quantization`
- [#78628](https://github.com/vllm-project/vllm/issues/78628) [Bug]: Load Plan reports missing parameters when distinct weights share storage (GLM-5.1) `glm`
- [#78604](https://github.com/vllm-project/vllm/issues/78604) [Bug]: SM12x: fp8 / NVFP4 KV cache fails to start with more than 32 query heads per KV head (XQA)
- [#78594](https://github.com/vllm-project/vllm/issues/78594) [Bug]: NVFP4 KV cache: wrong output or startup failure with more than 16 query heads per KV head (SM103)
- [#78589](https://github.com/vllm-project/vllm/issues/78589) [Feature]: Let out-of-tree KV offload tiers use the built-in filesystem backpressure defaults
- [#78577](https://github.com/vllm-project/vllm/issues/78577) [Feature]: Let a scheduler see when the prefix cache changes (BlockPool change counter) `scheduler` `kv-cache-manager`
- [#78568](https://github.com/vllm-project/vllm/issues/78568) [vllm-rs] /health returns 200 and SSE streams return empty 200s while EngineCore is deadlocked
- [#78559](https://github.com/vllm-project/vllm/issues/78559) [Bug]: NixlPushConnector with decode TP > prefill TP leaks PUSH_REG entries and can race WRITEs `bug`
- [#78555](https://github.com/vllm-project/vllm/issues/78555) Support cXTML literal regions for unattributed Kimi K3 XTML text `kimi`
- [#78483](https://github.com/vllm-project/vllm/issues/78483) [Bug][Kernel]: Dynamic per-tensor FP8 reduction (absmax_reduction_flat / segmented_max_reduction_strided) omits min_scaling_factor floor `quantization`
- [#78486](https://github.com/vllm-project/vllm/issues/78486) [Bug]: Mooncake EP reports healthy after DP4 → DP3 scale-down, then hits a CUDA illegal memory access on vLLM 0.36.0
- [#78467](https://github.com/vllm-project/vllm/issues/78467) [Bug]: request_prefill_kv_computed_tokens uses the prefill instance's cache hits on P/D decode instances
- [#78463](https://github.com/vllm-project/vllm/issues/78463) [Bug]: MooncakeStore AttentionStoreLayout silently corrupts NVFP4 KV caches under store_tp_size and accepts custom num_head_slots layouts `bug`
- [#78434](https://github.com/vllm-project/vllm/issues/78434) [Bug]: Fractional ITL thresholds can produce an empty range in timeline labels
- [#78426](https://github.com/vllm-project/vllm/issues/78426) [Bug]: `vllm launch render --config` treats the configured model as a subcommand
- [#78422](https://github.com/vllm-project/vllm/issues/78422) [Bug]: DP coordinator exits on a malformed ZMQ message, stalling the whole DP deployment for 30 minutes
- [#78418](https://github.com/vllm-project/vllm/issues/78418) [Bug]: `vllm bench serve --burstiness inf` writes invalid JSON
- [#78386](https://github.com/vllm-project/vllm/issues/78386) [RFC][Spec Decode] Fixed-width GPU suffix splicing for DFlash
- [#78388](https://github.com/vllm-project/vllm/issues/78388) [CI]: Merging a PR sends failure emails for checks that never ran

#### 🔒 Closed Issues
- [#48644](https://github.com/vllm-project/vllm/issues/48644) [Feature]: Support fast weight updates from disk
- [#74253](https://github.com/vllm-project/vllm/issues/74253) [RFC] Decouple ReplaySSM rings from paged KV cache and support P/D disaggregation for GDN and Mamba2
- [#78108](https://github.com/vllm-project/vllm/issues/78108) [Bug]: Watchdog termination dumps are skipped when timeout monitoring is disabled
- [#77740](https://github.com/vllm-project/vllm/issues/77740) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [#77395](https://github.com/vllm-project/vllm/issues/77395) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [#77141](https://github.com/vllm-project/vllm/issues/77141) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [#76696](https://github.com/vllm-project/vllm/issues/76696) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [#76201](https://github.com/vllm-project/vllm/issues/76201) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [#75148](https://github.com/vllm-project/vllm/issues/75148) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [#74945](https://github.com/vllm-project/vllm/issues/74945) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [#68312](https://github.com/vllm-project/vllm/issues/68312) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [#68104](https://github.com/vllm-project/vllm/issues/68104) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [#67876](https://github.com/vllm-project/vllm/issues/67876) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [#67384](https://github.com/vllm-project/vllm/issues/67384) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [#67169](https://github.com/vllm-project/vllm/issues/67169) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)
- [#78588](https://github.com/vllm-project/vllm/issues/78588) [Bug][Ascend][GLM-5.4] layerwise MemCache 模式下长请求因 partial block GVA 无效(-3102)导致 Layerwise transfer failed 崩溃
- [#78438](https://github.com/vllm-project/vllm/issues/78438) [Performance]: AscendStore: avoid cross-node KV replication blocking request scheduling
- [#75469](https://github.com/vllm-project/vllm/issues/75469) [Bug]: `--allowed-media-domains` is case-sensitive on the Python frontend, so a mixed-case entry blocks every media URL
- [#77279](https://github.com/vllm-project/vllm/issues/77279) [Bug]: Gemma 4 and EmbeddingGemma 2 audio crashes when --dtype differs from the checkpoint's
- [#75593](https://github.com/vllm-project/vllm/issues/75593) [Bug][Spec Decode]: Synthetic rejection sampling emits token id 0 when top-p leaves only the draft token
- [#70802](https://github.com/vllm-project/vllm/issues/70802) [Feature]: Let Platform plugins declare non-gated MoE support (is_act_and_mul=False)
- [#78386](https://github.com/vllm-project/vllm/issues/78386) [RFC][Spec Decode] Fixed-width GPU suffix splicing for DFlash

### SGLang (`sgl-project/sglang`)

**Stars:** 40,284 · **Open issues:** 9,698 · **Last push:** <1h ago

On December 29, 2026, there were no new releases for SGLang, but a number of significant pull requests were merged. Key enhancements included the introduction of the PreparedChat and ValidatedChat host API features in the sglang-processor (#59029), alongside performance improvements like the merging of `NewTokenRatioTracker` into `DecodeTokenEstimator` (#62669). Among the critical fixes, issues were addressed regarding JSON decoder errors on msgspec (#62329) and the resolution of out-of-memory issues associated with the MoE intermediate cache (#62636). However, several notable bugs were reported, including a `KeyError` when loading weights with the `--quantization gguf` option on a safetensors EXAONE model (#62521), indicating ongoing challenges in model compatibility.

#### ✅ Merged PRs
- [#49098](https://github.com/sgl-project/sglang/pull/49098) [Perf] [NVIDIA] dsa: Run FlashInfer's fused SM120 indexer for DSA top-k
- [#55285](https://github.com/sgl-project/sglang/pull/55285) [Refactor] hicache: Let a device pool declare its host mirror wrapper
- [#62170](https://github.com/sgl-project/sglang/pull/62170) [Fix] diffusion: Retry Vidu S3 test asset downloads
- [#60458](https://github.com/sgl-project/sglang/pull/60458) [Fix] mrope: Fix partial-rotary OOB in triton_mrope_fused and unify with axis_map
- [#61688](https://github.com/sgl-project/sglang/pull/61688) [Perf] sampler: Skip unused log_softmax in RL on-policy filtered sampling
- [#56948](https://github.com/sgl-project/sglang/pull/56948) [Perf] [NVIDIA] dsv4: write fp8 q directly from the norm+RoPE kernel
- [#58103](https://github.com/sgl-project/sglang/pull/58103) [Fix] dsa: Neutralize masked KV rows in FP8 TileLang attention
- [#60361](https://github.com/sgl-project/sglang/pull/60361) [Feat] [NPU] megamoe: Fuse shared experts and optimize GLM-5.3-Flash prefill with FlashKDA
- [#46935](https://github.com/sgl-project/sglang/pull/46935) [Fix] hicache: Look up L3 below a device-only anchor under write-back
- [#58690](https://github.com/sgl-project/sglang/pull/58690) [Fix] deepseek-v4.1: Preserve split Unicode characters before string stops
- [#58701](https://github.com/sgl-project/sglang/pull/58701) [CI] [AMD] nightly-disagg: Stage the MI355X checkout without .git to stay within the runner home quota
- [#60191](https://github.com/sgl-project/sglang/pull/60191) [Fix] deepseek-v4.1: Parse a continuation of text parts as the answer
- [#59504](https://github.com/sgl-project/sglang/pull/59504) [Fix] lora: Use the lm_head quant method in ParallelLMHeadWithLoRA
- [#61910](https://github.com/sgl-project/sglang/pull/61910) [Fix] moe: Convert fc2_input_scale for per-token NVFP4 activation in CuTe DSL W4A4
- [#62621](https://github.com/sgl-project/sglang/pull/62621) [Fix] mem_cache: type the DSA request-tail provider and tighten the index page guard
- [#62669](https://github.com/sgl-project/sglang/pull/62669) [Refactor] scheduler: Merge `NewTokenRatioTracker` into `DecodeTokenEstimator`
- [#62571](https://github.com/sgl-project/sglang/pull/62571) [Doc] [AMD] cookbook: GLM-5.3 MXFP4 MI355X TP4 HiCache arm on the monokernel
- [#60798](https://github.com/sgl-project/sglang/pull/60798) [Feat] simulator: Preserve native SGLang execution args across CPU fo…
- [#56272](https://github.com/sgl-project/sglang/pull/56272) [Doc] [Ascend] skills: establish NPU development workflows
- [#59029](https://github.com/sgl-project/sglang/pull/59029) [Feat] sglang-processor: Introduce PreparedChat/ValidatedChat host API, compat fallback, and hot-path borrowing
- [#62329](https://github.com/sgl-project/sglang/pull/62329) [Fix] utils: Normalize JSON decoder errors on msgspec 0.20
- [#56288](https://github.com/sgl-project/sglang/pull/56288) [Perf] [NPU] MiMo: Fix MegaMoE fused_op weight postprocess and enable breakable prefill graph
- [#61452](https://github.com/sgl-project/sglang/pull/61452) [Test] mem_cache: Guard bounded-replay SWA prefix hits across checkpoint and host eviction
- [#55896](https://github.com/sgl-project/sglang/pull/55896) [Feat] hicache: Add int8 temporal state storage for MambaPoolHost
- [#58321](https://github.com/sgl-project/sglang/pull/58321) [Feat] [NVIDIA] muse-spark: GEMM + all-gather and fused finalize all-reduce at TP16 on GB300
- [#61116](https://github.com/sgl-project/sglang/pull/61116) [Fix] mamba: Align radix cache checkpoints with the text model's snapshot grid
- [#59319](https://github.com/sgl-project/sglang/pull/59319) [CI] diffusion: add a per-case disabled option to reduce CI load
- [#59385](https://github.com/sgl-project/sglang/pull/59385) [Fix] jit: Avoid orphan headers when caching CuTe objects
- [#60994](https://github.com/sgl-project/sglang/pull/60994) [Perf] disaggregation: Pack aligned PD DCP KV rows in 8-byte words
- [#55407](https://github.com/sgl-project/sglang/pull/55407) [Perf] [NVIDIA] moe: Add Triton 3.9.0 MoE configs for RTX PRO 6000 Blackwell Workstation (E=256, N=512)
- [#60524](https://github.com/sgl-project/sglang/pull/60524) [Fix] diffusion/praxis: Avoid retaining discarded frames in session history
- [#61779](https://github.com/sgl-project/sglang/pull/61779) [Perf] [NVIDIA] moe: Parallelize tail index writes in compact DeepGEMM EP scatter
- [#62155](https://github.com/sgl-project/sglang/pull/62155) [Fix] kda: Give the k1_body pTt load its own mbarrier
- [#61782](https://github.com/sgl-project/sglang/pull/61782) [Perf] attention: Skip redundant tile-mask reductions in causal Triton SWA extend
- [#60231](https://github.com/sgl-project/sglang/pull/60231) [Perf] moe: Use relaxed atomics for the ep_scatter slot counters
- [#62406](https://github.com/sgl-project/sglang/pull/62406) [Fix] diffusion: Avoid duplicate FastAPI OpenAPI operation IDs for profile routes
- [#59154](https://github.com/sgl-project/sglang/pull/59154) [Fix] kernels: Bound EAGLE tree-build scans and widen indexing to int64
- [#60819](https://github.com/sgl-project/sglang/pull/60819) [Fix] http_server: Announce the close after an unhandled 500
- [#57011](https://github.com/sgl-project/sglang/pull/57011) [Fix] moe: Pad gated FlashInfer TRT-LLM MoE W13 weights and scales per half
- [#62552](https://github.com/sgl-project/sglang/pull/62552) [Perf] moe: Reuse one pre-allocated trtllm-gen workspace across NVFP4, FP8, and BF16
- [#62616](https://github.com/sgl-project/sglang/pull/62616) [Refactor] scheduler: Extract `DecodeTokenEstimator` and seal running budget

#### 🐛 New Issues
- [#62521](https://github.com/sgl-project/sglang/issues/62521) [Bug] `--quantization gguf` on a safetensors EXAONE model crashes `load_weights()` with raw `KeyError` 💬3
- [#62550](https://github.com/sgl-project/sglang/issues/62550) Work in progress: block-cost calibration and estimation for balanced PP 💬2
- [#62636](https://github.com/sgl-project/sglang/issues/62636) [Bug] chunked_prefill_size 16384 OOMs at mem-fraction 0.90: MoE intermediate_cache3 (1.69 GiB) exceeds free memory left after the KV pool 💬1
- [#62349](https://github.com/sgl-project/sglang/issues/62349) [RFC] Converged Model Loading Interface (Raw, Snapshot, VMM, and Live Updates) `RFC` 💬1
- [#62646](https://github.com/sgl-project/sglang/issues/62646) [Bug] speculative: Draft tree branches are extended with another branch's draft KV cache 💬1
- [#62438](https://github.com/sgl-project/sglang/issues/62438) [RFC][MoE] Activation-sparsity-aware routed GEMM2 for ReLU² and SwiGLU 💬1
- [#62559](https://github.com/sgl-project/sglang/issues/62559) [Bug] glm_loop (GLM-5.4 Day-0): scatter/gather index-out-of-bounds crash under concurrent prefills with attention context-parallel 💬1
- [#62554](https://github.com/sgl-project/sglang/issues/62554) [Bug] `--enable-linear-replayssm-spec` without a speculative algorithm crashes at startup on GDN models: `TypeError: unsupported operand type(s) for //: 'NoneType' and 'int'` 💬1
- [#62518](https://github.com/sgl-project/sglang/issues/62518) [Bug] `--quantization compressed-tensors` on an unquantized model crashes `get_quant_config()` with raw `TypeError` 💬1
- [#62519](https://github.com/sgl-project/sglang/issues/62519) [Bug] `--decode-log-interval 0` passes `ServerArgs` validation and crashes scheduler during decode with `ZeroDivisionError` 💬1
- [#62520](https://github.com/sgl-project/sglang/issues/62520) [Bug] Relative `--download-dir` crashes `get_lock()` with `FileNotFoundError` because `os.makedirs` is called on `os.path.dirname(lock_dir)` 💬1
- [#62522](https://github.com/sgl-project/sglang/issues/62522) [Bug] Empty `--init-expert-location ""` bypasses `ServerArgs` validation and crashes EPLB initialization with `JSONDecodeError` 💬1
- [#62523](https://github.com/sgl-project/sglang/issues/62523) [Bug] CPU-only `intel_amx` attention backend passes `ServerArgs` validation on CUDA and crashes with `AttributeError` after weight loading 💬1
- [#62524](https://github.com/sgl-project/sglang/issues/62524) [Bug] `--is-embedding` on `Lfm2ForCausalLM` / `Lfm2MoeForCausalLM` crashes scheduler with `AttributeError: 'LogitsProcessorOutput' object has no attribute 'embeddings'` 💬1
- [#62525](https://github.com/sgl-project/sglang/issues/62525) [Bug] Calling `Engine.generate()` with `--is-embedding` and Triton backend crashes scheduler with `AssertionError` in `decode_attention_fwd` 💬1
- [#62526](https://github.com/sgl-project/sglang/issues/62526) [Bug] `--enable-lora-overlap-loading` without `--enable-lora` crashes scheduler init after weight loading (`AttributeError: 'ModelRunner' object has no attribute 'lora_manager'`) 💬1
- [#62527](https://github.com/sgl-project/sglang/issues/62527) [Bug] Missing `ServerArgs` validation for `--mamba-track-interval`: `0` crashes late after weight loading and `< speculative_num_draft_tokens` raises bare `AssertionError` 💬1
- [#62528](https://github.com/sgl-project/sglang/issues/62528) [Bug] Empty `numa_node=[]` passes `ServerArgs` validation and crashes worker startup with `IndexError` 💬1
- [#62529](https://github.com/sgl-project/sglang/issues/62529) [Bug] `--is-embedding` on `PhiForCausalLM` crashes scheduler on first `encode()` with `TypeError: forward() got an unexpected keyword argument 'get_embedding'` 💬1
- [#62530](https://github.com/sgl-project/sglang/issues/62530) [Bug] `--debug-tensor-dump-output-folder` crashes after weight loading on models without a `.model` attribute (e.g., `EXAONE` uses `.transformer`) 💬1
- [#62469](https://github.com/sgl-project/sglang/issues/62469) [Bug] [NPU] GenericBlockSparseAttentionMetadata fails with errcode:1 (execute kernel param invalid) if called before first TP HCCL all_reduce on CANN 9.3 💬1
- [#62706](https://github.com/sgl-project/sglang/issues/62706) [Feature] Include a failed request count in server_traffic JSONL summaries
- [#62681](https://github.com/sgl-project/sglang/issues/62681) [Feature] RFC: Heterogeneous PD Disaggregation with Format-Converting Transfers
- [#62609](https://github.com/sgl-project/sglang/issues/62609) [Docs] Clarify beta input in KDA packed decode
- [#62594](https://github.com/sgl-project/sglang/issues/62594) [Bug] `--prefill-attention-backend qsa` on a model without QSA crashes at startup: `'MHATokenToKVPool' object has no attribute 'qsa_compress_ratio'`
- [#62517](https://github.com/sgl-project/sglang/issues/62517) [RFC] Remove unused in-loader offline quantization and legacy load paths `RFC` `breaking-change`
- [#62533](https://github.com/sgl-project/sglang/issues/62533) [NPU] Reduce host-bound bubble
- [#62398](https://github.com/sgl-project/sglang/issues/62398) [Feature] [RFC] Multi-Future Drafting (MFD) as a speculative-decoding plugin
- [#62420](https://github.com/sgl-project/sglang/issues/62420) [Feature] Unify inline MP4 video input support across Chat Completions, Messages and Responses
- [#62367](https://github.com/sgl-project/sglang/issues/62367) [Bug] [Embeddings] Matryoshka dimensions validation checks model_config.hidden_size instead of actual embedding output width, silently returning fewer dimensions than requested
- [#62350](https://github.com/sgl-project/sglang/issues/62350) [Proposal] [SAIL/PPU] DeepSeek-V4.1 TP=8 Rank-4 hidden-state amplification & DSPARK TARGET_VERIFY bad tokens (¾ / ½ / ¼)

#### 🔒 Closed Issues
- [#41076](https://github.com/sgl-project/sglang/issues/41076) [Bug] DeepSeek-V4.1-Flash + DSPARK: unbounded SparsePrefillWorkspace allocation OOM-crashes the whole TP group
- [#38515](https://github.com/sgl-project/sglang/issues/38515) sgl_kernel AOT: rmsnorm NoKernelImage on sm_75 while silu_and_mul / gelu_and_mul work (per-op cubin gap)
- [#54725](https://github.com/sgl-project/sglang/issues/54725) [Bug] Crash when `hicache_storage_backend` is set but the tree cache is a plain `RadixCache`: `'RadixCache' object has no attribute 'hicache_storage_pass_prefix_keys'`
- [#54851](https://github.com/sgl-project/sglang/issues/54851) [Bug] `--attention-backend flashmla` on a non-MLA model crashes with `'ModelConfig' object has no attribute 'kv_lora_rank'`
- [#58652](https://github.com/sgl-project/sglang/issues/58652) [Bug] `Qwen25Detector` and `TrinityDetector` silently drop tool calls (`("", [])`) in non-streaming when `\n` before `</tool_call>` is omitted, and strip `</tool_call>` from plain assistant text in streaming
- [#59117](https://github.com/sgl-project/sglang/issues/59117) [Feature] Support inline MP4 video input in Messages and Responses APIs
- [#58647](https://github.com/sgl-project/sglang/issues/58647) [Bug] `FlashAttentionBackend` (FA3) decode CUDA graph capture crashes at startup with `RuntimeError: scheduler_metadata must have shape (metadata_size)` on `head_dim=64` models (e.g. `LGAI-EXAONE/EXAONE-4.0-1.2B`)
- [#62521](https://github.com/sgl-project/sglang/issues/62521) [Bug] `--quantization gguf` on a safetensors EXAONE model crashes `load_weights()` with raw `KeyError`
- [#54867](https://github.com/sgl-project/sglang/issues/54867) [Bug] `--kv-canary` on hybrid linear-attention models crashes: no attacher registered for `HybridLinearKVPool`
- [#54854](https://github.com/sgl-project/sglang/issues/54854) [Bug] EAGLE/EAGLE3 speculative decoding on OPT crashes: `'OPTModel' object has no attribute 'embed_tokens'`
- [#55291](https://github.com/sgl-project/sglang/issues/55291) [Bug] Anthropic Messages streaming omits `delta.stop_sequence` when generation reaches `max_tokens`
- [#56143](https://github.com/sgl-project/sglang/issues/56143) [Bug] EAGLE initialization calls a missing LFM2 MoE model method
- [#58646](https://github.com/sgl-project/sglang/issues/58646) [Bug] Default breakable prefill CUDA graph silently captures `FalconH1ForCausalLM` Mamba2 layers without `@eager_on_graph`, corrupting 100% of outputs and producing `NaN` logprobs at step 0
- [#61294](https://github.com/sgl-project/sglang/issues/61294) [Bug] `RMSNorm.forward_cuda` omits dtype guard on default path and crashes on `--dtype float32`
- [#47242](https://github.com/sgl-project/sglang/issues/47242) [Bug] On Python 3.13, installing sglang 0.5.22 requires a Rust toolchain (hidden, undocumented, caused by outlines==0.1.11 → outlines_core==0.1.26 exact pin)
- [#56140](https://github.com/sgl-project/sglang/issues/56140) [Bug] OPT FP8 initialization fails during CUDA graph capture
- [#56153](https://github.com/sgl-project/sglang/issues/56153) [Bug] Engine initialization fails on LoRA paths that SGLang says it will ignore when LoRA is disabled
- [#58650](https://github.com/sgl-project/sglang/issues/58650) [Bug] `Llama32Detector.parse_streaming_increment()` silently drops 100% of tool-call arguments (`parameters=""`) on Python-dict tool calls containing `True`/`False`/`None` or single-quoted lists
- [#59547](https://github.com/sgl-project/sglang/issues/59547) [Bug] `RMSNorm(has_weight=False)` assigns an unregistered CPU tensor instead of `register_buffer`, crashing after `.to("cuda", dtype)`
- [#60035](https://github.com/sgl-project/sglang/issues/60035) [Bug] `BaseReasoningFormatDetector` non-streaming parser leaks raw `<think>` into `reasoning` when preceded by leading whitespace
- [#60037](https://github.com/sgl-project/sglang/issues/60037) [Bug] `sgl_kernel.prepare_moe_input` and `sgl_kernel.shuffle_rows` silently poison the CUDA stream (`cudaErrorInvalidValue`) on empty batches (`num_tokens == 0`)
- [#60569](https://github.com/sgl-project/sglang/issues/60569) [Bug] `BaseFormatDetector.parse_streaming_increment()` silently truncates pre-tool text before `bot_token` and permanently traps post-tool text when `_buffer` starts with `tool_call_separator` (`Qwen25Detector`, `TrinityDetector`)
- [#61296](https://github.com/sgl-project/sglang/issues/61296) [Bug] Triton `extend_attention_fwd` ignores `dtype` in SM86/SM89 tile heuristic and exceeds 100 KB shared memory on `--dtype float32`
- [#62636](https://github.com/sgl-project/sglang/issues/62636) [Bug] chunked_prefill_size 16384 OOMs at mem-fraction 0.90: MoE intermediate_cache3 (1.69 GiB) exceeds free memory left after the KV pool
- [#40624](https://github.com/sgl-project/sglang/issues/40624) [AMD][Feature] enable triton TLX
- [#47205](https://github.com/sgl-project/sglang/issues/47205) [Bug] Reasoning grammar gate never opens when the think-end marker splits under split_special_tokens
- [#47245](https://github.com/sgl-project/sglang/issues/47245) A retracted + re-prefilled request restarts its sampling-penalty and `min_new_tokens` history from zero, silently changing its output
- [#45525](https://github.com/sgl-project/sglang/issues/45525) [Bug] DeepSeek-V4-Flash: speculative and ordinary decoding produce different greedy outputs
- [#47213](https://github.com/sgl-project/sglang/issues/47213) [Bug] Qwen3.5 prefix-cache reuse changes logprobs with deterministic inference enabled
- [#47207](https://github.com/sgl-project/sglang/issues/47207) [Feature] Evaluate a fused DeepSeek-V4.1 mHC boundary for SM90 TP2 low-token decode
- [#62438](https://github.com/sgl-project/sglang/issues/62438) [RFC][MoE] Activation-sparsity-aware routed GEMM2 for ReLU² and SwiGLU
- [#54722](https://github.com/sgl-project/sglang/issues/54722) [Bug] `--attention-backend aiter` without aiter installed fails deep in forward with `NameError` instead of a clear startup error
- [#54727](https://github.com/sgl-project/sglang/issues/54727) [Bug] `speculative_algorithm="NONE"` is treated as enabled and crashes during startup or first output
- [#54850](https://github.com/sgl-project/sglang/issues/54850) [Bug] `--encoder-only` on a multimodal model crashes with `IndexError: list index out of range` while initializing the Triton KV pool
- [#54855](https://github.com/sgl-project/sglang/issues/54855) [Bug] EAGLE/NEXTN with omitted `--speculative-eagle-topk` crashes: `'>' not supported between instances of 'NoneType' and 'int'`
- [#55478](https://github.com/sgl-project/sglang/issues/55478) [Bug] EAGLE/NEXTN without `--speculative-num-draft-tokens` crashes in `compute_num_reserved_tokens`: `max()` compares `None` with `int`
- [#56139](https://github.com/sgl-project/sglang/issues/56139) [Bug] Transformers MoE model fails during CUDA graph capture on SGLang
- [#56141](https://github.com/sgl-project/sglang/issues/56141) [Bug] FP8 dummy loading reaches an unsupported Marlin tile shape
- [#56154](https://github.com/sgl-project/sglang/issues/56154) [Bug] Enabling LoRA on OPT-125M raises an AttributeError while computing the QKV buffer shape
- [#57156](https://github.com/sgl-project/sglang/issues/57156) [Bug] Non-streaming `detect_and_parse()` in 5 tool-call detectors (`hermes`, `cohere_command4`, `dots`, `lfm2`, `xing4_0`) silently drops all normal text between and after tool-call blocks
- [#57266](https://github.com/sgl-project/sglang/issues/57266) [Bug] `CohereCommand4Detector` reasoning streaming leaks echoed `<|START_THINKING|>` and silently drops final answer on multi-token chunks
- [#57691](https://github.com/sgl-project/sglang/issues/57691) [Bug] `ChatCompletionRequest.set_json_schema` raises unhandled `TypeError`/`AttributeError` (HTTP 500) and mutates caller input dict when `response_format.schema.properties` is `null` or non-dict
- [#58649](https://github.com/sgl-project/sglang/issues/58649) [Bug] `HermesDetector` and `Xing4_0Detector` silently drop intervening and post-tool assistant text in non-streaming `detect_and_parse` (diverging from streaming)
- [#59544](https://github.com/sgl-project/sglang/issues/59544) [Bug] `ModelConfig.__init__` crashes with unhandled `TypeError: 'NoneType' object is not subscriptable` when `hf_config.architectures` is missing/None
- [#59545](https://github.com/sgl-project/sglang/issues/59545) [Bug] `Olmo2ForCausalLM` (and `Exaone4ForCausalLM`) overrides force `attention_backend="fa3"` on Ampere/Ada (`device_sm >= 80`) even with `kv_cache_dtype="fp8_e4m3"`, crashing with `SIGQUIT`
- [#59546](https://github.com/sgl-project/sglang/issues/59546) [Bug] `RMSNorm.forward_cuda()` ignores `fp32_residual=True`, crashing on `(bf16, fp32)` residual and silently returning `bf16` residual on `(bf16, bf16)`
- [#60036](https://github.com/sgl-project/sglang/issues/60036) [Bug] `sgl_kernel.concat_mla_k` and `sgl_kernel.concat_mla_absorb_q` crash with `CUDA kernel launch failed: invalid argument` on empty batches (`num_tokens == 0`)
- [#60040](https://github.com/sgl-project/sglang/issues/60040) [Bug] `PhiForCausalLM`, `PersimmonForCausalLM`, and `GlmForCausalLM` swap `positions`/`forward_batch` arguments in `forward()`, crashing CUDA graph capture
- [#60041](https://github.com/sgl-project/sglang/issues/60041) [Bug] `renorm_triton` (`top_p_renorm_probs_triton` and `top_k_renorm_probs_triton`) silently diverges from CUDA kernel on boundary `top_p` and `top_k = -1`
- [#60570](https://github.com/sgl-project/sglang/issues/60570) [Bug] `SiluAndMul` and `GeluAndMul` unaligned-shape fallback in `activation.py` routes to `sgl_kernel`, which still crashes with `ValueError: The pointers must be multiple of 16 bytes.`
- [#61292](https://github.com/sgl-project/sglang/issues/61292) [Bug] `context_length <= 1` (`0` and `1`) passes `ServerArgs` validation and crashes KV cache initialization
- [#61293](https://github.com/sgl-project/sglang/issues/61293) [Bug] DeepSeek-only backends (`dsa`, `dsv4`) fail with late bare `AssertionError` after weight loading on non-DeepSeek models
- [#62197](https://github.com/sgl-project/sglang/issues/62197) [Bug] `--triton-attention-num-kv-splits 0` passes validation and causes `0/0` NaN decode outputs or CUDA `device-side assert`
- [#62518](https://github.com/sgl-project/sglang/issues/62518) [Bug] `--quantization compressed-tensors` on an unquantized model crashes `get_quant_config()` with raw `TypeError`
- [#62519](https://github.com/sgl-project/sglang/issues/62519) [Bug] `--decode-log-interval 0` passes `ServerArgs` validation and crashes scheduler during decode with `ZeroDivisionError`
- [#62520](https://github.com/sgl-project/sglang/issues/62520) [Bug] Relative `--download-dir` crashes `get_lock()` with `FileNotFoundError` because `os.makedirs` is called on `os.path.dirname(lock_dir)`
- [#62522](https://github.com/sgl-project/sglang/issues/62522) [Bug] Empty `--init-expert-location ""` bypasses `ServerArgs` validation and crashes EPLB initialization with `JSONDecodeError`
- [#62523](https://github.com/sgl-project/sglang/issues/62523) [Bug] CPU-only `intel_amx` attention backend passes `ServerArgs` validation on CUDA and crashes with `AttributeError` after weight loading
- [#62524](https://github.com/sgl-project/sglang/issues/62524) [Bug] `--is-embedding` on `Lfm2ForCausalLM` / `Lfm2MoeForCausalLM` crashes scheduler with `AttributeError: 'LogitsProcessorOutput' object has no attribute 'embeddings'`
- [#62525](https://github.com/sgl-project/sglang/issues/62525) [Bug] Calling `Engine.generate()` with `--is-embedding` and Triton backend crashes scheduler with `AssertionError` in `decode_attention_fwd`
- [#62526](https://github.com/sgl-project/sglang/issues/62526) [Bug] `--enable-lora-overlap-loading` without `--enable-lora` crashes scheduler init after weight loading (`AttributeError: 'ModelRunner' object has no attribute 'lora_manager'`)
- [#62527](https://github.com/sgl-project/sglang/issues/62527) [Bug] Missing `ServerArgs` validation for `--mamba-track-interval`: `0` crashes late after weight loading and `< speculative_num_draft_tokens` raises bare `AssertionError`
- [#62528](https://github.com/sgl-project/sglang/issues/62528) [Bug] Empty `numa_node=[]` passes `ServerArgs` validation and crashes worker startup with `IndexError`
- [#62529](https://github.com/sgl-project/sglang/issues/62529) [Bug] `--is-embedding` on `PhiForCausalLM` crashes scheduler on first `encode()` with `TypeError: forward() got an unexpected keyword argument 'get_embedding'`
- [#62530](https://github.com/sgl-project/sglang/issues/62530) [Bug] `--debug-tensor-dump-output-folder` crashes after weight loading on models without a `.model` attribute (e.g., `EXAONE` uses `.transformer`)
- [#56697](https://github.com/sgl-project/sglang/issues/56697) [Bug]: dllm_kv_pack.pack_prefix_current crashes with CUDA invalid argument when gridY >= 65536 (64K+ context)
- [#60240](https://github.com/sgl-project/sglang/issues/60240) Hybrid SWA static pool default ratio (0.1) causes premature retractions on tight KV budgets
- [#62316](https://github.com/sgl-project/sglang/issues/62316) [Bug] Muse Glimmer 1.5 NVFP4: VocabParallelEmbedding dispatch omits W4A16_NVFP4, embedding loads unquantized
- [#56760](https://github.com/sgl-project/sglang/issues/56760) [BUG] [NPU] Overlap full decode graph submission with the FIA KV-length update on Ascend
- [#59822](https://github.com/sgl-project/sglang/issues/59822) [Feature] Avoid Triton recompilation as DSpark decode batches shrink with paged SWA

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 141,118 · **Open issues:** 3,521 · **Last push:** 1h ago

On December 29, 2026, the release of version b13792 addressed a critical issue in OpenCL, fixing flash attention performance on Intel GPUs with contexts of 2048 tokens or more. Additionally, version b13789 improved the handling of the rotation position encoding (RoPE) by ensuring the magnitude factor is only applied once, preventing unwanted scaling during K-shifting. Key merged features included support for MiniCPM-o 5.5 in version #35686 and enhancements in kv-cache management with #34469. However, several new issues were reported, notably issue #36109, which highlights a regression affecting evaluation outputs from the Hexagon hardware.

#### 🚀 New Releases
- [b13792](https://github.com/ggml-org/llama.cpp/releases/tag/b13792) b13792
- [b13791](https://github.com/ggml-org/llama.cpp/releases/tag/b13791) b13791
- [b13789](https://github.com/ggml-org/llama.cpp/releases/tag/b13789) b13789
- [b13774](https://github.com/ggml-org/llama.cpp/releases/tag/b13774) b13774
- [b13773](https://github.com/ggml-org/llama.cpp/releases/tag/b13773) b13773
- [b13762](https://github.com/ggml-org/llama.cpp/releases/tag/b13762) b13762
- [b13760](https://github.com/ggml-org/llama.cpp/releases/tag/b13760) b13760
- [b13759](https://github.com/ggml-org/llama.cpp/releases/tag/b13759) b13759
- [b13758](https://github.com/ggml-org/llama.cpp/releases/tag/b13758) b13758
- [b13755](https://github.com/ggml-org/llama.cpp/releases/tag/b13755) b13755

#### ✅ Merged PRs
- [#35686](https://github.com/ggml-org/llama.cpp/pull/35686) [Model] Support MiniCPM-o 5.5 (text and vision)
- [#36129](https://github.com/ggml-org/llama.cpp/pull/36129) opencl : fix flash attention on Intel GPUs with a context of 2048 or more
- [#34469](https://github.com/ggml-org/llama.cpp/pull/34469) kv-cache : keep all SWA cells with --swa-full for slot save/restore
- [#35928](https://github.com/ggml-org/llama.cpp/pull/35928) rpc : do not offer rdma_cm on addresses without an RDMA device
- [#36012](https://github.com/ggml-org/llama.cpp/pull/36012) llama : do not re-apply the RoPE magnitude factor on K-shift
- [#36106](https://github.com/ggml-org/llama.cpp/pull/36106) cuda: skip the 16-column flash-attention kernel on Volta
- [#35854](https://github.com/ggml-org/llama.cpp/pull/35854) docs : fix preset examples after mmap removal
- [#35795](https://github.com/ggml-org/llama.cpp/pull/35795) chat : show the response_format schema to Muse Glimmer 1.5
- [#35511](https://github.com/ggml-org/llama.cpp/pull/35511) chat : add user message delimiter to the Ministral 3 parser
- [#34803](https://github.com/ggml-org/llama.cpp/pull/34803) cann: add AscendC kernel build support and the gdn op
- [#34070](https://github.com/ggml-org/llama.cpp/pull/34070) sycl: quantize a strided src1 in the layout MMVQ reads
- [#34978](https://github.com/ggml-org/llama.cpp/pull/34978) metal : rebuild and score the fa-vec table from archived sweep logs
- [#35676](https://github.com/ggml-org/llama.cpp/pull/35676) ggml-zendnn : fix build with exported CFLAGS, update ZenDNN
- [#35522](https://github.com/ggml-org/llama.cpp/pull/35522) ggml-cpu: Add powerpc MMA path for FP16 x FP32 mat_mul
- [#35203](https://github.com/ggml-org/llama.cpp/pull/35203) ggml-cpu : fix SpacemiT REPEAT source index for single-row sources
- [#35658](https://github.com/ggml-org/llama.cpp/pull/35658) ggml-cpu : initialize all SpacemiT flash attention row maxima
- [#35105](https://github.com/ggml-org/llama.cpp/pull/35105) ggml-cpu : skip conversion of inactive MUL_MAT_ID rows
- [#34851](https://github.com/ggml-org/llama.cpp/pull/34851) webgpu : fix Flash Attention workgroup memory usage calculation and tune KV_TILE
- [#33988](https://github.com/ggml-org/llama.cpp/pull/33988) webgpu : add TOP_K_MASK
- [#35758](https://github.com/ggml-org/llama.cpp/pull/35758) hexagon: support permuted src0/dst in binary ops
- [#35992](https://github.com/ggml-org/llama.cpp/pull/35992) vulkan: run ARGMAX as TOP_K with k = 1
- [#35529](https://github.com/ggml-org/llama.cpp/pull/35529) vulkan: split xe1 architecture enum and clean up xe path selection logic
- [#35987](https://github.com/ggml-org/llama.cpp/pull/35987) vulkan: process multiple GATED_DELTA_NET columns per subgroup on Intel
- [#34721](https://github.com/ggml-org/llama.cpp/pull/34721) vulkan: more rows for q8_0 dequant mat-vec on GCN when n > 1
- [#35945](https://github.com/ggml-org/llama.cpp/pull/35945) vulkan: add support for fp8 kv lightning indexer
- [#35935](https://github.com/ggml-org/llama.cpp/pull/35935) vulkan: allocate host buffers per device
- [#35902](https://github.com/ggml-org/llama.cpp/pull/35902) vulkan: fix a race on the matmul tile selectors
- [#35595](https://github.com/ggml-org/llama.cpp/pull/35595) vulkan: widen packed IQ fields before variable shifts
- [#35264](https://github.com/ggml-org/llama.cpp/pull/35264) vulkan: check shaderc support for extensions used by the shaders
- [#35040](https://github.com/ggml-org/llama.cpp/pull/35040) vulkan: Replace hand fusions with epilogue for MUL_MAT
- [#36021](https://github.com/ggml-org/llama.cpp/pull/36021) vendor : update cpp-httplib-0.73.0
- [#35548](https://github.com/ggml-org/llama.cpp/pull/35548) CUDA: few-row MMQ for F8_E4M3 MUL_MAT_ID
- [#34310](https://github.com/ggml-org/llama.cpp/pull/34310) CUDA: pipeline quantized MoE MMQ
- [#35585](https://github.com/ggml-org/llama.cpp/pull/35585) app: run llama serve without a model as the service
- [#33248](https://github.com/ggml-org/llama.cpp/pull/33248) llama_moe_cache: add disk-backed host cache
- [#36048](https://github.com/ggml-org/llama.cpp/pull/36048) convert : merge shared-input weights in pre-quantized Qwen3.5/Qwen4 checkpoints
- [#36114](https://github.com/ggml-org/llama.cpp/pull/36114) ui: clarify voice setup and dictate over selected text
- [#35798](https://github.com/ggml-org/llama.cpp/pull/35798) model : scale the input of ssm_out in plamo2
- [#36068](https://github.com/ggml-org/llama.cpp/pull/36068) CUDA: refactor MMVQ kernel configuration
- [#35946](https://github.com/ggml-org/llama.cpp/pull/35946) convert : use ReLU for DistilBERT classification
- [#36123](https://github.com/ggml-org/llama.cpp/pull/36123) convert, quantize : force plamo2 ssm_out to BF16/F32
- [#36069](https://github.com/ggml-org/llama.cpp/pull/36069) jinja : support dotted attribute paths in filters
- [#33869](https://github.com/ggml-org/llama.cpp/pull/33869) convert : merge LoRA halves of shared-input tensors for Qwen linear attention
- [#36066](https://github.com/ggml-org/llama.cpp/pull/36066) jinja : fix capitalize and title across string parts
- [#36061](https://github.com/ggml-org/llama.cpp/pull/36061) minimax-m3 : fix M3.1 GGUF compatibility when indexer metadata is absent
- [#35831](https://github.com/ggml-org/llama.cpp/pull/35831) jinja : parse float filter strings like jinja2
- [#35855](https://github.com/ggml-org/llama.cpp/pull/35855) convert : register Terminus-1 BPE pre-tokenizer hash (spark2_5)
- [#36083](https://github.com/ggml-org/llama.cpp/pull/36083) llama: restore the scheduler reservation after decoding device embeddings
- [#35898](https://github.com/ggml-org/llama.cpp/pull/35898) server: save the outgoing conversation to the prompt cache
- [#35361](https://github.com/ggml-org/llama.cpp/pull/35361) CUDA: BF16 for the Inkling 2 SiTU and depth mix fusions
- [#35998](https://github.com/ggml-org/llama.cpp/pull/35998) sycl: fix TIMESTEP_EMBEDDING padding for an odd dim

#### 🐛 New Issues
- [#36109](https://github.com/ggml-org/llama.cpp/issues/36109) Eval bug: Hexagon HMX gives wrong output for Qwen2.5-Coder-3B Q4_0 (regression since d5bbcd1f3) 💬3
- [#36124](https://github.com/ggml-org/llama.cpp/issues/36124) ggml-quants: Q6_K / Q5_K / Q4_K underflow fp16 super-block scale d to 0 on small-magnitude blocks (while format can hold them at 2-9% RMS error) 💬1
- [#36108](https://github.com/ggml-org/llama.cpp/issues/36108) Misc. bug: llama-server: two requests that share a prompt prefix can wait for each other forever
- [#36174](https://github.com/ggml-org/llama.cpp/issues/36174) Eval bug: CANN 9.3 RMSNorm fails with rstd/x shape dims 3 and 4 `bug-unconfirmed`
- [#36170](https://github.com/ggml-org/llama.cpp/issues/36170) Misc. bug: `Models Backend Check / metal` fails on `master` `bug`
- [#36128](https://github.com/ggml-org/llama.cpp/issues/36128) Eval bug: OpenCL flash attention gives garbage on Intel GPUs once the context reaches about 2k tokens
- [#36151](https://github.com/ggml-org/llama.cpp/issues/36151) Eval bug: Gemma 3 4B Q4_K_M accuracy regression on HIP/RDNA2 after #35431 `bug-unconfirmed`
- [#36148](https://github.com/ggml-org/llama.cpp/issues/36148) Compile bug: HIP Clang 24 rejects ggml_cuda_get_physical_warp_size in mma.cuh `bug-unconfirmed`
- [#36145](https://github.com/ggml-org/llama.cpp/issues/36145) Misc. bug: Kaspersky flags llama-server.exe as PDM:Exploit.Win32.Generic.nblk (False Positive) `bug-unconfirmed`
- [#36140](https://github.com/ggml-org/llama.cpp/issues/36140) Misc. bug: jinja join filter fails on null and boolean items, HTTP 500 for some tool schemas
- [#36101](https://github.com/ggml-org/llama.cpp/issues/36101) Misc. bug: qwen4exp SYCL - PLE/engram n-gram tables CPU-resident, decode streams them from host RAM (BF16 4.6 tok/s, single 128 GB Max 1550) `bug-unconfirmed`

#### 🔒 Closed Issues
- [#26873](https://github.com/ggml-org/llama.cpp/issues/26873) Eval bug: Glimmer consumes more memory and prefill slows down after first mmproj use
- [#30944](https://github.com/ggml-org/llama.cpp/issues/30944) DeepSeek-V4.1-Flash (PR #30817): single-token output corruption when a cached prompt prefix is reused (Engram n-gram history)
- [#35119](https://github.com/ggml-org/llama.cpp/issues/35119) Compile bug: Compiling llama.cpp with vulkan+zendnn backends results in "failed to set dynamic section sizes: bad value" linker error
- [#30093](https://github.com/ggml-org/llama.cpp/issues/30093) Eval bug: glm5-next + `--spec-type draft-dflash` aborts on first request: `GGML_ASSERT(t_layer_inp[il] != nullptr)` (glm5-next never sets `t_layer_inp`)
- [#31685](https://github.com/ggml-org/llama.cpp/issues/31685) SYCL AOT (GGML_SYCL_DEVICE_ARCH=arl-h) produces garbage output (GGGG...) for models > 4 GB, fixed by buffer size flag
- [#33757](https://github.com/ggml-org/llama.cpp/issues/33757) Eval bug: Vulkan pinned host buffer always belongs to device 0, so a discrete GPU behind an unused iGPU gets no pinned uploads
- [#34935](https://github.com/ggml-org/llama.cpp/issues/34935) Bug: opencl: FlashAttention programs bypass the on-disk kernel cache and recompile on every launch
- [#31875](https://github.com/ggml-org/llama.cpp/issues/31875) Eval (or rather model) bug: Please implement a workaround for GLM-5.3-Flash reasoning degrading into a stream of hmm hmm hmm
- [#31923](https://github.com/ggml-org/llama.cpp/issues/31923) llama-server hangs at startup with --fim-qwen-1.5b-default (build 12202)
- [#32272](https://github.com/ggml-org/llama.cpp/issues/32272) Feature Request: Still no support for Clover-35B-A3B-Preview?
- [#31555](https://github.com/ggml-org/llama.cpp/issues/31555) CUDA: on Volta, FA dispatch for DKQ=576 picks a 16-column MMA kernel (no sm_70 code) when gqa_ratio % 16 == 8
- [#32283](https://github.com/ggml-org/llama.cpp/issues/32283) Eval bug: MTP draft context fails to allocate when the build carries a second backend that sees other GPUs
- [#34632](https://github.com/ggml-org/llama.cpp/issues/34632) Misc. bug: peg-native chat parser throws std::runtime_error on valid JSON key reordering (arguments before name) and trailing text
- [#33843](https://github.com/ggml-org/llama.cpp/issues/33843) Misc. bug: convert_lora_to_gguf.py writes unmerged attn_qkv / attn_gate (and ssm_beta / ssm_alpha) for Qwen4 / Qwen3.5-family LoRAs, but base GGUFs only have the merged attn_qkv_gate / ssm_beta_alpha, so the adapter fails to load
- [#36128](https://github.com/ggml-org/llama.cpp/issues/36128) Eval bug: OpenCL flash attention gives garbage on Intel GPUs once the context reaches about 2k tokens
- [#35930](https://github.com/ggml-org/llama.cpp/issues/35930) Eval bug: `llama_kv_cache::build_rope_shift` re-applies `rp.attn_factor` on every KV context shift, causing exponential key-norm compounding (`mscale^(N+1)`)
- [#35834](https://github.com/ggml-org/llama.cpp/issues/35834) Misc. bug: preset.ini examples in docs/preset.md fail with "option 'mmap' not recognized"
- [#35712](https://github.com/ggml-org/llama.cpp/issues/35712) DeepSeek-V4.1-Flash IQ1_S/IQ1_M
- [#35941](https://github.com/ggml-org/llama.cpp/issues/35941) Eval bug: DistilBertForSequenceClassification silently applies `tanh` instead of `ReLU` in the classification head (`--pooling rank`), corrupting logits and inverting rank order
- [#35782](https://github.com/ggml-org/llama.cpp/issues/35782) Eval bug: PLaMo 2 aborts when the context is created (tensor buffer not set)
- [#36065](https://github.com/ggml-org/llama.cpp/issues/36065) jinja : capitalize and title filters reset state at string part boundaries
- [#35732](https://github.com/ggml-org/llama.cpp/issues/35732) Misc. bug: MiniMax-M3.1 GGUFs fail to load when indexer metadata is absent

### Ollama (`ollama/ollama`)

**Stars:** 191,772 · **Open issues:** 5,433 · **Last push:** <1h ago

On December 29, 2026, Ollama reported no new releases; however, several key pull requests were merged to enhance functionality and address issues. Notable changes include the addition of middleware to report final prompt sizes and enforce maximum output tokens in web searches, as well as modifications in the OpenAI integration to identify output-limited responses as incomplete. Additionally, improvements were made in the launch process concerning timeout tests for Codex commands. Among new issues, a significant accessibility request was raised to add an option for a non-rounded UI, highlighting its urgent nature for user experience enhancements.

#### ✅ Merged PRs
- [#20163](https://github.com/ollama/ollama/pull/20163) middleware: report final prompt size as responses web search input usage
- [#20831](https://github.com/ollama/ollama/pull/20831) middleware: enforce max_output_tokens across responses web searches
- [#20514](https://github.com/ollama/ollama/pull/20514) openai: report output-limited responses as incomplete
- [#21023](https://github.com/ollama/ollama/pull/21023) launch: wait for the command in Codex restore timeout tests

#### 🐛 New Issues
- [#21030](https://github.com/ollama/ollama/issues/21030) logutil: home folder itself is not shortened in logs
- [#21002](https://github.com/ollama/ollama/issues/21002) [Proposal] Add CONTRIBUTING.zh-CN — fixed $20 in USDT/USDC
- [#21003](https://github.com/ollama/ollama/issues/21003) ollama run silently aborts with empty output when thinking hits num_ctx
- [#20999](https://github.com/ollama/ollama/issues/20999) Support Valo in Ollama Apps and `ollama launch`
- [#20998](https://github.com/ollama/ollama/issues/20998) Add an option to disable border radius (non-rounded UI) — urgent accessibility/UX request

#### 🔒 Closed Issues
- [#11500](https://github.com/ollama/ollama/issues/11500) Structured output breaks with string literals containing double-quotes
- [#21002](https://github.com/ollama/ollama/issues/21002) [Proposal] Add CONTRIBUTING.zh-CN — fixed $20 in USDT/USDC

### LiteLLM (`BerriAI/litellm`)

**Stars:** 66,322 · **Open issues:** 6,502 · **Last push:** <1h ago

On December 29, 2026, there were no new releases for LiteLLM, but several notable pull requests were merged, including a fix to floor the maxTokens for all OpenAI GPT models on Converse in #62221 and enhancements to model metadata auditing with #62102. The team also added features for Anthropic, such as preferring saved Claude subscriptions over API keys in #62188, while performance improvements were made with backports like #62219, which shrinks runtime. Among new issues, #62032 highlighted a significant bug where the SQS logger removes events from the queue before send completion, causing lost logs in case of send failures. Overall, the day was marked by routine updates and crucial fixes, particularly impacting functionality and performance.

#### ✅ Merged PRs
- [#62102](https://github.com/BerriAI/litellm/pull/62102) fix(cost-map): rolling model metadata audit (2026-12-28)
- [#62221](https://github.com/BerriAI/litellm/pull/62221) fix(bedrock): floor maxTokens at 16 for every OpenAI GPT model on Converse
- [#62188](https://github.com/BerriAI/litellm/pull/62188) feat(anthropic): prefer a saved Claude subscription over the deployment api key
- [#62219](https://github.com/BerriAI/litellm/pull/62219) perf(host-python): backport #62194 to rc/1.117.0 to shrink the runtime
- [#61634](https://github.com/BerriAI/litellm/pull/61634) fix(azure-di): name the field path in OCR pages, features, and outputContentFormat errors
- [#45609](https://github.com/BerriAI/litellm/pull/45609) feat(bedrock)!: bridge OpenAI model function tools with reasoning to native /responses instead of Converse
- [#59617](https://github.com/BerriAI/litellm/pull/59617) fix(image_generation): read text from every prompt part a hook writes
- [#62209](https://github.com/BerriAI/litellm/pull/62209) fix(anthropic): keep retry-after and rate-limit reset headers on mapped 429 errors
- [#58927](https://github.com/BerriAI/litellm/pull/58927) fix(router): cool down only the failing Kubernetes pod, not its whole deployment
- [#60832](https://github.com/BerriAI/litellm/pull/60832) fix(proxy): hide team secret_manager_settings credentials in team and organization responses
- [#59644](https://github.com/BerriAI/litellm/pull/59644) fix(anthropic): drop unsupported output_config.effort under any drop_params, using a custom name's base_model
- [#62194](https://github.com/BerriAI/litellm/pull/62194) perf(host-python): share PyO3 delivery for pending futures
- [#62206](https://github.com/BerriAI/litellm/pull/62206) fix(responses): keep Azure Entra credentials out of the bridged Responses request body
- [#61611](https://github.com/BerriAI/litellm/pull/61611) fix(responses): drop Codex's Responses-Lite marker when the socket sends a turn to another model
- [#62108](https://github.com/BerriAI/litellm/pull/62108) test(e2e): run agent conversations on every new model before it reaches the cost map
- [#62176](https://github.com/BerriAI/litellm/pull/62176) feat(cost-map): add databricks zero data retention Claude Fable 5.1 and Claude Fable 5.2
- [#62200](https://github.com/BerriAI/litellm/pull/62200) docs(skills): add 5 flagship user-facing agent skills under .github/skills/
- [#62193](https://github.com/BerriAI/litellm/pull/62193) fix(proxy): let admins connect their own Claude Code account
- [#58693](https://github.com/BerriAI/litellm/pull/58693) feat(otel): stamp allowlisted spend_logs_metadata keys on the v2 server span
- [#62191](https://github.com/BerriAI/litellm/pull/62191) feat(gradium): add speech-to-text support
- [#62168](https://github.com/BerriAI/litellm/pull/62168) fix(responses): backport #61733, #61855, #61861, #61851, #61971, #61978, and #62063 to rc/1.116.0
- [#62190](https://github.com/BerriAI/litellm/pull/62190) test: backport #62113, #62114, #62166, and #62169 to rc/1.117.0
- [#61946](https://github.com/BerriAI/litellm/pull/61946) test(translation): cover every chat completions param on OpenAI with drop_params on and off
- [#58679](https://github.com/BerriAI/litellm/pull/58679) feat(proxy): add no_log_mode so no-log can redact instead of skipping callbacks
- [#62156](https://github.com/BerriAI/litellm/pull/62156) fix(proxy): respect a key's disabled callbacks on background response billing events
- [#61351](https://github.com/BerriAI/litellm/pull/61351) fix(messages): bill a content policy fallback to Claude from Claude's own reply
- [#62192](https://github.com/BerriAI/litellm/pull/62192) fix(rust-bridge): backport #62172 to rc/1.117.0 so PyInstaller apps start
- [#62172](https://github.com/BerriAI/litellm/pull/62172) fix(rust-bridge): add an import statement for the native runtime so PyInstaller apps start
- [#62161](https://github.com/BerriAI/litellm/pull/62161) fix(responses): replay every thinking block on client tool call turns (lts/1.108.x backport of #60872)
- [#47694](https://github.com/BerriAI/litellm/pull/47694) fix(proxy)!: send the mapped Azure AI Search index name on the azure_ai passthrough
- [#59578](https://github.com/BerriAI/litellm/pull/59578) feat(model-catalog): read bedrock_converse_min_max_tokens so cost map rows that set it pass the guard
- [#62175](https://github.com/BerriAI/litellm/pull/62175) feat(cost-map): add wandb Inkling-2-Small
- [#62115](https://github.com/BerriAI/litellm/pull/62115) fix(proxy): return 400 when a user is already in the organization
- [#62174](https://github.com/BerriAI/litellm/pull/62174) fix(cost-map): price fal_ai Flux 3 images by resolution
- [#62142](https://github.com/BerriAI/litellm/pull/62142) feat(cli): connect a Claude subscription with one command
- [#62169](https://github.com/BerriAI/litellm/pull/62169) test(websearch_interception): answer the final no-tools Bedrock call in the capped streamed turn test
- [#62171](https://github.com/BerriAI/litellm/pull/62171) test(spend): sort the tag rollup by byte order in the per-user analytics tests
- [#62166](https://github.com/BerriAI/litellm/pull/62166) test(spend): sort the user agent tag rollup by byte order
- [#62165](https://github.com/BerriAI/litellm/pull/62165) fix(proxy): restore WITHOUT_ROLES_SCOPE_KEY on admin MCP gateway requests
- [#62046](https://github.com/BerriAI/litellm/pull/62046) fix(responses): preserve unknown extra_body keys in chat-to-responses bridge
- [#62162](https://github.com/BerriAI/litellm/pull/62162) test(router): read sync usage across a minute change in the limit parity test
- [#62123](https://github.com/BerriAI/litellm/pull/62123) fix(proxy): support qualified fallback paths and admin router settings updates
- [#61219](https://github.com/BerriAI/litellm/pull/61219) refactor(ui): migrate team bulk and Control Plane forms onto form kit
- [#61283](https://github.com/BerriAI/litellm/pull/61283) refactor(ui): migrate skill, artifact, and Lens forms onto form kit
- [#62153](https://github.com/BerriAI/litellm/pull/62153) fix(responses): backport tool follow-up, cost header, Vault read and silent_model fixes to rc/1.116.0
- [#62157](https://github.com/BerriAI/litellm/pull/62157) fix(router): route /v1/systemone only to deployments whose provider serves it
- [#61690](https://github.com/BerriAI/litellm/pull/61690) fix(auth): check pass-through routes by the handler that serves them
- [#62145](https://github.com/BerriAI/litellm/pull/62145) docs(agents): require newest-model live proof for PRs that drop or reorder provider content
- [#58845](https://github.com/BerriAI/litellm/pull/58845) fix(router): cool down a retry or fallback target that fails before its provider call
- [#62148](https://github.com/BerriAI/litellm/pull/62148) fix(cost-map): stop listing /v1/batch for OpenAI models the Batch API rejects
- [#62147](https://github.com/BerriAI/litellm/pull/62147) fix(docker): bump PgBouncer to 1.26.2 and keep the passwordless collector starting on rc/1.116.0 (backport #61154 and #61441)
- [#62137](https://github.com/BerriAI/litellm/pull/62137) feat(anthropic): attribute LiteLLM subscription requests
- [#59649](https://github.com/BerriAI/litellm/pull/59649) fix(messages): send a PDF returned in a tool_result to chat providers as a file part
- [#62127](https://github.com/BerriAI/litellm/pull/62127) feat(provider plugins): let a plugin serve /v1/systemone and /v1/decisions
- [#62131](https://github.com/BerriAI/litellm/pull/62131) fix(anthropic): backport #60994, #61090, #61118, #61320, #61365, #61394, #61570, #61642 and #61709 to rc/1.116.0 for Claude thinking and text order
- [#62099](https://github.com/BerriAI/litellm/pull/62099) fix(policies)!: keep default attachments on hooks that no override claims
- [#62093](https://github.com/BerriAI/litellm/pull/62093) feat(mcp): backport #52885 to rc/1.117.0
- [#62135](https://github.com/BerriAI/litellm/pull/62135) fix(vertex_ai): keep numeric and mixed-length batch custom_ids on every output row
- [#62136](https://github.com/BerriAI/litellm/pull/62136) test(ui): backport #62132 to rc/1.117.0 to fix the UI e2e suite
- [#61162](https://github.com/BerriAI/litellm/pull/61162) fix(guardrails): keep a custom tool custom when a guardrail edits its description on /v1/responses
- [#62132](https://github.com/BerriAI/litellm/pull/62132) test(ui): match the browser tests to the current Models, MCP, Usage, and Guardrails pages
- [#62134](https://github.com/BerriAI/litellm/pull/62134) feat(packaging)!: backport #58544, #58469, #58538, #58472, and #58553 to rc/1.117.0
- [#60759](https://github.com/BerriAI/litellm/pull/60759) fix(proxy)!: reject request-body AWS credentials and region for AWS model groups without opt-in
- [#59138](https://github.com/BerriAI/litellm/pull/59138) feat(logging): per-facility log levels and a structured access log
- [#61204](https://github.com/BerriAI/litellm/pull/61204) fix(guardrails): apply tool_permission code execution rules to the code execution an attached file turns on
- [#58553](https://github.com/BerriAI/litellm/pull/58553) refactor(packaging): build litellm-core and litellm-proxy with uv build
- [#58472](https://github.com/BerriAI/litellm/pull/58472) feat(packaging)!: ship universal SDK wheels with a matching native runtime
- [#58538](https://github.com/BerriAI/litellm/pull/58538) refactor(test): check the Windows SDK wheel and its declared runtime together
- [#58469](https://github.com/BerriAI/litellm/pull/58469) feat(packaging): add litellm-runtime package
- [#58544](https://github.com/BerriAI/litellm/pull/58544) refactor(packaging): give the standalone distribution build its own workflow
- [#61388](https://github.com/BerriAI/litellm/pull/61388) fix(proxy)!: a team admin can't add a model to an access group that models outside their team are in
- [#60815](https://github.com/BerriAI/litellm/pull/60815) feat(model-catalog): read the bedrock_converse_supports_sampling_params cost map field
- [#61215](https://github.com/BerriAI/litellm/pull/61215) refactor(ui): migrate budget group and default forms onto form kit
- [#61176](https://github.com/BerriAI/litellm/pull/61176) feat(proxy): add per-user Claude Code connections for subscription traffic
- [#62104](https://github.com/BerriAI/litellm/pull/62104) fix(opencode): answer unsigned tool calls, cache repeats and log failed streams on native OpenCode Go generateContent
- [#61213](https://github.com/BerriAI/litellm/pull/61213) fix(guardrails): scan custom tool input in Responses replies for Cisco AI Defense
- [#57355](https://github.com/BerriAI/litellm/pull/57355) fix(responses): drop background_options on the chat completions bridge like background
- [#60983](https://github.com/BerriAI/litellm/pull/60983) fix(proxy): warn when an IP allowlist relies on forwarded headers from 127.0.0.1
- [#62114](https://github.com/BerriAI/litellm/pull/62114) test(spend): read the team member counter under the unescaped key Redis stores
- [#62112](https://github.com/BerriAI/litellm/pull/62112) test(router): keep a live router's pre-call check claim out of later unit tests
- [#59886](https://github.com/BerriAI/litellm/pull/59886) feat(proxy,cli): add zero-config local coding-agent mode (`litellm --local`) and `lite --local` bridge
- [#62113](https://github.com/BerriAI/litellm/pull/62113) test(providers): walk opencode chat and the opencode embedding routes on the wire
- [#62015](https://github.com/BerriAI/litellm/pull/62015) perf(mcp): read each toolset once per MCP listing
- [#61339](https://github.com/BerriAI/litellm/pull/61339) refactor(ui): migrate agent change, MCP vendor, and credential edit forms to form kit

#### 🐛 New Issues
- [#62032](https://github.com/BerriAI/litellm/issues/62032) SQS logger removes events from the queue before the sends finish, so a failed send loses the log `llm translation` `priority:p2` `lift:small` `domain:observability` 💬4
- [#62037](https://github.com/BerriAI/litellm/issues/62037) fix: guard .isdigit() with .isascii() before int() conversion to avoid ValueError on Unicode superscripts `bug` `llm translation` `priority:p2` `lift:small` 💬2
- [#62042](https://github.com/BerriAI/litellm/issues/62042) [Feature]: Option to reject requests when the Customer Management free tier limit is reached `enhancement` `llm translation` `priority:p3` `lift:medium` 💬1
- [#62041](https://github.com/BerriAI/litellm/issues/62041) [Bug]: Admin UI fails to load behind Authelia ForwardAuth due to missing session cookie on UI config request `bug` `domain:ui` `priority:p2` `lift:small` 💬2
- [#62019](https://github.com/BerriAI/litellm/issues/62019) [Bug]: Anthropic tool_result changes shape with string vs one-part list tool content, breaking prompt cache prefix `llm translation` `domain:llm-translation` `provider:anthropic` `priority:p2` 💬2
- [#62096](https://github.com/BerriAI/litellm/issues/62096) [Bug]: Chat-to-Responses bridge forwards azure_ad_token in extra_body to Azure /openai/responses after #62046 `llm translation` `regression` `domain:llm-translation` `provider:azure` 💬1
- [#62073](https://github.com/BerriAI/litellm/issues/62073) OpenAI shuts down whisper-1 on February 26, 2027 (caching_handler.py) `llm translation` `provider:openai` `priority:p3` `lift:small` 💬1
- [#62079](https://github.com/BerriAI/litellm/issues/62079) [Bug]: Azure OpenAI image edits send azure_ad_token in the request body `llm translation` `provider:azure` `priority:p2` `lift:small` 💬1
- [#62074](https://github.com/BerriAI/litellm/issues/62074) [Bug]: Admin UI says "No budget limits this key" for a key limited by budget_limits windows 💬1
- [#62054](https://github.com/BerriAI/litellm/issues/62054) [Bug]: since v1.115, importing litellm makes every id() call 4x slower (filelock 4.3.2 audit hook) `regression` `domain:sdk` `priority:p0` `lift:small` 💬1
- [#62044](https://github.com/BerriAI/litellm/issues/62044) [Bug]: Lowest-cost router skips usage counters when model_info is null `bug` `domain:routing` `priority:p2` `lift:small` 💬1
- [#62218](https://github.com/BerriAI/litellm/issues/62218) [Bug]: vLLM pass-through authentication fails on 1.108 LTS – Backport request for #46861 `bug` `llm translation`
- [#62216](https://github.com/BerriAI/litellm/issues/62216) [Bug]: Bedrock Converse drops the task-budgets-2026-03-13 beta, so output_config.task_budget returns 400 `llm translation`
- [#62071](https://github.com/BerriAI/litellm/issues/62071) OpenAI shuts down gpt-4o-mini-transcribe on February 26, 2027 (RealtimePlayground.tsx) `llm translation` `domain:ui` `provider:openai` `priority:p3`
- [#62072](https://github.com/BerriAI/litellm/issues/62072) OpenAI shuts down gpt-4o-transcribe on February 26, 2027 (transformation.py) `llm translation` `provider:openai` `priority:p3` `lift:small`
- [#62124](https://github.com/BerriAI/litellm/issues/62124) [Bug]: LLM-as-a-Judge guardrail configuration cannot be edited in Admin UI `bug` `domain:ui` `priority:p2` `lift:small`
- [#62059](https://github.com/BerriAI/litellm/issues/62059) [Bounty Proposal][Docs] Simplified Chinese (zh-CN) README — US$75 `enhancement` `domain:unknown` `priority:p3` `lift:small`
- [#62026](https://github.com/BerriAI/litellm/issues/62026) [Bug]: OpenAI's code interpreter containers are never billed on /v1/responses, and file search is billed once per answer `llm translation` `provider:openai` `priority:p2` `lift:small`

#### 🔒 Closed Issues
- [#47918](https://github.com/BerriAI/litellm/issues/47918) [Bug]: /v1/responses rejects spec-valid assistant history messages (output_text parts) with HTTP 500
- [#54855](https://github.com/BerriAI/litellm/issues/54855) [Bug]: /v1/responses with Anthropic reorders thinking and text blocks on replay, Claude 5.x then rejects the conversation (thinking block bound to a different conversation)
- [#62032](https://github.com/BerriAI/litellm/issues/62032) SQS logger removes events from the queue before the sends finish, so a failed send loses the log
- [#61985](https://github.com/BerriAI/litellm/issues/61985) [Bug]: Zero per-key model_rpm_limit / model_tpm_limit is treated as unlimited in parallel_request_limiter
- [#59769](https://github.com/BerriAI/litellm/issues/59769) [Bug]: Severe performance regression after upgrading LiteLLM to v1.114.1
- [#59635](https://github.com/BerriAI/litellm/issues/59635) [Bug]: Anthropic output_config.effort ignores drop_params on the call or deployment
- [#60797](https://github.com/BerriAI/litellm/issues/60797) [Bug]: Responses WebSocket sends a virtual key alias to provider selection on the first frame
- [#62096](https://github.com/BerriAI/litellm/issues/62096) [Bug]: Chat-to-Responses bridge forwards azure_ad_token in extra_body to Azure /openai/responses after #62046
- [#62074](https://github.com/BerriAI/litellm/issues/62074) [Bug]: Admin UI says "No budget limits this key" for a key limited by budget_limits windows
- [#62054](https://github.com/BerriAI/litellm/issues/62054) [Bug]: since v1.115, importing litellm makes every id() call 4x slower (filelock 4.3.2 audit hook)
- [#61488](https://github.com/BerriAI/litellm/issues/61488) [Bug]: Cached streaming chat completions come back without logprobs
- [#62044](https://github.com/BerriAI/litellm/issues/62044) [Bug]: Lowest-cost router skips usage counters when model_info is null
- [#58075](https://github.com/BerriAI/litellm/issues/58075) [Feature]: opencode_go: forward the client's own x-opencode-session instead of dropping it

### Unsloth (`unslothai/unsloth`)

**Stars:** 85,639 · **Open issues:** 1,160 · **Last push:** <1h ago

On December 29, 2026, Unsloth released version v0.1.943-beta, introducing Unsloth Dynamic v3.5 along with a unified creative studio for images, audio, and video, allowing users to edit images, create videos, and produce audio content seamlessly. Significant merged updates include optimizations for model performance, such as the implementation of 4-bit models which now process prompts up to three times faster, and improvements in resource management on various hardware configurations. Notably, a major bug issue was reported regarding the desktop app lagging during long conversations, highlighting potential performance concerns that may affect user experience. Additionally, ongoing issues with the Muse Glimmer model's token generation speed were also noted, further emphasizing the need for troubleshooting in response to recent updates.

#### 🚀 New Releases
- [v0.1.943-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.943-beta) Unsloth Dynamic v3.5 + Reimagined Images + Audio + Video

#### ✅ Merged PRs
- [#27625](https://github.com/unslothai/unsloth/pull/27625) Studio tests: the temporary chat image test no longer reads another test's job
- [#27915](https://github.com/unslothai/unsloth/pull/27915) Studio: load NumPy only when a draft head is built, so the sandbox checks run again
- [#27907](https://github.com/unslothai/unsloth/pull/27907) 4-bit models answer several prompts up to 3 times as fast with bitsandbytes
- [#27890](https://github.com/unslothai/unsloth/pull/27890) Studio: Gemma-4-26B on a Tesla T4 keeps memory free while two long chats grow
- [#27894](https://github.com/unslothai/unsloth/pull/27894) Vision training: a smaller `max_length` in SFTConfig now shortens the rows
- [#27882](https://github.com/unslothai/unsloth/pull/27882) Loading without internet from your own `cache_dir` works on a graphics card
- [#27888](https://github.com/unslothai/unsloth/pull/27888) A LoRA is kept when KTO, ORPO, CPO or BCO also get a peft_config
- [#27900](https://github.com/unslothai/unsloth/pull/27900) Studio: UNSLOTH_QSA_ALLFIT_LIMIT=off also lifts llama.cpp's own limit for Qwen4
- [#27897](https://github.com/unslothai/unsloth/pull/27897) Studio: Qwen4 UD-IQ3_XXS on a Linux RTX 4090 reads prompts 1.3x faster with several chats
- [#27878](https://github.com/unslothai/unsloth/pull/27878) Studio on Macs: Qwen3.5-9B and 4B write 1.1x to 2x faster with their own draft head
- [#27885](https://github.com/unslothai/unsloth/pull/27885) One question at a time: answers over 256 tokens come up to 58% sooner on GeForce cards and the A100
- [#27896](https://github.com/unslothai/unsloth/pull/27896) Studio: the launch table knows the Qwen4 model files of 12-28, and a daily check turns red when files change
- [#27893](https://github.com/unslothai/unsloth/pull/27893) Respawn cancel test: wait for the retry itself instead of 0.2 seconds
- [#27857](https://github.com/unslothai/unsloth/pull/27857) A second LoRA added with add_adapter trains in float32 like the first one
- [#27883](https://github.com/unslothai/unsloth/pull/27883) Studio: Qwen4 UD-Q4_K_S on a free RTX 3090 writes up to 2.5x faster with its drafter again (Linux)
- [#27864](https://github.com/unslothai/unsloth/pull/27864) Studio: Qwen4 on an NVIDIA card in a PC with 16 GB of RAM no longer loses a reply when two long chats run at once
- [#27874](https://github.com/unslothai/unsloth/pull/27874) Expert parallel tests: Gemma 4 no longer fails by chance
- [#27866](https://github.com/unslothai/unsloth/pull/27866) GRPO with vLLM and 4-bit models works without the bitsandbytes package on the most used NVIDIA cards
- [#27873](https://github.com/unslothai/unsloth/pull/27873) Installer tests CI: start when unsloth/_windows_signed_files.py changes, so the prompt test can read it
- [#27867](https://github.com/unslothai/unsloth/pull/27867) Linux and Mac without bitsandbytes: load_in_8bit = True also works where it stopped with an error
- [#27859](https://github.com/unslothai/unsloth/pull/27859) Trainers say so when peft_config is given but the model has no LoRA
- [#27868](https://github.com/unslothai/unsloth/pull/27868) Load a CUDA kernel also when it is a new thread's first CUDA call
- [#27863](https://github.com/unslothai/unsloth/pull/27863) Chat sampling tests: a save of one test no longer lands in a later one
- [#27871](https://github.com/unslothai/unsloth/pull/27871) Gemma 4 MoE GGUFs with an "all-linear" LoRA merge directly too
- [#27752](https://github.com/unslothai/unsloth/pull/27752) Studio: keep the latest turn navigation lines visible in the visual novel view
- [#27797](https://github.com/unslothai/unsloth/pull/27797) Small 4-bit models without bitsandbytes: plain generate gets faster
- [#27869](https://github.com/unslothai/unsloth/pull/27869) LoRA with activation rounding and dropout: answers come from the model that is trained
- [#27865](https://github.com/unslothai/unsloth/pull/27865) Tesla T4 without bitsandbytes: small 4-bit models write 1.5 to 1.7x faster in plain transformers
- [#27848](https://github.com/unslothai/unsloth/pull/27848) Tensor parallel GRPO and RLOO train on the same answers on every card
- [#27862](https://github.com/unslothai/unsloth/pull/27862) Studio: Qwen4 on an RTX 5090 reads prompts 1.3x faster with several chats
- [#27860](https://github.com/unslothai/unsloth/pull/27860) Studio: a failed import names the library that Smart App Control blocked
- [#27771](https://github.com/unslothai/unsloth/pull/27771) Without internet, a model that is on your disk loads at once instead of after 90 seconds or not at all
- [#27798](https://github.com/unslothai/unsloth/pull/27798) RTX Spark in WSL2: training no longer takes the memory of the whole PC
- [#27861](https://github.com/unslothai/unsloth/pull/27861) Studio: connected apps stay signed in with fastmcp 4.2.12
- [#27838](https://github.com/unslothai/unsloth/pull/27838) NVFP4 and FP8 checkpoints made with ModelOpt 0.33 or older load
- [#27796](https://github.com/unslothai/unsloth/pull/27796) FastLanguageModel: small LoRA updates also arrive with dropout, some target_modules only, or several adapters
- [#27678](https://github.com/unslothai/unsloth/pull/27678) Linux and Mac without bitsandbytes and without a graphics card: large models load in 4-bit, and the 8-bit optimizers run
- [#27805](https://github.com/unslothai/unsloth/pull/27805) LoRA GGUF export: same files with llama.cpp converters that join two projections
- [#27790](https://github.com/unslothai/unsloth/pull/27790) Optional: train a LoRA with the activation rounding of an MXFP4, W8A8 or FP8 checkpoint
- [#27793](https://github.com/unslothai/unsloth/pull/27793) Gemma 4 MoE GGUFs merge directly on cards without bf16 too
- [#27837](https://github.com/unslothai/unsloth/pull/27837) Tokenized streams without column names train in the default settings
- [#27845](https://github.com/unslothai/unsloth/pull/27845) Mamba and Falcon Mamba load on a GPU again, and every LoRA adapter on them trains with Transformers 5
- [#27849](https://github.com/unslothai/unsloth/pull/27849) Studio: Qwen4 on a 24 GB NVIDIA card keeps memory free while two long chats grow
- [#27844](https://github.com/unslothai/unsloth/pull/27844) Multi-GPU: every rank keeps the right RoPE for each layer type (Gemma 3 and 4 with Transformers 5.0 to 5.15)
- [#27426](https://github.com/unslothai/unsloth/pull/27426) Installs with uv on torch 2.4 to 2.6 get the setuptools Triton needs
- [#27745](https://github.com/unslothai/unsloth/pull/27745) Studio: NemoChonk chat titles and medium effort no longer fail with "reasoning_effort must be low, high or max"
- [#27804](https://github.com/unslothai/unsloth/pull/27804) Studio: a question in a long chat at its compaction line still gets the earlier turns that match it
- [#25496](https://github.com/unslothai/unsloth/pull/25496) Studio: route QwenCloud Token Plan keys to their endpoint
- [#27801](https://github.com/unslothai/unsloth/pull/27801) Studio: an empty recording is refused as too short also without librosa; backend CI uses Studio's NumPy cap
- [#27806](https://github.com/unslothai/unsloth/pull/27806) Studio: take back the lower prompt floor for Qwen4 on 10 and 12 GB Radeon cards (#27787)
- [#27800](https://github.com/unslothai/unsloth/pull/27800) Security audit: baseline the reviewed NumPy 2.6.0 test helper site in the package scan
- [#27784](https://github.com/unslothai/unsloth/pull/27784) Trainer.predict() works again on rows without labels
- [#27774](https://github.com/unslothai/unsloth/pull/27774) A LoRA trained on a GGUF model survives the export to Q4 through a 16-bit merge
- [#27785](https://github.com/unslothai/unsloth/pull/27785) FP8, NVFP4 and MXFP8 MoE checkpoints load correctly with Transformers 5.0 to 5.14 too
- [#27788](https://github.com/unslothai/unsloth/pull/27788) Studio: Gemma-4-26B on a 16 GB Radeon card keeps more memory free with two long chats at once (ROCm, Linux)
- [#27789](https://github.com/unslothai/unsloth/pull/27789) Installers: an install with UNSLOTH_HOME gets whisper and the small audio runtime
- [#27787](https://github.com/unslothai/unsloth/pull/27787) Studio: Qwen4 UD-Q4_K_XL on 10 and 12 GB Radeon cards keeps its prompt speed after a long chat (ROCm, Linux)
- [#27773](https://github.com/unslothai/unsloth/pull/27773) GRPO on TRL 0.24 and 0.25: one start token in rendered prompts
- [#27783](https://github.com/unslothai/unsloth/pull/27783) Studio: Qwen4 UD-Q4_K_S on a free RTX 4090 writes 1.2 to 2.9x faster with its drafter again, and UD-Q4_K_M keeps 300 MiB of video memory free (Linux)
- [#27782](https://github.com/unslothai/unsloth/pull/27782) Windows with Smart App Control: signed copies take the place of unsigned libraries
- [#27786](https://github.com/unslothai/unsloth/pull/27786) Studio: Piper speech works on NVIDIA cards again
- [#27705](https://github.com/unslothai/unsloth/pull/27705) offload_layers: ModelOpt and MXFP4 expert checkpoints load when layers go to disk
- [#27761](https://github.com/unslothai/unsloth/pull/27761) DeepSeek-V4.1: fp8, mxfp4, mxfp4a16 and nvfp4 exports work after LoRA training
- [#27776](https://github.com/unslothai/unsloth/pull/27776) Studio: a picture or a short prompt beside a long chat with Qwen4 no longer fills the card (NVIDIA, Linux and Windows)
- [#27777](https://github.com/unslothai/unsloth/pull/27777) Studio: turn the faster Qwen4 prompt settings for 16 GB RTX 50 cards in older PCs on again (1.3 to 1.7x)
- [#27781](https://github.com/unslothai/unsloth/pull/27781) Studio: the glow on starter and voice cards follows the interface size
- [#27772](https://github.com/unslothai/unsloth/pull/27772) Studio on Windows: keep an idle model in the graphics memory of an AMD integrated GPU while the screen is off
- [#27775](https://github.com/unslothai/unsloth/pull/27775) Studio: the glow on starter and voice cards keeps to the rounded corners on macOS
- [#27750](https://github.com/unslothai/unsloth/pull/27750) Studio: the first answer after a start no longer waits for the look-up model when words are enough
- [#27762](https://github.com/unslothai/unsloth/pull/27762) Studio: transparent training pictures keep their content
- [#27765](https://github.com/unslothai/unsloth/pull/27765) Studio: Qwen4 UD-IQ3_XXS writes 1.05x faster on a 12 GB RTX 30 (Linux)
- [#27766](https://github.com/unslothai/unsloth/pull/27766) Studio on Windows: Qwen4 with 16-bit K/V writes about 4% faster on a 32 GB RTX 50
- [#27769](https://github.com/unslothai/unsloth/pull/27769) Installers: new installs get PyTorch 2.14 again (2026.12.17 names one torch range per platform)
- [#27767](https://github.com/unslothai/unsloth/pull/27767) Studio tests: two launch tests on main count the rows of #27753, #27754 and #27755 together
- [#27759](https://github.com/unslothai/unsloth/pull/27759) Studio: the CSS layer order no longer depends on which style sheet loads first (Composer compatibility red on main)
- [#27688](https://github.com/unslothai/unsloth/pull/27688) NemoChonk: merged 16-bit saves work, also with LoRA on the experts
- [#27763](https://github.com/unslothai/unsloth/pull/27763) Security audit: re-pin reviewed unsloth-zoo 2026.12.14 sites in the package scan baseline
- [#27755](https://github.com/unslothai/unsloth/pull/27755) Studio: Qwen4 reads long prompts 1.10 to 1.16x faster on a 16 GB RTX 50 that also runs a desktop
- [#27754](https://github.com/unslothai/unsloth/pull/27754) Studio: Qwen4 UD-Q4_K_M keeps 636 MiB of a 16 GB RX 9060 XT free with a full context (ROCm, Linux)
- [#27709](https://github.com/unslothai/unsloth/pull/27709) Without bitsandbytes: 4-bit models answer 8 prompts up to 3.7 times as fast
- [#27753](https://github.com/unslothai/unsloth/pull/27753) Studio: Gemma-4-26B on Radeon returns to a long chat at once and leaves more of a 12 or 16 GB card free (ROCm, Linux)
- [#27751](https://github.com/unslothai/unsloth/pull/27751) Tests: three checks on main that fail by timing (Compare copy, upload slots, sign-in redirect)
- [#27760](https://github.com/unslothai/unsloth/pull/27760) Installers: pin unsloth>=2026.12.17 and unsloth-zoo>=2026.12.14
- [#27758](https://github.com/unslothai/unsloth/pull/27758) Studio: Qwen4 reads long prompts batch by batch again on a 16 GB RTX 50 card in an older PC
- [#27748](https://github.com/unslothai/unsloth/pull/27748) Studio on Windows: Qwen4 keeps 131,072 tokens of context on 12 GB RTX 40 and RTX 30 cards too
- [#27747](https://github.com/unslothai/unsloth/pull/27747) Studio tests: count only the test's own sleeps, not those of other threads
- [#27749](https://github.com/unslothai/unsloth/pull/27749) Studio: Inkling 2 writes 1.12x faster after long prompts on Strix Halo with 128 GB
- [#27723](https://github.com/unslothai/unsloth/pull/27723) Studio: a long tool run with large logs needs less memory for its notes, same text
- [#27717](https://github.com/unslothai/unsloth/pull/27717) Studio: web search gives up on a silent engine after 20 s instead of waiting out the whole tool timeout (#27701)
- [#27741](https://github.com/unslothai/unsloth/pull/27741) Studio on Windows: Qwen4 keeps 131,072 tokens of context on a 12 GB RTX 50 that also drives the desktop
- [#27746](https://github.com/unslothai/unsloth/pull/27746) Studio images: Recipe in the picture menu, pill menu rows and calmer strip thumbnails
- [#27743](https://github.com/unslothai/unsloth/pull/27743) Studio: show turn navigation in assistant and character chats
- [#27744](https://github.com/unslothai/unsloth/pull/27744) NemoChonk writes answers with Transformers 5.18 again
- [#27737](https://github.com/unslothai/unsloth/pull/27737) Studio: Qwen4 on a free RTX 3090 keeps about 300 MiB more video memory free with 65,536 tokens of context or less (Linux)
- [#27376](https://github.com/unslothai/unsloth/pull/27376) Studio: after a compaction, facts asked for in other words are found, and a correction comes with them
- [#27738](https://github.com/unslothai/unsloth/pull/27738) Frontend dependency test: run its cases in a copy, not in the real source folder
- [#27731](https://github.com/unslothai/unsloth/pull/27731) Studio: Qwen4's DFlash drafter goes beside the whole model only on cards where it was timed (Linux)
- [#27736](https://github.com/unslothai/unsloth/pull/27736) Update test starts PowerShell through the shared runner
- [#27734](https://github.com/unslothai/unsloth/pull/27734) RTX 50 cards: leave it to the driver how it loads older GPU code
- [#27735](https://github.com/unslothai/unsloth/pull/27735) Revert #27703: text inside a damaged tool call could run as a call of its own
- [#27728](https://github.com/unslothai/unsloth/pull/27728) Studio tests: the chat browser test reads the new Live monitor layout
- [#27670](https://github.com/unslothai/unsloth/pull/27670) Studio on Windows: the first pictures of a new INT8 image model no longer fail because the PC's memory is full
- [#27732](https://github.com/unslothai/unsloth/pull/27732) Studio: Qwen4 on an RTX 4090 keeps enough video memory free with 65,536 tokens of context or less too (Linux)
- [#27729](https://github.com/unslothai/unsloth/pull/27729) Studio updates no longer stop with "npm run build failed"
- [#27730](https://github.com/unslothai/unsloth/pull/27730) RTX 50 cards: 4-bit models with bitsandbytes answer 8 prompts at full speed again
- [#27720](https://github.com/unslothai/unsloth/pull/27720) Studio: Qwen4 UD-Q4_K_M keeps about 300 MiB more video memory free on an RTX 4090 whose memory is partly in use, or with a long context picked by hand (Linux)
- [#27727](https://github.com/unslothai/unsloth/pull/27727) Gemma 4 trained from its GGUF exports straight into the same quantization
- [#27725](https://github.com/unslothai/unsloth/pull/27725) Studio: cleaner Create card under the composer, and Favorites filter options in one menu
- [#27687](https://github.com/unslothai/unsloth/pull/27687) Studio: a new Audio page, plus favorites, sorting and a one-picture view
- [#27722](https://github.com/unslothai/unsloth/pull/27722) GGUF LoRA export test: compare the model's own save methods, not PeftModel's
- [#27363](https://github.com/unslothai/unsloth/pull/27363) Studio: warn when a GPU stops responding
- [#27718](https://github.com/unslothai/unsloth/pull/27718) Studio tests: 8-bit K/V picked by hand on an RTX 4090 adds one more switch
- [#27719](https://github.com/unslothai/unsloth/pull/27719) Studio tests: MCP connector tests no longer read the developer's own Codex and Claude folders
- [#27339](https://github.com/unslothai/unsloth/pull/27339) Studio: Live monitor leads with model speed and GPU, finds more GPUs and keeps its history
- [#27716](https://github.com/unslothai/unsloth/pull/27716) Studio: Qwen4 reads long prompts about 1.3x faster after a reply on two NVIDIA cards
- [#25409](https://github.com/unslothai/unsloth/pull/25409) Studio: set up MCP servers and skills with one plain form each
- [#27703](https://github.com/unslothai/unsloth/pull/27703) Studio: a tool call with a damaged tag runs as the model meant it, or is asked for again
- [#27704](https://github.com/unslothai/unsloth/pull/27704) Studio: Low VRAM and Balanced video without PyTorch no longer fill the RAM
- [#27715](https://github.com/unslothai/unsloth/pull/27715) MLX backend tests: the stand-in follows zoo's new private helpers by itself
- [#27714](https://github.com/unslothai/unsloth/pull/27714) Studio tests: three outdated or unrealistic tests on main pass again
- [#27708](https://github.com/unslothai/unsloth/pull/27708) Studio tests: the stored launch plans use llama.cpp b13729-mix-2232914
- [#27710](https://github.com/unslothai/unsloth/pull/27710) NVFP4 and static FP8 exports no longer download and run Hub kernels, and work without a network again
- [#27394](https://github.com/unslothai/unsloth/pull/27394) Studio: audio links in managed training data use the guarded download
- [#27712](https://github.com/unslothai/unsloth/pull/27712) Studio: long tool runs spend less time on the notes of a compaction, same text
- [#27707](https://github.com/unslothai/unsloth/pull/27707) Studio: Qwen4 on a 24 GB RTX 30 / 40 no longer gets longer drafts without the video memory they need
- [#27698](https://github.com/unslothai/unsloth/pull/27698) Gemma 4 in FP8, INT8 or INT4: training with offload_layers works, and several GPUs use gradient checkpointing
- [#27706](https://github.com/unslothai/unsloth/pull/27706) NEFTune test: skip GRPO below TRL 0.20.0, where Unsloth refuses it
- [#27647](https://github.com/unslothai/unsloth/pull/27647) Studio video: try another LoRA on LTX or Wan without loading the model again
- [#27643](https://github.com/unslothai/unsloth/pull/27643) Studio: loading a model over another account's no longer shows its name
- [#27685](https://github.com/unslothai/unsloth/pull/27685) offload_layers: compressed-tensors checkpoints keep their weights when layers go to disk
- [#27690](https://github.com/unslothai/unsloth/pull/27690) Studio: Qwen4 reads long prompts 1.07 to 1.13x faster on a 24 GB RTX 4090
- [#27694](https://github.com/unslothai/unsloth/pull/27694) Studio: a long chat is checked faster before a request
- [#27697](https://github.com/unslothai/unsloth/pull/27697) Studio: a long tool run in a temporary chat no longer waits seconds before each step
- [#27649](https://github.com/unslothai/unsloth/pull/27649) Studio: a new SDXL picture size no longer waits for a compile
- [#27702](https://github.com/unslothai/unsloth/pull/27702) Studio: Qwen4 writes about 2% faster on a 24 GB RTX 40 under Linux, 4% after long prompts
- [#27684](https://github.com/unslothai/unsloth/pull/27684) Studio: transformers and MLX models no longer read the whole prompt again to count it
- [#27691](https://github.com/unslothai/unsloth/pull/27691) Studio: Qwen4 on an RTX 3090 that also drives a desktop keeps about 200 MiB more video memory free and copies text 1.39x faster
- [#27663](https://github.com/unslothai/unsloth/pull/27663) Studio: image and video models load offline after the cache folder was changed
- [#27639](https://github.com/unslothai/unsloth/pull/27639) Studio on Linux: MiniMax-H3 video runs with the INT8 model on 16 GB Radeon RX 9000 cards in a PC with 32 GB of RAM
- [#27696](https://github.com/unslothai/unsloth/pull/27696) Studio: Claude Desktop on a local model asks before a command, and quits when you disconnect
- [#27543](https://github.com/unslothai/unsloth/pull/27543) Generated Hub model cards no longer claim an Apache-2.0 license
- [#27692](https://github.com/unslothai/unsloth/pull/27692) unsloth start codex --app opens the ChatGPT app, which holds Codex now
- [#27695](https://github.com/unslothai/unsloth/pull/27695) Studio tests: the LTX-2.5 encoder check builds a real client
- [#27700](https://github.com/unslothai/unsloth/pull/27700) Studio: Gemma-4-26B writes up to 8% faster in long chats on an RTX 4090 with two or four chat slots
- [#27675](https://github.com/unslothai/unsloth/pull/27675) model.save_lora and PiSSA / LoRA-GA saves no longer read the layers on disk back into memory
- [#27642](https://github.com/unslothai/unsloth/pull/27642) Studio: the name of a private image or video LoRA stays with the accounts that may use it
- [#27662](https://github.com/unslothai/unsloth/pull/27662) Studio: the Create page checks follow the new page, and the red checks on main pass again
- [#27473](https://github.com/unslothai/unsloth/pull/27473) Studio: stop giving Muse Glimmer less context with a q4_0 or q8_0 KV cache than with Auto
- [#27693](https://github.com/unslothai/unsloth/pull/27693) Studio: Qwen4 files that were not timed keep their old launch on a 32 GB RTX 50 under Linux
- [#27465](https://github.com/unslothai/unsloth/pull/27465) Studio: reload the last used model on the engine saved for it
- [#27689](https://github.com/unslothai/unsloth/pull/27689) Studio: Inkling 2 writes up to 7% faster and Gemma-4-26B reads prompts 3% faster on a 32 GB Radeon
- [#27683](https://github.com/unslothai/unsloth/pull/27683) Studio: Qwen4 with DFlash2 picked by hand reads long prompts 1.3 to 1.4x faster on a card that holds the whole model
- [#27652](https://github.com/unslothai/unsloth/pull/27652) Studio: with two equal cards, changing a LoRA no longer loses the second card
- [#27375](https://github.com/unslothai/unsloth/pull/27375) Studio: index long whole numbers in spreadsheets as digits
- [#27682](https://github.com/unslothai/unsloth/pull/27682) Studio: a model with a value set by hand loads as fast as before again
- [#27674](https://github.com/unslothai/unsloth/pull/27674) Studio: Qwen4 with 8-bit K/V writes about 7% faster on a 32 GB RTX 50 under Windows
- [#27673](https://github.com/unslothai/unsloth/pull/27673) Llama 4 and Nemotron 3 Omni: DPO and KTO no longer stop at the first step
- [#27679](https://github.com/unslothai/unsloth/pull/27679) Studio: other Qwen4 files and WSL2 keep their old launch on a 24 GB RTX 40 that also drives a desktop
- [#27644](https://github.com/unslothai/unsloth/pull/27644) Studio: the first edit after a picture is 27% faster with MiniMax-H3-Image on two 16 GB cards
- [#27681](https://github.com/unslothai/unsloth/pull/27681) Studio tests: batched video clips are compared without the last rounding step
- [#27657](https://github.com/unslothai/unsloth/pull/27657) fix(studio): keep a moved adapter out of Hub exports and remove more old files
- [#27671](https://github.com/unslothai/unsloth/pull/27671) Studio: two measured llama.cpp switches turn on for Inkling 2 on Radeon
- [#27677](https://github.com/unslothai/unsloth/pull/27677) Tests: the RLOO ratio check and the Docker start log check no longer depend on the machine
- [#27467](https://github.com/unslothai/unsloth/pull/27467) unsloth start: send Pi's thinking level to the model
- [#27555](https://github.com/unslothai/unsloth/pull/27555) NEFTune: keep the noise out of teacher, reference and old-policy scores
- [#27665](https://github.com/unslothai/unsloth/pull/27665) Studio: picking the drafter that Auto would take starts Auto's launch, not a slower one
- [#27676](https://github.com/unslothai/unsloth/pull/27676) Studio: tidy Model providers and remove the switch that turned them all off
- [#27640](https://github.com/unslothai/unsloth/pull/27640) Studio: Qwen4 reads prompts 1.4 to 1.6x faster on a 12 GB RTX 40 card with a desktop on it
- [#27659](https://github.com/unslothai/unsloth/pull/27659) A mixture-of-experts model trained from its GGUF is merged straight into the GGUF, without a 16-bit copy
- [#27638](https://github.com/unslothai/unsloth/pull/27638) Studio video: after a LoRA change without a new load, Load again no longer loads the whole model
- [#27672](https://github.com/unslothai/unsloth/pull/27672) Saving a gpt-oss LoRA is fast again with PEFT 0.22
- [#27669](https://github.com/unslothai/unsloth/pull/27669) Studio: Qwen4 on an RTX 4090 that also drives a desktop reads prompts 1.09 to 1.19x faster and copies text 1.5x faster
- [#27450](https://github.com/unslothai/unsloth/pull/27450) Tests: MiniMax-H3 and other image and video tests set the memory reading that Studio uses
- [#27655](https://github.com/unslothai/unsloth/pull/27655) Clef training on several GPUs: only one process writes the checkpoint
- [#27631](https://github.com/unslothai/unsloth/pull/27631) Studio on Windows: a Ryzen AI Max with 96 GB for the GPU loads LTX-2.5 without filling the RAM
- [#27468](https://github.com/unslothai/unsloth/pull/27468) Studio: Use as persona updates the card's persona and makes it the default
- [#27661](https://github.com/unslothai/unsloth/pull/27661) Studio: Czech and 14 more languages can be picked for dictation
- [#27628](https://github.com/unslothai/unsloth/pull/27628) Studio on Windows: GGUF picture and video models load 3 to 7 seconds faster
- [#27666](https://github.com/unslothai/unsloth/pull/27666) Studio: Qwen4 with 8-bit K/V on an RTX 3090 reads prompts 1.14x faster and keeps 381 MiB of video memory free, not 123
- [#27660](https://github.com/unslothai/unsloth/pull/27660) Studio: gpt-oss chats that quote a turn marker are also trained to stop
- [#17268](https://github.com/unslothai/unsloth/pull/17268) FP8 loads: faster 16-bit load of MoE checkpoints with separate experts, one index read per load
- [#27667](https://github.com/unslothai/unsloth/pull/27667) Studio: Qwen4 writes up to 9% faster on a 32 GB RTX 50 under Linux
- [#27668](https://github.com/unslothai/unsloth/pull/27668) CI: the weekly Windows installer comparison runs again when main moved on
- [#27617](https://github.com/unslothai/unsloth/pull/27617) Studio on a Mac: published Z-Image LoRAs are applied in full, and one that cannot work is refused before the download
- [#27604](https://github.com/unslothai/unsloth/pull/27604) Studio: Load again uses the second card once more after it was lost
- [#27658](https://github.com/unslothai/unsloth/pull/27658) Studio: Qwen3.8-27B and Qwen4 write faster on Strix Halo (ROCm, Linux)
- [#26468](https://github.com/unslothai/unsloth/pull/26468) Studio: JSON mode works with Muse Glimmer on MLX
- [#27653](https://github.com/unslothai/unsloth/pull/27653) Studio: say what a feature downloads the first time it is used
- [#27645](https://github.com/unslothai/unsloth/pull/27645) gpt-oss and 4-bit packed Llama models load with offload_layers when RAM is small
- [#27648](https://github.com/unslothai/unsloth/pull/27648) Studio: stop marking an intact GGUF as Partial after a failed or cancelled update
- [#27609](https://github.com/unslothai/unsloth/pull/27609) Studio on Linux: MiniMax-H3 video leaves about 2 GB more RAM free on a PC with 32 GB
- [#27612](https://github.com/unslothai/unsloth/pull/27612) Studio: changing the LoRA of a loaded MiniMax-H3 video model gives the old LoRA's RAM back
- [#27627](https://github.com/unslothai/unsloth/pull/27627) Studio: Qwen4 UD-IQ3_XXS answers long prompts up to 1.26x sooner on 8 GB NVIDIA cards
- [#27654](https://github.com/unslothai/unsloth/pull/27654) 4-bit GRPO without vLLM on an A100: steps take 20 to 50% less time
- [#27651](https://github.com/unslothai/unsloth/pull/27651) Windows: updating removes the old unsloth.exe that Smart App Control blocks
- [#27650](https://github.com/unslothai/unsloth/pull/27650) Windows installer: leave out the unsigned language plugin it never uses
- [#27637](https://github.com/unslothai/unsloth/pull/27637) Studio: Qwen4 UD-IQ3_XXS keeps saved chats on a Radeon PC with 32 GB of RAM (ROCm)
- [#27629](https://github.com/unslothai/unsloth/pull/27629) DPO and KTO: a resumed run keeps the model it was compared against
- [#27641](https://github.com/unslothai/unsloth/pull/27641) Studio: Qwen4 on an 8 GB NVIDIA card keeps 416 MiB free, not 128, and reads most prompts faster
- [#27636](https://github.com/unslothai/unsloth/pull/27636) DPO and KTO on mixture of experts models that are split over two cards: training no longer stops at the first step
- [#27626](https://github.com/unslothai/unsloth/pull/27626) Studio: Kaggle T4 keeps 256 MiB free with Qwen4 and 8-bit K/V
- [#27521](https://github.com/unslothai/unsloth/pull/27521) NemoChonk: offload_layers no longer refuses MXFP4 expert layers it spilled to disk at load
- [#27566](https://github.com/unslothai/unsloth/pull/27566) Radeon RX 9000: 16-bit weight gradients no longer stop with a memory fault or hang
- [#27632](https://github.com/unslothai/unsloth/pull/27632) Studio: tell when another program takes the graphics memory of a loaded model (Windows)
- [#27597](https://github.com/unslothai/unsloth/pull/27597) Studio: a MiniMax-H3 clip follows the shape of its start photo when no size is given
- [#27541](https://github.com/unslothai/unsloth/pull/27541) DeepSeek-V4.1: offload_layers no longer refuses MXFP4 expert layers it spilled to disk at load
- [#27630](https://github.com/unslothai/unsloth/pull/27630) Studio: 8-bit K/V on a 16 GB RTX 40 and 5-bit K/V on a 16 GB RTX 50 read Qwen4 prompts 1.1 to 1.35x faster

#### 🐛 New Issues
- [#27739](https://github.com/unslothai/unsloth/issues/27739) [Bug] Desktop app lags on very long conversations, WebKitWebProcess ~100% CPU `feature request` `bug` 💬3
- [#27904](https://github.com/unslothai/unsloth/issues/27904) [Bug] v0.1.943, Qwen-Image-2.1 int8, RAM not released between image runs, queued runs slow down `feature request` `bug` 💬2
- [#27884](https://github.com/unslothai/unsloth/issues/27884) [Bug] Muse Glimmer 1.5 4q dropped 50% token generation speed on Tesla P100 after the latest updates `feature request` `bug` 💬2
- [#27877](https://github.com/unslothai/unsloth/issues/27877) [Feature] Recipe is missing from the right-hand sidebar `feature request` 💬1
- [#27791](https://github.com/unslothai/unsloth/issues/27791) [Bug] Studio: the image reccomended models opens a CUDA context to show download sizes, holding .2GB until restart `feature request` `bug` 💬1
- [#27701](https://github.com/unslothai/unsloth/issues/27701) [Bug] [Studio Bug] web_search tool hangs for the full 120s timeout and returns "No results found" even though the search endpoint is reachable in ~1.5s (stale HTTP/2 connections to search.brave.com reused by the backend) `feature request` `bug` 💬1
- [#27699](https://github.com/unslothai/unsloth/issues/27699) [Bug] [Studio Bug] NemoChonk-Nano-95B-A7B-Preview vision: every image request fails with non-finite logits ("corrupted output, cache reset"); retries then fail with Jinja 500 "reasoning_effort must be low, high or max" `feature request` `bug` 💬1
- [#27924](https://github.com/unslothai/unsloth/issues/27924) [Bug] fast_rope_embedding silently misreads per-sequence cos / sin tables of shape [batch, seq_len, head_dim]
- [#27921](https://github.com/unslothai/unsloth/issues/27921) [Bug] fast_rope_embedding returns wrong values when cos / sin are not contiguous in the last dimension
- [#27920](https://github.com/unslothai/unsloth/issues/27920) [Feature] Training LLM from scratch `feature request`
- [#27872](https://github.com/unslothai/unsloth/issues/27872) [Bug] Images can no longer be manually reordered `feature request` `bug`
- [#27870](https://github.com/unslothai/unsloth/issues/27870) [Bug] Denoising preview disappears when selecting another image `feature request` `bug`
- [#27858](https://github.com/unslothai/unsloth/issues/27858) [Bug] Generated images are automatically selected as the reference `feature request` `bug`
- [#27795](https://github.com/unslothai/unsloth/issues/27795) [Feature Request] Allow custom OpenAI-compatible providers to opt into prefix-cache-preserving MCP tool discovery
- [#27792](https://github.com/unslothai/unsloth/issues/27792) MCP OAuth sign-in fails silently (window closes instantly) for servers without RFC 7591 dynamic registration - e.g. Home Assistant MCP integration
- [#27803](https://github.com/unslothai/unsloth/issues/27803) [Feature] Adding a saved prompt to an existing one in image generation `feature request`
- [#27780](https://github.com/unslothai/unsloth/issues/27780) [Feature] Add ability to set character cards as your chosen persona for chat `feature request`
- [#27770](https://github.com/unslothai/unsloth/issues/27770) [Feature] Native TOON (Token-Oriented Object Notation) parsing for MCP tool calls in Unsloth Desktop `feature request`
- [#27768](https://github.com/unslothai/unsloth/issues/27768) [Feature] Add pause option for GGUF updates in Unsloth Studio `feature request`
- [#27726](https://github.com/unslothai/unsloth/issues/27726) [Bug] Local inference returns an ambiguous 401 for an invalid Bearer token `feature request` `bug`
- [#27733](https://github.com/unslothai/unsloth/issues/27733) [Feature] Let Studio models search past chats on demand in regular chats and scheduled tasks
- [#27721](https://github.com/unslothai/unsloth/issues/27721) Community ppc64le/POWER9 AC922 report using Unsloth DeepSeek-V4.1-Flash-1214-UD-IQ1_M

#### 🔒 Closed Issues
- [#20394](https://github.com/unslothai/unsloth/issues/20394) generate_image tool from chat should have lora options unsloth studio
- [#27193](https://github.com/unslothai/unsloth/issues/27193) [Studio Bug] Intermittent "Error communicating with custom/vllm" during multi-turn agentic tool calling.
- [#26234](https://github.com/unslothai/unsloth/issues/26234) [Bug] MCP server toggles reset to OFF on every new chat (regression; no setting to make them stick)
- [#24790](https://github.com/unslothai/unsloth/issues/24790) [Bug] Image model bnb-4bit - fails with quant_state is required
- [#24804](https://github.com/unslothai/unsloth/issues/24804) [Feature] Add an option to start all new chats as Temporary Chat by default
- [#25992](https://github.com/unslothai/unsloth/issues/25992) [Feature] add audio.cpp for cuda on arm64 Ubuntu (DGX Spark)
- [#27042](https://github.com/unslothai/unsloth/issues/27042) [Bug] API triggered load or switch of Qwen4 35B A3B GGUF on Strata engine fails with HTTP 400 "not a model size Strata knows"
- [#27257](https://github.com/unslothai/unsloth/issues/27257) [Bug] Add the optional universal token usage limiter (high priority)
- [#26651](https://github.com/unslothai/unsloth/issues/26651) [Bug] Studio: approved tool call never executes when tool-confirm arrives <1 ms after the call is parsed (generation hangs)
- [#21827](https://github.com/unslothai/unsloth/issues/21827) [Feature] Enhanced Project Instructions: File Support and Variable Interpolation
- [#27150](https://github.com/unslothai/unsloth/issues/27150) Browser panel tab gets stuck after a failed load: WebView2 "already exists" error, Retry never recovers
- [#23320](https://github.com/unslothai/unsloth/issues/23320) [Bug] Studio mobile chat turns cancelled when tab backgrounds (legacy cancel-on-disconnect fallback)
- [#27403](https://github.com/unslothai/unsloth/issues/27403) Unsloth Studio is on FlatPark (re #4380) — are you OK with it?
- [#18481](https://github.com/unslothai/unsloth/issues/18481) [Bug] Intermittent MiniMax-M3.1 tool call parsing failure exposes raw protocol tokens and stops agent execution
- [#24614](https://github.com/unslothai/unsloth/issues/24614) [Feature] macOS: menu-bar-only mode (hide Unsloth from the Dock)
- [#26652](https://github.com/unslothai/unsloth/issues/26652) [Bug] Studio: "Waiting for a serving slot" forever after reloading a model while a request was in flight; Eject/reload does not clear it, only a Studio restart
- [#27701](https://github.com/unslothai/unsloth/issues/27701) [Bug] [Studio Bug] web_search tool hangs for the full 120s timeout and returns "No results found" even though the search endpoint is reachable in ~1.5s (stale HTTP/2 connections to search.brave.com reused by the backend)

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,281 · **Open issues:** 461 · **Last push:** <1h ago

On December 29, 2026, AIBrix had a day without any new releases. Notably, several important pull requests were merged, including a fix for routing mismatches in the Helm with the addition of missing `/v1/videos` routes and an enhancement to the metric tests by removing reference copies. Documentation improvements were also made, explaining historical-node affinity and providing a sample for Wan DiT autoscaling with vLLM-Omni. Among the newly reported issues, a significant bug was raised regarding the `throughput` routing, which misdirects requests due to scoring based on average request size instead of load, highlighting a pressing concern for the development team.

#### ✅ Merged PRs
- [#4082](https://github.com/vllm-project/aibrix/pull/4082) [Misc] Remove the reference copies from the metric tests
- [#4059](https://github.com/vllm-project/aibrix/pull/4059) [Bug][Helm] Add missing /v1/videos routing and ext_proc policies
- [#4070](https://github.com/vllm-project/aibrix/pull/4070) [Misc] Replace generic statesync with a dedicated prefix cache sync
- [#3993](https://github.com/vllm-project/aibrix/pull/3993) [Misc] Skip parsing metric families unchanged since a pod's last scrape
- [#4069](https://github.com/vllm-project/aibrix/pull/4069) [Bug][Gateway] Fix validateResponsesRequest return value mismatch in test
- [#4064](https://github.com/vllm-project/aibrix/pull/4064) [Docs] Explain how to compare engine and gateway TTFT in Panel 39
- [#4067](https://github.com/vllm-project/aibrix/pull/4067) [Docs] Note that historical-node affinity makes Pods ineligible for in-place updates
- [#4068](https://github.com/vllm-project/aibrix/pull/4068) [Bug] Set application/json Content-Type on gateway error responses
- [#3952](https://github.com/vllm-project/aibrix/pull/3952) [Feat] Pin VKE proxy image refs to verified digests
- [#3972](https://github.com/vllm-project/aibrix/pull/3972) [Docs] Replace dead GitHub Discussions links in CONTRIBUTING.md
- [#4033](https://github.com/vllm-project/aibrix/pull/4033) [Docs] Add a Wan DiT autoscaling sample for vLLM-Omni
- [#4038](https://github.com/vllm-project/aibrix/pull/4038) [Bug][Gateway] Honor exact-case request keys when deciding whether a request streams
- [#4023](https://github.com/vllm-project/aibrix/pull/4023) [Docs][Sample] Add storage-agnostic vLLM compile cache and startup_plan reuse example
- [#4061](https://github.com/vllm-project/aibrix/pull/4061) [Perf][Gateway] Share scout running counts across the cap and load scorers
- [#3817](https://github.com/vllm-project/aibrix/pull/3817) [Bug] Remove client-sent target-pod header before routing
- [#4057](https://github.com/vllm-project/aibrix/pull/4057) [Bug][Gateway] Filter routable pods when draining SLO queue on request completion

#### 🐛 New Issues
- [#4063](https://github.com/vllm-project/aibrix/issues/4063) [RFC] Support Tokenize/Encode/Prefill/Decode (TEPD) Disaggregation `kind/enhancement` `area/gateway` `triage/needs-information` `kind/feature` 💬8
- [#4065](https://github.com/vllm-project/aibrix/issues/4065) [Bug] `throughput` routing sends nearly all requests to one pod, because it scores average request size instead of load `kind/bug` `area/gateway` 💬3
- [#4062](https://github.com/vllm-project/aibrix/issues/4062) [Bug] PD routing: every prompt of a batched /v1/completions request is decoded from the first prompt's KV (vLLM) `kind/bug` `area/gateway` `triage/accepted` `area/kv-cache` 💬2
- [#4060](https://github.com/vllm-project/aibrix/issues/4060) [Bug] PD routing fails with NIXL push mode on vLLM v0.36.0: the gateway sends no `transfer_id` and rejects the null `kv_transfer_params` `kind/bug` `area/gateway` `bug` `triage` 💬2
- [#4081](https://github.com/vllm-project/aibrix/issues/4081) [Bug] KV cache manager: get() into caller buffers counts L1 hits it never copied, and never releases them `kind/bug` `area/kv-cache` 💬1
- [#4080](https://github.com/vllm-project/aibrix/issues/4080) [Bug] KV cache connectors: PER_BATCH TP sync reduces only the last request, and Type2 can skip the collective `kind/bug` `area/kv-cache` 💬1
- [#4079](https://github.com/vllm-project/aibrix/issues/4079) [Bug] KV cache: L2 get timeout frees staging regions that backend reads still write into `kind/bug` `area/kv-cache` `area/batch` 💬1
- [#4078](https://github.com/vllm-project/aibrix/issues/4078) [Bug] KV cache L2 zero copy: a failed block at the end of an op batch shifts every later block one slot (PrisKV) `kind/bug` `area/kv-cache` `area/batch` 💬1
- [#4077](https://github.com/vllm-project/aibrix/issues/4077) [Bug] PD reuse connector: the decoder reports failed KV loads as complete, so vLLM treats unwritten blocks as loaded `kind/bug` `area/testing` `area/kv-cache` 💬1
- [#4073](https://github.com/vllm-project/aibrix/issues/4073) [Bug] PD gateway overwrites the vLLM NIXL producer address in multi-node prefill `kind/bug` `area/gateway` 💬1
- [#4072](https://github.com/vllm-project/aibrix/issues/4072) [Feature] Support vLLM-Ascend MooncakeConnectorV2 pull mode in the PD gateway `area/gateway` `kind/feature` 💬1
- [#4071](https://github.com/vllm-project/aibrix/issues/4071) [Bug][KV Cache] One malformed cluster-membership value in Redis ends ClusterRefreshThread, and the KV cache placement ignores every later correct value `kind/bug` `area/runtime` `area/kv-cache` `area/orchestration` 💬1
- [#4066](https://github.com/vllm-project/aibrix/issues/4066) [RFC]: Introduce community reviewers for AIBrix `area/gateway` `triage/needs-information` `kind/feature` `area/kv-cache` 💬1

#### 🔒 Closed Issues
- [#4012](https://github.com/vllm-project/aibrix/issues/4012) [Bug] historicalNode replacement affinity blocks InPlaceIfPossible image updates for the whole role
- [#3456](https://github.com/vllm-project/aibrix/issues/3456) [Bug] Helm chart's controller-manager ServiceMonitor matches no Service and scrapes a port the Service doesn't have
- [#3762](https://github.com/vllm-project/aibrix/issues/3762) [Bug] Requests sharing a traceparent corrupt each other's gateway response buffers (follow-up to #3586)
- [#4055](https://github.com/vllm-project/aibrix/issues/4055) [Bug][Gateway] SLO routing sends a queued request to a pod that is not Ready, and the request fails with 503

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 7,002 · **Open issues:** 951 · **Last push:** 1h ago

On December 29, 2026, there were no new releases for Semantic Router, but the team merged a notable pull request (#9700) that enhances the model runtime by allowing vela3 decisions to affect the result cache across tool-loop steps. In addition, several new issues were raised, with the most significant being #10366, which outlines an epic endeavor to run MOBIUS-1 and MOBIUS-1 Flash across various frameworks such as vLLM and Transformers. Other key issues include a bug (#10430) concerning the accumulation of GPU memory due to a causal mask cache not being freed, and another (#10439) where a tool may erroneously return a 503 status after the router explores a protected session. Overall, it was a routine maintenance day with a focus on ongoing improvements and addressing emerging challenges.

#### ✅ Merged PRs
- [#9700](https://github.com/vllm-project/semantic-router/pull/9700) [Feature] Model runtime: let vela3 decisions hit the result cache across tool-loop steps

#### 🐛 New Issues
- [#10386](https://github.com/vllm-project/semantic-router/issues/10386) [Community] Workgroup Issues · 2026-12-28 – 2027-01-03 `community` `accepted` `owner/maintainers` 💬9
- [#10366](https://github.com/vllm-project/semantic-router/issues/10366) [Epic] Run MOBIUS-1 and MOBIUS-1 Flash on vLLM, SGLang, Ollama, llama.cpp and Transformers `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#10470](https://github.com/vllm-project/semantic-router/issues/10470) [Bug] Model runtime: vela3 router questions stop replaying graphs once the graph cache is full `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬1
- [#10430](https://github.com/vllm-project/semantic-router/issues/10430) [Bug] Model runtime: causal mask cache is never freed, so GPU memory grows with each new input length `accepted` `wg/router-models-inference-runtime` 💬1
- [#10464](https://github.com/vllm-project/semantic-router/issues/10464) [Bug] Source Checks fails on every pull request that touches recipes/tools/tools_test.py `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#10439](https://github.com/vllm-project/semantic-router/issues/10439) [Bug] Tool turns answer 503 after Router Learning explores a protected session onto a model outside its decision `bug` `needs-acceptance` `wg/mom-routing` 💬1
- [#10481](https://github.com/vllm-project/semantic-router/issues/10481) [CI/Build] The live RSI loop's 58 tests are skipped in CI `bug` `needs-acceptance`
- [#10471](https://github.com/vllm-project/semantic-router/issues/10471) [Bug] Keep the deployment readiness metric accurate for idle replica pools `bug` `needs-acceptance` `wg/router-models-inference-runtime`
- [#10474](https://github.com/vllm-project/semantic-router/issues/10474) [Feature] Observe typed OpenCode tool outcomes on held routing turns `needs-acceptance` `wg/agentic-context`
- [#10468](https://github.com/vllm-project/semantic-router/issues/10468) [Bug] Streamed Looper settles final synthesis spend from reservation estimate instead of actual usage `needs-acceptance` `wg/data-plane-networking`
- [#10467](https://github.com/vllm-project/semantic-router/issues/10467) [Bug] A token limit does not count the model calls of a Looper run `needs-acceptance` `wg/data-plane-networking`
- [#10463](https://github.com/vllm-project/semantic-router/issues/10463) [Bug] A rate limit on a model does not apply to clients that name the model `needs-acceptance` `wg/data-plane-networking`
- [#10460](https://github.com/vllm-project/semantic-router/issues/10460) [Bug] A Builder deploy turns off masking and other plugins that a decision inherits `needs-acceptance` `wg/developer-experience-ecosystem`
- [#10452](https://github.com/vllm-project/semantic-router/issues/10452) [Bug] DuckDuckGo direct result URLs retain HTML-escaped ampersands and lose query parameters. `needs-acceptance` `wg/developer-experience-ecosystem`
- [#10449](https://github.com/vllm-project/semantic-router/issues/10449) [Bug] The Router can't start or reload while anything reads its Postgres Replay table, and each attempt stalls all requests `needs-acceptance` `wg/enterprise-environment`
- [#10446](https://github.com/vllm-project/semantic-router/issues/10446) [Bug] Expired Postgres Replay records can stall every request, and are then never removed `needs-acceptance` `wg/enterprise-environment`
- [#10445](https://github.com/vllm-project/semantic-router/issues/10445) [Bug] Builder preview hides an empty model row that Save writes to the DSL `bug` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#10444](https://github.com/vllm-project/semantic-router/issues/10444) [Bug] Builder does not find valid DSL block headers, or edits text inside a string instead `bug` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#10443](https://github.com/vllm-project/semantic-router/issues/10443) [Bug] Builder shows "Saved" when an edit was not written to the DSL `bug` `needs-acceptance` `wg/developer-experience-ecosystem`
- [#10438](https://github.com/vllm-project/semantic-router/issues/10438) [Bug] DSL round trip replaces modelRef settings with those of a candidate iteration `bug` `needs-acceptance` `wg/mom-routing`
- [#10437](https://github.com/vllm-project/semantic-router/issues/10437) [Bug] Cache-switch receipt of a Looper turn sums all its calls, so earlier calls' tokens can turn a hold into a switch `bug` `needs-acceptance` `wg/mom-routing`
- [#10429](https://github.com/vllm-project/semantic-router/issues/10429) [Bug] Replay writes of all requests wait for each other on Redis, and on Postgres with async_writes `needs-acceptance` `wg/enterprise-environment`

#### 🔒 Closed Issues
- [#9259](https://github.com/vllm-project/semantic-router/issues/9259) [Bug] A hosted tool executor replaces the previous model of a stateless Responses thread
- [#8036](https://github.com/vllm-project/semantic-router/issues/8036) [Bug] Recipe learning changes the default recipe for replay evidence from another recipe
- [#8675](https://github.com/vllm-project/semantic-router/issues/8675) [Feature] Compute gated adapter updates only on gated rows
- [#9415](https://github.com/vllm-project/semantic-router/issues/9415) [Bug] Model runtime: /v1/embeddings embeds an animated image from its first frame instead of refusing it
- [#9622](https://github.com/vllm-project/semantic-router/issues/9622) [Bug] Looper's tool_call_args filter scores sibling fields after arguments
- [#10249](https://github.com/vllm-project/semantic-router/issues/10249) [Bug] Dashboard durations can show 60 seconds after the minute count
- [#9831](https://github.com/vllm-project/semantic-router/issues/9831) [Bug] Two users with the same session id share one session in the fallback circuit breaker
- [#8417](https://github.com/vllm-project/semantic-router/issues/8417) [Bug] DSL cannot read back SystemOne candidate keys such as qwen3:32b that decompile writes unquoted
- [#10199](https://github.com/vllm-project/semantic-router/issues/10199) [Bug] Config validation accepts undeclared model names in domain model_scores
- [#9723](https://github.com/vllm-project/semantic-router/issues/9723) [Bug] RSI never_change misses changes that add, remove or reorder decisions
- [#9542](https://github.com/vllm-project/semantic-router/issues/9542) [Bug] A Router Replay records HTTP 200 for a response the client received as 503
- [#9657](https://github.com/vllm-project/semantic-router/issues/9657) [Bug] A response_guard rule that reads the request passes every answer on held tool turns
- [#9658](https://github.com/vllm-project/semantic-router/issues/9658) [Bug] A user message that Claude Code sends with a tool result is routed as a tool turn
- [#9695](https://github.com/vllm-project/semantic-router/issues/9695) [Feature] Model runtime: let vela3 decisions hit the result cache across tool-loop steps
- [#9848](https://github.com/vllm-project/semantic-router/issues/9848) [Bug] A mistyped modifier is dropped silently and deleted by Format
- [#9846](https://github.com/vllm-project/semantic-router/issues/9846) [Bug] global.stores.vector_store is never validated when the config loads

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*