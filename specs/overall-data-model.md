# 整体数据模型 (overall-data-model.md)

**项目：** RuoYi-Vue-Plus-UI（前端）  
**版本：** 6.0.0  
**技术栈：** Vue 3 + TypeScript + Element Plus + Pinia + Vite  
**最后更新：** 2026-08-10  

---

## 一、全局 API 类型

### 1.1 RuoYiAjaxResult<T> — API 响应包装

所有后端接口均返回若依标准 JSON 响应结构。前端 axios 拦截器统一解析为此类型：

```typescript
// 定义于 src/utils/api-types.ts
interface RuoYiAjaxResult<T = unknown> {
  code?: number;   // 响应码：200 成功，其他为业务错误码
  msg?: string;    // 响应消息
  data?: T;        // 响应数据（泛型）
}

// 所有 API 函数的返回类型均使用此 Promise 包装
type AxiosPromise<T = unknown> = Promise<RuoYiAjaxResult<T>>;
```

**使用示例：**
```typescript
const res = await loginApi(userInfo);                   // AxiosPromise<LoginResult>
const data = (res as RuoYiAjaxResult<LoginResult>).data; // 解包 token
const info = (res as RuoYiAjaxResult<UserInfo>).data;    // 解包用户信息
```

### 1.2 PageQuery — 分页查询参数基类

所有列表查询接口的查询参数继承此接口：

```typescript
// 定义于 src/types/global.d.ts（全局声明）
interface PageQuery {
  pageNum: number;   // 当前页码（从 1 开始）
  pageSize: number;  // 每页记录数
}
```

每个业务模块通过 `extends PageQuery` 扩展自身查询字段。例如：

```typescript
interface UserQuery extends PageQuery {
  userName?: string;
  status?: string;
  deptId?: string | number;
  // ... 各查询字段
}
```

### 1.3 PageResult<T> — 分页响应结构

分页查询接口的 `data` 字段类型：

```typescript
// 定义于 src/api/types.ts
interface PageResult<T = any> {
  total: number;  // 总记录数
  rows: T[];      // 当前页数据（泛型列表）
}
```

由后端统一返回，前端在表格组件中同时使用 `total`（分页组件）和 `rows`（表格数据）。

### 1.4 BaseEntity — 通用审计基类

所有核心实体（日志类除外）继承此全局接口：

```typescript
// 定义于 src/types/global.d.ts（全局声明）
interface BaseEntity {
  createBy?: any;     // 创建人
  createDept?: any;   // 创建部门
  createTime?: string; // 创建时间（ISO 字符串）
  updateBy?: any;     // 更新人
  updateTime?: any;   // 更新时间
}
```

### 1.5 其他全局类型

```typescript
// 字典数据选项（用于下拉框、标签等）
interface DictDataOption {
  label: string;       // 显示文本
  value: string;       // 字典值
  elTagType?: ElTagType;  // Element Plus Tag 类型
  elTagClass?: string;     // 自定义 CSS 类名
}

// 弹窗属性
interface DialogOption {
  title?: string;
  visible: boolean;
}

// 导入属性
interface ImportOption extends UploadOption {
  open: boolean;
  title: string;
  isUploading: boolean;
  updateSupport: number;
}

// 文件上传属性
interface UploadOption {
  headers: { [key: string]: any };
  url: string;
}

// 界面字段隐藏属性
interface FieldOption {
  key: number;
  label: string;
  visible: boolean;
  children?: Array<FieldOption>;
}
```

### 1.6 页面数据复合类型

```typescript
// 定义于 src/types/global.d.ts
interface PageData<T, D> {
  form: T;            // 表单数据
  queryParams: D;     // 查询参数
  rules: ElFormRules;  // 表单验证规则
}
```

---

## 二、认证与登录相关类型

### 2.1 LoginData — 登录请求

```typescript
// 定义于 src/api/types.ts
interface LoginData {
  username?: string;
  password?: string;
  rememberMe?: boolean;
  socialCode?: string;   // 第三方登录 code
  socialState?: string;   // 第三方登录 state
  source?: string;
  code?: string;          // 验证码
  uuid?: string;          // 验证码 UUID
  clientId: string;       // 客户端 ID
  grantType: string;      // 授权类型：password / social
}
```

### 2.2 LoginResult — 登录响应

```typescript
// 定义于 src/api/types.ts
interface LoginResult {
  access_token: string;   // Sa-Token 授权令牌
}
```

### 2.3 VerifyCodeResult — 验证码响应

```typescript
// 定义于 src/api/types.ts
interface VerifyCodeResult {
  captchaEnabled: boolean;  // 是否启用验证码
  uuid?: string;            // 验证码 UUID（用于提交时关联）
  img?: string;             // Base64 图片数据
}
```

### 2.4 RegisterForm — 注册表单

```typescript
// 定义于 src/api/types.ts
type RegisterForm = {
  username: string;
  password: string;
  confirmPassword?: string;
  code?: string;
  uuid?: string;
  userType?: string;
};
```

---

## 三、系统管理核心实体

### 3.1 User — 用户

> 对应后端表 `sys_user`。通过接口 `/system/user/getInfo` 获取当前用户信息。

#### 3.1.1 UserVO（用户视图对象）

```typescript
// 定义于 src/api/system/user/types.ts
interface UserVO extends BaseEntity {
  userId: string | number;     // 主键（后端雪花 ID）
  tenantId: string;             // 租户 ID
  deptId: number;               // 所属部门 ID
  userName: string;             // 登录账号（唯一）
  nickName: string;             // 用户昵称
  userType: string;             // 用户类型
  email: string;                // 邮箱
  phoneNumber: string;          // 手机号
  gender: string;               // 性别（0男/1女/2未知）
  avatar?: string | number;     // 头像 OSS ID
  avatarUrl?: string;           // 头像 URL
  status: string;               // 状态（0正常/1停用）
  delFlag: string;              // 删除标记
  loginIp: string;              // 最后登录 IP
  loginDate: string;            // 最后登录时间
  remark: string;               // 备注
  deptName: string;             // 部门名称（冗余）
  dept?: { deptName?: string }; // 详情接口可能返回嵌套部门
  roles: RoleVO[];              // 关联角色列表
  roleIds: any;                 // 角色 ID 列表
  postIds: any;                 // 岗位 ID 列表
  roleId: any;                  // 单一角色 ID
  admin: boolean;               // 是否为超级管理员
}
```

#### 3.1.2 UserInfo（当前登录用户信息）

```typescript
// 定义于 src/api/system/user/types.ts
interface UserInfo {
  user: UserVO;           // 用户基本信息
  roles: string[];        // 角色编码集合 → 路由权限判断
  permissions: string[];  // 权限编码集合 → 按钮权限判断
}
```

