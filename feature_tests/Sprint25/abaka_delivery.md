# Abaka Order Delivery：完整数据流与业务逻辑

> 整理日期：2026-11-19（UTC+8）
> 目的：从 Sprint25 三份提交分析中抽取全部 Abaka 相关逻辑，对照 `app-prismax-rp-backend` / `app-prismax-rp` 当前代码与 `order_delivery/ABAKA.md`，形成**最终态**说明书。
> 来源文档：
> - `2026-11-12_aparna_lanmanc_commits_test_plan.md`（Job 重试规则、next ID）
> - `2026-11-16_aparna_lanmanc_commits_test_plan.md`（Abaka 管线主功能）
> - `2026-11-19_aparna_lanmanc_commits_test_plan.md`（完成时间两级推断、重试默认最新规则、容量/观测）
>
> 本文描述业务与数据流，不是测试用例清单。Luma 仅在与 Abaka 分叉处提及。

---

## 1. 一句话定位

Abaka 是继 Luma 之后的**第二套订单交付转换器**：把 Verlet YAM4 机器人的原始数据（MCAP + 三路 MP4）转成客户 kit（lerobot3 + supplement + validation），以 `stg2-NNNNNN/` 目录写入客户 GCS bucket，并可生成整单 Complete Order report。

- **资格前提**：Episode 状态 `DERIVED_READY`
- **输入**：原始 MCAP + 三路 MP4（不用预览、不用 Luma 输出）
- **输出**：客户目录下的完整 packet + 可选整单根报告
- **成功语义**：`succeeded` = 在该配置下转换并上传成功，**不等于**最新版客户 intake 已接受

---

## 2. 端到端架构

```
Admin UI
  OrderDeliveryPanel / OrganizationOrderDelivery
        │  orderAdminApi.js（Admin token）
        ▼
User-management BFF
  order_delivery_routes.py（require_admin）
        │  ID token + X-Order-Delivery-Admin-ID
        ▼
控制服务（Luma / py3.9 data-worker 镜像）
  order_delivery_worker.py
  · /internal/*     Admin 代理
  · /dispatch       Scheduler 每分钟：恢复单段 / 整单报告 / Job 准备
  · Repository      enqueue / reserve / claim / job-run / report
        │  Cloud Tasks（按 config.profile 路由）
        │  Abaka → ORDER_DELIVERY_ABAKA_QUEUE → Abaka Worker URL
        ▼
Abaka 执行服务（Dockerfile.abaka，py3.12，ORDER_DELIVERY_EXECUTOR=abaka）
  POST /tasks/<delivery_id>   → service.process()      单段交付
  POST /batches/<batch_id>    → batches.process_batch() 整单报告
        │
        ├─ 读源 GCS（固定 generation + CRC32C）
        ├─ 私有 artifact bucket（ZIP_STORED 缓存）
        └─ 写客户 GCS（create-only，stg2-* + 4 个根报告文件）
```

**执行隔离**：`claim()` 带 `supported_profile`；Luma worker 不领 Abaka 行，反之亦然。每个 profile 每轮 sweep 最多 100 条，一客户队列故障不堵另一客户。

**自动入队（可选）**：原 VLA `worker.py` 在 `DERIVED_READY` 后可调 `order_delivery.dispatch.after_derived_ready`（需 `ORDER_DELIVERY_ENABLED` + `ORDER_DELIVERY_AUTO_AFTER`）。日常仍以 Admin 手动选 EP / 整 Job 为主。

---

## 3. 关键代码地图

### 3.1 后端 `app_prismax_data_worker/order_delivery/`

