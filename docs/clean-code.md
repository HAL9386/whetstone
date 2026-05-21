# Clean Code Skills

这组 skill 提炼自 Robert C. Martin 的 *Clean Code*，覆盖命名、函数设计、注释判断、错误处理四个方向。

## 路由逻辑

从 `clean-code` 进入，它会根据你的问题路由到对应子 skill：

```
clean-code（入口）
├── clean-code-naming         — 命名不清晰、不可发音、包含类型前缀
├── clean-code-functions      — 函数过长、参数过多、有副作用
├── clean-code-comments       — 不确定该不该加注释
└── clean-code-error-handling — 异常处理策略、错误边界设计
```

## 各 skill 边界

| Skill | 触发 | 不触发 |
|-------|------|--------|
| `clean-code-naming` | 变量/函数/类/模块命名 | 架构层面的模块拆分 |
| `clean-code-functions` | 函数长度、参数数量、职责 | 类之间的职责移动（用 refactoring-moving-features）|
| `clean-code-comments` | 要不要写注释、怎么写 | 代码逻辑本身的问题 |
| `clean-code-error-handling` | 异常设计、错误传播 | 运行时调试（用 systematic-debugging）|

## 与 refactoring 的边界

- 代码**可读性**问题 → clean-code 系列
- 代码**结构/职责**问题 → refactoring 系列
- 两者重叠时：先用 `refactoring-code-smells` 定性，再用对应 clean-code skill 修正细节
