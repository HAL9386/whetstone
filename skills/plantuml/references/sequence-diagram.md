# 时序图

PlantUML 中的时序图完全通过文本定义，只需描述参与者及其交换的消息，布局和箭头自动生成。

## 基本示例

```plantuml
@startuml
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response
Alice -> Bob: Another authentication Request
Alice <-- Bob: Another authentication Response
@enduml
```

## 声明参与者

使用关键字声明不同形状的参与者：`participant`、`actor`、`boundary`、`control`、`entity`、`database`、`collections`、`queue`。

```plantuml
@startuml
participant Participant as Foo
actor Actor as Foo1
boundary Boundary as Foo2
control Control as Foo3
entity Entity as Foo4
database Database as Foo5
collections Collections as Foo6
queue Queue as Foo7
Foo -> Foo1 : To actor
@enduml
```

使用 `order` 关键字自定义显示顺序：

```plantuml
@startuml
participant Last order 30
participant Middle order 20
participant First order 10
@enduml
```

## 多行定义参与者

```plantuml
@startuml
participant Participant [
=Title
----
""打算""
]
participant Bob
Participant -> Bob
@enduml
```

## 在参与者中使用非字母

```plantuml
@startuml
Alice -> "Bob()" : Hello
"Bob()" -> "This is very\nlong" as Long
Long --> "Bob()" : ok
@enduml
```

## 给自己发消息

```plantuml
@startuml
Alice -> Alice: This is a signal to self.\nIt also demonstrates\nmultiline \ntext
@enduml
```

## 文本对齐

```plantuml
@startuml
skinparam sequenceMessageAlign right
Bob -> Alice : Request
Alice -> Bob : Response
@enduml
```

### 让响应信息显示在箭头下面

```plantuml
@startuml
skinparam responseMessageBelowArrow true
Bob -> Alice : hello
Bob <- Alice : ok
@enduml
```

## 改变角色样式

```plantuml
@startuml
skinparam actorStyle awesome
actor Alice
actor Bob
Alice -> Bob : hello
hide footbox
@enduml
```

## 改变箭头样式

```plantuml
@startuml
Bob ->x Alice
Bob -> Alice
Bob ->> Alice
Bob -\ Alice
Bob \\- Alice
Bob //-- Alice
Bob ->o Alice
Bob o\\-- Alice
Bob <-> Alice
Bob <->o Alice
@enduml
```

## 修改箭头颜色

```plantuml
@startuml
Bob -[#red]> Alice : hello
Alice -[#0000FF]->Bob : ok
@enduml
```

## 对消息序列编号

```plantuml
@startuml
autonumber
Bob -> Alice : Authentication Request
Bob <- Alice : Authentication Response
@enduml
```

支持指定起始值、增量和格式：

```plantuml
@startuml
autonumber "<b>[000]"
Bob -> Alice : Authentication Request
Bob <- Alice : Authentication Response
autonumber 15 "<b>(<u>##</u>)"
Bob -> Alice : Another authentication Request
Bob <- Alice : Another authentication Response
@enduml
```

支持暂停和恢复编号：

```plantuml
@startuml
autonumber 10 10 "<b>[000]"
Bob -> Alice : Authentication Request
Bob <- Alice : Authentication Response
autonumber stop
Bob -> Alice : dummy
autonumber resume "<font color=red><b>Message 0 "
Bob -> Alice : Yet another authentication Request
@enduml
```

支持多级编号：

```plantuml
@startuml
autonumber 1.1.1
Alice -> Bob: Authentication request
Bob --> Alice: Response
autonumber inc A
Alice -> Bob: Another authentication request
@enduml
```

## 页面标题、页眉和页脚

```plantuml
@startuml
header Page Header
footer Page %page% of %lastpage%
title Example Title
Alice -> Bob : message 1
Alice -> Bob : message 2
@enduml
```

## 分割示意图

使用 `newpage` 关键字分割图：

