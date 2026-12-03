# 2026-11-07 ~ 11-11 提交：按小时分配 Episode、机器人类型校验、大包创建、Job 整体重试与 RD 营销邮件

> 分析日期：2026-11-12（UTC+8）
> 范围：`app-prismax-rp`（前端）、`app-prismax-rp-backend`（后端），`testing` 分支，作者为 Aparna Rangamani 和 lanmanc 的全部 commit（不含 merge 自身逻辑，不含本地 stash 记录）。
> 时间一律为北京时间。git 默认按作者时区显示（Aparna `-0800`，lanmanc `-0500`），所以和 `git log` 直接看到的钟点不同。
> 本文只测最终态。

---

## 1. Commit 清单

### 1.1 app-prismax-rp（前端，7 个功能 commit）

| Commit | 时间 | 作者 | 说明 | 所属主线 |
| --- | --- | --- | --- | --- |
| `b003d4c` | 11-07 17:10 | Aparna | PRIS-405：Assign Episodes 增加按小时选择；Admin 标签页 UX 调整 | A |
| `275797b` | 11-10 07:11 | lanmanc | 明确 Verlet 上传说明；next delivery ID 直接用桶里读到的值 | C |
| `ecfd316` | 11-10 08:00 | lanmanc | 整个 Job 交付增加 Retry rules 选择 | C |
| `d19a1a4` | 11-10 10:13 | Aparna | PRIS-413：Job Detail Drawer 增加 Admin 编辑操作 | D |
| `f6f2ba5` | 11-11 10:39 | Aparna | PRIS-405：按 Order 的机器人类型过滤可分配 Episode | A |
| `014c3c4` | 11-11 11:03 | Aparna | PRIS-405：remaining hours 逻辑，保留 2 位小数，添加后重置 | A |
| `9030316` | 11-11 12:10 | Aparna | PRIS-405：Orders 页 Add Episodes 布局；Orders 与 Assign Episodes 之间的跳转按钮 | A |

Merge：`95f5ece`（PR #98）、`72667f9`（lanmanc 合并 origin/testing）、`521d32f`（PR #99）。

### 1.2 app-prismax-rp-backend（后端，8 个功能 commit）

| Commit | 时间 | 作者 | 说明 | 所属主线 |
| --- | --- | --- | --- | --- |
| `4d38e8c` | 11-07 17:07 | Aparna | PRIS-405：`select-by-hours` 接口 | A |
| `276472d` | 11-10 02:23 | lanmanc | 修复大量 Episode 选择时创建包失败 | B |
| `5be898b` | 11-10 03:54 | lanmanc | 大包大小用 SQL 聚合，不再加载文件元数据 | B |
| `030d11b` | 11-10 07:11 | lanmanc | 读桶后允许把 next delivery ID 调小 | C |
| `3c9f9d0` | 11-10 07:32 | lanmanc | 包创建请求幂等（`request_id`） | B |
| `82683b3` | 11-10 08:00 | lanmanc | 整个 Job 重试可选「最新组织规则」；新增迁移 SQL | C |
| `38bbfe7` | 11-11 06:17 | Aparna | PRIS-414：RD 已批准用户跟进营销邮件（发送与统计同步） | E |
| `c434147` | 11-11 10:43 | Aparna | PRIS-405：添加的 Episode 必须匹配 Order 的机器人类型 | A |

Merge：`31f6de5`（PR #91）、`5c966a6`（PR #92）。

五条主线：

- **A. PRIS-405 Assign Episodes 按小时选择与机器人类型校验**（`4d38e8c`、`b003d4c`、`014c3c4`、`9030316`、`c434147`、`f6f2ba5`）。
- **B. 大批量创建 SDK 包**（`276472d`、`5be898b`、`3c9f9d0`）。
- **C. Order Delivery：整个 Job 重试规则与 next ID**（`82683b3`、`ecfd316`、`030d11b`、`275797b`）。
- **D. Job Detail Drawer 的 Admin 操作**（`d19a1a4`）。
- **E. RD 跟进营销邮件**（`38bbfe7`）。

---

## 2. 部署前置

| 项 | 说明 |
| --- | --- |
| 迁移 `20261109_order_delivery_job_retry_rules.sql` | 给 `data_order_delivery_job_runs` 加 `refresh_failed BOOLEAN NOT NULL DEFAULT FALSE`。必须在部署新交付 worker 和新前端**之前**手动执行，可重复执行 |
| 部署顺序 | 先迁移，再 worker，再前端。worker 未升级时 `job_retry_rules_supported` 不为 `true`，前端会禁用「最新组织设置」并提示 |
| 营销邮件 | 依赖表 `marketing_email_stats`、`robotics_data_beta_applications`、`data_user_subscriptions`，以及模板和两张内联图 `rd-wordmark-black.png`、`rd-platform-browse.png`。表不在本批 commit 里，测试环境要先确认表已存在 |

---

## 3. 主线 A：PRIS-405 按小时选择 Episode 与机器人类型校验

本章覆盖 PRIS-405 的全部改动：按小时选择、Orders / Assign Episodes 跳转，以及机器人类型校验。逻辑分析在前，测试用例统一放在 3.5。

### 3.1 按小时选择 · 业务逻辑

Admin 在 Data 管理的 Assign Episodes 视图里选定一个 Order，按任务（Task）输入小时数，系统返回最早的、符合条件的 Episode，直到累计时长达到目标。

**接口** `POST /api/admin/orders/{order}/additional-episodes/select-by-hours`，入参 `{"tasks":[{"task_id":17,"hours":20}]}`。接口只读，不写库，Admin 确认后再走原有的 `additional-episodes` 添加。

