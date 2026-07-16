# Chapter 17: 内置工具类型进阶

## Core Idea
高级工具类型通过递归、键重映射、集合过滤和模式匹配组合基础积木。设计时应先定义变换规则，再处理边界与递归终止。

## Frameworks Introduced
- **四范式进阶**：
  - 属性修饰进阶：DeepPartial、DeepReadonly、按条件修改修饰符。
  - 结构进阶：键过滤、键分类、结构重组。
  - 集合进阶：差集、交集、补集和特殊类型判断。
  - 模式匹配进阶：递归解包函数、Promise 和容器。
- **递归三问**：匹配什么结构、每次如何缩小、何时返回原值。

## Key Concepts
- **递归条件类型**：条件分支中继续调用自身。
- **深层属性工具**：递归遍历嵌套对象。
- **键过滤**：把不满足条件的键重映射为 never。
- **RequiredKeys / OptionalKeys**：根据修饰符分类键。
- **MutableKeys / ImmutableKeys**：根据 readonly 分类键。
- **PromiseValue**：递归提取 Promise 内层值。

## Mental Models
- 高级工具类型是“遍历结构 + 条件选择 + 递归下降”。
- 键映射为 never 等同于从结果对象中删除该键。

## Anti-patterns
- **把所有 object 都递归**：函数、数组、Date 等对象需要特殊策略。
- **没有保留元组与只读语义**：深层工具可能破坏原始结构。
- **特殊类型检测不严谨**：any、never、unknown 会让普通条件失真。
- **工具名称宽于实际能力**：DeepPartial 若不支持数组，应明确限制。

## Code Examples
~~~typescript
type PromiseValue<T> =
  T extends Promise<infer V> ? PromiseValue<V> : T;

type DeepPartial<T extends object> = {
  [K in keyof T]?: T[K] extends object
    ? DeepPartial<T[K]>
    : T[K];
};
~~~
- **What it demonstrates**: 递归解包与递归属性修饰的基本形态。

## Reference Tables
| 变换目标 | 主要积木 |
|---|---|
| 深层可选 | 映射 + 条件 + 递归 |
| 按值类型选键 | keyof + 索引访问 + 键过滤 |
| 联合差集 | 分布式条件类型 |
| 嵌套 Promise 解包 | infer + 递归 |

## Worked Example
实现 PickByValueType 时，遍历 keyof T；对每个 K 判断 T[K] 是否满足目标值类型；满足则保留 K，否则通过 as never 删除。最终再按保留键读取原属性类型。

## Key Takeaways
1. 复杂工具类型应拆成小型可验证步骤。
2. 递归必须明确缩小输入和终止条件。
3. 键重映射是结构过滤的关键。
4. 深层工具要明确数组、函数与特殊对象策略。

## Connects To
- **Ch 13**：四类基础工具的扩展。
- **Ch 18–19**：键重映射与字符串模式匹配。

