# Chapter 29: Prisma + NestJS Node API 前置知识

## Core Idea
构建 TypeScript Node API 前，应先理解 NestJS 的模块化与依赖注入、Prisma 的 schema 与客户端生成，以及部署平台和数据库连接的基本约束。

## Frameworks Introduced
- **后端分层**：Controller 接收协议请求，Service 承载业务逻辑，Prisma/Repository 负责数据访问，Module 负责组装。
- **Schema 驱动数据层**：在 Prisma schema 中定义数据模型，迁移数据库并生成类型安全客户端。
- **基础设施先行清单**：CLI、环境变量、数据库、迁移、应用模块与部署账号逐项确认。

## Key Concepts
- **NestJS Module**：组织 providers、controllers 和 imports/exports。
- **Controller**：路由与请求响应边界。
- **Provider/Service**：可注入的业务服务。
- **Prisma Schema**：数据源、生成器和模型定义。
- **Prisma Client**：由 schema 生成的类型安全查询客户端。
- **Migration**：数据库结构的版本化变更。
- **Data Mapper / Active Record**：两种数据访问组织方式。
- **ORM / Query Builder**：抽象层级不同的数据访问工具。

## Mental Models
- NestJS 负责应用结构与依赖图，Prisma 负责数据库模型与查询类型。
- 生成的类型来自数据库 schema，但业务模型仍可能需要独立约束。

## Anti-patterns
- **Controller 直接堆积数据库逻辑**：协议、业务和持久化耦合。
- **提交真实数据库密钥**：环境配置泄露。
- **修改 schema 不生成迁移/客户端**：数据库、类型和运行时代码漂移。
- **把 ORM 模型当完整领域模型**：业务规则可能被数据结构绑死。

## Code Examples
~~~typescript
@Controller("cats")
export class CatsController {
  constructor(private readonly cats: CatsService) {}

  @Get()
  findAll() {
    return this.cats.findAll();
  }
}
~~~
- **What it demonstrates**: Controller 只处理路由并通过构造器注入服务。

## Reference Tables
| 层 | 主要职责 |
|---|---|
| Controller | HTTP 输入输出 |
| Service | 业务规则 |
| Prisma Service | 客户端生命周期 |
| Prisma Schema | 数据模型与关系 |
| Migration | 数据库结构演进 |
| Module | 依赖组装 |

## Worked Example
创建 User 模型后运行迁移并生成 Prisma Client；把客户端封装成 Nest provider；UserService 注入该 provider 并实现查询；UserController 只转换 HTTP 参数并调用服务。每层都可独立测试。

## Key Takeaways
1. NestJS 用模块和 DI 管理应用结构。
2. Prisma 以 schema 生成查询客户端和类型。
3. 数据库迁移与客户端生成必须同步。
4. Controller、业务与数据访问应保持边界。

## Connects To
- **Ch 25–26**：NestJS 装饰器与依赖注入基础。
- **Ch 30**：完成 API 与部署。