| 文件 | 职责 |
| --- | --- |
| `abaka.py` | Abaka 薄适配：assets 摘要、配置选项、completion 策略、子进程调 converter |
| `profiles.py` | Luma / Abaka profile 选择与版本校验 |
| `repository.py` | 资格 SQL、入队/重试、`refresh_failed`、目录分配、claim/lease/finish、Job 准备 |
| `service.py` | 单段 `process()`、租约心跳 |
| `artifacts.py` | 输入下载、私有 ZIP 缓存、客户桶上传 |
| `storage.py` | 源文件 snapshot（固定 generation）、目录冲突检查、扫 `stg2-*` |
| `batches.py` | Complete Order report：冻结成员、校验远端、assemble、发布根文件 |
| `dispatch.py` | Cloud Tasks 派发、按 profile 路由 |
| `domain.py` | `destination()`、`stg2-%06d` 目录名、digest |
| `timing.py` | 分阶段耗时日志 `abaka_stage_timing` |
| `ABAKA.md` | 工程侧业务约定（与本文互补） |

### 3.2 Converter `abaka_converter/`

| 路径 | 职责 |
| --- | --- |
| `converter/convert_abaka.py` | 入口：preflight → build → T1 → kit convert/check → assemble |
| `converter/build_packet.py` | MCAP+MP4 → lerobot3 packet；完成时间推断 |
| `converter/prepare_yam_t1.py` | T3→T1（夹爪归一化还原电机弧度等） |
| `converter/gripper_calibration.py` | 夹爪范围累积与标定解析 |
| `converter/bio_tasks.py` | BIO-NEW 离线题库解析 |
| `converter/task_config.py` | `tasks.json` 正则匹配 |
| `config/sources.json` | 供应商适配、机器映射、归零阈值 |
| `config/tasks.json` | 非 BIO-NEW 已确认任务 |
| `config/bio_new_tasks.json.gz` 等 | BIO-NEW 索引 / manifest / 标题别名 |
| `devices/verlet_yam4/` | 设备包（URDF、相机、profile） |
| `vendor/robot_data_delivery_kit/` | 客户 kit **2.5.6** |
| `UPSTREAM.json` | 源拷贝 SHA256；kit 不因前端操作自动升级 |

### 3.3 前端

| 文件 | 职责 |
| --- | --- |
| `OrderDeliveryPanel.js` | 组织设置 + 订单交付面板 |
| `orderAdminApi.js` | Admin → BFF 的 delivery API |

### 3.4 SQL 迁移（均需手动执行，deploy 不跑）

| 迁移 | 内容 |
| --- | --- |
| `20261019_order_delivery.sql` | 交付主表 / Org / Order 目的地配置 |
| `20261103_order_delivery_stg2.sql` | stg2 编号、directory_scheme |
| `20261104_order_delivery_job_runs.sql` | 整 Job 运行表 |
| `20261109_order_delivery_job_retry_rules.sql` | `refresh_failed` 列 |
| `20261113_order_delivery_abaka.sql` | `data_order_delivery_batches`，`UNIQUE(bucket, prefix)` |

---

## 4. Organization：Luma vs Abaka

### 4.1 Profile 绑定

`organization_profile(org)` 优先级：

1. 已保存的 `order_delivery_config.customer_profile`（**首次保存后固定**，公司改名不改路由）
2. 否则按公司名 casefold：`abaka` / `abaka ai` → abaka；`luma` / `luma ai` → luma
3. 否则回退旧配置里显式的 `config.profile`

前端**没有** converter 下拉。版本串：Abaka = `abaka_verlet_v1`，Luma = `luma_mp4_v1`。

### 4.2 Abaka Org 配置字段

| 字段 | 说明 |
| --- | --- |
| `enabled` | 是否启用交付 |
| `bucket` / `prefix` | 客户目的地（testing 约定：`prismax-raw-abaka`，prefix 空） |
| `order_delivery_stg2_next_episode_id` | 下一 stg2 种子；可调小，入队时仍取 `max(seed, 同目的地已用最大号+1)` |
| `abaka.source_profile` | 默认 `verlet_mp4` |
| `abaka.assets_sha256` | converter/config/devices/vendor 全量摘要 |
| `abaka.kit_version` | 固定 `2.5.6` |
| `abaka.allow_outdated_kit` | 默认 `true`（旧 kit 告警可过） |

Abaka **不使用** Luma 的 uploader email overrides；保存时前端不回传 `profile`（防覆盖服务端绑定）。

### 4.3 UI 差异摘要