**参数校验**

| 规则 | 值 |
| --- | --- |
| `tasks` | 非空数组，最多 50 个 |
| `hours` | 必须为有限正数，单任务最多 10000 |
| `task_id` | 正整数，不允许重复 |
| Order 状态 | 只允许 Production 或 Delivering，其他返回 409 `order_locked` |
| 任务归属 | 必须属于该 Order，否则 `task_not_in_order` |

**选择规则**

- 按 `episode_id` 升序累加时长。**跨过目标的那一条也选上**，所以总时长向上取整。
- 候选条件：
  - Episode 状态为 `DERIVED_READY`。
  - 上传状态不是 `UPLOADED` / `UPLOADING`。
  - 时长大于 0。
  - 不在该 Order 已有 Episode 里。
  - 没有被该 Order 报告为坏数据。
- 返回每个任务的 `target_hours`、`selected_hours`、`episode_count`、`shortfall_hours` 和 Episode 列表（含 `video_count`、质量分、机器人名）。
- 不够时 `shortfall_hours > 0`，前端显示 `Only X h available (Y h short)`。

### 3.2 按小时选择 · 前端

| 位置 | 变化 |
| --- | --- |
| `OrderHoursSelector`（新） | 每个任务一行，预填该任务的 remaining hours（取两位小数）；留空即跳过；有「Same hours for all」+ Apply |
| remaining hours | 显示两位小数；Order 进度变化（添加 Episode 后）重置输入，同时清空上一次的选择结果 |
| Episode 浏览 | 新增缩略图组件 `AdminEpisodeThumb`；任务头显示 `N episodes · X in order · Y selected`；弹窗用 `Selected for order` / `In order` 文案，不显示文件列表 |
| Selected 视图 | 超过 48 条目录封顶后可以翻页 |
| 跳转（`9030316`） | Assign Episodes 里 Order 旁有 `View in Orders ↗`；Orders 详情里有 `Open in Assign Episodes ↗`，两边互相带着 Order ID 跳转 |
| 离开确认 | 有已选未添加的 Episode 时点 `View in Orders`，弹出 `Leave without adding Episodes?`，选择会被清空 |
| Orders 页布局 | `+ Add Job`、`+ Add Episodes`、`Open in Assign Episodes` 并排；手动输入 Episode ID 的编辑框挪到整段下方 |

### 3.3 机器人类型校验 · 业务逻辑

- Order 有 `robot_type_id`（对应 `data_sample_machines.machine_id`）时，Admin 手动添加的 Episode 必须来自该机器人。
- 上传的 `machine_id` 解析为机器人类型的方式有两种：
  1. 它是 `data_machines` 的 id，再按 `manufacture + product_name` 匹配到 `data_sample_machines`。
  2. 它本身就是 `data_sample_machines` 的 id。
- `POST .../additional-episodes`：有不匹配或解析不出来的，整个请求 409 `episode_robot_mismatch`，提示最多列 20 个 Episode 及其机器人名。
- `select-by-hours`：只返回匹配的 Episode。
- Order 没有 `robot_type_id` 时，不限制。
- **已在 Order 里的 Episode 不会被重新检查。**
- 数据管道的两个目录接口 `downloadable-upload-groups`、`downloadable-task-groups` 新增可选参数 `robot_type_id`（必须为正整数，否则 400）。
- 前端：选了 Order 后，Browse 目录请求自动带 `robot_type_id`；整任务选择也带。

### 3.4 机器人类型校验 · 风险提示

两种匹配共用同一个 key 空间（`data_machines.machine_id` 与 `data_sample_machines.machine_id` 都被转成文本放进同一张映射表）。**两张表的 id 数值可能相同但指向不同机器人**，一条上传可能同时命中多个机器人类型，导致误放行或误拒绝，或结果行重复。这是 PRIS-405 最重要的测试点。

### 3.5 测试用例

`Test Result` 栏填写方式：把对应选项前的 `☐` 改成 `☑`（Pass / Fail / Skip 三选一）；Fail 或 Skip 请在选项后补充缺陷链接或原因。

#### 3.5.1 按小时选择与跳转

