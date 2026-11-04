# Admin Orders 订单 Episode CSV 导出：逻辑分析与测试用例

> 分析日期：2026-10-22（UTC+8）  
> 范围：`app-prismax-rp`（Admin 前端）、`app-prismax-rp-backend`（`app_prismax_data_pipeline`、`app_prismax_user_management`）  
> 作者 Aparna Rangamani，分支 `PRIS-388-admin-orders-tab` / `PRIS-388-admin-orders`，已合入各自 `origin/testing`。这次在订单详情页新增 **Download CSV**，可选地从 Biology Lab 的 MCAP 文件里解析供应商任务编号（`BIO-NEW-*`），并把订单详情页的操作按钮移到页面顶部。

| 仓库 | Commit | 时间（作者时区 `-0700` / 北京时间） | Message |
| --- | --- | --- | --- |
| backend | `e64bfc3` | 2026-10-21 19:11 / 10-22 10:11 | PRIS-388: save wip |
| backend | `ae746e5` | 2026-10-21 19:34 / 10-22 10:34 | PRIS-388: improve download csv performance |
| backend | `60eea7a` | 2026-10-21 19:36 / 10-22 10:36 | Merge pull request #86（合入 testing） |
| 前端 | `8c9cb9c` | 2026-10-21 18:11 / 10-22 09:11 | PRIS-388: save wip |
| 前端 | `6fa7fe1` | 2026-10-21 19:35 / 10-22 10:35 | PRIS-388: misc ui/ux improvements |
| 前端 | `97192c3` | 2026-10-21 19:38 / 10-22 10:38 | Merge pull request #91（合入 testing） |

涉及文件：

| 仓库 | 文件 | 改动 |
| --- | --- | --- |
| backend | `app_prismax_data_pipeline/app.py` | 新接口 `POST /data/admin/episodes/supplier-task-ids` |
| backend | `app_prismax_data_pipeline/mcap_task_info_helper.py` | 新文件：按 GCS range 读 MCAP 的 `/task_info`，提取 `BIO-NEW-*` |
| backend | `app_prismax_user_management/order_management/repository.py` | 订单 Episode 列表多返回 `job_name`、`uploaded_at`、`admin_added_at` |
| 前端 | `src/components/Admin/Orders/OrderEpisodeExportModal.js` | 新文件：导出弹窗、分批解析、拼 CSV、下载 |
| 前端 | `src/components/Admin/Orders/OrderAdminDashboard.js` | 加 Download CSV 按钮；操作按钮移到详情页顶部 |
| 前端 | `src/components/Admin/Orders/orderAdminApi.js` | 新增 `getEpisodeSupplierTaskIds` |
| 前端 | `src/components/Admin/Orders/OrderAdminDashboard.module.css` | 按钮和弹窗样式 |

---

## 1. 业务目标

管理员在订单详情页可以把这个订单下的全部可交付 Episode 导出成 CSV，用于对账和给供应商核对。对于供应商 Biology Lab（task 131）的 Episode，CSV 里还要带上供应商自己的任务编号 `BIO-NEW-<n>`。这个编号只存在于原始 MCAP 文件的 `/task_info` topic 里，数据库没有，所以需要在导出时去读文件。

设计取舍：

- 默认导出不读 MCAP，速度快；只有勾选解析选项时才读。
- 读 MCAP 不下载整个文件，只用 GCS range 请求读索引和 `/task_info` 所在的块。
- 解析由前端分批驱动（每批 25 个），后端每批内部用 3 个线程并行读。
- 解析中任何一批失败，整个导出中止，不下载残缺的 CSV。

---

## 2. 前端流程

```text
订单详情页（已加载 Episode 列表）
        │
        ├─ Download CSV 按钮（详情页顶部操作栏）
        │     置灰条件：Episode 加载中 / 加载失败 / 列表为空
        ▼
导出弹窗 OrderEpisodeExportModal
        │
        ├─ 不勾选「Parse MCAP files…」
        │       直接用已加载的 Episode 拼 CSV 并下载
        │
        └─ 勾选（仅当订单里有 task 131 的 Episode 时可勾选）
                按 25 个一批调用 supplier-task-ids
                显示 Parsing MCAP files x / N · about M min remaining
                全部成功 → 拼 CSV 并下载
                任一批报错 → 显示错误，不下载
```

