# PRIS-426 Upload Dashboard 全面重构：分页 / 搜索 / 无限滚动 / 移动端 / 性能优化

> 分析日期：2026-12-10（UTC+8）  
> 范围：`app-prismax-rp`、`app-prismax-rp-backend`，均在 `origin/testing`  
> 起始 commit（含）→ 最新 commit：
> - frontend：`3586b209` → `19f60d32`（共5个 Aparna commits）
> - backend：`45e907e7` → `e678d2c8`（共3个 Aparna commits）
> 作者：Aparna Rangamani

---

## 1. Commit 清单

### 1.1 app-prismax-rp（前端）

| Commit | 说明 | 主要内容 |
|---|---|---|
| `3586b209` | PRIS-426: implement infinite scroll for episodes drawer | useEpisodePager hook；Upload/Job 抽屉无限滚动基础 |
| `2f069818` | PRIS-426: implement feature improvements; save wip | 搜索、分页、过滤器组件；ID格式 UPL/JOB；机器去重 |
| `bccc4a43` | PRIS-426: make further improvements to vla dashboard | 移动端全屏抽屉；Job 抽屉搜索+过滤重构；episode key 搜索 |
| `5e21d817` | PRIS-426: tweak 1m to be default time range for admin dataset stats | Admin dataset stats 默认时间范围改为 1m |
| `19f60d32` | PRIS-426: mobile responsiveness touchups | 移动端细节优化 |

### 1.2 app-prismax-rp-backend（后端）

| Commit | 说明 | 主要内容 |
|---|---|---|
| `45e907e7` | PRIS-426: improve dashboard performance; add episode infinite scroll support | episodes 分页新端点；dashboard SQL 聚合优化 |
| `a4ac0ddd` | PRIS-426: make feature improvements for vla dashboard apis | 上传历史/Job列表搜索参数；机器去重；episode 搜索；job_id 字段 |
| `e678d2c8` | PRIS-426: improve memory performance for datasets stats | Dataset stats 全 SQL 聚合（告别全量内存计算） |

---

## 2. 变更文件清单

### 2.1 前端（app-prismax-rp）

| 文件 | 状态 | 说明 |
|---|---|---|
| `useEpisodePager.js` | **新增** | 游标分页 + IntersectionObserver 无限滚动 Hook |
| `useEpisodePager.test.js` | **新增** | Hook 单元测试 |
| `useDebouncedValue.js` | **新增** | 300ms 防抖 Hook |
| `useIsNarrow.js` | **新增** | `matchMedia (max-width: 480px)` 响应式 Hook |
| `dashboardIds.js` | **新增** | ID 解析工具：`parsePrefixedId`, `parseEpisodeOrUploadId`, `machineOptions`（机器去重标签） |
| `FilterDropdown.js / .module.css` | **新增** | 自定义可访问性下拉菜单组件（Task / Job / Stage 过滤器复用） |
| `Pagination.js / .module.css` | **新增** | `← 1 … 4 5 6 … n →` 跳页分页组件 |
| `TableFilters.js / .module.css` | **新增** | `FiltersButton`（带活跃计数）+ `FilterPanel`（含 Clear）+ `FilterCheckbox` |
| `dashboardSearch.test.js` | **新增** | 搜索、分页、移动端 Job 抽屉集成测试 |
| `UploadDashboard.js` | 修改 | 上传历史搜索/过滤；EpisodeDrawer 无限滚动+搜索；移动端布局重构 |
| `UploadDashboard.module.css` | 修改 | 移动端全屏抽屉样式；sticky 标题+控件 |
| `AssignedJobsSection.js` | 修改 | Job 列表搜索/过滤/分页；移动端 Filters 折叠 |
| `AssignedJobsSection.module.css` | 修改 | loading 变暗样式；移动端全屏 Job 抽屉；stage counts 3列网格 |
| `Jobs/JobDetailDrawer.js` | 修改 | episode 搜索（ID/key/task/日期范围）；移动端3个task chip + Show下拉 |

### 2.2 后端（app-prismax-rp-backend）

| 文件 | 状态 | 说明 |
|---|---|---|
| `app.py` | 修改 | 新增4个episodes端点；上传历史搜索；Job列表分页搜索；episode搜索；机器去重；dataset stats SQL聚合 |
| `jobs_helper.py` | 修改 | `_sql_in_list` → `sql_in_list`（公开化）；新增 `like_contains_pattern` |
| `test_operator_dashboard_performance.py` | 修改 | 新增搜索/选项/机器去重测试 |
| `test_admin_dataset_stats.py` | **新增** | Dataset stats SQL 聚合与旧内存计算一致性测试 |

