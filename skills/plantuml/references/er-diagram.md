# ER 图（实体关系图，Chen 表示法）

ER 图使用 `@startchen` / `@endchen` 标记（而非 `@startuml` / `@enduml`），基于 Chen 实体关系表示法，也支持增强 ER（EER）扩展符号。

## 最小示例

### 垂直（默认）

```plantuml
@startchen
entity Person {
}
entity Location {
}
relationship Birthplace {
}
Person -N- Birthplace
Birthplace -1- Location
@endchen
```

### 横向

```plantuml
@startchen
left to right direction
entity Person {
}
entity Location {
}
relationship Birthplace {
}
Person -N- Birthplace
Birthplace -1- Location
@endchen
```

## 实体与属性

实体对应模型中的"事物"，可含复合属性、键属性（`<<key>>`）、派生属性（`<<derived>>`）、多值属性（`<<multi>>`）及域定义。

```plantuml
@startchen
entity DIRECTOR {
  Number : INTEGER <<key>>
  Name {
    Fname : STRING
    Lname : STRING
  }
  Born : DATE
  Died : DATE
  Age : INTEGER
}
entity CUSTOMER {
  Number : INTEGER <<key>>
  Bonus : REAL <<derived>>
  Name : STRING <<multi>>
}
@endchen
```

## 关系

关系描述实体间的联系，支持基数（`1`、`N`、`M`）、完全参与（双线 `=`）和部分参与（单线 `-`），也可携带属性。

```plantuml
@startchen
entity CUSTOMER {
  Number <<key>>
  Name
}
entity MOVIE {
  Code <<key>>
}
relationship RENTED_TO {
  Date
}
RENTED_TO =1= CUSTOMER
RENTED_TO -N- MOVIE
@endchen
```

### 结构约束（范围表示基数）

用 `(min, max)` 表示参与约束：

```plantuml
@startchen
entity CUSTOMER {
  Number <<key>>
  Name
}
entity MOVIE {
  Code <<key>>
}
relationship RENTED_TO {
  Date
}
RENTED_TO -(1,N)- CUSTOMER
RENTED_TO -(0,1)- MOVIE
@endchen
```

## 标识关系（弱实体）

弱实体没有能唯一标识实例的键属性，用 `<<weak>>` 标注，对应关系用 `<<identifying>>` 标注。

```plantuml
@startchen
entity PARENT {
  Number <<key>>
  Name
}
entity CHILD <<weak>> {
  Name <<key>>
  Age
}
relationship PARENT_OF <<identifying>> {
}
PARENT_OF -1- PARENT
PARENT_OF =N= CHILD
@endchen
```

## 别名

用 `as` 关键字给实体、关系和属性定义别名（显示名称）。

```plantuml
@startchen
entity "Customer" as CUSTOMER {
  "customer number" as Number <<key>>
  "member bonus" as Bonus <<derived>>
  "first and last names" as Name <<multi>>
}
entity "Movie" as MOVIE {
  "barcode" as Code
}
relationship "was-rented-to" as RENTED_TO {
  "date rented" as Date
}
RENTED_TO -1- CUSTOMER
RENTED_TO -N- MOVIE
@endchen
```

## 子类与分类

子类/超类关系用集合论子集符号表示：
- `->-` 部分参与，`=>=` 完全参与
- `d` 互斥（disjoint），`o` 重叠（overlapping）
- `U` 表示 Union（分类/联合类型）

**IMPORTANT: `o`, `d`, `U` 的花括号在同一行**

```plantuml
@startchen

entity CUSTOMER {
}

entity PARENT {
}

entity MEMBER {
}

CUSTOMER ->- PARENT
MEMBER -<- CUSTOMER

@endchen
```


```plantuml
@startchen
entity CUSTOMER {
}
entity PARENT {
}
entity MEMBER {
}
CUSTOMER ->- o { PARENT, MEMBER }

entity CHILD {
}
entity TODDLER {
}
entity PRIMARY_AGE {
}
entity TEENAGER {
}
CHILD =>= d { TODDLER, PRIMARY_AGE, TEENAGER }
@endchen
```

分类（Union 类型）示例：

```plantuml
@startchen
entity CUSTOMER {
}
entity EMPLOYEE {
}
entity PERSON {
}
PERSON ->- U { CUSTOMER, EMPLOYEE }
@endchen
```

## 样式

支持 `<style>` 块对实体属性应用样式类：

```plantuml
@startchen movies
<style>
.red {
  BackGroundColor Red
  FontColor White
}
.blue {
  BackGroundColor Blue
  FontColor White
}
</style>
entity "Director" as DIRECTOR {
  "No." as Number <<key>>
  Name {
    Fname
    Lname
  }
  Born : DATE
  Died <<red>>
  Age <<blue>>
}
@endchen
```

## 复杂示例

```plantuml
@startchen movies
entity "Director" as DIRECTOR {
  "No." as Number <<key>>
  Name {
    Fname
    Lname
  }
  Born : DATE
  Died
  Age
}
entity "Customer" as CUSTOMER {
  Number <<key>>
  Bonus <<derived>>
  Name <<multi>>
}
entity "Movie" as MOVIE {
  Code
}
relationship "was-rented-to" as RENTED_TO {
  Date
}
RENTED_TO -1- CUSTOMER
RENTED_TO -N- MOVIE
RENTED_TO -(N,M)- DIRECTOR
entity "Parent" as PARENT {
}
entity "Member" as MEMBER {
}
CUSTOMER ->- PARENT
MEMBER -<- CUSTOMER
entity "Kid" as CHILD <<weak>> {
  Name <<key>>
}
relationship "is-parent-of" as PARENT_OF <<identifying>> {
}
PARENT_OF -1- PARENT
PARENT_OF =N= CHILD
entity "Little Kid" as TODDLER {
  FavoriteToy
}
entity "Primary-Aged Kid" as PRIMARY_AGE {
  FavoriteColor
}
entity "Teenager" as TEEN {
  Hobby
}
CHILD =>= d { TODDLER, PRIMARY_AGE, TEEN }
entity "Human" as PERSON {
}
PERSON ->- U { CUSTOMER, DIRECTOR }
@endchen
```
