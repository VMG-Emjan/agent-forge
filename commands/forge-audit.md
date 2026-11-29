---
description: Audit an existing agent framework against the forge methodology
argument-hint: [optional: path to the framework root, defaults to current project]
---

Load the `framework-builder` skill and run it in **AUDIT** mode.

Target: $ARGUMENTS (default: current project)

Steps:

1. Run the `forge-auditor` agent on the target. It inspects agent
   definitions, tool grants, handoff contracts, approval gates, and
   verification coverage.
2. Output the audit table: rule | pass/fail | evidence (file:line) | fix.
3. Rank findings: CRITICAL (producer≠verifier violations, missing approval
   gates on external-effect actions, invented tools) → HIGH (coverage gaps,
   ownership conflicts, circular dependencies) → MEDIUM (missing success
   criteria, over-fragmentation) → LOW (naming, formatting).
4. End with a one-paragraph verdict: is this framework production-ready,
   and if not, what is the minimum fix list.

Read-only: never modify the audited project.
