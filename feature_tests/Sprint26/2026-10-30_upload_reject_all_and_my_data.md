# 2026-10-30 testing：Upload 批量 QA 拒绝 + My Data 滚动 / SDK 说明

> 分析日期：2026-10-30（UTC+8）  
> 分支：三个仓库均已拉取并同步 `origin/testing`。  
> 作者 lanmanc。作者时区为 EDT（UTC−4），GitHub 按 UTC 分组会显示 **Oct 29**；按北京时间是 **2026-10-30**。  
> 前置：单条 Expert QA 永久拒绝见 [`PRIS-398_add_QC-reject_function.md`](./PRIS-398_add_QC-reject_function.md)。今天在此之上增加 **按 Upload 一次性拒绝全部可用 Episode**，并把拒绝请求改打 Cloud Run 直连。营销站另修 My Data 页面滚动和 SDK 下载说明。

| 仓库 | Commit | 时间（北京时间） | Message | 改动 |
| --- | --- | --- | --- | --- |
| 前端 `app-prismax-rp` | [`fafe88e`](https://github.com/PrismaXAI/app-prismax-rp/commit/fafe88e29952489e9f3000ffb022ee29fd9cde8b) | 00:45 | Add reject all episodes action to admin upload groups | 4 个文件，+59 / −11 |
| 后端 `app-prismax-rp-backend` | [`c2fda6a`](https://github.com/PrismaXAI/app-prismax-rp-backend/commit/c2fda6af75bb094d452c0af4bec371fbb080375b) | 00:45 | Add atomic upload-wide Expert QA episode rejection | 3 个文件，+135 / −11 |
| 前端 `app-prismax-rp` | [`454092e`](https://github.com/PrismaXAI/app-prismax-rp/commit/454092e884e24a6ff28e26257d44b2a03bf84b26) | 01:06 | Use direct backend for admin rejection requests | 2 个文件，+21 / −4 |
| 营销站 `prismax-marketing-rp` | [`15917c9`](https://github.com/PrismaXAI/prismax-marketing-rp/commit/15917c94698a2b67130c120eee807c12e9f33613) | 07:21 | Fix My Data page scrolling and SDK download instructions | 7 个文件，+81 / −9 |
| 营销站 `prismax-marketing-rp` | [`0a0d237`](https://github.com/PrismaXAI/prismax-marketing-rp/commit/0a0d23791c857cf35b50501ab50033c14df1149b) | 07:22 | Merge main into testing with reviewed release contents | merge，相对上一笔 **无文件 diff** |

`fafe88e` 与 `c2fda6a` 是配套功能（时间戳差 1 秒）。`454092e` 是 21 分钟后的路由修正。`0a0d237` 只把 `main` 历史接到 `testing`，工作区内容与 `15917c9` 相同。

---

## 1. 业务目标

1. Expert QA 管理员可以在 Uploads 分组上点 **Reject all episodes**，用同一条原因，一次拒绝该 Upload 里当前所有可用 Episode（含本页没展开、没翻到的）。
2. 批量拒绝必须原子：中途失败整批回滚；已拒绝的保留原原因；processing / failed 跳过；不可恢复。
3. 权限、自拒限制、审计、下架预览、失败 pending 交付，与单条拒绝共用同一套规则（见 PRIS-398）。
4. 拒绝请求直连数据管线 Cloud Run，避开 `data.prismaxserver.com` 前的 Cloudflare；后端未部署时给出明确提示，而不是把 HTML 404 当成业务失败。
5. 营销站 My Data：SDK 说明和 Episode 列表变长时页面能整页滚动；SDK 三步说明和命令示例在未选 package 时也可见。

---

## 2. 总体链路

```text
Admin UI（app-prismax-rp）
  Uploads 分组 → Reject all episodes
  EpisodeRejectionModal（upload 模式）
       │
       │ POST {PRISMAX_ADMIN_DOWNLOADS_URL}/data/admin/uploads/<id>/reject
       │ Authorization: Bearer <adminToken>
       │ body: { "reason": "<trimmed>" }
       ▼
Data pipeline（app-prismax-rp-backend）
  JWT → Expert QA 钱包匹配 → 锁 upload + 全部 episode
  DERIVED_READY  → QA_REJECTED + 审计（同一 reason）
  QA_REJECTED    → 计入 already，不改 reason
  其他状态       → skipped
  preview 下架；pending 交付标 failed / QA_REJECTED
       │
       ▼
Operator / 客户
  被拒 Episode 行为与 PRIS-398 单条拒绝相同
  营销站 My Data 仍不可选、不可预览、不可下载（本次不改规则，只修滚动和 SDK 文案）
```

请求目标（`454092e` 之后）：

| 环境 | `PRISMAX_ADMIN_DOWNLOADS_URL`（拒绝走这条） | 不再使用的 `PRISMAX_DATA_PIPELINE_URL` |
| --- | --- | --- |
| 本地 | `http://127.0.0.1:8082` | 同左 |
| beta | Cloud Run `app-prismax-data-pipeline-beta-….run.app` | 同左 |
| 生产 | Cloud Run `app-prismax-data-pipeline-….run.app` | 公网 `https://data.prismaxserver.com`（Cloudflare） |

与 Admin Browser Download 同一条直连路径。单条拒绝 `POST /data/admin/episodes/<id>/reject` 也改打这条 URL。

---

## 3. 后端：原子批量拒绝

新增 `POST /data/admin/uploads/<int:upload_id>/reject`。鉴权、reason 校验与单条接口相同：

| 条件 | 结果 |
| --- | --- |
| 无管理员 JWT / 非管理员 | 401 / 403 |
| body 不是 JSON 对象 | 400 `A JSON object with a reason is required` |
| reason 空 / 纯空白 / 非字符串 | 400 `A rejection reason is required` |
| reason 超过 2000 字符 | 400 `Rejection reason must be 2000 characters or fewer` |
| 不是 Expert QA | 403 `Expert QA access required` |
| Upload 不存在 | 404 `Upload not found` |
| 当前用户是该 Upload 的上传者 | 403 `You cannot reject your own uploaded data` |

`reject_upload()` 在同一事务里：

1. `FOR UPDATE` 锁 `data_uploads`。
2. 按 `episode_id` 顺序 `FOR UPDATE` 锁该 Upload 下全部 Episode（锁顺序与单条拒绝、QA 提交一致，避免死锁）。
3. `FOR SHARE` 再校验 Expert 身份（防止事务中改角色 / 改钱包）。
4. 分类：`DERIVED_READY` → 本次拒绝；`QA_REJECTED` → already；其余 → skip。
5. 有待拒 id 时调用 `_apply_episode_rejections()`（单条拒绝也改为走这个函数）：
   - 插入 `data_episode_rejections`（`unnest` 一批 id，同一 reason）
   - `data_episodes.status = QA_REJECTED`
   - `data_preview_episodes.is_displayed = FALSE`（文件保留，只下架展示）
   - 若存在 `data_order_delivery`：该批 id 下 `pending` 行改为 `failed`，`error_stage=eligibility`，`error_code=QA_REJECTED`

成功响应（HTTP 200）：

```json
{
  "success": true,
  "data": {
    "upload_id": 7,
    "rejected_episode_ids": [11, 12, …],
    "already_rejected_episode_ids": [10],
    "rejected_count": 201,
    "already_rejected_count": 1,
    "skipped_count": 2
  }
}
```

`skipped_count = 该 Upload 全部 Episode 数 − rejected_count − already_rejected_count`。

口径：

- **不改 Upload 级 status**（测试断言仍是 `REVIEW_THIRD_ROUND_SUCCEEDED`）。
- 已拒绝的 **不覆盖 reason**。
- processing / failed **故意跳过**；它们日后变成 `DERIVED_READY` 后，需要再拒一次才会覆盖。
- 全部已拒、没有 `DERIVED_READY` 时仍 200，`rejected_count=0`（幂等）。
- 中途失败整批回滚（测试用 trigger 在更新 episode 11 时抛错，确认审计、状态、preview 都不变）。
- 并发：bulk 与单条同时打，靠行锁，最终审计条数正确、不 500。
- 不拒其他 Upload 的 Episode。

---

## 4. 前端：Reject all + 直连后端

### 4.1 入口与弹窗（`fafe88e`）

- 权限仍看 `GET /data/admin/episode-rejections/access` 的 `can_reject`。为 true 时，每个 Upload 分组标题旁出现红色 **Reject all episodes**（`aria-label` 为 `Reject all episodes in upload <id>`）。
- Browser Download 进行中按钮置灰。
- 点击：关掉单条拒绝弹窗和 Episode 详情，打开同一套 `EpisodeRejectionModal`，传入 `upload`。
- 弹窗差异：

| 项 | 单条 | 批量 |
| --- | --- | --- |
| 标题 | `Reject episode <id>` | `Reject all episodes in <upload_label 或 UPL-<id>>` |
| 说明 | 永久移除这一条，不可恢复 | 拒绝该 Upload **当前所有可用** Episode，**含本页未展示的**；同一 reason 写到每条新拒绝的；已拒绝保留原 reason；processing / failed 跳过；不可恢复 |
| 接口 | `POST …/episodes/<id>/reject` | `POST …/uploads/<id>/reject` |
| 原因 | 必填，trim，max 2000 | 同左 |

### 4.2 成功后的本地状态

`onRejected` 同时吃两种响应：批量用 `rejected_episode_ids + already_rejected_episode_ids`，单条用 `[episode_id]`。然后：

- 从 Browser Download 勾选、订单待分配勾选、已分配列表里清掉这些 id
- toast：`<rejected_count> episodes rejected; <already_rejected_count> already rejected; <skipped_count> processing or failed episodes skipped.`
- 刷新订单 Episode 列表，清空预览缓存，Uploads 从第一页重载

自动化用例覆盖：勾选了 31 个 Episode 的 upload 7，一次请求打 `/uploads/7/reject`，成功后 Browser Download 按钮置灰（选择被清空）。

### 4.3 路由与错误（`454092e`）

拒绝改为 `PRISMAX_ADMIN_DOWNLOADS_URL`。额外：

| 情况 | 前端表现 |
| --- | --- |
| HTTP 404 | `This rejection endpoint is not available yet. Please wait for the backend deployment and try again.` 弹窗不关，原因保留，不调用 `onRejected` |
| 响应体不是 JSON（网关 HTML） | `response.json().catch(() => ({}))`，按上面 404 或通用失败处理，不二次抛错 |
| 浏览器 `TypeError`（断网 / CORS / 连接被掐） | `Could not confirm the request. Refresh the upload status before trying again.` 因为请求可能已经在服务端成功 |
| 其他 4xx/5xx | 显示后端 `msg` 或 `Could not reject episode.` |

单条拒绝也走直连 URL，回归时 Network 里路径应是 Cloud Run，而不是 `data.prismaxserver.com`。

---

## 5. 营销站：My Data 滚动与 SDK 说明

### 5.1 滚动（`15917c9`）

原先 `.page` / workspace 是固定视口 + `overflow: hidden`，SDK 面板和 Episode 表一变长就被裁掉。进入 `myData` 后：

- `main` 增加 `.pageMyData`：`height: auto; min-height: 100dvh; overflow: visible`
- workspace：`height: auto; overflow: visible`
- 右侧从两段 `fr` 改成预览区 `clamp(320px, 52dvh, 640px)` + 下方说明/列表 `auto`

点 **SDK download** 展开面板时 `scrollIntoView`；按钮带 `aria-controls="my-data-sdk-downloads"`。

### 5.2 SDK 说明

未选 package 时以前不渲染 `<pre>`，用户看不到命令。现在：

1. 固定三步：建 API key 并在展示时保存 → 在下方表格勾选 Episode 后点 Create package（或选已有包）→ 在终端跑命令，把占位 key 换成已保存的 key
2. **命令示例始终显示**；没选 package 时用 `pkg_your_package_id`，并提示 `Select or create a package to fill in its ID in the example below.`
3. 选中已有 package 后，示例里的 id 换成真实 `package_id`，占位符消失

### 5.3 merge `0a0d237`

`Merge main into testing with reviewed release contents`。tree 与 `15917c9` 相同，不引入新文件行为。带入的 main 历史（forum SSR、SDK workflow、订阅入口等）内容此前已在 testing 侧。回归时不必当新功能测，确认 testing 能正常构建即可。

---

## 6. 已知口径和注意点

1. **部署顺序**：前端 `454092e` 依赖后端 `c2fda6a`。前端先上、后端未上时，批量（以及改直连后的单条）会 404，弹窗提示等后端部署。不要当成权限失败。
2. **直连 CORS**：生产页面 origin 必须在数据管线 CORS 白名单里。Browser Download 已经走这条 URL，拒绝应同样可预检通过；若失败，错误会落到 TypeError 文案。
3. **本页未展示也会被拒**：折叠、分页、筛选导致没看到的 `DERIVED_READY` Episode 同样进入 `rejected_episode_ids`。测时必须用「列表只显示部分 Episode 的 Upload」。
4. **processing 不会自动补拒**：DERIVING / failed 被 skip；它们变 `DERIVED_READY` 后仍可用，除非再点一次 Reject all 或单条拒绝。
5. **Upload 状态不变**：全部 Episode 被拒后，Upload 行可能从默认 Uploads 视图消失（没有可用 Episode），但库里 upload status 不是 `QA_REJECTED`。用 `QA rejected` 筛选应仍能看到。
6. **自拒检查在分类之前**：Expert QA 拒自己的 Upload，即使里面已经有被拒 Episode，仍 403，不会走幂等 200。
7. **pending 交付才改 failed**：已 `succeeded` 的 delivery 不动（与 PRIS-398 相同）。
8. **营销站不改拒收规则**：My Data 对被拒 Episode 的禁用逻辑仍是 PRIS-398；本次只保证页面能滚到 SDK 区和表格底部。
9. 仓库自带自动化：后端 `test_episode_rejections.py` 新增 bulk 成功 / 并发 / 回滚 / 自拒 / 端点校验；前端 `EpisodeRejectionModal.test.js`、`RoboticDataAdmin.downloads.test.js`；营销站 `tests/myDataSdkDownloads.test.mjs`。**本次分析未运行这些用例。**

---

## 7. 测试数据与环境

**账号**（沿用 PRIS-398 第 5 节）

- A1：Expert QA 管理员（可拒绝他人数据）
- A2：普通管理员（无 Expert 角色）
- A4：Expert QA，同时是某个 Upload 的上传者
- O1：该 Upload 的 Operator；C1：能打开营销站 My Data 的客户

**Upload / Episode**

- U-MIX：同一 Upload 内同时有 `DERIVED_READY`（数量大于一页/未全部展开）、已 `QA_REJECTED`（原因 X）、`DERIVING` 或 `DERIVED_VALIDATION_FAILED`；其中若干条已勾进 Browser Download，若干条已勾进 / 已分配到订单，若干条 `data_order_delivery.status=pending`，另有 `succeeded`
- U-READY：全部 `DERIVED_READY`，Episode 数明显超过当前页可见数
- U-DONE：已全部 `QA_REJECTED`，无 `DERIVED_READY`
- U-SELF：A4 自己上传的，含 `DERIVED_READY`
- U-OTHER：另一个 Upload，含 `DERIVED_READY`（确认批量不会误伤）

**环境**

- `testing`：三个仓库 `testing` 分支，后端已含 `c2fda6a`，前端已含 `454092e`
- 管理员端 `app-prismax-rp`；营销站 `prismax-marketing-rp` 的 My Data
- DevTools Network（确认拒绝打 Cloud Run，且批量只发 **1** 次 `/uploads/<id>/reject`）
- 能查库：`data_episodes.status`、`data_episode_rejections.reason`、`data_preview_episodes.is_displayed`、`data_order_delivery`、`data_uploads.status`

---

## 8. 测试用例

优先级：P0 必测 / P1 重要 / P2 补充。账号和数据见第 7 节。单条拒绝、权限钱包匹配、Operator 抽屉、客户 My Data 不可用等仍以 PRIS-398 为准，本表不重复，只覆盖 **2026-10-30 这五笔提交**。同样内容的 CSV 见 `2026-10-30_upload_reject_all_and_my_data_test_cases.csv`。

| ID | 模块 | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
| --- | --- | --- | --- | --- | --- | --- |
| BULK-ACC-001 | 权限 | P0 | Expert QA 看到 Reject all | A1 登录；Uploads 有分组 | 打开 `Data Download` → `Uploads` | `GET /data/admin/episode-rejections/access` 为 `can_reject:true`；每个 Upload 分组旁有 `Reject all episodes`；单条 `Reject episode` 仍在 |
| BULK-ACC-002 | 权限 | P0 | 非 Expert 没有入口 | A2 登录 | 打开 Uploads | 无 `Reject all episodes`，也无 `Reject episode` |
| BULK-ACC-003 | 权限 | P0 | 不能拒自己的 Upload | A4 登录；打开 U-SELF | 点 `Reject all episodes`，填原因提交；或直接 `POST /data/admin/uploads/<id>/reject` | 403 `You cannot reject your own uploaded data`；弹窗保留原因；该 Upload 内 Episode 状态、审计都不变 |
| BULK-ACC-004 | 权限 | P0 | 无 token / 非管理员调批量接口 | 无 / 普通用户 JWT | `POST /data/admin/uploads/<id>/reject` | 无 token 401；非管理员 403；不改库 |
| BULK-UI-001 | 弹窗 | P0 | 批量弹窗文案 | A1；U-MIX 有 `upload_label` | 点该分组 `Reject all episodes` | 标题 `Reject all episodes in <label>`；说明含 `including episodes not shown on this page`、已拒绝保留原 reason、processing/failed 跳过、不可恢复；原因框必填；`Permanently reject` 初始置灰 |
| BULK-UI-002 | 弹窗 | P1 | 无 label 时标题用 UPL-id | A1；某 Upload 无 `upload_label` | 点 `Reject all episodes` | 标题为 `Reject all episodes in UPL-<upload_id>` |
| BULK-UI-003 | 弹窗 | P0 | 原因必填与 trim | 批量弹窗已打开 | 不填 / 只填空格；再填 `  Wrong task throughout  ` 提交 | 前两种不能提交；提交时 body 为 `{"reason":"Wrong task throughout"}`，带 `Authorization: Bearer <admin token>` |
| BULK-UI-004 | 弹窗 | P0 | 只发一次 uploads/reject | A1；U-READY 可见 1 页、实际 30+ 条 `DERIVED_READY`；已勾选其中若干进下载面板 | 提交批量拒绝，抓包 | **仅 1 次** `POST …/data/admin/uploads/<id>/reject`；**没有**对每个 episode 打 `/episodes/<id>/reject`；目标 host 是 Cloud Run（`PRISMAX_ADMIN_DOWNLOADS_URL`），不是 `data.prismaxserver.com` |
| BULK-UI-005 | 弹窗 | P0 | 成功 toast 与选择清理 | 同上，且部分 Episode 已在订单待分配 / 已分配 | 提交成功 | 弹窗关闭；toast 为 `N episodes rejected; M already rejected; K processing or failed episodes skipped.`；Browser Download 里这些 id 消失，按钮在无选择时置灰；订单勾选和已分配列表同步移除；Uploads 从第一页重载 |
| BULK-UI-006 | 弹窗 | P1 | 下载中按钮禁用 | A1；Browser Download 进行中 | 看 Upload 分组 | `Reject all episodes` 置灰；下载结束后恢复 |
| BULK-UI-007 | 弹窗 | P1 | 打开批量会关掉详情 | A1；已打开某 Episode 详情 | 点该 Upload 的 `Reject all episodes` | 详情关闭，出现批量弹窗 |
| BULK-UI-008 | 弹窗 | P1 | 提交中不可重复点 | 网络限速 | 提交后连点 | 按钮 `Rejecting…`，文本框和 Cancel 不可用；只发一次请求 |
| BULK-UI-009 | 弹窗 | P0 | 失败保留弹窗 | 让接口 403 / 409 / 500 | 提交 | `role=alert` 显示后端 `msg` 或 `Could not reject episode.`；弹窗不关，原因保留，可改后重试 |
| BULK-UI-010 | 弹窗 | P0 | 后端未部署 404 | 前端已是 `454092e`，后端尚未有 `/uploads/<id>/reject`；或 mock 404 + HTML | 提交批量拒绝 | 提示 `This rejection endpoint is not available yet. Please wait for the backend deployment and try again.`；不调用成功回调；原因仍在 |
| BULK-UI-011 | 弹窗 | P1 | 网络 TypeError | DevTools 断网或拦掉请求 | 提交 | 提示 `Could not confirm the request. Refresh the upload status before trying again.`；随后刷新 Uploads，以服务端真实状态为准，不盲目再拒 |
| BULK-UI-012 | 弹窗 | P1 | 单条拒绝也走直连 | A1；任一 `DERIVED_READY` | 单条 `Reject episode` 提交，抓包 | 请求为 `{ADMIN_DOWNLOADS_URL}/data/admin/episodes/<id>/reject`，不是 pipeline 公网域名 |
| BULK-API-001 | 接口 | P0 | 批量成功分类 | A1 JWT；U-MIX | `POST /data/admin/uploads/<id>/reject`，reason 带空格 | 200；`rejected_episode_ids` = 提交前所有 `DERIVED_READY`（含当时列表没展示的）；`already_rejected_episode_ids` = 原先已拒的；`skipped_count` = processing/failed 数量；新审计 reason 已 trim；旧审计 reason 仍为 X |
| BULK-API-002 | 接口 | P0 | 库内副作用 | 上一条成功后查库 | 核对被拒 id、already id、skipped id | 新拒的：`status=QA_REJECTED`，preview `is_displayed=false`，pending delivery → `failed` / `QA_REJECTED`；already：reason 未改；skipped：状态未改；`succeeded` delivery 未改；**`data_uploads.status` 未变**；U-OTHER 未动 |
| BULK-API-003 | 接口 | P0 | 未展示的 Episode 也被拒 | U-READY 折叠或只加载了部分卡片 | 批量拒绝后查库 / 开 `QA rejected` 筛选 | 该 Upload 下所有原 `DERIVED_READY` 均为 `QA_REJECTED`，不只是当时可见的那些 |
| BULK-API-004 | 接口 | P0 | 幂等再拒 | U-DONE 或刚批量拒完的 Upload | 再用另一条原因调同一接口 | 200，`rejected_count=0`，`already_rejected_count` 为已拒数；审计 reason 全部仍是第一次的，没有变成新原因 |
| BULK-API-005 | 接口 | P0 | Upload 不存在 | A1 JWT | `POST /data/admin/uploads/999999/reject` | 404 `Upload not found` |
| BULK-API-006 | 接口 | P0 | reason 校验 | A1 JWT | 分别发非 JSON、数组、`{}`、空 reason、2001 字符 | 非对象 400 `A JSON object with a reason is required`；空 reason 400 `A rejection reason is required`；超长 400 `Rejection reason must be 2000 characters or fewer` |
| BULK-API-007 | 接口 | P1 | 2000 字符边界 | A1 JWT；U-READY | reason 正好 2000 字符 | 200 成功 |
| BULK-API-008 | 接口 | P1 | 并发 bulk + 单条 | U-MIX 中一条 `DERIVED_READY` | 同时发 uploads/reject 和该 episode 的 episodes/reject | 都不 500；该 Episode 只有 1 条审计；其余 `DERIVED_READY` 也被 bulk 拒掉 |
| BULK-API-009 | 接口 | P1 | 事务回滚 | 测试库让其中一条 UPDATE 失败 | 调 bulk reject | 整批回滚：无新审计，原 `DERIVED_READY` 仍就绪，preview 仍展示 |
| BULK-API-010 | 接口 | P1 | processing 跳过后变就绪 | U-MIX 中 skipped 的 Episode 后来变成 `DERIVED_READY` | 打开 Uploads | 该 Episode 重新出现在可用数据里，可被单条拒绝或再次 Reject all；不会自动变成 `QA_REJECTED` |
| BULK-REG-001 | 回归 | P0 | Operator 看到批量原因 | O1 打开被批量拒绝的 Episode | 看 Upload Dashboard / Jobs 抽屉 | 徽章 `QA rejected`；原因是本次填写的同一条（已拒过的仍是旧原因）；无审核人姓名；可 Review video |
| BULK-REG-002 | 回归 | P0 | 客户 My Data 不可用 | C1 打开含被拒 Episode 的 My Data | 找这些行 | 不可勾选、不可预览、不可下载；质量列 Unavailable / QA rejected（规则同 PRIS-398，批量只是一次拒多条） |
| BULK-REG-003 | 回归 | P1 | QA rejected 筛选 | A1；批量拒完 U-READY | 开 `QA rejected` pill | 能看到该 Upload 及被拒卡片；默认 Uploads 视图不再把它们当可下载数据 |
| MYD-SCR-001 | My Data 滚动 | P0 | myData 可整页滚动 | C1 登录营销站；My Data 列表足够长 | 进入 Robotic Data → My Data，滚到页底 | 页面随内容增高，SDK 区、筛选、表格底部都能滚到，不被视口裁切；预览区高度大约半屏（`52dvh`，约 320–640px） |
| MYD-SCR-002 | My Data 滚动 | P1 | 展开 SDK 自动滚到面板 | 同上；SDK 面板默认收起 | 点 `SDK download` | 面板展开并滚入视野；按钮 `aria-expanded=true`，`aria-controls=my-data-sdk-downloads`；再点一次收起 |
| MYD-SCR-003 | My Data 滚动 | P1 | 非 myData 分区不受影响 | C1 | 打开 Browse / 其他 section | 无 `.pageMyData` 行为，原固定视口布局仍可用，无异常双滚动条 |
| MYD-SDK-001 | SDK 说明 | P0 | 未选 package 也显示步骤和示例 | C1；有 Researcher / 组织下载权限 | 展开 SDK downloads，不选 package | 有 3 条有序列表（建 key → 勾选并 Create package 或选已有包 → 终端替换 key 跑命令）；`<pre>` 可见且含 `pip install prismax` 和占位 `pkg_your_package_id`；提示 `Select or create a package to fill in its ID in the example below.` |
| MYD-SDK-002 | SDK 说明 | P0 | 选已有 package 替换示例 id | 已有 package（如 `pkg_existing`） | 在下拉里选中该 package | `<pre>` 变为 `prismax download pkg_existing --output …`；不再出现 `pkg_your_package_id` |
| MYD-SDK-003 | SDK 说明 | P1 | 无选择时 Create 不可用 | 未勾选 Episode | 看 Create package | 按钮 disabled（原有逻辑保留）；说明和示例仍显示 |
| MYD-SDK-004 | SDK 说明 | P1 | 文案与权限提示 | 个人数据无 Researcher 权限的账号 | 读 SDK 面板首段 | 仍提示组织可下载 Order episodes，个人数据需要 Researcher access |
| MYD-Mrg-001 | merge | P2 | testing 含 main 历史且无额外 diff | 营销站 `testing` = `0a0d237` | 打开 My Data、Forum、订阅入口做冒烟 | 与 `15917c9` 行为一致；无空白页 / 构建错误；不把这次 merge 当新功能验收 |