| ID | 优先级 | 场景 | 步骤 | 预期 | Test Result |
| --- | --- | --- | --- | --- | --- |
| HRS-001 | P0 | 基本按小时选择 | Production 状态的 Order，某任务输入 5 小时，点 Select episodes | 返回最早的 Episode，累计时长 ≥ 5；最后一条是跨过目标的那条；`shortfall_hours=0` | ☐ Pass ☐ Fail ☐ Skip |
| HRS-002 | P0 | 升序且向上取整 | 构造 Episode 时长 2.0、2.0、2.0，目标 3 | 选前 2 条，`selected_hours=4` | ☐ Pass ☐ Fail ☐ Skip |
| HRS-003 | P0 | 库存不足 | 目标大于全部可选 Episode 总时长 | 全部选上；`shortfall_hours>0`；前端显示 `Only X h available (Y h short)` | ☐ Pass ☐ Fail ☐ Skip |
| HRS-004 | P0 | 过滤不合格 Episode | 同任务下准备：已在该 Order 的、被该 Order 标记坏数据的、非 `DERIVED_READY` 的、上传中的、时长为 0 的 | 以上全部不会出现在结果里 | ☐ Pass ☐ Fail ☐ Skip |
| HRS-005 | P0 | 接口只读 | 调用接口前后查 `data_order_additional_episodes` | 行数不变；只有点击确认添加后才写入 | ☐ Pass ☐ Fail ☐ Skip |
| HRS-006 | P0 | 多任务 | 同时给 3 个任务设置不同小时数 | 每个任务独立计算，互不影响 | ☐ Pass ☐ Fail ☐ Skip |
| HRS-007 | P1 | 留空跳过 | 3 个任务只填 1 个 | 请求里只有 1 个任务 | ☐ Pass ☐ Fail ☐ Skip |
| HRS-008 | P1 | 预填值 | 打开选择器 | 每个任务预填 remaining hours（两位小数）；remaining ≤ 0 的留空 | ☐ Pass ☐ Fail ☐ Skip |
| HRS-009 | P1 | Same hours for all | 输入 2，点 Apply | 所有任务输入框变 2 | ☐ Pass ☐ Fail ☐ Skip |
| HRS-010 | P1 | 添加后重置 | 选择并添加后 | 各任务 remaining 刷新；输入框按新 remaining 重新预填；上一次的结果提示被清除 | ☐ Pass ☐ Fail ☐ Skip |
| HRS-011 | P1 | 参数校验 | 分别提交：空数组、51 个任务、`hours=0`、负数、`hours=10001`、重复 `task_id`、`task_id=0`、非数字 | 都返回 400，提示对应原因 | ☐ Pass ☐ Fail ☐ Skip |
| HRS-012 | P1 | 任务不属于该 Order | 传别的 Order 的 `task_id` | 400 `task_not_in_order` | ☐ Pass ☐ Fail ☐ Skip |
| HRS-013 | P1 | Order 状态 | 对 Pending / Complete / Canceled 的 Order 调用 | 409 `order_locked` | ☐ Pass ☐ Fail ☐ Skip |
| HRS-014 | P1 | 权限 | 用非 Admin token 或不带 token 调用 | 被拒绝（401 / 403） | ☐ Pass ☐ Fail ☐ Skip |
| HRS-015 | P1 | 小数小时 | 输入 0.5、2.25、`1e2` | 0.5 和 2.25 正常；`1e2` 行为明确（要么按 100，要么被拒），不能 500 | ☐ Pass ☐ Fail ☐ Skip |
| HRS-016 | P2 | 跨任务不串 | 两个任务的 Episode 交错排列 | 每个任务的累计只统计本任务的 Episode | ☐ Pass ☐ Fail ☐ Skip |
| HRS-017 | P2 | 其他 Order 已占用的 Episode | Episode 已在 Order B，当前对 Order A 选择 | 当前实现只排除本 Order 已有的，**不排除其他 Order**。请与产品确认是否符合预期 | ☐ Pass ☐ Fail ☐ Skip |
| HRS-018 | P1 | 缩略图与弹窗 | 点击 Episode 缩略图 | 弹窗无文件列表；按钮文案为 `Selected for order`，已在 Order 内的显示 `In order` 且不可再选 | ☐ Pass ☐ Fail ☐ Skip |
| HRS-019 | P2 | Selected 视图翻页 | 选超过 48 条 Episode，切到 Selected 视图 | 能翻页看到全部，不被 48 条封顶截断 | ☐ Pass ☐ Fail ☐ Skip |
| NAV-001 | P0 | 从 Assign 跳 Orders | 选 Order，没有已选 Episode，点 `View in Orders ↗` | 切到 Orders 标签并自动打开该 Order 详情 | ☐ Pass ☐ Fail ☐ Skip |
| NAV-002 | P0 | 有未提交的选择时跳转 | 选了 Episode 未添加，点 `View in Orders ↗` | 弹出确认；`Stay` 留在原页且选择保留；`Leave and open Orders` 跳转，选择被清空 | ☐ Pass ☐ Fail ☐ Skip |
| NAV-003 | P0 | 从 Orders 跳 Assign | Order 为 Production / Delivering，点 `Open in Assign Episodes ↗` | 切到 Data Download 的 Browse 视图，Order 已选中 | ☐ Pass ☐ Fail ☐ Skip |
| NAV-004 | P1 | 非可管理状态 | Order 为 Complete 或 Canceled | 不显示 `+ Add Episodes` 与跳转按钮；提示只能在 Production / Delivering 添加 | ☐ Pass ☐ Fail ☐ Skip |
| NAV-005 | P1 | 回切标签不残留 | 跳转后再手动切别的标签，再切回 | 不会重复自动选中 Order 或自动弹详情 | ☐ Pass ☐ Fail ☐ Skip |
| NAV-006 | P2 | 目标 Order 不在列表 | 订单列表还没加载完 / Order 被过滤掉 | 不报错；加载后能正常打开 | ☐ Pass ☐ Fail ☐ Skip |
| ORD-UI-001 | P1 | Orders 页布局 | 打开 Production 的 Order 详情，点 `+ Add Episodes` | 编辑框出现在 Job 区域下方，三个按钮同一行，窄屏下不溢出 | ☐ Pass ☐ Fail ☐ Skip |
| ORD-UI-002 | P1 | 手动输入 Episode ID | 粘贴、回车、逗号、Backspace 删除 | 与改版前一致：生成 chip，可删除，最多 500 条 | ☐ Pass ☐ Fail ☐ Skip |

#### 3.5.2 机器人类型校验

