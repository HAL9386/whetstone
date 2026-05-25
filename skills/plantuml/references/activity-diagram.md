# 活动图（新语法）

活动图用于描述工作流程，包括步骤顺序、分支和并行路径。

## 简单的行动

活动标签以 `:` 开始，以 `;` 结束。

```plantuml
@startuml
:Hello world;
:This is defined on several **lines**;
@enduml
```

## 列表形式的简单行动

用 `-` 分隔：

```plantuml
@startuml
- Action 1
- Action 2
- Action 3
@enduml
```

用 `*` 分隔（支持多层级）：

```plantuml
@startuml
* Action 1
** Sub-Action 1.1
** Sub-Action 1.2
*** Sub-Action 1.2.1
* Action 2
@enduml
```

## 开始/停止/结束

使用 `start`、`stop`、`end` 关键字。

```plantuml
@startuml
start
:Hello world;
:This is defined on several **lines**;
stop
@enduml
```

## 条件

支持 `if...then`、`if...is...then`、`if...equals...then`，以及 `elseif`。

```plantuml
@startuml
start
if (Graphviz installed?) then (yes)
  :process all\ndiagrams;
else (no)
  :process only __sequence__ and __activity__ diagrams;
endif
stop
@enduml
```

垂直模式：

```plantuml
@startuml
!pragma useVerticalIf on
start
if (condition A) then (yes)
  :Text 1;
elseif (condition B) then (yes)
  :Text 2;
else (nothing)
  :Text else;
endif
stop
@enduml
```

## Switch 判断

使用 `switch`、`case`、`endswitch`。

```plantuml
@startuml
start
switch (测试?)
case ( 条件 A )
  :Text 1;
case ( 条件 B )
  :Text 2;
endswitch
stop
@enduml
```

## 条件判断和终止 [kill, detach]

```plantuml
@startuml
if (条件?) then
  #pink:错误;
  kill
endif
#palegreen:行为;
@enduml
```

## 重复循环

```plantuml
@startuml
start
repeat
  :读取数据;
  :生成图片;
  backward:这是一个后撤行为;
repeat while (更多数据?)
stop
@enduml
```

## 打断循环 [break]

```plantuml
@startuml
start
repeat
  :测试某事;
  if (发生错误?) then (没有)
    #palegreen:好的;
    break
  endif
repeat while (某事发生文本过长错误?) is (是的) not (不是)
stop
@enduml
```

## Goto 和标签处理 [label, goto]

注意：目前只是实验性功能。

```plantuml
@startuml
start
if (Test Question?) then (yes)
  label lab
  :shared;
else (no)
  if (Second Test Question?) then (yes)
    goto lab
  else
    :nonShared;
  endif
endif
:merge;
@enduml
```

## while 循环

```plantuml
@startuml
start
while (data available?) 
  :read data;
  :generate diagrams;
endwhile
stop
@enduml
```

## 并行处理 [fork]

```plantuml
@startuml
start
fork
  :行为 1;
fork again
  :行为 2;
end merge
stop
@enduml
```

## 分割处理

```plantuml
@startuml
start
split
  :A;
split again
  :B;
split again
  :C;
end split
:D;
end
@enduml
```

## 注释

```plantuml
@startuml
start
:foo1;
floating note left: This is a note
:foo2;
note right
  This note is on several //lines//
end note
stop
@enduml
```

## 改变颜色

```plantuml
@startuml
start
:开始处理;
#HotPink:读取配置文件;
#AAAAAA:结束处理;
@enduml
```

## 箭头

```plantuml
@startuml
:foo1;
-> You can put text on arrows;
if (test) then
  -[#blue]-> :foo2;
  -[#green,dashed]-> :foo3;
else
  -[#black,dotted]-> :foo4;
endif
-[#gray,bold]-> :foo5;
@enduml
```

## 连接器

```plantuml
@startuml
start
:Some activity;
(A)
detach
(A)
:Other activity;
@enduml
```

## 泳道（Swimlanes）

使用 `|` 定义泳道，可自定义颜色。

```plantuml
@startuml
|Swimlane1|
start
:foo1;
|#AntiqueWhite|Swimlane2|
:foo2;
|Swimlane1|
:foo4;
stop
@enduml
```

## SDL 形状

支持 `<<input>>`、`<<output>>`、`<<procedure>>` 等立体原型语法。

```plantuml
@startuml
start
:input; <<input>>
:output; <<output>>
:procedure; <<procedure>>
end
@enduml
```

## 判断样式

可通过 `skinparam conditionStyle` 设置为 `inside`（默认）、`diamond`、`InsideDiamond`。

## 全局样式

```plantuml
@startuml
<style>
activityDiagram {
  BackgroundColor #33668E
  diamond {
    BackgroundColor #ccf
    FontColor green
  }
  arrow {
    FontColor gold
  }
}
</style>
start
:init;
if (color?) is (<color:red>red) then
  :print red;
else
  :print not red;
endif
end
@enduml
```
