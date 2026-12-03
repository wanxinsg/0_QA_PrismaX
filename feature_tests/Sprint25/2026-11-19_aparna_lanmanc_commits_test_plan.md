# 2026-11-16 ~ 11-18 提交：Abaka 完成时间 / 重试默认、Ego 导入、PRIS-416 完成态、营销站视觉

> 分析日期：2026-11-19（UTC+8）
> 范围：`app-prismax-rp`、`app-prismax-rp-backend`、`prismax-marketing-rp`，均在 `origin/testing`（已 fetch）。
> 基线（不含）：
> - backend：`d37e1373f5e9198b817137e20ca1d2c052f64e90`
> - frontend：`8785135c3b551b0adaae9e508e2fe9a4f7e677f5`
> - marketing：`ee75393a0fae6db987e3fd5760031175eff53dde`
> 本文只测最终态；中间部署脚手架 commit 单独标注，不要求逐步回测。

---

## 1. Commit 清单

### 1.1 app-prismax-rp-backend（18 个 commit）

| Commit | 时间 | 作者 | 说明 | 所属主线 | 是否有效功能 |
| --- | --- | --- | --- | --- | --- |
| `152b430` | 11-16 | lanmanc | 失败重试默认用当前规则；降低传输开销 | Abaka 重试 | ✅ |
| `e2ad2f5` | 11-16 | lanmanc | 完成时间仅看 follower 臂 | Abaka 完成时间 | ✅（被后续覆盖） |
| `c0a2f3a` | 11-16 | lanmanc | 增加 staged follower 完成时间兜底 | Abaka 完成时间 | ✅（被后续覆盖） |
| `1386113` | 11-16 | lanmanc | 兜底不合格则失败（去掉 episode_end 第三级） | Abaka 完成时间 | ✅ 最终态 |
| `b15031a` | 11-18 | lanmanc | 独立 Ego import API + worker（testing） | Ego 导入 | ✅ |
| `6e802bd` | 11-18 | lanmanc | SQL grants 后可 resume 部署 | Ego 部署 | 部署脚手架 |
| `d869312` | 11-18 | lanmanc | Ego 复用既有 testing runtime SA | Ego 部署 | 部署脚手架 |
| `83d8487` | 11-18 | lanmanc | manifest v2 保留 original；secret 检查延后 | Ego 导入 | ✅ 微量 |
| `876c34b` | 11-18 | lanmanc | 测试镜像 rollout 与 Ego 事件配置分离 | Ego 部署 | 部署脚手架 |
| `475ebfa` | 11-18 | lanmanc | Ego 构建对齐 data worker | Ego 部署 | 部署脚手架 |
| `4303b98` | 11-18 | lanmanc | 并入 backend testing 触发器（可选 Ego） | Ego 部署 | 部署脚手架 |
| `73f9cdd` | 11-18 | lanmanc | Cloud Run 鉴权对齐 + 验签调用方 | Ego 导入 | ✅ |
| `06d8f44` | 11-18 | lanmanc | Abaka 分阶段耗时日志 | Abaka 观测 | 观测冒烟 |
| `3810988` | 11-18 | lanmanc | Abaka worker 最大实例 4→16 | Abaka 容量 | 容量冒烟 |
| `cefc80b` | 11-18 | lanmanc | Storage→Pub/Sub publisher（随后被 Eventarc 替代） | Ego 部署 | 已被 `10322f2` 替代 |
| `0f6cec1` | 11-18 | Aparna | PRIS-416：jobs 响应增加 `hours_completed_at` | PRIS-416 | ✅ |
| `46f1bee` | 11-18 | aparna-prismax | Merge PR #94 | — | merge |
| `10322f2` | 11-18 | lanmanc | Storage Eventarc 通知 Ego worker [skip ci] | Ego 导入 | ✅ 最终事件路径 |

### 1.2 app-prismax-rp（前端，3 个 commit）

| Commit | 时间 | 作者 | 说明 | 所属主线 | 是否有效功能 |
| --- | --- | --- | --- | --- | --- |
| `63e9931` | 11-16 | lanmanc | Admin 交付面板默认「最新规则」 | Abaka 重试 | ✅ |
| `7ca2708` | 11-18 | Aparna | PRIS-416：Due / Progress 完成态 | PRIS-416 | ✅ |
| `636268e` | 11-18 | aparna-prismax | Merge PR #101 | — | merge |

