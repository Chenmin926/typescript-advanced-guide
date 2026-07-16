# Chapter 18: 模板字符串类型入门

## Core Idea
模板字符串类型把字符串拼接、联合展开和模式匹配带入类型系统，可用于构造事件名、路径、属性访问器和具有格式约束的字符串 API。

## Frameworks Introduced
- **字符串空间构造**：用固定片段与字面量联合组合出允许字符串集合。
  - When to use: 事件名称、CSS 属性、路由片段、getter/setter 名称。
  - How: 将稳定前后缀写入模板；把变化部分限制为字面量联合；避免使用宽泛 string。
- **键重映射管线**：遍历 keyof T，在 as 后生成新键，再复用原属性值。

## Key Concepts
- **模板字符串类型**：在类型位置组合字符串字面量。
- **联合展开**：插值位置的联合会产生笛卡尔积。
- **键重映射 as**：映射类型中改变或过滤键名。
- **Capitalize / Uncapitalize**：调整首字符大小写。
- **Uppercase / Lowercase**：转换整体大小写。
- **字符串模式匹配**：在模板结构中使用 infer 提取片段。

## Mental Models
- 模板字符串类型生成的是字符串集合，不是运行时字符串。
- 一旦插值退化为 string，精确集合会迅速变宽。

## Anti-patterns
- **用模板类型验证任意复杂格式**：类型系统不替代运行时解析与验证。
- **联合组合规模过大**：笛卡尔积会拖慢编译器。
- **忘记键可能含 number/symbol**：字符串重映射通常需约束 K extends string。
- **只追求漂亮 API**：复杂错误提示可能抵消收益。

## Code Examples
~~~typescript
type World = "World";
type Greeting = `Hello ${World}`;

type Getters<T extends object> = {
  [K in keyof T as K extends string
    ? `get${Capitalize<K>}`
    : never]: () => T[K];
};
~~~
- **What it demonstrates**: 构造精确字符串类型并由对象键生成 getter API。

## Reference Tables
| 需求 | 主要能力 |
|---|---|
| 拼接字符串类型 | 模板字符串 |
| 组合多个联合 | 插值联合展开 |
| 修改对象键名 | 映射类型 as |
| 大小写转换 | 内置字符串工具 |
| 提取字符串片段 | infer 模式匹配 |

## Worked Example
给 Model 生成事件名时，把每个字符串键 K 转换为 on + Capitalize<K> + Changed，并让回调参数使用 T[K]。name 事件只接收 string，age 事件只接收 number，调用端同时获得自动补全和精确参数类型。

## Key Takeaways
1. 模板字符串类型适合有限、规则化的字符串空间。
2. 键重映射可从数据模型派生 API 名称。
3. 字符串联合组合要控制规模。
4. 复杂格式仍需运行时验证。

## Connects To
- **Ch 17**：映射类型与键过滤。
- **Ch 19**：递归字符串工具类型。

