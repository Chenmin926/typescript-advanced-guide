# Chapter 9: 无处不在的泛型

## Core Idea
泛型用于保留输入与输出、容器与元素、多个参数之间的类型关系。它不是“任意类型”的别名，而是把具体类型推迟到使用点决定。

## Frameworks Introduced
- **关系建模法**：只有需要表达两个位置之间的类型关联时才引入泛型。
  - When to use: 容器、转换函数、工厂、组件、类和可复用工具类型。
  - How: 找出变化的类型位置；用 T 命名；通过 extends 限制能力；必要时提供默认值。
- **约束而非断言**：泛型体需要某种能力时，通过约束声明，而不是在实现中强制断言。

## Key Concepts
- **类型参数**：在声明时保留、使用时具体化的类型变量。
- **泛型约束**：T extends Constraint，限定可接受类型及可用能力。
- **泛型默认值**：未显式传入且无法推断时采用的类型。
- **多泛型关联**：使用多个参数表达键和值、输入和输出等关系。
- **泛型推导**：根据实参和上下文自动确定类型参数。
- **泛型类/接口/函数**：在不同声明层级复用关系。

## Mental Models
- 泛型是类型层的参数，不是 any。
- 好的泛型会保留信息；差的泛型只把具体类型改名为 T。

## Anti-patterns
- **只出现一次的泛型参数**：没有建立关系，通常可直接使用约束类型。
- **约束过宽**：实现仍需大量断言，说明真正所需能力未被表达。
- **泛型参数过多**：调用者难以理解，推导也容易失效。
- **显式传入本可推导的类型**：增加噪声并可能与实参不一致。

## Code Examples
~~~typescript
function getProperty<T extends object, K extends keyof T>(
  target: T,
  key: K
): T[K] {
  return target[key];
}
~~~
- **What it demonstrates**: K 受 keyof T 约束，返回值保留目标属性的精确类型。

## Reference Tables
| 需求 | 泛型形式 |
|---|---|
| 容器元素保持一致 | Container<T> |
| 键必须来自对象 | K extends keyof T |
| 可选配置默认类型 | T = Default |
| 输入决定输出 | function map<T, R> |

## Worked Example
实现属性读取函数时，如果 key 只是 string，返回值只能变成宽泛联合或 unknown。把对象建模为 T、键建模为 K extends keyof T，并返回 T[K]，调用 user 与 age 时即可得到 number，而不是丢失关系。

## Key Takeaways
1. 泛型的价值是保存类型关系。
2. 约束用于声明实现真正依赖的能力。
3. 优先让编译器推导类型参数。
4. 泛型数量应与必要关系数量一致。

## Connects To
- **Ch 12–19**：泛型是条件类型与类型编程的输入接口。
- **Ch 21**：React Hooks 与组件中的泛型坑位。

