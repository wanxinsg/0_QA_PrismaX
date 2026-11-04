# PRIS-398 Expert QA 永久拒绝 Episode（QC Reject）：逻辑分析与测试用例

> 分析日期：2026-10-27（UTC+8）  
> 范围：`app-prismax-rp`（`src/components/RoboticData/*`、`src/components/Data/UploadDashboard/*`）、`app-prismax-rp-backend`（`app_prismax_data_pipeline`、`app_prismax_data_worker`、`app_prismax_preview_worker`）、`prismax-marketing-rp`（`components/robotic-data/*`）  
> 作者 lanmanc。四个提交都在 `testing` 分支：前三个作者时间 `2026-10-26 18:21:03 -0400`（北京时间 **2026-10-27 06:21**）；第四个（后端补丁 `5dd0b78`）是 **2026-10-27 13:12**，**修改了“谁是 Expert QA”的判定方式**，见 2.2、4.3 和第 8 节变更记录。  
> 术语：需求标题叫 “QC reject”，代码和界面里叫 **Expert QA 拒绝 / `QA_REJECTED`**，下文统一称“QA 拒绝”。  
> 这次新增的能力：拥有 **Expert QA** 角色的管理员，可以对一个 `DERIVED_READY` 的 Episode 做 **永久拒绝**，必须写原因。被拒 Episode 立刻从可用数据、预览、下载、订单交付里消失，不可恢复；上传者（Operator）能看到原因和时间，并且可以回看视频；客户在 My Data 里看到“不可用”。

