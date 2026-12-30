---
name: zero-to-final
description: Use after review feedback or a design change to remove traces of discarded drafts from comments, specs, docs, test names, and UI copy.
---

# Zero to Final

**Would you write this if you had built the final design first?**

Review the whole change from the start of the task. Earlier drafts may already be committed.

Rewrite affected text in its original language. State what happens and why. Drop comparisons, warnings, and phrases like “no longer” that only make sense to someone who saw a draft. Delete redundant comments.

Keep real constraints, compatibility notes, migration steps, and intentional history. If unsure, describe verified behavior without guessing what shipped.

This pass changes wording only. Preserve behavior and test coverage.
