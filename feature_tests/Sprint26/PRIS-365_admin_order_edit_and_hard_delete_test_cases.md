# Admin 订单编辑与永久删除：逻辑分析与测试用例

> 分析日期：2026-10-19（UTC+8）  
> 范围：`app-prismax-rp-backend`、`app-prismax-rp`、`prismax-marketing-rp`  
> 作者 lanmanc，2026-10-17 合进各自 `testing`。三条 merge commit 没有额外改动。

| 仓库 | Commit | 时间（作者时区 / 北京时间） | Message |
| --- | --- | --- | --- |
| backend | `223f989` | 2026-10-16 14:45 `-0400` / 10-17 02:45 | Allow admin order editing and permanent deletion with invoice safeguards |
| backend | `9a6d846` | 2026-10-16 14:45 `-0400` / 10-17 02:45 | Merge `origin/testing` into `testing` |
| admin 前端 | `43f4811` | 2026-10-16 14:43 `-0400` / 10-17 02:43 | order edit and deletion added |
| admin 前端 | `6b82e32` | 2026-10-16 14:46 `-0400` / 10-17 02:46 | Merge `origin/testing` into `testing` |
| 营销站 | `b369fc5` | 2026-10-16 14:45 `-0400` / 10-17 02:45 | Label deleted order references on customer invoices |
| 营销站 | `f72e013` | 2026-10-16 14:45 `-0400` / 10-17 02:45 | Merge `origin/testing` into `testing` |

---

## 1. 业务目标

Admin 在订单开票之前可以改条款，并且可以永久删掉一张订单。删掉之后生产数据和发票还在。

- 可编辑状态：Draft、Submitted、Pending approval、Production、Delivering、Ready for invoice。Cancelled 和 Complete 不能改。任何发票引用过这张订单之后也不能改。
- 编辑不改变状态，不重开客户验收，不改 Job、上传、Episode。
- 删除在任何状态都可以做，包括已开票。订单行被物理删掉。Job 只是把 `order_id` 清空，Job 本身、上传、Episode、文件和发票都留着。
- 开票时单独确认每个订单的 final hours。金额按确认工时乘时薪，不再直接用订单上的申请工时。

客户自己的编辑和取消规则没有放宽。Production 及之后，owner 仍然不能改订单。

---

## 2. 部署前迁移

两条 SQL 都要在发版前手工执行。服务启动不会自动跑。

| 脚本 | 作用 |
| --- | --- |
| `20261014_invoice_deleted_order_snapshots.sql` | `data_invoices.deleted_order_snapshots JSONB NOT NULL DEFAULT '{}'` |
| `20261014_invoice_final_hours.sql` | `data_invoices.final_hours JSONB NOT NULL DEFAULT '{}'` |

未加 `deleted_order_snapshots` 时，删除已开票订单会在写快照处失败。未加 `final_hours` 时，开票插入会失败。

---

## 3. 编辑

```text
Admin PATCH /api/admin/orders/<ORD-id>
    │  confirmed 不是 JSON true     → 409  confirmation_required
    │                                 msg: second confirmation is required
    │  没有 expected_updated_at      → 409  order_changed
    │                                 msg: reload the order before editing
    │  body 里的 organization_id
    │  和当前订单不同                → 409  organization_locked
    │                                 msg: organization cannot be changed
    │  状态是 cancelled / complete   → 409  order_locked
    │                                 msg: this order can no longer be edited
    │  updated_at 和期望值不同       → 409  order_changed
    │                                 msg: the order changed; reload and try again
    │  已有发票引用                  → 409  order_invoiced
    │                                 msg: invoiced orders cannot be edited
    │  已有 Episode 或坏数据报告
    │  却改了 Robot                  → 409  robot_locked
    │  去掉了已有交付的任务类别      → 409  task_locked
    │  Production / Delivering /
    │  Ready for invoice 仍有未映射
    │  的自定义任务                  → 409  task_mapping_required
    ▼
状态保持不变
历史事件 order_updated_by_admin，details 里有 before / after
```

