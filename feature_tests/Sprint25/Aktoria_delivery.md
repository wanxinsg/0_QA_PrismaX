# Aktoria / Yun 交付改动：Commit 列表与逻辑分析

> 整理日期：2026-11-30（UTC+8）
> 仓库：`app-prismax-rp-backend`，分支 `testing`
> 范围：`9678ddc081b907d2e3105d62214cef84b930beb0`（含）→ `testing` 最新 `24f000b`
> 作者：均为 `lanmanc`；时间 2026-11-28 ~ 2026-11-29
> 与既有文档的关系：Abaka 基础管线见同目录 `abaka_delivery.md`。本文只描述这 9 个 commit 在其上新增/改变的行为。

---

## 1. 一句话总结

这一批 commit 让 Abaka 交付转换器**支持 Yun 供应商的两种新采集工位（RealSense 平台、ZED 平台）**，并围绕 **Aktoria 订单（**`organization_id = 18`**）** 的数据特点，增加了一组"受限放宽"策略：

| 主题 | 解决的问题 |
| --- | --- |
| 供应商/工位识别 | 上传账号不足以区分 Verlet / Yun / Bayley 代传，需要读 MCAP 头与 Foundry 工位表 |
| 新工位包 | `station_rs_61cm`（D405/D435）、`station_zed_61cm`（ZED XM）的 URDF、相机、profile |
| 夹爪标定 | RealSense 为 0/1 归一化；ZED 缺标定时用 follower 观测极值，且允许 1% 越界 |
| 相机时间戳 | ZED 帧数与 CameraInfo 数不一致时按下标配对（仅 Aktoria） |
| 任务选择 | Aktoria 非 Bio 任务只按数据库 `task_id` 选，不再比对 MCAP 标题 |
| 校验容差 | 主相机 60 fps ±1%；少量正向短间隔（burst）降为 WARN |
| 订单统计 | Order 77 的统计与当前列表只看当前成员 |

---

## 2. Commit 列表（旧 → 新）

| # | Hash | 日期 | 标题 | 主要文件 |
| --- | --- | --- | --- | --- |
| 1 | `9678ddc` | 11-28 | Support Yun RealSense and ZED stations in Abaka delivery | `sources.json`、`build_packet.py`、`convert_abaka.py`、`prepare_yam_t1.py`、`gripper_calibration.py`、`bio_tasks.py`、`order_delivery/abaka.py`、`abaka_source.py`(新)、`repository.py`、`service.py`、`storage.py`、`devices/station_rs_61cm/*`、`devices/station_zed_61cm/*`、`data/foundry_svo2_episodes.csv.gz`(新) |
| 2 | `fda5aff` | 11-28 | Pair unmatched Aktoria ZED camera frames with recorded timestamps by index | `build_packet.py`、`abaka.py`、`ABAKA.md` |
| 3 | `f45fe81` | 11-28 | Select Aktoria non-Bio tasks by database task ID | `task_config.py`、`build_packet.py`、`abaka.py` |
| 4 | `b64546f` | 11-28 | Use per-episode follower extrema for missing Yun ZED gripper limits | `gripper_calibration.py`、`convert_abaka.py`、`prepare_yam_t1.py`、`build_packet.py`、`ABAKA.md` |
| 5 | `feeb010` | 11-28 | Allow up to one percent of follower gripper samples outside calibration | `build_packet.py`、`prepare_yam_t1.py` |
| 6 | `df33035` | 11-28 | Apply the Aktoria main-camera 60 fps tolerance during delivery validation | `convert_abaka.py`、`vendor/.../kit.py`、`validate_delivery.py`、`abaka.py`、`batches.py` |
| 7 | `9ec4004` | 11-29 | Scope Order 77 delivery statistics and current listings to its members `[skip ci]` | `repository.py` |
| 8 | `11bda34` | 11-29 | Merge `origin/testing` into `aktoria/d02-frame-timing` | 合并提交，相对第一父提交仅带入 `repository.py`（即 #7） |
| 9 | `24f000b` | 11-29 | Allow isolated positive frame-timing bursts for Aktoria 60 fps packets `[skip ci]` | `convert_abaka.py`、`kit.py`、`media_checks.py`、`util.py`、`validate.py`、`validate_delivery.py` |

