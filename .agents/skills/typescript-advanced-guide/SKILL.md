---
name: typescript-advanced-guide
description: "Knowledge base from \"TypeScript 全面进阶指南\" by 林不渡（linbudu599）. Use when learning or applying TypeScript type-system reasoning, generics, conditional and template literal types, utility types, TSConfig, React/NestJS integration, decorators, DI, or AST tooling."
---

<!-- argument-hint: [topic, framework name, or chapter number] -->

# TypeScript 全面进阶指南
**Author**: 林不渡（linbudu599；源文件未显式署名） | **Sections**: 33 | **Generated**: 2026-07-14

## How to Use This Skill

- **Without arguments** — load the core TypeScript reasoning frameworks below.
- **With a topic** — locate the topic in the index and read the relevant chapter before answering.
- **With a chapter** — requests such as ch12 or ch27 load that chapter directly.
- **For implementation** — combine the book model with the current project’s TypeScript version, TSConfig and framework conventions.

When a question depends on details not present in Core Frameworks, read the indexed chapter and supporting files before answering.

---

## Core Frameworks & Mental Models

### 1. 类型—语法—工程学习路径
Use this map whenever a TypeScript problem feels ambiguous:
- **类型** answers what values and operations are permitted.
- **语法** answers what exists at runtime and how newer ECMAScript syntax is transformed.
- **工程** answers how files, declarations, tools and outputs are organized.

Prefer learning in this order because engineering options depend on language behavior, and advanced type programming depends on basic compatibility and inference.

### 2. 精度阶梯
Move from broad to precise only when precision carries domain value:
**unknown → guarded value → primitive/object → literal union → discriminated domain state**.

Use broad types at untrusted boundaries and precise types inside the domain. Avoid both extremes: any destroys evidence, while over-precise types can make APIs unusable.

### 3. 类型集合与层级
Think of a type as the set of values it permits:
- A literal is a subset of its primitive type.
- A union is a set union.
- unknown is the safe top-like type.
- never is the empty set.
- T extends U asks whether T is assignable to U.

Use this model to reason about constraints, conditional types, union simplification and exhaustiveness.

### 4. 结构兼容与变型
TypeScript usually compares required structure, not declaration names. Compatibility is directional: the source must satisfy the target.

For functions:
- Return values are generally **covariant**: more specific output is safe.
- Parameters are generally **contravariant** under strictFunctionTypes: a handler must accept everything the caller may provide.

Use brands only where structurally identical values carry different domain meaning.

### 5. Derive, Don’t Duplicate
Prefer deriving new types from stable source models:
- keyof T reads the key set.
- T[K] reads property types.
- Mapped types transform each key.
- Standard utility types encode common transformations.

Use generic parameters only when they preserve a relationship between two or more positions. A generic that appears once usually adds no information.

### 6. 工具类型四分类
Classify a type transformation before implementing it:
1. **Property modifiers** — optional, required, readonly.
2. **Structure transforms** — Pick, Omit, Record, key remapping.
3. **Set operations** — Exclude, Extract, NonNullable.
4. **Pattern matching** — Parameters, ReturnType, Promise/array extraction.

This reveals which primitives are needed and prevents memorizing isolated tricks.

### 7. Match—Infer—Rebuild
For conditional, recursive and template-string tools:
1. Match the input against a structure.
2. Capture useful parts with infer.
3. Rebuild the result.
4. Ensure every recursive step reduces the input.

Check union distribution explicitly. Wrap both sides in tuples when the union must be compared as a whole.

### 8. 安全边界
TypeScript types do not validate runtime data. Put API responses, JSON, errors and third-party inputs into unknown, validate them, then construct trusted domain values.

Prefer a schema/type single source of truth when runtime validation and static types must stay aligned.

### 9. 严格工程反馈环
Use complementary tools:
- **tsc** for authoritative type checking.
- **ESLint** for risky patterns and team rules.
- **Prettier** for formatting.
- **Runtime validators** for untrusted data.
- **Type tests** for public generic APIs.
- **AST tools** for syntax-aware checks and migrations.

Start new projects with strict enabled. Handle exceptions locally instead of weakening the whole project.

### 10. 复杂度必须由收益支付
Use advanced types when they remove invalid states, preserve important relationships or materially improve calling experience. Prefer explicit types when an abstraction is single-use, slow, hard to diagnose or difficult for the team to maintain.

---

## Chapter Index

