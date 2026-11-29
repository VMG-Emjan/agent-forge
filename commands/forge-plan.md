---
description: Analyze this project and design a tailored multi-agent framework (design report only, no files written)
argument-hint: [goal description, or path to a brief/requirements file]
---

Load the `framework-builder` skill and run it in **PLAN** mode.

User goal / brief: $ARGUMENTS

Steps:

1. Run Phase 1 (Discovery) on the current project. Use the `forge-scout`
   agent for the read-only project sweep; do not modify anything.
2. Run Phase 2 (Semantic Partitioning) and Phase 3 (Agent Design) via the
   `forge-architect` agent, feeding it the discovery findings.
3. Run Phase 4 (Orchestration) and Phase 5 (Verification Plan).
4. Produce the full PLAN report exactly in the "PLAN mode" output contract
   from the skill, including the **file manifest**.
5. Print the report in the conversation only — PLAN mode never writes
   files, not even the report itself. Tell the user to run `/forge-apply`
   to install it (they may paste or save the report themselves first).

Do not write or modify any files. If the goal is empty, ask for it before
starting discovery.
