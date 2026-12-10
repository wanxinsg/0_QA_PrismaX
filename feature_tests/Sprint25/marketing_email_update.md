**Marketing email tracking：QA 交接说明**

**工作摘要**

* Data Subscribers 相关邮件现在通过 Mailgun API 发送，发件人为 `noreply@mg.prismax.ai`，Reply-To 为 `help@prismax.org`，并开启 open / click tracking。
* 覆盖以下邮件：
  * Contact Sales、Discover/Researcher Interest、Egocentric Waitlist（单发与批量）。
  * Pending Beta Access 审批通过（单发与批量）。
* 两套 data bank 邮件模板页脚均含 Unsubscribe 链接，并使用固定 logo。
* 事务类邮件（登录验证码、购买相关等）不变，仍由 `help@prismax.org` 发送。
* 每个收件人的 Mailgun 事件会同步进新表：delivered、opened、clicked、failed/bounced、unsubscribed、complained、rejected。`accepted` 事件会跳过。
* Sync 每日由 Cloud Scheduler 触发，也可在 admin portal 手动触发。每次拉取最近 5 天数据，重复事件会跳过。
* Admin portal 的 Data Subscribers 页签末尾新增 **Marketing Email Stats**。表格是通用事件摘要视图；CSV 含完整字段：
  * 一行一事件，最新在前。
  * 可按 campaign、事件类型、日期范围过滤。
  * 提供 Sync from Mailgun 按钮。
  * Download CSV 导出当前过滤条件下的全部行，支持大批量导出。

**Campaign tags。** 每封 Data Subscribers 邮件都会带上 `data-subscribers`。

* `data-bank-invite-contact-sales`：发给 Contact Sales 提交者的 data bank 邀请。
* `data-bank-invite-egocentric-waitlist`：发给 Egocentric Waitlist 报名者的 data bank 邀请。
* `data-bank-invite-interest-access`：发给 Discover/Researcher Interest 申请者的 data bank 邀请。
* `rd-beta-approved`：Robotics data beta 审批通过邮件（单条或批量 approve）。
* `rd-approved-followup-2026-10`：已有的 RD approved follow-up 活动，逻辑不变。

**数据库**

* 新表：`marketing_email_mailgun_stats`，一行对应一个 Mailgun 事件。包含收件人、事件、时间、tags、subject、点击 URL、bounce 原因、客户端/地理信息，以及完整 raw 事件。
* Migration：`sql/20261125_create_marketing_email_mailgun_stats.sql`。
* `marketing_email_stats` 仍保留给历史 campaign 使用，但 sync 不再更新该表。

**接口**

* `POST /api/internal/marketing-email/sync-stats`：Cloud Scheduler 调用，使用 `INTERNAL_API_TOKEN` Bearer。
* `POST /api/admin/marketing-email/sync-stats`：admin portal 手动 sync。
* `GET /api/admin/marketing-email/mailgun-stats`：事件列表；另有 `/filters` 与 `.csv` 变体。

**QA 已知行为：**「Last synced」表示最近一次**成功写入新事件**的时间，不是最近一次 sync 运行时间。若某次 sync 没有新事件，该时间不变。

---

## E2E 手动测试用例

> 前置：staging/testing 已部署 FE（`cc032ed`）+ BE（`927616f`），migration 已执行；准备可收信的测试邮箱（建议 Gmail）；持有 admin 账号；可查 Mailgun dashboard / DB（可选）。
>
> 建议顺序：TC-07 → TC-01~03（发信）→ TC-04~05（行为）→ TC-08~11（Stats）→ TC-12~14（API/数据）→ TC-06、TC-15（有条件再跑）。

