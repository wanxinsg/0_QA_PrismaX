# Data Delivery：交付整体流程，以及 Abaka 与 Aktoria 两种交付的差异

> 整理日期：2026-12-01（UTC+8）；**2026-12-02 补充 §6.1.1–§6.1.4（交付包目录树与样例）**。
> 代码依据：`app-prismax-rp-backend` `testing` 分支，`app_prismax_data_worker/{order_delivery,abaka_converter}`。
> 相关文档：
> - `abaka_delivery.md`：Abaka 交付的基线说明（整理于 11-19，对象是 Verlet YAM4）。
> - `Aktoria_delivery.md`：`9678ddc`→`24f000b`（11-28~11-29）共 9 个 commit 的逻辑分析（Yun 工位与 Aktoria 订单策略）。
> - 样例包：`0_QA_Assistance/AAA/stg2-048444`（§6.1 目录树据此展开）。

> 本文分三部分：
> - **第一部分（§1–§7）**：交付的整体流程，从订单取数、任务匹配、单段交付、转换流水线，到输出、整单报告和重试。其中 **§6.1** 展开单个 `stg2-*` 包内文件结构、`observation.state` 位置、parquet 打开方式，以及 **URDF 推算末端位姿（§6.1.5）**。
> - **第二部分（§8–§14）**：对比现有的两种交付——Abaka（Verlet）和 Aktoria（Yun 工位加组织 18 策略）。
> - **第三部分（§15–§17）**：对基线文档的修正、测试关注点、速查表。
>
> 说明：本文基于读代码和 diff 整理，没有连接数据库或实际运行流水线；§6.1 目录树对照本地样例包。

---

# 第一部分：交付整体流程

## 1. 概述

订单交付（Order Delivery）把已经处理好的 episode（状态 `DERIVED_READY`）转换成客户要求的格式，写入客户的 GCS bucket。目前有两套转换器：

| | Luma | Abaka |
| --- | --- | --- |
| 输出 | `cam_*.mp4` + `telemetry.webui.mcap` 复制 | 客户 kit（lerobot3 + supplement + validation），以 `stg2-NNNNNN/` 目录写入 |
| 小时数 | 原始 `duration_seconds` | 转换输出时长 `output_duration_seconds` |
| 整单报告 | 无 | 有（Complete Order report） |

本文只讨论 Abaka 这一套。Aktoria 交付不是第三套转换器，它运行的就是 Abaka 管线，详见第二部分。

Abaka 的特点：
- **输入**：原始 MCAP 加三路 MP4，不使用预览，也不使用 Luma 输出。
- **输出**：每个 episode 一个完整 packet，可选再生成整单根报告。
- **成功语义**：`succeeded` 表示在该配置下转换并上传成功，**不等于**最新版客户 intake 已经接受。

## 2. 端到端架构

```
Admin UI（OrderDeliveryPanel）
        │  orderAdminApi.js（Admin token）
        ▼
User-management BFF（order_delivery_routes.py，require_admin）
        ▼
控制服务（order_delivery_worker.py）
  · /internal/*   Admin 代理
  · /dispatch     Scheduler 每分钟：恢复单段 / 整单报告 / Job 准备
  · Repository    enqueue / reserve / claim / job-run / report
        │  Cloud Tasks（按 config.profile 路由，Abaka 走独立队列）
        ▼
Abaka 执行服务（Dockerfile.abaka，py3.12，ORDER_DELIVERY_EXECUTOR=abaka）
  POST /tasks/<delivery_id>   → service.process()        单段交付
  POST /batches/<batch_id>    → batches.process_batch()  整单报告
        │
        ├─ 读源 GCS（固定 generation + CRC32C）
        ├─ 私有 artifact bucket（ZIP 缓存，与客户桶不同）
        └─ 写客户 GCS（create-only：stg2-* 加 4 个根报告文件）
```

- **执行隔离**：`claim()` 带 `supported_profile`，Luma worker 不领 Abaka 行，反之亦然。每个 profile 每轮 sweep 最多 100 条，一个客户的队列故障不会堵住另一个客户。
- <span style="color:#cf222e">**执行方式（11-30 起可选）**：若 Abaka 服务设置了 `ORDER_DELIVERY_ABAKA_LONG_JOB`，`POST /tasks/<id>` 不再直接转换，而是只唤醒一个 Cloud Run Job 来跑，立即返回 `queued`。上图是未启用该变量时的路径，新路径见 §2.1。</span>
- **自动入队（可选）**：episode 到 `DERIVED_READY` 后可自动入队，需要 `ORDER_DELIVERY_ENABLED` 和 `ORDER_DELIVERY_AUTO_AFTER`。日常仍以 Admin 手动选 episode 或整 Job 为主。
- **部署不会自动**：跑 SQL 迁移、选 episode、启用 Organization。

### 2.1 长任务执行方式（11-30 新增，`89cbee0`、`0d4c42e`）

<span style="color:#cf222e">设置 `ORDER_DELIVERY_ABAKA_LONG_JOB` 后，转换从 Cloud Run 服务的请求内移到 Cloud Run Job。`/batches` 路径（整单报告）不变，仍在服务里执行；未设置该变量时，服务仍走上图的原路径。</span>

| <span style="color:#cf222e"></span> | <span style="color:#cf222e">以前</span> | <span style="color:#cf222e">现在（设置该变量后）</span> |
| --- | --- | --- |
| <span style="color:#cf222e">`/tasks/<id>`</span> | <span style="color:#cf222e">在请求内领行并转换，返回结果</span> | <span style="color:#cf222e">只调用 `wake_pool`，立即返回 `queued`</span> |
| <span style="color:#cf222e">谁来转换</span> | <span style="color:#cf222e">Cloud Run 服务实例</span> | <span style="color:#cf222e">Cloud Run Job `<服务名去掉 -beta>-long`</span> |
| <span style="color:#cf222e">单次上限</span> | <span style="color:#cf222e">服务 `--timeout=2700`（45 分钟），转换 40 分钟</span> | <span style="color:#cf222e">Job 任务 `--task-timeout=10800s`（3 小时），转换 90 分钟</span> |
| <span style="color:#cf222e">并发</span> | <span style="color:#cf222e">服务 `max-instances` 默认 200</span> | <span style="color:#cf222e">Job `--tasks=200 --parallelism=200`；服务实例上限也是 200</span> |
| <span style="color:#cf222e">CPU</span> | <span style="color:#cf222e">服务默认 2</span> | <span style="color:#cf222e">服务和 Job 默认 8，内存 8Gi</span> |
| <span style="color:#cf222e">失败重试</span> | <span style="color:#cf222e">Cloud Tasks 重投</span> | <span style="color:#cf222e">Job `--max-retries=0`；靠数据库租约过期后被下一次 Job 接手</span> |

<span style="color:#cf222e">**运行过程。**</span>

1. <span style="color:#cf222e">每次 Cloud Tasks 打到 `/tasks`，服务调用 `wake_pool`。它先取数据库咨询锁（避免并发启动）；若最近一次 Job 执行仍在运行就跳过；否则按"可派发行数和 200 取小"的任务数启动 Job。</span>
2. <span style="color:#cf222e">Job 里每个任务循环：在事务里用 `FOR UPDATE SKIP LOCKED` 领一行，调用 `process(..., claimed_row=row)`；没有可领的行就退出。</span>
3. <span style="color:#cf222e">任务运行约 1 小时后不再领新行；加上一次最长 90 分钟的转换和上传，总时长仍在 3 小时以内。</span>

<span style="color:#cf222e">**需要注意的行为。**</span>

- <span style="color:#cf222e">**Cloud Tasks 看不到交付结果。** `/tasks` 只要唤醒成功就返回 200，哪怕这一行并不可派发。排查失败要看数据库行状态和 Job 日志，不能看 Cloud Tasks 的重试记录。</span>
- <span style="color:#cf222e">**恢复靠租约。** Job 任务崩溃后，行的租约（3 分钟）过期，下一次 Job 才会接手。尝试次数仍受 5 次限制（§7）。</span>
- <span style="color:#cf222e">**同一时间只有一个 Job 执行。** 执行期间新入队的行，要等当前执行结束后的下一次唤醒；执行内的任务在 1 小时内还会继续领新行。吞吐会受这个节奏影响。</span>
- <span style="color:#cf222e">**没有重复领取。** `SKIP LOCKED` 保证多个任务不领同一行。</span>
- <span style="color:#cf222e">**资源与权限。** 满配时 Job 约 200 × 8 vCPU，服务最大也是 200 个 8 vCPU 实例。我没有核对项目的 Cloud Run 配额。`wake_pool` 通过运行时的 service account 调 Cloud Run Admin API 读取并运行 Job，需要相应 IAM 权限，缺少时 `/tasks` 会报错并由 Cloud Tasks 重投。这些都只是代码推断，没有在环境里验证。</span>
- <span style="color:#cf222e">**没有测试。** 4 个 commit 没有给 `long_runner.py` 增加任何测试。</span>

## 3. 取数：取哪些 episode、怎么确定 task

### 3.1 订单下有哪些 episode

`repository.py` 里有一段共用 SQL（`EPISODES`），所有入口都用它：

1. **订单成员取两个来源的并集**：
   - 订单下未删除的 Job → Job 下的上传（`data_uploads`）→ 上传里的 episode（`data_episodes`）；
   - 订单手工追加的 episode（`data_order_additional_episodes`）。
2. **关联表**：`data_uploads`（上传者、机器、上传记录创建时间）、`data_tasks`（任务名取 `scenario`）、`data_machines` 与 `data_sample_machines`（机器型号是否匹配）、`data_order_items`（task 是否在订单里）、`data_order_reported_episodes`（是否被报坏数据）。
3. **task_id** 取 `COALESCE(episode.task_id, upload.task_id)`：episode 上有就用，否则用上传上的。

### 3.2 一个 episode 能不能交付（`blocked_reason`）

必须同时满足：订单状态是 `production` 或 `delivering`；episode 是 `DERIVED_READY`；未被报坏数据；task 在订单的 `data_order_items` 里；机器型号与订单一致；有任务名且时长大于 0；raw 的 bucket、MCAP 路径和视频目录路径齐全。不满足的进入 `blocked`。

### 3.3 取多少个 episode

**系统没有预设的数量上限或目标值，不会按订单的采购数量或时长去决定取多少。** 数量由触发方式决定：

| 触发方式 | 候选 episode | 数量限制 |
| --- | --- | --- |
| Admin 勾选 episode（`enqueue`） | 所选 episode | 一次 1~500 个，会去重排序 |
| Admin 提交整个 Job（`start_job_run`） | Job 下全部 episode | 无总数上限，分批处理 |
| 自动入队（`enqueue_episode`） | 单个刚到 `DERIVED_READY` 的 episode | 一次一个；未配置 `ORDER_DELIVERY_AUTO_AFTER` 则不入队，早于截止时间的 episode 被跳过 |

整 Job 的分批规则：提交时记录一个水位线（当前 `data_episodes` 的最大 `episode_id`）；`/dispatch` 每轮最多处理 5 批、每批 100 个，按 `episode_id` 升序、不超过水位线、且 `created_at` 不晚于提交时间。因此提交之后才新增的 episode 不会进入这次运行。

候选 episode 还要过 §3.2 的资格检查；已有非 `failed` 交付行的会进入 `skipped`，不会重复入队。订单里的 `data_order_items` 只用来判断 task 在不在订单里，不限制交付数量。

### 3.4 task 的确定

