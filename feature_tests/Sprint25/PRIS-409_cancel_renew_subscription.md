# PRIS-409：修复取消 / 续订订阅（Cancel & Renew Subscription Fix）

> 分析日期：2026-12-07（UTC+8）  
> 仓库：`PrismaXAI/app-prismax-rp-backend`（commit `7f4aaa4`）  
>       `PrismaXAI/prismax-marketing-rp`（commit `3765240`）  
> 合并至：`testing` 分支（PR #98 / PR #31）  
> 本文只测最终态，E2E 场景覆盖 `Active, canceling at period end`、恢复、`Canceled`、续订四大流程。

---

## 1. Commit 清单

| Commit | 仓库 | 日期 | 作者 | 说明 |
| --- | --- | --- | --- | --- |
| `7f4aaa4` | `app-prismax-rp-backend` | 2026-12-04 | Aparna Rangamani | 修复 `cancel_at_period_end` 检测逻辑；`/data/subscriptions/status` 返回 `ended_at`；新增单元 / 集成测试 |
| `3765240` | `prismax-marketing-rp` | 2026-12-04 | Aparna Rangamani | 新增 `subscriptionEnded` / `subscriptionAccessEnd` 工具函数；Account 页面展示 "Active, canceling at period end" / "Canceled"；"Renew plan" / "Resume subscription" 按钮逻辑 |

---

## 2. 变更逻辑分析

### 2.1 后端（`app-prismax-rp-backend`）

#### 2.1.1 `cancel_at_period_end` 修复（`data_subscription_helper.py`）

**问题根因**：Stripe Dashboard 和新版 Customer Portal 有时不写 `cancel_at_period_end=true`，而是写 `cancel_at`（一个具体时间戳）来标记到期取消。旧代码只检查 `cancel_at_period_end`，导致 Account 页面未显示 "Active, canceling at period end"，前端和授权逻辑均出错。

**修复**：
```python
# Before
'cancel_at_period_end': bool(subscription.get('cancel_at_period_end')),
# After — 兼容 Dashboard/新版 Portal 的 cancel_at 字段
'cancel_at_period_end': bool(subscription.get('cancel_at_period_end') or subscription.get('cancel_at')),
```

#### 2.1.2 `ended_at` 字段暴露（`data_subscription_billing.py`）

- SQL 查询新增 `s.ended_at` 列。
- API 序列化时新增 `serial['ended_at']`，ISO 8601 格式，无订阅时为 `null`。

#### 2.1.3 续订时复用已有 Stripe Customer

已取消订阅的用户重新发起 checkout，系统检测到 `stripe_customer_id` 已存在，直接复用，**不再新建** `customer`。

---

### 2.2 前端（`prismax-marketing-rp`）

#### 2.2.1 新工具函数（`lib/dataSubscriptions.ts`）

| 函数 | 返回值 | 说明 |
| --- | --- | --- |
| `subscriptionEnded(status)` | `boolean` | `status === "canceled"` |
| `subscriptionAccessEnd(status)` | `string \| null` | 返回 `ended_at` 与 `paid_through_at` 中**较早**者，即实际访问截止时间 |

新增类型字段：`SubscriptionStatus.subscription.ended_at: string | null`

#### 2.2.2 Account 页面状态矩阵（`app/account/AccountPageClient.tsx`）

| 状态 | `ended` | `cancelPending` | Status 文案 | 日期行文案 | 额外提示 | 主按钮 | 计划按钮 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 正常有效订阅 | false | false | `active` | "Next renewal: {paid_through_at}" | — | "Manage billing" | "Change plan" |
| **Active, canceling at period end** | false | true | "Active, canceling at period end" | "Access ends: {paid_through_at}" | "You keep access until then and won't be charged again. Resume to keep your plan renewing on the same date." | **"Resume subscription"** | "Change plan" |
| **Canceled** | true | false | "Canceled" | "Access ended: {subscriptionAccessEnd}" | "Renew below to start a new monthly subscription. You'll be charged today." | 无（can_manage=false） | 原计划：**"Renew plan"**，其他：**"Choose plan"** |
| Checkout 不可用 | — | — | — | — | "Subscriptions are temporarily unavailable. Please try again later." | — | 全部**禁用** |