UserInfo 是登录后获取的核心数据，其 `roles` 和 `permissions` 直接写入 Pinia user store，驱动整个前端权限系统。

#### 3.1.3 UserInfoVO（用户详情编辑页）

```typescript
// 定义于 src/api/system/user/types.ts
interface UserInfoVO {
  user: UserVO;
  roles: RoleVO[];       // 全部角色（用于分配）
  roleIds: string[];     // 当前拥有的角色 ID
  posts: PostVO[];       // 全部岗位（用于分配）
  postIds: string[];     // 当前拥有的岗位 ID
  roleGroup: string;     // 角色组（逗号分隔的名称）
  postGroup: string;     // 岗位组（逗号分隔的名称）
}
```

#### 3.1.4 UserQuery（用户查询参数）

```typescript
interface UserQuery extends PageQuery {
  userName?: string;
  nickName?: string;
  phoneNumber?: string;
  status?: string;
  deptId?: string | number;
  roleId?: string | number;
  userIds?: string | number | (string | number)[] | undefined;
}
```

#### 3.1.5 UserForm（用户表单）

```typescript
interface UserForm {
  id?: string; userId?: string;
  deptId?: number;
  userName: string;       // 必填
  nickName?: string;
  password: string;       // 必填
  phoneNumber?: string;
  email?: string;
  gender?: string;
  status: string;
  remark?: string;
  avatar?: string | number;
  postIds: string[];      // 分配的岗位 ID 列表
  roleIds: string[];      // 分配的角色 ID 列表
}
```

#### 3.1.6 UserProfileForm（个人资料修改）

```typescript
interface UserProfileForm {
  nickName?: string;
  phoneNumber?: string;
  email?: string;
  gender?: string;
  avatar?: string | number;
}
```

#### 3.1.7 ResetPwdForm（密码重置）

```typescript
interface ResetPwdForm {
  oldPassword: string;
  newPassword: string;
  confirmPassword: string;
}
```

### 3.2 Role — 角色

> 对应后端表 `sys_role`。角色是权限分配的核心载体，关联菜单权限（路由+按钮）和数据权限（部门范围）。

#### 3.2.1 RoleVO（角色视图对象）

```typescript
// 定义于 src/api/system/role/types.ts
interface RoleVO extends BaseEntity {
  roleId: string | number;       // 主键
  roleName: string;              // 角色名称
  roleKey: string;               // 权限标识字符串（如 admin、common）
  roleSort: number;              // 排序
  dataScope: string;             // 数据范围（1全部/2自定义/3本部门/4本部门及以下/5仅本人）
  menuCheckStrictly: boolean;    // 菜单树是否父子联动
  deptCheckStrictly: boolean;    // 部门树是否父子联动
  status: string;                // 状态（0正常/1停用）
  delFlag: string;               // 删除标记
  remark?: any;
  flag: boolean;
  menuIds?: Array<string | number>;  // 已分配的菜单 ID 列表
  deptIds?: Array<string | number>;  // 已分配的部门 ID 列表（数据权限）
  admin: boolean;                     // 是否为超级管理员角色
}
```

#### 3.2.2 RoleQuery / RoleForm

```typescript
interface RoleQuery extends PageQuery {
  roleName: string;
  roleKey: string;
  status: string;
}

interface RoleForm {
  roleName: string;
  roleKey: string;
  roleSort: number;
  status: string;
  menuCheckStrictly: boolean;
  deptCheckStrictly: boolean;
  remark: string;
  dataScope?: string;
  roleId: string | undefined;
  menuIds: Array<string | number>;
  deptIds: Array<string | number>;
}
```

#### 3.2.3 DeptTreeOption / RoleDeptTree（部门树形结构）

```typescript
interface DeptTreeOption {
  id: string;
  label: string;
  parentId: string;
  weight: number;
  children?: DeptTreeOption[];
}

interface RoleDeptTree {
  checkedKeys: string[];       // 已选中的部门 ID
  depts: DeptTreeOption[];     // 部门树
}
```

### 3.3 Dept — 部门

> 对应后端表 `sys_dept`。自引用树形结构，通过 `parentId` 和 `ancestors` 字段构建。

#### 3.3.1 DeptVO（部门视图对象）

```typescript
// 定义于 src/api/system/dept/types.ts
interface DeptVO extends BaseEntity {
  id: number | string;         // 主键（兼容前端组件）
  parentName: string;          // 父部门名称
  parentId: number | string;   // 父部门 ID（0=顶级）
  children: DeptVO[];          // 子部门（树形递归）
  deptId: number | string;     // 部门 ID
  deptName: string;            // 部门名称
  deptCategory: string;        // 部门类型
  orderNum: number;            // 排序
  leader: string;              // 负责人
  phone: string;               // 联系电话
  email: string;               // 邮箱
  status: string;              // 状态（0正常/1停用）
  delFlag: string;             // 删除标记
  ancestors: string;           // 祖级列表（如 0,100,200）
  menuId: string | number;
}
```

#### 3.3.2 DeptTreeVO（部门树选项）

```typescript
interface DeptTreeVO extends BaseEntity {
  id: number | string;
  label: string;
  parentId: number | string;
  weight: number;
  children: DeptTreeVO[];
  disabled: boolean;           // 是否禁用选择
}
```

#### 3.3.3 DeptQuery / DeptForm

```typescript
interface DeptQuery extends PageQuery {
  deptName?: string;
  deptCategory?: string;
  status?: number;
}

interface DeptForm {
  parentName?: string;
  parentId?: number | string;
  children?: DeptForm[];
  deptId?: number | string;
  deptName?: string;
  deptCategory?: string;
  orderNum?: number;
  leader?: string;
  phone?: string;
  email?: string;
  status?: string;
  delFlag?: string;
  ancestors?: string;
}
```

### 3.4 Post — 岗位

> 对应后端表 `sys_post`。用户与岗位为多对多关系（关联表 `sys_user_post`）。

#### 3.4.1 PostVO（岗位视图对象）

```typescript
// 定义于 src/api/system/post/types.ts
interface PostVO extends BaseEntity {
  postId: number | string;     // 主键
  deptId: number | string;     // 所属部门 ID
  postCode: string;            // 岗位编码
  postName: string;            // 岗位名称
  postCategory: string;        // 岗位分类
  deptName: string;            // 部门名称
  postSort: number;            // 排序
  status: string;              // 状态（0正常/1停用）
  remark: string;              // 备注
}
```

#### 3.4.2 PostQuery / PostForm

