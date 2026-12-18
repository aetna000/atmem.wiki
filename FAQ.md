# FAQ

**Do I need an API key?**
No. AtMem runs fully on your machine. A key is only needed if you turn on LLM fact extraction or a hosted embedding model.

**Where is my data?**
In one local SQLite file, in your AtMem home folder. `atmem status` shows where.

**Does it work on Windows?**
Yes. The full test suite runs on Windows, macOS and Linux.

**I use Mem0. How hard is it to switch?**
Change one import line. See [[Switch from Mem0]].

**Can I delete a memory for real?**
Yes. `delete` removes every version and gives you a receipt. The change log keeps a record that it happened, not the content.

**What if an agent learned something wrong?**
Run `atmem incident open --text "..." --contain`. See [[Stop a poisoned memory]].

**Is it free?**
The library is open source under Apache 2.0. Running the gateway yourself is free. [atmem.ai](https://atmem.ai/pricing) has paid plans for managed hosting and teams.

**How do I report a security problem?**
Privately, through [GitHub security advisories](https://github.com/aetna000/atmem/security/advisories/new). See [SECURITY.md](https://github.com/aetna000/atmem/blob/main/SECURITY.md).
