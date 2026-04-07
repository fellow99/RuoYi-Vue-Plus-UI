# 001-租户管理 - 页面清单

**模块编号：** 001  
**模块名称：** 租户管理  
**版本：** 5.5.3 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、租户管理页面

### 1.1 租户列表页

**页面路径：** `/system/tenant`  
**页面标题：** 租户管理  
**权限标识：** `system:tenant:list`

**组件文件：** `src/views/system/tenant/index.vue`

**页面布局：**

```
┌─────────────────────────────────────────────────────────────┐
│ 租户管理                                      [+新增租户]    │
├─────────────────────────────────────────────────────────────┤
│ 搜索条件：                                                   │
│  租户编号：[____]  企业名称：[____]  联系人：[____]          │
│  联系电话：[____]                        [查询] [重置]      │
├─────────────────────────────────────────────────────────────┤
│  [+新增] [修改] [删除] [导出] [同步字典] [同步参数]          │
├─────────────────────────────────────────────────────────────┤
│  □ 租户 ID  │ 企业名称  │ 联系人 │ 电话      │ 状态  │ 操作  │
│  □ 000001   │ 示例企业  │ 张三   │ 138****   │ 正常  │ 编辑..│
│  □ 000002   │ 测试公司  │ 李四   │ 139****   │ 停用  │ 编辑..│
│  ...                                                        │
├─────────────────────────────────────────────────────────────┤
│  共 10 条  每页 10 条  < 1 2 3 >                              │
└─────────────────────────────────────────────────────────────┘
```

**功能列表：**

| 功能 | 说明 | 权限标识 |
|------|------|---------|
| 搜索 | 按条件筛选租户 | system:tenant:list |
| 新增 | 打开新增租户弹窗 | system:tenant:add |
| 修改 | 打开修改租户弹窗 | system:tenant:edit |
| 删除 | 删除选中租户 | system:tenant:remove |
| 批量删除 | 批量删除租户 | system:tenant:remove |
| 导出 | 导出 Excel | system:tenant:export |
| 状态切换 | 快速切换租户状态（开关） | system:tenant:edit |
| 同步套餐 | 同步单个租户套餐 | system:tenant:edit |
| 同步字典 | 同步所有租户字典 | 仅超管（userId=1） |
| 同步参数 | 同步所有租户参数 | 仅超管（userId=1） |

**操作列按钮：**

| 按钮 | 权限标识 | 说明 |
|------|---------|------|
| 编辑 | system:tenant:edit | 打开编辑弹窗 |
| 同步套餐 | system:tenant:edit | 同步租户套餐 |
| 删除 | system:tenant:remove | 确认后删除 |

**核心代码：**

```vue
<template>
  <div class="p-2">
    <!-- 搜索表单 -->
    <el-form ref="queryFormRef" :model="queryParams" :inline="true">
      <el-form-item label="租户编号" prop="tenantId">
        <el-input v-model="queryParams.tenantId" placeholder="请输入租户编号" clearable />
      </el-form-item>
      <el-form-item label="联系人" prop="contactUserName">
        <el-input v-model="queryParams.contactUserName" placeholder="请输入联系人" clearable />
      </el-form-item>
      <el-form-item label="联系电话" prop="contactPhone">
        <el-input v-model="queryParams.contactPhone" placeholder="请输入联系电话" clearable />
      </el-form-item>
      <el-form-item label="企业名称" prop="companyName">
        <el-input v-model="queryParams.companyName" placeholder="请输入企业名称" clearable />
      </el-form-item>
    </el-form>

    <!-- 操作按钮 -->
    <el-button v-hasPermi="['system:tenant:add']" type="primary" @click="handleAdd">新增</el-button>
    <el-button v-hasPermi="['system:tenant:edit']" type="success" :disabled="single" @click="handleUpdate">修改</el-button>
    <el-button v-hasPermi="['system:tenant:remove']" type="danger" :disabled="multiple" @click="handleDelete">删除</el-button>
    <el-button v-hasPermi="['system:tenant:export']" type="warning" @click="handleExport">导出</el-button>
    <el-button v-if="userId === 1" type="success" @click="handleSyncTenantDict">同步租户字典</el-button>
    <el-button v-if="userId === 1" type="success" @click="handleSyncTenantConfig">同步租户参数配置</el-button>

    <!-- 数据表格 -->
    <el-table :data="tenantList" @selection-change="handleSelectionChange">
      <el-table-column type="selection" width="55" />
      <el-table-column label="租户编号" prop="tenantId" />
      <el-table-column label="联系人" prop="contactUserName" />
      <el-table-column label="联系电话" prop="contactPhone" />
      <el-table-column label="企业名称" prop="companyName" />
      <el-table-column label="社会信用代码" prop="licenseNumber" />
      <el-table-column label="过期时间" prop="expireTime">
        <template #default="scope">
          <span>{{ proxy.parseTime(scope.row.expireTime, '{y}-{m}-{d}') }}</span>
        </template>
      </el-table-column>
      <el-table-column label="租户状态" prop="status">
        <template #default="scope">
          <el-switch v-model="scope.row.status" active-value="0" inactive-value="1" @change="handleStatusChange(scope.row)" />
        </template>
      </el-table-column>
      <el-table-column label="操作" fixed="right">
        <template #default="scope">
          <el-button link type="primary" icon="Edit" @click="handleUpdate(scope.row)" />
          <el-button link type="primary" icon="Refresh" @click="handleSyncTenantPackage(scope.row)" />
          <el-button link type="primary" icon="Delete" @click="handleDelete(scope.row)" />
        </template>
      </el-table-column>
    </el-table>

    <!-- 分页 -->
    <pagination v-show="total > 0" v-model:page="queryParams.pageNum" v-model:limit="queryParams.pageSize" :total="total" @pagination="getList" />
  </div>
</template>
```

