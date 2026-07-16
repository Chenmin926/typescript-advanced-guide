# Chapter 31: TypeScript AST、AST Checker 与 CodeMod

## Core Idea
AST 把源码转成可查询、可修改的结构化树。TypeScript Compiler API 与 ts-morph 可用于静态检查、批量迁移、代码生成和自动化重构，比字符串替换更理解语法边界。

## Frameworks Introduced
- **解析—遍历—匹配—变换—打印**：所有 AST 工具的通用流水线。
- **Checker 与 CodeMod 分工**：
  - Checker 只发现和报告模式。
  - CodeMod 修改树并输出新代码。
- **先检查后修改**：大规模迁移先统计命中与误报，再启用自动写入。

## Key Concepts
- **AST Node**：源码语法结构的节点表示。
- **SyntaxKind**：TypeScript 节点种类枚举。
- **Compiler API**：解析、创建、变换、类型检查和打印 API。
- **ts-morph**：对 Compiler API 的面向对象封装。
- **Transformer**：遍历并替换节点的转换机制。
- **Printer**：把 AST 输出为源码。
- **AST Checker**：基于语法/类型信息执行项目规则。
- **CodeMod**：批量迁移源码结构。

## Mental Models
- AST 工具处理“代码的结构与语义位置”，正则主要处理“文本形状”。
- 自动修改必须保持幂等：运行第二次不应继续产生变化。

## Anti-patterns
- **用正则改复杂 TypeScript**：会误伤注释、字符串和不同语法形态。
- **不保留格式与注释**：迁移产生巨大无意义 diff。
- **一次性修改后不做类型检查**：AST 合法不代表语义正确。
- **匹配条件过宽**：批量错误的修复成本很高。

## Code Examples
~~~typescript
import { Project, SyntaxKind } from "ts-morph";

const project = new Project({ tsConfigFilePath: "tsconfig.json" });
for (const file of project.getSourceFiles()) {
  const imports = file.getDescendantsOfKind(
    SyntaxKind.ImportDeclaration
  );
  console.log(file.getFilePath(), imports.length);
}
~~~
- **What it demonstrates**: 加载项目、遍历源文件并按节点种类查询导入声明。

## Reference Tables
| 任务 | 推荐方式 |
|---|---|
| 只做语法统计 | AST 遍历 |
| 需要类型信息 | TypeChecker |
| 快速开发脚本 | ts-morph |
| 精细底层控制 | Compiler API |
| 批量 API 迁移 | CodeMod |
| 持续规则检查 | ESLint/AST Checker |

## Worked Example
为所有指定 React 组件添加 memo：先查找默认导出和组件声明，排除已包装节点；生成 memo 调用并替换导出；保存前打印 diff；最后运行格式化、tsc 与测试。重复执行时因“已包装”判断而不再修改。

## Key Takeaways
1. AST 自动化遵循解析、匹配、变换和打印流程。
2. 批量修改前先统计和审查命中。
3. CodeMod 必须幂等并配合类型检查。
4. ts-morph 易用，Compiler API 控制力更强。

## Connects To
- **Ch 22**：AST Checker 与 ESLint 的边界。
- **Ch 23**：代码生成和工具链自动化。