| 项 | Abaka | Luma |
| --- | --- | --- |
| 标题 | `Abaka · N rules applied` | `Luma · …` |
| Verlet 邮箱框 | 不显示 | 显示（optional） |
| Source 提示 | `Source: verlet_mp4` + 设备/任务随 converter 版本化 | 无 |
| 目录提示 | `<bucket>/stg2-000001/lerobot3/…` | `cam_high.mp4` 等 |
| Complete Order report | 有 | 无 |
| 小时数 | `validation.output_duration_seconds` | 原始 `duration_seconds` |

---

## 5. 单段交付数据流

### 5.1 入队与目录分配

触发方式：

- Admin 勾选 Episode → `POST …/order_delivery/run`（`episode_ids`, `refresh_failed`, `target`）
- Admin 整 Job → `POST …/job-runs`（`job_id`, `target`, `refresh_failed`）
- （可选）`DERIVED_READY` 后自动入队

目录号：

- 行内 `destination_episode_id` = 预留序号，**不是**成功计数
- 分配：`max(组织 stg2 种子, 该 bucket/prefix 下已有 stg2 最大值 + 1)`
- 持有组织行锁 + `pg_advisory_xact_lock('order_delivery:bucket/prefix')`
- 目录名：`stg2-%06d`（超过 999999 不截断）
- **序号不回退、不复用**；调小 next ID 只影响种子，不会覆盖已有目录

入队时把 `{profile, version, source_profile, abaka}` 写入行 `config` 快照。

### 5.2 状态机

```
not_queued（前端虚拟，无交付行）
    → pending → processing → succeeded
                    ↘ failed（或延迟回 pending 重试）
```

| 字段 | 含义 |
| --- | --- |
| `status` | pending / processing / succeeded / failed |
| `stage` | 失败阶段：eligibility / metadata / source / artifact_restore / transform / artifact_save / copy / worker；batch 另有 assemble |
| `attempts` | 尝试次数，上限 5 |
| `lease_token` / `lease_expires_at` | 租约（3 分钟，心跳 30s） |
| `copy_started` | 是否已开始写客户桶 |
| `files` | source / artifact / validation / copy_started / rules_policy 等 JSON |

### 5.3 `service.process()` 执行顺序

1. **claim**：组织 enabled、`attempts<5`、pending 到期或 processing 租约过期 → `attempts+1`，租约 3 分钟
2. **check_eligible** → **refresh_rules**（见 §6）
3. 若 `files` 空或仅 `rules_policy=saved`：`storage.snapshot` 固定源 generation，映射为 `input.mcap` / `high|left|right.mp4`
4. 有 `files.artifact` → **artifact_restore** 跳过转换；否则下载 → 转换 → **persist** 私有 ZIP → 写指针
5. 再 check_eligible，设 **`copy_started=true`**，**publish** 到客户桶（create-only，每文件前 `guard()`）
6. **finish**：episode 仍须 `DERIVED_READY`，否则 `ineligible`

**租约丢失**：抛 `lease_lost`（409），不写 failed，交 Cloud Tasks 重试。

**瞬时错误**（DeadlineExceeded、5xx、连接超时等）：指数退避 `min(3600, 30·2^min(attempts,7))` 秒再 pending。  
**非瞬时或 attempts≥5**：failed。

### 5.4 客户输出布局

每个 episode 的 packet **就是** `stg2-NNNNNN/` 根（无订单前缀、无客户 ZIP）：

```
<bucket>/<prefix?>/
  stg2-000001/
    lerobot3/          # data、videos、meta、README…
    supplement/        # sensors、urdf、frames/states/actions、manifest、SHA256SUMS、license…
    validation/        # report.txt / report.json / check_report.json…
  stg2-000002/
    …
  format.md
  delivery_manifest.json              # 整单最后上传（提交点）
  validation/delivery_report.json
  validation/delivery_report.txt
```

