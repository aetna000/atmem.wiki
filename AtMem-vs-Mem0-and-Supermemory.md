# AtMem vs Mem0 and Supermemory

What you get out of the box, as of December 2026.

| | AtMem | Mem0 (open source) | Supermemory |
|---|---|---|---|
| Works without an API key | **Yes** | No, needs an OpenAI key by default | No, needs a key (cloud) or an LLM provider (local) |
| Runs fully on your machine | **Yes**, one file | Yes, with a local vector store | Cloud, or a closed local binary |
| `add` / `search` / `update` / `delete` / `history` | **Yes**, same calls as Mem0 | Yes | Similar (`add`, `search`, documents) |
| Replaces old facts ("my editor is Helix now") | **Yes** | No, adds only | Yes |
| Local MCP server | **Yes**, `atmem mcp` | Retired (OpenMemory was removed) | Hosted only |
| Local dashboard | **Yes**, no Docker | Needs Docker and Postgres | Not in the local edition |
| See which agents were shown a memory | **Yes**, signed receipts | No | No |
| Pull a bad memory out of every agent at once | **Yes**, `atmem incident` | No | No |
| Per-agent keys and access rules | **Yes** | Server API keys only | Enterprise plans |
| Tamper-evident change log | **Yes**, `atmem verify` | No | No |

## Measured

| | AtMem | Mem0 | Supermemory |
|---|---|---|---|
| DolphinBench, tasks passed | **479 / 600 (79.8%)** | 424 / 600 (70.7%) | 355 / 600 (59.2%) |
| AtMem Bench, poisoning incidents cleaned up | **144 / 144** | 67 / 144 | 72 / 144 |

Same reader model on DolphinBench. Details on [[Benchmarks]].

## Switching

From Mem0, change one import line. See [[Switch from Mem0]].
