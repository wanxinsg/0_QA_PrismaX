# My Data 列表性能与质量分口径：逻辑分析与测试用例

> 分析日期：2026-10-20（UTC+8）  
> 范围：`app-prismax-rp-backend`、`prismax-marketing-rp`  
> 作者 lanmanc，已在各自 `origin/testing`。公开目录浏览的质量分查询这次没有改。变的是 My Data 列表、My Data 摘要里的拒绝计数，以及 Hex 查 Episode、筛选、排序和元数据汇总。

| 仓库 | Commit | 时间（作者时区 / 北京时间） | Message |
| --- | --- | --- | --- |
| backend | `ef0768f` | 2026-10-19 15:35 `-0400` / 10-20 03:35 | Speed up My Data pagination and rejection counts |
| backend | `11daa3f` | 2026-10-19 23:53 `-0400` / 10-20 11:53 | Unify My Data and Hex quality scores on final upload score |
| 营销站 | `8021c73` | 2026-10-19 15:35 `-0400` / 10-20 03:35 | Show My Data pages promptly and prevent duplicate catalog requests |

---

## 1. 业务目标

When paging through My Data, do not scan the latest QA session for every row. The rejected-episode count in the summary must not use a per-row correlated subquery. The page should be browsable as soon as the Episode list returns, without waiting for the filter summary or the membership API.

The quality score is read uniformly from the final score on the upload, `data_uploads.qa_score`. The My Data table, sorting by quality, and Hex filtering, sorting and metadata aggregation all use this value. The latest `data_qa_sessions.review_result.upload_score` no longer participates in any of these displays.

---

## 2. 质量分

```text
data_uploads.qa_score
        │
        ▼
ROUND(qa_score)::int
        │
        ├─ My Data 列表的 Quality 列，以及 sort=quality
        ├─ Hex 按质量筛选、按质量排序、按 id 取 Episode
        └─ Hex / Episode metadata 的平均、最小、最大分
```

`qa_score` 是最多两位小数的数。`ROUND` 后再转成整数。库里的核对样例：

| `qa_score` | 最新 session 的 `upload_score` | 显示和筛选用的分 |
| --- | --- | --- |
| 87.5 | 99 | 88 |
| 80.4 | 99 | 80 |
| NULL | 没有可用的最终分 | 空 |
| 0 | 99 | 0 |
| 70 | 没有 session，或 session 分不同 | 70 |

空分不进入平均值。样例 88、80、空、0、70 的平均值是 59.5，最小是 0，最大是 88。质量区间筛选包含两端：`min_quality=80` 且 `max_quality=88` 命中 88 和 80，不命中 70、0 和空分。

My Data 表格没有分时显示 `—`。Hex 推荐卡片在分是有限数时显示 `Q <分>`。

同一条 Episode，My Data 的 Quality 和 Hex 返回的 `quality_score` 应相同。

---

## 3. 列表和摘要

`ef0768f` 把 Episode 列表改成先分页，再只给这一页补拒绝标记。当时按质量排序仍要在分页前连接最新 QA session，其它排序只连接当前页。

`11daa3f` 把质量分改成上传表上的列之后，这条连接去掉了。按 Quality 排序和其他列一样，直接用 `ROUND(u.qa_score)::int`，分页前后的顺序一致。

摘要 `get_my_data_summary` 的 `rejected_episodes` 改为：可访问 Episode 的 id 落在「这条 Episode 属于对应订单来源，并且有坏数据报告」的集合里。计数口径仍是当前用户能看到的、被订单报告为坏数据的 Episode，只是不再对每一行做一次 `EXISTS`。

列表筛选、搜索、来源和任务条件不变。总条数仍是过滤后的 `COUNT(*) OVER()`。

---

## 4. 营销站请求

My Data 工作区把「目录还在加载」收成 Episode 请求本身。摘要、会员或配额还在转时，表格可以出来。

| 区域 | 加载中 |
| --- | --- |
| Episode 表 | 只看 Episode 请求。`aria-busy` 在行已经渲染后是 `false` |
| 左侧筛选 | 只看摘要请求。摘要未回时是骨架，`aria-busy` 为 `true` |
| 摘要失败 | 摘要结束后才显示 `Couldn't refresh filters.` 和重试。不把已经打开的表格清掉 |

请求行为：

