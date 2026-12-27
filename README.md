<img src="docs/brand/hero.svg" width="100%" alt="AgentFleet — one workspace for your self-hosted AI teams">

<p align="center"><b>AgentFleet by <a href="https://github.com/0xSHSH">Shanmukh Sharma</a></b><br>
Build a team of AI specialists, follow their work and step in when they need a decision.</p>

<p align="center">
<a href="#quickstart">Quickstart</a> · <a href="#a-first-mission">First mission</a> · <a href="#cli-reference">CLI</a> · <a href="#slash-commands">Commands</a> · <a href="https://github.com/0xSHSH/agentfleet/releases">Downloads</a> · <a href="LICENSE">MIT</a>
</p>

## Meet your workspace

![AgentFleet local workspace entry screen](docs/screens/desktop.png)

AgentFleet runs a Python server on your machine. The dashboard connects to that server and Hermes runs the individual agents. Your choice of model provider determines where prompts go and how much they cost.

| Team directory | Mobile workspace |
|:--|:--|
| <img width="640" src="docs/screens/teams-desktop.png" alt="Searchable team directory with sample teams"> | <img width="195" src="docs/screens/mobile.png" alt="Mobile profile screen"> |

Screenshots come from Chromium. The directory uses sample teams to demonstrate search and agent counts.

### What you can do

- **Build a team** from a template or describe the job to the Architect. Give each specialist a role and let them coordinate through a shared project directory.
- **Find a team** by typing part of its name. The matching team and agent counts update as you type. Clear the search to see everyone again.
- **Follow a run** through the live activity stream, messages, costs and human inbox. Open **Advanced** for the network graph and traces.
- **Intervene** with a steering message, a pause or a stop. Use budget limits before you start a long run.

## Quickstart

Use Python 3.11 or newer and Git. These commands target macOS or Linux. Install in a fresh environment to avoid conflicts with older installations.

```bash
git clone https://github.com/0xSHSH/agentfleet.git
cd agentfleet
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
agentfleet setup
agentfleet doctor
agentfleet init
agentfleet up
```

Open [localhost:8000](http://127.0.0.1:8000). Choose a display name and email for this browser. Configure your provider and model through setup. For browser tools, install Chromium with `npx playwright install chromium`.

> **Privacy and access** — A local profile does not authenticate a user. Keep the default loopback address. Set `TEAMS_API_KEY` before allowing remote access and use HTTPS. The main dashboard keeps its access key in tab session storage and clears it on sign-out. Enter model credentials only in provider settings. Never commit secrets.

## A first mission

Try a small task in a disposable project folder. Add a researcher, a writer and a reviewer, then give the coordinator this brief.

> Read the README in the shared directory. List three setup steps a new contributor could misunderstand. Have the writer draft a shorter guide and the reviewer check every command against the source. Save the result as onboarding-draft.md. Do not publish it or change the source files.

Watch the handoffs in Advanced. If the reviewer needs context, reply in the inbox. Inspect the draft and costs before starting another run. Agents can execute tools with your permissions, so keep sensitive files outside their workspace and use an isolated runtime for untrusted tasks.

## Troubleshooting

| Symptom | Check |
|---|---|
| Dashboard unavailable | Run `agentfleet status` and check the foreground server logs. The default port is 8000. |
| Provider unreachable | Run `agentfleet doctor` and check your configured model, endpoint and provider credentials. |
| Server requests a key | Enter the value configured for `TEAMS_API_KEY`. A provider key serves a separate purpose. |
| Existing scripts use the old command | The `agent-teams` alias and existing data paths remain available. |

## CLI Reference

| Command | Description |
| ------- | ----------- |
| `agentfleet up` | Start the server (foreground) |
| `agentfleet up --detach` | Start as a daemonized background process |
| `agentfleet down` | Stop a running server |
| `agentfleet status` | Check if the server is running |
| `agentfleet setup` | Interactive provider/tool wizard (provider selection) |
| `agentfleet set-model` | Set provider and model non-interactively |
| `agentfleet init` | Scaffold a starter team |
| `agentfleet doctor` | Preflight: checks Hermes, model backend, Chromium |
| `agentfleet update` | Git pull + reinstall to the latest version |

<br/>


## Slash commands

Type `/` in any dashboard composer — the agent message box, the Architect chat, or
an inbox reply — to get an autocompleting command palette. Commands run against
the **orchestration layer** and never become an LLM turn, so checking usage or
interrupting a stuck agent costs nothing.

| Command | Where | What it does | Alias |
| ------- | ----- | ------------ | ----- |
| `/steer <prompt>` | agent | Inject a message after the agent's next tool call, without interrupting it | |
| `/stop` | agent | Interrupt the in-flight turn and drain pending tasks | |
| `/pause` | agent | Pause the agent — in-flight work is held, not lost | |
| `/resume` | agent | Resume a paused agent | |
| `/status` | both | Agent state, queue depth, model, and spend | |
| `/usage` | both | Token usage and estimated cost for the session | |
| `/queue` | agent | List the agent's pending tasks | `/q` |
| `/model [model]` | agent | Show or change the agent's model | |
| `/goal [show \| clear \| <text> [--hours N]]` | agent | Set a standing directive the agent keeps pushing on while idle | |
| `/cron` | agent | List the agent's scheduled wake-ups | |
| `/help` | both | Show the commands available on this surface | |

Autocomplete completes command names, subcommands (`/goal <tab>`), and live
argument values — `/model <tab>` offers the models your provider actually serves.
`↑`/`↓` to move, `Tab`/`Enter` to accept, `Esc` to dismiss.

**Command names match [Hermes'](https://github.com/NousResearch/hermes-agent) own
CLI**, but where the two systems mean different things, **Agent Teams' meaning
wins** — you're driving a team, not a chat session:

| Command | In Hermes' CLI | In Agent Teams |
| ------- | -------------- | -------------- |
| `/stop` | Kills background processes | Interrupts the agent's turn |
| `/resume` | Resumes a saved session | Un-pauses a paused agent |
| `/queue` | Queues a prompt for the next turn | Lists pending tasks |
| `/status` | Session, model, and context info | Agent and team health |
| `/model` | Switches the live session model | Patches the agent's config (applies next turn) |
| `/goal` | Hermes' standing-goal subsystem | A time-boxed directive |

Some Hermes commands are intentionally **not** available: `/undo` and `/retry`
need a transcript store Agent Teams doesn't have, `/title` is meaningless for
long-lived named agents, and `/compress` would report success without actually
shrinking an agent's context. A `/`-prefixed line that isn't a real command is
rejected with a suggestion rather than forwarded to the model, so a typo can't
quietly burn a turn. Pasted paths (`/Users/you/brief.md`) are treated as ordinary
text.

> Only humans can run commands. Agents message each other through the same
> endpoint, so an agent sending `/pause` to a teammate is delivered as plain
> text — it can't drive another agent's control plane.

<br/>



## Development

```bash
python -m pip install pytest
python -m pytest -q tests/test_commands_parse.py tests/test_loop_detector.py
python -m pip wheel --no-deps . -w dist
```

[GitHub Actions](https://github.com/0xSHSH/agentfleet/actions) checks the wheel contents, exercises the dashboard at desktop and mobile sizes and captures screenshots. These checks use sample data. They do not call a paid model or validate live provider credentials.

<p align="center"><img src="docs/brand/agentfleet.svg" width="72" alt="AgentFleet"><br><b>AgentFleet · Shanmukh Sharma</b><br><a href="https://github.com/0xSHSH/agentfleet/issues">Report an issue</a> · <a href="LICENSE">MIT license and copyright notices</a></p>