整体：`9678ddc^..testing` 共 69 个文件，+3900 / −133（大部分是两个工位包的 STL/URDF 资产）。新增/修改测试：`test_abaka_source.py`、`test_yun_capture.py`、`test_aktoria_camera_rate.py`、`test_bio_task_mapping.py`、`test_repository.py`、`test_gripper_calibration.py`。

---

## 3. 逻辑分析

### 3.1 供应商与采集工位识别（#1，`order_delivery/abaka_source.py`）

此前 Abaka 默认 `verlet_mp4`。现在在 **claim 之后、首次拷贝之前**先做来源确认。

**触发时机**（`service.process`）

- 仅 `profile == 'abaka'`；
- 若 `files.copy_started` 已为真，则必须已有原始校验 artifact，不再重新识别；
- 否则调用 `AbakaProfile.confirm_source(row, storage)`，结果写入 `row['capture_profile']`，后续 `metadata()`、`completion_policy()` 均优先用它（回退到 `config.source_profile`）。

**步骤**

1. **上传者识别** `uploader_kind(source)`
   - 账号 ID 表：`1713449`、`1676140` → verlet；`1665748` → yun；`1590031` → bayley。
   - 邮箱别名表：`verletrobotics@gmail.com`、`xiatao@verlet.co` → verlet；`somet12345@163.com` → yun；`bayley@prismax.ai` → bayley。
   - ID 与各邮箱命中的集合必须**恰好 1 种**；零种或多种均报 `source_not_found`（unrecognized / conflicting uploader identities）。
   - 邮箱来自 `Repository.claim()` 新增的一次查询（`users.email / user_profile_email / linked_email`），只在 Abaka 且尚未开始拷贝时执行，只放进内存中的 `row['source']['uploader_emails']`，不进入交付包。
2. **只读 MCAP 头**
   - `Storage.read_abaka_mcap_header()` 取前 4096 字节（`HEADER_READ_SIZE`），用 `if_generation_match` 锁定 generation；已有快照则读快照里的 `input.mcap`，没有则读 `raw_mcap_path` 并记下 generation。
   - `_library()` 手工解析 MCAP magic + 第一条 Header 记录里的 `library` 字符串，不扫描消息体。
3. **按账号类型选 profile**
   - **verlet** → `verlet_mp4`（沿用旧逻辑，旧默认 machine 映射不变）。
   - **bayley**（共享代传账号）→ `resolve_proxy_source`：
     - `library == verlet_to_prismax` → `verlet_mp4`；
     - `library == svo2_mcap_convert` → 还要满足：原始路径形如 `raw/<upload_id>/<staging_id>.mcap`，`upload_id` 与 Cloud SQL 一致，且 `(upload_id, staging_id)` 命中打包的 Foundry 导出表 `foundry_svo2_episodes.csv.gz`（2026-11-13，`rig='svo2_stereo'`）→ `yun_zed`；
     - 其他 library → `source_not_found`。
   - **yun** → `resolve_yun_source`：`svo2_mcap_convert` → `yun_zed`；匹配 `mcap-ros2-support X; mcap Y` → `yun_rs`（后续 preflight 还要求 3 个 RealSense CameraInfo topic）；其他报错。
4. **一致性校验**（`service.process`）
   - 若识别出了 `pinned_mcap`，快照后核对 `input.mcap` 的 `name + generation`，不一致报 `source_changed`（要求 refresh）。
   - 已有缓存 artifact 且 `capture_profile ∈ {yun_rs, yun_zed}` 且尚未开始拷贝时，检查缓存里的 `device_package` 是否等于当前 `sources.json` 要求的包，不一致报 `assets_version`（缓存包用了旧设备包，需要 refresh）。
5. `metadata()`
   - adapter 白名单扩为 `yam_motor_radians_v1 / yam_normalized_v1 / yam_zed_v1`。
   - `yun_rs`、`yun_zed` 只要有 `machine_id` 就直接绑定 profile 里的 `device_package/station`，`match_method = uploader_and_capture_rig`（不再查 `machines` 表）。
   - 旧的"未登记 Verlet 机器用 YAM4 默认包"仅对 `verlet_mp4` 生效。

### 3.2 新增 source profile 与工位包（#1）

`config/sources.json` 新增：

| profile | adapter | rig | 工位/设备包 |
| --- | --- | --- | --- |
| `yun_rs` | `yam_normalized_v1` | `mp4_platform` | `station_rs_61cm` |
| `yun_zed` | `yam_zed_v1` | `svo2_stereo` | `station_zed_61cm` |

