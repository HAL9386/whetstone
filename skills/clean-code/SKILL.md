---
name: clean-code
description: Use when reviewing or writing code for readability — routes to naming, functions, comments, or error handling sub-skills. Do NOT use for architecture, performance optimization, code smell detection, or debugging runtime errors.
---

# Clean Code

## Sub-Skills

| Topic | Skill | Use When |
|-------|-------|----------|
| Naming | `Skill(clean-code-naming)` | Variables, functions, classes, modules need clear names |
| Functions | `Skill(clean-code-functions)` | Designing or reviewing function size, arguments, structure |
| Comments | `Skill(clean-code-comments)` | Deciding when/how to comment code |
| Error Handling | `Skill(clean-code-error-handling)` | Designing exception strategy and error boundaries |

## Core Principles

1. **Clean code reads like well-written prose** -- every line expresses intent
2. **Functions should be small** -- then smaller; rarely > 20 lines
3. **Names reveal intent** -- if a name requires a comment, it is not descriptive enough
4. **Comments are apologies** -- fix the code first, then comment only what cannot be made obvious
5. **Error handling is not optional** -- wrap errors at boundaries, never swallow exceptions silently
6. **Boy Scout Rule** -- leave the code cleaner than you found it