锁定看的是 Episode 是否存在，不看接受工时。时长为 0 的 Episode、被报告为坏数据的 Episode 也会锁住对应类别，并锁住 Robot。已锁定类别不能换任务、不能删除；目标工时仍能改，可以低于已交付工时。已有 Episode 不会被删。可以新增类别。

Draft、Submitted、Pending approval 不要求时薪为正，也不要求自定义任务已经映射到目录。从 Production 起，时薪必须为正，任务必须已映射。

界面：

- 详情里 `allowed_actions` 含 `edit`，并且订单没有关联发票时，才显示 **Edit order**。没有 `updated_at` 或没有 `edit_locks` 时按钮禁用。已开票即使 `allowed_actions` 里还带着 `edit`，按钮也隐藏。
- 组织下拉在编辑时禁用。
- 没有任何字段变化就保存，停在表单里，文案 `No changes to save.`，不发请求。
- 有变化时先出 **Confirm order changes**，表格是 Field / Before / After。确认后才 `PATCH`，body 带 `confirmed: true` 和打开订单时的 `expected_updated_at`。
- 保存失败回到编辑器，确认框关掉，错误显示在表单上。成功通知是 `Order updated.`

---

## 4. 永久删除

`DELETE /api/admin/orders/<ORD-id>`，Admin JWT，body 必须是 `{"confirmed": true}`。`confirmed: false`、缺字段、字符串 `"true"` 都是 `409` `confirmation_required`。客户路径 `DELETE /api/orders/<ORD-id>` 返回 `405`。

同一事务里：

1. 对订单加 advisory lock，并锁住引用它的发票行。
2. 把订单和订单项快照写进这些发票的 `deleted_order_snapshots`，键是订单数字 id。快照里有删除人和删除时间。
3. `UPDATE data_jobs SET order_id = NULL WHERE order_id = 该订单`。包含已经软删除的 Job。不改 Job 状态，也不取消 Job。
4. 删掉 `data_order_reported_episodes` 里这张订单的坏数据报告。
5. `DELETE FROM data_orders`。订单项、历史、附加 Episode 链接随外键级联删除。

目录任务、上传、Episode、文件、发票金额、PDF、付款状态都保留。客户通过这张订单得到的访问随之结束。

接口列表里的 `deleted_order_ids` 来自快照的键，格式是 `ORD-<id>`。完整快照不返回给前端。

界面上任何状态的订单详情都有 **Delete order**。确认标题是 `Permanently delete <名称或 ORD-id>?`，按钮是 **Permanently delete order**。成功通知：`Order permanently deleted. Production data and invoices retained.`

---

## 5. 发票

### 5.1 确认工时

Admin 在 Invoices 里勾选同一组织、状态为 Ready for invoice、且还没有发票的订单，附上 PDF，点 **Attach PDF & issue**。这时还没发请求，先打开 **Confirm final invoice hours**。

每个订单一行，默认值是该订单当前的 `total_hours`。金额按 `final hours × hourly rate` 重算，四舍五入到分。Go back 回到上传表单，不开发票。

确认后 `POST /api/admin/invoices` 的表单字段：

| 字段 | 内容 |
| --- | --- |
| `order_ids` | 选中的订单 |
| `file` | PDF |
| `final_hours` | `{"ORD-id": "小时"}` |
| `expected_order_versions` | 打开确认框时每个订单的 `updated_at` |

服务端先按当前订单版本核对 `expected_order_versions`，不一致则 `409` `order_changed`，文案 `orders changed; refresh and confirm invoice hours and amount again`，并且删掉刚上传的 PDF。通过后再在发票锁里插发票，并再对一次版本。

`final_hours` 必须正好覆盖选中的每张订单。每个值在 0 到 1000000000 之间，最多两位小数。不传这个字段时，后端用订单申请工时；Admin 界面总会传。

