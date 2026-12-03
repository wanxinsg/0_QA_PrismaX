# PRIS-416：Job 完成态（`hours_completed_at`）

> 整理日期：2026-11-19（UTC+8）
> 目的：从 `2026-11-19_aparna_lanmanc_commits_test_plan.md` §5 抽出，对照 `origin/testing` 代码写成独立业务说明。
> Commits：
> - backend `0f6cec1` / merge `46f1bee`（PR #94）— API 增加 `hours_completed_at`
> - frontend `7ca2708` / merge `636268e`（PR #101）— Due / Progress 完成态 UI
>
> **部署**：前后端应同批上线。仅前端会出现绿色「Completed」但无日期；仅后端则旧 UI 仍可能对已达标 job 显示 Overdue。

---

## 1. 一句话定位

当 Job 的有效上传工时首次达到（或超过）分配工时目标时，API 给出该**首次达标时刻** `hours_completed_at`；前端 Due 列从「截止压力」切换为绿色 **Completed YYYY-MM-DD**，Progress 不再因过期 due 标红。

- **不是** `due_date`（计划截止日期仍显示在主行）
- **不是** 付款时间 / `last_payment_at`
- **不是** 客户验收时间

---

## 2. 业务定义

| 概念 | 定义 |
| --- | --- |
| `hours_assigned` | `tasks_data` 中各 task `assigned_hours` 之和，经 `round_hours`（3 位小数） |
| `hours_logged` | 归属该 job 的 episode `video_duration_hours` 之和；排除失败状态后，再 `round_hours` |
| Complete | `hours_assigned > 0` 且 `hours_logged >= hours_assigned` |
| `hours_completed_at` | 按时间顺序累计有效工时，**第一次**使 `ROUND(running,3) >= ROUND(assigned,3)` 的那条 episode 的 `provided_at` |

`provided_at = COALESCE(episode.created_at, upload.created_at)`  
（episode 创建时间优先，否则用 upload 创建时间。）

失败状态（不计入 running / logged）：

```
JOB_FAILED_STATUSES = {DERIVED_VALIDATION_FAILED, FAILED, QA_REJECTED}
```

---

## 3. 后端逻辑（`0f6cec1`）

### 3.1 位置

`app_prismax_data_pipeline/app.py` → `_jobs_fetch()`。  
凡经该函数组装的 job 对象均带新字段 `hours_completed_at: string | null`（ISO 时间戳）。

### 3.2 SQL 决策

```sql
WITH targets AS (
  -- 每 job 的 assigned 小时（tasks_data JSON 求和）
  ...
),
running AS (
  SELECT job_id,
         COALESCE(e.created_at, u.created_at) AS provided_at,
         SUM(e.video_duration_hours) OVER (
           PARTITION BY u.job_id
           ORDER BY COALESCE(e.created_at, u.created_at), e.episode_id
         ) AS running_hours
  FROM data_uploads u
  JOIN data_episodes e ON e.upload_id = u.upload_id
  WHERE u.job_id IN :job_ids
    AND e.status NOT IN :failed_statuses
)
SELECT r.job_id, MIN(r.provided_at) AS hours_completed_at
FROM running r
JOIN targets t ON t.job_id = r.job_id
WHERE t.hours_assigned > 0
  AND ROUND(r.running_hours::numeric, 3) >= ROUND(t.hours_assigned, 3)
GROUP BY r.job_id
```

随后在组装响应时再门控一次：

```text
hours_completed_at = completed_at_by_job.get(job_id)
  if hours_assigned > 0 and hours_logged >= hours_assigned
  else None
```

序列化为 `hours_completed_at.isoformat()` 或 `null`。

### 3.3 涉及 API（均走 `_jobs_fetch`）

| Method | Endpoint | 场景 |
| --- | --- | --- |
| GET | `/data/jobs` | 操作员自己的 jobs |
| GET | `/data/admin/jobs?user_id=` | Admin 按用户 |
| GET | `/data/admin/jobs?order_id=` | Admin 按 order |
| GET | `/data/admin/jobs/all?…` | Admin 全量表 |
| GET | `/data/admin/jobs/<job_id>` | 单 job |
| GET | `/v1/data/jobs` | 若走同一 fetch 路径 |
| 以及 create/patch/payment 等返回 job 对象的写接口 | 同 `_jobs_fetch` | 响应里也会带该字段 |

### 3.4 精度

`jobs_helper.round_hours`：**3 位小数**（秒级）。SQL 侧用 `ROUND(..., 3)` 与列表门控的 `round_hours` 对齐，避免踩线误判。

---

## 4. 前端逻辑（`7ca2708`）

### 4.1 Helper（`jobsApi.js`）

```js
jobHoursTarget(job)  // sum(tasks[].assigned_hours)
isJobComplete(job)   // target > 0 && Number(hours_logged) >= target
```

与 Progress 列「Complete」及后端门控同源；数据来自后端已 round 的 `hours_logged` / tasks。

### 4.2 DueCell

入参由 `dueDate` 改为整个 `job`。

| 条件 | 副行文案 | 样式 |
| --- | --- | --- |
| `isJobComplete(job)` | `Completed YYYY-MM-DD`（`hours_completed_at` 前 10 位；缺字段则仅 `Completed`） | `.dueDone` 绿色 + 小圆点 |
| 未完成且 `due_date` 空 | `—` | `.dueOk` |
| 未完成且已过期 | `Overdue by N day(s)` | `.dueLate` 红 |
| 未完成且今天到期 | `Due today` | `.dueSoon` 黄 |
| 未完成且 ≤7 天 | `N day(s) left` | `.dueSoon` |
| 未完成且更远 | `N days left` | `.dueOk` |

