# 📡 AI Ecosystem Digest — 2026-12-06

> Generated 2026-12-06 03:43 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 158,251 | 24 | 5 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 137,430 | 2 | 0 | 20 | 9 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,674 | 0 | 0 | 0 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,512 | 2 | 2 | 0 | 0 |
| [OpenCode](https://github.com/anomalyco/opencode) | 231,263 | 31 | 14 | 9 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,138 | 25 | 11 | 3 | 0 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 395,708 | 261 | 169 | 246 | 1 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 268,577 | 22 | 9 | 10 | 0 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,276 | 17 | 0 | 32 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,447 | 11 | 9 | 42 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 137,687 | 24 | 25 | 20 | 9 |
| [Ollama](https://github.com/ollama/ollama) | 189,281 | 9 | 0 | 0 | 1 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,562 | 18 | 22 | 83 | 2 |
| [Unsloth](https://github.com/unslothai/unsloth) | 81,271 | 15 | 1 | 190 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,230 | 0 | 0 | 2 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,636 | 18 | 21 | 7 | 0 |

---

## ✨ Highlights

- **GitHub Copilot CLI** released [new version](https://github.com/github/copilot-cli) with added features and improvements.
- **OpenAI Codex** merged important PRs including changes to defer loading and environmental details, enhancing tool snapshots.
- **OpenClaw** faced significant issues with local automation and failed calls, highlighted in new bug reports, especially issue [#213239](https://github.com/openclaw/openclaw/issues/213239) which has garnered 9 comments.
- **vLLM** introduced critical bug reports regarding NVFP4 performance and tokenization issues that are being closely monitored, with one report ([#72100](https://github.com/vllm-project/vllm/issues/72100)) accruing 5 comments.
- **Claude Code** encountered major functionality problems, leading to multiple new issues, with the most commented being [#114233](https://github.com/anthropics/claude-code/issues/114233) at 74 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 158,251 · **Open issues:** 15,124 · **Last push:** <1h ago

On December 6, 2026, there were no new releases or merged pull requests for Claude Code. However, several significant issues were reported, primarily related to the blocking of Amazon-related websites in Chrome with the message "not allowed due to safety restrictions," which began on December 5. Users are specifically facing access issues with domains like amazon.com, sellercentral.amazon.com.br, and the AWS console, indicating a major disruption for those relying on these services. Additionally, a bug was noted where the desktop app's Remote Control fails to stay active during SSH sessions despite settings. Another noteworthy issue reported is that the `claudeMdExcludes` function does not adequately exclude ancestor `.claude/` instruction files, potentially affecting user experience.

#### 🐛 New Issues
- [#114233](https://github.com/anthropics/claude-code/issues/114233) [BUG] Claude in Chrome blocks all of amazon.com (Amazon Ads, KDP reports, product pages) with "not allowed due to safety restrictions" since 2026-12-05 — worked through 2026-12-04 `bug` `platform:macos` `regression` `area:chrome` 💬74
- [#114273](https://github.com/anthropics/claude-code/issues/114273) [BUG] [Claude in Chrome] amazon.com blocked with "not allowed due to safety restrictions" since 2026-12-05 — worked 2026-12-04 `bug` `has repro` `platform:macos` `regression` 💬9
- [#114246](https://github.com/anthropics/claude-code/issues/114246) [Claude in Chrome] All of amazon.com (incl. AWS Console) blocked with "This site is not allowed due to safety restrictions" — approved sites / Always allow don't override `bug` `platform:windows` `regression` `area:chrome` 💬6
- [#114271](https://github.com/anthropics/claude-code/issues/114271) Claude in Chrome blocks sellercentral.amazon.com.br ('not allowed due to safety restrictions'); worked earlier the same day `bug` `platform:windows` `area:chrome` 💬1
- [#114312](https://github.com/anthropics/claude-code/issues/114312) [BUG] Claude in Chrome now blocks kdp.amazon.com ("not allowed due to safety restrictions"), worked until late November `bug` `has repro` `platform:macos` `platform:vscode` 💬1
- [#114326](https://github.com/anthropics/claude-code/issues/114326) Desktop app: Remote Control turns off after /clear in SSH sessions, despite "Connect new sessions to Remote Control" = On `bug` `has repro` `platform:windows` `regression` 💬1
- [#114302](https://github.com/anthropics/claude-code/issues/114302) claudeMdExcludes does not exclude ancestor .claude/ instruction files `bug` `platform:macos` `area:core` 💬1
- [#114327](https://github.com/anthropics/claude-code/issues/114327) [FEATURE] Desktop: open claude.ai links clicked inside an artifact in the app, not the browser `enhancement` `platform:macos` `area:desktop`
- [#114325](https://github.com/anthropics/claude-code/issues/114325) "In Projects, sheets and documents attached as cards open in a large pane on th… `invalid`
- [#114324](https://github.com/anthropics/claude-code/issues/114324) [BUG] Claude in Chrome blocks the AWS console ("not allowed due to safety restrictions"); it worked Dec 1–2 `bug` `platform:macos` `area:cowork` `regression`
- [#114323](https://github.com/anthropics/claude-code/issues/114323) Feedback on the new Claude Projects (upgraded from a classic project on 30 Nov … `invalid`
- [#114322](https://github.com/anthropics/claude-code/issues/114322) Subagent transcripts no longer record `toolUseResult` on tool results since 2.1.328 (main-thread transcripts still do) `bug` `platform:macos` `area:agents` `regression`
- [#114321](https://github.com/anthropics/claude-code/issues/114321) [Bug] Nitrosamine module triggers safety flag and model downgrade `bug` `platform:linux` `area:model`
- [#114320](https://github.com/anthropics/claude-code/issues/114320) [BUG] Session model silently force-downgraded on security-recovery content, overriding persisted /model `bug` `area:model`
- [#114319](https://github.com/anthropics/claude-code/issues/114319) [BUG] macOS: VS Code extension sessions never start the sleep inhibitor, so the Mac idle-sleeps mid-turn once the display is off `bug` `platform:macos` `area:ide` `platform:vscode`
- [#114318](https://github.com/anthropics/claude-code/issues/114318) Claude in Chrome: quicksight.aws.amazon.com (Amazon Quick) now blocked as domain_blocked; worked on 2.1.333 `bug` `platform:macos` `regression` `area:chrome`
- [#114317](https://github.com/anthropics/claude-code/issues/114317) Please add voice mode inside cloud project on the mobile app and on the browser… `invalid`
- [#114316](https://github.com/anthropics/claude-code/issues/114316) [BUG] Branch context error `bug` `area:cost` `area:core` `platform:wsl`
- [#114315](https://github.com/anthropics/claude-code/issues/114315) Bitte um Erstattung meines Nutzungslimits – Fehlverhalten von Claude Code in ei…a313aa41-22ca-4930-803a-0c3c9946b967 `bug` `platform:macos` `area:cost` `area:model`
- [#114314](https://github.com/anthropics/claude-code/issues/114314) [BUG] Parallel WebFetch calls in one turn return each other's results (content/error swapped; repro on 2.1.337) `bug` `has repro` `platform:windows` `area:tools`
- [#114313](https://github.com/anthropics/claude-code/issues/114313) [BUG] Claude in Chrome 1.0.110: a tab holding a blocked page cannot be navigated away OR closed — both escape hatches are refused, stranding the tab `bug` `has repro` `platform:windows` `area:chrome`
- [#114311](https://github.com/anthropics/claude-code/issues/114311) Claude Code added restrictions the user never asked for and kept waiting for a second approval after a clear instruction `bug` `area:model` `area:permissions` `area:desktop`
- [#114310](https://github.com/anthropics/claude-code/issues/114310) I wish that projects didn't have their own isolated memory. The idea of a proje… `invalid`
- [#114309](https://github.com/anthropics/claude-code/issues/114309) Using this new project's functionality, I'm having to intervene a lot more to g… `bug` `area:model`

#### 🔒 Closed Issues
- [#98403](https://github.com/anthropics/claude-code/issues/98403) [Bug][cyber] Recovering local administrative access after forgetting a device password (req_011CfVwuFbJcL6YYkBN6qWmH)
- [#98401](https://github.com/anthropics/claude-code/issues/98401) [Bug][cyber] Defensive mobile device hardening and debug interface lockdown (req_011CfVK7XQM1esMZRuKdVTrp)
- [#98402](https://github.com/anthropics/claude-code/issues/98402) [Bug][cyber] Local vault recovery and media library synchronization via device bridge (req_011CfVM2sA5TmQzHijXFwgwN)
- [#99359](https://github.com/anthropics/claude-code/issues/99359) [Bug] Out of memory error with large conversations (62MB+)
- [#98539](https://github.com/anthropics/claude-code/issues/98539) [BUG] `/model` in one session silently changes the model of every future session: an unnoticed downgrade led to data loss and put a root-privileged system agent on a model the user never chose

### OpenAI Codex (`openai/codex`)

**Stars:** 137,430 · **Open issues:** 29,551 · **Last push:** <1h ago

On December 6, 2026, several alpha releases of Rust were made available, with the latest being rust-v0.176.0-alpha.23, alongside previous versions down to 0.176.0-alpha.15. Significant merged pull requests included efforts to enhance user experience by including `message_user` in deferred tool snapshots, clarifying disconnect messages in Codex, and allowing users to adjust subagent concurrency for their current sessions. Notably, a new issue was raised regarding the inability of Codex 0.174.0 to retain visible conversation history, prompting requests for an append-only mode to prevent terminal output rewriting. Overall, the day's updates primarily focused on features aimed at improving user interaction and stability within the Codex environment.

#### 🚀 New Releases
- [rust-v0.176.0-alpha.23](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.23) 0.176.0-alpha.23
- [rust-v0.176.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.22) 0.176.0-alpha.22
- [rust-v0.176.0-alpha.21](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.21) 0.176.0-alpha.21
- [rust-v0.176.0-alpha.20](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.20) 0.176.0-alpha.20
- [rust-v0.176.0-alpha.19](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.19) 0.176.0-alpha.19
- [rust-v0.176.0-alpha.18](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.18) 0.176.0-alpha.18
- [rust-v0.176.0-alpha.17](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.17) 0.176.0-alpha.17
- [rust-v0.176.0-alpha.16](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.16) 0.176.0-alpha.16
- [rust-v0.176.0-alpha.15](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.15) 0.176.0-alpha.15

#### ✅ Merged PRs
- [#65970](https://github.com/openai/codex/pull/65970) Include `message_user` in deferred tool snapshots
- [#65952](https://github.com/openai/codex/pull/65952) Defer loading the request_user_input tool when discoverable
- [#65950](https://github.com/openai/codex/pull/65950) Defer environment details to an on-demand lookup
- [#65945](https://github.com/openai/codex/pull/65945) Clarify disconnect messages when no Codex turn is running
- [#65941](https://github.com/openai/codex/pull/65941) Explain failed goal pauses and resumes in the TUI
- [#65938](https://github.com/openai/codex/pull/65938) Preserve unqualified names in goal tool hooks
- [#65930](https://github.com/openai/codex/pull/65930) Stabilize the code mode settings snapshot across Cargo and Bazel
- [#65909](https://github.com/openai/codex/pull/65909) Let the Codex settings tool change reasoning effort
- [#65907](https://github.com/openai/codex/pull/65907) Let users save approved subagent limits as defaults
- [#65905](https://github.com/openai/codex/pull/65905) Add a bundled skill for matching Codex settings to the task
- [#65900](https://github.com/openai/codex/pull/65900) Preserve startup drafts around local provider selection on Windows
- [#65897](https://github.com/openai/codex/pull/65897) Let users adjust subagent concurrency for the current session
- [#65898](https://github.com/openai/codex/pull/65898) Forward clipboard copies from Codex in hc sessions
- [#65895](https://github.com/openai/codex/pull/65895) Expose live turn settings in Code Mode and fix V2 slot accounting
- [#65892](https://github.com/openai/codex/pull/65892) Chunk large remote hook inputs
- [#65872](https://github.com/openai/codex/pull/65872) Reject invalid working directories when spawning PTY processes
- [#65866](https://github.com/openai/codex/pull/65866) Honor the direct-message setting for V3 agents
- [#65835](https://github.com/openai/codex/pull/65835) Explain how to fix workload identity and helper setup errors
- [#65829](https://github.com/openai/codex/pull/65829) Group goal tools under the `goals` namespace
- [#65820](https://github.com/openai/codex/pull/65820) Reuse the thread setup helper in the cloud model selection test

#### 🐛 New Issues
- [#65971](https://github.com/openai/codex/issues/65971) Read Aloud: narrate tables and charts faithfully without requiring the screen `enhancement`
- [#65928](https://github.com/openai/codex/issues/65928) Codex 0.174.0 silently loses visible conversation history: stop rewriting terminal output and provide append-only mode `bug` `TUI` `CLI`

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,674 · **Open issues:** 801 · **Last push:** 2h ago

On December 6, 2026, Gemini CLI released version v0.73.0-nightly.20261206.g8ba1fdb29, which includes several updates detailed in the full changelog. There were no merged pull requests or new issues reported over the last 24 hours, indicating a routine day for the project with no significant new developments or feature enhancements. As such, the focus remains primarily on the recent nightly build's changes.

#### 🚀 New Releases
- [v0.73.0-nightly.20261206.g8ba1fdb29](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261206.g8ba1fdb29) Release v0.73.0-nightly.20261206.g8ba1fdb29

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,512 · **Open issues:** 2,200 · **Last push:** 1d ago

On December 6, 2026, there were no new releases or merged pull requests for GitHub Copilot CLI, indicating a routine maintenance day. However, two notable new issues were raised, including issue #5685, which highlights that the `copilot --version` command unnecessarily extracts 328 MB into the `$HOME` cache before parsing CLI flags, potentially impacting performance. Additionally, issue #5686 reports a regression in the Desktop app 1.6.x, where new sessions fail with the error "Timed out applying the Sandbox configuration," a problem that arose from version 1.5.0. These issues suggest some ongoing concerns that developers will need to address in future updates.

#### 🐛 New Issues
- [#5685](https://github.com/github/copilot-cli/issues/5685) `copilot --version` unconditionally extracts 328 MB (246 files) into `$HOME` cache before parsing CLI flags `triage` 💬1
- [#5686](https://github.com/github/copilot-cli/issues/5686) Desktop app 1.6.x: new sessions fail with "Timed out applying the Sandbox configuration" (regression from 1.5.0) `triage`

#### 🔒 Closed Issues
- [#4692](https://github.com/github/copilot-cli/issues/4692) default Enterprise model
- [#5672](https://github.com/github/copilot-cli/issues/5672) Still reproduces in 1.0.120: memory spike / `auth_change` telemetry-consent loop when opening an AHP-hosted session (follow-up to #5577)

### OpenCode (`anomalyco/opencode`)

**Stars:** 231,263 · **Open issues:** 4,156 · **Last push:** <1h ago

On December 6, 2026, there were no new releases for OpenCode, but several significant PRs were merged, including a refactor for provider-owned authentication and self-censoring secrets, as well as the simplification of model records with a single plain representation. Additionally, a fix addressed issues with dialling the Dropbox MCP without the codemode query, while a feature was added to enhance the app's UI with a contextual dropdown and a clean four-card empty side panel. Among the new issues reported, the most pressing concern involves out-of-band catalog updates, which can interrupt in-flight processes and lead to model errors, highlighting a potential flaw in the Code Mode implementation.

#### ✅ Merged PRs
- [#68586](https://github.com/anomalyco/opencode/pull/68586) refactor(ai): provider-owned auth and self-censoring Secret
- [#68585](https://github.com/anomalyco/opencode/pull/68585) refactor(ai): one plain Model record for every kind
- [#68578](https://github.com/anomalyco/opencode/pull/68578) refactor(ai): drop dead body schemas and parse media once
- [#68583](https://github.com/anomalyco/opencode/pull/68583) chore(core): refresh models.dev snapshot
- [#68582](https://github.com/anomalyco/opencode/pull/68582) fix(core): dial Dropbox MCP without the codemode query
- [#68593](https://github.com/anomalyco/opencode/pull/68593) feat(app): contextual + dropdown and clean 4-card empty side panel
- [#68587](https://github.com/anomalyco/opencode/pull/68587) docs(go): add SubQ Savant 1.4 Free
- [#68568](https://github.com/anomalyco/opencode/pull/68568) fix(core): run a resume that arrives while its session settles
- [#68577](https://github.com/anomalyco/opencode/pull/68577) refactor(ai): derive provider accessors from one kind map

#### 🐛 New Issues
- [#68505](https://github.com/anomalyco/opencode/issues/68505) Code Mode: out-of-band catalog updates interrupt in-flight fibers and can empty the tool catalog mid-turn, degenerating the model into no-op loops `type/bug` `area/core` `version/v2` `platform/windows` 💬6
- [#68514](https://github.com/anomalyco/opencode/issues/68514) MCP server stdio pipe torn down when plugin entrypoint is rewritten mid-call, dropping in-flight tool calls ("Connection closed") `type/bug` `status/repro-simulated` `area/mcp` `version/v2` 💬5
- [#68546](https://github.com/anomalyco/opencode/issues/68546) Model request: Amazon Ergo 1.0 for OpenCode Go `pending close` `triaging` `type/feature` `area/providers` 💬4
- [#68565](https://github.com/anomalyco/opencode/issues/68565) When Typing in CLI - an approval comes through and steals focus, significantly increasing false "Allow Always" | Silent Security Issue `severity:high` `type/bug` `status/repro-simulated` `area/tui` 💬4
- [#68581](https://github.com/anomalyco/opencode/issues/68581) [FEATURE]:Fake work againFake work againFake work againFake work again 💬3
- [#68579](https://github.com/anomalyco/opencode/issues/68579) Remote MCP: OpenCode gets HTTP 429 from Dropbox's official MCP server (mcp.dropbox.com), so it never reaches sign-in; identical requests from curl/Node get 401 `reproduced` `type/bug` `area/mcp` `version/v2` 💬2
- [#68592](https://github.com/anomalyco/opencode/issues/68592) patch: Add File over an existing file is shown as a new file in the approval `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#68532](https://github.com/anomalyco/opencode/issues/68532) Free-model request error `triaging` `type/bug` `area/providers` `inference/free-tier` 💬2
- [#68584](https://github.com/anomalyco/opencode/issues/68584) cli: plugin directory entry in cli.json fails cold plugin resolution with EISDIR (hot-reload works) `type/bug` `status/repro-simulated` `area/plugins` `version/v2` 💬2
- [#68527](https://github.com/anomalyco/opencode/issues/68527) desktop browser: chrome.alarms is not implemented for extensions `type/bug` `area/desktop` `version/v2` `platform/macos` 💬2
- [#68509](https://github.com/anomalyco/opencode/issues/68509) desktop: renderer crashes with replaceChild/WrongDocumentError during browser tool use `type/bug` `area/desktop` `version/v2` `platform/windows` 💬2
- [#68508](https://github.com/anomalyco/opencode/issues/68508) Same error `triaging` `type/bug` `area/desktop` 💬2
- [#68569](https://github.com/anomalyco/opencode/issues/68569) cli: opencode run --standalone hangs forever if the server never prints its ready line `type/bug` `status/repro-simulated` `area/service` `version/v2` 💬2
- [#68548](https://github.com/anomalyco/opencode/issues/68548) acp: session responses don't include modes, and current_mode_update is never sent `reproduced` `type/bug` `area/ide-acp` `version/v2` 💬2
- [#68542](https://github.com/anomalyco/opencode/issues/68542) TUI: "[Pasted ~N lines]" placeholder unreadable with system theme on dark palettes `type/bug` `status/repro-simulated` `area/tui` `version/v2` 💬2
- [#68602](https://github.com/anomalyco/opencode/issues/68602) [FEATURE]:Renewal choice when out of limit `type/support` `inference/go` 💬1
- [#68601](https://github.com/anomalyco/opencode/issues/68601) Server boot freezes permanently since 2026-12-05: serve --stdio child does ~3s of init, then wedges with 0 CPU/0 log growth; run never returns `triaging` `type/bug` `area/service` `version/v2` 💬1
- [#68597](https://github.com/anomalyco/opencode/issues/68597) app: untitled sessions show English "New session" in other languages `type/bug` `status/repro-plausible` `area/web` `version/v2` 💬1
- [#68596](https://github.com/anomalyco/opencode/issues/68596) [FEATURE]: desktop: keyboard shortcut to toggle file preview/source `type/feature` `area/desktop` `version/v2` `platform/linux` 💬1
- [#68591](https://github.com/anomalyco/opencode/issues/68591) desktop: composer pill popover is painted under the session activity panel `type/bug` `area/desktop` `version/v2` `platform/windows` 💬1
- [#68588](https://github.com/anomalyco/opencode/issues/68588) NO USAGE?? `type/support` 💬1
- [#68580](https://github.com/anomalyco/opencode/issues/68580) [FEATURE]: GUI plugin API: expose the question tool's custom-answer field (or the focused text input) to plugins `type/feature` `area/plugins` `version/v2` 💬1
- [#68573](https://github.com/anomalyco/opencode/issues/68573) Reopening OpenCode CLI in the same folder causes a previously dispatched subagent to resume execution automatically `type/bug` `area/core` `version/v2` `platform/windows` 💬1
- [#68567](https://github.com/anomalyco/opencode/issues/68567) [FEATURE]: desktop: load GUI plugin parts from project-level config, not only global `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#68564](https://github.com/anomalyco/opencode/issues/68564) GUI/Desktop drops quoted assistant text when sending /btw `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬1
- [#68563](https://github.com/anomalyco/opencode/issues/68563) Auto-compaction livelock: agent re-reads its working set after every compaction and never reaches its first edit (23 compactions, 0 edits) `type/feature` `area/core` `version/v2` `platform/macos` 💬1
- [#68562](https://github.com/anomalyco/opencode/issues/68562) Free daily limit reached despite not using it for days on end `type/bug` `inference/free-tier` 💬1
- [#68558](https://github.com/anomalyco/opencode/issues/68558) In-file search in the web UI does not seem to work `reproduced` `type/bug` `area/web` `version/v2` 💬1
- [#68560](https://github.com/anomalyco/opencode/issues/68560) Feature request: a slot to render progress/ETA below the composer (without replacing prompt.footer) `type/feature` `area/plugins` `version/v2` 💬1
- [#68517](https://github.com/anomalyco/opencode/issues/68517) [FEATURE]: desktop: add minimize/restore to the New question UI `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#68549](https://github.com/anomalyco/opencode/issues/68549) desktop: every shell tool command opens a visible console window on Windows `type/bug` `area/desktop` `version/v2` `platform/windows` 💬1

#### 🔒 Closed Issues
- [#68314](https://github.com/anomalyco/opencode/issues/68314) Agent unexpectedly switches model from DeepSeek V4.1 Flash to GLM-5.3-Flash
- [#68505](https://github.com/anomalyco/opencode/issues/68505) Code Mode: out-of-band catalog updates interrupt in-flight fibers and can empty the tool catalog mid-turn, degenerating the model into no-op loops
- [#68546](https://github.com/anomalyco/opencode/issues/68546) Model request: Amazon Ergo 1.0 for OpenCode Go
- [#68581](https://github.com/anomalyco/opencode/issues/68581) [FEATURE]:Fake work againFake work againFake work againFake work again
- [#68579](https://github.com/anomalyco/opencode/issues/68579) Remote MCP: OpenCode gets HTTP 429 from Dropbox's official MCP server (mcp.dropbox.com), so it never reaches sign-in; identical requests from curl/Node get 401
- [#68532](https://github.com/anomalyco/opencode/issues/68532) Free-model request error
- [#68527](https://github.com/anomalyco/opencode/issues/68527) desktop browser: chrome.alarms is not implemented for extensions
- [#68509](https://github.com/anomalyco/opencode/issues/68509) desktop: renderer crashes with replaceChild/WrongDocumentError during browser tool use
- [#68508](https://github.com/anomalyco/opencode/issues/68508) Same error
- [#68602](https://github.com/anomalyco/opencode/issues/68602) [FEATURE]:Renewal choice when out of limit
- [#68588](https://github.com/anomalyco/opencode/issues/68588) NO USAGE??
- [#68573](https://github.com/anomalyco/opencode/issues/68573) Reopening OpenCode CLI in the same folder causes a previously dispatched subagent to resume execution automatically
- [#68562](https://github.com/anomalyco/opencode/issues/68562) Free daily limit reached despite not using it for days on end
- [#68549](https://github.com/anomalyco/opencode/issues/68549) desktop: every shell tool command opens a visible console window on Windows

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,138 · **Open issues:** 2,631 · **Last push:** <1h ago

On December 6, 2026, Qwen Code did not release any new versions, but three significant pull requests were merged, including improvements in the managed agent's performance and stability. Notable changes included the enhancement of the Harness reply deadline starting at delivery and a fix to prevent repeated full-command WASM parses on compound heredocs. Additionally, a proposal was raised regarding the managed agent to address the loss of settled Hosted Turns and to reduce the resident dispatch backlog, which has become a critical concern within the community. Other active issues also highlight the challenges around session management and tool call requirements, signaling ongoing development focus areas.

#### ✅ Merged PRs
- [#19270](https://github.com/QwenLM/qwen-code/pull/19270) perf(managed-agent): start the Harness reply deadline at delivery
- [#18869](https://github.com/QwenLM/qwen-code/pull/18869) fix(core): prevent repeated full-command WASM parses on compound heredocs
- [#19250](https://github.com/QwenLM/qwen-code/pull/19250) perf(managed-agent): retire ingest-settled prompts without a status probe

#### 🐛 New Issues
- [#19232](https://github.com/QwenLM/qwen-code/issues/19232) proposal(managed-agent): stop losing settled Hosted Turns and shrink the resident dispatch backlog `priority/P2` `type/feature-request` `category/performance` `scope/latency` 💬8
- [#19255](https://github.com/QwenLM/qwen-code/issues/19255) Feature: support web_search / web_fetch in the tools.executionSandbox runtime `priority/P2` `type/feature-request` `category/tools` `scope/web-search` 💬4
- [#19254](https://github.com/QwenLM/qwen-code/issues/19254) feat(serve,sdk): support pre-dispatch sub-session preparation for session-scoped runtime MCP servers `priority/P2` `type/feature-request` `category/integration` `scope/session-management` 💬3
- [#19252](https://github.com/QwenLM/qwen-code/issues/19252) Unattached create_sub_session leaks background shells forever due to idle-reaper / active-work-hold deadlock `priority/P2` `type/bug` `scope/session-management` `scope/shell` 💬3
- [#19253](https://github.com/QwenLM/qwen-code/issues/19253) Unattached create_sub_session hangs indefinitely when a tool call requires interactive permission approval `type/bug` `category/core` `scope/session-management` `status/ready-for-agent` 💬3
- [#19230](https://github.com/QwenLM/qwen-code/issues/19230) perf(managed-agent): investigate resident Hosted Turn dispatch backlog and missing acknowledgements `priority/P2` `status/needs-triage` `type/bug` `category/performance` 💬3
- [#19225](https://github.com/QwenLM/qwen-code/issues/19225) Managed Agent: clarify WebShellSession.activeTurn semantics for model selection consumers `status/need-information` `priority/P2` `type/bug` `category/core` 💬3
- [#19269](https://github.com/QwenLM/qwen-code/issues/19269) Follow-up: carry the untrusted-output framing into the streaming shell notification paths `priority/P2` `type/enhancement` `scope/core` 💬2
- [#19266](https://github.com/QwenLM/qwen-code/issues/19266) [Windows] Monitor loses stdout/stderr from external commands with detached cmd.exe (including SSH) `priority/P2` `type/bug` `category/tools` `scope/windows` 💬2
- [#19265](https://github.com/QwenLM/qwen-code/issues/19265) Desktop and the 1.0 Preview CLI do not share sessions in the same project folder `priority/P2` `type/feature-request` `category/integration` `scope/session-management` 💬2
- [#19263](https://github.com/QwenLM/qwen-code/issues/19263) VSCode extension (Linux): ACP agent segfaults in sharp under Electron — "agent channel closed mid-request" crash-loop `priority/P1` `type/bug` `category/platform` `scope/vscode` 💬2
- [#19262](https://github.com/QwenLM/qwen-code/issues/19262) Feature Request: Auto-approve safe read-only operations in Plan Mode when YOLO was previously enabled `priority/P2` `type/feature-request` `category/core` `scope/interactive` 💬2
- [#19237](https://github.com/QwenLM/qwen-code/issues/19237) Split View "+ Add session" picker can extend past the left edge of the viewport — no max-width on the right-anchored container `priority/P2` `type/bug` `category/ui` `scope/web-shell` 💬2
- [#19236](https://github.com/QwenLM/qwen-code/issues/19236) Split View "+ Add session" picker ignores the sidebar "Sort by" mode `priority/P3` `type/bug` `category/ui` `scope/web-shell` 💬2
- [#19229](https://github.com/QwenLM/qwen-code/issues/19229) Scope managed-agent user-message queue sweep to the owning context `priority/P2` `type/bug` `area: managed` `managed-agent-server` 💬2
- [#19221](https://github.com/QwenLM/qwen-code/issues/19221) Kitty keyboard protocol detection fails on high-latency terminals (200 ms window) `priority/P2` `type/bug` `category/ui` `scope/interactive` 💬2
- [#19235](https://github.com/QwenLM/qwen-code/issues/19235) Main CI failed: SDK Java — JdbcRepositoryTest.repositoriesPreserveTheirContractsAcrossInstances `status/needs-triage` `type/bug` 💬1
- [#19218](https://github.com/QwenLM/qwen-code/issues/19218) Main CI failed: SDK Java — HostedPublicWorkspaceIT.wakeApprovalSurvivesParkingAndHarnessReplacementOnMySql(String)[1] `status/needs-triage` `type/bug` 💬1
- [#19226](https://github.com/QwenLM/qwen-code/issues/19226) Main CI failed: SDK Java — ManagedUserMessageMySqlIT.compensationRevisitsLockedRowsAfterFixedRoundDespiteInserts `status/needs-triage` `type/bug` 💬1
- [#19217](https://github.com/QwenLM/qwen-code/issues/19217) ECS runner fleet is stale: the qwen update failed `type/bug` `scope/ci-cd` 💬1
- [#19264](https://github.com/QwenLM/qwen-code/issues/19264) Release Failed for v0.29.4-nightly.20261205.dce68771 on 2026-12-05 `type/bug` `status/ready-for-agent` `autofix/approved`
- [#19259](https://github.com/QwenLM/qwen-code/issues/19259) Release Failed for v0.29.5 on 2026-12-05 `type/bug` `status/ready-for-agent` `autofix/approved`
- [#19261](https://github.com/QwenLM/qwen-code/issues/19261) Main CI failed: Qwen Code CI — src/serve/server/session-list.test.ts > … > wires the 30s watched catalog cache and invalidates via real fs.w… `status/needs-triage` `type/bug`
- [#19234](https://github.com/QwenLM/qwen-code/issues/19234) Main CI failed: Managed Agent gate — HttpRuntimeTransportTest.contextClientBoundsBodiesRejectsOldPeersAndPreservesSessionRefusals `status/needs-triage` `type/bug`
- [#19222](https://github.com/QwenLM/qwen-code/issues/19222) Main CI failed: Managed Agent gate — HostedAutomationFaultGatesIT.fg11cHarnessCrashesNeverRunTwiceOnMySql (+1 more) `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#18288](https://github.com/QwenLM/qwen-code/issues/18288) Main CI failed: Managed Agent gate — no test identified (latest: 2026-12-05)
- [#18857](https://github.com/QwenLM/qwen-code/issues/18857) bug(core): PermissionManager.evaluateCompoundCommand re-parses full heredoc command in WASM hundreds of times, freezing ACP child until liveness SIGKILL
- [#19110](https://github.com/QwenLM/qwen-code/issues/19110) Overload diagnostics: 7 deferred review items re-verified on main (arbitration, Arabic bidi, copy guards, two unasserted arms)
- [#19175](https://github.com/QwenLM/qwen-code/issues/19175) Managed external Workspace Skill missing endpoint configuration; verify host settings handoff
- [#17467](https://github.com/QwenLM/qwen-code/issues/17467) [managed-agent] managed-config_install is missing from the Session Store reference-container and dependency-traversal lists, so a commit drops its closure
- [#18800](https://github.com/QwenLM/qwen-code/issues/18800) test(managed-agent): pin the external extension lane's positive paths and worker surface
- [#19164](https://github.com/QwenLM/qwen-code/issues/19164) Support daemon MCP server options in Managed Agent extensions
- [#19225](https://github.com/QwenLM/qwen-code/issues/19225) Managed Agent: clarify WebShellSession.activeTurn semantics for model selection consumers
- [#19235](https://github.com/QwenLM/qwen-code/issues/19235) Main CI failed: SDK Java — JdbcRepositoryTest.repositoriesPreserveTheirContractsAcrossInstances
- [#19218](https://github.com/QwenLM/qwen-code/issues/19218) Main CI failed: SDK Java — HostedPublicWorkspaceIT.wakeApprovalSurvivesParkingAndHarnessReplacementOnMySql(String)[1]
- [#19226](https://github.com/QwenLM/qwen-code/issues/19226) Main CI failed: SDK Java — ManagedUserMessageMySqlIT.compensationRevisitsLockedRowsAfterFixedRoundDespiteInserts

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing: avoid shell=True in with_server.py
- [#1792](https://github.com/anthropics/skills/pull/1792) fix(docx): report LibreOffice timeout as an error and verify the output

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 395,708 · **Open issues:** 9,833 · **Last push:** <1h ago

On December 6, 2026, OpenClaw released version 2026.10.35, an extended-stable gateway-only update that includes critical security updates, reliability and performance improvements, as well as enhanced model support. Key merged features include various fixes for the Codex agent workflow, such as maintaining screenshots during forks and ensuring transcription endpoints remain configured. Notably, the issues related to the Language Conversation Partner stalling due to failed Automations calls with local Gemma and automation request loops hitting the 32k token limit were identified as pressing bugs, indicating ongoing challenges in the system's functionality. Overall, the day saw a focus on improving stability and user experience amidst the ongoing refinement of the platform.

#### 🚀 New Releases
- [v2026.10.35](https://github.com/openclaw/openclaw/releases/tag/v2026.10.35) openclaw 2026.10.35

#### ✅ Merged PRs
- [#213660](https://github.com/openclaw/openclaw/pull/213660) fix: show expand and collapse on the phone chat sheet button
- [#213658](https://github.com/openclaw/openclaw/pull/213658) fix(codex): project plugin bundle MCP servers through the native tool policy
- [#213695](https://github.com/openclaw/openclaw/pull/213695) fix: keep the screenshot when Codex forks a Claude CLI agent
- [#213707](https://github.com/openclaw/openclaw/pull/213707) chore(ui): refresh control ui locales
- [#213682](https://github.com/openclaw/openclaw/pull/213682) fix: keep the configured transcription endpoint when pinning the default audio model
- [#213636](https://github.com/openclaw/openclaw/pull/213636) fix: keep the screenshot when a forked Claude agent has to start fresh
- [#213685](https://github.com/openclaw/openclaw/pull/213685) fix: show how to sign in again when Claude stops replying
- [#213688](https://github.com/openclaw/openclaw/pull/213688) fix: render display equations with an equals sign on its own line
- [#213673](https://github.com/openclaw/openclaw/pull/213673) fix: let long shell commands run in worker workspaces
- [#213650](https://github.com/openclaw/openclaw/pull/213650) fix(wear): let you send again after a missed reply failure
- [#213662](https://github.com/openclaw/openclaw/pull/213662) fix: queue the first cloud prompt while the device starts
- [#213632](https://github.com/openclaw/openclaw/pull/213632) fix: keep Feishu group messages with their assigned agent
- [#194637](https://github.com/openclaw/openclaw/pull/194637) improve(memory): upgrade managed local embeddings to EmbeddingGemma 2
- [#213669](https://github.com/openclaw/openclaw/pull/213669) fix: keep the native archive comparison test offline
- [#213624](https://github.com/openclaw/openclaw/pull/213624) fix: skip unchanged session scans after agent version updates
- [#213686](https://github.com/openclaw/openclaw/pull/213686) refactor: share package test process readiness checks
- [#213683](https://github.com/openclaw/openclaw/pull/213683) fix: preserve reasoning across tool calls on quantized DeepSeek V4.1 Flash
- [#213548](https://github.com/openclaw/openclaw/pull/213548) fix: reject invalid metadata before saving exact worktree state
- [#213664](https://github.com/openclaw/openclaw/pull/213664) fix: wait for gateway readiness in the config-reload package smoke
- [#213448](https://github.com/openclaw/openclaw/pull/213448) chore: keep prompt tests passing when wording changes
- [#213474](https://github.com/openclaw/openclaw/pull/213474) fix: keep update checks independent of the current project
- [#213430](https://github.com/openclaw/openclaw/pull/213430) chore: let native and translation prompts change without breaking unrelated tests
- [#213582](https://github.com/openclaw/openclaw/pull/213582) fix: retry Codex image generation with the selected agent’s model
- [#213657](https://github.com/openclaw/openclaw/pull/213657) fix(workers): avoid redundant checks when adopting ready workers
- [#213434](https://github.com/openclaw/openclaw/pull/213434) improve: run fewer unrelated checks in pull request CI
- [#213509](https://github.com/openclaw/openclaw/pull/213509) fix(worktrees): start explicit default-branch bases at origin's current tip
- [#213544](https://github.com/openclaw/openclaw/pull/213544) fix: show attached plugin context as a compact chip in the dock composer
- [#213604](https://github.com/openclaw/openclaw/pull/213604) fix: reveal older chat Find matches during a streaming reply
- [#213643](https://github.com/openclaw/openclaw/pull/213643) fix: remove forgotten session quotes from dreaming reports
- [#213553](https://github.com/openclaw/openclaw/pull/213553) fix(usage): sum stored usage while sessions are recounted and keep deleted spend
- [#213653](https://github.com/openclaw/openclaw/pull/213653) fix(workers): refill consumed reserves at the admitted commit
- [#212391](https://github.com/openclaw/openclaw/pull/212391) fix: finish the first switch to dev on the new release
- [#213476](https://github.com/openclaw/openclaw/pull/213476) fix(subagents): resume a running child after a graceful Gateway restart
- [#213648](https://github.com/openclaw/openclaw/pull/213648) refactor(memory): share startup test cleanup
- [#213645](https://github.com/openclaw/openclaw/pull/213645) Revert "fix(plugins): run npm for Git and archive plugin installs only after the plugin is accepted (#213381)"
- [#213626](https://github.com/openclaw/openclaw/pull/213626) chore(ui): refresh control ui locales
- [#213640](https://github.com/openclaw/openclaw/pull/213640) fix: stabilize the Incognito draft layout check
- [#213563](https://github.com/openclaw/openclaw/pull/213563) fix(acp): finish editor replies after reconnecting before a tool call
- [#210906](https://github.com/openclaw/openclaw/pull/210906) fix: canonicalize legacy session entries in agent DBs upgraded during Doctor
- [#213623](https://github.com/openclaw/openclaw/pull/213623) fix(android): retry only the chat message you selected
- [#213633](https://github.com/openclaw/openclaw/pull/213633) fix: use the running Gateway port in local pairing QR codes
- [#213615](https://github.com/openclaw/openclaw/pull/213615) fix: reconnect approved browsers after a silent pairing disconnect
- [#213528](https://github.com/openclaw/openclaw/pull/213528) fix: let image description authenticate to Ollama with a secret reference
- [#213558](https://github.com/openclaw/openclaw/pull/213558) refactor: share the link preview test gesture
- [#213324](https://github.com/openclaw/openclaw/pull/213324) feat: expand portals beside the rail, pin them to it, and keep permanent apps open across restarts
- [#213621](https://github.com/openclaw/openclaw/pull/213621) fix: show explicitly attached Codex images once in WebChat
- [#211693](https://github.com/openclaw/openclaw/pull/211693) fix(providers): keep vLLM and SGLang rows when a model listing fails
- [#213609](https://github.com/openclaw/openclaw/pull/213609) fix(ui): bundle KaTeX fonts with the lazy math runtime
- [#213286](https://github.com/openclaw/openclaw/pull/213286) fix: announce the fallback model that actually ran
- [#213589](https://github.com/openclaw/openclaw/pull/213589) fix: stop warning during normal session preparation at startup
- [#213601](https://github.com/openclaw/openclaw/pull/213601) fix(gateway): decide question access at request start, not mid-request
- [#213593](https://github.com/openclaw/openclaw/pull/213593) fix: show slash commands from the Cursor plugin’s commands folder
- [#213536](https://github.com/openclaw/openclaw/pull/213536) fix(ios): keep the Settings upgrade-banner test from hanging on a cold simulator
- [#204114](https://github.com/openclaw/openclaw/pull/204114) improve: set up WhatsApp with one question and a QR that links on its own
- [#213596](https://github.com/openclaw/openclaw/pull/213596) fix(discord): keep queued answers in the thread they create
- [#213598](https://github.com/openclaw/openclaw/pull/213598) fix(memory): keep session headers out of dream themes
- [#213608](https://github.com/openclaw/openclaw/pull/213608) fix: retry failed one-shot commands when enabled from the dashboard
- [#213496](https://github.com/openclaw/openclaw/pull/213496) fix: require activation for workspace plugin diagnostics
- [#213590](https://github.com/openclaw/openclaw/pull/213590) fix: record Cortecs inference costs in dollars
- [#213614](https://github.com/openclaw/openclaw/pull/213614) feat: support profile-based Qwen4 Max thinking defaults
- [#213617](https://github.com/openclaw/openclaw/pull/213617) refactor(line): verify quick-reply fallback in the delivery test
- [#213602](https://github.com/openclaw/openclaw/pull/213602) fix: avoid repeating group history on queued WhatsApp mentions
- [#213417](https://github.com/openclaw/openclaw/pull/213417) fix: enforce Discord channel tool policy for slash commands
- [#213556](https://github.com/openclaw/openclaw/pull/213556) improve: remove Report a bug links from the Control UI
- [#213613](https://github.com/openclaw/openclaw/pull/213613) docs(exec): say cloud workers run pty requests without a terminal
- [#212538](https://github.com/openclaw/openclaw/pull/212538) feat: offer to run a recurring automation as a script when a script would make the same choices
- [#213452](https://github.com/openclaw/openclaw/pull/213452) fix: stop offering unavailable OpenAI image models
- [#213584](https://github.com/openclaw/openclaw/pull/213584) fix: give the session activity test a readable child
- [#213411](https://github.com/openclaw/openclaw/pull/213411) fix(whatsapp): keep agent reactions from approving requests
- [#213554](https://github.com/openclaw/openclaw/pull/213554) fix: return to the column you were reading when closing chat Find
- [#213605](https://github.com/openclaw/openclaw/pull/213605) chore(ui): refresh control ui locales
- [#213574](https://github.com/openclaw/openclaw/pull/213574) fix(ci): start the published driver upgrade on four-CPU runners
- [#213587](https://github.com/openclaw/openclaw/pull/213587) fix: keep Qwen’s tools when a paused private child resumes and finishes
- [#213533](https://github.com/openclaw/openclaw/pull/213533) fix(macos): keep native chat open when a video reply appears
- [#213537](https://github.com/openclaw/openclaw/pull/213537) fix(wear): let you send again after a reply is stopped on another device
- [#213578](https://github.com/openclaw/openclaw/pull/213578) fix(codex): preserve native reasoning settings
- [#212451](https://github.com/openclaw/openclaw/pull/212451) feat: use the sender’s local time for reminders in shared chats
- [#213552](https://github.com/openclaw/openclaw/pull/213552) fix: stop repetitive replies before they exhaust the model after inline code
- [#213585](https://github.com/openclaw/openclaw/pull/213585) fix(ci): count Control UI chunking imports in Knip
- [#213266](https://github.com/openclaw/openclaw/pull/213266) fix(presence): allow tools.gatewayPolicy to narrow built-in presence tool actions
- [#213577](https://github.com/openclaw/openclaw/pull/213577) refactor: share retention test subprocess setup
- [#213567](https://github.com/openclaw/openclaw/pull/213567) fix: let an open update page reconnect after a Gateway restart
- [#213063](https://github.com/openclaw/openclaw/pull/213063) fix: redact credential arguments from diagnostic archives
- [#213570](https://github.com/openclaw/openclaw/pull/213570) fix: check the drawer toast’s bottom gap in Control UI browser tests
- [#213539](https://github.com/openclaw/openclaw/pull/213539) fix: keep fallback thinking effort and distinguish an unavailable route from a missing model
- [#213080](https://github.com/openclaw/openclaw/pull/213080) fix(codex): show complete network approval destinations
- [#213399](https://github.com/openclaw/openclaw/pull/213399) fix(ios): keep the dashboard ingress test running through disconnect
- [#144324](https://github.com/openclaw/openclaw/pull/144324) feat(ui): render LaTeX in Control UI markdown
- [#213293](https://github.com/openclaw/openclaw/pull/213293) fix: stop exec safety review from mistaking managed GitHub settings for caller overrides
- [#211825](https://github.com/openclaw/openclaw/pull/211825) feat(qwen): use a profile for Qwen 3.8 Max reasoning
- [#213527](https://github.com/openclaw/openclaw/pull/213527) perf: reduce session transcript recall authorization work
- [#213551](https://github.com/openclaw/openclaw/pull/213551) fix: let the next reminder carry a notice while a one-shot waits for active hours
- [#213532](https://github.com/openclaw/openclaw/pull/213532) fix(ui): clear the reply field when a plugin card opens Home chat
- [#213195](https://github.com/openclaw/openclaw/pull/213195) fix: filter browser history by document policy
- [#213560](https://github.com/openclaw/openclaw/pull/213560) chore(ui): refresh control ui locales
- [#213499](https://github.com/openclaw/openclaw/pull/213499) fix: show npm in update status after a global install moves to releases
- [#213294](https://github.com/openclaw/openclaw/pull/213294) fix: let chats act on one-shot ACP helper results without restricting the helper
- [#213508](https://github.com/openclaw/openclaw/pull/213508) feat(agents): support native-owned thinking settings
- [#213520](https://github.com/openclaw/openclaw/pull/213520) feat: open plugin checkpoint details from chat receipts
- [#213475](https://github.com/openclaw/openclaw/pull/213475) fix: reconnect OpenClaw ID nodes with long or colon-containing temporary paths
- [#213531](https://github.com/openclaw/openclaw/pull/213531) fix: restore Customize in Control UI navigation
- [#213479](https://github.com/openclaw/openclaw/pull/213479) fix(sessions): let sandboxed agents read the requester's own shared sessions
- [#213381](https://github.com/openclaw/openclaw/pull/213381) fix(plugins): run npm for Git and archive plugin installs only after the plugin is accepted
- [#213190](https://github.com/openclaw/openclaw/pull/213190) fix(voice-call): bound malformed media-stream diagnostics
- [#213510](https://github.com/openclaw/openclaw/pull/213510) fix: install the requested beta when npm JSON output is enabled
- [#213455](https://github.com/openclaw/openclaw/pull/213455) fix: follow Gateway updates without starting a second run
- [#213512](https://github.com/openclaw/openclaw/pull/213512) refactor: share Anthropic transport test setup
- [#213470](https://github.com/openclaw/openclaw/pull/213470) fix: keep admitted chat turns running during plugin reloads
- [#213517](https://github.com/openclaw/openclaw/pull/213517) fix: keep navigation usable during Control UI updates
- [#213521](https://github.com/openclaw/openclaw/pull/213521) fix: wait for website installer checks
- [#213504](https://github.com/openclaw/openclaw/pull/213504) fix(ui): restore mobile composer Stop checks
- [#213468](https://github.com/openclaw/openclaw/pull/213468) feat(usage): count each turn's usage when it is committed (SQLite)
- [#213500](https://github.com/openclaw/openclaw/pull/213500) fix: test Safari dictation clearance on the right device
- [#213144](https://github.com/openclaw/openclaw/pull/213144) fix: keep wiki bridge imports inside their workspaces
- [#213482](https://github.com/openclaw/openclaw/pull/213482) fix: keep Continue under the pointer during remote access setup
- [#213461](https://github.com/openclaw/openclaw/pull/213461) fix: start the macOS Gateway after moving its nvm package
- [#213497](https://github.com/openclaw/openclaw/pull/213497) fix: keep long commentary streams responsive
- [#213513](https://github.com/openclaw/openclaw/pull/213513) chore(i18n): refresh native locales
- [#213432](https://github.com/openclaw/openclaw/pull/213432) fix(macos): show when the Gateway recovers after a startup timeout
- [#213492](https://github.com/openclaw/openclaw/pull/213492) improve: reduce cache timing overhead in long chats
- [#213154](https://github.com/openclaw/openclaw/pull/213154) fix: keep side answers visible when the terminal reconnects
- [#213466](https://github.com/openclaw/openclaw/pull/213466) fix(sessions): keep the source project on worktree children
- [#213464](https://github.com/openclaw/openclaw/pull/213464) fix: report newer ClawHub releases behind beta-channel plugin pins
- [#213478](https://github.com/openclaw/openclaw/pull/213478) fix(subagents): keep settle continuation ownership current and allow retrying failed replacement ids
- [#213495](https://github.com/openclaw/openclaw/pull/213495) fix: initialize the survivor baseline test fixture
- [#213481](https://github.com/openclaw/openclaw/pull/213481) fix: allow deleting stopped sessions while a timeout notice unwinds
- [#213325](https://github.com/openclaw/openclaw/pull/213325) fix: keep child chat completion notices out of the parent
- [#213485](https://github.com/openclaw/openclaw/pull/213485) refactor: share Custodian test setup and cleanup
- [#213471](https://github.com/openclaw/openclaw/pull/213471) fix: reveal the whole chat Find match in wide tables
- [#213188](https://github.com/openclaw/openclaw/pull/213188) fix: keep shell installers on the selected registry release
- [#213477](https://github.com/openclaw/openclaw/pull/213477) test(ui): use the mobile Stop generating label in custody coverage
- [#213472](https://github.com/openclaw/openclaw/pull/213472) chore(ui): refresh control ui locales
- [#213462](https://github.com/openclaw/openclaw/pull/213462) fix(slack): keep replied-to previews during file uploads
- [#213382](https://github.com/openclaw/openclaw/pull/213382) fix(agents): fall back after partial text from a failed, replay-safe attempt
- [#213436](https://github.com/openclaw/openclaw/pull/213436) refactor(agents): separate harness registration types
- [#213469](https://github.com/openclaw/openclaw/pull/213469) fix: restore the Control UI CSS budget
- [#213449](https://github.com/openclaw/openclaw/pull/213449) fix: keep chats usable after oversized saved tool arguments
- [#213457](https://github.com/openclaw/openclaw/pull/213457) fix: refuse missing cloud runtimes before preparing archives
- [#213163](https://github.com/openclaw/openclaw/pull/213163) fix: send the provenance note for each relayed session message once
- [#213454](https://github.com/openclaw/openclaw/pull/213454) fix(android): keep retried chat messages in send order
- [#213355](https://github.com/openclaw/openclaw/pull/213355) fix: keep Qwen’s tools and session when a private child returns
- [#213119](https://github.com/openclaw/openclaw/pull/213119) fix: protect SSH sandbox workspaces on shared hosts
- [#213351](https://github.com/openclaw/openclaw/pull/213351) fix(ci): reject stale Gateway validators before protocol PRs merge
- [#213431](https://github.com/openclaw/openclaw/pull/213431) refactor(gateway): remove unused worker transcript config
- [#213445](https://github.com/openclaw/openclaw/pull/213445) fix: skip unexpired archive blobs during session cleanup
- [#213398](https://github.com/openclaw/openclaw/pull/213398) fix: show the known Usage cost as a plain amount again
- [#213456](https://github.com/openclaw/openclaw/pull/213456) fix: overlap cloud device boot with npm lock generation
- [#213379](https://github.com/openclaw/openclaw/pull/213379) fix: report a plugin’s API migration once in Doctor
- [#213441](https://github.com/openclaw/openclaw/pull/213441) fix: keep chat history readable after suffix rewrites
- [#213446](https://github.com/openclaw/openclaw/pull/213446) fix: dispatch paired-device sessions with hardlinked bundled skills
- [#213112](https://github.com/openclaw/openclaw/pull/213112) fix(desktop): authenticate managed Linux X11 sessions
- [#211839](https://github.com/openclaw/openclaw/pull/211839) fix: let users unlink an automation from a board
- [#162247](https://github.com/openclaw/openclaw/pull/162247) fix(android): connect through HTTPS proxies requiring Basic login
- [#213424](https://github.com/openclaw/openclaw/pull/213424) fix: send deferred notices to the reminder that can run first
- [#213453](https://github.com/openclaw/openclaw/pull/213453) chore(ui): refresh control ui locales
- [#213442](https://github.com/openclaw/openclaw/pull/213442) fix: finish terminal commands after partial input EOF
- [#212151](https://github.com/openclaw/openclaw/pull/212151) fix: let sandboxed Codex agents start turns when Computer Use is not ready
- [#213438](https://github.com/openclaw/openclaw/pull/213438) refactor(gateway): simplify worker environment paths
- [#213444](https://github.com/openclaw/openclaw/pull/213444) refactor: share config CLI integration test setup
- [#211809](https://github.com/openclaw/openclaw/pull/211809) perf: page working and finished children in the Subagents panel
- [#212413](https://github.com/openclaw/openclaw/pull/212413) fix: hide chat color squares in messages with only numbers
- [#213289](https://github.com/openclaw/openclaw/pull/213289) fix: keep automations on schedule when ownership changes
- [#213420](https://github.com/openclaw/openclaw/pull/213420) fix: keep the Ollama vision server when setting an image model timeout
- [#213433](https://github.com/openclaw/openclaw/pull/213433) refactor(ui): simplify New Session terminal placement state
- [#213427](https://github.com/openclaw/openclaw/pull/213427) fix: reduce Gateway stalls during worker placement maintenance
- [#213418](https://github.com/openclaw/openclaw/pull/213418) fix(slack): keep group DM corrections with the running task when reply threading is off
- [#213425](https://github.com/openclaw/openclaw/pull/213425) fix: let container workers use Linux system CA bundles
- [#213422](https://github.com/openclaw/openclaw/pull/213422) fix(gateway): keep worker portals open during activity updates
- [#213421](https://github.com/openclaw/openclaw/pull/213421) fix: stop retaining SSH diagnostics after tunnel startup
- [#213329](https://github.com/openclaw/openclaw/pull/213329) fix: accept ranked plugin tools on workers
- [#210228](https://github.com/openclaw/openclaw/pull/210228) fix(codex): let strict inference endpoints opt into direct tools
- [#213048](https://github.com/openclaw/openclaw/pull/213048) fix(discord): enforce message destination policy for threads
- [#213423](https://github.com/openclaw/openclaw/pull/213423) refactor(crabbox): reuse resolved provisioning profile
- [#213412](https://github.com/openclaw/openclaw/pull/213412) fix: keep Google plan models in the picker after access expires
- [#213410](https://github.com/openclaw/openclaw/pull/213410) fix: keep the worker recovery test from failing on a busy history read
- [#213023](https://github.com/openclaw/openclaw/pull/213023) fix(qa): verify which build is serving after an update
- [#213415](https://github.com/openclaw/openclaw/pull/213415) fix: check the attributed IP for Tailscale plugin upgrades
- [#211383](https://github.com/openclaw/openclaw/pull/211383) fix: show failed servers in the chat Plugins menu
- [#209957](https://github.com/openclaw/openclaw/pull/209957) fix: remove the extra gap to the right of Send in mobile chat
- [#213374](https://github.com/openclaw/openclaw/pull/213374) fix: let Gateway start before obsolete recovery images are deleted
- [#213408](https://github.com/openclaw/openclaw/pull/213408) fix: account for the checkpoint lookup in the session initialization test
- [#213416](https://github.com/openclaw/openclaw/pull/213416) refactor: share the stale-import fixture in chat tests
- [#213348](https://github.com/openclaw/openclaw/pull/213348) fix: clear three obsolete Add-sheet findings from the Apple dead-code check
- [#213330](https://github.com/openclaw/openclaw/pull/213330) fix(codex): deny computer by disabling Computer Use plugins, not restricting the turn
- [#209913](https://github.com/openclaw/openclaw/pull/209913) fix: distinguish inference rate limits from exhausted billing
- [#213383](https://github.com/openclaw/openclaw/pull/213383) fix: keep the composer full-width on phones in Safari desktop mode
- [#209926](https://github.com/openclaw/openclaw/pull/209926) fix(backup): explain how to recover from malformed config
- [#213384](https://github.com/openclaw/openclaw/pull/213384) fix: restore legacy Windows Gateways when the temp path contains spaces
- [#213397](https://github.com/openclaw/openclaw/pull/213397) fix: help Knowledge save a decision as a claim instead of a note
- [#209901](https://github.com/openclaw/openclaw/pull/209901) fix(cli): keep the selected agent in skills and hooks list hints
- [#213413](https://github.com/openclaw/openclaw/pull/213413) chore(ui): refresh control ui locales
- [#213350](https://github.com/openclaw/openclaw/pull/213350) improve: show when a renewed Gateway certificate becomes valid
- [#213359](https://github.com/openclaw/openclaw/pull/213359) fix: reveal chat Find matches in wide tables
- [#213391](https://github.com/openclaw/openclaw/pull/213391) fix: keep screenshots when a forked Claude agent delegates again
- [#213376](https://github.com/openclaw/openclaw/pull/213376) refactor(codex): centralize native attempt input types
- [#213390](https://github.com/openclaw/openclaw/pull/213390) fix: restore compaction and rewind coverage for bounded chat history
- [#209908](https://github.com/openclaw/openclaw/pull/209908) fix: reject blank memory search queries
- [#212996](https://github.com/openclaw/openclaw/pull/212996) fix: keep Unicode separators visible in approval details
- [#213338](https://github.com/openclaw/openclaw/pull/213338) fix(wear): let you send again after missing a silent reply
- [#213393](https://github.com/openclaw/openclaw/pull/213393) chore(ui): refresh control ui locales
- [#213396](https://github.com/openclaw/openclaw/pull/213396) refactor: reuse strict request fixtures in session list tests
- [#210748](https://github.com/openclaw/openclaw/pull/210748) fix: report missing voice-call latency logs
- [#213385](https://github.com/openclaw/openclaw/pull/213385) fix(memory): keep dreaming reports out of memory search by default
- [#210756](https://github.com/openclaw/openclaw/pull/210756) fix: name the learned skill that blocks Skill Workshop
- [#213371](https://github.com/openclaw/openclaw/pull/213371) fix(agents): preserve messageThreadId in CLI command tool authority for topic steering
- [#209936](https://github.com/openclaw/openclaw/pull/209936) fix: list model aliases and fallbacks without provider credentials
- [#213300](https://github.com/openclaw/openclaw/pull/213300) feat(usage): record applied seq and session facts on usage sources
- [#213367](https://github.com/openclaw/openclaw/pull/213367) fix: let Windows UI cache tests wait for the build result
- [#213129](https://github.com/openclaw/openclaw/pull/213129) fix: enforce manual device pairing permissions in chat commands
- [#209292](https://github.com/openclaw/openclaw/pull/209292) fix: show Custodian change History only to admins
- [#213368](https://github.com/openclaw/openclaw/pull/213368) improve: load invitation text only when opening the mention dialog
- [#213370](https://github.com/openclaw/openclaw/pull/213370) fix: show where Clear filters clicks went when the Meetings phone test fails
- [#213360](https://github.com/openclaw/openclaw/pull/213360) fix(codex): handle /codex computer-use in the host-inspection command set
- [#213194](https://github.com/openclaw/openclaw/pull/213194) feat(qa): compare update, onboarding, and Doctor with the last release
- [#210777](https://github.com/openclaw/openclaw/pull/210777) fix: show loading when Meetings first connects
- [#213356](https://github.com/openclaw/openclaw/pull/213356) improve: show where the spawn broker stderr test stalls
- [#213366](https://github.com/openclaw/openclaw/pull/213366) fix: make the Windows handoff test exercise missing commands correctly
- [#213354](https://github.com/openclaw/openclaw/pull/213354) refactor: share empty Workboard browser fixtures
- [#209914](https://github.com/openclaw/openclaw/pull/209914) fix: explain unavailable Workboard card links
- [#213015](https://github.com/openclaw/openclaw/pull/213015) fix(android): preserve widget TLS verification
- [#213333](https://github.com/openclaw/openclaw/pull/213333) fix(agents): renew OAuth credentials across multi-request turns and retry mid-turn 401
- [#213361](https://github.com/openclaw/openclaw/pull/213361) chore(i18n): refresh native locales
- [#213364](https://github.com/openclaw/openclaw/pull/213364) chore(ui): refresh control ui locales
- [#209113](https://github.com/openclaw/openclaw/pull/209113) fix: keep Back tappable in the mobile Move to group menu
- [#208819](https://github.com/openclaw/openclaw/pull/208819) fix: keep selected-session removal visible in the Workboard editor
- [#209121](https://github.com/openclaw/openclaw/pull/209121) fix: keep recorded chat tool labels readable on phones
- [#209248](https://github.com/openclaw/openclaw/pull/209248) fix: reveal the caret when restoring a long chat draft
- [#209896](https://github.com/openclaw/openclaw/pull/209896) fix: list skills while repairing unrelated configuration
- [#209927](https://github.com/openclaw/openclaw/pull/209927) fix(cli): explain when setup cannot reach a custom model server
- [#209902](https://github.com/openclaw/openclaw/pull/209902) fix: point config get to the managed config source
- [#213352](https://github.com/openclaw/openclaw/pull/213352) docs: note the first narrowed turn waits for configured MCP servers
- [#213345](https://github.com/openclaw/openclaw/pull/213345) test(sandbox): pin batched runtime-status read to the singular read
- [#209919](https://github.com/openclaw/openclaw/pull/209919) fix: show how to find a valid channel ID for directory lookups
- [#208798](https://github.com/openclaw/openclaw/pull/208798) fix: show the full network address in dashboard widget approvals
- [#209970](https://github.com/openclaw/openclaw/pull/209970) fix(ui): stop showing an empty Projects list when the Gateway is offline
- [#213227](https://github.com/openclaw/openclaw/pull/213227) fix: include internal Claude agent work in turn cost estimates
- [#208859](https://github.com/openclaw/openclaw/pull/208859) fix: keep cloud machine capacity readable when starting a session
- [#188294](https://github.com/openclaw/openclaw/pull/188294) feat(memory): let workspaces exclude generated files from search
- [#209940](https://github.com/openclaw/openclaw/pull/209940) fix(mcp): show HTTP status when a server probe fails
- [#209169](https://github.com/openclaw/openclaw/pull/209169) fix: keep long installed plugin names inside their sidebar rows
- [#209060](https://github.com/openclaw/openclaw/pull/209060) improve: keep unchanged Current Work rows in place
- [#208938](https://github.com/openclaw/openclaw/pull/208938) improve: avoid rereading agents while searching notification settings
- [#208836](https://github.com/openclaw/openclaw/pull/208836) improve: avoid recopying sessions when the Knowledge panel updates
- [#213337](https://github.com/openclaw/openclaw/pull/213337) fix: restore agent command checks for explicit skills
- [#213347](https://github.com/openclaw/openclaw/pull/213347) chore(ui): refresh control ui locales
- [#211154](https://github.com/openclaw/openclaw/pull/211154) fix: open original file previews from mobile Chat links

#### 🐛 New Issues
- [#213239](https://github.com/openclaw/openclaw/issues/213239) [Bug]: Language Conversation Partner welcome stalls on failed Automations calls with local Gemma `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬9
- [#213262](https://github.com/openclaw/openclaw/issues/213262) [Bug]: Local Gemma automation request loops to the 32k token cap without creating the job `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬7
- [#213148](https://github.com/openclaw/openclaw/issues/213148) [Bug]: Tool surface pin refuses tools after a stale/partial checkpoint — "X is not available in this turn" `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬6
- [#213530](https://github.com/openclaw/openclaw/issues/213530) [Bug]: Codex tool-output image duplicates an explicit attachment in one WebChat reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬5
- [#213269](https://github.com/openclaw/openclaw/issues/213269) [Bug]: Successful automation creation is followed by “Couldn’t finish this reply” in WebChat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬5
- [#212972](https://github.com/openclaw/openclaw/issues/212972) bug: agent SQLite write-admission queue wedges silently when readIdentities bypasses fast path and worker host callbacks drop task context `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬5
- [#213419](https://github.com/openclaw/openclaw/issues/213419) [Bug]: Android: model-refresh banner for unconfigured OpenAI provider has no Refresh action `bug` `no-stale` `bug:behavior` `P2` 💬4
- [#212926](https://github.com/openclaw/openclaw/issues/212926) [Bug]: 2026.12.1 session-controller watchdog latches permanent cleanup_pending block when startup SQLite integrity check exceeds 300s `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬4
- [#212874](https://github.com/openclaw/openclaw/issues/212874) [Bug]: Windows npm update exits 0 for 2026.12.6-beta.1 but the CLI stays on 2026.12.1-beta.4 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬4
- [#213175](https://github.com/openclaw/openclaw/issues/213175) [Bug]: web_search disappears from the current turn's tool list after switching tools.web.search.provider at runtime `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬4
- [#213093](https://github.com/openclaw/openclaw/issues/213093) [Bug]: Desktop app stuck on "client credentials need recovery" after state reset (v2026.12.2) `bug` `bug:crash` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬4
- [#213039](https://github.com/openclaw/openclaw/issues/213039) [Feature]: Add bounded hosted meetings across configured A2A peers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬4
- [#212925](https://github.com/openclaw/openclaw/issues/212925) [Bug]: 2026.12.1/12.2 prepared-model-runtime buildSnapshotBatch deadlocks storeWriterQueue and leaks timed-out agentBuildCompletions while /readyz stays 200 `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬3
- [#213156](https://github.com/openclaw/openclaw/issues/213156) [Bug]: Subagent completion to a recovered requester is tool-less on every CLI backend except claude-cli (resolveCompletionToolPolicy checks provider id, not capability) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#213288](https://github.com/openclaw/openclaw/issues/213288) Superseded ended sessions_yield row (delivery pending) holds a maxChildrenPerAgent slot indefinitely; unreachable by cancel/abort `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬3
- [#213250](https://github.com/openclaw/openclaw/issues/213250) [Bug]: progress_card calls with action/title/steps are rejected before dispatch on 2026.12.1 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬3
- [#213334](https://github.com/openclaw/openclaw/issues/213334) [Bug]: Update ownership detection fails for npm global installations migrated to managed releases on Windows `bug` `regression` `P2` `clawsweeper:no-new-fix-pr` 💬3
- [#213243](https://github.com/openclaw/openclaw/issues/213243) Codex migration remains pending after a backed-up Gateway repair on Windows `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `P0` `issue-rating: 🦪 silver shellfish` 💬3
- [#213143](https://github.com/openclaw/openclaw/issues/213143) [Bug]: Control UI stays on "Saving…" when the connection reconnects during an agents.update save that completes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬3
- [#213155](https://github.com/openclaw/openclaw/issues/213155) [Bug]: Stuck-session recovery aborts active CLI-backend runs: MCP tool calls and stream-json records are not counted as progress (2026.10.9) `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦐 gold shrimp` 💬3
- [#213189](https://github.com/openclaw/openclaw/issues/213189) [Feature]: Surface DeepSeek search authority and rerank_score in normalized web_search results `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#213622](https://github.com/openclaw/openclaw/issues/213622) [Bug]: 2026.12.6-beta.1 update refused by candidate release check when an agent uses sandbox scope "session" (schema 43 agent DB) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#213678](https://github.com/openclaw/openclaw/issues/213678) [Bug]: context_engine_turn_outbox rows never leave 'admitted' — commitTurn is never invoked, rows are silently dropped at the next run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬2
- [#213663](https://github.com/openclaw/openclaw/issues/213663) [Bug]: typesafe plugin strips/mangles tag from Ollama model id in decisionModel ref, causing 404 and opaque error codes `bug` `no-stale` `bug:behavior` `P2` 💬2
- [#213571](https://github.com/openclaw/openclaw/issues/213571) [Bug]: Telegram hot channel restart fails on a disabled account’s SecretRef bot token, so a one-field Telegram change restarts the whole Gateway `P1` `clawsweeper:source-repro` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` 💬2
- [#213505](https://github.com/openclaw/openclaw/issues/213505) OpenAI-compatible usage.cost is always treated as USD — Cortecs (micro-units) inflates recorded cost ~1,000,000× `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#212946](https://github.com/openclaw/openclaw/issues/212946) Gateway restart can exit cleanly without a final agent database seal `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#213522](https://github.com/openclaw/openclaw/issues/213522) WhatsApp channel disconnects every ~10 min (status=500) on an exact 600/1200/1800 s cadence `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#213486](https://github.com/openclaw/openclaw/issues/213486) proxy_attribution_required 403 gives no hint that loopback (or trustedProxies) is the answer `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#213414](https://github.com/openclaw/openclaw/issues/213414) [Bug]: [Windows] Gateway startup timeout and readiness detection may report failure while startup is still progressing `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬2
- [#213238](https://github.com/openclaw/openclaw/issues/213238) [Bug]: tools.gatewayPolicy cannot allow the built-in presence tool; listing it makes every agent turn fail before reply `bug` `no-stale` `bug:behavior` `P1` 💬2
- [#213126](https://github.com/openclaw/openclaw/issues/213126) [Bug]: Results from ACP helpers come back with no tools, so the agent can't act on them `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#213428](https://github.com/openclaw/openclaw/issues/213428) [Feature]: Support narrowly scoped scheduled Discord discussion creation `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬2
- [#213161](https://github.com/openclaw/openclaw/issues/213161) Updater misdetects npm install inside an nvm Git clone as a Git checkout (targets nvm tag v0.41.0, advises git checkout of nvm) `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#213133](https://github.com/openclaw/openclaw/issues/213133) [Bug]: session-archive-pruning reads ~70 MB of archive_blob overflow pages per pass even when 0 rows have expired `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#213335](https://github.com/openclaw/openclaw/issues/213335) Control UI: session sidebar context menu stays English when locale=zh-CN `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#213380](https://github.com/openclaw/openclaw/issues/213380) Update failure: managed-service-preflight (2026.9.4) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬2
- [#213358](https://github.com/openclaw/openclaw/issues/213358) [Bug]: Safe restart leaves a legacy Windows Gateway offline when its temp path contains a space `no-stale` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬2
- [#213121](https://github.com/openclaw/openclaw/issues/213121) [Bug]: Cross-agent subagent spawn pairs target agent's Telegram account with requester's topic threadId → 'message thread not found' `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#213369](https://github.com/openclaw/openclaw/issues/213369) [Bug]: Gateway-generated systemd drop-ins (tmpdir/user-owned-node/user-node-path) created group-writable, later blocking update's own unsafe-permissions check `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:ux-friction` 💬2
- [#213302](https://github.com/openclaw/openclaw/issues/213302) [Bug]: Android dictation hangs on "transcribing", then says on-device recognition is unavailable for English (UK) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬2
- [#213082](https://github.com/openclaw/openclaw/issues/213082) [Bug]: WSL gateway cold boot outlasts Tray restart budget; repeated wsl --terminate loops the cold start and leaves a stale state-maintenance lock `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:crash-loop` 💬2
- [#213298](https://github.com/openclaw/openclaw/issues/213298) Cron trigger: second and later evaluations fail with "reading 'defaultProtocol'" under managed proxy + Docker sandbox (2026.12.3) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#213019](https://github.com/openclaw/openclaw/issues/213019) [Bug]: A provider's typed error code is lost, and HTTP 429/402 outranks any classification `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#213252](https://github.com/openclaw/openclaw/issues/213252) [Bug]: Dreams page "waiting to promote" panel always empty for provider-runtime memory slots `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#213261](https://github.com/openclaw/openclaw/issues/213261) Update failure: requested (2026.11.10) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬2
- [#213138](https://github.com/openclaw/openclaw/issues/213138) Update failure: requested (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#213066](https://github.com/openclaw/openclaw/issues/213066) [Bug]: Gateway started from inside another Gateway's process tree parks (disables) the parent's LaunchAgent on startup refusal `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#213049](https://github.com/openclaw/openclaw/issues/213049) claude-cli: only the final reply's usage is persisted per turn; tool-loop calls are lost (re #148603) `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:other` 💬2
- [#213092](https://github.com/openclaw/openclaw/issues/213092) CLI skips gateway SecretRef resolution when gateway credentials use exec SecretRefs — GATEWAY_SECRET_REF_UNAVAILABLE in any shell without provider env `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬2
- [#213045](https://github.com/openclaw/openclaw/issues/213045) [Feature]: Supported cleanup workflow for retained updater runtimes inside LXC (host process visibility refusal) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#212905](https://github.com/openclaw/openclaw/issues/212905) [Bug]: model fallback records an overloaded (isError) run as candidate_succeeded, so the remaining fallback chain is never tried `P2` `clawsweeper:needs-live-repro` `impact:auth-provider` `issue-rating: 🐚 platinum hermit` 💬2
- [#213659](https://github.com/openclaw/openclaw/issues/213659) Phone chat sheet: expand button shows the desktop side-panel icon `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213715](https://github.com/openclaw/openclaw/issues/213715) [Bug]: Cannot switch an npm installation to dev after a package update on Linux `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213684](https://github.com/openclaw/openclaw/issues/213684) TUI can send a draft to main when the remembered chat fails to open `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213710](https://github.com/openclaw/openclaw/issues/213710) Subagent completion turn never tells the parent its reply reaches the user, so models send a third-person memo `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#213708](https://github.com/openclaw/openclaw/issues/213708) [Bug]: Signal delivers intermediate assistant commentary despite disabled block streaming `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#213675](https://github.com/openclaw/openclaw/issues/213675) A Claude CLI child forked from Codex misses the screenshot in the spawning message `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#213691](https://github.com/openclaw/openclaw/issues/213691) A deferred system notice waits until noon when the 10:00 reminder could deliver it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213649](https://github.com/openclaw/openclaw/issues/213649) Pinning Deepgram’s default transcription model ignores the configured base URL `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#213690](https://github.com/openclaw/openclaw/issues/213690) Slack replies under a failed compact progress post can enter the channel session `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213603](https://github.com/openclaw/openclaw/issues/213603) Forked Claude child cannot retry after Claude rejects its saved checkpoint `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#213680](https://github.com/openclaw/openclaw/issues/213680) Audio transcription skips audio-only WebM recordings before contacting the provider `clawsweeper:intake:bug` 💬1
- [#213674](https://github.com/openclaw/openclaw/issues/213674) Control UI chat turns a display equation into a heading when = is on its own line `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213600](https://github.com/openclaw/openclaw/issues/213600) Crabbox rejects long inline shell commands as filenames `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213637](https://github.com/openclaw/openclaw/issues/213637) Wear OS: refreshing a chat after a missed send failure leaves the composer blocked `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213676](https://github.com/openclaw/openclaw/issues/213676) Chat Find leaves an offscreen match hidden in a Raw JSON code block `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#213689](https://github.com/openclaw/openclaw/issues/213689) [Bug]: Intermittent Hangul input splits composed syllables in macOS WebChat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#213647](https://github.com/openclaw/openclaw/issues/213647) Config-reload package smoke can fail before the gateway finishes startup `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213629](https://github.com/openclaw/openclaw/issues/213629) Add to chat quotes a rendered fraction as four lines of digits `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` 💬1
- [#213581](https://github.com/openclaw/openclaw/issues/213581) Codex image generation skips the model configured on the selected agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213677](https://github.com/openclaw/openclaw/issues/213677) macOS: first gateway start times out after moving an nvm install with a pinned Node `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#213628](https://github.com/openclaw/openclaw/issues/213628) Keep Ollama image-description stream diagnostics consistent with HTTP errors `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#213400](https://github.com/openclaw/openclaw/issues/213400) [Bug]: macOS app-staged Gateway loses bundled plugin SDK resolution after relocation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#213666](https://github.com/openclaw/openclaw/issues/213666) [Feature]: Global toggle to disable Control UI split view `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#213654](https://github.com/openclaw/openclaw/issues/213654) [Bug]: 2026.12.3 native Codex prompt preparation takes 4–6.5 minutes; watchdog failures withhold follow-ups `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬1
- [#213642](https://github.com/openclaw/openclaw/issues/213642) Memory forget leaves selected session quotes in dreaming reports `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#213655](https://github.com/openclaw/openclaw/issues/213655) Debug capture redaction should match request redaction `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#213406](https://github.com/openclaw/openclaw/issues/213406) [Bug]: macOS composer inserts a file path when a file is dropped on the text field `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213652](https://github.com/openclaw/openclaw/issues/213652) Moving a Telegram automation to another chat keeps the previous chat’s topic `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213483](https://github.com/openclaw/openclaw/issues/213483) ACP can finish a partial reply after reconnecting before a tool starts `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213572](https://github.com/openclaw/openclaw/issues/213572) [Bug]: MCP “failed to start server” warning logs the server URL’s full path, although `mcp.servers.*.url` is tagged `url-secret` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#213644](https://github.com/openclaw/openclaw/issues/213644) [Feature] Native acp-antigravity harness: Claude/GPT models on Google AI Ultra are hidden from OpenClaw (client allowlist) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#213646](https://github.com/openclaw/openclaw/issues/213646) [Feature]: Strict single-request inference with exclusive OAuth profile selection `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#213625](https://github.com/openclaw/openclaw/issues/213625) LAN pairing QR codes point to the saved port when the Gateway is running on a different port `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#213597](https://github.com/openclaw/openclaw/issues/213597) Control UI stays on pairing after approval if the waiting connection silently dies `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#213519](https://github.com/openclaw/openclaw/issues/213519) [Bug]: Image description fails before reaching Ollama when the vision header uses an env SecretRef `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213569](https://github.com/openclaw/openclaw/issues/213569) openclaw update on macOS/Windows node-only installs stages a Gateway trial that never activates (hasInstalledDefinition only implemented for systemd) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213635](https://github.com/openclaw/openclaw/issues/213635) [Bug]: iOS Talk (stt-tts): a second voice repeats the reply after the configured TTS starts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#213543](https://github.com/openclaw/openclaw/issues/213543) Bundled A2A and Reef fail to import after a packed OpenClaw install is copied into a release directory `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213611](https://github.com/openclaw/openclaw/issues/213611) [Feature]: AssetFeed provider plugin for memory embeddings and image-to-text `P3` 💬1
- [#213583](https://github.com/openclaw/openclaw/issues/213583) Cursor plugins using the default commands/ folder install without their slash commands `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213534](https://github.com/openclaw/openclaw/issues/213534) iOS Settings upgrade-banner test stalls on a cold simulator `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#213627](https://github.com/openclaw/openclaw/issues/213627) [Feature]: Support active-turn context rebuilds, provider-anchored budget telemetry, and mid-turn runtimeContext for ContextEngine plugins `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬1
- [#213576](https://github.com/openclaw/openclaw/issues/213576) Rerunning the macOS shell installer turns Gateway login startup and automatic restart back on `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213580](https://github.com/openclaw/openclaw/issues/213580) Discord posts a queued answer in the parent channel instead of the thread it just created `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213555](https://github.com/openclaw/openclaw/issues/213555) [Bug]: Dreaming ingests session-memory header lines (Session Key, Session ID, Source), so REM themes become the user’s timezone `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213588](https://github.com/openclaw/openclaw/issues/213588) WhatsApp repeats already-read group messages as fresh history on queued mentions `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#213610](https://github.com/openclaw/openclaw/issues/213610) [Bug]: ChatGPT 401 that says its auth service returned 503 "Too many concurrent requests" is treated as a sign-in failure and never retried `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213018](https://github.com/openclaw/openclaw/issues/213018) [Bug]: An answered chat message is run again after a graceful restart that lands before its inbound claim settles `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:message-loss` 💬1
- [#213606](https://github.com/openclaw/openclaw/issues/213606) [Feature]: Show plugin Control UI pages in the iOS app sidebar `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#213435](https://github.com/openclaw/openclaw/issues/213435) OpenAI image generation offers two models the Images API rejects `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213535](https://github.com/openclaw/openclaw/issues/213535) Chat Find leaves a wide table at the matched column after Escape `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#213225](https://github.com/openclaw/openclaw/issues/213225) [Bug]: Windows onboarding reports success before the replacement Gateway is ready `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213388](https://github.com/openclaw/openclaw/issues/213388) [Bug]: Doctor progress messages scroll pending Yes/No prompts out of view `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213270](https://github.com/openclaw/openclaw/issues/213270) [Bug]: official codex plugin 2026.12.3 still imports deprecated security-runtime / plugin-config-runtime; pathScope has no non-deprecated export `security` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#213387](https://github.com/openclaw/openclaw/issues/213387) [Bug]: Doctor can resume in the old CLI after its managed Git update `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213401](https://github.com/openclaw/openclaw/issues/213401) [Bug]: Gateway update rollback omits the startup phase of the failed candidate attempt `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#213516](https://github.com/openclaw/openclaw/issues/213516) [Bug]: Control UI chat shows a tool call the model wrote as text as the final answer; the CLI retries and warns, the Gateway does neither `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213357](https://github.com/openclaw/openclaw/issues/213357) macOS: Welcome mascot animation retains drawing buffers while the screen is locked `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#213566](https://github.com/openclaw/openclaw/issues/213566) [Bug]: A run a plugin refuses shows only "Your request couldn't be completed." in chat history; the plugin's sentence stays in hidden details `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213561](https://github.com/openclaw/openclaw/issues/213561) [Bug]: Start-up race: "legacy-main detection deferred" and false "clean-close receipt: verification-missing" when the state integrity check runs (2026.11.10) `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213514](https://github.com/openclaw/openclaw/issues/213514) [Bug]: Dreaming REM themes are the voice-note label words (audio, machine-transcribed), not what the voice notes say `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213541](https://github.com/openclaw/openclaw/issues/213541) [Bug]: macOS LaunchAgent: config-reload restart hangs indefinitely when the old Gateway shuts down cleanly but never exits (start-after-exit handoff has no timeout) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#213255](https://github.com/openclaw/openclaw/issues/213255) [Bug]: pacman ownership inspection fails on Arch installs with more than 250,000 package files `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213575](https://github.com/openclaw/openclaw/issues/213575) Qwen CLI parent loses its tools after a paused private child resumes and finishes `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#213592](https://github.com/openclaw/openclaw/issues/213592) [Bug]: implicit replyTo from non-inbound turns (cron) fails Telegram message sends: "replyTo must be a positive integer" `P1` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#213405](https://github.com/openclaw/openclaw/issues/213405) [Bug]: macOS app aborts when a chat reply contains a video (SwiftUI VideoPlayer on macOS 27.2) `P1` `impact:crash-loop` `issue-rating: 🦪 silver shellfish` 💬1
- [#213525](https://github.com/openclaw/openclaw/issues/213525) Wear OS won’t send the next message after missing an early Stop from another client `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#213573](https://github.com/openclaw/openclaw/issues/213573) [Feature]: Opt in to omitting large tool-result bodies from every model request and from forked replays `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#213565](https://github.com/openclaw/openclaw/issues/213565) [Bug]: Explicit Full access still prompts for OpenClaw-owned approvals `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#213228](https://github.com/openclaw/openclaw/issues/213228) [Bug]: exec mode auto: reviewer denies routine commands because of GitHub env variables that OpenClaw sets itself `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#213526](https://github.com/openclaw/openclaw/issues/213526) A deferred system notice waits for a closed one-shot even when another reminder runs first `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213463](https://github.com/openclaw/openclaw/issues/213463) Remove Dreaming from stock OpenClaw `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#213549](https://github.com/openclaw/openclaw/issues/213549) [Feature]: Opt-in same-model retry on another sign-in of the same provider when a CLI-backed run hits its plan usage limit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#213546](https://github.com/openclaw/openclaw/issues/213546) [Bug]: Local pnpm test runs out of memory in the auto-reply tests on Bun `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213557](https://github.com/openclaw/openclaw/issues/213557) [Bug]: Gateway restart silently drops a queued sessions_send message; the sender is never told `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213459](https://github.com/openclaw/openclaw/issues/213459) [Bug]: A long TMPDIR prevents an OpenClaw ID node from reconnecting on Linux `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213538](https://github.com/openclaw/openclaw/issues/213538) [Bug]: Claude CLI drops the answer written before sessions_yield 💬1
- [#213501](https://github.com/openclaw/openclaw/issues/213501) Installer selects stable with --beta when npm JSON output is enabled `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#213524](https://github.com/openclaw/openclaw/issues/213524) [Bug]: Telegram drops messages refused by access rules without a default-level log line `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213506](https://github.com/openclaw/openclaw/issues/213506) [Bug]: Control UI update toast jumps left after closing Details and blocks navigation `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:ux-friction` 💬1
- [#213460](https://github.com/openclaw/openclaw/issues/213460) macOS: gateway start keeps a deleted nvm entrypoint when Homebrew Node survives `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213320](https://github.com/openclaw/openclaw/issues/213320) macOS Debug keeps showing Gateway startup failure after the Gateway becomes ready `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213498](https://github.com/openclaw/openclaw/issues/213498) [Feature]: Send generated media and the completion reply as one captioned message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#213458](https://github.com/openclaw/openclaw/issues/213458) Beta plugin update check says an exact ClawHub pin is up to date when latest is newer `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213439](https://github.com/openclaw/openclaw/issues/213439) Gateway can refuse to delete a stopped session while a CLI timeout notification unwinds `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#213487](https://github.com/openclaw/openclaw/issues/213487) [Bug]: sessions_yield acknowledgment is dropped on internal turns and sent only after the children are claimed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213488](https://github.com/openclaw/openclaw/issues/213488) [Bug]: Claude CLI drops the answer written before sessions_yield `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213451](https://github.com/openclaw/openclaw/issues/213451) Chat Find leaves the end of a phrase offscreen in wide tables `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#213447](https://github.com/openclaw/openclaw/issues/213447) Slack deletes a replied-to preview when the reply arrives during a file upload `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#213465](https://github.com/openclaw/openclaw/issues/213465) [Bug]: A run waiting on a person's answer to ask_user hits its time limit; approvals pause the run clock, questions don't `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#213473](https://github.com/openclaw/openclaw/issues/213473) `openclaw update` aborts on large state trees: state-capture SQLite probe exceeds a hard 10s cap `P2` `impact:ux-friction` 💬1
- [#213467](https://github.com/openclaw/openclaw/issues/213467) [Feature]: let after_compaction tell plugins whose messages a compaction summary covers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#213450](https://github.com/openclaw/openclaw/issues/213450) Android queues two expired chat messages in reverse order after retry `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213132](https://github.com/openclaw/openclaw/issues/213132) [Bug]: A visible /btw answer disappears when the terminal reconnects to the same session `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#213394](https://github.com/openclaw/openclaw/issues/213394) [Bug]: A deferred system notice misses the runnable daily reminder when active hours use another time zone `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213429](https://github.com/openclaw/openclaw/issues/213429) Let contributors reword prompts without breaking unrelated tests `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#213407](https://github.com/openclaw/openclaw/issues/213407) [Bug]: Ollama view_image sends images to the chat server when a timeout-only model entry comes first `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213426](https://github.com/openclaw/openclaw/issues/213426) [Feature]: Expose host-verified Discord guild and channel type to tool plugins `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#213395](https://github.com/openclaw/openclaw/issues/213395) Slack group DM: a reply under my original request misses the running task when reply threading is off `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213344](https://github.com/openclaw/openclaw/issues/213344) Chat Find leaves matches in the last column of a wide table offscreen `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#213402](https://github.com/openclaw/openclaw/issues/213402) [Tracking]: macOS app-managed Gateway beta update and rollback follow-ups `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#213372](https://github.com/openclaw/openclaw/issues/213372) path emit reports a successful round-trip after changing bytes in a PowerShell-written file `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213341](https://github.com/openclaw/openclaw/issues/213341) [Feature]: Persistent type: "acp" bindings for Nextcloud Talk rooms `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#213331](https://github.com/openclaw/openclaw/issues/213331) main: bounded-reload compaction tests fail on the pinned Bun test runtime `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213259](https://github.com/openclaw/openclaw/issues/213259) Control UI: two different chat links show the same name when a saved conversation reloads `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213321](https://github.com/openclaw/openclaw/issues/213321) [Bug]: Gateway commands ask for credentials when a newer OpenClaw build wrote the state database `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213290](https://github.com/openclaw/openclaw/issues/213290) Slack deletes the partial preview I replied to after delivering a file `P2` `clawsweeper:source-repro` `impact:session-state` `impact:message-loss` 💬1
- [#213297](https://github.com/openclaw/openclaw/issues/213297) Once watcher runs its command twice after changing the interval and display name together `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213318](https://github.com/openclaw/openclaw/issues/213318) [Bug]: github_publish rejects Dependabot-authored pull requests `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213308](https://github.com/openclaw/openclaw/issues/213308) [Feature]: Format replies for the surface instead of defaulting to dense prose `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#213310](https://github.com/openclaw/openclaw/issues/213310) Browser upload help shows the wrong staging directory on fallback hosts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213306](https://github.com/openclaw/openclaw/issues/213306) Completed browser evaluations keep their timeout timers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213315](https://github.com/openclaw/openclaw/issues/213315) [Feature]: Workboard: dashboard action verbs for card archive and move `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#213237](https://github.com/openclaw/openclaw/issues/213237) [Bug]: Reconnecting the TUI can send a main-chat draft to the remembered chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213177](https://github.com/openclaw/openclaw/issues/213177) `openclaw gateway start` can fail without saying why `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213279](https://github.com/openclaw/openclaw/issues/213279) [Bug]: Gateway TLS reload serves a renewed intermediate certificate before it is valid `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213264](https://github.com/openclaw/openclaw/issues/213264) Browser uploads to a paired node time out after 20 seconds despite a longer timeout `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213245](https://github.com/openclaw/openclaw/issues/213245) [Bug]: Hook override without fallbacksOverride: notice says "Model switched to <fallback>" although the hook redirected the fallback too and it never ran `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#213303](https://github.com/openclaw/openclaw/issues/213303) MCP startup stalls for seconds when toolFilter.include names a tool a large server no longer offers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212993](https://github.com/openclaw/openclaw/issues/212993) Slack group DM: a correction in the bot’s reply thread misses the running task `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#213251](https://github.com/openclaw/openclaw/issues/213251) [Bug]: 2026.12.3: automations running as agent B with a sourceConversation in agent A fail admission `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213032](https://github.com/openclaw/openclaw/issues/213032) Chat Find leaves matching text offscreen in an unwrapped code block `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#213204](https://github.com/openclaw/openclaw/issues/213204) Agent settings asks to save again after a reconnected avatar edit succeeds `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212997](https://github.com/openclaw/openclaw/issues/212997) Collect mode sometimes combines follow-ups that should run separately `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213281](https://github.com/openclaw/openclaw/issues/213281) [Bug]: Native ACP agents (Antigravity): session thinking ladder is generic with default "off", and the chosen level never reaches the agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#213283](https://github.com/openclaw/openclaw/issues/213283) sessions.compact RPC / CLI: optional instructions (parity with /compact <instructions>) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#213085](https://github.com/openclaw/openclaw/issues/213085) Publishing a fast-forward reports no reason when Git cannot lock the remote branch `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#213035](https://github.com/openclaw/openclaw/issues/213035) TUI: the first prompt typed after /new reappears in the previous chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212944](https://github.com/openclaw/openclaw/issues/212944) Wear OS refuses the next message when history resync covers a silent reply’s final event `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212878](https://github.com/openclaw/openclaw/issues/212878) Linux Quick Chat stays “Interrupted” after a request finishes silently while disconnected `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213271](https://github.com/openclaw/openclaw/issues/213271) Browser screenshot and snapshot can return empty stdout in JSON mode `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213268](https://github.com/openclaw/openclaw/issues/213268) Browser click help omits Control and ControlOrMeta `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213246](https://github.com/openclaw/openclaw/issues/213246) [Bug]: Correcting a rejected automation time cannot reuse the original plan slot `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` 💬1
- [#213191](https://github.com/openclaw/openclaw/issues/213191) ChatGPT image generation skips a known fallback model when its provider prefix is omitted `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#213254](https://github.com/openclaw/openclaw/issues/213254) [Bug]: [kimi-claw] Force-injected "/reasoning stream" into agent:main:main leaks chain-of-thought to messaging channels on every startup — recurring, no user-configurable opt-out `bug` `regression` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#213240](https://github.com/openclaw/openclaw/issues/213240) Parent drops its waiting reply while a child waits for a background command `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213256](https://github.com/openclaw/openclaw/issues/213256) [Bug]: trusted-proxy CLI prints and logs intermediate device-auth rejection on successful password fallback `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213223](https://github.com/openclaw/openclaw/issues/213223) macOS: gateway start keeps the deleted OpenClaw package after switching nvm versions `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213222](https://github.com/openclaw/openclaw/issues/213222) Installing a local Git plugin at a tag containing @ targets the wrong repository `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213200](https://github.com/openclaw/openclaw/issues/213200) Saving a new polling interval in Control UI can run a once watcher twice `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213214](https://github.com/openclaw/openclaw/issues/213214) Codex shutdown on Linux can leave a detached command running while waiting for the launcher to stop `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213186](https://github.com/openclaw/openclaw/issues/213186) [Bug]: Waiting chat asks to start again after a Gateway restart even though its child result arrives `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213164](https://github.com/openclaw/openclaw/issues/213164) Windows: the packaged handoff helper reports a parent change when it cannot read the creation time `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213114](https://github.com/openclaw/openclaw/issues/213114) web_fetch returns raw PDF data after a redirect loses the filename `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213219](https://github.com/openclaw/openclaw/issues/213219) [Feature]: Let external plugins unit-test defineFeaturePlugin registration without casting OpenClawPluginApi `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#213211](https://github.com/openclaw/openclaw/issues/213211) Feishu senders with a channel identity link never resolve to their Gateway profile `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#213203](https://github.com/openclaw/openclaw/issues/213203) [Bug]: Automation into a chat whose worktree was removed fails with "ENOENT: no such file or directory, realpath" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213192](https://github.com/openclaw/openclaw/issues/213192) A saved teammate mention can miss the recipient’s inbox when another turn settles `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213193](https://github.com/openclaw/openclaw/issues/213193) Claude CLI turn costs omit work done by an internal Agent child `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213171](https://github.com/openclaw/openclaw/issues/213171) A Claude CLI child loses a screenshot sent during a resumed parent turn when the child starts in a different directory `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213113](https://github.com/openclaw/openclaw/issues/213113) [Bug]: Responses full-history replay rewrites a valid call_id when only the item ID is noncanonical `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213118](https://github.com/openclaw/openclaw/issues/213118) Local Git plugin installs try the parent directory when the checkout is under @scope `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213135](https://github.com/openclaw/openclaw/issues/213135) OpenClaw ID nodes cannot reconnect using a managed proxy when TMPDIR contains a space or # `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213159](https://github.com/openclaw/openclaw/issues/213159) Full reset can recreate its own logs and report that another command interrupted it `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#213178](https://github.com/openclaw/openclaw/issues/213178) [Bug]: Background-run notices truncate names and output on half-characters and store broken glyphs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213172](https://github.com/openclaw/openclaw/issues/213172) Session model selection via sessions.patch is always strict: no way to keep configured fallbacks `P2` `impact:auth-provider` 💬1
- [#213122](https://github.com/openclaw/openclaw/issues/213122) macOS: gateway restart leaves a stopped Gateway offline after its unpinned Node is removed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213140](https://github.com/openclaw/openclaw/issues/213140) [Feature]: Treat pure HEARTBEAT_OK as silent in agent-run terminal replies for legacy automation compatibility `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#213069](https://github.com/openclaw/openclaw/issues/213069) First worker chat reply can take a minute after a Gateway restart `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213134](https://github.com/openclaw/openclaw/issues/213134) [Bug]: lean shared-worker-host kills unrelated in-flight turns when a >10s synchronous SQLite read delays a sibling endpoint stop ack `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213137](https://github.com/openclaw/openclaw/issues/213137) main: core test typecheck fails in github-shared-publication-read.test.ts after bumpAgentRunIndexVersion signature change `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213087](https://github.com/openclaw/openclaw/issues/213087) An unrelated run-list refresh can cancel GitHub publication before it gets a request ID `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213105](https://github.com/openclaw/openclaw/issues/213105) Sandbox prune retries removal forever for docker registry entries when Docker is absent; no supported way to retire them `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#213108](https://github.com/openclaw/openclaw/issues/213108) [Feature]: Let before_tool_call govern native tool calls of a paired-node Claude CLI run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#213021](https://github.com/openclaw/openclaw/issues/213021) macOS: gateway start leaves a stopped Gateway offline after its unpinned Node is removed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213073](https://github.com/openclaw/openclaw/issues/213073) Enabling a one-shot automation after fixing its webhook leaves it with no next run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213029](https://github.com/openclaw/openclaw/issues/213029) Chat metadata can fail when a model credential changes during command discovery `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#212973](https://github.com/openclaw/openclaw/issues/212973) Doctor needs a second run to finish repairing legacy Codex OAuth setups `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213081](https://github.com/openclaw/openclaw/issues/213081) Feature: per-thinking-mode sampling parameters (temperature/top_k) for the same model `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#213036](https://github.com/openclaw/openclaw/issues/213036) The retrying-requester restart test fails on a history read it does not use `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213057](https://github.com/openclaw/openclaw/issues/213057) [Feature]: Support Microsoft Foundry Local models/providers `enhancement` `P3` 💬1
- [#212961](https://github.com/openclaw/openclaw/issues/212961) Nested Gateway restart test intermittently loses the stopped requester's run ID `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#212970](https://github.com/openclaw/openclaw/issues/212970) PostgreSQL chat search finds a late filename but previews the first log line `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212945](https://github.com/openclaw/openclaw/issues/212945) A child reading a finished command’s log cancels the parent chat’s completion `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213038](https://github.com/openclaw/openclaw/issues/213038) [Bug]: Qwen finds the reminder tool but retries malformed adds until the turn times out `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#213004](https://github.com/openclaw/openclaw/issues/213004) Re-enabling a failed one-shot after three hours drops its fresh chat reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213020](https://github.com/openclaw/openclaw/issues/213020) [Feature]: Plugin runtime API to describe, abort and reset other sessions, and the sender in before_dispatch `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#213028](https://github.com/openclaw/openclaw/issues/213028) [Bug]: agent exec exits 0 when a tool call fails but the turn completes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213026](https://github.com/openclaw/openclaw/issues/213026) [Bug]: video_generate action=list advertises image-to-video for OpenRouter models that refuse a reference image `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212975](https://github.com/openclaw/openclaw/issues/212975) [Bug]: view_image sends photos to the Ollama chat server when a generic media entry comes first `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212989](https://github.com/openclaw/openclaw/issues/212989) [Bug]: Main CI rejects the Knowledge vault reader’s filesystem imports `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212977](https://github.com/openclaw/openclaw/issues/212977) QA Smoke profile 3/6: a replayed delivery receipt hides the next subagent request `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212986](https://github.com/openclaw/openclaw/issues/212986) [Bug]: Steered input retained as follow-up after a pre-handoff failure has no recorded admission `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212891](https://github.com/openclaw/openclaw/issues/212891) [Bug]: Zalo polling mode: /stop during a running turn is only seen after the turn ends `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212923](https://github.com/openclaw/openclaw/issues/212923) Chat Find leaves its only match off-screen when older messages arrive late `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212918](https://github.com/openclaw/openclaw/issues/212918) Home, End and arrow keys stay in application mode after a full terminal reset `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212906](https://github.com/openclaw/openclaw/issues/212906) [Bug]: status --all warns about "missing skills" on a node-only host with no workspace directory `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212937](https://github.com/openclaw/openclaw/issues/212937) ACP editor can finish with only “Reading” after reconnecting mid-narration `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212927](https://github.com/openclaw/openclaw/issues/212927) [Bug]: Gateway TLS reload installs an expired intermediate and breaks new connections `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212914](https://github.com/openclaw/openclaw/issues/212914) [Bug]: Starting a stopped macOS Gateway turns login startup and respawn back on `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#212907](https://github.com/openclaw/openclaw/issues/212907) Six fresh-database and reader compatibility checks fail on main after agent schema 46 `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212909](https://github.com/openclaw/openclaw/issues/212909) [Bug]: Reading one blank line from a process log reports that nothing was recorded `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212913](https://github.com/openclaw/openclaw/issues/212913) Replacing an extra memory folder’s parent stops indexing workspace edits too `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#212940](https://github.com/openclaw/openclaw/issues/212940) Update failure: candidate-state-snapshot (2026.11.4) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#212895](https://github.com/openclaw/openclaw/issues/212895) Command palette repeatedly warns that search results may be incomplete on a fully indexed chat store `clawsweeper:intake:bug` 💬1
- [#212885](https://github.com/openclaw/openclaw/issues/212885) [Bug]: Kilo briefly shows no pending discovery during a catalog refresh `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212879](https://github.com/openclaw/openclaw/issues/212879) Enabling an overdue one-shot runs the command again after Disable stopped a manual run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212861](https://github.com/openclaw/openclaw/issues/212861) [Bug]: Replying under compact progress in a Slack group DM starts another session and loses the thread parent `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#212872](https://github.com/openclaw/openclaw/issues/212872) web_fetch text mode breaks Python indentation when a string contains three backticks `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212888](https://github.com/openclaw/openclaw/issues/212888) web_fetch TLS 握手失败：fake-IP 路由器环境下 Node.js ERR_SSL_BAD_ECPOINT `P2` `impact:other` 💬1
- [#212856](https://github.com/openclaw/openclaw/issues/212856) Ollama image description returns 401 when a separate vision server uses request.headers `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212881](https://github.com/openclaw/openclaw/issues/212881) [Bug]: Reviewer-deferred exec approval cards omit Allow always despite allowedDecisions (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#212880](https://github.com/openclaw/openclaw/issues/212880) [Bug]: Hand-authored argPattern allowlist entry never matches for node-host exec on darwin (2026.12.1) `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#212867](https://github.com/openclaw/openclaw/issues/212867) Plugin dock context should attach to the next message, not stay on every message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#213723](https://github.com/openclaw/openclaw/issues/213723) [Bug]: Native CLI account-history test times out waiting for the first accepted chat turn
- [#213722](https://github.com/openclaw/openclaw/issues/213722) [Bug]: Model-worker recovery test times out on its verification turn after catalog recovery
- [#213721](https://github.com/openclaw/openclaw/issues/213721) [Bug]: Bun exec watchdog can lose the service-preparation phase from the retained stop diagnostic
- [#213720](https://github.com/openclaw/openclaw/issues/213720) [Bug]: Subagent turnover test reads history before the requester reset finishes
- [#213291](https://github.com/openclaw/openclaw/issues/213291) Withdrawn

#### 🔒 Closed Issues
- [#101188](https://github.com/openclaw/openclaw/issues/101188) [Bug]: Google vertex is now called Google Enterprise AI
- [#149239](https://github.com/openclaw/openclaw/issues/149239) [Bug]: `session placement turn settlement is closed` abort is fed into the model-fallback loop (every candidate "fails" in <20 ms) and the displacing inbound message never gets its own run (2026.9.4)
- [#211953](https://github.com/openclaw/openclaw/issues/211953) [Bug]: Android: enabling Forward Notifications forwards all apps by default (empty Blocklist), contrary to the "selected alerts" label
- [#213530](https://github.com/openclaw/openclaw/issues/213530) [Bug]: Codex tool-output image duplicates an explicit attachment in one WebChat reply
- [#171373](https://github.com/openclaw/openclaw/issues/171373) OpenClaw gateway blocked by Session SQLite migration conflicts
- [#213175](https://github.com/openclaw/openclaw/issues/213175) [Bug]: web_search disappears from the current turn's tool list after switching tools.web.search.provider at runtime
- [#194634](https://github.com/openclaw/openclaw/issues/194634) Upgrade managed local memory embeddings to EmbeddingGemma 2
- [#210838](https://github.com/openclaw/openclaw/issues/210838) [Bug]: Doctor skips legacy session-entry rows in agent DBs it upgrades in the same run (2026.9.x -> 2026.11.13 / 2026.12.1 cannot complete)
- [#213156](https://github.com/openclaw/openclaw/issues/213156) [Bug]: Subagent completion to a recovered requester is tool-less on every CLI backend except claude-cli (resolveCompletionToolPolicy checks provider id, not capability)
- [#213288](https://github.com/openclaw/openclaw/issues/213288) Superseded ended sessions_yield row (delivery pending) holds a maxChildrenPerAgent slot indefinitely; unreachable by cancel/abort
- [#213486](https://github.com/openclaw/openclaw/issues/213486) proxy_attribution_required 403 gives no hint that loopback (or trustedProxies) is the answer
- [#213238](https://github.com/openclaw/openclaw/issues/213238) [Bug]: tools.gatewayPolicy cannot allow the built-in presence tool; listing it makes every agent turn fail before reply
- [#213126](https://github.com/openclaw/openclaw/issues/213126) [Bug]: Results from ACP helpers come back with no tools, so the agent can't act on them
- [#213133](https://github.com/openclaw/openclaw/issues/213133) [Bug]: session-archive-pruning reads ~70 MB of archive_blob overflow pages per pass even when 0 rows have expired
- [#211870](https://github.com/openclaw/openclaw/issues/211870) Session dispatch fails when bundled skill trees are hardlinked (npm install layout)
- [#199071](https://github.com/openclaw/openclaw/issues/199071) [Bug]: Gateway SSH tunnels retain diagnostics throughout the connection
- [#210726](https://github.com/openclaw/openclaw/issues/210726) sessions.describe can omit the first local placement after a store refresh
- [#213358](https://github.com/openclaw/openclaw/issues/213358) [Bug]: Safe restart leaves a legacy Windows Gateway offline when its temp path contains a space
- [#212660](https://github.com/openclaw/openclaw/issues/212660) [Bug]: Commands fail before they start on portable cloud workers
- [#153128](https://github.com/openclaw/openclaw/issues/153128) WebUI: restoring a long draft with Down leaves the caret outside the visible field
- [#212203](https://github.com/openclaw/openclaw/issues/212203) [Feature]: Let operators disable the Gateway node subsystem and omit node-only agent tools
- [#212216](https://github.com/openclaw/openclaw/issues/212216) [Feature]: Add a Gateway-wide opt-out for app preview portals
- [#212217](https://github.com/openclaw/openclaw/issues/212217) [Feature]: Let operators turn off agent presence queries without disabling Gateway connection tracking
- [#212201](https://github.com/openclaw/openclaw/issues/212201) [Feature]: Let operators turn off the Gateway GitHub integration without a tool deny policy
- [#212232](https://github.com/openclaw/openclaw/issues/212232) [Bug]: Gateway package update ignores npm on PATH and fails with ENOENT on NixOS
- [#212721](https://github.com/openclaw/openclaw/issues/212721) [Bug]: ClawRouter catalog refresh updates the picker but leaves chat turns using stale model availability
- [#213659](https://github.com/openclaw/openclaw/issues/213659) Phone chat sheet: expand button shows the desktop side-panel icon
- [#213675](https://github.com/openclaw/openclaw/issues/213675) A Claude CLI child forked from Codex misses the screenshot in the spawning message
- [#213649](https://github.com/openclaw/openclaw/issues/213649) Pinning Deepgram’s default transcription model ignores the configured base URL
- [#213603](https://github.com/openclaw/openclaw/issues/213603) Forked Claude child cannot retry after Claude rejects its saved checkpoint
- [#213674](https://github.com/openclaw/openclaw/issues/213674) Control UI chat turns a display equation into a heading when = is on its own line
- [#213600](https://github.com/openclaw/openclaw/issues/213600) Crabbox rejects long inline shell commands as filenames
- [#213637](https://github.com/openclaw/openclaw/issues/213637) Wear OS: refreshing a chat after a missed send failure leaves the composer blocked
- [#213647](https://github.com/openclaw/openclaw/issues/213647) Config-reload package smoke can fail before the gateway finishes startup
- [#213581](https://github.com/openclaw/openclaw/issues/213581) Codex image generation skips the model configured on the selected agent
- [#213642](https://github.com/openclaw/openclaw/issues/213642) Memory forget leaves selected session quotes in dreaming reports
- [#212358](https://github.com/openclaw/openclaw/issues/212358) Switching an npm install to dev reports failure after the new Gateway migrates its data
- [#213483](https://github.com/openclaw/openclaw/issues/213483) ACP can finish a partial reply after reconnecting before a tool starts
- [#213625](https://github.com/openclaw/openclaw/issues/213625) LAN pairing QR codes point to the saved port when the Gateway is running on a different port
- [#213597](https://github.com/openclaw/openclaw/issues/213597) Control UI stays on pairing after approval if the waiting connection silently dies
- [#213519](https://github.com/openclaw/openclaw/issues/213519) [Bug]: Image description fails before reaching Ollama when the vision header uses an env SecretRef
- [#211582](https://github.com/openclaw/openclaw/issues/211582) [Bug]: One failed model listing empties the discovered vLLM model list until the next successful refresh
- [#213583](https://github.com/openclaw/openclaw/issues/213583) Cursor plugins using the default commands/ folder install without their slash commands
- [#213534](https://github.com/openclaw/openclaw/issues/213534) iOS Settings upgrade-banner test stalls on a cold simulator
- [#204113](https://github.com/openclaw/openclaw/issues/204113) WhatsApp setup in the Control UI takes 13 terminal-style screens and the scan isn't picked up on its own
- [#213580](https://github.com/openclaw/openclaw/issues/213580) Discord posts a queued answer in the parent channel instead of the thread it just created
- [#213555](https://github.com/openclaw/openclaw/issues/213555) [Bug]: Dreaming ingests session-memory header lines (Session Key, Session ID, Source), so REM themes become the user’s timezone
- [#213588](https://github.com/openclaw/openclaw/issues/213588) WhatsApp repeats already-read group messages as fresh history on queued mentions
- [#212524](https://github.com/openclaw/openclaw/issues/212524) Automations: offer to run a recurring agent job as a script when a script would make the same choices
- [#213435](https://github.com/openclaw/openclaw/issues/213435) OpenAI image generation offers two models the Images API rejects
- [#213535](https://github.com/openclaw/openclaw/issues/213535) Chat Find leaves a wide table at the matched column after Escape
- [#213575](https://github.com/openclaw/openclaw/issues/213575) Qwen CLI parent loses its tools after a paused private child resumes and finishes
- [#213405](https://github.com/openclaw/openclaw/issues/213405) [Bug]: macOS app aborts when a chat reply contains a video (SwiftUI VideoPlayer on macOS 27.2)
- [#213525](https://github.com/openclaw/openclaw/issues/213525) Wear OS won’t send the next message after missing an early Stop from another client
- [#213228](https://github.com/openclaw/openclaw/issues/213228) [Bug]: exec mode auto: reviewer denies routine commands because of GitHub env variables that OpenClaw sets itself
- [#213526](https://github.com/openclaw/openclaw/issues/213526) A deferred system notice waits for a closed one-shot even when another reminder runs first
- [#213459](https://github.com/openclaw/openclaw/issues/213459) [Bug]: A long TMPDIR prevents an OpenClaw ID node from reconnecting on Linux
- [#213538](https://github.com/openclaw/openclaw/issues/213538) [Bug]: Claude CLI drops the answer written before sessions_yield
- [#213501](https://github.com/openclaw/openclaw/issues/213501) Installer selects stable with --beta when npm JSON output is enabled
- [#213506](https://github.com/openclaw/openclaw/issues/213506) [Bug]: Control UI update toast jumps left after closing Details and blocks navigation
- [#213460](https://github.com/openclaw/openclaw/issues/213460) macOS: gateway start keeps a deleted nvm entrypoint when Homebrew Node survives
- [#213320](https://github.com/openclaw/openclaw/issues/213320) macOS Debug keeps showing Gateway startup failure after the Gateway becomes ready
- [#213458](https://github.com/openclaw/openclaw/issues/213458) Beta plugin update check says an exact ClawHub pin is up to date when latest is newer
- [#213439](https://github.com/openclaw/openclaw/issues/213439) Gateway can refuse to delete a stopped session while a CLI timeout notification unwinds
- [#213451](https://github.com/openclaw/openclaw/issues/213451) Chat Find leaves the end of a phrase offscreen in wide tables
- [#213447](https://github.com/openclaw/openclaw/issues/213447) Slack deletes a replied-to preview when the reply arrives during a file upload
- [#213473](https://github.com/openclaw/openclaw/issues/213473) `openclaw update` aborts on large state trees: state-capture SQLite probe exceeds a hard 10s cap
- [#212452](https://github.com/openclaw/openclaw/issues/212452) [Bug]: Oversized saved tool arguments block every reply in an existing chat
- [#213450](https://github.com/openclaw/openclaw/issues/213450) Android queues two expired chat messages in reverse order after retry
- [#213132](https://github.com/openclaw/openclaw/issues/213132) [Bug]: A visible /btw answer disappears when the terminal reconnects to the same session
- [#211961](https://github.com/openclaw/openclaw/issues/211961) Transcript projection counter drift breaks every turn with "Active transcript bounded message page is incomplete" (2026.11.10)
- [#213394](https://github.com/openclaw/openclaw/issues/213394) [Bug]: A deferred system notice misses the runnable daily reminder when active hours use another time zone
- [#211364](https://github.com/openclaw/openclaw/issues/211364) Closing input after a partial line leaves Unix terminal commands waiting
- [#213407](https://github.com/openclaw/openclaw/issues/213407) [Bug]: Ollama view_image sends images to the chat server when a timeout-only model entry comes first
- [#206595](https://github.com/openclaw/openclaw/issues/206595) [Bug]: [event-loop] main-thread stall reported by task "scheduler:worker-placements" (~300–360 ms blocks)
- [#213395](https://github.com/openclaw/openclaw/issues/213395) Slack group DM: a reply under my original request misses the running task when reply threading is off
- [#206820](https://github.com/openclaw/openclaw/issues/206820) [Bug]: Container worker rejects auto-resolved host NODE_EXTRA_CA_CERTS
- [#200673](https://github.com/openclaw/openclaw/issues/200673) Bug: concurrent worker portal requests fail during attachment activity updates
- [#203038](https://github.com/openclaw/openclaw/issues/203038) Codex bridge requests code mode for models without catalog metadata, which breaks vLLM/LiteLLM endpoints
- [#213344](https://github.com/openclaw/openclaw/issues/213344) Chat Find leaves matches in the last column of a wide table offscreen
- [#213259](https://github.com/openclaw/openclaw/issues/213259) Control UI: two different chat links show the same name when a saved conversation reloads
- [#213290](https://github.com/openclaw/openclaw/issues/213290) Slack deletes the partial preview I replied to after delivering a file
- [#213297](https://github.com/openclaw/openclaw/issues/213297) Once watcher runs its command twice after changing the interval and display name together
- [#212223](https://github.com/openclaw/openclaw/issues/212223) [Bug]: PostgreSQL transcript search misses Cyrillic case variants under LC_CTYPE=C
- [#213237](https://github.com/openclaw/openclaw/issues/213237) [Bug]: Reconnecting the TUI can send a main-chat draft to the remembered chat
- [#213177](https://github.com/openclaw/openclaw/issues/213177) `openclaw gateway start` can fail without saying why
- [#213279](https://github.com/openclaw/openclaw/issues/213279) [Bug]: Gateway TLS reload serves a renewed intermediate certificate before it is valid
- [#212638](https://github.com/openclaw/openclaw/issues/212638) [Feature]: Let plugins keep their most-used tools loaded when Tool Search defers the rest
- [#213264](https://github.com/openclaw/openclaw/issues/213264) Browser uploads to a paired node time out after 20 seconds despite a longer timeout
- [#212993](https://github.com/openclaw/openclaw/issues/212993) Slack group DM: a correction in the bot’s reply thread misses the running task
- [#213251](https://github.com/openclaw/openclaw/issues/213251) [Bug]: 2026.12.3: automations running as agent B with a sourceConversation in agent A fail admission
- [#213032](https://github.com/openclaw/openclaw/issues/213032) Chat Find leaves matching text offscreen in an unwrapped code block
- [#213204](https://github.com/openclaw/openclaw/issues/213204) Agent settings asks to save again after a reconnected avatar edit succeeds
- [#212997](https://github.com/openclaw/openclaw/issues/212997) Collect mode sometimes combines follow-ups that should run separately
- [#213085](https://github.com/openclaw/openclaw/issues/213085) Publishing a fast-forward reports no reason when Git cannot lock the remote branch
- [#213035](https://github.com/openclaw/openclaw/issues/213035) TUI: the first prompt typed after /new reappears in the previous chat
- [#212690](https://github.com/openclaw/openclaw/issues/212690) Disabling a skill for one chat still offers and expands it in that chat
- [#212944](https://github.com/openclaw/openclaw/issues/212944) Wear OS refuses the next message when history resync covers a silent reply’s final event
- [#212878](https://github.com/openclaw/openclaw/issues/212878) Linux Quick Chat stays “Interrupted” after a request finishes silently while disconnected
- [#213246](https://github.com/openclaw/openclaw/issues/213246) [Bug]: Correcting a rejected automation time cannot reuse the original plan slot
- [#213191](https://github.com/openclaw/openclaw/issues/213191) ChatGPT image generation skips a known fallback model when its provider prefix is omitted
- [#213240](https://github.com/openclaw/openclaw/issues/213240) Parent drops its waiting reply while a child waits for a background command
- [#213223](https://github.com/openclaw/openclaw/issues/213223) macOS: gateway start keeps the deleted OpenClaw package after switching nvm versions
- [#213222](https://github.com/openclaw/openclaw/issues/213222) Installing a local Git plugin at a tag containing @ targets the wrong repository
- [#213200](https://github.com/openclaw/openclaw/issues/213200) Saving a new polling interval in Control UI can run a once watcher twice
- [#213214](https://github.com/openclaw/openclaw/issues/213214) Codex shutdown on Linux can leave a detached command running while waiting for the launcher to stop
- [#213186](https://github.com/openclaw/openclaw/issues/213186) [Bug]: Waiting chat asks to start again after a Gateway restart even though its child result arrives
- [#213164](https://github.com/openclaw/openclaw/issues/213164) Windows: the packaged handoff helper reports a parent change when it cannot read the creation time
- [#207970](https://github.com/openclaw/openclaw/issues/207970) Claude CLI: usage of the model call that follows a final message-tool send is lost when the host ends the turn
- [#213114](https://github.com/openclaw/openclaw/issues/213114) web_fetch returns raw PDF data after a redirect loses the filename
- [#213192](https://github.com/openclaw/openclaw/issues/213192) A saved teammate mention can miss the recipient’s inbox when another turn settles
- [#213171](https://github.com/openclaw/openclaw/issues/213171) A Claude CLI child loses a screenshot sent during a resumed parent turn when the child starts in a different directory
- [#213113](https://github.com/openclaw/openclaw/issues/213113) [Bug]: Responses full-history replay rewrites a valid call_id when only the item ID is noncanonical
- [#213118](https://github.com/openclaw/openclaw/issues/213118) Local Git plugin installs try the parent directory when the checkout is under @scope
- [#213135](https://github.com/openclaw/openclaw/issues/213135) OpenClaw ID nodes cannot reconnect using a managed proxy when TMPDIR contains a space or #
- [#213159](https://github.com/openclaw/openclaw/issues/213159) Full reset can recreate its own logs and report that another command interrupted it
- [#213172](https://github.com/openclaw/openclaw/issues/213172) Session model selection via sessions.patch is always strict: no way to keep configured fallbacks
- [#213122](https://github.com/openclaw/openclaw/issues/213122) macOS: gateway restart leaves a stopped Gateway offline after its unpinned Node is removed
- [#213069](https://github.com/openclaw/openclaw/issues/213069) First worker chat reply can take a minute after a Gateway restart
- [#213087](https://github.com/openclaw/openclaw/issues/213087) An unrelated run-list refresh can cancel GitHub publication before it gets a request ID
- [#213021](https://github.com/openclaw/openclaw/issues/213021) macOS: gateway start leaves a stopped Gateway offline after its unpinned Node is removed
- [#212819](https://github.com/openclaw/openclaw/issues/212819) Home and End do not navigate less in a screen-256color PTY
- [#213073](https://github.com/openclaw/openclaw/issues/213073) Enabling a one-shot automation after fixing its webhook leaves it with no next run
- [#213029](https://github.com/openclaw/openclaw/issues/213029) Chat metadata can fail when a model credential changes during command discovery
- [#212973](https://github.com/openclaw/openclaw/issues/212973) Doctor needs a second run to finish repairing legacy Codex OAuth setups
- [#211979](https://github.com/openclaw/openclaw/issues/211979) Reference another session by dropping it into the chat composer
- [#213036](https://github.com/openclaw/openclaw/issues/213036) The retrying-requester restart test fails on a history read it does not use
- [#212961](https://github.com/openclaw/openclaw/issues/212961) Nested Gateway restart test intermittently loses the stopped requester's run ID
- [#212970](https://github.com/openclaw/openclaw/issues/212970) PostgreSQL chat search finds a late filename but previews the first log line
- [#212945](https://github.com/openclaw/openclaw/issues/212945) A child reading a finished command’s log cancels the parent chat’s completion
- [#213004](https://github.com/openclaw/openclaw/issues/213004) Re-enabling a failed one-shot after three hours drops its fresh chat reply
- [#212975](https://github.com/openclaw/openclaw/issues/212975) [Bug]: view_image sends photos to the Ollama chat server when a generic media entry comes first
- [#205764](https://github.com/openclaw/openclaw/issues/205764) [Bug]: Queued CLI agent run loses plugin tools after a plugin reload (main only)
- [#212989](https://github.com/openclaw/openclaw/issues/212989) [Bug]: Main CI rejects the Knowledge vault reader’s filesystem imports
- [#212977](https://github.com/openclaw/openclaw/issues/212977) QA Smoke profile 3/6: a replayed delivery receipt hides the next subagent request
- [#212846](https://github.com/openclaw/openclaw/issues/212846) Image attachment QA passes when the top and bottom colors are reversed
- [#212891](https://github.com/openclaw/openclaw/issues/212891) [Bug]: Zalo polling mode: /stop during a running turn is only seen after the turn ends
- [#212923](https://github.com/openclaw/openclaw/issues/212923) Chat Find leaves its only match off-screen when older messages arrive late
- [#212918](https://github.com/openclaw/openclaw/issues/212918) Home, End and arrow keys stay in application mode after a full terminal reset
- [#212906](https://github.com/openclaw/openclaw/issues/212906) [Bug]: status --all warns about "missing skills" on a node-only host with no workspace directory
- [#212937](https://github.com/openclaw/openclaw/issues/212937) ACP editor can finish with only “Reading” after reconnecting mid-narration
- [#212927](https://github.com/openclaw/openclaw/issues/212927) [Bug]: Gateway TLS reload installs an expired intermediate and breaks new connections
- [#212914](https://github.com/openclaw/openclaw/issues/212914) [Bug]: Starting a stopped macOS Gateway turns login startup and respawn back on
- [#212907](https://github.com/openclaw/openclaw/issues/212907) Six fresh-database and reader compatibility checks fail on main after agent schema 46
- [#212909](https://github.com/openclaw/openclaw/issues/212909) [Bug]: Reading one blank line from a process log reports that nothing was recorded
- [#212913](https://github.com/openclaw/openclaw/issues/212913) Replacing an extra memory folder’s parent stops indexing workspace edits too
- [#205705](https://github.com/openclaw/openclaw/issues/205705) [Bug]: Subagent fails with "empty reply" after its background command ends
- [#212849](https://github.com/openclaw/openclaw/issues/212849) Opening an off-page pinned Dashboard changes the address but leaves the new-session screen visible
- [#212895](https://github.com/openclaw/openclaw/issues/212895) Command palette repeatedly warns that search results may be incomplete on a fully indexed chat store
- [#212885](https://github.com/openclaw/openclaw/issues/212885) [Bug]: Kilo briefly shows no pending discovery during a catalog refresh
- [#212750](https://github.com/openclaw/openclaw/issues/212750) web_fetch saves only the beginning of a PDF when Firecrawl extracts it
- [#212879](https://github.com/openclaw/openclaw/issues/212879) Enabling an overdue one-shot runs the command again after Disable stopped a manual run
- [#212572](https://github.com/openclaw/openclaw/issues/212572) Git installer reports success for the wrong commit when the checkout has local changes
- [#212815](https://github.com/openclaw/openclaw/issues/212815) Deleting the last agent that selects Codex can leave its sessions unpurged
- [#212831](https://github.com/openclaw/openclaw/issues/212831) Offline memory indexing misses the OpenAI account saved by fresh onboarding
- [#212861](https://github.com/openclaw/openclaw/issues/212861) [Bug]: Replying under compact progress in a Slack group DM starts another session and loses the thread parent
- [#212872](https://github.com/openclaw/openclaw/issues/212872) web_fetch text mode breaks Python indentation when a string contains three backticks
- [#212778](https://github.com/openclaw/openclaw/issues/212778) [Bug]: Browser Back silently discards unsaved role edits
- [#207659](https://github.com/openclaw/openclaw/issues/207659) [Bug]: Beta channel downgrades official ClawHub plugins to an older beta build
- [#212856](https://github.com/openclaw/openclaw/issues/212856) Ollama image description returns 401 when a separate vision server uses request.headers
- [#212753](https://github.com/openclaw/openclaw/issues/212753) Gateway: /tools/invoke executes tools before plugins register, bypassing before_tool_call for ~2 s after startup
- [#212852](https://github.com/openclaw/openclaw/issues/212852) Paired Linux nodes disconnect after 30 seconds even with a 60-second Gateway handshake timeout
- [#212821](https://github.com/openclaw/openclaw/issues/212821) [Bug]: llama.cpp existing-server setup: the served model is missing from `models list` and the model picker, though chat uses it
- [#212827](https://github.com/openclaw/openclaw/issues/212827) Enabled Cursor bundle commands are missing from the chat slash menu
- [#212826](https://github.com/openclaw/openclaw/issues/212826) Usage shows $0.00/min for a model with no known price
- [#212720](https://github.com/openclaw/openclaw/issues/212720) Upgrading from 2026.9.9 fails when Doctor cannot get exclusive access to the state database
- [#212832](https://github.com/openclaw/openclaw/issues/212832) Fresh Claude CLI child receives the steering message but not its screenshot
- [#209883](https://github.com/openclaw/openclaw/issues/209883) Bump cross-spawn to 7.1.x for GHSA-ghv9-86vm-4v8m (critical)
- [#213291](https://github.com/openclaw/openclaw/issues/213291) Withdrawn

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 268,577 · **Open issues:** 54,348 · **Last push:** <1h ago

On December 6, 2026, there were no new releases for Hermes Agent; however, several important changes were merged into the codebase. Notable improvements include the introduction of a last-screengrab preview and a new routine feature added to the Bot Overview, alongside a redesign of the Agent page that enhances user interaction. Additionally, several fixes were made to enhance desktop usability, such as aligning plugin icons in the navigation rail and improving performance through a durable composer status stack. A hot new issue arose regarding the Redactor incorrectly masking PostgreSQL authentication configurations, highlighting ongoing concerns about configuration correctness.

#### ✅ Merged PRs
- [#164837](https://github.com/NousResearch/hermes-agent/pull/164837) fix(webapp): show configured local models in browser pickers
- [#164834](https://github.com/NousResearch/hermes-agent/pull/164834) fix(desktop): hide Plans back arrow on direct Portal entry (HADESK-424)
- [#164828](https://github.com/NousResearch/hermes-agent/pull/164828) fix(desktop): align global nav plugin icons with core rail axis (HADESK-438)
- [#164684](https://github.com/NousResearch/hermes-agent/pull/164684) perf(desktop): seed durable composer status stack and dispatch click-time transcript prefetch
- [#164805](https://github.com/NousResearch/hermes-agent/pull/164805) feat(desktop): add last-screengrab preview and + New routine to Bot Overview (HADESK-442)
- [#164498](https://github.com/NousResearch/hermes-agent/pull/164498) feat(desktop): redesign Agent page Overview, choice sheets, save-on-change collections, and Chats Select mode
- [#164507](https://github.com/NousResearch/hermes-agent/pull/164507) fix(desktop): polish Portal sidebar search close, filtered counts, hidden machine headers, and wing toggle
- [#164775](https://github.com/NousResearch/hermes-agent/pull/164775) fix(mcp): fix streamable HTTP crash-reconnect races and parked-tool revival
- [#164763](https://github.com/NousResearch/hermes-agent/pull/164763) feat(desktop): animate Portal sidebar device/agent disclosures and crossfade chat selection
- [#164762](https://github.com/NousResearch/hermes-agent/pull/164762) feat(desktop): replace Settings popover with full-page /settings drill-down home and breadcrumb

#### 🐛 New Issues
- [#164797](https://github.com/NousResearch/hermes-agent/issues/164797) Redactor incorrectly masks non-secret PostgreSQL authentication method configuration `type/bug` `comp/agent` `P2` 💬2
- [#164760](https://github.com/NousResearch/hermes-agent/issues/164760) A stale absolute CLI override (process_command_env_vars, e.g. CLAUDE_SUBSCRIPTION_DIRECTSDK_COMMAND) hard-fails every external-process turn instead of falling back to PATH `type/bug` `comp/cli` `area/auth` `area/config` 💬2
- [#164776](https://github.com/NousResearch/hermes-agent/issues/164776) [Bug]: approval.pending waits on the agent build on the ws serial lane: a slow build blocks session.create and every later control from that client `type/bug` `comp/gateway` `P2` `area/sessions` 💬1
- [#164719](https://github.com/NousResearch/hermes-agent/issues/164719) [Bug]: Desktop (redesign) - Plugin icons in the collapsed nav rail sit off-centre, left of the core icons `type/bug` `P3` `comp/desktop` 💬1
- [#164399](https://github.com/NousResearch/hermes-agent/issues/164399) [Bug]: Desktop redesigned composer paints its placeholder over live IME preedit text `type/bug` `P2` `comp/desktop` `desktop/chat` 💬1
- [#164823](https://github.com/NousResearch/hermes-agent/issues/164823) [Bug]: v56 -> v57 config migration corrupts config.yaml (stray `{}` at column 1) when deleting sole key under commented `delegation:` `type/bug` `comp/cli` `area/config` `P2` 💬1
- [#164782](https://github.com/NousResearch/hermes-agent/issues/164782) [Bug]: `hermes plugins install`: "Enable '<name>' now? [y/N]" does not say that a model provider plugin is active anyway `type/bug` `comp/cli` `comp/plugins` `P3` 💬1
- [#164787](https://github.com/NousResearch/hermes-agent/issues/164787) [Bug]: local faster-whisper reports a silent capture as an empty success (no no_speech, nothing above INFO) `type/bug` `tool/tts` `P2` 💬1
- [#164494](https://github.com/NousResearch/hermes-agent/issues/164494) Tracking: dashboard/serve chats run in the gateway by default (#164247) — post-merge regressions `type/bug` `comp/cli` `comp/gateway` `P2`
- [#164827](https://github.com/NousResearch/hermes-agent/issues/164827) [Bug]: settings-only providers.custom.models.<id> block makes /resume heal provider "custom" to "custom:custom" (Unknown provider) `type/bug` `comp/cli` `area/config` `P3`
- [#164826](https://github.com/NousResearch/hermes-agent/issues/164826) [Bug]: An HTTP 400 on an inline base64 image turn is retried 3x unchanged and never falls back to textual image descriptions `type/bug` `comp/agent` `P2` `provider/other`
- [#164825](https://github.com/NousResearch/hermes-agent/issues/164825) [Feature]: Per-profile provider display names (display.provider_labels) `type/feature` `comp/cli` `provider/openai` `area/config`
- [#164817](https://github.com/NousResearch/hermes-agent/issues/164817) Hermes Agent MCP is listed on MCP ServerList `P3`
- [#164816](https://github.com/NousResearch/hermes-agent/issues/164816) [Feature]: Desktop "Waiting on you" inbox for all pending questions, without the short clarify timeout `type/feature` `P3` `comp/desktop` `area/profiles`
- [#164791](https://github.com/NousResearch/hermes-agent/issues/164791) browser_vault enter_code: Desktop code card is answered, but the tool returns prompt_unavailable; filled split-OTP boxes are also ignored by React `type/bug` `comp/tools` `tool/browser` `area/auth`
- [#164786](https://github.com/NousResearch/hermes-agent/issues/164786) feat(gateway): a working folder for hosted Group Chats (groups.context workspace) `type/feature` `comp/gateway` `tool/terminal` `tool/memory`
- [#164784](https://github.com/NousResearch/hermes-agent/issues/164784) tool_search: cached MCP schemas bypass deferral before registry registration `type/perf` `comp/tools` `tool/mcp` `P2`
- [#164783](https://github.com/NousResearch/hermes-agent/issues/164783) [Bug]: classic CLI: "press Esc to stop" during the automatic retry wait, but Esc does not stop it (Ctrl+C does) `type/bug` `comp/agent` `P2`
- [#164781](https://github.com/NousResearch/hermes-agent/issues/164781) [Bug]: classic CLI: a long answer line is broken inside words at the window edge ("wheth" / "er") `type/bug` `comp/cli` `P3` `area/streaming`
- [#164779](https://github.com/NousResearch/hermes-agent/issues/164779) [Bug]: `hermes model`: a provider row longer than the window is cut at the edge ("... model.base_url in config.y") `type/bug` `comp/cli` `P3`
- [#164778](https://github.com/NousResearch/hermes-agent/issues/164778) [Feature]: A plugin has no place to show a line after the answer (classic CLI prints it before the last line; TUI cuts it in the status bar) `type/feature` `comp/cli` `P3` `area/streaming`
- [#164780](https://github.com/NousResearch/hermes-agent/issues/164780) [Feature]: `hermes model`: "Select reasoning effort:" does not say what the levels do `type/feature` `comp/cli` `tool/file` `P3`

#### 🔒 Closed Issues
- [#103211](https://github.com/NousResearch/hermes-agent/issues/103211) MCP: a reconnect requested mid-dial tears down the session it produced, wasting the session-expired retry ("Connection closed")
- [#154265](https://github.com/NousResearch/hermes-agent/issues/154265) Kanban owner-admission race: 'unknown' admission treated as fatal, drains card failure budget
- [#162912](https://github.com/NousResearch/hermes-agent/issues/162912) [Bug]: Desktop (redesign) - portal shell ignores desktop skins; appearance plugin keys claim-fail with no consumer
- [#164377](https://github.com/NousResearch/hermes-agent/issues/164377) Desktop redesign: the back arrow on Account & Plan → Plans always goes to Overview
- [#164719](https://github.com/NousResearch/hermes-agent/issues/164719) [Bug]: Desktop (redesign) - Plugin icons in the collapsed nav rail sit off-centre, left of the core icons
- [#164823](https://github.com/NousResearch/hermes-agent/issues/164823) [Bug]: v56 -> v57 config migration corrupts config.yaml (stray `{}` at column 1) when deleting sole key under commented `delegation:`
- [#164003](https://github.com/NousResearch/hermes-agent/issues/164003) [Bug]: Desktop (redesign) — Message bubble transparency slider has no effect in the portal shell
- [#163617](https://github.com/NousResearch/hermes-agent/issues/163617) [Bug]: Desktop (redesign) - sidebar UX: search close/clear split, empty machine headings, inert Hermes badge, tall header, Agents tab resets
- [#163446](https://github.com/NousResearch/hermes-agent/issues/163446) [Bug]: Desktop (redesign) - Connections and Plugins stay two-column when narrow, cutting names to one word

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,276 · **Open issues:** 11,876 · **Last push:** <1h ago

Today saw significant progress with several important merged pull requests, including the addition of support for NVFP4 KV caching for QSA on NVIDIA architectures, as well as enhancements to the vectorizer backend with SVE128 and SVE256 support. Furthermore, the team addressed numerous bug fixes, notably preventing CUDA context creation in API server processes and resolving issues related to out-of-bounds reads in M-RoPE and deep learning operations. Among the new issues raised, a critical bug regarding DFlash was reported, which could corrupt output due to overlooked draft parameters, indicating ongoing challenges in managing complex model interactions. Overall, it was a productive day of refinements and improvements without any new releases.

#### ✅ Merged PRs
- [#71992](https://github.com/vllm-project/vllm/pull/71992) [Perf][ROCm][Qwen4Exp][3/N] No Triton JIT during serving for GDN state gather/scatter and QSA index expand
- [#72087](https://github.com/vllm-project/vllm/pull/72087) [Qwen4Exp] Support the NVFP4 KV cache for QSA on SM11x-12x
- [#50573](https://github.com/vllm-project/vllm/pull/50573) [CPU] Added SVE128 and SVE256 support to vectorizer backend.
- [#72092](https://github.com/vllm-project/vllm/pull/72092) [Refactor][Models] Remove dead code from modeling files
- [#67756](https://github.com/vllm-project/vllm/pull/67756) [Bugfix] Do not create CUDA contexts in API server processes
- [#68540](https://github.com/vllm-project/vllm/pull/68540) [KV Connector] Sync the builtin LMCache MP connector with LMCache v0.5.8
- [#71869](https://github.com/vllm-project/vllm/pull/71869) [Perf][Qwen4Exp] Add SM120 low-latency skinny GEMM plans and lm_head padding
- [#71947](https://github.com/vllm-project/vllm/pull/71947) [PP] Unify intermediate tensor specs across the model runner and transports
- [#69905](https://github.com/vllm-project/vllm/pull/69905) [Core][MRV2] Make the step output wait for the drafter on KV producers and receivers
- [#50691](https://github.com/vllm-project/vllm/pull/50691) [Bugfix] Fix DeepSeek MoE sequence-parallel layout tracking
- [#65520](https://github.com/vllm-project/vllm/pull/65520) [Model] Nemotron-3.5-Transcribe: support ReplaySSM
- [#63134](https://github.com/vllm-project/vllm/pull/63134) [Bugfix][EPLB] Share one NIXL agent per worker across elastic EP reconfigurations, enable MI355 scaling test
- [#71398](https://github.com/vllm-project/vllm/pull/71398) [ROCm][Bugfix] Stop probing Mooncake EP on ROCm and shorten optional-import warnings
- [#70926](https://github.com/vllm-project/vllm/pull/70926) [Bugfix][Hy4] Fix out-of-bounds M-RoPE read while capturing breakable CUDA graphs
- [#71941](https://github.com/vllm-project/vllm/pull/71941) [CI] Fix flaky test_add_lora on ROCm by measuring the preloaded run more than once
- [#71915](https://github.com/vllm-project/vllm/pull/71915) [Bugfix][CI] Exclude Pixtral image layout tokens from the multimodal PPL
- [#71949](https://github.com/vllm-project/vllm/pull/71949) [CI][ROCm] Spawn the HiSparse E2E tests on ROCm
- [#71851](https://github.com/vllm-project/vllm/pull/71851) [Bugfix][RL] Lift and restore extensible KV cache allocator cap in release_physical/recommit
- [#72089](https://github.com/vllm-project/vllm/pull/72089) [Perf][ROCm] RDNA3 W4A16 MoE: WMMA path for prefill
- [#67381](https://github.com/vllm-project/vllm/pull/67381) [ROCm][Muse Spark] Online fp8_per_channel dense linears on gfx950
- [#67559](https://github.com/vllm-project/vllm/pull/67559) [KV Connector] Spec-driven TP slicing for NIXL
- [#63402](https://github.com/vllm-project/vllm/pull/63402) [ROCm][Quantization] Add int8 lm_head quantization (per-channel and per-group-32) for RDNA (gfx11/gfx12)
- [#72037](https://github.com/vllm-project/vllm/pull/72037) [Bugfix][SleepMode] Allocate CPU backups with cudaHostAlloc
- [#72081](https://github.com/vllm-project/vllm/pull/72081) [Core][Mamba] Restrict prefix_cache_retention_interval to 0 or None for Mamba models
- [#71866](https://github.com/vllm-project/vllm/pull/71866) [Qwen4][XPU] Enable Qwen4 MoE
- [#67510](https://github.com/vllm-project/vllm/pull/67510) [Perf][HiSparse] Token-sharded sparse-MLA prefill under TP
- [#68387](https://github.com/vllm-project/vllm/pull/68387) [HY4 Flash] Capability 12 (DGX Spark) attention and ModelOpt NVFP4 experts
- [#71884](https://github.com/vllm-project/vllm/pull/71884) [Refactor] Remove dead code in models
- [#72079](https://github.com/vllm-project/vllm/pull/72079) [Perf][Qwen4Exp] One tile per stream and scalar injection in hc_combine_norm
- [#71809](https://github.com/vllm-project/vllm/pull/71809) [RL] Add an inproc weight transfer backend for in-process trainers
- [#70894](https://github.com/vllm-project/vllm/pull/70894) [Compile] Fix compile warning `csrc/hy_v4_ihc_kernels.cu`
- [#59909](https://github.com/vllm-project/vllm/pull/59909) [Core] Release the CUDA graph pool on sleep instead of backing it up

#### 🐛 New Issues
- [#72100](https://github.com/vllm-project/vllm/issues/72100) [Bug][Spec Decode] DFlash ignores the draft's trained block_size; num_speculative_tokens < block_size silently corrupts output `quantization` 💬5
- [#72074](https://github.com/vllm-project/vllm/issues/72074) [Bug]: Qwen4-35B-A3B NVFP4 TP2 on 2x RTX 5060 Ti 16 GB (sm_120): illegal memory access in decode warmup (qsa_select_paged_decode) `qwen` `quantization` 💬3
- [#72137](https://github.com/vllm-project/vllm/issues/72137) [Bug]: Rust frontend tokenizes oversized prompts before length check, delaying concurrent requests `rocm` `rust` 💬2
- [#72062](https://github.com/vllm-project/vllm/issues/72062) [Doc]: Add clearer OOM troubleshooting guidance for --gpu-memory-utilization and --max-model-len `documentation` 💬2
- [#72082](https://github.com/vllm-project/vllm/issues/72082) [Installation]: ppc64le image build fails without a RHEL subscription (`No package matches 'protobuf'`) 💬2
- [#72030](https://github.com/vllm-project/vllm/issues/72030) [Performance][Qwen4] Qwen4-35B-A3B (Qwen4Exp) TP=2 on 2x RTX 3090 (SM86): measured numbers + /dev/shm TP2 crash gotcha `qwen` 💬2
- [#72122](https://github.com/vllm-project/vllm/issues/72122) [Bug]: Rust frontend: concurrent multimodal requests that carry the same images stall for minutes (Python frontend: ~1 s) `multi-modality` `rust` 💬1
- [#72108](https://github.com/vllm-project/vllm/issues/72108) [Feature][Spec Decode] Record per-verify-step anchor positions for online draft co-training (Rollout Anchor Replay) 💬1
- [#72102](https://github.com/vllm-project/vllm/issues/72102) [Bug]: Offline beam search returns finish_reason=None when max_tokens is exhausted `bug` 💬1
- [#72040](https://github.com/vllm-project/vllm/issues/72040) [Feature]: Side-effect-free KV connector probe of loadable prefix tokens (peek_external_prefix_tokens) 💬1
- [#72138](https://github.com/vllm-project/vllm/issues/72138) [Feature]: Separate cap for prompt logprobs, so the KV cache sizing warmup doesn't reserve them for deployments that never request them
- [#72133](https://github.com/vllm-project/vllm/issues/72133) [Bug]: LFM2-8B-A1B fails to start with a CUDA scatter/gather assertion during graph capture `bug` `structured-output`
- [#72123](https://github.com/vllm-project/vllm/issues/72123) [RFC]: A spill guard on `BlockPool`, and a value-ranked host KV tier for hybrid models `RFC`
- [#72118](https://github.com/vllm-project/vllm/issues/72118) [Feature]: Add a security note to the Docker deployment examples `feature request`
- [#72069](https://github.com/vllm-project/vllm/issues/72069) [RFC]: Reuse vision encoder outputs across language-only LoRA adapters
- [#72053](https://github.com/vllm-project/vllm/issues/72053) [Bug]: NIXL decode instance dies with `KeyError` when a remote-prefill request arrives after an in-place `/checkpoint/prepare` `kv-connector`
- [#72032](https://github.com/vllm-project/vllm/issues/72032) [Bug]: --enable-log-requests makes every /v1/audio/transcriptions request fail with HTTP 400

### SGLang (`sgl-project/sglang`)

**Stars:** 39,447 · **Open issues:** 7,983 · **Last push:** <1h ago

On December 6, 2026, there were no new releases for SGLang, but several significant changes were merged, including the addition of retry logic for failed requests in sgl-router, and features to enhance NPU support for attention operations and cache layer-split functionality. Noteworthy fixes included resolving issues related to multimodal Gen WeightsUpdater and improving the parser's capability to load Jinja chat templates without a tokenizer. New issues emerged, notably a bug in tool_choice="required" functionality that affects legacy definitions, highlighting potential complications for grammar compilation. Overall, while it was a routine day regarding releases, the ongoing issue with tool_choice indicates a pressing concern for users leveraging legacy tool references.

#### ✅ Merged PRs
- [#52723](https://github.com/sgl-project/sglang/pull/52723) [Feat] [NPU] Engram: offload DSV4.1 tables to the memfabric acc_offload host pool(A3/A5)
- [#55699](https://github.com/sgl-project/sglang/pull/55699) [Fix] sgl-router: Skip the retry backoff with no untried worker
- [#53826](https://github.com/sgl-project/sglang/pull/53826) [Refactor] pd: Parse Mooncake and shared legacy control messages into typed structs
- [#54559](https://github.com/sgl-project/sglang/pull/54559) [Fix] [NPU] attention: Copy the packed KDA gate into contiguous memory
- [#53724](https://github.com/sgl-project/sglang/pull/53724) [Feat] [NPU] dsv4: Adapt to support the cache layer-split feature
- [#53286](https://github.com/sgl-project/sglang/pull/53286) [Fix] mem_cache: Count the multimodal and draft KV ring reservations in the KV budget hint
- [#55149](https://github.com/sgl-project/sglang/pull/55149) [Feat] diffusion: Per-step precision for quality="high" requests
- [#54664](https://github.com/sgl-project/sglang/pull/54664) [Fix] multimodal: Use value-based pickling for Modality under SafeUnpickler
- [#55473](https://github.com/sgl-project/sglang/pull/55473) [Fix] parser: Load a Jinja chat template without a tokenizer
- [#51942](https://github.com/sgl-project/sglang/pull/51942) [Fix] disaggregation: Clamp routed_experts_start_len to prompt length on PD decode
- [#53906](https://github.com/sgl-project/sglang/pull/53906) [Fix] xing4_0: Skip out-of-stage mHC weights during pipeline parallel loading
- [#53025](https://github.com/sgl-project/sglang/pull/53025) [Fix] speculative: DSpark RoPE head-count under TP>1
- [#53039](https://github.com/sgl-project/sglang/pull/53039) [Fix] connector: Keep S3 downloads within the local model directory
- [#53030](https://github.com/sgl-project/sglang/pull/53030) [Fix] models: Keep the checkpoint name in Qwen2 legacy weight loading fallback
- [#55696](https://github.com/sgl-project/sglang/pull/55696) [Feat] sgl-router: Retry a failed request once by default
- [#47383](https://github.com/sgl-project/sglang/pull/47383) [Feat] [NPU] attention: Add native LIM and CopySFA KV offload
- [#55467](https://github.com/sgl-project/sglang/pull/55467) [Feat] sgl-router: Default --chat-routing to reorg
- [#55540](https://github.com/sgl-project/sglang/pull/55540) [Perf] scheduler: Stream a queued speculative decode result from the sampling barrier
- [#55546](https://github.com/sgl-project/sglang/pull/55546) [Fix] rust-server: Accept client request IDs up to 4096 bytes
- [#55527](https://github.com/sgl-project/sglang/pull/55527) [Test] load-snapshot: Re-send the final snapshot while polling in test_read_returns_latest
- [#55547](https://github.com/sgl-project/sglang/pull/55547) [Fix] kernels: Refuse adler32_items_checksum inputs its kernel would misread
- [#55518](https://github.com/sgl-project/sglang/pull/55518) [Feat] load-report: Report requests pushed to a rank's scheduler but not yet received, in /v1/loads
- [#55487](https://github.com/sgl-project/sglang/pull/55487) [Fix] scheduler: Report step time as the PD prefill busy counter again
- [#55460](https://github.com/sgl-project/sglang/pull/55460) [Feat] metrics: Count the requests a retraction aborts with HTTP 503
- [#55536](https://github.com/sgl-project/sglang/pull/55536) [Test] [AMD] mem_cache: Skip the second-backup timing assertion on HIP
- [#55544](https://github.com/sgl-project/sglang/pull/55544) [Perf] disaggregation: Build the KV checksum's item tables once and read items in pieces
- [#55452](https://github.com/sgl-project/sglang/pull/55452) [Feat] disaggregation: Suffix-only block scales and a prompt-only decode radix cache
- [#55545](https://github.com/sgl-project/sglang/pull/55545) [Fix] pd: Send the last KV after the step's auxiliary output, and write each decode aux row from one prefill rank
- [#55455](https://github.com/sgl-project/sglang/pull/55455) [Perf] pd: Let a sharded KV sender take prefill send indices asynchronously
- [#55450](https://github.com/sgl-project/sglang/pull/55450) [Perf] mem_cache: Hand a capped radix key to the Rust tree core as a view
- [#55447](https://github.com/sgl-project/sglang/pull/55447) [Feat] mem_cache: Name the pool config class a KVCacheConfigurator builds
- [#54292](https://github.com/sgl-project/sglang/pull/54292) [Fix] hicache: Order frees that act at once behind write-back copies
- [#54289](https://github.com/sgl-project/sglang/pull/54289) [Fix] mem_cache: Copy a retraction backup's in-flight page after the forward, without a host wait
- [#47340](https://github.com/sgl-project/sglang/pull/47340) [Feat] mistral3: Support Nemotron 3.5 Rerank multimodal reranking
- [#55598](https://github.com/sgl-project/sglang/pull/55598) [Fix] hicache: Isolate the media hash extension from token-only builds
- [#55627](https://github.com/sgl-project/sglang/pull/55627) [Fix] diffusion: Pass a single generate prompt to sampling params as a string
- [#55265](https://github.com/sgl-project/sglang/pull/55265) [Feat] diffusion: Support LingBot-VLA-2.0.
- [#55143](https://github.com/sgl-project/sglang/pull/55143) [Perf] [NVIDIA] diffusion: Exchange Ulysses Q/K/V in the attention backend's own format
- [#55539](https://github.com/sgl-project/sglang/pull/55539) [Perf] multimodal: Hash large feature leaves on all cores
- [#52230](https://github.com/sgl-project/sglang/pull/52230) [Fix] multimodal: Fall back to CPU reliably when image preprocessing runs out of GPU memory
- [#55521](https://github.com/sgl-project/sglang/pull/55521) [Fix] multimodal: Preserve session image tokens and validate prefix reuse on 1.0.x
- [#54380](https://github.com/sgl-project/sglang/pull/54380) [CI] [AMD] nightly-benchmark: Add a daily fixed-length serving benchmark for Qwen3.5 on MI35x

#### 🐛 New Issues
- [#55707](https://github.com/sgl-project/sglang/issues/55707) [Bug] tool_choice="required" drops legacy "definitions", so tools using "#/definitions/..." refs fail grammar compilation 💬3
- [#55635](https://github.com/sgl-project/sglang/issues/55635) [Bug] multimodal_gen WeightsUpdater does not handle transposed FP8 linear weights 💬2
- [#55695](https://github.com/sgl-project/sglang/issues/55695) [Bug] Diffusion benchmark manifest accepts an empty image_paths string 💬1
- [#55639](https://github.com/sgl-project/sglang/issues/55639) [Bug] HiCache HF3FS and EIC L3: pipeline stages share storage keys and load each other's KV 💬1
- [#55531](https://github.com/sgl-project/sglang/issues/55531) [Bug] Qwen3.6-35B-A3B with NEXTN + DP attention + triton backend: the draft decode hits `assert q.shape[0] <= kv_indptr.shape[0] - 1` and the server dies (CUDA graphs disabled) 💬1
- [#55702](https://github.com/sgl-project/sglang/issues/55702) --log-requests (level >= 2) mutates the request object (obj.text decoded from input_ids), silently changing multimodal placeholder handling
- [#55662](https://github.com/sgl-project/sglang/issues/55662) Use loopback for same-host access in the SGLang quickstart
- [#55655](https://github.com/sgl-project/sglang/issues/55655) [Feature] DSpark: record rollout anchor / rejection positions for Rollout Anchor Replay (RAR) draft co-training
- [#55609](https://github.com/sgl-project/sglang/issues/55609) [Bug] dsv41: Engram host-table page-cache drop takes 5-19 min when several ranks start on one node
- [#55558](https://github.com/sgl-project/sglang/issues/55558) [Bug] hicache: FastFile closes the staging descriptor twice after NFS writeback errors
- [#55529](https://github.com/sgl-project/sglang/issues/55529) [Feature] [RFC] diffusion/minimax-h3: a tile decode schedule hook in the video VAE, so a backend can schedule tiles across temporal windows

#### 🔒 Closed Issues
- [#42465](https://github.com/sgl-project/sglang/issues/42465) [Bug] DeepSeek-V4 + HiCache write_through: TP ranks deadlock under concurrent long prefills (scheduler and detokenizer go silent, /health 503)
- [#42074](https://github.com/sgl-project/sglang/issues/42074) [Bug] DeepSeek-V4-Pro decode ~5% slower at concurrency 1 on GB300 after #39704
- [#42176](https://github.com/sgl-project/sglang/issues/42176) [Feature] Integrate Cake kernels via FlashInfer: model-by-model tracker
- [#42269](https://github.com/sgl-project/sglang/issues/42269) response_format + tools on glm47: tool calls silently dropped, model invents a JSON answer
- [#42791](https://github.com/sgl-project/sglang/issues/42791) [Bug] gemma4 tool-call parser hangs forever on a stray "]" in an array argument
- [#42778](https://github.com/sgl-project/sglang/issues/42778) [Bug] Glm4MoeDetector: a string parameter whose value is valid JSON is rewritten (a quoted literal loses its quotes, true becomes True)
- [#42764](https://github.com/sgl-project/sglang/issues/42764) [Bug] Qwen3CoderDetector: a string parameter whose value is `null` becomes null, and an invalid boolean becomes false
- [#42741](https://github.com/sgl-project/sglang/issues/42741) [Bug] Model gateway drops x-override-priority and the chat body priority, so priority cannot be set behind it
- [#54537](https://github.com/sgl-project/sglang/issues/54537) [Bug] [Perf] gpt-oss-120b on H100: ~12% decode regression after #49660 switched the SM90 MXFP4 default from triton_kernel to flashinfer_mxfp4 (CUTLASS W4A16)

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 137,687 · **Open issues:** 2,848 · **Last push:** <1h ago

On December 6, 2026, llama.cpp released five new versions: b13023, b13019, b13018, b13017, and b13016, with b13023 introducing optimizations for the Gated Delta Net and enhancing fusion performance on Hexagon architectures. Significant updates also included the addition of an SVE implementation for ggml_gemv_q5_K and improvements to Vulkan encoding performance for AMD RDNA3/4 in b13017. Meanwhile, several key merged features were highlighted, such as the implementation of pipelined direct I/O reads for uploaded experts and fixes for inline assembly clobber issues in the ggml-et module. Notably, new issues were reported, including a crash on Vulkan with specific graphics configurations and memory management bugs affecting evaluation setups across multi-GPU environments.

#### 🚀 New Releases
- [b13023](https://github.com/ggml-org/llama.cpp/releases/tag/b13023) b13023
- [b13019](https://github.com/ggml-org/llama.cpp/releases/tag/b13019) b13019
- [b13018](https://github.com/ggml-org/llama.cpp/releases/tag/b13018) b13018
- [b13017](https://github.com/ggml-org/llama.cpp/releases/tag/b13017) b13017
- [b13016](https://github.com/ggml-org/llama.cpp/releases/tag/b13016) b13016
- [b13007](https://github.com/ggml-org/llama.cpp/releases/tag/b13007) b13007
- [b13006](https://github.com/ggml-org/llama.cpp/releases/tag/b13006) b13006
- [b13005](https://github.com/ggml-org/llama.cpp/releases/tag/b13005) b13005
- [b13004](https://github.com/ggml-org/llama.cpp/releases/tag/b13004) b13004

#### ✅ Merged PRs
- [#33698](https://github.com/ggml-org/llama.cpp/pull/33698) moe-cache : pipelined direct I/O reads of the uploaded experts
- [#33831](https://github.com/ggml-org/llama.cpp/pull/33831) hexagon: optimized Gated Delta Net and improved fusion
- [#33795](https://github.com/ggml-org/llama.cpp/pull/33795) ui: Exa's current logo for its suggested MCP server, readable in dark mode
- [#33753](https://github.com/ggml-org/llama.cpp/pull/33753) ui: one model list with folded quants, dictation from its microphone, and the model beside the chat form
- [#33805](https://github.com/ggml-org/llama.cpp/pull/33805) ui: stop the microphone button from prompting for access on hover in Safari
- [#33689](https://github.com/ggml-org/llama.cpp/pull/33689) ggml-et : fix inline-asm clobbers and constraints
- [#31736](https://github.com/ggml-org/llama.cpp/pull/31736) ggml-cpu: add SVE implementation of ggml_gemv_q5_K_8x8_q8_K
- [#33800](https://github.com/ggml-org/llama.cpp/pull/33800) vulkan: optimize vision encoder performance on AMD RDNA3/4
- [#33810](https://github.com/ggml-org/llama.cpp/pull/33810) ggml-cpu : fix unused variable error in f8_e4m3 dot product
- [#33786](https://github.com/ggml-org/llama.cpp/pull/33786) model : apply control vectors in qwen4exp
- [#33448](https://github.com/ggml-org/llama.cpp/pull/33448) perf(rocm): tune Vega20 MMVQ-to-MMQ batch crossover for speculative v…
- [#33377](https://github.com/ggml-org/llama.cpp/pull/33377) mtmd: enforce no_realloc
- [#33659](https://github.com/ggml-org/llama.cpp/pull/33659) llama : place Gemma 4 assistant attention heads with the shared target KV for -sm tensor
- [#28494](https://github.com/ggml-org/llama.cpp/pull/28494) rpc : add rdma_cm setup path for IB and iWARP
- [#33734](https://github.com/ggml-org/llama.cpp/pull/33734) models: early token crop before gate/o_proj in last layer for 5 gated-attn architectures
- [#29143](https://github.com/ggml-org/llama.cpp/pull/29143) feat(qwen35): support d2t draft-vocabulary trim for MTP speculative decoding
- [#33714](https://github.com/ggml-org/llama.cpp/pull/33714) ggml-cpu: split f8_e4m3 into generic and arch-specific impl
- [#33584](https://github.com/ggml-org/llama.cpp/pull/33584) CUDA: few-row MMQ for F8_E4M3 weights
- [#33705](https://github.com/ggml-org/llama.cpp/pull/33705) vulkan: clamp rms_norm_mul_rope read to avoid OOB
- [#33778](https://github.com/ggml-org/llama.cpp/pull/33778) qwen4exp : normalize the MTP hidden input over the full hc*n_embd width

#### 🐛 New Issues
- [#33827](https://github.com/ggml-org/llama.cpp/issues/33827) Vulkan: gfx1151 (Strix Halo) crashes with 0xC0000409 on Qwen4-35B-A3B whenever a decode step has more than one token; `GGML_VK_DISABLE_COOPMAT=1` works around it 💬2
- [#33818](https://github.com/ggml-org/llama.cpp/issues/33818) Eval bug: `conversation_id` (and other internal fields) leak into MCP tool-call arguments, breaking servers with strict schemas `bug-unconfirmed` 💬2
- [#33813](https://github.com/ggml-org/llama.cpp/issues/33813) Eval bug: Memory pollution in multiGPU setup `bug-unconfirmed` 💬2
- [#33789](https://github.com/ggml-org/llama.cpp/issues/33789) [Bug]: Qwen4-35B-A3B crashes silently (exit code 1) on Windows when processing longer Chinese prompts (English prompts work fine) `bug-unconfirmed` 💬2
- [#33776](https://github.com/ggml-org/llama.cpp/issues/33776) Feature Request: CUDA sparse flash attention for quantized K/V (qwen4exp QSA decode runs dense with a q4_0 cache) 💬1
- [#33817](https://github.com/ggml-org/llama.cpp/issues/33817) Eval bug: moe cache on Vulkan allocation failure if cache size exceeds vulkan allocation limit `bug-unconfirmed` 💬1
- [#33801](https://github.com/ggml-org/llama.cpp/issues/33801) Misc. bug: When using quantized KV cache, the metal compute buffer allocation causes out of memory crash. `bug-unconfirmed` 💬1
- [#33792](https://github.com/ggml-org/llama.cpp/issues/33792) Eval bug: Gemma-4-26B-A4B SYCL backend low TPS `bug-unconfirmed`
- [#33854](https://github.com/ggml-org/llama.cpp/issues/33854) Metal: granite-4.0-1b produces garbage (@@@@ / !!!!) for prompts of 24+ tokens; block 3 on GPU is the trigger
- [#33851](https://github.com/ggml-org/llama.cpp/issues/33851) Feature Request: let --models-preset take a directory of *.ini files (conf.d style) `enhancement`
- [#33843](https://github.com/ggml-org/llama.cpp/issues/33843) Misc. bug: convert_lora_to_gguf.py writes unmerged attn_qkv / attn_gate (and ssm_beta / ssm_alpha) for Qwen4 / Qwen3.5-family LoRAs, but base GGUFs only have the merged attn_qkv_gate / ssm_beta_alpha, so the adapter fails to load
- [#33836](https://github.com/ggml-org/llama.cpp/issues/33836) Feature Request: sparse Flash Attention for prompt batches on Vulkan (Qwen4 QSA) `enhancement`
- [#33833](https://github.com/ggml-org/llama.cpp/issues/33833) router: download progress is not reported `bug-unconfirmed`
- [#33828](https://github.com/ggml-org/llama.cpp/issues/33828) Feature Request: Hexagon tiled matmul support for IQ2_XS / IQ2_S / IQ3 types (GSQ-quantized models fall back to CPU) `enhancement`
- [#33826](https://github.com/ggml-org/llama.cpp/issues/33826) Feature Request: Add native NVFP4 KV cache support (Qwen4 compatibility) `enhancement`
- [#33823](https://github.com/ggml-org/llama.cpp/issues/33823) Misc. bug: llama-server returns 500 instead of 400 for unsupported media input `bug`
- [#33821](https://github.com/ggml-org/llama.cpp/issues/33821) quantize : --pure crashes with GGML_ASSERT(imatrix != NULL) on tensors missing from the imatrix (IQ1_S, IQ2_XXS, IQ2_XS)
- [#33814](https://github.com/ggml-org/llama.cpp/issues/33814) Misc. bug: Clef decision head compute buffer grows with n_ubatch^2 (since #32754) `bug-unconfirmed`
- [#33799](https://github.com/ggml-org/llama.cpp/issues/33799) Eval bug: hy-v4-flash image encoding can fail processing `bug-unconfirmed`
- [#33798](https://github.com/ggml-org/llama.cpp/issues/33798) Misc. bug: CUDA `upscale.cu` truncates `size_t` byte strides `nb[0..3]` to 32-bit `int` and overflows `int` offsets/sizes (`cudaErrorLaunchFailure`) `bug-unconfirmed`
- [#33793](https://github.com/ggml-org/llama.cpp/issues/33793) llama-cpp process takes 100% of a CPU core due to not using CUDA blocking polling `bug-unconfirmed`
- [#33783](https://github.com/ggml-org/llama.cpp/issues/33783) Eval bug: Falcon-7B fine-tunes saved with transformers fail to convert (num_kv_heads is used for multi_query checkpoints)
- [#33782](https://github.com/ggml-org/llama.cpp/issues/33782) Eval bug: GPT-2, GPTBigCode, Phi-1/2 and Falcon conversion writes feed_forward_length = 4 * hidden and ignores the FFN width in config.json
- [#33781](https://github.com/ggml-org/llama.cpp/issues/33781) Eval bug: convert_hf_to_gguf.py fails with KeyError: 'n_ctx' on GPT-2 checkpoints whose config has no n_ctx

#### 🔒 Closed Issues
- [#18517](https://github.com/ggml-org/llama.cpp/issues/18517) Feature Request: Support IQuest-Coder-V1-40B
- [#28158](https://github.com/ggml-org/llama.cpp/issues/28158) bug: Qwen3.8 DFlash/MTP speculative emits OOB token id == n_vocab (248320) on Vulkan
- [#31064](https://github.com/ggml-org/llama.cpp/issues/31064) Eval bug: SYCL: Segmentation fault on oneAPI 2026.2.0
- [#27833](https://github.com/ggml-org/llama.cpp/issues/27833) Eval bug: DFlash speculative decoding fails with --split-mode tensor (shared output.weight in Meta() buffer)
- [#30782](https://github.com/ggml-org/llama.cpp/issues/30782) Updated to latest release this morning, now model doesnt appear to be working with MTP.
- [#33263](https://github.com/ggml-org/llama.cpp/issues/33263) Eval bug: Vulkan: Gemma 4 ffn_down_exps fall back to CPU since #28898 (scaled MUL_MAT_ID unsupported), 50-70% slower
- [#33763](https://github.com/ggml-org/llama.cpp/issues/33763) Eval bug: Qwen4-35B-A3B on Vulkan (Intel UHD iGPU, Raptor Lake): empty output after a ~23k-token prompt, then every later request returns empty or "( ( ( (" until restart Eval bug:
- [#30750](https://github.com/ggml-org/llama.cpp/issues/30750) json-schema-to-grammar: `enum`/`const` discard sibling constraints, so the grammar admits enum members the schema rejects
- [#28703](https://github.com/ggml-org/llama.cpp/issues/28703) UI: Ability to select model to be used for chat title summarization
- [#31164](https://github.com/ggml-org/llama.cpp/issues/31164) Misc. bug: Images don't get re-tagged properly
- [#27093](https://github.com/ggml-org/llama.cpp/issues/27093) Misc. bug: very tiny LoRA causes severe performance degradation
- [#30381](https://github.com/ggml-org/llama.cpp/issues/30381) vulkan: #30145 (rms_norm wg-count fix) costs ~3% pp512 on Intel Arc B580
- [#30875](https://github.com/ggml-org/llama.cpp/issues/30875) GGML_ASSERT(prev != ggml_uncaught_exception) on dynamic library reload — community reopen of #15752 (still crashes on master)
- [#30887](https://github.com/ggml-org/llama.cpp/issues/30887) Qwen3.8-Flash-Next + DFlash2 crashes on first prompt in extract_layer_inputs()
- [#32681](https://github.com/ggml-org/llama.cpp/issues/32681) Eval bug: Nemotron-3-Nano-Omni: The projector with audio crashes when loading (GGML_ASSERT in mtmd_graph_parakeet::build) since v0.9.0
- [#30906](https://github.com/ggml-org/llama.cpp/issues/30906) CPU backend: garbage output (repetition loops) for the qwen35 hybrid family (Qwen3.8-27B / Holo4), while the Vulkan backend serves the same binary and GGUF correctly
- [#30925](https://github.com/ggml-org/llama.cpp/issues/30925) Feature Request: EAGLE-4 support
- [#30937](https://github.com/ggml-org/llama.cpp/issues/30937) Misc. bug: "CommandLine Error: Option 'sanitizer-early-opt-ep' registered more than once!"
- [#30939](https://github.com/ggml-org/llama.cpp/issues/30939) prefill: ~7% pp512 regression on Arc B580 since #30160 (embeddings get_rows reorder), constant per-invocation cost
- [#30975](https://github.com/ggml-org/llama.cpp/issues/30975) Misc. bug: llama-server teardown hangs after 'cleaning up before exit...' on first SIGTERM (spec decoder + quantized draft cache, CUDA); second signal terminates
- [#30983](https://github.com/ggml-org/llama.cpp/issues/30983) OpenCL (Adreno): kernels fail to build on Adreno X1-45 (Snapdragon X X1-26-100, Windows) — driver lacks cl_khr_subgroups / cl_qcom_subgroup_shuffle
- [#30989](https://github.com/ggml-org/llama.cpp/issues/30989) Compile bug: wavefront shifts are not supported on GFX10+
- [#33759](https://github.com/ggml-org/llama.cpp/issues/33759) Feature Request: Vulkan flip flash attention for head sizes not divisible by 16 and unaligned KV (vision encoders run 2.5x slower)
- [#33572](https://github.com/ggml-org/llama.cpp/issues/33572) Eval bug: GGML_ASSERT(src_ss[0].axis != GGML_BACKEND_SPLIT_AXIS_0) failed; SIGABRT with -sm tensor (gemma-4-12B-it-qat)
- [#33723](https://github.com/ggml-org/llama.cpp/issues/33723) Eval bug: qwen4exp MTP hnorm uses per-stream grouped RMSNorm instead of global hc*n_embd RMSNorm

### Ollama (`ollama/ollama`)

**Stars:** 189,281 · **Open issues:** 4,980 · **Last push:** 1d ago

On December 6, 2026, Ollama released version 0.40.22, which included key updates such as the advertisement of Qwen4's reasoning effort levels, enhanced performance for Inkling 2 Mini on Metal, and persistence of inactive conversation caches in mlxrunner. There were no merged pull requests for the day. Notably, a new issue was raised regarding the misreading of landscape images on both the MLX and llama.cpp runners, which has garnered user attention and discussion. Other issues reported include a feature request to display generation throughput in the desktop app's chat UI and concerns about embedding inputs that aren't NFC-normalized leading to different outputs.

#### 🚀 New Releases
- [v0.40.22-rc0](https://github.com/ollama/ollama/releases/tag/v0.40.22-rc0) v0.40.22

#### 🐛 New Issues
- [#20206](https://github.com/ollama/ollama/issues/20206) qwen4: landscape images are misread on both the MLX and llama.cpp runners; square and portrait images work 💬3
- [#20204](https://github.com/ollama/ollama/issues/20204) Feature request: surface generation throughput (tokens/sec) in the desktop app chat UI `feature request` `app` 💬1
- [#20191](https://github.com/ollama/ollama/issues/20191) qwen3-embedding: inputs that aren't NFC-normalized get different embeddings (Bengali, Hindi, Punjabi, accented Latin) 💬1
- [#20212](https://github.com/ollama/ollama/issues/20212) not working in terminal with qwen3.8:27b installed `bug`
- [#20205](https://github.com/ollama/ollama/issues/20205) Config recommendations regarding "persist inactive conversation caches"
- [#20209](https://github.com/ollama/ollama/issues/20209) inkling-2-mini (MLX): prompt cache never reused between turns; think=false leaks hidden tokens into output
- [#20208](https://github.com/ollama/ollama/issues/20208) Add an authentication warning to the FAQ’s proxy and tunnel examples
- [#20198](https://github.com/ollama/ollama/issues/20198) docs: development.md doesn't mention building the UI before go test on macOS/Windows
- [#20194](https://github.com/ollama/ollama/issues/20194) launch: Codex /model loses reasoning levels after shared metadata timeout

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,562 · **Open issues:** 5,890 · **Last push:** <1h ago

Today, LiteLLM released version v1.114.0-dev.2, addressing logging issues related to code interpreter models and also updated the LTS version to v1.108.26, which is recommended for users to pull for the latest patches. Significant merged features include the addition of latency metrics distributions in #39494 and enhancements to the UI for better logging and identity management, such as applying selected time zones to request log filters in #56575 and registering Okta agent identities in #55557. Noteworthy fixes included improvements to error handling in Vertex AI batch processing, which now surfaces detailed error messages (#56593 and #55340). The new issue #56426 was also raised today, reporting a bug with incorrect async task status retrieval for Wan 2.7 and Wan 3.0, highlighting ongoing challenges in the platform's interaction with deployment specifics.

#### 🚀 New Releases
- [v1.114.0-dev.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-dev.2) v1.114.0-dev.2
- [v1.108.26](https://github.com/BerriAI/litellm/releases/tag/v1.108.26) 1.108.26 (LTS)

#### ✅ Merged PRs
- [#56511](https://github.com/BerriAI/litellm/pull/56511) fix(accounting): limit concurrent spend delivery batches to two
- [#56602](https://github.com/BerriAI/litellm/pull/56602) fix(responses): preserve native stream spend on guardrail rejection (lts/1.108.x backport of #50286)
- [#56603](https://github.com/BerriAI/litellm/pull/56603) fix(anthropic): backport verbatim streamed tool argument fragments to lts/1.108.x (#50470)
- [#39494](https://github.com/BerriAI/litellm/pull/39494) feat(datadog): emit latency metrics as distributions and drop empty HOSTNAME tag
- [#56600](https://github.com/BerriAI/litellm/pull/56600) fix(cost-map): date the retired ai& DeepSeek V4 Pro and Qwen3.6 27B rows
- [#56601](https://github.com/BerriAI/litellm/pull/56601) feat(gemini): gemini-4-live cost rows and realtime thinking level (lts/1.108.x)
- [#56598](https://github.com/BerriAI/litellm/pull/56598) fix(vertex_ai): list the batch keys and nesting BigQuery cannot load in one upload 400 (lts/1.108.x)
- [#56543](https://github.com/BerriAI/litellm/pull/56543) test(gateway): expect the user role in the device sign-in response
- [#56388](https://github.com/BerriAI/litellm/pull/56388) test(router): keep image refusal rate limit checks in one minute
- [#56590](https://github.com/BerriAI/litellm/pull/56590) test(spend): expect the AI-tool tag alongside baggage tags
- [#56588](https://github.com/BerriAI/litellm/pull/56588) test(langfuse): expect the AI-tool tag on tenant traces
- [#55928](https://github.com/BerriAI/litellm/pull/55928) fix(anthropic): drop clear_thinking edits whenever LiteLLM drops thinking
- [#55863](https://github.com/BerriAI/litellm/pull/55863) fix(proxy): support per-deployment endpoint discovery and subpath /models for OpenAI wildcards
- [#56575](https://github.com/BerriAI/litellm/pull/56575) feat(ui): apply the selected time zone to request log filters and timestamps
- [#55557](https://github.com/BerriAI/litellm/pull/55557) feat(ui): register Okta agent identities in the dashboard
- [#55319](https://github.com/BerriAI/litellm/pull/55319) fix(vertex_ai): list the batch keys and nesting BigQuery cannot load in one upload 400
- [#56592](https://github.com/BerriAI/litellm/pull/56592) fix(speech)!: send instructions to gemini tts as speechMetadata.style
- [#56418](https://github.com/BerriAI/litellm/pull/56418) fix(azure)!: refuse a reasoning mode azure and azure_ai chat cannot send unless drop_params drops it
- [#56593](https://github.com/BerriAI/litellm/pull/56593) fix(vertex_ai): surface the Vertex batch job error in the batch errors field
- [#55340](https://github.com/BerriAI/litellm/pull/55340) fix(vertex_ai): surface the Vertex batch job error in the batch errors field
- [#56591](https://github.com/BerriAI/litellm/pull/56591) feat(responses): backport Codex client tool_search support to lts/1.108.x (#48972)
- [#56574](https://github.com/BerriAI/litellm/pull/56574) fix(rust): clear the rust-test and rust-wheel failures from budget scopes on main
- [#56587](https://github.com/BerriAI/litellm/pull/56587) docs(github): let external contributors omit the validation suite
- [#56111](https://github.com/BerriAI/litellm/pull/56111) fix(proxy): name the reason when a price map or beta headers reload, schedule, cancel or status read fails, and show it in the Admin UI
- [#55825](https://github.com/BerriAI/litellm/pull/55825) fix(proxy): bill Vertex pass-through Lyria generateContent and interactions per clip
- [#56589](https://github.com/BerriAI/litellm/pull/56589) fix(messages): answer 400 for a message without a valid role on bridged models (lts/1.108.x)
- [#56416](https://github.com/BerriAI/litellm/pull/56416) fix(messages): answer 400 for a message without a valid role on bridged models
- [#55558](https://github.com/BerriAI/litellm/pull/55558) feat(ui): allow execution mode and enabled controls for Okta agents
- [#55010](https://github.com/BerriAI/litellm/pull/55010) fix(usage): bound database reads for long user reports
- [#56200](https://github.com/BerriAI/litellm/pull/56200) feat(mcp): add mcp_tool_search_ranking columns to LiteLLM_ObjectPermissionTable
- [#55556](https://github.com/BerriAI/litellm/pull/55556) feat(ui): show Okta binding details on the agent detail view
- [#54833](https://github.com/BerriAI/litellm/pull/54833) feat(mcp): resolve each server's credential from the caller's grants
- [#56580](https://github.com/BerriAI/litellm/pull/56580) docs(github): clarify who runs the validation suite
- [#56578](https://github.com/BerriAI/litellm/pull/56578) docs(github): add validation suite checkboxes to pull requests
- [#55726](https://github.com/BerriAI/litellm/pull/55726) fix(otel): send request root and route spans to Langfuse as spans, not generations
- [#55283](https://github.com/BerriAI/litellm/pull/55283) fix(gemini)!: send audio and video slice fields to Gemini on chat completions and responses
- [#55284](https://github.com/BerriAI/litellm/pull/55284) fix(vertex_ai): record Discovery Engine rank pass-through spend
- [#56204](https://github.com/BerriAI/litellm/pull/56204) fix(caching): close replaced Redis Cluster clients on their own event loop
- [#56184](https://github.com/BerriAI/litellm/pull/56184) fix(cost): bill a deployment's custom prices when another provider's API serves the call
- [#56519](https://github.com/BerriAI/litellm/pull/56519) fix(github_copilot): backport #54093 to lts/1.108.x
- [#55327](https://github.com/BerriAI/litellm/pull/55327) fix(responses): keep one Claude thinking block per past turn so follow-ups after web search work
- [#54925](https://github.com/BerriAI/litellm/pull/54925) fix(keys): preserve shorter durations requested for team member keys
- [#55146](https://github.com/BerriAI/litellm/pull/55146) feat(auth): support per-call audience override in authorize_jwt
- [#56571](https://github.com/BerriAI/litellm/pull/56571) docs(github): allow one-sentence PR descriptions
- [#55006](https://github.com/BerriAI/litellm/pull/55006) fix(scim): echo the queried userName on lookups and reject unsupported user filters
- [#52975](https://github.com/BerriAI/litellm/pull/52975) fix(proxy): serve stale JWKS keys when the IdP answers 5xx or 429
- [#53449](https://github.com/BerriAI/litellm/pull/53449) feat(auth): resolve Okta ID-JAG by act.sub and match workload_principal_id
- [#56561](https://github.com/BerriAI/litellm/pull/56561) fix(ui): configure MCP RPM limits like model limits
- [#53612](https://github.com/BerriAI/litellm/pull/53612) feat(auth): bind ID-JAG sessions to a delegated agent revision
- [#56559](https://github.com/BerriAI/litellm/pull/56559) fix(lens): keep privacy fallback alive on Redis stalls and allow slash user IDs in exclusions
- [#56544](https://github.com/BerriAI/litellm/pull/56544) fix(vertex_ai): send messages last in Claude /v1/messages request bodies so prompt caching hits
- [#53611](https://github.com/BerriAI/litellm/pull/53611) feat(agents): resolve Okta actors and record their verified chain
- [#56533](https://github.com/BerriAI/litellm/pull/56533) fix(websearch_interception): honor allowed_domains and blocked_domains on web_search
- [#56336](https://github.com/BerriAI/litellm/pull/56336) test(decisions): expect the requested model name on decisions responses from the proxy
- [#56334](https://github.com/BerriAI/litellm/pull/56334) test(otel): expect the Langfuse root observation on a generic OTel root that logs message content
- [#56343](https://github.com/BerriAI/litellm/pull/56343) test(anthropic): read the cached stream entry before the log wait so its 2 second TTL cannot expire it
- [#56341](https://github.com/BerriAI/litellm/pull/56341) fix(alerts): receipt digest budget alerts on delivery and reuse the email Message-ID on retries
- [#56535](https://github.com/BerriAI/litellm/pull/56535) fix(hosted_vllm): keep vLLM's per-request metrics on the final streamed usage chunk
- [#56541](https://github.com/BerriAI/litellm/pull/56541) fix(snowflake): report the usage Snowflake streams back for chat-completions models
- [#56520](https://github.com/BerriAI/litellm/pull/56520) fix(proxy): forward client metadata on the Mistral chat completions pass-through
- [#56507](https://github.com/BerriAI/litellm/pull/56507) fix(token_counter): stop counting Gemini thought signatures in tool_call_id (lts/1.108.x)
- [#56552](https://github.com/BerriAI/litellm/pull/56552) fix(tests): pass messages as a list in streamed raw model name test
- [#56550](https://github.com/BerriAI/litellm/pull/56550) fix(ui): replace JSON MCP rate limits with scoped inputs
- [#56482](https://github.com/BerriAI/litellm/pull/56482) fix(ui): recover stalled Lens connections and preserve workspace navigation
- [#53610](https://github.com/BerriAI/litellm/pull/53610) feat(auth): authorize existing users through a delegated Okta app
- [#56518](https://github.com/BerriAI/litellm/pull/56518) chore: bump versions on main
- [#50150](https://github.com/BerriAI/litellm/pull/50150) feat(proxy): add global raw response model opt-out
- [#56516](https://github.com/BerriAI/litellm/pull/56516) fix(guardrails): update stale guardrail_cost import in lakera_ai.py
- [#56512](https://github.com/BerriAI/litellm/pull/56512) chore: bump versions on lts/1.108.x
- [#56457](https://github.com/BerriAI/litellm/pull/56457) refactor(search): accept read-only mappings in the Seltz adapter
- [#56446](https://github.com/BerriAI/litellm/pull/56446) fix(mcp): report the origin of the upstream URL in MCP debug headers
- [#56439](https://github.com/BerriAI/litellm/pull/56439) feat(auth): resolve Okta client credentials to an autonomous agent
- [#56397](https://github.com/BerriAI/litellm/pull/56397) docs(github): let agents write the PR description in plain English
- [#56384](https://github.com/BerriAI/litellm/pull/56384) fix(health-check): send the probe cap as max_output_tokens for responses mode
- [#53051](https://github.com/BerriAI/litellm/pull/53051) fix(ui): let the models table fill the page and offer 100 rows per page
- [#56108](https://github.com/BerriAI/litellm/pull/56108) fix(guardrails): apply Lakera's flagged verdict when thresholds do not decide the flagged category
- [#55775](https://github.com/BerriAI/litellm/pull/55775) feat(proxy): per AI tool budgets for teams and members via budget scopes
- [#56114](https://github.com/BerriAI/litellm/pull/56114) fix(mcp): explain missing request ID during initialization
- [#55595](https://github.com/BerriAI/litellm/pull/55595) feat(a2a): forward verified caller tokens to approved AgentCore runtimes
- [#56381](https://github.com/BerriAI/litellm/pull/56381) fix(bedrock): send and bill the Invoke service tier, and map batch-row tiers, to lts/1.108.x
- [#56376](https://github.com/BerriAI/litellm/pull/56376) feat(cost-map): add Fal Unlimited SVG and Kandinsky SR 2.0 rows per billable unit
- [#56492](https://github.com/BerriAI/litellm/pull/56492) test(e2e): move the Claude Code matrix to broader Claude 5.5 and Fable 5.2 coverage
- [#56346](https://github.com/BerriAI/litellm/pull/56346) chore(cost-map): rolling registry audit, add fal RIFE EXR, Azure Government retirement dates, and Realtime 2.1 vision flags

#### 🐛 New Issues
- [#56426](https://github.com/BerriAI/litellm/issues/56426) [Bug]: DashScope async task status retrieval fails for Wan 2.7 and Wan 3.0 due to incorrect X-DashScope-Async header `bug` 💬4
- [#56500](https://github.com/BerriAI/litellm/issues/56500) [Bug]: nvidia_nim forwards thinking_blocks on /v1/messages replay and NVIDIA returns 422 `bug` `llm translation` `claude code` 💬3
- [#56437](https://github.com/BerriAI/litellm/issues/56437) [Bug]: Streaming Snowflake chat-completions models report LiteLLM's token estimate instead of Snowflake's usage `llm translation` 💬2
- [#56585](https://github.com/BerriAI/litellm/issues/56585) [Bug]: gradient_ai rejects tools, tool_choice and other params DigitalOcean Serverless Inference documents `llm translation` 💬1
- [#56582](https://github.com/BerriAI/litellm/issues/56582) [Bug]: Every gradient_ai request through the proxy fails with "does not support parameter 'max_retries'" `llm translation` 💬1
- [#56514](https://github.com/BerriAI/litellm/issues/56514) [Bug]: Codestral FIM streaming drops the usage Mistral returns `llm translation` 💬1
- [#56508](https://github.com/BerriAI/litellm/issues/56508) [Bug]: DeepInfra rerank ignores top_n and returns results in input order `llm translation` 💬1
- [#56504](https://github.com/BerriAI/litellm/issues/56504) [Bug]: Nscale chat rejects tools, tool_choice, max_completion_tokens and seed that Nscale's API documents `llm translation` 💬1
- [#56484](https://github.com/BerriAI/litellm/issues/56484) /v1/messages with legal event:name (no space after colon) never streams when retries/fallbacks are configured `llm translation` 💬1
- [#56459](https://github.com/BerriAI/litellm/issues/56459) [Bug]: Proxy returns 500 on every request with FastAPI 0.165 - TypeError: get_logger() takes 1 positional argument (telemetry/_asgi.py) `bug` `llm translation` 💬1
- [#56532](https://github.com/BerriAI/litellm/issues/56532) [Bug]: Proxy throughput regression between v1.110.3 and v1.112.1: median latency at 60 req/s rises from 1.01 s to 1.68 s with a 1 s upstream `bug` `llm translation`
- [#56528](https://github.com/BerriAI/litellm/issues/56528) [Bug]: Model Armor post_call refusal of a streamed answer is yielded as an error item, so no failure/success hook runs and no spend log row is written `bug` `llm translation`
- [#56527](https://github.com/BerriAI/litellm/issues/56527) [Bug]: Custom guardrails using apply_guardrail stream answer chunks to the client before the post_call check (streaming_buffer_until_moderated defaults to false) `bug` `llm translation`
- [#56523](https://github.com/BerriAI/litellm/issues/56523) [Bug]: encrypted_content_affinity strips reasoning the fallback deployment minted itself, so a conversation served from a fallback group loses its reasoning on every turn `llm translation`
- [#56522](https://github.com/BerriAI/litellm/issues/56522) [Bug]: /v1/responses does not resend without encrypted reasoning when the backend says "invalid encrypted reasoning" `llm translation`
- [#56475](https://github.com/BerriAI/litellm/issues/56475) [Bug]: Escaped dotted keys work for get_nested_value but not delete_nested_value or delete_nested_values
- [#56474](https://github.com/BerriAI/litellm/issues/56474) Feature request: Add a deterministic gateway retry and fallback observability recipe
- [#56452](https://github.com/BerriAI/litellm/issues/56452) [Feature]: Configurable exception filters for LLM alerts before digest aggregation `llm translation`

#### 🔒 Closed Issues
- [#56268](https://github.com/BerriAI/litellm/issues/56268) [Bug]: Prompt cache reads on Vertex AI (`vertex_ai/` Claude models) not working as expected via LiteLLM proxy
- [#50070](https://github.com/BerriAI/litellm/issues/50070) [Bug]: `/v1/messages` to Vertex Claude sends `messages` before `system`/`tools`, and the prompt cache misses on tool-loop rounds
- [#56372](https://github.com/BerriAI/litellm/issues/56372) [Bug]: vLLM per-request performance metrics are dropped in streaming Chat Completions
- [#51534](https://github.com/BerriAI/litellm/issues/51534) [Bug]: Unprefixed partial wildcard (model_name: gemini-* -> openai/gemini-*) is never listed in /v1/models
- [#56342](https://github.com/BerriAI/litellm/issues/56342) [Bug]: Mistral pass-through endpoint prevents Vibe allowance after Mistral A 2026-12-01 changes
- [#43947](https://github.com/BerriAI/litellm/issues/43947) [Bug]: After a streaming fallback, every chunk's _hidden_params["response_cost"] is 0.0
- [#38339](https://github.com/BerriAI/litellm/issues/38339) [Bug]: /responses does not normalize multi_tool_use.parallel returned by GPT models from Azure AI/Foundry
- [#38632](https://github.com/BerriAI/litellm/issues/38632) [Feature]: add PZERO as a JSON-configured OpenAI-compatible provider
- [#38887](https://github.com/BerriAI/litellm/issues/38887) ollama
- [#38904](https://github.com/BerriAI/litellm/issues/38904) [Bug]: PostHog batch callback silently loses events during flush and on send failure
- [#38909](https://github.com/BerriAI/litellm/issues/38909) [Bug]: InfinityError uses a mutable default argument for headers, shared across all instances
- [#44188](https://github.com/BerriAI/litellm/issues/44188) [Bug]: websearch_interception drops allowed_domains and blocked_domains from the Anthropic web_search tool
- [#56437](https://github.com/BerriAI/litellm/issues/56437) [Bug]: Streaming Snowflake chat-completions models report LiteLLM's token estimate instead of Snowflake's usage
- [#30727](https://github.com/BerriAI/litellm/issues/30727) [Bug]: Lakera v1 guardrail — setting category_thresholds silently disables blocking for flagged categories it doesn't name
- [#55522](https://github.com/BerriAI/litellm/issues/55522) token_counter counts Gemini thought signatures in tool_call_id, so enable_pre_call_checks rejects valid requests
- [#38889](https://github.com/BerriAI/litellm/issues/38889) [Security] Vulnerability Report follow-up after no response for a month
- [#38894](https://github.com/BerriAI/litellm/issues/38894) Auto Router v2: GUI edits to tier model settings not persisted — litellm_params keep stale values, router keeps routing on old model
- [#38922](https://github.com/BerriAI/litellm/issues/38922) error
- [#56208](https://github.com/BerriAI/litellm/issues/56208) [Bug]: `responses` health check probe drops the bounded `max_tokens`, sends no `max_output_tokens`
- [#55572](https://github.com/BerriAI/litellm/issues/55572) [Bug]: Embedding pre-call check overcounts long text inputs and rejects ones within max_input_tokens
- [#55844](https://github.com/BerriAI/litellm/issues/55844) [Bug]: /v1/audio/speech drops `instructions` for Vertex Gemini TTS (no mapping to speechMetadata.style)
- [#53853](https://github.com/BerriAI/litellm/issues/53853) [Bug]: SCIM user lookup returns userName from user_email, so Entra cannot match existing users (409 on create)

### Unsloth (`unslothai/unsloth`)

**Stars:** 81,271 · **Open issues:** 802 · **Last push:** <1h ago

On December 6, 2026, there were no new releases for Unsloth. However, several significant pull requests were merged, including enhancements to Studio INT8 rendering (#21744) and optimizations for handling persistent buffers in vLLM merges (#21753). Notable improvements were also made to MiniMax-H3 rendering, particularly in reducing processing time on T4 for the Qwen-Image-2.1 Turbo (#21756) and handling bf16 denoiser functionality (#21758). Additionally, two new hot issues emerged, including a bug where Qwen4 fails to load properly (#21711) and a feature request for parallel image model file downloads (#21768), indicating ongoing challenges for users.

#### ✅ Merged PRs
- [#21744](https://github.com/unslothai/unsloth/pull/21744) Studio INT8 render check: honour its switch on stored vetoes, key them on its code, clear a failed or winnerless race's check
- [#21753](https://github.com/unslothai/unsloth/pull/21753) vLLM merged sync: send root and shared persistent buffers, skip unchanged ones, and carry them in async refits
- [#21756](https://github.com/unslothai/unsloth/pull/21756) Studio Qwen-Image-2.1 Turbo on T4: seed the speed modes the UI actually sends so the small-host fp16 placement engages (UI load 256 -> 40 s per image)
- [#21750](https://github.com/unslothai/unsloth/pull/21750) Studio CUDA graphs: keep the idle encoder host copy out of captures, fix the replica settle wait, settle failed block / segment / tile captures
- [#21758](https://github.com/unslothai/unsloth/pull/21758) Studio MiniMax-H3: uncompile the resident bf16 denoiser when a longer request demotes it to CPU offload, and report it
- [#21757](https://github.com/unslothai/unsloth/pull/21757) Studio: one process-wide owner for the torch.compile stance so overlapping image and video renders cannot leave force_eager on
- [#21754](https://github.com/unslothai/unsloth/pull/21754) Studio MiniMax-H3-Image RDNA: probe the load card, keep the allocating probe out of the download plan, refuse stub int8 before the download
- [#21748](https://github.com/unslothai/unsloth/pull/21748) FSDP2 SHARD_REF: gather the held reference root before the fused head lookups
- [#21728](https://github.com/unslothai/unsloth/pull/21728) Tests: run the MoE placement guard tests with block compile on in CPU CI
- [#21737](https://github.com/unslothai/unsloth/pull/21737) GGUF int8 LoRA base: rollouts keep the codes through the inner generate, OOM retry frees them, refuse DTensor weights
- [#21741](https://github.com/unslothai/unsloth/pull/21741) vLLM merged sync: send DeepSeek V3 family fused experts under per-expert checkpoint names
- [#21742](https://github.com/unslothai/unsloth/pull/21742) Print the kept-layer checkpoint budget and add UNSLOTH_GC_KEEP_MAX_GB
- [#21734](https://github.com/unslothai/unsloth/pull/21734) Studio Automatic multi-GPU: FSDP2 with auto CPU offload for full fine-tunes Layer split cannot hold (bf16 GPUs, host RAM gated)
- [#21752](https://github.com/unslothai/unsloth/pull/21752) Muon half-Gram: out of memory keeps that stack shape on cuBLAS
- [#21738](https://github.com/unslothai/unsloth/pull/21738) Tests: take the FSDP2 row embedding rendezvous port from the shared helper
- [#21743](https://github.com/unslothai/unsloth/pull/21743) GRPO tools: keep colocated expert parallel vLLM ranks in the tool loop together
- [#21670](https://github.com/unslothai/unsloth/pull/21670) Studio: use a tensor split for a dense model on two matching idle NVIDIA cards
- [#21730](https://github.com/unslothai/unsloth/pull/21730) CPU Muon: Gram Newton-Schulz only at full float32 matmul precision
- [#21735](https://github.com/unslothai/unsloth/pull/21735) Tests: run the real LoRA precision report in the audio LoRA setup test
- [#21725](https://github.com/unslothai/unsloth/pull/21725) Studio: center precision chips and stop pickers scrolling sideways
- [#21727](https://github.com/unslothai/unsloth/pull/21727) Tests: assert capture-after-read by event order so the parallel timing lint passes
- [#21689](https://github.com/unslothai/unsloth/pull/21689) Inkling 2: load bf16 or packed NVFP4 experts by default when they fit
- [#21731](https://github.com/unslothai/unsloth/pull/21731) Block compile: torch 2.12 region limit follows later models and user raises; stock packed path releases the graph pool
- [#21717](https://github.com/unslothai/unsloth/pull/21717) LoRA forward AD under a mismatched autocast: keep fp16 range, compiled bf16 route and decode
- [#21726](https://github.com/unslothai/unsloth/pull/21726) Studio MiniMax-H3: regional compile for the resident released bf16 denoiser beside a streamed conditioner (G4 steady clip 78.0 -> 73.8 s)
- [#21724](https://github.com/unslothai/unsloth/pull/21724) Tests: fix the offload re-plan fake layers broken by the swapped-layer int8 drop
- [#21568](https://github.com/unslothai/unsloth/pull/21568) Studio: reserve the spilled Qwen4 MTP scratch for MTP+Ngram too
- [#21598](https://github.com/unslothai/unsloth/pull/21598) Studio INT8: the deferred CUTLASS race never makes a render wait (A100-40 FLUX.2 klein 4B INT8 N=1 32 -> 81 img/min)
- [#21570](https://github.com/unslothai/unsloth/pull/21570) Unsloth Studio: lookup tables charged to VRAM on dGPU placements beside a ROCm APU
- [#21718](https://github.com/unslothai/unsloth/pull/21718) Studio video batch: Auto batches a compiled Low VRAM LTX-2.5 load eager (4 concurrent clips 3.09x, 2 clips 1.82x on A100-80)
- [#21354](https://github.com/unslothai/unsloth/pull/21354) Unsloth Studio: Windows full GPU offload keeps context checkpoints so Qwen4 stops re-reading the whole chat every turn, and reads prompts in 2048-token chunks
- [#21721](https://github.com/unslothai/unsloth/pull/21721) FSDP2 row-sharded embedding: handle ranks with an empty batch or an empty shard
- [#21715](https://github.com/unslothai/unsloth/pull/21715) Block compile: settle Triton MoE kernel configs before the first trace
- [#21708](https://github.com/unslothai/unsloth/pull/21708) Keep fused LoRA kernels when PEFT bias is all or lora_only
- [#21700](https://github.com/unslothai/unsloth/pull/21700) Studio: LoRA base precision (FP8 LoRA, FP8, NVFP4, MXFP4) and QAT scheme for LLM / VLM training
- [#21706](https://github.com/unslothai/unsloth/pull/21706) vLLM weight sync: send persistent buffers (Gemma 4 layer_scalar, router e_score_correction_bias)
- [#21713](https://github.com/unslothai/unsloth/pull/21713) Studio: keep {{$time}} stable within a chat so the prompt cache is reused
- [#21695](https://github.com/unslothai/unsloth/pull/21695) Tests: drop the duplicate has_real_cuda import in the FP8 one-column grid test
- [#21719](https://github.com/unslothai/unsloth/pull/21719) Muon half-Gram: cuBLAS for DDP replicas, per-call OOM fallback, packing OOM hands the input back
- [#21716](https://github.com/unslothai/unsloth/pull/21716) Pipeline parallel: allow Qwen3.8-Flash-Next (qwen4_exp) under block compile with its 2-GPU evidence
- [#21703](https://github.com/unslothai/unsloth/pull/21703) NVFP4 decode GEMV: fake / traced tensors take the dispatched route, fixed sm_121 routing test
- [#21705](https://github.com/unslothai/unsloth/pull/21705) Studio: keep most of a small-host fp16 Qwen-Image-2.1 Turbo DiT resident on a 15 GB T4 and never graph-replay it (Colab T4 289 -> 33 s per image)
- [#21704](https://github.com/unslothai/unsloth/pull/21704) Block compile: accelerate hooks and checkpoint unwrap follow the rebound forward
- [#21613](https://github.com/unslothai/unsloth/pull/21613) Studio CUDA graphs: keep cast-cache device reads out of captures and recover cleanly from a failed capture
- [#21688](https://github.com/unslothai/unsloth/pull/21688) Studio: batched multi-LoRA training accepts adamw_torch_fused, adamw_4bit_unsloth and adamw_bnb_8bit
- [#21668](https://github.com/unslothai/unsloth/pull/21668) CPU optimizer step: opt-in 4-bit host moments, exact moment pricing in auto_fit
- [#21662](https://github.com/unslothai/unsloth/pull/21662) Block compile: a MoE placement split raises the torch < 2.13 recompile limit per layer kind
- [#21714](https://github.com/unslothai/unsloth/pull/21714) Optimizer comments: describe the bitsandbytes decay order by version
- [#21698](https://github.com/unslothai/unsloth/pull/21698) Studio: offload optimizer state to host RAM and write checkpoints in the background
- [#21712](https://github.com/unslothai/unsloth/pull/21712) Studio: test that batched INT8 W8A8 rows ignore their neighbours
- [#21710](https://github.com/unslothai/unsloth/pull/21710) Native FSDP2 chunked GGUF load: refuse DoRA with the sharded-load message
- [#21699](https://github.com/unslothai/unsloth/pull/21699) Tests: one helper imports bitsandbytes CUDA ops or skips, for both sm86 tests
- [#21684](https://github.com/unslothai/unsloth/pull/21684) GGUF int8 LoRA base: keep codes across rollouts, drop them for block-swapped layers, refuse rank-local shards
- [#21702](https://github.com/unslothai/unsloth/pull/21702) CPU Muon: Newton-Schulz without CPU autocast, bfloat16 Newton-Schulz opt-in, Gram path only for 256+ rows
- [#21690](https://github.com/unslothai/unsloth/pull/21690) Studio: keep the FLUX.2 klein 4B text encoder resident on a fresh 24 GB bf16 load (12% faster per image on L4)
- [#21693](https://github.com/unslothai/unsloth/pull/21693) Block CUDA graphs: drop the pool grad hooks once graphs go off (graphs-off steps 5.6% -> 0.9% slower than never-on on T4)
- [#21683](https://github.com/unslothai/unsloth/pull/21683) GGUF int8 base: inference restore walks the model only after prepare marked it
- [#21696](https://github.com/unslothai/unsloth/pull/21696) Muon half-Gram: OOM / first-epilogue fallback, decline forward AD, jit.trace and autocast, cuBLAS-only graph warmup
- [#21686](https://github.com/unslothai/unsloth/pull/21686) QAT MoE export: per-thread torchao convert device, estimate counts replicated stacks and bake workspace
- [#21654](https://github.com/unslothai/unsloth/pull/21654) LoRA under a mismatched 16-bit autocast with forward AD: keep the input dtype and the tangents
- [#21694](https://github.com/unslothai/unsloth/pull/21694) README: pick the logo by GitHub theme, not OS theme
- [#21685](https://github.com/unslothai/unsloth/pull/21685) Tests: register the path-loaded Muon module so torch.compile can resolve it
- [#21525](https://github.com/unslothai/unsloth/pull/21525) Add native Windows Strata support for Qwen4 GGUFs
- [#21687](https://github.com/unslothai/unsloth/pull/21687) Tests: Muon two-GPU capture test gates on a real CUDA device first
- [#21627](https://github.com/unslothai/unsloth/pull/21627) Studio Qwen-Image-2.1 bf16 on 40 GB cards: free the whole text encoder for oversized requests and refill its host copy in the background (2048 render 43.0 -> 38.7 s on A100-40)
- [#21653](https://github.com/unslothai/unsloth/pull/21653) bf16 SR CPU step: the low-RAM AdamW route bumps DTensor versions like the other CPU routes
- [#21666](https://github.com/unslothai/unsloth/pull/21666) NVFP4 decode GEMV: route 1 to 8 rows through the GEMV on sm_121 (RTX Spark)
- [#21667](https://github.com/unslothai/unsloth/pull/21667) Block compile: rebind globals of functions inside wrapper closures (Qwen4 GGUF layers fell back to eager)
- [#21655](https://github.com/unslothai/unsloth/pull/21655) CPU Muon: Gram-space Newton-Schulz, bfloat16 Newton-Schulz on AMX / Linux Arm BF16
- [#21647](https://github.com/unslothai/unsloth/pull/21647) Studio installer: make a CUDA llama.cpp bundle show its GPU before keeping it
- [#21658](https://github.com/unslothai/unsloth/pull/21658) Risky loader baseline: record the block-compile unpickle import and the Muon half-Gram sibling fallback
- [#21651](https://github.com/unslothai/unsloth/pull/21651) Muon CUDA graph: workspace-clear re-capture, stream restore, per-device capture guard, eager under autocast
- [#21659](https://github.com/unslothai/unsloth/pull/21659) Tests: sm86 bitsandbytes heuristic test skips when the CUDA backend cannot import
- [#21657](https://github.com/unslothai/unsloth/pull/21657) Tests: sm86 bitsandbytes gate test uses its own heuristic cache (ROCm safe)
- [#21536](https://github.com/unslothai/unsloth/pull/21536) Unsloth Studio: the MTP and draft-model KV cache follow the chosen KV cache type
- [#21644](https://github.com/unslothai/unsloth/pull/21644) Decode graphs: keep the default with UNSLOTH_GGUF_PRE_SM80_FUSED=1
- [#21636](https://github.com/unslothai/unsloth/pull/21636) Studio MiniMax-H3-Image on AMD gfx1151: explicit int8 reads the hosted INT8 file and runs W8A8 on the RDNA kernels (15.6x faster than the current int8 path)
- [#21643](https://github.com/unslothai/unsloth/pull/21643) Studio: draft one MTP token for Qwen4 when a launch splits it across CUDA or ROCm GPUs
- [#21650](https://github.com/unslothai/unsloth/pull/21650) Studio sd.cpp: run the text encoder on Metal by default on Apple Silicon (peak footprint 4.96 -> 1.72 GiB on M5)
- [#21649](https://github.com/unslothai/unsloth/pull/21649) Studio Images: recommend a higher-accuracy GGUF quant on CPU-only hosts and Macs when it fits (Q6_K, Q8_0 for FLUX.2 klein 4B)
- [#21638](https://github.com/unslothai/unsloth/pull/21638) Native FSDP2: load packed GGUF blocks per rank when the GGUF is larger than one GPU
- [#21652](https://github.com/unslothai/unsloth/pull/21652) GRPO: pack no-grad old / ref scoring in bins when the autotuner splits the batch
- [#21641](https://github.com/unslothai/unsloth/pull/21641) Studio: sample MTP drafts at T > 0 and let the target verify them by rejection sampling
- [#21634](https://github.com/unslothai/unsloth/pull/21634) GGUF int8 LoRA base: automatic on measured GPUs (sm_89, GeForce sm_86) with room to train
- [#21633](https://github.com/unslothai/unsloth/pull/21633) Tests: ROCm skinny hook check finds the prefill return by its q_len test
- [#21640](https://github.com/unslothai/unsloth/pull/21640) Studio: use every logical CPU on 2-core SMT hosts with no GPU
- [#21642](https://github.com/unslothai/unsloth/pull/21642) Tests: Muon CUDA graph tests gate on the real-CUDA probe
- [#21648](https://github.com/unslothai/unsloth/pull/21648) Studio LTX-2.5: a batched multi-user render encodes all its prompts in one text-encoder request (batch of 4 55.2 -> 37.4 s on A100-40, clips byte-identical)
- [#21639](https://github.com/unslothai/unsloth/pull/21639) Risky loader baseline: record the cpu_adamw_lowmem sibling fallback
- [#21631](https://github.com/unslothai/unsloth/pull/21631) Studio: give a spilled Qwen4 or gemma-4 the expert cache it can afford, and price its MTP floor at the micro-batch that launches
- [#21646](https://github.com/unslothai/unsloth/pull/21646) Muon: symmetric half-Gram Newton-Schulz on A100 / L4 (+8.9% / +13.4% full FT step)
- [#21645](https://github.com/unslothai/unsloth/pull/21645) QAT MoE export: per-thread out-of-place bake scope, count baked expert copies in the writer estimate
- [#21637](https://github.com/unslothai/unsloth/pull/21637) Studio video: Wan 2.2 A14B INT8 on T4 reads the hosted INT8 checkpoint as fp16 W8A8 instead of converting the dense experts (fixes the host OOM on a 51 GB host)
- [#21635](https://github.com/unslothai/unsloth/pull/21635) Studio multi-GPU: DDP keeps offload layers (block swap), as Core does
- [#21623](https://github.com/unslothai/unsloth/pull/21623) Muon 8-bit momentum: resume without widening the int8 codes
- [#21629](https://github.com/unslothai/unsloth/pull/21629) Block compile: keep MoE expert placement in Dynamo's guards; block compile Qwen4 MoE again
- [#21632](https://github.com/unslothai/unsloth/pull/21632) bitsandbytes fused 4-bit decode GEMM on GeForce sm_86 (RTX 3090: +24-28% batched decode)
- [#21626](https://github.com/unslothai/unsloth/pull/21626) FP8 one-column route: add the bias before narrowing to X.dtype
- [#21604](https://github.com/unslothai/unsloth/pull/21604) Studio: GGUF int8 base setting (Auto / On / Off) for LoRA on a GGUF file
- [#21537](https://github.com/unslothai/unsloth/pull/21537) Unsloth Studio: price GDN replay state instead of rollback copies in the MTP reserve on llama.cpp b12676+
- [#21620](https://github.com/unslothai/unsloth/pull/21620) Muon 8-bit: request fp fusion on the Triton launches and comment the constexpr flags
- [#21535](https://github.com/unslothai/unsloth/pull/21535) Unsloth Studio: replay a stopped thought once, not twice, so the next Qwen4 turn rereads half as much
- [#21624](https://github.com/unslothai/unsloth/pull/21624) NVFP4 decode GEMV: fall back when the driver refuses a launch; fused route declines bf16 scales on old Triton below sm80
- [#21590](https://github.com/unslothai/unsloth/pull/21590) Muon: replay the LoRA Newton-Schulz step as a CUDA graph
- [#21612](https://github.com/unslothai/unsloth/pull/21612) Decode CUDA graphs: keep packed GGUF MoE decode eager below sm80
- [#21611](https://github.com/unslothai/unsloth/pull/21611) Studio: prefer the Vulkan llama.cpp prebuilt on Krackan Point APUs (gfx1152 / gfx1153)
- [#21618](https://github.com/unslothai/unsloth/pull/21618) Studio Qwen-Image-2.1 FP8: run the timestep conditioning Linears weight-only (LPIPS vs bf16 0.128 -> 0.080 on Turbo)
- [#21600](https://github.com/unslothai/unsloth/pull/21600) GGUF packed LoRA: opt-in rotated int8 frozen base (UNSLOTH_GGUF_LORA_INT8=1)
- [#21622](https://github.com/unslothai/unsloth/pull/21622) Tests: GGUF CPU-to-CUDA shared-graph test no longer depends on test order
- [#21619](https://github.com/unslothai/unsloth/pull/21619) Studio: size Auto context to RAM on CPU hosts Auto missed, and let small models use more of it
- [#21614](https://github.com/unslothai/unsloth/pull/21614) Studio INT8: eager chunked GEMM writes into one output buffer instead of concatenating chunks (up to 43% lower per-Linear peak at long sequences)
- [#21547](https://github.com/unslothai/unsloth/pull/21547) Unsloth Studio / Desktop: let the transformers 5.26 install pin huggingface-hub 2.x and kernels 0.19 so Qwen4 can load, and drop the custom-code option a tokenizer-only repo can't use
- [#21610](https://github.com/unslothai/unsloth/pull/21610) Fix the precision-conflict loader fixture after the GGUF host-RAM packed switch
- [#21561](https://github.com/unslothai/unsloth/pull/21561) CPU optimizer step: 8-bit blockwise moments for the low-RAM fallback; bf16 moments decay
- [#21583](https://github.com/unslothai/unsloth/pull/21583) QAT on MoE expert stacks across GPUs: EP / TP / FSDP2 fixes
- [#21621](https://github.com/unslothai/unsloth/pull/21621) FP8 one-column block grid: tag the scale for compiled views, keep X.dtype, host weights skip Triton
- [#21615](https://github.com/unslothai/unsloth/pull/21615) compressed-tensors FP8 / NVFP4: merge after a dtype cast rounds once, meta-safe moves, shared tensors kept
- [#21616](https://github.com/unslothai/unsloth/pull/21616) Tests: FP8 one-column grid and Muon 8-bit GPU tests gate on the real-CUDA probe
- [#21607](https://github.com/unslothai/unsloth/pull/21607) Risky-loader baseline: record the portable-resume AdamW4bit fallback
- [#21599](https://github.com/unslothai/unsloth/pull/21599) Studio Export: a CPU-only host exports LoRA adapters (LoRA Only, GGUF LoRA for llama.cpp)
- [#21601](https://github.com/unslothai/unsloth/pull/21601) Decode gate: forward AD at decode rows, function modes and fake weights before any pointer, cold multi-GPU scan
- [#21606](https://github.com/unslothai/unsloth/pull/21606) int8 LoRA base: automatic on GeForce RTX 40 (sm_89) and RTX 30 (sm_86)
- [#21603](https://github.com/unslothai/unsloth/pull/21603) Studio streaming: seed the prefetch order for block_level streamed denoisers (Wan 2.2 A14B expert switch -41%)
- [#21609](https://github.com/unslothai/unsloth/pull/21609) adamw_4bit CPU level codes: keep the compare loops under torch.compile
- [#21608](https://github.com/unslothai/unsloth/pull/21608) AsyncDistillation fp32 head: no autocast probe inside torch.compile (torch < 2.12 fullgraph)
- [#21596](https://github.com/unslothai/unsloth/pull/21596) Tests: vision DPO dedup test scores only the completion tail (8.2 GB to 1.5 GB)
- [#21591](https://github.com/unslothai/unsloth/pull/21591) Muon: opt-in 8-bit blockwise momentum with stochastic rounding (optim = "muon_8bit")
- [#21597](https://github.com/unslothai/unsloth/pull/21597) Tests: FSDP2 capacity tests load fsdp2_perf instead of depending on test order
- [#21580](https://github.com/unslothai/unsloth/pull/21580) FP8: route one-column block scale grids (in_features <= block size) as block scales, not per-row
- [#21588](https://github.com/unslothai/unsloth/pull/21588) AdamW4bit on DTensors: bump DTensor versions, distinct rounding seeds per shard; portable resume of its 4-bit state
- [#21593](https://github.com/unslothai/unsloth/pull/21593) GGUF: a dense load that would not fit host RAM loads packed instead of being OOM-killed
- [#21574](https://github.com/unslothai/unsloth/pull/21574) FP8 / NVFP4 frozen bases: dtype casts keep quantized storage, fp8_lora base forward follows autocast
- [#21592](https://github.com/unslothai/unsloth/pull/21592) Native FSDP2: save a trust_remote_code model with its own auto_map and modeling file
- [#21595](https://github.com/unslothai/unsloth/pull/21595) adamw_4bit_unsloth on CPU: step through unsloth_zoo's native fused step when it is available
- [#21579](https://github.com/unslothai/unsloth/pull/21579) Cross entropy: reject out-of-vocabulary labels with a device-side assert
- [#21587](https://github.com/unslothai/unsloth/pull/21587) Native FSDP2: row-shard the input embedding under partial CPU offload
- [#21589](https://github.com/unslothai/unsloth/pull/21589) adamw_4bit_unsloth on CPU: pick the 4-bit level codes without 15 full-size compares
- [#21439](https://github.com/unslothai/unsloth/pull/21439) AsyncDistillation fused JSD: keep TRL's loop inside torch.compile, keep no failed-call frames, honour the fp32 head switch
- [#21584](https://github.com/unslothai/unsloth/pull/21584) Expert parallel: an idle rank leaves per-expert list experts without gradients
- [#21572](https://github.com/unslothai/unsloth/pull/21572) Diffusion placement tests: expect the encoder park on the idle second card
- [#21440](https://github.com/unslothai/unsloth/pull/21440) Merged QAT-LoRA fused tail: reciprocals at import, per-row needs two columns like torchao, setup errors fail the tests
- [#21441](https://github.com/unslothai/unsloth/pull/21441) NVFP4 linear: read negative views by value, bf16 on T4 that assembles on every Triton, scope a failed GEMV launch
- [#21586](https://github.com/unslothai/unsloth/pull/21586) FP8GroupedLinear fallback backward: one weight buffer for fp32 activations; weight-value test on CUDA
- [#21456](https://github.com/unslothai/unsloth/pull/21456) Native FSDP2: shard frozen load_in_fp8 (torchao Float8Tensor) weights
- [#21436](https://github.com/unslothai/unsloth/pull/21436) GGUF shared graph: claim it only where some Linear can run the shared ops
- [#21562](https://github.com/unslothai/unsloth/pull/21562) Tests: prefetch the MoE config the pp x fsdp2 gloo ranks load offline
- [#21581](https://github.com/unslothai/unsloth/pull/21581) Batched MoE LoRA: an out-of-memory grouped probe is no verdict, probe again later
- [#21564](https://github.com/unslothai/unsloth/pull/21564) Lion / AdEMAMix routing: keep bitsandbytes' launch for small weights; cheaper per-weight launches
- [#21555](https://github.com/unslothai/unsloth/pull/21555) Studio sm75 INT8: launch the CUTLASS GEMM from compiled graphs (T4 Qwen-Image-2.1 compiled -7.6% per image)
- [#21582](https://github.com/unslothai/unsloth/pull/21582) Tests: vLLM sync FSDP2 gloo test takes its port from the shared rendezvous helper
- [#21576](https://github.com/unslothai/unsloth/pull/21576) FSDP2 auto CPU offload: price gathered packed GGUF and FP8 codes at one byte, not param_dtype
- [#21577](https://github.com/unslothai/unsloth/pull/21577) Studio multi-GPU: refuse Muon / Adafactor on expert LoRA under expert parallel, and an interleaved pipeline without micro-batches, before launch
- [#21566](https://github.com/unslothai/unsloth/pull/21566) Tensor parallel: hash the first batch without importing the context parallel stack
- [#21578](https://github.com/unslothai/unsloth/pull/21578) Studio tests: skip the tiny MiniMax-H3 release tests when torchvision is missing
- [#21575](https://github.com/unslothai/unsloth/pull/21575) Residual stream width: GLM-5.3-Flash, and any family whose config carries hyper-connection fields
- [#21573](https://github.com/unslothai/unsloth/pull/21573) AsyncGRPO refuses a fast_inference engine that spans ranks
- [#21557](https://github.com/unslothai/unsloth/pull/21557) Inkling-2 loop layers: leave them to optimizer.step() under the in-backward CPU optimizer step
- [#21559](https://github.com/unslothai/unsloth/pull/21559) Expert parallel: gather float8 / e8m0 experts as uint8
- [#21567](https://github.com/unslothai/unsloth/pull/21567) FP8GroupedLinear fallback: backward uses the forward's exact weight values under autocast
- [#21558](https://github.com/unslothai/unsloth/pull/21558) Native FSDP2 / TP resume: load transformers 5 full checkpoints saved in the converted (per-expert) layout
- [#21495](https://github.com/unslothai/unsloth/pull/21495) PiSSA and Studio TF32 scopes: toggle whichever TF32 API is live (torch 2.9+ refuses to mix them)
- [#21563](https://github.com/unslothai/unsloth/pull/21563) Native FSDP2: shard frozen fine-grained FP8 weights when they would not fit replicated
- [#21560](https://github.com/unslothai/unsloth/pull/21560) Tests: AdamW4bit rounding seeds ignore weights without a gradient (state offload chunks)
- [#21502](https://github.com/unslothai/unsloth/pull/21502) Expert parallel: allow Muon / Adafactor on per-expert list layouts, which keep whole expert tensors
- [#21551](https://github.com/unslothai/unsloth/pull/21551) Studio multi-GPU: park the text encoder on the idle second card when both splits decline
- [#21487](https://github.com/unslothai/unsloth/pull/21487) torchao 8-bit Adam (adamw_torch_8bit): step its own state on Unsloth's Triton 8-bit Adam
- [#21556](https://github.com/unslothai/unsloth/pull/21556) vLLM weight sync gathers native FSDP2 DTensors
- [#21499](https://github.com/unslothai/unsloth/pull/21499) VLM token balancing: ranks install the balanced sampler only when they all computed the same lengths
- [#21503](https://github.com/unslothai/unsloth/pull/21503) Parallel: refuse Muon / Adafactor under expert parallel with trainable experts
- [#21490](https://github.com/unslothai/unsloth/pull/21490) Resume: record the rank set and DCP shards, refuse a checkpoint that lost one
- [#21498](https://github.com/unslothai/unsloth/pull/21498) int4 QAT expert stacks train on the values the export stores
- [#21500](https://github.com/unslothai/unsloth/pull/21500) Packed GGUF offload_layers auto: plan against host RAM, since packed loads have no disk tier
- [#21501](https://github.com/unslothai/unsloth/pull/21501) FSDP2 x TP: pick the DCP process group from every parameter mesh, not the first
- [#21496](https://github.com/unslothai/unsloth/pull/21496) AsyncDistillation: the empty-teacher loss is 0, not NaN, in fp16
- [#21492](https://github.com/unslothai/unsloth/pull/21492) Residual stream width: count DeepSeek-V4.1's hc_mult hyper-connection streams
- [#21494](https://github.com/unslothai/unsloth/pull/21494) Pipeline parallel: train Qwen4-MoE (Qwen4-35B-A3B) like Qwen4Exp
- [#21497](https://github.com/unslothai/unsloth/pull/21497) FP8GroupedLinear fallback: backward multiplies in the dtype the forward ran in under autocast
- [#21459](https://github.com/unslothai/unsloth/pull/21459) Pipeline parallel: allow interleaved1f1b with DDP-style data parallel replicas
- [#21493](https://github.com/unslothai/unsloth/pull/21493) Installed bitsandbytes: run Lion and AdEMAMix on Unsloth's Triton kernels
- [#21548](https://github.com/unslothai/unsloth/pull/21548) Studio: deferred int8 CUTLASS race units give way to a render in idle spells
- [#21545](https://github.com/unslothai/unsloth/pull/21545) Studio training: MiniMax-H3 int8 LoRA stays eager instead of compiling the torchao weight-only blocks
- [#21541](https://github.com/unslothai/unsloth/pull/21541) Studio tests: keep the H3 multi-GPU fake checkpoints sparse on Windows
- [#21542](https://github.com/unslothai/unsloth/pull/21542) Check batched video clips against their solo inputs exactly on every CPU
- [#21544](https://github.com/unslothai/unsloth/pull/21544) Studio ROCm: Windows explicit int8 runs the hosted ConvRot file on the eager RDNA W8A8 kernels when no compiled tier engages
- [#21540](https://github.com/unslothai/unsloth/pull/21540) Studio: center-crop FLUX.3 edit references to the token grid
- [#21534](https://github.com/unslothai/unsloth/pull/21534) Pin host RAM in the MiniMax-H3 sd.cpp matrix tests
- [#21539](https://github.com/unslothai/unsloth/pull/21539) Studio ROCm: Windows reads the hosted int8 ConvRot DiT although torchao is stubbed
- [#21533](https://github.com/unslothai/unsloth/pull/21533) Studio H3-Image: strided attention and fused q/k norm + RoPE on fp16 cards (T4), INT8 attention On reaches them
- [#21531](https://github.com/unslothai/unsloth/pull/21531) Studio: seed the bf16 Qwen-Image-2.1 default-tier peak so a fresh 40 GB load keeps its text encoder resident
- [#21529](https://github.com/unslothai/unsloth/pull/21529) Studio: LTX-2.5 low-RAM VAE runs its fused decode and prices float32 activations

#### 🐛 New Issues
- [#21543](https://github.com/unslothai/unsloth/issues/21543) [Feature Request] Add MLX runtime support for `qwen4_moe` architecture (`unsloth/Qwen4-35B-A3B-MLX-4bit`) `feature request` 💬2
- [#21763](https://github.com/unslothai/unsloth/issues/21763) [Bug] ROCm: bnb_shim aborts in rocprofiler by opening a second libamdhip64.so 💬1
- [#21711](https://github.com/unslothai/unsloth/issues/21711) [Bug] Qwen4 won't load / sits on "Finding a GPU layer split that fits in memory" `feature request` `bug` 💬1
- [#21663](https://github.com/unslothai/unsloth/issues/21663) [Bug] I can't load the model using the `ik_llama.cpp` inference engine. `feature request` `bug` 💬1
- [#21660](https://github.com/unslothai/unsloth/issues/21660) [Bug] Tool Calling nudges prompt model to "continue" `feature request` `bug` 💬1
- [#21552](https://github.com/unslothai/unsloth/issues/21552) [Bug] XPU: gradient checkpointing triggers GPU page faults → TDR → DEVICE_LOST on Arc B390 (Xe3) `feature request` `bug` 💬1
- [#21768](https://github.com/unslothai/unsloth/issues/21768) [Feature] Download image model files in parallel instead of serially
- [#21764](https://github.com/unslothai/unsloth/issues/21764) [Bug / Feature] Unsloth not Accessing Traditional Lightweight TTS Engine `feature request` `bug`
- [#21745](https://github.com/unslothai/unsloth/issues/21745) GGUF training - notebook? python code? examples?
- [#21630](https://github.com/unslothai/unsloth/issues/21630) [Feature] Please add Basalt inference engine for Unsloth Studio on Windows `feature request`
- [#21628](https://github.com/unslothai/unsloth/issues/21628) [Feature] Request unsloth support for Dion3 (NorDion2) optimizer for training `feature request`
- [#21605](https://github.com/unslothai/unsloth/issues/21605) [Bug] Possible false positive for dot command inside a quoted Python heredoc
- [#21549](https://github.com/unslothai/unsloth/issues/21549) [Bug] Auto or any other option that has mmap causes unsloth to not use RAM at all for Qwen4 31B-A3B `feature request` `bug`
- [#21554](https://github.com/unslothai/unsloth/issues/21554) [Bug] Your GPU not detected! APP crash qwen4 start `feature request` `bug`
- [#21546](https://github.com/unslothai/unsloth/issues/21546) [Feature] Auto / Adaptive" Sampling Mode (Learned Decoding Heads & Dynamic Samplers) `feature request`

#### 🔒 Closed Issues
- [#21552](https://github.com/unslothai/unsloth/issues/21552) [Bug] XPU: gradient checkpointing triggers GPU page faults → TDR → DEVICE_LOST on Arc B390 (Xe3)

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,230 · **Open issues:** 453 · **Last push:** 10h ago

On December 6, 2026, AIBrix had a routine maintenance day with no new releases or issues reported. The most notable developments included the merging of two performance-enhancing pull requests: #3748 focuses on reusing per-stream empty ProcessingResponse during ResponseBody pass-through, while #3747 omits redundant external processing BodyMutation when the request body remains unchanged. These improvements aim to optimize processing efficiency within the framework.

#### ✅ Merged PRs
- [#3748](https://github.com/vllm-project/aibrix/pull/3748) [Perf] Reuse per-stream empty ProcessingResponse on ResponseBody pass-through
- [#3747](https://github.com/vllm-project/aibrix/pull/3747) [Perf] Omit redundant ext_proc BodyMutation when ReqBody is unchanged

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,636 · **Open issues:** 714 · **Last push:** <1h ago

On December 6, 2026, there were no new releases for Semantic Router. However, several important changes were merged, including the new feature (PR #8002) that allows the dashboard to be served under a path prefix while refusing any config changes when in read-only mode. Additionally, PR #8113 made strides in aligning ROCm wheel stage assertions and PR #7850 fixed a critical bug by preserving exact L1 cache entries on max-age misses. Among the newly reported issues, #8099 stood out as a significant bug, where the vllm-sr request chat could not authenticate to API-key-protected listeners, prompting urgent attention from the development team.

#### ✅ Merged PRs
- [#8113](https://github.com/vllm-project/semantic-router/pull/8113) [Test] Align ROCm wheel stage assertions
- [#7347](https://github.com/vllm-project/semantic-router/pull/7347) [Feature] recipe-lab sub 7: label-free diagnosis, calibrated thresholds and the Speed depth proposal
- [#7850](https://github.com/vllm-project/semantic-router/pull/7850) [Bug] Preserve exact L1 cache entries on max-age misses
- [#8002](https://github.com/vllm-project/semantic-router/pull/8002) [Feature] Serve the dashboard under a path prefix, and refuse every config change when read-only
- [#7826](https://github.com/vllm-project/semantic-router/pull/7826) [Bug] Preserve digest-pinned Router images in the Operator
- [#7903](https://github.com/vllm-project/semantic-router/pull/7903) [Bug] Serve bodyless statuses instead of aborting the exchange
- [#7878](https://github.com/vllm-project/semantic-router/pull/7878) [Bug] Ignore the empty reasoning_content that LM Studio sends without reasoning

#### 🐛 New Issues
- [#8141](https://github.com/vllm-project/semantic-router/issues/8141) [Bug] Preserve Matryoshka loss weight assignments when sorting schedules `accepted` `wg/router-models-inference-runtime` 💬4
- [#8099](https://github.com/vllm-project/semantic-router/issues/8099) [Bug] vllm-sr request chat cannot authenticate to API-key-protected listeners `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬4
- [#8082](https://github.com/vllm-project/semantic-router/issues/8082) [Bug] metrics_delta reports negative routing decisions after Prometheus counter reset `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬4
- [#8129](https://github.com/vllm-project/semantic-router/issues/8129) [Bug] Operator leaves retired ServiceAccounts after switching accounts `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬4
- [#8123](https://github.com/vllm-project/semantic-router/issues/8123) [Docs] Blog: Embodied agentic benchmarks on open models with Real2SimLab and System Duo `accepted` `wg/developer-experience-ecosystem` 💬2
- [#8149](https://github.com/vllm-project/semantic-router/issues/8149) [Bug] discard_quality incorrectly counts median responses as below median `bug` `accepted` `wg/evaluation-quality` 💬2
- [#8143](https://github.com/vllm-project/semantic-router/issues/8143) [Bug] SciQ benchmarks put every correct answer at option D `accepted` `wg/evaluation-quality` 💬2
- [#8083](https://github.com/vllm-project/semantic-router/issues/8083) [Feature] Route agent sessions once per instruction, and move them along a ladder of models `enhancement` `accepted` `wg/agentic-context` 💬2
- [#8121](https://github.com/vllm-project/semantic-router/issues/8121) [Bug] Fix stale ROCm Dockerfile assertions in CLI Unit Tests `bug` `accepted` `wg/developer-experience-ecosystem` 💬1
- [#8128](https://github.com/vllm-project/semantic-router/issues/8128) [Feature] Separate Codex approval wait from tool execution in Router Replay `enhancement` `accepted` `ready-for-dev` `wg/developer-experience-ecosystem` 💬1
- [#8165](https://github.com/vllm-project/semantic-router/issues/8165) [Feature] Circuit breaking for custom System One signal fallback deployments `needs-acceptance`
- [#8162](https://github.com/vllm-project/semantic-router/issues/8162) [Feature] Serve the OpenAI Embeddings API (`/v1/embeddings`) to pinned embedding models `needs-acceptance`
- [#8136](https://github.com/vllm-project/semantic-router/issues/8136) [Feature] Let a decision's model refs override its system prompt per model `needs-acceptance` `wg/mom-routing`
- [#8135](https://github.com/vllm-project/semantic-router/issues/8135) [Feature] Serve operator-defined prompt templates for Responses `prompt` requests `needs-acceptance`
- [#8132](https://github.com/vllm-project/semantic-router/issues/8132) [Feature] Add the remaining 11 image quality and layout indicators for routing `enhancement` `needs-acceptance` `wg/mom-routing`
- [#8126](https://github.com/vllm-project/semantic-router/issues/8126) [Feature] Evaluate replica affinity for repeated Decision 3.0 states `enhancement` `needs-acceptance` `wg/data-plane-networking`
- [#8125](https://github.com/vllm-project/semantic-router/issues/8125) [Feature] Reuse encoded Decision 3.0 text states across batches on one replica `enhancement` `needs-acceptance` `wg/router-models-inference-runtime`
- [#8119](https://github.com/vllm-project/semantic-router/issues/8119) [Feature] Export token usage per decision and listener as Prometheus metrics `needs-acceptance` `wg/data-plane-networking`

#### 🔒 Closed Issues
- [#6434](https://github.com/vllm-project/semantic-router/issues/6434) [Bug] Buffered OpenAI Responses replies with a summary-less reasoning item fail with empty_output_item (502)
- [#7220](https://github.com/vllm-project/semantic-router/issues/7220) [Feature] Route image requests using opt-in quality and layout signals
- [#5882](https://github.com/vllm-project/semantic-router/issues/5882) [Bug] Operator: reconcile clobbers or ignores metadata on owned resources, and points pods at a missing ServiceAccount
- [#5601](https://github.com/vllm-project/semantic-router/issues/5601) [Feature] recipe-lab sub-issue 7: recipe diagnosis and distribution-calibrated thresholds
- [#8019](https://github.com/vllm-project/semantic-router/issues/8019) [Bug] modelservice does not close attached HTTP clients after reload
- [#5941](https://github.com/vllm-project/semantic-router/issues/5941) [Bug] Model runtime: a burst of equal-state one-question requests encodes the state once per request
- [#6179](https://github.com/vllm-project/semantic-router/issues/6179) [Bug] A response cache flush does not outlast a reload, and the Milvus and Qdrant caches never delete expired entries
- [#7834](https://github.com/vllm-project/semantic-router/issues/7834) [Bug] Strict max-age lookups evict valid L1 response cache entries
- [#6935](https://github.com/vllm-project/semantic-router/issues/6935) [Feature] Show each tool call's own time and approval wait in the run view
- [#7987](https://github.com/vllm-project/semantic-router/issues/7987) [Bug] Model runtime: a Box or track question next to answerable ones fails the whole request with 500 on vela2, vela3 and vela3.1-pico
- [#7585](https://github.com/vllm-project/semantic-router/issues/7585) [Docs] Publish d3 decision model integration with HiRoute
- [#7823](https://github.com/vllm-project/semantic-router/issues/7823) [Bug] Operator appends `:latest` to a digest-pinned Router image
- [#7899](https://github.com/vllm-project/semantic-router/issues/7899) [Bug] Bodyless upstream statuses abort the exchange when the gateway writes an empty body
- [#8024](https://github.com/vllm-project/semantic-router/issues/8024) [CI/Build] Show when main moved under a green PR Gate
- [#7445](https://github.com/vllm-project/semantic-router/issues/7445) [Bug] Docker Router keeps serving the old TLS certificate after an atomic renewal
- [#7086](https://github.com/vllm-project/semantic-router/issues/7086) [Bug] The run view, usage and connect misreport blocks, costs, models and side requests
- [#6903](https://github.com/vllm-project/semantic-router/issues/6903) [Bug] Validation gaps, a stop held by tracing, ratings 502s and silent Dashboard save failures
- [#5740](https://github.com/vllm-project/semantic-router/issues/5740) [Bug] The Router does not log why it ended a stream or name the type it refused
- [#6003](https://github.com/vllm-project/semantic-router/issues/6003) [Docs] Track the four Maintainer nominations and roster update
- [#8042](https://github.com/vllm-project/semantic-router/issues/8042) [Bug] vllm-srun silently ignores device, engine and family flags with --models
- [#8121](https://github.com/vllm-project/semantic-router/issues/8121) [Bug] Fix stale ROCm Dockerfile assertions in CLI Unit Tests

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*