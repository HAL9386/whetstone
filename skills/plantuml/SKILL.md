---
name: plantuml
description: Use when user needs to create, write, or debug PlantUML diagrams — sequence diagrams, class diagrams, use case diagrams, activity diagrams, state diagrams, component diagrams, deployment diagrams, or object diagrams. Triggers on requests like "画时序图", "用 PlantUML 画", "帮我写 PlantUML", or pasting PlantUML code for review/fix.
---

# PlantUML 画图助手

用纯文本语法生成 UML 及架构图。所有图以 `@startuml` 开始，`@enduml` 结束。

## 快速选图指南

| 场景 | 图类型 | 参考文档 |
|------|--------|----------|
| 对象/系统之间的交互流程 | 时序图 | [sequence-diagram.md](references/sequence-diagram.md) |
| 系统功能与用户关系 | 用例图 | [use-case-diagram.md](references/use-case-diagram.md) |
| 代码类结构、继承、接口 | 类图 | [class-diagram.md](references/class-diagram.md) |
| 某时刻对象实例及属性 | 对象图 | [object-diagram.md](references/object-diagram.md) |
| 业务流程、算法步骤 | 活动图（新） | [activity-diagram.md](references/activity-diagram.md) |
| 系统模块、接口依赖 | 组件图 | [component-diagram.md](references/component-diagram.md) |
| 软件部署到硬件节点 | 部署图 | [deployment-diagram.md](references/deployment-diagram.md) |
| 状态机、生命周期 | 状态图 | [state-diagram.md](references/state-diagram.md) |
| 实体关系、数据库设计 | ER 图 | [er-diagram.md](references/er-diagram.md) |

## 通用语法规则

- 注释：`'` 单行，`/'  '/` 多行
- 颜色：`#Red`、`#FF0000`、`#red-green`（渐变）
- 方向：`left to right direction` 或 `top to bottom direction`（默认）
- 标题：`title 标题文字`
- 页眉/页脚：`header`、`footer`
- 箭头方向控制：在箭头内加 `-left-`、`-right-`、`-up-`、`-down-`
- 隐藏元素：`hide`，彻底删除：`remove`
- Creole 格式：`**粗体**`、`//斜体//`、`""等宽""`、`--删除线--`

## 工作流程

1. **理解需求** — 确认图类型和要表达的关系
2. **查阅参考** — 根据上表加载对应 references 文件
3. **编写代码** — 输出完整 `@startuml ... @enduml` 块
4. **解释结构** — 简要说明关键语法选择

## 花括号格式（强制，所有图类型适用）

PlantUML 解析器对花括号位置敏感，**`{` 与 `}` 不能在同一行**。规则类似 Java：左花括号 `{` 与声明同行，右花括号 `}` 单独占一行。

适用于所有含子元素的复合声明：`package`、`state`、`class`、`object`、`node`、`component`、`map`、`namespace`、`partition`、`folder`、`frame`、`cloud`、`database`、`artifact`、`card`、`hexagon`、`queue`、`rectangle` 等。

```
' ✅ 正确（{ 与声明同行，} 单独占一行）
state A {
  state X {
  }
}

package "My Package" {
  class MyClass {
  }
}

' ❌ 错误（{ } 在同一行，导致渲染失败）
state A {
  state X { }
}

package "My Package" { }
```

## 常见错误

| 错误 | 修正 |
|------|------|
| `{` 和 `}` 写在同一行 | `}` 必须单独占一行，`{` 与声明同行 |
| 含空格的名称未加引号 | 用 `"名称"` 包裹，或用 `as` 定义别名 |
| 箭头方向混乱 | 在箭头中加 `-left-`/`-right-` 显式指定 |
| 中文名称换行 | 用 `\n` 手动换行 |
| 嵌套层级过深 | 拆分为多个子图，用 `ref` 引用 |
