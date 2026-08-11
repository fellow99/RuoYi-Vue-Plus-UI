# 020-OSS 文件管理 - 实施计划

**模块编号：** 020
**模块名称：** 文件管理 (OSS Management)
**版本：** 6.0.0
**最后更新：** 2026-08-10

---

## 一、实施目标

完成 RuoYi-Vue-Plus-UI v6.0.0 中 OSS 文件管理模块的前端实现，包含文件列表和 OSS 配置管理两个子模块。所有代码已完成，本计划文档记录已完成架构和实施细节。

---

## 二、技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue 3 | ^3.x | Composition API + `<script setup>` 语法 |
| TypeScript | ^5.x | 全量类型定义 |
| Element Plus | ^2.x | UI 组件库 (el-card, el-table, el-dialog, el-form, el-switch 等) |
| Axios | ^1.x | HTTP 请求封装 |
| Vite | ^5.x | 构建工具 |
| image-conversion | - | ImageUpload 图片压缩 (compressAccurately) |
| vue-cropper | - | (间接依赖) ImageUpload 图片裁剪场景 |

---

## 三、架构设计

### 3.1 子模块分割

模块 020-oss 包含两个独立路由页面，共用一套 API 层和共享组件：

```
020-oss/
├── 文件列表 (Oss)         # /system/oss
│   ├── 搜索筛选
│   ├── 文件上传弹窗
│   ├── 文件下载 (Blob)
│   ├── 批量删除
│   ├── 图片预览
│   ├── 预览开关 (系统参数联动)
│   └── 多列排序
│
└── OSS 配置管理 (OssConfig) # /system/oss-config
    ├── 搜索筛选
    ├── 配置 CRUD 弹窗
    ├── 默认桶状态切换
    └── 列显隐控制
```

### 3.2 组件树

```
文件列表页 (index.vue)
├── el-card (搜索面板)
│   ├── el-form (搜索表单)
│   │   ├── el-input (fileName / originalName / fileSuffix / service)
│   │   └── el-date-picker (createTime range)
│   └── el-button (搜索 / 重置)
├── el-card (表格面板)
│   ├── el-table
│   │   ├── el-table-column (selection)
│   │   ├── el-table-column (ossId - hidden)
│   │   ├── el-table-column (fileName / originalName / fileSuffix)
│   │   ├── el-table-column (url)
│   │   │   └── ImagePreview (条件渲染: 图片 + 预览开启)
│   │   ├── el-table-column (createTime - sortable)
│   │   ├── el-table-column (createByName)
│   │   ├── el-table-column (service - sortable)
│   │   └── el-table-column (actions: 下载 / 删除)
│   ├── pagination
│   └── toolbar (上传文件 / 上传图片 / 删除 / 预览开关 / 配置管理)
├── el-dialog (上传弹窗)
│   ├── el-form
│   │   └── FileUpload (type=0) | ImageUpload (type=1)
│   └── footer (确定 / 取消)
└── right-toolbar

OSS 配置页 (config.vue)
├── el-card (搜索面板)
│   ├── el-form (搜索表单)
│   │   ├── el-input (configKey / bucketName)
│   │   └── el-select (status: sys_yes_no)
│   └── el-button (搜索 / 重置)
├── el-card (表格面板)
│   ├── el-table
│   │   ├── el-table-column (selection)
│   │   ├── el-table-column (ossConfigId - 可通过 columns 显隐)
│   │   ├── el-table-column (configKey / endpoint / domainUrl / bucketName / prefix / region)
│   │   ├── el-table-column (accessPolicy - el-tag 渲染)
│   │   ├── el-table-column (status - el-switch)
│   │   └── el-table-column (actions: 修改 / 删除)
│   ├── pagination
│   └── toolbar (新增 / 修改 / 删除)
├── el-dialog (配置表单弹窗)
│   ├── el-form
│   │   ├── el-input (configKey / endpoint / domainUrl / accessKey / secretKey / bucketName / prefix / region)
│   │   ├── el-radio-group (isHttps: sys_yes_no)
│   │   ├── el-radio-group (accessPolicy: private/public/custom)
│   │   └── el-input textarea (remark)
│   └── footer (确定 / 取消)
└── right-toolbar
```

### 3.3 数据流