### 2.1 Download CSV 按钮

| 状态 | 按钮文字 | 是否可点 | hover 提示 |
| --- | --- | --- | --- |
| Episode 加载中 | `Loading Episodes…` | 否 | `Episodes are still loading.` |
| Episode 加载失败 | `Download CSV` | 否 | `Episodes could not be loaded. Use Retry in Jobs and Episodes.` |
| 订单下没有 Episode | `Download CSV` | 否 | `No delivery-ready Episodes are attached to this Order yet.` |
| 有 Episode | `Download CSV` | 是 | 无 |

切换订单或关闭详情时，会把导出弹窗一并关掉（`setExportOpen(false)`）。

### 2.2 导出弹窗

- 标题 `Download episode CSV`，副标题是 `订单名 · 订单号`（没有名字则只显示订单号）。
- 摘要行：`<总数> Episodes · <131 的数量> Biology Lab (Task 131) Episodes eligible for MCAP parsing`。
- 复选框 `Parse MCAP files for supplier task IDs (Biology Lab only)`：订单里没有 task 131 的 Episode 时置灰，并提示 `No Biology Lab (Task 131) Episodes in this Order; MCAP parsing is unavailable. Supplier columns will show N/A.`
- 勾选后的提示：`Reads only the /task_info metadata … Estimated time: about N minute(s).`，其中 N = `max(1, ceil(131 的数量 × 0.25 / 60))`。
- 没勾选的提示：`Supplier columns will show N/A for every Episode.`
- 解析中：
  - 进度 `Parsing MCAP files x / N · about M min remaining`，每批返回后更新。
  - M 按已用时间推算每个 Episode 的耗时，至少 1 分钟。
  - 提示 `Keep this tab open until the download starts…`。
  - 注册 `beforeunload`，刷新或关闭标签页会弹浏览器确认。
  - 复选框和 Download 按钮置灰，按钮显示 `Parsing…`。
- 点 `×` 或 `Cancel`：置取消标志并关弹窗；后面的批次不再发，已发出的批次后端仍会跑完。
- 导出成功：下载文件，弹窗关闭，提示 `Episode CSV for <订单号> downloaded.`。
- 解析失败：弹窗内显示错误（后端 `msg` 或 `MCAP parsing failed. No CSV was downloaded.`），可以再次点 Download 重试。

### 2.3 CSV 内容

文件名：`{订单号}{_订单名}_episodes_{yyyymmdd}.csv`。订单名里非 `A-Za-z0-9_-` 的字符替换为 `_`，首尾下划线去掉；日期取 UTC 的 `toISOString`。文件带 UTF-8 BOM，换行 `\r\n`。含 `"`、`,`、换行的单元格用双引号包裹，内部 `"` 双写。

| 列 | 来源 |
| --- | --- |
| `episode_id` | 订单 Episode 列表 |
| `upload_id` | 同上 |
| `task_id` / `task_name` | 同上 |
| `job_id` / `job_name` | 同上；`job_name` 是这次新增返回的 |
| `source` | 同上 |
| `duration_hours` | 同上 |
| `uploaded_at` | `COALESCE(data_uploads.uploaded_at, data_uploads.created_at)`，ISO 字符串 |
| `admin_added_at` | 仅当 `manually_added` 为真时有值，否则为空 |
| `reported_bad` | `true` / `false` |
| `supplier_task_id` | 见下表 |
| `supplier_raw_mcap_metadata` | 见下表 |
| `supplier_parse_status` | 见下表 |

三个供应商列的取值：

