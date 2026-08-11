# 014-缓存监控 - 技术方案 (plan.md)

**模块编号：** 014
**模块名称：** 缓存监控 (Cache Monitor)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10
**对应规格：** [spec.md](./spec.md)

---

## 一、技术上下文

### 1.1 运行时环境

| 项目 | 说明 |
|------|------|
| 运行平台 | 浏览器端 SPA（Vue 3 单页应用） |
| 构建工具 | Vite 8.1.5 + Rolldown |
| 开发环境 | Node.js >= 20.19.0, pnpm >= 10.0.0 |
| 后端 API | RuoYi-Vue-Plus v6.0.0, GET `/monitor/cache` |
| 外部依赖 | Redis 服务器（后端直连，前端不直接访问） |

### 1.2 关键依赖

| 依赖 | 版本 | 在本模块中的作用 |
|------|------|----------------|
| Vue 3 | 3.5.40 | Composition API + `<script setup name="Cache">` 语法 |
| TypeScript | ^6.0.3 | 类型定义与编译期检查 |
| Element Plus | 2.14.3 | el-row, el-col, el-card 布局组件 |
| ECharts | 5.x | 命令统计玫瑰饼图 + 内存消耗仪表盘 |
| Axios | 1.18.1 | HTTP 请求（通过 `@/utils/request` 封装） |

### 1.3 项目插件/工具

| 工具 | 作用 |
|------|------|
| `modal.loading()` / `modal.closeLoading()` | 全局 loading 遮罩控制（`src/plugins/modal.ts`） |

### 1.4 v6 相比 v5 关键变更

| 变更项 | v5 | v6 | 影响 |
|--------|-----|-----|------|
| 样式方案 | Tailwind CSS | UnoCSS (Wind3) | 原子类名变化（如 `p-2` 保持兼容） |
| API 函数 | 7 个函数（含 clear 系列） | 1 个函数（仅 getCache） | 移除缓存清理、键值浏览相关 API |
| 页面功能 | 含缓存键名列表、值查看、清理 | 仅只读监控仪表盘 | 页面大幅简化 |
| 代码检查 | ESLint | oxlint | 无业务影响 |
| 权限标识 | monitor:cache:list/query/clear | 仅 monitor:cache:list | 简化 |

---

## 二、宪法合规检查

| 宪法原则 | 状态 | 说明 |
|---------|------|------|
| 简单优于复杂 | ✅ | 单文件组件，一个 API 调用，两个 ECharts 图表，无过度抽象 |
| 约定优于配置 | ✅ | 遵循项目目录结构：`views/monitor/cache/` + `api/monitor/cache/` |
| TypeScript 优先 | ✅ | API 返回类型 `CacheVO` 明确定义，`ref<Partial<CacheVO>>` 类型标注 |
| Composition API 优先 | ✅ | `<script setup name="Cache" lang="ts">` 语法 |
| 安全优于便利 | ✅ | 只读监控，无写操作 |
| 权限驱动 | ✅ | 路由级 `monitor:cache:list` 权限标识 |
| 组件化设计 | ✅ | 使用 Element Plus 标准卡片布局 |

---

## 三、项目结构

### 3.1 文档

```text
specs/014-cache/
├── spec.md
├── plan.md
└── test-cases.md
```

### 3.2 源代码

```text
src/
├── views/monitor/cache/
│   └── index.vue          # 252 行，含 template + script + style
└── api/monitor/cache/
    ├── index.ts            # 12 行，getCache() 函数
    └── types.ts            # 7 行，CacheVO 接口定义
```

---

## 四、数据模型

### 4.1 核心 TypeScript 类型

```typescript
// src/api/monitor/cache/types.ts (完整内容)
export interface CacheVO {
  commandStats: Array<{ name: string; value: string }>;
  dbSize: number;
  info: { [key: string]: string };
}
```

### 4.2 前端内部状态

| 变量 | 类型 | 说明 |
|------|------|------|
| `cache` | `Ref<Partial<CacheVO>>` | 响应式缓存数据，初始为空对象 |
| `commandstats` | `Ref<HTMLElement>` | 命令统计图表 DOM 容器引用 |
| `usedmemory` | `Ref<HTMLElement>` | 内存信息图表 DOM 容器引用 |
| `commandstatsInstance` | `ECharts \| undefined` | 命令统计图表实例，用于 resize/dispose |
| `usedmemoryInstance` | `ECharts \| undefined` | 内存信息图表实例，用于 resize/dispose |

---

## 五、接口契约

### 5.1 API 函数

```typescript
// src/api/monitor/cache/index.ts (完整内容)
import type { AxiosPromise } from '@/utils/api-types';
import request from '@/utils/request';
import type { CacheVO } from './types';

// 查询缓存详细
export function getCache(): AxiosPromise<CacheVO> {
  return request({
    url: '/monitor/cache',
    method: 'get'
  });
}
```

