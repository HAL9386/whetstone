# 组件图

## 组件

组件必须用中括号括起来，也可使用 `component` 关键字定义，并用 `as` 设置别名。

```plantuml
@startuml
[First component]
[Another component] as Comp2
component Comp3
component [Last\ncomponent] as Comp4
@enduml
```

以 `$` 开头的组件名无法直接通过 `hide`/`remove` 删除，需添加别名或标记：

```plantuml
@startuml
component [$C1]
component [$C2] as dollarC2
remove $C1
remove dollarC2
@enduml
```

## 接口

接口可用 `()` 定义（形似圆形），或使用 `interface` 关键字。

```plantuml
@startuml
() "First Interface"
() "Another interface" as Interf2
interface Interf3
interface "Last\ninterface" as Interf4
@enduml
```

## 基础示例

元素间可用虚线 `..`、直线 `--`、箭头 `-->` 组合连接。

```plantuml
@startuml
DataAccess - [First Component]
[First Component] ..> HTTP : use
@enduml
```

## 使用注释

可用 `note left of`、`note right of`、`note top of`、`note bottom of` 定义注释。

```plantuml
@startuml
interface "Data Access" as DA
DA - [First Component]
[First Component] ..> HTTP : use
note left of HTTP : Web Service only
note right of [First Component]
  A note can also be on several lines
end note
@enduml
```

## 组合组件

支持以下关键字将组件和接口组合：`package`、`node`、`folder`、`frame`、`cloud`、`database`

```plantuml
@startuml
package "Some Group" {
  HTTP - [First Component]
  [Another Component]
}
node "Other Groups" {
  FTP - [Second Component]
  [First Component] --> FTP
}
cloud {
  [Example 1]
}
database "MySql" {
  folder "This is my folder" {
    [Folder 3]
  }
  frame "Foo" {
    [Frame 4]
  }
}
[Another Component] --> [Example 1]
[Example 1] --> [Folder 3]
[Folder 3] --> [Frame 4]
@enduml
```

## 改变箭头方向

默认连接为竖直方向，可用 `left`、`right`、`up`、`down` 关键字改变方向，也支持首字母缩写如 `-d-`、`-do-`。

```plantuml
@startuml
[Component] -left-> left
[Component] -right-> right
[Component] -up-> up
[Component] -down-> down
@enduml
```

## UML2 标记（默认）

```plantuml
@startuml
interface "Data Access" as DA
DA - [First Component]
[First Component] ..> HTTP : use
@enduml
```

## UML1 标记符

使用 `skinparam componentStyle uml1` 切换。

```plantuml
@startuml
skinparam componentStyle uml1
interface "Data Access" as DA
DA - [First Component]
[First Component] ..> HTTP : use
@enduml
```

## 矩形符号（去除 UML 符号）

使用 `skinparam componentStyle rectangle` 切换。

```plantuml
@startuml
skinparam componentStyle rectangle
interface "Data Access" as DA
DA - [First Component]
[First Component] ..> HTTP : use
@enduml
```

## 长描述

```plantuml
@startuml
component comp1 [
  This component has a long comment
  on several lines
]
@enduml
```

## 不同颜色表示

在声明组件后附加颜色。

```plantuml
@startuml
component [Web Server] #Yellow
@enduml
```

## 显示参数（skinparam）

可为构造型组件和接口定义特定颜色和字体。

```plantuml
@startuml
skinparam interface {
  backgroundColor RosyBrown
  borderColor orange
}
skinparam component {
  FontSize 13
  BackgroundColor<<Apache>> Pink
  BorderColor<<Apache>> #FF6655
  FontName Courier
  BorderColor black
  BackgroundColor gold
  ArrowFontName Impact
  ArrowColor #FF6655
  ArrowFontColor #777777
}
() "Data Access" as DA
Component "Web Server" as WS << Apache >>
DA - [First Component]
[First Component] ..> () HTTP : use
HTTP - WS
@enduml
```

## 隐藏或删除未链接的组件

```plantuml
@startuml
component C1
component C2
component C3
C1 -- C2
hide @unlinked
@enduml
```

或使用 `remove @unlinked`。

## 隐藏、删除或恢复被标记的组件

```plantuml
@startuml
component C1 $tag13 $tag1
component C2
component C3 $tag13
C1 -- C2
remove $tag13
restore $tag1
@enduml
```

支持 `remove *` 删除全部后再 `restore $tag` 恢复指定标记组件。

## 在组件图上显示 JSON 数据

```plantuml
@startuml
allowmixing
component Component
() Interface
json JSON {
  "fruit":"Apple",
  "size":"Large",
  "color": ["Red", "Green"]
}
@enduml
```

## 端口 [port, portIn, portOut]

支持 `port`、`portin`、`portout` 关键字添加端口。

```plantuml
@startuml
[i]
component C {
  portin p1
  portin p2
  portout po1
  portout po2
  component c1
}
[o]
i --> p1
i --> p2
p1 --> c1
po1 --> o
c1 --> po1
@enduml
```