- 视频：libx264 crf 18，30fps，与 `high` 主相机逐帧对齐
- `info.json`：`codebase_version=v3.0`，`robot_type=yam_dual_arm`，状态/动作 14 维
- 状态 = follower，动作 = leader；T1 后夹爪单位为电机弧度
- **禁止**客户包内出现供应商名（`verlet` / `yun`）；命中则删包失败
- `succeeded` 行保存的 `files.validation` 含：kit 结果、warnings、`output_duration_seconds`、completion、task/device/camera/gripper 映射、outdated_kit 等

---

## 6. 重试与规则刷新（`refresh_failed`）

### 6.1 默认值（最终态）

| 入口 | 默认 |
| --- | --- |
| 后端 enqueue / start_job_run | `refresh_failed=True` |
| 前端 Retry rules | `Use latest rules (default)` → `true` |
| 清空选择后再选失败 EP | 重置为 `true` |
| 整 Job 且 `job_retry_rules_supported !== true` | 强制 `false`，禁用 latest |
| Job 处于 `preparing` | UI 跟随该 run 已保存的 `refresh_failed`，不可改 |

> 历史：11-10 引入整 Job `refresh_failed` 时默认曾是 `false`；11-16 起单段与整 Job **默认最新规则**。

### 6.2 语义（`repository._reserve`，仅对已有 `failed` 行）

```
refresh = refresh_failed AND NOT copy_started
```

| 情况 | 行为 |
| --- | --- |
| `refresh=True` 且未 copy | 换成最新 Org 配置 + 当前 worker bundle；source/task/duration 重读。config/source/task/duration **任一变化**或无 artifact → `files={}` 强制重转；全相同且有 artifact → **复用缓存** |
| `refresh=False` | 保留原 config/source/files；在 copy 前写入 `rules_policy='saved'`，阻止执行前自动刷规则 |
| `copy_started=True` | **无论选项**：保留原规则/源/文件，只能续传；整 Job 模式下计入 blocked（`Copying already started…`）；单段选 latest 可 409 `immutable_copy` |
| profile 切换且要 refresh | blocked：`converter_changed` |

重试后：`status=pending`，`attempts=0`，清错误，**目录 ID 不变**。

### 6.3 执行前 `refresh_rules`（仅 Abaka）

- 若 `rules_policy=='saved'` 或 `copy_started` → 直接返回
- 否则用当前 worker 的 `configured_options` 重建 config；有变化且租约有效、未 copy → 更新 config、`files={}`
- 作用：控制服务与执行服务滚动发布时，未 copy 的任务跟**实际执行 worker** 的 bundle，不因 Company 旧 hash 直接失败
- 「最新」= 已部署 bundle，**不联网**更新客户 kit（仍固定 2.5.6）

### 6.4 整 Job 准备

- `data_order_delivery_job_runs`；`/dispatch` 每次最多 5 批 × 100 EP
- `refresh_failed=true`：只刷新 failed 且未 copy 的行；pending/processing/succeeded → skipped；copy_started 失败 → blocked
- preparing 中换规则再提交 → 409 `job_busy`；同规则再提 → `existing: true`

---

## 7. Converter 内部业务逻辑

### 7.1 输入与 preflight

- 文件改名为 `<episode_id>.mcap` + `<episode_id>_{high,left,right}.mp4`
- CLI 固定传入：`--near-zero-rad`、`--completion-backoff-s`、`--dataset-name prismax-yam`、`--delivery-id`、`--id-prefix`、可选 `--allow-outdated-kit`
- 子进程超时 **1500s**（Cloud Run / Tasks 上限 1800s）
- 读取 topic：左右 leader/follower `joint_states`、`/task_info`、三路 `camera_info`
- 关节名须为 `joint1..6, gripper`，7 位有限、时间戳严格递增
- follower 6 关节须在 URDF limit ±1e-6 内

### 7.2 任务匹配

**非 BIO-NEW**：`config/tasks.json` 正则精确匹配（含同义词）；0 条或多条均报错。

**进入 BIO-NEW 题库**（离线 gzip，不联网、不模糊全库搜）：

- `/task_info` 任意字段含完整 `BIO-NEW-###`（可带 `-R`），或
- Order 快照 `task_id=131` / 名称为 Biology Lab（含 Bio lab）

