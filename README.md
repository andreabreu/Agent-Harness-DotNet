# Agent Harness for .NET: auditable autonomous agents on Postgres

> Every agent decision should be explainable: what it saw, which tool it called, who approved it, and what it cost.

A console + web proof of concept of an agentic system in the style of a "Claude Code harness", built in .NET 8 with Postgres as the single source of truth. The agent runs in a loop (model → tools → model), discovers tools at runtime, delegates to other agents (synchronously or through a queue), runs deterministic workflows with checkpoints and resume, and respects approval policies and token budgets. **All configuration lives in the database**, and every run produces an evidence trail in Markdown + JSONL + JSON.

🇧🇷 Documentação completa em português: [README.pt-BR.md](README.pt-BR.md)

## Why this exists

Getting an agent to work in a demo is easy. Getting it accepted where security, compliance and audit matter is not. This harness focuses on the parts that decide whether an agent can go to production:

- **Decision log**: every step, tool call and policy decision is an event in `run_events`, with the origin of each decision (`tool_policy`, `deny_when`, `approval_when`, `human`, ...).
- **Human-in-the-loop**: approve, edit arguments before approving, deny with a reason (the agent replans), or let the agent ask a question mid-task (`ask_human`).
- **Durable waits**: no human wait is held in memory. Pending requests live in Postgres with an expiry; any instance can resume the run after a restart.
- **Governance**: per-tool policy `auto` / `approval` / `deny`, refined by per-argument rules (e.g. block `rm -rf`, require approval for internal URLs), plus token budgets shared between parent and child agents.
- **Durable execution without Temporal**: leases, heartbeats, atomic child → parent delivery, orphan recovery and tool idempotency (side-effecting calls are never silently repeated).

## Stack

- .NET 8 (also runs on SDK 9/10); single dependency: `Npgsql`
- Models via API: Azure AI Foundry / Azure OpenAI, Anthropic, Foundry Local, Ollama, vLLM
- Postgres 16 (Docker)
- MCP client over stdio; web search via SearXNG, Brave or DuckDuckGo Lite

## Quick start

```bash
cp .env.example .env              # set AZURE_FOUNDRY_ENDPOINT, _API_KEY and _DEPLOYMENT
docker compose up -d              # Postgres on port 5433

cd src/AgentPoc
dotnet run -- setup               # create schema, load agents, tools, workflows and knowledge base
dotnet run -- check               # test tool calling on the configured model
dotnet run -- demo all            # run the demo scenarios and write the evidence
```

No API key? A mock LLM compatible with the Foundry API lets you exercise the harness at zero cost (it follows fixed rules; it is not a model):

```bash
python3 tests/mock_llm.py &
export AZURE_FOUNDRY_ENDPOINT=http://localhost:8765/openai/v1 AZURE_FOUNDRY_API_KEY=test AZURE_FOUNDRY_DEPLOYMENT=mock
cd src/AgentPoc && dotnet run -- demo all
```

Evidence is written to `evidence/` (start with `evidence/INDEX.md`). Each run folder has `timeline.md` (readable timeline with checks), `events.jsonl` (raw events), `summary.json` (metrics) and copies of the files the agents produced.

## Chat and API

```bash
dotnet run -- chat      # terminal: streaming, approvals in the prompt, Ctrl+C cancels the whole turn chain
dotnet run -- serve     # web UI + REST/SSE API on http://localhost:5080
```

Persistent multi-turn conversations, context compaction into a summary, agent memory, background tasks, and cancellation that propagates across instances.

## Demo scenarios (selection)

| Scenario | What it proves |
|---|---|
| `autonomia` | An orchestrator gets only the goal, delegates; specialists discover tools, query the knowledge base, call an HTTP API defined only in the database, write and run code |
| `governanca` | A `run_shell` call needing approval is denied, a `deny` tool is blocked, a run with a small budget is stopped |
| `hitl` | Question answered by another instance after a restart, approve with edits, deny with reason, per-argument rules |
| `hitl_sub` | A sub-agent asks a human; the parent suspends too; another instance answers; the chain resumes bottom-up |
| `retomada` | Simulated crash mid-workflow; resume reuses completed nodes without re-running them |
| `workflow_resiliente` | Lease recovery, pinned workflow versions, retries with backoff, timeouts, cancellation and compensation |

## Configure through the database (no recompilation)

```sql
-- switch an agent's model
update agents set model_id = 'claude_default' where id = 'coder';

-- add an HTTP tool with SQL only
insert into tools (name, description, kind, parameters, policy, config, keywords) values
 ('currency_rate', 'Current rate of a currency against BRL.', 'http',
  '{"type":"object","properties":{"currency":{"type":"string"}},"required":["currency"]}', 'auto',
  '{"method":"GET","url":"https://economia.awesomeapi.com.br/json/last/{currency}-BRL"}', 'exchange dollar euro currency');
```

## Testing

Tested on Linux and macOS with .NET 8 and a real Postgres 16, using the mock LLM: 15 scenarios with 115/115 automated checks, real `kill -9` restart tests, and 185 unit tests (`dotnet test tests/AgentPoc.Tests`). Not yet tested against a live Azure Foundry deployment or the Brave Search API.

## Known limitations

This is a proof of concept: `run_shell` runs on the host (use an ephemeral container in production), tool and knowledge search is full-text (pgvector would add semantic search), there is no authentication or multi-tenancy (the server listens on localhost only), and therefore no record of *who* approved a decision yet. The full list is in [README.pt-BR.md](README.pt-BR.md).