| ID | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- |
| TC-01 | 发信来源与 Reply-To | 1. Admin → Data Subscribers，对测试邮箱分别触发 Contact Sales / Egocentric Waitlist / Interest Access 邀请，以及 Pending Beta Access 单条 approve<br>2. 打开邮件查看 From / Reply-To<br>3. 点「回复」确认默认回信地址 | From 为 `PrismaX <noreply@mg.prismax.ai>`（或显示名 PrismaX，域名 `mg.prismax.ai`）；Reply-To 为 `help@prismax.org`；回复默认发往 `help@prismax.org` |
| TC-02 | Campaign tag 与模板 | 1. 沿用 TC-01 四类邮件<br>2. 检查正文顶部 logo、页脚 Unsubscribe<br>3. （可选）Mailgun Logs/Tags 核对 `o:tag` | 均含 `data-subscribers`；分别对应 `data-bank-invite-contact-sales` / `data-bank-invite-egocentric-waitlist` / `data-bank-invite-interest-access` / `rd-beta-approved`；logo 与 Unsubscribe 正常 |
| TC-03 | 单发与批量 | 1. 选 1 个收件人单发<br>2. 选 ≥2 个测试邮箱 bulk send / bulk approve<br>3. 各邮箱确认收信 | 单发、批量均成功；后续 Stats 可按 recipient 找到每封 |
| TC-04 | Open / Click tracking | 1. 完整打开一封营销邮件<br>2. 点击正文至少一个链接<br>3. Marketing Email Stats → Sync from Mailgun（或等 Scheduler）<br>4. 按收件人/campaign 过滤 | 有 `opened`、`clicked`；clicked 的 Detail 含所点 URL；Client 列可有客户端/设备信息 |
| TC-05 | Unsubscribe | 1. 点页脚 Unsubscribe 并完成退订<br>2. Sync<br>3. 按 recipient / `unsubscribed` 过滤 | 有 `unsubscribed` 事件；后续同址再发符合 Mailgun 退订抑制（拒发或不投递，以环境为准） |
| TC-06 | 失败 / Bounce | 1. 向无效地址或约定 bounce 地址发送<br>2. Sync<br>3. 过滤 `failed`（或相关） | 有失败/bounce 事件；Detail 可见 severity / reason / delivery message |
| TC-07 | 事务邮件未改道 | 1. 触发登录验证码等事务邮件<br>2. 检查 From | From 仍为 `help@prismax.org`（或既有事务发件人），不是 `noreply@mg.prismax.ai` |
| TC-08 | Stats 基础展示 | 1. Data Subscribers 滚到末尾 Marketing Email Stats<br>2. 看默认列表<br>3. 核对列：Time / Event / Recipient / Campaign / Subject / Detail / Client | 区块在页签末尾；一行一事件；最新在前；有数据时列完整 |
| TC-09 | 过滤器 | 1. 选单个 campaign tag<br>2. 选 event（如 `opened`）<br>3. 设 From/To 日期<br>4. 组合多 tag + event + 日期 | 仅显示匹配行；清空后恢复；无匹配显示空态 |
| TC-10 | Sync from Mailgun | 1. 记录 Last synced<br>2. 制造新事件后点 Sync<br>3. 再 Sync 一次（无新事件） | 有新事件：提示插入数、列表刷新、Last synced 更新；无新事件：inserted=0，**Last synced 不变**（已知行为） |
| TC-11 | Download CSV | 1. 设置与列表相同过滤<br>2. Download CSV<br>3. 核对行数与字段（recipient、event、tags、subject、url 等） | 导出行与过滤一致；字段比表格更全；可用 Excel/Numbers 打开 |
| TC-12 | Internal Scheduler API | 1. 无/错 Token 调 `POST /api/internal/marketing-email/sync-stats` → 401<br>2. 正确 `INTERNAL_API_TOKEN` → 200<br>3. （可选）查 Cloud Scheduler 是否日调度且 Bearer 正确 | 鉴权正确；成功 sync 与 admin 手动一致；线上 Scheduler 已配置（若有） |
| TC-13 | 权限与负向 | 1. 非 admin/无效 token 访问 list、filters、csv、admin sync<br>2. 未登录打开 Admin | API 401/403；UI 不可用或无法加载 |
| TC-14 | 跳过 accepted & 去重 | 1. 同一窗口 Sync 两次<br>2. （可选）DB 查无 `accepted`，`mailgun_event_id` 无重复 | 第二次 inserted≈0；无 accepted 行；无重复主键 |
| TC-15 | RD follow-up 回归 | 1. 按现有流程发送 `rd-approved-followup-2026-10`<br>2. Sync 后按该 tag 过滤 | 仍可发送并同步；tag 含 `rd-approved-followup-2026-10`（是否另带 `data-subscribers` 以实际为准） |