| ID | 优先级 | 场景 | 步骤 | 预期 | Test Result |
| --- | --- | --- | --- | --- | --- |
| ROB-001 | P0 | 匹配的机器人可添加 | Order 机器人为 A，添加 A 机器人的 Episode | 成功 | ☐ Pass ☐ Fail ☐ Skip |
| ROB-002 | P0 | 不匹配被拒 | 同一 Order 添加 B 机器人的 Episode | 409 `episode_robot_mismatch`，提示含 Order 机器人名和不匹配的 `EP-id (机器人名)` | ☐ Pass ☐ Fail ☐ Skip |
| ROB-003 | P0 | 整批拒绝 | 一批里 3 个匹配、1 个不匹配 | 整批失败，3 个匹配的也没有写入 | ☐ Pass ☐ Fail ☐ Skip |
| ROB-004 | P0 | Order 无机器人类型 | `robot_type_id` 为空的 Order | 任何机器人的 Episode 都能添加 | ☐ Pass ☐ Fail ☐ Skip |
| ROB-005 | P0 | 按小时只选匹配的 | Order 机器人为 A，库里有 A、B 两种机器人的 Episode | 结果只含 A 的 Episode；剩余库存只算 A | ☐ Pass ☐ Fail ☐ Skip |
| ROB-006 | P0 | 前端 Browse 过滤 | 选择有机器人类型的 Order，进入 Browse | 目录只显示该机器人的 Episode；切换到无类型的 Order 后恢复全部 | ☐ Pass ☐ Fail ☐ Skip |
| ROB-007 | P0 | `machine_id` 是 `data_machines` id | 上传指向 `data_machines`，且与 `data_sample_machines` 的 manufacture + product_name 一致 | 能解析并通过校验 | ☐ Pass ☐ Fail ☐ Skip |
| ROB-008 | P0 | `machine_id` 直接是样本机型 id | 上传的 `machine_id` 直接等于 `data_sample_machines.machine_id` | 能解析并通过校验 | ☐ Pass ☐ Fail ☐ Skip |
| ROB-009 | P0 | id 数值碰撞 | 构造 `data_machines.machine_id = N`（机器人 A）与 `data_sample_machines.machine_id = N`（机器人 B） | 结果行为必须确定：不能出现一条 Episode 同时被判为 A 和 B；不能产生重复行 | ☐ Pass ☐ Fail ☐ Skip |
| ROB-010 | P1 | 无法解析的机器人 | 上传的 `machine_id` 为空或在两张表里都找不到 | 添加时被拒，提示 `unknown robot`；按小时选择时不会被选中 | ☐ Pass ☐ Fail ☐ Skip |
| ROB-011 | P1 | 已有 Episode 不回查 | Order 里原本就有机器人不一致的历史 Episode；再添加匹配的新 Episode | 新增成功；旧的保留、不受影响 | ☐ Pass ☐ Fail ☐ Skip |
| ROB-012 | P1 | 目录接口参数校验 | `robot_type_id=abc`、`0`、`-1`、空串 | `abc`、`0`、`-1` 返回 400；空串视为未传 | ☐ Pass ☐ Fail ☐ Skip |
| ROB-013 | P1 | 目录接口组合 | `robot_type_id` 与 `product_names`、`job_ids`、`operator_ids`、`created_from/to`、`search` 组合 | 各条件取交集，分页与总数一致 | ☐ Pass ☐ Fail ☐ Skip |
| ROB-014 | P1 | 整任务选择 | 在 Browse 里对某任务点「选择全部」 | 只选该机器人的 Episode，数量与目录显示一致 | ☐ Pass ☐ Fail ☐ Skip |
| ROB-015 | P2 | 机器人名展示 | 不匹配提示里机器人名为空 | 回退为 `unknown robot`，不出现 `null` 或 `undefined` | ☐ Pass ☐ Fail ☐ Skip |
| ROB-016 | P2 | 性能 | 在大目录上带 `robot_type_id` 查询 | 响应时间与不带参数时同量级，无明显退化 | ☐ Pass ☐ Fail ☐ Skip |

---

## 4. 主线 B：大批量创建 SDK 包（lanmanc）

### 4.1 业务逻辑

场景：用户在 My Data / SDK 里一次选数万条 Episode 创建包。

| 改动 | 说明 |
| --- | --- |
| `276472d` | 4 处 `episode_id IN :episode_ids`（展开参数）改成 `= ANY(CAST(:episode_ids AS BIGINT[]))`，避免参数过多失败。涉及：恢复资料库归档、读文件元数据、取下载行、解析 My Data 访问权限。新增常量 `API_PACKAGE_STORAGE_SCAN_MAX_EPISODES = 200` |
| `5be898b` | 超过 200 条时，包大小用一条 `SUM(size_bytes)` SQL 估算，不再取回全部文件元数据，也不扫描对象存储。估算失败只记 warning，大小记为 0，**不阻止建包**。200 条以内保持旧逻辑 |
| `3c9f9d0` | 新增可选 `request_id`（必须为 UUID v4），包 ID 变为 `pkg_request_<uuid 去掉连字符>`。同一个 `request_id` 重试返回同一个包，不重复扣额度、不重复建包 |

**幂等规则**

| 情况 | 结果 |
| --- | --- |
| 包不存在 | 正常创建 |
| 包已存在，用户、名称、Episode 数量、Episode 集合一致，状态 ACTIVE | 200，直接返回已有包 |
| 包属于别的用户 | 409 `This package request ID is already in use.` |
| 名称或数量不同 | 409 `...belongs to a different selection.` |
| Episode 集合不同，或包不是 ACTIVE | 409 `...different or inactive package.` |
| `request_id` 不是 UUID v4 | 400 `request_id must be a UUID v4` |
| 并发重试 | 事务内用 `pg_advisory_xact_lock` 串行化，扣额度之前先查重 |