| # | Title | Key Frameworks |
|---|---|---|
| [ch01](chapters/ch01-learning-path.md) | 学习 TypeScript | 类型—语法—工程、生命周期收益 |
| [ch02](chapters/ch02-development-environment.md) | 开发环境 | 反馈环、最小复现 |
| [ch03](chapters/ch03-primitive-object-types.md) | 原始与对象类型 | 值到类型、精确标注 |
| [ch04](chapters/ch04-literal-enum.md) | 字面量与枚举 | 有限状态、可辨识联合 |
| [ch05](chapters/ch05-functions-classes.md) | 函数与 Class | 签名、重载、类契约 |
| [ch06](chapters/ch06-any-unknown-never-assertions.md) | 特殊类型与断言 | unknown 边界、never 穷举 |
| [ch07](chapters/ch07-type-tools-basics-i.md) | 类型工具（上） | keyof、索引、映射 |
| [ch08](chapters/ch08-type-tools-basics-ii.md) | 类型工具（下） | typeof、守卫、收窄 |
| [ch09](chapters/ch09-generics.md) | 泛型 | 关系建模、约束与推导 |
| [ch10](chapters/ch10-structural-type-system.md) | 结构化类型系统 | 结构兼容、品牌类型 |
| [ch11](chapters/ch11-type-hierarchy.md) | 类型层级 | Top/Bottom、集合包含 |
| [ch12](chapters/ch12-conditional-types-infer.md) | 条件类型与 infer | 模式匹配、分布 |
| [ch13](chapters/ch13-builtin-utility-types.md) | 内置工具类型基础 | 四类工具类型 |
| [ch14](chapters/ch14-contextual-typing.md) | 上下文类型 | 双向推导、void 回调 |
| [ch15](chapters/ch15-variance.md) | 协变与逆变 | 生产者—消费者 |
| [ch16](chapters/ch16-type-programming-balance.md) | 类型编程的平衡 | 价值—复杂度评估 |
| [ch17](chapters/ch17-advanced-utility-types.md) | 工具类型进阶 | 深层递归、键过滤 |
| [ch18](chapters/ch18-template-literal-types.md) | 模板字符串类型 | 字符串空间、键重映射 |
| [ch19](chapters/ch19-template-literal-utilities.md) | 字符串工具进阶 | 匹配—提取—重组 |
| [ch20](chapters/ch20-declarations-directives-namespaces.md) | 声明与指令 | 类型覆盖、模块扩展 |
| [ch21](chapters/ch21-react-typescript.md) | React + TypeScript | 组件泛型、Hooks |
| [ch22](chapters/ch22-eslint-typescript.md) | ESLint | 职责分离、规则分级 |
| [ch23](chapters/ch23-typescript-toolchain.md) | 工具链 | 生命周期选型、Schema 闭环 |
| [ch24](chapters/ch24-typescript-ecmascript.md) | TypeScript 与 ECMAScript | 语法边界、TC39 |
| [ch25](chapters/ch25-decorators-metadata.md) | 装饰器与元数据 | 装饰位置、元数据驱动 |
| [ch26](chapters/ch26-ioc-di.md) | IoC 与 DI | 创建权外移、容器解析 |
| [ch27](chapters/ch27-tsconfig-build.md) | TSConfig 构建配置 | 输入、解析、产物 |
| [ch28](chapters/ch28-tsconfig-check-project.md) | TSConfig 检查配置 | strict、项目引用 |
| [ch29](chapters/ch29-nestjs-prisma-prerequisites.md) | NestJS + Prisma 基础 | 后端分层、Schema 驱动 |
| [ch30](chapters/ch30-node-api-deployment.md) | Node API 与部署 | 部署闭环、环境分离 |
| [ch31](chapters/ch31-typescript-ast.md) | TypeScript AST | Checker、CodeMod |
| [ch32](chapters/ch32-conclusion.md) | 结束与开始 | 学习闭环、知识地图 |
| [ch33](chapters/ch33-interview.md) | TypeScript 面试 | 五层回答法 |

## Topic Index

- **any / unknown / never** → ch06, ch11, ch33
- **AST / CodeMod** → ch31
- **conditional types / infer** → ch12, ch13, ch17, ch19
- **decorators / metadata** → ch25, ch26, ch27
- **DI / IoC** → ch26, ch29
- **enum / literal types** → ch04
- **ESLint / Prettier** → ch22, ch23
- **generics** → ch09, ch17, ch21
- **keyof / indexed access / mapped types** → ch07, ch13, ch17
- **NestJS / Prisma** → ch29, ch30
- **React** → ch21
- **runtime validation / schema** → ch23, ch29
- **structural typing / branding** → ch10
- **template literal types** → ch18, ch19
- **TSConfig / strict / project references** → ch27, ch28
- **type assertions / guards** → ch06, ch08
- **type declarations / import type** → ch20
- **type hierarchy / compatibility** → ch10, ch11, ch15
- **utility types** → ch13, ch17
- **variance / callbacks** → ch14, ch15, ch21
- **字面量联合 / 状态机** → ch04, ch08
- **类型编程权衡** → ch16, ch33
- **类型推导 / 上下文类型** → ch01, ch09, ch14
- **函数重载 / Class** → ch05
- **工具链 / 构建** → ch02, ch22, ch23, ch27

## Supporting Files

- [glossary.md](glossary.md) — key terms and definitions
- [patterns.md](patterns.md) — reusable TypeScript reasoning and engineering patterns
- [cheatsheet.md](cheatsheet.md) — compact decision rules and configuration defaults

---

## Scope & Limits

This skill captures the source book’s TypeScript mental models and examples. TypeScript, decorators, React, NestJS, Prisma, ESLint, Heroku and module-resolution behavior evolve; verify current project versions and official documentation before applying version-sensitive commands or configuration.

