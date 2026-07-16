# Chapter 33: 面试中的 TypeScript

## Core Idea
高质量 TypeScript 面试回答应从“结论、原理、例子、边界、工程选择”展开，而不是只背 API 差异。回答深度来自类型系统模型和实际权衡。

## Frameworks Introduced
- **五层回答法**：
  1. 先给简洁结论。
  2. 解释底层类型机制。
  3. 给最小代码例子。
  4. 补充边界与例外。
  5. 说明工程中如何选择。
- **及格线—优秀线**：及格回答覆盖常用差异；优秀回答进一步连接结构兼容、类型层级、声明合并与工具实现。

## Key Concepts
- **interface vs type**：对象结构、扩展方式、声明合并与可表达范围。
- **类型兼容性**：结构化、方向性和额外属性检查。
- **any / unknown / never**：逃生口、安全顶层与底层。
- **工具类型实现**：映射、条件、infer 和分布。
- **工程权衡**：根据扩展性、错误体验和团队约定选择。

## Mental Models
- 面试题只是入口，真正考察的是能否建立统一解释模型。
- “都能用”不是答案；应说明默认选择与例外场景。

## Anti-patterns
- **罗列差异不解释原因**：无法迁移到新问题。
- **把个人风格说成语言规则**：缺少边界意识。
- **现场写复杂类型却不验证**：容易在特殊类型和分布行为上出错。
- **绝对化结论**：interface/type 等选择常受声明合并与表达能力影响。

## Code Examples
~~~typescript
interface OpenConfig {
  host: string;
}

interface OpenConfig {
  port: number;
}

type ClosedConfig = {
  host: string;
  port: number;
};
~~~
- **What it demonstrates**: interface 支持同名声明合并，type 更适合表达联合、条件等任意类型表达式。

## Reference Tables
| 问题 | 及格线 | 优秀线 |
|---|---|---|
| interface vs type | 语法与扩展差异 | 声明合并、表达范围、工程选择 |
| 类型兼容 | 结构相同可兼容 | 方向性、函数变型、多余属性 |
| 特殊类型 | 基本用途 | 层级位置、传播与穷举 |
| 工具类型 | 能使用标准工具 | 能从基础积木推导实现 |

## Worked Example
回答 interface 与 type 时，先说明二者都能描述对象；再指出 interface 支持声明合并且天然用于开放扩展，type 能表达联合、条件和映射等任意类型；最后给出项目约定：公共可扩展对象优先 interface，组合与计算类型优先 type，但保持团队一致。

## Key Takeaways
1. 回答顺序应从结论到原理和边界。
2. 用最小例子证明，而不是堆砌术语。
3. 把零散题目连接到结构系统、层级和类型编程。
4. 工程选择要给默认规则，也要说明例外。

## Connects To
- **Ch 7–17**：面试高频类型系统与工具类型基础。
- **Ch 20–31**：优秀回答中的工程落地与权衡。

