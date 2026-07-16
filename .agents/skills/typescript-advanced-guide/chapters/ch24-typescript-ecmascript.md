# Chapter 24: TypeScript 与 ECMAScript

## Core Idea
TypeScript 同时承担类型系统和语法降级，但 JavaScript 新语法由 TC39 推进。使用新能力时要区分：它是 ECMAScript 语法、TypeScript 专有语法，还是仅类型层能力。

## Frameworks Introduced
- **三问识别法**：
  1. 浏览器或 Node 是否原生支持？
  2. TypeScript 是否只负责降级语法？
  3. 该能力编译后是否完全消失？
- **语义优先降级**：理解新语法的真实语义，再配置 target 和构建工具，不把语法糖当作等价文本替换。

## Key Concepts
- **TC39**：推进 ECMAScript 标准提案的组织。
- **Stage 流程**：提案从探索逐步走向标准化。
- **可选链**：安全访问可能为空的链路。
- **空值合并**：仅在 null/undefined 时采用默认值。
- **逻辑赋值**：将逻辑判断与赋值组合。
- **target**：决定 TypeScript 输出的 JavaScript 语法级别。
- **类型擦除**：接口、类型别名等不进入运行时。

## Mental Models
- TypeScript 可以提前让你使用部分语法，但不能为所有运行时 API 自动提供 polyfill。
- 可选链解决访问安全，空值合并解决默认值，两者不等于普通真假判断。

## Anti-patterns
- **用 || 替代所有默认值**：会把 0、空字符串和 false 当成缺失。
- **以为 target 会注入运行时 API**：Promise、Map 等可能仍需 lib 与 polyfill。
- **把 TypeScript 专有语法当未来标准**：枚举、namespace 等不一定成为 JavaScript。

## Code Examples
~~~javascript
const inner = object?.data?.innerProperty;
const count = inputCount ?? 0;
settings.timeout ??= 3000;
~~~
- **What it demonstrates**: 可选链、空值合并和逻辑赋值的空值语义。

## Reference Tables
| 能力 | 运行时存在 | TypeScript 角色 |
|---|---:|---|
| 可选链 | 是 | 检查并按 target 降级 |
| interface | 否 | 仅类型检查 |
| enum | 是 | 生成运行时代码 |
| Promise API | 是 | 提供类型，不自动 polyfill |

## Worked Example
配置的 retries 允许为 0 时，使用 retries || 3 会错误改成 3；使用 retries ?? 3 只在值为空时回退。选择语法前应先明确“缺失”与“假值”的业务差异。

## Key Takeaways
1. 区分标准语法、专有语法与纯类型能力。
2. TypeScript 降级语法但不保证运行时 API 存在。
3. 可选链与空值合并围绕 null/undefined 设计。
4. target、lib 和 polyfill 解决不同层面的问题。

## Connects To
- **Ch 4、25**：枚举与装饰器的运行时边界。
- **Ch 27**：target、module、lib 等构建配置。

