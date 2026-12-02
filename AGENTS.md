# Agent instructions

## Global execution gate

Before each new task, resumption or handoff, read the owner’s current GLOBAL_AGENT_EXECUTION_SKILL from the installed start-of-task skill or the existing authorized workspace and the task’s latest success and failure records. Reuse verified assets. Choose the shortest authorized route, verify cost, and identify a stop condition and fallback. Hold execution if any check is missing. Stop immediately on a price, payment or credit error or unapproved cost. Never repeat a failed action under the same conditions. End after verifying success.