| 情形 | 做法 |
| --- | --- |
| **非 Biology**（11-22 `270a129` 起） | 入队和执行前，按 episode 当前 `task_id` 查 `data_tasks.scenario` 与 `data_tasks_abaka`（`task_text`、`task_family`、`success_predicate`、`instruction_variants`、`annotation_model`），存入 `config.database_task`。转换时取 MCAP `/task_info` 的录制文字，必须落在候选标题内（`scenario`、`task_text`、`instruction_variants`，以及代码里 `RECORDED_TITLES` 补充的旧标题），否则报 `TaskMismatch`。task 49 的 "Ensure LiPo voltage with multimeter" 例外，走 `tasks.json` 的专门条目。<span style="color:green">**task 155（Verlet "Others"，`verlet_others.py`）**：在 `episode_task()` 中最先判断（先于 Bio / 非 Bio 分支），取 `/task_info` 的录制文字按正则匹配 `verlet_155_review.json`；若无匹配且 `order_key == 73`，再从 `ord73_verlet_155_instructions.json` 按原始文字精确查找（12-08 `27414795` 新增）；仍无结果则报 `TaskMismatch`。</span> |
| **Biology**（`task_id == 131`，或任务名为 biology lab / bio lab） | 走 BIO-NEW 离线题库（`bio_tasks.py`）：靠 `/task_info` 里的 `BIO-NEW-###`，或订单快照里的 task 131，再按指令或标题唯一匹配；多候选、有历史版本、编号冲突、缺成功标准都直接报错 |

<span style="color:#cf222e">此外还有一个只对 **Order 73** 生效的前置规则（11-30 `442fb6f`）：Order 73 里 Verlet 的 Biology Lab 录制，如果 episode 在已审核清单（2230 个）里，直接使用 Google Drive 任务工作簿里审核过的任务定义，**优先于**上面两种方式。详见 §3.5。</span>

<span style="color:#cf222e">优先级（从高到低）：Order 73 审核清单 → 非 Bio 的数据库定义 → Bio 的 BIO-NEW 题库。</span>

入队后 `task_id` 发生变化会报 `task_definition`，需要 refresh。

### 3.5 Order 73 审核清单与 7 个 Bio Lab 任务（11-30 新增，`442fb6f`、`e0153e0`、`89cbee0`）

<span style="color:#cf222e">**Order 73 的 Drive 审核清单。** 新增 `converter/verlet_drive_tasks.py`，并带两份数据文件：</span>

- <span style="color:#cf222e">`ord73_verlet_drive_episodes.csv`：2230 个 episode，每个对应一个任务键和一个 `/task_info` 哈希。</span>
- <span style="color:#cf222e">`ord73_verlet_drive_tasks.json`：67 个任务键，指向 4 本 Drive 工作簿（B3、B3R、B5、B5R），每本都固定了文件 ID 和版本。</span>

<span style="color:#cf222e">`build_packet.episode_task` 会先调用 `reviewed_drive_task`，命中就直接返回，不再走 Bio 题库或数据库定义。</span>

<span style="color:#cf222e">**触发条件与校验：**</span>

1. <span style="color:#cf222e">`order_key` 必须是 73，且 `package_episode_id` 在清单里；否则返回空，走原来的路径。</span>
2. <span style="color:#cf222e">命中清单后，uploader 必须是 `1713449`，平台任务必须是 131，否则抛 `ValueError`。</span>
3. <span style="color:#cf222e">把 `/task_info` 按固定格式序列化后算 SHA-256，必须与清单里的哈希相同，否则抛 `ValueError`。这一步保证录制后任务信息被改过的 episode 不会沿用旧的审核结论。</span>

<span style="color:#cf222e">校验失败不会静默回退到别的任务来源，episode 会在预检阶段失败。</span>

<span style="color:#cf222e">**输出。** 返回任务文本、任务族、成功标准、两条指令变体（任务文本和操作步骤），以及带 Drive 文件、工作簿版本、行哈希的溯源信息。`abaka.py` 只在 `order_key == 73` 时把它写进 episode 元数据，其他订单的元数据不变。</span>

<span style="color:#cf222e">**供应商名问题（`e0153e0`）。** `442fb6f` 把 `annotation_model` 写成"Verlet operator workbook on Google Drive"，而这个字段会进客户包的 `annotations.json`。按 §6.1 的供应商名扫描，这会让客户包校验失败。`e0153e0` 把它改成中性的"Versioned operator task workbook on Google Drive"，Drive 文件和版本只留在内部的 `files.validation.task_mapping`。这条结论来自代码阅读，我没有实际跑过 `442fb6f` 的版本。这两个 commit 应当一起部署。</span>

<span style="color:#cf222e">**测试覆盖。** 新增 `test_verlet_drive_tasks.py`，2 个用例：清单规模与方向、批次对应；订单、episode、uploader、平台任务、哈希被改动时拒绝复用。没有端到端用例覆盖"清单任务经转换后通过客户包校验"。</span>

<span style="color:#cf222e">**7 个 Bio Lab 任务放行（`89cbee0`）。** `bio_new_tasks.json.gz` 里 7 个任务的交付字段改成了 Drive 工作簿"Task Instances"里的英文版本：</span>

| <span style="color:#cf222e">任务</span> | <span style="color:#cf222e">原来的待审原因</span> | <span style="color:#cf222e">现在</span> |
| --- | --- | --- |
| <span style="color:#cf222e">`BIO-NEW-1547`、`1644`、`1645`、`1646`、`1648`、`1649`</span> | <span style="color:#cf222e">`unspecified_source_review_required`</span> | <span style="color:#cf222e">无</span> |
| <span style="color:#cf222e">`BIO-NEW-957`</span> | <span style="color:#cf222e">`former_id_reused_as_current_id`、`website_language_instruction_discrepancy`</span> | <span style="color:#cf222e">仅剩 `former_id_reused_as_current_id`</span> |

<span style="color:#cf222e">`resolve_bio_task` 会拒绝带有 `VERSION_REASONS` 之外的待审原因的任务，所以这 7 个任务以前一进来就失败，现在能通过。另外：</span>

- <span style="color:#cf222e">指令变体从 3 条变成 2 条（任务文本和分步格式）。校验允许 2 到 5 条。</span>
- <span style="color:#cf222e">溯源信息里新增 Drive 文件、工作表、行哈希。</span>
- <span style="color:#cf222e">`bio_new_tasks.manifest.json` 更新了运行时哈希，并新增 `task_review_workbook` 字段。已有的测试会校验这个哈希，改过数据而不更新 manifest 会失败。</span>
- <span style="color:#cf222e">这 7 个任务属于共用的 Bio 题库，所以**不限于 Order 73**。以前因这 7 个任务失败的其他订单的行，现在可以交付。</span>

### 3.6 12-08 新增：task 155 Order 73 回退 与 Verlet 关节时间戳去重

<span style="color:green">**task 155 Order 73 精确文本回退（`27414795`）。** `episode_task()` 在处理 `platform_task_id == 155 AND capture_profile == verlet_mp4` 时调用 `verlet_others.recorded_others_task()`。原逻辑要求录制文字恰好命中 `verlet_155_review.json` 中某一条目的正则 `match` 字段（唯一匹配），否则报 `TaskMismatch`。</span>

<span style="color:green">Order 73 存在一批 task 155 录制文字无法命中任何正则的 episode（内容符合实际任务，但表达方式未被正则覆盖）。新增 `config/ord73_verlet_155_instructions.json`，存储这些 episode 的精确指令文本到任务定义的映射。`recorded_others_task()` 新增 `order_key` 参数（由 `build_packet.episode_task()` 传入 `row.get('order_key')`），当正则匹配为零条目且 `order_key == 73` 时，查询该 JSON 文件；仍未命中才抛 `TaskMismatch`。</span>

<span style="color:green">**优先级更新（含 12-08）：** Order 73 Bio 131 Drive 清单 → task 155 正则匹配 → task 155 Order 73 精确回退 → 非 Bio 数据库定义 → Bio BIO-NEW 题库。</span>

<span style="color:green">**Verlet 关节时间戳去重（`29c87466`，`[skip ci]`）。** Verlet 录制的 MCAP 中，部分关节 topic 会出现多条消息具有相同 `header.stamp`（即 ROS 时间戳相同），导致后续"strictly increasing timestamps"校验失败。</span>

<span style="color:green">新增 `episode_messages(stream, topics, capture_profile)` 函数（`build_packet.py`），行为如下：</span>

<span style="color:green">

| 情形 | 行为 |
| --- | --- |
| `capture_profile != 'verlet_mp4'` | 直接透传，原样 `yield` 所有消息 |
| `capture_profile == 'verlet_mp4'` | 仅对 `ARM_TOPICS`（关节 topic）去重：每个 topic 维护一个已见时间戳集合；相同时间戳的第二条及之后的消息被丢弃（计数写入日志），第一条保留 |
| 相机及其他 topic | 不去重，原样透传 |

</span>

<span style="color:green">`read_mcap()` 新增 `capture_profile` 参数，改用 `episode_messages()` 替代原来直接调用 `make_reader().iter_decoded_messages()`。调用链同步更新：`convert_abaka.inspect_episode()` 和 `prepare_yam_t1.main()` 均已传入 `capture_profile`。**Yun RealSense / ZED 路径不受影响。**</span>

<span style="color:green">**测试覆盖（`test_gripper_calibration.py`）。** 新增 `test_verlet_keeps_first_joint_sample_per_topic_before_measuring_ranges`：构造每个 gripper topic 三条消息（时间戳 `1→2→1`，value `2→3→9`），调用 `read_mcap(..., capture_profile='verlet_mp4', collect_gripper_ranges=True)`，断言：（1）各 topic 只保留时间戳 1 和 2 的两条（value `2、3`，重复的 `9` 丢弃）；（2）夹爪范围统计 `sample_count=2`、`max_rad=3`；（3）相机帧数不受影响；（4）同一路径不加 `capture_profile` 时，原路径遇到重复时间戳仍抛"strictly increasing timestamps"。</span>

### 3.7 Order 73 Bio 131 分类标注（12-02 `bdbd6f33`）

<span style="color:green">**背景。** 此前 Order 73 下 task 131（Biology Lab）所有 episode 都走 BIO-NEW 题库（`bio_tasks.py`）。12-02 `bdbd6f33` 把其中一批已审核的 episode 改走数据库定义路径，并统一使用标准化的类别级任务文本。</span>

<span style="color:green">**核心数据。** `order_delivery/data/order73_bio131_episodes.txt`：每行一个 `episode_key` 整数，表示该批已确认 episode。</span>

<span style="color:green">**`uses_database_task(row)`（新函数，`abaka.py`）：**</span>
- <span style="color:green">非 Bio 任务：直接返回 `True`（走数据库）。</span>
- <span style="color:green">Bio 任务：仅当 `organization_id == 15`（Abaka）AND `order_key == 73` AND `task_id == 131` AND `episode_key` 在白名单中，才返回 `True`；否则 `False`（走 BIO-NEW 题库）。</span>

<span style="color:green">**`order73_biology_definition(scenario)`（新函数）：** 返回 `annotation_scope = 'order73_bio131_category'` 的统一定义：任务文本为"Carry out the assigned biology lab task with the materials at the workstation."，含 3 条 instruction_variants，`task_family = 'tool_use'`，`annotation_model = 'OpenAI GPT-6 (Codex)'`。</span>

<span style="color:green">**`repository.py` `abaka_database_task()`：** task 131、scenario 'Biology Lab' 时，若 `uses_database_task(row)` 为 True，返回 `order73_biology_definition()`，不再查 `data_tasks_abaka`。</span>

<span style="color:green">**`build_packet.py` `episode_task()`：** 命中 `annotation_scope == 'order73_bio131_category'` 时，取 `/task_info.task_description` 作为录制提示词（代替 `task_name`），用 `task_id=131` 配对数据库定义，`match_method` 记为 `'order73_bio131_category'`。</span>

<span style="color:green">**优先级更新。** Order 73 Bio 131 白名单 → Drive 审核清单（§3.5，`order_key=73 AND platform_task_id=131`） → BIO-NEW 题库。白名单 episode 不再进入 Drive 清单路径。非白名单、非 Drive 清单的 Order 73 Bio 131 episode 仍走 BIO-NEW。</span>

