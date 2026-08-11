# 020-OSS 文件管理 - 功能规格

**模块编号：** 020
**模块名称：** 文件管理 (OSS Management)
**所属模块：** 系统管理
**版本：** 6.0.0
**最后更新：** 2026-08-10

---

## 一、功能概述

文件管理模块提供统一的对象存储 (Object Storage Service) 文件管理能力。模块包含两个子模块：**文件列表** (File List) 和 **OSS 配置管理** (OSS Config Management)。支持多存储服务商 (MinIO / RustFS / S3 / Local)，提供文件上传、下载、删除、预览和配置管理全链路操作。

### 1.1 子模块划分

| 子模块 | 页面路由 | 主要内容 |
|--------|---------|---------|
| 文件列表 | `/system/oss` | 文件上传、下载、删除、图片预览、多列排序、预览开关 |
| OSS 配置 | `/system/oss-config` | OSS 配置 CRUD、默认桶切换、HTTPS 设置、权限策略维护 |

### 1.2 核心功能

- **文件列表 (File List)**：分页查询已上传文件，支持文件名、原名、后缀、创建时间、服务商 (service) 等多维筛选
- **文件上传 (File Upload)**：通过 `FileUpload` 组件上传普通文件，通过 `ImageUpload` 组件上传图片；支持 ossExt 扩展属性传递
- **文件下载 (File Download)**：通过 Blob 下载机制，从后端 `/resource/oss/download/{ossId}` 获取二进制流并触发浏览器保存
- **文件删除 (File Delete)**：支持单文件删除和批量删除，使用表格多选 (selection) 收集 ossId
- **图片预览 (Image Preview)**：通过 `ImagePreview` 组件实现缩略图预览，支持 Element Plus el-image 大图预览；可按后缀过滤 (.png / .jpg / .jpeg)
- **预览开关 (Preview Toggle)**：通过 `sys.oss.previewListResource` 系统参数 (configKey) 全局控制列表图片预览的启用/停用
- **多列排序 (Multi-Column Sort)**：支持 createTime、service 列自定义多列排序，排序状态可在重置时恢复默认
- **OSS 配置管理 (Config Management)**：配置 OSS 访问站点 (endpoint)、自定义域名 (domainUrl)、accessKey/secretKey 凭据、桶名称 (bucketName)、前缀 (prefix)、HTTPS 开关、桶权限类型 (accessPolicy)、域 (region)

### 1.3 业务规则

1. **文件大小限制**：默认 5MB，在 FileUpload / ImageUpload 组件中通过 `fileSize` prop 配置
2. **文件类型限制**：FileUpload 默认允许 doc/docx/xls/xlsx/ppt/pptx/txt/pdf，ImageUpload 默认允许 png/jpg/jpeg
3. **文件命名**：后端使用 UUID 避免重名；文件名不得包含英文逗号
4. **图片压缩**：ImageUpload 支持通过 `compressSupport` prop 开启压缩，超过 `compressTargetSize` (默认 300KB) 的文件自动使用 `image-conversion` 库压缩
5. **预览过滤**：仅 .png、.jpg、.jpeg 三种后缀文件在列表中显示缩略图预览
6. **OSS 配置唯一性**：configKey 作为配置键唯一标识一个 OSS 存储源
7. **默认桶**：通过 status 字段 (Y/N) 标记默认 OSS 配置，切换时需确认并调用 `changeOssConfigStatus` 接口

---

## 二、子模块一：文件列表 (File List)

### 2.1 页面结构

**页面路径：** `/system/oss`
**页面组件：** `src/views/system/oss/index.vue`
**组件名：** Oss

**搜索条件：**

| 搜索字段 | 表单类型 | 说明 |
|---------|---------|------|
| fileName | Input | 文件名，模糊匹配 |
| originalName | Input | 原名，模糊匹配 |
| fileSuffix | Input | 文件后缀，模糊匹配 |
| dateRangeCreateTime | DatePicker (daterange) | 创建时间范围 |
| service | Input | 服务商，模糊匹配 |

