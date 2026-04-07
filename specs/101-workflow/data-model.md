# 101-工作流管理 - 数据模型

**模块编号：** 101  
**模块名称：** 工作流管理  
**版本：** 5.5.3 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、核心数据表

### 1.1 流程分类表 (flw_category)

**表名：** `flw_category`  
**说明：** 存储流程定义分类信息

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| category_id | BIGINT | - | YES | - | 分类 ID（主键） |
| category_name | VARCHAR | 100 | YES | - | 分类名称 |
| category_code | VARCHAR | 50 | YES | - | 分类编码 |
| parent_id | BIGINT | - | NO | 0 | 父分类 ID |
| sort | INT | - | NO | 0 | 排序 |
| status | CHAR | 1 | NO | 0 | 状态（0 正常 1 停用） |
| remark | VARCHAR | 500 | NO | - | 备注 |
| create_by | VARCHAR | 64 | NO | - | 创建者 |
| create_time | DATETIME | - | NO | NULL | 创建时间 |
| update_by | VARCHAR | 64 | NO | - | 更新者 |
| update_time | DATETIME | - | NO | NULL | 更新时间 |
| tenant_id | VARCHAR | 20 | NO | - | 租户 ID |
| del_flag | CHAR | 1 | NO | 0 | 删除标志 |

**索引：**
- PRIMARY KEY (`category_id`)
- UNIQUE KEY `uk_category_code` (`category_code`)
- KEY `idx_parent_id` (`parent_id`)
- KEY `idx_status` (`status`)

---

### 1.2 流程定义表 (flw_definition)

**表名：** `flw_definition`  
**说明：** 存储流程定义信息

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| id | BIGINT | - | YES | - | 定义 ID（主键） |
| flow_name | VARCHAR | 255 | YES | - | 流程名称 |
| flow_code | VARCHAR | 255 | YES | - | 流程标识 |
| form_path | VARCHAR | 255 | NO | - | 表单路径 |
| form_custom | CHAR | 1 | NO | N | 是否自定义表单 |
| model_value | VARCHAR | 50 | NO | CLASSICS | 设计器模式 |
| ext | TEXT | - | NO | NULL | 扩展配置（JSON） |
| version | INT | - | YES | 1 | 版本号 |
| category_id | BIGINT | - | NO | NULL | 分类 ID |
| is_publish | INT | - | NO | 0 | 发布状态（0-未发布 1-已发布） |
| activity_status | INT | - | NO | 0 | 激活状态（0-挂起 1-激活） |
| create_by | VARCHAR | 64 | NO | - | 创建者 |
| create_time | DATETIME | - | NO | NULL | 创建时间 |
| update_by | VARCHAR | 64 | NO | - | 更新者 |
| update_time | DATETIME | - | NO | NULL | 更新时间 |
| tenant_id | VARCHAR | 20 | NO | - | 租户 ID |

**索引：**
- PRIMARY KEY (`id`)
- UNIQUE KEY `uk_flow_code_version` (`flow_code`, `version`)
- KEY `idx_category_id` (`category_id`)
- KEY `idx_is_publish` (`is_publish`)

---

### 1.3 流程实例表 (flw_instance)

**表名：** `flw_instance`  
**说明：** 存储流程实例信息

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| id | BIGINT | - | YES | - | 实例 ID（主键） |
| definition_id | BIGINT | - | YES | - | 流程定义 ID |
| business_id | BIGINT | - | YES | - | 业务 ID |
| title | VARCHAR | 255 | NO | - | 实例标题 |
| start_user_id | BIGINT | - | YES | - | 发起人 ID |
| start_user_name | VARCHAR | 100 | NO | - | 发起人姓名 |
| start_time | DATETIME | - | YES | - | 启动时间 |
| end_time | DATETIME | - | NO | NULL | 结束时间 |
| status | INT | - | NO | 0 | 状态（0-运行中 1-已结束 2-已取消） |
| variables | TEXT | - | NO | NULL | 流程变量（JSON） |
| create_time | DATETIME | - | NO | NULL | 创建时间 |
| tenant_id | VARCHAR | 20 | NO | - | 租户 ID |

**索引：**
- PRIMARY KEY (`id`)
- KEY `idx_definition_id` (`definition_id`)
- KEY `idx_business_id` (`business_id`)
- KEY `idx_start_user_id` (`start_user_id`)
- KEY `idx_status` (`status`)

---

### 1.4 流程任务表 (flw_task)