```plantuml
@startuml
Alice -> Bob : message 1
Alice -> Bob : message 2
newpage
Alice -> Bob : message 3
newpage A title for the\nlast page
Alice -> Bob : message 5
@enduml
```

## 组合消息

支持 `alt`、`else`、`opt`、`loop`、`par`、`break`、`critical`、`group` 等关键字：

```plantuml
@startuml
Alice -> Bob: 认证请求
alt 成功情况
  Bob -> Alice: 认证接受
else 某种失败情况
  Bob -> Alice: 认证失败
  group 我自己的标签
    loop 1000次
      Alice -> Bob: DNS 攻击
    end
  end
else 另一种失败
  Bob -> Alice: 请重复
end
@enduml
```

## 次级分组标签

```plantuml
@startuml
Alice -> Bob: 认证请求
Bob -> Alice: 认证失败
group 我自己的标签 [我自己的标签2]
  Alice -> Log : 开始记录攻击日志
  loop 1000次
    Alice -> Bob: DNS攻击
  end
end
@enduml
```

## 注释信息

```plantuml
@startuml
Alice->Bob : hello
note left: this is a first note
Bob->Alice : ok
note right: this is another note
Bob->Bob : I am thinking
note left
  a note can also be defined
  on several lines
end note
@enduml
```

## 其他的注释信息方式

```plantuml
@startuml
participant Alice
participant Bob
note left of Alice #aqua
  This is displayed left of Alice.
end note
note right of Alice: This is displayed right of Alice.
note over Alice: This is displayed over Alice.
note over Alice, Bob #FFAAAA: This is displayed\n over Bob and Alice.
@enduml
```

## 改变备注框的形状 [hnote 和 rnote]

```plantuml
@startuml
caller -> server : conReq
hnote over caller : 空闲
caller <- server : conConf
rnote over server
  "r"是正方形
  "h"是六边形
endrnote
@enduml
```

## 在多个参与者添加备注 [across]

```plantuml
@startuml
Alice->Bob:m1
Bob->Charlie:m2
note across: 新方法：\n""note across""
Bob->Alice
hnote across: 跨越所有参与者的备注。
@enduml
```

## 在同一级对齐多个备注 [/]

```plantuml
@startuml
note over Alice : Alice的初始状态
/ note over Bob : Bob的初始状态
Bob -> Alice : hello
@enduml
```

## Creole 和 HTML

```plantuml
@startuml
participant Alice
participant "The **Famous** Bob" as Bob
Alice -> Bob : hello --there--
Bob -> Alice : ok
note left
  This is **bold**
  This is //italics//
  This is ""monospaced""
end note
@enduml
```

## 分隔符

```plantuml
@startuml
== 初始化 ==
Alice -> Bob: 认证请求
Bob --> Alice: 认证响应
== 重复 ==
Alice -> Bob: 认证请求
Alice <-- Bob: 认证响应
@enduml
```

## 引用

```plantuml
@startuml
participant Alice
actor Bob
ref over Alice, Bob : init
Alice -> Bob : hello
ref over Bob
  This can be on several lines
end ref
@enduml
```

## 延迟

```plantuml
@startuml
Alice -> Bob: 认证请求
...
Bob --> Alice: 认证响应
...5分钟后...
Bob --> Alice: 再见！
@enduml
```

## 文本换行

```plantuml
@startuml
skinparam maxMessageSize 50
participant a
participant b
a -> b :这\n一条\n是\n手动换行
a -> b :this is a very long message on several words
@enduml
```

## 空间

使用 `|||` 添加空间，`||N||` 指定像素数：

```plantuml
@startuml
Alice -> Bob: message 1
Bob --> Alice: ok
|||
Alice -> Bob: message 2
Bob --> Alice: ok
||45||
Alice -> Bob: message 3
@enduml
```

## 生命线的激活与撤销

```plantuml
@startuml
participant User
User -> A: DoWork
activate A
A -> B: << createRequest >>
activate B
B -> C: DoWork
activate C
C --> B: WorkDone
destroy C
B --> A: RequestCreated
deactivate B
A -> User: Done
deactivate A
@enduml
```