### 5.2 已删除订单的标记

发票行仍保留原来的 `order_ids` 和金额。`deleted_order_ids` 里的订单：

| 位置 | 显示 |
| --- | --- |
| Admin Invoices 表 | 原有名称或订单号后面加 ` (deleted)` |
| 营销站客户发票的 Orders included | `<ORD-id> (deleted)` |
| Admin Mark as complete 确认文案 | 已删除的订单不出现在 “Orders to complete” 里 |

付款只把还存在、且状态为 Ready for invoice 的订单改成 Complete。发票上的订单可以全部已经被删，付款仍然可以进行，金额不变。已经是 Complete 的订单保持 Complete。快照里没有记录、库里又找不到的订单，付款返回 `409`。

---

## 6. 已知实现口径

1. 删除是物理删除，不是把状态改成 cancelled。取消规则没有变。
2. 编辑不改状态。Production 订单改完工时后，进度按新目标重算，可以出现剩余工时或超出工时。
3. 已交付类别的任务选择和删除按钮禁用，工时输入框仍可改。
4. 零时长 Episode 和坏数据报告都算交付数据，会锁 Robot 和对应类别。
5. 编辑保存失败时确认框关闭，错误留在编辑器里。
6. 没有任何改动不能提交。
7. 组织下拉在编辑时禁用。接口若强行传另一个 `organization_id`，返回 `409` `organization_locked`。
8. Job 解除关联后，Job 名称、任务、付款状态都还在，只是不再挂这张订单。
9. 客户发票只给订单号加 `(deleted)`，不显示订单名称。这和 PRIS-384 里营销站发票表只显示订单号的口径一致。
10. `confirmed` 必须是 JSON 布尔值 `true`。字符串 `"true"` 不算确认。

---

## 7. 测试数据与环境

- 两条 `20261014_*.sql` 已在目标库执行。
- Admin 账号能进 Admin Orders 和 Invoices。
- 同一组织准备：一张未开票可编辑订单、一张 Production 且已有 Episode 的订单、一张 Ready for invoice、一张已开票、一张 Cancelled、一张 Complete。
- 一张挂着 Job 的订单，其中至少一条 Job 已经软删除但仍写着这个 `order_id`。
- 组织 owner 账号，能进营销站订单页，并且名下有一张含已删除订单的发票。
- 浏览器：桌面 Chrome。抓包看 `PATCH /api/admin/orders/<id>`、`DELETE /api/admin/orders/<id>`、`POST /api/admin/invoices`、`POST /api/admin/invoices/<id>/mark-paid`。

---

## 8. 测试用例

优先级：P0 必测 / P1 重要 / P2 补充。