规则要点：

- `BIO-NEW-1` ≡ `BIO-NEW-001`；`-R` 保留；不接受 BIO-GELLO / 裸数字
- 有编号：字典查候选；优先完整原始指令命中；否则在该编号候选内按**标题唯一**匹配（大小写/空白/冠词归一化）
- 无编号（仅 Biology Lab）：只允许完整指令精确查 `prompt_index`
- 多候选同名、历史版本、编号冲突、缺成功标准 → 明确报错；反向任务当前普遍缺独立成功标准，**不能直接交付**
- 21 条旧标题别名：`bio_new_task_name_aliases.json`；`match_method` 含 `exact_instruction` / `candidate_task_name` / `candidate_task_name_alias` / `unique_id`
- 题库规模：1711 正向 / 1084 反向；结果写入 `files.validation.task_mapping`

### 7.3 设备 / YAM4 映射

- `machine_id`：episode JSON 优先，否则 upload
- 先查 `sources.json` → `verlet_mp4.machines[id]`（`explicit_machine`）
- 未登记且 `source_profile==verlet_mp4` 且 machine_id 非空 → 默认机器 `57527d8e-…` / station `579c7b70` / 包 `verlet_yam4`（`user_requested_supplier_default`）
- **其他供应商或缺 machine_id 不走默认**，报 `device_mapping`
- 另有显式登记：`ca135dee-…`（用户确认）
- 写入 `files.validation.device_mapping`（原始 ID、参考 ID、匹配方式）

### 7.4 相机标定

策略：`camera_calibration_policy=mcap_intrinsics_shared_extrinsics`

| 部分 | 来源 |
| --- | --- |
| 外参 | 设备包共用（用户假设，非逐站实测）；仍校验刚体变换与坐标系 |
| 内参 / 畸变 / 尺寸 | **每段** MCAP `camera_info` 深拷贝；整段内不得变化；须与视频分辨率一致 |

三路：`high` / `left_wrist` / `right_wrist`。写入 `files.validation.camera_calibration`。

### 7.5 夹爪极限

| 情况 | 行为 |
| --- | --- |
| MCAP 已有合法 `gripper_limits` | 原样保留；不推断覆盖 |
| **完全缺失** | 解码循环中累计四路（左右 × leader/follow）min/max；每侧共同 min→**open**、max→**closed**；标记 `approximate` / `episode_observed_range` |
| 缺流 / 非有限 / min=max | 报错 |
| 多条冲突标定 | 报错 |

- 每段独立，不跨 episode，不再按 machine 借用旧标定
- build 归一化 leader 夹爪；T1 还原电机弧度并校验与 build 一致（atol 1e-7）
- 证据写入 `files.validation.gripper_calibration`

### 7.6 参考日期 `upload_created_at`

- 唯一来源：`data_uploads.created_at`（**不用** `uploaded_at` / `data_episodes.created_at`）
- 须带时区 ISO；经旧字段 `upload_time` 写入 `capture_start_utc`
- 语义：上传记录创建时间，**不是**采集时间；不影响 MCAP 相对轴与完成时间
- `files.validation.reference_date_source = data_uploads.created_at`

### 7.7 完成时间推断（最终态）

常量：`NEAR_ZERO_RAD=0.25`，`COMPLETION_BACKOFF_S=5.0`。  
只看 **左右 follower 关节 1–6**；**不含夹爪、不含 leader**。

```
assumed_completion(MCAP, start_ns, end_ns)
  │
  ├─ 遥测无效（无样本 / 非单调 / NaN）→ ValueError → 整集 FAILED
  │
  ├─ 阶段 1  follower_6of6_final
  │     末样本两侧 6/6 均 |q|≤0.25
  │     → 各侧「最终归零段」起点，取较晚者
  │     → completed_at_s = (晚者 − start)/1e9 − 5
  │     → ≥0 则成功
  │
  └─ 阶段 2  follower_5of6_last10_hold05   （仅阶段 1 失败后）
        统一时间轴；两侧同时 ≥5/6 near-zero
        从后往前找连续区间：
          · 起点 ∈ 最后 10 秒
          · 持续 ≥ 0.5 秒
          · completed ≥ 0
        → 命中则成功；否则 ValueError
        ※ 已删除「片段末尾 − 5s」第三级兜底
```

