# Chapter 12: 条件类型与 infer

## Core Idea
条件类型把可赋值关系变成类型层的分支逻辑，infer 则从匹配结构中提取局部类型。二者是实现模式匹配工具类型的核心。

## Frameworks Introduced
- **类型模式匹配**：用 T extends Pattern ? Yes : No 判断结构，并在 Pattern 中 infer 目标部分。
  - When to use: 提取返回值、Promise 值、数组元素、函数参数和对象子结构。
  - How: 先写待匹配结构；在目标位置放 infer U；定义匹配与回退结果。
- **分布控制**：裸类型参数作用于联合时会逐成员分发；用元组包装可关闭分布。

## Key Concepts
- **条件类型**：TypeA extends TypeB ? Result1 : Result2。
- **infer**：在条件类型真分支可用的待推断类型变量。
- **分布式条件类型**：联合类型按成员分别计算再合并。
- **非分布式判断**：把两侧包装在元组中整体比较。
- **递归条件类型**：重复解包嵌套结构。
- **IsAny / IsUnknown**：利用特殊兼容行为识别特殊类型。

## Mental Models
- 条件类型像类型层的 if，infer 像模式中的捕获变量。
- 分布式条件类型像对联合集合执行 map。

## Anti-patterns
- **忽略分布行为**：对联合整体判断却得到逐成员结果。
- **infer 位置过宽**：匹配成功但提取的信息不够精确。
- **递归没有终止分支**：导致实例化过深或难以理解。
- **试图用普通 extends 直接识别 any**：any 的特殊行为会污染结果。

## Code Examples
~~~typescript
type Return<T> =
  T extends (...args: any[]) => infer R ? R : never;

type Element<T> =
  T extends readonly (infer U)[] ? U : never;
~~~
- **What it demonstrates**: 用结构模式提取函数返回值和数组元素。

## Reference Tables
| 目标 | 匹配模式 |
|---|---|
| 函数返回值 | (...args: any[]) => infer R |
| 函数参数元组 | (...args: infer P) => any |
| 数组元素 | readonly (infer U)[] |
| Promise 值 | Promise<infer V> |
| 关闭分布 | [T] extends [U] |

## Worked Example
要实现递归 Awaited，先匹配 Promise<infer V>；若成功，对 V 再次应用自身；若失败，返回原类型。Promise<Promise<number>> 因此逐层解包为 number，而非只得到 Promise<number>。

## Key Takeaways
1. 条件类型基于类型兼容关系分支。
2. infer 用于从已知结构中提取类型。
3. 联合上的裸类型参数默认触发分布。
4. 递归模式必须有清晰的终止条件。

## Connects To
- **Ch 13**：内置模式匹配工具类型。
- **Ch 17–19**：递归工具与字符串模式匹配。