---

### 1.2 新增/编辑租户弹窗

**页面路径：** 弹窗（无独立路径）  
**页面标题：** 添加租户 / 修改租户  
**权限标识：** `system:tenant:add` / `system:tenant:edit`

**表单字段：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 企业名称 | 输入框 | 是 | 2-50 字符，唯一 |
| 联系人 | 输入框 | 是 | 0-30 字符 |
| 联系电话 | 输入框 | 是 | 11 位手机号 |
| 用户名 | 输入框 | 是（仅新增） | 2-20 字符，系统登录账号 |
| 用户密码 | 密码框 | 是（仅新增） | 5-20 字符，加密传输 |
| 租户套餐 | 下拉选择 | 是 | 选择可用套餐 |
| 过期时间 | 日期选择器 | 否 | 不填表示永久 |
| 用户数量 | 输入框 | 否 | 已注册用户数 |
| 绑定域名 | 输入框 | 否 | URL 格式 |
| 企业地址 | 输入框 | 否 | 0-200 字符 |
| 企业代码 | 输入框 | 否 | 统一社会信用代码 |
| 企业简介 | 文本域 | 否 | 企业简介 |
| 备注 | 输入框 | 否 | 备注信息 |

**表单验证规则：**

```typescript
const rules = {
  companyName: [{ required: true, message: '企业名称不能为空', trigger: 'blur' }],
  contactUserName: [{ required: true, message: '联系人不能为空', trigger: 'blur' }],
  contactPhone: [{ required: true, message: '联系电话不能为空', trigger: 'blur' }],
  username: [
    { required: true, message: '用户名不能为空', trigger: 'blur' },
    { min: 2, max: 20, message: '用户名称长度必须介于 2 和 20 之间', trigger: 'blur' }
  ],
  password: [
    { required: true, message: '密码不能为空', trigger: 'blur' },
    { min: 5, max: 20, message: '用户密码长度必须介于 5 和 20 之间', trigger: 'blur' }
  ]
};
```

**特殊逻辑：**

- 新增时显示用户名和密码字段
- 编辑时隐藏用户名和密码字段
- 租户套餐在编辑时不可修改（`:disabled="!!form.tenantId"`）

---

## 二、租户套餐管理页面

### 2.1 套餐列表页

**页面路径：** `/system/tenant/package`  
**页面标题：** 租户套餐管理  
**权限标识：** `system:tenantPackage:list`

**组件文件：** `src/views/system/tenantPackage/index.vue`

**页面布局：**

```
┌─────────────────────────────────────────────────────────────┐
│ 租户套餐管理                                  [+新增套餐]    │
├─────────────────────────────────────────────────────────────┤
│ 搜索条件：                                                   │
│  套餐名称：[____]  状态：[全部▼]           [查询] [重置]    │
├─────────────────────────────────────────────────────────────┤
│  [+新增] [修改] [删除] [导出]                                │
├─────────────────────────────────────────────────────────────┤
│  □ 套餐 ID  │ 套餐名称  │ 状态  │ 创建时间      │ 操作      │
│  □ 1        │ 基础版    │ 正常  │ 2026-01-01   │ 编辑...   │
│  □ 2        │ 高级版    │ 正常  │ 2026-01-01   │ 编辑...   │
│  ...                                                        │
├─────────────────────────────────────────────────────────────┤
│  共 5 条  每页 10 条  < 1 2 >                                 │
└─────────────────────────────────────────────────────────────┘
```

**功能列表：**

| 功能 | 说明 | 权限标识 |
|------|------|---------|
| 搜索 | 按条件筛选套餐 | system:tenantPackage:list |
| 新增 | 打开新增套餐弹窗 | system:tenantPackage:add |
| 修改 | 打开修改套餐弹窗 | system:tenantPackage:edit |
| 删除 | 删除选中套餐 | system:tenantPackage:remove |
| 状态切换 | 快速切换套餐状态 | system:tenantPackage:edit |

---

### 2.2 新增/编辑套餐弹窗

**页面路径：** 弹窗（无独立路径）  
**页面标题：** 添加套餐 / 修改套餐  
**权限标识：** `system:tenantPackage:add` / `system:tenantPackage:edit`

