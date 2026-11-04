# 订单交付 Worker：逻辑说明与测试用例

> 更新：2026-10-23，按代码复核。对齐 backend `ef04889`、admin 前端 `c8e3180`  
> 范围：`app-prismax-rp-backend`、`app-prismax-rp`（`origin/testing`，作者 lanmanc）  
> 这是 VLA `DERIVED_READY` 之后的独立交付分支，与 PRIS-346 交付时长图表、旧的 `luma_mp4_delivery` 流水线无关。  
> 界面文案以前端代码为准。backend README 里的按钮名（`Run / retry selected` 等）是旧版。

| 仓库 | Commit | 北京时间 | 内容 |
| --- | --- | --- | --- |
| backend | `7df10fc` | 10-20 10:43 | 新增订单交付 worker 与测试部署支持 |
| backend | `2d89aef` | 10-20 12:20 | 对齐 Luma 缺 leader 的处理；补手工 IAM 文档 |
| backend | `ef04889` | 10-21 04:14 | testing 复用已有服务账号；IAM 脚本只剩桶授权 |
| admin 前端 | `cd4a5e5` | 10-20 10:33 | Admin 增加交付设置与监控 |
| admin 前端 | `4ac0e65` | 10-20 12:20 | 状态列显示被跳过的 gripper 转换 |
| admin 前端 | `c8e3180` | 10-22 05:29 | 简化交付控件和状态布局（按钮、文案、目的地编辑、旧目的地切换） |

---

## 1. 功能概述

组织（Organization）按 Luma 规则，把已 `DERIVED_READY` 且挂在订单（Order）上的 Episode 复制到客户 GCS 桶。

- 每条成功交付占一个**数字目录**（如 `103081/`），放三路视频和 MCAP。
- 不改原始文件、540p 预览、订单已有工时和 VLA 质检。
- Admin 在**组织**上配规则和默认目的地，在**订单**上选 Episode、看状态、重试失败项。
- 交付状态是每个 Episode 的状态，共五种，见 5.1 节。
- 自动入队默认关闭，只覆盖**切分时间**（环境变量 `ORDER_DELIVERY_AUTO_AFTER`）之后新建的 Episode，见 2.4 节。

```text
VLA worker 到 DERIVED_READY
   │ ORDER_DELIVERY_ENABLED=true 且 created_at ≥ ORDER_DELIVERY_AUTO_AFTER
   │ 且订单 production/delivering、组织已启用
   ▼
data_order_delivery 新增 pending 行，预占目录号 ◄── Admin 在订单面板勾选 not queued / failed
   ▼
Cloud Tasks → 私有 order_delivery_worker
   │ 再查资格 → 钉住源对象 generation → 下载 MCAP 并转换 → 写前再查一次
   │ MP4 / URDF 在 GCS 内服务端复制
   ▼
校验目的地每个对象的大小、CRC32C、归属
   ├─ succeeded：成功工时只计这一次
   └─ failed / 延迟 pending：目录号不变，可重试
```

---

## 2. 配置

### 2.1 数据库

手工执行 `app_prismax_user_management/order_management/sql/20261019_order_delivery.sql`。可重复执行，不插入交付行，不改历史 Episode。

| 对象 | 新增内容 | 含义 |
| --- | --- | --- |
| `data_organizations` | `order_delivery_config` | 交付配置：启用、Profile、默认桶和前缀、Verlet 邮箱 |
| `data_organizations` | `order_delivery_next_episode_id` | 下一个目录号。每次分配后加 1，只增不减，空表示未初始化。整个组织共用 |
| `data_orders` | `order_delivery_destination` | 订单的桶和前缀覆盖，空表示跟随组织 |
| 新表 | `data_order_delivery` | 交付记录，每个「订单 + Episode + 目的地」一行 |

### 2.2 组织配置

| 项 | 规则 |
| --- | --- |
| 启用 | 暂停后不再领新任务，已在复制的可以做完 |
| Profile | 固定 `luma` / `luma_mp4_v1`，订单不能单独改 |
| 桶和前缀 | 启用时桶名必填，未启用可全空。桶名：小写字母、数字、`.`、`_`、`-`，首尾为字母或数字，3 位以上，不接受 `gs://` 或路径。前缀：首尾 `/` 会被去掉，最长 500，不能有空段（`a//b`）、`.` 或 `..` 段、反斜杠、控制字符；`a.b` 合法 |
| 下一个目录号 | 启用时必须有，否则报 `Set the verified next Luma directory ID before enabling delivery.`；调小返回 409 `The next directory ID cannot be decreased.` |
| 来源 | 默认 `yun_mp4`，**不自动识别，只看上传者账号**。Verlet 邮箱（最多 200 个）保存时解析为唯一 `users.userid`，忽略大小写，匹配 `email`、`user_profile_email`、`linked_email` 任一字段。未知、对应多个账号、同一用户重复填的邮箱都拒绝保存。每次保存整体替换列表，不带 `overrides` 会清空 |
| 来源何时判定 | **入队时**用 Episode 上传者的 `user_id` 对邮箱列表，命中为 `verlet_mp4`，否则 `yun_mp4`，写入行的 `config.source_profile` 快照。worker 只读快照。改邮箱只影响之后新入队的行；普通 Retry 沿用旧快照，**Retry rules** 选 `Use latest Organization settings` 才重判 |
| 订单覆盖 | 只影响之后的新请求，换桶不改旧成功记录 |

### 2.3 目录号

目录号（`destination_episode_id`）只用来命名目录，与 Episode ID（如 EP-124576）无关。

- 预占的名字，不是成功条数。失败也占用，不回收、不回退。
- 新号 = max(组织起始号，该桶前缀在**数据库**里已分配的最大号 + 1)。不看桶里实际有什么，所以起始号填小可能撞上桶里已有目录。
- 两个组织共用同一桶前缀时号不重叠。
- 撞上已有目录不会覆盖：复制阶段发现目录里有不属于本条的对象，该行 `failed`（`destination_collision`，409，Copy 阶段），原有对象不动，号被占用。目录里只有本条自己先前写的对象时，重试会复用。