<span style="color:green">**测试覆盖。** `test_bio_task_mapping.py` 新增 `test_order73_biology_uses_database_only_for_the_recorded_cohort`：白名单内 episode 使用数据库定义，白名单外（`order_key=77`、其他 `organization_id`、不在列表的 `episode_key`）不走此路径；`task_description` 被用作录制提示词；`match_method` 为 `'order73_bio131_category'`。</span>

### 3.8 Verlet "Others"（task 155）供应商审核映射（12-02 `58663b01` → 12-07 `a782b25e`）

<span style="color:green">**背景。** Verlet 录制的 task 155（平台名 "Others"）录制文字多样，之前无法与数据库任务定义对应。12-02 `58663b01` 引入 `verlet_others.py` / `verlet_others.json`，12-07 `a782b25e` 加入了供应商人工审核的分组索引，使任务定义具备可溯性。</span>

<span style="color:green">**路由入口。** `build_packet.episode_task()` 最先判断 `platform_task_id == 155 AND capture_profile == 'verlet_mp4'`，调用 `recorded_others_task(task_info, tasks, episode_id=..., upload_id=..., order_key=...)`，早于 Bio / 非 Bio 分支。</span>

<span style="color:green">**数据文件：**</span>
| <span style="color:green">文件</span> | <span style="color:green">内容</span> |
| --- | --- |
| <span style="color:green">`config/verlet_others.json`</span> | <span style="color:green">100+ 条任务定义，每条含 `recorded_title`、`task_family`、`task_text`、`success_predicate`、`instruction_variants`；按 `title_key(recorded_title)` 建索引</span> |
| <span style="color:green">`config/verlet_155_review.json`</span> | <span style="color:green">供应商人工审核的分组定义（`a782b25e` 新增），`group_id → {recorded_title, ...}`</span> |
| <span style="color:green">`config/verlet_155_episode_index.csv`</span> | <span style="color:green">已审核 episode 索引（`a782b25e` 新增），`episode_id, upload_id, group_id`</span> |
| <span style="color:green">`config/ord73_verlet_155_instructions.json`</span> | <span style="color:green">Order 73 精确文本回退表（12-08 `27414795` 新增，§3.6）</span> |

<span style="color:green">**`recorded_others_task()` 匹配顺序（含三次更新后完整状态）：**</span>
1. <span style="color:green">从 `/task_info` 取录制文字（优先 `task_description`，次 `task_name`），去掉 `LOGS-` 前缀及方向后缀。</span>
2. <span style="color:green">**供应商审核分组**（`a782b25e`）：先查 `verlet_155_episode_index.csv` 是否命中该 episode；再查该 upload × title 组合是否命中某组；再按 title 查所有候选组。命中唯一组且组内无 `needs_review` 标记则返回。多候选或方向未确认则报 `TaskMismatch`。</span>
3. <span style="color:green">**`verlet_others.json` 正则匹配**：已审核分组未命中时，按 `title_key` 在 `verlet_others.json` 里查找。</span>
4. <span style="color:green">**Order 73 精确回退**（`27414795`）：正则匹配结果为零条且 `order_key == 73` 时，查 `ord73_verlet_155_instructions.json`；仍无结果才报 `TaskMismatch`。</span>

<span style="color:green">**`abaka.py` metadata**：source_profile 为 `verlet_mp4` 且 `task_id == 155` 时，将 `upload_id` 写入 episode 元数据，供转换器查审核索引。</span>

<span style="color:green">**测试覆盖（`a782b25e` 新增 `test_verlet_supplier_review.py`）：** 覆盖审核分组命中、upload × title 歧义、`needs_review` 拒绝、episode 与 upload 对应校验。</span>

## 4. 单个 episode 的交付流程（`service.process`）

### 4.1 执行顺序

1. **claim**：组织已启用、`attempts < 5`、pending 到期或 processing 租约过期，取到后 `attempts + 1`，租约 3 分钟（心跳 30 秒）。
2. **eligibility**：`check_eligible` 复核资格。
3. **来源确认**：`confirm_source` 确定采集来源（见 §10.2）。
4. **metadata**：`refresh_rules` 按当前 worker 的 bundle 重建规则，并生成转换元数据。
5. **source**：`snapshot` 固定源 MCAP 与三路 MP4 的 generation；下载输入。
6. **有缓存 artifact → `artifact_restore`**，跳过转换；**否则 `transform` → `artifact_save`**，转换后存入私有缓存。
7. **copy**：再次复核资格，置 `copy_started=true`，create-only 上传到客户桶，每个文件前复查租约和资格。
8. **finish**：episode 仍须 `DERIVED_READY`，否则 `ineligible`。

租约丢失会抛 `lease_lost`（409），不写 `failed`，交给 Cloud Tasks 重试。

### 4.2 状态机

```
not_queued（前端虚拟，无交付行）
    → pending → processing → succeeded
                    ↘ failed（瞬时错误则延迟回 pending 重试）
```

### 4.3 阶段名（`error_stage`）的含义

`error_stage` 记录**失败时程序正好执行到哪一步**：`process()` 在每一步开始前给变量 `stage` 赋值，出错时写进交付行。它标记失败位置，不是"已完成的步骤"。

| 阶段名 | 这一步在做什么 | 典型错误码 |
| --- | --- | --- |
| `eligibility` | 起始阶段，检查订单与 episode 仍然合格；入队后 `task_id` 变化也在此报。<span style="color:green">**12-02 `a4d4a8a6`**：Org 15/18 下还查 `data_video_duplicate_reviews`，score=100 的 episode 报 `duplicate_video`，不再继续交付。</span> | `ineligible`、`task_definition`、<span style="color:green">`duplicate_video`</span> |
| `source`（第一次） | Abaka 来源确认；已 `copy_started` 却没有原始 artifact 也在此报 | `source_not_found`、`artifact_missing` |
| `metadata` | 重建规则并生成转换元数据（设备绑定、上传记录创建时间、任务定义） | `device_mapping`、`episode_metadata`、`task_definition`、`assets_version` |
| `source`（第二次） | 固定并下载源文件，含 MCAP generation 变化检查 | `source_missing`、`camera_name`、`ambiguous_files`、`source_changed` |
| `artifact_restore` | 从私有缓存还原，跳过转换 | 缓存缺失或校验失败、`assets_version` |
| `transform` | 调用 converter 子进程，包含转换层的全部阶段（见 §5） | `abaka_validation`、`task_mismatch`、`worker_runtime`、<span style="color:#cf222e">`conversion_timeout`（转换超过时限）</span> |
| `artifact_save` | 把转换结果存入私有缓存（ZIP）并写缓存指针 | 存储或网络错误 |
| `copy` | 写客户桶。此后规则不能再刷新 | 目录冲突、上传失败、`lease_lost` |
| `worker` | 调度器兜底标记：`processing` 但租约过期且 `attempts >= 5`，标 `failed`，错误码 `interrupted`，提示到 Admin 重试 | `interrupted` |
| `assemble` | 仅整单报告：下载小文件并运行 `kit.py assemble`，生成总清单和根报告 | `abaka_validation` |

注意：`source` 与 `metadata` 各出现两次，判断问题要结合错误码和错误信息，不能只看阶段名。

## 5. 转换流水线（`transform` 阶段内部）

`transform` 阶段调用一次 converter 子进程（`order_delivery/abaka.py` → `convert_abaka.py`）。子进程内还有一层自己的阶段名，记录在 `conversion_summary.json` 的 `episodes[pid].stage`。转换失败时，worker 取出失败的 episode 和阶段，拼成 `Episode <id>, <stage>: <error>`，错误码为 `abaka_validation`（任务不匹配为 `task_mismatch`）。

### 5.1 进入 converter 之前（worker 侧）

1. 下载输入并改名为 `<episode_id>.mcap`、`<episode_id>_{high,left,right}.mp4`。
2. 生成元数据 `episodes_meta.json`：设备绑定、上传记录创建时间、平台 task_id 与任务名、数据库任务定义（非 Bio）、Aktoria 开关等。
3. 拼命令行：`--device-package`、`--near-zero-rad 0.25`、`--completion-backoff-s 5.0`、`--dataset-name prismax-yam`、`--id-prefix`；Aktoria 加 `--aktoria-main-60fps`；可选 `--allow-outdated-kit`。<span style="color:#cf222e">子进程超时现为 **90 分钟**（11-23 `e24218f` 起为 40 分钟，11-30 `89cbee0` 改为 90 分钟），超时报 `conversion_timeout`。基线文档里的 1500 秒已过时。</span>

### 5.2 converter 内部阶段总览

```
convert_abaka.py
  ├─ 全局检查（一次性）
  ├─ preflight             逐 episode：输入 / 标定 / URDF / 任务
  ├─ build                 build_packet.py      → T3 packet
  ├─ t1                    prepare_yam_t1.py    → T1 packet
  ├─ customer_validation   kit.py convert --deep
  ├─ integrity             kit.py check --verify-sha
  ├─ assemble              kit.py assemble（本批所有 packet）
  └─ 终检与发布             供应商名扫描、校验 manifest、改名为最终目录
```

任何一个 episode 在 `preflight` 到 `integrity` 这五步失败，该 episode 记为 `FAILED` 并带阶段名，**整批不发布最终目录**。

**全局检查**：
- 输出目录和 work 目录必须是新的且互相分离；客户 kit 有效；`ffmpeg` 与 `ffprobe` 可用。
- 设备包正好有一个 URDF，并含 `cameras.json`、`profile.json`。
- `profile` 的 conventions 必须与当前 YAM T1 适配器一致：关节单位 rad、`yam_zero`、直接左右 joint1–6 映射；夹爪输入单位按 rig 不同（Verlet `motor_radians`，RealSense `normalized`，ZED `mixed`）。
- 相机记录必须是 3 路（`high`、`left_wrist`、`right_wrist`），坐标系唯一，外参是刚体变换；URDF 含所需 link，所有 mesh 必须是设备包 `meshes/` 下的相对路径。
- 元数据必须有 `supplier_names`；输出目录名不得含供应商名；episode ID 必须是非空数字且不重复。

**阶段 1 `preflight`**（逐 episode）：

| 检查项 | 内容 |
| --- | --- |
| 输入文件 | 找到 MCAP 和 high、left、right 三路 MP4 |
| 工位与 rig | episode 的 station 在 profile 覆盖范围内；rig 与设备包一致且受支持 |
| 参考日期 | `upload_time`（来自 `data_uploads.created_at`）必须是有限正数 |
| 夹爪标定 | 有合法 `gripper_limits` 则原样解析；没有则在读 MCAP 时累计极值推断；校验端点有限且不相等，元数据与 MCAP 一致 |
| 读 MCAP | 解码关节、`/task_info`、三路 CameraInfo；检查关节名和维度；相机内参整段内不得变化。<span style="color:green">**Verlet 专属（12-08 `29c87466`）**：读 MCAP 时先经 `episode_messages()` 过滤，同一关节 topic 相同 header 时间戳的重复消息仅保留首条（计数写日志），防止后续"strictly increasing timestamps"报错。Yun 路径不受影响。</span> |
| 任务 | 取录制文字匹配任务，写 `task_mapping` 证据。<span style="color:green">**task 155 Order 73（12-08 `27414795`）**：正则无匹配时额外查 `ord73_verlet_155_instructions.json` 精确文本（详见 §3.6）。</span> |
| 相机 | 内参、畸变、尺寸取自 MCAP CameraInfo；视频分辨率须与标定一致。<span style="color:green">**`station_package_optics` 策略（12-07 `1bf7dc93`）**：使用 `station_calibration_v1/delivery_cameras.json` 中的 fitted 外参/内参；从 MCAP 验证分辨率一致，录制 CameraInfo 存入 `sensors.json extra.recorded_camera_info` 供溯源（详见 §10.5）。</span> |
| 关节限位 | follower 左右 joint1–6 必须在 URDF 限位 ±1e-6 内，否则失败 |
| <span style="color:green">工位身份绑定</span> | <span style="color:green">**12-07 `1bf7dc93`**：若工位目录含 `calibration.json`，在 preflight 前调用 `bind_recording()`，从 MCAP metadata `station` 字段读取工位 ID 和 `calibration_package_id`，选取对应的 `station_calibration_v1/` 子包；校验 URDF 和相机文件哈希与索引一致，`device_mapping` 写入 `schema_version`、`station_id`、`pose_source`、`urdf_sha256` 等字段。详见 §10.5。</span> |

