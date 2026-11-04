# 发票迁移加固、订单操作样式与营销站按需数据 UI：逻辑分析与测试用例

> 分析日期：2026-10-20（UTC+8）  
> 范围：`app-prismax-rp-backend`、`app-prismax-rp`、`prismax-marketing-rp`  
> 这是 2026-10-20 三条提交线里的其余一组。它们不共用一条业务流：发票列迁移、Admin 订单按钮样式、目录移动端顶栏（PRIS-378）、未开通组织时的按需数据预览（PRIS-380）。

| 仓库 | Commit | 时间（作者时区 / 北京时间） | Author | Message |
| --- | --- | --- | --- | --- |
| backend | `677c6d7` | 2026-10-19 16:20 `-0400` / 10-20 04:20 | lanmanc | Harden and verify missing invoice final-hours migration |
| admin 前端 | `2eaed02` | 2026-10-19 16:20 `-0400` / 10-20 04:20 | lanmanc | Style and group order edit and delete actions |
| 营销站 | `1c641f0` | 2026-10-19 14:11 `-0700` / 10-20 05:11 | Aparna Rangamani | `PRIS-378: implement mobile top bar` |
| 营销站 | `171188e` | 2026-10-19 18:02 `-0700` / 10-20 09:02 | Aparna Rangamani | `PRIS-380: update on demand data preview display` |
| 营销站 | `e99978c` | 2026-10-19 18:34 `-0700` / 10-20 09:34 | aparna-prismax | Merge PR #25 `PRIS-378-PRIS-380-robotic-data-ui-updates` |

订单编辑、永久删除和确认工时的业务规则仍以 [PRIS-365](PRIS-365_admin_order_edit_and_hard_delete_test_cases.md) 为准。本文只覆盖今天新增的迁移加固和按钮样式。PRIS-378、PRIS-380 已通过 PR #25 合进营销站 `testing`。

---

## 1. 发票 `final_hours` 迁移

开票确认工时存在 `data_invoices.final_hours`。缺这一列时，Admin Orders 的发票区不可用，后端日志是 `column "final_hours" does not exist`，开票插入也会失败。

`20261014_invoice_final_hours.sql` 现在包在事务里：

```text
BEGIN
lock_timeout = 5s
statement_timeout = 30s
ALTER TABLE data_invoices
  ADD COLUMN IF NOT EXISTS final_hours JSONB NOT NULL DEFAULT '{}'
COMMIT
```

列已存在时再执行不会改数据。已有发票补上的是空对象 `'{}'`，金额、PDF、订单 id 和付款状态不动。拿不到表锁就在 5 秒内失败，语句最长 30 秒，不会一直等。超时后可以在库闲下来时再跑。

和 `deleted_order_snapshots` 一起核对时，应看到两列都是非空 JSONB，默认值是 `'{}'::jsonb`：

```sql
SELECT column_name, data_type, is_nullable, column_default
FROM information_schema.columns
WHERE table_schema = 'public' AND table_name = 'data_invoices'
  AND column_name IN ('deleted_order_snapshots', 'final_hours');
```

服务启动不会自动跑这条脚本。部署带确认工时的发票列表和开票之前，要先在该服务使用的库上执行。

---

## 2. Admin 订单头按钮

`2eaed02` 只改订单详情头的排布和样式。出现条件、禁用条件和接口与 PRIS-365 相同。

三个控件放在右侧一组，间距 8px，窄宽度时换行：

| 控件 | 样式 | 条件 |
| --- | --- | --- |
| **Edit order** | 金棕色描边和字色 | `allowed_actions` 含 `edit`，且没有关联发票。缺少 `updated_at` 或 `edit_locks` 时禁用 |
| **Delete order** | 红色描边和字色 | 详情打开就有。请求进行中时禁用 |
| 关闭 | 仍是 `aria-label="Close order detail"` 的 `×` | 始终可点 |

键盘焦点是金色外框。禁用时鼠标为不可点击。悬停只加重点已启用的编辑或删除按钮。

点进去之后的确认框、`409` 和删除结果不在这次样式提交里变化。

---

## 3. PRIS-378 移动端顶栏

目录任务筛选在视口宽度不超过 640px 时收成一条顶栏。更宽的布局仍直接显示任务侧栏，顶栏不显示。

