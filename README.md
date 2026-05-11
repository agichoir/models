# AGIChoir — Models & Runtimes

Pre-built models and runtime binaries for the [AGIChoir](https://agichoir.com) distributed inference network.

---

## What is AGIChoir?

AI powered by people. Free forever.

A distributed inference protocol that transforms idle computation into verified intelligence. No cloud. No subscription. No data leaves your machine.

> "The network rewards consistency, not power."

---

## Downloads

### Runtime (agichoir-node)

| Platform | Variant | CPU Requirement |
|----------|---------|-----------------|
| Linux | [generic](../../releases/latest) | Any x86_64 (2003+) |
| Linux | [avx](../../releases/latest) | Intel 2nd gen+ / AMD Bulldozer+ (2011+) |
| Linux | [avx2](../../releases/latest) | Intel 4th gen+ / AMD Zen+ (2013+) |
| Windows | [exe](../../releases/latest) | Any x86_64 |
| macOS | [universal](../../releases/latest) | Apple Silicon / Intel |

### Model

| Model | Size | Use |
|-------|------|-----|
| qwen2.5-coder-0.5b-q4.gguf | ~400MB | Code completion, chat, consensus |

---

## How it works

1. **Install** — [Choir Code](https://marketplace.visualstudio.com/items?itemName=agichoir.choir-code) (VS Code) or Choir Node (desktop)
2. **Run** — Downloads model + runtime automatically
3. **Use** — Free local AI. Chat, code completions, inline fixes
4. **Contribute** — Your idle CPU earns credits by staying online

No signup. No API key. No telemetry.

---

## Architecture

```
You ──→ Choir Code (VS Code) ──→ agichoir-node (local)
                                       │
                                       ├── Inference (llama-cpp, native)
                                       ├── P2P Network (libp2p)
                                       ├── Consensus (byte → semantic → execution)
                                       └── Economy (Proof of Presence)
```

Every response can be verified by multiple nodes. Consensus is optional — local inference is always free.

---

## Economy: Proof of Presence

The network rewards those who keep it alive.

- **100 credits/day** (reset every 24h)
- **+1 credit/hour** of uptime (saved permanently)
- **Local chat:** free
- **Consensus chat:** 2 credits (verified by multiple nodes)

A notebook online for 90 days earns more than a GPU server online for 3 days.

---

## Links

- [Website](https://agichoir.com)
- [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=agichoir.choir-code)
- [Manifesto](https://agichoir.com/manifesto)

---

*"Every cycle of computation produces real intelligence. Nothing is wasted."*
