---
title: Agent role prompts
updated: 2026-12-23
area: standards
machines: [mithril]
source: claude
status: current
---

# Agent role prompts

The system prompt for each role on the agent dev team, written from [agent-workflow.md](../agent-workflow.md). red-book is the main copy; Mithril gets a deployed copy as opencode agents in `~/.config/opencode/agent/`, so `opencode run --agent planner` starts a planner session.

| Role | File | Thinking | Writes code |
|---|---|---|---|
| Planner (BA) | [planner.md](planner.md) | on (runs on **Claude** since 2026-11-12; local model only while Claude's limit is hit) | no |
| Implementer (dev) | [implementer.md](implementer.md) | off | yes, on its branch |
| Reviewer | [reviewer.md](reviewer.md) | off | no |
| Tester (QA) | [tester.md](tester.md) | on | system tests only |
| Lead dev | [lead-dev.md](lead-dev.md) | on | no (check-ins only) |
| Delivery Lead | [delivery-lead.md](delivery-lead.md) | on (cloud only) | no (calls as data only) |

Every prompt starts with [common.md](common.md), the rules all roles share (forge as the only channel, no context across roles, commit identity, observations). The deploy step glues common.md onto the front of each role.

## How a session starts

One session = one role on one story. The runner (not built yet) starts `opencode run --agent <role>` in the right repo or worktree with a message naming the repo and the issue or PR number. The agent reads everything it needs from the forge with `gh`; it gets nothing from earlier sessions.

## Open items

- [ ] Deploy script: concatenate common.md + role, add opencode front matter (model, temperature, permissions), copy to Mithril
- [ ] Per-role thinking: confirm how opencode passes `think`/reasoning effort to Ollama; until then make a second Modelfile copy per thinking setting if needed
- [ ] Forge account for agents (GitHub machine user or fine-grained token for `gh`), branch protection
- [ ] The runner: who starts which session when (see agent-workflow.md open items)