产物：`completion.json` → `conversion_summary` → `files.validation.completion`  
字段含 `method`、`completed_at_s`、`reset_start_s`、`joint_scope=follower_arms`、`inferred`、`outcome_assumption`（假设成功，非实测事件）。

### 7.8 转换流水线步骤

```
preflight（任务/设备/相机/夹爪/关节限位）
  → build_packet（lerobot3 T3 + supplement + completion）
  → prepare_yam_t1（升 T1，夹爪还原）
  → kit.py convert --deep
  → kit.py check --verify-sha
  → kit.py assemble（单包）
  → 供应商名扫描
```

- kit **2.5.6**；`C00` = 过旧 WARN；`allow_outdated_kit=false` 且存在 C00 → 失败
- 服务端再读 `validation/report.json` + `supplement/manifest.parquet`：须 PASS、FAIL=0；`output_duration_seconds = duration_ns/1e9`

---

## 8. Complete Order report

### 8.1 表 `data_order_delivery_batches`

- 关键约束：**`UNIQUE(bucket, prefix)`** — 同一目的地总清单只能属于一个 Order；另一 Order 接管 → `report_owner`（409）
- 字段：`order_key`、`bucket`、`prefix`、`revision`、`members`、`config`、`files`、`previous_files`、status / attempts / lease / 错误字段

### 8.2 请求规则

- 仅 Abaka + enabled；目的地与当前一致
- 冻结「当前所有 `blocked_reason is None`」的 episode（跨 Job/分页）
- 任一合格 EP 未 `succeeded` → `incomplete_order`（返回缺少数），**不发缺段总报告**
- 所有成员行 `config` 必须完全一致且 profile=abaka，否则 `batch_versions`
- 同成员重复点击 → 复用请求；成员变化且可替换 → `revision+1`
- 报告失败且未 `copy_started` 可重新冻结；已开始写入的失败批次只能按原成员恢复

### 8.3 执行

1. 校验每个冻结成员仍资格正常、succeeded、`digest(files)` 不变
2. `assets_sha256` 须等于当前 worker digest
3. 列远端 `*/supplement/manifest.parquet`；出现冻结外 packet → `batch_namespace`
4. 核 generation / size / CRC32C；只下载小文件（validation、manifest、SHA256SUMS、sensors）
5. `kit.py assemble`（此处不带 `--verify-sha`；deep/SHA 已在单段完成）
6. 发布 4 个根文件；**`delivery_manifest.json` 最后上传**（提交点）
7. 新版本只允许替换同 Order、generation 与 `previous_files` 一致的根报告；**episode 产物永不覆盖**

后续新增 EP 需 Admin **再次点击**生成新 revision；后台不静默更新旧报告。

---

## 9. 前端面板行为（最终态）

### 9.1 组织设置

- 启用开关、bucket、Next directory ID、Read highest ID from bucket（只扫 `stg2-*`）
- 读桶后表单可**调小** next ID，需保存才落库；后端不再 409 `seed_conflict`
- 入队冲突保护仍在：实际号 = `max(seed, 已用最大+1)`

### 9.2 订单面板

| 能力 | 行为 |
| --- | --- |
| Retry rules | 默认 latest；可选 original；preparing / 旧 worker 有特殊禁用逻辑 |
| 状态标签 | Not queued / Queued / Processing / Failed / Copied |
| Stage 标签 | eligibility、source、transform、copy、worker、metadata、artifact_restore、artifact_save、assemble |
| 小时 | Abaka：`output_duration_seconds`；提示 *Abaka hours use the converted output duration.* |
| Kit 详情 | 可展开：kit 版本、WARN、report.txt 路径 |
| Report 区 | 仅 Abaka；pending/processing 时按钮禁用；10s 轮询 |
| 分页 | 50 条；可查看历史目的地（只读重试） |