### 4.2 测试用例

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| PKG-001 | P0 | 大选择量建包 | 选 5000+ / 20000+ 条 Episode 创建包（需有足够额度的测试账号） | 创建成功，不再报参数过多或超时；Episode 数正确 |
| PKG-002 | P0 | 小选择量不回归 | 选 1、10、200 条创建包 | 与以前一致；`total_bytes_estimated` 与实际文件大小相符 |
| PKG-003 | P0 | 阈值边界 | 分别选 200 和 201 条 | 200 走旧逻辑，201 走 SQL 聚合；两种都成功；大小口径差异可接受 |
| PKG-004 | P0 | 幂等：重复请求 | 同一 `request_id`、同样选择连续请求两次 | 两次返回同一个 `package_id`；数据库里只有一个包；额度只扣一次 |
| PKG-005 | P0 | 幂等：并发请求 | 同一 `request_id` 同时发 5 个请求 | 只创建一个包；其余返回已有包；没有 500，没有重复扣额度 |
| PKG-006 | P0 | 幂等：冲突 | 同一 `request_id`：换名称、换 Episode 集合、换用户 | 都返回 409，对应不同提示；原包不被修改 |
| PKG-007 | P1 | `request_id` 格式 | 传空串、非 UUID、UUID v1、大写 UUID v4、非字符串 | 非法值 400；大写 v4 被接受并转小写 |
| PKG-008 | P1 | 不传 `request_id` | 沿用旧调用方式 | 每次生成新包 ID，行为与以前一致 |
| PKG-009 | P1 | 已删除或失效的包 | 用已归档 / 失效包的 `request_id` 重试 | 409 `different or inactive package`，不会"复活" |
| PKG-010 | P1 | 额度不足 | 选择量超过剩余额度 | 保持原有 `DataApiQuotaError` 表现；不留下半个包 |
| PKG-011 | P1 | 部分 Episode 不可下载 | 选择里夹带不可下载的 Episode | 400 `some selected episodes are not downloadable` 并返回 `missing_episode_ids`（修改后依旧可用） |
| PKG-012 | P1 | 归档 Episode 重新激活 | 选择里含用户资料库中 ARCHIVED 的 Episode | 创建后变 ACTIVE（`ANY(BIGINT[])` 语法生效） |
| PKG-013 | P1 | 大包下载 | 下载大包 | 缺失的文件大小在下载阶段补齐；清单完整；下载不因元数据缺失失败 |
| PKG-014 | P1 | 估算降级 | 临时让元数据表查询失败（测试库） | 仍能建包；日志有 `API package size estimate unavailable`；`total_bytes_estimated=0` |
| PKG-015 | P1 | My Data 访问解析 | 对大选择量调用访问解析（个人和组织来源混合） | 个人访问和组织访问标记正确 |
| PKG-016 | P2 | 性能 | 2 万条建包的耗时 | 在 `statement_timeout=120s` 内，并记录实际耗时 |
| PKG-017 | P2 | 客户端是否传 `request_id` | 检查 SDK 和 `prismax-marketing-rp`（本批未改）是否会带 `request_id` | 若客户端不传，幂等不会生效，需要确认接入计划 |

---

## 5. 主线 C：Order Delivery 整个 Job 重试规则与 next ID（lanmanc）

### 5.1 业务逻辑

背景见 [`../Sprint26/2026-11-04_stg2_delivery_and_my_data_workspace.md`](../Sprint26/2026-11-04_stg2_delivery_and_my_data_workspace.md)。

**整个 Job 重试规则**（`82683b3` + `ecfd316`）

- 提交整个 Job 时可带 `refresh_failed`（必须是布尔值，否则 400 `refresh_failed must be a boolean.`）。默认 `false`，使用失败那次尝试保存的规则。
- `refresh_failed=true`（最新组织设置）：
  - 在批次准备时，用**当时**的组织设置，刷新处于 `failed` 且还没开始拷贝的记录，状态改回 `pending`，**目录 ID 不变**。
  - 已开始拷贝（`copy_started`）的失败记录**保持不变**，计入 `blocked`，原因 `Copying already started; retry with original rules.`。以前单独重试这种记录会抛 409 `immutable_copy`，现在 Job 模式下只计入 blocked。
  - `pending`、`processing`、`succeeded` 保持不变，计入 skipped。
- 正在 `preparing` 的 Job 不能换规则再次提交：409 `job_busy`。同规则再次提交返回 `existing: true`。
- Job 汇总里每个 Job 带 `refresh_failed`；`order_summary` 带 `job_retry_rules_supported: true`。
- 历史记录 `job_requested` 的详情里带 `refresh_failed`。

**next delivery ID**（`030d11b` + `275797b`）

- 后端：保存组织设置时**不再**拒绝调小 next ID（原来返回 409 `seed_conflict`）。
- 前端：点「Read highest ID from bucket」后，next ID 直接取桶里建议值，不再与当前值取较大者；会把表单里的值**调小**，需要点保存才生效。
- 前端：组织设置里去掉了 `Optional folder prefix` 输入框；Verlet 邮箱框标记为 optional，并明确提示"只填 Verlet 上传者邮箱"。

### 5.2 前端 UI（整个 Job）

| 位置 | 变化 |
| --- | --- |
| Entire JOB 条 | 文案：`Retry rules below apply to failed episodes; their directories stay the same.` |
| Retry rules 下拉 | 选了 Job 或有失败 Episode 被选中时显示：`Use rules from the original attempt` / `Use latest Organization settings` |
| 后端未升级 | 选 Job 时显示 `Latest Organization settings for entire jobs will be available after the delivery service update finishes.`；下拉里的「最新组织设置」不可用，请求不带 `refresh_failed=true` |
| 状态行 | `… · N queued · N previously submitted · N blocked · Retry rules: latest Organization settings / original attempt`（原来写的是 `ineligible`） |
| 正在 preparing 的 Job | 下拉自动同步为该 Job 实际使用的规则，且不能改 |