| ID | 模块 | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
| --- | --- | --- | --- | --- | --- | --- |
| ORD-EDIT-001 | 编辑入口 | P0 | 开票前能编辑 | Admin 已登录。准备 Draft、Submitted、Pending approval、Production、Delivering、Ready for invoice 各一张，都没有发票 | 逐张打开详情 | 每张都有 **Edit order**，并且可点 |
| ORD-EDIT-002 | 编辑入口 | P0 | 终态和已开票不能编辑 | Cancelled、Complete 各一张；另一张 Ready for invoice 已经挂上发票，接口仍可能返回 `allowed_actions` 含 `edit` | 打开这三张详情 | 都没有 **Edit order**。已开票那张仍可看到发票信息 |
| ORD-EDIT-003 | 编辑入口 | P1 | 缺少版本或锁信息时按钮禁用 | 用接口把订单详情里的 `updated_at` 或 `edit_locks` 置空后再渲染；或找一条这两个字段缺失的响应 | 看 Edit order | 按钮存在但 disabled，点不开编辑器 |
| ORD-EDIT-004 | 编辑保存 | P0 | 无改动不发请求 | 一张可编辑订单 | 打开 Edit，不改任何字段，保存 | 表单内出现 `No changes to save.`；没有 `PATCH` |
| ORD-EDIT-005 | 编辑保存 | P0 | 确认后才保存，状态不变 | Production 订单，改 due date 和 notes | 保存，看 Confirm order changes 表格，点 Confirm changes | 表格只列出改过的字段。请求含 `confirmed: true` 和打开时的 `expected_updated_at`。通知 `Order updated.`。详情状态仍是 Production，截止日期和 notes 已更新 |
| ORD-EDIT-006 | 编辑保存 | P0 | 不改 Job 和 Episode | 订单下有 Job 和已交付 Episode | 把目标工时改大并确认 | Job 的 `order_id`、任务、付款状态不变。Episode 还在。历史有 `order_updated_by_admin`，details 含 before / after |
| ORD-EDIT-007 | 编辑保存 | P0 | 并发修改被拒绝 | 两个 Admin 同时打开同一张订单 | A 先保存成功；B 不刷新，用旧页面再保存 | B 收到 `409` `order_changed`，文案 `the order changed; reload and try again`。确认框关闭，编辑器里能看到这句错误。刷新后看到的是 A 的结果 |
| ORD-EDIT-008 | 编辑保存 | P0 | 已开票不能改 | 订单已被发票引用 | 直接 `PATCH /api/admin/orders/<id>`，带合法 `confirmed` 和当前 `expected_updated_at` | `409` `order_invoiced`，文案 `invoiced orders cannot be edited`。订单字段不变 |
| ORD-EDIT-009 | 编辑保存 | P1 | 缺少确认或版本 | 可编辑订单 | 分别发送：不带 `confirmed`、`"confirmed": "true"`、`"confirmed": false`、只有 `confirmed: true` 但没有 `expected_updated_at` | 前三种都是 `409` `confirmation_required`，文案 `second confirmation is required`。最后一种是 `409` `order_changed`，文案 `reload the order before editing`。都不写库 |
| ORD-EDIT-010 | 编辑保存 | P1 | 组织不能改 | 编辑界面；再用接口把 `organization_id` 改成另一个组织 | 看组织下拉；再发带不同 `organization_id` 的 PATCH | 下拉 disabled。接口 `409` `organization_locked`，文案 `organization cannot be changed` |
| ORD-EDIT-011 | 编辑保存 | P1 | Cancelled / Complete 接口拒绝 | 这两张订单 | 对每张发合法 PATCH | `409` `order_locked`，文案 `this order can no longer be edited` |
| ORD-EDIT-012 | 交付锁定 | P0 | 有 Episode 时 Robot 和类别锁定 | Production 订单有一条时长大于 0 的 Episode，任务类别已知 | 打开 Edit | Robot 按钮全部 disabled，提示 `Robot is locked because this order has delivery data.` 该类别的任务搜索和删除按钮 disabled，工时输入仍可改。说明文案包含 `Delivered categories cannot be changed or removed` |
| ORD-EDIT-013 | 交付锁定 | P0 | 工时可低于已交付，Episode 保留 | 同上，已交付 2 小时，目标原为 3 小时 | 把该类别目标改成 1 小时并确认 | 保存成功。该 Episode 仍在。进度按新目标重算，出现超出。状态仍是 Production |
| ORD-EDIT-014 | 交付锁定 | P1 | 零时长和坏数据也锁定 | 一张只有 0 秒 Episode 的订单；另一张对应类别只有坏数据报告、没有正向交付 | 分别打开 Edit，并尝试用接口换 Robot 或去掉该类别 | 界面同样锁住 Robot 和该类别。接口返回 `409` `robot_locked` 或 `409` `task_locked` |
| ORD-EDIT-015 | 交付锁定 | P1 | 可以新增类别 | 已有交付数据的 Production 订单，新类别已映射到目录 | 点 + Add task type，填一个新的目录任务和正数工时，确认 | 保存成功。旧类别和旧 Episode 还在，新类别出现在订单上 |
| ORD-EDIT-016 | 交付锁定 | P1 | 生产阶段不能留未映射任务 | Production 订单 | 用接口把任务改成 `task_id: null` 的自定义项，或把时薪传空 | `409` `task_mapping_required`，或时薪错误 `an agreed hourly rate is required`。Draft 订单把未映射自定义任务留在编辑里则按原有草稿规则，不套用这条生产锁 |
| ORD-EDIT-017 | 客户回归 | P1 | owner 仍不能改 Production | 组织 owner 登录营销站 | 打开一张 Production 订单 | 没有走到 Admin 这套编辑。`PATCH /api/orders/<id>` 返回 `409` `order_locked` |
| ORD-EDIT-018 | 客户回归 | P0 | owner 开票前三个状态的按钮不变 | 同一 owner 名下有 Draft、Submitted、Pending approval 各一张 | 逐张打开营销站订单详情 | Draft：有 Edit、Submit order、Cancel order，没有批价按钮。Submitted：有 Edit、Cancel order，没有 Submit order 和批价。Pending approval：有 Edit、`Approve <时薪>`、Cancel order，没有 Submit order |
| ORD-EDIT-019 | 客户回归 | P0 | owner 修改会把待审批退回 Submitted | Pending approval 订单 | owner 打开 Edit，改 notes 后保存 | 通知 `Order updated.`。状态变为 Submitted。批价按钮消失，Edit 和 Cancel order 仍在。这与 Admin 编辑保持原状态不同 |
| ORD-EDIT-020 | 客户回归 | P0 | 生产及之后没有编辑、取消、批价 | owner 名下有 Production、未达标的 Delivering、Ready for invoice、Cancelled、Complete | 逐张打开详情，并对 Production 调取消接口 | 五张都没有 Edit、Cancel order、`Approve <时薪>`。未达标的 Delivering 也没有 Approve delivery。`POST /api/orders/<id>/cancel` 对 Production 返回 `409` `order_locked` |
| ORD-EDIT-021 | 客户回归 | P1 | 交付达标后仍只验收 | owner 的 Delivering 订单，`delivery_ready` 为 true | 打开详情 | 有可点的 Approve delivery。没有 Edit、Cancel order、批价按钮 |
| ORD-EDIT-022 | 客户回归 | P1 | 非 owner 成员没有这些操作 | 同一组织的普通成员，能看到 ORD-EDIT-018 和 ORD-EDIT-021 那些订单 | 打开列表和各张详情 | 没有 Edit、Submit order、Cancel order、批价、Approve delivery，列表也没有 New order |
| ORD-DEL-001 | 删除 | P0 | 未开票订单可永久删除 | 一张 Draft 或 Production 订单，下面有 Job、上传和 Episode | 点 Delete order，阅读确认框，点 Permanently delete order | 确认标题含订单名称或 `ORD-id`。成功通知 `Order permanently deleted. Production data and invoices retained.` 列表里没有这张订单。Job 还在，`order_id` 为空，状态和付款不变。上传、Episode、文件还在 |
| ORD-DEL-002 | 删除 | P0 | 软删除的 Job 也解除关联 | 该订单上有一条 `deleted_at` 非空、但 `order_id` 仍指向它的 Job | 永久删除订单 | 这条 Job 的 `order_id` 变为空。它不会因此重新出现在未删除 Job 列表里 |
| ORD-DEL-003 | 删除 | P0 | 已开票订单留下标记 | 发票含这张订单和另一张仍存在的订单 | 永久删除其中一张 | 发票还在，金额、PDF、状态不变。Admin 发票行该订单显示 `(deleted)`，另一张不显示。响应 `deleted_order_ids` 含被删的 `ORD-id` |
| ORD-DEL-004 | 删除 | P0 | 客户发票标记 | owner 能看到上一张发票 | 打开营销站订单页底部 Invoices | 被删订单显示为 `<ORD-id> (deleted)`。未删订单只有 `ORD-id`。金额和状态不变 |
| ORD-DEL-005 | 删除 | P1 | 任何状态都能删 | Cancelled、Complete、Ready for invoice 各一张，都没有不能删的额外业务限制 | 在详情点 Delete 并确认 | 三张都从列表消失。没有被改成另一种状态后再留下 |
| ORD-DEL-006 | 删除 | P1 | 未确认不能删 | 存在的订单 | `DELETE /api/admin/orders/<id>`，body 分别为空、`{"confirmed": false}`、`{"confirmed": "true"}` | 都是 `409` `confirmation_required`。订单还在 |
| ORD-DEL-007 | 删除 | P1 | 客户和非 Admin 不能删 | owner token；无 token | owner 调用 `DELETE /api/orders/<id>` 和 `DELETE /api/admin/orders/<id>` | 客户路径 `405`。Admin 路径被鉴权拒绝。订单还在 |
| ORD-DEL-008 | 删除 | P2 | 坏数据报告随订单删除 | 订单上有 reported bad episode | 删除后查 `data_order_reported_episodes` 和 Episode 表 | 报告行没了。Episode 行和文件还在 |
| ORD-INV-001 | 开票工时 | P0 | 先确认工时再开发票 | 两张同一组织的 Ready for invoice 订单，时薪已知，都还没有发票 | 勾选两张，附 PDF，点 Attach PDF & issue；把其中一张工时改成与 `total_hours` 不同的两位小数，点 Confirm & issue invoice | 第一下不发请求，弹出 Confirm final invoice hours，默认工时等于各自 `total_hours`。确认后请求带 `final_hours` 和 `expected_order_versions`。发票金额等于两张订单 `确认工时 × 时薪` 之和，不是原来的申请金额 |
| ORD-INV-002 | 开票工时 | P0 | 返回不开发票 | 同上，确认框已打开 | 点 Go back | 确认框关闭，PDF 和勾选还在。没有 `POST /api/admin/invoices` |
| ORD-INV-003 | 开票工时 | P0 | 开票途中订单被改 | 确认框已打开，记下当时的 `updated_at` | 另一个 Admin 先把其中一张订单的 notes 改成功，再点 Confirm & issue | `409` `order_changed`，文案 `orders changed; refresh and confirm invoice hours and amount again`。没有新发票。已上传的 PDF 对象被删掉 |
| ORD-INV-004 | 开票工时 | P1 | 工时边界 | 一张 Ready for invoice 订单 | 界面输入 0 并确认；再用接口分别传 `-0.01`、三位小数 `1.001`、超过 `1000000000`、少一张订单的 `final_hours` | 0 可以开票，金额为 0。其余四个请求失败，不产生发票。少单的文案是 `final hours must include exactly the selected orders` |
| ORD-INV-005 | 付款 | P0 | 付款跳过已删除订单 | 一张 issued 发票含 ORD-A（仍是 Ready for invoice）和 ORD-B（已永久删除） | 点 Mark as complete，看确认文案，再确认 | 文案里的 Orders to complete 只有 ORD-A，没有 ORD-B，并写明 Deleted orders stay deleted。发票变为 paid，金额不变。ORD-A 变为 Complete。ORD-B 不会被重新创建 |
| ORD-INV-006 | 付款 | P1 | 发票上的订单都已删除 | issued 发票的订单全部在 `deleted_order_snapshots` 里 | Mark as complete | 付款成功。没有订单被改状态。发票金额不变 |
| ORD-INV-007 | 付款 | P2 | 订单缺失但没有删除快照 | 发票 `order_ids` 里有一个数据库中不存在、快照里也没有的 id | 调 mark-paid | `409`，文案 `one or more invoice orders were not found`。发票仍是 issued |
