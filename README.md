# Awesome Codex Plugins

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/4/4d/OpenAI_Logo.svg" alt="Codex" width="160" />
</p>

<p align="center">
  <strong>A curated list of plugins, tools, and integrations for Codex.</strong>
</p>

---

## About

This repository is a growing collection of useful plugins for Codex-oriented workflows.

It is intentionally simple for now, but designed to become a polished, community-friendly list.

---

## Plugins

| Name | Description | Link |
|------|-------------|------|
| Ada's Achievements for Codex | Local trophy case with 50 Paper Automata badges and an optional Windows popup and chime. Requires Codex lifecycle hooks and Node.js 22.13+. Install with `codex plugin marketplace add fatgeek/ada-achievements-codex`, then `codex plugin add ada-achievements-codex@ada-local`. | <https://github.com/fatgeek/ada-achievements-codex> |
| Taisly Agent Kit | Publish short-form videos to TikTok, Instagram Reels, YouTube Shorts, X, and Facebook from Codex with the Taisly MCP server and bundled social media posting skill. | <https://github.com/taisly/agent> |
| NotFair | Open-source Codex marketing skill pack with 45 SEO, GEO, paid-media, and analytics workflows plus approval-gated MCP connectors for live account work. Clone the repository and open it as a Codex workspace; `AGENTS.md` routes requests to the relevant `SKILL.md`. | <https://github.com/nowork-studio/notfair-plugin> |
| RunAPI MCP | Run AI model jobs from Codex through RunAPI's MCP server for image, video, music/audio, text-to-speech, and LLM workflows. | <https://github.com/runapi-ai/mcp> |
| Tree Ring Memory Framework | Framework-agnostic, local-first memory lifecycle for AI agents with Rust CLI, SQLite/FTS recall, forgetting, audit, consolidation, and DOX/Revolve adapters. | <https://github.com/TerminallyLazy/Tree-Ring-Memory> |
| Hermes Tweet | Native Hermes Agent plugin for X/Twitter research, monitoring, drafting, follower exports, and approved actions. Install with `hermes plugins install Xquik-dev/hermes-tweet --enable`. | <https://github.com/Xquik-dev/hermes-tweet> |
| codex-profiles | Switch Codex CLI and Desktop accounts with isolated `CODEX_HOME` profile directories instead of copying auth files. | <https://github.com/Ducksss/codex-profiles> |
| Codex Skin Pack Installer | Codex plugin and Skill for installing verified public-safe Codex desktop skin packs with theme validation and restore guidance. Install with `codex plugin marketplace add ChannelerH/codex-skin-packs --ref main --sparse .agents/plugins --sparse plugins/codex-skin-pack-installer`. | <https://github.com/ChannelerH/codex-skin-packs> |
| emet | Grounded web research MCP plugin for Codex with live sources, cited answers, and current-doc lookup; install via `codex plugin marketplace add https://github.com/endgegnerbert-tech/emet`. | <https://github.com/endgegnerbert-tech/emet> |
| agenttrace | Local-first trace analysis and CI regression gates for Codex and AI coding agent sessions. | <https://github.com/luoyuctl/agenttrace> |
| codex-patch-overlay | Patched Codex CLI builds carrying community-requested features upstream hasn't merged yet (live TUI reasoning streaming, completion sound, WebP image input, timed CLI queueing). Install by downloading a release binary (macOS arm64 / Linux x86_64-musl, sha256-checksummed) or via the Nix overlay `github:salty-flower/codex-patch-overlay/latest-release`. | <https://github.com/salty-flower/codex-patch-overlay> |
| Archcore | Spec-driven development and context engineering for AI coding agents, backed by project context in Git. Install with `curl -fsSL https://archcore.ai/install.sh \| bash`; the installer adds the Codex CLI plugin when it finds Codex. | <https://github.com/archcore-ai/archcore> |
| Agent Coordinator | Codex skill for coordinating complex tasks with local workflow state, recovery, and optional specialist agents. Follow the repository's `INSTALL.md`, then invoke `$coordinator`; requires Python 3.11+. | <https://github.com/alanhoff/agent-coordinator> |
| BulkPublish MCP | Social media scheduling and publishing through BulkPublish's MCP server, with team approval workflows. Follow the repository's MCP setup guide; requires a BulkPublish account and connected social channels. | <https://github.com/azeemkafridi/bulkpublish-api> |
| Codex Tasklist | Persistent request queue with a live terminal panel for Codex CLI. Install with `codex plugin marketplace add martinille/codex-tasklist`, then `codex plugin add codex-tasklist@codex-tasklist`; follow the README to review hooks and configure the terminal. | <https://github.com/martinille/codex-tasklist> |
| OrkasVideoStudio | CLI and MCP toolkit for composing and editing videos from editable `plan.json` timelines, with optional paid generation. Follow the repository's source-install and Codex skill setup instructions; generation requires provider credentials. | <https://github.com/Orkas-AI/Orkas-VideoStudio> |
| Grok Bridge | Experimental task handoffs between Codex and Grok Bot. Follow the repository's release-install guide; requires native logins and the community `gbot` client, which uses Grok Bot's private gateway and stored session. | <https://github.com/niharnm/grok-bridge> |
| BestPrice | Greek product search, offer comparisons, and price history through BestPrice's hosted MCP server. Follow the repository's remote MCP or Codex plugin setup guide; public shopping research is read-only and needs no API key. | <https://github.com/TheBestCo/bestprice-mcp> |
| /call-me | Phone calls and texts between Codex and the /call-me mobile app through a hosted service. Follow the repository's local Codex setup and phone-pairing guide; requires a paid mobile subscription. | <https://github.com/radres/call-me> |
| YYLO | Command-line orchestrator for Codex and other coding agents, with task worktrees and review workflows. Install with `npm install -g @yylo/cli`; the Codex backend defaults to unrestricted filesystem access, as documented in its service guide. | <https://github.com/yylo-dev/yylo> |
| multi-llm | Codex plugin for parallel plan and code reviews across multiple coding CLIs. Follow the repository's Codex installation guide; tool calls are pre-approved, and some provider paths disable approval or sandbox protections. | <https://github.com/beastlabai/multi-llm-plugin> |
| Datacircle | Read-only lookup of go-to-market API providers, plans, prices, and benchmarks through a hosted MCP server. Add `https://api.datacircle.dev/mcp` in Codex; no account or API key is required. MCP queries are logged for 30 days. | <https://datacircle.dev> |
| zaDojo | SEO, GEO and AEO plugin with 12 skills (site audits, keyword research, competitor analysis, rank tracking, AI visibility audits) and the hosted zaDojo MCP server. Install with `codex plugin marketplace add zadojo/seo-geo-mcp`, then `codex plugin add zadojo@zadojo` and `codex mcp login zadojo`; Search Console and Google Analytics data are free, SERP, keyword, rank tracking and AI visibility data use pay-as-you-go credits. | <https://github.com/zaDojo/seo-geo-mcp> |
| Taskhold | Hosted task list you share with Codex over MCP: Codex plans each task in steps, reports live progress and blocks with a question you answer from a live board. Run `codex mcp add taskhold --url https://taskhold.com/api/mcp`, then `codex mcp login taskhold`; paid ($12/month) with a 7-day trial. | <https://github.com/gettaskhold/taskhold-plugin> |

> Note: Add focused plugins, tools, and integrations that improve Codex-oriented workflows.

---

## Contributing

Contributions are welcome. When adding a plugin, please include:
- name
- short description
- installation or usage notes
- link to the project or documentation

---

## Status

- Initial version
- Plugin list is currently minimal
- No license section as requested