顶栏默认收起。点击后 `aria-expanded` 切换，并控制 `robotic-data-task-filter-list`。收起时隐藏侧栏头部、任务列表、账号区和筛选条。展开时这些区域回来，侧栏最高约 62vh。

顶栏文案由当前任务和机器人选择算出来：

| 选择 | 标签 | 条数 |
| --- | --- | --- |
| 没选任务 | `All tasks` | 所选机器人下全部任务条数之和 |
| 选中一个能找到标题的任务 | 该任务标题 | 该任务在所选机器人下的条数 |
| 选中一个已经不在列表里的任务 id | `1 task selected` | 0 |
| 选中多个任务 | `<n> tasks selected` | 这些任务在所选机器人下的条数之和 |
| 没有任务数据 | `All tasks` | 0 |

条数在目录计数就绪后按 `en-US` 分组，例如 `1,252 episodes`。计数还没到时显示 `… episodes`，计数失败显示 `— episodes`。

未登录或尚未获准访问时，页顶 beta 条在窄布局使用短句 `Previewing the beta · invite-only`，宽布局使用 `You’re previewing the PrismaX beta — browse the catalog freely; full access is invite-only`。**Apply →** 和申请状态文案不变。已获准访问时这条横幅不出现。

---

## 4. PRIS-380 按需数据预览

营销站 Orders 区在「还不是组织成员」时展示企业预览，不再使用原来的四段 Request / Approve / Track / Share 说明。

预览内容：

- 角标 `Enterprise`
- 标题 `Data that doesn’t exist yet, produced to your spec`
- 说明：按任务、工时和截止日期下单，采集后进入 My Data
- 四张卡：`5,000 hrs`、`Your spec`、`Tracked`、`Team-wide`
- **Contact sales**：打开联系销售，主题是 `On-demand data production`
- **See Enterprise pricing**：新标签打开 `/#plans`
- 未登录时多一行 `Already an Enterprise customer?` 和 **Sign in**

组织身份来自 `organizations` 接口，传给 Orders 的提示是：

| 提示 | 条件 | 已登录且还没有订单数据时 |
| --- | --- | --- |
| `unknown` | 没有 token、组织请求尚未对上当前 token，或请求失败 | 中性骨架，`aria-label="Loading on-demand data"` |
| `member` | 接口成功且至少有一个组织 | 原来的订单骨架，`aria-label="Loading production orders"` |
| `none` | 接口成功且组织列表为空 | 直接显示企业预览，不等订单骨架 |

组织接口失败记为失败，提示保持 `unknown`，不把用户画成「没有组织」。

其他入口：

- 未登录，且没有邀请 token：只显示企业预览，带 **Sign in**。
- 未登录，但带着邀请 token：仍是原来的 Production orders 未登录说明，不换成企业预览。
- 已登录但接口表明需要组织：企业预览，没有 **Sign in**。
- 已登录的组织成员：加载后进入原来的订单列表，不显示预览。

---

## 5. 已知口径

1. 补 `final_hours` 不回填历史确认工时。旧发票的该列是 `{}`，金额仍是当初写入的 `amount_usd_cents`。
2. 迁移可重复执行。第二次不会把已经写入的确认工时清回 `{}`。
3. 编辑和删除按钮的颜色变化不改变谁能编辑、谁能删除。
4. 移动顶栏只在 640px 及更窄时出现。桌面宽度下任务侧栏保持展开，不出现这条顶栏。
5. 顶栏条数随机器人筛选变化，不是任务的全部 Episode 总数。
6. 组织接口失败时停在中性骨架，不展示「你没有组织」的企业预览。
7. 邀请链接的未登录页不改成 PRIS-380 预览。

---

## 6. 测试数据与环境

- 一张缺 `final_hours` 的库，里面至少有一张已开出发票，金额和 PDF 已知。另一张已经有该列、并且 `final_hours` 里有 `ORD-<id>` 的库，用来验证重复执行。
- Admin 能开 Orders。准备可编辑未开票订单、已开票订单、Cancelled 或 Complete 订单。
- 营销站目录账号：未登录、已登录但无目录权限、已登录且有权限。Orders：未登录、未登录带邀请 token、组织接口失败、组织列表为空、组织成员。
- 桌面 Chrome，以及宽度 640px 和 641px 的视口。移动端用手机或仿真即可。
- 抓包看发票列表、`POST /api/admin/invoices`，以及营销站 `organizations`。

