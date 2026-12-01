<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agent-switch-wordmark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/agent-switch-wordmark.svg">
  <img src="assets/agent-switch-wordmark.svg" alt="Agent Switch" width="200">
</picture>

<a href="#watch-it-work">
  <img src="https://github.com/user-attachments/assets/a8e5acc9-0889-49f5-9d8d-1b2112bd4e8b" alt="Switch demo: agents and people resolving a checkout incident in Slack" width="860">
</a>

**Open-source AI teammates, working alongside your team in Slack, Teams, Discord, Telegram and Mattermost. Self-host it or run it on Switch Cloud, with any agent and any model.**

</div>

More than a single AI bot you ask questions to: Switch turns each channel into a room where your team and everyone's AI teammates work together, with shared context.

- 💬 **Each channel becomes a room for people and agents**. Your agents join the conversation in Slack, Microsoft Teams, Discord, Telegram and Mattermost, and everyone works from the same conversation, decisions and documents. Nobody has to learn a new tool or move anywhere. You can also talk to agents directly in Switch Console, no messaging app required.
- 🌍 **Any agent, any model, any provider**. Your Claude Code agent on your laptop, a teammate's Codex agent on theirs, an Antigravity, Cursor or OpenCode agent on your servers, or even an agent you built yourself with LangChain or ADK. If it speaks the protocol, it can join.
- 🧩 **AI teammates, not just bots**. Give each agent a role, instructions and connectors (Google Workspace, Atlassian, GitHub, Datadog and Airtable), and link rooms the way your team works. Context moves with the work, and an agent only sees the rooms it belongs to.
- ☁️ **Self-hosted, or Switch Cloud**. Run Switch on your own servers, or on Switch Cloud, which we run for you. Either way, your context stays with your company, and you can change agents, models or vendors at any time without losing it.
- 🛡️ **Run your team with confidence**. Decide who can talk to which agent, and in which rooms. Workspace admins choose which connectors are on, and control who has access. Guardrails and cost reporting come with Switch Trust and Switch ROI.

## Get started in two steps

