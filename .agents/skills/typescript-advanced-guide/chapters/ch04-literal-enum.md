# Chapter 4: 字面量类型与枚举

## Core Idea
当一个值只允许来自有限集合时，应把宽泛的 string/number 收窄成字面量联合或枚举，使类型同时承担约束、提示与文档职责。

## Frameworks Introduced
- **有限状态建模**：用字面量联合表示状态集合，用可辨识字段驱动控制流收窄。
  - When to use: 状态码、请求状态、权限、事件种类和互斥对象分支。
  - How: 选择稳定字段作为判别键；每个分支使用不同字面量；消费端先判断判别键。
- **值空间需求判断**：只需要编译期约束时优先字面量联合；同时需要运行时对象时考虑枚举或 const 对象。

## Key Concepts
- **字面量类型**：具体字符串、数字或布尔值对应的精确类型。
- **联合类型**：一组允许类型的集合。
- **可辨识联合**：共享判别字段、其余结构互斥的对象联合。
- **枚举**：同时存在于类型空间与值空间的命名常量集合。
- **数字枚举**：默认自增，并可能生成反向映射。
- **字符串枚举**：值可读且不会自动递增。
- **常量枚举**：通常在编译时内联成员值。

## Mental Models
- 字面量联合是“允许值的集合”；枚举是“带运行时载体的命名集合”。
- 精确类型越靠近领域状态，控制流分析越能自动工作。

## Anti-patterns
- **状态字段声明为普通 string**：失去穷举检查与自动补全。
- **无条件使用数字枚举**：可能引入非预期数值和额外运行时代码。
- **判别字段不稳定**：分支无法可靠收窄。

## Code Examples
~~~typescript
type Result =
  | { status: "success"; data: string }
  | { status: "failure"; message: string };

function render(result: Result) {
  return result.status === "success"
    ? result.data
    : result.message;
}
~~~
- **What it demonstrates**: 字面量联合通过判别字段实现互斥结构和安全访问。

## Reference Tables
| 方案 | 类型期 | 运行时 | 典型用途 |
|---|---:|---:|---|
| 字面量联合 | 是 | 否 | API 状态、事件名称 |
| enum | 是 | 是 | 需要命名空间与运行时成员 |
| const 对象 + as const | 是 | 是 | 更贴近 JavaScript 的常量集合 |

## Worked Example
接口响应不再使用 code: number 与 status: string，而是把成功和失败建成两个对象分支。调用方判断 status 后，编译器自动暴露 data 或 message；新增状态时，穷举检查会提醒所有消费端更新。

## Key Takeaways
1. 有限集合应使用精确类型，不要退化成原始类型。
2. 字面量联合是建模状态机的基础。
3. 是否需要运行时对象决定联合、枚举或常量对象的选择。
4. 判别字段应稳定、唯一且语义明确。

## Connects To
- **Ch 8**：类型守卫与控制流收窄。
- **Ch 24**：TypeScript 扩展语法与 ECMAScript 的边界。