```text
gs://<bucket>/<可选前缀>/<目录号>/
  cam_high.mp4
  cam_left_wrist.mp4
  cam_right_wrist.mp4
  telemetry.webui.mcap
  <原始文件名>.urdf        # 仅当 Episode 有 URDF
```

不加订单子目录、完成标记或清单。

### 2.4 自动入队

需同时满足：

1. VLA worker 上 `ORDER_DELIVERY_ENABLED=true`
2. 带时区的 `ORDER_DELIVERY_AUTO_AFTER`（上线后不要往前改）
3. 组织已启用

| | 判断 | 处理 |
| --- | --- | --- |
| 切分之后 | `created_at` ≥ 切分时间 | 到 `DERIVED_READY` 后自动入队 |
| 切分之前 | `created_at` < 切分时间 | 不自动入队，只能手工勾选 |

- 看的是 Episode **创建时间**，不是到 `DERIVED_READY` 或挂到订单的时间。旧 Episode 之后才挂订单，仍算切分前。
- 目的是防止上线时把历史 Episode 全推到客户桶。没配切分时间则自动入队不生效。

**自动与手工的分工**

- 自动**只在到 `DERIVED_READY` 那一刻判断一次**，之后不重扫。`/dispatch` 只恢复已有行，不补建。
- 订单归属有两种来源：job 关联（`data_jobs.order_id` 非空且 job 未删）、订单的额外 Episode。两种都能自动入队，前提是 `DERIVED_READY` 之前已关联。
- 自动没接住的都归手工：`DERIVED_READY` 之后才挂订单、当时订单还是 Draft、切分前创建、当时组织未启用。
- 自动不重新入队 `failed`。瞬时错误由 worker 在原行上退避重试，用尽或内容不合法后 `failed`，需手工 Retry。
- 自动入队出错只记日志，不影响 VLA 状态，也不妨碍同一 Episode 投到其他订单。

---

## 3. 交付资格

全部满足才能交付，否则行上显示原因（`blocked_reason`），不能入队。自动和手工共用同一套检查，入队、worker 开始、写桶前各查一次。

| 条件 | 不满足时的原因 |
| --- | --- |
| 订单为 `production` 或 `delivering` | `Order must be in production or delivering.` |
| Episode 为 `DERIVED_READY` | `Episode is not DERIVED_READY.` |
| 该订单下没有坏数据报告 | `Episode was reported as bad data for this Order.` |
| 任务属于该订单 | `Episode task is not in this Order.` |
| 机器人与订单匹配 | `Episode robot does not match this Order.` |
| 有任务名且时长大于 0 | `Task label or positive duration is missing.` |
| 有原始桶、MCAP、视频目录 | `Raw source paths are missing.` |
| 仍关联该订单 | 入队时 `Episode is not associated with this Order.`；列表中 `Episode no longer exists or is no longer associated with this Order.`；执行时 `Episode was removed from this Order.` |

任务名取自任务的 `data_tasks.scenario`，写入 `/task_info`。时长取 `video_duration_hours × 3600`，也是成功工时来源。没有新的人工 QA 门或工时配额，不重跑 VLA 质检。

**入队规则**

- 手工一次 1～500 条，否则 `Select 1–500 Episodes.`；重复 id 只占一个目录号。
- 组织未启用：手工报 `Enable order_delivery for this Organization first.`，自动静默跳过。
- 起始号为空：`Next directory ID has not been initialized.`（界面启用必须有起始号，只有改库才会出现）。
- 已有且非 `failed` 的行跳过；成功行不能再选。
- 一次手工入队是**一个事务**：整体错误（409 `immutable_copy`、`destination_changed`）会让整批回滚，其他勾选项也不入队。资格不合格的只进 `blocked`，其余照常入队。

---

## 4. Luma 转换

源是原始 MP4 和 MCAP（不是 540p 预览）。MP4 只做服务端复制，MCAP 下载改写，写回前重新打开校验。

| # | 规则 |
| --- | --- |
| 1 | **文件改名**：三个相机变为 `cam_high.mp4`、`cam_left_wrist.mp4`、`cam_right_wrist.mp4`，MCAP 变为 `telemetry.webui.mcap`，URDF 按原名。可识别的名字（可带 `cam_`/`camera_` 前缀，忽略大小写）：`high`、`env`、`environment`、`overhead`、`left`、`left_wrist`、`right`、`right_wrist`。视频目录里**任何**认不出的 `.mp4`、两个文件映射到同一名都失败（`camera_name`/`ambiguous_files`）；缺视频或 MCAP 失败（`missing_files`）；URDF 路径存在但对象缺失（`source_missing`）；空文件或无 CRC32C（`source_file`）。均在 Source files 阶段 |
| 2 | **Gripper 归一化**：只改两条 leader（`/robot/arm_left_leader/joint_states`、`/robot/arm_right_leader/joint_states`）的 `position[6]`、`velocity[6]`。来源差异见 4.0。超出 `[0,1]` 超过 1e-6 的消息算「超范围」，**占比超过 1% 则失败**（`gripper_range`），否则夹到 0–1。非有限值、不支持的 CDR 失败。Follower 字节不变 |
| 3 | **相机 topic 改名**：只改三个 `camera_info` topic：`/robot/camera/cam_high/image_raw/compressed/camera_info` → `/robot/camera/high/…`，`cam_left` → `left_wrist`，`cam_right` → `right_wrist`。已是规范名可接受，撞名失败（`camera_topic`）。其他 topic 不改名。MCAP 必须含这三个 topic 和 `/task_info` 的消息，否则 `missing_topics` |
| 4 | **`/task_info` 规范化**：输出必须有非空的 `task`、`task_description`（等于任务名）、`serial_number`，不再含 `task_id`、`task_name`。其他消息、时间戳、schema、metadata、attachment 不变 |

转换后重新打开输出校验：消息数一致、无残留旧 topic、leader gripper 在 0–1、`/task_info` 合法，否则 `output_validation`。

### 4.0 两种来源的差异