**表格列：**

| 列名 | 属性 | 宽度 | 可排序 | 说明 |
|------|------|------|--------|------|
| 复选框 | selection | 55 | 否 | 批量选择 |
| OSS ID | ossId | auto | 否 | 隐藏列 |
| 文件名 | fileName | auto | 否 | 存储文件名 |
| 原名 | originalName | auto | 否 | 原始文件名 |
| 文件后缀 | fileSuffix | auto | 否 | 如 .png |
| 文件展示 | url | auto | 否 | 图片预览或文本 URL |
| 创建时间 | createTime | 180 | 是 (custom) | parseTime 格式化 |
| 上传人 | createByName | auto | 否 | 创建者姓名 |
| 服务商 | service | auto | 是 (custom) | minio / aliyun / s3 等 |
| 操作 | actions | fixed | 否 | 下载、删除 |

**工具栏按钮：**

| 按钮 | 权限标识 | 位置 | 说明 |
|------|---------|------|------|
| 上传文件 | system:oss:upload | 工具栏 | type=0，打开文件上传弹窗 |
| 上传图片 | system:oss:upload | 工具栏 | type=1，打开图片上传弹窗 |
| 删除 | system:oss:remove | 工具栏 | 批量删除，未选择时 disabled |
| 预览开关 | system:oss:edit | 工具栏 | 切换列表图片预览启用/停用 |
| 配置管理 | system:ossConfig:list | 工具栏 | 跳转 `/system/oss-config` |

**行操作：**

| 按钮 | 权限标识 | 说明 |
|------|---------|------|
| 下载 | system:oss:download | 调用 `download.oss(row.ossId)` |
| 删除 | system:oss:remove | 确认后调用 `delOss(ossId)` |

### 2.2 文件上传弹窗

弹窗宽度 500px，标题为"上传文件"或"上传图片"。根据 `type` 值动态渲染组件：type=0 使用 `FileUpload`，type=1 使用 `ImageUpload`。

表单仅一个字段：`file`，必填验证。上传组件通过 POST `/resource/oss/upload` 提交 FormData，成功后返回 `{ url, fileName, ossId }`。

### 2.3 图片预览机制

`checkFileSuffix(fileSuffix)` 函数判断文件后缀是否为图片类型 (.png / .jpg / .jpeg)，满足条件时通过 `ImagePreview` 组件渲染 100x100 缩略图。`ImagePreview` 使用 Element Plus `el-image` 组件，支持点击大图预览 (preview-teleported)。非图片文件或预览关闭时显示 URL 文本。

### 2.4 预览开关

通过系统参数 `sys.oss.previewListResource` 控制。页面 mounted 时调用 `getConfigKey('sys.oss.previewListResource')` 获取当前值，点击按钮调用 `updateConfigByKey` 切换并刷新列表。

### 2.5 多列排序

`handleHeaderCLick` 处理表头点击，在 `ascending` / `descending` / 空三者之间循环切换。`handleOrderChange` 维护 `orderByColumn` 和 `isAsc` 参数的多列状态，支持逗号分隔的多列排序字符串。默认按 `createTime ascending` 排序。

### 2.6 权限标识清单

| 权限标识 | 权限名称 | 适用操作 |
|---------|---------|---------|
| `system:oss:list` | 文件查询 | 页面访问、列表查询 |
| `system:oss:upload` | 文件上传 | 上传文件、上传图片 |
| `system:oss:download` | 文件下载 | 下载文件 |
| `system:oss:edit` | 文件修改 | 预览开关切换 |
| `system:oss:remove` | 文件删除 | 单文件删除、批量删除 |

---

## 三、子模块二：OSS 配置管理 (Config Management)

### 3.1 页面结构

**页面路径：** `/system/oss-config`
**页面组件：** `src/views/system/oss/config.vue`
**组件名：** OssConfig

**搜索条件：**

