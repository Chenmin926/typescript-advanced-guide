# Chapter 11: 从 Top Type 到 Bottom Type

## Core Idea
类型兼容关系可以看成一张从更具体到更宽泛的层级图：字面量位于原始类型之下，unknown 接近安全顶层，never 位于底层。理解层级能直接解释 extends、赋值和联合化简。

## Frameworks Introduced
- **包含关系判断**：用“类型 A 的所有可能值是否都属于类型 B”理解 A extends B。
  - When to use: 条件类型、泛型约束、赋值兼容和工具类型推理。
  - How: 把类型视为值集合；子集可赋给超集；never 是空集；联合是集合并集。
- **上下探索法**：从字面量向原始类型、装箱类型和顶层类型上溯，从普通类型向 never 下探。

## Key Concepts
- **字面量子类型**：具体字面量属于对应原始类型。
- **联合类型层级**：成员类型可赋给包含它的联合。
- **unknown**：安全的顶层类型，接收所有值但不能直接使用。
- **any**：同时表现出顶层与逃生口特征，会破坏普通层级推理。
- **never**：空集，可赋给任意类型。
- **装箱类型**：String、Number 等对象包装类型。
- **extends 判断**：在类型层面检验可赋值关系。

## Mental Models
- 类型越宽，包含的可能值越多；类型越窄，可安全执行的特定操作越多。
- never 不是“空值”，而是“不存在任何值”。

## Anti-patterns
- **把 any 当作正常顶层类型**：它会让条件判断出现双向兼容或不确定结果。
- **混淆 void、undefined 与 never**：三者表达的函数和取值语义不同。
- **用类继承图代替完整类型层级**：结构、联合和特殊类型无法由继承解释。

## Code Examples
~~~typescript
type A = "linbudu" extends string ? true : false;
type B = string extends "linbudu" ? true : false;

declare let impossible: never;
const text: string = impossible;
~~~
- **What it demonstrates**: 字面量是 string 的子类型，never 可流向任何类型。

## Reference Tables
| 类型 | 集合直觉 | 典型能力 |
|---|---|---|
| unknown | 所有可能值 | 必须收窄 |
| string | 所有字符串 | 字符串操作 |
| 字符串字面量 | 一个具体字符串 | 最精确 |
| never | 空集 | 穷举与不可达 |
| any | 绕过集合规则 | 关闭检查 |

## Worked Example
分析 T extends U 时，先不要读成面向对象继承。把 T 的可能值集合与 U 比较：若 T 全部包含于 U，结果为真。于是字面量 extends string 为真，而 string extends 某个字面量为假。

## Key Takeaways
1. extends 核心是可赋值/包含关系。
2. unknown 与 never 分别提供安全顶层和底层。
3. any 是层级推理中的特殊逃生口。
4. 类型集合视角能统一解释联合、约束和条件类型。

## Connects To
- **Ch 12**：条件类型直接使用层级关系。
- **Ch 15**：函数类型在层级上的变换方向。

