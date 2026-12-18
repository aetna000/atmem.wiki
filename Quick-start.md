# Quick start

## Install

```bash
pip install atmem
```

Works on macOS, Linux and Windows with Python 3.10 to 3.13.

## Use it from Python

```python
from atmem import Memory

m = Memory()
m.add("I am allergic to peanuts.", user_id="alex")
m.add("My favourite editor is Neovim.", user_id="alex")
m.add("Actually my favourite editor is Helix now.", user_id="alex")

print(m.search("what food should I avoid?", user_id="alex")["results"][0]["memory"])
# I am allergic to peanuts.
```

The newer editor replaces the old one. You don't have to clean up yourself.

## Give it to your agent (MCP)

Add this to your agent's MCP config:

```json
{
  "mcpServers": {
    "atmem": { "command": "atmem", "args": ["mcp", "--subject", "my-project"] }
  }
}
```

Your agent can now save, search, list and delete memories. See [[MCP tools]].

## Look around

```bash
atmem init        # starts the local dashboard and opens it
atmem status      # shows what's installed and running
```

## For a team

Create a setup key at [atmem.ai/account](https://atmem.ai/account/), then:

```bash
atmem setup --token-stdin --agent my-agent
```

Paste the key when asked. Your agent gets its own key, its own rules and a ready MCP config. See [[Control your agents]].