### 1.3 prismax-marketing-rp（官网，2 个 commit）

| Commit | 时间 | 作者 | 说明 | 所属主线 | 是否有效功能 |
| --- | --- | --- | --- | --- | --- |
| `af32df4` | 11-17 | Aparna | PRIS-412：Orders 表列宽重分配 | 营销视觉 | ✅ 纯视觉 |
| `abdf026` | 11-18 | Aparna | Teleop 卡片 poster 换图 | 营销视觉 | ✅ 纯视觉 |

四条主线：

1. **Abaka 完成时间推断 + 重试默认最新规则**（lanmanc，后端为主，前端 1 commit）
2. **Ego 导入管线（testing）**（lanmanc，后端）
3. **PRIS-416 Job 完成态 / `hours_completed_at`**（Aparna，前端 + 后端）
4. **营销站视觉**（Aparna，官网）

---

## 2. 部署前置

| 项 | 说明 |
| --- | --- |
| Ego SQL 迁移 `20261118_ego_ingestion_v1.sql` | 新建 `ego_data_tasks` / `ego_data_uploads` / `ego_data_episodes` / `ego_data_video_hashes`。**必须在部署 Ego API/Worker 前由 DBA 执行**；deploy 脚本不跑迁移。 |
| Ego DB grants | App DB 账号：`users` SELECT；四表 RW + SEQUENCE。缺权限时管理员授权后重跑 `deploy.sh`（`6e802bd`）。 |
| Ego GCP（testing） | Cloud Run：`prismax-ego-api-testing` / `prismax-ego-worker-testing`；Bucket：`thepinai-prismax-ego-testing-us-west2`；Eventarc：`prismax-ego-manifest-testing`（`object.v1.finalized` → Worker `/events`）；Secret：`EGO_IMPORT_TOKEN_TESTING`。 |
| Ego 鉴权 | API：Bearer import token + `X-Prismax-Import-Identity`（SA `quark-transfer-test@…`）；Worker：OIDC，`EGO_PUSH_PRINCIPAL` = compute SA。 |
| Ego CI | `cloudbuild.yaml` 需 substitution `_EGO_API_SERVICE` / `_EGO_WORKER_SERVICE`；空则跳过。部署后 `deploy.sh --finish-events`。 |
| 清理旧路径 | `cefc80b` 的 GCS→Pub/Sub 已被 Eventarc 取代；旧环境需避免双触发。 |
| Abaka worker 容量 | max instances → 16；注意 SQL / GCS / 源桶 QPS。 |
| PRIS-416 部署顺序 | 后端 `hours_completed_at` 与前端完成态 UI **应同批上线**；仅前端会出现「Completed」无日期。 |

---

## 3. 主线 A：Abaka 完成时间 + 重试默认最新规则

### 3.1 业务逻辑（最终态）

#### 3.1.1 完成时间决策树（`e2ad2f5` → `c0a2f3a` → `1386113`）

`completed_at_s` 只看 **follower 左右臂**（`/robot/arm_*_follow/joint_states`），每侧关节 1–6，**不含夹爪、不含 leader**。

常量：`NEAR_ZERO_RAD = 0.25`，`COMPLETION_BACKOFF_S = 5.0`。

```
assumed_completion(MCAP, start_ns, end_ns)
  ├─ 遥测校验失败（无样本 / 非单调 / NaN）→ ValueError → 整集 FAILED
  ├─ 阶段 1: follower_6of6_final
  │     末样本两侧 6/6 均 near-zero
  │     → 取「最终归零段」起点 max(左右) − start − 5s
  │     → ≥0 则成功（method=follower_6of6_final）
  └─ 阶段 2: follower_5of6_last10_hold05
        仅阶段 1 失败后
        统一时间轴上两侧同时 ≥5/6 near-zero
        从后往前找连续区间：起点在最后 10s 内 + 持续 ≥0.5s + completed≥0
        → 命中则成功；否则 ValueError（无第三级 episode_end−5s）
```

与旧行为差异（回归重点）：