**表名：** `flw_task`  
**说明：** 存储流程任务信息

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| id | BIGINT | - | YES | - | 任务 ID（主键） |
| instance_id | BIGINT | - | YES | - | 流程实例 ID |
| definition_id | BIGINT | - | YES | - | 流程定义 ID |
| node_id | VARCHAR | 255 | YES | - | 节点 ID |
| node_name | VARCHAR | 255 | YES | - | 节点名称 |
| task_name | VARCHAR | 255 | NO | - | 任务名称 |
| assignee | BIGINT | - | NO | NULL | 处理人 ID |
| assignee_name | VARCHAR | 100 | NO | - | 处理人姓名 |
| candidate_users | TEXT | - | NO | NULL | 候选用户（JSON） |
| candidate_roles | TEXT | - | NO | NULL | 候选角色（JSON） |
| status | INT | - | NO | 0 | 状态（0-待办 1-已办 2-已取消） |
| priority | INT | - | NO | 0 | 优先级 |
| arrive_time | DATETIME | - | YES | - | 到达时间 |
| finish_time | DATETIME | - | NO | NULL | 完成时间 |
| comment | VARCHAR | 500 | NO | - | 办理意见 |
| create_time | DATETIME | - | NO | NULL | 创建时间 |
| tenant_id | VARCHAR | 20 | NO | - | 租户 ID |

**索引：**
- PRIMARY KEY (`id`)
- KEY `idx_instance_id` (`instance_id`)
- KEY `idx_assignee` (`assignee`)
- KEY `idx_status` (`status`)
- KEY `idx_arrive_time` (`arrive_time`)

---

### 1.5 流程历史任务表 (flw_his_task)

**表名：** `flw_his_task`  
**说明：** 存储流程历史任务信息

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| id | BIGINT | - | YES | - | 历史记录 ID（主键） |
| task_id | BIGINT | - | YES | - | 任务 ID |
| instance_id | BIGINT | - | YES | - | 流程实例 ID |
| node_name | VARCHAR | 255 | YES | - | 节点名称 |
| assignee | BIGINT | - | NO | NULL | 处理人 ID |
| assignee_name | VARCHAR | 100 | NO | - | 处理人姓名 |
| status | INT | - | NO | 0 | 状态 |
| comment | VARCHAR | 500 | NO | - | 办理意见 |
| arrive_time | DATETIME | - | YES | - | 到达时间 |
| finish_time | DATETIME | - | NO | NULL | 完成时间 |
| duration | BIGINT | - | NO | 0 | 耗时（毫秒） |
| tenant_id | VARCHAR | 20 | NO | - | 租户 ID |

**索引：**
- PRIMARY KEY (`id`)
- KEY `idx_task_id` (`task_id`)
- KEY `idx_instance_id` (`instance_id`)
- KEY `idx_assignee` (`assignee`)

---

### 1.6 流程 SPeL 表达式表 (flw_spel)

**表名：** `flw_spel`  
**说明：** 存储流程中使用的 SPeL 表达式

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| spel_id | BIGINT | - | YES | - | 表达式 ID（主键） |
| spel_name | VARCHAR | 100 | YES | - | 表达式名称 |
| spel_content | TEXT | - | YES | - | 表达式内容 |
| description | VARCHAR | 500 | NO | - | 描述 |
| create_by | VARCHAR | 64 | NO | - | 创建者 |
| create_time | DATETIME | - | NO | NULL | 创建时间 |
| tenant_id | VARCHAR | 20 | NO | - | 租户 ID |

**索引：**
- PRIMARY KEY (`spel_id`)
- KEY `idx_spel_name` (`spel_name`)

---

## 二、领域模型

### 2.1 FlwCategory（流程分类实体）

**类名：** `org.dromara.workflow.domain.FlwCategory`  
**父类：** `BaseEntity`  
**注解：** `@TableName("flw_category")`

**核心属性：**
- `categoryId`: Long - 分类 ID
- `categoryName`: String - 分类名称
- `categoryCode`: String - 分类编码
- `parentId`: Long - 父分类 ID
- `sort`: Integer - 排序
- `status`: String - 状态
- `children`: List<FlwCategory> - 子分类

---

### 2.2 FlwDefinition（流程定义实体）

**类名：** `org.dromara.workflow.domain.FlwDefinition`  
**父类：** `BaseEntity`  
**注解：** `@TableName("flw_definition")`

