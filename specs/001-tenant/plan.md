# 001-租户管理 - 实施计划

**模块编号：** 001  
**模块名称：** 租户管理  
**版本：** 5.5.3 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、实施目标

完成 plus-ui 项目中租户管理模块的前端开发和文档化，实现与 RuoYi-Vue-Plus 后端接口的完整对接。

---

## 二、实施范围

### 2.1 包含功能

- 租户列表查询（分页、多条件筛选）
- 新增租户（含管理员账号创建）
- 修改租户信息
- 删除租户（批量删除）
- 租户状态切换
- 租户套餐分配
- 动态切换租户（超管专用）
- 同步租户数据（字典、参数、套餐）
- 导出租户数据

### 2.2 不包含功能

- 租户套餐管理（独立模块 002-tenantPackage）
- 租户初始化逻辑（后端实现）
- 租户数据隔离（后端实现）

---

## 三、技术架构

### 3.1 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue | 3.x | 前端框架 |
| TypeScript | 5.x | 类型系统 |
| Element Plus | 2.x | UI 组件库 |
| Pinia | 2.x | 状态管理 |
| Axios | 1.x | HTTP 请求 |
| Vite | 5.x | 构建工具 |

### 3.2 目录结构

```
src/
├── api/
│   └── system/
│       ├── tenant/
│       │   ├── index.ts      # API 接口封装
│       │   └── types.ts      # 类型定义
│       └── tenantPackage/
│           ├── index.ts      # API 接口封装
│           └── types.ts      # 类型定义
└── views/
    └── system/
        ├── tenant/
        │   └── index.vue     # 租户管理页面
        └── tenantPackage/
            └── index.vue     # 套餐管理页面
```

### 3.3 组件设计

| 组件 | 说明 | 类型 |
|------|------|------|
| TenantList | 租户列表组件 | 页面组件 |
| TenantForm | 租户表单（弹窗） | 内嵌组件 |
| TenantSelect | 租户选择器 | 通用组件（可选） |

---

## 四、实施步骤

### 4.1 第一阶段：需求分析与设计（已完成）

- [x] 阅读 RuoYi-Vue-Plus 后端文档
- [x] 分析 plus-ui 现有代码结构
- [x] 确定功能范围和优先级
- [x] 设计数据模型和 API 接口
- [x] 编写 spec.md 规格文档

### 4.2 第二阶段：代码实现（进行中）

- [ ] 完善类型定义（types.ts）
- [ ] 完善 API 接口封装（index.ts）
- [ ] 实现租户列表页面
- [ ] 实现租户表单弹窗
- [ ] 实现状态切换功能
- [ ] 实现同步功能
- [ ] 实现导出功能

### 4.3 第三阶段：测试与优化

- [ ] 单元测试（Vitest）
- [ ] 集成测试（Playwright）
- [ ] 性能优化（懒加载、虚拟滚动）
- [ ] 代码审查

### 4.4 第四阶段：文档与交付

- [ ] 编写 API 文档
- [ ] 编写数据模型文档
- [ ] 编写页面清单文档
- [ ] 编写实施计划文档
- [ ] 编写任务清单文档

---

## 五、关键技术点

### 5.1 密码加密传输

```typescript
// 新增租户时密码加密
await addTenant({
  username: 'admin',
  password: 'admin123',  // 前端传输，后端加密
  // ...
});

// 请求头配置
headers: {
  isEncrypt: true,      // 启用加密
  repeatSubmit: false   // 防止重复提交
}
```

### 5.2 状态切换

```typescript
// 表格内状态开关
<el-switch 
  v-model="scope.row.status" 
  active-value="0" 
  inactive-value="1" 
  @change="handleStatusChange(scope.row)" 
/>

// 处理函数
const handleStatusChange = async (row: TenantVO) => {
  const text = row.status === '0' ? '启用' : '停用';
  try {
    await proxy?.$modal.confirm(`确认要"${text}""${row.companyName}"租户吗？`);
    await changeTenantStatus(row.id, row.tenantId, row.status);
    proxy?.$modal.msgSuccess(text + '成功');
  } catch {
    row.status = row.status === '0' ? '1' : '0';  // 恢复原状态
  }
};
```

### 5.3 动态切换租户（超管专用）

```typescript
// 仅超级管理员可见
<el-button v-if="userId === 1" type="success" @click="handleSyncTenantDict">
  同步租户字典
</el-button>

// 切换租户
const handleDynamicTenant = async (tenantId: string) => {
  await dynamicTenant(tenantId);
  proxy?.$modal.msgSuccess('切换成功');
  // 刷新页面或重新加载权限
  location.reload();
};
```

### 5.4 数据导出

```typescript
// 使用 proxy.download 方法
const handleExport = () => {
  proxy?.download(
    'system/tenant/export',
    { ...queryParams.value },
    `tenant_${new Date().getTime()}.xlsx`
  );
};
```

---

## 六、风险评估

### 6.1 技术风险

| 风险 | 影响 | 概率 | 应对措施 |
|------|------|------|---------|
| 后端接口变更 | 高 | 低 | 保持与后端沟通，及时更新接口 |
| 加密传输问题 | 中 | 中 | 提前测试加密功能 |
| 大数据量性能 | 中 | 中 | 使用虚拟滚动、分页加载 |

### 6.2 业务风险

| 风险 | 影响 | 概率 | 应对措施 |
|------|------|------|---------|
| 超管租户误操作 | 高 | 低 | 前端隐藏操作按钮，后端校验 |
| 租户数据泄露 | 高 | 低 | 严格的权限控制，数据脱敏 |
| 套餐配置错误 | 中 | 中 | 操作前二次确认 |

---

## 七、验收标准

### 7.1 功能验收

- [ ] 租户列表能正确显示和筛选
- [ ] 新增租户功能正常（含管理员账号）
- [ ] 修改租户功能正常
- [ ] 删除租户功能正常（含批量删除）
- [ ] 状态切换功能正常
- [ ] 同步功能正常（超管专用）
- [ ] 导出功能正常

### 7.2 质量验收

- [ ] 代码符合 TypeScript 规范
- [ ] 组件符合 Vue 3 组合式 API 规范
- [ ] 通过 ESLint 检查
- [ ] 通过 Prettier 格式化
- [ ] 无明显性能问题

### 7.3 文档验收

- [ ] spec.md 完整准确
- [ ] api.md 覆盖所有接口
- [ ] data-model.md 清晰完整
- [ ] pages.md 详细描述页面
- [ ] plan.md 实施计划合理
- [ ] tasks.md 任务清单明确

---

## 八、依赖关系

### 8.1 内部依赖

| 模块 | 依赖关系 | 说明 |
|------|---------|------|
| 002-user | 被依赖 | 租户包含用户 |
| 003-role | 被依赖 | 租户包含角色 |
| 004-dept | 被依赖 | 租户包含部门 |
| 006-menu | 被依赖 | 通过套餐关联菜单 |
| 002-tenantPackage | 强依赖 | 租户必须选择套餐 |

### 8.2 外部依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| RuoYi-Vue-Plus | 5.x | 后端 API |
| Element Plus | 2.x | UI 组件 |
| Sa-Token | 1.x | 权限认证（后端） |

---

## 九、里程碑

| 里程碑 | 预计完成时间 | 交付物 |
|--------|------------|--------|
| 需求分析完成 | 2026-03-17 | spec.md |
| 代码实现完成 | 2026-03-20 | 完整代码 |
| 测试完成 | 2026-03-22 | 测试报告 |
| 文档完成 | 2026-03-23 | 全套文档 |
| 模块交付 | 2026-03-24 | 可运行模块 |