```
API Layer                    Composable Hooks              UI Components
─────────                    ────────────────              ─────────────
listOss(queryParams)  ──►   useLoading.withLoading()  ──►  el-table
getConfigKey(key)     ──►   previewListResource ref   ──►  ImagePreview (条件渲染)
uploadOss(formData)   ──►   FileUpload/ImageUpload    ──►  el-dialog
download.oss(ossId)   ──►   download plugin (blob)    ──►  浏览器下载
delOss(ossIds)        ──►   modal.confirm()           ──►  el-table (刷新)

listOssConfig(query)  ──►   useLoading.withLoading()  ──►  el-table
getOssConfig(id)      ──►   Object.assign(form, res)  ──►  el-dialog (回显)
addOssConfig(form)    ──►   ossConfigFormRef.validate  ──►  modal.msgSuccess
updateOssConfig(form) ──►   同上 (ossConfigId 存在时)  ──►  关闭弹窗 + 刷新
changeOssConfigStatus ──►   modal.confirm()            ──►  el-switch / 状态回滚
delOssConfig(ids)     ──►   modal.confirm()            ──►  el-table (刷新)
```

---

## 四、Composable Hooks 复用

两个子模块统一使用以下可组合函数 (src/hooks/)：

| Hook | 用途 | 使用位置 |
|------|------|---------|
| `useLoading` | 统一加载状态管理 (loading, setLoading, withLoading) | 两个页面 |
| `useSearchToggle` | 搜索面板展开/折叠 (showSearch) | 两个页面 |
| `useSearchReset` | 搜索重置 (queryParams 恢复 + afterReset 回调) | 两个页面 |
| `useDateRangeQuery` | 日期范围查询参数生成和解构 | index.vue (createTime) |
| `useTableSelection` | 表格多选管理 (ids, single, multiple, handleSelectionChange) | 两个页面 |
| `useFormDialog` | 表单弹窗生命周期 (dialog, openDialog, closeDialog, reset, showDialog) | 两个页面 |
| `useDict` | 字典数据获取 (sys_yes_no) | config.vue |

---

## 五、文件清单

```
specs/020-oss/
├── spec.md                 # 功能规格
├── plan.md                 # 实施计划 (本文件)
└── test-cases.md           # 测试用例

src/
├── api/
│   └── system/
│       ├── oss/
│       │   ├── index.ts    # listOss, listByIds, uploadOss, delOss
│       │   └── types.ts    # OssVO, OssQuery, OssForm, OssUploadVO, SysOssExt
│       ├── ossConfig/
│       │   ├── index.ts    # listOssConfig, getOssConfig, addOssConfig, updateOssConfig, delOssConfig, changeOssConfigStatus
│       │   └── types.ts    # OssConfigVO, OssConfigQuery, OssConfigForm
│       └── config/
│           └── index.ts    # getConfigKey, updateConfigByKey (preview toggle 依赖)
│
├── components/
│   ├── FileUpload/
│   │   └── index.vue       # 通用文件上传组件 (el-upload + 文件列表 + 校验 + 回显)
│   ├── ImageUpload/
│   │   └── index.vue       # 图片上传组件 (picture-card + 压缩 + 预览)
│   └── ImagePreview/
│       └── index.vue       # 图片预览组件 (el-image 封装, 多图支持)
│
├── plugins/
│   └── download.ts         # download.oss(ossId): Blob 下载 + 文件名提取 + saveBlob
│
├── hooks/
│   └── ...                 # useLoading, useSearchToggle, useDateRangeQuery, useTableSelection, useFormDialog, etc.
│
└── views/
    └── system/
        └── oss/
            ├── index.vue   # 文件列表页 (Oss)
            └── config.vue  # OSS 配置管理页 (OssConfig)
```

---

## 六、关键实现细节

### 6.1 FileUpload 组件

- `watch(modelValue)` deep + immediate: 组件挂载时读取 value，若为字符串/数字则调用 `listByIds` 将 ossId 转为文件对象回显
- `uploadData` computed: 将 `ossExt` JSON 序列化后附加到上传请求
- 上传计数器 (`number` ref): 多文件上传时跟踪进度，所有文件完成后统一 emit
- `listToString`: 将文件列表转为逗号分隔的 ossId 字符串作为 modelValue

### 6.2 ImageUpload 组件

- 在 FileUpload 基础上添加图片专属特性：
  - picture-card 列表类型
  - 图片压缩 (image-conversion compressAccurately)
  - 上传前自动 compress 后返回压缩文件
  - 预览 dialog (dialogImageUrl + dialogVisible)
- `listToString`: 跳过 blob: URL 的临时文件，避免将浏览器本地 URL 写入 modelValue

### 6.3 下载机制 (download.oss)