支持嵌套生命线和颜色：

```plantuml
@startuml
participant User
User -> A: DoWork
activate A #FFBBBB
A -> A: Internal call
activate A #DarkSalmon
A -> B: << createRequest >>
activate B
B --> A: RequestCreated
deactivate B
deactivate A
A -> User: Done
deactivate A
@enduml
```

自动激活：

```plantuml
@startuml
autoactivate on
alice -> bob : hello
bob -> bob : self call
bill -> bob #005500 : hello from thread 2
bob -> george ** : create
return done in thread 2
return rc
bob -> george !! : delete
return success
@enduml
```

## 返回

```plantuml
@startuml
Bob -> Alice : hello
activate Alice
Alice -> Alice : some action
return bye
@enduml
```

## 创建参与者

```plantuml
@startuml
Bob -> Alice : hello
create Other
Alice -> Other : new
create control String
Alice -> String
note right : You can also put notes!
Alice --> Bob : ok
@enduml
```

## 激活、撤销和创建的快捷语法

- `++` 激活目标
- `--` 撤销激活源
- `**` 创建目标实例
- `!!` 摧毁目标实例

```plantuml
@startuml
alice -> bob ++ : hello
bob -> bob ++ : self call
bob -> bib ++ #005500 : hello
bob -> george ** : create
return done
return rc
bob -> george !! : delete
return success
@enduml
```

## 进入和发出消息

```plantuml
@startuml
[-> A: DoWork
activate A
A -> A: Internal call
activate A
A ->] : << createRequest >>
A<--] : RequestCreated
deactivate A
[<- A: Done
deactivate A
@enduml
```

## 缩短的进入信息与发出信息箭头

```plantuml
@startuml
?-> Alice : ""?->""
[-> Alice : ""[->""
Alice ->] : ""->\]""
Alice ->? : ""->?""
Alice -> Bob : ""->"" 
@enduml
```

## 锚点和持续时间

```plantuml
@startuml
!pragma teoz true
{start} Alice -> Bob : start doing things during duration
Bob -> Max : something
Max -> Bob : something else
{end} Bob -> Alice : finish
{start} <-> {end} : some time
@enduml
```

## 构造类型和圈点

```plantuml
@startuml
participant "Famous Bob" as Bob << Generated >>
participant Alice << (C,#ADD1B2) Testable >>
Bob->Alice: First message
@enduml
```

## 包裹参与者

```plantuml
@startuml
box "Internal Service" #LightBlue
  participant Bob
  participant Alice
end box
participant Other
Bob -> Alice : hello
Alice -> Other : hello
@enduml
```

## 移除脚注

```plantuml
@startuml
hide footbox
title Footer removed
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response
@enduml
```

## 外观参数（skinparam）

```plantuml
@startuml
skinparam sequenceArrowThickness 2
skinparam roundcorner 20
skinparam maxmessagesize 60
skinparam sequenceParticipant underline
actor User
participant "First Class" as A
participant "Second Class" as B
participant "Last Class" as C
User -> A: DoWork
activate A
A -> B: Create Request
activate B
B -> C: DoWork
activate C
C --> B: WorkDone
destroy C
B --> A: Request Created
deactivate B
A --> User: Done
deactivate A
@enduml
```

## 隐藏孤立参与者

```plantuml
@startuml
hide unlinked
participant Alice
participant Bob
participant Carol
Alice -> Bob : hello
@enduml
```

## 给分组信息着色

```plantuml
@startuml
Alice -> Bob: Authentication Request
alt#Gold #LightBlue Successful case
  Bob -> Alice: Authentication Accepted
else #Pink Failure
  Bob -> Alice: Authentication Rejected
end
@enduml
```

## 并行信息（使用 teoz）

```plantuml
@startuml
!pragma teoz true
Alice -> Bob : hello &
Bob -> Charlie : hi
@enduml
```
