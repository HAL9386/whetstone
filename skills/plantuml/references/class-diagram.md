# 类图

类图描述系统的静态结构：类、属性、方法及类间关系，是文档化代码组织最常用的 UML 图。

## 元素声明

```plantuml
@startuml
abstract abstract
abstract class "abstract class"
annotation annotation
class class
interface interface
enum enum
entity entity
exception exception
protocol protocol
struct struct
@enduml
```

## 类之间的关系

| 类型 | 符号 | 目的 |
|------|------|------|
| 扩展 | `<|--` | 类的特化 |
| 实现 | `<|..` | 通过类实现接口 |
| 构成 | `*--` | 没有整体就没有部分 |
| 聚合 | `o--` | 部分可独立于整体存在 |
| 依赖性 | `-->` | 对象使用另一个对象 |
| 依赖 | `..>` | 较弱的依赖形式 |

用 `..` 替代 `--` 可显示为虚线。

```plantuml
@startuml
Class01 <|-- Class02
Class03 *-- Class04
Class05 o-- Class06
Class07 .. Class08
Class09 -- Class10
@enduml
```

## 关系上的标签

使用 `:` 后接标签文字，用 `""` 说明两端元素，`<` 或 `>` 表明作用方向。

```plantuml
@startuml
类01 "1" *-- "many" 类02 : 包含
类03 o-- 类04 : 聚合
类05 --> "1" 类06
@enduml
```

## 添加方法

用 `:` 声明属性和方法，括号区分方法与字段，或用 `{}` 分组。

```plantuml
@startuml
class Dummy {
  String data
  void methods()
}
class Flight {
  flightNumber : Integer
  departureTime : Date
}
@enduml
```

用 `{field}` 和 `{method}` 修饰符可覆盖默认识别。

## 定义可见性

| 字符 | 可访问性 |
|------|----------|
| `-` | private 私有 |
| `#` | protected 受保护 |
| `~` | package private 包内可见 |
| `+` | public 公有 |

```plantuml
@startuml
class Dummy {
  -field1
  #field2
  ~method1()
  +method2()
}
@enduml
```

命令 `skinparam classAttributeIconSize 0` 可展示符号本身而非图标。

## 抽象与静态

用 `{static}` 或 `{abstract}` 修饰符定义静态或抽象成员，也可用 `{classifier}` 替代 `{static}`。

```plantuml
@startuml
class Dummy {
  {static} String id
  {abstract} void methods()
}
@enduml
```

## 高级类体

可用 `--` `..` `==` `__` 自定义分隔符，分隔符中可添加标题。

```plantuml
@startuml
class User {
  .. Simple Getter ..
  + getName()
  + getAddress()
  .. Some setter ..
  + setName()
  __ private data __
  int age
  -- encrypted --
  String password
}
@enduml
```

## 备注和版型

版型用 `<<` 和 `>>` 定义，备注用 `note left of`、`note right of` 等关键字添加。

```plantuml
@startuml
class Object << general >>
Object <|--- ArrayList
note top of Object : In java, every class\nextends this one.
note "This is a floating note" as N1
@enduml
```

## 注释属性或方法

```plantuml
@startuml
class A {
  {static} int counter
  +void {abstract} start(int timeout)
}
note left of A::counter
  该成员已注释
end note
note right of A::start
  在 UML 注释了此方法
end note
@enduml
```

## 抽象类和接口

```plantuml
@startuml
abstract class AbstractList
interface List
interface Collection
List <|-- AbstractList
Collection <|-- AbstractCollection
enum TimeUnit {
  DAYS
  HOURS
  MINUTES
}
annotation SuppressWarnings
@enduml
```

## 隐藏属性、函数等

基础命令 `hide empty members` 隐藏空白方法和属性。还可用：
- `empty fields` / `empty attributes`
- `empty methods`
- `fields` / `attributes` / `methods` / `members`
- `circle` / `stereotype`

```plantuml
@startuml
class Dummy1 {
  +myMethods()
}
class Dummy3 <<Serializable>> {
  String name
}
hide members
hide <<Serializable>> circle
show Dummy1 methods
show <<Serializable>> fields
@enduml
```

## 隐藏或删除类

```plantuml
@startuml
class Foo1
class Foo2
Foo2 *-- Foo1
hide Foo2
@enduml
```

用 `remove` 命令则彻底删除类（不只是隐藏）。

## 标记元素的隐藏/删除/还原

用 `$tags` 标记元素，之后可按标记操作：

```plantuml
@startuml
class C1 $tag13 $tag1
enum E1
interface I1 $tag13
C1 -- I1
remove $tag13
restore $tag1
@enduml
```

也支持 `remove *`（删除全部）再 `restore $tag` 还原特定元素。

## 隐藏未关联的类

```plantuml
@startuml
class C1
class C2
class C3
C1 -- C2
hide @unlinked
@enduml
```