| 旧 | 新 |
| --- | --- |
| leader + follower 共 24 关节 | 仅 follower 12 关节 |
| 可能用录像结束 −5s 糊弄 | **禁止**；无证据则转换失败 |
| leader 未归零可能拖垮时间 | leader 不影响 `completed_at_s` |

产物字段：`completion.json` → `conversion_summary` → `files.validation.completion` → manifest `completed_at_s`；看 `method` / `reset_start_s` / `hold_seconds`。

#### 3.1.2 失败重试默认最新规则（`152b430` + 前端 `63e9931`）

- enqueue / start_job_run / Admin UI：`refresh_failed` **默认 True**。
- **未开始 copy**：可用最新 Org Abaka 配置 + 当前 converter bundle；规则与源未变时可复用已验证 artifact。
- **已开始 copy（`copy_started`）**：强制保留原 `config/source/files`，不能静默换 converter。
- 显式选 “Use rules from the original attempt” → `refresh_failed=false`（`rules_policy=saved`）。
- 整 job 运行：仅当 `job_retry_rules_supported === true` 才允许 latest；否则 UI 强制 false。

#### 3.1.3 传输与观测 / 容量

| Commit | 影响 | 测试深度 |
| --- | --- | --- |
| `152b430` 传输部分 | 并行下载、CRC 单次流、少一次 get_blob | 冒烟 |
| `06d8f44` | stdout JSON `abaka_stage_timing`；不影响成败 | 日志冒烟 |
| `3810988` | max instances 16 | 并发/成本冒烟 |

### 3.2 测试用例

| ID | 优先级 | 场景 | 步骤 | 预期 | Test Result |
| --- | --- | --- | --- | --- | --- |
| ABK-CMP-001 | P0 | 严格 6/6 归零 | 选 follower 末段双侧 6 关节持零到结束的 MCAP，Abaka 交付 | 成功；`method=follower_6of6_final`；`completed_at_s` ≈ 归零段起点 −5s | ☐ Pass ☐ Fail ☐ Skip |
| ABK-CMP-002 | P0 | 5/6 末 10s 兜底 | 构造末样本非 6/6，但最后 10s 内有 ≥0.5s 双侧 5/6 持零 | 成功；`method=follower_5of6_last10_hold05` | ☐ Pass ☐ Fail ☐ Skip |
| ABK-CMP-003 | P0 | 两阶段均不合格 | follower 全程无明显归零；或 5/6 区间不在最后 10s / 持续 <0.5s | 转换 FAILED；错误含 completion / Cannot calculate；**不用** episode_end−5s | ☐ Pass ☐ Fail ☐ Skip |
| ABK-CMP-004 | P0 | Leader 无关 | leader 不归零、follower 严格归零 | 仍按 follower 成功；`completed_at_s` 与 leader 无关 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-CMP-005 | P0 | 夹爪不参与 | 第 7 维夹爪不归零，前 6 关节归零 | 不影响完成时间判定 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-CMP-006 | P0 | ±0.25 边界 | 某关节 `\|q\|=0.250001` | strict 失败；若无合格 5/6 则整集失败 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-CMP-007 | P1 | 过短 episode | 总时长 <5s 且无法得到非负 completed | FAILED，不造负时间 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-CMP-008 | P1 | 历史已交付重跑 | 选旧成功集，默认 refresh 重交付 | 对比新旧 `completed_at_s` / `method`；记录客户可见差异 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-RTY-001 | P0 | UI 默认最新规则 | Admin → Orders → Order delivery，选失败 EP，不改 Retry rules，点 Retry | 请求体 `refresh_failed: true`；文案含 latest / default | ☐ Pass ☐ Fail ☐ Skip |
| ABK-RTY-002 | P0 | 显式原规则 | 改为 original attempt 再 Retry | `refresh_failed: false`；使用失败时保存的 config | ☐ Pass ☐ Fail ☐ Skip |
| ABK-RTY-003 | P0 | copy_started 不可换规则 | 失败且已开始写入客户桶的 EP，默认 refresh 重试 | 仍按原文件/规则续传或 blocked；不静默换新 converter | ☐ Pass ☐ Fail ☐ Skip |
| ABK-RTY-004 | P0 | Org 规则变更后默认重试 | 改 Org Abaka 配置后，对未 copy 的失败 EP 默认 Retry | 使用新规则；`completion` / validation 反映新策略 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-RTY-005 | P1 | 整 job + 不支持 latest | `job_retry_rules_supported !== true` 时跑整 job | 下拉禁用 latest；请求 `refresh_failed: false` | ☐ Pass ☐ Fail ☐ Skip |
| ABK-RTY-006 | P1 | 取消再选失败集 | 清空选择后再选失败 EP | 默认回到 current（latest） | ☐ Pass ☐ Fail ☐ Skip |
| ABK-OBS-001 | P2 | 阶段耗时日志 | 成功交付一集，查 Cloud Logging | 有 `event=abaka_stage_timing`；含 stage/seconds/order_id/episode_id | ☐ Pass ☐ Fail ☐ Skip |
| ABK-CAP-001 | P2 | 16 实例并发 | 积压多集同时跑 | 无大面积 OOM / lease 丢失 / 源桶限流；单集仍 concurrency=1 | ☐ Pass ☐ Fail ☐ Skip |

