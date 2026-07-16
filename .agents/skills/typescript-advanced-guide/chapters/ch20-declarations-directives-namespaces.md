# Chapter 20: 类型声明、类型指令与命名空间

## Core Idea
工程中的类型能力不仅来自源码标注，还来自声明文件、检查指令、模块扩展和仅类型导入。关键是让类型定义覆盖真实运行时边界，同时避免用指令掩盖长期问题。

## Frameworks Introduced
- **类型覆盖分层**：项目源码 → 第三方包自带声明 → DefinitelyTyped → 项目补充声明。
  - When to use: JavaScript 包无类型、全局变量、资源模块和库声明不完整时。
  - How: 优先使用包自带类型；再找 @types；最后在项目声明文件中补充或扩展。
- **抑制指令选择规则**：确需临时忽略错误时优先 ts-expect-error，使错误消失后得到提醒。

## Key Concepts
- **ts-ignore**：忽略下一行错误，不检查其是否仍然必要。
- **ts-expect-error**：预期下一行存在错误，否则自身报错。
- **ts-check / ts-nocheck**：控制 JavaScript 文件的类型检查。
- **declare**：描述已存在但不由当前 TypeScript 代码创建的值。
- **声明文件 .d.ts**：只承载类型声明，不生成运行时代码。
- **模块扩展**：为已有模块声明补充成员。
- **三斜线指令**：声明文件间的特殊引用机制。
- **import type / export type**：明确只在类型空间使用的依赖。

## Mental Models
- 声明文件是运行时事实的静态说明书，不是运行时实现。
- 类型缺失应在边界修复，而不是在每个调用点断言。

## Anti-patterns
- **长期保留 ts-ignore**：错误修复后不会提醒，技术债不可见。
- **声明与运行时不一致**：会制造比缺少类型更危险的假安全。
- **在应用代码滥用 namespace**：现代模块系统通常更清晰。
- **值导入仅用于类型**：可能产生不必要的运行时依赖。

## Code Examples
~~~typescript
// @ts-expect-error legacy API requires an invalid compatibility call
legacyCall(unknownOption);

declare module "legacy-package" {
  export function parse(input: string): unknown;
}
~~~
- **What it demonstrates**: 可审计的错误抑制和第三方模块声明补全。

## Reference Tables
| 场景 | 首选方案 |
|---|---|
| 包自带类型 | 直接使用 |
| 社区维护类型 | 安装 @types 包 |
| 局部缺失声明 | 项目 .d.ts |
| 扩展已有模块 | module augmentation |
| 暂时保留已知错误 | ts-expect-error |
| 仅类型依赖 | import type |

## Worked Example
引入没有声明的 legacy-package 时，在 typings 目录写最小且真实的模块声明，只暴露项目实际使用的 parse API，并把返回值设为 unknown。调用端完成验证后再进入领域模型，避免直接声明成 any。

## Key Takeaways
1. 声明必须反映真实运行时行为。
2. 类型缺口优先在边界统一修复。
3. 临时抑制优先使用可自检的 ts-expect-error。
4. 仅类型导入能明确依赖并改善构建行为。

## Connects To
- **Ch 6、8**：unknown 边界与收窄。
- **Ch 27–28**：types、typeRoots 与模块相关配置。

