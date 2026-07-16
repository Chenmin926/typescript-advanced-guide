# Chapter 21: 在 React 中使用 TypeScript

## Core Idea
React 类型设计应围绕组件 Props、泛型组件、Hooks 状态和 ref 边界展开。优先依赖推导，只有状态初值不足、公共组件需要关联或 ref 暴露命令式能力时才显式传入泛型。

## Frameworks Introduced
- **组件契约优先**：先定义 Props 和回调关系，再实现 JSX。
- **Hook 泛型决策**：
  - 初值足够精确：让 useState 推导。
  - 初值为 null 或空容器：显式给出目标联合/元素类型。
  - reducer：由状态与 action 的可辨识联合驱动。
- **派生 Props 法**：使用 ComponentProps 等工具复用原生或现有组件属性。

## Key Concepts
- **函数组件 Props**：普通函数参数即可表达组件契约。
- **组件泛型**：让列表项、列定义、选择回调保持关联。
- **useState**：初始值影响状态类型推导。
- **useCallback / useMemo**：通常由回调或返回表达式推导。
- **useReducer**：适合复杂状态与可辨识 action。
- **useRef**：区分 DOM ref、可变容器和可能为 null 的生命周期。
- **ReactNode / ReactElement**：可渲染内容与具体元素对象的不同范围。
- **ComponentProps**：提取组件或内置标签 Props。

## Mental Models
- Props 是组件的公共 API，Hooks 类型是组件内部状态机。
- 泛型组件的目标是让不同 Props 位置共享同一个数据类型。

## Anti-patterns
- **无条件使用 React.FC**：可能引入不需要的约定并弱化泛型表达。
- **空数组状态被推导为 never[]**：后续无法加入真实元素。
- **对所有 Hooks 显式写泛型**：重复信息并降低推导弹性。
- **把 ReactNode 当成元素实例**：两者可接受范围不同。

## Code Examples
~~~typescript
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
}

function List<T>(props: ListProps<T>) {
  return <>{props.items.map(props.renderItem)}</>;
}
~~~
- **What it demonstrates**: 泛型让 items 元素与 renderItem 参数保持关联。

## Reference Tables
| 场景 | 推荐类型策略 |
|---|---|
| 普通函数组件 | Props 参数类型 |
| null 初始状态 | useState<T \| null> |
| 空数组状态 | useState<T[]> |
| 复杂状态变换 | reducer + action 联合 |
| 包装原生元素 | ComponentProps<"button"> |
| 可渲染 children | ReactNode |

## Worked Example
实现通用 Select 时，以 T 表示选项类型，让 options: T[]、value: T 和 onChange: (value: T) => void 共享同一参数。调用方传入 User[] 后，回调自动获得 User，无需断言。

## Key Takeaways
1. 组件 API 中的关联关系适合用泛型表达。
2. Hooks 优先依赖推导，只在信息不足时补泛型。
3. 状态与 action 应形成可辨识联合。
4. ReactNode、ReactElement 和组件类型不要混用。

## Connects To
- **Ch 9、14–15**：泛型、上下文类型与回调兼容。
- **Ch 22**：React + TypeScript 的质量规则。

