---
name: self-evolution
description: Use after completing non-trivial tasks (5+ tool calls, error fixes, new workflows), before ending the session or moving to a new topic
---

# Self Evolution

## Overview

Compound knowledge across sessions. After meaningful work, ask one question:
**"Did I learn something worth keeping?"** If yes, save it. If no, skip.

## When to Use

Only when the session produced something non-obvious:
- Fixed a non-trivial bug or error
- Discovered a tool quirk or environment detail
- Found a better workflow than what existed
- User corrected your behavior
- Completed a complex task (5+ tool calls)

**Skip when:** Simple Q&A, one-off commands, nothing new learned.

## The Check (takes 10 seconds)

After meaningful work, ask yourself:

```
Would I benefit from knowing this in a future session?
```

If NO -> done, move on.

If YES -> classify and save:

| What is it? | Where it goes |
|-------------|---------------|
| Fact / preference / environment detail / pitfall | `memory` tool |
| Reusable workflow with trigger conditions | `skill_manage` (create) |
| Domain knowledge / concept / reference | `llm-wiki` (if initialized) |

## Rules

1. **Never save task progress or session logs.** Only durable facts and reusable patterns.
2. **Memory entries must be compact.** One sentence. If it needs a paragraph, it's a skill or wiki page.
3. **Skills need a trigger.** Don't create a skill for something you'd naturally remember. Create one when the workflow has pitfalls you'd re-discover.
4. **Skip if the user didn't gain from it.** If the learning is too niche to recur, don't save it.
5. **Don't duplicate.** Check memory and existing skills before saving. Update existing entries instead of creating new ones.

## Anti-Patterns

- Saving every completed task as a memory entry (memory bloat)
- Creating a skill for a one-off solution
- Writing verbose memory entries (should be <100 chars)
- Saving things that are easily re-discoverable (standard tool flags, obvious patterns)
