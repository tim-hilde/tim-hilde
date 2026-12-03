### Hi, I'm Tim

I build LLM systems that have to hold up in production. At [Merlin](https://www.hallomerlin.de) I work on an AI platform for German public administration: a phone assistant and a chatbot that answer citizens' questions for more than 90 municipalities. I came to engineering from philosophy and AI ethics research at TU Berlin; before Merlin I co-led a voice booking system for on-demand buses at TEQYARD.

Some of what I've built at Merlin:

- a real-time voice agent (LiveKit Agents) that takes citizens' calls, finds the responsible department and transfers the call
- a multi-tenant RAG system with an MCP server that makes municipal council documents searchable, from the crawler to the deployment
- evals with LLM role-play callers, LLM judges and replays of real calls, so changes to prompts and code are measured before they ship
- a shared GitHub Actions workflow that runs an agentic code review on every pull request in six repositories

Mostly Python and TypeScript, with Postgres/pgvector, Langfuse, MCP, Next.js and Kubernetes.

### OpenCode

I write most of my code with [OpenCode](https://opencode.ai) and build plugins for it:

| Plugin | What it does | |
| --- | --- | --- |
| [opencode-insights](https://github.com/tim-hilde/opencode-insights) | `/insights` reads your session history and writes an HTML report on how you work with the agent | ![npm](https://img.shields.io/npm/dm/@tim_hilde/opencode-insights?label=npm) |
| [opencode-update-notifier](https://github.com/tim-hilde/opencode-update-notifier) | tells you when a pinned plugin has a newer version, so pinning against npm supply-chain attacks doesn't leave you behind | ![npm](https://img.shields.io/npm/dm/opencode-update-notifier?label=npm) |
| [opencode-keepalive](https://github.com/tim-hilde/opencode-keepalive) | keeps your Mac awake while an agent session is running | ![npm](https://img.shields.io/npm/dm/opencode-keepalive?label=npm) |

The rest of my setup is in my [dotfiles](https://github.com/tim-hilde/dotfiles): OpenCode plugins that show each agent's state in tmux and the CI and review status of its pull requests, plus the skills I use for planning, review and clean-up.

I also publish a full-text RSS feed of the [Claude blog](https://github.com/tim-hilde/anthropic-rss) and a daily digest of [Simon Willison's blog](https://github.com/tim-hilde/simon-rss).

[LinkedIn](https://linkedin.com/in/tim-hildebrandt)