**阶段 2 `build`**（`build_packet.py`，输出 **T3** packet）：
1. 读 MCAP，确定相机时间线。
2. 以主相机（`high`）帧为基准，截取"所有关节流和所有相机都已有数据"的区间，区间外的帧丢弃。
3. 推断完成时间 `completed_at_s`（只看 follower 关节 1–6，两级推断，结果假设为成功）。
4. 其余相机按"采集时间最近"选帧，记录偏移和复用帧数。
5. 关节状态和动作按零阶保持对齐到每个主相机帧；leader 夹爪按标定归一化，越界超过 1% 拒绝。
6. 视频用 ffmpeg 重新编码（libx264、crf 18），每路相机与主相机逐帧对应；任何一路编码失败整体失败。
7. 写 LeRobot v3.0 和 `supplement/`（frames、states、actions、`sensors.json`、`vector_map.json`、episode 与 annotations 等）。
8. 供应商名扫描，命中则删除整个 packet。

**阶段 3 `t1`**（`prepare_yam_t1.py`，T3 升 **T1**）：
T1 是客户 kit 规范里的数据等级（T1、T2、T3），要求机器人有 URDF 运动学，并带关节角、原生频率的指令和状态、`vector_map`、`control_rate_hz`、`action_convention` 等字段。本阶段做的事：
- 校验向量顺序、关节名，以及夹爪端点与 build 阶段一致（误差 1e-7）。
- 逐侧核对时间戳严格递增、follower 越 URDF 限位个数、follower 夹爪越界比例（超过 1% 失败）。
- 把动作里的夹爪从归一化还原为电机弧度（RealSense 例外，保持 0/1 归一化），重算 `actions.parquet`、`stats.json` 与 `meta/episodes` 的统计。
- 写 `tier=T1`、`control_rate_hz`、`action_convention`，更新 `sensors.json`、`vector_map` 和 README。
- 去掉无条件写入的 `pose_not_computable`，再做供应商名扫描，重算 `SHA256SUMS`，写 `evidence.json`。
- <span style="color:green">**夹爪范围自适应（12-04 `f9113750`）**：新增 `observed_range_if_outside(declared, feedback, motor_commands, native_bounds)` 函数。若 feedback 和 motor_commands 中超出声明端点 ±2% 窗口的样本超过 1%，则将范围扩展至实际观测极值；否则保持声明端点。常量端点（所有样本相等）报错。这使得标定值偏小时仍能通过交付，而不是直接失败。</span>
- <span style="color:green">**gripper_calibration 回流（12-04 `f9113750`）**：`convert_abaka.py` 在 T1 完成后从 `evidence.json` 读取 `gripper_calibration`，写回 `rows[pid]`，使外层 worker 能在 `files.validation` 中记录最终夹爪标定信息。</span>

常见失败：维度或关节名不符、夹爪端点不一致、follower 越界超过 1%、RealSense 时间戳冲突、`assert` 失败、供应商名命中。

**阶段 4 `customer_validation`**（`kit.py convert --deep`）：调客户 kit（2.5.6）把 T1 packet 转成客户 packet，并做深度校验（解码每个视频，执行官方 LeRobot 完整加载），产出 `validation/report.json` 与 `report.txt`，要求 `result=PASS` 且 `FAIL=0`。kit 版本过旧会出现 `C00` WARN：`allow_outdated_kit=false` 时视为失败，默认 `true` 时保留告警。

**阶段 5 `integrity`**（`kit.py check --verify-sha`）：重新哈希所有文件核对 `SHA256SUMS`，复核 C01（转换报告属于当前文件、当前 kit 版本和当前策略），产出 `validation/check_report.json`，同样要求 PASS 且 `FAIL=0`。

**阶段 6 `assemble` 与终检**（全部 episode 通过之后）：
1. `kit.py assemble`：对本批所有 packet 做跨 packet 检查（G01 包已校验、G04 相机一致性等），生成 `delivery_manifest.json` 与 `validation/delivery_report.*`。
2. `check_batch`：报告 PASS 且 `FAIL=0`；manifest 里的 packet 数与 episode 数必须等于所选数量，且每个 episode 恰好出现一次。
3. 最终目录再做一次供应商名扫描，确认输出路径未被占用且与 work 目录同一文件系统。
4. 改名为最终目录；`conversion_summary.json` 记为 `PASS`，用了过旧 kit 则为 `PASS_WITH_OUTDATED_KIT`。订单交付不使用 `--zip`，不生成 ZIP。

### 5.3 转换之后（worker 侧）

读取 `validation/report.json` 和 `supplement/manifest.parquet`：必须正好 1 个 episode、PASS、`FAIL=0`；`output_duration_seconds = duration_ns / 1e9`。汇总写入 `files.validation`：kit 结果、WARN、完成时间，以及任务、设备、相机、夹爪的映射证据。随后进入 `artifact_save` 和 `copy`。

### 5.4 若干公共规则

- **完成时间推断**：只看左右 follower 关节 1–6，不含夹爪和 leader。阶段 1：末样本两侧 6/6 关节 `|q| ≤ 0.25`，取最终归零段较晚起点减 5 秒，非负则成功。阶段 2（阶段 1 失败后）：两侧同时 ≥5/6 近零，在最后 10 秒内找持续至少 0.5 秒的区间。都失败则整集失败，不再有"片段末尾减 5 秒"的兜底。结果记入 `files.validation.completion`，其中结果为"假设成功"，不是实测事件。
- **参考日期**：唯一来源是 `data_uploads.created_at`，是上传记录创建时间，不是采集时间。
- **相机标定**：外参由设备包共用（用户假设，仍校验刚体变换）；内参、畸变、尺寸取每段 MCAP CameraInfo，整段不得变化。
- **夹爪缺标定**：每段独立推断，不跨 episode，也不再按 machine 借用旧标定。

## 6. 输出与整单报告

### 6.1 客户目录布局

每个 episode 的 packet 就是 `stg2-NNNNNN/` 的根（无订单前缀、无客户 ZIP）。整单根目录另有 4 个文件（见 §6.2）：

```
<bucket>/<prefix?>/
  stg2-000001/                  # 单个 episode 交付包（见下方展开）
  stg2-000002/ …
  format.md
  delivery_manifest.json        # 整单最后上传（提交点）
  validation/delivery_report.json
  validation/delivery_report.txt
```

- 视频 libx264 crf 18，与 `high` 主相机逐帧对齐。`info.json` 为 `codebase_version=v3.0`、`robot_type=yam_dual_arm`，状态与动作均 14 维。状态来自 follower，动作来自 leader。
- **客户包内禁止出现供应商名**（`verlet`、`yun`），命中则整包删除并失败。
- 目录编号 `stg2-%06d`：分配值为 `max(组织种子, 该 bucket/prefix 下已有最大号 + 1)`；持有组织行锁和 advisory lock；**序号不回退、不复用**。

#### 6.1.1 单个 `stg2-*` 交付包目录树

以实际样例 `stg2-048444`（Order 73，Dual YAM 遥操作，1 episode / 897 帧 @ 30 fps）为准。三个顶层目录分工：

| 目录 | 用途 |
| --- | --- |
| `lerobot3/` | 可直接喂给 LeRobot v3 的训练数据（视频 + 按帧对齐的 state/action） |
| `supplement/` | 交付补充：标定、URDF、原生 100 Hz 状态/动作、episode 元数据、清单与校验和 |
| `validation/` | kit 质检报告（`convert` / `check` 写出） |

```text
stg2-NNNNNN/
├── lerobot3/
│   ├── README.md
│   ├── meta/
│   │   ├── info.json                         # codebase_version、robot_type、fps、features（含 observation.state / action 维名）
│   │   ├── stats.json
│   │   ├── tasks.parquet                     # task_index → task 文本
│   │   └── episodes/chunk-000/file-000.parquet
│   ├── data/
│   │   └── chunk-000/file-000.parquet        # 按帧表：observation.state、action、timestamp…
│   └── videos/
│       ├── observation.images.high/chunk-000/file-000.mp4          # 俯视主相机
│       ├── observation.images.left_wrist/chunk-000/file-000.mp4
│       └── observation.images.right_wrist/chunk-000/file-000.mp4
├── supplement/
│   ├── sensors.json                          # 机器人 + 每路传感器（相机内外参、夹爪开合极限等）
│   ├── vector_map.json                       # observation.state / action 每一维 ↔ URDF 关节或设备
│   ├── urdf/<robot>.urdf + meshes/…
│   ├── episodes/000000/
│   │   ├── episode.json                      # episode 身份、任务、时钟、成功与否等
│   │   └── annotations.json                  # 任务时间线、成功判定、instruction_variants
│   ├── frames.parquet                        # 每主相机帧一行（关节实测 + URDF 推算的 ee_pose + 有效性、media 引用）
│   ├── states.parquet                        # 原生控制频率下的关节状态（样例约 100 Hz）
│   ├── actions.parquet                       # 原生控制频率下的指令（样例约 100 Hz）
│   ├── manifest.parquet                      # 该 episode 的交付清单行（kit 推导写出）
│   ├── SHA256SUMS
│   └── license/…
└── validation/
    ├── report.txt / report.json              # deep 校验详情（convert 写出）
    ├── check_report.txt / check_report.json  # 对照 report 的完整性复查
    └── summary.json                          # 相机实测帧率、trajectory hash 等摘要
```

#### 6.1.2 关键数据放哪看

| 想看什么 | 打开哪里 | 说明 |
| --- | --- | --- |
| **`observation.state`（按帧，30 fps）** | `lerobot3/data/chunk-000/file-000.parquet` 列 `observation.state` | 每行 14 维 float：`left_joint1..6`、`left_gripper`、`right_joint1..6`、`right_gripper`（弧度，**follower** 实测） |
| **`action`（按帧）** | 同上文件的列 `action` | 同维顺序；**leader** 侧指令（遥操作命令） |
| **末端位姿 `ee_pose_*`** | `supplement/frames.parquet` 列 `ee_pose_left` / `ee_pose_right` | **非录制**：由关节角 + URDF 正运动学推算（见 §6.1.5） |
| 维名与 URDF 映射 | `lerobot3/meta/info.json` → `features.observation.state.names`；`supplement/vector_map.json` | 训练用看 `info.json`；对齐全量约定看 `vector_map` |
| 原生高频状态 / 指令 | `supplement/states.parquet`、`supplement/actions.parquet` | 样例约 2987 行 @ 100 Hz；与 30 fps 帧表不是同一条时间轴密度 |
| 任务文字 / 成功 | `supplement/episodes/000000/episode.json`、`annotations.json`；`lerobot3/meta/tasks.parquet` | |
| 相机标定 | `supplement/sensors.json` | intrinsics / distortion / extrinsics |
| 质检是否 PASS | `validation/report.txt` 末尾 `RESULT`；worker 读 `validation/report.json` | 必须 `PASS` 且 `FAIL=0`（§5.3） |

`lerobot3/data/.../file-000.parquet` 列：`observation.state`、`action`、`timestamp`、`frame_index`、`episode_index`、`index`、`task_index`。

#### 6.1.3 如何打开 parquet

Parquet 是二进制表，不能当文本打开。常用：

```bash
# pandas / pyarrow
python3 -c "
import pandas as pd
df = pd.read_parquet('stg2-048444/lerobot3/data/chunk-000/file-000.parquet')
print(df[['frame_index','observation.state','action']].head())
"

# 或 DuckDB
duckdb -c "SELECT frame_index, observation.state FROM '…/file-000.parquet' LIMIT 5;"
```