```typescript
interface PostQuery extends PageQuery {
  deptId: number | string;
  belongDeptId: number | string;
  postCode: string;
  postName: string;
  postCategory: string;
  status: string;
}

interface PostForm {
  postId: number | string | undefined;
  deptId: number | string | undefined;
  postCode: string;
  postName: string;
  postCategory: string;
  postSort: number;
  status: string;
  remark: string;
}
```

### 3.5 Menu — 菜单/权限

> 对应后端表 `sys_menu`。自引用树形结构，是前端**路由生成**和**按钮权限控制**的数据源。

#### 3.5.1 MenuVO（菜单视图对象）

```typescript
// 定义于 src/api/system/menu/types.ts
interface MenuVO extends BaseEntity {
  parentName: string;               // 父菜单名称
  parentId: string | number;        // 父菜单 ID（0=顶级）
  children: MenuVO[];               // 子菜单（树形递归）
  menuId: string | number;          // 主键
  menuName: string;                 // 菜单名称
  orderNum: number;                 // 排序
  path: string;                     // 路由路径
  component: string;                // 组件路径（如 system/user/index）
  queryParam: string;               // 路由查询参数
  isFrame: string;                  // 是否外链（0否/1是）
  isCache: string;                  // 是否缓存（0不缓存/1缓存）
  menuType: MenuTypeEnum;           // 类型：M目录/C菜单/F按钮
  visible: string;                  // 是否可见（0隐藏/1显示）
  status: string;                   // 状态（0正常/1停用）
  icon: string;                     // 图标名称
  activeMenu: string;               // 激活的菜单路径
  ext: string;                      // 扩展属性（JSON）
  remark: string;                   // 备注
}
```

**menuType 枚举值（`MenuTypeEnum`）：**

| 值 | 含义 | 说明 |
|----|------|------|
| `M` | 目录 | 导航分组，无实际页面 |
| `C` | 菜单 | 对应一个 Vue 页面路由 |
| `F` | 按钮 | 页面内操作权限标识（通过 `perms` 字段控制） |

#### 3.5.2 MenuTreeOption / RoleMenuTree（菜单树选项）

```typescript
interface MenuTreeOption {
  id: string | number;
  label: string;
  parentId: string | number;
  weight: number;
  menuType?: MenuTypeEnum | string;
  visible?: string;
  status?: string;
  disabled?: boolean;
  children?: MenuTreeOption[];
}

interface RoleMenuTree {
  menus: MenuTreeOption[];              // 完整菜单树
  checkedKeys: Array<string | number>;  // 当前角色已拥有的菜单 ID
}
```

#### 3.5.3 RoleMenuButtonOption（角色菜单按钮分配）

```typescript
interface RoleMenuButtonOption {
  menuId: string | number;
  menuName: string;
  parentId: string | number;
  perms?: string;     // 权限标识（如 system:user:add）
  status?: string;
  disabled?: boolean;
}
```

#### 3.5.4 MenuQuery / MenuForm

```typescript
interface MenuQuery {
  keywords?: string;
  menuName?: string;
  status?: string;
}

interface MenuForm {
  parentName?: string;
  parentId?: string | number;
  children?: MenuForm[];
  menuId?: string | number;
  menuName: string;
  orderNum: number;
  path: string;
  component?: string;
  queryParam?: string;
  isFrame?: string;
  isCache?: string;
  menuType?: MenuTypeEnum;
  visible?: string;
  status?: string;
  icon?: string;
  activeMenu?: string;
  ext?: string;
  remark?: string;
  query?: string;
  perms?: string;       // 按钮权限标识
}
```

### 3.6 DictType / DictData — 字典

> 对应后端表 `sys_dict_type`（字典类型）和 `sys_dict_data`（字典数据）。前端通过 Pinia dictStore 缓存字典数据。

#### 3.6.1 DictTypeVO（字典类型）

```typescript
// 定义于 src/api/system/dict/type/types.ts
interface DictTypeVO extends BaseEntity {
  dictId: number | string;   // 主键
  dictName: string;          // 字典名称
  dictType: string;          // 字典类型（唯一标识，如 sys_user_sex）
  remark: string;            // 备注
}

interface DictTypeForm {
  dictId: number | string | undefined;
  dictName: string;
  dictType: string;
  remark: string;
}

interface DictTypeQuery extends PageQuery {
  dictName: string;
  dictType: string;
}
```

#### 3.6.2 DictDataVO（字典数据）

```typescript
// 定义于 src/api/system/dict/data/types.ts
interface DictDataVO extends BaseEntity {
  dictCode: string;          // 主键
  dictLabel: string;         // 字典标签（显示文本）
  dictValue: string;         // 字典键值
  cssClass: string;          // 样式属性
  listClass: ElTagType;      // Element Plus 标签类型（如 success / danger / info）
  dictSort: number;          // 排序
  remark: string;            // 备注
}

interface DictDataForm {
  dictType?: string;
  dictCode: string | undefined;
  dictLabel: string;
  dictValue: string;
  cssClass: string;
  listClass: ElTagType;
  dictSort: number;
  remark: string;
}

interface DictDataQuery extends PageQuery {
  dictName: string;
  dictType: string;
  dictLabel: string;
}
```

**前端缓存模型：** DictDataOption（全局类型，见 1.5 节）。存储在各 Pinia store 中的字典缓存是一个 `Map<string, DictDataOption[]>`，key 为 `dictType`。

### 3.7 Config — 参数配置

> 对应后端表 `sys_config`。系统动态配置的键值对。

```typescript
// 定义于 src/api/system/config/types.ts
interface ConfigVO extends BaseEntity {
  configId: number | string;   // 主键
  configName: string;          // 参数名称
  configKey: string;           // 参数键名（唯一）
  configValue: string;         // 参数键值
  configType: string;          // 系统内置（Y是/N否）
  remark: string;
}

interface ConfigForm {
  configId: number | string | undefined;
  configName: string;
  configKey: string;
  configValue: string;
  configType: string;
  remark: string;
}

interface ConfigQuery extends PageQuery {
  configName: string;
  configKey: string;
  configType: string;
}
```

### 3.8 Notice — 通知公告

> 对应后端表 `sys_notice`。

```typescript
// 定义于 src/api/system/notice/types.ts
interface NoticeVO extends BaseEntity {
  noticeId: number;            // 主键
  noticeTitle: string;         // 公告标题
  noticeType: string;          // 公告类型（1通知/2公告）
  noticeContent: string;       // 公告内容（支持富文本 HTML）
  status: string;              // 状态（0正常/1关闭）
  remark: string;
  createByName: string;        // 创建人名称
}

interface NoticeQuery extends PageQuery {
  noticeTitle: string;
  createByName: string;
  status: string;
  noticeType: string;
}

interface NoticeForm {
  noticeId: number | string | undefined;
  noticeTitle: string;
  noticeType: string;
  noticeContent: string;
  status: string;
  remark: string;
  createByName: string;
}
```

