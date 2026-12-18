# Control your agents

## Each agent gets its own key

```bash
atmem setup --token-stdin --agent support-bot
```

Every agent has its own key and its own rules. You decide which memory, databases and documents it can read or write. Change it any time at [atmem.ai](https://atmem.ai/). If an agent needs more access, it asks and you approve.

## See what each agent was shown

Every time AtMem gives an agent a memory, it keeps a signed record, called a Context Receipt.

```bash
atmem receipts timeline --since 2h   # what every agent was shown recently
atmem trace RECORD_ID                # who saw this memory, and what they wrote next
```

## Check nothing was tampered with

```bash
atmem verify
```

AtMem keeps a chained log of every change. `verify` tells you if anything was altered.

## Keep secrets out

AtMem refuses memories that contain passwords, keys or tokens. Text from tools, web pages or other agents isn't trusted automatically.