| 搜索字段 | 表单类型 | 说明 |
|---------|---------|------|
| configKey | Input | 配置 key，模糊匹配 |
| bucketName | Input | 桶名称，模糊匹配 |
| status | Select (sys_yes_no) | 是否默认 (Y/N) |

**表格列：**

| 列名 | 属性 | 宽度 | 说明 |
|------|------|------|------|
| 复选框 | selection | 55 | 批量选择 |
| 主建 (隐藏) | ossConfigId | auto | 隐藏列 |
| 配置 key | configKey | auto | 唯一标识 |
| 访问站点 | endpoint | 200 | 如 minio.example.com |
| 自定义域名 | domainUrl | 200 | CDN 加速域名 |
| 桶名称 | bucketName | auto | 存储桶名 |
| 前缀 | prefix | auto | 文件路径前缀 |
| 域 | region | auto | 区域 |
| 桶权限类型 | accessPolicy | auto | private (0) / public (1) / custom (2)，标签渲染 |
| 是否默认 | status | auto | el-switch 切换，Y=启用 / N=停用 |
| 操作 | actions | 150 (fixed) | 修改、删除 |

**工具栏按钮：**

| 按钮 | 权限标识 | 说明 |
|------|---------|------|
| 新增 | system:ossConfig:add | 打开新增弹窗 |
| 修改 | system:ossConfig:edit | 单行选择时可用 |
| 删除 | system:ossConfig:remove | 选择时可用 |

### 3.2 配置表单

弹窗宽度 800px，表单 label-width 120px。

| 字段 | 类型 | 必填 | 验证规则 | 说明 |
|------|------|------|---------|------|
| configKey | Input | 是 | 不能为空 | 配置唯一键 |
| endpoint | Input (prefix) | 是 | 不能为空，2-100 字符 | 访问站点，前缀显示 http(s):// |
| domainUrl | Input (prefix) | 否 | - | 自定义域名，前缀显示 http(s):// |
| accessKey | Input | 是 | 不能为空，2-200 字符 | 访问密钥 |
| secretKey | Input (show-password) | 是 | 不能为空，2-100 字符 | 访问秘钥，密码模式 |
| bucketName | Input | 是 | 不能为空，2-100 字符 | 桶名称 |
| prefix | Input | 否 | - | 文件路径前缀 |
| isHttps | Radio (sys_yes_no) | 否 | 默认 N | 是否启用 HTTPS |
| accessPolicy | Radio | 是 | 不能为空，默认 1 (public) | 桶权限类型 |
| region | Input | 否 | - | 区域 |
| remark | Textarea | 否 | - | 备注说明 |

protocol 计算属性根据 `form.isHttps === 'Y'` 返回 `https://` 或 `http://`，作为 endpoint/domainUrl 的前缀。

### 3.3 状态切换

表格行的 status 列使用 `el-switch` (active-value='Y' / inactive-value='N')，切换时弹出确认对话框，调用 `changeOssConfigStatus(ossConfigId, status, configKey)`，失败时回滚状态。

### 3.4 权限标识清单

| 权限标识 | 权限名称 | 适用操作 |
|---------|---------|---------|
| `system:ossConfig:list` | 配置查询 | 页面访问、列表查询 |
| `system:ossConfig:add` | 配置新增 | 新增配置 |
| `system:ossConfig:edit` | 配置修改 | 修改配置、状态切换 |
| `system:ossConfig:remove` | 配置删除 | 删除配置 |
| `system:ossConfig:query` | 配置详情 | 获取单个配置详情 |

---

## 四、API 接口汇总

### 4.1 文件列表 API

| 函数 | 方法 | 端点 | 说明 |
|------|------|------|------|
| listOss | GET | /resource/oss/list | 分页查询文件列表 |
| listByIds | GET | /resource/oss/listByIds/{ossId} | 按 ID 串查询文件 |
| uploadOss | POST | /resource/oss/upload | 上传文件 (FormData) |
| delOss | DELETE | /resource/oss/{ossId} | 删除文件 (支持逗号分隔多 ID) |
| download.oss | GET | /resource/oss/download/{ossId} | 下载文件 (Blob) |