| | Yun (`yun_mp4`) | Verlet (`verlet_mp4`) |
| --- | --- | --- |
| Gripper | 固定 (0, 1)，不读校准 | 读 MCAP `gripper_limits`：单位 `motor_radians`，左右各有 `_closed_rad`、`_open_rad`，跨度 ≥ 1e-6，否则 `calibration`。速度除以同一跨度 |
| `/task_info` 前置检查 | `serial_number` 或 `task_id` 必须是字符串，否则 `Missing string task serial.` | 无 |
| `/task_info` 输出 | 重命名：`task_name`→`task`，`task_id`→`serial_number`，`task_description` 设为任务名，`YAM-BIO-016` 补成 `YAM-BIO-B-016`，其他字段保留 | 整个重建，只含三项；`serial_number` 取 `subtasks[].description`，去掉 `BIO-NEW-xxxx ·` 前缀 |

**风险**：来源只由邮箱决定，没有格式校验。Verlet 漏填邮箱会走 Yun 规则：Verlet 的 `task_id` 是字符串 `"0"`，能过 Yun 的检查，输出校验也不拒绝多余字段，`/task_info` 这步可能不失败。只有 gripper 超范围超过 1% 才拦得住，若原始弧度值恰在 0–1 内会悄悄交付错误数据（读代码推断，见 ODL-RUN-010）。反向（Yun 误填成 Verlet）因缺 `gripper_limits` 会明确失败。

### 4.1 缺少 leader

某条 leader 没有消息就跳过该臂，不用 follower 代替。以下三种**都算成功**，其余规则照常，工时照计。

| `gripper_status` | 含义 | **Conversion details** 提示 |
| --- | --- | --- |
| `normalized` | 两条都有并已转换 | `Both leader grippers normalized to 0–1.` |
| `partial` | 只有一条 | `Gripper conversion applied to the available leader only.` |
| `skipped_no_leader` | 两条都没有 | `Gripper conversion skipped: no leader messages.` |

提示在状态列折叠项里，点开才看到；只要行有 `files.validation.gripper_status` 就显示（含复制开始后失败的行）。

Verlet 例外：校准在读消息前就校验，所以即使没有 leader，缺 `gripper_limits` 仍以 `calibration` 失败。Yun 不受影响。

`leader_messages` 记录两条 topic 各自的条数。云上核对样例：Order 22 的 EP-124576 没有 leader，成功后应出现 skipped 提示。

---

## 5. 状态、重试和工时

### 5.1 交付状态

不是订单状态，也不是 VLA 状态。

| 状态 | 界面显示 | 含义 |
| --- | --- | --- |
| `not queued` | `Not queued` | 未入队，无交付记录 |
| `pending` | `Queued` | 已入队等待，包括失败后延迟重试 |
| `processing` | `Processing` | worker 正在复制 |
| `succeeded` | `Copied` | 所有目的地对象校验通过，工时已计入 |
| `failed` | `Failed` | 失败，显示 stage 和原因，可手工重试 |

流转：`pending → processing → succeeded`，或 `failed`，或延迟后回 `pending`。

- 租约 3 分钟，每 30 秒续一次。丢租约的旧 worker 不能收尾，重复任务领不走进行中或已完成的行。
- 只有瞬时错误才自动重试：GCS 超时、500/503/429、RetryError、网络连接错误和超时。退避约 60 秒起翻倍，上限 1 小时，最多 5 次。用尽或内容不合法（相机名、校准、校验和不匹配等）直接 `failed`。
- worker 反复崩溃：租约过期且已领取 5 次的行，下一轮 `/dispatch` 清扫时变 `failed`，stage `worker`，`Worker stopped repeatedly. Retry from the Admin Portal.`
- stage 标签：`eligibility`（Eligibility）、`source`（Source files）、`transform`（Conversion）、`copy`（Copy）、`worker`（Worker）。写桶前的第二次资格检查发生在 Conversion 阶段，所以那时的资格失败显示为 `Conversion: …`，原因码仍是 `ineligible`。
- 手工入队后立刻请求 Cloud Tasks 派发，失败只记日志，由每分钟的 `/dispatch` 补发。`/dispatch` 只恢复已有行，不回填历史。

### 5.2 钉住源对象 generation

`generation` 是 GCS 对象的内容版本号，同名文件被覆盖后它会变。

1. **记录**：第一次处理时，对 MP4、MCAP、URDF 记快照（文件名、`generation`、大小、`crc32c`），存进行的 `files`。重试沿用，除非刷新规则（5.3）。
2. **按版本读取**：下载和复制都指定该 `generation`，下载后校验大小和 `crc32c`。
3. **效果**：处理中源文件被替换，要么读到记下的版本，要么因版本不匹配而失败，不会混用新旧版本。

### 5.3 重试方式

| 方式 | 目录号 | 规则与源 |
| --- | --- | --- |
| 自动重试 | 不变 | 沿用快照 |
| 手工 Retry，**Retry rules** 为默认 `Use rules from the original attempt` | 不变 | 沿用快照，尝试次数清零 |
| **Retry rules** 选 `Use latest Organization settings`（仅勾选了 `failed` 行时才出现下拉），且未 `copy_started` | 不变 | 刷新规则、来源、源 generation、任务、时长 |
| 已 `copy_started` 时选刷新 | 不变 | 409 `A partially copied delivery must retry its saved rules. Change rules only before copying starts.` 整批回滚 |
| 已成功 | 不再分配 | 不能再入队 |

### 5.4 工时统计

- 只对成功行 `COUNT` / `SUM(duration_seconds)`，失败和半成品为 0，订单原有工时不动。
- 当前与旧目的地分开统计，换桶不改旧记录。
- GCS 无原子目录提交，复制中桶里可能先有部分文件。以数据库 `succeeded` 为准。

### 5.5 订单被删、解除关联、换目的地

- 订单被删或 Episode 解除关联：目录号和记录保留，不能再入队。已在复制的可写完，对象不自动删除。`pending` 的行下一轮清扫变 `failed`（`Order or Episode was deleted.`）。
- 旧目的地只能看和重试已有失败行。过期页面不能把新 Episode 送到旧桶，报 `The destination changed. Refresh before queueing new Episodes; previous destinations allow retries only.`

