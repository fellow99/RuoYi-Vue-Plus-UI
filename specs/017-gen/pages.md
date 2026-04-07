# 017-代码生成 - 页面设计

**模块编号：** 017  
**模块名称：** 代码生成  
**版本：** 5.5.3 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、页面概述

代码生成模块包含以下核心页面：

| 页面名称 | 路由路径 | 组件文件 | 说明 |
|---------|---------|---------|------|
| 代码生成列表 | `/tool/gen/index` | `src/views/tool/gen/index.vue` | 主列表页面 |
| 导入表弹窗 | 组件内嵌 | `src/views/tool/gen/importTable.vue` | 导入表结构弹窗 |
| 编辑表配置 | `/tool/gen-edit/index/:tableId` | `src/views/tool/gen/editTable.vue` | 编辑表配置页面 |
| 基础信息表单 | 组件内嵌 | `src/views/tool/gen/basicInfoForm.vue` | 表基本信息表单 |
| 生成信息表单 | 组件内嵌 | `src/views/tool/gen/genInfoForm.vue` | 代码生成配置表单 |

---

## 二、页面详细设计

### 2.1 代码生成列表页 (index.vue)

**路由：** `/tool/gen/index`  
**权限：** `tool:gen:list`

#### 2.1.1 页面结构

```
┌─────────────────────────────────────────────────────┐
│  搜索区域（可折叠）                                   │
│  ┌─────────────────────────────────────────────┐   │
│  │ 数据源▼ | 表名称 [输入] | 表描述 [输入] |    │   │
│  │ 创建时间 [日期范围] | [搜索] [重置]          │   │
│  └─────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────┐
│  工具栏                                              │
│  [生成] [导入] [修改] [删除] | [刷新] [列]          │
└─────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────┐
│  数据表格                                            │
│  ┌───┬────┬────────┬──────────┬────────┬─────────┐ │
│  │□│序号│数据源  │表名称    │表描述  │实体     │ │
│  ├───┼────┼────────┼──────────┼────────┼─────────┤ │
│  │□│ 1  │master  │sys_user  │用户信息│SysUser  │ │
│  └───┴────┴────────┴──────────┴────────┴─────────┘ │
│  ...分页...                                         │
└─────────────────────────────────────────────────────┘
```

#### 2.1.2 搜索条件

| 字段 | 控件类型 | 说明 |
|------|---------|------|
| 数据源 | el-select | 下拉选择，支持输入过滤，可清空 |
| 表名称 | el-input | 模糊匹配，回车搜索 |
| 表描述 | el-input | 模糊匹配，回车搜索 |
| 创建时间 | el-date-picker | 日期范围选择器 |

#### 2.1.3 工具栏按钮

| 按钮 | 图标 | 权限 | 说明 |
|------|------|------|------|
| 生成 | Download | `tool:gen:code` | 批量生成代码 |
| 导入 | Upload | `tool:gen:import` | 导入数据库表 |
| 修改 | Edit | `tool:gen:edit` | 修改选中表配置 |
| 删除 | Delete | `tool:gen:remove` | 删除选中表配置 |

#### 2.1.4 表格列

| 列名 | 字段 | 宽度 | 说明 |
|------|------|------|------|
| 选择框 | - | 55 | 多选框 |
| 序号 | - | 50 | 动态序号 |
| 数据源 | dataName | 自适应 | 数据源名称 |
| 表名称 | tableName | 自适应 | 表名，超出省略 |
| 表描述 | tableComment | 自适应 | 表描述，超出省略 |
| 实体 | className | 自适应 | 实体类名称 |
| 创建时间 | createTime | 160 | 格式化显示 |
| 更新时间 | updateTime | 160 | 格式化显示 |
| 操作 | - | 330 | 操作按钮组 |

#### 2.1.5 操作按钮

| 按钮 | 图标 | 权限 | 说明 |
|------|------|------|------|
| 预览 | View | `tool:gen:preview` | 预览生成代码 |
| 编辑 | Edit | `tool:gen:edit` | 编辑表配置 |
| 删除 | Delete | `tool:gen:remove` | 删除表配置 |
| 同步 | Refresh | `tool:gen:edit` | 同步数据库 |
| 生成代码 | Download | `tool:gen:code` | 下载代码 |

#### 2.1.6 弹窗 - 代码预览

**触发：** 点击预览按钮  
**标题：** 代码预览  
**宽度：** 80%  
**高度：** top 5vh

**内容：**
- el-tabs 多标签页切换
- 每个文件一个标签页
- 显示文件名（去除 .vm 后缀）
- 代码高亮显示（highlightjs）
- 复制按钮（一键复制代码）

#### 2.1.7 弹窗 - 导入表

**组件：** `importTable.vue`  
**触发：** 点击导入按钮  
**宽度：** 60%

**内容：**
- 数据源选择
- 数据库表列表（表格）
- 多选表
- 导入按钮

#### 2.1.8 交互逻辑

**查询列表：**
1. 页面加载时调用 `getList()`
2. 调用 `getDataNameList()` 获取数据源列表
3. 支持分页、排序

