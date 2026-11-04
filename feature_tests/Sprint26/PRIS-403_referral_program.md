# PRIS-403 Referral Program（推荐计划）：逻辑分析与测试用例

> 分析日期：2026-10-28（UTC+8）  
> 范围：`prismax-marketing-rp`（`/referrals` 公开页）、`app-prismax-rp-backend`（`app_prismax_user_management/app.py` + SQL 迁移）、`app-prismax-rp`（管理后台 `Data Subscribers → Referrals`）  
> 作者 Aparna Rangamani。三个仓库各 2 个功能提交 + 1 个 PR 合并提交，全部已合入各自 `origin/testing`。作者在太平洋时间，提交时间都是北京时间 **2026-10-28 09:28 ~ 12:13**（太平洋时间 10-27 晚）。  
> 这次新增的能力：任何人（无需账号）可以在官网 `/referrals` 提交“推荐一个机器人团队”；系统记录推荐人、被推荐团队、需求和阶段；管理员在后台跟进状态、记录是否已支付推荐费，并导出 CSV。推荐费规则（文案层面）：被推荐团队**第一份合同**金额的 **5%**，每个被推荐公司**上限 $100K**，推荐有效期 **12 个月**。

| 仓库 | Commit | 时间（北京时间） | Message | 改动 |
| --- | --- | --- | --- | --- |
| 市场站 `prismax-marketing-rp` | [`881632f`](https://github.com/PrismaXAI/prismax-marketing-rp/commit/881632fa431e5e3af8187ba94d3ccb8acdb6c309) | 09:32 | PRIS-403: save work from version one | v1：推荐链接方案（个人链接 / 团队链接） |
| 市场站 `prismax-marketing-rp` | [`8f35fd3`](https://github.com/PrismaXAI/prismax-marketing-rp/commit/8f35fd347923978ec2f6156e2b28c4afb6ba5812) | 11:24 | PRIS-403: implement referral program v2 | v2：改成“直接提交推荐表单”；净改动 13 个文件，+1823 / −3 |
| 市场站 `prismax-marketing-rp` | [`94975e5`](https://github.com/PrismaXAI/prismax-marketing-rp/commit/94975e5bc05d7a48205d85ad70f32b0e25fb1bfe) | 12:13 | Merge pull request #27 | 合入 `testing` |
| 后端 `app-prismax-rp-backend` | [`301a66f`](https://github.com/PrismaXAI/app-prismax-rp-backend/commit/301a66f4f4aa7c291cbbcf5410f8b72ab940555d) | 09:30 | PRIS-403: save work from version one | v1：`marketing_referrers` + `marketing_referral_links` 两张表、`/referral-links/*` 接口 |
| 后端 `app-prismax-rp-backend` | [`ab96c5e`](https://github.com/PrismaXAI/app-prismax-rp-backend/commit/ab96c5efaf9e0ac2d04efe67134b47f5d0b72d65) | 12:04 | PRIS-403: implement marketing referrals v2 | v2：单表 `marketing_referrals` + 提交 / 管理员列表 / 管理员更新；净改动 3 个文件，+510 |
| 后端 `app-prismax-rp-backend` | [`8a912cb`](https://github.com/PrismaXAI/app-prismax-rp-backend/commit/8a912cbbad8fe91def2fd0576c65debe97f71910) | 12:07 | Merge pull request #90 | 合入 `testing` |
| 前端 `app-prismax-rp` | [`eab8d4d`](https://github.com/PrismaXAI/app-prismax-rp/commit/eab8d4d3e23b4f9e94230a06566812e8f62288df) | 09:28 | PRIS-403: save work from version one | v1：`ReferralLinksTable`（推荐链接列表） |
| 前端 `app-prismax-rp` | [`d2823f8`](https://github.com/PrismaXAI/app-prismax-rp/commit/d2823f8c5dc48f998786747e6c4442dca6b70bb0) | 11:43 | PRIS-403: implement referrals section for admin portal | v2：`ReferralsTable`（列表 + 编辑 + CSV）；净改动 3 个文件，+622 |
| 前端 `app-prismax-rp` | [`cb95838`](https://github.com/PrismaXAI/app-prismax-rp/commit/cb95838510df43b72e5dc956a03f754aa0a94f24) | 12:11 | Merge pull request #97 | 合入 `testing` |

> **重要：v1 → v2 是方案替换，不是叠加。** 当天先提交了“推荐链接”方案（生成 `ref_code`、个人链接 / 团队链接两类），几小时后整体改成“直接提交推荐表单”。v1 的接口（`/api/marketing/referral-links/personal|team`、`/api/admin/get-marketing-referral-links`）、前端组件（`PersonalLinkForm`、`TeamReferralForm`、`ReferPanel`、`ReferralLinksTable`）在 `testing` 上**已经不存在**，**测试只针对 v2**。最终合入的差异以各仓库 v2 提交为准（本文所有逻辑都以 v2 为准）。

后端部署前要手工执行迁移 `app_prismax_user_management/sql/20261028_create_marketing_referrals.sql`（见 4.3）。

---

## 1. 业务目标

1. 公开页 `/referrals`：说明规则、估算推荐费、提交推荐、查看 FAQ 和条款。无需登录。
2. 提交一条推荐 = 一行 `marketing_referrals`：推荐人（姓名、邮箱）+ 被推荐团队（公司、网站、关系、需求、阶段、联系人、备注）。
3. 防滥用：蜜罐字段、IP 限流、一次性邮箱黑名单、同一推荐人对同一团队不能重复推荐、同一推荐人有数量上限（且报错信息**不暴露具体数字**）。
4. 管理员在 `Data Subscribers → Referrals` 查看、按状态 / 支付 / 关键字筛选，修改状态、支付信息和内部备注，导出 CSV。
5. 后台能一眼看出：推荐有效期（提交后 12 个月）、是否是该公司的**第一条**推荐（`Not first` 标记）、推荐人是否是内部员工（`@prismax.ai` → `PrismaX` 标记）、提交 IP 和大致位置。

---

## 2. 核心规则

### 2.1 推荐状态与支付

`marketing_referrals.status`（数据库 CHECK 约束 + 后端白名单双重限制）：

| 值 | 后台显示 | 含义 |
| --- | --- | --- |
| `new` | New | 新提交，默认值 |
| `followed_up` | Followed up | 已联系 |
| `contract_signed` | Contract signed | 已签约 |
| `not_eligible` | Not eligible | 不符合条件（例如团队已在洽谈、内部员工） |
| `no_deal` | No deal | 没有成交 |

- 状态**可以任意切换**，没有流转限制。
- `followed_up_at`：第一次把状态改成非 `new` 时写入当前时间；之后**不会清空**（即使又改回 `new`），也不会被后续修改覆盖（`COALESCE`）。
- 支付信息 `paid_at`（日期）和 `payout_amount_usd`（0 ~ 100000，两位小数）**必须同时有或同时没有**（后端校验 + 数据库约束 `marketing_referrals_payout_pair`）。
- 支付与状态**没有联动校验**：可以对 `new` 状态的推荐登记已支付（业务口径需确认，见第 6 节）。

### 2.2 提交规则（`POST /api/marketing/referrals`）

校验顺序（先到先返回，均为 400，`{success:false, msg}`）：

| # | 条件 | `msg` |
| --- | --- | --- |
| 1 | 蜜罐 `website_hp` 非空 | `Invalid submission` |
| 2 | `first_name` 为空（去空格、截断 255） | `First name is required` |
| 3 | `last_name` 为空 | `Last name is required` |
| 4 | `email` 为空 | `Email is required` |
| 5 | 邮箱格式不合法（`email_validator`，不查 DNS） | `Invalid email address` |
| 6 | 邮箱域名在一次性邮箱黑名单 | `Please use a permanent email address` |
| 7 | `company` 为空 | `Company or lab is required` |
| 8 | 网站不合法（见下） | `Enter a valid website` |
| 9 | `relationship` 为空 | `Tell us how you know them` |
| 10 | `data_needs` 不是非空数组，或含白名单外的值 | `Select what data they need` |
| 11 | `stage` 不在白名单 | `Select where they are today` |

- 邮箱：去空格后**转小写**入库。
- 网站规范化 `_normalize_referral_website`：没有 `http(s)://` 前缀时自动补 `https://`；含空白字符 → 非法；取 hostname 小写，**必须含 `.`**；`company_domain` 为 hostname 去掉前缀 `www.`（最多 255 字符）。例：`www.acme.ai/team` → `website=https://www.acme.ai/team`，`company_domain=acme.ai`。
- `data_needs` 白名单：`Teleop / robot data`、`Egocentric data`、`UMI data`、`Not sure yet`；入库时**按固定顺序重排**（不保留用户点选顺序）。
- `stage` 白名单：`Buying data now`、`I can intro`、`Not sure yet`（界面文案第二项是 `I can intro us`，提交值是 `I can intro`）。
- `contact_name`、`contact_role`（最多 255）、`notes`（最多 2000）可选，空串存为 `NULL`；`relationship` 最多 255。

事务内再做两项检查：

| 检查 | 规则 | 结果 |
| --- | --- | --- |
| 重复 | 同一 `referrer_email`，且 `company_domain` 相同**或** `company` 相同（`company` 是精确匹配，区分大小写） | 409 `You've already referred this team.` |
| 数量上限 | 同一 `referrer_email` 最近 30 天 **≥ 10** 条，或累计 **≥ 50** 条 | 429 `We can't accept more referrals from this email right now. Email sales@prismax.ai and we'll help.`（文案里**没有数字**） |

成功：插入后返回 `200 {success:true, msg:"Referral submitted successfully"}`；随后异步记录 IP（`_record_submission_ip('marketing_referral_id', id)`，私有 / 非法 IP 不记录；记录失败只写日志，**不影响**提交结果）。任何未捕获异常返回 500 `An error occurred while submitting your referral. Please try again.`。

限流（按来源 IP）：**4 次 / 分钟、7 次 / 小时、15 次 / 天**，三条同时生效。

### 2.3 管理员接口

| 接口 | 说明 |
| --- | --- |
| `GET /api/admin/get-marketing-referrals` | `@jwt_required()`。参数：`page`（默认 1，最小 1）、`page_size`（默认 10，范围 1~500）、`status`、`payout`（`paid` / `unpaid`）、`search`（去空格、最多 255 字符；匹配 `company`、`referrer_email`、`referrer 名 + 空格 + 姓`，`ILIKE`，`%` `_` `\` 会被转义，按字面匹配）。`status` / `payout` 非法 → 400 `Invalid status` / `Invalid payout filter`。按 `created_at DESC`。返回 `data[]`、`page`、`page_size`、`total_count`、`total_pages` |
| `PATCH /api/admin/marketing-referrals/<id>` | `@jwt_required()`。可更新 `status`、`paid_at`、`payout_amount_usd`、`admin_notes`（只更新请求里出现的字段，其余沿用库里值）。 |

列表每行除表字段外还有计算字段：

- `expires_at = created_at + 12 个月`；
- `is_first_for_company`：同 `company_domain` 下没有“更早（`created_at`，再按 `referral_id`）”的记录则为 `true`；
- `ip_address`、`location`（`城市, 国家`，空值跳过）：来自 `ip_address_history` / `ip_addresses`，没有记录时为空；
- `paid_at` 序列化为 `YYYY-MM-DD`，`payout_amount_usd` 序列化为两位小数字符串。

`PATCH` 校验：

| 字段 | 规则 | 失败返回 |
| --- | --- | --- |
| `status` | 必须在白名单 | 400 `Invalid status` |
| `paid_at` | `null` / `''` 表示清空；否则必须 `YYYY-MM-DD`；不能晚于“UTC 今天 + 1 天”（给时区留 1 天余量） | 400 `Paid date must be YYYY-MM-DD` / `Paid date can't be in the future` |
| `payout_amount_usd` | `null` / `''` 清空；否则能转成数字，四舍五入到 2 位，必须是有限数且 0 ≤ x ≤ 100000 | 400 `Payout amount must be a number` / `Payout amount must be between $0 and $100,000` |
| `admin_notes` | 去空格，最多 2000，空串存 `NULL` | — |
| 没有任何可更新字段 | — | 400 `Nothing to update` |
| 合并后 `paid_at` 与 `payout_amount_usd` 只有一个为空 | — | 400 `Enter both the paid date and the payout amount, or neither` |
| 记录不存在 | — | 404 `Referral not found` |

更新时先 `SELECT … FOR UPDATE` 行锁，再 `UPDATE`，同时写 `updated_at`、`updated_by_admin_id`（由 JWT 钱包在 `admin_whitelist` 里反查 `admin_id`，查不到为 `NULL`）。

---

## 3. 前端行为

### 3.1 官网 `/referrals`（`prismax-marketing-rp`）

入口：`/referrals` 页面；`sitemap.xml` 新增该页面（`monthly`，优先级 0.5）；页脚 Resources 列新增 `Referral Program`（`/referrals`，`external:true`）。页面 `title` 为 `PrismaX Referrals`，带 OpenGraph / Twitter 卡片和 canonical。

页面结构（自上而下）：

| 区块 | 内容 |
| --- | --- |
| Hero | 标题 `Refer a robotics team. Earn 5%.`；副标题 `Up to $100K per referral, paid when they pay us.`；按钮 `Refer a team`（跳 `#refer`）、`Estimate your fee`（跳 `#estimate`） |
| 计算器 `#estimate` | 见下 |
| 推荐表单 `#refer` | 见下 |
| FAQ `#questions` | 4 条折叠项：`When does my referral count?`、`Someone else referred the same team. Who gets it?`、`How long does my referral last?`、`Referral terms`（id=`terms`） |
| Toast | 复制成功提示，1.8 秒后消失 |

**计算器规则**（`REFERRAL_CONFIG`：费率 5%、上限 $100000、单价 $60 ~ $70 / 小时）：

- 滑块 0~1000，**对数刻度**映射到 100 ~ 100,000 小时；吸附步长：< 1000 小时按 50，1000~9999 按 250，≥ 10000 按 1000。默认 **2,000 hrs**。刻度标签 `100`、`1K`、`10K`、`100K`。
- 合同估值 = 小时 × 60 ~ 小时 × 70；推荐费 = min(100000, 合同估值 × 5%)，分别算低 / 高。
- 低、高相等（都被封顶）时只显示一个金额并带 `the cap`；否则显示 `低 to 高`。进度条宽度 = 高值 / 100000。金额变化有 420ms 补间动画（系统设置“减少动态效果”时直接跳到终值）。
- 金额格式 `formatMoney`：≥ $1M → `$1.2M`（≥ $10M 不带小数）；≥ $1K → 四舍五入到 `K`（如 `$2K`）；其余四舍五入取整美元。
- 三个“Typical first orders”按钮：500 hrs（Pilot dataset for one task family）、4,000 hrs（Post-training set for a new policy）、20,000 hrs（Ongoing data program at a model lab），点击把滑块跳到对应值，当前值匹配时高亮。
- 预期值速查（按上述规则计算）：

| 小时 | 推荐费 | 估算首份合同 |
| --- | --- | --- |
| 100 | $300 to $350 | $6K to $7K |
| 500 | $2K to $2K（1500 / 1750 四舍五入后相同，**显示上有点奇怪**，见第 6 节） | $30K to $35K |
| 2,000（默认） | $6K to $7K | $120K to $140K |
| 4,000 | $12K to $14K | $240K to $280K |
| 20,000 | $60K to $70K | $1.2M to $1.4M |
| 29,000（高值先封顶） | $87K to $100K | $1.7M to $2M（1.74M 保留 1 位小数；2.03M 保留 1 位得 `2.0`，去掉 `.0` 显示 `$2M`） |
| 34,000 | $100K + `the cap`，进度条满 | $2.04M to $2.38M，显示 `$2M to $2.4M` |
| 100,000 | $100K + `the cap` | $6M to $7M |

> 封顶边界：高值（×3.5）从 ≥ 28,572 小时开始封顶，低值（×3）从 ≥ 33,334 小时开始封顶；所以 29,000 ~ 33,000 区间显示 `x to $100K`，34,000 起才显示 `the cap`。

**推荐表单规则**（`ReferralForm`，`noValidate`，全部自己校验）：

- 分三组：`What do they need?`（多选 chip）→ `Your information`（名、姓、邮箱）→ `The team you are referring`（公司、网站、`How do you know them?`、`Where are they today?` 单选、联系人姓名 / 角色 / 备注，后三者标注 optional）。
- 前端校验：邮箱用 `^[^\s@]+@[^\s@]+\.[^\s@]+$`；网站用 `\S+\.\S+`；需求至少选 1 个；阶段必选；名、姓、公司、关系去空格后非空。任一不满足：对应控件标红（`aria-invalid=true`），表单上方显示 `Please fill in the highlighted fields.`，并平滑滚动到第一个无效项（系统设置“减少动态效果”时不平滑）。**不发请求。**
- 修改某个无效字段后，该字段的红色标记立刻清除。
- 蜜罐：隐藏文本框（`tabIndex=-1`、`aria-hidden`）；有值时点提交**静默 return**（不发请求、不提示）。
- 提交中：按钮显示 `Submitting…` 并置灰；`submitting` 为真时再次提交被忽略。
- 请求：`POST {getUserApiBase()}/api/marketing/referrals`，body 全部字段去首尾空格；失败显示后端 `msg`（没有则 `Something went wrong. Please try again.`），表单内容保留。
- 成功后切换为结果卡：`✓ Referral submitted`，标题 `We will reach out to <公司名> from here.`；4 步进度（`You referred them`（已完成）→ `We contact them` → `They sign their first contract` → `You get 5%`）；一段可复制的“给对方的提醒”消息（`headsUpMessage`）；按钮 `Copy message`、`Email`（`mailto:`，主题 `Intro: PrismaX robot data`）、`Refer another team`。
  - 消息：有联系人时以 `Hi <联系人名字第一个词>,` 开头，否则 `Hi,`；需求包含 `Not sure yet` 或为空时写 `data for your robot models`，否则把所选需求**小写**后用 ` and ` 连接。
  - `Copy message`：优先用剪贴板；失败则选中文本并提示 `Selected. Press Cmd+C to copy`；成功提示 `Copied`。
  - `Refer another team`：**保留** `Your information`（名、姓、邮箱），清空团队信息、需求、阶段和校验状态，焦点落到“公司”输入框。
- 表单底部 `referral terms` 链接：点击展开并滚动到 FAQ 的 `Referral terms`；直接访问 `/referrals#terms` 也会自动展开；hash 变化时同样处理。

### 3.2 管理后台 Referrals（`app-prismax-rp`）

位置：`AdminPortal → Data Subscribers`，侧边小节新增 **`Referrals`**（`data-sub-referrals`），位于 `University Research` 之后、`Subscribers’ Information` 之前。组件 `ReferralsTable`，鉴权用 `localStorage.prismax_admin_token`。

| 功能 | 行为 |
| --- | --- |
| 首次加载 | 显示 `Loading referrals...`；之后翻页 / 筛选时表格内显示 `Loading…`，不整页闪烁 |
| 筛选 | `Status`（All + 5 个状态）、`Payout`（All / Unpaid / Paid）、搜索框（占位 `Search company, referrer name or email`，**防抖 300ms**，去首尾空格）。任何筛选变化回到第 1 页 |
| 分页 | 每页 10 条；`Previous` / `Next` / 页码（当前页 ±2、首尾页，其他用 `...`） |
| 列（13 列） | ID、Submitted（本地时间 + `Expires <日期>`）、Referrer（姓名 + 邮箱，内部邮箱带 `PrismaX` 标签）、Company（有 http(s) 网站时是链接，新标签打开，`noopener noreferrer`；非首条显示 `Not first`）、Relationship、Needs（逗号拼接）、Stage、Contact（`名, 角色`）、Notes（两行截断，悬停看全文）、Status（带管理员备注截断）、Payout（已付显示 `$金额` + `Paid <日期>`，否则 `Unpaid`）、IP / Location、`Edit` 按钮；空值显示 `—`；无数据 `No referrals found` |
| 编辑弹窗 | 标题 `Edit referral #<id>`，副标题公司和 `Referred by <姓名> (<邮箱>)`。`Status` 下拉；`Paid` 复选框，勾选后出现 `Paid date`（默认今天，本地日期）和 `Amount (USD)`（`min=0 max=100000 step=0.01`）；`Admin notes`（`maxLength=2000`）；`Cancel` / `Save`（保存中 `Saving…`，且保存中不能关闭）。`Esc`、点遮罩、`Cancel` 关闭（保存中除外） |
| 保存 | 勾选 `Paid` 但日期或金额为空 → 前端提示 `Enter the paid date and amount.` 不发请求。`PATCH` body：`status`、`paid_at`（未勾选 `Paid` 时为 `null`）、`payout_amount_usd`（同上）、`admin_notes`（去空格，空则 `null`）。成功后只**合并更新当前行**（不重新拉列表，也不重排），弹窗关闭；失败在弹窗内 `role=alert` 显示后端 `msg`（没有则 `Failed to save referral`），弹窗保留 |
| `Download CSV` | 按**当前筛选条件**循环请求（`page_size=500`）直到取完全部页；文件名 `referrals-YYYY-MM-DD.csv`，UTF-8 带 BOM；26 列：`Referral ID, Submitted At, Expires At, Referrer First Name, Referrer Last Name, Referrer Email, PrismaX Email, Company, Website, Company Domain, First For Company, Relationship, Data Needs, Stage, Contact Name, Contact Role, Notes, Status, Followed Up At, Paid At, Payout Amount USD, Admin Notes, Updated At, Updated By Admin ID, IP Address, Location`；时间为 UTC ISO；状态用显示名；`PrismaX Email` / `First For Company` 为 `Yes` / `No`。**防 CSV 公式注入**：以 `= + - @ Tab CR` 开头的单元格前面补 `'`（纯数字样式如 `+86 …` 例外）；含逗号 / 引号 / 换行的单元格加引号并转义。取数失败在按钮下方显示错误，按钮恢复 |
| 错误 | 列表请求失败：`Error: Failed to fetch referrals`（或 `Invalid data format`），不显示表格 |

---

## 4. 后端接口与数据

### 4.1 接口汇总

| 接口 | 鉴权 | 说明 |
| --- | --- | --- |
| `POST /api/marketing/referrals` | 公开，限流 4/分、7/时、15/天（按 IP） | 提交推荐，见 2.2 |
| `GET /api/admin/get-marketing-referrals` | `@jwt_required()` | 管理员列表，见 2.3 |
| `PATCH /api/admin/marketing-referrals/<int:referral_id>` | `@jwt_required()` | 管理员更新，见 2.3；`referral_id` 非整数路由不匹配（404） |

### 4.2 复用的现有函数

- `_clean_text(value, max_len)`：非字符串返回 `None`；去空格；空串返回 `None`；超长截断。
- `_record_submission_ip(column, id)`：写 `ip_addresses`（地理信息）和 `ip_address_history`；这次新增了列 `marketing_referral_id`（唯一索引），用于关联。
- `_get_admin_id_for_request(conn)`：JWT 钱包 → `admin_whitelist.admin_id`。

### 4.3 数据库迁移

文件：`app_prismax_user_management/sql/20261028_create_marketing_referrals.sql`（可重复执行，`IF NOT EXISTS`）。

- 表 `marketing_referrals`：`referral_id`（BIGSERIAL 主键）、推荐人姓 / 名 / 邮箱、`company`、`website`、`company_domain`、`relationship`（均 NOT NULL）、`data_needs`（JSONB，必须是非空数组）、`stage`（CHECK 三值）、`contact_name`、`contact_role`、`notes`、`status`（默认 `new`，CHECK 五值）、`followed_up_at`、`paid_at`（DATE）、`payout_amount_usd`（NUMERIC(12,2)，CHECK 0~100000）、`admin_notes`、`updated_at`、`updated_by_admin_id`、`created_at`（默认当前时间）；约束 `marketing_referrals_payout_pair`（`paid_at` 与金额同有同无）。
- 索引：`(referrer_email, created_at DESC)`、`(company_domain, created_at)`、`status`、`created_at DESC`。
- `ip_address_history` 新增列 `marketing_referral_id` + 唯一索引 `uq_iph_marketing_referral`。
- **不包含唯一约束**：“同一推荐人不能重复推荐同一团队”只靠应用层查询（见第 6 节并发风险）。
- 核对 SQL（测试前）：
  ```sql
  SELECT to_regclass('marketing_referrals');
  SELECT column_name FROM information_schema.columns
   WHERE table_name = 'ip_address_history' AND column_name = 'marketing_referral_id';
  ```

### 4.4 自带自动化用例

`app_prismax_user_management/test_marketing_referrals.py`（7 个，用 `ast` 抽出真实 handler + 伪造数据库连接运行，**不是真库集成测试**）：

1. 创建成功：邮箱小写、网站规范化、`company_domain=acme.ai`、`data_needs` 重排、空 `contact_role` 存 `None`、记录 IP；
2. 11 种无效输入都返回 400 且不插入；
3. 重复（同推荐人 + 同团队）409；
4. 数量上限 429，且报错文案里（去掉邮箱后）**不含任何数字**；
5. 管理员更新：保存状态 / 支付 / 备注，日期和金额被规范化，`admin_id` 写入；
6. 管理员更新 8 组非法输入都 400 且不更新；
7. 更新不存在的记录 404。

**本次分析未运行这些用例。** 它们没有覆盖：管理员列表接口（筛选 / 搜索 / 分页 / 计算字段）、限流、真实数据库约束、并发、前端、日期 / 时区边界。手工用例重点补这些。

---

## 5. 测试准备

**账号和环境**

- **管理员账号**：已加入 `admin_whitelist` 白名单，钱包能登录管理后台，能拿到管理员登录令牌（JWT）。后文用例里的“管理员登录”“管理员 JWT”都指这个账号。
- **普通用户账号**：能正常登录官网 / 应用，但**不在** `admin_whitelist` 白名单里（不是管理员），用来测管理员接口的权限边界（见 REF-API-102）。后文用例里的“普通用户 JWT”指这个账号的登录令牌。
- 浏览器：桌面 Chrome（含 DevTools Network）+ 一个手机尺寸视窗（页面是响应式设计）；`curl` / Postman 直接调接口。
- `testing` 环境：**先执行迁移 SQL**；确认后端已部署 `ab96c5e` 之后、前端 `d2823f8` 之后、市场站 `8f35fd3` 之后（三个 PR 都已合并）。
- 数据库只读权限（核对入库值、约束、IP 记录）；最好有一套**没跑迁移**的库验证失败行为。

**测试数据**

- 推荐人邮箱若干（建议 `qa+ref1@…`、`qa+ref2@…`）：普通邮箱、大写邮箱 `Tester@Example.com`、内部邮箱 `xxx@prismax.ai`、一次性邮箱（如 `x@mailinator.com`）。
- 公司 / 网站：`Acme Robotics` + `www.acme.ai/team`；`acme.ai` 的另一家公司名（测同域名不同公司名）；同名公司不同域名（测 `company` 相同）；`ACME ROBOTICS`（大小写）；`a b.com`（含空格）。
- 超长字符串：256、300 字符的名字 / 公司；2001、2500 字符备注。
- 已有数据：至少 **25** 条以上推荐（分页，每页 10 条）；覆盖五种状态、已付 / 未付、内部邮箱、同一公司多条（`Not first`）、带 IP 和不带 IP、含公式开头字符（`=1+1`、`+86 138…`、`-cmd`、`@SUM`）的备注 / 公司名。
- 测 429 时注意：单邮箱 10 条 / 30 天的上限，和单 IP 15 次 / 天的限流**会互相干扰**——限流先触发时看到的是限流响应，不是业务 429。

---

## 6. 已知口径和注意点（需确认 / 重点关注）

1. **v1 已废弃**：v1 的 `marketing_referrers` / `marketing_referral_links` 两张表、`ip_address_history.marketing_referral_link_id` 列只存在于 v1 迁移里；如果 `testing` / 其他环境**曾经执行过 v1 迁移**，这些旧对象还留在库里，v2 不会清理。需要确认是否要手工清理（不影响 v2 功能）。
2. **重复检查不是原子的**：没有唯一约束，两个并发请求同时通过“是否重复”检查，会插入两条重复记录；数量上限同理可被并发突破。真实用户不太会触发，但测试时可以并发验证（REF-API-013）。
3. **重复判断口径**：同推荐人 + （`company_domain` 相同 **或** `company` 相同）。`company` 精确匹配，区分大小写：`Acme` 和 `ACME` 同域名会被域名拦住，但**不同域名 + 大小写不同的同名公司不会被拦**。反过来，同一推荐人用两个不同的公司名推荐同一个域名，会被域名拦住。
4. **不同推荐人推荐同一团队不拦截**：FAQ 写“谁先提交算谁的”，后台靠 `Not first` 标记人工判断，状态要人工改 `not_eligible`。
5. **前端网站校验比后端松**：前端只要求 `\S+\.\S+`，所以 `a b.com`（含空格）前端放行、后端返回 400 `Enter a valid website`；这时表单会显示后端文案而不是标红。
6. **管理员接口只校验 JWT 有效，不校验是否在 `admin_whitelist`**：`GET /api/admin/get-marketing-referrals` 和 `PATCH` 都只有 `@jwt_required()`（和同文件的 `get-marketing-university-research-requests` 等接口做法一致）。普通用户的 JWT 理论上也能读到推荐人邮箱、IP 等信息并修改状态。这个接口返回个人信息，建议确认这是不是预期（REF-API-102）。
7. **限流返回的格式**：flask-limiter 超限默认返回 429 HTML，不一定是 `{success:false,msg}` JSON；前端 `res.json().catch(() => null)` 会退到通用文案 `Something went wrong. Please try again.`。需实测确认用户看到什么。
8. **支付和状态没有联动**：可以对 `new` / `not_eligible` / `no_deal` 的推荐登记已付款；也可以把已付款的状态改回 `new`。是否需要限制，请和产品确认。
9. **`followed_up_at` 只增不减**：状态改回 `new` 时仍保留首次跟进时间。
10. **保存后不重新排序 / 不重新过滤**：编辑成功只合并当前行。比如当前筛选 `Status=New`，把一行改成 `Followed up`，这一行仍留在列表里直到刷新或换页。
11. **时区**：列表“Submitted”和“Expires”用浏览器本地时间；CSV 用 UTC；`Paid date` 默认值取浏览器本地今天，后端允许到“UTC 今天 + 1 天”。在 UTC+8 的浏览器里填“今天”不会被拒，填“明天”也可能通过，后天会被拒（`Paid date can't be in the future`）。
12. **计算器显示细节**：500 小时时推荐费 $1,500 ~ $1,750 都被四舍五入到 `K`，显示成 `$2K to $2K`；`≥ $1K` 的金额只保留整数 K，小额区间显示精度不够。这是展示细节，不一定算缺陷，但要记录并让产品确认。
13. **条款文案**（推荐费 5%、上限 $100K、12 个月、30 天内付款、员工不具备资格）只存在于前端文案，后端不执行：`expires_at` 只是展示用计算字段，到期后不会自动改状态。
14. **IP 记录是尽力而为**：本地 / 私有 IP 不记录，写入失败也不影响提交成功；本地联调时后台的 `IP / Location` 为 `—` 属正常。

---

## 6A. 逻辑要点速览（测试时对照）

| 场景 | 预期 |
| --- | --- |
| 提交成功 | 邮箱小写；网站补 `https://`；`company_domain` 去 `www.`；需求按固定顺序；`contact_*` / `notes` 空串存 `NULL`；状态 `new`；后台列表立刻能看到 |
| 蜜罐有值 | 前端静默不发请求；若直接调接口，400 `Invalid submission` |
| 一次性邮箱 | 400 `Please use a permanent email address` |
| 同推荐人 + 同域名 / 同公司名 | 409 `You've already referred this team.` |
| 同邮箱 30 天 ≥ 10 条或累计 ≥ 50 条 | 429，文案不含数字 |
| 管理员更新支付 | 日期和金额必须同时填；金额 0~100000；日期不能晚于“UTC 今天 + 1 天” |
| 改状态离开 `new` | `followed_up_at` 首次写入，之后保持 |
| 后台列表计算字段 | `expires_at` = 提交时间 + 12 个月；同域名最早一条 `is_first_for_company=true`，其余 `Not first` |
| CSV | 按当前筛选导出全部页，26 列，公式字符加 `'` 前缀 |

---

## 7. 测试用例

优先级：P0 必测 / P1 重要 / P2 补充。账号、数据见第 5 节。共 113 条，合并为一张表，按模块顺序排列：官网页面 → 计算器 → 推荐表单 → 提交接口 → 管理接口 → 后台列表 → 编辑和支付 → CSV 导出 → 回归。同一份用例的 CSV 版：`PRIS-403_referral_program_test_cases.csv`。

| ID | 模块 | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
| --- | --- | --- | --- | --- | --- | --- |
| REF-PAGE-001 | 页面 | P0 | 直接访问 | 无 | 打开 `/referrals` | 页面正常渲染；Hero 标题 `Refer a robotics team. Earn 5%.`，副标题 `Up to $100K per referral, paid when they pay us.`；有 `Refer a team`、`Estimate your fee` 两个按钮；无控制台报错 |
| REF-PAGE-002 | 页面 | P0 | 页脚入口 | 无 | 在官网任意页面滚到页脚，找 Resources 列 | 有 `Referral Program` 链接，位于 `University Research Program` 与 `Terms & Policies` 之间，点击进入 `/referrals` |
| REF-PAGE-003 | 页面 | P1 | Hero 锚点 | 无 | 点 `Refer a team`；刷新后点 `Estimate your fee` | 分别平滑滚动到表单（`#refer`）和计算器（`#estimate`）；系统开启“减少动态效果”时直接跳转 |
| REF-PAGE-004 | 页面 | P1 | SEO | 无 | 查看页面 `<title>`、`meta description`、`canonical`、OpenGraph，访问 `/sitemap.xml` | 标题 `PrismaX Referrals`；描述含 `5%` 和 `$100K`；canonical 是 `<ROOT_URL>/referrals`；sitemap 含 `/referrals`（`monthly`，0.5） |
| REF-PAGE-005 | 页面 | P1 | 响应式 | 无 | 用手机尺寸（如 375px 宽）和平板尺寸查看全页 | 无横向滚动；计算器、表单、FAQ 布局正常；chip 自动换行；按钮可点 |
| REF-PAGE-006 | FAQ | P1 | FAQ 折叠 | 无 | 依次点开 4 个 FAQ | 展开 / 收起正常；文案与 `referralsContent.ts` 一致；`Referral terms` 含 5% / $100K / 30 天 / 员工不具备资格 |
| REF-PAGE-007 | FAQ | P1 | `#terms` 锚点 | 无 | ① 访问 `/referrals#terms`；② 在页面内点表单底部 `referral terms`；③ 先手动收起条款，再改 URL hash 为 `#terms` | 三种情况都会自动展开 `Referral terms` 并滚动到它；点链接不会让 URL 多出非预期跳转（`preventDefault`） |
| REF-PAGE-008 | 页面 | P2 | 其他页面不受影响 | 无 | 回归首页、`/university-research`、页脚其他链接；`Reveal` 组件（本次加了 `threshold` 参数）在首页 / 其他页的淡入动画 | 其他页动画和之前一致（默认阈值 0.14 不变）；无异常 |
| REF-CALC-001 | 计算器 | P0 | 默认值 | 无 | 打开页面看计算器 | 滑块在 2,000 hrs；推荐费 `$6K to $7K`；估算首份合同 `$120K to $140K`；进度条约 7% |
| REF-CALC-002 | 计算器 | P0 | 滑块两端 | 无 | 拖到最左、最右 | 最左 100 hrs：`$300 to $350`，合同 `$6K to $7K`；最右 100,000 hrs：`$100K` + `the cap`，进度条满，合同 `$6M to $7M` |
| REF-CALC-003 | 计算器 | P0 | 典型订单按钮 | 无 | 依次点三个 `Typical first orders` | 500 / 4,000 / 20,000 hrs；滑块位置同步；对应按钮高亮（`isOn`）；推荐费分别 `$2K to $2K` / `$12K to $14K` / `$60K to $70K`；合同 `$30K to $35K` / `$240K to $280K` / `$1.2M to $1.4M`；拖动滑块后高亮取消 |
| REF-CALC-004 | 计算器 | P1 | 吸附步长 | 无 | 用键盘方向键逐格移动滑块，观察小时数 | 小时数始终是步长的整数倍：< 1,000 按 50，1,000~9,999 按 250，≥ 10,000 按 1,000；不出现 `1,237` 这类值 |
| REF-CALC-005 | 计算器 | P0 | 封顶边界 | 无 | 把滑块停在约 28,000 / 29,000 / 33,000 / 34,000 / 50,000 hrs | 28,000：未封顶 `$84K to $98K`；29,000~33,000：高值封顶，显示 `x to $100K`；34,000 及以上：只显示 `$100K` + `the cap`；金额**永远不超过 $100K** |
| REF-CALC-006 | 计算器 | P1 | 数值格式 | 无 | 观察各档位 | `< $1K` 显示整数美元；`≥ $1K` 显示 `$NK`；`≥ $1M` 显示 `$N.NM`（整数时不带 `.0`）；千分位正确；小时数带千分位 |
| REF-CALC-007 | 计算器 | P2 | 动画 | 无 | 快速拖动滑块；再把系统设置成“减少动态效果”后重复 | 金额平滑补间（约 0.4 秒）、无抖动；开启“减少动态效果”后金额直接跳到终值 |
| REF-CALC-008 | 计算器 | P1 | `Refer a team` 按钮 | 无 | 点计算器卡片里的 `Refer a team` | 滚动到表单 |
| REF-CALC-009 | 计算器 | P2 | 无障碍 | 无 | 用键盘 Tab 到滑块，用读屏或查看属性 | 滑块有 `label` 关联；金额区域 `aria-live=polite`；刻度条有 `aria-describedby` |
| REF-CALC-010 | 计算器 | P2 | 免责说明 | 无 | 阅读卡片底部 | 有 `A rough guide, not an offer…` 文案 |
| REF-FORM-001 | 表单 | P0 | 全部留空提交 | 无 | 直接点 `Submit referral` | 不发请求（Network 无 `/api/marketing/referrals`）；`What do they need?`、名、姓、邮箱、公司、网站、关系、`Where are they today?` 全部标红；顶部 `Please fill in the highlighted fields.`；滚动到第一个无效项 |
| REF-FORM-002 | 表单 | P0 | 逐项校验 | 其余字段都填对 | 分别：邮箱填 `nope`、`a@b`；网站填 `acme`；需求不选；阶段不选；姓只填空格 | 每种情况仅对应控件标红并提示，不发请求；邮箱 `a@b.co` 通过；网站 `acme.ai` 通过 |
| REF-FORM-003 | 表单 | P0 | 修正后标红消失 | 触发了 REF-FORM-001 | 依次填入各字段 / 选择 chip | 每个字段一旦修改，自己的红色标记立刻消失；其他未改的仍标红 |
| REF-FORM-004 | 表单 | P0 | 成功提交（最小字段） | 只填必填项，联系人和备注留空 | 提交，抓包 | 请求体含所有字段，`contact_name`、`contact_role`、`notes` 为 `""`，`website_hp` 为 `""`；200；表单变为结果卡 `✓ Referral submitted`，标题含公司名 |
| REF-FORM-005 | 表单 | P0 | 成功提交（全字段） | 填满，需求多选，邮箱前后带空格 | 提交，抓包并查库 | 请求体已去首尾空格；库里邮箱为小写；`data_needs` 按 `Teleop / robot data`、`Egocentric data`、`UMI data`、`Not sure yet` 固定顺序；`stage` 值 `I can intro`（界面显示 `I can intro us`）；`status=new` |
| REF-FORM-006 | 表单 | P0 | 提交中状态 | 网络限速（Slow 3G） | 点提交后立刻连点 | 按钮显示 `Submitting…` 并置灰；只发一次请求 |
| REF-FORM-007 | 表单 | P0 | 后端报错保留内容 | 让接口分别返回 400（如一次性邮箱）、409、500、断网 | 提交 | 表单上方显示后端 `msg`（断网 / 无 `msg` 时 `Something went wrong. Please try again.`）；表单内容全部保留；按钮恢复可点；不跳到结果卡 |
| REF-FORM-008 | 表单 | P1 | 蜜罐 | DevTools 里把隐藏输入框填入文字（`website_hp`） | 点提交 | 不发请求，也没有任何提示（静默） |
| REF-FORM-009 | 表单 | P1 | 网站校验差异 | 其余字段正确 | 网站填 `a b.com` | 前端放行并发请求；后端 400 `Enter a valid website`，表单显示该文案（不是红框）；见第 6 节 |
| REF-FORM-010 | 表单 | P1 | 可选字段 | 无 | 联系人姓名、角色、备注都留空 / 都填 | 都能成功；库里留空的为 `NULL` |
| REF-FORM-011 | 表单 | P1 | 结果卡内容 | 成功提交，填联系人 `Jo Lee`，需求选 `UMI data`、`Teleop / robot data` | 查看结果卡 | 4 步进度，第 1 步为 ✓；提醒消息以 `Hi Jo,` 开头，含 `I referred <公司名> to PrismaX`，需求小写并用 ` and ` 连接，**顺序是你点选的先后顺序**（先点 `UMI data` 再点 `Teleop / robot data` 则为 `umi data and teleop / robot data`），而入库顺序是固定顺序 |
| REF-FORM-012 | 表单 | P1 | 提醒消息分支 | 分别：①不填联系人；②需求含 `Not sure yet`；③只选 `Egocentric data` | 提交后看消息 | ① 以 `Hi,` 开头；② 写 `data for your robot models`；③ 写 `egocentric data` |
| REF-FORM-013 | 表单 | P1 | 复制消息 | 在结果卡 | 点 `Copy message`；再在拒绝剪贴板权限（或非 https）环境重试 | 剪贴板内容与显示的消息一致，toast `Copied`（约 1.8 秒消失）；无权限时消息被选中，toast `Selected. Press Cmd+C to copy` |
| REF-FORM-014 | 表单 | P1 | Email 按钮 | 在结果卡 | 点 `Email` | 打开 `mailto:`，主题 `Intro: PrismaX robot data`，正文是上述消息（已编码，换行 / 特殊字符不乱码） |
| REF-FORM-015 | 表单 | P0 | `Refer another team` | 已成功提交一次 | 点该按钮 | 回到表单；名、姓、邮箱**保留**；公司、网站、关系、联系人、备注、需求、阶段、红框全部清空；焦点在“公司”输入框；再次提交（只改团队信息）可以成功 |
| REF-FORM-016 | 表单 | P1 | 键盘和无障碍 | 无 | 全程用 Tab / 空格 / 回车操作；回车在文本框内提交 | chip 可用键盘选择；回车触发提交；错误区 `role=alert`；无效控件 `aria-invalid=true`；蜜罐不会被 Tab 到（`tabIndex=-1`） |
| REF-FORM-017 | 表单 | P2 | 特殊字符 | 无 | 公司 / 备注填 emoji、中文、`<script>`、引号、换行 | 提交成功；库里原样保存；官网结果卡标题里的公司名按文本显示，**不执行脚本**；后台列表同样按文本显示 |
| REF-FORM-018 | 表单 | P2 | 重复提交 | 刚成功提交一次 | 点 `Refer another team`，用**同一团队**再提交一次 | 409，表单显示 `You've already referred this team.` |
| REF-FORM-019 | 表单 | P2 | 无登录态 | 清除所有 cookie / localStorage | 访问并提交 | 无需登录即可提交 |
| REF-FORM-020 | 表单 | P2 | 接口地址 | 切换环境 / 检查 `getUserApiBase()` | 看请求 URL | 请求发往当前环境的用户管理后端 `/api/marketing/referrals`，不是生产 / 其他环境 |
| REF-API-001 | 提交 | P0 | 成功并入库 | 已迁移 | `curl` 提交示例：邮箱 ` Tester@Example.com `、网站 `www.acme.ai/team`、需求 `["UMI data","Teleop / robot data"]`、阶段 `I can intro`，`contact_role` 为 `""` | 200 `{success:true,msg:"Referral submitted successfully"}`；库里：`referrer_email=tester@example.com`，`website=https://www.acme.ai/team`，`company_domain=acme.ai`，`data_needs=["Teleop / robot data","UMI data"]`，`contact_role` 为 `NULL`，`status=new`，`created_at` 有值 |
| REF-API-002 | 提交 | P0 | 必填校验和顺序 | 无 | 逐个发：蜜罐非空；名为空 / 空格；姓为空；邮箱为空；邮箱 `nope`；邮箱域名 `mailinator.com`；公司为空；网站 `acme`；关系为空；`data_needs=[]`；`data_needs=["Other"]`；`data_needs` 不是数组；`stage="Soon"` | 全部 400，`msg` 与 2.2 表格逐条一致；库里**没有**新增记录；同时缺多个字段时按 2.2 的顺序只返回第一个错误 |
| REF-API-003 | 提交 | P0 | 非 JSON / 空 body | 无 | 发空 body、`Content-Type` 不是 JSON、`null`、`{}`、非空 JSON 数组（如 `[1]`） | `{}` / `null` 按“缺少名字”返回 400 `First name is required`；其他情况**记录实际状态码**：`request.json` 解析失败 Flask 会返回 4xx；非空数组时 `data.get` 在 `try` 之外，可能直接 500，若出现按缺陷提给开发（不应暴露堆栈） |
| REF-API-004 | 提交 | P0 | 一次性邮箱 | 无 | 用 `mailinator.com`、`10minutemail.com`、`guerrillamail.com` 等 | 400 `Please use a permanent email address` |
| REF-API-005 | 提交 | P1 | 网站规范化 | 无 | 分别提交网站：`acme.ai`、`http://acme.ai`、`HTTPS://WWW.Acme.AI/x?y=1`、`www.acme.ai`、`acme.ai/`、`localhost`、`a b.com`、`http://`、`https://acme`、2049+ 字符 | 前 5 种成功：`website` 补 `https://` 或保留原协议和路径；`company_domain` 小写、去 `www.`（如 `acme.ai`）；`localhost`、`a b.com`、`http://`、`https://acme` 返回 400 `Enter a valid website`；超长 URL 被截到 2048 后按结果处理（不 500） |
| REF-API-006 | 提交 | P1 | 字段长度截断 | 无 | 名 / 姓 / 公司 / 关系 / 联系人各 300 字符；备注 2500 字符 | 成功；库里这些字段被截断为 255、`notes` 为 2000（不报错）；邮箱超过 255 被截断后若非法则 400 |
| REF-API-007 | 提交 | P0 | 重复推荐 | 已有记录：邮箱 A + `acme.ai` + `Acme Robotics` | ① 同邮箱、同域名、不同公司名；② 同邮箱、不同域名、公司名相同（`Acme Robotics`）；③ 同邮箱、不同域名、公司名大小写不同；④ 邮箱大小写不同（`TESTER@…`）；⑤ **不同邮箱**推荐同一团队 | ① 409；② 409；③ 成功（`company` 精确匹配，见第 6 节第 3 条）；④ 409（邮箱已转小写）；⑤ 成功（不同推荐人不互斥，由后台 `Not first` 区分） |
| REF-API-008 | 提交 | P0 | 数量上限（30 天） | 测试库中同一邮箱已有 9 条（用 SQL 造数据，`created_at` 在 30 天内） | 先提交第 10 条（不同团队）；再提交第 11 条（又一个不同团队） | 第 10 条成功（此前 30 天内 9 条 < 10）；第 11 条返回 429（此前已有 10 条），`msg` 为 `We can't accept more referrals from this email right now. Email sales@prismax.ai and we'll help.`，文案**不含数字**；库里不新增 |
| REF-API-009 | 提交 | P1 | 数量上限（累计） | 同一邮箱已有 49 条，其中 30 天内 ≤ 9 条（其余用 SQL 把 `created_at` 改到 31 天前） | 先提交第 50 条；再提交第 51 条（不同团队） | 第 50 条成功；第 51 条 429（累计已达 50）。即使 30 天内的数量远不到 10，也会被累计上限拦住 |
| REF-API-010 | 提交 | P1 | 上限和重复的优先级 | 同邮箱已达上限，且再次提交已推荐过的团队 | 提交 | 先返回 409（重复检查在前），不是 429 |
| REF-API-011 | 提交 | P0 | 限流 | 同一 IP | 1 分钟内连续发 5 次（用不同邮箱避免业务限制）；再测小时 / 天限制（可以调低阈值或等待） | 第 5 次起被限流（4/分钟）；小时、天限制各自生效；限流后返回的状态码和 body 格式（429 HTML 还是 JSON）记录下来；官网页面此时用户看到的提示（见第 6 节第 7 条）；限流不写库 |
| REF-API-012 | 提交 | P1 | 蜜罐 | 无 | 直接调接口，`website_hp="x"` | 400 `Invalid submission`；不入库；也不消耗上限计数 |
| REF-API-013 | 提交 | P1 | 并发重复 | 同一推荐人 + 同一团队 | 两个终端同时发相同请求 | 记录实际结果：理想为 1 成功 + 1 个 409；若出现 2 条记录，按第 6 节第 2 条记缺陷 / 风险（库里无唯一约束） |
| REF-API-014 | 提交 | P1 | IP 记录 | 在能被识别为公网 IP 的环境（测试环境 / 经代理）提交 | 提交后查 `ip_address_history`、`ip_addresses` | `ip_address_history.marketing_referral_id=<新 id>` 有记录，`ip_addresses` 有地理信息；本地 / 私有 IP 无记录且提交仍成功 |
| REF-API-015 | 提交 | P2 | IP 写入失败不影响提交 | 测试库让 `ip_addresses` 写入失败（如临时改权限） | 提交 | 仍返回 200，referral 已入库；日志里有 `Error recording the ip address for marketing_referral_id …` |
| REF-API-016 | 提交 | P1 | 未执行迁移 | 没跑迁移的库 | 提交 | 500 `An error occurred while submitting your referral. Please try again.`；不暴露 SQL 错误；官网表单显示该 `msg` |
| REF-API-017 | 提交 | P2 | SQL 注入 | 无 | 公司 / 备注 / 邮箱填 `'; DROP TABLE marketing_referrals;--` | 全部参数化；原样入库（邮箱会先被校验拦下）；表仍在 |
| REF-API-018 | 提交 | P2 | CORS / 方法 | 无 | 用 GET / PUT 调用提交接口；从官网域名跨域调用 | GET 返回 405；官网域名跨域调用正常 |
| REF-API-101 | 管理接口 | P0 | 无 token | 无 | 不带 token 调 `GET` 列表和 `PATCH` | 401；不返回数据，不改库 |
| REF-API-102 | 管理接口 | P0 | 普通用户 JWT（见第 6 节第 6 条） | 普通用户账号登录，拿到普通用户 JWT | 用普通用户 JWT 调 `GET` 列表和 `PATCH` | **记录实际结果**：当前代码只有 `@jwt_required()`，可能返回 200 并泄露推荐人邮箱 / IP，或能改状态。若是，按风险提给开发确认是否应限制为白名单管理员 |
| REF-API-103 | 管理接口 | P0 | 列表参数校验 | 管理员 JWT | `status=bad`；`payout=bad`；`page=0`、`page=-1`、`page=abc`；`page_size=0`、`page_size=9999`、`page_size=abc`；`search` 超过 255 字符 | `status` / `payout` 非法 400 `Invalid status` / `Invalid payout filter`；`page` 小于 1 按 1；`page_size` 限制在 1~500；非数字使用默认值；`search` 被截到 255 字符；不 500 |
| REF-API-104 | 管理接口 | P1 | 列表计算字段 | 同域名多条 | 查看返回 | 每行含 `expires_at`、`is_first_for_company`、`ip_address`、`location`；`paid_at` 为 `YYYY-MM-DD` 字符串；`payout_amount_usd` 为 `"6500.50"` 字符串；`total_count`、`total_pages` 与筛选后总数一致（0 条时 `total_pages=0`） |
| REF-API-105 | 管理接口 | P0 | PATCH 校验 | 管理员 JWT，记录 id 5 | 发：`{}`；`{"status":"done"}`；只发 `paid_at`；只发 `payout_amount_usd`；`paid_at:"20-10-2026"` + 金额；`paid_at:"2026-10-20"` + `payout_amount_usd:"100000.01"`；金额 `-1`；`paid_at:"2099-01-01"` | 依次 400：`Nothing to update`；`Invalid status`；`Enter both the paid date and the payout amount, or neither`（两个单独发的情形）；`Paid date must be YYYY-MM-DD`；`Payout amount must be between $0 and $100,000`；同；`Paid date can't be in the future`；全部不更新库 |
| REF-API-106 | 管理接口 | P0 | PATCH 目标不存在 | 管理员 JWT | 对不存在的 id 调用；id 传 `abc` | 不存在 404 `Referral not found`；`abc` 404（路由不匹配） |
| REF-API-107 | 管理接口 | P1 | PATCH 部分字段合并 | 记录已有支付信息 | 只发 `status`；只发 `admin_notes`；发 `paid_at:""` 但不发金额 | 只发 `status` / `admin_notes` 时支付信息不变；清空日期但保留金额触发 400 `Enter both…` |
| REF-API-108 | 管理接口 | P1 | 数据库约束兜底 | 测试库 | 直接用 SQL 插入 / 更新非法值：`status='x'`、`stage='x'`、`data_needs='[]'`、金额 100001、只填 `paid_at` | 全部被 CHECK 约束拒绝 |
| REF-API-109 | 管理接口 | P2 | 行锁 | 两个请求同时 PATCH 同一条 | 并发发送 | 无死锁、无 500；最终状态为后一个请求的值 |
| REF-ADM-001 | 后台 | P0 | 入口和位置 | 管理员账号登录 | 进入 `Data Subscribers` | 侧边小节有 `Referrals`，在 `University Research` 之后、`Subscribers’ Information` 之前；点击后滚动到该表格；页面上表格顺序一致 |
| REF-ADM-002 | 后台 | P0 | 首次加载 | 已有数据 | 打开页面 | 先显示 `Loading referrals...`，再出现表格 `Referrals`；请求 `GET /api/admin/get-marketing-referrals?page=1&page_size=10`，带 `Bearer <admin token>` |
| REF-ADM-003 | 后台 | P0 | 列和展示 | 已有各种数据 | 对照 DB 逐列检查 | 13 列齐全；Submitted 为本地时间并显示 `Expires <日期>`（= 提交 + 12 个月）；Referrer 姓名 + 邮箱；公司有网站时是链接（新标签，`rel="noopener noreferrer"`）；Needs 逗号拼接；空值显示 `—`；Notes 两行截断、悬停有全文；已付显示 `$金额`（千分位、两位小数）+ `Paid <日期>`，未付显示 `Unpaid` |
| REF-ADM-004 | 后台 | P0 | `Not first` 标记 | 同域名有 2 条以上（不同提交时间） | 查看这些行 | 同域名**最早**一条没有标记，之后的都有 `Not first`；同一时刻提交时按 `referral_id` 小的为先 |
| REF-ADM-005 | 后台 | P1 | `PrismaX` 标记 | 有 `@prismax.ai` 推荐人（含大写 `@PrismaX.ai`） | 查看 | 邮箱旁有 `PrismaX` 标签；其他邮箱没有 |
| REF-ADM-006 | 后台 | P1 | IP / Location | 有带 IP 和不带 IP 的记录 | 查看 | 有 IP 的显示 IP + `城市, 国家`（缺城市只显示国家）；没有的显示 `—` |
| REF-ADM-007 | 后台 | P1 | 网站链接安全 | 构造一条 `website` 非 http(s)（如直接改库 `javascript:alert(1)`） | 查看公司列 | 不渲染成链接，只显示公司名文本 |
| REF-ADM-008 | 后台 | P0 | 状态筛选 | 五种状态各有数据 | 依次选 `All`、每个状态 | 请求带 `status=<值>`；结果只含该状态；回到第 1 页；`total_pages` 正确 |
| REF-ADM-009 | 后台 | P0 | 支付筛选 | 有已付 / 未付 | 选 `Paid`、`Unpaid`、`All` | 请求带 `payout=paid/unpaid`；`Paid` 只含 `paid_at` 非空；`Unpaid` 只含为空 |
| REF-ADM-010 | 后台 | P0 | 搜索 | 有多种公司 / 推荐人 | 搜公司名片段、邮箱片段、推荐人全名（`Tester Smith`）、名或姓单独、大小写不同 | 输入停止 300ms 后才发一次请求（连续输入不会每键一次）；匹配 `company`、邮箱、`名 + 空格 + 姓`；不区分大小写；回到第 1 页 |
| REF-ADM-011 | 后台 | P1 | 搜索特殊字符 | 有包含 `%`、`_`、`\` 的公司名 | 分别搜 `%`、`_`、`\`、`50%` | 按字面匹配，不会匹配全部（`%` 不是通配符）；不报错 |
| REF-ADM-012 | 后台 | P1 | 组合筛选 | 有交叉数据 | 状态 + 支付 + 搜索同时设置 | 三个条件取交集；清空任意一个即时刷新；翻页保留筛选 |
| REF-ADM-013 | 后台 | P0 | 分页 | ≥ 25 条 | 翻页、点页码、`Previous` / `Next`，页数多时看页码省略 | 每页 10 条，按提交时间倒序；第 1 页 `Previous` 置灰，最后一页 `Next` 置灰；页码显示当前页 ±2、首尾页和 `...`；翻页不整页闪 `Loading…` |
| REF-ADM-014 | 后台 | P1 | 空结果 | 搜索一个不存在的词 | 搜索 | 表格内显示 `No referrals found`（加载中为 `Loading…`）；没有分页条 |
| REF-ADM-015 | 后台 | P1 | 接口异常 | DevTools 让列表接口返回 500 / 返回非 `{success,data}` | 打开页面 / 翻页 | 显示 `Error: Failed to fetch referrals`（或 `Invalid data format`），不显示表格；页面其他区域不受影响 |
| REF-ADM-016 | 后台 | P1 | 过期 token | 清掉 / 篡改 `prismax_admin_token` | 打开页面 | 请求返回 401（过期）或 422（格式错误），页面显示 `Error: Failed to fetch referrals`；不出现白屏 |
| REF-ADM-017 | 后台 | P2 | 与其他表互不影响 | 同页还有 University Research 等表 | 在 Referrals 里翻页 / 筛选 | 其他表格数据和滚动位置不变；侧边导航高亮正确 |
| REF-ADM-018 | 后台 | P2 | 长内容 | 公司 / 备注 / 管理员备注很长 | 查看列表 | 备注、管理员备注两行截断（悬停有全文）；表格不撑破布局 |
| REF-EDIT-001 | 编辑 | P0 | 打开弹窗 | 有一条未付款记录 | 点 `Edit` | 标题 `Edit referral #<id>`；显示公司和 `Referred by <姓名> (<邮箱>)`；`Status` 为当前状态；`Paid` 未勾选，不显示日期 / 金额；`Admin notes` 为现有内容 |
| REF-EDIT-002 | 编辑 | P0 | 改状态保存 | 弹窗已打开 | 把状态从 `New` 改 `Followed up`，`Save`，抓包并查库 | `PATCH /api/admin/marketing-referrals/<id>`，body `{status:"followed_up",paid_at:null,payout_amount_usd:null,admin_notes:null}`；200；弹窗关闭；该行状态更新；库里 `followed_up_at` 有值，`updated_at`、`updated_by_admin_id` 已写 |
| REF-EDIT-003 | 编辑 | P0 | 登记支付 | 弹窗已打开 | 勾选 `Paid`，保留默认日期（今天），金额填 `6500.5`，保存 | 出现 `Paid date`（默认本地今天）和 `Amount (USD)`；请求 `paid_at:"YYYY-MM-DD"`、`payout_amount_usd:"6500.5"`；200；行里显示 `$6,500.50` 和 `Paid <日期>`；库里金额 `6500.50` |
| REF-EDIT-004 | 编辑 | P0 | 日期或金额缺失 | 弹窗已打开 | 勾选 `Paid` 后清空日期 / 清空金额，保存 | 前端提示 `Enter the paid date and amount.`；不发请求；弹窗保留 |
| REF-EDIT-005 | 编辑 | P0 | 取消支付 | 已付款记录 | 编辑，取消勾选 `Paid`，保存 | 请求 `paid_at:null`、`payout_amount_usd:null`；200；行里变回 `Unpaid`；库里两列都为 `NULL`（满足同有同无约束） |
| REF-EDIT-006 | 编辑 | P0 | 金额边界 | 弹窗已打开，已勾选 `Paid` | 金额分别：`0`、`100000`、`100000.01`、`-1`、`abc`、`1.005`、`1e3` | `0`、`100000` 成功；`100000.01`、`-1` 前端 `min/max` 限制可能拦截，若直接调接口则 400 `Payout amount must be between $0 and $100,000`；`abc` 400 `Payout amount must be a number`；`1.005` 后端 `Decimal` 默认“银行家舍入”得 `1.00`；`1e3`（`<input type=number>` 允许输入）后端按 `1000.00` 接受；`NaN` / `Infinity`（直接调接口）400 `Payout amount must be a number` |
| REF-EDIT-007 | 编辑 | P0 | 日期边界 | 同上 | 日期分别：今天、明天、后天、很久以前（如 `2000-01-01`）、`20-10-2026`（直接调接口） | 今天成功；明天在时区余量内可成功；后天 400 `Paid date can't be in the future`；`2000-01-01` 成功；格式错误 400 `Paid date must be YYYY-MM-DD` |
| REF-EDIT-008 | 编辑 | P1 | 管理员备注 | 弹窗已打开 | 填 2500 字符；填 ` wire sent `；清空 | 文本框最多 2000 字符；保存后去首尾空格；清空后保存为 `NULL`（请求 `admin_notes:null`）；行里 Status 下的备注同步变化 |
| REF-EDIT-009 | 编辑 | P1 | 保存中状态 | 网络限速 | 点 `Save` 后立刻尝试 `Cancel`、`Esc`、点遮罩、连点 `Save` | 按钮显示 `Saving…`；保存期间弹窗**不能关闭**，只发一次请求；完成后关闭 |
| REF-EDIT-010 | 编辑 | P1 | 关闭方式 | 弹窗已打开，已改内容 | 分别用 `Cancel`、`Esc`、点遮罩空白处、点弹窗内部 | 前三种关闭且不保存；点弹窗内部不关闭；重新打开显示服务器上的原值 |
| REF-EDIT-011 | 编辑 | P0 | 保存失败 | 让接口分别返回 400 / 404 / 500 / 断网 | 保存 | 弹窗内 `role=alert` 显示后端 `msg`（无 `msg` 时 `Failed to save referral`）；弹窗不关闭、改动保留；可修正后重试；列表该行不变 |
| REF-EDIT-012 | 编辑 | P0 | 状态联动 `followed_up_at` | 一条 `new` 记录 | 依次：改 `followed_up` → 改回 `new` → 改 `contract_signed` | `followed_up_at` 在第一次改动时写入，之后保持**不变**（不清空、不更新）；`updated_at` 每次更新 |
| REF-EDIT-013 | 编辑 | P1 | 只改一个字段 | 记录已有支付信息 | 只改备注保存（调接口只发 `admin_notes`） | 状态、支付信息保持原值（后端用合并后的值更新）；200 |
| REF-EDIT-014 | 编辑 | P1 | 保存后不重排 | 筛选 `Status=New` | 把一条改成 `Followed up` 保存 | 该行仍在当前列表里并显示新状态（刷新或换页后才消失）；记录为已知行为（第 6 节第 10 条） |
| REF-EDIT-015 | 编辑 | P1 | 并发编辑 | 两个管理员 / 两个浏览器 | 同时编辑同一条并保存 | 后端有行锁，两次请求按先后串行，不产生异常；后保存的覆盖先保存的（最后写入有效） |
| REF-EDIT-016 | 编辑 | P2 | 弹窗内容不串 | 先后打开 A、B 两条 | A 弹窗里改内容后取消，再打开 B | B 弹窗显示 B 自己的值，无 A 的残留或错误 |
| REF-EDIT-017 | 编辑 | P2 | 修改人记录 | 管理员账号已在 `admin_whitelist` 白名单 | 保存任意修改，查库 | `updated_by_admin_id` 等于该管理员账号的 `admin_id`；钱包不在白名单（如用普通用户账号，见 REF-API-102）则为 `NULL` |
| REF-CSV-001 | CSV | P0 | 导出全部 | ≥ 25 条，无筛选 | 点 `Download CSV` | 按钮显示 `Preparing…`；下载 `referrals-YYYY-MM-DD.csv`；行数 = 总记录数（不是只有当前页）；表头 26 列，与 3.2 一致 |
| REF-CSV-002 | CSV | P0 | 按筛选导出 | 设置状态 / 支付 / 搜索 | 导出 | 只含符合当前筛选的记录；请求带筛选参数、`page_size=500` |
| REF-CSV-003 | CSV | P1 | 多页导出 | 总数 > 500（用脚本造数据） | 导出 | 循环请求多页，行数 = 总数，无重复无遗漏 |
| REF-CSV-004 | CSV | P0 | 字段内容 | 有各种数据 | 打开 CSV 对照 | 时间为 UTC ISO（`…Z`）；`Status` 是显示名（如 `Followed up`）；`PrismaX Email`、`First For Company` 为 `Yes`/`No`；`Data Needs` 逗号拼接；`Paid At` 为日期，`Payout Amount USD` 为两位小数；空值为空单元格；`Updated By Admin ID` 有值 |
| REF-CSV-005 | CSV | P0 | 公式注入 | 公司 / 备注 / 管理员备注含 `=1+1`、`+cmd`、`-2+3`、`@SUM(A1)`、以 Tab 开头 | 导出后用 Excel / Numbers 打开 | 这些单元格以 `'` 开头，**不会被当作公式执行**；`+86 138 0000 0000` 这类纯电话号码样式不加 `'` |
| REF-CSV-006 | CSV | P1 | 特殊字符 | 备注含逗号、双引号、换行、中文、emoji | 导出并打开 | 含逗号 / 引号 / 换行的单元格被引号包裹，内部 `"` 转成 `""`；Excel 打开中文不乱码（带 BOM） |
| REF-CSV-007 | CSV | P1 | 导出失败 | 让某一页请求返回 500 | 导出 | 按钮下方显示错误提示，按钮恢复，不下载半截文件 |
| REF-CSV-008 | CSV | P2 | 导出期间操作 | 数据量较大 | 导出中翻页 / 改筛选 | 导出使用点击时的筛选条件；不影响页面当前展示 |
| REF-REG-001 | 回归 | P0 | 后台其他 Data Subscribers 表 | 已有 Data Subscribers 数据 | 打开后台 `Data Subscribers`，对其他各表依次加载、筛选、翻页、导出 CSV，并点击侧边导航各小节 | `Contact Sales`、`Discover/Researcher Interest`、`Egocentric Waitlist`、`University Research` 等表加载、筛选、导出正常；侧边小节新增项没有打乱滚动定位和高亮 |
| REF-REG-002 | 回归 | P0 | 其他公开表单 | 无 | 在官网分别提交 `university-research/apply`、`egocentric-waitlist`、联系销售表单 | 官网 `university-research/apply`、`egocentric-waitlist`、联系销售等提交流程正常（本次后端在其附近新增代码，共用 `_clean_text`、`_record_submission_ip`） |
| REF-REG-003 | 回归 | P1 | IP 历史 | 已执行迁移 SQL | 提交其他表单（如 university research）后，查 `ip_address_history`、`ip_addresses` | 其他提交（如 university research）的 IP 记录仍正常，`ip_address_history` 新增列 / 唯一索引不影响已有写入（`ON CONFLICT DO NOTHING`） |
| REF-REG-004 | 回归 | P1 | 官网其他页面 | 无 | 浏览首页、`/careers`，滚动观察淡入动画，查看页脚 Resources 列和 `/sitemap.xml` | 首页、`/careers` 等的滚动淡入（`Reveal`）、页脚布局、sitemap 其他条目不受影响；页脚 Resources 列多一项后布局正常 |
| REF-REG-005 | 回归 | P1 | 后端启动 | 无 | 在测试环境启动后端服务，调用任意已有接口（如登录、其他表单提交） | 服务正常启动，新增 `from urllib.parse import urlparse` 无冲突；已有接口无回归 |

---

## 8. 变更记录

| 日期 | 说明 |
| --- | --- |
| 2026-10-28 | 初版。基于 `testing` 上三个仓库 PRIS-403 的 v2 提交（后端 `ab96c5e` / 前端 `d2823f8` / 市场站 `8f35fd3`）整理逻辑和用例；v1 的“推荐链接”方案已被替换，不再测试。本次**未实际运行**自动化用例，也未在测试环境手工验证。 |