### 5.3 测试用例

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| JOB-001 | P0 | 迁移 | 执行 `20261109_order_delivery_job_retry_rules.sql`，再执行一次 | 两次都成功；`refresh_failed` 列存在；老的 run 全是 `false` |
| JOB-002 | P0 | 默认规则重试整个 Job | Job 里有 failed 记录，不改规则，点 Run selected job | 失败记录用原规则重试，目录不变；Retry rules 显示 `original attempt` |
| JOB-003 | P0 | 最新组织设置：刷新 | 失败后修改组织的 Verlet 邮箱 / 转换规则，选「最新组织设置」运行整个 Job | 未开始拷贝的失败记录变 `pending`，规则更新，`files` 清空，`id` 与 `destination_episode_id` 不变 |
| JOB-004 | P0 | 已开始拷贝的失败记录 | Job 中有 `copy_started` 的失败记录，用最新规则运行 | 该记录保持原样，计入 `blocked`；页面 blocked 数增加，不整体报错；另用单独重试（原规则）可处理 |
| JOB-005 | P0 | 其他状态不动 | Job 里有 pending、processing、succeeded 记录 | 都不变，计入 skipped；processing 的 `lease_token` 不变 |
| JOB-006 | P0 | 规则不能中途切换 | Job 正在 preparing，换规则再点 Run | 409 `job_busy`；同规则再点返回 existing，提示 already preparing |
| JOB-007 | P0 | 多批次保持规则 | Job 超过 100 条（多批次准备） | 每个批次都用最新规则；中间状态下后面的记录仍是 failed，全部完成后都是 pending |
| JOB-008 | P1 | 非布尔值 | 直接调接口传 `refresh_failed="false"`、`1`、`null` | 400 `refresh_failed must be a boolean.` |
| JOB-009 | P1 | 旧 worker 兼容 | 后端未升级（响应无 `job_retry_rules_supported`） | 前端提示文案出现；选项不可用；请求里 `refresh_failed=false`；旧流程可用 |
| JOB-010 | P1 | 前端状态同步 | 选 Job A（preparing，最新规则），切到 Job B，再切回 | 下拉随各 Job 实际规则切换；preparing 时不能手动改 |
| JOB-011 | P1 | 单 Episode 重试不回归 | 勾选失败 Episode，分别用原规则与最新规则重试 | 与以前一致；已开始拷贝的 Episode 选最新规则仍 409 `immutable_copy`（只有整个 Job 模式才计入 blocked） |
| JOB-012 | P1 | 历史记录 | 提交整个 Job | `order_delivery_job_requested` 的 details 里有 `refresh_failed` |
| JOB-013 | P1 | 目的地变更 | 准备中途改 Order 的 bucket | 保持原有行为：剩余准备停止，不重定向 |
| NEXT-001 | P0 | 调小 next ID | 当前 next ID=100，读桶后建议 1（或更小），点保存 | 保存成功，不再 409；表单里的值是读桶后的建议值 |
| NEXT-002 | P0 | 读桶后表单变化 | 点 Read highest ID from bucket | 提示 `Highest existing directory: stg2-XXXXXX. Suggested next ID: N. Save to apply.`；N 为桶内最大值 + 1；未点保存不落库 |
| NEXT-003 | P0 | 空桶 | 桶里没有 stg2 目录 | 提示 `No stg2 directories found. Suggested next ID: 1. Save to apply.` |
| NEXT-004 | P0 | 调小后的冲突保护 | 把 next ID 调小到已被占用的号，然后入队新 Episode | 不覆盖已有目录：入队取 `max(seed, 同目的地最大 stg2 号 + 1)`；唯一索引兜底 |
| NEXT-005 | P1 | 已有 stg2 交付号 | 库里同 bucket 已有交付号 50，next ID 调小到 1 | 新入队从 51 开始 |
| NEXT-006 | P1 | 组织设置表单 | 打开组织设置 | 没有 `Optional folder prefix` 输入框；保存时 prefix 不被意外清空或改写（对已配置 prefix 的组织要专门验证） |
| NEXT-007 | P1 | Verlet 邮箱 | 清空邮箱后保存；填错误邮箱后保存 | 清空可保存（optional）；邮箱无法解析时有明确错误；提示语为 `Only enter email addresses used to upload Verlet data...` |
| NEXT-008 | P2 | 旧测试用例失效 | 对照 `2026-11-04_stg2_delivery_and_my_data_workspace.md` 中 `STG2-ENQ-009`（保存时不允许调小） | 该用例已不成立，需更新为 NEXT-001 的预期，并同步 CSV / 文档 |

---

## 6. 主线 D：Job Detail Drawer 的 Admin 操作（PRIS-413）

### 6.1 业务逻辑

- `JobDetailDrawer` 新增可选回调 `onEdit`、`onMarkPaid`、`onUnmark`、`onDelete`。
- 两个入口会传入：Admin 的 Jobs 表（`JobsTable`）和 Upload Dashboard 的 Assigned Jobs（仅 `isAdminMode` 时）。**非 Admin 模式不传，所以普通用户的 Drawer 里不应出现这些按钮。**
- Drawer 标题优先显示 `job_name`；没有名字时回退为 `<job_id> · <任务名>`。Meta 里 Job ID 显示成 `JOB-<id>`（原来是纯数字）。
- 按钮规则：
  - `Edit`：总是显示。
  - `Mark paid`：付款状态既不是 `none` 也不是 `paid` 时显示。
  - `Unmark`：状态为 `paid` 时显示。
  - `Delete`：总是显示。