---

## 6. 服务鉴权与 testing 环境 IAM

- **调用链**：浏览器只调 Admin 接口；user-management 验证 Admin 后，用自己的 Google 身份转发到私有服务。浏览器带的 `X-Order-Delivery-Admin-ID` 不被采用，actor 取已登录 Admin 的 `actor_id`。写操作（保存组织配置、保存订单目的地、读桶、入队）没有正整数 actor 返回 400 `A positive integer is required.`，不落库。
- **接口身份**：`/internal/*` 只认 `ORDER_DELIVERY_ADMIN_SERVICE_ACCOUNT`，`/dispatch`、`/tasks/*` 只认 `ORDER_DELIVERY_TASK_SERVICE_ACCOUNT`。两者可相同，testing 用同一个。token 缺失或无效返回 401，不在名单返回 403。
- **门户侧错误**：私有服务 401/403 被转成 `503` `order_delivery_unavailable`（`Order delivery service authentication failed. Check its service-account configuration.`），Admin 会话不失效。`ORDER_DELIVERY_WORKER_URL` 为空是 503 `Order delivery is not configured yet.`，连不上是 503 `Order delivery service is unavailable. Please retry.`
- **testing 身份**（`ef04889`）：运行时、Cloud Tasks 调用、admin proxy 都用已有账号 `1053158761087-compute@developer.gserviceaccount.com`，共用它已有的全部权限。`order-delivery-beta`、`order-delivery-task-beta` 不使用。部署脚本只写服务配置，不创建身份、不加 IAM binding。Cloud Run 保持私有。
- **Luma 桶授权**：缺的只有目的地桶的读写，由桶管理员手工执行，部署不会跑。脚本只给该账号在 `gs://prismax-raw-luma` 加 `roles/storage.objectViewer` 和 `roles/storage.objectCreator`，不授删除权限、不加项目级角色、不读密钥。Worker 只新建对象，不删除不覆盖。副作用：共用该账号的其他服务也获得这两个桶角色。旧的 `dependencies`、`invoker` 阶段已废弃，退出码 2。桶权限未就绪时，可先部署 worker 并保持自动入队关闭。

```sh
# 预览，只打印命令
ORDER_DELIVERY_IAM_ACCOUNT='YOUR_BUCKET_ADMIN_EMAIL' bash scripts/grant_order_delivery_testing_iam.sh bucket
# 执行
ORDER_DELIVERY_IAM_ACCOUNT='YOUR_BUCKET_ADMIN_EMAIL' bash scripts/grant_order_delivery_testing_iam.sh bucket --apply
```

---

## 7. Admin 界面

### 7.1 组织块

**位置**：Orders 后台 → **Organizations** → 点组织卡片 → 弹窗顶部折叠块 **Order delivery · Organization rules & destination**，展开时才请求。

| 元素 | 行为 |
| --- | --- |
| 表单字段 | `Enable order delivery for this Organization`；`Default bucket name`、`Next Luma directory ID`（启用时必填，ID 最小 1）；`Optional folder prefix`；`Verlet uploader emails` |
| 规则列表 | `Luma · 4 rules applied` 加四条文案（见下），组织未启用也显示 |
| **Read highest ID from bucket** | 桶名为空时禁用。读表单里当前的桶和前缀，不用先保存，不写库。有数字目录：`Highest existing directory: <最大号>. Suggested next ID: <建议号>. Save to apply.` 并填入输入框，建议号 = max(已保存起始号，最大号 + 1)。无数字目录：`No numeric directories found. Enter the agreed starting ID before enabling.`，不改输入框 |
| **Save order delivery settings** | 成功：`Order delivery settings saved. Existing deliveries keep their saved rules and destination.` |
| Verlet 邮箱 | 一行一个或逗号分隔；保存后显示 `email → user <id>`；提示其他上传者走 Yun |
| 自动入队说明 | **只看私有服务的 `ORDER_DELIVERY_AUTO_AFTER`**，与组织是否启用、`ORDER_DELIVERY_ENABLED` 无关。无切分时间：`Automatic delivery has not been enabled by the deployment. Manual selection remains available.` 有：`Automatic delivery applies to Episodes created on or after <本地时间>, when they reach DERIVED_READY and belong to an Order.` 末尾都有 `Historical Episodes are never automatically backfilled.` |
| 订单覆盖列表 | `ORD-<id>: gs://<bucket>/<prefix>` |

四条规则文案：

1. Rename MCAP/MP4 files to Luma requirements
2. Check leader gripper calibration and normalize to 0–1 when leader messages exist
3. Rename camera topics inside MCAP
4. Align /task_info fields inside MCAP

### 7.2 订单块

**位置**：Orders 后台 → 订单详情 → 折叠块 **Order delivery**（点开才请求），分 Destination、Delivery results、Episodes 三区。

**Destination 区**

- 显示当前 `gs://<bucket>/<prefix>/`，标签 `Organization default` / `Custom for this order` / `Previous destination · retries only`，以及徽标 `Enabled` / `Paused`（组织是否启用）。
- **Edit destination** 打开编辑表单：勾选 `Use a custom destination for this order`，填 `Order bucket name`（必填）和 `Order folder prefix`，**Save destination**，提示 `Destination saved. New deliveries will use this location.` 取消勾选保存则恢复跟随组织。**Cancel** 不保存草稿。查看旧目的地时没有 **Edit destination**。
- 订单有旧目的地的交付记录时，路径位置变成下拉：`Current: gs://…` 和 `Previous: gs://…`；没有则只显示路径。

**Delivery results 区**（只统计所选目的地）

- 四项：`Copied hours`、`Copied episodes`、`In progress`（pending + processing）、`Failed`。说明：`Only verified copies count toward delivery totals. Order hours are tracked separately.`
- 成功行有多个任务分组时出现 **View totals by task**。
- 没有单独的 Previous destination records 区，看旧桶数据用上面的下拉切到 `Previous: …`。

**Episodes 区**