Cursor / VS Code 可装 **Parquet Viewer** 插件做表格预览；`observation.state` 是 list 列，脚本查看更清楚。

#### 6.1.4 样例摘要（`stg2-048444`）

| 项 | 值 |
| --- | --- |
| episode_id | `prismax-order-73-stg2-048444-0001` |
| 机器人 | Dual YAM arm leader-follower teleoperation station |
| 时长 / 帧数 | ≈ 29.9 s，897 帧 @ 30 fps；原生 state/action ≈ 100 Hz |
| 任务族 | `place`；outcome = success |
| 相机 | `high`（overhead，主）、`left_wrist`、`right_wrist`；1280×720 H.264 |
| kit 校验 | validator 2.5.6；`SUMMARY: 107 PASS, 4 WARN, 0 FAIL` → **PASS** |
| 常见 WARN | 缺 per-arm / key events、缺 `action_latency_ms`、`clock_domain=episode_relative` |

#### 6.1.5 URDF 推算什么、不推什么

客户 kit（`kit.py convert` → `derive_v06.py` + `urdf_fk.py`）和上游 Abaka 管线都约定：**凡能从源事实推导的内容，不由供应商手写，统一用 URDF / vector_map 推导**，保证同一事实只有一个来源。

**会根据 URDF 推算 / 校验的**

| 内容 | 做法 |
| --- | --- |
| `frames.parquet` 的 **`ee_pose_left` / `ee_pose_right`** | 用当帧 `joint_positions` + URDF 正运动学（FK）算末端在 `base_frame` 下的位姿：位置 xyz（m）+ 四元数 **xyzw**；validator F08 会再算一遍核对 |
| 关节是否合法 | follower 关节角必须落在 URDF `[lower, upper]` 内（转换阶段越界直接失败；kit F08b） |
| 维 ↔ 关节对应 | `vector_map.json` 的 `urdf_joint` / `sign` / `offset`：`URDF值 = sign × LeRobot值 + offset`（YAM 默认 sign=1、offset=0） |
| 相机挂载与 mesh | `sensors.json` 的 `parent_frame` / `child_frame` 必须是 URDF link；交付包自带 `supplement/urdf/` 与 meshes |
| T1 档位前提 | T1 要求有运动学 URDF；无可用 URDF 时不能交付可算 ee_pose 的 T1 包（本地自检 URDF 禁止交付） |

**不是 URDF 推的（录制 / 对齐后的源事实）**

| 内容 | 来源 |
| --- | --- |
| `observation.state` / `states.parquet` | follower 关节编码器 + 夹爪电机角（实测） |
| `action` / `actions.parquet` | leader 侧指令（实测） |
| 视频与时间戳 | 相机流；LeRobot `timestamp = frame_index / fps`，真实采集时间在 `frames.parquet:timestamp_ns` |
| 夹爪开合极限 | `sensors.json` 标定（或 Yun ZED 等策略下按 episode 推断），不是 URDF FK |

一句话：**关节角是录的；末端位姿是我们按 URDF 从关节角推的。** `lerobot3/data` 里没有单独的 ee_pose 列，要看末端位姿请打开 `supplement/frames.parquet`。

对应转换流水线：设备包携带 URDF（§5.2 preflight / build）；`prepare_yam_t1` 按 URDF 限位检查 follower；`kit.py convert` 推导并写入 `ee_pose_*`，再在 deep validation 中复算核对。

### 6.2 Complete Order report（整单总报告，仅 Abaka）

- 表 `data_order_delivery_batches`，`UNIQUE(bucket, prefix)`：同一目的地总清单只能属于一个 Order，否则报 `report_owner`（409）。
- 请求时冻结"当前所有未被拦截"的 episode（跨 Job 和分页）。任一合格 episode 尚未 `succeeded` 则报 `incomplete_order`，**不发缺段的总报告**。
- 执行：校验每个冻结成员仍合格且 `succeeded`；`assets_sha256` 须等于当前 worker；核对远端 generation、大小、CRC32C，只下载小文件；运行 `kit.py assemble`；发布 4 个根文件，`delivery_manifest.json` 最后上传。
- episode 产物永不覆盖。后续新增 episode 需要 Admin 再次点击，生成新的 revision。
- <span style="color:#cf222e">**资产摘要变化对整单报告的影响（11-30 新增）。** `assets_sha256` 由 `abaka_converter/{converter,config,devices,vendor}` 计算。11-30 的 `442fb6f`（转换器和配置）、`e0153e0`（转换器）、`89cbee0`（Bio 题库和 manifest）改了这个目录，部署后会产生新摘要；`abaka.py`、`service.py`、`long_runner.py` 和部署脚本在目录之外，不影响摘要。已 `succeeded` 的行保留旧摘要，不会自动重做；而整单报告要求所有成员行配置一致，并且与当前 worker 摘要一致，所以旧摘要成功行与新行混在同一订单里会因配置不一致被拒绝，全是旧摘要行时也会因摘要不是当前版本被拒绝。这与之前 9 个 commit 的影响叠加。</span>
- <span style="color:#cf222e">需要和开发确认：已成功的行是否有重新交付的路径，以及整单报告对跨版本订单的预期处理方式。以上只读了代码，没有在环境里验证。</span>

## 7. 重试与规则刷新

| 项 | 规则 |
| --- | --- |
| 自动重试 | 只对瞬时错误（超时、5xx、连接问题等）：`attempts < 5` 时回到 `pending`，退避 `min(3600, 30·2^min(attempts,7))` 秒；其他错误直接 `failed` |
| 手动重试 | Admin 对失败行重试。`refresh_failed` 默认 `true`（使用最新规则） |
| `refresh = refresh_failed AND NOT copy_started` | `true`：换成最新 Org 配置和当前 worker bundle，source、task、时长重读；有任何变化或无 artifact 则 `files={}` 强制重转，全相同且有 artifact 则复用缓存。`false`：保留原规则，写入 `rules_policy='saved'` |
| 已 `copy_started` | 无论选项，保留原规则与文件，只能续传 |
| 重试之后 | `status=pending`、`attempts=0`、清除错误，**目录编号不变** |
| 执行前 `refresh_rules` | 未 copy 的任务跟随实际执行 worker 的 bundle。"最新"指已部署的 bundle，不联网更新客户 kit（固定 2.5.6） |
| <span style="color:#cf222e">11-30 部署后</span> | <span style="color:#cf222e">资产摘要变化，效果同上：未 copy 的待处理行和失败行换成新 bundle，已 `succeeded` 的行保持旧摘要。对整单报告的影响见 §6.2</span> |

---

# 第二部分：Abaka 与 Aktoria 两种交付的差异

## 8. 交付架构：Aktoria 复用 Abaka 管线

**Aktoria 交付没有独立的 worker、队列、profile 或输出布局。** 它跑的是同一条 Abaka 管线（`config.profile == 'abaka'`、同一个 `Dockerfile.abaka` worker、同一个 `service.process()`、同一个 `convert_abaka.py` 和 kit 2.5.6），只是在上面叠加了两层差异：

| 维度 | 取值 | 谁决定 |
| --- | --- | --- |
| **A. 数据来源与采集工位** | Verlet（`verlet_mp4`）、Yun RealSense（`yun_rs`）、Yun ZED（`yun_zed`） | 上传账号、MCAP 头的 `library`、Foundry 工位表（见 §10） |
| **B. 客户策略** | 一般 Abaka 订单 / Aktoria（`organization_id == 18`） | `row['organization_id']` 与常量 `AKTORIA_ORGANIZATION_ID = 18` 比较（见 §11） |

两个维度相互独立：
- 维度 A 的新内容（Yun RealSense、Yun ZED）**对任何走 Abaka profile 的订单都生效**，不限于 Aktoria。
- 维度 B 的 Aktoria 策略**只看组织 ID**；其中下标配对还要叠加维度 A，要求来源是 `yun_zed`。
- 因此"Abaka 交付"通常指来源为 Verlet、订单为一般订单；"Aktoria 交付"通常指来源为 Yun（主要是 ZED）、订单属于组织 18。但这是常见组合，不是代码强制的绑定。

> 注：`18 = Aktoria` 的对应关系来自提交信息与常量名，仓库里没有看到组织名到 ID 的映射。测试时需确认环境中 org 18 确实是 Aktoria，且其 `customer_profile` 已绑定为 abaka。

## 9. 总览对比

| 项目 | Abaka（Verlet，基线） | Aktoria / Yun（9 个 commit 之后） |
| --- | --- | --- |
| 本质 | 完整交付管线 | 在同一管线上的改动集 |
| 数据来源 | Verlet YAM4 | Yun RealSense、Yun ZED，另含 Bayley 代传的 ZED |
| 来源识别 | 基线无；`source_profile` 固定 `verlet_mp4` | 上传者识别、MCAP 头、Foundry 表（对**所有** Abaka 交付生效，见 §10.2） |
| 设备包 | `verlet_yam4`（station `579c7b70`） | `station_rs_61cm`、`station_zed_61cm` |
| 相机 rig | `mp4_relative_clock`，30 fps，相对时钟 | RealSense：`mp4_platform`；ZED：`svo2_stereo`；均 60 fps、UTC 时钟 |
| 夹爪 | 电机弧度 | RealSense 归一化 0/1；ZED 指令 1 关 0 开，反馈为电机弧度 |
| 夹爪缺标定 | 四路（左右 × leader/follower）极值，min=开、max=闭 | RealSense 不允许有标定记录；ZED 仅 follower 极值，min=开、max=闭 |
| 相机时间 | 每帧一条 CameraInfo，排序后修正晚到时间戳 | RealSense 不排序、不修正；ZED 优先视频内 SVO2 时间；Aktoria 可按下标配对 |
| 任务匹配 | 非 Bio：数据库 `data_tasks_abaka`，标题须在候选内；Bio：BIO-NEW 题库；<span style="color:#cf222e">Order 73 清单内的 episode 用 Drive 审核定义（§3.5）</span> | Aktoria 非 Bio：只按数据库 `task_id` |
| 帧率校验 | 严格整数帧率；D02 不允许 burst | Aktoria：主相机 60 fps ±1%；≤5 个正向 burst 降为 WARN |
| <span style="color:#cf222e">执行方式与超时</span> | <span style="color:#cf222e">Cloud Run 服务内转换，超时 90 分钟；可选 Cloud Run Job（§2.1）</span> | <span style="color:#cf222e">同左（两者共用）</span> |
| 报告状态 | G04、D02 按严格规则 PASS/FAIL | Aktoria 可出现 G04、D02 WARN，并写入交付 `warnings` |
| 报告指纹 | 绑定 `strict/max_drop_pct/max_invalid_pct` | 额外绑定 `aktoria_main_60fps`（仅在实际用到时） |
| SQL 迁移 | 5 个（见 `abaka_delivery.md` §3.4） | 无新增 |
| 前端 | `OrderDeliveryPanel` 等 | 9 个 commit 都在后端仓库内；前端仓库我没有核对。Order 77 统计接口新增了返回字段 `current_members_only` |

## 10. 维度 A：数据来源与采集工位

### 10.1 三种来源对照

