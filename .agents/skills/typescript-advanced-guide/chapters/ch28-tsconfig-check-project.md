# Chapter 28: TSConfig 全解（下）——检查与工程配置

## Core Idea
检查配置决定 TypeScript 愿意接受多大风险，工程配置决定大型项目如何拆分、缓存和与其他编译器兼容。推荐从 strict 基线开始，再对明确边界做局部例外。

## Frameworks Introduced
- **严格基线策略**：新项目开启 strict，再按真实兼容问题逐项调整，不从宽松模式逐年补洞。
- **允许—禁止—严格分类**：
  - 允许类控制是否容忍特定语法或代码。
  - 禁止类把潜在逻辑问题变成错误。
  - 严格类提高 null、函数、属性初始化等安全性。
- **大型项目拆分**：使用 Project References 与 composite 建立可增量构建的项目图。

## Key Concepts
- **strict**：启用一组核心严格检查。
- **strictNullChecks**：显式区分 null/undefined。
- **strictFunctionTypes**：严格检查函数参数变型。
- **strictPropertyInitialization**：确保实例属性初始化。
- **exactOptionalPropertyTypes**：区分属性缺失与显式 undefined。
- **noImplicitAny / noImplicitReturns**：阻止隐式 any 和遗漏返回。
- **skipLibCheck**：跳过声明文件之间的完整检查。
- **isolatedModules**：确保每个文件可被独立转译。
- **incremental**：保存构建信息以加速后续编译。
- **composite / references**：项目引用与构建图。
- **extends**：复用基础配置。

## Mental Models
- strict 是安全基线，不是单一规则。
- skipLibCheck 是构建性能/生态兼容折中，不会修复第三方声明本身。

## Anti-patterns
- **关闭 strict 解决局部错误**：扩大整个项目风险面。
- **把 skipLibCheck 当万能修复**：应用代码和使用处仍可能有问题。
- **references 形成循环**：项目图应保持有向无环。
- **isolatedModules 下使用仅支持全项目分析的写法**：会与 Babel/SWC 等单文件转译器冲突。

## Code Examples
~~~json
{
  "compilerOptions": {
    "strict": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "isolatedModules": true,
    "incremental": true
  }
}
~~~
- **What it demonstrates**: 建立严格检查、单文件转译兼容与增量编译基线。

## Reference Tables
| 风险 | 配置 |
|---|---|
| null 误用 | strictNullChecks |
| 不安全回调 | strictFunctionTypes |
| 属性未初始化 | strictPropertyInitialization |
| 隐式 any | noImplicitAny |
| 大型仓库拆分 | composite/references |
| 单文件转译 | isolatedModules |
| 二次编译加速 | incremental |

## Worked Example
Monorepo 将 core、api、web 拆成 composite 项目，api 与 web 引用 core。根配置只保存共享 strict 规则，各子项目覆盖运行时和 JSX 配置；tsc --build 按依赖顺序增量构建。

## Key Takeaways
1. 新项目默认从 strict 开始。
2. 局部兼容问题应局部处理。
3. Project References 用于构建图和增量缓存。
4. 工程配置要与 Babel、SWC、测试和打包工具协同。

## Connects To
- **Ch 15**：strictFunctionTypes 的类型理论。
- **Ch 22–23**：Lint、转译器与 CI 工具链。

