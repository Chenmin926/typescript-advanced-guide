# Chapter 27: TSConfig 全解（上）——构建相关配置

## Core Idea
TSConfig 的构建配置可按“输入范围、模块解析、产物形态、声明与 Source Map”理解。配置项必须围绕目标运行时、包形态和目录结构协同，而不是逐项孤立设置。

## Frameworks Introduced
- **构建四问**：
  1. 哪些源码进入项目？
  2. 导入路径如何解析？
  3. 输出什么 JavaScript 与模块格式？
  4. 是否生成声明、映射和增量信息？
- **运行时反推配置**：先确定浏览器/Node 版本与模块系统，再选择 target、module、lib 和 moduleResolution。

## Key Concepts
- **files / include / exclude**：控制项目输入文件。
- **rootDir / outDir**：定义源码根与输出目录。
- **baseUrl / paths**：声明编译期路径映射。
- **moduleResolution**：决定模块查找算法。
- **types / typeRoots**：控制自动加载的类型包。
- **target / lib**：输出语法级别与可用运行时 API 类型。
- **module**：输出模块格式。
- **declaration / declarationMap**：生成类型声明与映射。
- **sourceMap / inlineSourceMap**：生成调试映射。
- **jsx**：决定 JSX 保留或转换方式。
- **experimentalDecorators / emitDecoratorMetadata**：旧装饰器及设计元数据配置。

## Mental Models
- paths 主要帮助编译器理解路径，不保证运行时或打包器自动识别。
- target 决定语法输出，lib 决定类型环境，两者不能互相替代。

## Anti-patterns
- **paths 配了但运行时未同步**：构建成功，执行时找不到模块。
- **include 过宽**：把脚本、测试或生成目录意外纳入项目。
- **rootDir 与输出结构不一致**：产物目录出现多余层级。
- **声明包直接暴露内部路径**：消费者 API 不稳定。

## Code Examples
~~~json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "src",
    "outDir": "dist",
    "declaration": true,
    "sourceMap": true
  },
  "include": ["src/**/*.ts"]
}
~~~
- **What it demonstrates**: 以 Node ESM 库为目标协调语法、模块、目录和声明产物。

## Reference Tables
| 决策 | 主要配置 |
|---|---|
| 源文件范围 | files/include/exclude |
| 目录布局 | rootDir/outDir |
| 路径别名 | baseUrl/paths |
| 模块查找 | moduleResolution |
| JS 语法输出 | target |
| 模块产物 | module |
| 类型包发布 | declaration/declarationMap |
| 调试映射 | sourceMap |

## Worked Example
发布一个 Node ESM 库时，先确定 package.json 的模块约定，再让 module 与 moduleResolution 使用 NodeNext；源码放 src、产物放 dist；开启 declaration 和 declarationMap；最后确保 package exports 与真实产物一致。

## Key Takeaways
1. TSConfig 构建项必须由目标运行时反推。
2. target、lib、module、moduleResolution 各自解决不同问题。
3. 路径别名需要运行时工具链同步。
4. 发布库时声明产物与导出边界同等重要。

## Connects To
- **Ch 24**：ECMAScript 语法与运行时能力。
- **Ch 28**：检查、工程与项目引用配置。