**表单字段：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 套餐名称 | 输入框 | 是 | 2-30 字符，唯一 |
| 关联菜单 | 树形选择器 | 是 | 多选，选择菜单树 |
| 状态 | 单选框 | 否 | 0-正常 / 1-停用，默认 0 |
| 备注 | 文本域 | 否 | 0-500 字符 |

**菜单树选择器：**

```
☑ 系统管理
  ☑ 用户管理
  ☑ 角色管理
  ☑ 部门管理
  ☑ 岗位管理
  ☐ 租户管理
☑ 系统监控
  ☑ 在线用户
  ☐ 定时任务
...
```

---

## 三、通用组件

### 3.1 状态开关

**组件：** `el-switch`  
**使用场景：** 租户/套餐状态快速切换

**状态映射：**

| 值 | 标签文本 | 标签颜色 |
|---|---------|---------|
| 0 | 正常 | 绿色（激活） |
| 1 | 停用 | 灰色（未激活） |

**代码示例：**

```vue
<el-switch 
  v-model="scope.row.status" 
  active-value="0" 
  inactive-value="1" 
  @change="handleStatusChange(scope.row)" 
/>
```

---

## 四、路由配置

**文件位置：** `src/router/index.ts`（动态路由，后端返回）

```typescript
{
  path: '/system',
  component: Layout,
  children: [
    {
      path: 'tenant',
      component: () => import('@/views/system/tenant/index'),
      name: 'Tenant',
      meta: { title: '租户管理', icon: 'dashboard', perms: 'system:tenant:list' }
    },
    {
      path: 'tenant/package',
      component: () => import('@/views/system/tenantPackage/index'),
      name: 'TenantPackage',
      meta: { title: '租户套餐', icon: 'dashboard', perms: 'system:tenantPackage:list' }
    }
  ]
}
```

---

## 五、前端 API 调用封装

### 5.1 租户管理 API

**文件位置：** `src/api/system/tenant/index.ts`

```typescript
// 查询租户列表
export function listTenant(query: TenantQuery) {
  return request({ url: '/system/tenant/list', method: 'get', params: query });
}

// 查询租户详细
export function getTenant(id: string | number) {
  return request({ url: '/system/tenant/' + id, method: 'get' });
}

// 新增租户
export function addTenant(data: TenantForm) {
  return request({
    url: '/system/tenant',
    method: 'post',
    headers: { isEncrypt: true, repeatSubmit: false },
    data: data
  });
}

// 修改租户
export function updateTenant(data: TenantForm) {
  return request({ url: '/system/tenant', method: 'put', data: data });
}

// 租户状态修改
export function changeTenantStatus(id: string | number, tenantId: string | number, status: string) {
  return request({
    url: '/system/tenant/changeStatus',
    method: 'put',
    data: { id, tenantId, status }
  });
}

// 删除租户
export function delTenant(id: string | number | Array<string | number>) {
  return request({ url: '/system/tenant/' + id, method: 'delete' });
}

// 动态切换租户
export function dynamicTenant(tenantId: string | number) {
  return request({ url: '/system/tenant/dynamic/' + tenantId, method: 'get' });
}

// 清除动态租户
export function dynamicClear() {
  return request({ url: '/system/tenant/dynamic/clear', method: 'get' });
}

// 同步租户套餐
export function syncTenantPackage(tenantId: string | number, packageId: string | number) {
  return request({
    url: '/system/tenant/syncTenantPackage',
    method: 'get',
    params: { tenantId, packageId }
  });
}

// 同步租户字典
export function syncTenantDict() {
  return request({ url: '/system/tenant/syncTenantDict', method: 'get' });
}

// 同步租户参数配置
export function syncTenantConfig() {
  return request({ url: '/system/tenant/syncTenantConfig', method: 'get' });
}
```

### 5.2 租户套餐 API

**文件位置：** `src/api/system/tenantPackage/index.ts`

```typescript
// 查询套餐列表
export function listTenantPackage(query: TenantPackageQuery) {
  return request({ url: '/system/tenant/package/list', method: 'get', params: query });
}

// 查询套餐下拉列表
export function selectTenantPackage() {
  return request({ url: '/system/tenant/package/selectList', method: 'get' });
}

// 新增套餐
export function addTenantPackage(data: TenantPackageForm) {
  return request({ url: '/system/tenant/package', method: 'post', data: data });
}

// 修改套餐
export function updateTenantPackage(data: TenantPackageForm) {
  return request({ url: '/system/tenant/package', method: 'put', data: data });
}

// 删除套餐
export function delTenantPackage(packageIds: string | number | Array<string | number>) {
  return request({ url: '/system/tenant/package/' + packageIds, method: 'delete' });
}
```

---

## 六、注意事项

1. **超管租户保护**：前端隐藏超管租户（000000）的删除和停用按钮
2. **密码加密**：管理员密码使用 `isEncrypt: true` 加密后传输
3. **套餐菜单**：套餐编辑时使用树形选择器选择菜单
4. **状态同步**：修改套餐菜单后提示是否同步到已关联租户
5. **数据权限**：仅超级管理员可见租户管理菜单
6. **同步功能**：同步字典和同步参数仅超级管理员（userId=1）可见
