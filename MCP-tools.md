# MCP tools

Start the server:

```bash
atmem mcp --subject my-project
```

Your agent sees these tools:

| Tool | What it does |
|---|---|
| `add_memory` | Save a memory |
| `search_memory` | Find memories by meaning |
| `list_memories` | List memories, with filters |
| `delete_memory` | Delete a memory, with a receipt |
| `get_profile` | A short summary of what's known about the user |
| `memory_remember` | Save a memory (AtMem's own form) |
| `memory_recall` | Find memories (AtMem's own form) |
| `memory_list` | List memories |
| `memory_get_record` | Get one memory by ID |
| `memory_get_source` | Get the original words a memory came from |
| `memory_forget` | Delete matching memories |
| `memory_audit` | Show the change log |
| `memory_verify` | Check the log wasn't tampered with |
| `memory_capabilities` | What this server can do |
| `receipts_status` | Are receipts on? |
| `trace` | Who saw a memory, and what they wrote next |
| `governance_workspace` | This agent's identity and rules |

Saving, searching and listing accept `metadata`, `filters`, `agent_id` and `run_id`.

## More tools

```bash
atmem mcp --tools all
```

This also lists graph, persona, episode and capture tools.
