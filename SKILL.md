---
name: zero-to-final
description: Refresh existing docs, specs, and comments against current code, or remove draft history and excess wording before handing off a change.
---

# Zero to Final

**What would you write if you saw only the current implementation and its requirements?**

## Choose the scope

- **Existing material.** Review the requested files or feature, even with a clean working tree. Include examples, tables, and inline comments.
- **Work in progress.** Review the whole change since the task began, including earlier commits, test names, and UI copy. Treat discarded attempts as drafts, even if committed.

## Check the facts

Trace the active code paths, defaults, and configuration. Check relevant tests or run a focused example when useful. Start with what runs. Investigate an old alternative only if it may still affect users.

Update descriptive claims to match verified behavior. If the code violates an explicit, active requirement, preserve the requirement and flag the discrepancy. Flag unresolved facts separately.

## Edit in place

- Remove obsolete sections, examples, and references. Describe current behavior directly. Omit discarded options, even as comparisons or warnings.
- Ask what a reader could get wrong without each sentence. Cut repetition and comments that restate code.
- Keep necessary rationale, constraints, compatibility and migration guidance, and intentional decision records.

If a preview dialog existed only in a draft, delete `// Never show the preview` above `save()`. Keep “Guests cannot save” if it defines an access rule.

Preserve language, behavior, and test coverage. Recheck affected links, examples, and related text for consistency. Report the result, checks, and material limitations briefly.