---

## 3. 逻辑分析

### 3.1 前端基础工具层（新增 Hooks & 工具）

| 文件 | 作用 |
|---|---|
| `useEpisodePager` | 游标分页 + IntersectionObserver 无限滚动；URL 变更时自动重置列表并丢弃旧响应 |
| `useDebouncedValue` | 搜索框 300ms 防抖，避免每键触发请求 |
| `useIsNarrow` | 检测 ≤480px 视口，驱动移动端布局切换 |
| `dashboardIds` | ID 解析工具：`UPL-512` / `EP-123` / 纯数字 / MCAP key 统一解析；机器去重标签生成 |
| `FilterDropdown` | 通用自定义下拉组件，复用于 Task / Job / Stage / Machine 过滤 |
| `Pagination` | `← 1 … 4 5 6 … n →` 分页组件，页码组钉在右侧不随表格横向滚动 |
| `TableFilters` | `FiltersButton`（活跃计数角标）+ `FilterPanel`（含 Clear）+ `FilterCheckbox` |

---

### 3.2 上传历史表格（UploadDashboard）

#### 搜索 & 过滤
| 过滤项 | 控件 | 说明 |
|---|---|---|
| Upload ID | 文本输入 | `UPL-512` 或纯 `512`；精确匹配，忽略 duration 时间范围限制 |
| Job | FilterDropdown | `JOB-70` 或从后端返回的 `jobs` 数组选择 |
| Task | FilterDropdown | 从后端返回的 `tasks` 数组选择（原自由文本框→下拉） |
| Machine | FilterDropdown | 同名机器显示序列号后6位区分；`machineOptions()` 处理 |
| Has rejected | FilterCheckbox | 过滤出含 failed episodes 的 upload |
| 过滤器入口 | FiltersButton | 折叠所有过滤项；按钮上显示活跃过滤数；Clear 重置全部 |

- 搜索框防抖 300ms，页面重置为第1页
- 请求竞态保护：`uploadsRequestRef` 计数器，旧响应不写入

#### ID 格式变更
- 表格 Upload ID 列：`512` → `UPL-512`
- 每行新增 Job 徽章：`JOB-70`（蓝色 monospace 徽章）

#### 加载态变更
- 翻页/搜索刷新时：表体 `opacity: 0.45`，`pointer-events: none`（变暗），不插入 "Loading…" 行

#### 分页
- `← 1 … 4 5 6 … n →`，支持跳页
- 后端响应新增 `pagination: { page, page_size, total, total_pages }`
- 任务/Job 选项由后端 `tasks` / `jobs` 数组填充

#### 机器去重
- 后端：同一 `serial_number + manufacture + product_name` 聚合为一行（`GROUP BY` 而非 `DISTINCT`）
- 前端：`machineOptions()` 对同名机器加 `…{serial后6位}` 区分

---

### 3.3 Upload Episode 抽屉

#### 变更汇总
| 项目 | 变更前 | 变更后 |
|---|---|---|
| 数据来源 | `upload.episodes`（上传列表嵌入） | `useEpisodePager` 分页拉取 |
| 标题格式 | `512 · Task` | `UPL-512 · Task` |
| Meta 信息 | 无 Job 信息 | 新增 `JOB-{id}`（若有） |
| 搜索 | 无 | 搜索框：`EP-123` 或 MCAP 文件名 |
| 过滤 | 3个chip（All/Accepted/Rejected） | 保留，但搜索框独立于过滤 |
| 移动端布局 | 底部弹出（85vh） | 全屏，标题 sticky 顶部 |

#### 搜索请求参数
```
?episode_id=123       EP-123 → 精确匹配 episode_id 或 episode_key
?file=abc             MCAP 文件名 ILIKE 模糊匹配（后缀自动加 %）
```

---

### 3.4 Job 列表（AssignedJobsSection）

#### 搜索 & 过滤
| 过滤项 | 控件 | 说明 |
|---|---|---|
| Job ID / Name | 文本输入 | `JOB-70` 或纯 `70` → 精确 job_id；其他文字 → job_name 模糊匹配 |
| Task | FilterDropdown | 从后端 `task_options` 数组选择 |
| Status | FilterDropdown | In progress / Complete |
| 过滤器入口 | FiltersButton | 折叠所有过滤项，角标计数 |