---

## 四、客户端与消息相关类型

### 4.1 Client — 多客户端

> 对应后端表 `sys_client`。支持多终端（PC / App / 小程序等）独立认证配置。

```typescript
// 定义于 src/api/system/client/types.ts
interface ClientVO {
  id: string | number;           // 主键
  clientId: string;              // 客户端 ID（唯一标识）
  clientKey: string;             // 客户端密钥标识
  clientSecret: string;          // 客户端密钥
  grantTypeList: string[];       // 授权类型列表（password/social/refresh_token 等）
  deviceType: string;            // 设备类型（pc/app/miniapp 等）
  accessPath?: string;           // 允许访问路径
  accessPathList?: string[];     // 允许访问路径列表
  ipWhitelist?: string;          // IP 白名单
  ipWhitelistList?: string[];    // IP 白名单列表
  activeTimeout: number;         // Token 活跃超时时间（秒，-1=永不过期）
  timeout: number;               // Token 固定超时时间（秒，-1=永不过期）
  status: string;                // 状态（0正常/1停用）
}

interface ClientForm extends BaseEntity {
  id?: string | number;
  clientId?: string | number;
  clientKey?: string;
  clientSecret?: string;
  grantTypeList?: string[];
  deviceType?: string;
  accessPath?: string;
  accessPathList?: string[];
  ipWhitelist?: string;
  ipWhitelistList?: string[];
  activeTimeout?: number;
  timeout?: number;
  status?: string;
}

interface ClientQuery extends PageQuery {
  clientId?: string | number;
  clientKey?: string;
  clientSecret?: string;
  grantType?: string;
  deviceType?: string;
  accessPath?: string;
  ipWhitelist?: string;
  activeTimeout?: number;
  timeout?: number;
  status?: string;
}
```

### 4.2 Message — 消息中心

> 对应后端表 `sys_message`。WebSocket / SSE 推送的消息实体。

```typescript
// 定义于 src/store/modules/notice.ts（前端本地类型）
interface NoticeItem {
  messageId?: string | number;   // 消息 ID
  title?: string;                // 消息标题
  category?: string;             // 消息分类
  type?: string;                 // 消息类型
  source?: string;               // 消息来源
  read: boolean;                 // 是否已读
  message: string;               // 消息正文
  content?: string;              // 消息内容（富文本）
  data?: Record<string, any> | null;  // 附加数据
  path?: string;                 // 详情页跳转路径
  timestamp?: number;            // 时间戳（用于排序）
  time: string;                  // 显示时间
}
```

---

## 五、文件管理相关类型

### 5.1 OssVO — 文件记录

> 对应后端表 `sys_oss`。

```typescript
// 定义于 src/api/system/oss/types.ts
interface OssVO extends BaseEntity {
  ossId: string | number;      // 主键
  fileName: string;            // 存储文件名
  originalName: string;        // 原始文件名
  fileSuffix: string;          // 文件后缀
  url: string;                 // 文件访问 URL
  createByName: string;        // 上传人
  service: string;             // 存储服务标识
}

interface SysOssExt {
  bizType?: string;            // 业务类型
  fileSize?: number;           // 文件大小（字节）
  contentType?: string;        // MIME 类型
  source?: string;             // 来源
  uploadIp?: string;           // 上传 IP
  remark?: string;
  tags?: string[];             // 标签
  refId?: string;              // 关联业务 ID
  refType?: string;            // 关联业务类型
  isTemp?: boolean;            // 是否为临时文件
  md5?: string;                // 文件 MD5
}

interface OssQuery extends PageQuery {
  fileName: string;
  originalName: string;
  fileSuffix: string;
  createTime: string;
  service: string;
  orderByColumn: string;
  isAsc: string;
}

interface OssUploadVO {
  url: string;
  fileName: string;
  ossId: string;
}
```

---

## 六、系统监控相关类型

### 6.1 OperLog — 操作日志

> 对应后端表 `sys_oper_log`。通过 AOP 切面异步记录。

```typescript
// 定义于 src/api/monitor/operlog/types.ts
interface OperLogVO extends BaseEntity {
  operId: string | number;       // 主键
  tenantId: string;              // 租户 ID
  title: string;                 // 操作模块
  businessType: number;          // 业务类型（0其它/1新增/2修改/3删除/4授权/5导出/6导入/7强退/8清空）
  businessTypes: number[] | undefined;
  method: string;                // 请求方法全限定名
  requestMethod: string;         // HTTP 方法（GET/POST/PUT/DELETE）
  operatorType: number;          // 操作人类别（0其它/1后台用户/2手机端用户）
  operName: string;              // 操作人员
  userId: string | number;
  deptId: string | number;
  deptName: string;              // 部门名称
  clientKey: string;             // 客户端标识
  deviceType: string;            // 设备类型
  browser: string;               // 浏览器类型
  os: string;                    // 操作系统
  operUrl: string;               // 请求 URL
  operIp: string;                // 操作 IP
  operLocation: string;          // 操作地点
  operParam: string;             // 请求参数（JSON 字符串）
  jsonResult: string;            // 响应结果（JSON 字符串）
  status: number;                // 操作状态（0正常/1异常）
  errorMsg: string;              // 错误信息
  operTime: string;              // 操作时间
  costTime: number;              // 耗时（毫秒）
}

interface OperLogQuery extends PageQuery {
  operIp: string;
  title: string;
  operName: string;
  userId: string;
  deptId: string;
  clientKey: string;
  deviceType: string;
  browser: string;
  os: string;
  businessType: string;
  status: string;
  orderByColumn: string;
  isAsc: string;
}
```

### 6.2 LoginLog — 登录日志

> 对应后端表 `sys_login_info`。

```typescript
// 定义于 src/api/monitor/loginInfo/types.ts
interface LoginInfoVO {
  infoId: string | number;       // 主键
  tenantId: string | number;     // 租户 ID
  userName: string;              // 登录账号
  status: string;                // 登录状态（0成功/1失败）
  ipaddr: string;                // 登录 IP
  loginLocation: string;         // 登录地点
  browser: string;               // 浏览器
  os: string;                    // 操作系统
  msg: string;                   // 提示消息
  loginTime: string;             // 登录时间
}

interface LoginInfoQuery extends PageQuery {
  ipaddr: string;
  userName: string;
  status: string;
  orderByColumn: string;
  isAsc: string;
}
```