| 情况 | `supplier_task_id` | `supplier_raw_mcap_metadata` | `supplier_parse_status` |
| --- | --- | --- | --- |
| Episode 的 `task_id` 不是 131 | `N/A` | `N/A` | `not_applicable` |
| 是 131，但没勾选解析 | `N/A` | `N/A` | `not_requested` |
| 是 131，已解析，但结果里缺这个 id | 空 | `{}` | `error` |
| 后端返回 `not_applicable`（库里 task 与前端不一致） | `N/A` | `N/A` | `not_applicable` |
| 是 131，已解析且有结果 | 编号或空 | `/task_info` 的 JSON 字符串（原样非 JSON 时为原文）；为空则 `{}` | 后端状态 |

CSV 以前端已加载的列表为准，行顺序是接口顺序：`ORDER BY oe.task_id, oe.episode_id`。已被报坏数据的 Episode 也在里面，`reported_bad=true`。

---

## 3. 后端接口 `POST /data/admin/episodes/supplier-task-ids`

### 3.1 入参和校验

- 需要 admin JWT（`_require_admin_jwt`），否则返回该函数给出的错误。
- Body：`{"episode_ids": [int, ...]}`。去重并排序。

| 条件 | 响应 |
| --- | --- |
| 元素不能转成整数（或 `episode_ids` 不是可遍历的列表） | 400 `episode_ids must be integers` |
| 缺失 / 为空 | 400 `episode_ids is required` |
| 去重后超过 25 个 | 400 `at most 25 episode_ids per request` |

### 3.2 处理流程

1. 一次查询 `data_episodes`，左连 `data_uploads`，取 `episode_id`、`COALESCE(e.task_id, u.task_id)`、`raw_bucket`、`raw_mcap_path`。
2. 逐个 id 判断：库里不存在、task 为空、task 不是 131 → `not_applicable`，不读文件。
3. 剩下的提交给 `ThreadPoolExecutor(max_workers=3)`，每个调用 `read_episode_supplier_task_id`。`raw_bucket` 为空时回落到 `DATA_RAW_BUCKET`。
4. 某个 Episode 抛异常，记日志，该项返回 `{supplier_task_id: null, supplier_raw_mcap_metadata: {}, status: "error"}`，不影响同批其他项。
5. 返回 `{"success": true, "data": {"<episode_id>": {supplier_task_id, supplier_raw_mcap_metadata, status}}}`，键是字符串形式的 id。

### 3.3 读 MCAP（`mcap_task_info_helper.py`）

- `GCSRangeReader`：对 GCS blob 的只读、可 seek 类文件对象。块大小 1MB，最多缓存 4 块，单个 Episode 累计下载上限 16MB，超出抛 `ReadLimitExceeded`。
- 用 `mcap` 的 `make_reader` 加 `mcap_ros2` 解码器，只迭代 `/task_info`，取第一条消息的 `data` 字段当 payload。
- `infer_supplier_task_id`：
  - 先尝试 `json.loads`，递归取出所有字符串值；`task_name` 键的值排在最前面。解析 JSON 失败则把整个 payload 当一个字符串。
  - 正则 `(?<![A-Za-z0-9])BIO[-_ ]?NEW[-_ ]?0*(\d+)(?!\d)`（忽略大小写）。分隔符可以是 `-`、`_`、空格或没有；前导 0 去掉；统一输出 `BIO-NEW-<n>`。
  - 前面不能紧跟字母数字，后面不能紧跟数字，所以 `XBIO-NEW-1`、`BIO-NEW-12` 里取 `BIO-NEW-1` 都不命中。
  - 多个不同编号：取第一个，状态 `multiple_codes`；同一编号重复出现按一个算。

状态一览：

| `status` | 含义 | `supplier_task_id` | `supplier_raw_mcap_metadata` |
| --- | --- | --- | --- |
| `ok` | 恰好一个编号 | 编号 | 解析后的 JSON（或原文） |
| `multiple_codes` | 多个不同编号 | 第一个编号 | 同上 |
| `no_match` | 读到 `/task_info` 但没有编号 | `null` | 同上 |
| `no_task_info` | MCAP 里没有 `/task_info` | `null` | `{}` |
| `no_mcap_path` | `raw_mcap_path` 或 bucket 为空 | `null` | `{}` |
| `mcap_file_not_found` | GCS 里没有这个文件 | `null` | `{}` |
| `read_limit_exceeded` | 下载量超过 16MB | `null` | `{}` |
| `error` | 其他异常 | `null` | `{}` |
| `not_applicable` | 不是 task 131 或库里没有 | `null` | `null` |

