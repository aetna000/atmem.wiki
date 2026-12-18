# Add-ons

The default install does the three main jobs with one dependency. Add what you need:

| Add-on | Install |
|---|---|
| Better meaning search with a local model | `pip install "atmem[semantic]"`, then `atmem semantic setup` |
| Pydantic AI | `pip install "atmem[pydantic-ai]"` |
| LangChain / LangGraph | `pip install "atmem[langgraph]"` |
| OpenAI Agents, CrewAI, Google ADK, smolagents, Microsoft Agent | `atmem[openai-agents]`, `atmem[crewai]`, `atmem[google-adk]`, `atmem[smolagents]`, `atmem[microsoft-agent]` |
| Encrypted storage | `pip install "atmem[encrypted]"` |
| Postgres, pgvector, Qdrant | `pip install "atmem[storage-backends]"` |
| AtBot, a local helper that suggests memories | `pip install "atmem[atbot]"`, then `atmem atbot setup` |
| AtFlows, cost and trace tracking | `pip install "atmem[atflows]"`, then `atmem init --with-atflows` |
| OpenClaw | `atmem openclaw install` |
| Hermes | `atmem hermes install` |
| AtMem Code, shared memory for coding agents | `pip install "atmem[code]"` |
| Claude Code plugin | [plugins/claude-code](https://github.com/aetna000/atmem/blob/main/plugins/claude-code) |