**核心属性：**
- `id`: Long - 定义 ID
- `flowName`: String - 流程名称
- `flowCode`: String - 流程标识
- `formPath`: String - 表单路径
- `formCustom`: String - 是否自定义表单
- `modelValue`: String - 设计器模式
- `ext`: String - 扩展配置
- `version`: Integer - 版本号
- `categoryId`: Long - 分类 ID
- `isPublish`: Integer - 发布状态
- `activityStatus`: Integer - 激活状态

---

### 2.3 FlwInstance（流程实例实体）

**类名：** `org.dromara.workflow.domain.FlwInstance`  
**父类：** `BaseEntity`  
**注解：** `@TableName("flw_instance")`

**核心属性：**
- `id`: Long - 实例 ID
- `definitionId`: Long - 流程定义 ID
- `businessId`: Long - 业务 ID
- `title`: String - 实例标题
- `startUserId`: Long - 发起人 ID
- `startUserName`: String - 发起人姓名
- `startTime`: Date - 启动时间
- `endTime`: Date - 结束时间
- `status`: Integer - 状态
- `variables`: String - 流程变量

---

### 2.4 FlwTask（流程任务实体）

**类名：** `org.dromara.workflow.domain.FlwTask`  
**父类：** `BaseEntity`  
**注解：** `@TableName("flw_task")`

**核心属性：**
- `id`: Long - 任务 ID
- `instanceId`: Long - 流程实例 ID
- `definitionId`: Long - 流程定义 ID
- `nodeId`: String - 节点 ID
- `nodeName`: String - 节点名称
- `taskName`: String - 任务名称
- `assignee`: Long - 处理人 ID
- `assigneeName`: String - 处理人姓名
- `status`: Integer - 状态
- `priority`: Integer - 优先级
- `arriveTime`: Date - 到达时间
- `finishTime`: Date - 完成时间
- `comment`: String - 办理意见

---

## 三、数据传输对象（前端）

### 3.1 流程定义

**FlowDefinitionQuery:**
```typescript
export interface FlowDefinitionQuery extends PageQuery {
  flowCode?: string;
  flowName?: string;
  category: string | number;
  isPublish?: number;
}
```

**FlowDefinitionVo:**
```typescript
export interface FlowDefinitionVo {
  id: string;
  flowName: string;
  flowCode: string;
  formPath: string;
  version: string;
  isPublish: number;
  activityStatus: number;
  categoryName?: string;
  createTime: Date;
  updateTime: Date;
}
```

**FlowDefinitionForm:**
```typescript
export interface FlowDefinitionForm {
  id?: string;
  flowName: string;
  flowCode: string;
  category: string;
  ext: string;
  formPath: string;
  formCustom: string;
  modelValue: string;
}
```

### 3.2 流程实例

**FlwInstanceQuery:**
```typescript
export interface FlwInstanceQuery extends PageQuery {
  definitionId?: string;
  businessId?: string;
  status?: number;
  beginTime?: string;
  endTime?: string;
}
```

**FlwInstanceVo:**
```typescript
export interface FlwInstanceVo {
  id: string;
  definitionId: string;
  processName: string;
  businessId: string;
  title: string;
  startUserId: string;
  startUserName: string;
  startTime: string;
  endTime?: string;
  status: number;
}
```

### 3.3 任务管理

**FlwTaskQuery:**
```typescript
export interface FlwTaskQuery extends PageQuery {
  processName?: string;
  taskName?: string;
  status?: number;
}
```

**FlwTaskVo:**
```typescript
export interface FlwTaskVo {
  taskId: string;
  instanceId: string;
  processName: string;
  taskName: string;
  nodeName: string;
  assignee: string;
  assigneeName: string;
  priority: number;
  arriveTime: string;
  finishTime?: string;
  comment?: string;
}
```

**CompleteTaskForm:**
```typescript
export interface CompleteTaskForm {
  taskId: string;
  comment: string;
  variables?: Record<string, any>;
}
```

---

## 四、数据关系

```
flw_category (1) ──→ (N) flw_definition
                          │
                          │ 1:N
                          ▼
                    flw_instance
                          │
                          │ 1:N
                          ▼
                      flw_task
                          │
                          │ 1:1
                          ▼
                    flw_his_task
```

---

## 五、数据流转

### 5.1 流程启动流程

```
用户发起 → 创建实例 → 生成任务 → 通知处理人
```

### 5.2 任务办理流程

```
用户办理 → 填写意见 → 更新任务 → 流转下一节点
```

### 5.3 流程结束流程

```
任务完成 → 无下一节点 → 更新实例状态 → 记录历史
```

---

**文档版本：** 1.0  
**创建日期：** 2026-03-17  
**审核状态：** 待审核