两者 `completion` 沿用 `follower_reset_with_fallback`（`near_zero_rad=0.25`，`backoff_s=5.0`）。

两个工位包的 profile 约束（`profile.json`）：

| | `station_rs_61cm` | `station_zed_61cm` |
| --- | --- | --- |
| 相机 | 顶部 D435 + 两个腕部 D405 | 3 × ZED XM |
| 分辨率 | high 960×540；左/右腕 848×480 | 全部 960×600 |
| `gripper_input_unit` | `normalized` | `mixed` |
| `shared_leader_follower_gripper_limits_confirmed` | `true` | `false` |
| 相机内参 | 不在 cameras.json（空），取 MCAP 的 CameraInfo | 同左 |
| 外参 | 供应商确认的共用外参（`camera_calibration_policy = mcap_intrinsics_shared_extrinsics`） | 同左 |

`convert_abaka.py` 中的平台适配：

- `read_cameras(platform=True)`：URDF 必须含 `platform_center_pole_link`（取代 `base_link`），`high` 相机父帧为该 link；允许 `intrinsics_33` 为空。
- `episode_cameras`：平台 rig 要求 CameraInfo 的 `frame_id` 等于 cameras.json 的 `child_frame`；视频尺寸校验使用 `rig.crop`。
- `inspect_episode`：`row.rig` 必须等于 profile rig，支持 `mp4_relative_clock / mp4_platform / svo2_stereo`。
- 平台类 profile 的 conventions：`gripper_input_unit`（RS=`normalized`，ZED=`mixed`）、`shared_leader_follower_gripper_limits_confirmed`（RS=true，ZED=false）。
- 两个 Yun 工位 URDF 的左右臂 1–6 轴上下限各向外扩 0.15 rad（例如 joint1 为 −2.76799 ~ 3.29159，与 `verlet_yam4` 的 URDF 同轴数值一致）。依据：`ABAKA.md` 新增说明；本批 commit 未改动转换器代码，该容差直接体现在新增的两份 URDF 中。

### 3.3 RealSense（`mp4_platform`）读取逻辑（#1，`build_packet.py`）

- 新 rig：`RIGS["mp4_platform"] = mp4_relative_clock + fps=60 + clock=utc_unix + platform_timestamps=True`。
- **关节名检查放宽**：只要不是带 `crop` 的 rig，就要求 `joint1..joint6, gripper`；报错文案更通用。
- **平台设备重复发布**：`append_platform_joint`——同一时间戳且位置完全相同的重复观测直接丢弃；时间戳相同但内容不同，或时间倒退，抛 `conflicting or out-of-order device timestamp`。
- 相机时间：`platform_timestamps` 时
  - 不使用视频自带 SVO2 epoch；
  - CameraInfo 时间戳**不排序**，保持原顺序；
  - 不做 `reconform_late_stamps`；
  - 仍要求严格递增。
- 夹爪：**不允许** MCAP 里出现 `gripper_limits`（否则报 `unexpected gripper_limits for normalized capture`）；标定记为 `{source: driver_normalized, closed: 0.0, open: 1.0, units: normalized}`；leader 固定端点 `[0.0, 1.0]`，来源 `factory`。
- `prepare_yam_t1.py`：RS 不再把动作换算回电机弧度（整段 `motor_commands/stats` 重写被 `if not normalized` 跳过）；`sensors.json` 里夹爪记为 `gripper_unit=normalized`，`gripper_range=[0,1]`；`episode.json` 的 `action_convention` 与 README 文案改为"弧度关节 + 归一化夹爪（0 关 1 开）"。
- 附带：`shutil.copytree(..., copy_function=shutil.copy)`，避免复制 URDF meshes 时带元数据导致的问题；`print` 帧数改为 `info['total_frames']`。

### 3.4 ZED（`svo2_stereo`）夹爪标定（#1 → #4）

ZED 的 leader 指令是 **1 关、0 开**（`fixed_leader_limits = [1.0, 0.0]`），follower 反馈是电机弧度。

