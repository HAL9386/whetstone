# 用例图

## 用例

用小括号括起来表示用例，也可用 `usecase` 关键字定义，`as` 关键字指定别名。

```plantuml
@startuml
(First usecase)
(Another usecase) as (UC2)
usecase UC3
usecase (Last\\nusecase) as UC4
@enduml
```

## 角色

角色名称用冒号包裹，也可使用 `actor` 关键字定义。

```plantuml
@startuml
:First Actor:
:Another\\nactor: as Man2
actor Woman3
actor :Last actor: as Person1
@enduml
```

## 改变角色样式

- 默认火柴人样式
- 用户头像：`skinparam actorStyle awesome`
- 透明人：`skinparam actorStyle Hollow`

## 使用包

```plantuml
@startuml
left to right direction
actor Guest as g
package Professional {
  actor Chef as c
  actor "Food Critic" as fc
}
package Restaurant {
  usecase "Eat Food" as UC1
  usecase "Pay for Food" as UC2
}
fc --> UC4
g --> UC1
@enduml
```

## 基础示例

用 `-->` 连接角色与用例，横杠越多箭头越长，冒号后添加标签。

```plantuml
@startuml
User -> (Start)
User --> (Use the application) : A small label
:Main Admin: ---> (Use the application) : This is\\nyet another\\nlabel
@enduml
```

## 继承

```plantuml
@startuml
User <|-- Admin
(Start) <|-- (Use)
@enduml
```

## 构造类型

用 `<<` 和 `>>` 定义构造类型。

```plantuml
@startuml
User << Human >>
:Main Database: as MySql << Application >>
@enduml
```

## 改变箭头方向

通过在箭头内添加 `left`、`right`、`up`、`down` 关键字改变方向。

```plantuml
@startuml
:user: -left-> (dummyLeft)
:user: -right-> (dummyRight)
:user: -up-> (dummyUp)
:user: -down-> (dummyDown)
@enduml
```

## 从左向右方向

```plantuml
@startuml
left to right direction
user1 --> (Usecase 1)
user2 --> (Usecase 2)
@enduml
```

## 完整样例

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
actor customer
actor clerk
rectangle checkout {
  customer -- (checkout)
  (checkout) .> (payment) : include
  (help) .> (checkout) : extends
  (checkout) -- clerk
}
@enduml
```

## 业务用例

添加 `/` 符号创建业务用例或商业行为者。

```plantuml
@startuml
(First usecase)/
(Another usecase)/ as (UC2)
:First Actor:/
@enduml
```

## 内联样式修改箭头

格式：`#color;line.[bold|dashed|dotted];text:color`

```plantuml
@startuml
actor foo
foo --> (bar) : normal
foo --> (bar1) #line:red;line.bold;text:red : red bold
@enduml
```

## 内联样式修改元素

格式：`#[color|back:color];line:color;line.[bold|dashed|dotted];text:color`

```plantuml
@startuml
actor a
actor b #pink;line:red;line.bold;text:red
usecase c #palegreen;line:green;line.dashed;text:green
@enduml
```
