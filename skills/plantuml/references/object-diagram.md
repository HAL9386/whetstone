# 对象图

对象图展示特定时刻对象及其关系的静态视图，PlantUML 提供纯文本方式创建此类图表。

## 对象的定义

用 `object` 关键字定义对象实例。

```plantuml
@startuml
object firstObject
object "My Second Object" as o2
@enduml
```

## 对象之间的关系


| 类型   | 符号  | 目的                 |
| ------ | ----- | -------------------- |
| 扩展   | `<    | --`                  |
| 实现   | `<    | ..`                  |
| 构成   | `*--` | 没有整体就没有部分   |
| 聚合   | `o--` | 部分可独立于整体存在 |
| 依赖性 | `-->` | 对象使用另一个对象   |
| 依赖   | `..>` | 较弱的依赖形式       |

可用 `..` 替换 `--` 获得虚线；用 `:` 添加标签；用 `""` 表示基数。

```plantuml
@startuml
object Object01
object Object02
object Object03
object Object04
object Object05
object Object06
object Object07
object Object08

Object01 <|-- Object02
Object03 *-- Object04
Object05 o-- "4" Object06
Object07 .. Object08 : some labels
@enduml
```

## 关联对象

```plantuml
@startuml
object o1
object o2
diamond dia
object o3

o1 --> dia
o2 --> dia
dia --> o3
@enduml
```

## 添加属性

用冒号加属性名声明属性，或用大括号批量声明。

```plantuml
@startuml
object user
user : name = "Dummy"
user : id = 123
@enduml
```

```plantuml
@startuml
object user {
  name = "Dummy"
  id = 123
}
@enduml
```

## Map table 或关联数组

用 `map` 关键字和 `=>` 分隔符定义关联数组。

```plantuml
@startuml
map CapitalCity {
  UK => London
  USA => Washington
  Germany => Berlin
}
@enduml
```

可与对象建立链接：

```plantuml
@startuml
object London
object Washington
object Berlin
object NewYork

map CapitalCity {
  UK *-> London
  USA *--> Washington
  Germany *---> Berlin
}
NewYork --> CapitalCity::USA
@enduml
```

## PERT 图

```plantuml
@startuml PERT
left to right direction
title PERT: Project Name

map Kick.Off {
}
map task.1 { 
    Start => End 
}
map task.2 { 
    Start => End 
}
map task.3 { 
    Start => End 
}
map task.4 { 
    Start => End 
}
map task.5 { 
    Start => End 
}

Kick.Off --> task.1 : Label 1
Kick.Off --> task.2 : Label 2
Kick.Off --> task.3 : Label 3
task.1 --> task.4
task.2 --> task.4
task.3 --> task.4
task.4 --> task.5 : Label 4
@enduml
```

## 以类或对象的形式展示 JSON 数据

```plantuml
@startuml
class Class
object Object
json JSON {
  "fruit":"Apple",
  "size":"Large",
  "color": ["Red", "Green"]
}
@enduml
```