- **#1 初版**：缺 `gripper_limits` 时用 `infer_zed_follower_limits`：把每个 follower 样本匹配上一刻的 leader 指令，取 leader ≤0.1 / ≥0.9 的样本，各至少 10 个，用 10/50/90 分位判断两簇不重叠、中位数差足够大，再用 follower 全程最小/最大值，方向由 leader 簇决定。不满足则抛错（方向模糊/样本不足）。
- **#4 简化**：删除上述方向推断，改成与其他 profile 同一条路径：`resolve_gripper_calibration([], ranges, topics=FOLLOWER_GRIPPER_TOPICS)`。
  - 仅统计 follower 夹爪 topic（新增 `FOLLOWER_GRIPPER_TOPICS`，`GripperRangeAccumulator(topics)` 可参数化）。
  - 每侧 **follower 最小值 = 开，最大值 = 闭**，`source='approximate'`，`method` 记为 "Per-side follower motor-angle extrema, minimum open and maximum closed"。
  - evidence 的 `review_assumption`：Per-side observed follower motor angles for this episode: minimum open, maximum closed。
  - 有 `gripper_limits` 记录时仍优先使用记录（`source` 为 factory/measured 的判断逻辑对 ZED 不适用，`source='factory' if fixed_leader_limits else 'approximate'`，且 `records and not zed` 才走 factory/measured）。
  - 业务含义：该范围只描述本段实际运动，不代表物理极限（`ABAKA.md` 已更新）。
- **#5 follower 越界容差**：`prepare_yam_t1.py` 原来要求 follower 夹爪必须完全落在 `[closed, open]` 内，现在改为计算 `gripper_outside_fraction`（归一化后 `<-1e-6` 或 `>1+1e-6` 的样本占比），写入 `evidence.follower_outside_fraction[side]`，**超过** `MAX_OUT_OF_RANGE = 1%` **才报错**。该函数同时被 leader 归一化复用，行为一致（>1% 拒绝，≤1% 先 clip 到 [0,1]）。
- 注意：由于 ZED 的范围取自 follower 自身极值，ZED 下 follower 越界基本为 0；#5 的容差主要对"记录了标定值"或 RS/其他路径起作用。

### 3.5 Aktoria 专属规则（`AKTORIA_ORGANIZATION_ID = 18`）

在 `order_delivery/abaka.py` 里统一以 `row['organization_id'] == 18` 开关，转成 episode 元数据或命令行参数传给转换器。

**(a) ZED 相机时间按下标配对（#2）**

- 仅当 `capture_profile == 'yun_zed'` 且属于 Aktoria：episode 加 `pair_unmatched_camera_frames_by_index = True`；`build_packet` 中再要求 `rig == svo2_stereo`。
- `read_mcap(preserve_camera_order=True)` 不再对 CameraInfo 时间戳排序。
- `camera_times(..., pair_by_index=True)` 返回 `(timelines, pairing)`，优先级：
  1. 视频带 SVO2 epoch → `epoch + pts`；
  2. 帧数 == CameraInfo 数 → 直接用 CameraInfo；
  3. 否则（仅当开启 pair 且两边至少 2 个）→ 取 `min(视频帧数, CameraInfo 数)`，前 N 帧与前 N 个时间戳按下标配对，并记录 `{method: paired_by_index, video_frames, camera_info_timestamps, paired_count}`；
  4. 都不满足 → `SystemExit` 报没有逐帧采集时间。
- 配对得到的时间线跳过 `reconform_late_stamps`，仍必须严格递增。
- `episode.json.extra.camera_timestamp_pairing` 记录采用该规则的相机和原始数量。
- 风险（文档已写明）：按位置配对**无法确认中途是否掉帧**，时间戳可能与画面错位。

**(b) 非 Bio 任务只按数据库** `task_id` **选（#3）**

- Aktoria 且非 Bio 任务：`episode['use_database_task_id_only'] = True`。
- `database_task_for(..., use_database_task_id_only=True)` 直接返回已保存的数据库定义，`mapping_provenance.match_method = 'database_task_id'`，**跳过** MCAP 标题与数据库场景/候选标题的一致性校验（原来不一致会抛 `TaskMismatch`；task 49 的 LiPo 电压特例也被跳过）。
- 仍保留 `task_id != platform_task_id` 的保护。
- 为保证 provenance 一致，把原来末尾的 `mapping_provenance` 抽成 `provenance` 变量。

**(c) 主相机 60 fps ±1% 容差（#6）**

