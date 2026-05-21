# Testing Skills

这组 skill 覆盖测试的四个核心决策：测什么、怎么写、用什么替身、识别坏味道。

## 路由逻辑

```
testing（入口）
├── testing-what-to-test   — 不确定该不该测、测到什么粒度
├── testing-how-to-write   — 测试结构、命名、断言怎么写
├── testing-doubles        — 要不要用 mock/stub/spy/fake
└── testing-smells         — 测试感觉不对但说不清哪里有问题
```

## 各 skill 边界

| Skill | 触发 | 不触发 |
|-------|------|--------|
| `testing-what-to-test` | 不确定测试范围或粒度 | 已知测什么，只是不知道怎么写 |
| `testing-how-to-write` | 测试结构、命名、断言风格 | 测试替身选型（用 testing-doubles）|
| `testing-doubles` | mock/stub/spy/fake 的选择与使用 | 测试结构问题（用 testing-how-to-write）|
| `testing-smells` | 测试感觉不对，系统性排查 | 已知异味，直接修 |

## 与 superpowers:test-driven-development 的边界

- **TDD 工作流**（红-绿-重构循环）→ `superpowers:test-driven-development`
- **测试本身的质量问题** → 本组 skill
