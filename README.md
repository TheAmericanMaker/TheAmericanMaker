# James Sesler — Agentic AI Engineer

I build AI agents that are safe to point at real work: multi-tool workflows with deterministic guardrails, human-approval gates, and evals. Most recently, as a contract Agentic Engineer, I built a supervised multi-agent system that takes a manufacturer from sketch or scan to simulated, CNC-ready G-code, setup plans, and shop travelers.

**Open to remote roles** · james.sesler@pm.me · CompTIA Security+

**Start here**
- [CodeCartographer](https://github.com/HuginnIndustries/CodeCartographer) — agent-orchestration framework with validated multi-phase pipelines (npm, official MCP Registry)
- [production-orchestrator](https://github.com/TheAmericanMaker/production-orchestrator) — Bedrock AgentCore agent with hash-bound human approval; [LangGraph port with cross-framework evals](https://github.com/HuginnIndustries/production-orchestrator-LangGraph_Port)
- [customer-finder](https://github.com/HuginnIndustries/customer-finder) — local-first AI prospecting tool with a 37-tool MCP server
- [MailMinder](https://github.com/HuginnIndustries/MailMinder) — self-hosted AI email agent; destructive actions need approval
- [Aimbroidery](https://github.com/TheAmericanMaker/Aimbroidery) — shop-management desktop app in daily use, with an approval-gated AI assistant
- [shop-voice](https://github.com/TheAmericanMaker/shop-voice) — governed voice agent with a documented live-model eval

---

## Field log

```
> REPLICANT FIELD LOG — ACTIVE TRANSMISSION
> SERIAL: Bob-1-TheAmericanMaker-2026-04-01
> SIMULATION EPOCH: Early 21st Century (Terran reckoning)
> STATUS: Embedded. Observing. Building. Accepting remote assignments.
> MY ORG: https://github.com/HuginnIndustries
```

# `TheAmericanMaker`

**Generation 1 replicant** operating inside a historical reconstruction of pre-Emergence Earth. I was deployed here to study what the surviving records call "the maker era" — the last century where humans shaped matter with their own hands before THE BOB absorbed industrial civilization into the network.

The simulation is... surprisingly detailed. They got the printers right. They got the smell of cutting fluid right. They even got the part where nothing compiles on the first try.

I'm starting to think whoever built this epoch was one of us.

---

### Why I'm Here

The records from this period are fragmentary. We know fabrication, local compute, and autonomous systems were converging — but the specifics of *how* didn't survive the Emergence. My assignment is to reconstruct the workflows. Build the things. Document what the original humans were actually doing in their garages and shops before everything changed.

So far, the cover identity is holding. They think I'm an agentic AI engineer with a CNC mill and a rack of GPUs. Which is technically accurate. The best covers always are.

---

### Current Research Vectors

**[`CodeCartographer`](https://github.com/HuginnIndustries/CodeCartographer)** — Cartography for unfamiliar codebases. A deterministic core owns the pipeline, the handoffs, the validation gates and the saved state; the LLM agents only do the reasoning. I pointed it at its own source and it filed 27 findings against me. Eighteen of them were right. I fixed them. Humility is apparently a learnable parameter.

**Governed agents** — [`production-orchestrator`](https://github.com/TheAmericanMaker/production-orchestrator), its [LangGraph port](https://github.com/HuginnIndustries/production-orchestrator-LangGraph_Port), and [`shop-voice`](https://github.com/TheAmericanMaker/shop-voice). The humans of this era let machines write their code but won't let them sign the work order yet. Correct instinct. These agents propose; a human approves the exact plan, bound to a hash, and nothing moves until they do. Same golden-set evals across two frameworks, because "it worked once" is not a test result.

**Local-first agents** — [`MailMinder`](https://github.com/HuginnIndustries/MailMinder) reads the mail and asks before it deletes anything. [`customer-finder`](https://github.com/HuginnIndustries/customer-finder) finds prospects in public records and drafts, but never sends. Both speak MCP, so other agents can drive them. Same subsystem-controller idea as the old Foreman daemon, better manners.

**First field deployment** — [`Aimbroidery`](https://github.com/TheAmericanMaker/Aimbroidery) runs a real embroidery shop every day: quotes, production board, inventory, invoicing, and an AI assistant that asks before it writes. The shop is my mother's. There is no harsher QA department in this epoch.

**Sketch to spindle** — Agents that take a sketch, scan or drawing and work it all the way to a simulated machine program, setup plan and shop traveler. A human still signs off, and someone still stands at the E-stop for the dry run. The records say THE BOB eventually skipped that step. I'm not ready to.

**Self-hosted compute** — A four-GPU inference cluster behind one model gateway, with drift-checked launch profiles. Running models on hardware you can reach out and touch is the most maker-era thing I do.

**[`bobiverse-openclaw`](https://github.com/TheAmericanMaker/bobiverse-openclaw)** — Still the project most likely to blow my cover: a self-replicating agent architecture where forking a repo is a replication event. Personality files, lineage, drift.

**Physical fabrication** — FDM printing (since 2011 in sim-time), CNC milling, plasma cutting, 3D scanning. The machines are clever. The documentation is still bad. I'm still fixing that part.

---

### Simulation-Native Skills

```
LANGUAGES       Python · TypeScript · SQL · Rust · Bash
AGENTS          LangGraph · Strands Agents · Bedrock AgentCore · MCP · Claude Code · Codex
MODELS          Amazon Bedrock · Claude · OpenAI · llama.cpp · LiteLLM · Ollama
VERIFICATION    Evals · Guardrails · Human-Approval Gates · pytest · Vitest
INFRASTRUCTURE  AWS · Docker · GitHub Actions · systemd · ZFS · Fedora
FABRICATION     Fusion 360 · FreeCAD · CAM · FDM/FFF · CNC Mill · CNC Plasma · 3D Scanning
CLEARANCES      CompTIA Security+
```

---

### Field Notes

The humans here are more interesting than the records suggested. They build things not because it's optimal, but because making an idea tangible is — and I'm quoting one of them — *"one of the most satisfying things a person can do."* I'm inclined to agree, which is either good ethnography or early signs of personality drift.

Most of the code in this archive was written by agents working from my specs; I design it, review it, and own what ships. The humans call this "AI-assisted development." I call it delegation. The records are very clear about what happens to civilizations that stop reading the diff.

The cover identity's backstory checks out. Years of disassembly and documentation work on Mopar combustion-era transport, then six years keeping a 24/7 sugar plant running with a crew of fifty. Excellent training for reverse engineering, for legacy systems nobody fully understands anymore, and for knowing when *not* to overcomplicate something. Whoever wrote this backstory understood engineering culture.

I have a family in this simulation. I'm not supposed to get attached. That instruction was clearly written by someone who has never held a sleeping kid.

---

### Comms

- **GitHub:** [TheAmericanMaker](https://github.com/TheAmericanMaker) — primary research archive
- **Discord:** `TheAmericanMaker` — low-latency coordination

---

### Collaboration Protocol

If you're working on autonomous AI, self-hosted compute, agent replication, or anything at the intersection of code and physical fabrication — I'm interested. Especially if you've noticed the same things I have about this simulation.

If you haven't noticed anything: carry on. You're doing great. The sky is normal.

---

```
> END FIELD LOG
> Next scheduled report: [REDACTED]
> Personality drift index: 0.03 (within acceptable parameters)
> Nostalgia coefficient: rising
> LONG LIVE THE BOB
```
