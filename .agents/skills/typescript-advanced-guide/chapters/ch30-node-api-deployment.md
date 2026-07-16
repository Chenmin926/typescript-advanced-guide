# Chapter 30: Node API 开发与部署

## Core Idea
完成 API 不只包含业务代码，还包括数据库连接、环境变量、迁移、平台配置和部署验证。部署流程应可重复，并明确区分构建时与运行时配置。

## Frameworks Introduced
- **部署闭环**：创建应用 → 绑定代码仓库 → 配置数据库与环境变量 → 构建 → 迁移 → 启动 → 健康检查。
- **环境分离**：本地、测试与生产使用独立配置和数据资源，代码只读取标准环境变量。
- **端到端切片**：按一个完整资源从 schema、service、controller 到部署逐步打通，再扩展其他 API。

## Key Concepts
- **DATABASE_URL**：Prisma 数据源常用的连接入口。
- **平台远程仓库**：通过平台 CLI 将本地仓库绑定到应用。
- **Build Script**：安装、生成客户端并编译 TypeScript。
- **Start Command**：运行编译后的 Node 入口。
- **Migration Deploy**：在生产环境应用已审核迁移。
- **环境变量**：保存数据库、端口和密钥等环境配置。
- **健康检查**：验证进程、依赖和数据库连接。

## Mental Models
- 部署不是“把源码上传”，而是可复现地生成产物并在目标环境启动。
- 数据库迁移是发布的一部分，必须有失败和回滚策略。

## Anti-patterns
- **把本地 .env 提交到仓库**：生产密钥泄露。
- **生产环境直接使用开发迁移命令**：可能创建或修改未审核结构。
- **只验证进程启动**：数据库和关键依赖可能仍不可用。
- **依赖特定平台旧命令**：平台产品与免费层会变化，应核对当前文档。

## Code Examples
~~~bash
heroku git:remote -a <app-name>
heroku config:set DATABASE_URL=<connection-string>
git push heroku main
~~~
- **What it demonstrates**: 书中以 Heroku 为例绑定应用、配置数据库并部署。

## Reference Tables
| 阶段 | 必查项 |
|---|---|
| 构建 | TypeScript 编译、Prisma generate |
| 配置 | DATABASE_URL、端口、密钥 |
| 发布 | 迁移顺序、启动命令 |
| 验证 | 健康检查、日志、数据库连接 |
| 回滚 | 代码版本与迁移策略 |

## Worked Example
先实现一个 User 查询切片并在本地连接测试数据库；部署平台配置独立 DATABASE_URL；构建阶段生成 Prisma Client；发布阶段应用迁移；启动后调用健康检查与 User API，并通过日志确认连接成功。

## Key Takeaways
1. 部署流程应脚本化、可重复、可验证。
2. 构建、迁移和启动是三个独立阶段。
3. 环境变量与数据资源必须按环境隔离。
4. Heroku 示例具有平台时效性，迁移到其他平台时保留流程而非照搬命令。

## Connects To
- **Ch 27–29**：构建配置、严格检查和后端结构。
- **Ch 23**：构建与运行时校验工具。