- Aktoria 的 `convert_abaka` 加 `--aktoria-main-60fps`；整单报告 `batches.assemble_order` 也对 Aktoria 加同一个参数。
- `kit.py assemble` / `validate_delivery._cameras`：仅对 `sensor_id == 'high'`、`sensor_type == camera`、有实测值且 `59.4 ≤ hz ≤ 60.6` 的相机，把比较用的四舍五入速率归为 60；实际样本与汇总不改，保持原始时间戳和实测频率。
- 若有被放宽的相机，`rep.policy['main_camera_rate'] = 'Aktoria temporary 60 fps tolerance: +/-1%'`；G04 返回 **WARN**（不是 PASS），detail 为 "high camera measured a to b fps"；仍有真正的跨包差异则保持 FAIL。
- `abaka.py` 在 Aktoria 时把 assembly 报告里的 G04 WARN 并入交付元数据 `warnings`。

**(d) 短暂正向 burst 容忍（#9）**

- 新增 `--aktoria-main-60fps` 到 `kit.py convert/check`（policy 参数组），但 `--strict` 时无效。
- `media_checks._frame_rate`（D02）：每集 burst（间隔 < 中位数一半）数量 `≤ 5`、`fps == 60`、所有间隔 `> 0`，且 policy 开启且非 strict → 记 WARN（"accepted under Aktoria 60 fps policy"）；其他情况（超过 5 个、非 60 fps、出现零/负间隔）仍 FAIL。D02 的 `rep.ok(..., warn=not probs)` 使仅有 warnings 时状态为 WARN。
- **报告指纹与策略绑定**：新增 `fingerprint_policy()`（取代 `POLICY_KEYS`），仅当策略真的用到时才在指纹中带 `aktoria_main_60fps=True`；`validate_packet` 在没有 D02 WARN 时会把该标记移除，避免无谓绑定。
- **防串用**：`conversion_report`（C01）和 `validate_delivery._validated`（G01）在非 Aktoria 汇总时，若发现包是在 Aktoria 60 fps 策略下验证的，直接 FAIL（"packets validated under the Aktoria 60 fps policy"）。`Packet` 新增 `aktoria_main_60fps` 属性，从报告 policy 读取。
- 转换器在 `customer_validation` 阶段把 `--aktoria-main-60fps` 追加进 `policy`，与 `--strict` 互相独立（strict 下 kit 内部忽略）。

### 3.6 其他小改动（#1）

- `bio_tasks.resolve_bio_task`：对 `(uploader 1665748, episode 176175)` 增加视频复核例外，强制映射到 `BIO-NEW-190-R`（须确认 `source_release == 'BIO-B1-REV'`、录制 ID 即该 canonical、且历史指令不冲突），`method = confirmed_episode_video_revision`。
- `abaka.py`：交付校验失败时，除读取 `failure.json`，还会解析 `delivery/validation/delivery_report.json`，把 `FAIL` 检查项拼成 `Episode <pid>, delivery validation: ...`，错误码 `abaka_validation`。

### 3.7 Order 77 统计与列表（#7，`repository.py`）

仅对 `order_id == 77`：

- **统计 groups**：数据源由 `data_order_delivery WHERE order_key=:id` 换成子查询：
  - 当前目标 `(bucket, prefix)`：用订单当前成员（`EPISODES` 视图 + `o.id`）左连接已有交付记录，没有记录的显示 `not_queued`，时长取交付记录或成员的 `duration_seconds`；
  - 历史目标：`UNION ALL` 其他 `(bucket, prefix)` 的交付记录，保留历史账本。
- 返回结构新增 `current_members_only: true`。
- **episodes 列表**：非历史视图（`not historical`）时追加 `AND a.episode_id IS NOT NULL`，即只显示当前成员，不再显示已被移出订单的历史交付行（原本只有 `job_id` 过滤才这样做）。
- 目的：Order 77 当前选择变化后，统计和列表不再混入已不属于它的 episode，同时历史目标的账本不丢失。
- 对其他订单行为不变。

---

## 4. 数据流（Yun / Aktoria 新增部分）

