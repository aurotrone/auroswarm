# Auroswarm

Auroswarm is a lightweight multi-agent workflow framework. Build agents, hand off work between them, add guardrails, function tools, and get running quickly. Provider-agnostic: works with OpenAI Responses and Chat Completions APIs plus 100+ other LLMs.

## Why

Two primitives make multi-agent workflows reliable: **agents** (LLMs wired with instructions, tools, and handoffs) and **agent loops** (agents call tools and run until they finish). This package gives you both, with tracing, guardrails, human approval, and sessions built in.

## Features

- **Agent loop**: built-in tools and agents that run until the task is done
- **Handoffs**: route a task to a different agent mid-run
- **Guardrails**: validate inputs and outputs in parallel with the agent
- **Function tools**: turn any Python function into a tool with automatic schema
- **Tracing**: built-in tracing of every step (extensible, with spans you can view or export)
- **Sessions**: keep conversation history across runs, built in
- **Realtime + voice**: speech agents over the same primitives

## Install

```bash
git clone https://github.com/aurotrone/auroswarm.git
cd auroswarm
pip install -e .
```

Python 3.10+. Set the API key for whichever provider you use, for example:

```bash
export OPENAI_API_KEY=sk-...   # or any provider's key
```

## Hello world

```python
from auroswarm import Agent, Runner

agent = Agent(name="Assistant", instructions="You are a helpful assistant")

result = Runner.run_sync(agent, "Write a haiku about recursion in programming.")
print(result.final_output)
```

## Handoffs example

```python
from auroswarm import Agent, Runner

billing_agent = Agent(name="Billing", instructions="Handle billing questions")
refund_agent = Agent(name="Refunds", instructions="Handle refund requests")

triage = Agent(
    name="Triage",
    instructions="Route the user to the right agent",
    handoffs=[billing_agent, refund_agent],
)

result = Runner.run_sync(triage, "I want a refund for my last order.")
```

## Docs

Full documentation lives in `docs`. Start with `docs/quickstart.md`, then `docs/agents.md` and `docs/running_agents.md`.

## License

MIT. See [LICENSE](./LICENSE).
