# Monorepo 构建管理

<cite>
**本文档引用的文件**
- [package.json](file://package.json)
- [pnpm-workspace.yaml](file://pnpm-workspace.yaml)
- [pnpm-lock.yaml](file://pnpm-lock.yaml)
- [.npmrc](file://.npmrc)
- [eslint.config.js](file://eslint.config.js)
- [packages/styles/package.json](file://packages/styles/package.json)
- [packages/styles/vite.config.ts](file://packages/styles/vite.config.ts)
- [packages/vue/package.json](file://packages/vue/package.json)
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts)
- [docs/package.json](file://docs/package.json)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与缓存优化](#性能与缓存优化)
8. [版本管理与发布流程](#版本管理与发布流程)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 简介
本文件面向 Nova UI 项目的 Monorepo 构建管理，系统性阐述 pnpm workspace 的配置与包管理策略、包间依赖关系与构建顺序、统一的构建脚本与任务管理、版本管理与发布流程，以及构建优化与缓存策略，并提供常见问题排查与解决方案。目标是帮助开发者在保持一致性的同时，高效地完成本地开发、构建与发布。

## 项目结构
仓库采用 pnpm workspace 的 Monorepo 结构，根目录通过工作区配置声明子包范围，使用统一的脚本与工具链，实现跨包的一致性与可维护性。

```mermaid
graph TB
Root["根工作区<br/>package.json / pnpm-workspace.yaml"] --> Docs["文档站点<br/>docs/package.json"]
Root --> Styles["@novavue/styles<br/>packages/styles/package.json"]
Root --> VuePkg["@novavue/vue<br/>packages/vue/package.json"]
Docs --> Styles
```

图示来源
- [pnpm-workspace.yaml](file://pnpm-workspace.yaml#L1-L5)
- [docs/package.json](file://docs/package.json#L17-L20)
- [packages/styles/package.json](file://packages/styles/package.json#L1-L33)
- [packages/vue/package.json](file://packages/vue/package.json#L1-L42)

章节来源
- [pnpm-workspace.yaml](file://pnpm-workspace.yaml#L1-L5)
- [package.json](file://package.json#L21-L23)
- [docs/package.json](file://docs/package.json#L17-L20)
- [packages/styles/package.json](file://packages/styles/package.json#L1-L33)
- [packages/vue/package.json](file://packages/vue/package.json#L1-L42)

## 核心组件
- 工作区与包管理
  - 工作区范围：根工作区通过工作区配置声明扫描范围，确保 pnpm 能正确解析与链接包。
  - 包链接策略：启用 workspace 包链接，使包内依赖能解析到本地源码或已安装的 workspace 包。
- 构建工具链
  - Vite：用于样式包与 Vue 组件库的构建与开发服务器。
  - VitePress：用于文档站点的开发与构建。
  - TailwindCSS：通过官方 Vite 插件集成，支持原子化样式与主题化。
- 质量与规范
  - ESLint：集中配置规则，覆盖多环境与多包场景。
  - Prettier：统一代码风格（由根级配置文件控制）。
  - Lint-staged：在提交前执行静态检查，降低 CI 压力。

章节来源
- [pnpm-workspace.yaml](file://pnpm-workspace.yaml#L1-L5)
- [.npmrc](file://.npmrc#L1-L1)
- [package.json](file://package.json#L5-L17)
- [eslint.config.js](file://eslint.config.js#L1-L139)

## 架构总览
下图展示了 Monorepo 的整体构建与运行时交互：根工作区脚本驱动各包任务；样式包负责主题与基础样式；Vue 包负责组件库构建；文档站点依赖样式包并使用 VitePress 进行构建。

```mermaid
graph TB
subgraph "根工作区"
RScripts["统一脚本<br/>package.json scripts"]
Lock["锁定文件<br/>pnpm-lock.yaml"]
end
subgraph "样式层"
StylesPkg["@novavue/styles<br/>构建入口: src/index.css"]
StylesVite["Vite 配置<br/>vite.config.ts"]
end
subgraph "组件层"
VuePkg["@novavue/vue<br/>组件库构建"]
VueVite["Vite 配置<br/>vite.config.ts"]
end
subgraph "文档层"
DocsPkg["docs<br/>依赖 @novavue/styles"]
DocsVitePress["VitePress 开发/构建"]
end
RScripts --> StylesPkg
RScripts --> VuePkg
RScripts --> DocsPkg
StylesPkg --> StylesVite
VuePkg --> VueVite
DocsPkg --> StylesPkg
DocsPkg --> DocsVitePress
```

图示来源
- [package.json](file://package.json#L5-L17)
- [packages/styles/package.json](file://packages/styles/package.json#L16-L20)
- [packages/styles/vite.config.ts](file://packages/styles/vite.config.ts#L7-L30)
- [packages/vue/package.json](file://packages/vue/package.json#L7-L13)
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L116-L191)
- [docs/package.json](file://docs/package.json#L7-L12)

## 详细组件分析

### 样式包（@novavue/styles）
- 构建目标
  - 以库模式构建单入口 CSS，产物导出为 ES 模块形式，便于按需引入与主题切换。
- 关键特性
  - 使用 TailwindCSS Vite 插件，结合 PostCSS 生态（如 autoprefixer、cssnano）进行后处理。
  - 构建开启 CSS 分割与最小化，保证产物体积与加载性能。
- 导出与主题
  - 通过 exports 映射暴露默认主题入口，支持主题目录直连访问。
- 依赖关系
  - 依赖 Vue 包中的 Tailwind 集成插件与 TailwindCSS 核心库。

```mermaid
flowchart TD
Start(["开始: 执行构建"]) --> ResolveEntry["解析入口: src/index.css"]
ResolveEntry --> UseTailwind["应用 Tailwind 插件"]
UseTailwind --> BuildLib["库模式构建<br/>lib.entry=入口文件"]
BuildLib --> Minify["CSS 最小化"]
Minify --> Output["输出: dist/main.css"]
Output --> End(["结束"])
```

图示来源
- [packages/styles/vite.config.ts](file://packages/styles/vite.config.ts#L7-L30)
- [packages/styles/package.json](file://packages/styles/package.json#L16-L20)

章节来源
- [packages/styles/package.json](file://packages/styles/package.json#L1-L33)
- [packages/styles/vite.config.ts](file://packages/styles/vite.config.ts#L1-L31)

### Vue 组件库（@novavue/vue）
- 构建目标
  - 动态扫描 src 下的组件目录，为每个组件生成独立入口与产物，同时复制组件的源文件与类型定义至 dist 对应目录。
- 关键特性
  - 使用 Vue 与 JSX 插件，支持 .vue 与 JSX 开发体验。
  - Rollup 输出策略：保留模块化结构，生成 sourcemap，禁用压缩以便调试与审计。
  - 外部化依赖：将 vue、axios 与同名 @novavue 前缀包标记为外部，避免重复打包。
- 导出与类型
  - 通过 exports 映射导出每个组件的类型与导入路径，配合 package.json 的 types/main/module 字段。
- 依赖关系
  - 依赖 Vue 运行时与 Tailwind 集成插件，构建阶段依赖 vue-tsc 与 Vite。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant ViteCfg as "Vite 配置"
participant Scanner as "组件扫描器"
participant Builder as "Rollup 构建器"
participant Copy as "文件复制插件"
Dev->>ViteCfg : 触发构建
ViteCfg->>Scanner : 扫描 src/components
Scanner-->>ViteCfg : 返回组件入口映射
ViteCfg->>Builder : 传入 lib.entry 与 rollupOptions
Builder-->>Copy : 构建完成后触发复制
Copy-->>Dev : 产出 dist 与组件源文件副本
```

图示来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L16-L39)
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L116-L191)

章节来源
- [packages/vue/package.json](file://packages/vue/package.json#L1-L42)
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L1-L191)

### 文档站点（docs）
- 构建目标
  - 使用 VitePress 提供文档开发与静态构建能力。
- 依赖关系
  - 依赖 @novavue/styles 以复用主题与样式，确保文档与组件库视觉一致。
- 任务管理
  - 提供 dev/build/preview 三类脚本，便于本地预览与生产构建。

```mermaid
flowchart TD
DStart(["开始: 执行 docs 构建"]) --> VPDev["VitePress 开发服务"]
DStart --> VPBuild["VitePress 静态构建"]
VPBuild --> OutputDocs["输出静态页面"]
VPDev --> Preview["本地预览"]
```

图示来源
- [docs/package.json](file://docs/package.json#L7-L12)
- [docs/package.json](file://docs/package.json#L17-L20)

章节来源
- [docs/package.json](file://docs/package.json#L1-L26)

## 依赖关系分析
- 工作区范围
  - 工作区通过 pnpm-workspace.yaml 声明扫描 docs、apps/**、packages/**，确保 pnpm 正确识别与安装各包。
- 包链接策略
  - 启用 link-workspace-packages=true，使 workspace:* 与本地包能够被正确解析与链接，减少重复安装与版本漂移。
- 锁定文件
  - pnpm-lock.yaml 记录了根工作区与各包的依赖树，包括样式包、Vue 包与文档包的依赖版本，保障构建一致性。
- 包间依赖
  - 文档站点依赖 @novavue/styles；Vue 包依赖 Vue 运行时与 Tailwind 集成插件；样式包依赖 TailwindCSS 与 Vite 插件。

```mermaid
graph LR
Root["根工作区"] --> Docs["docs"]
Root --> Styles["@novavue/styles"]
Root --> Vue["@novavue/vue"]
Docs --> Styles
Vue --> VueRuntime["vue"]
Vue --> TailwindPlugin["@tailwindcss/vite"]
Styles --> TailwindCore["tailwindcss"]
```

图示来源
- [pnpm-workspace.yaml](file://pnpm-workspace.yaml#L1-L5)
- [.npmrc](file://.npmrc#L1-L1)
- [pnpm-lock.yaml](file://pnpm-lock.yaml#L76-L91)
- [pnpm-lock.yaml](file://pnpm-lock.yaml#L92-L116)
- [pnpm-lock.yaml](file://pnpm-lock.yaml#L117-L150)
- [docs/package.json](file://docs/package.json#L17-L20)
- [packages/vue/package.json](file://packages/vue/package.json#L27-L31)
- [packages/styles/package.json](file://packages/styles/package.json#L28-L31)

章节来源
- [pnpm-workspace.yaml](file://pnpm-workspace.yaml#L1-L5)
- [.npmrc](file://.npmrc#L1-L1)
- [pnpm-lock.yaml](file://pnpm-lock.yaml#L76-L150)
- [docs/package.json](file://docs/package.json#L17-L20)
- [packages/vue/package.json](file://packages/vue/package.json#L27-L31)
- [packages/styles/package.json](file://packages/styles/package.json#L28-L31)

## 性能与缓存优化
- 构建性能
  - Vue 包构建时禁用代码压缩与最小化，保留完整 sourcemap 与变量名，便于调试但会增加产物体积；建议在生产构建中评估是否启用压缩以平衡体积与调试成本。
  - 样式包开启 CSS 最小化与分割，有助于提升页面加载性能。
- 缓存策略
  - pnpm 使用内容寻址存储与硬链接，结合 workspace:* 与 link-workspace-packages=true，可显著减少磁盘占用与安装时间。
  - Vite 的开发服务器具备快速冷启动与按需编译能力，适合组件库与文档的迭代开发。
- 依赖管理
  - 通过 pnpm-lock.yaml 固化依赖版本，避免因依赖升级导致的构建差异。
  - 在根 package.json 中配置 peerDependencyRules，确保 TypeScript 生态工具链版本兼容。

章节来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L142-L171)
- [packages/styles/vite.config.ts](file://packages/styles/vite.config.ts#L27-L28)
- [.npmrc](file://.npmrc#L1-L1)
- [pnpm-lock.yaml](file://pnpm-lock.yaml#L1-L800)
- [package.json](file://package.json#L56-L66)

## 版本管理与发布流程
- 版本管理工具
  - 使用 Changesets 管理版本与变更日志，支持批量版本号计算与 GitHub/Git 变更日志生成。
- 发布脚本
  - 根工作区提供统一的版本化与发布脚本，通过过滤器分别对各包执行版本更新与发布。
- 流程建议
  - 在合并变更前，先运行版本化脚本生成变更集，随后执行发布脚本完成版本号更新与包发布。
  - 发布前建议先执行构建与测试，确保产物质量。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant CS as "Changesets CLI"
participant Version as "版本化脚本"
participant Publish as "发布脚本"
Dev->>CS : 添加/编辑变更集
Dev->>Version : 执行版本化
Version-->>Dev : 更新版本与变更日志
Dev->>Publish : 执行发布
Publish-->>Dev : 完成各包发布
```

图示来源
- [package.json](file://package.json#L11-L13)

章节来源
- [package.json](file://package.json#L11-L13)

## 故障排查指南
- 依赖解析失败
  - 症状：无法解析 workspace:* 或本地包。
  - 排查：确认 .npmrc 中启用了 link-workspace-packages=true；检查 pnpm-workspace.yaml 是否包含对应包路径。
- 构建产物异常
  - 症状：Vue 包产物过大或 sourcemap 不可用。
  - 排查：检查 vite.config.ts 的 rollupOptions 与构建模式；在生产构建中考虑启用压缩与作用域提升。
- 文档样式缺失
  - 症状：文档站点缺少样式或主题不一致。
  - 排查：确认 docs 依赖 @novavue/styles；检查样式包构建是否成功；验证 VitePress 与 Tailwind 插件配置。
- ESLint 规则冲突
  - 症状：不同包的 ESLint 规则不一致或报错。
  - 排查：核对根级 eslint.config.js 的规则分组与文件匹配；确保包内无覆盖冲突。

章节来源
- [.npmrc](file://.npmrc#L1-L1)
- [pnpm-workspace.yaml](file://pnpm-workspace.yaml#L1-L5)
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L142-L171)
- [packages/styles/vite.config.ts](file://packages/styles/vite.config.ts#L27-L28)
- [docs/package.json](file://docs/package.json#L17-L20)
- [eslint.config.js](file://eslint.config.js#L1-L139)

## 结论
Nova UI 的 Monorepo 构建体系以 pnpm workspace 为核心，结合 Vite/VitePress 与 TailwindCSS，实现了样式、组件库与文档的统一管理与高效构建。通过 Changesets 的版本管理与根级脚本的任务编排，项目在可维护性与协作效率上取得良好平衡。建议在生产构建中根据实际需求调整压缩与 sourcemap 策略，并持续完善 ESLint 规则与提交前检查，以保障长期演进的质量与稳定性。