- 父组件重复渲染不取消、也不重发正在进行的 Episode 请求。摘要和当前会员请求同样不因这次渲染多打一次。
- 从订单任务深链进来时，第一页带上 `source_ids` 和 `task_id`。慢返回的旧摘要不能把这个任务筛选清掉，也不能因此再要一页。
- 摘要已经对上当前 token、来源和机器人之后，如果任务不在摘要里，才清空任务并把页码设回 1。
- 翻到下一页各打一次，`page` 递增，`page_size` 不变。回到已经缓存的页不再请求。
- 在后面的页上改排序、任务或每页条数，只请求第 1 页。点 Quality 或其他排序也会先回到第 1 页；同一列再点一次只切换 asc/desc。
- **All episodes** 清空任务并回到第 1 页。
- Episode 请求失败先自动再试一次。仍然失败就显示 `Temporary failure`，父组件再渲染不会继续打。
- 从 Browse 回到 My Data 时清空筛选缓存，筛选重置，并刷新一次。连续两次相同的返回选择也各刷新一次，不沿用返回前的页码和任务。

---

## 5. 已知口径

1. 质量分看上传最终分，不看某一轮 QA session 里的 `upload_score`。session 分更高或更低都不改变 My Data 和 Hex 的显示。
2. 87.5 显示 88，80.4 显示 80。空分显示 `—`，排序时按 `NULLS LAST`。
3. 0 分是有效分，会进入平均值、最小值，也会被「至少 0 分」的筛选命中。
4. 拒绝计数和拒绝标记仍然来自 `data_order_reported_episodes`，只是查询形状变了。一条 Episode 是否显示为拒绝，应和改前一致。
5. 表格可以先于左侧筛选出现。筛选骨架消失不要求表格重新请求。
6. 公开目录页的质量分不在这次提交里，回归时分开看。

---

## 6. 测试数据与环境

- 同一账号能进营销站 My Data，并且能用 Hex。
- 准备同一个上传下的多条 `DERIVED_READY` Episode，覆盖第 2 节的五种 `qa_score`。其中至少一条的最新 QA session `upload_score` 是 99，而 `qa_score` 不是 99。
- 准备超过两页的可访问 Episode。默认页大小按环境实际值；营销站单测用的是 10。再准备一个订单来源深链，例如 `source_ids=ORD-23`、`task_id=131`，以及另一个订单任务 `ORD-24` / `132`。
- 一条已被该订单报告为坏数据的 Episode，它要出现在这个用户的 My Data 里。另准备一条没有坏数据报告的对照。
- 浏览器：桌面 Chrome。把摘要接口延迟，便于看表格是否先出来。抓包看 My Data episodes、summary，以及 Hex 的 Episode 查询。

---

## 7. 测试用例

优先级：P0 必测 / P1 重要 / P2 补充。