| | Verlet（基线） | Yun RealSense | Yun ZED |
| --- | --- | --- | --- |
| `capture_profile` | `verlet_mp4` | `yun_rs` | `yun_zed` |
| adapter | `yam_motor_radians_v1` | `yam_normalized_v1` | `yam_zed_v1` |
| rig | `mp4_relative_clock` | `mp4_platform` | `svo2_stereo` |
| 设备包 / station | `verlet_yam4` / `579c7b70` | `station_rs_61cm` | `station_zed_61cm` |
| 相机 | 3 路，1280×720 | 顶 D435 960×540；左右腕 D405 848×480 | 3 × ZED XM，960×600 |
| 帧率 | 30 | 60 | 60 |
| 时钟 | `episode_relative` | `utc_unix` | `utc_unix` |
| 视频裁剪 | 无 | 无 | `crop=iw/2:ih:0:0`（取立体左半） |
| URDF 顶相机父 link | `base_link` | `platform_center_pole_link` | `platform_center_pole_link` |
| `cameras.json` 内参 | 有 | 空，取 MCAP CameraInfo | 空，取 MCAP CameraInfo |
| 设备绑定方式 | `machines[id]`（explicit）或默认机器 `57527d8e-…` | profile 固定绑定（`uploader_and_capture_rig`） | 同左 |
| 夹爪输入单位 | `motor_radians` | `normalized` | `mixed` |
| leader/follower 夹爪限位共用已确认 | true | true | **false** |
| leader 夹爪端点 | 由标定得出 | 固定 `[0, 1]`，来源 `factory` | 固定 `[1, 0]` |
| follower 夹爪 | 电机弧度 | 归一化，0 关 1 开 | 电机弧度 |
| 完成时间策略 | `follower_reset_with_fallback` | 同 | 同 |
| 相机外参 | 共用设备包，用户假设 | 供应商确认的共用外参 | 同左 |
| URDF 关节扩展 | 关节上下限与 Yun 包一致 | 左右臂 1–6 轴各端 +0.15 rad | 同左 |

### 10.2 来源识别：对 Verlet 基线的隐含影响

基线里 `source_profile` 在 Org 配置中写死为 `verlet_mp4`，没有来源识别。新增的 `confirm_source()` 对**所有 Abaka 行**（尚未 `copy_started`）执行，所以 **Verlet 也受影响**。

识别步骤：
1. **上传者识别**：账号 ID 表（`1713449`、`1676140` → verlet；`1665748` → yun；`1590031` → bayley）加邮箱别名表。ID 与各邮箱命中的供应商集合必须**恰好一种**，零种或多种均报 `source_not_found`。
2. **只读 MCAP 头**：读前 4096 字节，锁定 generation，手工解析 MCAP Header 的 `library` 字符串，不扫描消息体。
3. **按上传者类型选 profile**：
   - verlet → `verlet_mp4`，不读 MCAP 头。
   - yun → `library == svo2_mcap_convert` 为 `yun_zed`；匹配 `mcap-ros2-support X; mcap Y` 为 `yun_rs`（preflight 还要求三个 RealSense CameraInfo topic）；<span style="color:green">**12-02 `a4d4a8a6`**：`library == 'yam-data-collect task-info editor'` 触发 `_edited_yun_profile()`：流式打开完整 MCAP，从索引核查三路 CameraInfo topic（`high` 960×540、`left`/`right` 848×480，frame_id 匹配）→ `yun_rs`；相机 topic 数量/尺寸/frame_id 不符报错。</span>；其他报错。
   - bayley（共享代传账号）→ `verlet_to_prismax` 为 Verlet；`svo2_mcap_convert` 还需路径形如 `raw/<upload_id>/<staging_id>.mcap`、`upload_id` 与 Cloud SQL 一致，且 `(upload_id, staging_id)` 命中打包的 Foundry 导出表（2026-11-13，`rig='svo2_stereo'`）才算 `yun_zed`；其他报错。

对 Verlet 基线的影响：

| 变化点 | 说明 |
| --- | --- |
| 上传者必须可识别 | 不在已知账号或邮箱列表里的 Verlet 数据会报 `source_not_found`，这是新的失败路径 |
| claim 多一次 `users` 查询 | 仅 Abaka 且未 copy；取 `email`、`user_profile_email`、`linked_email`，只存于内存中的 `row['source']`，不进交付包 |
| 已有 `copy_started` | 不重新识别 |
| MCAP 版本固定 | 识别后快照的 `input.mcap` 的 name 与 generation 必须一致，否则 `source_changed` |
| 缓存校验 | 仅 `yun_rs`、`yun_zed` 才检查缓存的 device_package，不一致报 `assets_version` |
| 默认机器规则 | 仍只对 `verlet_mp4` 生效，不会套到 Yun |

### 10.3 夹爪标定对照

| 情形 | Verlet | Yun RealSense | Yun ZED |
| --- | --- | --- | --- |
| MCAP 有合法 `gripper_limits` | 原样保留 | **报错**（不应有） | 原样保留 |
| 完全缺失 | 四路极值；每侧共同 min 为开、max 为闭；标记 `approximate` | 标定固定为归一化，不推断 | 仅 follower 两路，min 为开、max 为闭，标记 `approximate`；范围只描述本段实际运动 |
| T1 转换 | 把归一化指令还原为电机弧度，并重写 stats | **跳过**还原，保持归一化 | 按端点还原 |
| `sensors.json` 夹爪 | 单位 `rad`，范围为 `[closed, open]` 排序 | 单位 `normalized`，范围 `[0, 1]`，来源 `factory` | 单位 `rad` |

- follower 夹爪越界容差：此前要求完全落在端点内，现在三类来源共用"越界比例 ≤1% 通过，超过则报错"，并把比例写入 `evidence.follower_outside_fraction`。leader 归一化原来就是 1% 规则。ZED 的范围取自 follower 自身极值，所以实际越界基本为 0。
- 注意 `abaka_delivery.md` §5.4 写的"T1 后夹爪单位为电机弧度"，对 Yun RealSense **不再成立**。

### 10.4 相机时间与同步对照

| | Verlet | Yun RealSense | Yun ZED |
| --- | --- | --- | --- |
| 时间来源 | 每帧一条 CameraInfo | 每帧一条 CameraInfo | 优先视频内 SVO2 epoch 加 pts |
| CameraInfo 排序 | 排序 | **不排序**，保持原顺序 | 排序；Aktoria 配对模式保持原序 |
| 晚到时间戳修正 | 执行 | **跳过** | 执行（配对得到的时间线跳过） |
| 关节时间戳去重 | 无 | 同时间同值丢弃；同时间不同值或时间倒退报错 | 无 |
| 帧数不等于 CameraInfo 数 | 报错 | 报错 | 报错；**仅 Aktoria 或 Order 73 Abaka**（见下）可按下标配对 |
| 严格递增要求 | 是 | 是 | 是 |
| CameraInfo `frame_id` 校验 | 无 | 须等于 `cameras.json` 的 `child_frame` | 同左 |
| <span style="color:green">Order 73 Abaka ZED 配对（12-04 `f9113750`）</span> | <span style="color:green">不适用</span> | <span style="color:green">不适用</span> | <span style="color:green">`source_profile == 'yun_zed'` 且 `organization_id == 15`（Abaka）且 `order_key == 73` 时，同样启用 `pair_unmatched_camera_frames_by_index`；配对审计写入 `files.validation.camera_timestamp_pairing`</span> |
| <span style="color:green">Order 73 ZED 相机排序（12-04 `f9113750`）</span> | <span style="color:green">不适用</span> | <span style="color:green">不适用</span> | <span style="color:green">Order 73 `pair_by_index` 情况下，对已配对时间戳排序（`sort_matched_stamps=True`）</span> |

### 10.5 工位级标定（station calibration）按录制身份选包（12-07 `1bf7dc93`、`a3a8c300`）

<span style="color:green">**背景与动机。** 以往所有 Verlet Abaka 交付共用同一个固定设备包（`verlet_yam4`，§10.1）。实际上每台工位的相机外参不同；12-07 引入 `station_calibration_v1/` 目录，为每台工位每个标定周期存储独立的 URDF 和相机参数，并在转换时按录制元数据选择对应版本。</span>

<span style="color:green">**数据结构 `station_calibration_v1/`：**</span>

```
station_calibration_v1/
  index.json               # 所有包 → station_ids、文件哈希、selection{pose_source, urdf_sha256, cameras_sha256}
  rw-00_2026-08-12/        # 包名 = 工位-日期
    calibration.json       # 标定元数据（方法、外参矩阵、误差）+ candidate_selection（schema_version, station_id...）
    cameras.json           # fitted 相机外参/内参
    delivery_cameras.json  # 交付用（可能与 cameras.json 不同，含 delivery 参数）
    profile.json           # capture_fps、camera_calibration_policy = 'station_package_optics'
    grippers.json          # 夹爪端点
    dual_yam_teleop_station.urdf
    meshes/…
  rw-01_2026-08-12/ …
  zed-61cm-120643/ …
```

<span style="color:green">**`station_registry.py` 核心接口：**</span>
- <span style="color:green">`catalog()` / `lookup(source_profile, station_data)`：从 `index.json` 查找匹配工位的包。</span>
- <span style="color:green">`resolve(mcap_path, source_profile)`：读 MCAP metadata 中的 `station` 字段（`station_id` + `calibration_package_id`）→ 匹配 `index.json` → 返回 `device_mapping`（含 `schema_version='station_calibration_v1'`、`station_id`、`published_package`、`pose_source`、`urdf_sha256`、`cameras_sha256`）。</span>
- <span style="color:green">`materialize(mapping, destination)`：把指定包的文件复制到目标目录，含 URDF 和 meshes，校验哈希。</span>
- <span style="color:green">`bind_recording(row, mcap_path, station, urdf, camera_path, profile_path)`：从录制 MCAP 读取工位身份并绑定，将 `device_mapping` 写入 `row`。</span>

<span style="color:green">**转换集成（`convert_abaka.py` `1bf7dc93`）：**</span>
1. <span style="color:green">若工位目录含 `calibration.json`，转换前调用 `bind_recording()` 选包。</span>
2. <span style="color:green">`profile.json` 中有 `capture_fps` → 验证 MCAP 实测帧率与声明值一致（±3%），并将 `capture_fps` 写入 `row` 供 `build_packet.py` 使用（决定输出 fps 而非固定读 rig 值）。</span>
3. <span style="color:green">`camera_calibration_policy == 'station_package_optics'` → 使用 `delivery_cameras.json` 的 fitted 参数，从 MCAP CameraInfo 核查分辨率一致，录制值存入 `sensors.json extra.recorded_camera_info`。</span>
4. <span style="color:green">T1 完成后，把工位身份写入 `sensors.json extra.station_calibration`；把 `cameras.json`、`delivery_cameras.json`、`profile.json`、`grippers.json`、`calibration.json` 复制到 `supplement/urdf/` 供校验和溯源。</span>

<span style="color:green">**`a3a8c300`（12-07）定稿：** 把每个工位包的 `active_overhead_pose` 从 `supplier_station_measurement` 更新为 `pooled_video_fit`，删除 `candidate/` 子目录，以 fitted 相机外参作为正式交付值。</span>

<span style="color:green">**Luma 交付移除标定注入（`554fa629`，12-07）：** Luma 的 `profiles.py transform()` 移除了原来写入 MCAP 的 `prismax_station_calibration` metadata 和 `station_calibration.zip` attachment；`repository.py` 不再在 Luma snapshot 里保存 `station_calibration_version`；`service.py` 不再检查 calibration 变化。工位标定现在只发生在 Abaka 转换器层面，不影响 Luma 路径。</span>

<span style="color:green">**测试覆盖（`test_station_registry.py`）：** 重命名 `test_alias_and_cached_attachment_are_reproducible` → `test_recorded_alias_selects_expected_station_urdf`，改为验证 URDF 哈希，移除 ZIP 包测试。</span>

## 11. 维度 B：Aktoria（`organization_id == 18`）策略

### 11.1 规则清单与生效条件

| # | 规则 | 生效条件 | 非 Aktoria 时 |
| --- | --- | --- | --- |
| 1 | ZED 相机帧按下标配对，取较短长度（至少 2 帧），记录 `extra.camera_timestamp_pairing` | 组织 18 **且** `capture_profile == yun_zed` **且** rig 为 `svo2_stereo` | 帧数不一致仍报错 |
| 2 | 非 Bio 任务只按数据库 `task_id` 取定义，`match_method = database_task_id` | 组织 18 且任务非 Biology。<span style="color:green">**12-02 `a4d4a8a6`**：`use_database_task_id_only` 推广到所有使用数据库任务的交付（`uses_database_task(row)==True`），不再仅限于 Aktoria。</span> | 须通过 MCAP 标题与数据库任务的一致性校验（含 task 49 LiPo 特例） |
| 3 | 主相机 `high` 的 60 fps 容差：实测 59.4~60.6 视为 60，G04 返回 WARN | 组织 18（`assemble` 与整单报告） | 实测值须是整数帧率（容差 0.5%） |
| 4 | D02 允许最多 5 个正向 burst，降为 WARN | 组织 18、60 fps、非 `--strict`、全部间隔大于 0 | 任何 burst 都 FAIL |
| 5 | 把 assembly 报告里的 G04 WARN 并入交付 `warnings` | 组织 18 | 不合并 |
| 6 | 防串用：在 Aktoria 策略下验证的包进入非 Aktoria 汇总，G01 或 C01 FAIL | 汇总未带 Aktoria 策略 | — |

