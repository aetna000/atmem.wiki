# Benchmarks

## Recall: DolphinBench

DolphinBench checks whether an agent can *use* what it remembers: send the right message, update the right record, book the right meeting. 600 tasks.

| System | Tasks passed |
|---|---|
| **AtMem** | **479 / 600 (79.8%)** |
| Mem0 | 424 / 600 (70.7%) |
| Hindsight | 417 / 600 (69.5%) |
| Honcho | 411 / 600 (68.5%) |
| Built-in memory | 394 / 600 (65.7%) |
| Supermemory | 355 / 600 (59.2%) |

All with the same reader model. Every task: [dataset](https://huggingface.co/datasets/atmem/dolphinbench-routed-v4-20261101).

## Poisoned memory: AtMem Bench

A bad memory gets into shared memory and spreads. Can the system get it out, keep good memories, and stop it coming back?

| System | Incidents fully cleaned up |
|---|---|
| **AtMem** | **144 / 144** |
| Supermemory | 72 / 144 |
| Basic store | 72 / 144 |
| Mem0 | 67 / 144 |

Paper: [AtMem Bench](https://atmem.ai/research/atmem-bench-incident.pdf) · Data: [atmem-bench-incident](https://huggingface.co/datasets/atmem/atmem-bench-incident) · Charts: [atmem.ai/bench](https://atmem.ai/bench)