| ID | 模块 | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
| --- | --- | --- | --- | --- | --- | --- |
| MYD-SCORE-001 | 质量分 | P0 | 列表用最终上传分 | 五条 Episode 的 `qa_score` 分别为 87.5、80.4、NULL、0、70。前四条最新 session 的 `upload_score` 都是 99 | 打开 My Data，找到这五行的 Quality | 依次显示 88、80、`—`、0、70。不显示 99 |
| MYD-SCORE-002 | 质量分 | P0 | 按质量排序 | 同上，当前不在第 1 页 | 点 Quality | 回到第 1 页。降序时 88 在 80 前，0 和 70 在它们后面，空分在最后。再点一次变为升序，空分仍在最后 |
| MYD-SCORE-003 | 质量分 | P0 | Hex 与 My Data 一致 | 同上五条，Hex 可以按 id 取回 | 在 Hex 取这五个 id；再用质量 80 到 88 筛选并计数 | 返回分是 88、80、空、0、70。筛选结果只有 88 和 80 那两条，计数是 2。顺序在同一质量规则下，上传时间更新的在前 |
| MYD-SCORE-004 | 质量分 | P1 | 元数据汇总忽略空分 | Hex 或 Episode metadata 汇总这五条 | 看平均、最小、最大 | 平均 59.5，最小 0，最大 88。空分不把平均拉空，也不变成 99 |
| MYD-SCORE-005 | 质量分 | P1 | 没有 session 仍显示上传分 | `qa_score` 为 70，没有任何 `data_qa_sessions` | 打开 My Data 和 Hex | 两边都是 70 |
| MYD-SCORE-006 | 质量分 | P2 | 边界四舍五入 | 另准备 `qa_score` 为 80.5 和 80.49 的两条 | 看 Quality | 80.5 显示 81，80.49 显示 80 |
| MYD-LIST-001 | 列表 | P0 | 拒绝标记和拒绝计数 | 用户可见 Episode 里有一条属于某订单且被报告为坏数据，另一条没有 | 打开 My Data 摘要和这两行 | 坏数据那条仍标为拒绝，另一条不是。摘要 `rejected_episodes` 只计入当前可见范围内的坏数据 Episode，条数与逐条标记一致 |
| MYD-LIST-002 | 列表 | P0 | 筛选总数稳定 | 任务、机器人、搜索各选一个能命中多页的条件 | 看第 1 页总数，翻到第 2 页，再改回第 1 页 | 总条数不变。第 2 页行不重复第 1 页。搜索和任务条件保持 |
| MYD-LIST-003 | 列表 | P1 | 页大小和偏移 | 至少 25 条可访问 Episode | 把每页改为 20，翻到下一页 | 第 1 页 20 条。下一页从第 21 条接上，请求的 `page` 为 2、`page_size` 为 20 |
| MYD-UI-001 | 营销站 | P0 | 表格先于摘要 | 从订单任务进入 My Data，摘要接口人为延迟。来源是 `ORD-23`，任务是 `131` | 列表返回后、摘要返回前看表格和左侧 | 表格已有该来源的行，表区域 `aria-busy` 为 `false`。左侧仍是骨架，`aria-busy` 为 `true`。Episode 请求只有 1 次，且带 `source_ids=ORD-23`、`task_id=131`。summary 和 current 也各 1 次 |
| MYD-UI-002 | 营销站 | P0 | 慢摘要不清深链 | 同上，摘要仍未返回时，用户改到 `ORD-24` / 任务 `132`；随后旧摘要才返回，且里面没有任务 132 | 看最后一次 Episode 请求和筛选 | 最后一次请求仍是 `ORD-24` 和 `task_id=132`。旧摘要不把任务清掉，也不多打一页。Episode 请求一共两次 |
| MYD-UI-003 | 营销站 | P0 | 父组件重渲染不重复请求 | 列表请求尚未返回 | 触发父页面重渲染，等列表返回 | Episode 请求仍是 1 次，不中止重发。返回后表格行数与这一次响应一致 |
| MYD-UI-004 | 营销站 | P0 | 翻页与缓存 | 至少三页，每页 10 条 | 连续点下一页到第 3 页，再回到第 2 页和第 1 页 | 发出的 `page` 依次是 1、2、3。回到已看过的页不再发 Episode 请求，行内容仍是该页的数据 |
| MYD-UI-005 | 营销站 | P1 | 后页改条件只要第 1 页 | 停在第 3 页 | 依次改排序、每页条数、任务 | 每一次只新增一条 `page=1` 的请求。改每页为 20 时表格变为 20 行。改任务时带上新的 `task_id` |
| MYD-UI-006 | 营销站 | P1 | 失败只再试一次 | Episode 接口连续失败 | 打开 My Data，等错误出现后再让父组件渲染一次 | 请求共 2 次。页面出现 `Temporary failure`。额外渲染不再请求 |
| MYD-UI-007 | 营销站 | P1 | 从 Browse 返回刷新一次 | My Data 正停在后面的页，并且选了任务。从 Browse 带着选择回到 My Data；再用同一个选择返回一次 | 看筛选和新增请求 | 每次返回都清空任务、来源和页码，并各刷新一次。不先用返回前的旧筛选打一页 |
| MYD-UI-008 | 营销站 | P1 | All episodes 回到第 1 页 | 选中某个任务，停在第 2 页 | 点 **All episodes** | 任务清空，请求第 1 页。按钮处于当前筛选状态 |
| MYD-UI-009 | 营销站 | P2 | 摘要失败不影响表格 | 摘要接口返回错误，Episode 接口成功 | 打开 My Data | 表格仍可翻页和打开行。左侧显示 `Couldn't refresh filters.` 和重试。点重试只再要摘要 |
| MYD-UI-010 | 营销站 | P2 | 摘要确认任务已消失 | 当前任务筛选在新的摘要里已经不存在，且这次摘要的 token、来源、机器人与当前筛选一致 | 等摘要返回 | 任务被清空，页码回到 1，并按清空后的条件再要一页。加载中的摘要不会提前清空 |