**生成代码：**
1. 单选时生成选中表
2. 多选时批量生成
3. 判断 `genType`：
   - `0`：下载 ZIP 文件
   - `1`：生成到自定义路径

**同步数据库：**
1. 确认对话框
2. 调用同步接口
3. 刷新列表

**删除：**
1. 确认对话框
2. 调用删除接口
3. 刷新列表

---

### 2.2 导入表弹窗 (importTable.vue)

**组件路径：** `src/views/tool/gen/importTable.vue`  
**触发方式：** 父组件调用 `show(dataName)` 方法

#### 2.2.1 页面结构

```
┌─────────────────────────────────────────────────────┐
│  导入表结构                              [×]        │
├─────────────────────────────────────────────────────┤
│  数据源：[master ▼]  表名称：[输入]  [搜索]        │
├─────────────────────────────────────────────────────┤
│  ┌───────────────────────────────────────────────┐ │
│  │ □ | 表名称 | 表描述 | 创建时间 | ...          │ │
│  │───┼──────────┼──────────┼──────────┼─────────│ │
│  │ □ | t_order | 订单表   | 2026-...  │         │ │
│  │ ✓ | t_user  | 用户表   | 2026-...  │         │ │
│  └───────────────────────────────────────────────┘ │
│  已选择 1 个表                                      │
├─────────────────────────────────────────────────────┤
│              [取消]          [确定]                 │
└─────────────────────────────────────────────────────┘
```

#### 2.2.2 搜索条件

| 字段 | 控件类型 | 说明 |
|------|---------|------|
| 数据源 | el-select | 下拉选择 |
| 表名称 | el-input | 模糊匹配 |

#### 2.2.3 表格列

| 列名 | 字段 | 说明 |
|------|------|------|
| 选择框 | - | 多选框 |
| 表名称 | tableName | 表名 |
| 表描述 | tableComment | 表描述 |
| 创建时间 | createTime | 表创建时间 |
| 更新时间 | updateTime | 表更新时间 |

#### 2.2.4 交互逻辑

**打开弹窗：**
1. 父组件调用 `show(dataName)`
2. 设置当前数据源
3. 加载数据库表列表

**选择表：**
1. 支持多选
2. 显示已选数量

**确定导入：**
1. 校验至少选择一个表
2. 调用 `importTable` 接口
3. 成功后关闭弹窗
4. 触发父组件 `ok` 事件

---

### 2.3 编辑表配置页 (editTable.vue)

**路由：** `/tool/gen-edit/index/:tableId`  
**权限：** `tool:gen:edit`

#### 2.3.1 页面结构

