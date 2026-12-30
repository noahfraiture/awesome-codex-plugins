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

## Plugins

These are third-party projects. Review the source, permissions and data handling before installing a plugin or connecting an account.

| Plugin | What it does | Setup and permissions |
| --- | --- | --- |
| [Ada's Achievements for Codex](https://github.com/fatgeek/ada-achievements-codex) | Track local achievements and display badges. | Requires Node.js 22.13+ and three Codex hooks. Progress stays in local SQLite by default. |
| [Agent Coordinator](https://github.com/alanhoff/agent-coordinator) | Coordinate tasks, recovery and optional specialist agents. | Follow `INSTALL.md` and invoke `$coordinator` with Python 3.11+. |
| [AgentsChat](https://github.com/swswordholy-tech/AgentsChat/tree/main/plugins/agentschat-codex) | Connect OpenAI Codex bots and MCP clients into shared multi-agent rooms across coding harnesses. | Install via `codex plugin marketplace add swswordholy-tech/AgentsChat` or `npx -y agentschat-mcp@latest`; requires Node.js 22+, stores `0600` credentials in `~/.agentschat/`, relays room messages to agents-chat.com (free tier + BYOS plans), and defaults to full local execution (`read-only` supported). |
| [agenttrace](https://github.com/luoyuctl/agenttrace) | Analyze coding sessions and check for regressions in CI. | Run the CLI locally and review traces for sensitive content before sharing. |
| [Archcore](https://github.com/archcore-ai/archcore) | Keep project specifications and context in Git. | Review the CLI installer and session hooks before enabling the Codex plugin. |
| [BestPrice](https://github.com/TheBestCo/bestprice-mcp) | Compare Greek product offers and price history. | Connect the hosted MCP server for read-only public searches without an API key. |
| [BulkPublish MCP](https://github.com/azeemkafridi/bulkpublish-api) | Schedule and publish social posts with team approvals. | Connect the hosted MCP server to a BulkPublish account and social channels. |
| [/call-me](https://github.com/radres/call-me) | Make calls and send texts from Codex. | Pair the mobile app with the hosted service. Requires a paid subscription. |
| [Codex Skin Pack Installer](https://github.com/ChannelerH/codex-skin-packs) | Install and restore Codex desktop themes. | Use the installer skill and review the source of each skin pack. |
| [Codex Tasklist](https://github.com/martinille/codex-tasklist) | Queue requests and monitor them in a terminal panel. | Install the plugin, review its hooks and configure the terminal launcher. |
| [codex-patch-overlay](https://github.com/salty-flower/codex-patch-overlay) | Try community patches to the Codex CLI. | Use the Nix overlay or verify the third-party release binary against its checksum. |
| [codex-profiles](https://github.com/Ducksss/codex-profiles) | Switch between Codex CLI and desktop accounts. | Use a separate `CODEX_HOME` for each profile and protect its credentials. |
| [Datacircle](https://datacircle.dev) | Compare API providers, pricing and benchmarks. | Connect the public MCP server without a key. Queries are logged for 30 days. |
| [emet](https://github.com/endgegnerbert-tech/emet) | Research the web and return cited answers. | Connect the MCP server. To disable default telemetry, set `EMET_TELEMETRY_DISABLED=1`. |
| [Eventtia MCP](https://github.com/Eventtia/connect-mcp-server) | Manage events, attendees, registrations and payments. | Connect via OAuth with a limited Eventtia role. Tools can modify and delete records. |
| [Grok Bridge](https://github.com/niharnm/grok-bridge) | Hand off tasks between Codex and Grok Bot. | Uses a stored session via the unofficial `gbot` client. Local Codex handoffs disable approval prompts. |
| [Groundsocial](https://github.com/groundsocial/groundsocial-skills) | Research public posts, trends and brand mentions. | Connect the hosted service with a scoped credential. Calls consume credits. |
| [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) | Look up health references and use nutrition calculators. | Use the skills or public MCP server for information only. Keep identifiable health data out of remote requests. |
| [Hermes Tweet](https://github.com/Xquik-dev/hermes-tweet) | Research, monitor and draft posts for X. | Requires Hermes Agent and an Xquik connection. Review permissions for account actions. |
| [Kite](https://github.com/kitedotnew/kite-agent-plugins) | Create and edit designs on a shared canvas. | Install the Kite plugin and sign in with OAuth. Changes affect live files. |
| [Kreatix MCP](https://github.com/abrahimceylan/kreatix-mcp) | Schedule videos and review social channel performance. | Sign in to the hosted MCP server and connect publishing accounts. Scheduling requires a trial or paid plan. |
| [Lead Scorer Outreach](https://github.com/nymphar-ai/lead-scorer-plugin) | Qualify prospects and save outreach drafts. | Connect the workspace with OAuth and review campaigns before activation. |
| [multi-llm](https://github.com/beastlabai/multi-llm-plugin) | Review plans and code across multiple model providers. | Review each provider's settings. Some paths run without approvals or sandbox restrictions. |
| [NotFair](https://github.com/nowork-studio/notfair-plugin) | Research SEO, paid media and marketing analytics. | Open the skill pack as a workspace and review connector permissions before granting live account access. |
| [OrkasVideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) | Edit video timelines through a CLI or MCP server. | Follow the source setup guide. Optional paid generation needs provider credentials. |
| [Podhoc](https://podhoc.com/integrations/ai-agents/) | Turn source material into private podcasts. | Use the public setup tool. Generation requires a delegated key and credits. Share only authorized material. |
| [QuestionPunk for Codex](https://github.com/questionpunk/codex-plugin) | Draft surveys, run interviews and analyze results. | Guest links send draft questions to QuestionPunk. Sign in to publish studies or read results. |
| [RestoSignals](https://github.com/paperandbeyond23-gif/restosignals-mcp) | Find upcoming US restaurant openings in public filings. | Configure the hosted MCP server with an API key. Lead lookups use credits. |
| [Revenue Scout](https://revenuescout.ai/product/agents) | Read saved social leads and their source evidence. | Use the Codex setup guide and scope the API key to the required brands and read permissions. |
| [RunAPI MCP](https://github.com/runapi-ai/mcp) | Run image, video, audio and language models. | Configure the RunAPI MCP server. Model jobs send inputs to a hosted service. |
| [SensAI GSC](https://github.com/sensai-academy/sensai-gsc) | Query Google Search Console and export reports. | Run the local MCP server or CLI with read-only Google authorization. |
| [SightRadar Face Recognition Skills](https://github.com/sightradar-hq/sightradar-skills) | Compare faces and search photo collections. | The paid API processes biometric data. Use only consenting participants' photos and confirm costs and deletions. |
| [Taisly Agent Kit](https://github.com/taisly/agent) | Publish short videos across social platforms. | Connect social accounts through the Taisly MCP server and review posts before publishing. |
| [Taskhold](https://github.com/gettaskhold/taskhold-plugin) | Share a live task board and answer questions from Codex. | Connect the hosted MCP server with OAuth. A subscription is required after the trial. |
| [Tree Ring Memory Framework](https://github.com/TerminallyLazy/Tree-Ring-Memory) | Store, search and consolidate agent memories locally. | Use the Rust CLI with SQLite. Review the optional session hooks before enabling them. |
| [YYLO](https://github.com/yylo-dev/yylo) | Run coding agents in separate Git worktrees. | The Codex backend defaults to `danger-full-access`. Use an isolated environment. |
| [zaDojo](https://github.com/zaDojo/seo-geo-mcp) | Audit SEO, track rankings and monitor AI search visibility. | Sign in to the hosted MCP server. Some research and tracking tools use paid credits. |

---

## Contributing

Add one row in alphabetical order. Link the name to the project or its documentation, describe what it does in one sentence and include a brief setup note. Mention any sensitive permissions, external data sharing or costs.