### 6.3 OnlineUser — 在线用户

> Redis 缓存的在线用户信息（非数据库表）。Key 为 `CacheNames.ONLINE_TOKEN_KEY + token`。

```typescript
// 定义于 src/api/monitor/online/types.ts
interface OnlineVO extends BaseEntity {
  tokenId: string;              // 会话 Token ID
  deptName: string;             // 所属部门
  userName: string;             // 登录账号
  ipaddr: string;               // 登录 IP
  loginLocation: string;        // 登录地点
  browser: string;              // 浏览器
  os: string;                   // 操作系统
  loginTime: number;            // 登录时间（时间戳）
}

interface OnlineQuery extends PageQuery {
  ipaddr: string;
  userName: string;
}
```

---

## 七、系统工具相关类型

### 7.1 Gen — 代码生成

> 对应后端表 `gen_table`（表信息）和 `gen_table_column`（列信息）。

#### 7.1.1 TableVO（代码生成表）

```typescript
// 定义于 src/api/tool/gen/types.ts
interface TableVO extends BaseEntity {
  createDept: number | string;
  tableId: string | number;        // 主键
  dataName: string;                // 数据源名称
  tableName: string;               // 数据库表名
  tableComment: string;            // 表注释
  className: string;               // 实体类名（驼峰）
  tplCategory: string;             // 模板分类（crud/tree）
  frontendType: string;            // 前端模板类型
  packageName: string;             // 包名
  moduleName: string;              // 模块名
  businessName: string;            // 业务名
  functionName: string;            // 功能名
  functionAuthor: string;          // 作者
  pkColumn?: any;                  // 主键列信息
  columns?: any;                   // 列信息列表
  options?: any;                   // 其它生成选项（JSON）
  remark?: any;
  treeCode?: any;                  // 树编码字段
  treeParentCode?: any;            // 树父编码字段
  treeName?: any;                  // 树名称字段
  menuIds?: any;
  parentMenuId?: any;
  parentMenuName?: any;
  enableExport?: boolean;          // 是否启用导出
  enableStatus?: boolean;          // 是否启用状态
  statusField?: string;            // 状态字段名
  enableUnique?: boolean;          // 是否启用唯一校验
  uniqueFields?: string[];         // 唯一字段列表
  enableSort?: boolean;            // 是否启用排序
  sortField?: string;              // 排序字段
  treeRootValue?: string;          // 树根节点值
  treeAncestorsField?: string;     // 树祖级字段
  treeOrderField?: string;         // 树排序字段
  tree: boolean;                   // 是否为树表
  crud: boolean;                   // 是否为 CRUD 表
}
```

#### 7.1.2 DbColumnVO（列信息）

```typescript
interface DbColumnVO extends BaseEntity {
  columnId?: any;
  tableId?: any;
  columnName?: any;         // 数据库列名
  columnComment?: any;      // 列注释
  columnType?: any;         // 数据库列类型
  javaType?: any;           // Java 类型
  javaField?: any;          // Java 字段名（驼峰）
  isPk?: any;               // 是否主键（1是）
  isIncrement?: any;        // 是否自增（1是）
  isRequired?: any;         // 是否必填（1是）
  isInsert?: any;           // 是否插入字段（1是）
  isEdit?: any;             // 是否编辑字段（1是）
  isList?: any;             // 是否列表字段（1是）
  isQuery?: any;            // 是否查询字段（1是）
  queryType?: any;          // 查询方式（等于/不等于/大于/小于/范围/LIKE）
  htmlType?: any;           // 显示类型（文本框/文本域/下拉框/单选框/复选框/日期控件）
  dictType?: any;           // 字典类型
  sort?: any;               // 排序
  increment: boolean;
  capJavaField?: any;       // 首字母大写 Java 字段名
  usableColumn: boolean;    // 是否可用列
  superColumn: boolean;     // 是否为基类字段
  list: boolean;            // 列表展示
  pk: boolean;              // 主键
  insert: boolean;          // 插入
  edit: boolean;            // 编辑
  query: boolean;           // 查询
  required: boolean;        // 必填
}
```

#### 7.1.3 DbTableVO / GenTableDetailPayload（表详情）

```typescript
interface DbTableVO {
  /* 字段同 TableVO */
  columns: DbColumnVO[];    // 列信息列表（必含）
}

// 代码生成表详情接口的 data 结构
interface GenTableDetailPayload {
  info: DbTableVO;          // 表信息
  rows: DbColumnVO[];       // 列列表
}
```

---

## 八、工作流相关类型

### 8.1 FlowDefinition — 流程定义

> 对应 Warm-Flow 工作流引擎的流程定义。

```typescript
// 定义于 src/api/workflow/definition/types.ts
interface FlowDefinitionVo {
  id: string;
  flowName: string;          // 流程名称
  flowCode: string;          // 流程编码（唯一）
  formPath: string;          // 表单路径
  version: string;           // 版本号
  isPublish: number;         // 是否发布（0未发布/1已发布）
  activityStatus: number;    // 流程激活状态
  createTime: Date;
  updateTime: Date;
}

interface FlowDefinitionForm {
  id: string;
  flowName: string;
  flowCode: string;
  category: string;          // 流程分类
  ext: string;               // 扩展属性（JSON）
  formPath: string;          // 业务表单路径
  formCustom: string;        // 自定义表单路径
  modelValue: string;        // 流程设计器模型数据（JSON）
}

interface FlowDefinitionQuery extends PageQuery {
  flowCode?: string;
  flowName?: string;
  category: string | number;
  isPublish?: number;
}

interface definitionXmlVO {
  xml: string[];             // 流程定义 XML（逐行）
  xmlStr: string;            // 完整 XML 字符串
}
```

### 8.2 FlowInstance — 流程实例

```typescript
// 定义于 src/api/workflow/instance/types.ts
interface FlowInstanceVO extends BaseEntity {
  id: string | number;           // 主键
  definitionId: string;          // 流程定义 ID
  flowName: string;              // 流程名称
  flowCode: string;              // 流程编码
  version: string;               // 版本号
  businessId: string;            // 业务 ID（关联业务数据）
  activityStatus: number;        // 流程状态
  tenantId: string;
  createTime: string;
  createBy: string;
  flowStatus: string;            // 流程状态编码
  flowStatusName: string;        // 流程状态名称
  flowTaskList: FlowTaskVO[];    // 当前流程的任务列表
  businessCode: string;          // 业务编码
  businessTitle: string;         // 业务标题
}

interface FlowInstanceQuery extends PageQuery {
  category?: string | number;
  nodeName?: string;
  flowCode?: string;
  flowName?: string;
  createByIds?: Array<string | number>;
  businessId?: string;
}
```