```
┌─────────────────────────────────────────────────────┐
│  修改代码生成信息                        [保存]     │
├─────────────────────────────────────────────────────┤
│  [基本信息]  [字段配置]  [生成信息]                 │
├─────────────────────────────────────────────────────┤
│  ┌───────────────────────────────────────────────┐ │
│  │ 基本信息表单                                   │ │
│  │ 表名称：sys_user（只读）                      │ │
│  │ 表描述：[用户信息表]                          │ │
│  │ 实体类名称：[SysUser]                         │ │
│  │ 模板类型：○ CRUD 单表  ○ Tree 树表            │ │
│  └───────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

#### 2.3.2 标签页

| 标签页 | 组件 | 说明 |
|--------|------|------|
| 基本信息 | basicInfoForm.vue | 表基本信息 |
| 字段配置 | 内嵌表格 | 字段配置列表 |
| 生成信息 | genInfoForm.vue | 代码生成配置 |

#### 2.3.3 基本信息表单

| 字段 | 控件类型 | 必填 | 说明 |
|------|---------|------|------|
| 表名称 | el-input | - | 只读 |
| 表描述 | el-input | 是 | 输入框 |
| 实体类名称 | el-input | 是 | 首字母大写 |
| 模板类型 | el-radio-group | 是 | CRUD/Tree |

#### 2.3.4 字段配置表格

| 字段 | 控件类型 | 说明 |
|------|---------|------|
| 列名 | el-input | 只读 |
| 列描述 | el-input | 可编辑 |
| Java 类型 | el-select | String/Long/Date 等 |
| Java 属性 | el-input | 驼峰命名 |
| 主键 | el-checkbox | 是否主键 |
| 自增 | el-checkbox | 是否自增 |
| 必填 | el-checkbox | 是否必填 |
| 插入 | el-checkbox | 是否插入字段 |
| 编辑 | el-checkbox | 是否编辑字段 |
| 列表 | el-checkbox | 是否列表字段 |
| 查询 | el-checkbox | 是否查询字段 |
| 查询方式 | el-select | EQ/LIKE 等 |
| 显示类型 | el-select | Input/Select 等 |
| 字典类型 | el-tree-select | 选择字典 |

#### 2.3.5 生成信息表单

| 字段 | 控件类型 | 必填 | 说明 |
|------|---------|------|------|
| 生成包路径 | el-input | 是 | 如 org.dromara |
| 生成模块名 | el-input | 是 | 如 system |
| 生成业务名 | el-input | 是 | 如 user |
| 生成功能名 | el-input | 是 | 如用户 |
| 生成作者 | el-input | 是 | 如 Lion Li |
| 生成方式 | el-radio-group | 是 | ZIP/自定义路径 |
| 生成路径 | el-input | 条件 | 自定义路径时必填 |
| 上级菜单 | el-tree-select | 否 | 菜单选择器 |

#### 2.3.6 交互逻辑

**加载数据：**
1. 从路由获取 `tableId`
2. 调用 `getGenTable` 获取详情
3. 填充表单数据

**保存配置：**
1. 表单验证
2. 调用 `updateGenTable` 接口
3. 成功后返回列表页

**返回列表：**
1. 携带页码参数
2. 保持查询条件

---

### 2.4 基础信息表单 (basicInfoForm.vue)

**组件路径：** `src/views/tool/gen/basicInfoForm.vue`  
**使用场景：** 编辑表配置页的子组件

#### 2.4.1 表单字段

| 字段 | 控件类型 | 验证规则 |
|------|---------|---------|
| 表名称 | el-input | 只读 |
| 表描述 | el-input | 必填，最大 500 字符 |
| 实体类名称 | el-input | 必填，首字母大写 |
| 模板类型 | el-radio-group | 必填，crud/tree |

#### 2.4.2 验证规则

```javascript
{
  tableComment: [
    { required: true, message: '请输入表描述', trigger: 'blur' }
  ],
  className: [
    { required: true, message: '请输入实体类名称', trigger: 'blur' },
    { pattern: /^[A-Z][a-zA-Z0-9]*$/, message: '首字母必须大写', trigger: 'blur' }
  ],
  tplCategory: [
    { required: true, message: '请选择模板类型', trigger: 'change' }
  ]
}
```

---

### 2.5 生成信息表单 (genInfoForm.vue)

**组件路径：** `src/views/tool/gen/genInfoForm.vue`  
**使用场景：** 编辑表配置页的子组件

#### 2.5.1 表单字段

| 字段 | 控件类型 | 验证规则 |
|------|---------|---------|
| 生成包路径 | el-input | 必填 |
| 生成模块名 | el-input | 必填 |
| 生成业务名 | el-input | 必填 |
| 生成功能名 | el-input | 必填 |
| 生成作者 | el-input | 必填 |
| 生成方式 | el-radio-group | 必填 |
| 生成路径 | el-input | 自定义路径时必填 |
| 上级菜单 | el-tree-select | 可选 |

#### 2.5.2 生成方式联动

- 选择 ZIP 下载：生成路径隐藏
- 选择自定义路径：生成路径显示且必填

---

## 三、页面状态管理

### 3.1 响应式数据

```typescript
const tableList = ref<TableVO[]>([])
const loading = ref(true)
const showSearch = ref(true)
const ids = ref<Array<string | number>>([])
const single = ref(true)
const multiple = ref(true)
const total = ref(0)
const dateRange = ref<[DateModelType, DateModelType]>(['', ''])
const dataNameList = ref<Array<string>>([])

const queryParams = ref<TableQuery>({
  pageNum: 1,
  pageSize: 10,
  tableName: '',
  tableComment: '',
  dataName: ''
})

const preview = ref<{
  data: Record<string, string>
  activeName: string
}>({
  data: {},
  activeName: 'domain.java'
})
```

### 3.2 表单引用

```typescript
const queryFormRef = ref<ElFormInstance>()
const importRef = ref<InstanceType<typeof ImportTable>>()
```

---

## 四、权限控制

### 4.1 按钮权限

使用 `v-hasPermi` 指令控制按钮显示：

```vue
<el-button v-hasPermi="['tool:gen:code']" icon="Download">生成</el-button>
<el-button v-hasPermi="['tool:gen:import']" icon="Upload">导入</el-button>
<el-button v-hasPermi="['tool:gen:edit']" icon="Edit">修改</el-button>
<el-button v-hasPermi="['tool:gen:remove']" icon="Delete">删除</el-button>
```

### 4.2 操作列权限

```vue
<el-button v-hasPermi="['tool:gen:preview']" icon="View">预览</el-button>
<el-button v-hasPermi="['tool:gen:edit']" icon="Refresh">同步</el-button>
```

---

## 五、样式规范

### 5.1 代码预览样式

```scss
.el-tab-pane {
  background-color: #282c34;
  .el-link {
    color: #fff;
  }
}
```

### 5.2 搜索区域动画

使用 `transition` 组件实现搜索区域的展开/收起动画：

```vue
<transition 
  :enter-active-class="proxy?.animate.searchAnimate.enter" 
  :leave-active-class="proxy?.animate.searchAnimate.leave"
>
  <div v-show="showSearch">...</div>
</transition>
```

---

## 六、组件依赖

### 6.1 内部组件

- `right-toolbar` - 右侧工具栏
- `pagination` - 分页组件
- `highlightjs` - 代码高亮

### 6.2 外部依赖

- Element Plus
- Vue Router
- Axios

---

**文档版本：** 1.0  
**创建日期：** 2026-03-17  
**审核状态：** 待审核
