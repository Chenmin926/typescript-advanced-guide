# Chapter 6: any、unknown、never 与类型断言

## Core Idea
any、unknown 与 never 位于类型系统的特殊位置：any 关闭检查，unknown 保留未知边界，never 表示不可能存在的值。类型断言只能覆盖编译器判断，不能改变运行时事实。

## Frameworks Introduced
- **安全未知边界**：外部输入先进入 unknown，再通过检查收窄。
  - When to use: JSON、异常、第三方数据、动态消息和迁移中的旧代码。
  - How: 在边界处验证 typeof、属性或 schema；验证后再进入领域类型。
- **不可能状态检查**：使用 never 对联合类型执行穷举验证。
- **断言最小化原则**：只有掌握编译器缺失的信息时才断言，并把断言限制在最小作用域。

## Key Concepts
- **any**：几乎跳过类型检查，并会向后传播。
- **unknown**：可接收任意值，但使用前必须收窄。
- **never**：没有任何可能值，常见于永不返回函数和穷尽分支。
- **类型断言**：告诉编译器按某类型理解现有值。
- **双重断言**：经 unknown/any 跨越不兼容类型，风险很高。
- **非空断言**：使用感叹号跳过 null/undefined 检查。

## Mental Models
- any 是“关闭警报”，unknown 是“等待检查”，never 是“此处不应到达”。
- 断言是对编译器负责的承诺，不是数据转换。

## Anti-patterns
- **用 any 消除报错**：错误会延迟到运行时并污染后续推导。
- **连续 as unknown as**：通常表示领域模型或边界验证缺失。
- **到处使用非空断言**：掩盖初始化顺序和状态建模问题。
- **把断言当作转换**：as number 不会把字符串变成数字。

## Code Examples
~~~typescript
function assertNever(value: never): never {
  throw new Error("Unexpected value: " + String(value));
}

function read(input: unknown) {
  if (typeof input === "string") return input.length;
  return 0;
}
~~~
- **What it demonstrates**: unknown 先收窄后使用，never 用于不可能分支。

## Reference Tables
| 类型 | 可接收任意值 | 可直接操作 | 推荐用途 |
|---|---:|---:|---|
| any | 是 | 是 | 极少量迁移逃生口 |
| unknown | 是 | 否 | 外部未知输入 |
| never | 否 | 否 | 穷举与永不返回 |

## Worked Example
解析 API 响应时先把结果声明为 unknown，通过对象、字段与字面量检查后构造领域类型。若直接断言为 User，编译器会沉默，但缺失字段仍会在运行时失败。验证使不可信数据只停留在边界。

## Key Takeaways
1. 未知输入优先使用 unknown。
2. any 应被隔离并逐步消除。
3. never 是穷举检查和类型层级的重要工具。
4. 断言不能替代验证、转换或正确建模。

## Connects To
- **Ch 8**：通过类型守卫收窄 unknown。
- **Ch 11–12**：理解特殊类型的层级与条件判断。

