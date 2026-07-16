# Chapter 8: TypeScript 类型工具（下）

## Core Idea
typeof 把值空间中的信息带到类型空间，类型守卫则把运行时检查反馈给控制流分析。两者共同连接 JavaScript 实际值与 TypeScript 静态类型。

## Frameworks Introduced
- **值派生类型**：稳定的配置或函数先定义值，再用 typeof 获取其类型。
  - When to use: 避免同一结构在值与类型中重复声明。
  - How: 保持值声明精确；用 typeof 取得整体类型；配合 keyof 和索引访问继续派生。
- **收窄漏斗**：从宽泛联合或 unknown 开始，通过 typeof、in、instanceof、判别字段或自定义谓词逐步缩小。

## Key Concepts
- **类型查询 typeof**：在类型位置读取变量或属性的静态类型。
- **类型守卫**：能够触发控制流收窄的运行时判断。
- **in 守卫**：根据属性是否存在区分对象分支。
- **instanceof 守卫**：根据原型链收窄类实例。
- **类型谓词**：返回值形如 parameter is Type 的自定义守卫。
- **断言函数**：通过 asserts 声明检查失败时不会继续。
- **接口合并**：同名 interface 声明会合并成员。

## Mental Models
- typeof 在类型位置是“读取声明类型”，在值位置是 JavaScript 运行时操作。
- 类型守卫必须对应真实运行时证据，编译器才应相信收窄结果。

## Anti-patterns
- **手写与常量对象重复的类型**：值更新后类型容易漂移。
- **撒谎的类型谓词**：谓词实现与声明不一致会制造假安全。
- **只检查 truthy**：可能误排除 0、空字符串等合法值。
- **依赖接口合并产生隐式全局修改**：来源难追踪。

## Code Examples
~~~typescript
const config = { mode: "strict", retries: 3 } as const;
type Config = typeof config;

function isError(value: unknown): value is Error {
  return value instanceof Error;
}
~~~
- **What it demonstrates**: 从值派生精确类型，并通过守卫安全使用 unknown。

## Reference Tables
| 守卫 | 适用对象 |
|---|---|
| typeof | 原始类型与函数 |
| in | 结构不同的对象联合 |
| instanceof | 具有运行时构造器的实例 |
| 判别字段 | 可辨识联合 |
| 自定义谓词 | 领域级复合判断 |

## Worked Example
处理 unknown 异常时，先判断 instanceof Error，再读取 message；若是字符串则直接记录；其他值统一序列化。每个分支都有真实运行时证据，避免把任意异常直接断言为 Error。

## Key Takeaways
1. 能从值推导时，不要重复维护类型。
2. 守卫是运行时证据与静态收窄之间的桥梁。
3. 自定义谓词必须保证实现与声明一致。
4. 可辨识联合通常是最稳定的对象收窄方式。

## Connects To
- **Ch 4**：判别字段与可辨识联合。
- **Ch 14**：控制流之外的上下文推导。