### 3.4 订单 Episode 列表新增字段

`OrderRepository` 的订单 Episode 列表查询新增 `LEFT JOIN data_uploads u` 和 `LEFT JOIN data_jobs j`，返回：

- `job_name`：Episode 所属 job 的名字，没有 job 为空。
- `uploaded_at`：`COALESCE(u.uploaded_at, u.created_at)`。
- `admin_added_at`：与已有的 `added_at` 同值（`data_order_additional_episodes.added_at`），只对手动添加的 Episode 有值。

两个新增 join 都是 LEFT JOIN，不应改变行数。

---

## 4. 订单详情页布局变化

原来在页面底部的订单操作按钮移到顶部（标题下方，详情网格上方），和 Download CSV 同一行：

| 按钮 | 出现条件 |
| --- | --- |
| Confirmed hourly rate + Approve order | `allowed_actions` 含 `approve`；费率必须大于 0 才可点 |
| Mark delivering | `allowed_actions` 含 `mark_delivering` |
| Add invoice | 状态 `ready_for_invoice` 且没有关联发票 |
| Mark as complete | 状态 `ready_for_invoice` 且关联发票为 `issued` |
| Cancel order | `allowed_actions` 含 `cancel` |

逻辑、条件、回调都没变，只是位置变了。页面底部不再有这排按钮，History 区域直接接在 Jobs and Episodes 之后。

---

## 5. 已知口径和注意点

1. 只有 `task_id = 131`（Biology Lab）的 Episode 会解析 MCAP，前后端各写了一份常量。别的环境 task id 不同，则解析选项不会出现。
2. 库里的 task 取 `COALESCE(e.task_id, u.task_id)`，前端用订单列表里的 `task_id`（来自订单 Episode 的 `oe.task_id`）。两边不一致时后端返回 `not_applicable`，CSV 里显示 `N/A`。
3. 一个 Episode 里有多个不同 `BIO-NEW-*` 时只给第一个，靠 `supplier_parse_status=multiple_codes` 标记，需要人工看 `supplier_raw_mcap_metadata`。
4. 单个 Episode 的读取失败（`error`、`no_task_info` 等）不会中止导出，只在对应行标状态；而接口整体失败（网络、401、500、400）会中止整个导出。
5. 前端取消只是不再发后续批次，后端不能中途取消，已发的批次会继续读完。
6. 估算时间是按 0.25 秒/Episode 的经验值，只作参考；剩余时间是按已用时间动态推算的。
7. `episode_ids` 如果误传成字符串（例如 `"123"`），按字符遍历后会被当成 1、2、3 处理，不会报 400。前端不会这样传，直接调接口时留意。
8. 这次提交没有新增自动化测试，下面的用例都需要手工验证。

---

## 6. 测试数据与环境

- 管理员账号，能打开 Admin → Orders。
- 订单 A：混合 task，既有 task 131（Biology Lab）的 Episode，也有其他 task 的。131 的 Episode 至少 30 个（覆盖超过一批的情况）。订单有名字，名字里带空格和特殊字符，例如 `Bio Lab / Q4 批次`。
- 订单 B：只有非 131 的 Episode。
- 订单 C：没有任何可交付 Episode。
- 订单 A 里需要有：
  - 一个手动添加的 Episode（`data_order_additional_episodes` 有记录），一个非手动的；
  - 一个有 job 的、一个没有 job 的 Episode；
  - 一个被报坏数据的 Episode；
  - `uploaded_at` 为空而 `created_at` 有值的上传（如能构造）。