## 泛型

```plantuml
@startuml
class Foo<? extends Element> {
  int size()
}
Foo *- Element
@enduml
```

## 指定标记（Spot）

```plantuml
@startuml
class System << (S,#FF7700) Singleton >>
class Date << (D,orchid) >>
@enduml
```

## 包

```plantuml
@startuml
package "Classic Collections" #DDDDDD {
  Object <|-- ArrayList
}
package net.sourceforge.plantuml {
  Object <|-- Demo1
  Demo1 *- Demo2
}
@enduml
```

## 包样式

可用模板指定样式：`<<Node>>` `<<Rectangle>>` `<<Folder>>` `<<Frame>>` `<<Cloud>>` `<<Database>>`

```plantuml
@startuml
package foo1 <<Node>> { class Class1 }
package foo2 <<Rectangle>> { class Class2 }
package foo3 <<Folder>> { class Class3 }
@enduml
```

## 命名空间

```plantuml
@startuml
class BaseClass
namespace net.dummy #DDDDDD {
  .BaseClass <|-- Person
  Meeting o-- Person
}
namespace net.foo {
  net.dummy.Person <|- Person
  .BaseClass <|-- Person
}
@enduml
```

## 自动创建命名空间

用 `set namespaceSeparator ???` 自定义分隔符，`set namespaceSeparator none` 禁用自动创建包。

## 棒棒糖接口

```plantuml
@startuml
class foo类
bar ()- foo类
@enduml
```

## 改变箭头方向

默认垂直方向用 `--`，水平方向用单破折号 `-`。也可在箭头内用 `left`、`right`、`up`、`down` 关键字。

```plantuml
@startuml
foo -left-> dummyLeft
foo -right-> dummyRight
foo -up-> dummyUp
foo -down-> dummyDown
@enduml
```

## "关系"类

```plantuml
@startuml
class Student { Name }
Student "0..*" - "1..*" Course
(Student, Course) .. Enrollment
class Enrollment {
  drop()
  cancel()
}
@enduml
```

## 样式参数

```plantuml
@startuml
skinparam class {
  BackgroundColor PaleGreen
  ArrowColor SeaGreen
  BorderColor SpringGreen
}
类01 "1" *-- "many" 类02 : 包含
@enduml
```

## 渐变颜色

颜色分隔符 `|` `/` `\` `-` 对应不同渐变方向。

```plantuml
@startuml
skinparam classBackgroundColor Wheat|CornflowerBlue
class 类1 #red-green
package 包1 #GreenYellow/LightGoldenRodYellow {
  class 类2
}
@enduml
```

## 辅助布局

用 `together` 关键词分组，或用 `[hidden]` 链接强制布局。

```plantuml
@startuml
together {
  class Together1
  class Together2
}
Together1 - Together2
Together2 -[hidden]--> Bar1
@enduml
```

## 继承和实现

```plantuml
@startuml
class ArrayList implements List
class ArrayList extends AbstractList
@enduml
```

## 方括号表示关系样式

支持线样式（`bold`/`dashed`/`dotted`/`hidden`/`plain`）、线颜色、线宽度及混合样式。

```plantuml
@startuml
foo类 -[bold]-> bar类1
foo类 -[dashed]-> bar类2
foo类 -[#red,thickness=2]-> bar类3
@enduml
```

## 改变关系颜色和样式（单行）

格式：`#color;line.[bold|dashed|dotted];text:color`

```plantuml
@startuml
foo类 --> bar类1 #line:red;line.bold;text:red : 红色粗线
foo类 --> bar类2 #green;line.dashed;text:green : 绿色断线
@enduml
```

## 改变类颜色和样式（单行）

格式：`#color ##[style]color` 或 `#[color];line:color;line.[style];text:color`

```plantuml
@startuml
class 类 #palegreen ##[dashed]green
interface 接口 #aliceblue ##[dotted]blue
@enduml
```

## 类成员的箭头方向

```plantuml
@startuml
class Foo类 {
  + 字段1
  + 字段2
}
class Bar类 {
  + 字段3
  + 字段4
}
Foo类::字段1 --> Bar类::字段3 : foo
Foo类::字段2 --> Bar类::字段4 : bar
@enduml
```

## 分组继承关系

用 `skinparam groupInheritance` 合并泛化箭头，参数为合并阈值（从几个继承类时开始合并）。

```plantuml
@startuml
skinparam groupInheritance 2
A2 <|-- B2
A2 <|-- C2
A3 <|-- B3
A3 <|-- C3
A3 <|-- D3
@enduml
```

## 在类图上显示 JSON 数据

```plantuml
@startuml
class Class
json JSON {
  "fruit":"Apple",
  "size":"Large",
  "color": ["Red", "Green"]
}
@enduml
```

## 改变图表方向

- `top to bottom direction`（默认）
- `left to right direction`