```
Abaka Worker claim
  └─ (abaka, 尚未 copy_started) 查 users 邮箱别名 → row.source.uploader_emails
service.process
  ├─ repo.check_eligible
  ├─ confirm_source
  │    ├─ uploader_kind  → verlet | yun | bayley
  │    ├─ read_abaka_mcap_header (4 KiB, 锁 generation)
  │    └─ library → capture_profile: verlet_mp4 | yun_rs | yun_zed
  ├─ refresh_rules / snapshot；核对 pinned MCAP generation
  └─ Abaka metadata
       ├─ device_package/station = profile 固定绑定（Yun）
       ├─ Aktoria? → pair_unmatched_camera_frames_by_index (ZED)
       │            → use_database_task_id_only (非 Bio)
       └─ command 追加 --aktoria-main-60fps
convert_abaka
  ├─ inspect_episode：rig / 夹爪标定（RS 归一化；ZED follower 极值）
  ├─ build_packet：读 MCAP、相机时间（SVO2 epoch / CameraInfo / 下标配对）
  ├─ prepare_yam_t1：单位/夹爪转换，follower 越界 ≤1%
  ├─ kit.py convert --deep [--aktoria-main-60fps]   (D02 burst ≤5 → WARN)
  └─ kit.py assemble [--aktoria-main-60fps]         (G04 主相机 59.4~60.6 → WARN)
batches.assemble_order：Aktoria 整单报告同样带该参数
```

---

## 5. 风险与测试关注点

1. **来源识别失败路径**：未知账号、多重身份、非 MCAP/截断头、未知 library、Bayley ZED 不在 Foundry 表、路径 upload_id 与 DB 不一致 → 均应为 `source_not_found`；MCAP generation 在识别期间变化 → `source_changed`。
2. **缓存与 refresh**：已缓存的旧 Yun 包（旧 device_package）在未 copy_started 时必须被拒绝（`assets_version`）；已 `copy_started` 的不应重新识别来源。
3. **RealSense**：重复发布的相同关节观测被去重；时间戳冲突/倒退报错；MCAP 中出现 `gripper_limits` 报错；夹爪输出为 0/1 且不被换算为电机弧度。
4. **ZED**：缺标定时 follower min/max 作为开/闭，标 `approximate`；有标定记录时用记录；leader 固定 `[1,0]`。
5. **越界容差**：follower / leader 夹爪越界 ≤1% 通过并写入 evidence，>1% 报错。
6. **Aktoria 隔离**：非 Aktoria 订单不得使用下标配对、`use_database_task_id_only`、60 fps 容差；混入 Aktoria 策略验证的包到非 Aktoria 汇总会 FAIL（G01/C01）。
7. **下标配对的数据质量**：时间戳可能错位，需要依赖 `episode.json.extra.camera_timestamp_pairing` 追踪；对客户是否可接受需业务确认。
8. **Aktoria task_id 模式放弃了标题校验**：若数据库任务被配错，转换器不会再发现 MCAP 与任务不匹配。
9. **burst 容忍边界**：恰好 5 个、6 个、`fps != 60`、含 0/负间隔、`--strict` 下的行为；报告 policy 与指纹是否按预期出现/移除。
10. **Order 77**：当前成员、历史目标、`not_queued` 状态、`current_members_only` 标志；其他订单结果不变。
11. **提交标注** `[skip ci]`：#7、#9 未经 CI，建议补跑 `order_delivery/tests`（特别是 `test_aktoria_camera_rate.py`、`test_repository.py`）。

---

## 6. 对应测试文件

| 文件 | 覆盖点 |
| --- | --- |
| `tests/test_abaka_source.py` | 账号/别名识别、冲突与未知账号、Verlet 优先、ZED 需账号 + Foundry 精确匹配、MCAP 头 library 解析 |
| `tests/test_yun_capture.py` | 以固定 MCAP 覆盖默认映射、ZED 头选 ZED 包、仅 Aktoria ZED 开下标配对、不匹配帧只用前缀、工位资产引用光学帧与交付流、重复设备观测必须一致 |
| `tests/test_aktoria_camera_rate.py` | 未取整测量值判容差、跨包仅放行容差内速率、孤立 burst 仍可见、其他速率/时间戳失败仍阻塞、assembly 使用包策略 |
| `tests/test_bio_task_mapping.py` | EP-176175 修订版映射、Aktoria 非 Bio 任务按 task_id |
| `tests/test_gripper_calibration.py` | ZED 只用 follower 极值（即使 leader 从不闭合）；夹爪越界比例在 1% 边界（恰为 1% 通过，>1% 失败，NaN 报错） |
| `tests/test_repository.py` | Order 77 范围统计与列表 |
| `tests/test_abaka_integration.py` | 小幅调整以适配新接口 |