- 131 的 Episode 的 MCAP 样例，`/task_info` 内容至少覆盖：
  - 只含一个编号：`{"task_name": "BIO-NEW-0012 ..."}`；
  - 分隔符变体：`bio_new 7`、`BIONEW5`；
  - 多个不同编号：`{"task_name": "BIO-NEW-3", "note": "BIO-NEW-9"}`；
  - 同一编号重复出现；
  - 有 `/task_info` 但没有编号；
  - 非 JSON 的纯文本 payload；
  - 内容里含逗号、双引号、换行（验证 CSV 转义）；
  - 没有 `/task_info` topic；
  - `raw_mcap_path` 为空；GCS 中文件不存在；
  - 一个超过 16MB 才能读到 `/task_info` 的文件（如能构造）。
- 抓包工具：浏览器 DevTools Network，看 `supplier-task-ids` 请求次数、批大小、响应。
- 直接测接口时用 admin JWT 和 `curl`。

---

## 7. 测试用例

优先级：P0 必测 / P1 重要 / P2 补充。同样内容的 CSV 见 `PRIS-388_admin_order_episode_csv_export_test_cases.csv`。

| ID | 模块 | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
| --- | --- | --- | --- | --- | --- | --- |
| ORD-CSV-001 | 入口 | P0 | 有 Episode 时可点 | 订单 A | 打开订单 A 详情 | 顶部操作栏有 Download CSV 且可点，点击打开 `Download episode CSV` 弹窗，副标题是订单名和订单号 |
| ORD-CSV-002 | 入口 | P1 | Episode 加载中 | 订单 A，Episode 接口人为延迟 | 打开详情，趁 Episode 未返回观察 | 按钮显示 `Loading Episodes…` 且置灰，hover 提示 `Episodes are still loading.` 返回后恢复为 `Download CSV` |
| ORD-CSV-003 | 入口 | P1 | Episode 加载失败 | Episode 接口返回错误 | 打开订单详情 | 按钮置灰，hover 提示 `Episodes could not be loaded. Use Retry in Jobs and Episodes.` 点 Retry 成功后按钮可点 |
| ORD-CSV-004 | 入口 | P1 | 订单没有 Episode | 订单 C | 打开详情 | 按钮置灰，hover 提示 `No delivery-ready Episodes are attached to this Order yet.` |
| ORD-CSV-005 | 入口 | P2 | 切换订单关闭弹窗 | 订单 A 的导出弹窗已打开 | 在弹窗外关闭详情，或切换到另一个订单 | 弹窗关闭，不残留在新的订单上 |
| ORD-LAYOUT-001 | 布局 | P0 | 操作按钮在顶部 | 各状态的订单：待批准、`production`/`delivering`、`ready_for_invoice` 无发票、`ready_for_invoice` 发票 `issued` | 逐个打开 | 按钮都出现在标题下方、详情网格上方，和 Download CSV 同一行。页面底部不再有这排按钮 |
| ORD-LAYOUT-002 | 布局 | P0 | 批准订单 | 待批准订单 | 费率为空或 0 时看 Approve；填 `85.5` 后点 Approve order | 费率不大于 0 时按钮置灰；填入有效值后可点，批准成功，状态更新 |
| ORD-LAYOUT-003 | 布局 | P1 | 其他状态按钮 | 同上 | 分别点 Mark delivering、Add invoice、Mark as complete、Cancel order | 每个按钮出现的条件与第 4 节一致，行为和改动前相同 |
| ORD-LAYOUT-004 | 布局 | P2 | 样式 | 窄屏、宽屏各看一次 | 观察顶部操作栏 | 按钮不重叠、不溢出；Download CSV 禁用态样式与可用态有区别；键盘 Tab 可聚焦并有焦点样式 |
| ORD-CSV-010 | 导出 | P0 | 默认导出 | 订单 A | 打开弹窗，不勾选解析，点 Download CSV | 立即下载，无 `supplier-task-ids` 请求。弹窗关闭，提示 `Episode CSV for <订单号> downloaded.` |
| ORD-CSV-011 | 导出 | P0 | 文件名 | 订单 A，名字 `Bio Lab / Q4 批次` | 导出 | 文件名形如 `<订单号>_Bio_Lab_Q4_episodes_<yyyymmdd>.csv`：非法字符替换为 `_`，首尾下划线去掉，日期是当天（UTC） |
| ORD-CSV-012 | 导出 | P1 | 订单无名字 | 一个没有名字的订单 | 导出 | 文件名是 `<订单号>_episodes_<yyyymmdd>.csv`，弹窗副标题只有订单号 |
| ORD-CSV-013 | 导出 | P0 | 列和行数 | 订单 A | 用 Excel 和文本编辑器打开 | 表头 14 列，顺序为 `episode_id, upload_id, task_id, task_name, job_id, job_name, source, duration_hours, uploaded_at, admin_added_at, reported_bad, supplier_task_id, supplier_raw_mcap_metadata, supplier_parse_status`。数据行数等于订单 Episode 列表的条数，顺序按 task_id、episode_id |
| ORD-CSV-014 | 导出 | P0 | 供应商列（未解析） | 订单 A 不勾选解析 | 看 131 和非 131 的行 | 非 131：`N/A, N/A, not_applicable`。131：`N/A, N/A, not_requested` |
| ORD-CSV-015 | 导出 | P0 | 新增字段取值 | 订单 A | 对照后台数据看 job、上传时间、手动添加 | 有 job 的行 `job_id`、`job_name` 正确，没有 job 的为空。`uploaded_at` 是 ISO 时间，和库里 `uploaded_at`（为空则 `created_at`）一致。手动添加的 Episode `admin_added_at` 有值，非手动的为空 |
| ORD-CSV-016 | 导出 | P1 | 坏数据标记 | 订单 A 含被报坏数据的 Episode | 看 `reported_bad` | 被报的是 `true`，其余是 `false`，且被报的行仍在文件里 |
| ORD-CSV-017 | 导出 | P1 | 中文和 BOM | 订单名或 task 名含中文 | 用 Excel 打开 | 中文正常显示，不乱码 |
| ORD-CSV-018 | 导出 | P1 | CSV 转义 | 订单名、task 名或 job 名含逗号、双引号 | 导出并解析 | 对应单元格被双引号包裹，内部引号双写，列数不错位 |
| ORD-CSV-019 | 导出 | P0 | 订单无 131 | 订单 B | 打开弹窗 | 摘要显示 0 个 Biology Lab Episode，复选框置灰，提示 `No Biology Lab (Task 131) Episodes in this Order; MCAP parsing is unavailable. Supplier columns will show N/A.` 点 Download 可正常导出，供应商列都是 `N/A, N/A, not_applicable` |
| ORD-CSV-020 | 导出 | P2 | 单数复数文案 | 订单只有 1 个 Episode，其中 1 个是 131 | 看摘要 | `1 Episode`、`1 Biology Lab (Task 131) Episode`，没有多余的 `s` |
| ORD-MCAP-001 | 解析 | P0 | 勾选后正常解析 | 订单 A，131 的 Episode 至少 30 个，MCAP 正常 | 勾选解析，点 Download CSV | 显示 `Parsing MCAP files x / N`，复选框和按钮置灰，按钮显示 `Parsing…`。完成后下载，131 的行有 `supplier_task_id` 和状态，非 131 仍是 `N/A, N/A, not_applicable` |
| ORD-MCAP-002 | 解析 | P0 | 分批大小 | 同上，N=30 | 抓包 | 发出 2 个 POST：第一个 25 个 id，第二个 5 个。进度先到 25 / 30，再到 30 / 30 |
| ORD-MCAP-003 | 解析 | P0 | 编号提取规则 | 准备第 6 节的各种 `/task_info` | 导出后看对应行 | `BIO-NEW-0012` → `BIO-NEW-12`；`bio_new 7` → `BIO-NEW-7`；`BIONEW5` → `BIO-NEW-5`；状态 `ok`。`supplier_raw_mcap_metadata` 是 `/task_info` 的 JSON 字符串 |
| ORD-MCAP-004 | 解析 | P0 | 多个编号 | `task_name: BIO-NEW-3`，另一个字段 `BIO-NEW-9` | 导出 | `supplier_task_id` 是 `BIO-NEW-3`（`task_name` 优先），状态 `multiple_codes` |
| ORD-MCAP-005 | 解析 | P1 | 同一编号重复 | 同一个 payload 多处出现 `BIO-NEW-5` | 导出 | 状态是 `ok`，不是 `multiple_codes` |
| ORD-MCAP-006 | 解析 | P1 | 边界不匹配 | payload 里是 `XBIO-NEW-1`、`BIO-NEW-`（无数字） | 导出 | `supplier_task_id` 为空，状态 `no_match`，metadata 仍是原 JSON |
| ORD-MCAP-007 | 解析 | P1 | 非 JSON payload | `/task_info` 的 `data` 是纯文本，里面有 `BIO-NEW-8` | 导出 | 取到 `BIO-NEW-8`，metadata 列是原文字符串 |
| ORD-MCAP-008 | 解析 | P0 | 单个失败不拖累整批 | 同一批里有：缺 `/task_info` 的、`raw_mcap_path` 为空的、文件不存在的、正常的 | 导出 | 失败的行分别是 `no_task_info`、`no_mcap_path`、`mcap_file_not_found`，`supplier_task_id` 为空，metadata 为 `{}`。正常的行不受影响。导出成功 |
| ORD-MCAP-009 | 解析 | P1 | 读取上限 | 构造 `/task_info` 在 16MB 之后的文件（如能） | 导出 | 该行状态 `read_limit_exceeded`，导出继续 |
| ORD-MCAP-010 | 解析 | P1 | 元数据单元格转义 | `/task_info` 的 JSON 含逗号、双引号、换行 | 导出，用 CSV 解析器读 | `supplier_raw_mcap_metadata` 是完整的一个单元格，行列数不错位 |
| ORD-MCAP-011 | 解析 | P1 | 估算时间 | 131 数量 N 分别为 25、300、1000 | 打开弹窗并勾选 | 估算依次约 1、2、5 分钟（`ceil(N × 0.25 / 60)`，最少 1）。取消勾选后文案变回 `Supplier columns will show N/A…` |
| ORD-MCAP-012 | 解析 | P2 | 剩余时间 | N 较大（如 1000） | 解析过程中观察 | 剩余时间随进度递减，最少显示 1 min，不出现 NaN 或负数 |
| ORD-MCAP-013 | 解析 | P1 | 只解析 131 | 订单 A | 抓包看请求体 | `episode_ids` 里只有 131 的 Episode，不含其他 task 的 |
| ORD-MCAP-014 | 解析 | P2 | 库里 task 与前端不一致 | 构造某个 Episode 前端列表是 131，库里 `COALESCE(e.task_id, u.task_id)` 不是 131（如能） | 导出 | 该行 `N/A, N/A, not_applicable` |
| ORD-ERR-001 | 失败 | P0 | 中途接口失败 | 订单 A，第二批请求被强制返回 500 或断网 | 勾选解析并导出 | 弹窗内出现错误（后端 `msg` 或 `MCAP parsing failed. No CSV was downloaded.`），不下载文件，按钮恢复可点，没有成功提示 |
| ORD-ERR-002 | 失败 | P1 | 失败后重试 | 接着 ORD-ERR-001，恢复网络 | 再点 Download CSV | 从头重新解析，进度从 0 开始，成功后下载，错误提示消失 |
| ORD-ERR-003 | 取消 | P0 | 解析中点 Cancel 或 × | 订单 A，131 数量足够多，解析进行中 | 点 Cancel | 弹窗关闭，不再有后续批次请求，没有文件下载，没有成功提示 |
| ORD-ERR-004 | 取消 | P1 | 刷新或关闭标签页 | 解析进行中 | 刷新页面或关闭标签页 | 浏览器弹出离开确认；确认离开则导出终止。非解析状态下刷新没有这个确认 |
| ORD-ERR-005 | 取消 | P2 | 最后一批返回前取消 | 解析到最后一批 | 在最后一批返回前点 Cancel | 不下载文件，无提示，无报错 |
| ORD-ERR-006 | 失败 | P1 | 登录过期 | admin token 过期 | 勾选解析并导出 | 显示错误提示且不下载，没有页面崩溃 |
| ORD-API-001 | 接口 | P0 | 无权限 | 无 token / 非 admin 的 token | `curl -X POST …/data/admin/episodes/supplier-task-ids` | 返回未认证或无权限错误，不读任何文件 |
| ORD-API-002 | 接口 | P0 | 正常返回 | admin token，传 3 个 131 的 Episode | 请求 | 200，`success=true`，`data` 的键是字符串 id，每项有 `supplier_task_id`、`supplier_raw_mcap_metadata`、`status` |
| ORD-API-003 | 接口 | P0 | 参数校验 | admin token | 分别传：缺 `episode_ids`；`[]`；`["abc"]`；`[1, null]`；26 个不同 id | 依次得到 400：`episode_ids is required`、`episode_ids is required`、`episode_ids must be integers`、`episode_ids must be integers`、`at most 25 episode_ids per request` |
| ORD-API-004 | 接口 | P1 | 去重 | 同一个 id 传 30 次 | 请求 | 去重后只算 1 个，不触发 25 上限，响应里只有 1 项 |
| ORD-API-005 | 接口 | P0 | 非 131 和不存在的 id | 传一个非 131 的 id 和一个不存在的 id | 请求 | 两项都是 `status=not_applicable`，`supplier_task_id` 和 metadata 为 `null`，且没有对应的 GCS 读取 |
| ORD-API-006 | 接口 | P1 | 混合批次 | 一批里有 131 正常、131 无文件、非 131、不存在 | 请求 | 每项状态各自独立，整体 200 |
| ORD-API-007 | 接口 | P1 | `raw_bucket` 回落 | 一个 131 的 Episode `raw_bucket` 为空 | 请求 | 使用 `DATA_RAW_BUCKET` 读取，不是 `no_mcap_path` |
| ORD-API-008 | 接口 | P1 | 单项异常隔离 | 构造某项读取抛异常（如权限错误） | 请求 | 该项 `status=error`，metadata `{}`，其他项正常，日志里有 `Supplier task ID read failed for episode …` |
| ORD-API-009 | 接口 | P1 | 只读索引和 `/task_info` 所在块 | 一个较大的 MCAP | 请求，观察 GCS 请求或耗时 | 只有 range 请求，累计下载不超过 16MB，不是整文件下载 |
| ORD-API-010 | 接口 | P2 | 并发和时延 | 一批 25 个 131 的 Episode | 请求并计时 | 3 个线程并行读，整批在合理时间内完成（和前端 0.25 秒/个的估算量级一致），不出现超时 |
| ORD-API-011 | 接口 | P2 | 字符串误传 | admin token | 传 `{"episode_ids": "123"}` | 目前会按字符当成 1、2、3 处理，不返回 400。记录该行为，不作为通过 / 失败判据 |
| ORD-LIST-001 | 回归 | P0 | 行数不变 | 订单 A | 对比这次改动前后（或对比 Jobs and Episodes 面板计数）的 Episode 数 | 数量一致，没有重复行（新增的两个 join 不放大行数）。详情页 Jobs and Episodes 面板显示正常 |
| ORD-LIST-002 | 回归 | P0 | 新字段 | 订单 A | 查看订单 Episode 接口返回 | 每项包含 `job_name`、`uploaded_at`、`admin_added_at`；手动添加的 `admin_added_at` 等于 `added_at`；非手动的两个都是 `null` |
| ORD-LIST-003 | 回归 | P1 | 无 job / 无上传时间 | 无 job 的 Episode；`uploaded_at` 为空的上传 | 看返回 | `job_id`、`job_name` 为 `null`；`uploaded_at` 回落到 `created_at` |
| ORD-LIST-004 | 回归 | P1 | 导出后再改订单 | 订单 A 在 production 状态 | 导出后添加或移除一个 Episode，再导出 | 第二次的 CSV 反映最新的 Episode 列表 |
| ORD-LIST-005 | 回归 | P2 | 列表性能 | 数千个 Episode 的订单 | 打开订单详情 | Episode 列表加载时间没有明显变慢 |