### 8.3 FlowTask / TaskOperation — 流程任务

```typescript
// 定义于 src/api/workflow/task/types.ts
interface FlowTaskVO {
  id: string | number;
  createTime?: Date;
  updateTime?: Date;
  tenantId?: string;
  definitionId?: string;
  instanceId: string;            // 流程实例 ID
  flowName: string;
  businessId: string;
  nodeCode: string;              // 节点编码
  nodeName: string;              // 节点名称
  flowCode: string;
  flowStatus: string;            // 流程状态
  formCustom: string;            // 自定义表单路径
  formPath: string;              // 业务表单路径
  nodeType: number;              // 节点类型
  nodeRatio: string | number;    // 节点完成比例
  version?: string;
  applyNode?: boolean;           // 是否为发起节点
  buttonList?: ButtonList[];     // 可用操作按钮列表
  copyList?: FlowCopyVo[];       // 抄送人列表
  varList?: Map<string, string>; // 流程变量
  businessCode: string;
  businessTitle: string;
}

interface ButtonList {
  code: string;                  // 按钮编码（agree/reject/delegate/transfer/addSign 等）
  show: boolean;                 // 是否显示
}

interface FlowCopyVo {
  userId: string | number;       // 抄送人 ID
  nickName: string;              // 抄送人昵称
}

interface ParticipantVo {
  groupIds?: string[] | number[];   // 候选组 ID
  candidate: string[] | number[];   // 候选人 ID
  candidateName: string[];          // 候选人名称
  claim: boolean;                   // 是否需要签收
}

interface TaskOperationBo {
  userId?: string;               // 委派/转办人 ID
  userIds?: string[];            // 加签/减签人 ID 列表
  taskId: string | number;       // 任务 ID（必填）
  messageType?: string[];        // 消息类型
  message?: string;              // 审批意见
}

interface TaskQuery extends PageQuery {
  nodeName?: string;
  flowCode?: string;
  flowName?: string;
  createByIds?: Array<string | number>;
}
```

### 8.4 Category — 流程分类

```typescript
// 定义于 src/api/workflow/category/types.ts
interface CategoryVO {
  categoryId: string | number;   // 分类 ID
  parentId: string | number;     // 父分类 ID
  categoryName: string;          // 分类名称
  orderNum: number;              // 排序
  createTime: string;
  children: CategoryVO[];        // 子分类（树形递归）
}

interface CategoryTreeVO {
  id: number | string;
  label: string;
  parentId: number | string;
  weight: number;
  children: CategoryTreeVO[];
}

interface CategoryForm extends BaseEntity {
  categoryId?: string | number;
  categoryName?: string;
  parentId?: string | number;
  orderNum?: number;
}

interface CategoryQuery {
  categoryName?: string;
}
```

### 8.5 Spel — Spring EL 表达式

```typescript
// 定义于 src/api/workflow/spel/types.ts
interface SpelVO {
  id: string | number;
  componentName: string;         // 组件名称
  methodName: string;            // 方法名
  methodParams: string;          // 参数（JSON 字符串）
  viewSpel: string;              // 预览 SPEL 表达式
  status: string;                // 状态（0正常/1停用）
  remark?: string;
}

interface SpelForm extends BaseEntity {
  id?: string | number;
  componentName?: string;
  methodName?: string;
  methodParams?: string;
  viewSpel?: string;
  status?: string;
  remark?: string;
}

interface SpelQuery extends PageQuery {
  componentName?: string;
  methodName?: string;
  methodParams?: string;
  viewSpel?: string;
  status?: string;
  params?: any;
}
```

---

## 九、核心实体关系图

### 9.1 用户权限关系

```
UserVO (sys_user)
    │
    ├── 属于 → DeptVO (多对一, deptId)
    ├── 拥有 → PostVO (多对多, 关联表 sys_user_post → postIds)
    ├── 拥有 → RoleVO (多对多, 关联表 sys_user_role → roleIds)
    │              │
    │              ├── 分配 → MenuVO (多对多, 关联表 sys_role_menu → menuIds)
    │              └── 可见 → DeptVO (多对多, 关联表 sys_role_dept → deptIds)
    └── 登录后 → UserInfo
                   ├── roles: string[]        → 角色编码集合，驱动路由权限
                   └── permissions: string[]  → 权限编码集合，驱动按钮权限
```

### 9.2 菜单与路由生成

```
MenuVO (sys_menu, 自引用树形结构)
    │
    └── filterAsyncRouter() 转换
         ├── menuType='M' → 导航目录
         ├── menuType='C' → Vue Route（path + component 动态加载）
         └── menuType='F' → 按钮权限（perms 字段，通过 v-hasPermi 指令控制）
              │
              └── 最终输出: RouteRecordRaw[] → addRoute() 注册到 Vue Router
```

### 9.3 字典与前端缓存

```
DictTypeVO (sys_dict_type)
    1 : N  →  DictDataVO (sys_dict_data)
                │
                └── 前端缓存为 Map<string, DictDataOption[]>
                     key = dictType（如 sys_user_sex）
                     value = [{ label: '男', value: '0', elTagType: '' }, ...]
```

### 9.4 部门自引用树

```
DeptVO (sys_dept)
    │
    └── parentId + ancestors  → 自引用树形结构
         └── 前端通过 DeptTreeOption / DeptTreeVO 构建 Treeselect 组件数据
```

### 9.5 工作流关系

```
CategoryVO (分类树)
    └── FlowDefinitionVo (流程定义, 1:N 版本)
         └── FlowInstanceVO (流程实例, 1:N)
              └── FlowTaskVO (流程任务, N:1 节点)
                   ├── ButtonList[] (可用操作)
                   ├── FlowCopyVo[] (抄送列表)
                   └── ParticipantVo (参与者/候选人)
```

---

## 十、Pinia Store 状态模型

### 10.1 useUserStore — 用户状态

```typescript
// src/store/modules/user.ts
{
  token: Ref<string>;               // Sa-Token 令牌（持久化到 Cookie）
  name: Ref<string>;                // 用户名（userName）
  nickname: Ref<string>;            // 用户昵称（nickName）
  userId: Ref<string | number>;     // 用户 ID
  avatar: Ref<string>;              // 头像 URL（默认兜底为 defAva）
  roles: Ref<string[]>;             // 角色编码集合 → 路由权限判断
  permissions: Ref<string[]>;       // 权限编码集合 → 按钮权限判断
}
```