### 4.2 OSS 配置 API

| 函数 | 方法 | 端点 | 说明 |
|------|------|------|------|
| listOssConfig | GET | /resource/oss/config/list | 分页查询配置列表 |
| getOssConfig | GET | /resource/oss/config/{ossConfigId} | 查询配置详情 |
| addOssConfig | POST | /resource/oss/config | 新增配置 |
| updateOssConfig | PUT | /resource/oss/config | 修改配置 |
| delOssConfig | DELETE | /resource/oss/config/{ossConfigId} | 删除配置 |
| changeOssConfigStatus | PUT | /resource/oss/config/changeStatus | 修改状态 |

### 4.3 依赖接口 (系统参数)

| 函数 | 方法 | 端点 | 说明 |
|------|------|------|------|
| getConfigKey | GET | /system/config/configKey/{configKey} | 获取配置值 |
| updateConfigByKey | PUT | /system/config/updateByKey | 按 key 更新配置 |

---

## 五、数据模型

### 5.1 文件模块类型

```typescript
// 文件视图对象
interface OssVO extends BaseEntity {
  ossId: string | number;
  fileName: string;        // 存储文件名
  originalName: string;    // 原始文件名
  fileSuffix: string;      // 文件后缀
  url: string;             // 文件访问 URL
  createByName: string;    // 上传人
  service: string;         // 服务商
}

// 文件查询参数
interface OssQuery extends PageQuery {
  fileName: string;
  originalName: string;
  fileSuffix: string;
  createTime: string;
  service: string;
  orderByColumn: string;
  isAsc: string;
}

// 文件上传表单
interface OssForm {
  file: undefined | string;
}

// 文件上传返回
interface OssUploadVO {
  url: string;
  fileName: string;
  ossId: string;
}

// 上传扩展属性（传递给后端的元数据）
interface SysOssExt {
  bizType?: string;
  fileSize?: number;
  contentType?: string;
  source?: string;
  uploadIp?: string;
  remark?: string;
  tags?: string[];
  refId?: string;
  refType?: string;
  isTemp?: boolean;
  md5?: string;
}
```

### 5.2 OSS 配置模块类型

```typescript
// 配置视图对象
interface OssConfigVO extends BaseEntity {
  ossConfigId: number | string;
  configKey: string;       // 配置唯一键
  accessKey: string;       // 访问密钥
  secretKey: string;       // 访问秘钥
  bucketName: string;      // 桶名称
  prefix: string;          // 前缀
  endpoint: string;        // 访问站点
  domainUrl: string;       // 自定义域名
  isHttps: string;         // 是否 HTTPS (Y/N)
  region: string;          // 区域
  status: string;          // 是否默认 (Y/N)
  ext1: string;            // 扩展字段
  remark: string;          // 备注
  accessPolicy: string;    // 权限类型 (0=private / 1=public / 2=custom)
}

// 配置查询参数
interface OssConfigQuery extends PageQuery {
  configKey: string;
  bucketName: string;
  status: string;
}

// 配置表单
interface OssConfigForm {
  ossConfigId: string | number | undefined;
  configKey: string;
  accessKey: string;
  secretKey: string;
  bucketName: string;
  prefix: string;
  endpoint: string;
  domainUrl: string;
  isHttps: string;
  accessPolicy: string;
  region: string;
  status: string;
  remark: string;
}
```

---

## 六、支持的文件类型

### 6.1 图片类型 (可预览)

| 后缀 | MIME 类型 | 预览支持 |
|------|---------|---------|
| .png | image/png | 缩略图 + 大图预览 |
| .jpg | image/jpeg | 缩略图 + 大图预览 |
| .jpeg | image/jpeg | 缩略图 + 大图预览 |

### 6.2 文档类型 (可上传，不可预览)