**主行仍显示 `due_date`**（或 `—`），完成态只改副行语义。

### 4.3 ProgressCell

- `done = isJobComplete(job)`（替换原内联判断）
- `late = !done && due 已过` → 完成后**不会**因过期 due 把进度条标红
- 完成色：`#4caf7d`（与 `.dueDone` 一致）

### 4.4 UI 出现位置

| 入口 | 组件 |
| --- | --- |
| 操作员 Upload Dashboard → Assigned Jobs | `AssignedJobsSection.js` |
| Admin 模式看某操作员 jobs | 同上（`isAdminMode`） |
| Admin Portal → VLA Operators → Jobs | `JobsTable.js` |

共享单元格：`JobRowCells.js`；样式：`AssignedJobsSection.module.css`（新增 `.dueDone`、`.dueDot`，副行 `inline-flex`）。

---

## 5. 端到端逻辑图

```
Episodes（排除 FAILED / QA_REJECTED / DERIVED_VALIDATION_FAILED）
  按 provided_at, episode_id 排序
        │
        ▼
累计 running_hours（3dp）
        │
        ├─ 首次 ≥ hours_assigned  →  hours_completed_at = MIN(该批 provided_at)
        └─ 从未达标               →  SQL 无行；API 再门控为 null
        │
        ▼
hours_logged >= hours_assigned 且 assigned > 0
        │
        ▼
API 返回 hours_completed_at (ISO)
        │
        ▼
UI isJobComplete
        ├─ Due 副行：Completed YYYY-MM-DD（非 Overdue）
        └─ Progress：完成绿，不受 overdue 染红
```

---

## 6. 边界与产品注意点

| 场景 | 期望行为 |
| --- | --- |
| `hours_assigned = 0` | `hours_completed_at = null`；UI 不判 Complete |
| 刚好 3dp 踩线 | SQL ROUND 与 `round_hours` 一致 → Complete + 非 null 日期 |
| 超分配工时 | 日期取**首次**达标那集，不是最后一集 |
| 含失败 episode | 不计入 running；完成时刻与 logged 一致 |
| 达标后再有集变 failed，logged 下降 | 列表门控可使 Complete 消失、日期变 null——**是否符合产品预期需确认** |
| Complete 且 due 已过 | 副行 Completed，**不**显示 Overdue |
| Complete 且 due 为空 | 主行 —；副行 Completed 日期 |
| 仅部署前端 | 可能「Completed」无日期（缺字段时 `slice` 跳过） |
| 仅部署后端 | 字段有值但旧 DueCell 仍可能 Overdue |

---

## 7. 测试用例

| ID | 优先级 | 场景 | 步骤 | 预期 | Test Result |
| --- | --- | --- | --- | --- | --- |
| PRIS416-001 | P0 | 首次达标时刻 | 造 job：多 episode 按时序上传至刚达标 | API `hours_completed_at` = 使累计首次 ≥ assigned 的那集时间；若继续超配，仍不是最后一集 | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-002 | P0 | Due 完成态 UI | 同一 completed job，打开 Assigned Jobs / Admin Jobs | 副行 `Completed YYYY-MM-DD`；非 Overdue；进度非红色 late | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-003 | P0 | Complete + 已过期 due | due_date 已过，但工时已达标 | 仍显示 Completed 日期，**不**显示 Overdue by N days | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-004 | P0 | 未完成 + 临近 due | 未达标，due 在 7 天内 | 仍 Due today / N days left + 黄色逻辑不变 | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-005 | P0 | 前后端对齐 | 对比 API 日期与 Due 副行 | 副行日期 = `hours_completed_at` 的日期部分（UTC/展示时区注意） | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-006 | P1 | hours_assigned=0 | 无分配工时的 job | `hours_completed_at=null`；UI 不判 Complete | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-007 | P1 | 失败集不计入 | 含 `QA_REJECTED` / `FAILED` episode | running total 不含这些；完成时刻正确 | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-008 | P1 | 3 位小数踩线 | 累计刚好 round 到 assigned | Complete；`hours_completed_at` 非 null | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-009 | P1 | 完成后 episode 被拒 | 达标后再有集变 failed 导致 logged 下降 | 完成态与日期随之变化（或按产品确认） | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-010 | P1 | 缺字段降级 | 模拟无 `hours_completed_at` 的旧响应 | 仍可显示绿色 Completed（可能无日期），不崩 | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-011 | P2 | due_date null + Complete | 无 due、已达标 | 主行 —；副行 Completed 日期 | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-012 | P1 | Admin Jobs 表同步 | Admin → VLA Operators → Jobs 打开同一 job | 与 Upload Dashboard 完成态一致 | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-013 | P2 | 写接口响应 | Admin 编辑 / 标记付款后返回的 job | 响应含正确 `hours_completed_at` | ☐ Pass ☐ Fail ☐ Skip |

---

## 8. 相关路径索引

```
后端     app-prismax-rp-backend/app_prismax_data_pipeline/app.py   # _jobs_fetch
         app-prismax-rp-backend/app_prismax_data_pipeline/jobs_helper.py  # JOB_FAILED_STATUSES, round_hours
前端     app-prismax-rp/src/components/Data/UploadDashboard/Jobs/JobRowCells.js
         …/Jobs/jobsApi.js                    # isJobComplete, jobHoursTarget
         …/AssignedJobsSection.js
         …/AssignedJobsSection.module.css     # .dueDone, .dueDot
         …/Admin/VLAOperators/JobsTable.js
来源计划 0_QA_PrismaX/feature_tests/Sprint25/2026-11-19_aparna_lanmanc_commits_test_plan.md §5
```