**数据流：**
1. `login() → setToken() → token.value`
2. `getInfo() → GET /system/user/getInfo → roles[] + permissions[]`
3. `logout() → 清空所有字段 + removeToken()`

### 10.2 usePermissionStore — 路由权限状态

```typescript
// src/store/modules/permission.ts
{
  routes: Ref<RouteRecordRaw[]>;        // 完整路由（constantRoutes + 动态路由）
  addRoutes: Ref<RouteRecordRaw[]>;     // 动态添加的路由
  defaultRoutes: Ref<RouteRecordRaw[]>; // 默认路由（仅动态部分）
  topbarRouters: Ref<RouteRecordRaw[]>; // 顶部导航路由
  sidebarRouters: Ref<RouteRecordRaw[]>;// 侧边栏路由
}
```

**路由生成流程：**
```
getRouters() → 后端返回菜单树 (MenuVO[])
    ↓
filterAsyncRouter(data, ...)
    ├── 递归遍历菜单树
    ├── Layout / ParentView / InnerLink 特殊组件处理
    ├── loadView(component, name) → 动态 import 对应 .vue 文件
    └── 去除空 children
    ↓
filterDynamicRoutes(dynamicRoutes) → 本地动态路由权限过滤
    ├── auth.hasPermiOr() → 按 permissions 过滤
    └── auth.hasRoleOr()   → 按 roles 过滤
    ↓
setRoutes(rewriteRoutes) → routes = constantRoutes.concat(rewriteRoutes)
setSidebarRouters(sidebarRoutes) → 侧边栏展示
setTopbarRoutes(defaultRoutes)   → 顶部导航展示
```

### 10.3 useAppStore — 应用布局状态

```typescript
// src/store/modules/app.ts
{
  sidebar: {
    opened: boolean;            // 侧边栏展开状态（持久化 localStorage）
    withoutAnimation: boolean;  // 是否禁用动画
    hide: boolean;              // 是否隐藏侧边栏
  };
  device: Ref<string>;          // 设备类型：'desktop' | 'mobile'
  size: Ref<'large' | 'default' | 'small'>;  // 组件尺寸（持久化）
  language: Ref<string>;        // 语言：'zh_CN' | 'en_US'（持久化）
  locale: ComputedRef;          // Element Plus locale 对象（计算属性）
}
```

### 10.4 useSettingsStore — 系统设置状态

```typescript
// src/store/modules/settings.ts
{
  title: Ref<string>;              // 网页标题（从 vite env 读取）
  theme: Ref<string>;              // 主题色（默认 #409EFF，持久化）
  sideTheme: Ref<string>;          // 侧边栏主题：'theme-dark' | 'theme-light'
  showSettings: Ref<boolean>;      // 是否显示设置面板（默认 true）
  tagsView: Ref<boolean>;          // 是否显示标签页导航（持久化）
  tagsViewPersist: Ref<boolean>;   // 是否持久化标签页
  tagsIcon: Ref<boolean>;          // 是否显示标签页图标
  fixedHeader: Ref<boolean>;       // 是否固定头部
  sidebarLogo: Ref<boolean>;       // 是否显示侧边栏 Logo
  dynamicTitle: Ref<boolean>;      // 是否启用动态标题
  animationEnable: Ref<boolean>;   // 是否启用页面过渡动画
  dark: Ref<boolean>;              // 是否暗黑模式
  navType: Ref<NavTypeEnum>;       // 导航布局类型：LEFT / TOP / MIX
  radiusBase: Ref<number>;         // 页面圆角大小（默认 14）
  fullHeightTable: Ref<boolean>;   // 表格全高内部滚动（默认 true）
}
```

### 10.5 useDictStore — 字典缓存状态

```typescript
// src/store/modules/dict.ts
{
  dict: Ref<Map<string, DictDataOption[]>>;  // 字典缓存 Map
}

// 操作方法
getDict(key)    → DictDataOption[]   // 按 dictType 获取字典
setDict(key, val) → boolean          // 设置字典缓存
removeDict(key) → boolean           // 删除字典缓存
cleanDict()                           // 清空全部缓存
```

### 10.6 useTagsViewStore — 标签页状态

```typescript
// src/store/modules/tagsView.ts
{
  visitedViews: Ref<TagView[]>;    // 已访问的页面标签列表
  cachedViews: Ref<string[]>;      // 已缓存的组件名称列表（KeepAlive include）
  iframeViews: Ref<TagView[]>;     // iframe 页面标签列表
}

type TagView = RouteLocationNormalized & {
  title?: string;
};

type PersistedTagView = {
  path: string;
  fullPath?: string;
  name?: string | symbol | null;
  title?: string;
  query?: LocationQuery;
  meta?: RouteMeta;
};
```

**标签页操作：** addView / delView / delAllViews / delOthersViews / delRightTags / delLeftTags / addAffixView

**持久化机制：** 当 `settingsStore.tagsViewPersist === true` 时，`visitedViews` 序列化到 `localStorage`（key: `tags-view-visited`），过滤掉 `affix` 标签。页面刷新后通过 `loadPersistedViews()` 恢复。

### 10.7 useNoticeStore — 消息通知状态

```typescript
// src/store/modules/notice.ts
{
  state: {
    notices: NoticeItem[]        // 消息列表（按 timestamp 倒序）
  };
  unreadCount: ComputedRef<number>;  // 未读消息数量
}

// 操作方法
setNotices(notices)               // 批量设置 + 排序
addNotice(notice)                 // 添加/更新单条消息（基于 messageId 去重）
markRead(messageId)              // 单条标记已读
markReadBatch(messageIds)        // 批量标记已读
readAll()                        // 全部标为已读
clearNotice()                    // 清空消息列表
```

---

## 十一、状态机与生命周期

### 11.1 认证状态机

```
┌──────────────┐     login()      ┌──────────────┐
│ 未认证 (Anon) │ ────────────────→ │  登录中       │
│ token === ''  │                   │  (loading)   │
└──────────────┘                   └──────┬───────┘
      ↑                                   │
      │                          ┌────────▼────────┐
      │    logout() / token过期   │  已认证 (Auth)   │
      │ ◄────────────────────────│  token !== ''    │
      │                          │  roles[] 非空    │
      │                          │  perms[] 非空    │
      │                          └─────────────────┘
      │
      │  页面刷新
      │   ┌──────────────────────────────────────┐
      │   │ getToken() 从 Cookie 读取              │
      │   │ → 有 token: 走 permission.generateRoutes │
      │   │ → 无 token: 留在未认证状态            │
      │   └──────────────────────────────────────┘
```

