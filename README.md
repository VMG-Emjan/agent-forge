# Agent Forge

**Turnkey agent framework installer for Claude Code.** Point it at any
project, get a tailored multi-agent system: designed from real evidence,
installed with approval gates, audited by an independent verifier.

Built for agencies and consultants who set up agent systems on client
projects — repeatably, without copy-pasting prompts.

## What it does

```
/forge-plan "goal"   →  discovery + design report (no files written)
/forge-apply         →  installs exactly the approved plan
/forge-audit         →  scores any framework against the methodology
```

Three-stage pipeline, three independent agents, one hard rule throughout:
**the producer of an output never verifies it.**

## Install

```
/plugin marketplace add <this-repo-or-path>
/plugin install agent-forge
```

## Usage

1. Open the client project in Claude Code.
2. Run `/forge-plan "what the system should achieve"`.
   - `forge-scout` sweeps the project read-only (conventions, data,
     available tools, security boundaries — everything cited).
   - `forge-architect` partitions the work semantically and designs the
     minimum viable agent roster: owners, verifiers, handoff contracts,
     orchestration, verification plan, exact file manifest.
3. Review the PLAN report. Nothing has been written yet.
4. Run `/forge-apply`. `forge-installer` writes exactly the manifest —
   with diffs shown for any existing file — then `forge-auditor`
   independently scores the result.
5. Later, run `/forge-audit` on any project to health-check an installed
   (or hand-built) framework.

## What gets installed

Two possible shapes, chosen by the plan:

- **Subagent framework** — `.claude/agents/*.md` definitions for
  on-demand specialist agents inside Claude Code.
- **Runtime framework** — the `templates/runtime/` kit: persistent,
  scheduled markdown agents with KPIs, heartbeat cycles, a shared
  journal, and activation checklists. Multi-agent installs always
  include the **orchestrator layer**: a conductor that runs the network
  in dependency order from `NETWORK.md` (departments, handoff contracts,
  network-level KPIs) and bundles escalations for the human. No build
  step, no dependencies — pure markdown executed by Claude Code.

## Design guarantees

- **Evidence-first**: no design decision without a cited inspection.
- **Minimum roster**: one agent unless more are justified; 5+ requires
  per-agent justification.
- **Least privilege**: read-only agents never get write tools; only
  verified tools are ever assigned.
- **Approval gates**: every external-effect action (email, API writes,
  deploys, payments) requires human approval. No exceptions.
- **Producer ≠ verifier**: enforced at design time and audit time.
- **PLAN/APPLY separation**: nothing is written until a human approves
  the exact file manifest.

## Repository layout

```
.claude-plugin/     plugin + marketplace manifests
commands/           /forge-plan, /forge-apply, /forge-audit
agents/             forge-scout, forge-architect, forge-installer, forge-auditor
skills/             framework-builder methodology (the core spec)
templates/runtime/  the installable runtime kit (agents, journal, checklists)
```

## License

Commercial. Contact: you@example.com