| 仓库 | Commit | 时间（北京时间） | Message | 改动 |
| --- | --- | --- | --- | --- |
| 市场站 `prismax-marketing-rp` | [`1223525`](https://github.com/PrismaXAI/prismax-marketing-rp/commit/1223525af7975fc2825639b3220b6276ff2673ae) | 2026-10-27 06:21 | Disable access to QA rejected episodes in My Data | 3 个文件，+23 / −7 |
| 前端 `app-prismax-rp` | [`b8f7e00`](https://github.com/PrismaXAI/app-prismax-rp/commit/b8f7e00da13ffe508eff376b9f45fbe4886289fd) | 2026-10-27 06:21（提交 06:23） | Add Expert QA episode rejection controls and operator feedback | 13 个文件，+355 / −36 |
| 后端 `app-prismax-rp-backend` | [`fd49612`](https://github.com/PrismaXAI/app-prismax-rp-backend/commit/fd49612c6a954ff41e9ca53638f58d45d88c7f5d) | 2026-10-27 06:21（提交 06:25） | Add permanent episode rejection by Expert QA | 14 个文件，+717 / −44 |
| 后端 `app-prismax-rp-backend`（补丁） | [`5dd0b78`](https://github.com/PrismaXAI/app-prismax-rp-backend/commit/5dd0b783889dd5ea1098bf1dd304f3266f5ea601) | 2026-10-27 13:12（提交 13:14） | Resolve Expert QA rejection access from authenticated admin wallet | 4 个文件，+105 / −44 |

四个提交都已在各自 `origin/testing`。后端部署前仍要手工执行一次 SQL 迁移（建表和触发器，见 4.3）；**不再需要**手工把管理员映射到用户（`5dd0b78` 之后改为按登录钱包自动匹配）。

---

## 1. 业务目标

1. 只有 Expert QA 管理员能拒绝，拒绝后不可恢复，必须填写原因（最多 2000 字符）。
2. 被拒 Episode 立即退出所有“可用数据”场景：预览、管理员下载、订单交付、SDK 下载包、My Data 选择 / 预览 / 下载。
3. Operator（上传者）能看到原因和时间，**看不到是谁拒绝的**；上传者本人和管理员可以回看被拒视频。
4. 管理员在 Uploads 标签页可以用 `QA rejected` 筛选单独查看被拒数据。
5. 拒绝不影响同一 Upload 里其他 Episode 的状态、QA 分数和已有交付记录。

---

## 2. 状态模型与核心规则

### 2.1 状态

`data_episodes.status` 新增终态 **`QA_REJECTED`**：

```
DERIVED_READY ──(Expert QA 拒绝)──▶ QA_REJECTED   （终态，数据库触发器禁止改回）
```

- 只允许从 `DERIVED_READY` 进入；其他状态（`DERIVED_VALIDATION_FAILED`、`PENDING`、`UPLOADED` 等）一律 409。
- 数据库触发器 `protect_episode_qa_rejection`：已是 `QA_REJECTED` 的不能改状态；改成 `QA_REJECTED` 必须已有审计记录。
- 审计表 `data_episode_rejections` 追加式：禁止 UPDATE / DELETE（触发器 `protect_episode_rejection_audit`），`episode_id` 唯一。
- 与 QA 分数、客户拒绝（`data_order_reported_episodes`）**相互独立**。在 Jobs 阶段判定里，`QA_REJECTED` 优先级最高。

### 2.2 谁能拒绝

> **口径已变（`5dd0b78`）**：最初版本靠手工维护的 `admin_whitelist.user_id` 把管理员绑定到用户；补丁之后**不再读取 `user_id`**，改成用管理员登录时验证过的钱包去匹配用户。

后端 `expert_rejection_identity(conn, admin_id, wallet_address)` 同时满足才通过：

1. 请求带有效管理员 JWT，且 JWT 里的钱包（`get_jwt_identity()`）在 `admin_whitelist` 里（得到 `admin_id` 和 `wallet_address`）；
2. `admin_whitelist.wallet_address` **等于** JWT 钱包，且不是空串；
3. 存在 `users.solana_receive_address` **等于** 这个钱包的用户。匹配是**精确匹配、区分大小写**（Solana 地址区分大小写）；
4. 匹配到的用户**必须恰好 1 个**。如果历史数据里有多个用户用了同一个钱包，一律不授权（不会随便挑一个）；
5. 该用户的 `qa_role`（去空格、转小写）等于 `expert qa`；
6. 被拒 Episode 的上传者不是这个用户（**不能拒绝自己上传的数据**）。

任何一条不满足都是“关闭”（fail closed）：`can_reject=false` 或 403。接口入参里的 `user_id`、`wallet_address`、`admin_id` 一律忽略，身份只来自 JWT。权限在持有行锁之后会用**同一个钱包再校验一次**，防止中途改角色或改钱包后沿用旧授权。

审计表里的 `rejected_by_user_id` 是匹配到的用户（例如 `users.userid=37`），`rejected_by_admin_id` 是 `admin_whitelist.admin_id`（例如 `6726`）。

### 2.3 拒绝事务做了什么

`reject_episode` 在同一事务里按“先 Upload 后 Episode”的锁顺序执行（与 QA 提交顺序一致，避免死锁）：

| 步骤 | 行为 |
| --- | --- |
| 1 | Episode 不存在 → 404 `Episode not found` |
| 2 | 锁 `data_uploads`、`data_episodes`，再锁并重新校验 Expert QA 身份 → 否则 403 `Expert QA access required` |
| 3 | 上传者 = 当前用户 → 403 `You cannot reject your own uploaded data` |
| 4 | 已是 `QA_REJECTED` → **幂等**，返回首次的原因和时间，不覆盖，HTTP 200 |
| 5 | 状态不是 `DERIVED_READY` → 409 `Only DERIVED_READY episodes can be rejected` |
| 6 | 插入审计（原因、`rejected_by_user_id`、`rejected_by_admin_id`），`status='QA_REJECTED'` |
| 7 | `data_preview_episodes.is_displayed=FALSE`（保留文件，只下架展示） |
| 8 | 若存在 `data_order_delivery` 表：该 Episode 下 `pending` 的交付改为 `failed`，`error_stage=eligibility`，`error_code=QA_REJECTED`，`error_message='Episode was permanently rejected.'` |

响应：`{success:true, data:{episode_id, status:'QA_REJECTED', rejection:{reason, rejected_at}}}`。**不返回审核人身份**。

---

## 3. 前端行为

### 3.1 管理员端（`app-prismax-rp`）

| 位置 | 行为 |
| --- | --- |
| 权限探测 | 管理员 token 变化时请求 `GET /data/admin/episode-rejections/access`，`can_reject === true` 才显示拒绝入口；请求失败按 `false` 处理；换 token 会先清掉旧状态和打开的弹窗 |
| 入口 | 页面路径：管理后台 `AdminPortal` → 顶部 **`Data Download`** 标签 → 页内两个子标签。<br>① **`Uploads`** 子标签：每个 Episode 小卡片的文字区里有 `Reject episode` 红色小按钮，位于 `Select for download` 复选框下方、机械臂名称上方（仅 `canReject` 且 `status==='DERIVED_READY'`）。<br>② **`Assign Episodes to Orders`** 子标签：先选订单并展开 Task，每个 Episode 卡片的**预览区**里有一个 `Reject episode` 按钮，紧挨着右上角的勾选框和 `In Order` 角标（`OrderEpisodeBrowser` 的 `onRejectEpisode`；前端不判断 Episode 状态）。<br>**Episode 详情弹窗里没有这个按钮。** 点击按钮时会先关掉已打开的详情弹窗（如有），再打开拒绝弹窗，并且不会触发卡片本身的“打开详情” |
| 拒绝弹窗 `EpisodeRejectionModal` | 标题 `Reject episode <id>`；提示“永久移除，不可恢复”；`Reason (visible to the operator)` 文本框，必填，`maxLength=2000`；按钮 `Cancel` / `Permanently reject`（原因为空或提交中置灰，提交中显示 `Rejecting…`）。提交 `POST /data/admin/episodes/<id>/reject`，body 为去首尾空格的 `{reason}`，带 `Bearer <adminToken>`；失败在 `role=alert` 显示后端 `msg`，弹窗和已填内容保留 |
| 拒绝成功后的联动 | 关闭弹窗和 Episode 详情；从右侧 Browser Download 选择中移除；从订单“已选 / 已分配”列表和详情里移除；订单 Episode 列表刷新；预览缓存清空；Uploads 列表从第一页重新加载 |
| `QA rejected` 筛选 | `AdminUploadFilters` 新增 pill，和 `Failed only` **互斥**（开一个会关另一个）；请求带 `qa_rejected_only=true` 且 `failed_only=false`；此模式不请求预览、不显示 `Select for download`、不再按 Upload 状态过滤 |
| 被拒卡片 | 徽章 `QA rejected`；显示原因和拒绝时间；`Review video` 按钮（展开后加载 `GET /data/episodes/<id>/rejection-preview?admin=true`，`<video controls controlsList="nodownload">`）；Episode 详情弹窗里 `Select for download` 置灰；Upload 摘要多一项 `N QA rejected`，提示文案 `Showing QA rejected data only` |
| My Data（`MyDataWorkspace`） | 只有 `episode_status==='DERIVED_READY'` 的行可勾选、可点开；`QA_REJECTED` 行质量分显示 `Unavailable (QA rejected)`；已勾选的被拒 Episode 在数据刷新后自动取消勾选 |

### 3.2 Operator 端（Upload Dashboard / Jobs）

- `FAILED_STATUSES` 加入 `QA_REJECTED`：被拒 Episode 算入失败。
- Episode 抽屉：徽章 `QA rejected`；原因（保留换行、长文本自动折行）和 `<time>` 拒绝时间；`Review video`（管理员模式带 `admin=true`，是否管理员由 `jobsBaseUrl` 含 `/admin/` 判断）。
- Jobs：新增阶段 `qa_rejected`（标签 `QA rejected`，颜色 `#e05c5c`，排在阶段列表首位）；抽屉里时间线是 `Initial accepted → QA rejected`。
- **不展示审核人**，不出现 “Expert QA” 字样。

### 3.3 市场站 My Data（`prismax-marketing-rp`）

- `myDataEpisodeStatus.mjs` 把 `QA_REJECTED` 归入“已拒绝”（即使没有客户拒绝标记）。
- `QA_REJECTED` 行：复选框置灰；“选当页”不包含；已选的会被自动取消；打开详情时不请求 `preview-videos`，直接提示 `This episode is unavailable (QA rejected).`；徽章 `QA rejected`，tooltip `Permanently unavailable`（客户拒绝的仍是 `Rejected` / `Rejected by customer · replacement queued`）；质量列显示 `Unavailable`；`canDownloadEpisodeIds` 对包含被拒 Episode 的选择返回 `false`。

---

## 4. 后端接口与影响面

### 4.1 新增接口

| 接口 | 说明 |
| --- | --- |
| `GET /data/admin/episode-rejections/access` | 管理员 JWT；返回 `{success:true, can_reject:bool}` |
| `POST /data/admin/episodes/<id>/reject` | 管理员 JWT + Expert QA；body 必须是含 `reason` 的 JSON 对象。错误：400（body 不是 JSON 对象 `A JSON object with a reason is required`；原因为空 `A rejection reason is required`；超过 2000 `Rejection reason must be 2000 characters or fewer`）、403、404、409 |
| `GET /data/episodes/<id>/rejection-preview` | 只对 `QA_REJECTED` 的 Episode 生效；带 `admin=true`（`_is_admin_request`）时要求管理员 JWT，否则要求登录用户且**必须是该 Episode 的上传者**；不满足一律 404 `Episode not found`，且不访问存储。返回 Derived 目录里的 `.mp4`（按 `object_name` 排序）和 5 分钟有效的签名 URL；没有 `derived_video_folder_path` 时用 `raw/` → `derived/` 兜底 |

### 4.2 修改的接口和查询

| 影响面 | 变化 |
| --- | --- |
| `GET /data/admin/downloadable-upload-groups` | 新增 `qa_rejected_only`（布尔）；开启时目标状态为 `QA_REJECTED`，且不再排除 `UPLOADED` / `UPLOADING` 的 Upload；每个 Episode 带 `rejection`；每个 Upload 带 `qa_rejected_episode_count` |
| 管理员 Browser Download | 仍只允许 `DERIVED_READY`、`DERIVED_VALIDATION_FAILED`，被拒 Episode 在签名前被排除 |
| 订单交付 worker | `claim` 后每次复制前、`save_files` 后、`finish` 前都重新检查 Episode 状态必须为 `DERIVED_READY`，否则抛 `DeliveryError('…', 'ineligible')`，失败后不会重试成功 |
| 预览 worker | 只发布 / 统计 `DERIVED_READY` 的 Episode；发布前对 Episode 加行锁复查；`cleanup_retired` 不清理被拒 Episode 的预览文件 |
| 数据 worker | 收到被拒 Episode 的 manifest 事件直接 `ignored`；finalize 阶段加锁后再次判断；各种 `UPDATE data_episodes` 都加 `status <> 'QA_REJECTED'`；`retrigger_episodes` 的 `statuses` 含 `QA_REJECTED` 返回 400 `QA_REJECTED episodes cannot be retriggered` |
| Upload 状态汇总（worker 和重复视频审核） | 汇总时把 `QA_REJECTED` 当 `DERIVED_READY`；**同时新增**：`status LIKE 'REVIEW_%'` 的 Upload 不再被覆盖（这是顺带的行为变化，见第 6 节） |
| 重复视频审核决定 | 批准 / 拒绝都不会改动 `QA_REJECTED` 的 Episode |
| My Data | “可访问 Episode”CTE 的状态由 `DERIVED_READY` 改为 `DERIVED_READY` 或 `QA_REJECTED`（被拒的仍显示在列表里）；`/data/my-data/summary` 的 `rejected_episodes` 把被拒的也计入；下载授权和 SDK 下载包要求全部为 `DERIVED_READY`，否则 `Package contains unavailable episodes. Create a new package without them.` |
| Operator Dashboard / 上传历史 | `_DASHBOARD_FAILED_STATUSES`、`UPLOAD_HISTORY_FAILED_EPISODE_STATUSES` 含被拒；Episode 带 `is_qa_rejected`、`rejection`；`episode_summary` 新增 `qa_rejected`；总时长和趋势图**排除**被拒 Episode |
| Jobs | `jobs_helper` 新增阶段 `qa_rejected`，在 `stage_for_episode` 里优先于客户拒绝 / 接受；`build_episode_timeline` 新增 `Initial accepted → QA rejected`；Episode 返回增加 `status`、`rejection` |
| Dataset stats | 状态集合含 `QA_REJECTED`，`review_status=FAIL`，`failure_label='QA rejected'` |
| QA 流程 | `get_qa_uploads` 要求 Upload 至少还有 1 个 `DERIVED_READY` Episode；QA 的 Episode 列表、graph、预览、提交时的 `all_episode_ids` 都包含 `QA_REJECTED`，保证已抽样的样本稳定、不因拒绝而变化 |

### 4.3 数据库迁移 `20261026_episode_qa_rejections.sql`（手工执行）

- `admin_whitelist` 仍会新增 `user_id BIGINT REFERENCES users(userid)`，但这只是**为兼容第一版迁移保留的旧列**，拒绝功能的授权**不再读取它**。这一列为空、写错、甚至被删除，都不影响授权。
- 新表 `data_episode_rejections`（`episode_id` 唯一、`reason` 长度 1–2000 的 CHECK、`rejected_by_user_id` / `rejected_by_admin_id` 外键 `ON DELETE RESTRICT`、`rejected_at`）。
- 两个触发器：状态保护、审计只读。
- **不再需要**手工 `UPDATE admin_whitelist SET user_id=…`。Expert QA 由“管理员登录钱包 = `users.solana_receive_address`，且 `qa_role='expert qa'`”自动决定。迁移本身**不授予任何角色**，也不改任何已有 Episode 和 QA 分数。
- 已执行过第一版迁移的环境**只需要更新应用，不需要再跑新迁移**。
- 核对 SQL（迁移文件里给出）：
  `SELECT a.admin_id, a.wallet_address, u.userid, u.qa_role FROM admin_whitelist a LEFT JOIN users u ON u.solana_receive_address = a.wallet_address;`
  某个管理员能不能拒绝，看这条查询：恰好 1 行匹配且 `qa_role='expert qa'`。

---

## 5. 测试数据与环境

**账号**

判定规则见 2.2：管理员的**登录钱包** = `users.solana_receive_address`，且该用户 `qa_role='expert qa'`，**不需要**再手工绑定 `admin_whitelist.user_id`。

- A1：Expert QA 管理员（`admin_whitelist.wallet_address` 与某个 `qa_role='expert qa'` 用户的 `solana_receive_address` 完全一致，且只有这一个用户用这个钱包）。
- A2：普通管理员（在 `admin_whitelist`，但钱包没有对应用户，即“未注册钱包”）。
- A3：钱包能匹配到用户，但该用户 `qa_role` 是其他值（如 `super qa` / `base qa` / 空）。
- A4：Expert QA 管理员，且**同时是某个 Upload 的上传者**（验证不能拒绝自己的数据）。
- A5：钱包只有**大小写不同**的用户（如库里是 `expertwallet`，登录钱包是 `ExpertWallet`）。
- A6：**两个用户**都用了同一个钱包的管理员（历史重复数据）。
- A7：`admin_whitelist.user_id` 被手工填成**别人**（如把 A1 的填成非 Expert 用户、把 A3 的填成 Expert 用户）的管理员，用来验证旧列不再起作用。
- O1：Operator，上传者；O2：另一个 Operator。
- C1：客户（订单状态 `delivering` / `complete`，My Data 里有订单 Episode）；C2：已激活会员的客户；C3：组织成员。
- SDK API Key 和包含被拒 / 正常 Episode 的下载包。

**Episode / Upload**

- `DERIVED_READY`（有 Derived 3 路视频和封面图）、`DERIVED_READY`（Derived 目录为空）、`DERIVED_VALIDATION_FAILED`、`PENDING` / `UPLOADED`。
- 已经是 `QA_REJECTED` 的 Episode（含原因含换行、2000 字长原因）。
- 同一 Upload 里同时有 正常 / 失败 / 被拒 Episode；Upload 里**全部**被拒；Upload 状态为 `REVIEW_*`（重复视频审核中）。
- 在 `data_order_delivery` 里状态为 `pending` / 处理中 / `succeeded` 的 Episode；已在右侧下载面板选中的 Episode；已分配给订单的 Episode。
- 已在公开预览目录展示（`is_displayed=true`）的 Episode；QA 已经抽样过的 Upload。

**环境**

- `testing` 环境，**先执行迁移 SQL**（建表和触发器），并确认已部署 `5dd0b78` 及之后的后端（旧版本仍要求 `user_id` 映射，行为不同）。另需一套“未执行迁移”的环境验证 fail closed，可用本地库。
- 前端 `app-prismax-rp`（管理员端、Upload Dashboard / Jobs、My Data）和市场站 `prismax-marketing-rp`（My Data）各一份。
- 浏览器 DevTools Network；`curl` + 各账号 JWT 直接测接口；能直连数据库验证触发器和状态。

---

## 6. 已知口径和注意点（需确认 / 重点关注）

1. **部署顺序**：后端必须先跑迁移（建表和触发器）。账号**不再需要手工映射**，但必须满足“登录钱包 = `users.solana_receive_address` 且 `qa_role='expert qa'`”。钱包对不上、大小写不同、同一钱包对应多个用户，都会 `can_reject=false`。**测试前先用 4.3 的核对 SQL 确认账号状态。**
   - 如果 `testing` 还跑着旧版后端（`5dd0b78` 之前），仍然按 `admin_whitelist.user_id` 判定，行为与本文 2.2 不同，先确认部署版本。
   - 钱包匹配依赖 `users.solana_receive_address`：用户改了收款地址，权限会随之变化。
2. **幂等返回的是首次原因**：对已被拒的 Episode 重复提交不同原因，返回 200 和第一次的原因，新原因被忽略。但“不能拒绝自己上传的数据”的检查在幂等返回**之前**，所以上传者本人对已被拒数据重复提交仍是 403。
3. `Assign Episodes to Orders` 里的 `Reject episode` 按钮前端没有判断 Episode 状态，状态不对时靠后端 409 兜底。
4. `app-prismax-rp` 的 My Data 比市场站更严格：前者 **非 `DERIVED_READY`** 都不可勾选、不可打开；后者只限制 `QA_REJECTED`。需确认线上 `app.prismax.ai` 的 My Data 实际是哪套，两套都要测。
5. 顺带的行为变化（不属于拒绝，但本提交改了，需要回归）：
   - Upload 状态更新增加 `status NOT LIKE 'REVIEW_%'`，重复视频审核中的 Upload 不再被 worker 覆盖；
   - `get_qa_uploads` 增加“至少 1 个 `DERIVED_READY` Episode”的条件，**所有**没有就绪 Episode 的 Upload 都会从 QA 队列消失，不只是被拒的。
6. 拒绝后 **不回收**：已签发的下载 / 预览 URL 自然过期，已下载的文件、已成功交付（`succeeded`）的记录不变。只拦截之后的预览、下载和交付。
7. 外键 `ON DELETE RESTRICT`：被引用的 Episode、用户、管理员记录删不掉，清理测试数据时要先考虑。
8. `rejection-preview` 的 Derived 路径和签名有效期是 5 分钟；没有任何 mp4 时返回空数组，前端显示 `Preview unavailable`。
9. 前端判断“管理员模式”靠 `jobsBaseUrl.includes('/admin/')`，路径变化会让预览错发 `admin` 参数。
10. 提交里自带自动化用例：后端 `test_episode_rejections.py` 现有 24 个（`5dd0b78` 新增 5 个钱包授权用例：旧 `user_id` 不能覆盖授权、大小写和重复钱包、中途改钱包、用户 37 / 管理员 6726 无映射可拒绝、请求体不能伪造身份；原“映射”用例改为“钱包解析与角色”；覆盖权限、锁顺序、并发、事务回滚、审计不可改、预览权限、Admin 下载排除、QA 样本稳定），`test_repository.py`（交付中途被拒）、`test_task_pool_postgres.py`（转码中途被拒）、`test_my_data_catalog_integration.py`（被拒仍显示且计入 rejected）各 1 个；前端 `EpisodeRejectionModal.test.js`、`RoboticDataAdmin.downloads.test.js`、`MyDataWorkspace.test.js`、市场站 `myDataEpisodeStatus.test.mjs` 各有新增。**本次分析未运行这些用例**，下面的手工用例以功能验证为主，涉及数据库触发器、并发、worker 的用例建议由开发或在测试库里配合验证。

---

## 6A. 逻辑要点速览（测试时对照）

| 场景 | 预期 |
| --- | --- |
| 被拒后管理员默认 Uploads 视图 | 看不到该 Episode；若 Upload 内全部被拒，整个 Upload 不出现；`QA rejected` 筛选里能看到 |
| 被拒后右侧下载面板 / 订单选择 | 自动移除，不可再选 |
| 被拒后 Operator | 抽屉显示 `QA rejected`、原因、时间，可回看视频；看不到审核人 |
| 被拒后客户 My Data | 仍显示该行，但不可选、不可预览、不可下载，质量列 `Unavailable` |
| 被拒后订单交付 | pending 变 failed（`QA_REJECTED`）；处理中的复制过程会因 `ineligible` 终止；已 succeeded 的不变 |
| 被拒后 SDK 下载包 | 包含被拒 Episode 的包不能创建下载会话 |
| 想改回 | 任何途径（接口、worker、重试、重复视频审核、直接改库）都不能改回 `DERIVED_READY` |
| 谁能拒绝 | 管理员**登录钱包**精确等于 `users.solana_receive_address`（区分大小写、只能对应 1 个用户），且该用户 `qa_role='expert qa'`，且不是该数据的上传者；`admin_whitelist.user_id` 不再参与 |

---

## 7. 测试用例

优先级：P0 必测 / P1 重要 / P2 补充。账号、数据见第 5 节。

| ID | 模块 | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
| --- | --- | --- | --- | --- | --- | --- |
| QCR-ACC-001 | 权限 | P0 | Expert QA 能看到入口 | A1 登录；Uploads 有 `DERIVED_READY` Episode | 打开 `Uploads`，抓包 | 页面加载时请求 `GET /data/admin/episode-rejections/access` 返回 `can_reject:true`；`DERIVED_READY` 的卡片上有 `Reject episode` 按钮 |
| QCR-ACC-002 | 权限 | P0 | 普通管理员没有入口 | A2 登录 | 进入 `Data Download`，打开 `Uploads` 和 `Assign Episodes to Orders` | `can_reject:false`；所有 Episode 卡片上都没有 `Reject episode` |
| QCR-ACC-003 | 权限 | P0 | 角色不对的管理员 | A3 登录 | 同上；再用 A3 JWT 直接 `POST /data/admin/episodes/<id>/reject` | 没有入口；接口 403 `Expert QA access required`，Episode 状态不变，无审计记录 |
| QCR-ACC-004 | 权限 | P1 | 角色大小写和空格 | 把用户 `qa_role` 改成 `Expert QA`、` expert qa ` | 分别用对应管理员访问 access 接口 | 都返回 `can_reject:true`（去空格、不区分大小写） |
| QCR-ACC-005 | 权限 | P0 | 无 token / 非管理员 | 无 | 对 access、reject 两个接口分别：不带 token、带普通用户 JWT、带已移出 `admin_whitelist` 的 JWT | 无 token 返回 401；普通用户或非白名单返回 403；不改库 |
| QCR-ACC-006 | 权限 | P1 | access 接口失败 | A1 登录；DevTools 让 access 返回 500 / 断网 | 刷新 `Uploads` | 不显示 `Reject episode`，页面其他功能正常，无报错弹窗 |
| QCR-ACC-007 | 权限 | P1 | 切换管理员账号 | A1 已打开拒绝弹窗 | 切换到 A2（token 变化） | 拒绝弹窗自动关闭；重新探测后入口消失 |
| QCR-ACC-008 | 权限 | P0 | 无需手工映射（`5dd0b78` 新口径） | A1；`admin_whitelist.user_id` 为空（NULL） | 访问 access；再直接调 reject | access 返回 `can_reject:true`；reject 返回 200；**不需要**事先 `UPDATE admin_whitelist SET user_id=…` |
| QCR-ACC-009 | 权限 | P0 | 不能拒绝自己上传的数据 | A4 登录，Episode 属于 A4 自己的 Upload | 点 `Reject episode` 并提交；也可直接调接口 | 接口 403 `You cannot reject your own uploaded data`；弹窗显示该错误并保留原因；状态不变 |
| QCR-ACC-010 | 权限 | P0 | 审计里记录的身份 | 以库里真实的一组账号为例：管理员 `admin_id=6726`，钱包匹配到 `users.userid=37`（`qa_role='expert qa'`），`user_id` 为空 | 用该管理员拒绝一个 Episode，查库 | `data_episode_rejections.rejected_by_user_id=37`、`rejected_by_admin_id=6726`；接口响应里不返回这两个值 |
| QCR-ACC-011 | 权限 | P0 | 旧 `user_id` 不再起作用 | A7：把 A3（角色不对）的 `admin_whitelist.user_id` 填成某个 Expert QA 用户；把 A1 的 `user_id` 填成非 Expert 用户 | 分别访问 access、调 reject | A3 仍然 `can_reject:false` / 403；A1 仍然 `can_reject:true` 且审计里的 `rejected_by_user_id` 是**钱包匹配到的用户**，不是 `user_id` 指向的用户 |
| QCR-ACC-012 | 权限 | P1 | 钱包区分大小写 | A5：`users.solana_receive_address` 与登录钱包只有大小写不同 | 访问 access；调 reject | `can_reject:false` / 403；把库里地址改成与登录钱包完全一致后，变为 `true` |
| QCR-ACC-013 | 权限 | P1 | 同一钱包对应多个用户 | A6：两个用户的 `solana_receive_address` 相同，其中一个是 Expert QA | 访问 access；调 reject | 都不授权：`can_reject:false` / 403（不会随便选一个用户）；删掉重复用户后恢复 |
| QCR-ACC-014 | 权限 | P1 | 钱包匹配不到用户 | A2：钱包在 `admin_whitelist`，但 `users` 里没有该 `solana_receive_address` | 访问 access；调 reject | `can_reject:false` / 403；无审计记录 |
| QCR-ACC-015 | 权限 | P1 | 请求体不能伪造身份 | A2 JWT（非 Expert） | 调 reject，body 带 `{"reason":"x","user_id":<Expert 用户 id>,"wallet_address":"<Expert 钱包>","admin_id":<Expert admin_id>}` | 403 `Expert QA access required`；入参里的身份字段被忽略；Episode 状态不变 |
| QCR-ACC-016 | 权限 | P1 | 收款地址变更立即影响权限 | A1 | 把该用户的 `users.solana_receive_address` 改成别的值，刷新页面访问 access；再改回 | 改后 `can_reject:false` 且 reject 返回 403；改回后恢复 `true`（权限跟着当前地址走） |
| QCR-ACC-017 | 权限 | P1 | 处理中途钱包被改 | A1 的 reject 请求在等待 QA 提交的锁；此时把 `admin_whitelist.wallet_address` 改成其他值 | 放行锁后观察 | 重新校验用的是原登录钱包，对不上，返回 403，不写入审计记录 |
| QCR-UI-001 | 拒绝弹窗 | P0 | 入口位置 | A1；`Uploads` 有 `DERIVED_READY` 卡片；订单里有可选 Episode | 进入后台 `Data Download` 标签。① 在 `Uploads` 子标签找 Episode 小卡片文字区里的 `Reject episode`，点击；② 切到 `Assign Episodes to Orders`，选订单、展开 Task，在 Episode 卡片预览区找 `Reject episode`，点击；③ 分别打开两处的 Episode 详情弹窗，确认里面**没有**该按钮 | ①② 都弹出拒绝弹窗；点击按钮**不会**同时触发卡片的详情弹窗；若详情弹窗已打开，会先被关闭；③ 详情弹窗内无 `Reject episode` |
| QCR-UI-002 | 拒绝弹窗 | P0 | 弹窗内容 | 同上 | 打开弹窗 | 标题 `Reject episode <id>`；提示 `This permanently removes this episode from available data and future downloads or deliveries. It cannot be restored.`；`Reason (visible to the operator)` 文本框自动聚焦；`Cancel`、`Permanently reject`；初始 `Permanently reject` 置灰 |
| QCR-UI-003 | 拒绝弹窗 | P0 | 原因必填 | 弹窗已打开 | 不填；只填空格和换行；填 `Wrong task` | 前两种按钮置灰、不能提交；填入有效内容后可点 |
| QCR-UI-004 | 拒绝弹窗 | P1 | 2000 字符上限 | 弹窗已打开 | 粘贴 2500 字符 | 文本框最多保留 2000 字符；提交成功 |
| QCR-UI-005 | 拒绝弹窗 | P0 | 提交成功 | 弹窗已打开，原因前后带空格 | 提交，抓包 | `POST /data/admin/episodes/<id>/reject`，带 `Authorization: Bearer <admin token>`，body 为去首尾空格的 `{"reason": "..."}`；弹窗关闭；该 Episode 从当前列表消失，Upload 的 Episode 数相应减少；列表从第一页重新加载 |
| QCR-UI-006 | 拒绝弹窗 | P0 | 提交中状态 | 网络限速 | 提交后立刻观察并连点 | 按钮显示 `Rejecting…`，文本框和两个按钮都不可用；只发一次请求；`Cancel` 也不可点 |
| QCR-UI-007 | 拒绝弹窗 | P0 | 失败后保留 | 让接口分别返回 403、409、500（或断网） | 提交 | 弹窗内 `role=alert` 显示后端 `msg`（或 `Could not reject episode.`）；弹窗不关闭，已填原因保留；按钮恢复可点，可修改后重试或取消；Episode 状态不变 |
| QCR-UI-008 | 拒绝弹窗 | P1 | 取消 | 弹窗已打开且已填内容 | 点 `Cancel`；重新打开同一 Episode | 不发请求；再次打开时文本框为空 |
| QCR-UI-009 | 拒绝弹窗 | P0 | 清理下载选择 | 被拒 Episode 已在右侧 Browser Download 面板中被选中 | 拒绝该 Episode | 右侧面板立即移除它，计数减少；其他已选 Episode 不受影响；不能再通过缓存选中它 |
| QCR-UI-010 | 拒绝弹窗 | P0 | 清理订单选择 | 该 Episode 在订单里被勾选（待分配）或已分配 | 在 `Assign Episodes to Orders` 拒绝它 | 待分配勾选和已分配列表中都被移除；订单 Episode 列表刷新，不再出现；订单其他 Episode 不受影响 |
| QCR-UI-011 | 拒绝弹窗 | P1 | 预览缓存刷新 | Uploads 已展开且预览已加载 | 拒绝其中一个 Episode | 预览重新请求，其他 Episode 封面 / 视频正常，无旧缓存导致的错位 |
| QCR-UI-012 | 拒绝弹窗 | P1 | 不同 Episode 不串内容 | 连续对 Episode A、B 各打开弹窗 | 在 A 弹窗填内容后取消，再对 B 点拒绝 | B 弹窗标题是 B 的 ID，文本框为空，不残留 A 的内容或错误 |
| QCR-UI-013 | 拒绝弹窗 | P1 | 非 `DERIVED_READY` 不出现按钮 | A1 登录，`Failed only` 开启 | 查看失败 Episode 卡片 | 没有 `Reject episode` |
| QCR-API-001 | 拒绝接口 | P0 | 成功 | A1 JWT；`DERIVED_READY` Episode，非自己上传 | `curl` 调 reject，reason 带首尾空格 | 200；`data.status='QA_REJECTED'`、`data.rejection.reason` 已去空格、`rejected_at` 为 ISO 时间；响应里**没有**审核人 / admin / user 信息。库里：`data_episodes.status='QA_REJECTED'`；`data_episode_rejections` 新增 1 行，`rejected_by_user_id` 是登录钱包匹配到的用户，`rejected_by_admin_id` 是 `admin_whitelist.admin_id` |
| QCR-API-002 | 拒绝接口 | P0 | 请求体校验 | A1 JWT | 分别发：非 JSON；JSON 数组；`{}`；`{"reason":""}`；`{"reason":"   "}`；`{"reason":123}`；2001 字符 | 前 2 种 400 `A JSON object with a reason is required`；后几种 400 `A rejection reason is required`（2001 字符为 `Rejection reason must be 2000 characters or fewer`）；状态不变 |
| QCR-API-003 | 拒绝接口 | P1 | 2000 字符边界 | A1 JWT | reason 正好 2000 字符 | 200 成功 |
| QCR-API-004 | 拒绝接口 | P0 | Episode 不存在 | A1 JWT | 调用不存在的 `episode_id`；`episode_id` 传 `abc` | 不存在 404 `Episode not found`；非整数路径 404（路由不匹配） |
| QCR-API-005 | 拒绝接口 | P0 | 状态不对 | A1 JWT | 对 `DERIVED_VALIDATION_FAILED`、`PENDING`、`UPLOADED` 的 Episode 各调一次 | 409 `Only DERIVED_READY episodes can be rejected`；状态不变，没有审计记录 |
| QCR-API-006 | 拒绝接口 | P0 | 幂等 | 一个已被拒的 Episode（原因 X） | 用 A1 再提交原因 Y | 200，返回的是原因 X 和首次时间；`data_episode_rejections` 仍只有 1 行；原因没有被改成 Y |
| QCR-API-007 | 拒绝接口 | P1 | 并发拒绝 | 一个 `DERIVED_READY` Episode | 用两个终端同时发 reject | 只产生 1 条审计记录；两个请求都不报 500（一个成功，另一个按幂等返回 200） |
| QCR-API-008 | 拒绝接口 | P1 | 事务回滚 | 测试库里让预览表或交付表写入失败（如临时改约束） | 调 reject | 整体回滚：Episode 状态、审计记录都没有变化；返回错误 |
| QCR-API-009 | 拒绝接口 | P1 | 处理中途被撤权 | A1 的请求在等待 QA 提交的锁时，把 A1 用户 `qa_role` 改掉 | 放行锁后观察 | 重新校验后返回 403 `Expert QA access required`，不写入 |
| QCR-API-010 | 拒绝接口 | P0 | 预览下架 | Episode 在 `data_preview_episodes` 里 `is_displayed=true` | 拒绝 | `is_displayed=false`、`updated_at` 更新；预览文件本身仍保留；公开预览 / catalog 不再展示它 |
| QCR-API-011 | 拒绝接口 | P0 | 待交付订单失败 | Episode 在 `data_order_delivery` 有 `pending`、处理中、`succeeded` 三种记录（可分别准备） | 拒绝 | 只有 `pending` 变为 `failed`，`error_stage=eligibility`、`error_code=QA_REJECTED`、`error_message='Episode was permanently rejected.'`；处理中的由 worker 终止（见 QCR-DLV-005）；`succeeded` 不变 |
| QCR-API-012 | 拒绝接口 | P1 | 兄弟 Episode 不受影响 | 同一 Upload 里有多个 Episode，已有 QA 分数 | 拒绝其中一个 | 其他 Episode 的状态、Upload 的 `qa_score` 不变；已有的交付记录不变 |
| QCR-API-013 | 拒绝接口 | P1 | 没有交付表的环境 | 测试库没有 `data_order_delivery` | 拒绝 | 仍成功，不因缺表报错 |
| QCR-FLT-001 | 筛选 | P0 | `QA rejected` pill | A1/A2 均可 | 打开 `Uploads` | 筛选栏有 `QA rejected` pill（在 `Failed only` 旁），`aria-pressed` 反映状态；Uploads 以外的视图不显示该筛选 |
| QCR-FLT-002 | 筛选 | P0 | 开启筛选 | 存在被拒 Episode | 点 `QA rejected`，抓包 | 请求带 `qa_rejected_only=true`、`failed_only=false`；只显示被拒 Episode；卡片是彩色底、徽章 `QA rejected`；Upload 摘要有 `N QA rejected`，提示 `Showing QA rejected data only`；**不发** `derived-previews` 请求 |
| QCR-FLT-003 | 筛选 | P0 | 与 `Failed only` 互斥 | 两个开关都可用 | 先开 `Failed only`，再开 `QA rejected`；反过来再试一次 | 开其中一个时另一个自动关闭；列表按当前开关重新加载 |
| QCR-FLT-004 | 筛选 | P1 | 不受 Upload 状态限制 | 构造一个 Upload 状态为 `UPLOADED` / `UPLOADING` 但有被拒 Episode 的数据 | 开 `QA rejected` | 该 Upload 出现；关闭后（默认视图）不出现 |
| QCR-FLT-005 | 筛选 | P0 | 被拒卡片内容 | 被拒 Episode，原因 `Wrong task` | 在 `QA rejected` 视图查看 | 卡片上显示原因和拒绝时间；有 `Review video` 按钮；**没有** `Select for download`、**没有** `Reject episode` |
| QCR-FLT-006 | 筛选 | P0 | 弹窗不可选 | 同上 | 点开被拒卡片的 Episode 详情弹窗 | `Select for download` 置灰，不能加入下载 |
| QCR-FLT-007 | 筛选 | P0 | 默认视图不含被拒 | 被拒 Episode；一个 Upload 全部被拒 | 关闭 `QA rejected`，查看默认 Uploads | 被拒 Episode 不出现；全部被拒的 Upload 整个不出现；该 Upload 的搜索结果也为空 |
| QCR-FLT-008 | 筛选 | P1 | 搜索叠加 | 被拒 Episode 123 | 默认视图搜 `ep 123`；开 `QA rejected` 后再搜 | 默认视图无结果；`QA rejected` 视图有结果，卡片内只显示该 Episode |
| QCR-FLT-009 | 筛选 | P1 | 其他筛选叠加 | 多个被拒 Episode，分布在不同机械臂、Task、日期 | 在 `QA rejected` 下叠加 Robot arm、Task、Date、Operators、Jobs | 条件之间 AND，结果正确；请求同时带 `qa_rejected_only=true` |
| QCR-FLT-010 | 筛选 | P2 | 排序统计 | 同上 | `QA rejected` 下选 `File size`、`Episode count` | 只统计被拒 Episode 的大小和数量 |
| QCR-FLT-011 | 筛选 | P1 | 切换重置 | 已翻到第二页并展开 Upload | 切换 `QA rejected` | 回到第一页，展开状态清除，预览缓存清空 |
| QCR-FLT-012 | 筛选 | P1 | 不可重复拒绝 | 被拒 Episode | 在 `QA rejected` 视图找 `Reject episode` | 不存在该按钮 |
| QCR-PRV-001 | 回看视频 | P0 | 管理员回看 | 被拒 Episode，Derived 有视频 | 点 `Review video` | 先显示 `Loading preview…`；请求 `GET /data/episodes/<id>/rejection-preview?admin=true`，带 `Bearer`；加载后显示 `<video controls>` 可播放，没有下载菜单项；按钮变成 `Close preview` |
| QCR-PRV-002 | 回看视频 | P0 | 上传者回看 | O1 登录，被拒 Episode 是 O1 上传的 | 在 Upload Dashboard 或 Jobs 抽屉点 `Review video` | 请求**不带** `admin=true`；返回 200 并可播放 |
| QCR-PRV-003 | 回看视频 | P0 | 其他人不能看 | O2 登录（不是上传者） | `curl` 调 `rejection-preview`（不带 `admin`） | 404 `Episode not found`；不访问存储（响应里没有任何签名 URL） |
| QCR-PRV-004 | 回看视频 | P0 | 非被拒 Episode | 一个 `DERIVED_READY` Episode | 管理员和上传者分别调 `rejection-preview` | 都返回 404 |
| QCR-PRV-005 | 回看视频 | P1 | 认证 | 无 | 不带 token；普通用户带 `admin=true`；管理员 JWT 带 `admin=true` | 无 token 401；普通用户带 `admin=true` 403；管理员 200 |
| QCR-PRV-006 | 回看视频 | P1 | 没有视频 | 被拒 Episode，Derived 目录为空 | 点 `Review video` | 返回 `videos=[]`，前端显示 `Preview unavailable`，无报错弹窗 |
| QCR-PRV-007 | 回看视频 | P1 | 路径兜底 | 被拒 Episode，`derived_video_folder_path` 为空，`raw_video_folder_path` 有值 | 调接口 | 用 `raw/` 替换为 `derived/` 后的目录查找，返回 mp4 |
| QCR-PRV-008 | 回看视频 | P1 | 只返回 mp4，按名排序 | Derived 目录有 3 个 mp4 和其他文件 | 调接口 | 只返回 `.mp4`，按 `object_name` 升序；每个都有 `signed_url` |
| QCR-PRV-009 | 回看视频 | P2 | 链接过期 | 打开预览后等待超过 5 分钟 | 点 `Close preview` 再点 `Review video` | 重新请求并拿到新链接，可播放 |
| QCR-PRV-010 | 回看视频 | P2 | 接口失败 / 关闭中断 | DevTools 让接口返回 500；或加载中点 `Close preview` | 观察 | 失败时 `role=alert` 显示错误；关闭时请求被中止，不报错 |
| QCR-OPR-001 | Operator | P0 | 抽屉里的原因和时间 | O1 的 Upload 有被拒 Episode，原因含换行和很长一行 | 打开 Upload Dashboard 的 Episode 抽屉 | 徽章 `QA rejected`；显示原因（换行保留，长文本自动折行不溢出）和本地时间；没有 `Expert QA`、审核人邮箱 / 钱包 / ID 等信息 |
| QCR-OPR-002 | Operator | P0 | 统计 | O1 有若干 `DERIVED_READY` 和 1 个被拒 | 查看 Upload Dashboard 的汇总卡片、趋势图和每个 Upload 的 `episode_summary`（抓包看对应接口） | `episode_summary.qa_rejected` 增加，`failed` 也计入，`derived_ready` 不含被拒；`total_hrs`、趋势图、环比时长都**不含**被拒 Episode 的时长 |
| QCR-OPR-003 | Operator | P1 | 失败筛选 | 同上 | 在 Upload Dashboard 使用失败相关筛选 | 被拒 Episode 属于失败集合，能被筛出 |
| QCR-OPR-004 | Operator | P1 | 上传历史 | O1 | 查看上传历史（`get_user_upload_history`） | 被拒 Episode 返回 `is_qa_rejected=true`、`rejection`（原因、时间）；失败相关统计含被拒 |
| QCR-OPR-005 | Operator | P0 | Jobs 阶段 | 一个 Job 下有被拒 Episode | 打开 Jobs 列表和抽屉 | 阶段列表首位有 `QA rejected`（红色 `#e05c5c`），计数正确；抽屉里该 Episode 阶段为 `QA rejected` |
| QCR-OPR-006 | Operator | P0 | Jobs 阶段优先级 | 被拒 Episode 同时被客户 report 或订单已 accepted | 查看 Jobs 抽屉 | 仍然是 `QA rejected`（优先于 `customer_rejected` / `customer_accepted`） |
| QCR-OPR-007 | Operator | P0 | Jobs 时间线 | 同上 | 展开该 Episode 的时间线 | 两步：`Initial accepted`（创建时间）→ `QA rejected`（时间为拒绝时间），都是已到达状态；显示原因和 `Review video` |
| QCR-OPR-008 | Operator | P1 | 管理员视角的 Dashboard | A1 以 `adminUserId` 查看某用户的 Upload Dashboard / Jobs（路径含 `/admin/`） | 点 `Review video` | 请求带 `admin=true`，能播放（即使管理员不是上传者） |
| QCR-OPR-009 | Operator | P1 | Dataset stats | 被拒 Episode | 在 Dataset stats 页面和导出里查看该 Episode | `review_status=FAIL`，`failure_label='QA rejected'`；统计状态集合包含被拒 |
| QCR-MYD-001 | My Data | P0 | 被拒仍显示但不可用（app-prismax-rp） | C1 的订单里有被拒 Episode | 打开 My Data 列表 | 该行仍在；质量列 `Unavailable (QA rejected)`；复选框置灰 |
| QCR-MYD-002 | My Data | P0 | 被拒仍显示但不可用（市场站） | 同上 | 在 `prismax-marketing-rp` 的 My Data 查看 | 该行仍在；徽章 `QA rejected`，鼠标悬停显示 `Permanently unavailable`；质量列 `Unavailable`；复选框置灰 |
| QCR-MYD-003 | My Data | P0 | 不能选 | 列表里有被拒和正常 Episode | 点“选当页”；刷新页面 | “选当页”只选正常 Episode；被拒的不被选中；若之前已勾选被拒 Episode，数据刷新后自动取消勾选 |
| QCR-MYD-004 | My Data | P0 | 不能预览 | 同上 | 点开被拒行的详情 | 不请求 `/data/my-data/episodes/<id>/preview-videos`；提示 `This episode is unavailable (QA rejected).`；无播放器 |
| QCR-MYD-005 | My Data | P0 | 不能下载 | C2（会员 `active`） | 尝试下载包含被拒 Episode 的选择（用 DevTools 强制启用，或调用 `canDownloadEpisodeIds` 对应路径） | 前端不发起下载；直接调后端下载授权接口时被拒绝，不返回签名链接 |
| QCR-MYD-006 | My Data | P1 | summary 计数 | C1；订单里有 1 个 QA 被拒 Episode，另有 1 个客户拒绝的 Episode（可选） | ① 抓包或 `curl` 调 `GET /data/my-data/summary`，看 `data.rejected_episodes`、`data.total_episodes`；② 在**市场站** My Data 页面看**左侧栏标题**；③ 在 `app-prismax-rp` 的 My Data 看左侧栏 | ① `rejected_episodes` 包含 QA 被拒的（与客户拒绝的合计，如 1+1=2），`total_episodes` 仍包含被拒 Episode（被拒行仍在列表里）；② 市场站标题显示 `My Data <total> episodes · <rejected> rejected`，`rejected` 大于 0 才出现，数字与接口一致；③ `app-prismax-rp` 只显示 `All episodes <total>`，**没有已拒绝数**，不用对照 |
| QCR-MYD-007 | My Data | P1 | 与客户拒绝区分（仅市场站） | C1；同一订单里同时有 1 个客户拒绝（customer reported）和 1 个 QA 拒绝的 Episode | 打开**市场站** My Data 列表，在表格 **`Episode ID` 列**里，找粗体 Episode ID 右边的红色小徽章，把鼠标悬停在徽章上等 tooltip 出现；两种各看一次 | 客户拒绝：徽章 `Rejected`，tooltip `Rejected by customer · replacement queued`；QA 拒绝：徽章 `QA rejected`，tooltip `Permanently unavailable`；两行都有红色行底色（`rejectedRow`）。`app-prismax-rp` 的 My Data **没有这个徽章**，只在 `Quality` 列显示 `Unavailable (QA rejected)`，不用悬停 |
| QCR-MYD-008 | My Data | P1 | 组织成员 / 多订单来源 | C3；被拒 Episode 在组织订单里；使用 `source_ids` 筛选 | 查看列表 | 行为同上：显示但不可用 |
| QCR-MYD-009 | My Data | P1 | 两套前端对比 | 一个状态为 `PENDING` 的订单 Episode（如能构造） | 分别在 `app-prismax-rp` 和市场站查看 | `app-prismax-rp` 中非 `DERIVED_READY` 都不可勾选、不可打开；市场站只限制 `QA_REJECTED`。与“已知口径 4”核对，并确认线上用哪套 |
| QCR-MYD-010 | My Data | P2 | 分页 / 排序 / 筛选 | 多页数据，被拒分散在不同页 | 翻页、改排序、改筛选 | 每页被拒行的表现一致；选择状态不残留被拒 Episode |
| QCR-MYD-011 | My Data | P2 | 状态识别 | 单元：`isEpisodeRejected({episode_status:'QA_REJECTED', is_rejected:false})`；页面用市场站 My Data | 看该行 `Episode ID` 列的徽章 | 判定为已拒绝（徽章为 `QA rejected`，整行带红色底色），不依赖客户拒绝标记 |
| QCR-DLV-001 | 下载 / 交付 | P0 | 管理员 Browser Download 排除 | 被拒 Episode 的 ID | 管理员用 JWT 直接发验证码和 `downloads/ui` 请求，选中被拒 + 正常 Episode | 被拒 Episode 在签名前被排除，进入 `skipped_episode_ids`；只选被拒时返回 400 `No downloadable files were found for the selected episodes.`；没有签名 URL |
| QCR-DLV-002 | 下载 / 交付 | P0 | 订单 Episode 列表 | 被拒 Episode 原本在订单待分配列表里 | 刷新 `Assign Episodes to Orders` | 被拒 Episode 不再出现在可分配列表（默认只列 `DERIVED_READY`） |
| QCR-DLV-003 | 下载 / 交付 | P0 | 待交付订单 | 订单交付队列里 Episode 为 `pending` | 拒绝 → 刷新交付状态 / 重新入队（`refresh_failed`） | 该 delivery 为 `failed`（`QA_REJECTED`）；重新入队时被判定为 blocked，不会重新排队 |
| QCR-DLV-004 | 下载 / 交付 | P0 | 交付处理中被拒 | worker 已 claim 某 delivery，正在复制 | 在复制过程中拒绝该 Episode | 复制中的检查抛 `ineligible`，delivery 不会变成 `succeeded`，也不会重试成功；`finish` 前同样会复查，不会把被拒 Episode 标记为已交付 |
| QCR-DLV-005 | 下载 / 交付 | P1 | 已成功交付不回收 | delivery 已 `succeeded` | 拒绝该 Episode | delivery 记录和已交付的数据不变；之后的 My Data 下载被拦（QCR-MYD-005）；已签发链接自然过期 |
| QCR-DLV-006 | 下载 / 交付 | P0 | SDK 下载包 | 包里包含被拒 Episode 的 package | 用 API Key 创建下载会话 | 失败，报 `Package contains unavailable episodes. Create a new package without them.`；不含被拒的包正常 |
| QCR-DLV-007 | 下载 / 交付 | P1 | 公开预览 / catalog | Episode 原来在公开预览里展示 | 拒绝后访问公开预览 / catalog | 不再展示；预览池里该 Task 的展示数量按剩余 Episode 补位 |
| QCR-WRK-001 | 不可逆 | P0 | 不能改回 | 被拒 Episode | 在测试库里 `UPDATE data_episodes SET status='DERIVED_READY'`（或任意其他状态） | 数据库触发器报错（`23514`），状态不变 |
| QCR-WRK-002 | 不可逆 | P0 | 无审计不能置状态 | `DERIVED_READY` Episode | 直接 `UPDATE data_episodes SET status='QA_REJECTED'` | 触发器报错（需要审计记录） |
| QCR-WRK-003 | 不可逆 | P0 | 审计不可改 / 删 | 被拒 Episode | `UPDATE data_episode_rejections SET reason='x'`；`DELETE FROM data_episode_rejections` | 都报错，数据不变 |
| QCR-WRK-004 | 不可逆 | P0 | 只能从 `DERIVED_READY` | `PENDING` / `FAILED` 状态 Episode | 直接把状态改成 `QA_REJECTED`（连同审计） | 触发器报错 `Only DERIVED_READY episodes can be rejected` |
| QCR-WRK-005 | 不可逆 | P0 | worker 重新触发 manifest | 被拒 Episode 的 manifest 事件再次到达（或重新上传 manifest） | 观察 worker 日志和库 | 返回 `ignored`，状态保持 `QA_REJECTED`，不重新派生，不清错误 |
| QCR-WRK-006 | 不可逆 | P0 | retrigger 接口 | 被拒和其他状态的 Episode | 调 worker 的 `retrigger_episodes`，`statuses` 含 `QA_REJECTED`；再用其他状态 | 含 `QA_REJECTED` 时 400 `QA_REJECTED episodes cannot be retriggered`；用其他状态时不波及被拒 Episode |
| QCR-WRK-007 | 不可逆 | P1 | 重复视频审核 | Upload 有被拒 Episode 和待审核的重复视频 | 管理员对重复视频做批准 / 拒绝 | 被拒 Episode 状态不被改动 |
| QCR-WRK-008 | 不可逆 | P1 | Upload 状态汇总 | Upload 内：部分 `DERIVED_READY`，部分 `QA_REJECTED` | 触发 worker 汇总状态 | Upload 状态按“全部就绪”汇总，不因被拒 Episode 变成失败 / 部分就绪 |
| QCR-WRK-009 | 不可逆 | P1 | `REVIEW_*` 状态保护（顺带改动） | Upload 状态为 `REVIEW_*` | 触发 worker / 重复视频审核的状态汇总 | `REVIEW_*` 状态不被覆盖；其他状态的 Upload 汇总行为不变 |
| QCR-WRK-010 | 不可逆 | P1 | 其他写入不波及被拒 | 被拒 Episode | 触发 `backfill_video_durations`、错误记录 / 清除等 worker 任务 | 被拒 Episode 的状态、错误字段、时长都不被改动 |
| QCR-WRK-011 | 不可逆 | P1 | 预览 worker | 同一个池里有被拒和正常 Episode；转码中拒绝 | 运行预览 worker | 被拒 Episode 不会被发布展示（`is_displayed` 为 0）；其他 Upload 展示数量不变；统计 `ready` / `failed` 只算 `DERIVED_READY` |
| QCR-WRK-012 | 不可逆 | P2 | 预览清理 | 被拒 Episode 已有预览文件 | 触发 `cleanup_retired` | 被拒 Episode 的预览文件不被清理（保留给授权回看） |
| QCR-QA-001 | QA 流程 | P0 | QA 队列 | Upload 有 3 个 Episode | 拒绝 1 个；再把其余 2 个也拒绝 | 还剩就绪 Episode 时 Upload 仍在 QA 队列；**全部**被拒后该 Upload 不再出现在 `get_qa_uploads` |
| QCR-QA-002 | QA 流程 | P0 | QA 抽样稳定 | QA 已对某 Upload 抽样（含被拒的 Episode） | QA 人员打开该 Upload，查看 Episode 列表、graph、预览，并提交 QA review | 被拒 Episode 仍在 QA 的 Episode 集合里，样本不变；提交不报错；QA 分数正常保存 |
| QCR-QA-003 | QA 流程 | P1 | 管理员 QA 页面 | 同上 | 管理员打开 `get_admin_qa_review_upload_episodes` 对应页面 | Episode 列表包含被拒 Episode，行为与 QA 一致 |
| QCR-QA-004 | QA 流程 | P1 | 并发 | QA 人员正在提交某 Upload 的 QA review | 同时拒绝该 Upload 的一个 Episode | 不死锁，不互相阻塞到超时；QA 更新和拒绝都成功（锁顺序先 Upload 后 Episode） |
| QCR-QA-005 | QA 流程 | P1 | 拒绝不改 QA 分数 | 已有 `qa_score` | 拒绝其中一个 Episode | `data_uploads.qa_score` 和 QA 轮次不变；兄弟 Episode 不受影响 |
| QCR-DB-001 | 迁移 | P0 | 迁移可重复执行 | 已执行过一次 | 再执行一遍 `20261026_episode_qa_rejections.sql` | 无报错（`IF NOT EXISTS` / `DROP TRIGGER IF EXISTS` / `CREATE OR REPLACE`） |
| QCR-DB-002 | 迁移 | P0 | 表和约束 | 迁移完成 | 查看表结构并尝试违规写入 | `data_episode_rejections.episode_id` 唯一；`reason` 空串 / 超过 2000 被 CHECK 拒绝；外键均 `ON DELETE RESTRICT`；`admin_whitelist.user_id` 列存在（仅为兼容保留的旧列，授权不使用它） |
| QCR-DB-003 | 迁移 | P1 | 不动存量数据 | 迁移前后各取快照 | 对比 `data_episodes`、QA 分数 | 全部不变；没有任何用户被自动授予角色 |
| QCR-DB-004 | 迁移 | P1 | 钱包对不上 fail closed | 迁移完成；某管理员的钱包在 `users` 里没有对应的 `solana_receive_address`（或对应用户不是 `expert qa`） | 该管理员访问 access、调 reject | `can_reject:false`；reject 返回 403。注意：`admin_whitelist.user_id` 是否为空**与此无关** |
| QCR-DB-005 | 迁移 | P1 | 迁移前行为 | 本地库未执行迁移 | 访问 access | 返回 `can_reject:false`（不出现 500）；前端不显示入口 |
| QCR-DB-006 | 迁移 | P2 | RESTRICT 影响 | 已有审计记录 | 尝试删除被引用的 Episode / 用户 / `admin_whitelist` 行 | 删除被拒绝；提示测试数据清理需先处理审计记录（记录在案） |
| QCR-DB-007 | 迁移 | P1 | 已跑过旧迁移的环境 | 环境已执行过第一版迁移（含 `user_id` 列），只更新应用到 `5dd0b78` 之后 | 不再执行任何新 SQL，直接用 A1 测拒绝 | 能正常拒绝，不需要补迁移；`user_id` 列保留且不影响结果 |
| QCR-DB-008 | 迁移 | P1 | 删除 `user_id` 列不影响授权 | 测试库（仅限测试库） | `ALTER TABLE admin_whitelist DROP COLUMN user_id`，再访问 access | A1 仍 `can_reject:true`，无 500 |
| QCR-DB-009 | 迁移 | P1 | 核对 SQL | 迁移文件末尾的核对查询 | 执行 `SELECT a.admin_id, a.wallet_address, u.userid, u.qa_role FROM admin_whitelist a LEFT JOIN users u ON u.solana_receive_address = a.wallet_address` | 每个能拒绝的管理员恰好 1 行且 `qa_role='expert qa'`；重复、缺失、大小写不一致的与界面上是否有 `Reject episode` 一一对应 |
| QCR-REG-001 | 回归 | P0 | Uploads 主流程 | 普通管理员 / A1 | 走一遍 PRIS-348 的筛选、搜索、排序、详情弹窗、Browser Download | 与改动前一致；`Failed only` 视图里失败 Episode 仍可勾选下载，徽章仍是 `Rejected`；没有出现多余的 `QA rejected` 项 |
| QCR-REG-002 | 回归 | P0 | My Data 普通 Episode | C1/C2 | 选择、预览、下载一个正常 Episode；对一个客户拒绝的 Episode 走原流程 | 与改动前一致；客户拒绝的徽章和 replacement 逻辑不变 |
| QCR-REG-003 | 回归 | P1 | Upload Dashboard 普通数据 | O1，没有被拒数据 | 查看 Dashboard、时长、趋势图、Episode 抽屉 | `Accepted` / `Rejected` / `Pending` 徽章和各项统计与改动前一致 |
| QCR-REG-004 | 回归 | P1 | Jobs 其他阶段 | 不同阶段的 Episode | 查看 Jobs 列表和时间线 | `initial`、`qc`、`rejected`、`customer_*` 阶段、计数、时间线不变 |
| QCR-REG-005 | 回归 | P1 | 重复视频审核 | 有重复视频待审核的 Upload（`REVIEW_*`） | 做批准、拒绝的完整流程 | 流程正常完成；Upload 状态在审核中不被 worker 覆盖，审核完成后状态正确（对应 `REVIEW_%` 的改动） |
| QCR-REG-006 | 回归 | P1 | QA 队列（顺带改动） | 一个没有任何 `DERIVED_READY` Episode 的 Upload（状态在 QA 状态集合内） | 打开 QA 队列 | 该 Upload 不再出现（新增条件），与产品确认是否预期；有就绪 Episode 的 Upload 正常出现 |
| QCR-REG-007 | 回归 | P1 | 订单交付 | 正常 Episode 的订单 | 触发交付 worker | 能正常 `succeeded`，新增的 `check_eligible` 不误伤 |
| QCR-REG-008 | 回归 | P1 | Assign Episodes to Orders | 有订单 | 选订单、勾选、分配 | 与改动前一致；非 Expert QA 管理员看到的界面不变（没有拒绝按钮） |
| QCR-REG-009 | 回归 | P2 | 预览池 | 正常 Upload 的预览发布 | 运行预览 worker | 发布数量、统计（`ready` / `failed`）与改动前一致 |
| QCR-REG-010 | 回归 | P2 | SDK 下载包 | 只含 `DERIVED_READY` Episode 的包 | 创建下载会话并下载 | 正常，不受新增的“不可用 Episode”检查影响 |

---

## 8. 变更记录

| 日期（北京时间） | 来源 | 变化 | 对文档和用例的影响 |
| --- | --- | --- | --- |
| 2026-10-27 | `1223525`、`b8f7e00`、`fd49612` | 首版：Expert QA 永久拒绝 Episode；管理员入口、`QA rejected` 筛选、Operator 可见原因、My Data 不可用、订单交付和 worker 联动 | 第 1–7 节首版 |
| 2026-10-27 13:12 | 后端 `5dd0b78` | **授权方式改变**：不再读取手工维护的 `admin_whitelist.user_id`，改为“管理员登录钱包 = `users.solana_receive_address`（精确、区分大小写、必须唯一）且 `qa_role='expert qa'`”；`expert_rejection_identity` 新增 `wallet_address` 入参，`access`、`reject` 以及持锁复查都用 JWT 钱包；迁移文件里 `user_id` 列保留但标注为遗留，去掉了手工映射步骤；新增 5 个后端用例（旧映射不能覆盖授权、大小写和重复钱包、中途改钱包、用户 37 / 管理员 6726 无映射可拒绝、请求体不能伪造身份） | 更新 2.2、4.3、第 5 节账号（新增 A5–A7）、第 6 节第 1 条、6A；用例新增 `QCR-ACC-010` 到 `017`、`QCR-DB-007` 到 `009`；改写 `QCR-ACC-008`、`QCR-DB-004`，微调 `QCR-API-001`、`QCR-DB-002` |
