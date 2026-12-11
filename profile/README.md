<img alt="Specivo, a self-hosted project tracker, wiki and AI-safe automation: AI spend per agent, a meeting transcript linked to a decision and an issue, Specivo Speech transcribing two speakers, and the audit log" src="assets/hero.png" width="100%">

## Specivo

Specivo is a self-hosted, open-source alternative to Jira, Confluence and Redmine. It keeps issues, planning, wiki pages, meetings and decisions in one place and links them into a knowledge graph, so a decision can be traced to the meeting where it was made and the issues that carried it out. AI is optional. Teams that want it bring their own model (cloud, local or air-gapped), and AI agents work in Specivo through MCP, with every change they make recorded in the audit log.

**[Website](https://specivo.io/)** · **[Docs](https://specivo.io/docs/)** · **[Self-host with Docker](https://specivo.io/self-host-specivo-docker/)** · **[中文](https://specivo.io/zh-cn/)**

<img alt="One linked trail in Specivo: a meeting quote, the decision taken in it, the issue that implements it, the wiki page that documents it, and an AI agent that reads the whole trail" src="assets/trail.png" width="100%">

### Repositories

| Group | Repository | What it is | License |
|---|---|---|---|
| **Platform** | [specivo](https://github.com/specivo/specivo) | The main product: issues, planning, wiki, meetings and decisions in one knowledge graph, with an MCP server for AI agents. | AGPL&#8209;3.0 |
| **AI agents** | [specivo-agent-skills](https://github.com/specivo/specivo-agent-skills) | Agent instructions for Specivo's MCP server, for Claude Code, Codex, Cursor and Hermes. [Overview](https://specivo.io/agent-skills/) | MIT |
| | [hermes-agent-specivo](https://github.com/specivo/hermes-agent-specivo) | Hermes Agent plugin: issues, wiki and AI cost ledger on a self-hosted Specivo. [Overview](https://specivo.io/hermes-agent/) | MIT |
| | [ai-usage-reporter](https://github.com/specivo/ai-usage-reporter) | Reports AI coding agent token usage and cost to Specivo from local logs. Prompts and code stay on your machine. [Overview](https://specivo.io/ai-usage/) | MIT |
| **Speech** | [specivo-speech](https://github.com/specivo/specivo-speech) | Self-hosted speech-to-text API: transcripts with word timings and speakers, subtitles and realtime recognition. [Overview](https://specivo.io/speech/) | Apache&#8209;2.0 |
| **Migration** | [jira-migration-tool](https://github.com/specivo/jira-migration-tool) | Exports issues, history, attachments, worklogs and sprints from Jira Cloud or Data Center, read-only. | Apache&#8209;2.0 |
| | [redmine-migration-tool](https://github.com/specivo/redmine-migration-tool) | Exports issues, wiki revisions, users and time entries from Redmine's database and converts Textile to Markdown. | Apache&#8209;2.0 |
| | [rt-migration-tool](https://github.com/specivo/rt-migration-tool) | Exports Request Tracker 4.4 to 6.0 tickets with correspondence, history and attachments, read-only. | Apache&#8209;2.0 |
| | [migration-sdk](https://github.com/specivo/migration-sdk) | Python library for writing importers into Specivo from any issue tracker or wiki. | Apache&#8209;2.0 |
| **Libraries** | [django-seo-suite](https://github.com/specivo/django-seo-suite) | SEO metadata for Django: titles, meta tags, canonical URLs, hreflang, JSON-LD, Open Graph and robots.txt. | MIT |

All migration tools are listed on the [migration hub](https://specivo.io/migration-tools/).

### Quick start

1. Run your own instance with the [Docker self-host guide](https://specivo.io/self-host-specivo-docker/).
2. Read the [documentation](https://specivo.io/docs/).
3. Moving from another tracker? Start at the [migration hub](https://specivo.io/migration-tools/).
4. Connecting an AI agent? Install the [agent skills](https://github.com/specivo/specivo-agent-skills).

### License

The Specivo core is licensed under AGPL-3.0. The other repositories carry their own licenses, shown in the table above: Apache-2.0 for the speech service and the migration tools, MIT for the agent tools and django-seo-suite.
