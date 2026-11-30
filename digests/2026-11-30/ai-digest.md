# 📡 AI Ecosystem Digest — 2026-11-30

> Generated 2026-11-30 03:58 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 157,532 | 24 | 3 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 136,813 | 20 | 1 | 9 | 0 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,389 | 0 | 0 | 0 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,486 | 4 | 33 | 0 | 0 |
| [OpenCode](https://github.com/anomalyco/opencode) | 230,048 | 26 | 12 | 20 | 1 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,043 | 14 | 8 | 4 | 4 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 395,447 | 124 | 137 | 229 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 267,045 | 19 | 17 | 0 | 2 |
| [vLLM](https://github.com/vllm-project/vllm) | 97,862 | 22 | 6 | 12 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,191 | 9 | 15 | 52 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 136,660 | 23 | 9 | 12 | 9 |
| [Ollama](https://github.com/ollama/ollama) | 188,557 | 14 | 2 | 1 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,141 | 11 | 13 | 39 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 80,532 | 5 | 3 | 134 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,218 | 5 | 2 | 7 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,585 | 25 | 16 | 7 | 0 |

---

## ✨ Highlights

- **OpenCode** released version [v2.4.3](https://github.com/anomalyco/opencode/releases/tag/v2.4.3).
- **Qwen Code** had several releases, including [v0.29.1](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1) and the SDK TypeScript [v0.1.41](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.41).
- **OpenClaw** released [v2026.12.1-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.2).
- A significant new issue in **OpenCode** is [#67218](https://github.com/anomalyco/opencode/issues/67218), requesting a VSCode extension setting for standalone mode, which has garnered 5 comments.
- **Semantic Router** opened issue [#7620](https://github.com/vllm-project/semantic-router/issues/7620), highlighting a bug in Router Contracts after adding user feedback coverage, leading to 3 discussions.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 157,532 · **Open issues:** 16,057 · **Last push:** 17h ago

On November 30, 2026, there were no new releases or merged pull requests for Claude Code. However, several new issues were reported, with the most notable being #113046, which highlights a bug in the Windows version of Claude Desktop where pressing Enter to confirm Japanese IME conversion inadvertently sends the message. Additionally, users reported input lag and system slowdowns from concurrent sessions on Windows in issue #113054, and a sandbox crash issue on macOS in #113048. Overall, the day was focused on addressing various bugs and feature requests without any significant updates or fixes rolled out.

#### 🐛 New Issues
- [#113046](https://github.com/anthropics/claude-code/issues/113046) [BUG] Claude Desktop (Windows): Enter to confirm Japanese IME conversion sends the message `bug` `platform:windows` `area:desktop` 💬2
- [#113004](https://github.com/anthropics/claude-code/issues/113004) Session list on web and desktop is stale for a Remote Control session, but the direct link is up to date `bug` `platform:linux` `area:claude-code-web` `regression` 💬1
- [#113043](https://github.com/anthropics/claude-code/issues/113043) [BUG] Code Mode: REPL tool description steers the model away from looking at intermediate results, and a timed-out `$` command resolves with exitCode null while the script carries on `bug` `platform:macos` `area:tools` `area:model` 💬1
- [#113058](https://github.com/anthropics/claude-code/issues/113058) [FEATURE] Read-aloud: per-conversation voices `enhancement`
- [#113057](https://github.com/anthropics/claude-code/issues/113057) [Bug] Tower Defense game prompts incorrectly flagged under general_harms policy `bug` `platform:macos` `area:model`
- [#113054](https://github.com/anthropics/claude-code/issues/113054) [Bug] Concurrent Claude Code sessions cause input lag and system slowdown on Windows `bug` `platform:windows` `area:tui` `performance`
- [#113055](https://github.com/anthropics/claude-code/issues/113055) Allow Claude Duet to resolve pending interactive questions in Claude Code `enhancement` `area:tui`
- [#113056](https://github.com/anthropics/claude-code/issues/113056) [FEATURE] Expose the effective auto-compact window to mods in $.session.usage() `enhancement`
- [#113053](https://github.com/anthropics/claude-code/issues/113053) Projects should inherit my local CLAUDE.md, agents and skills by default, just … `enhancement`
- [#113052](https://github.com/anthropics/claude-code/issues/113052) [Bug] Request ID req_011ChYQhEEDPXn9Bo2f8UjMP returns error with no further details `bug` `platform:windows` `needs-info`
- [#113051](https://github.com/anthropics/claude-code/issues/113051) [GitHub integration] `bug` `area:claude-code-web` `needs-info` `github-integration`
- [#113050](https://github.com/anthropics/claude-code/issues/113050) Desktop app (Windows): computer-use screenshot returns an all-grey masked frame even for a granted app `bug` `platform:windows` `area:desktop`
- [#113049](https://github.com/anthropics/claude-code/issues/113049) [BUG] Agent view: cursor flickers in attached sessions (~60 full repaints/s, cursor not hidden), regression of #60435 on 2.1.332 (Windows) `bug` `platform:windows` `area:tui` `regression`
- [#113048](https://github.com/anthropics/claude-code/issues/113048) [BUG] macOS sandbox: Chrome/Chromium crashes at startup because kern.hv_vmm_present is missing from the sysctl-read allowlist `bug` `has repro` `platform:macos` `area:sandbox`
- [#113047](https://github.com/anthropics/claude-code/issues/113047) [Bug] Model targets wrong paired iPhone when intended device is unavailable, causing data loss `bug` `platform:macos` `area:model` `data-loss`
- [#113045](https://github.com/anthropics/claude-code/issues/113045) everything in projects is stalled for me, all threads... `bug` `needs-info`
- [#113044](https://github.com/anthropics/claude-code/issues/113044) Desktop: sessions started by a trusted parent session should inherit repository trust `enhancement` `platform:macos` `area:permissions` `area:desktop`
- [#113042](https://github.com/anthropics/claude-code/issues/113042) [FEATURE] Desktop Code tab: switch which account a connected claude.ai connector is signed in as `enhancement` `platform:macos` `area:auth` `area:mcp`
- [#113014](https://github.com/anthropics/claude-code/issues/113014) [GitHub integration] `bug` `platform:web` `area:integrations` `github-integration`
- [#113041](https://github.com/anthropics/claude-code/issues/113041) https://github.com/thusharabuilds/skills `bug` `github-integration`
- [#113040](https://github.com/anthropics/claude-code/issues/113040) C:/Program Files/Git/reload-plugins keeps a stale synced-plugin path from session launch after the sync moves the plugin `bug` `platform:windows` `area:plugins`
- [#113039](https://github.com/anthropics/claude-code/issues/113039) [GitHub integration] Team plan: Chat/Cowork can't access private repo (add_repo missing), Claude Code works `bug` `area:auth` `area:cowork` `github-integration`
- [#113038](https://github.com/anthropics/claude-code/issues/113038) [FEATURE] "Hey Claude" wake word for the Claude desktop app (Windows) `invalid`
- [#113037](https://github.com/anthropics/claude-code/issues/113037) [FEATURE] not able to access the integrated simple browser when I use the claude within vscode `enhancement` `area:ide` `platform:vscode`

#### 🔒 Closed Issues
- [#95683](https://github.com/anthropics/claude-code/issues/95683) [BUG] For marketplace installs the MCP bundle (.mcpb) user_config is never prompted for
- [#106930](https://github.com/anthropics/claude-code/issues/106930) [Bug] Feedback input box text is not visible/wraps off-screen, making it impossible to type feedback
- [#113014](https://github.com/anthropics/claude-code/issues/113014) [GitHub integration]

### OpenAI Codex (`openai/codex`)

**Stars:** 136,813 · **Open issues:** 28,937 · **Last push:** 1h ago

There were no new releases in the OpenAI Codex ecosystem today, but several important updates were made through merged pull requests. Notably, PR #64659 addressed the ignoring of `RUSTSEC-2026-0620` in Cargo advisory checks, while PR #64651 introduced metadata-only reads to the thread store. Additionally, multiple PRs focused on improving the TUI, including enhancements for loading client preferences and improving local settings management. Among new issues, #64621 highlights a regression in Codex's task handling since November 26, leading to problematic one-way handoffs and reduced proactive behavior, raising concerns within the community.

#### ✅ Merged PRs
- [#64659](https://github.com/openai/codex/pull/64659) Ignore `RUSTSEC-2026-0620` in Cargo advisory checks
- [#64653](https://github.com/openai/codex/pull/64653) Verify Guardian network approvals against a mock origin
- [#64651](https://github.com/openai/codex/pull/64651) Add metadata-only reads to the thread store
- [#64650](https://github.com/openai/codex/pull/64650) Load TUI client preferences from configuration layers
- [#64645](https://github.com/openai/codex/pull/64645) Reload TUI preferences from configuration layers
- [#64643](https://github.com/openai/codex/pull/64643) Carry local TUI settings through startup
- [#64641](https://github.com/openai/codex/pull/64641) Build TUI startup preferences from the final config layers
- [#64629](https://github.com/openai/codex/pull/64629) Make Ctrl+C quit the startup folder trust prompt
- [#64616](https://github.com/openai/codex/pull/64616) Fix untracked file handling in the TUI Git diff

#### 🐛 New Issues
- [#64621](https://github.com/openai/codex/issues/64621) [Dots regression since Nov 26] Wrong Codex task destination, one-way handoffs, and weaker proactive behavior `bug` `model-behavior` `app` `dots` 💬2
- [#64649](https://github.com/openai/codex/issues/64649) Windows Dot can no longer paste or send prompts in the desktop Codex composer `bug` `windows-os` `app` `computer-use` 💬2
- [#64623](https://github.com/openai/codex/issues/64623) Subagent requires manual restart after the usage limit resets `bug` `windows-os` `rate-limits` `CLI` 💬2
- [#64652](https://github.com/openai/codex/issues/64652) Please don't retire the 5.6 series before 6.1/6.2 are fixed `enhancement` `model-behavior` 💬1
- [#64670](https://github.com/openai/codex/issues/64670) I feel like whenever I ask something out of the blue in codx, I never get a good answer, and I don't know what to do `bug` `model-behavior` `CLI` 💬1
- [#64662](https://github.com/openai/codex/issues/64662) Critical Windows instability caused by persistent PATH growth during autonomous Codex .NET agent operations `bug` `windows-os` `sandbox` `app` 💬1
- [#64666](https://github.com/openai/codex/issues/64666) GPT-6 series: excessive defensiveness, overengineering, and responsibility avoidance waste tokens and stall work `enhancement` `model-behavior` `app` 💬1
- [#64664](https://github.com/openai/codex/issues/64664) Withdrawn — submitted using the wrong account `enhancement` `model-behavior` `app` 💬1
- [#64663](https://github.com/openai/codex/issues/64663) [windows] Dictation always fails with "Transcription limit reached" in desktop app - survives clean reinstall, works on mobile (same account) `bug` `windows-os` `rate-limits` `app` 💬1
- [#64661](https://github.com/openai/codex/issues/64661) [macOS] ChatGPT Work send button disabled in all projects, while Codex works normally `bug` `app` 💬1
- [#64657](https://github.com/openai/codex/issues/64657) Codex weekly allowance differs across macOS and Linux for the same Pro 500 workspace `bug` `rate-limits` `CLI` `app-server` 💬1
- [#64654](https://github.com/openai/codex/issues/64654) Security classifier false positive on defensive local code review `bug` `app` `safety-check` 💬1
- [#64671](https://github.com/openai/codex/issues/64671) macOS Computer Use times out while an orphaned helper holds computeruse.sock `bug` `app` `computer-use`
- [#64669](https://github.com/openai/codex/issues/64669) Windows: ChatGPT Work fails cloud preparation when any local project folder is selected `bug` `windows-os` `app`
- [#64668](https://github.com/openai/codex/issues/64668) [macOS][Dots] Integrated terminal stuck on “Waiting for environment” while cloud desktop terminal works `bug` `app` `dots`
- [#64667](https://github.com/openai/codex/issues/64667) Support OSC 7577 so Codex CLI threads resume after a terminal restart `enhancement` `TUI` `CLI` `session`
- [#64665](https://github.com/openai/codex/issues/64665) Hooks: say where a prompt came from in UserPromptSubmit, and run SessionStart when a thread is resumed `enhancement` `CLI` `hooks` `session`
- [#64660](https://github.com/openai/codex/issues/64660) App Server: expose optional originating MCP tool item ID on elicitation requests `enhancement` `mcp` `CLI` `app-server`
- [#64658](https://github.com/openai/codex/issues/64658) Windows app ends authorized publishing turns before the first tool call `bug` `windows-os` `app` `safety-check`
- [#64656](https://github.com/openai/codex/issues/64656) [Windows desktop 26.1120.50957] Ordinary Chat cannot send the first message from Home; existing chats can still send `bug` `windows-os` `app`

#### 🔒 Closed Issues
- [#64664](https://github.com/openai/codex/issues/64664) Withdrawn — submitted using the wrong account

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,486 · **Open issues:** 2,166 · **Last push:** 2d ago

On November 30, 2026, there were no new releases or merged pull requests for GitHub Copilot CLI, indicating a day of routine maintenance. However, a notable new issue was raised regarding the handling of deny rules, which suggests that the working-directory boundary and plan mode might not align with the documentation's claims. Additionally, concerns were noted about the BYOK custom models potentially featuring incorrect tokenizer estimates, which could undercount context and disrupt compaction. Other issues included problems with the Windows resizing feature closing active sessions, and challenges related to the application of `sandbox` and `disabledSkills` during SDK sessions.

#### 🐛 New Issues
- [#5614](https://github.com/github/copilot-cli/issues/5614) Deny rules, the working-directory boundary and plan mode cover less than the docs say (hook allow, MCP tools, shell, link swap, redirects) `triage:needs-human` 💬1
- [#5618](https://github.com/github/copilot-cli/issues/5618) BYOK custom models: incorrect tokenizer estimates can undercount context and break compaction `triage`
- [#5616](https://github.com/github/copilot-cli/issues/5616) Windows: resizing the chat column can close the active session `triage`
- [#5615](https://github.com/github/copilot-cli/issues/5615) `sandbox` and `disabledSkills` are not applied in SDK sessions or when changed mid-session, and a blocking `preToolUse` hook fails open on timeout or bad output `area:permissions` `area:plugins` `area:configuration`

#### 🔒 Closed Issues
- [#4929](https://github.com/github/copilot-cli/issues/4929) Process-local auth token stops refreshing; all prompts fail until restart
- [#4795](https://github.com/github/copilot-cli/issues/4795) Atlassian MCP OAuth fails: callback URL mismatch (random port vs registered 33418)
- [#1956](https://github.com/github/copilot-cli/issues/1956) Add native timestamp option for CLI output
- [#4847](https://github.com/github/copilot-cli/issues/4847) Automatic managed-settings refresh breaks IDE MCP reload and disables /allow-all
- [#3539](https://github.com/github/copilot-cli/issues/3539) System/Tools consume 73% of context window (146k/200k), triggering auto-compaction on first message
- [#3622](https://github.com/github/copilot-cli/issues/3622) Copy to clipboard silently fails on Windows
- [#5250](https://github.com/github/copilot-cli/issues/5250) macOS: Entra-broker MCP servers fail at startup: concurrent sign-ins rejected ("sign-in is already in progress") and rejected cached token not recovered
- [#4772](https://github.com/github/copilot-cli/issues/4772) /clear and /restart breaks mcp integration
- [#3542](https://github.com/github/copilot-cli/issues/3542) Enterprise MCP allowlist tool schemas exceed runtime token limit → persistent compaction loop
- [#4662](https://github.com/github/copilot-cli/issues/4662) AgentHost MCP client fails OAuth metadata discovery for authorization-server issuer URLs with a path component
- [#4582](https://github.com/github/copilot-cli/issues/4582) MCP OAuth authorize request omits 'scope' parameter for Entra ID servers with static oauthClientId, causing AADSTS900144
- [#4602](https://github.com/github/copilot-cli/issues/4602) store_memory fails for entire session and all MCP servers are stripped - shared root cause: managedSettings fails closed on serverFetchFailed flap
- [#3982](https://github.com/github/copilot-cli/issues/3982) copilot-cli ignores grant_types_supported and attempts authorization_code flow for client_credentials-only MCP servers
- [#3296](https://github.com/github/copilot-cli/issues/3296) v1.0.46 fails to start MCP server on Ubuntu 20.04
- [#4636](https://github.com/github/copilot-cli/issues/4636) MCP servers from --additional-mcp-config are removed during startup reconciliation in 1.0.81-11
- [#4598](https://github.com/github/copilot-cli/issues/4598) MCP: startup connects only 3 of 18 servers and never retries; reloads destroy live handles mid-session (NativeMcpHostHandle has been destroyed)
- [#5208](https://github.com/github/copilot-cli/issues/5208) MCP Server not available in Copilot Session
- [#5091](https://github.com/github/copilot-cli/issues/5091) Session queues all prompts, keeps trying to reconnect mcps when they are already connected
- [#4957](https://github.com/github/copilot-cli/issues/4957) 1.0.88: workspace MCP servers blocked at startup because managed policy is resolved before GitHub auth
- [#4301](https://github.com/github/copilot-cli/issues/4301) MCP tool arguments with array-or-string union schema (anyOf) are stringified before reaching the server
- [#4086](https://github.com/github/copilot-cli/issues/4086) Atlassian MCP server auto-connects without completing OAuth flow (Sign in button disappears)
- [#3067](https://github.com/github/copilot-cli/issues/3067) Copilot CLI terminal freezes when a stdio MCP child crashes mid-call
- [#5434](https://github.com/github/copilot-cli/issues/5434) macOS: copilot-mcp-oauth keychain prompt returns after "Always Allow"; many duplicate keychain items
- [#5405](https://github.com/github/copilot-cli/issues/5405) view and Playwright browser_take_screenshot don't return image pixels to the model
- [#5234](https://github.com/github/copilot-cli/issues/5234) Windows CLI becomes unusable when a configured MCP server needs authentication
- [#4721](https://github.com/github/copilot-cli/issues/4721) Canvas open_canvas arguments corrupted by CLI — JSON-RPC serialization bug
- [#4678](https://github.com/github/copilot-cli/issues/4678) ACP: session/new blocks for 192s on a single unresponsive MCP server (no bounded MCP startup budget)
- [#4472](https://github.com/github/copilot-cli/issues/4472) Remote MCP (OAuth/Streamable HTTP): concurrent tool calls during token refresh each spin up a new rmcp service, cancelling in-flight tool calls with "transport closed before the tool responded"
- [#3299](https://github.com/github/copilot-cli/issues/3299) MCP re-auth occasionally does not allow new account selection when authenticating
- [#3356](https://github.com/github/copilot-cli/issues/3356) Feature request: /every and /after slash commands — schedule recurring and one-shot prompts in the current session (Claude Code /loop parity)
- [#2026](https://github.com/github/copilot-cli/issues/2026) Copilot CLI should auth MCP servers on demand not at start up
- [#5295](https://github.com/github/copilot-cli/issues/5295) Copilot should not pick one option randomly and go ahead when user presses Ctrl+D decline.
- [#5148](https://github.com/github/copilot-cli/issues/5148) Bug: Idle CLI sessions pin one CPU core at 100% (`notify-rs debouncer loop` busy-spins)

### OpenCode (`anomalyco/opencode`)

**Stars:** 230,048 · **Open issues:** 4,144 · **Last push:** <1h ago

On November 30, 2026, OpenCode released version 2.4.3, introducing new automations accessible from the sidebar or Home, allowing users to manage scheduled and event-driven automations easily, along with 11 new themes and contrast calibration features. Significant merged pull requests included a fix for handling headers on Gemini and DeepSeek models with a 10-minute wait, as well as various core refactors aimed at enhancing error mapping and session management. Notably, there were new issues reported, including the need for a VSCode extension setting for standalone mode and a connection failure due to a 401 error when certain parameters are injected, both drawing user attention. Overall, the day was marked by meaningful enhancements while also highlighting areas for further user experience improvements.

#### 🚀 New Releases
- [v2.4.3](https://github.com/anomalyco/opencode/releases/tag/v2.4.3) v2.4.3

#### ✅ Merged PRs
- [#67243](https://github.com/anomalyco/opencode/pull/67243) fix(core): wait 10 minutes for headers on Gemini and DeepSeek models
- [#67095](https://github.com/anomalyco/opencode/pull/67095) refactor(core): make automation dispatch exhaustive
- [#67238](https://github.com/anomalyco/opencode/pull/67238) test(core): fix 3 Windows unit test failures on dev
- [#67223](https://github.com/anomalyco/opencode/pull/67223) fix(core): normalize tool errors replaced by execute.after hooks
- [#67088](https://github.com/anomalyco/opencode/pull/67088) refactor(core): make AI error mapping exhaustive
- [#67090](https://github.com/anomalyco/opencode/pull/67090) refactor(core): make session projection exhaustive
- [#67093](https://github.com/anomalyco/opencode/pull/67093) refactor(core): decode session inbox items exhaustively
- [#67091](https://github.com/anomalyco/opencode/pull/67091) fix(core): serialize whole-file writes with edits
- [#67211](https://github.com/anomalyco/opencode/pull/67211) fix(core,server): tighten sandbox confinement and machine path isolation
- [#67224](https://github.com/anomalyco/opencode/pull/67224) fix(ai): bump google-auth-library to 10.9.1
- [#67217](https://github.com/anomalyco/opencode/pull/67217) refactor(core): share kv scan, lease, and console request helpers
- [#67216](https://github.com/anomalyco/opencode/pull/67216) refactor(core): share oauth loopback server and provider attribution table
- [#67213](https://github.com/anomalyco/opencode/pull/67213) refactor(core): table-drive reasoning variants and compact shell arity
- [#67214](https://github.com/anomalyco/opencode/pull/67214) refactor(core): consolidate single-key config observer plugins
- [#67212](https://github.com/anomalyco/opencode/pull/67212) refactor(core): make pure-sql database migrations declarative
- [#67203](https://github.com/anomalyco/opencode/pull/67203) chore(core): remove unused internal methods and dead ambient types
- [#67205](https://github.com/anomalyco/opencode/pull/67205) refactor(core): deduplicate local plugin, formatter, and session shims
- [#67201](https://github.com/anomalyco/opencode/pull/67201) chore(core): remove dead chatgpt refresh code and unused permission policy
- [#67206](https://github.com/anomalyco/opencode/pull/67206) refactor(core): prune dead query builders from internal drizzle adapter
- [#67202](https://github.com/anomalyco/opencode/pull/67202) fix(core,server): harden workerd durability, hibernation, and machine framing

#### 🐛 New Issues
- [#67218](https://github.com/anomalyco/opencode/issues/67218) A VSCode extension setting is needed for standalone mode `pending close` `triaging` `type/bug` `area/service` 💬5
- [#67189](https://github.com/anomalyco/opencode/issues/67189) web: find misses text in a file tab's source view beyond the mounted window `reproduced` `type/bug` `area/web` `version/v2` 💬4
- [#67233](https://github.com/anomalyco/opencode/issues/67233) Go / deepseek-v4.1-flash: 20–65 s median wait for response headers on Nov 26–27, client-side gaps unchanged (~0.4 s) `type/bug` `area/network` `inference/go` `platform/windows` 💬3
- [#67182](https://github.com/anomalyco/opencode/issues/67182) MCP remote: connect fails with 401 when the codemode query param is injected `reproduced` `type/bug` `area/mcp` `version/v2` 💬3
- [#67178](https://github.com/anomalyco/opencode/issues/67178) desktop: Sessions sidebar omits sessions that the server lists (remote server, sessions used from iOS) `type/bug` `area/desktop` `version/v2` `platform/macos` 💬3
- [#67246](https://github.com/anomalyco/opencode/issues/67246) ollama: qwen3 session stalls after tool calls — "no user query found in messages" `type/bug` `area/providers` `version/v2` `platform/macos` 💬2
- [#67234](https://github.com/anomalyco/opencode/issues/67234) web: browser refresh leaves the app disconnected when an update is ready `type/bug` `area/web` `version/v2` 💬2
- [#67222](https://github.com/anomalyco/opencode/issues/67222) Failed browse MCP calls render as 'undefined is not a function (...yield*ke.error...)' instead of real tool error `type/bug` `area/mcp` `version/v2` `platform/linux` 💬2
- [#67220](https://github.com/anomalyco/opencode/issues/67220) browse 0.1.5: stale/unknown snapshot ref returns 'undefined is not a function (...yield*ke.error...)' instead of real error `type/bug` `area/mcp` `version/v2` `platform/linux` 💬2
- [#67207](https://github.com/anomalyco/opencode/issues/67207) [FEATURE]: prioritize providers in /model and /connect tui dialogue from detected env vars, direct env var use `type/feature` `area/tui` `version/v2` 💬2
- [#67134](https://github.com/anomalyco/opencode/issues/67134) [FEATURE]: Add a Limits section, current (was old) values and error -> fix lines to the compaction summary template `type/feature` `area/core` `version/v2` 💬2
- [#67191](https://github.com/anomalyco/opencode/issues/67191) tui: hangs on loading when launched from cmd.exe on Windows `type/bug` `area/tui` `inference/free-tier` `version/v2` 💬2
- [#67247](https://github.com/anomalyco/opencode/issues/67247) Search function should *NOT* dynamically update as you type; ONLY when you hit Enter; This causes extreme hangs. `triaging` `type/bug` 💬1
- [#67245](https://github.com/anomalyco/opencode/issues/67245) Sessions Stuck in the Working State and Unable to Terminate, Causing Heavy System Resource Consumption `triaging` `type/bug` `area/core` 💬1
- [#67241](https://github.com/anomalyco/opencode/issues/67241) ui: exit-code tag in shell rows wraps vertically when the command is long `type/bug` `area/desktop` `version/v2` `platform/windows` 💬1
- [#67239](https://github.com/anomalyco/opencode/issues/67239) Sidebar cannot refresh the folder document `type/bug` `area/desktop` `version/v2` 💬1
- [#67151](https://github.com/anomalyco/opencode/issues/67151) [closed] `triaging` 💬1
- [#67236](https://github.com/anomalyco/opencode/issues/67236) [FEATURE]: Offer local models the built-in tools to delete a file and/or directory `type/feature` `area/core` `version/v2` 💬1
- [#67227](https://github.com/anomalyco/opencode/issues/67227) TUI crash: t.setSelectionColors is not a function. (In 't.setSelectionColors(B().background.selection,B().text.selection)', 't.setSelectionColors' is undefined) `type/bug` `area/tui` `version/v2` `platform/android` 💬1
- [#67210](https://github.com/anomalyco/opencode/issues/67210) desktop: scrollbar drag does not disengage auto-follow; view snaps back to bottom during streaming (v2.4.3) `type/bug` `area/desktop` `version/v2` `platform/windows` 💬1
- [#67204](https://github.com/anomalyco/opencode/issues/67204) TUI crash: t.setSelectionColors is not a function. (In 't.setSelectionColors(B().background.selection,B().text.selection)', 't.setSelectionColors' is undefined) `type/bug` `area/tui` `version/v2` `platform/android` 💬1
- [#67199](https://github.com/anomalyco/opencode/issues/67199) Free tier limit reset time keeps moving forward even without using any messages `type/bug` `area/desktop` `inference/free-tier` `version/v2` 💬1
- [#67193](https://github.com/anomalyco/opencode/issues/67193) [FEATURE]: turn automatic compaction off per provider/model (settings.compaction.auto) `type/feature` `area/core` `version/v2` `platform/linux` 💬1
- [#67190](https://github.com/anomalyco/opencode/issues/67190) /update does not respect npm `min-release-age` `type/bug` `area/install-upgrade` `version/v2` `platform/macos` 💬1
- [#67188](https://github.com/anomalyco/opencode/issues/67188) [FEATURE]: claude-agent: carry the Claude Code session to the next account on failover instead of replaying history `type/feature` `area/providers` `version/v2` `platform/linux` 💬1
- [#67185](https://github.com/anomalyco/opencode/issues/67185) desktop: permission prompts not shown - no permission.asked event emitted `type/bug` `area/desktop` `version/v2` `platform/macos` 💬1

#### 🔒 Closed Issues
- [#61549](https://github.com/anomalyco/opencode/issues/61549) iOS receives generic push notifications. Secure notification pairing never completes.
- [#67222](https://github.com/anomalyco/opencode/issues/67222) Failed browse MCP calls render as 'undefined is not a function (...yield*ke.error...)' instead of real tool error
- [#66427](https://github.com/anomalyco/opencode/issues/66427) google-vertex: AWS workload identity federation fails on google-auth-library 10.5.0 (fixed in 10.6.1)
- [#67220](https://github.com/anomalyco/opencode/issues/67220) browse 0.1.5: stale/unknown snapshot ref returns 'undefined is not a function (...yield*ke.error...)' instead of real error
- [#67241](https://github.com/anomalyco/opencode/issues/67241) ui: exit-code tag in shell rows wraps vertically when the command is long
- [#67239](https://github.com/anomalyco/opencode/issues/67239) Sidebar cannot refresh the folder document
- [#67151](https://github.com/anomalyco/opencode/issues/67151) [closed]
- [#67227](https://github.com/anomalyco/opencode/issues/67227) TUI crash: t.setSelectionColors is not a function. (In 't.setSelectionColors(B().background.selection,B().text.selection)', 't.setSelectionColors' is undefined)
- [#60509](https://github.com/anomalyco/opencode/issues/60509) edit and write can silently lose a concurrent successful file update
- [#67199](https://github.com/anomalyco/opencode/issues/67199) Free tier limit reset time keeps moving forward even without using any messages
- [#67190](https://github.com/anomalyco/opencode/issues/67190) /update does not respect npm `min-release-age`
- [#67185](https://github.com/anomalyco/opencode/issues/67185) desktop: permission prompts not shown - no permission.asked event emitted

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,043 · **Open issues:** 2,615 · **Last push:** <1h ago

On November 30, 2026, Qwen Code released version 0.29.1, which introduced a Hosted Harness feature allowing sessions to claim released sessions over a work poll instead of using round-robin placement, enhancing polling efficiency. Additionally, version 0.29.0-nightly.20261129.d038c00f included important documentation updates and enhancements to the web shell, alongside the SDK TypeScript release v0.1.41 and Qwen Code Desktop v0.29.1, both of which bundled the latest CLI. Significant merged features included a fix for permissions concerning AGENTS.md and improvements to managed agent connections. Among the new issues, the intermittent rejection of worker claims by the external workspace bootstrap (issue #18648) has drawn notable attention, reflecting potential stability concerns.

#### 🚀 New Releases
- [v0.29.1](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1) Release v0.29.1
- [v0.29.0-nightly.20261129.d038c00f](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0-nightly.20261129.d038c00f) Release v0.29.0-nightly.20261129.d038c00f
- [sdk-typescript-v0.1.41](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.41) SDK TypeScript Release v0.1.41
- [desktop-v0.29.1](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.29.1) Qwen Code Desktop v0.29.1

#### ✅ Merged PRs
- [#18704](https://github.com/QwenLM/qwen-code/pull/18704) fix(permissions): include AGENTS.md in Auto Mode project intent
- [#18690](https://github.com/QwenLM/qwen-code/pull/18690) feat(managed-agent): Connect the P1.2 holder channel end to end
- [#18530](https://github.com/QwenLM/qwen-code/pull/18530) feat(extensions): load AGENTS.md as default extension context
- [#18670](https://github.com/QwenLM/qwen-code/pull/18670) test(managed-agent): read the client turn, not the injected permission snapshot

#### 🐛 New Issues
- [#18648](https://github.com/QwenLM/qwen-code/issues/18648) External Workspace bootstrap intermittently rejects Worker claims before native binding `priority/P1` `type/bug` `managed-agent-server` 💬6
- [#18651](https://github.com/QwenLM/qwen-code/issues/18651) Subagent worktree cleanup deletes gitignored deliverables after a successful run `priority/P2` `type/bug` `category/tools` `scope/core` 💬5
- [#18666](https://github.com/QwenLM/qwen-code/issues/18666) tracking(web-shell): shell-mode history loses draft tags, and the open history panel can cover the editing-row entry `priority/P3` `type/bug` `category/ui` 💬4
- [#18667](https://github.com/QwenLM/qwen-code/issues/18667) MCP App tools bypass the executor-boundary invocation guard on reconnect: the "repair and never replay" invariant is declared but not enforced `priority/P3` `status/needs-triage` `type/bug` `category/security` 💬4
- [#18645](https://github.com/QwenLM/qwen-code/issues/18645) tracking(web-shell): follow-ups for touch-friendly sidebar actions (#18617) `priority/P2` `type/feature-request` `category/ui` `scope/components` 💬4
- [#18665](https://github.com/QwenLM/qwen-code/issues/18665) bug(managed-agent): both packaged /loop E2E arms fail on clean main — cron tool never called / no model round ran /loop create `priority/P1` `type/bug` `scope/ci-cd` `bug` 💬3
- [#18694](https://github.com/QwenLM/qwen-code/issues/18694) MCP OAuth login for the official GitHub remote MCP server cannot complete (DCR re-discovery truncates the legacy issuer to origin; no static clientId for httpUrl servers) `priority/P2` `type/bug` `category/authentication` `scope/oauth` 💬3
- [#18693](https://github.com/QwenLM/qwen-code/issues/18693) TUI does not render a completed reply after switching back to a session 💬2
- [#18696](https://github.com/QwenLM/qwen-code/issues/18696) deflake: packages/web-shell/client/e2e/generated-ui.retention.spec.ts › retains the actual App and Worker across virtual row unmounts @smoke `status/need-retesting` `priority/P3` `type/bug` `category/development` 💬2
- [#18687](https://github.com/QwenLM/qwen-code/issues/18687) Support per-subagent reasoning effort via `effort` frontmatter `priority/P2` `type/feature-request` `category/core` `category/configuration` 💬2
- [#18691](https://github.com/QwenLM/qwen-code/issues/18691) Main CI failed: E2E Tests — interactive/tui-agent-loop-parity.test.ts > … > 'a shell command cancelled while it ru…' `status/needs-triage` `type/bug` 💬1
- [#18675](https://github.com/QwenLM/qwen-code/issues/18675) Main CI failed: E2E Tests — interactive/tui-foreground-shell.test.ts > promotes a live foreground shell and exposes its real task lifetime `status/needs-triage` `type/bug` 💬1
- [#18658](https://github.com/QwenLM/qwen-code/issues/18658) <apk> 💬1
- [#18695](https://github.com/QwenLM/qwen-code/issues/18695) Main CI failed: tui-parity — interactive/tui-memory-manager.test.ts > Memory A: all four toggles including confirmation, hot/cold Workspac… `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#18252](https://github.com/QwenLM/qwen-code/issues/18252) Main CI failed: E2E Tests — cli/cron-tools.test.ts > … > should have cron tools registered by default (+73 more)
- [#17085](https://github.com/QwenLM/qwen-code/issues/17085) ECS runner fleet is stale: the qwen update failed
- [#18665](https://github.com/QwenLM/qwen-code/issues/18665) bug(managed-agent): both packaged /loop E2E arms fail on clean main — cron tool never called / no model round ran /loop create
- [#18625](https://github.com/QwenLM/qwen-code/issues/18625) Managed schedule listing returns another Workspace's schedules for multibyte identities
- [#18618](https://github.com/QwenLM/qwen-code/issues/18618) Follow-ups from PR #18592: work-pull candidate head-of-line blocking, poller stall, and pool-less enablement
- [#18691](https://github.com/QwenLM/qwen-code/issues/18691) Main CI failed: E2E Tests — interactive/tui-agent-loop-parity.test.ts > … > 'a shell command cancelled while it ru…'
- [#18675](https://github.com/QwenLM/qwen-code/issues/18675) Main CI failed: E2E Tests — interactive/tui-foreground-shell.test.ts > promotes a live foreground shell and exposes its real task lifetime
- [#18658](https://github.com/QwenLM/qwen-code/issues/18658) <apk>

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing: avoid shell=True in with_server.py
- [#1792](https://github.com/anthropics/skills/pull/1792) fix(docx): report LibreOffice timeout as an error and verify the output

_Quiet today: Gemini CLI_

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 395,447 · **Open issues:** 9,420 · **Last push:** <1h ago

On November 30, 2026, OpenClaw released two versions: v2026.11.12, which introduced several enhancements and fixes, and the beta v2026.12.1-beta.2, highlighting required email authentication for triggers and improvements in handling oversized tool results. The merged pull requests included significant updates such as loading model diagnostics only for observed completions and addressing bugs related to memory alerts in Linux containers. Notably, a new issue was reported concerning a persistent failure in sessions with AsyncWorkScopeClosedError after a scheduler job, which is garnering attention due to its impact on user workflows. Overall, this day saw critical updates that enhance both functionality and system stability in the OpenClaw ecosystem.

#### 🚀 New Releases
- [v2026.11.12](https://github.com/openclaw/openclaw/releases/tag/v2026.11.12) openclaw 2026.11.12
- [v2026.12.1-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.2) openclaw 2026.12.1-beta.2

#### ✅ Merged PRs
- [#208764](https://github.com/openclaw/openclaw/pull/208764) improve: load model diagnostics only for observed completions
- [#208762](https://github.com/openclaw/openclaw/pull/208762) fix(ci): check the provider-specific chat recovery URL
- [#208753](https://github.com/openclaw/openclaw/pull/208753) chore(ui): refresh control ui locales
- [#208250](https://github.com/openclaw/openclaw/pull/208250) test(gateway): isolate catalog home policy from login shells
- [#208761](https://github.com/openclaw/openclaw/pull/208761) improve(cli): defer container storage until environment staging
- [#208767](https://github.com/openclaw/openclaw/pull/208767) docs: load Solid and SDK skill recipes when needed
- [#208760](https://github.com/openclaw/openclaw/pull/208760) chore(ci): inventory skills discovery worker lifecycles
- [#208241](https://github.com/openclaw/openclaw/pull/208241) test(gateway): remove unused send request fixture default
- [#208754](https://github.com/openclaw/openclaw/pull/208754) fix: stop false critical memory alerts from file cache in Linux containers
- [#208719](https://github.com/openclaw/openclaw/pull/208719) fix: follow Claude’s MCP startup sequence in scheduled message tests
- [#208755](https://github.com/openclaw/openclaw/pull/208755) fix(cli): agent --json waits for a yielded turn's follow-up through the Gateway
- [#208734](https://github.com/openclaw/openclaw/pull/208734) fix(update): keep argument-error launcher fix at format 4
- [#207929](https://github.com/openclaw/openclaw/pull/207929) test(gateway): remove unused turn fixture defaults
- [#207939](https://github.com/openclaw/openclaw/pull/207939) test(gateway): remove unused boot and call fixture defaults
- [#208749](https://github.com/openclaw/openclaw/pull/208749) fix: keep slow WhatsApp inbox delivery from failing metadata tests
- [#208751](https://github.com/openclaw/openclaw/pull/208751) improve: skip unused model rows when provider plugins supply their own catalogs
- [#208708](https://github.com/openclaw/openclaw/pull/208708) fix: keep Stop and cancelled Advisor reviews out of fault logs
- [#208745](https://github.com/openclaw/openclaw/pull/208745) fix: keep WhatsApp replies plain when quoting is explicitly off
- [#208742](https://github.com/openclaw/openclaw/pull/208742) fix: let people drag providers into a new order in the model picker
- [#208706](https://github.com/openclaw/openclaw/pull/208706) fix: keep unsent chat drafts when reloading during prompt recall
- [#207934](https://github.com/openclaw/openclaw/pull/207934) test(gateway): remove unused board request default
- [#208701](https://github.com/openclaw/openclaw/pull/208701) fix(openshell): keep host saves during mirror copy-back
- [#208698](https://github.com/openclaw/openclaw/pull/208698) fix: restore the full repository dead-code check
- [#208736](https://github.com/openclaw/openclaw/pull/208736) fix(gateway): keep channel turns working after an account-scheduled reconnect
- [#208693](https://github.com/openclaw/openclaw/pull/208693) fix: finish channel-delivered ACP prompts after a reconnect
- [#208696](https://github.com/openclaw/openclaw/pull/208696) fix: catch up edited interval automations after a crash
- [#204987](https://github.com/openclaw/openclaw/pull/204987) feat: links to a setting open and highlight its row in Settings
- [#208230](https://github.com/openclaw/openclaw/pull/208230) test(gateway): remove unused requester model setup default
- [#208732](https://github.com/openclaw/openclaw/pull/208732) docs: fix file paths in three contributor skills
- [#208586](https://github.com/openclaw/openclaw/pull/208586) fix(gateway): publish with disabled system Git attributes
- [#208229](https://github.com/openclaw/openclaw/pull/208229) test(gateway): remove unused push fixture defaults
- [#208684](https://github.com/openclaw/openclaw/pull/208684) fix: keep rewind working after switching chat branches
- [#208583](https://github.com/openclaw/openclaw/pull/208583) fix: hide extra Claude CLI acknowledgment after a delivered chat reply
- [#208501](https://github.com/openclaw/openclaw/pull/208501) improve: keep Ask OpenClaw idle on routine Gateway events
- [#208504](https://github.com/openclaw/openclaw/pull/208504) improve: avoid rechecking worktree controls while typing a name
- [#208505](https://github.com/openclaw/openclaw/pull/208505) improve: avoid rechecking queued prompts while you type in chat
- [#208521](https://github.com/openclaw/openclaw/pull/208521) fix: keep Cloud environments from switching to another repository on refresh
- [#208549](https://github.com/openclaw/openclaw/pull/208549) fix: open the named member or node join request from the Inbox
- [#208221](https://github.com/openclaw/openclaw/pull/208221) test(gateway): remove redundant device-mail log assertions
- [#208060](https://github.com/openclaw/openclaw/pull/208060) fix: keep unavailable Workboard links on the requested board
- [#208714](https://github.com/openclaw/openclaw/pull/208714) fix: continue rate-limited turns on a backup model after tools finish
- [#208524](https://github.com/openclaw/openclaw/pull/208524) fix: open the matched message from chat search
- [#208487](https://github.com/openclaw/openclaw/pull/208487) fix: open the selected automation from command search
- [#208726](https://github.com/openclaw/openclaw/pull/208726) chore: wait for lazy Files preview modules to load in UI tests
- [#208725](https://github.com/openclaw/openclaw/pull/208725) test(ui): await the Workshop config editor in the retry test
- [#208018](https://github.com/openclaw/openclaw/pull/208018) fix: keep session names in Workboard filters
- [#208704](https://github.com/openclaw/openclaw/pull/208704) fix(amazon-bedrock): long Claude sessions get turns rejected with "thinking block bound to a different conversation"
- [#207942](https://github.com/openclaw/openclaw/pull/207942) test(gateway): remove unused Control UI fixture defaults
- [#208724](https://github.com/openclaw/openclaw/pull/208724) fix: wait for keyboard selection in picker browser tests
- [#208494](https://github.com/openclaw/openclaw/pull/208494) fix: open the linked tool in agent settings
- [#208092](https://github.com/openclaw/openclaw/pull/208092) fix: show model names in agent utility overrides
- [#208059](https://github.com/openclaw/openclaw/pull/208059) fix: keep unavailable agent links from opening another agent’s settings
- [#207988](https://github.com/openclaw/openclaw/pull/207988) fix: open the editor when editing an agent automation
- [#208089](https://github.com/openclaw/openclaw/pull/208089) fix: open the selected cloud worker profile in Advanced settings
- [#207994](https://github.com/openclaw/openclaw/pull/207994) fix: clear the previous automation when opening another one
- [#208498](https://github.com/openclaw/openclaw/pull/208498) fix: show the original chat upload from Files during search
- [#207991](https://github.com/openclaw/openclaw/pull/207991) fix: open original messages from archived chat replies
- [#207985](https://github.com/openclaw/openclaw/pull/207985) fix: open the selected installed skill from search
- [#207983](https://github.com/openclaw/openclaw/pull/207983) fix: keep unavailable Skill Workshop links on the requested item
- [#208088](https://github.com/openclaw/openclaw/pull/208088) fix: name the affected account in channel health alerts
- [#207997](https://github.com/openclaw/openclaw/pull/207997) fix: show installed plugin names in UI recovery messages
- [#208009](https://github.com/openclaw/openclaw/pull/208009) fix: show the installed engine name in Memory Overview
- [#208021](https://github.com/openclaw/openclaw/pull/208021) fix: show the default model’s name in Search settings
- [#208013](https://github.com/openclaw/openclaw/pull/208013) fix: use agent names for groups on the Sessions page
- [#208712](https://github.com/openclaw/openclaw/pull/208712) fix: give the model favorites keyboard test its selected session model
- [#208356](https://github.com/openclaw/openclaw/pull/208356) fix: stop dropping webhook deliveries while crash-loop safe mode holds channels
- [#208294](https://github.com/openclaw/openclaw/pull/208294) fix: keep queued follow-ups on the Codex subscription route
- [#208555](https://github.com/openclaw/openclaw/pull/208555) fix: open the requested browser after an uncertain member approval
- [#208105](https://github.com/openclaw/openclaw/pull/208105) improve: undo file removals in skill drafts
- [#208685](https://github.com/openclaw/openclaw/pull/208685) fix: keep slow node startup from failing pairing tests
- [#208560](https://github.com/openclaw/openclaw/pull/208560) fix: open the provider named by a chat sign-in failure
- [#208117](https://github.com/openclaw/openclaw/pull/208117) fix: show the attached shell when chat has only one terminal
- [#208016](https://github.com/openclaw/openclaw/pull/208016) fix: open the linked Workboard card from its session
- [#208220](https://github.com/openclaw/openclaw/pull/208220) test(gateway): remove unused approval request default
- [#208717](https://github.com/openclaw/openclaw/pull/208717) fix(test): expect the selected agent in Quick Chat sends
- [#208711](https://github.com/openclaw/openclaw/pull/208711) fix: test guest dictation in a session the guest owns
- [#208014](https://github.com/openclaw/openclaw/pull/208014) fix: show agent names when choosing a terminal session
- [#208454](https://github.com/openclaw/openclaw/pull/208454) fix: let Logbook pause capture while analysis is pending
- [#208050](https://github.com/openclaw/openclaw/pull/208050) fix: show the assigned agent name on dashboard cards
- [#208043](https://github.com/openclaw/openclaw/pull/208043) fix: show the creator’s name in the Settings agent picker
- [#208027](https://github.com/openclaw/openclaw/pull/208027) fix: show agent names in Current work
- [#207996](https://github.com/openclaw/openclaw/pull/207996) fix: show tool names when choosing which plugin tools to allow
- [#208442](https://github.com/openclaw/openclaw/pull/208442) fix: name the WhatsApp account before logging it out
- [#208044](https://github.com/openclaw/openclaw/pull/208044) fix: name the device before revoking its token
- [#208015](https://github.com/openclaw/openclaw/pull/208015) fix: show saved device aliases on unnamed pairing requests
- [#207998](https://github.com/openclaw/openclaw/pull/207998) fix: show which agent requested each pending approval
- [#208090](https://github.com/openclaw/openclaw/pull/208090) fix: keep the chat agent selected during model setup
- [#208084](https://github.com/openclaw/openclaw/pull/208084) fix: keep the selected agent when opening Memory Import
- [#208076](https://github.com/openclaw/openclaw/pull/208076) fix: keep a session group’s checkout choice when reselecting its folder
- [#208558](https://github.com/openclaw/openclaw/pull/208558) fix: preselect the only provider when adding a personal account
- [#207984](https://github.com/openclaw/openclaw/pull/207984) fix: keep other standing grants available during revocation
- [#207979](https://github.com/openclaw/openclaw/pull/207979) fix: keep the next search query editable during a provider test
- [#208509](https://github.com/openclaw/openclaw/pull/208509) fix: let you draft a Workboard card while agents start
- [#208458](https://github.com/openclaw/openclaw/pull/208458) fix: let people reopen chat search while it is searching
- [#207986](https://github.com/openclaw/openclaw/pull/207986) fix: let people close another portal while the first is closing
- [#208224](https://github.com/openclaw/openclaw/pull/208224) test(gateway): remove unused progress card fixture default
- [#208681](https://github.com/openclaw/openclaw/pull/208681) fix: keep Linux Quick Chat connected after /stop
- [#208700](https://github.com/openclaw/openclaw/pull/208700) fix: exercise dev-update gateway port checks on Windows
- [#208121](https://github.com/openclaw/openclaw/pull/208121) fix: keep empty Logbook days visible during refresh
- [#208146](https://github.com/openclaw/openclaw/pull/208146) fix: avoid flashing statistics when refreshing Systems without a device
- [#208694](https://github.com/openclaw/openclaw/pull/208694) fix: restore Windows coverage for fresh gateway release checks
- [#207978](https://github.com/openclaw/openclaw/pull/207978) fix: keep empty saved accounts visible during profile refresh
- [#208688](https://github.com/openclaw/openclaw/pull/208688) fix(ios): scale the automation run status icon with Dynamic Type
- [#208077](https://github.com/openclaw/openclaw/pull/208077) fix: keep agent skill filter results visible during refresh
- [#208111](https://github.com/openclaw/openclaw/pull/208111) fix: keep the ClawRouter pool summary still when refreshing
- [#208695](https://github.com/openclaw/openclaw/pull/208695) test: keep the macOS Swift CI guard independent of host tools
- [#208142](https://github.com/openclaw/openclaw/pull/208142) fix: keep empty paired devices visible during refresh
- [#208054](https://github.com/openclaw/openclaw/pull/208054) fix: keep empty automation history visible during refresh
- [#208052](https://github.com/openclaw/openclaw/pull/208052) fix: keep empty approval history visible during refresh
- [#208610](https://github.com/openclaw/openclaw/pull/208610) fix: keep complete reply fragments when paging session history
- [#208101](https://github.com/openclaw/openclaw/pull/208101) fix: keep the empty Inbox visible while mentions refresh
- [#208124](https://github.com/openclaw/openclaw/pull/208124) fix: keep recent changes steady when reopening history
- [#208058](https://github.com/openclaw/openclaw/pull/208058) fix: keep automation event details visible during refresh
- [#208132](https://github.com/openclaw/openclaw/pull/208132) fix: keep Memory overview visible during refresh
- [#208151](https://github.com/openclaw/openclaw/pull/208151) fix: keep linked Workboard automations visible during refresh
- [#208156](https://github.com/openclaw/openclaw/pull/208156) fix: keep terminal sessions visible during refresh
- [#208069](https://github.com/openclaw/openclaw/pull/208069) fix: keep chat search matches visible when searching again
- [#208046](https://github.com/openclaw/openclaw/pull/208046) fix: keep meeting notes and transcripts visible during refresh
- [#208131](https://github.com/openclaw/openclaw/pull/208131) fix: keep expanded chat folders visible when replies finish
- [#207944](https://github.com/openclaw/openclaw/pull/207944) test(gateway): simplify Control UI reader fixtures
- [#208692](https://github.com/openclaw/openclaw/pull/208692) chore(i18n): refresh native locales
- [#208653](https://github.com/openclaw/openclaw/pull/208653) fix: let /default switch a session back to the default model
- [#208680](https://github.com/openclaw/openclaw/pull/208680) fix: restore temp directories after Windows upgrade-lane tests
- [#208674](https://github.com/openclaw/openclaw/pull/208674) fix: clean up large managed worktrees without printing tracked filenames
- [#208679](https://github.com/openclaw/openclaw/pull/208679) fix: expect the 20-minute default in Windows packaged upgrade checks
- [#207950](https://github.com/openclaw/openclaw/pull/207950) test(gateway): remove unused PR and conversation fixture defaults
- [#207952](https://github.com/openclaw/openclaw/pull/207952) test(gateway): remove unused credential fixture defaults
- [#208646](https://github.com/openclaw/openclaw/pull/208646) fix: let Stop end a manual compaction
- [#208672](https://github.com/openclaw/openclaw/pull/208672) fix: keep the unsent draft when another chat client sends a message
- [#208673](https://github.com/openclaw/openclaw/pull/208673) refactor(openshell): take mirror file hashing from the plugin SDK
- [#208652](https://github.com/openclaw/openclaw/pull/208652) fix: explain why video description skipped a file
- [#208223](https://github.com/openclaw/openclaw/pull/208223) test(gateway): remove unused portal service fixture default
- [#207601](https://github.com/openclaw/openclaw/pull/207601) fix(openclaw-id): keep other people's pending sign-ins when one person starts many
- [#208647](https://github.com/openclaw/openclaw/pull/208647) fix: keep Linux Quick Chat drafts from going to a different agent
- [#196216](https://github.com/openclaw/openclaw/pull/196216) fix(android): expose current control states to screen readers
- [#208670](https://github.com/openclaw/openclaw/pull/208670) fix(ci): recognize OpenShell’s mirror imports in the filesystem audit
- [#208671](https://github.com/openclaw/openclaw/pull/208671) docs: explain how to package a source checkout for a local update
- [#208661](https://github.com/openclaw/openclaw/pull/208661) docs: shorten the required update implementation contract
- [#208470](https://github.com/openclaw/openclaw/pull/208470) test(gateway): assert failed startup bind endpoint
- [#208667](https://github.com/openclaw/openclaw/pull/208667) fix: honor edited active hours for waiting one-shot automations
- [#207144](https://github.com/openclaw/openclaw/pull/207144) improve: test label handoffs without prompting for an approval check
- [#208645](https://github.com/openclaw/openclaw/pull/208645) fix(ui): keep the previous chat collapsed while a new chat loads
- [#208421](https://github.com/openclaw/openclaw/pull/208421) test(gateway): reuse owned archive process directory
- [#208662](https://github.com/openclaw/openclaw/pull/208662) fix: stop the original ACP turn when the editor bridge reconnects
- [#208655](https://github.com/openclaw/openclaw/pull/208655) fix: let a GitHub publication retry follow the request already in recovery
- [#208176](https://github.com/openclaw/openclaw/pull/208176) fix: keep the Settings build label still as fonts load
- [#208651](https://github.com/openclaw/openclaw/pull/208651) fix: make the MCP sign-in recovery-link test deterministic
- [#208370](https://github.com/openclaw/openclaw/pull/208370) test(gateway): control memory admission during SDK fixture warmup
- [#208098](https://github.com/openclaw/openclaw/pull/208098) fix: keep learning from chat history when a conversation disappears
- [#208451](https://github.com/openclaw/openclaw/pull/208451) fix: preserve valid Codex approvals on paired devices
- [#208638](https://github.com/openclaw/openclaw/pull/208638) fix(ios): keep unsent text when selecting an agent interrupts Send
- [#208369](https://github.com/openclaw/openclaw/pull/208369) test(gateway): control memory admission in startup recovery fixture
- [#208649](https://github.com/openclaw/openclaw/pull/208649) fix: let workspace projection tests use the macOS temporary directory
- [#208628](https://github.com/openclaw/openclaw/pull/208628) fix: restore the previous update channel after a failed update
- [#208222](https://github.com/openclaw/openclaw/pull/208222) test(gateway): isolate node inventory from profile discovery
- [#208644](https://github.com/openclaw/openclaw/pull/208644) test(e2e): a turn without --timeout gets the run owner's deadline on both routes
- [#207957](https://github.com/openclaw/openclaw/pull/207957) test(gateway): remove unused title and observer fixture defaults
- [#208629](https://github.com/openclaw/openclaw/pull/208629) docs: make the manual service-account update end with a running Gateway
- [#207962](https://github.com/openclaw/openclaw/pull/207962) test(gateway): remove unused device revocation fixture defaults
- [#162684](https://github.com/openclaw/openclaw/pull/162684) fix(auto-reply): keep typing while a queued message waits its turn
- [#208642](https://github.com/openclaw/openclaw/pull/208642) fix: wake sleeping displays for local macOS VM tests
- [#208007](https://github.com/openclaw/openclaw/pull/208007) test(gateway): remove unused HTTP fixture defaults
- [#208636](https://github.com/openclaw/openclaw/pull/208636) ci: capture stalled macOS Swift tests before cancellation
- [#208028](https://github.com/openclaw/openclaw/pull/208028) test(gateway): remove unused playback fixture default
- [#207955](https://github.com/openclaw/openclaw/pull/207955) docs: add 2026.11.12 patch release notes
- [#208219](https://github.com/openclaw/openclaw/pull/208219) test(gateway): remove unused surface expiry default
- [#208633](https://github.com/openclaw/openclaw/pull/208633) fix: keep Slack and Discord progress tests checking the final reply
- [#208182](https://github.com/openclaw/openclaw/pull/208182) fix: keep personal desktop chats steady during reconnect
- [#208213](https://github.com/openclaw/openclaw/pull/208213) test(gateway): remove unused model projector default
- [#207964](https://github.com/openclaw/openclaw/pull/207964) test(gateway): remove unused fork fixture defaults
- [#208211](https://github.com/openclaw/openclaw/pull/208211) test(gateway): isolate model discovery auth fixture
- [#207987](https://github.com/openclaw/openclaw/pull/207987) test(gateway): remove unused workspace fixture defaults
- [#208627](https://github.com/openclaw/openclaw/pull/208627) fix: reduce Gateway stalls from large Code Mode tool results
- [#208497](https://github.com/openclaw/openclaw/pull/208497) fix: show a queued chat reply once as history catches up
- [#208061](https://github.com/openclaw/openclaw/pull/208061) fix(knowledge): keep page citations to superseded claim IDs readable
- [#208624](https://github.com/openclaw/openclaw/pull/208624) chore(i18n): refresh native locales
- [#208618](https://github.com/openclaw/openclaw/pull/208618) improve: use less CPU when opening long chat histories
- [#208591](https://github.com/openclaw/openclaw/pull/208591) fix(worker): remove partial Git packs after a failed history export
- [#208615](https://github.com/openclaw/openclaw/pull/208615) fix: apply edited LaunchAgent environment on Gateway restart
- [#208467](https://github.com/openclaw/openclaw/pull/208467) fix: find JSON text as displayed in chat
- [#208551](https://github.com/openclaw/openclaw/pull/208551) fix: mask short request credentials in HTTP debug captures
- [#208233](https://github.com/openclaw/openclaw/pull/208233) fix(openshell): keep host edits made during mirrored commands
- [#208622](https://github.com/openclaw/openclaw/pull/208622) fix: keep WebChat message-tool sends out of the session's bound channel
- [#208623](https://github.com/openclaw/openclaw/pull/208623) chore(ui): refresh control ui locales
- [#208576](https://github.com/openclaw/openclaw/pull/208576) fix: renew expiring OpenAI sign-ins during model catalog refresh
- [#208619](https://github.com/openclaw/openclaw/pull/208619) test(cron): give PR automation and running-disable fixtures real human owners
- [#208614](https://github.com/openclaw/openclaw/pull/208614) fix(tui): /stop stops all work in the session
- [#208208](https://github.com/openclaw/openclaw/pull/208208) test(gateway): remove unreachable login admission fixture branch
- [#208444](https://github.com/openclaw/openclaw/pull/208444) fix: keep session Details and chat controls stable during loading
- [#208198](https://github.com/openclaw/openclaw/pull/208198) test(gateway): isolate Doctor dream action workspaces
- [#208561](https://github.com/openclaw/openclaw/pull/208561) fix(gateway): keep a stopped reply's partial text through its own producer
- [#208200](https://github.com/openclaw/openclaw/pull/208200) test(gateway): isolate command authority from profile discovery
- [#208613](https://github.com/openclaw/openclaw/pull/208613) test: keep the Template Add authority test independent of Activity recaps
- [#208572](https://github.com/openclaw/openclaw/pull/208572) fix(cron): a stopped or deleted cron run is recorded as a cancellation, not a restart
- [#208196](https://github.com/openclaw/openclaw/pull/208196) test(gateway): remove unused cron fixture defaults
- [#208588](https://github.com/openclaw/openclaw/pull/208588) fix: let pending requests finish during a ready Gateway drain
- [#208535](https://github.com/openclaw/openclaw/pull/208535) fix: keep the latest Claude summary when forking after compaction
- [#208514](https://github.com/openclaw/openclaw/pull/208514) fix(agents): show the model its stopped partial reply on the next turn
- [#208195](https://github.com/openclaw/openclaw/pull/208195) test(gateway): remove unused cron transport fixture default
- [#208608](https://github.com/openclaw/openclaw/pull/208608) fix: tell users when a video uses a different aspect ratio
- [#208556](https://github.com/openclaw/openclaw/pull/208556) fix: keep queued follow-ups running after publication
- [#208568](https://github.com/openclaw/openclaw/pull/208568) fix: keep automatic Side chat and observer digests on the session provider
- [#208194](https://github.com/openclaw/openclaw/pull/208194) test(gateway): remove unused stop fixture default
- [#208491](https://github.com/openclaw/openclaw/pull/208491) fix: let /new default reset the model and keep multi-line /new prompts intact
- [#208601](https://github.com/openclaw/openclaw/pull/208601) fix: exercise Code Mode cancellation races under CI load
- [#208187](https://github.com/openclaw/openclaw/pull/208187) test(gateway): remove unused native consent client default
- [#208605](https://github.com/openclaw/openclaw/pull/208605) fix: keep the Connected apps locale test reliable on cold CI runs
- [#208599](https://github.com/openclaw/openclaw/pull/208599) fix(tui): say when earlier background subagents keep running after Esc
- [#208596](https://github.com/openclaw/openclaw/pull/208596) fix(qa): keep the Telegram automation creation reply in real-Gateway tests
- [#208587](https://github.com/openclaw/openclaw/pull/208587) fix: keep queued Slack group DM answers in their threads
- [#208598](https://github.com/openclaw/openclaw/pull/208598) fix: install skills from the current or parent directory
- [#208469](https://github.com/openclaw/openclaw/pull/208469) test: keep child-result test scripts in step with the completion check
- [#208462](https://github.com/openclaw/openclaw/pull/208462) fix: finish chat replies after a progress update
- [#208594](https://github.com/openclaw/openclaw/pull/208594) fix: keep the restart seal when the Gateway stops during transcript index repair
- [#208580](https://github.com/openclaw/openclaw/pull/208580) fix: let Escape dismiss a loading TUI agent picker
- [#208590](https://github.com/openclaw/openclaw/pull/208590) fix(macos): put the legacy credential prepare arguments one per line
- [#208039](https://github.com/openclaw/openclaw/pull/208039) test(gateway): remove unused standalone ticket fixture default
- [#208595](https://github.com/openclaw/openclaw/pull/208595) fix(test): preserve native SDK identity across workspace packages
- [#208526](https://github.com/openclaw/openclaw/pull/208526) fix(ios): keep drafts edited while Rewind is pending
- [#208449](https://github.com/openclaw/openclaw/pull/208449) fix: let Doctor maintain a stopped Windows Gateway
- [#208592](https://github.com/openclaw/openclaw/pull/208592) fix(test): keep worker exit and channel loss distinct in CI
- [#208045](https://github.com/openclaw/openclaw/pull/208045) test(gateway): remove unused mention sharing fixture defaults
- [#208183](https://github.com/openclaw/openclaw/pull/208183) fix: check first-run model discovery at fixed viewport sizes
- [#208582](https://github.com/openclaw/openclaw/pull/208582) fix(runway): use supported aspect ratios for Veo image-to-video
- [#207458](https://github.com/openclaw/openclaw/pull/207458) feat(ios): manage automations without leaving the app
- [#208569](https://github.com/openclaw/openclaw/pull/208569) fix: find chat messages by a skill’s displayed name
- [#208047](https://github.com/openclaw/openclaw/pull/208047) test(gateway): remove unused capability and catalog fixture defaults
- [#208552](https://github.com/openclaw/openclaw/pull/208552) fix: run one-shot automations when active hours open
- [#208585](https://github.com/openclaw/openclaw/pull/208585) fix: wait for the Gateway handshake before checking chat unsubscribe

#### 🐛 New Issues
- [#208464](https://github.com/openclaw/openclaw/issues/208464) [Bug]: Groq immediately fails `bug` `bug:behavior` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬6
- [#208665](https://github.com/openclaw/openclaw/issues/208665) CUA `computer` tool is run-scoped: a provider error removes it for the rest of the run and `computer.status probe:true` cannot restore it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬4
- [#208339](https://github.com/openclaw/openclaw/issues/208339) [Bug]: WebChat-started subagent completion posted to bound Telegram group with no chat.history copy `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-info` 💬4
- [#208559](https://github.com/openclaw/openclaw/issues/208559) [Bug]: Control UI freezes (survives reload) after clicking top-right automation indicator for Proactive check `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `P0` 💬4
- [#208312](https://github.com/openclaw/openclaw/issues/208312) [Bug]: Paired-Mac `computer` refused in two timer-fired jobs after 2026.11.7 → 2026.11.10 upgrade; interactive access still works `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬4
- [#208325](https://github.com/openclaw/openclaw/issues/208325) [Bug]: Control UI sidebar omits sessions carrying `placement: {state: "local"}` (pre-upgrade sessions) though `sessions.list` returns them (2026.11.5) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬4
- [#208686](https://github.com/openclaw/openclaw/issues/208686) 2026.11.12: session permanently fails with AsyncWorkScopeClosedError after a scheduler job's work scope is drained `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬3
- [#208635](https://github.com/openclaw/openclaw/issues/208635) [Bug]: Browser panel hides CLI-opened tabs and browser_show reports success without presentation feedback `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#208372](https://github.com/openclaw/openclaw/issues/208372) [Bug]: Docker healthcheck incorrectly marks Gateway as unhealthy when TLS is enabled `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#208277](https://github.com/openclaw/openclaw/issues/208277) [Bug]: Context overflow on every message even in fresh session (local Ollama model) `bug` `regression` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬3
- [#208314](https://github.com/openclaw/openclaw/issues/208314) [Bug]: Codex internal view_image/reference images leak into Telegram after explicit final media delivery `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬3
- [#208720](https://github.com/openclaw/openclaw/issues/208720) [Bug]: 2026.11.11 / Windows: ordinary chat spends minutes in local turn preparation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#208756](https://github.com/openclaw/openclaw/issues/208756) [Bug]: claude-cli sessions with >512 allowed tools cannot run node exec ("Session event producer tool surface exceeds the supported bound") `bug` `no-stale` `bug:behavior` `P2` 💬2
- [#208750](https://github.com/openclaw/openclaw/issues/208750) [Bug]: Outbound sends from a group-topic session are copied into agent:main:main as automation-result rows (group topics registered as kind=direct conversations with main as participant) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:session-state` 💬2
- [#208676](https://github.com/openclaw/openclaw/issues/208676) [Bug]: rejected-thinking transcript repair always fails ("Pending input relocation does not match its admitted transcript entry"), so the rejection repeats every turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#208675](https://github.com/openclaw/openclaw/issues/208675) [Bug]: amazon-bedrock adaptive thinking omits thinking-binding controls; every turn of a long session is rejected once ("bound to a different conversation") `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#208690](https://github.com/openclaw/openclaw/issues/208690) [Bug]: Cron isolated run: announce fallback re-sends a message the agent already sent with the message tool (user receives the same message twice) `P2` `clawsweeper:needs-info` `impact:message-loss` `issue-rating: 🦪 silver shellfish` 💬2
- [#208705](https://github.com/openclaw/openclaw/issues/208705) [Feature]: DeepSeek provider does not declare webFetchProviders — web_fetch cannot use DeepSeek /v1/tools/fetch `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬2
- [#208621](https://github.com/openclaw/openclaw/issues/208621) Update failure: package-update (2026.11.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#208118](https://github.com/openclaw/openclaw/issues/208118) openclaw message send writes two destination transcript rows per delivered message (different outbound-delivery IDs) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#208650](https://github.com/openclaw/openclaw/issues/208650) Cron isolated runs don't apply agentRuntime.id=claude-cli, route to API-key auth instead `P2` `clawsweeper:needs-info` `impact:auth-provider` `issue-rating: 🦪 silver shellfish` 💬2
- [#208448](https://github.com/openclaw/openclaw/issues/208448) [Bug]: Sessions (Threads) table no longer shows running state on rows — per-row status column and kind-glyph live dot removed (regression since #174984) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#207959](https://github.com/openclaw/openclaw/issues/207959) Knowledge page verification fails on a retained link to a superseded claim `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#208447](https://github.com/openclaw/openclaw/issues/208447) Daily session rollover preempts the very turn that triggers it: the first message after the reset hour aborts with no reply `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#208481](https://github.com/openclaw/openclaw/issues/208481) [Bug] MCP runtimes repeatedly become unavailable until Gateway restart despite healthy container – 2026.11.10 `P1` `impact:other` 💬2
- [#208489](https://github.com/openclaw/openclaw/issues/208489) path resolve exits as if no key matched when the input file is missing `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬2
- [#208293](https://github.com/openclaw/openclaw/issues/208293) [Bug]: Queued follow-ups and session-targeted cron runs fail with an API-key route error on Codex subscription setups `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#208409](https://github.com/openclaw/openclaw/issues/208409) Update failure: database-schema-preflight (2026.10.33) `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬2
- [#208247](https://github.com/openclaw/openclaw/issues/208247) Update failure: gateway-recovery-verification (2026.11.12) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#208175](https://github.com/openclaw/openclaw/issues/208175) Update failure: global-install-failed (2026.9.4) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#208099](https://github.com/openclaw/openclaw/issues/208099) Update failure: gateway-recovery-verification (2026.9.7) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#208300](https://github.com/openclaw/openclaw/issues/208300) Prompt cache rewrites on every turn-origin change: "## Current Exec Session State" (buildExecOverridePromptHint) stays in the persistent system suffix, rendered per sender on the channel path and never on the gateway agent path `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#208287](https://github.com/openclaw/openclaw/issues/208287) [Bug]: `agent exec` leaves plugin capture paths in the shared installed-plugin index that point into its deleted temp dir `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#208257](https://github.com/openclaw/openclaw/issues/208257) [Bug]: Codex runtime: each background exec completion wake starts a fresh native thread and replays ~100k chars of earlier wake notices (~75k input tokens per NO_REPLY turn) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#208201](https://github.com/openclaw/openclaw/issues/208201) [Bug]: Codex plugin tool factory does not receive external_user provenance on authenticated Control UI turns `bug` `no-stale` `bug:behavior` `P2` 💬2
- [#208167](https://github.com/openclaw/openclaw/issues/208167) Feature request: companion "nanobot" agent for assisted updates, recovery, and token-usage optimization `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬2
- [#207960](https://github.com/openclaw/openclaw/issues/207960) Knowledge conversation Scribe attempts history reads for cron job keys without a session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬2
- [#208082](https://github.com/openclaw/openclaw/issues/208082) Telegram topic automations report "delivery failed" when the turn sends its report with the message tool `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#208770](https://github.com/openclaw/openclaw/issues/208770) [Bug]: One tools.deny entry makes Codex send every OpenClaw tool inline, exceeding the request size limit `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#208766](https://github.com/openclaw/openclaw/issues/208766) Control UI login guidance omits --profile for device approval and Gateway token commands `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#208759](https://github.com/openclaw/openclaw/issues/208759) [Docs Bug]: contributor skills eagerly load conditional recipes `docs` `clawsweeper:intake:docs` 💬1
- [#208631](https://github.com/openclaw/openclaw/issues/208631) [Bug]: Linux cgroup v2: reclaimable page cache raises level=critical process_memory_threshold and publishes memory.critical every sample `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#208758](https://github.com/openclaw/openclaw/issues/208758) [Bug]: Untagged AbortError in a nested sessions_send reply turn is classified as `timeout` and slides the model fallback chain `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#208677](https://github.com/openclaw/openclaw/issues/208677) [Bug]: client Stop (chat.abort) and advisor run-end cancellations are logged as "lane task error" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#208752](https://github.com/openclaw/openclaw/issues/208752) [Bug]: macOS app Check for Updates shows all steps skipped when an earlier update was interrupted; managed-service handoff silently stalls and blocks updates for 75+ minutes `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `P0` 💬1
- [#208709](https://github.com/openclaw/openclaw/issues/208709) [Bug]: A run that requires a subscription account tells the sender to sign in again when the model route needs an API key `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#208737](https://github.com/openclaw/openclaw/issues/208737) [Bug]: Sidebar Status "All" never shows archived sessions above the 200-row list window `P2` `impact:ux-friction` 💬1
- [#208730](https://github.com/openclaw/openclaw/issues/208730) Automation scratch_get is cut at the live tool-result cap, so a run can't read back scratch the store accepted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208718](https://github.com/openclaw/openclaw/issues/208718) [Bug]: Each channel restart on config hot reload retains ~5 MiB of heap; toggling a channel config eventually OOMs the gateway `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:crash-loop` 💬1
- [#208716](https://github.com/openclaw/openclaw/issues/208716) [Bug]: macOS app: ApplicationRelocator re-validates the entire bundle forever when code-signing validation fails `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#208715](https://github.com/openclaw/openclaw/issues/208715) [Bug]: macOS app: menu-bar critter icon animation keeps main thread in status-item layout (CPU spikes, credential owner stalls) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:crash-loop` 💬1
- [#208707](https://github.com/openclaw/openclaw/issues/208707) [Bug]: macOS app update to 2026.11.10 shows "client credentials need recovery" while bundled CLI rejects retired hooks.allowPromptInjection `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#208660](https://github.com/openclaw/openclaw/issues/208660) [Docs Bug]: zh-CN/ja-JP Getting Started and installer pages still list Node 22/25 and Linux ARMv7 as supported (follow-up to #208452) `bug` `docs` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#208640](https://github.com/openclaw/openclaw/issues/208640) [Feature]: Optional channel notices for cross-agent requests `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208689](https://github.com/openclaw/openclaw/issues/208689) [Bug]: DeepSeek Responses loses reasoning_text on stateless tool continuation in 2026.11.12 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#208632](https://github.com/openclaw/openclaw/issues/208632) [Bug]: Managed worktree cleanup fails on repositories with about 200k tracked files (git ls-files output limit) and puts the file listing in the error `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#208678](https://github.com/openclaw/openclaw/issues/208678) [Bug]: 64-tool catalog advisory counts the whole searchable catalog under Code Mode / Tool Search `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208641](https://github.com/openclaw/openclaw/issues/208641) [Docs Bug]: Explain how to prepare an installable local OpenClaw tarball `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#208664](https://github.com/openclaw/openclaw/issues/208664) `computer` `launch_app` fails on Windows when the CUA driver is elevated (no `start_minimized` passthrough) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208656](https://github.com/openclaw/openclaw/issues/208656) [Feature]: Codex harness: keep chosen dynamic tools direct while the rest stay searchable `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208657](https://github.com/openclaw/openclaw/issues/208657) [Feature]: make the 1,200-character MCP tool description limit configurable and report truncation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208639](https://github.com/openclaw/openclaw/issues/208639) [Feature]: Expose a skill-visibility generation token so discovery captures can be fenced and freshness-checked `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#208410](https://github.com/openclaw/openclaw/issues/208410) [Bug]: Remote model catalog refresh reports OpenAI OAuth provider unavailable with token sharing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#208606](https://github.com/openclaw/openclaw/issues/208606) Update refusal `database-migration-owner-live` is shown as "needs exclusive access to [redacted-path]"; the node host PID and the fix are cut off `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#208603](https://github.com/openclaw/openclaw/issues/208603) Peekaboo window-scoped annotate fails on Chromium apps: 'inconsistent response evidence: window-context window title' `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#208602](https://github.com/openclaw/openclaw/issues/208602) macOS app still crashes (SIGTRAP in WebChatWindow.title) on Peekaboo screen annotate — 2026.11.11 `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#208382](https://github.com/openclaw/openclaw/issues/208382) [Bug]: [Bug]: Windows: 2026.11.12 Doctor refuses maintenance with service-ownership-unverified ("manager UID unavailable") on a standard S4U Scheduled Task — npm upgrade from 2026.11.10 blocked `bug` `regression` `P1` `clawsweeper:no-new-fix-pr` 💬1
- [#208527](https://github.com/openclaw/openclaw/issues/208527) Agent exec scratch at <workspace>/.openclaw/tmp is inventoried as durable state and never aged `P2` `clawsweeper:not-repro-on-main` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#208544](https://github.com/openclaw/openclaw/issues/208544) [Feature]: Search Talk, voice notes, and meetings by sound without keeping recordings by default `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#208538](https://github.com/openclaw/openclaw/issues/208538) [Feature]: Direct OpenAI WebRTC audio for native Android Talk `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208542](https://github.com/openclaw/openclaw/issues/208542) [Feature]: Qualify Home memory continuity across Knowledge and LosslessClaw after compaction and restart `P3` `issue-rating: 🌊 off-meta tidepool` `impact:other` 💬1
- [#208496](https://github.com/openclaw/openclaw/issues/208496) Path commands miss JSON keys when --file supplies the extension `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#208536](https://github.com/openclaw/openclaw/issues/208536) [Feature]: Clean-slate browser runs — opt-in ephemeral sandbox browser profiles `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208528](https://github.com/openclaw/openclaw/issues/208528) Drain-mode `gateway.suspend.prepare` answers `ready` with active work, contradicting the external-apps docs (behaviour change since 2026.11.3) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#208530](https://github.com/openclaw/openclaw/issues/208530) 2026.11.12: documented owner-edit recovery for memory provenance differs from stable behavior `P3` `impact:ux-friction` 💬1
- [#208520](https://github.com/openclaw/openclaw/issues/208520) npm-global update misclassifies an enclosing Homebrew Git repository `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#208366](https://github.com/openclaw/openclaw/issues/208366) [Bug]: Browser panel can't see or dismiss Chrome's passkey dialog in a headed managed browser, and the tab stops taking input `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208432](https://github.com/openclaw/openclaw/issues/208432) [Bug]: Session-entry SQLite conflict is treated as a model failure and walks the whole fallback chain `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#208490](https://github.com/openclaw/openclaw/issues/208490) [Bug]: Codex settled-turn finalization always fails when the current turn exceeds 200 items or 512 KiB (`item_limit` / `byte_limit`) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#208452](https://github.com/openclaw/openclaw/issues/208452) [Docs Bug]: zh-CN and ja-JP Node.js pages still list Node 22/25 as supported; install fails on those versions `bug` `docs` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#208433](https://github.com/openclaw/openclaw/issues/208433) main: check-test-types fails on ui/src/pages/logs/view.test.tsx:21 (TS2322 LogRow) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#208446](https://github.com/openclaw/openclaw/issues/208446) `transcriptRewritePreservesAdmission` rejects first-time prompt-projection and Codex annotation attaches, rotating the transcript generation on every turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208423](https://github.com/openclaw/openclaw/issues/208423) [Bug]: Android Control UI page stays HTTP when the gateway socket uses TLS `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#208424](https://github.com/openclaw/openclaw/issues/208424) [Bug]: Utility model Auto derives from the agent primary provider, so a session pinned to another provider still sends titles and recaps to the primary vendor `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#208422](https://github.com/openclaw/openclaw/issues/208422) [Bug]: 2026.11.11 / Windows: provider discovery synchronously recaptures Codex source and blocks the Gateway for minutes `P1` `impact:crash-loop` 💬1
- [#208420](https://github.com/openclaw/openclaw/issues/208420) [Feature]: Add a hosting guide for Podway `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208419](https://github.com/openclaw/openclaw/issues/208419) [Feature]: Exec allowlist option to match a script only on direct execution (not via bash/sh/env) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#208355](https://github.com/openclaw/openclaw/issues/208355) [Bug]: Channel webhooks return 404 while crash-loop safe mode suppresses channel auto-start, so providers drop deliveries `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#208347](https://github.com/openclaw/openclaw/issues/208347) [Docs Bug]: Simplified Chinese Tool Search docs still describe retired code mode as the default `P3` `impact:ux-friction` 💬1
- [#208295](https://github.com/openclaw/openclaw/issues/208295) main: installed package tree over the 47,500-entry budget (47,745), 2,255 entries from the shipped-updater cap `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#208379](https://github.com/openclaw/openclaw/issues/208379) [Feature]: Bind keep-last-N update cleanup to an approved manifest `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208152](https://github.com/openclaw/openclaw/issues/208152) [Bug]: agentTurn runs failing with "All models failed" record failureNotificationDeliveryStatus=not-requested; global cron.failureAlert (after:1) never alerts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:message-loss` 💬1
- [#208351](https://github.com/openclaw/openclaw/issues/208351) Add Atlara model provider support `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#208318](https://github.com/openclaw/openclaw/issues/208318) [Feature]: Let a Codex chat resume when a native background command exits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208292](https://github.com/openclaw/openclaw/issues/208292) [Bug]: Disposed Control UI incognito session leaves mailbox retry loop: 'Chat session storage admission ended' every ~750 ms `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#208289](https://github.com/openclaw/openclaw/issues/208289) [Docs Bug]: v2026.11.12 contribution record lists #205165 while tagged startup still uses copy-and-swap `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#208280](https://github.com/openclaw/openclaw/issues/208280) Knowledge Gmail ingest corrupts non-UTF-8 mail bodies (lossy UTF-8 decode ignores part charset) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#208272](https://github.com/openclaw/openclaw/issues/208272) Add scripted microphone-to-composer coverage for Control UI dictation `P3` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#208275](https://github.com/openclaw/openclaw/issues/208275) [Bug]: message tool lets an agent send through another agent's channel account when the run has no chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#208264](https://github.com/openclaw/openclaw/issues/208264) CLI fresh-session retry after session_expired never runs: clearCliSessionInStore compares a stale cached session entry `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#208256](https://github.com/openclaw/openclaw/issues/208256) [Bug]: Historical Slack migration test still calls the core normalizer after migration moved to the plugin `bug` `regression` 💬1
- [#208255](https://github.com/openclaw/openclaw/issues/208255) [Bug]: Control UI: `bug` `regression` 💬1
- [#208245](https://github.com/openclaw/openclaw/issues/208245) CLI live-session memory floor and session cap are hard-coded and ignore swap `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#208243](https://github.com/openclaw/openclaw/issues/208243) [Bug]: A Knowledge scribe stays on "Starting" with no Start again button when its setup turn ends without a status line `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#208235](https://github.com/openclaw/openclaw/issues/208235) [Bug]: Historical image-tool tests expect outside-root access despite allowed-directory restrictions `bug` `regression` `P3` 💬1
- [#208234](https://github.com/openclaw/openclaw/issues/208234) [Bug]: Historical group-intro prompt assertions disagree with generated text and WhatsApp capitalization `bug` `regression` `P3` 💬1
- [#208232](https://github.com/openclaw/openclaw/issues/208232) [Bug]: Historical directory watcher recreation test fails when the recreated directory reuses its inode `bug` `regression` `P3` 💬1
- [#208228](https://github.com/openclaw/openclaw/issues/208228) [Feature]: Honour per-server MCP tool approval on every runtime and provider, not only Codex `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#208231](https://github.com/openclaw/openclaw/issues/208231) [Bug]: Historical cron compatibility failure for persisted jobs without an enabled field `bug` `regression` 💬1
- [#208217](https://github.com/openclaw/openclaw/issues/208217) [Bug]: Subagent status test expects an active run, but the selector chooses a newer completed run `bug` `regression` `P3` `clawsweeper:needs-info` 💬1
- [#208218](https://github.com/openclaw/openclaw/issues/208218) [Bug]: Unsafe persisted session target test expects immediate rejection, but cron.run returns an enqueue success `bug` `regression` `P3` 💬1
- [#208216](https://github.com/openclaw/openclaw/issues/208216) [Bug]: Subagent status test expects an active run, but the selector chooses a newer completed run `bug` `bug:behavior` `P3` `clawsweeper:needs-info` 💬1
- [#208215](https://github.com/openclaw/openclaw/issues/208215) [Bug]: Plugin tools mock is missing copyPluginToolMeta in pi-tools.safe-bins.test.ts `bug` `bug:behavior` `P3` 💬1
- [#208210](https://github.com/openclaw/openclaw/issues/208210) [Bug]: Pending iterator read after timeout can consume subsequent events in a reconstructed streaming test `bug` `bug:behavior` `P3` 💬1
- [#208107](https://github.com/openclaw/openclaw/issues/208107) [Bug]: Slack: unthreaded DMs to user:U… land in the Slackbot DM instead of the app DM `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#208153](https://github.com/openclaw/openclaw/issues/208153) main: Control UI controller guard fails on chat-pane-shared.ts querySelector (#207792) `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#208129](https://github.com/openclaw/openclaw/issues/208129) openclaw agent: no way to request an optional reply; explicit NO_REPLY fails as empty_response (exit 1) `P2` `impact:ux-friction` 💬1
- [#208070](https://github.com/openclaw/openclaw/issues/208070) main: full core lint fails on Workboard e2e tests (curly, prefer-dom-node-text-content) `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#208057](https://github.com/openclaw/openclaw/issues/208057) [Bug]: Doctor waits on stale agent database leases after Linux PID/start-time reuse across reboot `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207973](https://github.com/openclaw/openclaw/issues/207973) [Bug]: Read-only operators get "Paired node Claude sessions are unavailable" with no hint that operator.write is missing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207975](https://github.com/openclaw/openclaw/issues/207975) [Bug]: Model fallback stops after a browser page read and a billing error `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207977](https://github.com/openclaw/openclaw/issues/207977) [Bug]: pnpm: `openclaw update repair` and later updates refuse after a 2026.11.10 → 2026.11.11 update run with `--no-restart` ("did not record OpenClaw 2026.11.11 serving") `P2` `impact:ux-friction` 💬1
- [#207970](https://github.com/openclaw/openclaw/issues/207970) Claude CLI: usage of the model call that follows a final message-tool send is lost when the host ends the turn `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#207956](https://github.com/openclaw/openclaw/issues/207956) [Bug]: web_fetch stalls on whitespace-heavy scraped markdown `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1

#### 🔒 Closed Issues
- [#191476](https://github.com/openclaw/openclaw/issues/191476) [Bug]: Matrix room stuck on "Plugin matrix consumer is closed" after image_generate completion run races a new inbound message
- [#159512](https://github.com/openclaw/openclaw/issues/159512) [Bug]: claude-cli: every subagent completion invalidates the requester CLI session twice (reason=mcp) because the resume hash includes the per-turn tool cap
- [#136405](https://github.com/openclaw/openclaw/issues/136405) memory_search hangs at 15s when remote embedding stalls; no per-call timeout/retry config
- [#166964](https://github.com/openclaw/openclaw/issues/166964) Subagent completion delivery fails permanently when the requester authority is revoked, and no revoke reason is logged
- [#142336](https://github.com/openclaw/openclaw/issues/142336) [Bug]: Core /dashboard shadows Telegram Mini App launcher in 2026.9.2+
- [#194334](https://github.com/openclaw/openclaw/issues/194334) [Bug]: MCP stdio runtimes become permanently un-evictable when their backing run context never clears, regardless of mcp.sessionIdleTtlMs
- [#184523](https://github.com/openclaw/openclaw/issues/184523) [Feature]: Diagnose embedding entitlement separately from working Codex OAuth inference
- [#182463](https://github.com/openclaw/openclaw/issues/182463) [Feature]: Workboard: dashboard action verbs for card archive and move
- [#155137](https://github.com/openclaw/openclaw/issues/155137) feat(perplexity): add optional Agent API research tool
- [#153853](https://github.com/openclaw/openclaw/issues/153853) [Bug]: Behavior bug (incorrect output/state without crash) — hang/timeout, no crash
- [#60398](https://github.com/openclaw/openclaw/issues/60398) gateway install fails with error 5 when home directory is on external APFS volume
- [#153622](https://github.com/openclaw/openclaw/issues/153622) [Bug]: macOS Peekaboo get_window_state stores a transient UUID as an owned snapshot
- [#201855](https://github.com/openclaw/openclaw/issues/201855) claude-cli "You've hit your 5-hour limit" classified as unknown, no auth-profile rotation; 429 credits_required retried as transient
- [#182270](https://github.com/openclaw/openclaw/issues/182270) [Feature]: Add Telegram-native copy-text buttons to message sends
- [#168231](https://github.com/openclaw/openclaw/issues/168231) [Bug]: Bounded Codex turns do not rotate auth profiles after usage-limit failure
- [#148053](https://github.com/openclaw/openclaw/issues/148053) [Bug]: Transient retry after a classified server_is_overloaded fails unclassified, discarding the reason — model fallback chain never consulted (reason=none)
- [#205231](https://github.com/openclaw/openclaw/issues/205231) [Bug]: macOS app shows misleading "credentials need recovery" modal when CLI migrates schema ahead of app
- [#207546](https://github.com/openclaw/openclaw/issues/207546) [Bug]: gateway send RPC reports "No delivery result" (UNAVAILABLE) when a message_sending hook suppresses the batch
- [#159976](https://github.com/openclaw/openclaw/issues/159976) [Bug]: Expired Streamable HTTP MCP session reconnects but does not retry the original tool call
- [#208339](https://github.com/openclaw/openclaw/issues/208339) [Bug]: WebChat-started subagent completion posted to bound Telegram group with no chat.history copy
- [#208559](https://github.com/openclaw/openclaw/issues/208559) [Bug]: Control UI freezes (survives reload) after clicking top-right automation indicator for Proactive check
- [#157062](https://github.com/openclaw/openclaw/issues/157062) [Bug]: bundle-mcp permanently leaks a live runtime slot when MCP session cleanup is "uncertain" (streamable-http DELETE 404)
- [#185942](https://github.com/openclaw/openclaw/issues/185942) [Bug]: Talk realtime consults never apply session.reset (daily), so voice-only use keeps a stale session indefinitely
- [#202643](https://github.com/openclaw/openclaw/issues/202643) [Bug]: MC-001: Empty Sweep Guard and Narrative Decomposition for Dreaming Pipeline
- [#188432](https://github.com/openclaw/openclaw/issues/188432) [Bug]: Control UI hides the assistant reply inside the work panel when the final message contains a reasoning block
- [#148189](https://github.com/openclaw/openclaw/issues/148189) [Bug]: classifyCompactionReason substring-matches "summary", so a context engine's benign idle status becomes summary_failed and kills the turn
- [#204651](https://github.com/openclaw/openclaw/issues/204651) [Bug]: Control UI chat cannot reply after sessions_yield — completion source reply refused 'require an authoritative current conversation' (visibleReplies: message_tool)
- [#208372](https://github.com/openclaw/openclaw/issues/208372) [Bug]: Docker healthcheck incorrectly marks Gateway as unhealthy when TLS is enabled
- [#191077](https://github.com/openclaw/openclaw/issues/191077) [Bug]: iOS chat: card + block padding leaves little width for replies on small iPhones
- [#173076](https://github.com/openclaw/openclaw/issues/173076) [Bug]: Skill upload lease-renewal heartbeat swallows renew failures and reports success
- [#172902](https://github.com/openclaw/openclaw/issues/172902) [Bug]: Why does the latest version of OpenClaw take longer and longer to start the gateway?
- [#208314](https://github.com/openclaw/openclaw/issues/208314) [Bug]: Codex internal view_image/reference images leak into Telegram after explicit final media delivery
- [#167317](https://github.com/openclaw/openclaw/issues/167317) [v2026.9.9] 三个 breaking default change 集中爆发：session 存储 / secrets / exec 权限（13h 实战反馈）
- [#167694](https://github.com/openclaw/openclaw/issues/167694) [v2026.9.9] Agent autonomy regression: auto-review blocks routine shared-infrastructure work that 9.5 agents could do
- [#207588](https://github.com/openclaw/openclaw/issues/207588) [Bug]: Zalo webhook: reply of the running turn is lost when a second message arrives (only last reply delivered)
- [#208675](https://github.com/openclaw/openclaw/issues/208675) [Bug]: amazon-bedrock adaptive thinking omits thinking-binding controls; every turn of a long session is rejected once ("bound to a different conversation")
- [#208690](https://github.com/openclaw/openclaw/issues/208690) [Bug]: Cron isolated run: announce fallback re-sends a message the agent already sent with the message tool (user receives the same message twice)
- [#162547](https://github.com/openclaw/openclaw/issues/162547) [Bug]: Telegram DM shows no typing indicator while a message waits behind a long live run
- [#207959](https://github.com/openclaw/openclaw/issues/207959) Knowledge page verification fails on a retained link to a superseded claim
- [#202700](https://github.com/openclaw/openclaw/issues/202700) # openclaw update --no-restart rolls back when a foreground gateway owns the state and an external agent store needs migration
- [#157553](https://github.com/openclaw/openclaw/issues/157553) Receive Telegram, Feishu, Teams, and Nextcloud webhooks on the Gateway port
- [#150869](https://github.com/openclaw/openclaw/issues/150869) Maintain baseline setup through canonical dependencies
- [#134575](https://github.com/openclaw/openclaw/issues/134575) Memory vector replacement can block Gateway RPC on large indexes
- [#131047](https://github.com/openclaw/openclaw/issues/131047) ci: startup-memory 'plugins list --json' straddles the 400 MB ceiling, failing main and PR runs
- [#129225](https://github.com/openclaw/openclaw/issues/129225) [Performance]: Control UI tool-title caches and queues grow without bounds
- [#208481](https://github.com/openclaw/openclaw/issues/208481) [Bug] MCP runtimes repeatedly become unavailable until Gateway restart despite healthy container – 2026.11.10
- [#206751](https://github.com/openclaw/openclaw/issues/206751) System events pile up on a main session that only receives internal turns; sessions_send notify then fails with a misleading "Notification was not queued."
- [#208293](https://github.com/openclaw/openclaw/issues/208293) [Bug]: Queued follow-ups and session-targeted cron runs fail with an API-key route error on Codex subscription setups
- [#208300](https://github.com/openclaw/openclaw/issues/208300) Prompt cache rewrites on every turn-origin change: "## Current Exec Session State" (buildExecOverridePromptHint) stays in the persistent system suffix, rendered per sender on the channel path and never on the gateway agent path
- [#207096](https://github.com/openclaw/openclaw/issues/207096) Bug: Nested tool activity lifecycle error causes Feishu consumer closed (message lost)
- [#208257](https://github.com/openclaw/openclaw/issues/208257) [Bug]: Codex runtime: each background exec completion wake starts a fresh native thread and replays ~100k chars of earlier wake notices (~75k input tokens per NO_REPLY turn)
- [#208201](https://github.com/openclaw/openclaw/issues/208201) [Bug]: Codex plugin tool factory does not receive external_user provenance on authenticated Control UI turns
- [#208167](https://github.com/openclaw/openclaw/issues/208167) Feature request: companion "nanobot" agent for assisted updates, recovery, and token-usage optimization
- [#206708](https://github.com/openclaw/openclaw/issues/206708) Hidden subagent background follow-ups reply directly into the requester's chat
- [#206133](https://github.com/openclaw/openclaw/issues/206133) [Bug]: Workboard agent tools say "card not found" for the short id the CLI shows
- [#208082](https://github.com/openclaw/openclaw/issues/208082) Telegram topic automations report "delivery failed" when the turn sends its report with the message tool
- [#208759](https://github.com/openclaw/openclaw/issues/208759) [Docs Bug]: contributor skills eagerly load conditional recipes
- [#208631](https://github.com/openclaw/openclaw/issues/208631) [Bug]: Linux cgroup v2: reclaimable page cache raises level=critical process_memory_threshold and publishes memory.critical every sample
- [#208677](https://github.com/openclaw/openclaw/issues/208677) [Bug]: client Stop (chat.abort) and advisor run-end cancellations are logged as "lane task error"
- [#208737](https://github.com/openclaw/openclaw/issues/208737) [Bug]: Sidebar Status "All" never shows archived sessions above the 200-row list window
- [#208660](https://github.com/openclaw/openclaw/issues/208660) [Docs Bug]: zh-CN/ja-JP Getting Started and installer pages still list Node 22/25 and Linux ARMv7 as supported (follow-up to #208452)
- [#208632](https://github.com/openclaw/openclaw/issues/208632) [Bug]: Managed worktree cleanup fails on repositories with about 200k tracked files (git ls-files output limit) and puts the file listing in the error
- [#208641](https://github.com/openclaw/openclaw/issues/208641) [Docs Bug]: Explain how to prepare an installable local OpenClaw tarball
- [#208410](https://github.com/openclaw/openclaw/issues/208410) [Bug]: Remote model catalog refresh reports OpenAI OAuth provider unavailable with token sharing
- [#203507](https://github.com/openclaw/openclaw/issues/203507) server.talk-consult-history 'isolates registered Talk replay' red on main after #203468
- [#155909](https://github.com/openclaw/openclaw/issues/155909) Gateway CI: active-request lifetime assertions fail by one on main
- [#155316](https://github.com/openclaw/openclaw/issues/155316) [Feature]: Move Decision tool prefilter to core with harness capability gating
- [#149874](https://github.com/openclaw/openclaw/issues/149874) Control UI: sidebar menu updates rebuild unchanged session projections
- [#148065](https://github.com/openclaw/openclaw/issues/148065) [Feature]: Read GitHub references beside chat through plugin link readers
- [#146197](https://github.com/openclaw/openclaw/issues/146197) Reduce SQLite fetch and payload materialization overhead
- [#144368](https://github.com/openclaw/openclaw/issues/144368) [Bug]: Skills watcher readiness restarts an unchanged warm Claude CLI session
- [#140003](https://github.com/openclaw/openclaw/issues/140003) Dispose scoped plugin resources after their last user finishes
- [#139887](https://github.com/openclaw/openclaw/issues/139887) Bug: macOS supervisor cleanup rejects successful commands with EPERM
- [#135652](https://github.com/openclaw/openclaw/issues/135652) [Bug]: Block queue admission can suppress a final after rejected delivery
- [#133541](https://github.com/openclaw/openclaw/issues/133541) [Feature]: Delay and shape the task prompt loading skeleton
- [#132884](https://github.com/openclaw/openclaw/issues/132884) [Bug]: Codex process registration can mask a child’s SQLite startup failure
- [#132502](https://github.com/openclaw/openclaw/issues/132502) Plugin conversation bindings fail strict agent identity projection
- [#131071](https://github.com/openclaw/openclaw/issues/131071) [Bug]: Labeled browser screenshots return mis-scaled annotation boxes on native high-DPI displays
- [#130472](https://github.com/openclaw/openclaw/issues/130472) [Bug]: live Gateway trajectory export times out before approval settlement
- [#128606](https://github.com/openclaw/openclaw/issues/128606) JSON commands emit empty stdout when shared config validation fails
- [#127644](https://github.com/openclaw/openclaw/issues/127644) Targeted macOS Settings opens retain a stale tab request that hijacks a later reopen
- [#127635](https://github.com/openclaw/openclaw/issues/127635) web_fetch provider fallback cannot receive cancellation and can cache late canceled work
- [#127627](https://github.com/openclaw/openclaw/issues/127627) Mistral maps unknown open-enum finish reasons to successful stop
- [#127612](https://github.com/openclaw/openclaw/issues/127612) macOS Launch at login races startup hydration and overlapping toggle intents
- [#127593](https://github.com/openclaw/openclaw/issues/127593) Session workspace can publish a superseded browse response and retire valid selection
- [#127592](https://github.com/openclaw/openclaw/issues/127592) Agents Files Refresh leaves active file content cached and stale
- [#127542](https://github.com/openclaw/openclaw/issues/127542) Document extractor drops ClawPDF truncation metadata and presents partial content as complete
- [#127533](https://github.com/openclaw/openclaw/issues/127533) Managed OpenAI transports inherit hidden SDK retries with abort-insensitive backoff
- [#127512](https://github.com/openclaw/openclaw/issues/127512) Late terminal.attach completion recreates streams after connection disposal
- [#127511](https://github.com/openclaw/openclaw/issues/127511) Progress-card cache remains stale across same-client Gateway reconnects
- [#127492](https://github.com/openclaw/openclaw/issues/127492) Outbound delivery drops caller cancellation before channel adapter fan-out
- [#127486](https://github.com/openclaw/openclaw/issues/127486) Linux logind listener exit during sleep leaks cycle depth and Gateway driver ownership
- [#127466](https://github.com/openclaw/openclaw/issues/127466) Linux Quick Chat retains and replays every per-frame layout snapshot behind a slow sync
- [#127458](https://github.com/openclaw/openclaw/issues/127458) macOS manual fallback discovery can republish stale gateways after discovery stops
- [#127451](https://github.com/openclaw/openclaw/issues/127451) CLI startup metadata signature omits the Tasks help registration owner
- [#127436](https://github.com/openclaw/openclaw/issues/127436) Repeated compaction summary text makes session_compact publish an older entry
- [#127428](https://github.com/openclaw/openclaw/issues/127428) QA scenario command lifecycle retains unbounded stdout and stderr until process settlement
- [#127262](https://github.com/openclaw/openclaw/issues/127262) [Bug]: SQLite transcript stats can combine different committed snapshots
- [#127250](https://github.com/openclaw/openclaw/issues/127250) [Bug]: complete uninstall guide omits Git wrappers and dedicated prefixes
- [#127243](https://github.com/openclaw/openclaw/issues/127243) [Bug]: App SDK stops automatic reconnect after the first failed retry
- [#127227](https://github.com/openclaw/openclaw/issues/127227) [Bug]: mixed sensitive command replies orphan public managed-media identities
- [#127219](https://github.com/openclaw/openclaw/issues/127219) [Bug]: per-agent exec cleanup retention is process-global and lazy
- [#127203](https://github.com/openclaw/openclaw/issues/127203) [Bug]: reload mode off documentation incorrectly says file watching is disabled
- [#127183](https://github.com/openclaw/openclaw/issues/127183) Skill watcher generations are unbounded across execution roots
- [#127022](https://github.com/openclaw/openclaw/issues/127022) [Bug]: Superseded New Session transition can override a newer route
- [#208382](https://github.com/openclaw/openclaw/issues/208382) [Bug]: [Bug]: Windows: 2026.11.12 Doctor refuses maintenance with service-ownership-unverified ("manager UID unavailable") on a standard S4U Scheduled Task — npm upgrade from 2026.11.10 blocked
- [#208527](https://github.com/openclaw/openclaw/issues/208527) Agent exec scratch at <workspace>/.openclaw/tmp is inventoried as durable state and never aged
- [#208496](https://github.com/openclaw/openclaw/issues/208496) Path commands miss JSON keys when --file supplies the extension
- [#208530](https://github.com/openclaw/openclaw/issues/208530) 2026.11.12: documented owner-edit recovery for memory provenance differs from stable behavior
- [#208366](https://github.com/openclaw/openclaw/issues/208366) [Bug]: Browser panel can't see or dismiss Chrome's passkey dialog in a headed managed browser, and the tab stops taking input
- [#207468](https://github.com/openclaw/openclaw/issues/207468) [Bug]: macOS credential recovery misses legacy app identity root; default Doctor succeeds but startup remains blocked
- [#208432](https://github.com/openclaw/openclaw/issues/208432) [Bug]: Session-entry SQLite conflict is treated as a model failure and walks the whole fallback chain
- [#208452](https://github.com/openclaw/openclaw/issues/208452) [Docs Bug]: zh-CN and ja-JP Node.js pages still list Node 22/25 as supported; install fails on those versions
- [#203341](https://github.com/openclaw/openclaw/issues/203341) [Docs Bug]: local-models guide has no way to verify a two-step tool task
- [#201990](https://github.com/openclaw/openclaw/issues/201990) [Bug]: channels add exits 0 with nothing written when the channel's plugin install fails or has no source
- [#208422](https://github.com/openclaw/openclaw/issues/208422) [Bug]: 2026.11.11 / Windows: provider discovery synchronously recaptures Codex source and blocks the Gateway for minutes
- [#208355](https://github.com/openclaw/openclaw/issues/208355) [Bug]: Channel webhooks return 404 while crash-loop safe mode suppresses channel auto-start, so providers drop deliveries
- [#208347](https://github.com/openclaw/openclaw/issues/208347) [Docs Bug]: Simplified Chinese Tool Search docs still describe retired code mode as the default
- [#206610](https://github.com/openclaw/openclaw/issues/206610) [Feature]: Knowledge keyword search should find records when a query has an extra word or a different word form
- [#208152](https://github.com/openclaw/openclaw/issues/208152) [Bug]: agentTurn runs failing with "All models failed" record failureNotificationDeliveryStatus=not-requested; global cron.failureAlert (after:1) never alerts
- [#208256](https://github.com/openclaw/openclaw/issues/208256) [Bug]: Historical Slack migration test still calls the core normalizer after migration moved to the plugin
- [#208255](https://github.com/openclaw/openclaw/issues/208255) [Bug]: Control UI:
- [#206556](https://github.com/openclaw/openclaw/issues/206556) [Bug]: Hidden subagent posts its raw report to the user's chat after a background exec
- [#208235](https://github.com/openclaw/openclaw/issues/208235) [Bug]: Historical image-tool tests expect outside-root access despite allowed-directory restrictions
- [#208234](https://github.com/openclaw/openclaw/issues/208234) [Bug]: Historical group-intro prompt assertions disagree with generated text and WhatsApp capitalization
- [#208232](https://github.com/openclaw/openclaw/issues/208232) [Bug]: Historical directory watcher recreation test fails when the recreated directory reuses its inode
- [#208231](https://github.com/openclaw/openclaw/issues/208231) [Bug]: Historical cron compatibility failure for persisted jobs without an enabled field
- [#208217](https://github.com/openclaw/openclaw/issues/208217) [Bug]: Subagent status test expects an active run, but the selector chooses a newer completed run
- [#208218](https://github.com/openclaw/openclaw/issues/208218) [Bug]: Unsafe persisted session target test expects immediate rejection, but cron.run returns an enqueue success
- [#208216](https://github.com/openclaw/openclaw/issues/208216) [Bug]: Subagent status test expects an active run, but the selector chooses a newer completed run
- [#208215](https://github.com/openclaw/openclaw/issues/208215) [Bug]: Plugin tools mock is missing copyPluginToolMeta in pi-tools.safe-bins.test.ts
- [#208210](https://github.com/openclaw/openclaw/issues/208210) [Bug]: Pending iterator read after timeout can consume subsequent events in a reconstructed streaming test
- [#207895](https://github.com/openclaw/openclaw/issues/207895) [Bug]: Model fallback never runs after a Code Mode program when the primary is overloaded (exec({code}) is replay-unsafe)
- [#208129](https://github.com/openclaw/openclaw/issues/208129) openclaw agent: no way to request an optional reply; explicit NO_REPLY fails as empty_response (exit 1)
- [#206767](https://github.com/openclaw/openclaw/issues/206767) [Bug]: Mobile web sidebar swipe-to-open no longer works on Android: the 32px edge strip collides with the system Back gesture
- [#207683](https://github.com/openclaw/openclaw/issues/207683) [Bug]: Nested Code Mode tool call caught by the guest's try/catch becomes lastToolError and fails a silent cron run (status=error, one-shot auto-disabled)
- [#207977](https://github.com/openclaw/openclaw/issues/207977) [Bug]: pnpm: `openclaw update repair` and later updates refuse after a 2026.11.10 → 2026.11.11 update run with `--no-restart` ("did not record OpenClaw 2026.11.11 serving")

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 267,045 · **Open issues:** 54,625 · **Last push:** 1h ago

On November 29, 2026, two new versions of Hermes Agent were released: canary.20261129T161541Z-v0.23.5 and canary.20261129T064533Z-v0.23.5, both of which are available for macOS on Apple Silicon. In terms of issues, several bugs were reported, including one where the gateway incorrectly creates a profile's Docker sandbox from the wrong `terminal.docker_volumes` and another where the Windows desktop version freezes on launch after update. A notable new feature request was raised for adding a reply/quote functionality to specific messages in the Desktop chat. Additionally, the owner-admission identity check the raised concern over broken admissions for board workers, highlighting ongoing integration challenges.

#### 🚀 New Releases
- [canary.20261129T161541Z-v0.23.5](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261129T161541Z-v0.23.5) Hermes Agent canary canary.20261129T161541Z-v0.23.5
- [canary.20261129T064533Z-v0.23.5](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261129T064533Z-v0.23.5) Hermes Agent canary canary.20261129T064533Z-v0.23.5

#### 🐛 New Issues
- [#161484](https://github.com/NousResearch/hermes-agent/issues/161484) owner-admission identity check refuses units using the hermes-lcm EnvironmentFile convention — board workers cannot be admitted `type/bug` `comp/cli` `comp/gateway` `area/auth` 💬4
- [#161409](https://github.com/NousResearch/hermes-agent/issues/161409) [Bug]: Gateway sometimes creates a profile's Docker sandbox from the wrong `terminal.docker_volumes` (empty, or another profile's) `type/security` `comp/tools` `tool/terminal` `tool/browser` 💬2
- [#161632](https://github.com/NousResearch/hermes-agent/issues/161632) [Bug]: Nix installs cannot lazy-install the keychain extra — pm install --extra keychain dies at the PM tools gate `type/bug` `comp/cli` `P3` `area/install-update` 💬2
- [#161664](https://github.com/NousResearch/hermes-agent/issues/161664) gateway: async bot_roster calls sync relay_operation -> fsync on the event loop; watchdog exits 75 under disk pressure `type/bug` `comp/gateway` `P2` 💬1
- [#161660](https://github.com/NousResearch/hermes-agent/issues/161660) Desktop chat: add reply/quote to a specific message (threaded context) `type/feature` `P3` `comp/desktop` `desktop/chat` 💬1
- [#161647](https://github.com/NousResearch/hermes-agent/issues/161647) secure_parent_dir chmods HERMES_HOME root to 0700 — breaks non-owner traversal (dedicated-uid sidecars) `type/bug` `comp/gateway` `tool/file` `P2` 💬1
- [#161641](https://github.com/NousResearch/hermes-agent/issues/161641) [Feature]: Collapsible plugin nav group and resizable divider in the sessions sidebar `type/feature` `P3` `comp/desktop` `desktop/sessions` 💬1
- [#161636](https://github.com/NousResearch/hermes-agent/issues/161636) [Bug]: Windows desktop freezes the whole OS on launch after updating to main@64a0dbbced (non-ASCII profile; regression vs v0.23.2, both on Electron 44.10.2) `type/bug` `P2` `comp/desktop` `os/windows` 💬1
- [#161595](https://github.com/NousResearch/hermes-agent/issues/161595) [Bug]: Desktop sends a no-op /model on every new chat, spawning the slash worker and delaying the first prompt by ~12 s `type/perf` `comp/cli` `comp/gateway` `provider/anthropic` 💬1
- [#161679](https://github.com/NousResearch/hermes-agent/issues/161679) [Bug]: Artifacts page cannot read sessions owned by a remote (non-active) gateway — silent 404s, "N could not be read" `type/bug` `P3` `comp/desktop` `area/sessions`
- [#161676](https://github.com/NousResearch/hermes-agent/issues/161676) [Bug]: env-log liveness probe reads empty pid file as "running" on bash POSIX mode (kill -0 '' exits 0) `type/bug` `comp/tools` `P2`
- [#161669](https://github.com/NousResearch/hermes-agent/issues/161669) [Feature]: privacy.redact_pii leaves the sender display name in the prompt and the [Name] prefix `type/security` `comp/gateway` `P3` `area/sessions`
- [#161666](https://github.com/NousResearch/hermes-agent/issues/161666) Desktop: model label renders MTP builds as "Mtp" (add to VENDOR_CASING) `type/bug` `tool/file` `P3` `comp/desktop`
- [#161658](https://github.com/NousResearch/hermes-agent/issues/161658) [Feature]: Allow option for read-only Docker bind mounts to preserve normal sandbox approval behavior `type/feature` `comp/tools` `tool/terminal` `backend/docker`
- [#161657](https://github.com/NousResearch/hermes-agent/issues/161657) [Feature]: Chat completions: distinguish client chats, follow compression, and omit resent inline images `type/feature` `comp/gateway` `P2` `area/sessions`
- [#161655](https://github.com/NousResearch/hermes-agent/issues/161655) [Feature]: revus Faggart house `P3`
- [#161650](https://github.com/NousResearch/hermes-agent/issues/161650) Windows: terminal wrapper fails at line 68 with `unexpected EOF` (exit_code forced to 2; write_file reports bytes_written: 0) `type/bug` `comp/tools` `tool/terminal` `tool/file`
- [#161646](https://github.com/NousResearch/hermes-agent/issues/161646) platform_toolsets: webapp sessions resolve the shared "cli" key — no separate surface pin `type/feature` `comp/tools` `area/config` `P3`
- [#161642](https://github.com/NousResearch/hermes-agent/issues/161642) Desktop/Studio: no way to declare reasoning-effort options for a self-hosted model, and the unknown-metadata fallback omits "off" `type/feature` `area/config` `P3` `comp/desktop`

#### 🔒 Closed Issues
- [#6799](https://github.com/NousResearch/hermes-agent/issues/6799) /model shows providers and models not configured in config.yaml
- [#147798](https://github.com/NousResearch/hermes-agent/issues/147798) fix(tui_gateway): skip in-process agent pre-warm and stash model switch when dashboard.turn_isolation is enabled
- [#161664](https://github.com/NousResearch/hermes-agent/issues/161664) gateway: async bot_roster calls sync relay_operation -> fsync on the event loop; watchdog exits 75 under disk pressure
- [#161660](https://github.com/NousResearch/hermes-agent/issues/161660) Desktop chat: add reply/quote to a specific message (threaded context)
- [#156361](https://github.com/NousResearch/hermes-agent/issues/156361) feat(fallback): support per-entry for_models glob selector in fallback_providers across startup and mid-turn failover
- [#141659](https://github.com/NousResearch/hermes-agent/issues/141659) The API-call log line does not say which pooled credential served the call
- [#141660](https://github.com/NousResearch/hermes-agent/issues/141660) "Fallback activated" does not say why
- [#155933](https://github.com/NousResearch/hermes-agent/issues/155933) fix(desktop): preserve multi-column layout and focused chat column when creating a session from a sidebar folder
- [#156363](https://github.com/NousResearch/hermes-agent/issues/156363) fix(desktop): prevent duplicate replies across boundary-cut reasoning folds and off-page in-flight journals
- [#158252](https://github.com/NousResearch/hermes-agent/issues/158252) Enforce same-family fallback bounds when fallback_providers entries omit for_models
- [#157223](https://github.com/NousResearch/hermes-agent/issues/157223) feat(gateway,updater,desktop): add gateway.client_only mode so remote-primary Desktop hosts skip local gateway auto-spawn and update resume
- [#158254](https://github.com/NousResearch/hermes-agent/issues/158254) [Feature]: Structured outline auto-formatting in Desktop chat composer (Tab, Shift-Tab, Shift-Enter)
- [#158255](https://github.com/NousResearch/hermes-agent/issues/158255) [Feature]: Server-persisted cross-machine Desktop window, profile, tab, and column layout save/restore
- [#158292](https://github.com/NousResearch/hermes-agent/issues/158292) [Feature]: Exact-cwd folder_model_defaults override on session.create
- [#141658](https://github.com/NousResearch/hermes-agent/issues/141658) Headless `hermes serve` with no gateway never fires cron jobs once Desktop is closed
- [#161647](https://github.com/NousResearch/hermes-agent/issues/161647) secure_parent_dir chmods HERMES_HOME root to 0700 — breaks non-owner traversal (dedicated-uid sidecars)
- [#161641](https://github.com/NousResearch/hermes-agent/issues/161641) [Feature]: Collapsible plugin nav group and resizable divider in the sessions sidebar

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 97,862 · **Open issues:** 11,413 · **Last push:** <1h ago

On November 30, 2026, there were no new releases for vLLM. However, several important features and fixes were merged, including a bugfix that addresses issues with boolean values for the model loader's num_threads (#69793) and enhancements to the frontend tool search capabilities (#69211). Performance improvements were also made, such as the fusing of aligned metadata CUDA graph inputs (#65182). A noteworthy new issue has arisen concerning the uninitialized shared memory and out-of-bounds access in the ExllamaLinearKernel, which indicates a potential risk for users relying on certain input configurations (#70701). Overall, the day featured significant contributions focused on performance enhancements and stability fixes.

#### ✅ Merged PRs
- [#69793](https://github.com/vllm-project/vllm/pull/69793) [Bugfix] Reject boolean values for model loader num_threads
- [#69211](https://github.com/vllm-project/vllm/pull/69211) [Frontend][Responses] Support client-executed tool search
- [#65182](https://github.com/vllm-project/vllm/pull/65182) [Perf][MRV2][Mamba2] Fuse aligned metadata CUDA graph inputs
- [#64722](https://github.com/vllm-project/vllm/pull/64722) [ROCm][MoRIIO] Support DCP for decode instance in PD disaggregated serving with MoRI WRITE mode
- [#67112](https://github.com/vllm-project/vllm/pull/67112) [Bugfix][Multimodal] Size the Gemma 4 profiling dummies to their token budgets
- [#70511](https://github.com/vllm-project/vllm/pull/70511) [Bugfix][Frontend] Render image_pil parts in the Inkling chat renderers
- [#70480](https://github.com/vllm-project/vllm/pull/70480) [Bugfix][Multimodal] Keep placeholders in item order when items match out of order
- [#69127](https://github.com/vllm-project/vllm/pull/69127) [Model] Add MiniCPM5-15B-A2.5B support
- [#70152](https://github.com/vllm-project/vllm/pull/70152) [Misc] Explain the non-Linux early return in collect_env.get_pkg_version
- [#65958](https://github.com/vllm-project/vllm/pull/65958) [Recipe] Kimi-K3.1-Pro: add MI325X (gfx942) single-node TP8 with DCP8
- [#68666](https://github.com/vllm-project/vllm/pull/68666) [ROCm][Recipe] Mistral Large 4: MI325X block-FP8 path with greedy DSpark
- [#70558](https://github.com/vllm-project/vllm/pull/70558) [CI] Fix flaky DeepCLIP and Step3 position embedding cache test

#### 🐛 New Issues
- [#70701](https://github.com/vllm-project/vllm/issues/70701) [Bug]: [Kernel] ExllamaLinearKernel / gptq_gemm: uninitialized shared memory and OOB access on in_features % 32 != 0 `quantization` 💬3
- [#70671](https://github.com/vllm-project/vllm/issues/70671) [Bug]: draft_lm_head_quantization="fp8" fails at startup with --linear-backend b12x: "requires static per-tensor activation scales" `bug` `quantization` 💬2
- [#70648](https://github.com/vllm-project/vllm/issues/70648) [Bug]: Compressed-tensors NVFP4 MoE: experts with `input_global_scale` 0 make every token NaN on FLASHINFER_CUTLASS `quantization` 💬2
- [#70625](https://github.com/vllm-project/vllm/issues/70625) [Bug] StatelessProcessGroup.all_reduce silently ignores unsupported ReduceOp (e.g., ReduceOp.AVG), returning unreduced rank-0 tensor without error 💬2
- [#70690](https://github.com/vllm-project/vllm/issues/70690) [Feature][RL] Verify rollout weight checksums when Ray weight sync finishes 💬1
- [#70665](https://github.com/vllm-project/vllm/issues/70665) [Bug]: With data parallelism, the Rust frontend reports a different num_gpu_blocks in vllm:cache_config_info than Python `rust` 💬1
- [#70642](https://github.com/vllm-project/vllm/issues/70642) [Bug]: A MultiConnector that can receive KV but is classified as nonreceiving `bug` 💬1
- [#70628](https://github.com/vllm-project/vllm/issues/70628) [Bug]: LoRA on NemotronH latent-MoE projections (fc1_latent_proj / fc2_latent_proj) loads silently and is never applied 💬1
- [#70614](https://github.com/vllm-project/vllm/issues/70614) [Bug]: DeepSeek V4/V4.1 streaming holds nullable-string and undeclared-key tool arguments until </｜DSML｜parameter> `tool-calling` `deepseek` 💬1
- [#70591](https://github.com/vllm-project/vllm/issues/70591) [Bug] DeepSeek-V4-Flash-Vision-Exp hangs at vision encoder cache profiling on 2x GB10 (sm_121) TP=2 `deepseek` `quantization` 💬1
- [#70578](https://github.com/vllm-project/vllm/issues/70578) [Bug]: Logprob token strings drop the leading space for Phi-3, Zephyr and LLaVA-1.5 tokenizers 💬1
- [#70730](https://github.com/vllm-project/vllm/issues/70730) [Bug]: Qwen3.8-Flash-Next-FP4-Local: EngineCore segfaults in cudaGraphLaunch with MTP and 2 requests in flight (0.34.0, sm120)
- [#70726](https://github.com/vllm-project/vllm/issues/70726) [Bug]: Kimi Linear APC on/off produced different greedy tokens with zero cache hits on v0.32.0 — scheduler split behavior linked to the KDA internal-checkpoint capability introduced by #68157 `kimi` `scheduler`
- [#70718](https://github.com/vllm-project/vllm/issues/70718) [Bug][SM120] Xid 31 (FAULT_PDE ACCESS_TYPE_VIRT_READ) during long prefill on DeepSeek-V4.1-Flash sparse MLA — wild bulk gather, memcheck-silent `deepseek`
- [#70717](https://github.com/vllm-project/vllm/issues/70717) [Bug]: VLLM_BATCH_INVARIANT=1 is not batch invariant for gpt-oss-120b on H100 with FLASH_ATTN (FA3); TRITON_ATTN is `gpt-oss` `batch-invariance`
- [#70700](https://github.com/vllm-project/vllm/issues/70700) [Feature]: Opt-in cumulative thinking budget across reasoning blocks `tool-calling`
- [#70675](https://github.com/vllm-project/vllm/issues/70675) [Bug]: NIXL compatibility hash omits the model revision, so P/D silently transfers KV between different checkpoints of the same model ID `bug` `kv-connector`
- [#70658](https://github.com/vllm-project/vllm/issues/70658) [Bug]: Late streaming-input EOF drops the terminal RequestOutput
- [#70636](https://github.com/vllm-project/vllm/issues/70636) [Bug][KV Offload]: GDS offload (FSOffloadingSpec) with canonical_layout and TP>=2 silently loads another rank's KV
- [#70632](https://github.com/vllm-project/vllm/issues/70632) [Bug]: OffloadingConnector sync loads (`sync_load_budget_bytes > 0`) corrupt outputs of hybrid Mamba/GDN models (Qwen3.5): Mamba prefix-cache pre-copy reads the hit block before the load
- [#70623](https://github.com/vllm-project/vllm/issues/70623) [Bug]: Streaming /cohere/v2/chat computes logprobs when requested but drops them from content-delta SSE events
- [#70607](https://github.com/vllm-project/vllm/issues/70607) [Bug]: NVFP4 vision encoder can't be sharded with TP>1 ("in features size is not multiple of 16") for Qwen3.8-Flash-Next-FP4-Local `bug` `quantization`

#### 🔒 Closed Issues
- [#56892](https://github.com/vllm-project/vllm/issues/56892) [Bug/Perf] DeepSeek-V4.1-Flash on SM120 (RTX PRO 6000 Blackwell, 8xTP): extremely low decode throughput with --enforce-eager; CUDA graphs unusable — please prioritize SM120 graph capture fix
- [#54777](https://github.com/vllm-project/vllm/issues/54777) [RFC]: GDS kv offloading
- [#49421](https://github.com/vllm-project/vllm/issues/49421) [Feature]: Support for GLM-5.2 NVFP4 on NVIDIA RTX PRO 6000 (SM120 Architecture)
- [#43713](https://github.com/vllm-project/vllm/issues/43713) [Bug]: qwen3_xml tool parser emits invalid JSON for multiple <function=...> blocks inside one <tool_call>
- [#50102](https://github.com/vllm-project/vllm/issues/50102) [Usage]: It seems that there is no kimi-k3-cu129 docker.
- [#67934](https://github.com/vllm-project/vllm/issues/67934) [RFC]: Expose EPLB expert topology and per-expert token load metrics

### SGLang (`sgl-project/sglang`)

**Stars:** 39,191 · **Open issues:** 7,498 · **Last push:** <1h ago

There were no new releases for SGLang on November 30, 2026. However, several important pull requests were merged, including a performance enhancement for NPU memory caching with the use of AscendC scatter (#53530), and a fix in the diffusion module to improve Nano DiT streaming mode when GPU constraints are encountered (#52122). Additionally, the ability to support embedding offload with UVA was added (#41530), while issues related to sampling and watermark stages were refactored for better code management (#53664, #53655). Notably, a critical bug was reported regarding the startup crash when using `--enable-return-routed-experts` on the ERNIE-4.5-VL model, highlighting a configuration issue that could impact users (#53934).

#### ✅ Merged PRs
- [#52653](https://github.com/sgl-project/sglang/pull/52653) [Fix] attention: Default SM100 MHA to fa4 when trtllm-gen has no kernels for the head dims
- [#53530](https://github.com/sgl-project/sglang/pull/53530) [Perf] [NPU] mem-cache: Use AscendC scatter for MLA cache writes
- [#53664](https://github.com/sgl-project/sglang/pull/53664) [Refactor] sampling: Make the watermark stage edit logits only and leave the draw to the pipeline
- [#51964](https://github.com/sgl-project/sglang/pull/51964) [Chore] deps: Bump FlashInfer to 0.7.5.post1
- [#41530](https://github.com/sgl-project/sglang/pull/41530) [Feat] [NPU] ple: Support embedding offload with UVA
- [#42388](https://github.com/sgl-project/sglang/pull/42388) [Feat] gdn: Bit-exact tuple replay for linear-chain spec verify
- [#51473](https://github.com/sgl-project/sglang/pull/51473) [Feat] [NVIDIA] attention: Support DSA dense prefill on SM120
- [#52122](https://github.com/sgl-project/sglang/pull/52122) [Fix] diffusion/cosmos3: Stream the Nano DiT in auto mode when it does not fit the GPU
- [#53972](https://github.com/sgl-project/sglang/pull/53972) [Feat] diffusion: [sglang-miles] Roll out MiniMax H3 video and audio on the shared rollout controller
- [#53890](https://github.com/sgl-project/sglang/pull/53890) [Fix] muse-spark: Isolate vision encoding from language sequence parallelism
- [#50798](https://github.com/sgl-project/sglang/pull/50798) [Doc] [Intel] cookbook: add validated Xeon recipes for 23 autoregressive models
- [#53854](https://github.com/sgl-project/sglang/pull/53854) [Perf] diffusion: Reuse Hy-Nomas single-key camera projections across denoising steps
- [#51428](https://github.com/sgl-project/sglang/pull/51428) [Fix] deps: Raise fastokens floor to >=0.3.5 to avoid an HTTP-process deadlock
- [#42795](https://github.com/sgl-project/sglang/pull/42795) [Fix] lora: Correct GLM-5.3 Flash projection dimensions
- [#53657](https://github.com/sgl-project/sglang/pull/53657) [Refactor] sampling: Group `SamplingBatchInfo` by writer and make `set_step_state` the one launch writer
- [#51690](https://github.com/sgl-project/sglang/pull/51690) [Perf] [NVIDIA] megakernel-binding: Skip the Protocol check in megakernel_can_run_graph without a tensor entry
- [#53964](https://github.com/sgl-project/sglang/pull/53964) [Test] unit: Trim the per-commit CPU unit suite to high-signal tests
- [#44195](https://github.com/sgl-project/sglang/pull/44195) [Fix] GDN: Take prefix-cache checkpoints from the fp32 state in the Triton kernel
- [#53508](https://github.com/sgl-project/sglang/pull/53508) [Perf] [Intel] cpu-kernels: Add L2 dequant cache for INT4 GEMM/MoE, optimize MoE block align, and split MXFP4 kernels
- [#53655](https://github.com/sgl-project/sglang/pull/53655) [Refactor] sampling: Store the stage facts in `SamplingFacts` and delete `VerifyRoute`
- [#51139](https://github.com/sgl-project/sglang/pull/51139) [Fix] encoder: Report an unsent embedding and a missing port over gRPC instead of answering success
- [#51125](https://github.com/sgl-project/sglang/pull/51125) [Fix] encoder: Close video decoders on every exit of the video loading path
- [#51216](https://github.com/sgl-project/sglang/pull/51216) [Fix] qwen4: Align fused verify state rows with PP commit
- [#52622](https://github.com/sgl-project/sglang/pull/52622) [Feat] xpu: Consolidate simple XPU enablements
- [#53649](https://github.com/sgl-project/sglang/pull/53649) [Refactor] sampling: Store the sampler param facts once in `SamplingFacts`
- [#53057](https://github.com/sgl-project/sglang/pull/53057) [Perf] [NPU] deepseek-v4.1: Fuse A3 and A5 mHC pre-mix with CANN V2
- [#53867](https://github.com/sgl-project/sglang/pull/53867) [Chore] [AMD] monokernels: Pin sgl-amd-mono at 48b650ef
- [#53156](https://github.com/sgl-project/sglang/pull/53156) [Perf] hunyuan_v4_flash: Single-pass iHC post + pre + RMSNorm on SM90
- [#53448](https://github.com/sgl-project/sglang/pull/53448) [Fix] openai: Return 400, not 500, for a malformed legacy response_format.schema
- [#41879](https://github.com/sgl-project/sglang/pull/41879) [Perf] [AMD] Qwen3.5/Qwen3.8: Opt-in AITER FlyDSL causal conv1d prefill
- [#53009](https://github.com/sgl-project/sglang/pull/53009) [CI] [Intel] ci/xpu: Add a job-started guard that refuses PR-authored workflows on XPU runners
- [#53931](https://github.com/sgl-project/sglang/pull/53931) [Fix] diffusion: Run Z-Image padding tests with the required runtime
- [#49228](https://github.com/sgl-project/sglang/pull/49228) [Feat] [MLU] ops: Add fused operator support
- [#39550](https://github.com/sgl-project/sglang/pull/39550) [Fix] HiCache: NIXL Tier-3 Bug Fixes
- [#53472](https://github.com/sgl-project/sglang/pull/53472) [Fix] [NPU] Hicache: support layer-first split MLA pages in Mooncake L3
- [#53197](https://github.com/sgl-project/sglang/pull/53197) [Refactor] sampling: Read the per-slot sampling table by index in the graphs; delete the gather reuse
- [#53800](https://github.com/sgl-project/sglang/pull/53800) [Fix] [NVIDIA] dsa/dcp: Keep the fused top-k's score loads behind its PDL wait
- [#53794](https://github.com/sgl-project/sglang/pull/53794) [CI] pr-test-extra: Skip the 8-gpu-h20 job until an H20 runner is back
- [#53663](https://github.com/sgl-project/sglang/pull/53663) [CI] docker: Check deep_ep is installed, not imported, in the CI image build
- [#53669](https://github.com/sgl-project/sglang/pull/53669) [CI] Diffusion: Scope kernel GPU tests and preserve failure diagnostics
- [#53917](https://github.com/sgl-project/sglang/pull/53917) [Perf] [NVIDIA] diffusion: Fuse UMT5 relative bias lookup and masking
- [#51622](https://github.com/sgl-project/sglang/pull/51622) [Feat] rust-server: Fall back to the Python MM processor
- [#51156](https://github.com/sgl-project/sglang/pull/51156) [Feat] rust-server: Serve Qwen3-VL video on /generate and chat
- [#52177](https://github.com/sgl-project/sglang/pull/52177) [Perf] [AMD] diffusion: Assemble a MiniMax-H3 VAE window's tiles in one kernel
- [#53251](https://github.com/sgl-project/sglang/pull/53251) [Fix] Diffusion: Honor fully qualified model ID overrides
- [#29949](https://github.com/sgl-project/sglang/pull/29949) [Fix] Diffusion: cap Apple Silicon memory reporting at the Metal working set
- [#53792](https://github.com/sgl-project/sglang/pull/53792) [Fix] diffusion/pi05: Apply the checkpoint camera layout in the HTTP server
- [#53795](https://github.com/sgl-project/sglang/pull/53795) [Perf] diffusion/pi05: Skip the prefix model's unused last-layer output
- [#43654](https://github.com/sgl-project/sglang/pull/43654) [Feat] diffusion: Serve the LLaDA-Image Turbo FP8 checkpoint on one GPU
- [#52987](https://github.com/sgl-project/sglang/pull/52987) [Fix] multimodal: Apply the configured media source policy in Rust
- [#53898](https://github.com/sgl-project/sglang/pull/53898) [Fix] docker/cpu: Scope the PyTorch wheel index to CPU packages
- [#49879](https://github.com/sgl-project/sglang/pull/49879) [Fix] Z-Image: Correct and optimize Ulysses sequence layout

#### 🐛 New Issues
- [#53934](https://github.com/sgl-project/sglang/issues/53934) [Bug] --enable-return-routed-experts on ERNIE-4.5-VL: startup crash (config has `moe_k`, not `num_experts_per_tok`) and misplaced rows for mixed text/image batches 💬2
- [#53918](https://github.com/sgl-project/sglang/issues/53918) [Bug] Native multimodal /generate batch occasionally returns another image’s description under the correct request ID 💬2
- [#53849](https://github.com/sgl-project/sglang/issues/53849) [Bug] Dynamic HiCache storage attach hangs healthy ranks in _create_sync_groups when any rank is locally non-idle or fails backend creation 💬2
- [#53828](https://github.com/sgl-project/sglang/issues/53828) [Bug] Non-positive `--page-size` bypasses validation and crashes startup internally 💬2
- [#53958](https://github.com/sgl-project/sglang/issues/53958) [Bug] Cannot buid sglang-kernel for Metal 💬1
- [#53905](https://github.com/sgl-project/sglang/issues/53905) [RL Numerics] --rl-on-policy-target fsdp silently downgrades rollout logprobs to pure-BF16 log_softmax (sampler.py:243-248) and crashes on TPU; T=1.0 log(softmax) drift & pre-truncation top_p/top_k logprobs 💬1
- [#53887](https://github.com/sgl-project/sglang/issues/53887) [Bug] GroupCoordinator.send_recv_tensor_dict mixes CPU (cpu_group) and CUDA (device_group) P2POps in a single batch_isend_irecv call 💬1
- [#53827](https://github.com/sgl-project/sglang/issues/53827) [Bug] `--ep-size` accepts zero or values larger than TP, then crashes rank derivation with `ZeroDivisionError` 💬1
- [#53915](https://github.com/sgl-project/sglang/issues/53915) [Bug] Add a shared lifecycle regression for Mamba/GDN state consistency

#### 🔒 Closed Issues
- [#28874](https://github.com/sgl-project/sglang/issues/28874) HiSparse Roadmap for Long-Context Sparse Serving
- [#38731](https://github.com/sgl-project/sglang/issues/38731) Qwen3.8-Flash-Next Roadmap
- [#41654](https://github.com/sgl-project/sglang/issues/41654) [Bug][Simulator] --max-total-tokens on a hybrid mamba/GDN model crashes with TypeError: NoneType // int — the mamba sizing step is skipped on that branch
- [#38334](https://github.com/sgl-project/sglang/issues/38334) [RFC] Gluon MegaMoE: SGLang Integration and Multi-Node Support
- [#53447](https://github.com/sgl-project/sglang/issues/53447) [Bug] openai: a malformed legacy response_format.schema returns HTTP 500 instead of 400
- [#41923](https://github.com/sgl-project/sglang/issues/41923) [Bug] --cuda-graph-max-bs-prefill silently rounds down to the nearest capture bucket (decode does not), which can disable post-capture KV sizing
- [#41828](https://github.com/sgl-project/sglang/issues/41828) [Bug] PEFT adapters with bias="lora_only" or "all" crash or silently corrupt weights during normalize_qkv_proj
- [#41882](https://github.com/sgl-project/sglang/issues/41882) [Bug] MultimemAllGatherer in LogitsProcessor crashes with SIGFPE on platforms without CUDA multicast (WSL2), even with symm-mem flags off
- [#40948](https://github.com/sgl-project/sglang/issues/40948) [Bug] Triton kernel load_binary fails with "operation not permitted" during decode CUDA graph replay (QSA graph_metadata) on GB10/SM121, cascades into GPU-memory exhaustion and a full driver lockup requiring hard reboot
- [#37834](https://github.com/sgl-project/sglang/issues/37834) [Bug] --enable-linear-replayssm forces no_buffer, which degrades mamba prefix caching and inflates TTFT up to 4.7x
- [#41853](https://github.com/sgl-project/sglang/issues/41853) [RFC] Gluon MegaMoE: EP8 MXFP4 and EP16 FP8 Support
- [#41835](https://github.com/sgl-project/sglang/issues/41835) [Bug] AutoRoundConfig ignores packed_modules_mapping and hf_to_sglang_mapper, breaking two AutoRound checkpoints
- [#41821](https://github.com/sgl-project/sglang/issues/41821) Apertus2509Detector (streaming) drops the second tool block and trailing text when they arrive in the same chunk`
- [#25746](https://github.com/sgl-project/sglang/issues/25746) [Feature] SM90 Q8KV8 FP8 Sparse MLA Prefill Kernel and SGLang NSA Runtime Integration
- [#51472](https://github.com/sgl-project/sglang/issues/51472) [Bug] [NVIDIA] DSA dense-prefill threshold is ignored on SM120 despite native FA4 support

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 136,660 · **Open issues:** 2,721 · **Last push:** 2h ago

On November 30, 2026, several noteworthy updates were released for llama.cpp, including version b12855, which added a timing object to Anthropic's /v1/messages responses to enhance prompt and generation speed reporting. Version b12854 featured the integration of a shared kv argument parser with llama-bench, while b12852 introduced GCN HIP sparse fattn support. Additionally, significant merged pull requests included the addition of MiniCPM5 MoE support in #32644 and various fixes addressing performance and compatibility issues, such as #33227, which resolved a macro shadowing bug in HIP. Notably, a new issue was raised (#33317) regarding the handling of rope types during Hugging Face to GGUF conversions for Qwen3.5 MoE.

#### 🚀 New Releases
- [b12855](https://github.com/ggml-org/llama.cpp/releases/tag/b12855) b12855
- [b12854](https://github.com/ggml-org/llama.cpp/releases/tag/b12854) b12854
- [b12853](https://github.com/ggml-org/llama.cpp/releases/tag/b12853) b12853
- [b12852](https://github.com/ggml-org/llama.cpp/releases/tag/b12852) b12852
- [b12849](https://github.com/ggml-org/llama.cpp/releases/tag/b12849) b12849
- [b12847](https://github.com/ggml-org/llama.cpp/releases/tag/b12847) b12847
- [b12846](https://github.com/ggml-org/llama.cpp/releases/tag/b12846) b12846
- [b12845](https://github.com/ggml-org/llama.cpp/releases/tag/b12845) b12845
- [b12844](https://github.com/ggml-org/llama.cpp/releases/tag/b12844) b12844

#### ✅ Merged PRs
- [#30244](https://github.com/ggml-org/llama.cpp/pull/30244) server : include timings in Anthropic /v1/messages responses
- [#32831](https://github.com/ggml-org/llama.cpp/pull/32831) common : share the kv arg parser with llama-bench
- [#31862](https://github.com/ggml-org/llama.cpp/pull/31862) server : pass in --json-schema to chat parsing
- [#30370](https://github.com/ggml-org/llama.cpp/pull/30370) ggml-cuda: Add GCN HIP sparse fattn
- [#33041](https://github.com/ggml-org/llama.cpp/pull/33041) mtmd: fix qwen3omni deepstack allow audio and video
- [#33312](https://github.com/ggml-org/llama.cpp/pull/33312) convert : warn when per-channel FP8 weights are dequantized
- [#33227](https://github.com/ggml-org/llama.cpp/pull/33227) hip: fix CU_CHECK macro shadowing causing infinite loop with VMM
- [#33310](https://github.com/ggml-org/llama.cpp/pull/33310) vendor : update cpp-httplib-0.69.0
- [#32644](https://github.com/ggml-org/llama.cpp/pull/32644) models: add MiniCPM5 MoE support
- [#33192](https://github.com/ggml-org/llama.cpp/pull/33192) webgpu: speed up prefill for flash_attn and rms_norm_mul
- [#33266](https://github.com/ggml-org/llama.cpp/pull/33266) webgpu: apply the weight scale of MUL_MAT and MUL_MAT_ID
- [#33275](https://github.com/ggml-org/llama.cpp/pull/33275) gemma4 : fix 12B model size label

#### 🐛 New Issues
- [#33317](https://github.com/ggml-org/llama.cpp/issues/33317) Misc. bug: Qwen3.5 MoE: Handle rope_type = "default" during Hugging Face to GGUF conversion `bug-unconfirmed` 💬1
- [#33300](https://github.com/ggml-org/llama.cpp/issues/33300) common/jinja: replace(old, new, 0) performs unbounded replacement instead of no-op `bug-unconfirmed` 💬1
- [#33345](https://github.com/ggml-org/llama.cpp/issues/33345) Misc. bug: State save while a K-shift is pending writes shifted positions with un-rotated keys (restored snapshot is corrupt) `bug-unconfirmed`
- [#33342](https://github.com/ggml-org/llama.cpp/issues/33342) Eval bug: OpenVINO: llama.cpp OpenVINO uses more VRAM than OVMS on similar model `bug-unconfirmed`
- [#33341](https://github.com/ggml-org/llama.cpp/issues/33341) Eval bug: Vulkan --split-mode tensor prefill drops to 67 t/s on Qwen3.8-27B (qwen35) with dual Arc Pro B70
- [#33340](https://github.com/ggml-org/llama.cpp/issues/33340) Eval bug: SYCL AOT (-DGGML_SYCL_DEVICE_ARCH=bmg-g31) fails at runtime with "No device image found for external symbol frexpf"
- [#33338](https://github.com/ggml-org/llama.cpp/issues/33338) Eval bug: ModernBERT reranker (hs-rerank-1) gives nondeterministic and wrong /v1/rerank scores on Vulkan (RADV gfx1036) `bug-unconfirmed`
- [#33334](https://github.com/ggml-org/llama.cpp/issues/33334) Misc. bug: [Regression] web-ui reasoning dropdown doesnt show token amount anymore `bug-unconfirmed`
- [#33335](https://github.com/ggml-org/llama.cpp/issues/33335) Misc. bug: jinja: `%` operator does not follow Python semantics for negative operands
- [#33332](https://github.com/ggml-org/llama.cpp/issues/33332) Eval bug: Vulkan -sm tensor, generation stays slow after a long prompt
- [#33330](https://github.com/ggml-org/llama.cpp/issues/33330) Misc. bug: Vulkan refuses weight-scaled matmuls, so Gemma 4 MoE down experts run on the CPU
- [#33324](https://github.com/ggml-org/llama.cpp/issues/33324) Feature Request: server: share the query prefix per batch in causal /v1/rerank `enhancement`
- [#33326](https://github.com/ggml-org/llama.cpp/issues/33326) Misc. bug: Vulkan keeps NVFP4 MoE expert weights on the CPU (RX 7600 XT / RDNA3)
- [#33325](https://github.com/ggml-org/llama.cpp/issues/33325) Eval bug: Vulkan: `GGML_ASSERT(tensors[i]->data != NULL && "tensor not allocated")` in `server_slot::prompt_save` on Vulkan when a second request reuses the cached slot (CPU backend works) `bug-unconfirmed`
- [#33304](https://github.com/ggml-org/llama.cpp/issues/33304) ggml-cpu: AMX extra buffer aborts Clef GET_ROWS during graph scheduling
- [#33302](https://github.com/ggml-org/llama.cpp/issues/33302) Eval bug: Vulkan (RADV, gfx1151): silent wrong logits when 3 llama-server processes generate at once on compute queues `bug-unconfirmed`
- [#33301](https://github.com/ggml-org/llama.cpp/issues/33301) Misc. bug: SPM vocab skips SentencePiece normalization (nfkc/nmt_nfkc models tokenize differently)
- [#33299](https://github.com/ggml-org/llama.cpp/issues/33299) [Speculative] --spec-type ngram-mod collapses from 79% to 10.9% acceptance inside JSON-escaped coding-agent tool calls
- [#33297](https://github.com/ggml-org/llama.cpp/issues/33297) Eval bug: llama_model_load: error loading model: tensor 'blk.0.attn_qkv.weight' of type nvfp4 requires a weight scale, but 'blk.0.attn_qkv.scale' is missing; re-convert the model `bug-unconfirmed`
- [#33294](https://github.com/ggml-org/llama.cpp/issues/33294) NCCL allreduce hangs on tensor-split without NVLink (PCIe only)
- [#33291](https://github.com/ggml-org/llama.cpp/issues/33291) Feature Request: Hadamard-folded GGUFs from MACaQ `enhancement`
- [#33285](https://github.com/ggml-org/llama.cpp/issues/33285) server: on Windows, the container/ssh tools runtime corrupts binary and non-UTF-8 files (read_file base64 / read_media, edit_file)
- [#33282](https://github.com/ggml-org/llama.cpp/issues/33282) Eval bug: SYCL, 2x Arc Pro B60 with --split-mode layer: llama-server hangs in warmup (xe bcs page fault) with --spec-type draft-mtp since #31669

#### 🔒 Closed Issues
- [#30577](https://github.com/ggml-org/llama.cpp/issues/30577) Misc. bug: llama-server Denial Of Service exchaust VRAM
- [#29498](https://github.com/ggml-org/llama.cpp/issues/29498) bug: a client-set `X-Conversation-Id` disables disconnect-cancellation and accumulates uncapped resumable-stream sessions, can cause memory DoS
- [#32105](https://github.com/ggml-org/llama.cpp/issues/32105) Misc. bug: HIP: CU_CHECK(err) in the VMM pool lets cuMemAddressReserve spin forever
- [#30568](https://github.com/ggml-org/llama.cpp/issues/30568) Vulkan (Strix Halo gfx1151, Windows): speculative decoding throughput halves at --spec-draft-n-max 4 vs 3 despite fixed synthetic acceptance (Qwen3.8-27B MTP)
- [#30571](https://github.com/ggml-org/llama.cpp/issues/30571) Feature Request: Platform-dependent Keep Awake logic
- [#30633](https://github.com/ggml-org/llama.cpp/issues/30633) Eval bug: rpc-server -c: cache files truncated on disk-full are later served as valid cache hits → silent weight corruption / garbage output
- [#33029](https://github.com/ggml-org/llama.cpp/issues/33029) Misc. bug: qwen3-omni deepstack pair mismatch, allow audio and vision
- [#33253](https://github.com/ggml-org/llama.cpp/issues/33253) Compile bug: build issue GGML_NATIVE is being ignore for most platforms
- [#33215](https://github.com/ggml-org/llama.cpp/issues/33215) Misc. bug: per-channel FP8 is silently dequantized to F16, with no warning and no way to detect it

### Ollama (`ollama/ollama`)

**Stars:** 188,557 · **Open issues:** 4,860 · **Last push:** 9h ago

On November 30, 2026, Ollama had a relatively routine day with no new releases. A significant merged pull request, #20012, aimed to enhance the mlxrunner by preserving a chat's restore points, provided memory conditions allow. Among newly reported issues, the most noteworthy is #20021, which highlights a problematic context-window lookup during `ollama launch` for model references ending in `:latest:local`, indicating a crucial area for user experience improvement. Other notable issues include time optimization for Gemma 4 chat responses and problems with model file serialization and CLI speech streaming, pointing to ongoing challenges in usability and functionality that the team will need to address.

#### ✅ Merged PRs
- [#20012](https://github.com/ollama/ollama/pull/20012) mlxrunner: keep a chat's restore points unless memory is short

#### 🐛 New Issues
- [#20021](https://github.com/ollama/ollama/issues/20021) `ollama launch` context-window lookup fails for model references ending in `:latest:local` 💬3
- [#20004](https://github.com/ollama/ollama/issues/20004) mlxrunner: reduce time to first response in warm Gemma 4 MTP chat 💬2
- [#20007](https://github.com/ollama/ollama/issues/20007) Modelfile serialization corrupts multiline templates containing triple quotes 💬2
- [#20020](https://github.com/ollama/ollama/issues/20020) CLI speech streaming fails to emit completed paragraphs before EOF when input uses CRLF line endings 💬1
- [#20003](https://github.com/ollama/ollama/issues/20003) mlxrunner: avoid a Gemma 4 attention normalization layout copy 💬1
- [#20030](https://github.com/ollama/ollama/issues/20030) `ollama push` retries an accepted upload part with the same range and fails with 404
- [#20028](https://github.com/ollama/ollama/issues/20028) MLX /api/embed changes embedding vectors when truncation splits a UTF-8 character `bug`
- [#20022](https://github.com/ollama/ollama/issues/20022) gemma4: a tool call written as `call:name({})` is dropped (name keeps the `(`, args fail on the `)`)
- [#20018](https://github.com/ollama/ollama/issues/20018) `ollama launch openclaw` replaces a JSON5 openclaw.json, like the example in OpenClaw's docs, with a file holding only the Ollama keys
- [#20006](https://github.com/ollama/ollama/issues/20006) Request priority: let an interactive chat go ahead of batch requests on the same server `feature request`
- [#20005](https://github.com/ollama/ollama/issues/20005) OpenAI-compat endpoint: wrong-typed `messages` returns raw Go decoder output instead of the validator's error format (low severity, error text only)
- [#19996](https://github.com/ollama/ollama/issues/19996) `ollama ps` / `/api/ps` under-reports model SIZE and shows "100% GPU" for a model that doesn't fit in VRAM (Windows, RTX 5070 Ti) `bug`
- [#19997](https://github.com/ollama/ollama/issues/19997) `phi4-mini`: malformed JSON (missing closing `}` and `,`) when rendering multi-turn `tool_calls` history
- [#19995](https://github.com/ollama/ollama/issues/19995) mlx: reduce threadgroup synchronization in the Inkling 2 Mini attention prologue

#### 🔒 Closed Issues
- [#18193](https://github.com/ollama/ollama/issues/18193) [Cloud] glm-5.3 can enter endless reasoning and eventually abort tasks in both OpenCode and ZCode, while official Z.AI works normally
- [#20007](https://github.com/ollama/ollama/issues/20007) Modelfile serialization corrupts multiline templates containing triple quotes

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,141 · **Open issues:** 5,579 · **Last push:** <1h ago

There were no new releases for LiteLLM today, but several significant features and fixes were merged. Notably, improvements to the gateway now include a mechanism for forward safeguards on native messages (#55110), the ability to serve JWT calls that reflect team or user memberships (#54853), and various performance enhancements related to stream processing (#55061, #55065). Additionally, several bugs were reported, including a potential issue with non-streaming responses dropping provider headers (#55035) and an error event causing duplicate requests post message start (#55033). The focus on JWT handling and performance optimizations indicates ongoing efforts to enhance the system's security and efficiency.

#### ✅ Merged PRs
- [#53712](https://github.com/BerriAI/litellm/pull/53712) feat(gateway): record prometheus metrics in the rust gateway
- [#55070](https://github.com/BerriAI/litellm/pull/55070) fix(prometheus): read the proxy failure hook's client ip and user agent from litellm_metadata
- [#55075](https://github.com/BerriAI/litellm/pull/55075) refactor(claude): keep Claude Code's listed model ids in one Rust crate
- [#54974](https://github.com/BerriAI/litellm/pull/54974) fix(gateway): read Claude Code's listed model ids back natively
- [#55127](https://github.com/BerriAI/litellm/pull/55127) test(customers): pin the clock in the two budget reset window tests
- [#55113](https://github.com/BerriAI/litellm/pull/55113) fix(gateway): forward anthropic-beta to azure_ai on native messages
- [#55032](https://github.com/BerriAI/litellm/pull/55032) fix(bedrock): forward the inline-tools beta on Bedrock Invoke
- [#55080](https://github.com/BerriAI/litellm/pull/55080) fix(guardrails): drop hop-by-hop headers from generic guardrail request_headers
- [#55045](https://github.com/BerriAI/litellm/pull/55045) feat(ui): group embedded Lens navigation and show unread findings
- [#55065](https://github.com/BerriAI/litellm/pull/55065) perf(host): hand a stream to an in-process host whole
- [#55061](https://github.com/BerriAI/litellm/pull/55061) perf(gateway): watch a served stream in a single pass
- [#55055](https://github.com/BerriAI/litellm/pull/55055) perf(gateway): watch a served stream through one observed pass
- [#55074](https://github.com/BerriAI/litellm/pull/55074) perf(tracing): keep log values with nothing to hide as they are
- [#55072](https://github.com/BerriAI/litellm/pull/55072) perf(redaction): search secret patterns on the regex automata, lookaround behind literal gates
- [#55071](https://github.com/BerriAI/litellm/pull/55071) perf(redaction): find secrets as a view over the text
- [#55110](https://github.com/BerriAI/litellm/pull/55110) feat(gateway): forward safeguards to the provider on the native messages route
- [#54856](https://github.com/BerriAI/litellm/pull/54856) feat(gateway): sign a JWT's user in natively, once the request is served
- [#54853](https://github.com/BerriAI/litellm/pull/54853) feat(gateway): serve a JWT caller that holds a team or a user natively
- [#54851](https://github.com/BerriAI/litellm/pull/54851) feat(gateway): answer a JWT's user with its team membership natively
- [#54844](https://github.com/BerriAI/litellm/pull/54844) feat(gateway): answer whether a JWT's team may call a model from the router
- [#54842](https://github.com/BerriAI/litellm/pull/54842) feat(gateway): read a JWT's body before authenticating it, so the auth core knows the model
- [#54870](https://github.com/BerriAI/litellm/pull/54870) feat(auth): decline a JWT decision that reads a model the host has not read
- [#54708](https://github.com/BerriAI/litellm/pull/54708) feat(gateway): read a JWT's team, membership and user through auth-store
- [#54600](https://github.com/BerriAI/litellm/pull/54600) feat(gateway): let a JWT's x-litellm-team-id reach the auth core
- [#54581](https://github.com/BerriAI/litellm/pull/54581) feat(gateway): wire read-only JWT-to-key mapping (Via::MappedJwt) over AuthStore
- [#54580](https://github.com/BerriAI/litellm/pull/54580) feat(gateway): add native JWT JWKS/OIDC IO, document cache, and Credential::Jwt admission
- [#54579](https://github.com/BerriAI/litellm/pull/54579) feat(gateway-auth): dispatch via auth_core::plan, map JwtDenial, and wire HostFacts
- [#54578](https://github.com/BerriAI/litellm/pull/54578) refactor(gateway-auth): add Credential::Jwt, Via, JwtActor, and JwtStamp to Caller
- [#54098](https://github.com/BerriAI/litellm/pull/54098) refactor(auth): end every JWT not mapped to a key as its identity
- [#54883](https://github.com/BerriAI/litellm/pull/54883) feat(gateway): populate virtual key team memberships before admit
- [#54882](https://github.com/BerriAI/litellm/pull/54882) feat(gateway): populate virtual key organizations before admit
- [#54527](https://github.com/BerriAI/litellm/pull/54527) feat(gateway): build the standard logging payload from the call record
- [#54521](https://github.com/BerriAI/litellm/pull/54521) feat(gateway-inference): record how a call failed the way python logs it
- [#54520](https://github.com/BerriAI/litellm/pull/54520) feat(gateway-inference): keep the served messages response for the logging payload
- [#54535](https://github.com/BerriAI/litellm/pull/54535) feat(gateway): deliver the standard logging payload natively and run s3_v2 on the gateway
- [#54519](https://github.com/BerriAI/litellm/pull/54519) feat(gateway-inference): keep a logged copy of the request's messages and params on the call record
- [#54518](https://github.com/BerriAI/litellm/pull/54518) feat(gateway-inference): record the request facts the logging payload reads
- [#54517](https://github.com/BerriAI/litellm/pull/54517) feat(gateway): carry the key's spend, budget and metadata onto the call record
- [#54516](https://github.com/BerriAI/litellm/pull/54516) feat(standard-logging): add the payload keys rust was missing and python goldens

#### 🐛 New Issues
- [#55035](https://github.com/BerriAI/litellm/issues/55035) [Bug]: Non-streaming /v1/messages drops the provider's response headers, and reorders anthropic-beta `llm translation` 💬2
- [#55103](https://github.com/BerriAI/litellm/issues/55103) [Bug]: Mistral 4 large cache token price `bug` `llm translation` 💬2
- [#55067](https://github.com/BerriAI/litellm/issues/55067) [Bug]: 1.108 LTS still injects "[System: Empty message content sanitised to satisfy protocol]" into tool-call-only turns (backport of #34822) `llm translation` 💬1
- [#55033](https://github.com/BerriAI/litellm/issues/55033) [Bug]: An error event right after message_start sends the request to the provider twice more `llm translation` 💬1
- [#55134](https://github.com/BerriAI/litellm/issues/55134) [Feature]: Make Home use the configured Usage time range
- [#55128](https://github.com/BerriAI/litellm/issues/55128) [Bug]: Reusing an async callable callback breaks subsequent SDK requests `llm translation`
- [#55105](https://github.com/BerriAI/litellm/issues/55105) [Bug]: Bedrock Mantle rejects tool schemas with maxLength > 10000 (new provider limit) `llm translation`
- [#55085](https://github.com/BerriAI/litellm/issues/55085) [Feature]: Automatic skill synchronization for Codex via LiteLLM Skills Gateway
- [#55082](https://github.com/BerriAI/litellm/issues/55082) [Feature]: Per-deployment messages for background health checks `llm translation`
- [#55036](https://github.com/BerriAI/litellm/issues/55036) [Bug]: A connection lost after the provider read the request is retried twice, then sent to the fallback `llm translation`
- [#55034](https://github.com/BerriAI/litellm/issues/55034) [Bug]: Streaming /v1/messages holds message_start until the first content event arrives `llm translation`

#### 🔒 Closed Issues
- [#23451](https://github.com/BerriAI/litellm/issues/23451) [Bug]: Can't login despite setting password
- [#27492](https://github.com/BerriAI/litellm/issues/27492) use_chat_completions_api: true drops content when provider returns reasoning_content
- [#26771](https://github.com/BerriAI/litellm/issues/26771) [Bug]: pg-vector vector store has no proper support
- [#38075](https://github.com/BerriAI/litellm/issues/38075) [Feature]: [Feature] Support httpx2 / plans to drop httpx<1.0 pin in Python SDK
- [#38006](https://github.com/BerriAI/litellm/issues/38006) [Bug]: bedrock rerank ignores return_documents — results never carry document.text
- [#35460](https://github.com/BerriAI/litellm/issues/35460) [Bug]: MCPServerManager re-probes list_prompts/list_resources on every request for servers that don't support them
- [#37782](https://github.com/BerriAI/litellm/issues/37782) [Bug]: UI slowness in v1.97.0
- [#38121](https://github.com/BerriAI/litellm/issues/38121) [Bug]: Initial Prisma connection failure ignores allow_requests_on_db_unavailable, returns 401, and never recovers
- [#53945](https://github.com/BerriAI/litellm/issues/53945) [Bug]: test_bedrock_invoke_stream_failure_raises_and_logs_what_python_does[json-body] fails on main since #53482
- [#38012](https://github.com/BerriAI/litellm/issues/38012) [Feature]: /v1/audio/translations returns 404 — is it deliberate?
- [#38064](https://github.com/BerriAI/litellm/issues/38064) [Bug]: cost-based-routing ignores cache_read price; on an exact input+output tie the cheaper provider is picked only if it's listed first (10x)
- [#38077](https://github.com/BerriAI/litellm/issues/38077) der zeigt mir irgendwas mit uvicorn running on und dann irgendwas mit %
- [#36942](https://github.com/BerriAI/litellm/issues/36942) [Bug]: SSO and JWT email matching can overwrite an existing subject binding

### Unsloth (`unslothai/unsloth`)

**Stars:** 80,532 · **Open issues:** 589 · **Last push:** <1h ago

On November 30, 2026, there were no new releases in Unsloth; however, multiple significant PRs were merged. Highlights include improvements to the optimizer state management with the introduction of an opt-in zero-copy step over the pinned host state, and advancements in FSDP2 that enhance the performance of layer-major gradient accumulation, resulting in marked reductions in execution time for various models. Additionally, bugs related to the Studio environment and context length handling were addressed, notably one that could lead to the loss of entire conversations during long message exchanges. A new issue was reported regarding the MiniMax-H3-Image GGUF model being incorrectly labeled, despite it functioning on Apple Silicon, underscoring the need for better catalog accuracy.

#### ✅ Merged PRs
- [#20292](https://github.com/unslothai/unsloth/pull/20292) Studio: lighten the model pickers' muted labels, chips and icons in dark glass
- [#20354](https://github.com/unslothai/unsloth/pull/20354) Studio: remove the Offline Unsloth docs setting
- [#20353](https://github.com/unslothai/unsloth/pull/20353) Concurrent env rewards test: read rl.py as utf-8
- [#20348](https://github.com/unslothai/unsloth/pull/20348) Optimizer state offload: opt-in zero-copy step over the pinned host state (UNSLOTH_OFFLOAD_OPTIMIZER_STATE_ZERO_COPY=1)
- [#20346](https://github.com/unslothai/unsloth/pull/20346) TP / EP MoE: sorted accumulate for the per-token expert combine, so runs repeat bit for bit (Inkling-2-Mini 2x T4: step time inside A/A)
- [#20340](https://github.com/unslothai/unsloth/pull/20340) FSDP2: all-gather float32 decoder Linear shards as float16 under float16 autocast (Kaggle 2x T4 sharded: -23% s/step on Qwen3-1.7B, -12% on 0.6B, bitwise unchanged)
- [#20345](https://github.com/unslothai/unsloth/pull/20345) Studio H3 video: read the text encoder into the page cache while the int8 races leave the disk idle (cold start -17.9% on L4)
- [#20342](https://github.com/unslothai/unsloth/pull/20342) AsyncGRPO: grade environment rewards concurrently in the rollout process
- [#20344](https://github.com/unslothai/unsloth/pull/20344) Checkpoint skip auto: size the keep-layers margin against the fraction-capped memory
- [#20343](https://github.com/unslothai/unsloth/pull/20343) Tests: layer-major FSDP2 trainer worker writes its report as UTF-8 (encoding guard red on main since #20329)
- [#20337](https://github.com/unslothai/unsloth/pull/20337) Tests: faked CUDA architectures drop the +rocm version tag too, so ROCm hosts see them
- [#20330](https://github.com/unslothai/unsloth/pull/20330) Tests: gc_skip_auto real-GPU cases keep the 1 GB floor margin on cards over 60 GB
- [#20339](https://github.com/unslothai/unsloth/pull/20339) FSDP2: resume a plain SGD optimizer from optimizer.pt
- [#20338](https://github.com/unslothai/unsloth/pull/20338) Optimizer: CPU AdamW step keeps no GPU gradient under gradient accumulation, and auto-fit keeps AdamW with it (UNSLOTH_CPU_OPTIMIZER_STEP=1)
- [#20335](https://github.com/unslothai/unsloth/pull/20335) Gradient checkpointing: keep the layers that fit on pipeline ranks holding several stages (interleaved 1F1B)
- [#20341](https://github.com/unslothai/unsloth/pull/20341) FSDP2 layer-major: import the FSDP state classes by written-out name (risky-loader lint red on main since #20329)
- [#20329](https://github.com/unslothai/unsloth/pull/20329) FSDP2 sharded: layer-major gradient accumulation windows (one gather per unit per pass)
- [#20332](https://github.com/unslothai/unsloth/pull/20332) GRPO: score old / ref logps on the loss's own micro-batches, in its row order (fresh-adapter KL 1.3e-5 to 6e-4 -> 0, incl. Gemma 3 packed)
- [#20336](https://github.com/unslothai/unsloth/pull/20336) Tests: FSDP2 dp x tp vocab-parallel test reads its call counters by name (fsdp2-2 red since #20319 + #20321)
- [#20328](https://github.com/unslothai/unsloth/pull/20328) Tensor parallel: shard MLPs that unsloth_tiled_mlp already tiled (no more .prod refusal)
- [#20333](https://github.com/unslothai/unsloth/pull/20333) Studio int8: an OOM in a fused int8 GEMM launch surfaces instead of falling back to the 4x larger eager epilogue
- [#20295](https://github.com/unslothai/unsloth/pull/20295) Gradient checkpointing: keep the layers that fit by default under tensor parallel, pipeline parallel and FSDP2
- [#20321](https://github.com/unslothai/unsloth/pull/20321) Tensor parallel: vocab-parallel lm_head under native FSDP2 dp x tp
- [#20331](https://github.com/unslothai/unsloth/pull/20331) Tests: read _utils.py as UTF-8 in the CPU optimizer step tests (encoding guard red on main since #20315)
- [#20322](https://github.com/unslothai/unsloth/pull/20322) GRPO: opt-in rollout tail cut for non-vLLM generate() rollouts
- [#20323](https://github.com/unslothai/unsloth/pull/20323) GRPO PrefixGrouper: run Qwen3.5 gated DeltaNet layers as a prefix tree
- [#20304](https://github.com/unslothai/unsloth/pull/20304) ServerDistillationTrainer: score the student from hidden states at its support ids
- [#20326](https://github.com/unslothai/unsloth/pull/20326) Studio: move the sd.cpp prebuilt pin to u9213d05 (FLUX.3 underscore-style LoRA names)
- [#20327](https://github.com/unslothai/unsloth/pull/20327) Tests: read rl.py as UTF-8 in the AsyncGRPO resume install test
- [#20318](https://github.com/unslothai/unsloth/pull/20318) GRPO: score old / ref logps under the default Dynamo stance (Gemma 3 fresh-adapter step-1 KL 6e-4 -> 0)
- [#20315](https://github.com/unslothai/unsloth/pull/20315) Optimizer: opt-in CPU AdamW during backward for bf16 full finetuning, stochastically rounded by unsloth_zoo's native step (UNSLOTH_CPU_OPTIMIZER_STEP=1)
- [#20319](https://github.com/unslothai/unsloth/pull/20319) Tensor parallel: vocab-parallel cross entropy skips ignored rows and fuses its SUM all-reduces
- [#20325](https://github.com/unslothai/unsloth/pull/20325) Studio frontend tests: filing a project matches the unpin block #19632 added (frontend red on main)
- [#20324](https://github.com/unslothai/unsloth/pull/20324) Studio tests: connection compaction sweep skips subscription logins by auth_kind (a-f red on main)
- [#20301](https://github.com/unslothai/unsloth/pull/20301) FSDP2 sharded layout: prefetch two units ahead / behind on the current-stream gathers
- [#20320](https://github.com/unslothai/unsloth/pull/20320) Studio github_copilot provider: pass the 3.10 floor, PEP 604 and route isolation gates (main red since #20054)
- [#20317](https://github.com/unslothai/unsloth/pull/20317) Studio int8: a prompt length change no longer re-races the CUTLASS GEMM or re-records CUDA graphs
- [#20312](https://github.com/unslothai/unsloth/pull/20312) Studio tests: kill-tree test pins each process by start time and names any survivor
- [#20316](https://github.com/unslothai/unsloth/pull/20316) Distributed debug on torch 2.15 / 2.16, AsyncGRPO resume without retraining groups
- [#20308](https://github.com/unslothai/unsloth/pull/20308) GRPO / RLOO: score model-based rewards in length-sorted micro-batches
- [#20302](https://github.com/unslothai/unsloth/pull/20302) AsyncGRPO: opt-in TOPR loss for stale rollouts (unsloth_topr=True)
- [#20311](https://github.com/unslothai/unsloth/pull/20311) Studio tests: early stopping's unsloth-backed cases run in the CI step that installs unsloth_zoo (a-f red on main)
- [#20310](https://github.com/unslothai/unsloth/pull/20310) AV-shape baseline: record the Antigravity CLI vendor installer hint from #20010 (main lint red)
- [#20303](https://github.com/unslothai/unsloth/pull/20303) bf16 stochastic rounding: step CPU-resident weights (FSDP2 CPU offload shards) with unsloth_zoo's native CPU step
- [#20054](https://github.com/unslothai/unsloth/pull/20054) Studio: add GitHub Copilot to Connections
- [#20039](https://github.com/unslothai/unsloth/pull/20039) Studio: Keep picture and sound in sync for whole video references
- [#20297](https://github.com/unslothai/unsloth/pull/20297) Decode graphs: setup OOM stops the call, not the key; parallel plans read the model card; FSDP2 mixed-dtype reduce after accumulation
- [#20296](https://github.com/unslothai/unsloth/pull/20296) ROCm gates: route the remaining bare torch.version.hip reads through is_rocm_torch; key the RMSNorm save-output check on optimizer steps
- [#20300](https://github.com/unslothai/unsloth/pull/20300) Expert parallel: warn on padding-only ranks, pick an even ep in Studio, refuse offload_layers
- [#20299](https://github.com/unslothai/unsloth/pull/20299) Expert parallel: leave an expert no replica routed to unstepped
- [#20040](https://github.com/unslothai/unsloth/pull/20040) Studio: Use the rows that actually train to suggest max steps
- [#20184](https://github.com/unslothai/unsloth/pull/20184) Allow an optional API key for llama.cpp connections
- [#20306](https://github.com/unslothai/unsloth/pull/20306) Studio video: pair Wan2.2-A14B guidance branches per streamed block (1.78x, bit-identical)
- [#20061](https://github.com/unslothai/unsloth/pull/20061) Studio: Let local MLX models use their saved precision
- [#20298](https://github.com/unslothai/unsloth/pull/20298) Gradient checkpointing keep-layers: leave 5% of the card free and re-plan from the measured training peak
- [#19632](https://github.com/unslothai/unsloth/pull/19632) Sync custom sidebar sections across browsers
- [#20056](https://github.com/unslothai/unsloth/pull/20056) Studio: Keep a saved LoRA comparison tied to its adapter on refresh
- [#19994](https://github.com/unslothai/unsloth/pull/19994) Studio: skip torch and transformers startup in audio.cpp inference workers
- [#20128](https://github.com/unslothai/unsloth/pull/20128) Studio images: GGUF weights use the pinned upload ring
- [#20123](https://github.com/unslothai/unsloth/pull/20123) Studio skills: reuse @mention scans and SKILL.md parses across turns
- [#20124](https://github.com/unslothai/unsloth/pull/20124) Studio audio: transcode a replayed recording once, not on every follow-up
- [#20010](https://github.com/unslothai/unsloth/pull/20010) Add Google Antigravity CLI support to unsloth start
- [#19982](https://github.com/unslothai/unsloth/pull/19982) Studio: scan attachment notes per line instead of from every '['
- [#20122](https://github.com/unslothai/unsloth/pull/20122) Studio chat archive: match evicted turns to their seats in linear time
- [#19993](https://github.com/unslothai/unsloth/pull/19993) Studio: scope composer clip variables to the thread viewport
- [#19986](https://github.com/unslothai/unsloth/pull/19986) Studio: reuse a recent llama.cpp backend resolve when opening the picker
- [#20059](https://github.com/unslothai/unsloth/pull/20059) Studio: Clear the selected model when its connection is deleted
- [#20052](https://github.com/unslothai/unsloth/pull/20052) Studio: Route S3 speech manifests through the audio-input trainer
- [#19985](https://github.com/unslothai/unsloth/pull/19985) unsloth eval: skip lm-eval's built-in task index for dataset-only runs
- [#20053](https://github.com/unslothai/unsloth/pull/20053) Studio: Keep early-stopping progress when PyTorch training resumes
- [#20057](https://github.com/unslothai/unsloth/pull/20057) Studio: Enable image replies from native Vertex Gemini connections
- [#20041](https://github.com/unslothai/unsloth/pull/20041) Studio: Keep a Video tab on its queued clip after refresh
- [#20027](https://github.com/unslothai/unsloth/pull/20027) Studio: Keep structured MCP results alongside status text
- [#20121](https://github.com/unslothai/unsloth/pull/20121) Studio datasets: count a local file's rows once per file version
- [#20032](https://github.com/unslothai/unsloth/pull/20032) Studio: Keep Claude’s workspace when a reply finishes in the background
- [#20011](https://github.com/unslothai/unsloth/pull/20011) MLX SFT: end plain prompt / completion rows with EOS
- [#19977](https://github.com/unslothai/unsloth/pull/19977) Studio: skip exact scalars in the host path redaction walk
- [#20287](https://github.com/unslothai/unsloth/pull/20287) DPO: warn once when label_smoothing is ignored by loss_type="sigmoid" on TRL >= 0.29
- [#20288](https://github.com/unslothai/unsloth/pull/20288) GRPO: log TRL's entropy metric when unsloth_zoo's loss already scored it
- [#20115](https://github.com/unslothai/unsloth/pull/20115) MLX: let group_by_length keep the implicit dataset order
- [#20051](https://github.com/unslothai/unsloth/pull/20051) Resume the last agent in its original workspace
- [#19984](https://github.com/unslothai/unsloth/pull/19984) Studio: stop re-reading a whole chat backup on every chunk during restore
- [#20055](https://github.com/unslothai/unsloth/pull/20055) Studio: Keep the Chat Images generator after using an edit-only model
- [#20044](https://github.com/unslothai/unsloth/pull/20044) Studio: Offer text-capable models in Scheduled Tasks
- [#20058](https://github.com/unslothai/unsloth/pull/20058) Studio: Search queued project folders after reaching the folder limit
- [#20028](https://github.com/unslothai/unsloth/pull/20028) Studio: Keep unanswered messages in scheduled chat runs
- [#20043](https://github.com/unslothai/unsloth/pull/20043) Studio: Show GGUF updates when the replacement is larger
- [#20294](https://github.com/unslothai/unsloth/pull/20294) Studio: Share one diffusers manifest component predicate and ignore config lists
- [#20030](https://github.com/unslothai/unsloth/pull/20030) Studio: Fall back when connection chat compaction hits its call limit
- [#20042](https://github.com/unslothai/unsloth/pull/20042) Studio: Use Translate’s source language for imported audio and video
- [#20031](https://github.com/unslothai/unsloth/pull/20031) Studio: Show an error when Gemini chat exceeds its image limit
- [#20273](https://github.com/unslothai/unsloth/pull/20273) Tests: merged QAT-LoRA expert stack export compares on the CPU (red on every GPU host since #20238)
- [#20267](https://github.com/unslothai/unsloth/pull/20267) QAT + LoRA merged: int4 export numerics work on torchao 0.17 (no Int4WeightFakeQuantizer.enabled there)
- [#20280](https://github.com/unslothai/unsloth/pull/20280) Block compile: no backward-only or RoPE-width recompile mid-run (packed replay trial, RoPE table marks)
- [#20285](https://github.com/unslothai/unsloth/pull/20285) Studio H3-Image: engage the strided attention and fused q/k norm + RoPE on Blackwell where native SDPA already runs cuDNN
- [#20281](https://github.com/unslothai/unsloth/pull/20281) Block compile: keep eager bf16 casts so no-grad reference logps match the policy (fresh-adapter DPO loss = log 2, GRPO KL = 0)
- [#20283](https://github.com/unslothai/unsloth/pull/20283) Studio image batching: verdicts keyed on the serving card, precision, memory mode, encoder, INT8 policy and LoRAs; seeded and race OOMs never halve
- [#20282](https://github.com/unslothai/unsloth/pull/20282) Studio video: Auto batches only measured placements and shapes (resident MPS LTX, Wan families, sizes, canvas); two portable tests
- [#20279](https://github.com/unslothai/unsloth/pull/20279) Studio memory: GGUF dense cache keys on storage and the device's own memory, VAE park pageable fallback, tile graph pools out of the idle credit
- [#20278](https://github.com/unslothai/unsloth/pull/20278) Studio INT8: scope whole-step vetoes to their workload, route HIP OOMs in the RDNA GEMM, no fp16 accumulation in the ROCm H3 VAE
- [#20275](https://github.com/unslothai/unsloth/pull/20275) Studio: move the sd.cpp prebuilt pin to ub6ed0ee (per GPU family CUDA bundles)
- [#20251](https://github.com/unslothai/unsloth/pull/20251) Merged QAT-LoRA: fuse the int4 fake quant and residual into one Triton pass
- [#20271](https://github.com/unslothai/unsloth/pull/20271) Studio LoRA: addmm path traces without an env read and keeps dtypes under autocast; Qwen-2.1 alpha 0 and FLUX.3 model.diffusion_model keys
- [#20270](https://github.com/unslothai/unsloth/pull/20270) Studio LTX-2.5: fused RoPE launches on the operand device, fused guidance falls back on input OOM, STG prefix honours Speed Off
- [#20272](https://github.com/unslothai/unsloth/pull/20272) Tests: fake HfApi as a class in the diffusion download-plan helpers
- [#20269](https://github.com/unslothai/unsloth/pull/20269) Studio H3: patch-embed matmul on the modular H3 load and offload-hooked encoders; discrete Vulkan spill on the pageable pin
- [#20265](https://github.com/unslothai/unsloth/pull/20265) PEFT disable_adapter: replay PEFT's own round trip for LoRA models (21.6 -> 4 ms per call, A100 DPO step -10% to -15% with #20260)
- [#20260](https://github.com/unslothai/unsloth/pull/20260) DPO / KTO with a fresh adapter: skip TRL's frozen ref adapter copy (bit-identical, A100 DPO step -9% to -12%)
- [#20268](https://github.com/unslothai/unsloth/pull/20268) Tests: H3-Image download plan stages the encoder from the unsloth mirror (red on main since #20257)
- [#20266](https://github.com/unslothai/unsloth/pull/20266) Studio: four fixes from a recheck of recent diffusion PRs (race OOM verdicts, resident graph after a failed hook install, LTX-2.5 verdict key, int8 step check back-off)
- [#20264](https://github.com/unslothai/unsloth/pull/20264) Version compat CI: resolve the vLLM matrix once per run (one worker on the PyPI fallback aborted the job)
- [#20259](https://github.com/unslothai/unsloth/pull/20259) Studio H3 on Windows AMD: use the Unsloth Vulkan sd.cpp build, not the upstream ROCm one
- [#20263](https://github.com/unslothai/unsloth/pull/20263) Tests: QAT GA norm tolerance at the bf16 level, video per-tap ordering by call site (both red on main)
- [#20262](https://github.com/unslothai/unsloth/pull/20262) Studio Windows ROCm: AMD_SERIALIZE_COPY=3 at startup so one seed renders one image
- [#20246](https://github.com/unslothai/unsloth/pull/20246) Tests: optimizer state offload ring and range checks follow the serial ROCm path (6 IDs red on ROCm GPUs)
- [#20238](https://github.com/unslothai/unsloth/pull/20238) Merged QAT-LoRA on MoE expert stacks: train and export Q(W + delta)
- [#20257](https://github.com/unslothai/unsloth/pull/20257) Studio H3-Image: real load progress, and the text encoder from the unsloth mirror
- [#20255](https://github.com/unslothai/unsloth/pull/20255) Gradient checkpointing: keep the layers that fit by default under DDP (and under non-reentrant checkpointing)
- [#20245](https://github.com/unslothai/unsloth/pull/20245) QAT fp8: straight-through fake quantizer works on torchao 0.17 (no Float8FakeQuantizer.enabled there)
- [#20247](https://github.com/unslothai/unsloth/pull/20247) QAT export: warn when a base-only QAT-LoRA model is exported merged
- [#20242](https://github.com/unslothai/unsloth/pull/20242) Online DPO / GKD on TRL >= 0.29: roll out through Unsloth's generate with the KV cache (L4 7.7x, A100 6.0x per step)
- [#20258](https://github.com/unslothai/unsloth/pull/20258) Tests: QAT distillation gradient accumulation compares the gradient norm, not each element (flaky on CI since #20151)
- [#20256](https://github.com/unslothai/unsloth/pull/20256) Studio INT8 attention: NaN-safe fp32 to bf16 rounding in the CUDA kernel
- [#20254](https://github.com/unslothai/unsloth/pull/20254) Studio ROCm: run the Qwen-VL patch embed Conv3d as a matmul (cold MIOpen search fails at 16384+ patches)
- [#20253](https://github.com/unslothai/unsloth/pull/20253) Studio H3 GGUF: price Vulkan GTT for pageable offload on the u6bc0f39 sd.cpp pin
- [#20243](https://github.com/unslothai/unsloth/pull/20243) Skinny decode linear: on by default on A100 too (GRPO without vLLM -8% to -11% per step)
- [#20252](https://github.com/unslothai/unsloth/pull/20252) Studio video: Wan Auto batching reads ROCm through is_rocm_torch and lists its capability table (red on main since #20249)
- [#20249](https://github.com/unslothai/unsloth/pull/20249) Studio video: batch queued Wan 2.2 TI2V-5B first-frame clips, Auto only on measured cards
- [#20151](https://github.com/unslothai/unsloth/pull/20151) QAT distillation: train QAT LoRA against its own 16-bit base as the teacher
- [#20248](https://github.com/unslothai/unsloth/pull/20248) Studio: multiprocessing workers exit with their creator on every OS (macOS LTX-2.5 text-encoder worker outlived its parent)
- [#20207](https://github.com/unslothai/unsloth/pull/20207) bitsandbytes stand-in: decode 2 to 16 rows without dequantizing the whole weight
- [#20095](https://github.com/unslothai/unsloth/pull/20095) load_in_8bit: 'int8' selects the rotated int8 LoRA base; True picks it on RTX 50 / RTX PRO 6000
- [#20244](https://github.com/unslothai/unsloth/pull/20244) Studio sd.cpp: pin the prebuilt master-982-0518b34-u6bc0f39 (Vulkan AMD tiles, Vulkan offload in pageable RAM, Windows-on-Arm i8mm, Metal small K)
- [#20232](https://github.com/unslothai/unsloth/pull/20232) QAT: export LoRA on MoE expert stacks as trained (merge onto the rounded stacks)

#### 🐛 New Issues
- [#20284](https://github.com/unslothai/unsloth/issues/20284) [Feature] Add the Time Zone offset to date stamps (mainly in Unsloth Studio chat sessions) `feature request` 💬1
- [#20307](https://github.com/unslothai/unsloth/issues/20307) [Bug] MiniMax-H3-Image GGUF is labelled image-diffusion-unsupported and absent from the Images catalog, but loads and generates on Apple Silicon `feature request` `bug` 💬1
- [#20349](https://github.com/unslothai/unsloth/issues/20349) [Bug] Studio RAG indexes PowerPoint chart dates as serial numbers
- [#20305](https://github.com/unslothai/unsloth/issues/20305) [Bug] Context Length Compaction bug on very long message turn can lose the whole conversation. `feature request` `bug`
- [#20277](https://github.com/unslothai/unsloth/issues/20277) [Bug] error loading model: tensor 'blk.0.attn_qkv.weight' of type nvfp4 requires a weight scale, but 'blk.0.attn_qkv.scale' is missing; re-convert the model `feature request` `bug`

#### 🔒 Closed Issues
- [#19131](https://github.com/unslothai/unsloth/issues/19131) [Feature] Voice Isolation
- [#20045](https://github.com/unslothai/unsloth/issues/20045) [Bug] Studio’s MLX model picker loads a local unquantized FP16 checkpoint with 4-bit runtime quantization
- [#19590](https://github.com/unslothai/unsloth/issues/19590) [Bug] Offscreen start

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,218 · **Open issues:** 439 · **Last push:** 1h ago

On November 30, 2026, there were no new releases for AIBrix. Significant progress was made with several important code changes, including the addition of compensating DELETE functionality for handling async video job registration failures and the introduction of configurable defaults for async job TTL, which issues warnings when Redis is not available. Bug fixes included an adjustment to estimate response token calculations for input images without including media payloads and adjustments to ensure that async video follow-up requests are exempt from model RPS limits. However, new issues were identified, notably a bug (#3672) involving compensating refunds that could lead to negative counters and leaked quotas, which may affect system stability.

#### ✅ Merged PRs
- [#3669](https://github.com/vllm-project/aibrix/pull/3669) [Feat] Add compensating DELETE and metric on async video job registration failure
- [#3650](https://github.com/vllm-project/aibrix/pull/3650) [Bug] Estimate Responses input_image tokens without counting media payloads (#3641)
- [#3670](https://github.com/vllm-project/aibrix/pull/3670) [Feat] Make async job default TTL configurable and warn without Redis (T8 of #3652)
- [#3664](https://github.com/vllm-project/aibrix/pull/3664) [Bug] Exempt async video follow-up requests from model RPS limit
- [#3671](https://github.com/vllm-project/aibrix/pull/3671) [Misc] Add PR 4b move commit to .git-blame-ignore-revs (#3557)
- [#3655](https://github.com/vllm-project/aibrix/pull/3655) [Bug] Build the gateway-plugins package, not main.go alone, in the Makefile
- [#3654](https://github.com/vllm-project/aibrix/pull/3654) [Feat] Replace O(N) LRUStore eviction scan with O(expired) tail walk (#3651)

#### 🐛 New Issues
- [#3672](https://github.com/vllm-project/aibrix/issues/3672) [Bug]: Compensating refunds on expired rate-limit windows resurrect negative counters and leak quota `kind/bug` `area/gateway` `priority/important-soon` `triage/accepted` 💬2
- [#3675](https://github.com/vllm-project/aibrix/issues/3675) [Bug]: RoleSet scale-in picks a non-deterministic victim (sortPodsByTemplateHash is not a strict weak ordering) `kind/bug` `triage/accepted` `area/orchestration` 💬1
- [#3667](https://github.com/vllm-project/aibrix/issues/3667) [Bug] Batch finalize leaves the done markers of unfinished requests in the metastore, and on Redis their index entries never expire `kind/bug` `area/batch` `bug` `triage` 💬1
- [#3680](https://github.com/vllm-project/aibrix/issues/3680) [Bug] Media-aware token estimation validates and scans large chat bodies unnecessarily
- [#3679](https://github.com/vllm-project/aibrix/issues/3679) [Bug] Histogram metrics test fails on repeat runs because the collector is cached across registries

#### 🔒 Closed Issues
- [#3641](https://github.com/vllm-project/aibrix/issues/3641) [Bug] token_load media-aware estimate ignores Responses API input_image payloads
- [#3598](https://github.com/vllm-project/aibrix/issues/3598) [Feature] gateway: pick the dormant ModelClaim binding by readiness and pod load instead of first-sorted pod

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,585 · **Open issues:** 694 · **Last push:** 1h ago

On November 30, 2026, there were no new releases for Semantic Router; however, several notable pull requests were merged. Key fixes included the refresh of the signal-routing model-resolution snapshot and improvements to preserving user input across tool-call turns. Additionally, a feature was introduced to enable packed linear on ARM64 within the model runtime. Among new issues, #7620 emerged as a significant concern, highlighting a failure in Router Contracts after the integration of user feedback end-to-end coverage. Overall, the day saw routine maintenance with a focus on ongoing bug fixes and enhancements in response to user feedback.

#### ✅ Merged PRs
- [#7619](https://github.com/vllm-project/semantic-router/pull/7619) [Bug] Refresh the signal-routing model-resolution snapshot
- [#7309](https://github.com/vllm-project/semantic-router/pull/7309) [Bug] model-runtime stop models loaded during shutdown
- [#6789](https://github.com/vllm-project/semantic-router/pull/6789) [Bug] Preserve initiating user input across tool-call turns (#6499)
- [#6460](https://github.com/vllm-project/semantic-router/pull/6460) [Bug] Project reasoning budget to vLLM native field
- [#5437](https://github.com/vllm-project/semantic-router/pull/5437) [Feature] Model runtime: enable packed linear on ARM64
- [#7406](https://github.com/vllm-project/semantic-router/pull/7406) [Bug] Serve the model listing under an API path prefix
- [#7509](https://github.com/vllm-project/semantic-router/pull/7509) [Bug] Preserve inference Service port identity across standalone-mode migration

#### 🐛 New Issues
- [#7620](https://github.com/vllm-project/semantic-router/issues/7620) [Bug] Router Contracts fails on main after adding user feedback E2E coverage `accepted` `wg/evaluation-quality` 💬3
- [#7599](https://github.com/vllm-project/semantic-router/issues/7599) [Bug] Routing preview reports no selected model when no decision matches, while the live router uses providers.defaults.model `bug` `accepted` `wg/developer-experience-ecosystem` 💬3
- [#7575](https://github.com/vllm-project/semantic-router/issues/7575) [Bug] Security scanners skip every directory whose name contains "model", "target" or "onnx", leaving 1,026 tracked source files unscanned `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬3
- [#7591](https://github.com/vllm-project/semantic-router/issues/7591) [Docs] AGENTS.md still lists the removed top-level routing block as canonical config `accepted` `wg/developer-experience-ecosystem` `documentation` 💬3
- [#7614](https://github.com/vllm-project/semantic-router/issues/7614) [Bug] Reference config/config.yaml passes -validate-config but fails at startup on invalid keyword rule method `bug` `accepted` `wg/developer-experience-ecosystem` 💬2
- [#7608](https://github.com/vllm-project/semantic-router/issues/7608) [Bug] Dashboard frontend imports break on case-insensitive filesystems — component specifiers shadowed by lowercase helpers `bug` `accepted` `wg/developer-experience-ecosystem` 💬2
- [#7595](https://github.com/vllm-project/semantic-router/issues/7595) [Bug] Helm renders duplicate Service ports when the management port overlaps a gateway port `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬2
- [#7571](https://github.com/vllm-project/semantic-router/issues/7571) [Bug] DSL decompiler writes small floats as 1e-05, which the DSL parser rejects `bug` `accepted` `wg/mom-routing` 💬2
- [#7590](https://github.com/vllm-project/semantic-router/issues/7590) [Bug] Vector-store ingestion can report completion before file counts update `bug` `accepted` `wg/data-plane-networking` 💬2
- [#7593](https://github.com/vllm-project/semantic-router/issues/7593) [Bug] Helm-deployed Dashboard Playground sends HTTP to the TLS listener when it is listed first `bug` `accepted` `wg/developer-experience-ecosystem` 💬1
- [#7627](https://github.com/vllm-project/semantic-router/issues/7627) [Feature] Review and freeze workload comparison plans `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#7631](https://github.com/vllm-project/semantic-router/issues/7631) [Feature] Document and verify the local Ollama workload evaluation quickstart `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#7630](https://github.com/vllm-project/semantic-router/issues/7630) [Feature] Compare routing config revisions and review quality regressions `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#7628](https://github.com/vllm-project/semantic-router/issues/7628) [Feature] Run durable paired workload replay through sr-bench `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#7626](https://github.com/vllm-project/semantic-router/issues/7626) [Feature] Build versioned evaluation datasets from traces and JSONL `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#7629](https://github.com/vllm-project/semantic-router/issues/7629) [Feature] Show side-by-side workload results in the Evaluation Dashboard `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#7625](https://github.com/vllm-project/semantic-router/issues/7625) [Feature] Preview and validate JSONL workload imports `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#7624](https://github.com/vllm-project/semantic-router/issues/7624) [Feature] Add project setup and the trace inbox to the Evaluation Dashboard `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#7623](https://github.com/vllm-project/semantic-router/issues/7623) [Feature] Capture application traces with a Python SDK `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#7622](https://github.com/vllm-project/semantic-router/issues/7622) [Feature] Manage local workload evaluation projects with Postgres `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#7600](https://github.com/vllm-project/semantic-router/issues/7600) [Bug] Helm Router HPA includes Dashboard Pods in CPU autoscaling `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬1
- [#7596](https://github.com/vllm-project/semantic-router/issues/7596) [Bug] Helm-deployed Dashboard cannot reach the Router’s default management listener `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬1
- [#7573](https://github.com/vllm-project/semantic-router/issues/7573) [Bug] Provider reliability accepts negative or zero base_ejection_time and health-check durations `bug` `accepted` `wg/data-plane-networking` 💬1
- [#7609](https://github.com/vllm-project/semantic-router/issues/7609) [Docs] Dashboard local development recipe omits allowed origins, admin bootstrap and Envoy target, causing 403s and login failures `needs-acceptance` `wg/developer-experience-ecosystem`
- [#7616](https://github.com/vllm-project/semantic-router/issues/7616) [Bug] Count recipe conformance signal coverage within each recipe `needs-acceptance` `wg/evaluation-quality`

#### 🔒 Closed Issues
- [#6499](https://github.com/vllm-project/semantic-router/issues/6499) [Bug] Jailbreak classifier drops the initiating user message before tool results
- [#7376](https://github.com/vllm-project/semantic-router/issues/7376) [Bug] sr-bench dataset preparation fails: the worker has `HOME=/`, so Hugging Face's cache at `/.cache` is not writable
- [#7373](https://github.com/vllm-project/semantic-router/issues/7373) [Bug] The "router is live" page gives a base URL without the listener port
- [#7288](https://github.com/vllm-project/semantic-router/issues/7288) [Bug] Runtime.stop() can skip stopping a model during concurrent loading
- [#7620](https://github.com/vllm-project/semantic-router/issues/7620) [Bug] Router Contracts fails on main after adding user feedback E2E coverage
- [#6448](https://github.com/vllm-project/semantic-router/issues/6448) [Bug] Project reasoning budget to vLLM native thinking field
- [#7383](https://github.com/vllm-project/semantic-router/issues/7383) [Bug] After Start evaluation, the drawer turns into a "Re-run evaluation" form
- [#7381](https://github.com/vllm-project/semantic-router/issues/7381) [Bug] The size cards say "0 questions per target" while the plan has 14
- [#7379](https://github.com/vllm-project/semantic-router/issues/7379) [Bug] Nothing tells the operator how to get the `config_hash` a router (MoM) target needs
- [#7380](https://github.com/vllm-project/semantic-router/issues/7380) [Bug] A target without prices blocks the plan with an internal error (`require_priced` … `capability_only`)
- [#7514](https://github.com/vllm-project/semantic-router/issues/7514) [Bug] make helm-prod uses unpinned Router and Dashboard images by default
- [#7401](https://github.com/vllm-project/semantic-router/issues/7401) [Bug] A prefixed API mount answers 404 for GET <prefix>/v1/models
- [#7483](https://github.com/vllm-project/semantic-router/issues/7483) [Bug] Standalone migration breaks existing Ingress routes using the envoy-http Service port name
- [#7479](https://github.com/vllm-project/semantic-router/issues/7479) [Bug] Operator drops ready inference endpoints during the rollout from Envoy sidecar to standalone
- [#7478](https://github.com/vllm-project/semantic-router/issues/7478) [Bug] Operator reallocates the inference NodePort when migrating from the Envoy sidecar to standalone
- [#7593](https://github.com/vllm-project/semantic-router/issues/7593) [Bug] Helm-deployed Dashboard Playground sends HTTP to the TLS listener when it is listed first

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*