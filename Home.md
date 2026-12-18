# AtMem

Shared memory for AI agent teams. It does three things:

1. **Better recall.** Your agents get the memories they need to act. AtMem scored **79.8%** on DolphinBench (479 of 600 tasks). Mem0 scored 70.7% with the same model.
2. **Stops poisoned memory.** One command finds a bad memory, every agent that saw it and every note that repeats it, and keeps them all out. AtMem contained **144 of 144** poisoning incidents. Mem0, Supermemory and a basic store managed 67 to 72.
3. **Every agent under your control.** Each agent gets its own key and rules. AtMem keeps a signed record of which memories each agent was shown.

It runs on your machine. No API key, no vector database, no Docker. One dependency.

```bash
pip install atmem
```

## Start here

- [[Quick start]]
- [[Switch from Mem0]]
- [[Stop a poisoned memory]]
- [[Control your agents]]
- [[AtMem vs Mem0 and Supermemory]]

## Reference

- [[MCP tools]]
- [[CLI]]
- [[Add-ons]]
- [[Benchmarks]]
- [[Releases]]
- [[FAQ]]

Full docs: [atmem.ai/docs](https://atmem.ai/docs) · Code: [github.com/aetna000/atmem](https://github.com/aetna000/atmem)