- 编辑保存后，Drawer 里的 Job 同步更新（`handleJobSaved` 合并保存后的数据）。

### 6.2 测试用例

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| DRW-001 | P0 | Admin 看到操作按钮 | Admin 门户 Jobs 表，打开任一 Job Detail Drawer | 标题栏右侧有 Edit / Delete，并按付款状态显示 Mark paid 或 Unmark |
| DRW-002 | P0 | 普通用户不可见 | 普通用户或非 Admin 模式打开 Assigned Jobs 的 Drawer | 没有 Edit / Mark paid / Unmark / Delete，只有关闭按钮 |
| DRW-003 | P0 | 编辑并保存 | 在 Drawer 点 Edit，修改名称保存 | 表单关闭；Drawer 标题立即显示新名称；列表同步刷新 |
| DRW-004 | P0 | Mark paid | 付款状态为未付的 Job 点 Mark paid | 成功后按钮变为 Unmark；列表付款状态更新；失败时只在控制台报错、Drawer 不崩 |
| DRW-005 | P0 | Unmark | 已付款的 Job 点 Unmark | 弹出取消标记的确认；确认后状态回退 |
| DRW-006 | P0 | Delete | 点 Delete | 弹出删除确认；确认后 Job 被删除，Drawer 关闭，列表刷新；取消则无变化 |
| DRW-007 | P1 | 付款状态为 `none` | 没有付款信息的 Job | 不显示 Mark paid 与 Unmark |
| DRW-008 | P1 | 标题回退 | `job_name` 为空和有值各一个 | 有名字显示名字；无名字显示 `<id> · <任务名> +N` |
| DRW-009 | P1 | Job ID 展示 | 打开 Drawer | Meta 里显示 `JOB-<id>`，与其他位置一致 |
| DRW-010 | P1 | 长标题布局 | 超长 Job 名称 | 标题自动换行，不挤掉右侧按钮和关闭键 |
| DRW-011 | P1 | 两个入口一致 | 对比 `JobsTable` 与 Assigned Jobs（Admin 模式）里的 Drawer | 按钮与行为一致 |
| DRW-012 | P2 | Drawer 叠层 | 编辑、删除弹窗与 Drawer 同时出现 | 弹窗在 Drawer 之上，可正常操作，关闭弹窗不会关掉 Drawer |

---

## 7. 主线 E：RD 已批准用户跟进营销邮件（PRIS-414）

### 7.1 业务逻辑

后端新增两个 Admin 接口，用来对 Robotics Data 已批准、但还没购买会员的用户发一封跟进邮件，并同步 Mailgun 的统计。

**`POST /api/admin/marketing-email/rd-approved-followup/send`**（需要 Admin JWT，否则 403）

| 参数 | 说明 |
| --- | --- |
| `dry_run` | 默认 **true**。只有显式传 `false` 才会真实发送 |
| `test_email` | 有值时只向该地址发一封测试邮件，不写统计表，不查收件人 |
| `limit` | 单次最多发送数，1~100，默认 100；非数字返回 400 |
| `exclude_emails` | 排除名单，忽略大小写与首尾空格 |

收件人规则：

- `robotics_data_beta_applications.status='approved'`，邮箱非空。
- 用户的 `user_data_download_membership` 为空（没买会员）。
- 同一邮箱只取最新一条申请，去重不分大小写。
- 排除：已退订的；本活动 tag 下已 `sent` 的。
- 活动 tag：`rd-approved-followup-2026-10`。

返回：

- dry run：`count`、`emails`、`episode_count`、`task_count`。
- 真实发送：`batch_id`、`sent`、`failed[]`、`remaining`。
- 每封发送完立即写 `marketing_email_stats`（`ON CONFLICT (email, campaign_tag)` 更新），失败也记录。

邮件内容：模板里的 `{{episode_count}}`、`{{task_count}}` 来自实时统计；两张图用内联方式（`cid:`）；按钮链接到 `https://prismax.ai/account`、`/robotic-data`；有 `%unsubscribe_url%` 退订链接。

**`POST /api/admin/marketing-email/sync-stats`**（Admin；必须带 `campaign_tag`，否则 400）

- 从 Mailgun `/events` 拉取 opened / clicked / unsubscribed / failed，最多翻 100 页。
- 每个（邮箱, 事件类型）取**最早**时间。只统计永久失败（`severity=permanent`）；原因为 `suppress-unsubscribe` 的算退订，其余算 hard bounce。
- 写回 `opened`、`clicked`、`unsubscribed`、`bounced` 及时间列，返回合计，含 `new_subscriptions`（发送后新开通订阅的人数）。

### 7.2 安全与合规风险（建议先于功能测试处理）

| 风险 | 说明 | 建议 |
| --- | --- | --- |
| **API Key 写死在代码里** | `MAILGUN_API_KEY_MARKETING` 明文提交到了仓库 | 视为已泄露：到 Mailgun 轮换该 key，改成环境变量 / 密钥管理，并清理历史 |
| 发送为同步串行 | 最多 100 封，每封 20 秒超时，请求可能很长 | 测试时关注网关超时；分批用 `limit` |
| 真实发送风险 | 一旦 `dry_run=false`，会给真实用户发信 | 测试环境只能用测试库和测试域名；严禁在生产数据上演练 |
| 退订与重复发送 | 依赖 `marketing_email_stats` 去重 | 重点验证（见 MKT-004、MKT-005） |