规则 2 到 5 **按组织生效，与供应商无关**：组织 18 下如果混入 Verlet 数据，也会套上这些策略（规则 4 只对 60 fps 数据起作用，Verlet 是 30 fps，所以实际不触发）。规则 1 对 Verlet 不适用。

### 11.2 "受限放宽"：放宽了什么，底线是什么

| 基线的严格点 | Aktoria 的放宽 | 保留的底线 |
| --- | --- | --- |
| 时间戳数量必须匹配 | 按下标配对（取较短长度） | 严格递增；至少 2 帧；必须记录配对信息。按位置配对无法确认中途是否掉帧，时间戳可能与画面错位 |
| MCAP 标题必须与数据库任务匹配 | 只认 `task_id` | `task_id` 必须等于 `platform_task_id`。数据库任务若配错，转换器不会再发现 |
| 帧率必须是整数 | 主相机 ±1% | 仅 `high` 相机；非 `high` 或超出范围仍 FAIL |
| 不允许 burst | 最多 5 个且间隔均为正 | `--strict` 下无效；零或负间隔、超过 5 个、非 60 fps 仍 FAIL |
| 报告全 PASS | 允许 WARN 并显式记录 | 报告 policy 与指纹绑定，不会被误当作普通 PASS |

## 12. 校验与报告差异

| 检查 | 基线 | Aktoria |
| --- | --- | --- |
| D02 帧率 | 声明值、实测值、容器值一致；burst（短于半帧周期）FAIL | 同左；组织 18、60 fps 下 ≤5 个正向 burst 为 WARN |
| G04 相机一致性 | 单一整数实测帧率 | `high` 相机 59.4~60.6 视为 60 并 WARN，`rep.policy.main_camera_rate` 记录。<span style="color:green">**12-03 `44400433`**：Org 15（Abaka）新增 `--abaka-main-60fps` 标志，接受 `high` primary camera **59.5–59.6 fps** 作为标称 60 fps（比 Aktoria ±1% 更窄）；`rep.policy.main_camera_rate` 记为"Abaka nominal 60 fps: 59.5–59.6 fps accepted"；G04 WARN 也并入 Abaka 的交付 `warnings`；`camera_rate_flags(org_id)` 统一管理，不再硬编码 Aktoria。</span> |
| G01 包已校验 | 全部 PASS 且指纹匹配 | 非 Aktoria 汇总遇到 Aktoria 策略包则 FAIL |
| C01 转换报告 | 指纹绑定数据、版本、`strict/max_drop_pct/max_invalid_pct` | 增加 `aktoria_main_60fps`；没有 D02 WARN 时该标记被移除 |
| 交付 `warnings` | kit 的 WARN | 另合并 assembly 的 G04 WARN。<span style="color:green">**12-03 `44400433`**：Abaka（Org 15）同样合并 G04 WARN。</span> |
| 失败信息 | `failure.json` | 另解析 `delivery_report.json` 的 FAIL 项，错误码 `abaka_validation` |

## 13. 订单级差异：Order 77<span style="color:#cf222e">、Order 73</span>

| 项 | 基线 | 变化 |
| --- | --- | --- |
| 统计（groups） | 按 `order_key` 汇总全部交付记录 | 仅 Order 77：当前目标只统计当前成员（缺记录显示 `not_queued`）；历史目标保留账本；返回 `current_members_only: true` |
| 当前列表 | 含历史行 | 非历史视图只显示当前成员 |
| 其他订单 | — | 不变 |

Order 77 与 Aktoria 的关系，代码里没有直接体现，两者只是同一批 commit 里相邻的改动。该改动按订单 ID 硬编码，与组织 18 的判断没有关联。

<span style="color:green">**Order 77 额外 episode（12-02 `58663b01`）：** 除了统计显示变更（§11.1 旧内容），`58663b01` 还为 Order 77 放开了"task 必须在 `data_order_items` 里"的限制：`repository.py` 对 Order 77 允许 `data_order_additional_episodes` 中 task 不在 `data_order_items` 的 episode 进入交付队列。这是与统计改动无关的资格判断变更。测试：Order 77 下 task 不在订单 items 的 episode 能被入队，其他订单同情况仍报 `ineligible`。</span>

<span style="color:#cf222e">**Order 73（11-30 新增）**：Verlet 的 Bio Lab 录制中，清单内 episode 的任务改用 Drive 审核定义，硬编码 `order_key == 73`，只作用于 Verlet 账号 `1713449`、平台任务 131，与 Aktoria（组织 18）和 Yun 无关。两个订单都是按订单 ID 硬编码的特例：Order 73 影响任务定义，Order 77 影响统计显示。详见 §3.5。</span>

<span style="color:green">**Order 73（12-08 新增，`27414795`）**：在上述 Drive 审核清单路径之外，还新增了 task 155（Verlet "Others"）的 Order 73 精确文本回退路径（`ord73_verlet_155_instructions.json`），处理正则无法覆盖的指令文本变体。该文件与清单各自独立，分别作用于 task 131（Bio Lab，走 Drive 清单）和 task 155（Others，走精确文本）。详见 §3.6。</span>

## 14. 各转换阶段的差异对照

| 阶段 | Verlet 基线 | Yun / Aktoria 的主要差异 |
| --- | --- | --- |
| preflight | 夹爪四路极值推断；任务按数据库定义或 BIO-NEW；<span style="color:green">读 MCAP 时对关节 topic 相同 header 时间戳去重（12-08 `29c87466`）</span> | RealSense 不允许有标定记录；ZED 仅 follower 极值；Aktoria 非 Bio 任务只认 `task_id` |
| build | 30 fps、相对时钟、CameraInfo 逐帧 | 60 fps、UTC 时钟；RealSense 时间戳不排序、关节去重；ZED 立体裁剪；Aktoria 下标配对 |
| t1 | 还原为电机弧度 | RealSense 跳过还原；follower 越界容差 1% |
| customer_validation | D02 严格 | Aktoria：≤5 个正向 burst 降为 WARN |
| integrity | 指纹绑定 `strict/max_drop_pct/max_invalid_pct` | 增加 `aktoria_main_60fps` |
| assemble | G04 要求整数帧率 | Aktoria：`high` 相机 59.4~60.6 视为 60，WARN |

两个 Yun 工位之外新增的数据流环节：

```
claim            + 查 users 邮箱别名（Abaka、未 copy）
process          + confirm_source（上传者 → 读 MCAP 头 → capture_profile）
                 + pinned MCAP generation 校验（source_changed）
                 + 缓存 device_package 校验（仅 Yun，assets_version）
metadata         + 按 capture_profile 选 adapter 与设备包
                 + 组织 18：pair_unmatched_camera_frames_by_index、use_database_task_id_only
command          + 组织 18：--aktoria-main-60fps
convert_abaka    + 三种 rig；平台类 conventions；ZED、RealSense 夹爪分支
kit convert      + D02 burst 容忍（Aktoria）
kit assemble     + G04 容差（Aktoria）
batches          + 整单报告同样带 Aktoria 参数
```

**不变的部分**：状态机、租约、重试与 `refresh_failed`、目录 `stg2-NNNNNN`、输出布局、供应商名扫描、kit 版本 2.5.6、整单报告的冻结与发布流程、小时数取转换输出时长。

<span style="color:#cf222e">**11-30 新 commit 与两种交付的关系：**</span>

| <span style="color:#cf222e">对象</span> | <span style="color:#cf222e">是否受影响</span> | <span style="color:#cf222e">说明</span> |
| --- | --- | --- |
| <span style="color:#cf222e">Aktoria 策略（§11）</span> | <span style="color:#cf222e">无直接影响</span> | <span style="color:#cf222e">Drive 规则只作用于 Bio 任务 131，Aktoria 的"仅 `task_id` 选任务"只作用于非 Bio 任务，两者不会同时命中同一个 episode</span> |
| <span style="color:#cf222e">Yun 来源（RealSense、ZED）</span> | <span style="color:#cf222e">无直接影响</span> | <span style="color:#cf222e">来源识别和设备包没有改动；长任务执行方式和 90 分钟超时对它们同样生效</span> |
| <span style="color:#cf222e">Verlet 基线</span> | <span style="color:#cf222e">有</span> | <span style="color:#cf222e">Order 73 任务来源、Bio 题库、超时、执行方式、资产摘要</span> |
| <span style="color:#cf222e">Order 77</span> | <span style="color:#cf222e">无</span> | <span style="color:#cf222e">Drive 规则不是 73 就返回空</span> |

---

## 15. 测试关注点（回归与新增）

### 15.1 对 Verlet 基线的回归（风险最高，因为改动在共用路径上）
1. Verlet 账号（`1713449`、`1676140`）正常交付，行为与改动前一致：设备映射、夹爪四路推断、30 fps、归一化后还原电机弧度。
2. 未登记账号或邮箱冲突的数据报 `source_not_found`，且不拖垮其他行。
3. 已 `copy_started` 的 Verlet 行继续续传，不触发来源识别。
4. 旧缓存 artifact 重试：`assets_sha256` 变化后，未 copy 的行 refresh 后重转，已 copy 的不变。
5. follower 夹爪越界容差由"零容忍"改为 ≤1%，边界值（恰好 1%、略超 1%）符合预期。
6. 非 Aktoria 组织：60 fps 容差、burst 容忍、下标配对、按 `task_id` 选任务都不应生效。
7. <span style="color:#cf222e">Order 73 审核清单：清单内 episode 的任务来自 Drive 定义；清单外仍走原来的 Bio 或数据库路径；`order_key` 不是 73 时不触发。</span>
8. <span style="color:#cf222e">身份校验：uploader 不是 `1713449`、`platform_task_id` 不是 131、`/task_info` 哈希与清单不一致，都应报错而不是静默回退。</span>
9. <span style="color:#cf222e">用审核清单交付的 episode：客户包的 `annotations.json` 不含供应商名，供应商名扫描通过；内部 `files.validation.task_mapping` 仍保留 Drive 文件和版本。</span>
10. <span style="color:#cf222e">7 个 Bio Lab 任务（`BIO-NEW-957`、`1547`、`1644`、`1645`、`1646`、`1648`、`1649`）以前因需要人工审核而失败，现在应能交付，且指令、成功标准与 Drive 工作簿一致。</span>
11. <span style="color:#cf222e">转换超过 90 分钟报 `conversion_timeout`。</span>
12. <span style="color:#cf222e">部署后 `assets_sha256` 变化：已 `succeeded` 的旧行与新行混在同一订单时，整单报告的行为（§6.2）。</span>

### 15.2 Yun 新来源
13. RealSense：归一化夹爪、不排序时间戳、重复关节观测去重、冲突报错、MCAP 含 `gripper_limits` 报错、`frame_id` 与 `child_frame` 不一致报错。
14. ZED：follower 极值定开闭、有标定记录时用记录、leader 固定 `[1, 0]`、立体裁剪后的 960×600 与标定一致。
15. Bayley 代传：`verlet_to_prismax` 为 Verlet；`svo2_mcap_convert` 加 Foundry 命中为 Yun ZED；路径 `upload_id` 不一致或未命中为 `source_not_found`。
16. 识别与快照之间 MCAP generation 变化报 `source_changed`。