| 后缀 | MIME 类型 | 说明 |
|------|---------|------|
| .doc | application/msword | Word 文档 |
| .docx | application/vnd.openxmlformats-officedocument.wordprocessingml.document | Word 文档 |
| .xls | application/vnd.ms-excel | Excel 表格 |
| .xlsx | application/vnd.openxmlformats-officedocument.spreadsheetml.sheet | Excel 表格 |
| .ppt | application/vnd.ms-powerpoint | PowerPoint 演示 |
| .pptx | application/vnd.openxmlformats-officedocument.presentationml.presentation | PowerPoint 演示 |
| .txt | text/plain | 文本文件 |
| .pdf | application/pdf | PDF 文档 |

---

## 七、共享组件 (跨模块复用)

### 7.1 FileUpload

位置：`src/components/FileUpload/index.vue`

Props：modelValue (string/array), limit (默认 5), fileSize (默认 5MB), fileType (默认文档类型), isShowTip, disabled, ossExt

行为：监听 modelValue 变化，通过 `listByIds` 回显已有文件。上传时校验类型、文件名（禁止逗号）、大小。成功后拼接 ossId 并 emit update:modelValue。删除时自动调用 `delOss` 清理。

### 7.2 ImageUpload

位置：`src/components/ImageUpload/index.vue`

Props：modelValue, limit (默认 5), fileSize (默认 5MB), fileType (默认图片类型), isShowTip, compressSupport (默认 false), compressTargetSize (默认 300KB), ossExt

行为：此组件通过 `el-upload` 的 picture-card 模式展示上传和已有图片。支持图片压缩 (image-conversion compressAccurately)，支持点击预览大图 (dialog)。

### 7.3 ImagePreview

位置：`src/components/ImagePreview/index.vue`

Props：src (string), width/height (number/string)

行为：封装 `el-image`，支持多图逗号分隔的 src (realSrcList 分割处理)，fit=cover，带 hover 缩放动画效果。

---

## 八、业务流程图

### 8.1 文件上传流程

```
用户点击 [上传文件/图片] → 弹窗打开 (type=0/1)
  → 渲染 FileUpload/ImageUpload 组件
  → 选择文件 → 前端校验 (类型/名称/大小)
  → POST /resource/oss/upload (FormData)
  → 后端返回 { url, fileName, ossId }
  → 组件 emit update:modelValue (ossId 字符串)
  → 弹窗关闭 → 刷新列表
```

### 8.2 文件下载流程

```
用户点击行 [下载] 按钮
  → download.oss(ossId)
  → GET /resource/oss/download/{ossId} (responseType: blob)
  → blobValidate 校验响应
  → 提取 Content-Disposition 文件名
  → saveBlob 触发浏览器下载
```

### 8.3 预览开关流程

```
页面 mounted → getConfigKey('sys.oss.previewListResource')
  → 设置 previewListResource (boolean)
  → 表格中根据 previewListResource && checkFileSuffix 决定显示预览或 URL

用户点击 [预览开关] → updateConfigByKey(key, !current)
  → 刷新列表 → 模态提示成功
```

### 8.4 OSS 配置状态切换流程

```
用户拨动 status switch (Y→N 或 N→Y)
  → modal.confirm 确认对话框
  → changeOssConfigStatus(ossConfigId, status, configKey)
  → 成功: 刷新列表 + 提示成功
  → 失败: row.status 回滚到原值
```

---

## 九、依赖关系

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| 系统参数 (config) | 数据依赖 | 读取 `sys.oss.previewListResource` 控制预览开关 |
| 字典 sys_yes_no | UI 依赖 | OSS 配置的 isHttps、status 下拉选项 |
| 路由守卫 | 功能依赖 | 页面访问权限控制 |
| v-hasPermi 指令 | 功能依赖 | 按钮级权限控制 |
| ElLoading / modal | UX 依赖 | 加载动画、消息提示、确认对话框 |

---

**最后更新：** 2026-08-10
**文档状态：** ✅ 完成