- 请求竞态保护：`jobsRequestRef` 计数器
- 后端过滤在 `_jobs_fetch` 完成后做内存过滤（因 completion 状态依赖计算小时数）

#### 分页
- `Pagination` 组件同上传历史
- `page_size=10`，后端返回 `pagination` 和 `task_options`

---

### 3.5 Job Episode 抽屉（JobDetailDrawer）

#### 双端点加载
```
① GET /jobs/<id>/episodes/summary  → { total, stage_counts }  （打开时一次性请求）
② GET /jobs/<id>/episodes?...      → 分页 episodes           （useEpisodePager）
```

#### 搜索 & 过滤
| 参数 | 输入方式 | 说明 |
|---|---|---|
| `episode_id` | 搜索框 `EP-123` | 精确匹配 episode_id 或 episode_key |
| `upload_id` | 搜索框 `UPL-45` | 精确匹配 upload_id |
| `id` (any) | 搜索框纯数字 | episode_id 或 upload_id 或 episode_key 三路匹配 |
| `key` | 搜索框非数字文本 | MCAP 文件名模糊匹配（ILIKE） |
| `task_id` | FilterDropdown（task） | 从 job.tasks 列表选择 |
| `uploaded_from` / `uploaded_to` | date input | uploaded_at 日期范围（包含 to 当天） |
| `stage` | stage chip / Show 下拉（移动端） | qc / initial / rejected / qa_rejected / customer_accepted / customer_rejected |

#### Episode 行新增字段
- 显示 `upload_id`：`64.7s · 2026-12-09 · UPL-5649`
- `episode_key`（MCAP文件名，无扩展名）

#### 移动端适配（`useIsNarrow`）
| 项目 | Desktop | Mobile (≤480px) |
|---|---|---|
| Task chips | 6个 | 3个（+ "more" 按钮） |
| Stage 过滤 | 7个 chip | `Show` 下拉（FilterDropdown） |
| 搜索+过滤 | 始终展示 | 折叠在 `Filters` 按钮后 |
| Stage counts | 水平行 | 3列紧凑网格，数字在标签上方 |
| 抽屉样式 | 右侧面板 | 全屏，顶部 48px sticky bar + sticky controls |
| Episode 标题 | 自然换行 | 单行截断（展开后 `overflow-wrap: anywhere`） |

---

### 3.6 新增 / 重构后端 API

#### 上传 Episodes 分页（已有，含搜索扩展）
```
GET /data/(admin/)operator-dashboard/uploads/<upload_id>/episodes
  ?filter=all|accepted|rejected
  &episode_id=<int>    精确匹配 episode_id 或 episode_key
  &file=<str>          MCAP 文件名 ILIKE
  &limit=1-100  &cursor=<episode_id>
```
- 排序：`episode_id ASC`；响应：`{ success, data, next_cursor }`

#### Job Episodes 分页（已有，含搜索扩展）
```
GET /data/(admin/)jobs/<job_id>/episodes
  ?stage=qc|initial|rejected|qa_rejected|customer_accepted|customer_rejected
  &episode_id=<int>    精确匹配 episode_id 或 episode_key
  &upload_id=<int>     精确匹配 upload_id
  &id=<int>            三路匹配（episode_id / upload_id / episode_key）
  &key=<str>           MCAP 文件名 ILIKE
  &task_id=<int>
  &uploaded_from=YYYY-MM-DD  &uploaded_to=YYYY-MM-DD（包含当天）
  &limit=1-100  &cursor=<episode_id>
```
- 排序：`episode_id DESC`；响应含 `episode_key` 字段

#### Job Episodes 汇总（新）
```
GET /data/(admin/)jobs/<job_id>/episodes/summary
→ { success, data: { total, stage_counts: {qc, initial, rejected, qa_rejected, customer_accepted, customer_rejected} } }
```

#### 上传历史新搜索参数
```
GET /data/(admin/)operator-dashboard/uploads
  ?upload_id=<int>      精确，忽略 duration
  &job_id=<int>
  &task_id=<int>
  &has_rejected=1
  &machine_id=<str>     含机器去重：同 serial/manufacture/name 视为同一台
```
响应新增：`tasks`、`jobs`、`machines`（含 `serial_number`）数组，`pagination`