- **Refresh** 手动刷新；有 `pending`/`processing` 时每 10 秒自动刷新。
- **筛选**：`Delivery status`（`All statuses`、`Not queued`、`Queued`、`Processing`、`Failed`、`Copied`）、`Task`（订单有多个任务时才出现）、目的地下拉。每页 50 条，`Previous`/`Next` 只在总数超过 50 时出现；翻页、换筛选、换目的地都清空勾选。
- **列**：勾选框、`Episode`（`EP-<id>`，单任务订单不重复显示任务名）、`Directory`（无则 `—`）、`Hours`、`Status`。
- **状态列**：状态徽标；失败行 `<Stage>: <错误>`；不合格行显示 `blocked_reason`；有 gripper 结果的行有折叠项 **Conversion details**（4.1）。
- **可勾选行**：无 `blocked_reason` 且状态为 `failed` 或 `not queued`。
- **全选**：表头复选框（悬停 `Select eligible episodes on this page`）。**单条核对不要用它。**
- **运行按钮**：没选 `Run selected`；全是 `not queued` 为 `Deliver <n> episode(s)`；全是 `failed` 为 `Retry <n> episode(s)`；混选 `Run <n> episodes`。没勾选或组织 `Paused` 时禁用。
- **Retry rules 下拉**：只在勾选了 `failed` 行时出现。`Use rules from the original attempt`（默认）/ `Use latest Organization settings`（仅复制未开始时可用）。取消所有 `failed` 勾选后回到默认。
- **运行结果提示**：`<n> episode(s) queued for delivery.`、`<m> already queued or copied.`、不合格的 `EP-<id>: <原因>`；都没有则 `No episodes were queued.`

---

## 8. 测试数据与环境

**环境**

- 迁移已执行；私有 worker、Cloud Tasks 队列、每分钟 `/dispatch` 调度器就绪。
- runtime 与两个 `*_SERVICE_ACCOUNT` 均为 compute 账号，且已有 `gs://prismax-raw-luma` 的 objectViewer / objectCreator。
- 桌面 Chrome，抓包看：
  - `GET/PUT /api/admin/organizations/<id>/order_delivery`
  - `POST /api/admin/order_delivery/inspect_bucket`
  - `GET/PUT /api/admin/orders/<ORD-id>/order_delivery`
  - `GET .../order_delivery/episodes`
  - `POST .../order_delivery/run`

**账号与订单**

- 组织两个：一个未启用；一个已启用、起始号已保存、目的地为专用测试桶。
- 订单两张：一张 `production`/`delivering`；一张 Draft 或 Complete。

**Episode**

| 类型 | 用途 |
| --- | --- |
| 合格且未入队 | 基础成功流程 |
| 被报告为坏数据 | 资格：坏数据 |
| 任务或机器人不匹配、时长为 0 | 资格：其他原因 |
| 已 `succeeded` | 不能再选、不重复分配 |
| `failed` 未 `copy_started` | 重试保持目录号 |
| `failed` 已 `copy_started` | 不能刷新规则 |
| 没有 leader（EP-124576） | `skipped_no_leader` |
| 只有单侧 leader | `partial` |
| Yun 上传、Verlet 上传 | 两种来源规则 |
| 切分时间前后各一条新建 Episode | 区分自动和手工入队 |

**第一次真实写桶**：先用面板用例确认配置，再按 README 的 Order 22 / EP-124576 路径只选一条运行，不要用表头全选。桶权限未就绪时，第一次写入不能算通过。

---

## 9. 测试用例

优先级：P0 必测 / P1 重要 / P2 补充。模块：CFG 组织配置、ENQ 入队、RUN 复制与转换、DST 目的地、UI 界面、AUTH 鉴权、IAM 桶授权、LIFE 生命周期。

