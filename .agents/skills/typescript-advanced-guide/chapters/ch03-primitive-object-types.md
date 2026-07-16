# Chapter 3: 原始类型与对象类型

## Core Idea
类型标注的第一步是分清 JavaScript 值空间中的原始值、对象与函数，并使用足够精确的 TypeScript 类型描述它们。尤其要避免混淆 object、Object 与空对象类型。

## Frameworks Introduced
- **从值到类型的映射**：先识别运行时值类别，再选择对应的类型标注。
  - When to use: 为变量、参数、返回值和对象结构建立基础模型时。
  - How: 原始值使用小写类型；结构数据用 interface/type；未知对象边界优先用 object 或精确结构。
- **精确优先原则**：能描述属性结构时，不退化成宽泛 object、Object 或 any。

## Key Concepts
- **原始类型**：string、number、boolean、bigint、symbol、null、undefined。
- **void**：函数不关心返回值，而不是一个普通的“空值”容器。
- **数组类型**：T[] 或 Array<T>。
- **元组**：固定位置、数量和类型的数组结构。
- **interface**：声明可扩展的对象结构。
- **可选/只读属性**：使用问号与 readonly 调整属性约束。
- **object / Object / {}**：分别表示非原始对象、装箱基类语义和几乎所有非 null/undefined 值。

## Mental Models
- 类型应描述“允许进行哪些操作”，而不只是给值贴标签。
- strictNullChecks 开启后，null 与 undefined 是需要显式处理的独立类型。

## Anti-patterns
- **使用大写 String/Number/Boolean**：把装箱对象与原始类型混为一谈。
- **用 {} 表示普通对象**：它会接受许多原始值，语义过宽。
- **用 any 填补尚未建模的对象**：会让错误从边界扩散到内部。

## Code Examples
~~~typescript
const name: string = "linbudu";
const age: number = 24;
const active: boolean = true;

interface Profile {
  readonly id: number;
  nickname?: string;
}
~~~
- **What it demonstrates**: 原始类型标注与对象属性约束。

## Reference Tables
| 目标 | 推荐类型 |
|---|---|
| 任意字符串值 | string |
| 不关心函数返回值 | void |
| 固定位置的数据 | 元组 |
| 可扩展对象契约 | interface |
| 任意非原始对象 | object |

## Worked Example
为用户资料建模时，把不可修改的主键声明为 readonly，把可能不存在的昵称声明为可选属性；若接口返回 null，则显式写入联合类型，而不是依赖关闭 strictNullChecks。调用方由此必须处理缺失状态。

## Key Takeaways
1. 原始类型使用小写名称。
2. 对象应尽可能描述到具体属性。
3. null 与 undefined 的处理策略由严格模式决定。
4. object、Object 与 {} 不能互换使用。

## Connects To
- **Ch 4**：用字面量与枚举进一步提高精度。
- **Ch 7**：用索引类型和映射类型变换对象结构。