---

## 4. 主线 B：Ego 导入管线（testing）

### 4.1 业务逻辑（最终态）

端到端：

```
SDK(VM SA) → API 注册 upload → 签发 resumable session
  → 客户端直传 GCS videos/{upload_id}/{episode_uuid}/
  → API commit 写 commits/.../_MANIFEST.json（v2 含 original_manifest）
  → GCS finalize → Eventarc → Worker POST /events
  → 租约校验 blob CRC/size → 写 ego_data_video_hashes → episode READY
```

| 组件 | 要点 |
| --- | --- |
| 同一镜像 | `EGO_ROLE=api\|worker` 分流；Worker 仅 `/events` |
| 注册约束 | `upload_source=internal_import`；operator；1–2000 episodes；≤64 视频/集；须有 head sensor；幂等 `(user_id, idempotency_key)` |
| 去重 | 注册预检或 finalize 撞车 → `DUPLICATE_REJECTED`；SHA 全局唯一 |
| Upload 汇总 | 全 READY / PARTIALLY_READY / FAILED / UPLOADING；`job_id` 阶段一恒 NULL |
| 鉴权 | API 双因子；Worker OIDC；Cloud Run allow-unauthenticated，门禁在应用层 |

**有效产品 commit**：`b15031a`（主功能）、`83d8487`（manifest v2）、`73f9cdd`（鉴权）、`10322f2`（Eventarc）。其余为 testing 部署对齐。

### 4.2 测试用例

| ID | 优先级 | 场景 | 步骤 | 预期 | Test Result |
| --- | --- | --- | --- | --- | --- |
| EGO-DEP-001 | P0 | SQL 迁移 | 执行 `20261118_ego_ingestion_v1.sql`（可重复） | 四表存在；索引/约束正确 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-DEP-002 | P0 | Eventarc 链路 | 仅 finalize `commits/.../_MANIFEST.json` | Worker 收到事件并更新 DB；其它对象无业务变更 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AUTH-001 | P0 | 缺 import token | 不带 Bearer 调 API | 401 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AUTH-002 | P0 | 缺 / 错 Identity | 无或错误 `X-Prismax-Import-Identity` | 401/403 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AUTH-003 | P0 | Worker 错 SA | 非 `EGO_PUSH_PRINCIPAL` 调 `/events` | 403 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-HAPPY-001 | P0 | Happy path | 注册 → 上传 → commit → 等待 Eventarc | episode `READY`；upload 汇总与 `ready_hours`（head duration）正确 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-HAPPY-002 | P0 | manifest v2 | commit 后读 GCS marker | 含 `original_manifest`；worker 校验通过 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-IDEM-001 | P0 | 幂等成功 | 相同 operator + key + 相同 payload 再注册 | 同一 `upload_id` | ☐ Pass ☐ Fail ☐ Skip |
| EGO-IDEM-002 | P0 | 幂等冲突 | 同 key 改 episode 内容 | 409 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-DUP-001 | P0 | 注册预检重复 SHA | 已知 hash 新 batch | episode `DUPLICATE_REJECTED`；不计入 READY hours | ☐ Pass ☐ Fail ☐ Skip |
| EGO-DUP-002 | P0 | Finalize 撞车 | 两 batch 同 SHA，先后 finalize | 先 READY，后 DUPLICATE_REJECTED | ☐ Pass ☐ Fail ☐ Skip |
| EGO-FAIL-001 | P1 | CRC/size 不一致 | 篡改上传对象后再 commit | episode `FAILED`，`processing_error` 可读 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-FAIL-002 | P1 | 大文件 resume | 中断后 SDK `--resume` | 可续传并最终 READY | ☐ Pass ☐ Fail ☐ Skip |
| EGO-API-001 | P1 | GET uploads 分页 / operator 汇总 | 多 upload 后列表 | 分页、汇总字段正确；非本 principal 404 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-API-002 | P1 | skip 已存在文件 | 同对象已传且 CRC/size 一致再要 session | `{"skip":true}` | ☐ Pass ☐ Fail ☐ Skip |
| EGO-OPS-001 | P2 | 租约冲突 | 并发重复 `/events` | 一条 503；租约过期后重试成功 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-OPS-002 | P2 | 未注册 manifest 事件 | 桶里直接放未知 `_MANIFEST.json` | Worker 204 + warning；不崩溃 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-OPS-003 | P2 | 二次 deploy | `deploy.sh` / `--finish-events` 再跑 | 不重复错误配置 Eventarc；服务仍可用 | ☐ Pass ☐ Fail ☐ Skip |