**状态切换触发点：**
- `未认证 → 登录中`：用户提交登录表单 → `useUserStore.login()`
- `登录中 → 已认证`：登录成功 → `setToken()` + `getInfo()`
- `登录中 → 未认证`：登录失败 → reject（停留在登录页）
- `已认证 → 未认证`：主动退出（`logout()`）或 Token 过期（后端返回 401 → axios 拦截器 → 清除 token → 跳转登录页）

### 11.2 路由生命周期

```
应用启动
    │
    ▼
permission.generateRoutes()
    │
    ├── getRouters() → 后端返回菜单树
    │
    ├── filterAsyncRouter() → 菜单树 → Vue Route[]
    │       ├── component 映射：Layout / ParentView / InnerLink / loadView()
    │       └── 递归处理 children
    │
    ├── filterDynamicRoutes(dynamicRoutes) → 本地路由权限过滤
    │       └── auth.hasPermiOr() / auth.hasRoleOr()
    │
    └── router.addRoute() 逐条注册
            │
            ▼
    Vue Router 就绪 → 导航守卫 beforeEach
            │
            ├── 已登录 + 目标 /login → redirect('/')
            ├── 未登录 + 白名单路由 → next()
            ├── 未登录 + 非白名单 → redirect('/login')
            └── 已登录 + routes 为空 → generateRoutes() 重新生成
```

### 11.3 标签页生命周期

```
页面导航 (router.push / router.replace)
    │
    ▼
router.afterEach → tagsViewStore.addView(to)
    │
    ├── addVisitedView(to)  → visitedViews.push(normalizedView)
    └── addCachedView(to)   → cachedViews.push(componentName)
                                │
                                ▼
                    <keep-alive :include="cachedViews">
                    仅当 route.meta.noCache !== true 时缓存
```

**持久化恢复流程：** 页面刷新 → `loadPersistedViews()` → 从 localStorage 读取 → 逐个 push 到 `visitedViews`

---

## 十二、常用验证规则

### 12.1 表单验证规则模式

项目使用 Element Plus 的 `ElFormRules` 进行表单验证。常见模式：

```typescript
// 必填字段
{ required: true, message: '×××不能为空', trigger: 'blur' }

// 长度限制
{ min: 2, max: 20, message: '长度在 2 到 20 个字符', trigger: 'blur' }

// 格式校验（正则）
{ pattern: /^[a-zA-Z0-9_]+$/, message: '只允许字母、数字和下划线', trigger: 'blur' }

// 邮箱格式
{ type: 'email', message: '请输入正确的邮箱地址', trigger: 'blur' }

// 手机号格式
{ pattern: /^1[3-9]\d{9}$/, message: '请输入正确的手机号码', trigger: 'blur' }
```

### 12.2 常见字段验证规则速查

| 字段 | 规则 |
|------|------|
| userName（用户名） | 必填，2-20 字符，字母/数字/下划线 |
| password（密码） | 必填，6-20 字符 |
| email（邮箱） | 可选，合法邮箱格式 |
| phoneNumber（手机号） | 可选，11 位手机号格式 |
| roleKey（角色标识） | 必填，字母/数字/下划线/冒号 |
| menuName（菜单名） | 必填，2-50 字符 |
| path（路由路径） | 必填 |
| deptName（部门名） | 必填，2-30 字符 |
| configKey（参数键名） | 必填 |
| dictType（字典类型） | 必填，字母/数字/下划线 |
| clientId（客户端 ID） | 必填 |
| postCode（岗位编码） | 必填 |
| noticeTitle（公告标题） | 必填 |

---

## 十三、类型文件索引

| 文件 | 定义的主要类型 |
|------|---------------|
| `src/types/global.d.ts` | BaseEntity, PageQuery, PageData, DictDataOption, DialogOption, LayoutSetting, DefaultSettings, FieldOption |
| `src/utils/api-types.ts` | RuoYiAjaxResult, AxiosPromise |
| `src/api/types.ts` | LoginData, LoginResult, VerifyCodeResult, RegisterForm, PageResult |
| `src/api/system/user/types.ts` | UserVO, UserInfo, UserInfoVO, UserQuery, UserForm, UserProfileForm, ResetPwdForm |
| `src/api/system/role/types.ts` | RoleVO, RoleQuery, RoleForm, DeptTreeOption, RoleDeptTree |
| `src/api/system/dept/types.ts` | DeptVO, DeptTreeVO, DeptQuery, DeptForm |
| `src/api/system/post/types.ts` | PostVO, PostQuery, PostForm |
| `src/api/system/menu/types.ts` | MenuVO, MenuTreeOption, RoleMenuTree, RoleMenuButtonOption, MenuQuery, MenuForm |
| `src/api/system/dict/type/types.ts` | DictTypeVO, DictTypeQuery, DictTypeForm |
| `src/api/system/dict/data/types.ts` | DictDataVO, DictDataQuery, DictDataForm |
| `src/api/system/config/types.ts` | ConfigVO, ConfigQuery, ConfigForm |
| `src/api/system/notice/types.ts` | NoticeVO, NoticeQuery, NoticeForm |
| `src/api/system/client/types.ts` | ClientVO, ClientForm, ClientQuery |
| `src/api/system/oss/types.ts` | OssVO, OssUploadVO, OssQuery, OssForm, SysOssExt |
| `src/api/monitor/operlog/types.ts` | OperLogVO, OperLogQuery, OperLogForm |
| `src/api/monitor/loginInfo/types.ts` | LoginInfoVO, LoginInfoQuery |
| `src/api/monitor/online/types.ts` | OnlineVO, OnlineQuery |
| `src/api/tool/gen/types.ts` | TableVO, DbColumnVO, DbTableVO, GenTableDetailPayload, DbTableForm, DbColumnForm, DbParamForm |
| `src/api/workflow/definition/types.ts` | FlowDefinitionVo, FlowDefinitionForm, FlowDefinitionQuery, definitionXmlVO |
| `src/api/workflow/instance/types.ts` | FlowInstanceVO, FlowInstanceQuery |
| `src/api/workflow/task/types.ts` | FlowTaskVO, ButtonList, FlowCopyVo, ParticipantVo, TaskOperationBo, TaskQuery |
| `src/api/workflow/category/types.ts` | CategoryVO, CategoryTreeVO, CategoryForm, CategoryQuery |
| `src/api/workflow/spel/types.ts` | SpelVO, SpelForm, SpelQuery |
| `src/store/modules/notice.ts` | NoticeItem |

---

**文档维护者：** RuoYi-Vue-Plus-UI 开发团队  
**对应后端数据模型：** `RuoYi-Vue-Plus/specs/overall-data-model.md`  
**最后更新：** 2026-08-10