#### Job 列表新分页/搜索参数
```
GET /data/(admin/)jobs
  ?page=<int>  &page_size=1-50
  &job_id=<int>
  &job_name=<str>    模糊匹配（lower contains）
  &task_id=<int>
  &status=in_progress|complete
```
响应新增：`task_options`、`pagination`

#### `_EPISODE_KEY_SQL`（后端公共表达式）
```sql
COALESCE(NULLIF(REGEXP_REPLACE(SUBSTRING(e.raw_mcap_path FROM '[^/]*$'), '[.][^.]*$', ''), ''),
         CAST(e.episode_id AS TEXT))
```
提取 MCAP 文件名（无扩展名）用于搜索和响应字段。

#### 机器去重 SQL
```sql
SELECT MIN(m.machine_id) AS machine_id, m.product_name, m.serial_number
FROM data_uploads u
JOIN data_machines m ON m.machine_id = u.machine_id
WHERE u.user_id = :uid
GROUP BY m.manufacture, m.product_name, m.serial_number,
         CASE WHEN NULLIF(m.serial_number, '') IS NULL THEN m.machine_id END
```
- 有 serial_number 的同款机器合并为一条；无 serial 的按 machine_id 保留各自一条

#### `JOB_STAGE_SQL`（`jobs_helper.py`）
SQL CASE 表达式镜像 Python `stage_for_episode()`，使 stage 过滤与计数全在 DB 完成。

#### Dataset Stats 性能优化（`e678d2c8`）
- 变更前：`episode_query` 拉取所有 episode 行到 Python，内存计算 histogram、failure counts
- 变更后：3 条 SQL 聚合查询（`summary_query` / `histogram_query` / `failure_query`）
- `_dataset_stats_failure_label_sql()` 将 failure label 判断逻辑下推到 SQL CASE 表达式
- 新增 `test_admin_dataset_stats.py` 验证 SQL 结果与旧内存计算一致

---

## 4. E2E 测试用例

> 共 42 条。P0 = 阻断上线，P1 = 重要功能，P2 = 增强/边界

---

### 4.1 上传历史表格

| ID | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
|---|---|---|---|---|---|
| UH-01 | P0 | 上传列表默认加载，无过滤条件 | 操作员已登录，有多条 uploads | 打开 Upload Dashboard | ① 显示变暗动画（非 "Loading…" 行）<br>② 加载完成后表体恢复正常<br>③ Upload ID 列显示 `UPL-512` 格式<br>④ 有关联 job 的行显示 `JOB-70` 蓝色徽章<br>⑤ 分页组件显示 `← 1 … n →` |
| UH-02 | P0 | 分页跳转：点击中间页码 | 总页数 > 7 | 点击第5页 | ① 显示 `← 1 … 4 5 6 … n →`<br>② 页码组在表格右侧固定，不随横向滚动<br>③ 请求 `?page=5` |
| UH-03 | P0 | 搜索 Upload ID：输入 `UPL-512` | 有 upload_id=512 的记录 | 1. 点击 Filters<br>2. 输入 `UPL-512`<br>3. 等待防抖 300ms | ① 请求 `?upload_id=512`<br>② 仅显示该条记录<br>③ 忽略当前 duration 时间范围<br>④ Filters 按钮上显示计数 `1` |
| UH-04 | P1 | 搜索 Upload ID：输入纯数字 `512` | 同 UH-03 | 输入 `512` | 结果与 UH-03 相同（`parsePrefixedId` 识别） |
| UH-05 | P1 | 搜索 Job：从 Job 下拉选择 `JOB-70` | Upload 与 job_id=70 关联 | 从 Job FilterDropdown 选择对应项 | ① 请求 `?job_id=70`<br>② 仅显示属于该 job 的 uploads<br>③ 时间范围过滤保持生效 |
| UH-06 | P1 | 搜索 Task：Task 下拉改为 "Fold" | 有 task_id=11 的 uploads | 从 Task FilterDropdown 选择 Fold | ① 请求 `?task_id=11`（下拉，非自由文本）<br>② 仅显示该 task 的 uploads |
| UH-07 | P1 | 过滤 Has Rejected：勾选 checkbox | 部分 uploads 含 failed episodes | 勾选 Has Rejected | ① 请求 `?has_rejected=1`<br>② 仅显示含 failed episodes 的 uploads |
| UH-08 | P0 | Machine 去重：同名机器区分显示 | 两台名为 "YAM" 的机器有不同 serial | 打开 Machine 下拉 | ① 显示 `YAM · …4F2A9C` 和 `YAM · …8B3D12`（serial 后6位）<br>② 同一物理机（相同 serial/name/manufacture）仅显示一条 |
| UH-09 | P0 | Clear 重置所有过滤（含 Machine） | 已设置多个过滤条件包括 machine | 点击 Clear | ① upload_id/job/task/machine/has_rejected 全部清空<br>② 请求回到无参数默认态<br>③ Filters 计数角标消失 |
| UH-10 | P1 | 加载态：翻页时表体变暗 | 已在第1页 | 点击第2页 | ① 当前行变暗（opacity 0.45）<br>② 不出现额外 "Loading…" 行<br>③ 加载完成后恢复 |
| UH-11 | P0 | Upload 响应不再包含 episodes 数组 | — | 抓包 `/data/operator-dashboard/uploads` 响应 | ① 无 `episodes` 字段<br>② 有 `episode_summary`、`total_hrs`、`job_id` 字段<br>③ 有 `tasks`、`jobs`、`machines`（含 `serial_number`）、`pagination` 字段 |