---

## 5. 主线 C：PRIS-416 Job 完成态（`hours_completed_at`）

### 5.1 业务逻辑

**后端**（`0f6cec1`）：`_jobs_fetch` 增加 `hours_completed_at`。

- 按 episode 时间排序累计 `running_hours`（排除 `DERIVED_VALIDATION_FAILED` / `FAILED` / `QA_REJECTED`）。
- 首次 `ROUND(running,3) >= ROUND(hours_assigned,3)` 时取 `MIN(provided_at)`；`provided_at = COALESCE(episode.created_at, upload.created_at)`。
- 仅当 `hours_assigned > 0` 且 `hours_logged >= hours_assigned`（经 `round_hours`）才返回非 null。

**前端**（`7ca2708`）：

- `isJobComplete(job)`：`target > 0 && hours_logged >= target`（与 Progress「Complete」一致）。
- **DueCell**：完成后副行绿色 `Completed YYYY-MM-DD`（取 `hours_completed_at` 前 10 位），**不再**显示 Overdue / 倒计时。
- **ProgressCell**：完成后进度条不因过期 due 变红。
- 主行仍显示 `due_date`（计划参考）。

出现位置：操作员 Upload Dashboard Assigned Jobs；Admin 看某操作员 jobs；Admin → VLA Operators → Jobs。

### 5.2 测试用例

| ID | 优先级 | 场景 | 步骤 | 预期 | Test Result |
| --- | --- | --- | --- | --- | --- |
| PRIS416-001 | P0 | 首次达标时刻 | 造 job：多 episode 按时序上传至刚达标 | API `hours_completed_at` = 使累计首次 ≥ assigned 的那集时间；非最后一集（若超配） | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-002 | P0 | Due 完成态 UI | 同一 completed job，打开 Assigned Jobs / Admin Jobs | 副行 `Completed YYYY-MM-DD`；非 Overdue；进度非红色 late | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-003 | P0 | Complete + 已过期 due | due_date 已过，但工时已达标 | 仍显示 Completed 日期，**不**显示 Overdue by N days | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-004 | P0 | 未完成 + 临近 due | 未达标，due 在 7 天内 | 仍 Due today / N days left + 黄色逻辑不变 | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-005 | P0 | 前后端对齐 | 对比 API 日期与 Due 副行 | 副行日期 = `hours_completed_at` 的日期部分 | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-006 | P1 | hours_assigned=0 | 无分配工时的 job | `hours_completed_at=null`；UI 不判 Complete | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-007 | P1 | 失败集不计入 | 含 `QA_REJECTED` / `FAILED` episode | running total 不含这些；完成时刻正确 | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-008 | P1 | 3 位小数踩线 | 累计刚好 round 到 assigned | Complete；`hours_completed_at` 非 null | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-009 | P1 | 完成后 episode 被拒 | 达标后再有集变 failed 导致 logged 下降 | 完成态与日期随之变化（或按产品确认） | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-010 | P1 | 缺字段降级 | 模拟无 `hours_completed_at` 的旧响应 | 仍可显示绿色 Completed（可能无日期），不崩 | ☐ Pass ☐ Fail ☐ Skip |
| PRIS416-011 | P2 | due_date null + Complete | 无 due、已达标 | 主行 —；副行 Completed 日期 | ☐ Pass ☐ Fail ☐ Skip |

