# Chapter 14: 上下文相关类型

## Core Idea
TypeScript 的推导不只从表达式向外流动，也会从变量、参数位置和 API 签名反向流入表达式。利用上下文类型可以减少标注，同时保持参数与返回值精确。

## Frameworks Introduced
- **双向推导模型**：值提供自下而上的信息，上下文提供自上而下的约束。
  - When to use: 回调、对象字面量、事件处理器和函数赋值。
  - How: 先给承载位置准确类型，再让匿名函数和对象从上下文获得类型。
- **契约位置优先**：把类型写在公共边界，而不是在每个局部参数重复声明。

## Key Concepts
- **上下文类型**：表达式从所在位置获得的期望类型。
- **上下文参数推导**：回调参数由调用签名自动确定。
- **上下文返回值**：表达式被期望返回某种类型。
- **void 返回值兼容**：期望 void 的回调可以实际返回值，调用方只是忽略它。
- **参数数量兼容**：参数更少的函数常可赋给参数更多的回调位置。

## Mental Models
- 类型信息像水流一样双向传播：实参向泛型流动，签名向回调参数流动。
- void 回调表示“调用方不使用返回值”，不等于“实现绝不能返回值”。

## Anti-patterns
- **为每个回调参数重复标注**：增加噪声并可能与库签名漂移。
- **误解 void 为必须无 return**：会错误拒绝 Array.push 等合法回调写法。
- **上下文类型过宽**：会导致匿名表达式也被推导得过宽。

## Code Examples
~~~typescript
window.onerror = (event, source, line, column, error) => {
  console.error(event, source, line, column, error);
};

const numbers = [1, 2, 3];
numbers.forEach(value => numbers.push(value));
~~~
- **What it demonstrates**: 回调参数由上下文推导，期望 void 的回调可返回被忽略的值。

## Reference Tables
| 表达式位置 | 上下文来源 |
|---|---|
| 变量初始化 | 变量显式类型 |
| 函数实参 | 参数调用签名 |
| 对象字面量 | 目标接口 |
| JSX 回调 | 组件属性类型 |

## Worked Example
为表格组件定义 onSelect: (row: Row) => void 后，使用者写 row => row.id 时无需重复标注 Row，且即使表达式返回 id 也仍兼容，因为组件不消费返回值。

## Key Takeaways
1. 类型推导具有双向性。
2. 公共契约准确，局部代码就能更简洁。
3. void 描述调用方对返回值的态度。
4. 推导结果异常时应检查上下文是否过宽或缺失。

## Connects To
- **Ch 9**：泛型推导也依赖上下文。
- **Ch 15**：函数参数数量与变型规则。