### 5.2 响应数据结构

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "info": {
      "redis_version": "7.0.0",
      "redis_mode": "standalone",
      "tcp_port": "6379",
      "connected_clients": "10",
      "uptime_in_days": "30",
      "used_memory_human": "100M",
      "used_cpu_user_children": "0.50",
      "maxmemory_human": "1G",
      "aof_enabled": "0",
      "rdb_last_bgsave_status": "ok",
      "instantaneous_input_kbps": "100",
      "instantaneous_output_kbps": "50"
    },
    "dbSize": 1000,
    "commandStats": [
      { "name": "get", "value": "10000" },
      { "name": "set", "value": "5000" },
      { "name": "hget", "value": "3000" }
    ]
  }
}
```

---

## 六、组件架构

### 6.1 页面结构

```
┌──────────────────────────────────────────────────────────────┐
│  el-card: 缓存概览 (col-span-24)                               │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │ 12 格 info 表格 (8 列 x 3 行)                              │ │
│  │ redis_version │ redis_mode │ tcp_port │ connected_clients  │ │
│  │ uptime_in_days│ used_mem   │ used_cpu │ maxmemory          │ │
│  │ aof_enabled   │ rdb_status │ dbSize   │ network_iops       │ │
│  └──────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘

┌─────────────────────────────┬───────────────────────────────┐
│  el-card: 命令统计 (col-lg-12)│  el-card: 内存信息 (col-lg-12) │
│  ┌─────────────────────────┐│  ┌───────────────────────────┐│
│  │  ECharts 玫瑰饼图        ││  │  ECharts 仪表盘            ││
│  │  ref="commandstats"     ││  │  ref="usedmemory"         ││
│  │  height: 420px          ││  │  height: 420px            ││
│  └─────────────────────────┘│  └───────────────────────────┘│
└─────────────────────────────┴───────────────────────────────┘
```

### 6.2 数据流

```
onMounted()
  └─→ getList()
        ├─→ modal.loading("正在加载缓存监控数据，请稍候！")
        ├─→ getCache()  ──→  GET /monitor/cache
        │                    └─→ CacheVO { info, dbSize, commandStats }
        ├─→ disposeCharts()        // 销毁旧图表实例
        ├─→ echarts.init(ref, 'macarons')  // 初始化两个图表
        ├─→ chart.setOption(...)   // 设置玫瑰饼图 option
        ├─→ chart.setOption(...)   // 设置仪表盘 option
        └─→ modal.closeLoading()

onBeforeUnmount()
  ├─→ window.removeEventListener('resize', handleResize)
  └─→ disposeCharts()  // echartsInstance?.dispose()
```

### 6.3 ECharts 配置

**命令统计玫瑰饼图：**
```typescript
{
  tooltip: { trigger: 'item', formatter: '{a} <br/>{b} : {c} ({d}%)' },
  series: [{
    name: '命令',
    type: 'pie',
    roseType: 'radius',       // 玫瑰图模式
    radius: [15, 95],         // 内半径 15%，外半径 95%
    center: ['50%', '38%'],
    data: res.data.commandStats,
    animationEasing: 'cubicInOut',
    animationDuration: 1000
  }]
}
```

**内存消耗仪表盘：**
```typescript
{
  tooltip: { formatter: '{b} <br/>{a} : ' + cache.value.info.used_memory_human },
  series: [{
    name: '峰值',
    type: 'gauge',
    min: 0,
    max: 1000,
    detail: { formatter: cache.value.info.used_memory_human },
    data: [{
      value: parseFloat(cache.value.info.used_memory_human),
      name: '内存消耗'
    }]
  }]
}
```

---

## 七、样式方案

使用 **UnoCSS (Wind3)** 原子类 + **组件级 scoped SCSS**。

| 用途 | 方案 |
|------|------|
| 页面容器 | `p-2 app-container` 原子类 |
| 卡片间距 | `el-row :gutter="12"` + CSS `row-gap: 12px` |
| 表格边框 | 1px solid var(--app-surface-border), border-radius: 10px |
| 图表圆角 | border-radius: 10px, overflow: hidden |
| 卡片阴影 | el-card shadow="hover" |

---

## 八、实施状态

### 已完成

- [x] `src/api/monitor/cache/types.ts` — CacheVO 类型定义
- [x] `src/api/monitor/cache/index.ts` — getCache() API 封装
- [x] `src/views/monitor/cache/index.vue` — 缓存监控主页面
- [x] 路由注册（`monitor:cache:list` 权限标识）

### v6 简化项（已完成）

- [x] 移除 `listCacheName()` / `listCacheKey()` / `getCacheValue()` API
- [x] 移除 `clearCacheName()` / `clearCacheKey()` / `clearCacheAll()` API
- [x] 移除缓存键值浏览和缓存清理 UI