---

## 6. 主线 D：营销站视觉

### 6.1 业务逻辑

| Commit | 变更 | 类型 |
| --- | --- | --- |
| `af32df4` PRIS-412 | Orders 表第一列 `190px` → `minmax(190px, 1fr)` | 纯 CSS |
| `abdf026` | Teleoperation 卡片 poster → `teleop-card-poster-v2.webp`；删旧资源 | 纯资源 |

无 API / 权限 / 数据逻辑变化。

### 6.2 测试用例

| ID | 优先级 | 场景 | 步骤 | 预期 | Test Result |
| --- | --- | --- | --- | --- | --- |
| MKT-001 | P1 | Orders 列宽 | Robotic Data → Production orders，长 Order 名 / 宽窄视口 | Order 列可伸展少截断；横向滚动（min-width 1070）仍正常 | ☐ Pass ☐ Fail ☐ Skip |
| MKT-002 | P1 | Teleop poster | 首页 Data 区 Teleoperation 卡片未播放 | 显示 v2 poster；无 404；与视频拼贴视觉一致 | ☐ Pass ☐ Fail ☐ Skip |
| MKT-003 | P2 | 旧 poster 无引用 | 搜构建产物 / 网络请求 | 不再请求旧 poster 路径 | ☐ Pass ☐ Fail ☐ Skip |

---

## 7. 回归与冒烟建议

| 区域 | 冒烟项 |
| --- | --- |
| Abaka 交付（Luma） | Luma Org 交付/重试/Report 行为与本批前一致 |
| Abaka 交付（Abaka） | 新 completion 策略下抽 2–3 真实 MCAP；默认 Retry 走最新规则 |
| Order Delivery UI | Retry rules 默认 latest；切 original 仍可用 |
| Jobs / Upload Dashboard | Complete / Overdue / Progress 三态抽样；Admin Jobs 表同步 |
| Ego（若 testing 已上） | 鉴权拒绝 + 一条 happy path READY |
| 营销首页 | Orders 表 + Teleop 卡片视觉 |
| 权限 | Admin token 仍保护 delivery / jobs admin 接口 |
| 单元（可选） | backend `test_completion_policy.py`；Ego `unittest discover` |

---

## 8. 已知问题与待确认项

1. **完成时间失败率**：去掉 episode_end 第三级后，部分历史可交付集可能 FAILED——上线前用金样本量化比例（ABK-CMP-003 / 008）。
2. **默认 refresh=true 与客户一致性**：deploy 后重试失败集会换新 completion 策略；需确认运营是否接受「自动用最新规则」（ABK-RTY-004）。
3. **PRIS-416 完成后 logged 回落**：episode 后置失败是否应清除 Completed 显示，需产品确认（PRIS416-009）。
4. **Ego 与现有 Waitlist Samples**：本批 Ego 是 **internal_import 管线**，与官网 Waitlist / Admin Samples（PRIS-415）不同；勿混测。
5. **旧 Pub/Sub 通知残留**：若 testing 仍有 GCS→Pub/Sub，可能与 Eventarc 双触发（EGO-DEP-002）。
6. **仅前端部署 PRIS-416**：会出现 Completed 无日期；发布清单需绑前后端。

---

## 9. 建议测试优先级（执行顺序）

1. **P0 Abaka completion**（客户可见数据）+ **默认重试**
2. **P0 PRIS-416** 前后端联调（Jobs Due/Progress）
3. **P0 Ego** 迁移 + 鉴权 + happy path + Eventarc（若本环境要验 Ego）
4. **P1** Ego 幂等/去重/失败；PRIS-416 边界；Abaka 边界
5. **P2** 日志/容量/营销视觉/二次部署
