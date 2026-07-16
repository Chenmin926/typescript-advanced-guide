# Chapter 13: 内置工具类型基础

## Core Idea
内置工具类型不是黑魔法，而是少量基础类型工具的标准组合。按“属性修饰、结构变换、集合运算、模式匹配”分类，比逐个死记实现更有效。

## Frameworks Introduced
- **四类工具类型分类法**：
  - 属性修饰：Partial、Required、Readonly。
  - 结构变换：Pick、Omit、Record。
  - 集合运算：Exclude、Extract、NonNullable。
  - 模式匹配：Parameters、ReturnType、ConstructorParameters、InstanceType。
- **先分类再实现**：遇到新需求时先判断它在改修饰符、键结构、联合集合还是匹配结构。

## Key Concepts
- **映射修饰符**：问号、readonly 及其加减形式。
- **Pick**：保留指定键。
- **Omit**：移除指定键。
- **Record**：由键集合与统一值类型构造对象。
- **Exclude / Extract**：对联合成员执行排除或保留。
- **NonNullable**：移除 null 与 undefined。
- **ReturnType / Parameters**：从函数结构中提取信息。

## Mental Models
- 工具类型是函数：输入类型参数，输出派生类型。
- 属性工具遍历键；集合工具依赖分布式条件类型；模式工具依赖 infer。

## Anti-patterns
- **手写重复派生接口**：源结构变化后不同步。
- **用 Omit 掩盖模型过大**：可能说明领域类型职责混杂。
- **Record 的键和值都过宽**：退化成缺乏约束的字典。
- **盲背实现**：无法在新需求中组合基础能力。

## Code Examples
~~~typescript
type PartialLike<T> = {
  [K in keyof T]?: T[K];
};

type ReturnLike<T> =
  T extends (...args: any[]) => infer R ? R : never;
~~~
- **What it demonstrates**: 属性修饰工具来自映射类型，模式工具来自条件类型与 infer。

## Reference Tables
| 需求 | 首选工具 |
|---|---|
| 所有属性可选 | Partial |
| 只保留部分字段 | Pick |
| 删除部分字段 | Omit |
| 构造键值映射 | Record |
| 联合中排除成员 | Exclude |
| 提取函数返回值 | ReturnType |

## Worked Example
从 User 派生更新参数时，先 Pick 出允许修改的 name 与 avatar，再 Partial 使它们可选。与直接 Partial<User> 相比，id、role 等不可修改字段不会意外进入更新接口。

## Key Takeaways
1. 内置工具类型可以按四类统一理解。
2. 多数实现只组合 keyof、映射、条件与 infer。
3. 工具类型应表达领域约束，而不仅是减少代码。
4. 优先复用标准工具，再补充项目专用工具。

## Connects To
- **Ch 7、12**：工具类型的语法基础。
- **Ch 17**：深层、键过滤和组合式高级工具。