### 15.3 Aktoria 策略
17. 组织 18、ZED、帧数不一致：配对成功并写入 `camera_timestamp_pairing`；其他组织同样数据应失败。
18. 组织 18 非 Bio 任务：MCAP 标题与数据库不一致仍能通过；`task_id` 与 `platform_task_id` 不一致仍失败。
19. 60 fps 实测 59.4 与 60.6 的边界，以及 59.39 与 60.61；非 `high` 相机；跨包速率不一致。
20. burst 数 5 与 6、含零间隔、`--strict`；交付 `warnings` 是否含 G04 或 D02。
21. 整单报告：组织 18 的 Complete Order report 能通过；混入非 Aktoria 策略的包则 G01 或 C01 FAIL。
22. Order 77：当前成员、历史目标、`not_queued`、`current_members_only`；其他订单结果不变。

### 15.5 12-02 ~ 12-07 新增测试点

35. <span style="color:green">**视频重复度检查（`a4d4a8a6`）。** Org 15/18 下，`data_video_duplicate_reviews` 中 score=100 的 episode 在 `check_eligible()` 阶段报 `duplicate_video` 而不是 `ineligible`；score=99.999 不触发；其他 org 不检查此表。</span>
36. <span style="color:green">**编辑过 task_info 的 Yun MCAP（`a4d4a8a6`）。** library 为 `'yam-data-collect task-info editor'` 的 Yun 上传：三路相机 topic 和尺寸匹配时识别为 `yun_rs`；相机数量不足/尺寸不符/frame_id 不匹配时报 `source_not_found`。</span>
37. <span style="color:green">**Order 73 Bio 131 白名单路径（`bdbd6f33`）。** 白名单内 episode 使用 `order73_biology_definition`（`annotation_scope='order73_bio131_category'`），`task_description` 作为录制提示词；白名单外的 Order 73 Bio 131 episode 仍走 BIO-NEW；非 Order 73、非 Org 15 的 task 131 也走 BIO-NEW。</span>
38. <span style="color:green">**Verlet task 155 供应商审核分组（`a782b25e`）。** 在 `verlet_155_episode_index.csv` 中有记录的 episode 按分组匹配；upload × title 有歧义时 `TaskMismatch`；`needs_review` 的分组拒绝；episode 对应的 upload 与索引不一致报错。</span>
39. <span style="color:green">**Verlet task 155 `verlet_others.json` 正则兜底（`58663b01`）。** 未在供应商审核分组中命中时，按 `title_key` 在 `verlet_others.json` 查找；命中唯一条目成功；命中多条报错；未命中继续走 Order 73 精确回退（§3.6）或 `TaskMismatch`。</span>
40. <span style="color:green">**Order 77 额外 task（`58663b01`）。** Order 77 的 `data_order_additional_episodes` 中 task 不在 `data_order_items` 的 episode 能正常入队；其他订单同情况应报 `ineligible`。</span>
41. <span style="color:green">**Abaka `--abaka-main-60fps` 组装（`44400433`）。** Org 15 的 60 fps Verlet 录制，实测 `high` 相机 59.5 fps：组装通过 G04 WARN，`main_camera_rate` 为"Abaka nominal 60 fps..."；G04 WARN 并入交付 `warnings`。实测 59.49 / 60.61 应 G04 FAIL。整单报告组装同样带此标志。</span>
42. <span style="color:green">**工位标定包选择（`1bf7dc93`）。** MCAP 中有 `station` metadata 的 Verlet 录制：`station_id` 命中 `index.json` 时，`device_mapping.schema_version='station_calibration_v1'`，`sensors.json extra.station_calibration` 记录工位身份；相机实测分辨率与 `delivery_cameras.json` 不一致时 preflight 失败；`supplement/urdf/` 包含完整标定文件。</span>
43. <span style="color:green">**工位标定不影响 Luma 交付（`554fa629`）。** Luma 配置的 snapshot 不含 `station_calibration_version`；Luma `transform()` 不写入 `prismax_station_calibration` metadata 和 attachment；旧有 Luma 交付行的 `service.py` 不检查标定变化。</span>
44. <span style="color:green">**Order 73 Abaka ZED 相机配对（`f9113750`）。** Org 15 + order_key 73 + `yun_zed`：帧数不一致时走下标配对，`camera_timestamp_pairing` 写入 `files.validation`；非 Order 73 / 非 Org 15 / 非 ZED 时仍报错。</span>
45. <span style="color:green">**T1 夹爪范围自适应（`f9113750`）。** follower 越界样本 ≤1%：保持声明端点；>1%：扩展范围为观测极值；常量端点：报错；T1 完成后 `evidence.json` 的 `gripper_calibration` 被回传到交付记录。</span>

### 15.1（续）12-08 新增测试点

29. <span style="color:green">**Verlet 关节时间戳去重（`29c87466`）。** 构造含重复 header 时间戳的 Verlet MCAP，转换应成功；相同时间戳的第二条消息被丢弃并写入日志；关节数据仅保留首条对应的值；夹爪范围统计只计入去重后的样本数。</span>
30. <span style="color:green">**Verlet 去重不影响 Yun。** 相同含重复时间戳的 MCAP 以 `yun_rs` 或 `yun_zed` 路径进入时，消息不被去重（原有的"strictly increasing timestamps"报错仍触发）。</span>
31. <span style="color:green">**task 155 Order 73 精确回退（`27414795`）。** Order 73 下 task 155 episode 的录制文字未命中任何正则，但在 `ord73_verlet_155_instructions.json` 中存在精确键，应成功转换并写入正确任务定义；文字既不匹配正则也不在精确 JSON 中，应报 `TaskMismatch`。</span>
32. <span style="color:green">**task 155 Order 73 回退不影响其他订单。** `order_key != 73` 时，task 155 正则无匹配仍直接报 `TaskMismatch`，不查精确 JSON。</span>
33. <span style="color:green">**task 155 正则命中优先。** Order 73 下录制文字同时命中正则和精确 JSON 时，使用正则匹配结果（精确 JSON 是 fallback，不是覆盖）。</span>
34. <span style="color:green">**资产摘要变化。** 两个 12-08 commit 修改了 `abaka_converter/converter/`，会更新 `assets_sha256`；部署后旧摘要成功行与新行混在同一订单的整单报告行为，与 §6.2 描述一致。</span>

### 15.4 CI 与部署
23. `24f000b` 与 `9ec4004` 带 `[skip ci]`，建议补跑 `order_delivery/tests`，尤其 `test_aktoria_camera_rate.py`、`test_repository.py`、`test_yun_capture.py`、`test_abaka_source.py`。
24. <span style="color:#cf222e">11-30 的 4 个 commit 也全部带 `[skip ci]`，只有 `test_verlet_drive_tasks.py` 的 2 个新用例，没跑过 CI，部署前先手动跑 `order_delivery/tests`。</span>
46. <span style="color:green">**12-02 ~ 12-08 资产摘要变化。** 15 个 commit 均修改了 `abaka_converter/` 下的文件，部署后 `assets_sha256` 更新；已 `succeeded` 的旧行与新行混在同一订单时，整单报告影响见 §6.2。</span>
47. <span style="color:green">**12-07 `29c87466`、`cd1ffb08` 带 `[skip ci]`，`638904b3` 为 merge commit。** 其余 12 个 commit 有 CI。部署前重点手动验证：`test_station_registry.py`、`test_bio_task_mapping.py`、`test_verlet_supplier_review.py`、`test_abaka_source.py`、`test_aktoria_camera_rate.py`、`test_gripper_calibration.py`。</span>
48. <span style="color:green">**Abaka worker CPU 变更（`a782b25e`）。** `cloudbuild.yaml` `_ORDER_DELIVERY_ABAKA_CPU` 由 2 升至 8；部署时确认 Cloud Run 配额足够，同时检查 Memory 8Gi 仍足够新的标定包处理。</span>
25. <span style="color:#cf222e">长任务模式：设置 `ORDER_DELIVERY_ABAKA_LONG_JOB` 后，`/tasks` 立即返回 `queued`，Job 能领到行并交付；未设置时走原路径；`/batches` 不受影响。</span>
26. <span style="color:#cf222e">长任务并发：多个 Job 任务不会领到同一行；租约过期的 `processing` 行能被下一次 Job 接手；已有 Job 在跑时不会重复启动；任务约 1 小时后不再领新行。</span>
27. <span style="color:#cf222e">长任务路径没有任何自动化测试，建议先在 beta 环境用少量行完整走一遍：唤醒、领行、转换、租约过期恢复、`conversion_timeout`。</span>
28. <span style="color:#cf222e">部署权限：运行时 service account 能读取并运行 Cloud Run Job，Job 数量和 CPU 配额足够。</span>

## 17. 速查：一句话区分

| | Abaka（Verlet，基线） | Aktoria / Yun |
| --- | --- | --- |
| 管线 | 同一条 | 同一条 |
| 数据 | Verlet YAM4，30 fps，相对时钟，电机弧度夹爪 | Yun RealSense、ZED，60 fps，UTC 时钟，RealSense 归一化夹爪 |
| 来源识别 | 基线无 | 上传者、MCAP 头、Foundry 表（所有 Abaka 交付都经过） |
| 对 Aktoria 订单 | — | 下标配对时间戳、仅 `task_id` 选任务、60 fps ±1%、≤5 个 burst 降为 WARN |
| 报告 | 严格 PASS/FAIL | 可带显式记录的 WARN |
| 风险重心 | 管线整体 | 共用路径回归，加 Aktoria 放宽边界 |
| <span style="color:#cf222e">任务来源（11-30）</span> | <span style="color:#cf222e">Order 73 的 Bio Lab 清单内 episode 用 Drive 审核定义；7 个 Bio Lab 任务放行</span> | <span style="color:#cf222e">不受影响</span> |
| <span style="color:#cf222e">执行方式（11-30）</span> | <span style="color:#cf222e">可选 Cloud Run Job，转换超时 90 分钟</span> | <span style="color:#cf222e">同左（共用）</span> |
| <span style="color:green">来源识别扩展（12-02）</span> | <span style="color:green">编辑过 task_info 的 Yun MCAP（library='yam-data-collect task-info editor'）→ 流式验证 3 路相机 → `yun_rs`；重复度 score=100 → `duplicate_video` 拒绝</span> | <span style="color:green">Yun 受益；Verlet 路径不受影响</span> |
| <span style="color:green">Order 73 Bio 131 分类标注（12-02）</span> | <span style="color:green">白名单 episode 走 `order73_bio131_category` 数据库路径，使用标准化定义</span> | <span style="color:green">不受影响（Aktoria 非 Bio 任务仍只认 task_id）</span> |
| <span style="color:green">task 155 完整审核链（12-02 ~ 12-08）</span> | <span style="color:green">供应商审核分组 → `verlet_others.json` → Order 73 精确回退 → TaskMismatch</span> | <span style="color:green">不受影响</span> |
| <span style="color:green">Abaka `--abaka-main-60fps`（12-03）</span> | <span style="color:green">Org 15 组装时接受 59.5–59.6 fps 作为标称 60 fps（比 Aktoria 更窄）</span> | <span style="color:green">Aktoria 保持原 ±1% 策略；互斥</span> |
| <span style="color:green">工位标定（station calibration）（12-07）</span> | <span style="color:green">按 MCAP metadata 中 station_id 选 `station_calibration_v1/` 子包，fitted 外参写入 `supplement/urdf/`</span> | <span style="color:green">Yun 路径未纳入（index 只包含 Verlet 工位）</span> |
| <span style="color:green">关节去重（12-08）</span> | <span style="color:green">读 MCAP 时对关节 topic 相同 header 时间戳去重（保留首条），解决偶发报错</span> | <span style="color:green">不受影响（Yun 路径不去重）</span> |
| <span style="color:green">task 155 Order 73 回退（12-08）</span> | <span style="color:green">Order 73 task 155 录制文字无正则命中时精确查 `ord73_verlet_155_instructions.json`</span> | <span style="color:green">不受影响</span> |
