# Nick Bell

**Applied AI and automation engineer — Aldershot, UK**

I get language models to do useful work inside real systems, then stay on the hook for whether they keep working. Most of it runs unattended on hardware at home: auth boundaries, failure paths, idempotency, and an honest answer to “did it actually work?”

Self-taught. Day job is HGV driving; the engineering practice is built around a 3:30 start. I ship, then measure.

Open to applied / forward-deployed / AI solutions roles — UK remote or London.

📫 nick.bell2008@googlemail.com

---

## Case studies

### 1. [claude-telegram](https://github.com/NickBell123/claude-telegram) · Python · MIT
Telegram bridge to the real Claude Code CLI — skills, MCP, hooks and working-directory semantics from a phone, plus a bearer-protected localhost push endpoint so cron can DM me.

Wraps the official `claude` binary as a subprocess instead of reimplementing it. Streams `stream-json` back via throttled in-place edits. Single-operator auth boundary, per-chat asyncio locks with targeted cancellation, secret-safe logging. Pytest + GitHub Actions on every push.

Sibling: [grok-telegram](https://github.com/NickBell123/grok-telegram), same architecture for Grok Build.

### 2. [Kore Drinks](https://koredrinks.com) · paid client delivery · live
Took Kore Drinks off Wix onto a static production site, migrated DNS, kept hosting/domain custody, and billed only against written estimates. Two paid invoices; unscoped work written off rather than invented. Site still live; I still operate it.

Repo stays private. Write-up on request. AI/automation for the same client is a separate, unscoped offer — not mixed into the site work.

### 3. Home lab as a production system
Two-box setup: always-on Linux orchestrator (cron, Telegram control plane, cloud models) and a hibernated GPU worker for local inference. Routing policy, privacy split (local model sees images; cloud never gets pixels), and agents that have to succeed or fail cleanly while I am on shift.

One workload is a daily unattended agent against a live exchange API, small real capital, owner-managed risk limits, Telegram report. Another is a read-only market monitor that is not allowed an execution path until the sample is large enough to mean something.

Architecture page on request. No public keys, IPs, or strategy write-ups.

---

## Working with

`Python` `TypeScript` `Claude API / Agent SDK` `MCP` `asyncio` `pytest`
`Linux` `systemd` `SQL` `Next.js` `Convex`

---

## Currently

Building a second paid automation (not another brochure site), then talking to implementation / solutions / forward-deployed teams.