---

### 4.2 Upload Episode 抽屉

| ID | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
|---|---|---|---|---|---|
| UE-01 | P0 | 打开抽屉：标题格式 + UPL/JOB 标识 | Upload 有关联 job | 点击 upload 行打开抽屉 | ① 标题显示 `UPL-512 · Task name`<br>② Meta 信息中显示 `JOB-70`<br>③ 首页50条 episodes 通过 useEpisodePager 加载 |
| UE-02 | P0 | 搜索 episode：输入 `EP-123` | Upload 有 episode_id=123 | 在搜索框输入 `EP-123` | ① 请求 `?episode_id=123`<br>② 仅显示该 episode |
| UE-03 | P1 | 搜索 episode：输入 MCAP 文件名 | Upload 有已知 MCAP 文件名 | 输入部分文件名 | ① 请求 `?file=<文件名>`（ILIKE 匹配）<br>② 仅显示匹配的 episodes |
| UE-04 | P0 | 过滤"已接受"切换 | Upload 同时有 accepted 和 failed | 点击"已接受"chip | ① 列表清空后重新加载<br>② 请求 `?filter=accepted` |
| UE-05 | P1 | 过滤"已拒绝"+ 显示 rejection reason | Upload 有 failed episodes | 点击"已拒绝"chip | ① 请求 `?filter=rejected`<br>② 每条显示 `rejection.reason` 或 `processing_error` |
| UE-06 | P0 | 无限滚动：触底加载第2页 | Upload 有 >50 条 episodes | 滚动到列表底部 | ① 请求 `?limit=50&cursor=<id>`<br>② 新 episodes 追加（不清空） |
| UE-07 | P0 | 移动端：抽屉全屏，标题 sticky | 在 ≤480px 视口 | 打开抽屉 | ① 抽屉占满全屏（无 85vh 底部弹窗）<br>② 标题（48px）sticky 顶部<br>③ 控件区 sticky top:48px<br>④ 内容区可滚动 |
| UE-08 | P0 | 越权访问 → 404 | 操作员 A 登录，upload 属于 B | 请求 `/data/operator-dashboard/uploads/<B-id>/episodes` | 返回 404 |

---

### 4.3 Job 列表

| ID | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
|---|---|---|---|---|---|
| JL-01 | P0 | 搜索 Job ID：输入 `JOB-70` | 存在 job_id=70 | 输入 `JOB-70` | ① 请求 `?job_id=70`<br>② 精确匹配，仅返回该 job |
| JL-02 | P1 | 搜索 Job Name：输入部分名称 | Job 有 job_name 字段 | 输入名称关键字 | ① 请求 `?job_name=<关键字>`<br>② 大小写不敏感模糊匹配（lower contains） |
| JL-03 | P1 | 过滤 Task（下拉）：选择 "Fold" | Job 有多个 task | 从 Task FilterDropdown 选择 Fold | ① 请求 `?task_id=11`<br>② 仅显示含该 task 的 jobs |
| JL-04 | P1 | 过滤 Status：选择 "Complete" | Job 列表有完成和进行中的 jobs | 选择 Complete | ① 请求 `?status=complete`<br>② 仅显示 hours_logged >= hours_assigned 的 jobs |
| JL-05 | P0 | 分页：`← 1 … n →` 跳页 | 总 jobs > 10 | 点击末页 | ① 分页组件正确显示<br>② 请求 `?page=<n>&page_size=10` |

