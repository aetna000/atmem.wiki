# Switch from Mem0

Change one line:

```python
from atmem import Memory  # was: from mem0 import Memory
```

The rest of your code stays the same.

| Mem0 call | Works in AtMem |
|---|---|
| `add(messages, user_id=, agent_id=, run_id=, metadata=)` | Yes |
| `search(query, user_id=, filters=, top_k=, threshold=)` | Yes |
| `get(id)`, `get_all(...)` | Yes |
| `update(id, text)` | Yes |
| `delete(id)`, `delete_all(...)` | Yes |
| `history(id)` | Yes |
| `reset()` | Yes |
| `AsyncMemory` | Yes |
| Filters: `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `nin`, `contains`, `icontains`, `AND`, `OR`, `NOT` | Yes |
| `expiration_date` | Yes |

Results come back in Mem0's shape: `{"results": [{"id", "memory", "score", "metadata", ...}]}`.

## What's different

- **No API key needed.** Mem0 needs an OpenAI key by default. AtMem works offline. If you want an LLM to pull facts out of conversations, turn it on with `Memory(extractor="llm")` and an OpenAI-compatible key.
- **No vector database.** Everything lives in one local file.
- **Old facts get replaced.** "My editor is Helix now" replaces "My editor is Neovim".
- **Deletes leave a receipt.** You can prove a memory was removed.
- **You can pull out a bad memory everywhere at once.** See [[Stop a poisoned memory]].

Full details: [Mem0 compatibility](https://github.com/aetna000/atmem/blob/main/docs/mem0-compatibility.md)
