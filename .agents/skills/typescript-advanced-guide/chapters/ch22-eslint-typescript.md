# Chapter 22: 用 ESLint 约束 TypeScript

## Core Idea
TypeScript 负责类型正确性，ESLint 负责可维护的代码约束，Prettier 负责格式统一，Git Hooks 负责把检查前移。规则集应分层采用，而不是一次启用所有严格规则。

## Frameworks Introduced
- **职责分离工具链**：tsc 查类型，ESLint 查模式与风险，Prettier 查格式，Hooks 查提交入口。
- **规则分级启用**：
  - 基础统一：命名、引号、分号、数组写法。
  - 类型安全：限制 any、断言、非空断言和 ts-comment。
  - 能力提升：可选链、空值合并、穷举检查、类型导入。
- **可修复优先**：先启用可自动修复和低争议规则，再推进需要团队决策的规则。

## Key Concepts
- **@typescript-eslint/parser**：让 ESLint 解析 TypeScript 语法。
- **@typescript-eslint/eslint-plugin**：提供 TypeScript 专用规则。
- **recommended 规则集**：常用基础安全规则。
- **类型感知规则**：需要读取 TSConfig，能力更强但成本更高。
- **eslint-config-prettier**：关闭与 Prettier 冲突的格式规则。
- **Husky / lint-staged**：在 Git 阶段对变更文件执行检查。

## Mental Models
- Lint 规则是一组团队决策，不是越多越好。
- 类型感知 Lint 相当于额外编译分析，应控制运行范围与时机。

## Anti-patterns
- **ESLint 与 Prettier 同时管理格式**：产生规则冲突和反复修改。
- **直接开启最高严格度**：大量历史问题会阻碍迁移。
- **只在 pre-commit 检查**：完整检查仍应由 CI 兜底。
- **禁用规则不写原因**：临时例外会永久化。

## Code Examples
~~~bash
npm i -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin
npm i -D prettier eslint-config-prettier husky lint-staged
~~~
- **What it demonstrates**: 建立 TypeScript 解析、规则、格式和提交前检查的基础工具链。

## Reference Tables
| 目标 | 代表规则/工具 |
|---|---|
| 禁止显式 any | no-explicit-any |
| 控制 ts-comment | ban-ts-comment |
| 优先类型导入 | consistent-type-imports |
| Switch 穷举 | switch-exhaustiveness-check |
| 优先可选链 | prefer-optional-chain |
| 格式统一 | Prettier |

## Worked Example
旧项目迁移时先启用 parser、recommended 与 Prettier 兼容；把明显错误设为 error、风格建议设为 warn；按目录逐步开启类型感知规则；最后由 CI 执行全量检查，lint-staged 只检查本次修改。

## Key Takeaways
1. tsc、ESLint 与 Prettier 各自负责不同问题。
2. 规则应按收益和迁移成本分层启用。
3. 类型感知规则更强，也更耗时。
4. 提交前检查提高反馈速度，CI 保证最终一致。

## Connects To
- **Ch 20**：ts-comment 与类型导入规则。
- **Ch 23**：完整 TypeScript 工具链。

