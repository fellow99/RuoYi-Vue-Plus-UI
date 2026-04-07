# 017-代码生成 - 实现计划

**模块编号：** 017  
**模块名称：** 代码生成  
**版本：** 5.5.3 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、实现目标

完成代码生成模块的前端实现，包括：
1. 代码生成列表页面及搜索功能
2. 数据库表导入功能
3. 代码生成配置编辑功能
4. 代码预览功能
5. 代码下载功能
6. 数据库同步功能

---

## 二、技术选型

### 2.1 前端框架

- **Vue 3** - 核心框架
- **TypeScript** - 类型支持
- **Element Plus** - UI 组件库
- **Vue Router** - 路由管理
- **Pinia** - 状态管理（可选）

### 2.2 工具库

- **Axios** - HTTP 请求
- **highlightjs** - 代码高亮
- **@vueuse/core** - 组合式 API 工具

### 2.3 代码规范

- ESLint + Prettier
- 组件命名：PascalCase
- 文件命名：kebab-case

---

## 三、实现策略

### 3.1 模块结构

```
src/
├── views/tool/gen/
│   ├── index.vue          # 主列表页
│   ├── importTable.vue    # 导入表弹窗
│   ├── editTable.vue      # 编辑表配置页
│   ├── basicInfoForm.vue  # 基本信息表单
│   └── genInfoForm.vue    # 生成信息表单
├── api/tool/gen/
│   ├── index.ts           # API 接口
│   └── types.ts           # 类型定义
└── router/
    └── index.ts           # 路由配置（已存在）
```

### 3.2 开发顺序

1. **API 层** - 定义接口和类型
2. **列表页** - 实现主列表和搜索
3. **导入功能** - 实现导入表弹窗
4. **编辑功能** - 实现配置编辑页
5. **预览功能** - 实现代码预览
6. **生成功能** - 实现代码下载

---

## 四、实现步骤

### 4.1 第一阶段：API 层（已完成）

**任务：**
- [x] 定义 API 接口函数
- [x] 定义 TypeScript 类型
- [x] 配置请求参数和响应类型

**输出：**
- `src/api/tool/gen/index.ts`
- `src/api/tool/gen/types.ts`

### 4.2 第二阶段：列表页（已完成）

**任务：**
- [x] 创建列表页面组件
- [x] 实现搜索表单
- [x] 实现数据表格
- [x] 实现分页功能
- [x] 实现批量操作

**输出：**
- `src/views/tool/gen/index.vue`

### 4.3 第三阶段：导入功能（已完成）

**任务：**
- [x] 创建导入表弹窗组件
- [x] 实现数据库表查询
- [x] 实现表选择功能
- [x] 实现导入接口调用

**输出：**
- `src/views/tool/gen/importTable.vue`

### 4.4 第四阶段：编辑功能（已完成）

**任务：**
- [x] 创建编辑表配置页面
- [x] 实现基本信息表单
- [x] 实现字段配置表格
- [x] 实现生成信息表单
- [x] 实现表单验证

**输出：**
- `src/views/tool/gen/editTable.vue`
- `src/views/tool/gen/basicInfoForm.vue`
- `src/views/tool/gen/genInfoForm.vue`

### 4.5 第五阶段：预览和下载（已完成）

**任务：**
- [x] 实现代码预览弹窗
- [x] 实现代码高亮显示
- [x] 实现代码复制功能
- [x] 实现 ZIP 下载功能

**输出：**
- 预览功能集成到 `index.vue`

### 4.6 第六阶段：同步功能（已完成）

**任务：**
- [x] 实现同步数据库接口调用
- [x] 实现确认对话框
- [x] 实现成功提示

**输出：**
- 同步功能集成到 `index.vue`

---

## 五、关键技术点

### 5.1 多数据源支持

**实现方式：**
- 使用 `el-select` 选择数据源
- 查询时传递 `dataName` 参数
- 动态加载数据源列表

