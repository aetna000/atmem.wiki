# CLI

`atmem --help` shows the main commands. `atmem --help-all` shows everything.

| Command | What it does |
|---|---|
| `atmem init` | Start the local dashboard |
| `atmem dashboard` | Open the dashboard |
| `atmem status` | What's installed and running |
| `atmem setup` | Give an agent its own key and MCP config |
| `atmem connect` / `atmem login` | Connect an agent key |
| `atmem mcp` | Run the MCP server |
| `atmem remember` | Save a memory |
| `atmem recall` | Find memories |
| `atmem search` | Search memories and the change log |
| `atmem list` | List memories |
| `atmem forget` | Delete memories, with a receipt |
| `atmem incident` | Contain or release a poisoned memory |
| `atmem receipts` | See what each agent was shown |
| `atmem trace` | Who saw a memory |
| `atmem governance` / `atmem workspace` | Agent identity and rules |
| `atmem gateway` | Connect knowledge sources |
| `atmem verify` | Check nothing was tampered with |

`remember`, `recall` and `list` take `--metadata`, `--filters`, `--agent-id`, `--run-id` and `--expires-at`.

Every command has its own help: `atmem incident --help`.