---

## 10. 部署与容量

| 项 | 值 / 说明 |
| --- | --- |
| 镜像 | `Dockerfile.abaka`，python 3.12-slim，ffmpeg，CPU torch 2.10 |
| testing 服务 | `app-prismax-order-delivery-abaka-beta` |
| 队列 | `order-delivery-abaka-beta`（完整资源路径） |
| 私有 artifact 桶 | `thepinai-order-delivery-abaka-beta`（**≠** 客户桶） |
| Cloud Run | concurrency=1，cpu=2，memory=8Gi，**max-instances=16**，timeout=1800s |
| CI | 同一 testing trigger；`_ORDER_DELIVERY_ABAKA_*` 为空则整段跳过 |
| 观测 | stdout JSON `event=abaka_stage_timing`（cache_restore / input_download / conversion_total / cache_save / customer_upload 等） |
| 传输 | 下载/上传各 3 并发；CRC 单次流式；空目录可跳过上传前 get_blob |

部署**不**自动：跑 SQL、选 EP、启用 Org。权限需含 Cloud SQL、源读、缓存读写、客户桶 stg2-* 创建与 4 根报告路径（更新根报告需受限 delete）。

---

## 11. 与 Luma 的边界（勿混测）

| Abaka 有 / 做 | Luma 有 / 做 |
| --- | --- |
| lerobot3 + kit 2.5.6 + Complete Order report | cam_*.mp4 + telemetry.webui.mcap 云内复制 |
| BIO-NEW / YAM4 / follower 完成时间 | Verlet 邮箱 overrides、LumaProfile.transform |
| 小时用转换输出时长 | 小时用原始 duration |
| 独立 py3.12 worker + 独立队列 | py3.9 控制/执行共 data-worker 系 |

同一套 Admin 面板按 `config.profile` 分支；改 Abaka 不应回归破坏 Luma。

---

## 12. 关键常量速查

| 常量 | 值 |
| --- | --- |
| 归零阈值 | 0.25 rad |
| 完成时间回退 | 5.0 s |
| 5/6 窗口 / 最短持零 | 最后 10 s / ≥0.5 s |
| Kit | 2.5.6 |
| 租约 / 心跳 | 3 min / 30 s |
| 最大 attempts | 5 |
| 子进程超时 | 1500 s |
| 下载/上传并发 | 3 |
| 目录格式 | `stg2-%06d` |
| 默认 machine | `57527d8e-…` → station `579c7b70` / `verlet_yam4` |
| Biology Lab task_id | 131（仅选解析器） |

---

## 13. 文档演进对照（Sprint25 三份分析）

| 阶段 | 文档 | Abaka 相关增量 |
| --- | --- | --- |
| 11-07~11-11 | `2026-11-12_…` | 整 Job `refresh_failed`（当时默认 false）；next ID 可调小；读桶建议值 |
| 11-13~11-16 | `2026-11-16_…` | Abaka 管线主功能：converter、BIO-NEW、YAM4、相机、夹爪推断、`upload_created_at`、batches 表、前端 report/kit/小时 |
| 11-16~11-18 | `2026-11-19_…` | 完成时间仅 follower + 两级推断（删 episode_end 兜底）；**默认 refresh=true**；timing 日志；max instances 16 |

本文以 **11-18 `origin/testing` 最终态** 为准；中间被覆盖的行为（如完成时间第三级兜底、重试默认 false）不再作为现行规则。

---

## 14. 相关路径索引

```
后端约定     app-prismax-rp-backend/app_prismax_data_worker/order_delivery/ABAKA.md
交付核心     …/order_delivery/{abaka,repository,service,artifacts,batches,dispatch,profiles}.py
Converter    …/abaka_converter/
Worker 入口  …/order_delivery_worker.py
BFF          …/app_prismax_user_management/order_management/order_delivery_routes.py
SQL          …/order_management/sql/20261113_order_delivery_abaka.sql 等
前端         app-prismax-rp/src/components/Admin/Orders/OrderDeliveryPanel.js
             …/orderAdminApi.js
```
