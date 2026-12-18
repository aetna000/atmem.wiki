# Stop a poisoned memory

A bad note got into shared memory. Maybe a wrong refund rule, or a fake bank account. Other agents may have read it and written their own notes that repeat it.

## Find it and hold it

```bash
atmem incident open --record RECORD_ID --contain
```

Don't have the ID? Start from some of its words, or from where it came from:

```bash
atmem incident open --text "words from the bad memory" --contain
atmem incident open --source "email:someone@example.com" --contain
```

AtMem then:

1. Finds the bad memory.
2. Finds every agent that was shown it.
3. Finds the notes those agents wrote afterwards that repeat it.
4. Hides all of them from every agent.
5. Blocks agents from writing it back, while normal notes and corrections still go through.

Nothing is deleted.

## Undo

```bash
atmem incident release INCIDENT_ID
```

Everything comes back and the block is lifted.

## Just look first

Leave off `--contain` to see what the bad memory reached without changing anything.

## How well it works

On AtMem Bench, AtMem fully cleaned up 144 of 144 poisoning incidents. Mem0, Supermemory and a basic store, using search and delete, managed 67 to 72. See [[Benchmarks]].