| ID | 模块 | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
| --- | --- | --- | --- | --- | --- | --- |
| ODL-CFG-001 | CFG | P0 | 未启用时可看规则，不能跑 | 组织未启用；订单上有合格 Episode | 打开组织块和订单块，勾选一条 `Not queued` | 组织块列出四条规则。订单块显示 `Paused`，运行按钮禁用。若部署没设 `ORDER_DELIVERY_AUTO_AFTER`，组织块另有 `Automatic delivery has not been enabled by the deployment…`（与组织是否启用无关，订单块没有） |
| ODL-CFG-002 | CFG | P0 | 读桶不保存，保存后才生效 | 测试桶已有数字目录；表单号与建议值不同 | 点 **Read highest ID from bucket**，不保存，刷新；再读一次并 **Save order delivery settings** | 读桶提示含 `Highest existing directory`、`Suggested next ID`、Save to apply。刷新后号回到保存前。保存后再打开为新值 |
| ODL-CFG-003 | CFG | P1 | 空桶必须手填起始号 | 桶内无数字目录 | 点 Read highest ID | 提示 `No numeric directories found. Enter the agreed starting ID before enabling.` 不自动填号 |
| ODL-CFG-004 | CFG | P1 | 桶名和前缀校验 | 组织设置可编辑 | 分别保存：`gs://my-bucket`、过短桶名、含大写桶名、前缀 `../x`、前缀 `a//b`；再保存合法桶名 + 空前缀、前缀 `a.b` | 前五种失败，配置不变（桶名 `Enter a valid GCS bucket name without gs:// or a path.`，前缀 `Invalid destination prefix.`）。`a.b` 合法；首尾 `/` 被去掉。界面不要求填 `gs://` |
| ODL-CFG-005 | CFG | P1 | Verlet 邮箱 | 一个邮箱对应唯一用户；另一个不存在或对应多个用户 | 两个都填保存；再只留唯一的保存 | 前者被拒绝不写入。后者保存后显示 `email → user <id>`，该用户的 Episode 走 Verlet，其他走 Yun |
| ODL-CFG-006 | CFG | P2 | 未改动的起始号不回写 | 保存后分配器又增加了号；表单仍显示旧号且未改该框 | 只改邮箱，保存 | 请求体不带 `next_episode_id`，库里的号保持分配器增加后的值 |
| ODL-CFG-007 | CFG | P1 | 起始号不能调小 | 组织已有起始号 | 用表单或接口改成更小的值保存 | 409 `seed_conflict`，`The next directory ID cannot be decreased.` 库里不变 |
| ODL-CFG-008 | CFG | P1 | 启用必须有起始号 | 组织没有起始号 | 勾选 Enable，不填号，保存 | `Set the verified next Luma directory ID before enabling delivery.` 配置不保存 |
| ODL-CFG-009 | CFG | P2 | 订单目的地覆盖 | 已启用组织下有订单 | 点 **Edit destination**，勾选 `Use a custom destination for this order`，填桶和前缀，**Save destination**；再编辑，取消勾选保存；另测 **Cancel** | `Destination saved. New deliveries will use this location.` 覆盖后标签 `Custom for this order`，取消后 `Organization default`。**Cancel** 不保存。旧成功记录不变 |
| ODL-CFG-010 | CFG | P1 | 邮箱匹配范围与大小写 | 某用户的 `linked_email` 或 `user_profile_email` 与登录 `email` 不同 | 用该用户的三种邮箱（大小写混写）各保存一次 | 三种都能保存且指向同一用户。同一用户的两个邮箱同时填，第二个被拒（`Duplicate uploader override.`） |
| ODL-CFG-011 | CFG | P1 | 保存是整体替换邮箱列表 | 组织已存一个 Verlet 邮箱 | 清空邮箱框保存；或接口 PUT 不带 `overrides` | 列表清空，该用户之后新入队的走 Yun。已入队的行快照不变 |
| ODL-CFG-012 | CFG | P2 | 桶名只在启用时必填 | 组织未配桶 | 不勾 Enable，桶和前缀留空保存；再勾 Enable、桶留空保存 | 第一次成功。第二次被拒：浏览器先提示必填，接口报 `Enter a valid GCS bucket name without gs:// or a path.` |
| ODL-ENQ-001 | ENQ | P0 | 手工只跑勾选的合格 Episode | 组织已启用；当前页有一条合格 not queued、一条 failed、一条 succeeded、一条带 blocked_reason | 点表头全选，再点运行按钮 | `Copied` 行和有阻塞原因的行勾选框禁用。按钮 `Run 2 episodes`，只含 `Not queued` 和 `Failed`。两条变 `Queued`，提示 `2 episodes queued for delivery.` 已 `Copied` 的目录号不变 |
| ODL-ENQ-002 | ENQ | P0 | 不合格原因可见且不能入队 | 准备第 3 节每种不合格 Episode | 逐条看状态列；只勾选其中一条发 run；再用接口 POST 这些 id | 每条显示对应英文原因，不产生 pending 行。接口放进 `blocked`，原因相同 |
| ODL-ENQ-003 | ENQ | P0 | 订单状态限制 | Draft 或 Complete 订单，上有本来合格的 Episode | 打开面板尝试 run | `Order must be in production or delivering.` 不入队 |
| ODL-ENQ-004 | ENQ | P1 | 自动入队只覆盖切分后 | `ORDER_DELIVERY_ENABLED=true` 且 `ORDER_DELIVERY_AUTO_AFTER` 已设。切分前后各一条，在已启用组织的 production 订单上并达到 `DERIVED_READY` | 等自动入队；再对切分前那条手工 Run | 切分后的出现 pending 或后续状态。切分前的保持 not queued，手工 Run 后才入队 |
| ODL-ENQ-005 | ENQ | P1 | 之后才挂订单的旧 Episode 不自动入队 | Episode 切分前已 `DERIVED_READY`，之后才关联订单 | 关联后等调度，不手工 Run | 不出现交付行，面板里是 not queued |
| ODL-ENQ-006 | ENQ | P1 | 一次 1～500 条 | 订单已有合格 Episode | 接口 POST 0 条、501 条、含重复 id 的合法列表 | 0 和 501 条失败 `Select 1–500 Episodes.` 重复 id 只占一个目录号 |
| ODL-ENQ-007 | ENQ | P2 | 起始号为空 | 组织已启用但 `order_delivery_next_episode_id` 为空（需开发改库构造，界面做不到） | 手工 Run 或接口调用 | `Next directory ID has not been initialized.` 不产生交付行 |
| ODL-ENQ-008 | ENQ | P2 | 重复 Run 被跳过 | 一条已 pending 或 succeeded 的 Episode | 接口再次 POST 同一个 id | 进 `skipped`，不新增行，目录号不变。面板里这类行不可勾选，只有接口或过期页面会触发，提示 `1 already queued or copied.` |
| ODL-ENQ-009 | ENQ | P0 | 邮箱决定来源，入队时快照 | 组织已启用。用户 A 在 Verlet 列表，用户 B 不在。各有一条合格 not queued | 两条一起 Run，查 `config.source_profile`；从列表删掉 A 并保存；A 的行失败后普通 Retry；再把 **Retry rules** 选 `Use latest Organization settings` 重试（未 `copy_started`） | A 为 `verlet_mp4`，B 为 `yun_mp4`。删邮箱后普通 Retry 仍是 `verlet_mp4`，刷新规则后变 `yun_mp4` |
| ODL-ENQ-010 | ENQ | P1 | 额外加入订单的 Episode 也自动入队 | 自动入队开启，组织已启用，订单 production。切分后创建的 Episode，在 `DERIVED_READY` 之前被加为订单的额外 Episode | 让它到 `DERIVED_READY`，等自动入队 | 出现 pending 或后续状态，与 job 关联的一致 |
| ODL-ENQ-011 | ENQ | P1 | `DERIVED_READY` 时订单不合格，之后改好也不补入 | 自动入队开启，组织已启用。订单当时是 Draft，Episode 此期间到 `DERIVED_READY` | 订单改 production，等一两个调度周期，不手工 Run；再手工 Run | 改状态后仍是 not queued，无交付行。手工 Run 后入队 |
| ODL-RUN-001 | RUN | P0 | 成功目录和工时 | 一条时长已知的合格 Episode，三路相机名可识别，含 MCAP | 只勾选这一条 Run，刷新到成功 | `Copied`；**Conversion details** 为 `Both leader grippers normalized to 0–1.`（两条 leader 都有消息时）。目录名为 Directory ID，含三个 MP4 和 `telemetry.webui.mcap`，有 URDF 才多一个。成功小时增加该 Episode 时长，订单原有工时不变。不能再勾选 |
| ODL-RUN-002 | RUN | P0 | 没有 leader 仍成功 | EP-124576 或另一条两条 leader 都无消息的合格 Episode | Run 到成功 | `Copied` 而非 `Failed`。**Conversion details** 有 `Gripper conversion skipped: no leader messages.` 工时计入，`gripper_status=skipped_no_leader` |
| ODL-RUN-003 | RUN | P1 | 只有一条 leader | 合格 Episode 只有一侧 leader | Run 到成功 | `Copied`，**Conversion details** 为 `Gripper conversion applied to the available leader only.` `gripper_status=partial` |
| ODL-RUN-004 | RUN | P1 | 相机名或校准不合法则失败 | 一条 MP4 名无法识别；一条 Verlet 缺 `gripper_limits`（或超范围的 leader 消息占比超过 1%） | 分别 Run | `Failed`，显示 `<Stage>: <原因>`：相机名为 `Source files: Unrecognized MP4 camera name: …`（`camera_name`），缺校准为 `Conversion: …`（`calibration`）。不计工时，目录号保留 |
| ODL-RUN-005 | RUN | P1 | 失败重试保持目录号 | 一条 `failed` 且未 `copy_started` | 默认规则 Retry；修好原因后再 Retry | 两次同一个 Directory ID。原因未消除仍 failed，消除后成功，号不变 |
| ODL-RUN-006 | RUN | P1 | 已开始复制不能换规则 | 一条 `failed` 且 `files.copy_started` 为 true；另有一条普通 `failed` 或 `Not queued` | 同时勾选两条，**Retry rules** 选 `Use latest Organization settings`，运行 | 409 `A partially copied delivery must retry its saved rules. Change rules only before copying starts.` 整批回滚，另一条也没入队。快照和目录号不变 |
| ODL-RUN-007 | RUN | P1 | 复制前再查一次资格 | 一条 pending 的 Episode，在 worker 写桶前被报告为坏数据或解除关联 | 等这一轮执行结束 | 不会成功。该行 `Failed`，原因码 `ineligible`（写桶前的二次检查显示 `Conversion: …`，开始时的显示 `Eligibility: …`），文案为第 3 节原因之一（解除关联为 `Episode was removed from this Order.`）。已写出的对象不会被自动删除 |
| ODL-RUN-008 | RUN | P1 | MCAP 转换结果正确 | 一条成功的 Episode，能下载目的地 MCAP 并用工具查看 | 对比源与目的地 MCAP | 三个 `camera_info` topic 变为 `/robot/camera/high/…`、`left_wrist/…`、`right_wrist/…`，不再有 `cam_high`、`cam_left`、`cam_right`，其他 topic 名不变。`/task_info` 按来源见 4.0，`task_description` 等于任务的 `scenario`。Gripper 在 0–1。Follower 消息和其他 topic 内容不变 |
| ODL-RUN-009 | RUN | P2 | 瞬时错误自动重试（需开发制造存储错误） | 一条 pending，调度器在运行 | 制造一次瞬时错误后观察 | 回到 `pending` 按退避重试，最多 5 次，目录号不变。恢复后成功，用尽则 `failed` 可手工重试 |
| ODL-RUN-010 | RUN | P0 | Verlet 数据漏填邮箱（误走 Yun） | 一条 Verlet 真实样本，上传者**不在**邮箱列表；测试桶 | 只勾选这一条 Run，到终态后下载目的地 MCAP，对比 gripper 和 `/task_info` | 预期失败（`gripper_range` 等）。若成功则记缺陷：查 gripper 是否仍是原始弧度值，`/task_info` 是否 `serial_number="0"` 或带 `operator`、`skill`、`object`、`subtasks` 多余字段 |
| ODL-RUN-011 | RUN | P1 | 两种来源的 `/task_info` 与 gripper | 一条 Yun 成功样本，一条 Verlet 成功样本（邮箱已填，MCAP 有 `gripper_limits`） | 各自 Run 到成功，用 MCAP 工具看目的地文件 | Yun：gripper 在 0–1，`task_id` 变 `serial_number`。Verlet：gripper 按各臂校准归一化，`/task_info` 只有三项，`serial_number` 是子任务文字且无 `BIO-NEW-xxxx ·` 前缀 |
| ODL-RUN-012 | RUN | P1 | Verlet 无 leader 且缺校准 | Verlet 邮箱已填；一条 Episode 两条 leader 都无消息，MCAP 缺 `gripper_limits` | Run | `Failed`，Conversion 阶段，`calibration`。有 `gripper_limits` 的同类样本则成功并显示 skipped 提示 |
| ODL-RUN-013 | RUN | P1 | 源文件不完整或多余 | 三条 Episode：视频目录多一个认不出的 `.mp4`（如 `depth.mp4`）；缺一个相机视频；MCAP 缺某个 `camera_info` topic 或 `/task_info` | 分别 Run | 前两条 `Failed`，`Source files: …`（`camera_name` / `missing_files`），不写桶。第三条 `Failed`，`Conversion: Missing required MCAP messages: …`（`missing_topics`）。都不计工时，号保留 |
| ODL-DST-001 | DST | P0 | 换桶后新旧工时分开 | 旧桶已有成功行。把订单或组织目的地改成新桶并保存 | 看四项指标；在目的地下拉选 `Previous: gs://<旧桶>/…`；回 `Current` 对新 Episode Run | `Current` 的指标只计新桶。`Previous` 标签为 `Previous destination · retries only`，指标和行是旧桶的，小时和条数保留。新 Episode 进新桶 |
| ODL-DST-002 | DST | P1 | 旧桶只能重试旧失败行 | 旧桶有一条 failed，新桶是当前目的地 | 下拉切到 `Previous: …` 重试那条；再用接口 POST run，带旧桶 `target` 送一条从未入队的 Episode（旧视图只列已有行，界面选不到） | 旧失败行重试仍用原目录号。新 Episode 被拒，文案含 `The destination changed` |
| ODL-DST-003 | DST | P1 | 共用桶时目录号不重叠 | 两个已启用组织的桶和前缀相同，起始号已保存 | 各提交一条新 Episode | 两个 `destination_episode_id` 不同，且都不小于入队前该桶的最大号 |
| ODL-DST-004 | DST | P1 | 起始号填小，撞上已有目录 | 测试桶已有目录 `<N>/`，内含非本条的对象；库里该桶前缀没有更大的已分配号；组织起始号设为 `<N>` | 对一条合格 Episode 运行 | 分到 `<N>`，复制阶段失败 `Copy: Destination directory already has unrelated objects.`（`destination_collision`）。桶里原有对象不动。号被占用，下一条分到 `<N+1>`，不计工时 |
| ODL-UI-001 | UI | P2 | 进行中自动刷新 | 至少一条 pending 或 processing | 打开订单块，不点 Refresh，等约 10 秒 | 列表自动更新。全部离开 pending/processing 后不再按此间隔请求 |
| ODL-UI-002 | UI | P2 | 分页和筛选 | 订单有超过 50 条 Episode，多个任务和多种状态 | 勾选几行后翻页；再切换 Delivery status、Task、目的地下拉 | 每页 50 条，`Previous`/`Next` 只在超过 50 时出现。翻页和换筛选都清空勾选，结果与所选一致。`Task` 筛选只在多任务时出现，目的地下拉只在有旧记录时出现 |
| ODL-AUTH-001 | AUTH | P1 | 未登录和管理员会话 | 无 token；普通用户 token；有效 Admin token | 分别调组织 order_delivery GET | 前两种被拒，Admin 正常。私有服务 401/403 被转成 `503` 时，Admin 页面不跳回登录 |
| ODL-AUTH-002 | AUTH | P2 | 私有服务未配置 | 环境里没有 `ORDER_DELIVERY_WORKER_URL` | Admin 打开组织交付块 | `503` `order_delivery_unavailable`，`Order delivery is not configured yet.` |
| ODL-AUTH-003 | AUTH | P1 | 浏览器不能指定 actor | 有效 Admin 登录；抓包工具可改请求头 | 保存组织设置或 Run 时，把 `X-Order-Delivery-Admin-ID` 改成别人的 id | 仍记在当前登录 Admin 名下，伪造的头不进入私有服务 |
| ODL-AUTH-004 | AUTH | P1 | 共享身份仍要 actor | admin 与 task 为同一个 compute 账号；能直接调私有服务或看访问日志 | 用该身份 GET `/internal/organizations/<id>`、POST `/dispatch`、POST `/tasks/<id>`；再 PUT 组织配置且不带正整数 actor；换无关服务账号重复 GET 和 `/dispatch` | 前三个 200。缺 actor 的 PUT 为 400 `A positive integer is required.`，配置不变。无关账号的 GET 和 `/dispatch` 为 403 |
| ODL-IAM-001 | IAM | P1 | 只给 Luma 桶两个角色 | 桶管理员账号，有权查看 `gs://prismax-raw-luma` 的 IAM | 不带 `--apply` 跑脚本；确认后加 `--apply`；查看 compute 账号的角色 | 预览只打印两条 `gcloud storage buckets add-iam-policy-binding`，权限不变。执行后有 `roles/storage.objectViewer` 和 `roles/storage.objectCreator`，没有删除角色 |
| ODL-IAM-002 | IAM | P2 | 旧阶段已废弃 | 同上脚本 | 参数用 `dependencies`、`invoker`，带或不带 `--apply` | 退出码 2，提示只能用 `bucket`，不新增 binding |
| ODL-IAM-003 | IAM | P1 | 部署不改身份和 IAM | testing 部署日志；Cloud Run 服务 `app-prismax-order-delivery-beta` 配置 | 核对运行时服务账号和两个 `*_SERVICE_ACCOUNT` 环境变量；日志搜 `add-iam-policy-binding` | 三者都是 compute 账号。日志里没有 IAM binding 命令，也没创建 `order-delivery-beta`、`order-delivery-task-beta` |
| ODL-IAM-004 | IAM | P2 | 未授权时错误可见 | 授权前的环境（或临时撤掉桶权限的测试桶） | 对该桶点 **Read highest ID from bucket**；再对一条合格 Episode Run | 读桶报 `Unable to inspect bucket. Check the name and worker read/list permissions.` Run 的结果为 failed，行上显示 stage 和错误，不会静默成功 |
| ODL-LIFE-001 | LIFE | P1 | 删除订单后不再入队 | 订单有一条 succeeded、一条 not queued | 按现有永久删除流程删除订单 | succeeded 的目录和记录保留，工时口径不变。不能再对该订单 Run。进行中的复制可写完，桶对象不自动删除 |
| ODL-LIFE-002 | LIFE | P2 | 暂停组织 | 组织已启用；一条 pending 未被领走，一条 processing | 取消 Enable 并保存 | 未领走的不再开始，正在复制的可成功。暂停期间新的 Run 被拒 `Enable order_delivery for this Organization first.` |
| ODL-LIFE-003 | LIFE | P2 | 删除的 pending 源变可见失败 | 一条 pending，其 Episode 或订单关联被删除 | 等下一轮调度清扫 | 变 failed，`Order or Episode was deleted.` 不再被领取 |

---

## 10. 注意事项

1. 交付不改 VLA 状态，出错也不会把 Episode 从 `DERIVED_READY` 打回。
2. 读桶、保存组织设置、入队是三件独立的事，只读桶不会改下一个号。
3. 成功以目的地对象校验为准，不看桶里有没有文件名。没有 leader 的成功行照常计工时，工时等于该 Episode 时长。
4. 同一 Episode 在不同订单里各自独立交付，不共用目录。
5. testing 的 runtime、task、admin proxy 是同一个账号，各接口仍按配置的邮箱校验。部署不创建账号、不加 IAM，桶授权由桶管理员手工执行，默认只预览。
