---
name: merge-world
description: One-time merge of two finalist worlds into merged/L4.md.
disable-model-invocation: true
---
Merge request: $ARGUMENTS (base lineage, then donor lineage, e.g. "L3 L2")

Stop if merged/L4.md already exists.

1. Read report/<base>.md, report/<donor>.md and merged/rulings.md in full.
2. List every fact where the two reports disagree. For any conflict with no
   ruling, or a ruling marked OPEN, stop and ask me. Decide none yourself.
3. Write merged/L4.md with the same sections as a report dossier.
   - The base supplies every figure and date unless a ruling says otherwise.
   - The donor supplies only what the rulings import. Mark each import
     "(from <donor>: <section>)".
   - Authored additions from rulings.md go in their own section, each marked
     "(authored)".
   - Recompute any total an import changes, and show the arithmetic.
4. Write the merged world state to merged/L4.world.json and validate it
   against schema/world_state.schema.json. Fix it until it passes.
5. Open L4.md with a header: "Merged, not selected", both parents' run ids,
   the rulings applied, and the date.
6. Give L4 and both parent reports to the continuity-judge subagent. Show me
   its findings. Fix nothing without asking.