---

### 4.4 Job Episode 抽屉

| ID | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
|---|---|---|---|---|---|
| JE-01 | P0 | 打开抽屉：summary 计数 + 首页 episodes | Job 有多 stage episodes | 打开 JobDetailDrawer | ① 请求 `GET /jobs/<id>/episodes/summary` 和 `GET /jobs/<id>/episodes?limit=50`<br>② stage chip 显示计数（来自 summary，不随过滤变化）<br>③ episodes 按 `episode_id DESC` 排列<br>④ 每条显示 `UPL-{upload_id}`（如 `64.7s · 2026-12-09 · UPL-5649`） |
| JE-02 | P0 | 搜索框：输入 `EP-123` 精确定位 | Job 有已知 episode | 输入 `EP-123` | ① `parseEpisodeOrUploadId('EP-123') = { episodeId: '123' }`<br>② 请求 `?episode_id=123` |
| JE-03 | P0 | 搜索框：输入 `UPL-45` 显示该 upload 下所有 episodes | — | 输入 `UPL-45` | 请求 `?upload_id=45` |
| JE-04 | P1 | 搜索框：输入纯数字 `7` → 三路匹配 | — | 输入 `7` | 请求 `?id=7`（后端匹配 episode_id OR upload_id OR episode_key） |
| JE-05 | P1 | 搜索框：输入 MCAP key（非数字文本） | — | 输入 `episode_7` | ① `parseEpisodeOrUploadId('episode_7') = { key: 'episode_7' }`<br>② 请求 `?key=episode_7`（ILIKE 匹配） |
| JE-06 | P1 | Task 下拉过滤 | Job 有多个 task | 从 Task FilterDropdown 选择 | 请求 `?task_id=<id>` |
| JE-07 | P1 | 日期范围过滤 `uploaded_to` | — | 设置 to = 2026-12-05 | ① 请求 `?uploaded_to=2026-12-05`<br>② 后端包含当天（`< 2026-12-06`） |
| JE-08 | P0 | Stage 过滤：切换 filter 列表重置 | — | 点击 "QC" chip | ① 请求 `?stage=qc`<br>② 列表清空重新加载<br>③ stage counts 不变（来自 summary） |
| JE-09 | P0 | stage_counts 与实际 episodes 分布一致 | 有已知测试数据 | 对每个 stage 筛选，累加所有页条数 | `sum(stage_counts) = summary.total`；每 stage 过滤结果 = 对应计数 |
| JE-10 | P0 | 无限滚动：触底加载 | >50 条同 stage episodes | 滚动到底部 | 请求追加 `?cursor=<id>`，不清空旧数据 |
| JE-11 | P1 | customer_rejected 显示 reported_reason | Job 有已举报 episodes | 点击 "Customer Rejected" chip | 每条显示 `reported.reason`（如"Blurry"）；timeline 末步为 customer_rejected |
| JE-12 | P1 | qa_rejected 显示 rejection reason | Job 有 QA_REJECTED episodes | 点击 "QA Rejected" chip | 每条显示 `rejection.reason` |
| JE-13 | P0 | 移动端：搜索折叠在 Filters 按钮后 | ≤480px 视口 | 打开 JobDetailDrawer | ① 搜索框不可见<br>② 点击 Filters 后出现搜索框<br>③ 显示3个 task chip（非6个）<br>④ 使用 `Show` 下拉选 stage（非7个chip）<br>⑤ stage counts 3列紧凑网格<br>⑥ 抽屉全屏，顶部 sticky |
| JE-14 | P0 | Admin 访问任意 job episodes | 管理员登录 | 管理员打开任意 job 抽屉 | 使用 `/data/admin/jobs/<id>/episodes` 端点，不受 assigned_user_id 限制 |
| JE-15 | P0 | 越权：操作员访问他人 job → 404 | 操作员 A 登录，job 属于 B | 请求 `/data/jobs/<B-job>/episodes` | 返回 404；`/episodes/summary` 同样 404 |

---

### 4.5 参数校验