**代码示例：**
```typescript
const getDataNameList = async () => {
  const res = await getDataNames()
  dataNameList.value = res.data
}
```

### 5.2 代码预览

**实现方式：**
- 使用 `el-dialog` 显示预览窗口
- 使用 `el-tabs` 切换不同文件
- 使用 `highlightjs` 高亮代码
- 使用 `v-copyText` 实现复制

**代码示例：**
```vue
<el-dialog v-model="dialog.visible" title="代码预览">
  <el-tabs v-model="preview.activeName">
    <el-tab-pane v-for="(value, key) in preview.data" :key="key" :label="getFileName(key)">
      <highlightjs :code="value" />
    </el-tab-pane>
  </el-tabs>
</el-dialog>
```

### 5.3 ZIP 下载

**实现方式：**
- 使用 `$download.zip` 工具方法
- 传递接口 URL 和文件名

**代码示例：**
```typescript
proxy?.$download.zip('/tool/gen/batchGenCode?tableIdStr=' + tbIds, 'ruoyi.zip')
```

### 5.4 字段配置表格

**实现方式：**
- 使用 `el-table` 展示字段列表
- 使用 `el-input`、`el-select` 等实现行内编辑
- 使用 `v-model` 绑定字段值

---

## 六、测试策略

### 6.1 功能测试

**测试场景：**
1. 列表查询 - 验证搜索、分页
2. 导入表 - 验证表选择、导入
3. 编辑配置 - 验证表单提交、验证
4. 代码预览 - 验证代码显示、复制
5. 代码下载 - 验证 ZIP 文件生成
6. 同步数据库 - 验证数据更新

### 6.2 兼容性测试

**测试浏览器：**
- Chrome（最新版）
- Firefox（最新版）
- Edge（最新版）
- Safari（最新版）

### 6.3 权限测试

**测试场景：**
1. 无权限用户 - 验证按钮隐藏
2. 部分权限用户 - 验证按钮禁用
3. 完全权限用户 - 验证所有功能可用

---

## 七、风险与应对

### 7.1 技术风险

| 风险 | 影响 | 应对措施 |
|------|------|---------|
| 代码预览性能 | 大文件加载慢 | 限制预览文件大小，懒加载 |
| ZIP 下载失败 | 网络问题 | 添加错误提示和重试机制 |
| 多数据源兼容 | 不同数据库差异 | 后端统一处理，前端通用适配 |

### 7.2 进度风险

| 风险 | 影响 | 应对措施 |
|------|------|---------|
| 需求变更 | 返工 | 保持与后端对齐，及时沟通 |
| 接口变更 | 联调延迟 | 使用 Mock 数据先行开发 |

---

## 八、验收标准

### 8.1 功能验收

- [ ] 列表查询功能正常
- [ ] 导入表功能正常
- [ ] 编辑配置功能正常
- [ ] 代码预览功能正常
- [ ] 代码下载功能正常
- [ ] 同步数据库功能正常

### 8.2 质量验收

- [ ] 代码符合 ESLint 规范
- [ ] TypeScript 类型完整
- [ ] 组件可复用性高
- [ ] 页面响应速度快
- [ ] 无明显 UI 问题

### 8.3 文档验收

- [ ] spec.md 完整
- [ ] api.md 完整
- [ ] data-model.md 完整
- [ ] pages.md 完整
- [ ] plan.md 完整
- [ ] tasks.md 完整

---

## 九、时间估算

| 阶段 | 工时 | 说明 |
|------|------|------|
| API 层 | 2h | 接口和类型定义 |
| 列表页 | 4h | 主列表和搜索 |
| 导入功能 | 3h | 导入表弹窗 |
| 编辑功能 | 6h | 配置编辑页 |
| 预览下载 | 3h | 预览和下载 |
| 测试优化 | 4h | 功能测试和优化 |
| **总计** | **22h** | 约 3 个工作日 |

---

**文档版本：** 1.0  
**创建日期：** 2026-03-17  
**审核状态：** 待审核