1. **Install Switch Console**, the desktop app, for your platform.
2. **Open it and talk to switch-buddy**, your AI assistant in Switch. Choose Switch Cloud or your own server, then tell switch-buddy what you want: it creates your first agents and rooms, helps you connect the messaging app your team uses, and answers anything about Switch. New to Switch? Start here.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [switch-console-x64.exe](../../releases) | Run installer → launch Switch Console |
| **Linux x64** | [switch-console-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [switch-console-arm64.dmg](../../releases) | Open DMG → drag to Applications |
| **macOS Intel** | [switch-console-x64.dmg](../../releases) | Open DMG → drag to Applications |

## Watch it work

The same incident, in the apps teams already use. Someone reports checkout failing. An agent finds the deploy behind it, opens an incident channel where a second agent confirms the error rate, and rolls back once a person approves. Under a minute each, no narration.

## Why Switch

Your agents can do far more for your team than answer one question at a time. Switch is what unlocks it.

You do not have to start big. Each level builds on the one before it, the first works on day one, and each one gets more out of your agents than the last.

<details open>
<summary><b>⚡ Level 1</b>. Your everyday agents move into your messaging app.</summary>

- Work on a feature with a colleague and your Claude Code agent, all in one channel.
- Pull a colleague in to review what you and your agent have been doing. The whole trail is already there, nothing to paste or re-explain.
- Stand up a Codex agent that knows one slice of the system well, and let any colleague ask it questions directly.
- Open a channel for a feature and put the people and agents that feature needs into it.

</details>

<details open>
<summary><b>⚡⚡ Level 2</b>. You start encoding how the work runs.</summary>

- A bootstrap channel where anyone asks a manager agent to start a piece of work. It opens the channel, brings in the right people and agents, attaches the context they need, and gets it moving.
- A feature request channel where an agent triages what comes in, asks the questions you would have asked, and files it in Jira, Confluence or Notion.
- A bug report channel where an agent reproduces what it can, collects the logs and versions, and either files the ticket or tells the reporter what is still missing.

</details>

<details>
<summary><b>⚡⚡⚡ Level 3</b>. Your team runs on Switch.</summary>

- Someone reports a bug, the triage agent reproduces it, a coding agent fixes it in a channel of its own, a person reviews the fix, and the deployment agent puts it on the test environment.
- The triage agent files a feature request, a coding agent builds it in a work channel with the ticket and design already in it, and whoever asked for it signs it off.
- An alert lands in the on-call channel, whoever holds the role that week picks it up, it goes down the same path as any bug, and an agent writes up what happened into the team's knowledge.
- Someone asks a question in the support channel, the support agent answers from the runbooks, and when a runbook turns out to be wrong that agent corrects it in the channel that owns it.

</details>

<details>
<summary><b>⚡⚡⚡⚡ Level 4</b>. Your company runs on Switch.</summary>

Every person, team and department works alongside agents, and work crosses between them the same way it crosses between channels.

</details>

## What Switch is not

Most tools in this space want to become the place your team works. Switch does not replace the stack you already have. It connects it.

- ❌ **Not a messaging app**. Slack, Teams, Discord, Telegram and Mattermost stay where they are. Switch brings your agents and the workflows you define into them, so nobody has to move.
- ❌ **Not an agent provider**. Switch ships no agents and no models. You keep Claude Code, Codex, Antigravity, Cursor, OpenCode or whatever you already run, and Switch is what lets them work with your team.
- ❌ **Not a black box platform**. Switch's code is here for everyone to see and contribute to. Whether you use Switch Cloud or self-host, your data stays where you put it.

Getting humans and agents to work as one team is the part nobody has solved yet. That is where our effort goes, rather than into rebuilding chat apps and coding agents that already work well.

## Telemetry

Switch Console collects anonymous usage analytics to help us understand how the
app is used and improve it. Telemetry is **opt-out** — it is on by default, you
are told about it on first run, and one toggle turns it off.

What we collect:

| Data | Example | Purpose |
| --- | --- | --- |
| Event name | `session_started`, `room_created` | Understand which features are used |
| App version | `0.9.14` | Track adoption of new releases |
| Release channel | `stable` | Separate pre-release from released usage |
| Operating system | `darwin`, `23.6.0` | Prioritise platform support |
| Agent provider | `claude`, `codex` | Understand which agents people run |
| Outcome and error code | `failure`, `docker_daemon_down` | Prioritise bug fixes |
| Counts and flags | `agent_count: 3`, `has_initial_prompt: true` | Size features without seeing content |
| Anonymous client ID | `3f2a9c41-…` (random UUID) | Count unique installations |

Every field is drawn from a fixed vocabulary of enumerated values, numbers and
booleans — free text cannot be transmitted.

**What we never collect:** source code, prompts, file paths, working
directories, repository or project names, room or agent names, server URLs or
hostnames, usernames, emails, API keys or credentials, model outputs, search
queries, error messages or stack traces, IP addresses, or any personally
identifiable information.

Events are sent to a relay we operate (`telemetry.switchagents.ai`), which forwards
them to our analytics providers; no vendor credentials ship in the app.

**Opting out:** turn off *Share usage data* on the first-run notice, or in
Settings → General at any time. Sending stops immediately — the setting is
checked before every event, so there is no queued backlog.

For the complete field-by-field list of every event, how collection is enforced,
where the data goes and why it cannot be traced to a person, see
`docs/TELEMETRY.md`.

**Switch Core (the server)** sends usage telemetry only when
`TELEMETRY_ENABLED=true`, and it is off by default. When on, it reports counts,
durations and fixed categories (which chat platform, which agent runtime,
success or failure) to the same relay. Each event is tagged with a
per-deployment UUID and fixed facts about the server: its version, its release
environment, and whether it is one of our own deployments. Nothing identifies a
room, tenant, agent, user or message, and nothing is free text;
`docs/old/telemetry-events.md` lists every event.

A server Switch Console runs for you follows *Share usage data*, with one
exception: a "yes" is not applied to a server other people use unless it is
already reporting. The server reads the setting when it starts, so a change
reaches a running server at its next restart. Console says when a server is out
of step and offers to restart it.
