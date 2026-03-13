# Vite 构建配置

<cite>
**本文档引用的文件**
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts)
- [packages/styles/vite.config.ts](file://packages/styles/vite.config.ts)
- [packages/vue/package.json](file://packages/vue/package.json)
- [packages/styles/package.json](file://packages/styles/package.json)
- [packages/vue/src/card/index.ts](file://packages/vue/src/card/index.ts)
- [packages/vue/src/table/index.ts](file://packages/vue/src/table/index.ts)
- [packages/vue/src/card/Card.vue](file://packages/vue/src/card/Card.vue)
- [packages/vue/src/table/Table.vue](file://packages/vue/src/table/Table.vue)
- [packages/vue/vitepress.config.ts](file://packages/vue/vitepress.config.ts)
- [packages/styles/vitepress.config.ts](file://packages/styles/vitepress.config.ts)
- [package.json](file://package.json)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向 Nova UI 项目的 Vite 构建配置，系统性阐述 Vue 组件库的 Vite 配置与 Rollup 打包策略，重点覆盖以下方面：
- 组件自动发现机制与动态入口生成
- 文件复制插件与产物整理流程
- Rollup 打包配置：外部依赖处理、模块格式、文件命名规则
- TailwindCSS 集成与 Vue/JSX 插件设置
- 构建优化策略与性能调优建议
- 配置参数详解与实际使用示例

## 项目结构
Nova UI 采用多包工作区结构，核心与样式分别由独立的 Vite 配置管理：
- packages/vue：组件库构建配置与自动发现机制
- packages/styles：样式库构建配置与 Tailwind 集成
- docs：基于 VitePress 的文档站点（非本文重点）
- 根 package.json：统一脚本与依赖管理

```mermaid
graph TB
A["根目录<br/>package.json"] --> B["packages/vue<br/>组件库"]
A --> C["packages/styles<br/>样式库"]
A --> D["docs<br/>文档站点"]
B --> E["vite.config.ts<br/>组件库构建配置"]
C --> F["vite.config.ts<br/>样式库构建配置"]
B --> G["src/* 组件目录<br/>自动发现与打包"]
C --> H["src/index.css<br/>样式入口"]
```

图表来源
- [package.json](file://package.json#L1-L68)
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L1-L191)
- [packages/styles/vite.config.ts](file://packages/styles/vite.config.ts#L1-L31)

章节来源
- [package.json](file://package.json#L1-L68)

## 核心组件
本节聚焦于组件库 Vite 配置的核心能力与实现要点。

- 组件自动发现与动态入口生成
  - 通过扫描 src 目录下的子目录，识别具备 index.ts 入口的组件，并将其加入构建入口表
  - 自动发现逻辑确保新增组件无需手动维护入口清单，提升可维护性

- 文件复制插件
  - 在构建完成后，将每个组件的 .vue、样式与类型声明等文件复制到 dist 对应目录
  - 同时重写各组件 package.json 的入口字段，使其指向 index.mjs，保证消费端正确解析

- Rollup 打包配置
  - lib 模式：按组件拆分产物，文件名为组件名/index.mjs
  - 外部依赖：将 vue、axios 以及 @novavue 前缀的包标记为外部，避免被打包进产物
  - 输出策略：保留命名导出与入口签名，便于 Tree-shaking 与按需加载

- 插件链
  - Tailwindcss：内置插件，自动处理样式与原子类
  - Vue：支持 SFC 编译
  - VueJsx：支持 JSX/TSX
  - 自定义 copy-files 插件：在 bundle 结束后执行复制任务

章节来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L1-L191)

## 架构总览
下图展示了组件库从源码到产物的整体构建流程，包括自动发现、打包与文件复制阶段。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant Vite as "Vite 构建器"
participant Auto as "自动发现模块"
participant Rollup as "Rollup 打包器"
participant Copy as "复制插件"
participant Dist as "dist 输出"
Dev->>Vite : 触发构建
Vite->>Auto : 扫描 src 目录获取组件入口
Auto-->>Vite : 返回组件入口映射
Vite->>Rollup : 传入 lib 配置与入口
Rollup-->>Dist : 生成组件产物index.mjs
Vite->>Copy : 调用 closeBundle 钩子
Copy->>Dist : 复制 .vue、样式、类型声明
Copy->>Dist : 重写各组件 package.json 入口
Dist-->>Dev : 产出可发布的组件库
```

图表来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L16-L39)
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L42-L113)
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L144-L171)

## 详细组件分析

### 组件自动发现机制
- 目录扫描策略
  - 读取 src 根目录，过滤掉隐藏目录与非目录项
  - 仅保留顶层子目录作为候选组件目录
- 入口判定
  - 若目录存在 index.ts，则视为有效组件入口
  - 将组件名映射为入口路径，用于 Rollup lib 构建
- 动态入口生成
  - 构建时根据目录结构动态生成 entries，无需手工维护

```mermaid
flowchart TD
Start(["开始"]) --> Scan["扫描 src 目录"]
Scan --> Filter["过滤出非隐藏目录"]
Filter --> CheckIndex{"是否存在 index.ts？"}
CheckIndex --> |是| AddEntry["加入组件入口映射"]
CheckIndex --> |否| Skip["跳过该目录"]
AddEntry --> Next["继续下一个目录"]
Skip --> Next
Next --> Done(["结束"])
```

图表来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L16-L39)

章节来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L16-L39)

### 动态入口生成与产物组织
- 入口表构建
  - 基于组件目录名与 index.ts 路径生成 entries
  - 作为 Rollup lib.entry 使用
- 产物命名规则
  - 组件级：组件名/index.mjs
  - 分块：chunks/[name].mjs
- 导出策略
  - 保留命名导出与入口签名，利于按需加载与 Tree-shaking

```mermaid
flowchart TD
A["entries 映射"] --> B["Rollup lib.entry"]
B --> C["按组件拆分产物"]
C --> D["组件名/index.mjs"]
C --> E["chunks/*.mjs"]
D --> F["dist 输出"]
E --> F
```

图表来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L124-L171)

章节来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L124-L171)

### 文件复制插件与产物整理
- 复制范围
  - package.json：重写 main/module/types 指向 index.mjs/index.d.ts
  - .vue 单文件组件：直接复制到对应目录
  - 样式文件：复制 css/scss/less
  - 类型声明：特殊处理 [Component].d.ts 重命名为 index.d.ts
- 执行时机
  - 在 closeBundle 生命周期钩子中执行，确保 Rollup 产物已生成

```mermaid
flowchart TD
Start(["closeBundle 钩子触发"]) --> List["遍历组件目录"]
List --> CopyPkg["复制并重写 package.json"]
List --> CopyVue[".vue 文件复制"]
List --> CopyCss["样式文件复制"]
List --> CopyDts["类型声明复制与重命名"]
CopyPkg --> End(["完成"])
CopyVue --> End
CopyCss --> End
CopyDts --> End
```

图表来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L42-L113)

章节来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L42-L113)

### Rollup 打包配置详解
- 外部依赖处理
  - 将 vue、axios 与 @novavue 前缀包标记为 external，避免内联
- 模块格式与导出
  - lib.formats: es
  - 导出策略：named，保留入口签名
- 文件命名规则
  - 入口文件：组件名/index.mjs
  - 分块文件：chunks/[name].mjs
- 代码质量与调试
  - 关闭压缩与保留变量名，启用 sourcemap
  - 生成完整可读的产物，便于调试与审计

章节来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L133-L171)

### TailwindCSS 集成与 Vue/JSX 插件设置
- TailwindCSS 集成
  - 通过 @tailwindcss/vite 插件在构建期处理原子类与样式
- Vue/JSX 插件
  - Vue 插件支持 SFC 编译
  - VueJsx 插件支持 TSX/JSX 开发体验
- 插件顺序
  - Tailwindcss → Vue → VueJsx → 自定义复制插件

章节来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L173-L183)

### 样式库构建配置
- 入口与模式
  - lib.entry 指向 src/index.css
  - cssCodeSplit: true，启用 CSS 分割
- 外部依赖
  - 当前未配置 external，默认将依赖内联
- 最小化与输出
  - cssMinify: true，生产环境压缩 CSS
  - 产物为 ES 模块格式

章节来源
- [packages/styles/vite.config.ts](file://packages/styles/vite.config.ts#L7-L30)

### 文档站点配置（VitePress）
- Vue 包文档配置
  - 通过 VitePressConfig 类动态收集 Markdown 文档路径
  - 支持按组件分类与重写链接规则
- 样式包文档配置
  - 提供导航与侧边栏配置函数，简化主题文档结构

章节来源
- [packages/vue/vitepress.config.ts](file://packages/vue/vitepress.config.ts#L1-L121)
- [packages/styles/vitepress.config.ts](file://packages/styles/vitepress.config.ts#L1-L40)

## 依赖关系分析
- 组件库对 Vue 的依赖
  - 通过 external 处理，避免将运行时打包进组件库
  - 消费端需自行提供 Vue 运行时
- 组件库对内部包的依赖
  - @novavue 前缀包被标记为 external，确保跨包引用走外部解析
- 样式库依赖
  - TailwindCSS 与 @tailwindcss/vite 作为开发依赖参与构建

```mermaid
graph LR
Vue["@novavue/vue"] --> ExtVue["vue (external)"]
Vue --> ExtAxios["axios (external)"]
Vue --> ExtNovavue["@novavue/* (external)"]
Styles["@novavue/styles"] --> Tailwind["tailwindcss/@tailwindcss/vite"]
```

图表来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L145-L145)
- [packages/styles/vite.config.ts](file://packages/styles/vite.config.ts#L5-L5)

章节来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L145-L145)
- [packages/styles/vite.config.ts](file://packages/styles/vite.config.ts#L5-L5)

## 性能考虑
- 构建性能
  - 关闭压缩与保留变量名，提升可读性但增大体积；适合组件库场景
  - 启用 sourcemap 便于调试，但会增加构建时间与产物体积
- 产物体积控制
  - external 处理减少重复依赖，建议保持
  - CSS 分割与最小化在样式库中启用，有助于减小样式包体积
- 开发体验
  - watch 模式与按需构建脚本可提升迭代效率
  - JSX/TSX 支持提升组件开发灵活性

## 故障排除指南
- 组件未出现在产物中
  - 检查 src 下组件目录是否包含 index.ts
  - 确认目录名不以点开头且为顶层子目录
- 类型声明未正确生成
  - 确保组件目录下存在 .d.ts 文件
  - 特殊命名的 [Component].d.ts 将被重命名为 index.d.ts
- 样式未生效
  - 确认组件内 style 引用路径正确
  - 检查 Tailwind 集成插件是否启用
- 外部依赖报错
  - 确保消费端安装了 vue、axios 以及 @novavue 相关包
  - 如需内联特定依赖，可在 external 中移除对应条目

章节来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L16-L39)
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L42-L113)
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L145-L145)

## 结论
Nova UI 的 Vite 构建配置围绕“自动发现 + 动态入口 + 文件复制”的策略，实现了组件库的高可维护性与可扩展性。配合 Rollup 的 external 与命名导出策略，组件库产物具备良好的 Tree-shaking 友好性与按需加载能力。TailwindCSS 与 Vue/JSX 插件进一步提升了样式与开发体验。建议在生产发布时结合压缩与最小化策略，在开发阶段保持可读性与调试便利性。

## 附录

### 配置参数详解与实际使用示例
- 组件库（packages/vue）
  - 自动发现：扫描 src 子目录并识别 index.ts
  - 动态入口：entries 映射组件名到 index.ts
  - 产物命名：组件名/index.mjs；分块 chunks/[name].mjs
  - 外部依赖：vue、axios、@novavue/*
  - 示例脚本：dev/build/preview
- 样式库（packages/styles）
  - 入口：src/index.css
  - CSS 分割：cssCodeSplit: true
  - 最小化：cssMinify: true
  - 示例脚本：dev/build/preview

章节来源
- [packages/vue/vite.config.ts](file://packages/vue/vite.config.ts#L124-L171)
- [packages/vue/package.json](file://packages/vue/package.json#L7-L12)
- [packages/styles/vite.config.ts](file://packages/styles/vite.config.ts#L7-L30)
- [packages/styles/package.json](file://packages/styles/package.json#L16-L19)