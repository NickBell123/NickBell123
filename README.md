# Nick Bell

**Agent & automation engineer — Aldershot, UK**

I build LLM agents that run unattended against real systems: live trading, market
monitoring, and personal infrastructure. Most of it runs on a cron on hardware in
my flat, and has done for months. I care about the unglamorous half — auth
boundaries, failure paths, idempotency, and being honest about whether the thing
actually worked.

Self-taught, via HGV driving. I ship, then measure.

---

## What I'm building

### [claude-telegram](https://github.com/NickBell123/claude-telegram) · Python · MIT
A Telegram bridge to the Claude Code CLI — full skill/MCP parity from a phone,
plus a bearer-protected localhost push endpoint so cron jobs can DM me.

Wraps the real `claude` binary as a subprocess rather than reimplementing it, so
skills, MCP servers, hooks and working-directory semantics behave exactly as they
do in an interactive session. Streams `stream-json` output back via throttled
in-place message edits.

Single-operator auth boundary, per-chat `asyncio` locks with targeted
cancellation, secret-safe logging, and pytest coverage of auth, rate limiting,
push chunking, renderer streaming and subprocess cleanup — run on every push by
GitHub Actions.

### Pionex AI Trader · Python · *private*
Autonomous daily crypto-spot trading agent. Live since mid-2026 on a
deliberately small $250 of real capital — enough that the failure modes are
real, small enough that being wrong is tuition rather than damage. Scans the
whole board each session, proposes and executes trades against the Pionex API,
and reports to Telegram. Stops stay owner-managed by design — the agent doesn't
get to talk me out of a risk limit.

### Polymarket Monitor · Python · *private*
Daily read-only monitor for Polymarket cold-wallet and smart-money signals.
Deliberately no execution path. Every call is scored against resolution: **8 of 9
resolved correct so far**, on paper. It doesn't graduate to anything larger until
20 markets have resolved — a small sample is not an edge.

### Stock Research Workspace · TypeScript · *private*
Portfolio tracker and research surface over a Convex backend. Daily cron
generates trade proposals; an advisor agent runs on the Claude API against my
actual holdings.

### [prompt-library](https://github.com/NickBell123/prompt-library) · TypeScript
Local-first prompt manager. Next.js, Tailwind, shadcn/ui.

---

## Working with

`Python` `TypeScript` `Claude API / Agent SDK` `MCP` `asyncio` `pytest`
`Convex` `Next.js` `systemd` `Linux` `SQL` `pandas`

---

## Currently

Looking for forward-deployed / applied AI engineering work — the kind where the
job is getting a model to do something useful inside somebody's real, messy
system, and then staying on the hook for whether it keeps working.

📫 nick.bell2008@googlemail.com
