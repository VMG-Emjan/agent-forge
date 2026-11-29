---
description: Install the multi-agent framework from an approved /forge-plan report
argument-hint: [optional: path to a saved plan report]
---

Load the `framework-builder` skill and run it in **APPLY** mode.

Plan source: $ARGUMENTS

Steps:

1. Locate the approved plan: the argument path if given, otherwise the most
   recent PLAN report in this conversation. If neither exists, stop and tell
   the user to run `/forge-plan` first. Never design and install in one shot.
2. Confirm the file manifest with the user before writing anything:
   list every path and whether it is new or modifies an existing file.
   For modified files, read the current content and show the diff summary.
3. Install exactly the manifest via the `forge-installer` agent:
   - Subagent definitions → `.claude/agents/` (or the project's own
     convention if its CLAUDE.md defines one).
   - Runtime frameworks → copy and customize the plugin's runtime kit
     from `${CLAUDE_PLUGIN_ROOT}/templates/runtime/`. Pass this resolved
     absolute path to forge-installer — the installer cannot locate the
     plugin on its own.
4. Report every file written: path, new/modified, one-line summary.
5. Run the `forge-auditor` agent on the installed result and include its
   verdict in the final report. The installer never audits its own work.
6. Execute the first step of the plan's verification plan, or state exactly
   why it cannot run.

Never write files outside the manifest. Never overwrite user files without
showing the diff and getting confirmation.
