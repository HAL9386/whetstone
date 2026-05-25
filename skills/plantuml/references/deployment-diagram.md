# 部署图

部署图用于可视化系统架构，展示软件组件如何部署到硬件节点上。

## 声明元素

```plantuml
@startuml
actor actor
agent agent
artifact artifact
boundary boundary
card card
cloud cloud
component component
database database
node node
@enduml
```

可用方括号放置长描述文本：

```plantuml
@startuml
folder folder [
这是个 <b>文件夹
----
不同类型的分隔符
]
@enduml
```

## 声明元素（简短形式）


| 长格式      | 短格式 |
| ----------- | ------ |
| `actor`     | `:a:`  |
| `component` | `[c]`  |
| `interface` | `() i` |
| `usecase`   | `(u)`  |

## 链接或箭头

```plantuml
@startuml
node node1
node node2
node1 -- node2 : label1
node1 .. node3 : label2
node1 ~~ node4 : label3
node1 == node5
@enduml
```

## 箭头样式

### 线条样式

```plantuml
@startuml
node foo
foo --> bar
foo -[bold]-> bar1
foo -[dashed]-> bar2
foo -[dotted]-> bar3
@enduml
```

### 线条颜色

```plantuml
@startuml
node foo
foo -[#red]-> bar1
foo -[#green]-> bar2
foo -[#blue]-> bar3
@enduml
```

### 线条粗细

```plantuml
@startuml
node foo
foo -[thickness=2]-> bar2
foo -[thickness=8]-> bar4
@enduml
```

## 改变箭头颜色和样式（内联）

```plantuml
@startuml
node foo
foo --> bar1 #line:red;line.bold;text:red : red bold
foo --> bar2 #green;line.dashed;text:green : green dashed
@enduml
```

## 改变元素颜色和样式（内联）

```plantuml
@startuml
agent a
cloud c #pink;line:red;line.bold;text:red
file f #palegreen;line:green;line.dashed;text:green
node n #aliceblue;line:blue;line.dotted;text:blue
@enduml
```

## 可嵌套的元素

```plantuml
@startuml
artifact artifact {
}
card card {
}
cloud cloud {
}
component component {
}
database database {
}
file file {
}
folder folder {
}
frame frame {
}
hexagon hexagon {
}
node node {
}
package package {
}
queue queue {
}
rectangle rectangle {
}
stack stack {
}
storage storage {
}
@enduml
```

## 包和嵌套元素

```plantuml
@startuml
cloud vpc {
  node ec2 {
    stack stack
  }
}
@enduml
```

## 别名

```plantuml
@startuml
node Node1 as n1
node "Node 2" as n2
n1 -> n2
@enduml
```

## 圆角

```plantuml
@startuml
skinparam rectangle {
  roundCorner<<Concept>> 25
}
rectangle "事件系统" <<Concept>> {
  rectangle "Example 1" <<Concept>> as ex1
}
@enduml
```

## Port [port, portIn, portOut]

```plantuml
@startuml
node node {
  portin p1
  portout po1
  file f1
}
[i] --> p1
po1 --> [o]
@enduml
```

## 改变图表方向

```plantuml
@startuml
left to right direction
card a
package A {
  card a1
}
@enduml
```

## 在部署图中显示 JSON 数据

```plantuml
@startuml
allowmixing
component Component
node Node
json JSON {
  "fruit":"Apple",
  "size":"Large"
}
@enduml
```