### 7.3 测试用例

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| MKT-001 | P0 | 权限 | 无 token、普通用户 token 调两个接口 | 401 / 403 `Admin access required` |
| MKT-002 | P0 | 默认是 dry run | 只传 `{}` 调 send | 不发信，不写统计表；返回 `dry_run: true`、数量与名单 |
| MKT-003 | P0 | 测试邮件 | 传 `test_email` | 只给该地址发 1 封；不写 `marketing_email_stats`；返回 `message_id`；邮件里图片正常显示、数字已被渲染 |
| MKT-004 | P0 | 收件人过滤 | 准备：已批准且无会员、已批准但有会员、未批准、已退订、本活动已发送、邮箱为空 | dry run 名单里只有"已批准且无会员且未退订且未发送过"的用户 |
| MKT-005 | P0 | 防重复发送 | 真实发送 2 封后，立刻再调一次 | 已 `sent` 的不会再出现；`remaining` 正确 |
| MKT-006 | P0 | 大小写与去重 | 同一邮箱大小写不同，或有多条申请 | 只出现一次，且取最新申请；排除名单大小写不敏感 |
| MKT-007 | P0 | 真实发送与落库 | `dry_run=false`，`limit=2`（沙箱环境） | 发出 2 封；`marketing_email_stats` 新增 2 行 `sent`；`batch_id` 一致；`remaining` = 总数 - 2 |
| MKT-008 | P1 | 单封失败不中断 | 让其中一个收件人发送失败（无效域名 / 模拟 Mailgun 报错） | 其余照常发送；失败的记 `failed` 并出现在 `failed[]`；之后可重发失败项 |
| MKT-009 | P1 | `limit` 校验 | `limit=0`、`-5`、`1000`、`abc` | `0`、`-5` 被修正到 1；`1000` 被截到 100；`abc` 返回 400 |
| MKT-010 | P1 | `dry_run` 取值 | `dry_run=false` 以外的值：`0`、`"false"`、`null`、不传 | 只有布尔 `false` 才会真实发送；其他都是 dry run。注意字符串 `"false"` 不会发送 |
| MKT-011 | P1 | 模板内容 | 渲染邮件 | 标题、按钮链接、π0.5 指南链接带 UTM、退订链接可点；`episode_count`、`task_count` 不为空 |
| MKT-012 | P1 | 邮件客户端兼容 | Gmail、Outlook、Apple Mail、手机端 | 布局正常；窄屏（≤620px）隐藏导航；暗色模式下可读 |
| MKT-013 | P1 | 同步统计 | 发送后，在 Mailgun 触发打开、点击；调用 `sync-stats` | 对应邮箱的 `opened`、`clicked` 及时间被写入；返回合计正确 |
| MKT-014 | P1 | 同步：退订与退信 | 触发退订和永久退信 | 退订写 `unsubscribed`；永久失败写 `bounced`，`bounce_type='hard'`，带 `bounce_reason`；临时失败被忽略 |
| MKT-015 | P1 | 同步幂等 | 连续调用两次 | 时间取最早值，不被后来的事件覆盖；合计不变 |
| MKT-016 | P1 | `campaign_tag` 校验 | 不传、传空串 | 400 `campaign_tag is required` |
| MKT-017 | P1 | 新增订阅统计 | 发送后用户购买会员 | `new_subscriptions` 计入；发送前就订阅的不计入 |
| MKT-018 | P2 | Mailgun 异常 | 断网 / key 失效 | send 与 sync 都返回 500 友好提示，日志有原因，不泄露 key |
| MKT-019 | P2 | 分页上限 | 事件超过 300 条 / 超过 100 页 | 翻页拉取；超过 100 页只处理前 100 页，需确认是否可接受 |
| MKT-020 | P0 | 密钥安全 | 检查代码与历史 | key 已轮换；代码不再有明文密钥；所有环境用环境变量 |

---

## 8. 回归与冒烟建议

| 区域 | 冒烟项 |
| --- | --- |
| Assign Episodes | 手动选 Episode → 确认添加；整任务选择；Reject 按钮仅对 `DERIVED_READY` 显示（`b003d4c` 的测试里有） |
| Orders | 创建、批准、交付、完成、取消；Job 增删；Episode 手动添加（ID 粘贴） |
| Order Delivery | 单 Episode 入队、重试；整个 Job 提交；目录列显示 `destination_directory`；Read highest ID |
| 数据管道目录 | Admin 的 Uploads 目录接口不传 `robot_type_id` 时与以前一致 |
| SDK / My Data | 创建包、下载包、额度计算、归档恢复 |
| Jobs | Jobs 表、Assigned Jobs、Drawer 打开与关闭 |
| 权限 | 所有新接口的 Admin 校验 |

## 9. 已知问题与待确认项

1. **Mailgun API Key 明文入库**（`38bbfe7`）：需立即轮换并改为环境变量。
2. **机器人类型 id 碰撞**：`data_machines.machine_id` 和 `data_sample_machines.machine_id` 共用 key 空间（ROB-009）。
3. **按小时选择不排除其他 Order 已占用的 Episode**（HRS-017）：需产品确认。
4. **调小 next ID 后的冲突保护**：已移除后端 409，依赖入队时取最大值与唯一索引（NEXT-004、NEXT-005）；`STG2-ENQ-009` 已过时。
5. **组织设置里去掉了 prefix 输入框**：已配置 prefix 的组织，保存时 prefix 是否保留，需要实测（NEXT-006）。
6. **`request_id` 客户端接入**：本批只改了后端，SDK / 营销站是否传 `request_id` 未确认（PKG-017）。
7. **营销邮件所需的表结构**：`marketing_email_stats` 等表不在本批 commit 里，测试环境需先确认。
8. 大包 `total_bytes_estimated` 在超过 200 条时只是估算，可能为 0；验收时不要拿它与精确大小比对。