| ID | 优先级 | 场景 | 操作 | 预期结果 |
|---|---|---|---|---|
| V-01 | P1 | `limit=5000` 截断至 100 | `?limit=5000&stage=qc` | 实际执行 `LIMIT 100`，返回 200 |
| V-02 | P1 | `limit=abc` → 400 | `?limit=abc` | 返回 400 `invalid pagination params` |
| V-03 | P1 | `stage=nope` → 400 | `?stage=nope` | 返回 400 `invalid stage` |
| V-04 | P1 | `filter=nope` → 400 | `?filter=nope`（upload episodes） | 返回 400 `invalid filter` |
| V-05 | P1 | `upload_id=abc` → 400 | 上传历史 `?upload_id=abc` | 返回 400 |
| V-06 | P1 | `status=nope` → 400 | Job 列表 `?status=nope` | 返回 400 `invalid status` |

---

### 4.6 仪表板汇总 & Dataset Stats

| ID | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
|---|---|---|---|---|---|
| DS-01 | P1 | Dashboard summary 计算正确（SQL 聚合） | 操作员有多条不同 qa_score 的 uploads | 请求 `GET /data/operator-dashboard/summary?duration=30d` | ① `avg_qa_score` = `TRUNC(qa_score)` 均值（按 episode 加权）<br>② `total_hrs` 排除 QA_REJECTED<br>③ `episode_hrs_trend` 长度 = 30<br>④ `avg_qa_score_delta`、`total_hrs_delta_pct` 与期望匹配 |
| DS-02 | P1 | Dataset Stats histogram 和 failure counts 正确 | Admin 有已知 episode 分布的数据 | 请求 `/data/admin/dataset-stats` | ① histogram 分布与旧内存计算结果一致<br>② failure_counts 中 "QA rejected"、"Duplicate video"、humanized labels 正确<br>③ summary: episode_count / with_duration_count / pass_count / fail_count 正确 |
| DS-03 | P1 | Machine_id 含特殊字符正确过滤（SQL 注入防护） | 有 `machine_id=m'2` 的 uploads | 请求 `?machine_id=m'2` | ① 使用绑定参数，不产生 SQL 错误<br>② 仅返回该 machine 的 uploads |

---

### 4.7 前端竞态 & 生命周期

| ID | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
|---|---|---|---|---|---|
| R-01 | P1 | URL 变更时旧响应不污染列表 | 抽屉已打开，首次请求延迟返回 | 切换 filter，旧响应后返回 | generationRef 不匹配，旧响应丢弃，列表只显示新请求数据 |
| R-02 | P2 | 组件卸载时 observer disconnect | 存在 sentinel | 关闭抽屉 | 无 "setState on unmounted component" 警告；不再发出 fetch |
| R-03 | P2 | 加载中时 sentinel 不出现 | loading=true 时 | 检查 DOM | `hasMore && !loading` = false，sentinel div 不渲染 |

---

## 5. 测试重点提示

1. **生产数据量级**：找有 2000+ 小时 job 的账户验证无限滚动不卡死、不跳行（ASC `>` cursor vs DESC `<` cursor 方向要与 filter 组合测试）。

2. **stage_counts 一致性**（JE-09）：`sum(all stage counts) = summary.total`；每个 stage 过滤结果的所有页累加 = chip 计数。这是 `JOB_STAGE_SQL` ↔ Python `stage_for_episode()` 对齐的核心验证。

3. **machine 去重**（UH-08）：有 serial 的同款机器合并后，机器过滤选择合并项，要能正确召回两个 machine_id 下的 uploads（后端通过 `_SAME_MACHINE_SQL` JOIN 实现）。

4. **ID 格式兼容**：`UPL-512`、`upl512`、纯 `512` 三种输入在上传历史搜索中均指向同一记录。`EP-123`、`ep123`、`123` 在 episode 搜索中同理。

5. **Clear 重置完整性**（UH-09）：Clear 必须同时清掉 machine_id（此前 Clear 不清 machine 是已知 bug，本次修复）。

6. **移动端响应式切换**（JE-13、UE-07）：在 480px 断点两侧切换时，抽屉应无闪烁、布局无错位。重点：Job 抽屉在手机端 stage counts 应为3列网格，desktop 保持原横排。

7. **dataset stats 性能回归**（DS-02）：10,000+ episode 的数据集打开 Admin Dataset Stats 不再超时；结果与旧计算逻辑数值完全一致。
