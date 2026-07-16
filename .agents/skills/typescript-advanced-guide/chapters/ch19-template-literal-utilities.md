# Chapter 19: 模板字符串工具类型进阶

## Core Idea
字符串工具类型本质上是递归模式匹配：识别前缀、后缀或分隔符，提取片段，转换后重新组合。Trim、Replace、Split、Join 和 Case 转换都遵循这一套路。

## Frameworks Introduced
- **匹配—提取—重组**：
  - Match: 用模板结构判断字符串形态。
  - Infer: 提取头、尾或分隔符两侧。
  - Rebuild: 递归处理后重新拼接。
- **字符递归与分段递归选择**：按字符处理大小写，按分隔符处理 Split/Join。

## Key Concepts
- **Trim**：递归移除首尾空白。
- **Includes**：判断目标片段是否出现在字符串中。
- **Replace / ReplaceAll**：匹配并替换一个或多个片段。
- **Split**：把字符串递归拆成元组。
- **Join**：把字符串元组递归拼接。
- **Case 转换**：结合字符判断和内置大小写工具重组命名。

## Mental Models
- 字符串模式中的 infer 类似正则捕获组，但能力与匹配策略不同。
- 每次递归都应消耗至少一个字符或一个片段。

## Anti-patterns
- **空搜索串未设保护**：ReplaceAll 可能无法缩小输入。
- **贪心直觉照搬正则**：模板字符串匹配的推断行为应通过用例验证。
- **处理宽泛 string**：无法得到有限、可计算的结果。
- **在业务主线上使用超长递归**：可能触发实例化深度限制。

## Code Examples
~~~typescript
type Includes<
  Source extends string,
  Search extends string
> = Source extends `${infer _Before}${Search}${infer _After}`
  ? true
  : false;

type ReverseName<S extends string> =
  S extends `${infer First} ${infer Last}`
    ? `${Capitalize<Last>} ${First}`
    : S;
~~~
- **What it demonstrates**: 通过模板模式捕获字符串片段并重新组合。

## Reference Tables
| 工具 | 递归单位 | 终止条件 |
|---|---|---|
| Trim | 首/尾字符 | 不再匹配空白 |
| ReplaceAll | 搜索片段 | 不再包含目标 |
| Split | 分隔符两侧 | 无分隔符 |
| Join | 元组首元素 | 元组为空或只剩一项 |
| Case 转换 | 单字符/单词 | 输入耗尽 |

## Worked Example
实现 Split<S, D> 时，若 S 匹配 Head + D + Tail，则返回 [Head, ...Split<Tail, D>]；否则返回 [S]。每次递归都移除一个分隔片段，因此能稳定终止并保留元组顺序。

## Key Takeaways
1. 字符串工具类型遵循匹配、提取、重组。
2. 递归必须持续缩小字符串或元组。
3. 空串、宽泛 string 和长输入是重要边界。
4. 复杂字符串类型应优先服务可预测的 API。

## Connects To
- **Ch 12**：infer 与分支逻辑。
- **Ch 31**：当类型层解析过重时，可改用 AST 工具处理源码。

