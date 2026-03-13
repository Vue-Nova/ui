# Table 组件 API

<cite>
**本文引用的文件**
- [Table.vue](file://packages/vue/src/table/Table.vue)
- [Table.d.ts](file://packages/vue/src/table/Table.d.ts)
- [index.ts](file://packages/vue/src/table/index.ts)
- [package.json](file://packages/vue/src/table/package.json)
- [style.css](file://packages/vue/src/table/style.css)
- [vite.config.ts](file://packages/vue/vite.config.ts)
- [pnpm-lock.yaml](file://pnpm-lock.yaml)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为 NovaVue 组件库中的 Table 组件提供完整的 API 参考与使用说明。当前仓库中的 Table 组件仍处于基础骨架阶段：模板仅包含一个容器元素与基础样式，类型定义中声明了极简的属性接口。因此，本文将基于现有文件进行严谨的现状说明，并给出面向未来扩展的建议与最佳实践，帮助你在实际项目中正确规划与使用 Table 组件。

## 项目结构
Table 组件位于 packages/vue/src/table 目录下，采用标准的单文件组件组织方式：
- Table.vue：组件模板与脚本占位
- Table.d.ts：组件类型定义（当前仅包含一个字符串属性）
- index.ts：组件导出入口
- package.json：组件打包与导出配置
- style.css：组件基础样式

```mermaid
graph TB
subgraph "packages/vue/src/table"
A["Table.vue"]
B["Table.d.ts"]
C["index.ts"]
D["package.json"]
E["style.css"]
end
subgraph "构建配置"
F["vite.config.ts"]
end
A --> |"模板/脚本"| A
B --> |"类型定义"| A
C --> |"导出组件"| A
D --> |"打包/导出"| A
E --> |"样式"| A
F --> |"自动发现组件入口"| C
```

**图表来源**
- [Table.vue](file://packages/vue/src/table/Table.vue#L1-L8)
- [Table.d.ts](file://packages/vue/src/table/Table.d.ts#L1-L4)
- [index.ts](file://packages/vue/src/table/index.ts#L1-L4)
- [package.json](file://packages/vue/src/table/package.json#L1-L12)
- [style.css](file://packages/vue/src/table/style.css#L1-L4)
- [vite.config.ts](file://packages/vue/vite.config.ts#L16-L39)

**章节来源**
- [Table.vue](file://packages/vue/src/table/Table.vue#L1-L8)
- [Table.d.ts](file://packages/vue/src/table/Table.d.ts#L1-L4)
- [index.ts](file://packages/vue/src/table/index.ts#L1-L4)
- [package.json](file://packages/vue/src/table/package.json#L1-L12)
- [style.css](file://packages/vue/src/table/style.css#L1-L4)
- [vite.config.ts](file://packages/vue/vite.config.ts#L16-L39)

## 核心组件
- 组件名称：Table
- 当前实现状态：基础骨架（模板占位、样式占位、类型占位）
- 导出形式：通过 index.ts 默认导出
- 类型定义：位于 Table.d.ts 的 TableProps 接口

注意：当前 Table 组件未实现任何数据绑定、列定义、排序、筛选、事件或插槽功能。以下内容为基于现有文件的现状说明与未来扩展建议。

**章节来源**
- [Table.vue](file://packages/vue/src/table/Table.vue#L1-L8)
- [Table.d.ts](file://packages/vue/src/table/Table.d.ts#L1-L4)
- [index.ts](file://packages/vue/src/table/index.ts#L1-L4)

## 架构总览
Table 组件当前的运行时结构非常简洁，主要由模板容器与样式类组成。构建系统通过 vite.config.ts 自动扫描 src 目录下的组件目录，并将每个组件的 index.ts 作为入口进行打包与导出。

```mermaid
graph TB
Root["项目根目录"] --> Pkg["packages/vue"]
Pkg --> Src["src/"]
Src --> Comp["table/"]
Comp --> Vue["Table.vue"]
Comp --> Types["Table.d.ts"]
Comp --> Export["index.ts"]
Comp --> PkgJson["package.json"]
Comp --> Css["style.css"]
Pkg --> Vite["vite.config.ts"]
Vite --> Scan["扫描组件目录<br/>生成入口映射"]
Export --> Dist["构建产物导出"]
```

**图表来源**
- [vite.config.ts](file://packages/vue/vite.config.ts#L16-L39)
- [index.ts](file://packages/vue/src/table/index.ts#L1-L4)
- [package.json](file://packages/vue/src/table/package.json#L1-L12)

**章节来源**
- [vite.config.ts](file://packages/vue/vite.config.ts#L16-L39)
- [index.ts](file://packages/vue/src/table/index.ts#L1-L4)

## 详细组件分析

### 类型定义与接口
- 当前接口：TableProps
  - 字段：name: string
- 建议扩展方向（按功能维度）：
  - 数据源：data: any[]
  - 列定义：columns: ColumnDef[]
  - 分页：pagination?: PaginationState
  - 排序：sorting?: SortingState
  - 筛选：columnFilters?: ColumnFiltersState
  - 选择：enableRowSelection?: boolean | ((row) => boolean)
  - 事件回调：onRowClick?: (row) => void
  - 插槽：renderCell?: (info) => VNode
  - 方法：refresh(), sort(), filter()

提示：以上为面向未来的扩展建议，当前仓库中尚未实现这些能力。

**章节来源**
- [Table.d.ts](file://packages/vue/src/table/Table.d.ts#L1-L4)

### 模板与样式
- 模板：包含一个带 class="table" 的容器元素
- 样式：定义了 .table 的高度为 100px
- 当前无交互逻辑与数据绑定

**章节来源**
- [Table.vue](file://packages/vue/src/table/Table.vue#L3-L5)
- [style.css](file://packages/vue/src/table/style.css#L1-L4)

### 导出与打包
- 默认导出：通过 index.ts 将 Table.vue 作为默认导出
- 打包配置：package.json 中 main/module/types 指向对应文件
- 构建系统：vite.config.ts 自动扫描组件目录并生成入口映射

**章节来源**
- [index.ts](file://packages/vue/src/table/index.ts#L1-L4)
- [package.json](file://packages/vue/src/table/package.json#L1-L12)
- [vite.config.ts](file://packages/vue/vite.config.ts#L16-L39)

### 事件系统（现状与建议）
- 现状：未实现任何事件
- 建议事件（按交互类型）：
  - 行级事件：rowClick, rowDoubleClick, rightClick
  - 列级事件：columnResize, columnSort, columnFilter
  - 数据变更：dataChange, selectionChange
  - 分页事件：pageChange, pageSizeChange

**章节来源**
- [Table.vue](file://packages/vue/src/table/Table.vue#L3-L5)

### 插槽（Slots）（现状与建议）
- 现状：未实现插槽
- 建议插槽：
  - cell: 自定义单元格渲染
  - header: 自定义表头
  - expand: 展开行内容
  - pagination: 自定义分页控件
  - empty: 空数据占位

**章节来源**
- [Table.vue](file://packages/vue/src/table/Table.vue#L3-L5)

### 方法（Methods）（现状与建议）
- 现状：未实现任何公开方法
- 建议方法：
  - refresh(): 刷新数据
  - sort(columnKey, direction): 设置排序
  - filter(filters): 应用筛选
  - selectRow(rowId, selected): 选择/取消选择行
  - clearSelection(): 清空选择
  - scrollTo(rowId): 滚动到指定行

**章节来源**
- [Table.vue](file://packages/vue/src/table/Table.vue#L1-L8)

### 使用示例（概念性说明）
由于当前组件未实现具体功能，以下示例为“未来可用”的概念性描述，便于你提前规划：
- 基础表格：传入 data 与 columns 即可渲染
- 分页表格：传入 pagination 并监听 pageChange
- 多选表格：开启 enableRowSelection 并监听 selectionChange
- 动态列：根据权限动态调整 columns
- 自定义渲染：使用 cell 插槽覆盖默认单元格

[本节为概念性说明，不直接分析具体文件，故无“章节来源”]

## 依赖分析
- 运行时依赖：Vue 3（通过 package.json 依赖声明）
- 构建工具链：Vite、Vue 插件、TailwindCSS、TypeScript
- 组件发现机制：vite.config.ts 通过扫描 src 目录自动识别组件入口

```mermaid
graph TB
VuePkg["Vue 3"] --> Build["Vite 构建"]
TS["TypeScript"] --> Build
Tailwind["TailwindCSS"] --> Build
Build --> Dist["组件库产物"]
Dist --> Apps["业务应用"]
```

**图表来源**
- [pnpm-lock.yaml](file://pnpm-lock.yaml#L117-L155)
- [vite.config.ts](file://packages/vue/vite.config.ts#L1-L47)

**章节来源**
- [pnpm-lock.yaml](file://pnpm-lock.yaml#L117-L155)
- [vite.config.ts](file://packages/vue/vite.config.ts#L1-L47)

## 性能考虑
- 当前组件未实现虚拟滚动、懒加载等优化手段
- 面向大数据量的建议（概念性）：
  - 虚拟滚动：仅渲染可视区域内的行
  - 分页加载：后端分页或前端分块加载
  - 列宽优化：固定首尾列，中间列按需渲染
  - 选择优化：批量选择时避免全量重渲染
  - 计算缓存：对筛选/排序结果进行缓存

[本节提供通用指导，不直接分析具体文件，故无“章节来源”]

## 故障排查指南
- 组件未显示：检查是否正确导入并注册组件
- 样式不生效：确认样式文件已正确引入且作用域正确
- 类型错误：确保 TableProps 的字段与实际传入一致
- 构建失败：检查 vite.config.ts 是否正确扫描到组件入口

**章节来源**
- [Table.vue](file://packages/vue/src/table/Table.vue#L3-L5)
- [style.css](file://packages/vue/src/table/style.css#L1-L4)
- [Table.d.ts](file://packages/vue/src/table/Table.d.ts#L1-L4)
- [vite.config.ts](file://packages/vue/vite.config.ts#L16-L39)

## 结论
当前 Table 组件处于基础骨架阶段，尚未实现数据绑定、列定义、排序筛选、事件与插槽等核心功能。本文基于现有文件进行了现状说明，并提供了面向未来的扩展建议与最佳实践，帮助你在后续迭代中逐步完善组件能力。

## 附录
- 快速对照清单（建议实现项）
  - 数据源：data
  - 列定义：columns
  - 分页：pagination
  - 排序：sorting
  - 筛选：columnFilters
  - 选择：enableRowSelection
  - 事件：rowClick、columnSort、selectionChange 等
  - 插槽：cell、header、expand、pagination、empty
  - 方法：refresh、sort、filter、selectRow、clearSelection、scrollTo

[本节为概念性汇总，不直接分析具体文件，故无“章节来源”]