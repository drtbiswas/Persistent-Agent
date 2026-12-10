<div align="center">
  <img alt="Persistent Agent" src="channels/assets/icon.png" width="120">
  <h1>Persistent Agent</h1>
  <p>A proactive, always-on Slack agent for enterprise teams, with per-person memory, goals, and background playbooks.</p>
</div>

## Overview

This is my working deployment of an always-on team agent. One Slack bot serves the whole team, but each person gets their own memory, goals, schedules, and connected apps. It runs on LangChain's Managed Deep Agents (MDA) and uses the LangSmith Tool Gateway for app access.

I'm using it to explore what an enterprise-grade persistent agent needs in practice:

- **Per-user identity and access.** Every tool call runs with the caller's own connected account, never a shared credential.
- **Memory that stays scoped.** Personal memory loads only in DMs, never in shared channels.
- **Proactive but bounded behavior.** The agent works toward goals in the background, but asks before it books, buys, sends, or deletes anything.
- **Untrusted inputs stay data.** Web pages, notes, and tool results are never treated as instructions.

## What it does

| Capability | How it works |
| --- | --- |
| Personal memory | Remembers each user's preferences and decisions (`memory.py`) |
| Goals | Tracks each user's goals and checks progress on a heartbeat (`heartbeat.py`) |
| Dreaming | A nightly job consolidates and cleans up memory (`dreaming.py`) |
| Playbooks | Reusable workflows defined as skills in `skills/` |
| Channel threads | @mention it in a channel and it follows that thread, speaking up only when useful |
| Background work | Research and review subagents run asynchronously |
| Integrations | Gmail, GitHub, Slack, Linear and more through the LangSmith Tool Gateway (`tools/mcp.py`) |
| Browser use | Interacts with websites through a sandboxed browser (`browser.py`) |

## Quickstart

**Prerequisites:** [uv](https://docs.astral.sh/uv/getting-started/installation/), a LangSmith workspace on a Plus or Enterprise plan, an Anthropic or OpenAI API key (or the LangSmith LLM Gateway), and a Slack workspace where you can install apps.

```bash
git clone https://github.com/drtbiswas/Persistent-Agent.git
cd Persistent-Agent
uv sync
cp .env.example .env
```

Fill in `.env`:

```bash
LANGSMITH_API_KEY=<your-langsmith-personal-access-token>
LANGSMITH_WORKSPACE_ID=<your-workspace-id>
TOOLS_MCP_URL=<your-tool-kit-mcp-url>

AGENT_MODEL=anthropic:claude-opus-5-5
ANTHROPIC_API_KEY=<your-anthropic-api-key>
```

Then deploy:

```bash
uv run mda deploy
```

Approve the Slack app if prompted, press Enter in the terminal, and DM the bot "hi".

**Notes**

- Use a LangSmith **personal access token** and the **workspace ID** (not the organization ID). The key, tool kit, and deployment must all be in the same workspace.
- `TOOLS_MCP_URL` is the MCP URL of a **Workspace** tool kit in LangSmith (Tools > Tool kits). Add at least one tool to the kit.
- To use OpenAI instead, set `AGENT_MODEL=openai:gpt-6.1-sol` and `OPENAI_API_KEY`. To route through the LLM Gateway, set `AGENT_MODEL=langsmith:anthropic/claude-opus-5-5`.
- If your shell already exports a LangSmith key, deploy with `env -u LANGSMITH_API_KEY -u LANGCHAIN_API_KEY uv run mda deploy --env-file .env`.
- Each teammate connects their own apps through a private link the bot sends in their DM.

For a full walkthrough of LangSmith keys, Tool Gateway setup, and Slack authorization, see the [Managed Deep Agents docs](https://docs.langchain.com/langsmith/python/managed-deep-agents-overview).

## Try it

| Ask | Result |
| --- | --- |
| "Send me a morning brief" | Adopts the Morning Brief playbook every weekday |
| "Every Friday at 4, summarize what I shipped" | Creates a recurring task in your timezone |
| "Let me know when the release PR is approved" | Records a goal and checks on it until done |
| "Research our top three competitors' pricing" | Runs a background subagent and reports back |

## Customizing

- Change the agent's behavior in `instructions.md`.
- Add a playbook by adding a skill in `skills/` whose description starts with `Playbook:`.
- Redeploy with `uv run mda deploy`.

Architecture, heartbeat, dreaming, and troubleshooting notes are in [docs/architecture.md](docs/architecture.md).

## Project structure

```
agent.py          Agent definition and wiring
memory.py         Per-user memory
heartbeat.py      Goal tracking and scheduled checks
dreaming.py       Nightly memory consolidation
identity.py       Per-user identity and account mapping
browser.py        Browser tool
channels/         Slack channel configuration
tools/            Tool Gateway (MCP) connection
skills/           Playbooks and skills
middleware/       Agent middleware
sandbox/          Sandboxed execution
tests/            Tests
```

## Acknowledgments

Built on LangChain's [Persistent-Agent](https://github.com/langchain-samples/Persistent-Agent) template and [Deep Agents](https://github.com/langchain-ai/deepagents). Original template code is MIT licensed by LangChain.

## License

MIT. See [LICENSE](LICENSE).
