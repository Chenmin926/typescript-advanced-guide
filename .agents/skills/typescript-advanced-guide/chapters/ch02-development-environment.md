# Chapter 2: 打造 TypeScript 开发环境

## Core Idea
高质量的 TypeScript 学习与开发环境必须让“编写、检查、运行、试验”形成短反馈回路。编辑器提示、Playground、快速执行器和兼容性探针分别解决不同阶段的问题。

## Frameworks Introduced
- **四段式反馈环**：编辑器即时提示 → 编译器检查 → 快速运行 → 最小化类型实验。
  - When to use: 环境反馈慢、类型错误难定位或需要验证边界行为时。
  - How: VS Code 负责导航与提示；tsc 负责权威检查；ts-node/ts-node-dev 负责运行；Playground 负责隔离实验。
- **最小复现法**：将复杂项目中的类型问题缩减成独立类型片段，再判断兼容性。

## Key Concepts
- **VS Code TypeScript 服务**：提供补全、跳转、重构与诊断。
- **Playground**：快速切换编译选项并观察类型与产物。
- **ts-node**：直接执行 TypeScript，适合脚本和学习示例。
- **ts-node-dev**：监听文件变化并重启执行。
- **TSConfig**：统一编译器行为的工程配置入口。

## Mental Models
- 用 Playground 回答“类型系统会怎样判断”，用项目环境回答“工程最终会怎样构建”。
- 编辑器提示是交互层，tsc 结果才是编译契约。

## Anti-patterns
- **只依赖编辑器红线**：编辑器版本或工作区配置可能与实际构建不一致。
- **在大项目里试验类型体操**：噪声过多，难以区分类型问题与工程问题。
- **全局工具版本漂移**：全局 TypeScript 与项目锁定版本不一致会产生诊断差异。

## Code Examples
~~~bash
npm i ts-node typescript -g
tsc --init
~~~
- **What it demonstrates**: 初始化编译配置并获得直接执行 TypeScript 的能力。

## Reference Tables
| 工具 | 最适合的问题 | 不应替代 |
|---|---|---|
| VS Code | 补全、跳转、重构 | CI 中的类型检查 |
| Playground | 类型最小复现 | 完整项目构建 |
| tsc | 权威类型检查与编译 | 热重载运行器 |
| ts-node-dev | 开发期快速运行 | 生产部署流程 |

## Worked Example
遇到一个泛型赋值错误时，先把相关接口、泛型和一条失败赋值复制到 Playground；确认错误是否受 strict 配置影响；再回到项目中用同版本 tsc 执行 noEmit 检查。这样能区分语言规则、配置差异和第三方声明问题。

## Key Takeaways
1. 让检查与试验尽可能靠近编码动作。
2. 用最小复现验证类型系统，不要在完整项目中盲试。
3. 项目应锁定 TypeScript 版本并由 CI 执行统一检查。

## Connects To
- **Ch 27–28**：系统理解 TSConfig。
- **Ch 22–23**：扩展质量检查与工具链。

