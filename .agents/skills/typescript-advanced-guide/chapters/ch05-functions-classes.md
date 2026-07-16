# Chapter 5: 函数与 Class 中的类型

## Core Idea
函数类型描述输入、输出和调用方式；类类型描述实例结构、继承契约和可见性。二者共同构成应用程序中的行为边界。

## Frameworks Introduced
- **签名优先设计**：先定义调用签名，再实现函数体。
  - When to use: 公共 API、回调、重载和依赖注入边界。
  - How: 明确必选、可选与剩余参数；标注返回值；对多种调用形式使用重载签名。
- **契约式面向对象**：用 interface 约束实现，用 abstract class 共享规则与部分实现。

## Key Concepts
- **函数类型签名**：参数列表与返回值共同定义可调用类型。
- **可选参数**：可能缺失的参数，通常位于必选参数之后。
- **rest 参数**：把不定数量参数建模为数组或元组。
- **函数重载**：多个外部签名对应一个兼容实现。
- **访问修饰符**：public、protected、private。
- **static**：属于类本身而非实例的成员。
- **implements / extends**：实现结构契约与继承实现。
- **抽象类**：不能直接实例化，可声明抽象成员。

## Mental Models
- 重载是调用者看到的契约，实现签名只是内部兼容层。
- 类在 TypeScript 中同时具有实例类型和值空间构造器。

## Anti-patterns
- **用可选参数模拟完全不同的调用模式**：调用关系不清晰，返回值难以精确。
- **实现签名暴露过宽**：外部可能获得本不该允许的调用形式。
- **滥用继承**：为复用少量代码制造深层类层级。
- **忽略 strictPropertyInitialization**：实例可能在初始化前被读取。

## Code Examples
~~~typescript
function parse(input: string): string[];
function parse(input: string[]): string;
function parse(input: string | string[]) {
  return Array.isArray(input) ? input.join(",") : input.split(",");
}
~~~
- **What it demonstrates**: 多个精确重载签名共享一个联合类型实现。

## Reference Tables
| 需求 | 类型机制 |
|---|---|
| 多种调用形式 | 函数重载 |
| 任意数量同类参数 | rest 参数 |
| 实例必须满足结构 | implements |
| 共享基础实现并限制实例化 | abstract class |
| 仅类内部可见 | private |

## Worked Example
设计解析器时，为字符串输入返回字符串数组，为数组输入返回字符串。不要只声明 string | string[] 到 string | string[]，否则调用者无法根据输入获得精确返回类型；用重载把输入与输出关系写进签名。

## Key Takeaways
1. 公共函数应优先设计类型签名。
2. 重载用于表达输入与输出之间的关联。
3. interface、abstract class 与继承解决不同层次的契约问题。
4. 可见性和初始化检查用于保护对象不变量。

## Connects To
- **Ch 9**：为函数和类引入泛型关联。
- **Ch 15**：理解函数签名的协变与逆变。