---

## 7. 测试用例

优先级：P0 必测 / P1 重要 / P2 补充。

| ID | 模块 | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
| --- | --- | --- | --- | --- | --- | --- |
| INV-MIG-001 | 发票迁移 | P0 | 缺列时发票区不可用 | 目标库的 `data_invoices` 没有 `final_hours`，但已有一张发票 | Admin 打开 Orders 的 Invoices；再尝试对 Ready for invoice 订单开票 | 发票区不可用。日志含 `column "final_hours" does not exist`。不开出新发票，旧发票行还在 |
| INV-MIG-002 | 发票迁移 | P0 | 补列后旧发票保持原样 | 接上一条，发票金额和 PDF 对象键已知 | 执行 `20261014_invoice_final_hours.sql`，再打开 Invoices | 脚本成功。该列存在，旧发票的 `final_hours` 为 `{}`。金额、PDF、状态与执行前一致。发票列表恢复 |
| INV-MIG-003 | 发票迁移 | P0 | 脚本可重复执行 | 列已存在，一张发票的 `final_hours` 已是 `{"ORD-<id>": <小时>}` | 再执行一次同一脚本，然后查这张发票并开一张新发票 | 已有确认工时不变。新发票写入这次确认的工时。查询返回 `deleted_order_snapshots` 和 `final_hours` 两列，都是非空 JSONB，默认 `'{}'::jsonb` |
| INV-MIG-004 | 发票迁移 | P1 | 拿不到锁时超时返回 | 另开事务把 `data_invoices` 锁住，超过 5 秒 | 执行迁移脚本 | 脚本因 `lock_timeout` 失败，不挂起。放开锁之后重试可以成功。等待期间发票数据不变 |
| INV-MIG-005 | 发票迁移 | P1 | 补列后的开票仍走确认工时 | 列刚补上。两张同一组织的 Ready for invoice 订单还没有发票 | 按 PRIS-365 的确认工时流程开票，把其中一张改成与申请工时不同的值 | 发票金额按确认工时乘时薪。`final_hours` 含这两张订单。不回退成只用申请工时 |
| ORD-UI-001 | 订单按钮 | P0 | 可编辑订单的一组按钮 | 未开票、可编辑、带 `updated_at` 和 `edit_locks` | 打开详情，看头部右侧 | **Edit order**、**Delete order**、关闭 `×` 在同一组，靠右。编辑是金棕色，删除是红色。三个都可点 |
| ORD-UI-002 | 订单按钮 | P0 | 不能编辑时只留删除和关闭 | 已开票订单一张；Cancelled 或 Complete 一张 | 打开两张详情 | 都没有 **Edit order**。**Delete order** 和关闭仍在，样式与可编辑订单一致 |
| ORD-UI-003 | 订单按钮 | P1 | 缺版本信息时编辑禁用 | 可编辑订单的响应里没有 `updated_at` 或 `edit_locks` | 看 **Edit order** | 按钮仍在该组里，但是禁用。删除和关闭可用 |
| ORD-UI-004 | 订单按钮 | P1 | 窄头部换行 | 把订单详情头部缩到按钮放不下的宽度 | 看按钮组 | 按钮换到下一行，仍成组，不压住订单名和状态。关闭的 `aria-label` 仍是 `Close order detail` |
| ORD-UI-005 | 订单按钮 | P1 | 样式不影响原流程 | 可编辑订单；另一张可删除的未开票订单 | 编辑一个字段并确认；对另一张执行永久删除并确认 | 编辑仍先出 Confirm order changes，成功通知 `Order updated.` 删除确认和成功通知与 PRIS-365 相同。只是入口按钮换了样式 |
| ORD-UI-006 | 订单按钮 | P2 | 键盘焦点 | 详情已打开 | Tab 到编辑、删除和关闭 | 焦点外框可见。禁用的编辑按钮不能成为有效操作目标 |
| RD-378-001 | 移动顶栏 | P0 | 窄屏默认收起 | 视口宽 640px，目录有任务。未选任务，两台机器人都选中 | 打开 Robotic data 目录 | 出现顶栏，标签 `All tasks`，条数是两台机器人下的任务条数之和。任务列表和筛选条先隐藏。`aria-expanded` 为 false |
| RD-378-002 | 移动顶栏 | P0 | 展开和收起 | 接上一条 | 点顶栏，再点一次 | 第一次展开任务列表和筛选条，`aria-expanded` 为 true，并指向任务筛选列表。第二次恢复收起，筛选条再次隐藏 |
| RD-378-003 | 移动顶栏 | P0 | 选择任务和机器人后的标签 | 任务 Fold clothes 在 arm-a 上 1000 条、arm-b 上 250 条；另一任务在两台上各有条数 | 只选 Fold clothes 和 arm-a；再多选第二个任务且只留 arm-b | 第一种标签是 `Fold clothes`，条数为 1000。第二种标签是 `2 tasks selected`，条数只含 arm-b 上这两项的和 |
| RD-378-004 | 移动顶栏 | P1 | 桌面不显示顶栏 | 视口宽 641px 或常规桌面 | 打开同一目录 | 任务侧栏直接可见。页面上没有这条可折叠顶栏 |
| RD-378-005 | 移动顶栏 | P1 | 失效任务 id | 选中的任务 id 不在当前任务行里 | 看顶栏 | 标签 `1 task selected`，条数为 0 |
| RD-378-006 | 移动顶栏 | P1 | 计数未就绪 | 目录任务计数接口尚未返回，或返回失败 | 看顶栏右侧 | 未返回时是 `… episodes`。失败时是 `— episodes`。标签仍按当前选择显示 |
| RD-378-007 | 移动顶栏 | P2 | 没有任务数据 | 任务列表为空 | 打开窄屏目录 | 标签 `All tasks`，条数为 0 |
| RD-378-008 | beta 条 | P1 | 窄屏短文案 | 未登录，或已登录但还要申请。视口使用 beta 条的窄布局 | 看页顶，点 **Apply →** | 可见文案是 `Previewing the beta · invite-only`。长句不同时占一行。按钮仍是 `Apply →`，已申请时仍是 `View application →` |
| RD-378-009 | beta 条 | P1 | 宽屏长文案 | 同上账号，桌面宽度 | 看页顶 | 可见文案是 `You’re previewing the PrismaX beta — browse the catalog freely; full access is invite-only`。短句不显示 |
| RD-378-010 | beta 条 | P2 | 已获准不显示横幅 | 已登录且目录门禁是 allowed | 桌面和 640px 各看一次 | 两条 beta 文案都不出现 |
| RD-380-001 | 按需预览 | P0 | 未登录看到企业预览 | 打开 Orders，没有邀请 token | 看首屏，点 **Contact sales**、**See Enterprise pricing**、**Sign in** | 角标 `Enterprise`，标题 `Data that doesn’t exist yet, produced to your spec`，四张卡的值依次是 `5,000 hrs`、`Your spec`、`Tracked`、`Team-wide`。联系销售主题是 `On-demand data production`。定价在新标签打开 `/#plans`。Sign in 打开登录 |
| RD-380-002 | 按需预览 | P0 | 邀请链接保持原未登录页 | 未登录，URL 带有效邀请 token | 打开 Orders | 仍是 Production orders 的未登录说明，不出现 Enterprise 预览和 Sign in 那一行 |
| RD-380-003 | 按需预览 | P0 | 无组织成员直接看预览 | 已登录，`organizations` 成功且返回空列表 | 打开 Orders | 不等订单骨架。显示同一套企业预览，没有 `Already an Enterprise customer?` 和 **Sign in** |
| RD-380-004 | 按需预览 | P0 | 组织成员进入订单 | 已登录，接口返回至少一个组织 | 打开 Orders，等加载结束 | 加载时是 `Loading production orders` 骨架。完成后是订单列表，不是企业预览 |
| RD-380-005 | 按需预览 | P1 | 组织接口失败不判成无组织 | 已登录，`organizations` 返回 500 或网络失败 | 打开 Orders | 提示保持未知。看到 `Loading on-demand data` 中性骨架，不展示 Enterprise 预览，也不展示空组织说明 |
| RD-380-006 | 按需预览 | P1 | 需要组织时的预览 | 已登录，订单接口表明需要组织 | 打开 Orders | 企业预览。没有 Sign in。不出现旧的 Request / Approve / Track / Share 四段 |
| RD-380-007 | 按需预览 | P2 | 切换账号后的第一屏 | 成员账号已打开订单列表，退出后换到无组织账号 | 再进 Orders | 不残留上一账号的订单表。无组织账号按 RD-380-003 显示预览 |
