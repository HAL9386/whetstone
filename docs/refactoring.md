# Refactoring Skills

这组 skill 提炼自 Martin Fowler 的 *Refactoring: Improving the Design of Existing Code*（第二版），覆盖代码异味识别和三类重构手法。

## 路由逻辑

```
refactoring（入口）
├── refactoring-code-smells              — 说不清哪里不对，先诊断
├── refactoring-composing-methods        — 方法太长，内部结构乱
├── refactoring-moving-features          — 职责/数据在错误的类里
└── refactoring-simplifying-conditionals — 条件逻辑难以理解
```

## 各 skill 边界

| Skill | 触发 | 不触发 |
|-------|------|--------|
| `refactoring-code-smells` | 代码感觉有问题但无法命名 | 已知异味，直接用对应手法 skill |
| `refactoring-composing-methods` | 方法过长、多职责、需要注释才能理解 | 职责在错误的类（用 moving-features）|
| `refactoring-moving-features` | Feature Envy、Large Class、Shotgun Surgery | 方法内部结构问题（用 composing-methods）|
| `refactoring-simplifying-conditionals` | 嵌套 if/else、switch-on-type、控制标志 | 方法整体过长（用 composing-methods）|

## 何时不用 refactoring

- 添加新功能时 → 先加功能，再重构
- 修 bug 时 → 先修 bug，再重构
- 写全新代码时 → 写完再重构