```typescript
// 流程:
fetch blob from /resource/oss/download/{ossId}
  → blobValidate(data)  // 校验是否为有效 Blob
  → new Blob([data], { type: 'application/octet-stream' })
  → 从 response headers 提取 download-filename (decodeURIComponent)
  → saveBlob(blob, filename)  // 创建 a 标签触发浏览器下载
```

### 6.4 预览开关与系统参数联动

```typescript
// 页面 mounted 时:
const res = await getConfigKey('sys.oss.previewListResource');
previewListResource.value = res?.data === undefined ? true : res.data === 'true';

// 切换:
await updateConfigByKey('sys.oss.previewListResource', preview);
```

这种设计使预览行为可通过系统参数管理页面动态调整，无需前端重新部署。

### 6.5 OSS 配置表单的 protocol 前缀

```typescript
const protocol = computed(() => (form.value.isHttps === 'Y' ? 'https://' : 'http://'));
```

在 endpoint 和 domainUrl 的 el-input prefix 中显示，提供视觉提示。实际存储不包含协议前缀，由后端通过 isHttps 字段拼接。

### 6.6 多列排序实现

`handleHeaderCLick` 在 `ascending` → `descending` → 空 三者循环 (column.multiOrder)。`handleOrderChange` 维护两个逗号分隔的字符串数组：
- `orderByColumn`: 排序列名 (如 "createTime,service")
- `isAsc`: 排序方向 (如 "ascending,descending")

重置时恢复为 `{ prop: 'createTime', order: 'ascending' }` 默认值。

### 6.7 权限控制

使用全局 `v-hasPermi` 指令进行按钮级权限控制：
- index.vue 使用 `['system:oss:upload']`, `['system:oss:remove']`, `['system:oss:edit']`, `['system:oss:download']`, `['system:ossConfig:list']`
- config.vue 使用 `['system:ossConfig:add']`, `['system:ossConfig:edit']`, `['system:ossConfig:remove']`

---

## 七、依赖模块

| 依赖模块 | 关系类型 | 说明 |
|---------|---------|------|
| 系统参数管理 (020-config) | 弱依赖 | `sys.oss.previewListResource` 配置项 |
| 字典管理 (010-dict) | 数据依赖 | `sys_yes_no` 字典用于 isHttps/status 下拉 |
| 权限管理 (040-permission) | 功能依赖 | `v-hasPermi` 指令控制按钮显隐 |

---

## 八、边界情况处理

| 场景 | 处理方式 |
|------|---------|
| 文件名包含逗号 | FileUpload/ImageUpload before-upload 校验拦截，提示错误 |
| 文件过大 | before-upload 比较 file.size 与 fileSize MB 上限，超限提示 |
| 格式不匹配 | before-upload 比较文件后缀与 fileType 白名单，不匹配提示 |
| 预览开关首次加载失败 | `res?.data === undefined` 降级为 true (启用预览) |
| OSS 配置状态切换失败 | catch 中 row.status 回滚到原值 (Y→N / N→Y) |
| 下载返回非 Blob | blobValidate 返回 false 时调用 printErrMsg 显示后端错误消息 |
| 批量删除未选中 | multiple computed 控制 el-button :disabled |
| 修改配置未选中 | single computed 控制 el-button :disabled |
| 无网络/服务器错误 | withLoading 包裹的 try-catch + modal 错误提示 |

---

## 九、验收标准

1. ✅ 文件列表分页展示、多维搜索筛选正常
2. ✅ 文件上传 (普通文件 / 图片) 成功，列表刷新
3. ✅ 文件下载通过 Blob 触发浏览器保存
4. ✅ 单文件删除和批量删除 (多选) 正常工作
5. ✅ 图片文件在列表中显示缩略图预览，点击可放大
6. ✅ 预览开关正确从系统参数读取并更新
7. ✅ 多列排序 (createTime / service) 升序/降序/取消循环
8. ✅ OSS 配置列表分页展示和搜索
9. ✅ OSS 配置新增、修改、删除操作正常
10. ✅ OSS 配置默认桶 status 切换正常 (el-switch + 确认)
11. ✅ 权限标识 `v-hasPermi` 正确控制按钮显隐
12. ✅ 表单验证规则 (必填 + 长度) 正常生效
13. ✅ protocol 前缀根据 isHttps 值动态变化
14. ✅ 文件上传组件 ossExt 扩展属性正确传递

---

**最后更新：** 2026-08-10
**文档状态：** ✅ 完成