---

## 3. E2E 测试用例

| 用例编号 | 优先级 | 模块 | 标题 | 前提条件 | 测试步骤 | 预期结果 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-409-01 | P0 | Account 页面 | Portal 取消订阅后 Status 显示 "Active, canceling at period end" | 用户有有效 Discover/Researcher 订阅（`status=active`，`cancel_at_period_end=false`） | 1. 通过 Stripe Customer Portal → "Cancel subscription" 确认取消<br>2. 等待 `customer.subscription.updated` Webhook 处理完毕<br>3. 刷新 `/account` 页面 | • Status 显示 `Active, canceling at period end`<br>• 日期行显示 `Access ends: <paid_through_at>` (UTC)，**不显示** `Next renewal`<br>• 提示文字出现："You keep access until then and won't be charged again. Resume to keep your plan renewing on the same date."<br>• 主按钮为 `Resume subscription`，可点击<br>• `entitled=true`，API 访问正常 |
| TC-409-02 | P1 | 后端 Webhook | Stripe Dashboard 通过 `cancel_at` 字段触发取消，Status 显示 "Active, canceling at period end" | 用户有有效订阅；Stripe Dashboard（非 Portal）对订阅设置 `cancel_at` 时间戳，`cancel_at_period_end` 保持 `false` | 1. 触发 `customer.subscription.updated` Webhook（payload：`cancel_at=<timestamp>`，`cancel_at_period_end=false`）<br>2. 刷新 `/account` 页面 | • 与 TC-409-01 结果**完全一致**：Status 显示 `Active, canceling at period end`，按钮为 `Resume subscription`<br>• `entitled=true`，API 访问权限不受影响 |
| TC-409-03 | P0 | Account 页面 | 点击 "Resume subscription" 恢复订阅 | Status 显示 "Active, canceling at period end"（`cancel_at_period_end=true`，`entitled=true`） | 1. 在 `/account` 页面点击 `Resume subscription` 按钮<br>2. 在 Stripe Billing Portal 中确认 "Resume"<br>3. 返回并刷新 `/account` 页面 | • Status 恢复为 `active`<br>• 日期行恢复为 `Next renewal: <paid_through_at>` (UTC)<br>• 取消提示信息**消失**<br>• 主按钮变回 `Manage billing`<br>• `cancel_at_period_end=false`，`entitled=true` |
| TC-409-04 | P0 | Account 页面 | 订阅到期取消后 Status 显示 "Canceled" | Status 原为 "Active, canceling at period end" 且 `paid_through_at` 已过期；Stripe 触发 `customer.subscription.deleted`（`status=canceled`，`ended_at=<timestamp>`） | 1. Webhook 处理完毕后刷新 `/account` 页面 | • Status 显示 `Canceled`<br>• 日期行显示 `Access ended: <min(ended_at, paid_through_at)>` (UTC)<br>• 提示文字："Renew below to start a new monthly subscription. You'll be charged today."<br>• **无** `Manage billing` / `Resume subscription` 按钮<br>• 原计划按钮变为 `Renew plan`，其余计划按钮为 `Choose plan`<br>• `entitled=false`，Data API 返回 403/401 |
| TC-409-05 | P0 | 续订流程 | 已取消用户点击"Renew plan"续订，复用已有 Stripe Customer | 用户订阅 `canceled`，账户存有 `stripe_customer_id`；`available=true`，计划 `purchasable=true` | 1. 点击原计划卡片上的 `Renew plan` 按钮<br>2. 在 Stripe Checkout 完成支付（测试卡 `4242 4242 4242 4242`）<br>3. 返回 `/account` 页面 | • Checkout Session 使用已有 `customer` ID，**不调用** `customers.create`（可在后端日志或 Stripe Dashboard 核查）<br>• 订阅状态恢复为 `active`<br>• Status 显示 `active`，日期行显示 `Next renewal: <paid_through_at>`<br>• `entitled=true`，Data API 访问权限恢复 |
| TC-409-06 | P2 | 续订流程 | 已取消用户切换计划续订 | 用户原订阅为 Discover，状态 `canceled`；`available=true`，Researcher 计划 `purchasable=true` | 1. 点击 Researcher 计划卡片上的 `Choose plan` 按钮<br>2. 完成 Stripe Checkout 支付 | • 新订阅计划为 Researcher，`status=active`<br>• Account 页面当前计划显示 Researcher<br>• `entitled=true` |
| TC-409-07 | P2 | Account 页面 | Checkout 不可用时，所有计划按钮被禁用并显示说明 | 后端返回 `available=false`；用户无有效订阅或订阅已取消 | 1. 刷新 `/account` 页面 | • 页面显示提示："Subscriptions are temporarily unavailable. Please try again later."<br>• 所有计划按钮（`Renew plan` / `Choose plan`）均为 `disabled`，无法点击<br>• 无 Stripe Checkout 被触发 |
| TC-409-08A | P1 | API | `GET /data/subscriptions/status` — 活跃订阅时 `ended_at` 为 null | 用户有有效 `active` 订阅 | 1. 使用有效 Bearer Token 请求 `GET /data/subscriptions/status` | • 响应 `data.subscription.ended_at === null` |
| TC-409-08B | P1 | API | `GET /data/subscriptions/status` — 已取消订阅时 `ended_at` 有值 | 用户订阅状态为 `canceled`，数据库中有 `ended_at` 时间戳 | 1. 使用有效 Bearer Token 请求 `GET /data/subscriptions/status` | • 响应 `data.subscription.ended_at` 为 ISO 8601 格式字符串（如 `2026-11-06T00:00:00+00:00`），与数据库记录一致 |
| TC-409-08C | P1 | API | `GET /data/subscriptions/status` — Status 显示 "Active, canceling at period end" 时 `ended_at` 为 null | 用户订阅 `cancel_at_period_end=true`，尚未到期 | 1. 使用有效 Bearer Token 请求 `GET /data/subscriptions/status` | • 响应 `data.subscription.ended_at === null`（订阅尚未实际结束） |
| TC-409-09A | P2 | 前端逻辑 | `subscriptionAccessEnd`：`ended_at < paid_through_at` 时显示 `ended_at` | 订阅已取消，`ended_at` 早于 `paid_through_at`（提前终止） | 1. 刷新 `/account` 页面，观察"Access ended"日期 | • 日期行显示 `ended_at` 对应日期 |
| TC-409-09B | P2 | 前端逻辑 | `subscriptionAccessEnd`：`ended_at > paid_through_at` 时显示 `paid_through_at` | 订阅已取消，`paid_through_at` 早于 `ended_at` | 1. 刷新 `/account` 页面，观察"Access ended"日期 | • 日期行显示 `paid_through_at` 对应日期 |
| TC-409-10 | P2 | 权限 | Status 显示 "Active, canceling at period end" 期间 Data API 访问不中断 | Status 显示 "Active, canceling at period end"（`cancel_at_period_end=true`，`entitled=true`） | 1. 使用 API Key 调用受保护的 Data API（如列出数据集、下载数据） | • 返回 `200 OK`，数据访问正常<br>• 配额计数正常递增 |
| TC-409-11 | P2 | 权限 | 订阅已取消后 Data API 访问被拒绝 | 用户订阅状态 `canceled`（`entitled=false`） | 1. 使用 API Key 调用受保护的 Data API endpoint | • 返回 `403 Forbidden` 或 `401 Unauthorized`<br>• 响应体包含订阅已过期的提示信息 |

---

## 5. 测试环境准备

- 使用 Stripe **测试模式**（`rk_test_` / `sk_test_`）
- 准备测试用卡：`4242 4242 4242 4242`（成功）、`4000 0000 0000 9995`（余额不足）
- 通过 Stripe CLI 触发 Webhook：
  ```bash
  # Active, canceling at period end
  stripe trigger customer.subscription.updated \
    --override subscription:cancel_at_period_end=true

  # 通过 cancel_at 触发（Dashboard 场景）
  stripe trigger customer.subscription.updated \
    --override subscription:cancel_at=$(date -d "+30 days" +%s)

  # 订阅彻底删除
  stripe trigger customer.subscription.deleted
  ```
- 后端日志级别：`DEBUG`，确保可观测 `customers.create` 是否被调用
