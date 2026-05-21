# whetstone

Agent skills for engineering craftspeople. Install once, sharpen your agent across every session.

## Install

```bash
npx skills add <your-github-username>/whetstone
```

Works with Claude Code, Codex, Cursor, Windsurf, Cline, Roo, Gemini CLI, GitHub Copilot, and any [agentskills-compatible agent](https://agentskills.io).

## Skills

### Clean Code

Based on Robert C. Martin's *Clean Code*.

| Skill | Use When |
|-------|----------|
| [clean-code](skills/clean-code/) | Router: code review, naming, functions, comments, error handling |
| [clean-code-naming](skills/clean-code-naming/) | Choosing or reviewing names for variables, functions, classes |
| [clean-code-functions](skills/clean-code-functions/) | Designing or reviewing function size, arguments, structure |
| [clean-code-comments](skills/clean-code-comments/) | Deciding whether to write, keep, or remove comments |
| [clean-code-error-handling](skills/clean-code-error-handling/) | Designing exception handling and error boundaries |

→ [Clean Code skill map](docs/clean-code.md)

### Refactoring

Based on Martin Fowler's *Refactoring* (2nd Edition).

| Skill | Use When |
|-------|----------|
| [refactoring](skills/refactoring/) | Router: code feels messy, needs restructuring |
| [refactoring-code-smells](skills/refactoring-code-smells/) | Code feels wrong but you can't name the problem |
| [refactoring-composing-methods](skills/refactoring-composing-methods/) | Method is too long or does multiple things |
| [refactoring-moving-features](skills/refactoring-moving-features/) | Behavior or data is in the wrong class |
| [refactoring-simplifying-conditionals](skills/refactoring-simplifying-conditionals/) | Conditional logic is hard to follow |

→ [Refactoring skill map](docs/refactoring.md)

### Testing

| Skill | Use When |
|-------|----------|
| [testing](skills/testing/) | Router: writing or reviewing tests |
| [testing-what-to-test](skills/testing-what-to-test/) | Unsure whether or what granularity to test |
| [testing-how-to-write](skills/testing-how-to-write/) | Writing or reviewing test structure and assertions |
| [testing-doubles](skills/testing-doubles/) | Deciding whether to use mock/stub/spy/fake |
| [testing-smells](skills/testing-smells/) | Tests feel wrong but you can't name the problem |

→ [Testing skill map](docs/testing.md)

### Tooling

| Skill | Use When |
|-------|----------|
| [plantuml](skills/plantuml/) | Creating or debugging PlantUML diagrams |
| [ddg-search](skills/ddg-search/) | Web search without API keys, platform-specific search |
| [naming](skills/naming/) | Naming a repo, CLI tool, library, or branded product |

→ [Tooling guide](docs/tooling.md)
→ [Standalone prompts](prompts/) — copy and paste into any LLM

## License

MIT
