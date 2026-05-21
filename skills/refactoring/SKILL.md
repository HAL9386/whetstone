---
name: refactoring
description: Use when user wants to refactor, clean up, improve, or restructure existing code — or when code feels messy after vibe coding, feature implementation, or code review identifies maintainability concerns. Do NOT use when adding new functionality, fixing bugs, or writing greenfield code.
---

# Refactoring

Improve the design of existing code without changing its behavior. Always: diagnose first, then apply targeted techniques, then verify cleanliness.

## The Two Hats Rule

Never add functionality and refactor at the same time.

- **Adding functionality hat**: change behavior, write new tests
- **Refactoring hat**: improve structure, existing tests must stay green

If code is messy AND needs a new feature: refactor first, then add the feature.

## When NOT to Refactor

- No tests exist → write characterization tests first, then refactor
- Close to a deadline → risk outweighs benefit
- Code is throwaway → don't polish what you'll delete
- Code is fundamentally broken → rewrite instead

## Execution: Three Phases

### Phase 1 — Diagnose with `Skill(refactoring-code-smells)`

Always start here. Scan the code against the 22 smell catalog to name the problem.
The smell name tells you which technique to apply next.

Common smells and where they route:

| Smell | Routes To |
|---|---|
| Long Method, Temp Variables, Comments explaining sections | `Skill(refactoring-composing-methods)` |
| Feature Envy, Large Class, Shotgun Surgery, Divergent Change | `Skill(refactoring-moving-features)` |
| Switch Statements, Nested if/else, Type-based conditionals | `Skill(refactoring-simplifying-conditionals)` |
| Duplicated Code, Primitive Obsession, Data Clumps, Data Class | `Skill(refactoring-composing-methods)` or `Skill(refactoring-moving-features)` |
| Can't name the problem yet | Stay in `Skill(refactoring-code-smells)` until you can |

### Phase 2 — Apply targeted sub-skill

Route to the sub-skill matched in Phase 1. Apply **one refactoring at a time**. Run tests after each step.

- `Skill(refactoring-composing-methods)` — restructure method internals
- `Skill(refactoring-moving-features)` — move behavior/data to the right class
- `Skill(refactoring-simplifying-conditionals)` — flatten and clarify conditional logic

### Phase 3 — Verify with `Skill(simplify)`

After structural refactoring is done, invoke `Skill(simplify)` to catch:
- Residual code duplication
- Efficiency regressions introduced during refactoring
- Unnecessary comments left behind

## Key Reminders

- Refactoring is **behavior-preserving**. If behavior changes, you're not refactoring.
- Prefer many small refactorings over one large one.
- If a step feels risky, stop and add test coverage first.
