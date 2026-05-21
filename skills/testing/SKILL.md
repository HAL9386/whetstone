---
name: testing
description: Use when writing or reviewing tests — routes to the right sub-skill. Do NOT use for TDD workflow (use superpowers:test-driven-development) or test framework API questions.
---

# Testing

Write tests that verify behavior, survive refactoring, and communicate intent.

**Core principle:** Test behavior, not implementation. A test that breaks when you refactor — without changing behavior — is testing the wrong thing.

## Relationship to TDD

- **superpowers:test-driven-development** — *when* to write tests and in what order (Red-Green-Refactor discipline)
- **testing-*** — *what* makes a test good once you're writing it

## Sub-Skills

| Topic | Skill | Use When |
|-------|-------|----------|
| What to test | `Skill(testing-what-to-test)` | Unsure whether to test something, or at what granularity |
| How to write | `Skill(testing-how-to-write)` | Writing or reviewing test structure, naming, assertions |
| Test doubles | `Skill(testing-doubles)` | Using or reviewing mocks, stubs, spies, fakes |
| Test smells | `Skill(testing-smells)` | Reviewing tests that feel wrong but you can't name why |
