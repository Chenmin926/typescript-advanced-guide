# Chapter 23: 全链路 TypeScript 工具库

## Core Idea
TypeScript 生态工具应按开发、类型生成、校验和构建阶段选择。先明确当前瓶颈，再引入最小工具组合，避免把功能重叠的工具全部堆入项目。

## Frameworks Introduced
- **生命周期选型法**：
  - 开发执行：ts-node、tsx。
  - 类型/Schema 生成：typescript-json-schema、json-schema-to-typescript。
  - 运行时校验：class-validator、zod。
  - 类型测试与覆盖：tsd、type-coverage。
  - 构建转译：Webpack、Rollup、ESBuild、SWC。
- **静态—运行时闭环**：静态类型描述内部契约，schema/validator 检查外部输入，二者应共享或可生成。

## Key Concepts
- **类型测试**：验证某表达式应通过或应报错。
- **类型覆盖率**：衡量 any 等未受约束区域。
- **Schema 生成**：在 TypeScript 类型与 JSON Schema 间转换。
- **运行时校验器**：真正检查网络、文件和用户输入。
- **转译器**：快速去除类型与转换语法，不一定执行完整类型检查。
- **打包器**：解析模块图并输出可部署产物。

## Mental Models
- 类型检查与运行时验证是互补关系。
- 快速转译器负责“产物速度”，tsc 仍可独立负责“类型正确性”。

## Anti-patterns
- **把 TypeScript 类型当运行时校验**：外部数据不会自动符合声明。
- **用多个重叠构建器**：配置与调试成本上升。
- **只追求构建速度而取消类型检查**：错误会进入产物。
- **类型生成双向循环**：多个事实源容易互相漂移。

## Code Examples
~~~typescript
import { z } from "zod";

const UserSchema = z.object({
  id: z.number(),
  email: z.string().email()
});

type User = z.infer<typeof UserSchema>;
~~~
- **What it demonstrates**: 由运行时 schema 派生静态类型，形成单一事实源。

## Reference Tables
| 问题 | 工具类别 |
|---|---|
| 直接执行 TS | ts-node / tsx |
| 类型行为回归 | tsd |
| any 扩散 | type-coverage |
| 外部输入校验 | zod / class-validator |
| Schema 转换 | TS/JSON Schema 工具 |
| 快速转译 | ESBuild / SWC |
| 库或应用打包 | Rollup / Webpack |

## Worked Example
API 服务使用 zod 校验请求并派生输入类型；CI 用 tsc --noEmit 做完整检查，用 tsd 验证公共泛型 API；生产构建交给快速转译器。每个工具只承担一个明确职责。

## Key Takeaways
1. 先按生命周期定位问题，再选择工具。
2. 外部边界必须有运行时校验。
3. 构建转译与类型检查可以分离。
4. 类型与 schema 应尽量保持单一事实源。

## Connects To
- **Ch 22**：Lint 与提交质量门禁。
- **Ch 29–31**：后端、构建与 AST 场景。

