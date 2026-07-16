# Chapter 26: 控制反转与依赖注入

## Core Idea
控制反转把对象创建与依赖组装从业务类中移出，依赖注入则由容器或组合根提供依赖。装饰器与元数据可以简化注册，但核心仍是明确依赖关系和生命周期。

## Frameworks Introduced
- **创建权外移**：业务类只声明需要什么，不负责 new 具体实现。
  - When to use: 服务依赖复杂、需要替换实现、测试隔离或统一生命周期管理时。
  - How: 抽象依赖契约；在构造器声明；由组合根或容器实例化并注入。
- **容器解析流程**：token → provider → 读取依赖 → 递归解析 → 按生命周期缓存。
- **元数据注入**：装饰器记录 token，容器读取参数元数据完成构造。

## Key Concepts
- **IoC**：框架或容器接管控制流程/对象创建。
- **DI**：从外部提供依赖的具体技术。
- **容器**：保存 token 与 provider 的注册和解析规则。
- **Token**：标识依赖的类、字符串或 symbol。
- **Provider**：创建值、类或工厂的规则。
- **生命周期**：singleton、transient、request 等实例复用策略。
- **组合根**：集中完成应用依赖组装的位置。

## Mental Models
- DI 的目标是降低创建耦合，不是消除所有依赖。
- 容器是自动化组合根；越隐式，越需要可观测的注册与错误信息。

## Anti-patterns
- **类内部直接 new 所有依赖**：难以替换、测试和管理生命周期。
- **服务定位器到处 Container.get**：依赖从构造器签名中消失。
- **循环依赖**：通常反映职责边界或抽象方向有问题。
- **把接口直接当运行时 token**：接口会被擦除，必须提供实际 token。

## Code Examples
~~~typescript
class UserService {
  constructor(private readonly repository: UserRepository) {}
}

const service = new UserService(container.get(UserRepository));
~~~
- **What it demonstrates**: 业务类显式声明依赖，创建与选择实现交给外部。

## Reference Tables
| 需求 | 方案 |
|---|---|
| 单元测试替换依赖 | 构造器注入 |
| 多实现选择 | 显式 token |
| 全局共享无状态服务 | singleton |
| 每次独立实例 | transient |
| 请求级上下文 | request scope |

## Worked Example
路由控制器依赖 UserService，UserService 依赖 UserRepository。容器先注册 token 与实现，解析控制器时递归构造仓储和服务。测试中把仓储 token 替换为内存实现，业务代码无需修改。

## Key Takeaways
1. 依赖应在构造器或工厂签名中显式可见。
2. 容器负责创建，不应成为随处调用的全局服务定位器。
3. 接口需要运行时 token 才能参与注入。
4. 生命周期与循环依赖必须被主动设计。

## Connects To
- **Ch 25**：装饰器和反射元数据。
- **Ch 29–30**：NestJS 中的模块与依赖注入实践。

