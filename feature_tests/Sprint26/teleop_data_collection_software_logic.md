# `teleop-data-collection-software` 逻辑分析

> 分析日期：2026-10-23（UTC+8）  
> 分析依据：仓库代码（`desktop.py`、`collector_desktop/*`、`desktop.html`、`scripts/*`、`.github/workflows/*`、`vendor/provenance.json`）。结论均来自代码实现，没有引用 `teleop_data_collection_package_logic.md`。  
> 应用名：PrismaX Collector（窗口标题 `PrismaX Collector · <version>`）  
> 代码版本：`collector_desktop.__version__ = '0.3.0'`

---

## 1. 一句话总结

这是一个给**采集操作员**用的桌面客户端（pywebview + Qt，仅 Linux 能真实录制）。它把"登录 PrismaX → 选 Job/Task → 连相机 → 录 Episode → 本地检验 → 通过 SDK 上传"这条流程做成一个本地应用：

- **录制**：不自己写录制逻辑，而是在**独立子进程**里调用 vendored 的 `QueuedEpisodeCollector`，由它采集机械臂遥测 + 三路 RealSense 视频，产出 `MCAP + 3 个 MP4`。
- **管理**：用本地 SQLite 记录 Episode 和上传批次，文件指纹（SHA-256）防篡改、防重复。
- **检验**：复用上游的 `validate_mcap` / `validate_video_assets`，只做本地质检，不代表云端验收。
- **上传**：用 vendored 的 `prismax` SDK，按"同 Job、同 Task、同机器人、同模式"组成一个**封存批次**，创建 Upload Session 后传文件，并支持中断恢复。

它**不碰 CAN、不启停 i2rt、不下发运动指令**，只读机械臂遥测。

---

## 2. 仓库结构

```text
teleop-data-collection-software/
├── desktop.py                 # 入口：单实例锁、Bridge、窗口、自检、worker 分流
├── desktop.html / desktop-ui.js / operator-ui.js / device-setup.js
│   camera-check.js / quality-report.js / desktop.css / styles.css   # 原生 App 的前端
├── collector_desktop/         # 本地后端
│   ├── service.py             # 业务核心（Job、配置、采集编排、检验、上传、恢复）
│   ├── access.py              # 管理员/员工本地身份与终端命令
│   ├── device_setup.py        # 设备配置表单 → 不可变 YAML 快照、标定确认
│   ├── store.py               # SQLite（settings / episodes / uploads）
│   ├── capture.py             # UI 进程侧：管理采集子进程（JSON-lines IPC）
│   ├── capture_worker.py      # 采集子进程：QueuedEpisodeCollector 的适配层
│   ├── camera_preview.py      # 纯相机检测/预览（无机械臂、无录制）
│   ├── capture_events.py      # 事件模式下给上游方法加生命周期回调
│   ├── capture_options.py     # 性能选项（仅 App 层）
│   ├── yam.py                 # 配置加载、遥测探测、导入发现、指纹、检验
│   ├── task_info.py           # 每条 Episode 的任务信息
│   ├── contracts.py           # DatasetAdapter / CaptureAdapter 协议（预留）
│   └── diagnostics.py         # 字段白名单诊断日志
├── vendor/
│   ├── teleop-data-collection-package/   # 采集器 fork（带补丁）
│   ├── prismax-sdk-python/               # PrismaX SDK 快照（带补丁）
│   └── provenance.json                   # 两个依赖的 base commit、补丁说明、文件 SHA-256
├── assets/capture-template.yaml          # 设备配置表单使用的 YAML 模板
├── scripts/                   # Nuitka 构建、Linux/macOS 打包、增量更新、构建输入校验
├── tests/                     # Python + Node 测试、打包产物检查
├── docs/                      # 说明文档
├── index.html / app.js / styles.css      # 旧的静态 UI 原型（不是真正的 App）
└── .github/workflows/         # linux-package.yml、linux-runtime-check.yml
```

注意：`index.html` + `app.js` 是早期的纯前端原型（localStorage、模拟数据），真正的 App 入口是 `desktop.py` + `desktop.html`。

---

## 3. 运行时架构

```text
┌──────────────── UI 进程 (desktop.py) ─────────────────┐        ┌──── 采集子进程 ────┐
│ pywebview 窗口 (Qt on Linux)                           │        │ capture_worker.py  │
│   desktop.html + JS                                    │        │                    │
│        │ js_api.invoke_json(method, payload)           │        │ CaptureRuntime     │
│        ▼                                               │ stdin  │  └ Queued          │
│ Bridge ── 白名单 allowed ── authorize() ──► Service    │ ─────► │    EpisodeCollector│
│                                         │              │ JSON   │ 或                 │
│                                         ├─ Store(SQLite)│ lines  │ CameraPreviewRuntime│
│                                         ├─ prismax SDK │ ◄───── │                    │
│                                         └─ CaptureProcess stdout│ state/saved/error  │
│                                            (管理子进程) │        │ /response 事件     │
└────────────────────────────────────────────────────────┘        └────────────────────┘
         ▲ 事件：Service._notify_capture → Bridge._send_events → window.receiveCaptureEvent
```

关键设计点（均可在代码中对应）：

| 设计 | 代码位置 | 说明 |
| --- | --- | --- |
| UI 与相机隔离 | `capture.py` / `capture_worker.py` | UI 进程不 import 相机库；录制和预览都跑在 `--capture-worker` 子进程。打包版（Nuitka）重新执行应用自身二进制，不是系统 Python |
| 方法白名单 | `desktop.py: Bridge.invoke` | 只有 `allowed` 集合里的方法才能被前端调用，其余返回"不支持的操作" |
| 错误脱敏 | `Bridge.invoke`、`Service._safe_error_text`、`submit` | 只有 `ValueError`（精确类型）、`UserFacingError`、`ImportLayoutError` 的文本会原样给前端；`pxu_...` Key、URL、本机路径都会被替换 |
| 单实例 | `desktop.py` | 对数据目录下 `instance.lock` 做 `flock`，防止两个实例同时创建 Upload |
| 一次一个后台任务 | `Service.submit` | `ThreadPoolExecutor(max_workers=1)`，`operation.state == 'running'` 时拒绝新任务 |
| 关窗保护 | `desktop.py: closing()` | 有后台任务或采集会话未断开时拒绝关闭窗口 |
| 事件驱动状态 | `Bridge._send_events` | 当 `ui_poll_enabled=False` 时，状态变化通过事件推送（`window.receiveCaptureEvent`），不再靠前端定时轮询 |

数据目录：`PRISMAX_COLLECTOR_DATA` 环境变量优先；否则 macOS 为 `~/Library/Application Support/PrismaX Collector`，Linux 为 `$XDG_DATA_HOME/prismax-collector`（缺省 `~/.local/share/prismax-collector`）。目录权限 `0700`。

---

## 4. 本地身份与权限（`access.py`）

三种角色：`locked`（默认）/ `admin` / `employee`。

| 动作 | 逻辑 |
| --- | --- |
| 首次启动 | `setup_admin(password)`：8–256 位，PBKDF2-HMAC-SHA256、16 字节随机盐、600000 轮，存进 `settings.admin_password`，不存明文 |
| 管理员登录 | `login_admin`：`hmac.compare_digest` 比对 |
| 员工登录 | `login_employee(name)`：姓名 1–80 字，必须先有管理员密码 |
| 权限判定 | `authorize(method)`：`public` 方法（snapshot、登录/登出等）直接放行；管理员放行全部；员工只能调 `employee` 集合（connect、refresh_jobs、refresh_hardware、camera_detect、camera_preview_connect、capture_connect、capture_command、validate、upload、resume、launch_terminals、set_employee_preview） |
| 切换身份 | `_identity_unlocked()`：录制进行中或后台任务运行中不允许切换人员 |
| 员工连接 PrismaX | `Bridge.invoke` 里：员工调用 `connect` 时 key 被强制置空，走 keyring 里管理员保存的 Key，员工自己不能输入 Key |

这只是本地流程门禁，**不是操作系统级安全**（代码注释也明确这样说明）。

管理员专属：设备配置（`device_settings`/`save_device_settings`）、终端命令配置、选择配置文件/存储目录（`Bridge.choose` 会检查 `access_role == 'admin'`）、测试模式删除等。

可选的**预设终端命令**（`set_terminal_config` / `launch_terminals`）：最多 4 组，默认 `automatic=False`。已尝试启动的命令会先持久化，之后重试/重启不会重放，需要管理员显式 `reset_terminal_launch`。终端数量与采集的机械臂数量无关。

---

## 5. 连接 PrismaX、Job 与 Task（`Service.connect` 等）

1. 校验 Key 必须以 `pxu_` 开头；空 Key 时从 keyring 取（服务名 `PrismaX Collector`，账号 `upload-key`）。
2. 用 `prismax.list_jobs(api_key=key)` 验证并读取分配，裁剪成 `{id, tasks:[{id, name, description, hours}]}`：
   - `description` 取 `details_description`，缺失/空为空串；
   - `hours` 取 `assigned_hours`。
3. `account = sha256(key)`：之后每条 Episode 和每个上传批次都带这个 account，用来保证"同一个 Key 才能续传/上传"；Key 轮换会导致旧批次失败（fail closed）。
4. `remember=True` 时才写 keyring，不写 SQLite / JSON。界面只显示 `pxu_••••` + 后四位。
5. `refresh_jobs` 失败会把 `self.jobs` 清空，避免继续使用过期的分配。
6. `assignment(job_id, task_id)`：只能选当前账号已分配的 Job/Task，否则报错。

Task 内容与上传分配是**两套概念**（`task_info.py`）：

- 默认：`task_id/task_name/task_description` 来自平台 Task；
- 员工可手填"细分任务"（`override`），三个字段必须同时给，长度上限 200/500/20000，不允许 `\x00`，ID 和名称不能为空；
- 上传使用平台 Job/Task，因此**同一平台 Task 下的不同细分任务可以同一批上传**。

---

## 6. 设备配置（`yam.py` + `device_setup.py` + `Service.configure`）

### 6.1 配置文件

- `configure(serial, config_path, mode)`：校验 YAML 并调用 `policy()`，然后把文件复制为 `<root>/configs/<sha256>.yaml`（按内容命名，已保存的配置就是不可变快照）。
- `mode` 只允许 `30hz` / `60hz`。`set_capture_mode` 切换前会用保存的 YAML 先校验，不通过则保持原模式，只影响后续的录制/导入，已有 Episode 保留自己的 `mode`。
- `load_capture_config` 支持 YAML 里的 `robot_roles`：只允许**两条从臂**（`left_follower`、`right_follower`），或**两条从臂 + 两条主臂**；三条等其他组合报错。缺省为两条从臂。

### 6.2 设备配置表单（管理员）

`device_setup.py` 把表单转成 YAML：

| 项 | 规则 |
| --- | --- |
| 机械臂 | `arm_count` 只能是 2 或 4 |
| 相机角色 | `cam_left` / `cam_high` / `cam_right`（顺序固定） |
| 30 Hz 预设 | 三路均 640×480@30，YUYV |
| 60 Hz 预设 | `cam_high` 960×540@60；`cam_left`/`cam_right` 848×480@60，YUYV |
| 标定确认 | `calibration_key = sha256(serial + width/height/fps/stream_format/intrinsics)`；`raw.calibration_confirmations[mode][role]` 必须等于当前 key。改序列号、模式参数或内参，旧确认自动失效 |
| `assert_calibrations` | 带 `device_setup_version` 的配置，录制前必须三路都已确认；老的导入配置不受此限（兼容） |
| CPU 亲和 | 每个 mode 单独保存 `recorder_cpu_set` / `live_video_cpu_set` |

### 6.3 机械臂遥测探测（`yam.probe_hardware`）

- 仅 Linux；没保存配置时返回 `unchecked`。
- 对配置里每个角色创建 `PortalTelemetryClient`，间隔 0.08 s 读两次；**`sequence` 和 `source_timestamp_ns` 都必须增长**才算 `ready`，只是端口通是不够的。
- 只读，不开 CAN、不发运动命令。
- `Service._full_snapshot`：`ready` 的结果超过 **30 秒**会降级为 `stale`（提示"开始录制时会再次检查"）。

---

## 7. 相机检测与预览（`camera_preview.py`）

独立于录制，使用 `kind: 'camera-preview'` 的 worker 会话：

1. `detect`：枚举 RealSense（只列 color 流，格式限 `yuyv`/`bgr8`），返回序列号与支持的 profile。
2. `connect`：`validate_streams` 要求 1–3 台、角色和序列号不重复、设备存在、YAML 的 `width/height/fps/stream_format` 在设备 profile 中，**不会猜测左/右**。
3. 逐台启动 `RealSenseCamera`（预览使用 `CameraIntrinsics.uncalibrated()`），各自一个读线程；6 秒内必须全部收到首帧。
4. 预览为 480×270、5 fps 的最新帧；运行中任何一路 3 秒没有新帧会置为 `error` 并关闭。
5. 预览会话**拒绝 `start`**（"相机检查不能录制 Episode"），`--worker-launch-self-test` 就是验证这一点。

---

## 8. 采集会话（`capture_connect` → worker）

### 8.1 UI 进程侧前置条件（`Service.capture_connect`）

- 必须是 `run_mode == 'real'` 且 Linux。
- Job/Task 必须是已分配的；已保存配置；`assert_calibrations` 通过。
- 要"开始录制"必须先有预览会话；会再次核对：预览相机状态为 `ready`、三个角色俱全、预览的 `role→serial` 与 YAML 完全一致、系统有 `ffmpeg`/`ffprobe`。
- 通过后**先关闭预览**，再新建会话：
  - `capture_sessions/<uuid>/session.json`（manifest：配置、`dataset_dir`、Job/Task、`defer_processing=True`、`operator_name`、预览与监控开关、`account` 等）；
  - `capture_sessions/<uuid>/next_episode.json`（下一条的任务信息和采集人）；
  - 数据目录 `<data_location>/captures/<uuid>/`。
- 启动 `CaptureProcess`，发送 `connect` 或 `connect_start`，成功后把 `hardware` 置为 `ready`。
- `service` 层本身不检查 `self.hardware.state`，遥测可用性由上游 `collector.start()` 在启动阶段检查。

### 8.2 Worker 侧（`capture_worker.CaptureRuntime`）

`connect()` 的硬性检查：Linux、有 ffmpeg/ffprobe、相机角色恰好是三路、`allow_uncalibrated_intrinsics` 必须为 false。然后创建：

```python
QueuedEpisodeCollector(
    config, preview_sink=..., enable_preview=False,
    auto_delete_failed_validation=False,   # 质检失败的 Episode 保留，只标 failed
    enable_post_save_review=False,         # 没有终端式"保留/删除"确认
    defer_post_save_processing=True,       # 保存后不立刻发布/转码/质检
    on_episode_saved=self._saved)
```

`resolved_config` 把 `dataset_dir` 重定向到会话目录，并把任务信息放进 `task_info`（YAML 里的 `task_info` 被移除，避免 `record_config.yaml` 声称所有 Episode 都是同一个任务）。

命令（`CaptureRuntime.command`）：

| 命令 | 行为 |
| --- | --- |
| `connect` / `connect_start` | 连接设备；后者连着执行 `start` |
| `start` | 必须是 `ready`；可用磁盘 < **2 GiB** 拒绝；读 `next_episode.json` 并把"任务+采集人"写入 `episode_metadata/<id>.json`；`arming` → `start_episode()` → `recording` |
| `save` | 仅 `recording` 可用；`finalizing` → `collector.save_episode()`，返回 false 则报错 |
| `discard` | 仅 `arming/recording`；`discard_episode(deletion_reason='user_deleted')`，回到 `ready` |
| `recover` | 必须未连相机；扫描会话目录下已保存的 MCAP 重新登记 |

阶段（phase）集合：`disconnected → connecting → ready → arming → recording → finalizing → processing → validating → transcoding → error`。

`_monitor` 线程（`monitor_enabled` 时每 200 ms）读取上游 `active_episode_snapshot`：出现 `background_error` 置 `error`；若 UI 处于 `recording` 而上游已回到 `idle` 超过 1 秒，判定"录制已停止但未成功发布"并报错。关闭监控时改用 `capture_events.attach_capture_events` 包装上游 `save_episode` 和 `_discard_for_background_error`，只在 `finalizing/error` 等关键节点入队通知，不改参数和返回值。

### 8.3 IPC 协议（`capture.py`）

- UI → worker：stdin 每行一个 `{"id", "command"}`。
- worker → UI：stdout 每行一个事件：`state`、`saved`（带 receipt 路径）、`error`、`response`（对应请求 `id`）。上游输出全部走 stderr，写入 `<session>.log`。
- `request()`：持有 `command_lock` 串行发命令，默认超时 3600 s；超时提示"请勿重复操作"。
- worker 进程退出：若不是主动 close，状态置 `error`，所有未完成请求被唤醒并报"采集进程已退出"。
- `close()`：发 `close`，最多等 30 秒；仍在整理数据则报错让用户稍后再试。

---

## 9. 保存 → "已保存 · 待检验"（延迟处理）

0.3.0 的采集会话固定 `defer_processing=True`，保存路径很轻：

1. 上游关闭 MCAP / MP4，在 episode 目录写 `saved.json`（含 `started_at_ns`、`seconds`）。
2. `process_saved()`：
   - 如已有 `receipts/<n>.json`，直接重发 `saved`；
   - 没有 `saved.json` 视为未封存（失败的收尾），**直接跳过，不登记**；
   - 检查 MCAP 和 3 个 live MP4 都存在，否则报"本地保存文件不完整，原文件保留"；
   - 生成 Episode 记录：`id = uuid5(NAMESPACE_URL, "prismax-capture:<session>:<n>")`（同一条重复恢复得到同一个 ID）、`source = capture:<session>:<n>`、`qc='pending'`、`assets='pending'`、`hashes={}`，带 Job/Task/serial/mode/account/config_path，以及任务信息和采集人；
   - 原子写 receipt（临时文件 + `fsync` + `replace`），发 `saved` 事件。
3. UI 进程 `_register_capture(receipt)`：
   - 校验回执在 `capture_sessions` 内、`capture_session` 与 manifest 一致、MCAP 和视频目录都在会话 dataset 内；
   - `Store.register_capture` 用 `INSERT OR IGNORE`：**崩溃恢复不会覆盖后续已有的 QC/上传状态**。
4. 此时没有哈希、没有转码、没有质检，操作员可以立刻开始下一条，不必断开相机。

启动 `Service.__init__` 时会扫描所有 `capture_sessions/*/receipts/*.json` 自动登记，失败则提示"需要恢复"。`Store.recover()` 会把卡在 `creating/uploading` 的上传批次改成 `interrupted`（已有 `upload_id`）或 `creation_uncertain`（没有），把 `qc == 'checking'` 的 Episode 退回 `pending`。

---

## 10. 检验（`_prepare_saved` / `_validate_rows` / `yam.validate`）

对每个选中的 Episode，逐条在后台执行：

1. `qc = 'checking'`。
2. `_prepare_saved`（仅 `assets == 'pending'`）：从 session manifest 重建配置；若最终发布文件不存在：
   - **H.264 直接发布**：持有 `DatasetOperationLock('desktop-validation')`，`publish_live_episode`；
   - **否则**（如 HEVC）：`transcode_episode`；
   - 更新 `mcap`/`video_dir` 到最终路径，`assets='ready'`，**先落库再做耗时质检**，崩溃后可重试。
3. 完整性：已有哈希则 `_unchanged` 逐文件比 SHA-256，不一致报"文件发生变化，禁止上传"；没有哈希则此时计算。
4. `yam.validate`：`validate_mcap` + `validate_video_assets`（带期望 codec）。缺 `ffprobe` 时视频部分直接判失败，不丢弃已完成的 MCAP 报告。`passed = mcap['output_mcap_passed'] and videos['passed']`。
5. `qc = passed | failed`，记录 `report` 与 `validated_at`；任何异常都落为 `failed`（异常文本脱敏）。

这些都是**本地质检**，不是云端验收。

---

## 11. 上传（`Service.upload` / `resume` / `release_uncertain`）

### 11.1 入口约束

- 所选 Episode 必须同一 `(job_id, task_id, serial, mode, account)`，且 `account` 要等于当前连接的 Key；最多 **500** 条。
- 状态只能是 `passed` 或 `pending`，且不能已属于某批次；失败的要先重新检验，中断批次走"恢复"。
- 采集会话未断开时必须带 `disconnect_confirmed=True`，且不能处于录制/保存/处理阶段。

### 11.2 流程（后台任务）

```text
关闭采集会话（避免与采集抢 CPU）
   → 对 pending 的先 _validate_rows；有任何一条没过 → 不创建上传，提示选通过的
   → 再次校验所有文件哈希未变
   → _spec(rows)：构造显式清单
        scenario = task_name, job_id, robot.serial_number
        每个 episode: episode_key = Episode id
          assets.mcap.source_path
          assets.primary_videos: env=cam_high, left=cam_left, right=cam_right
   → DataUpload.from_dict(spec, base_path)
   → store.seal(batch, rows)           # 先封存批次，episode.batch_id = batch.id
   → create_upload_session(data, task_id=..., api_key=...)
        失败：_upload_error 分类
           request_uncertain → state='creation_uncertain'，保持封存
           明确的 4xx 拒绝   → state='creation_failed'，store.release 解锁 Episode
   → state='uploading'，先落库 upload_id
   → upload_session(upload_id, data, concurrency=2)
        成功 → 'uploaded'；失败 → 'interrupted'
```

批次状态：`creating → uploading → uploaded`；异常分支 `creation_failed`、`creation_uncertain`、`interrupted`、`abandoned`。`uploaded` 只表示文件传完，**不等于云端通过**（提示语里明确了这一点）。

### 11.3 创建结果不确定的处理

`request_uncertain` 判定：优先取异常上的属性；没有则 `stage=='create' and (status is None or status >= 500)`。这类批次**不会自动重试**，因为可能已在云端生成了 Upload。操作员需要到网站核对：

- 网站上确实没有 → `release_uncertain(batch_id)` 把本地批次标 `abandoned` 并解锁 Episode（要求同一 Key；不修改云端）；
- 有 → 按网站处理，不要重复创建。

### 11.4 恢复

`resume(batch_id)`：只允许 `interrupted` 且有 `upload_id`、同一 Key；重新校验文件哈希；用保存的 `spec` + `base_path` 重建 `DataUpload`，调用 `resume_upload`，沿用同一个 `upload_id`。

### 11.5 错误归类（`_upload_error`）

按服务端文本/状态码匹配后给出 `error_code`、中文说明和建议动作：

`ROBOT_NOT_REGISTERED`、`ROBOT_UNSUPPORTED`、`ROBOT_MISMATCH`、`JOB_NOT_FOUND`、`TASK_NOT_ASSIGNED`、`JOB_EXPIRED`、`JOB_CLOSED`（已结算）、`FILE_MANIFEST_INVALID`、`MANIFEST_MISSING`、`MANIFEST_MISMATCH`、`NO_EPISODES`、`UPLOADS_PAUSED`、`AUTH_FAILED`（401/403/Key 相关）、`NETWORK_ERROR`、`FILE_TRANSFER_FAILED`，其余原样（脱敏）展示。`error_details` 只取 `validation_errors` / `missing_manifests` / `extra_manifests`，最多 20 条。给前端的批次对象只含白名单字段，不含 `spec`、`account`、`base_path`。

---

## 12. 本地存储（`store.py`）

SQLite（WAL），三张表，payload 均为 JSON：

| 表 | 内容 |
| --- | --- |
| `settings` | `config`、`data_location`、`run_mode`、`capture_options`、`admin_password`、终端配置、是否要求员工填任务等 |
| `episodes` | `id`（PK）、`source`（UNIQUE）、payload（路径、`qc`、`report`、`hashes`、`batch_id`、`assets`、Job/Task 等） |
| `uploads` | 批次记录：`state`、`upload_id`、`episode_ids`、`spec`、`base_path`、错误信息 |

`seal` / `release` 在同一个事务内同时改批次和相关 Episode 的 `batch_id`，避免半途状态。API Key 不入库。

---

## 13. 测试模式（Mac / 无硬件）

`run_mode` 为 `real` 或 `test`。Linux 启动时若不是 `real` 会被强制改回 `real`。`test` 模式用于没有机器人的环境：

- 必须先 `skip_hardware`；
- `import_data(root, job_id, task_id)`：`yam.discover` 递归找 `*.mcap`，用显式文件名规则配对三路 MP4（`<id>_high/left/right.mp4`、`videos/<id>/cam_*.mp4`、`<id>/high|left|right.mp4`，以及单 Episode 目录下共享的 `videos/` 或同目录），不做子串匹配，跳过符号链接和指向目录外的文件，歧义/缺失则整体报错、**不复制任何文件**；
- 导入使用内容哈希拼接成 `identity` 去重，复制到 `<data_location>/episodes/<id>/`，复制前后核对源与目标哈希，磁盘需 ≥ 文件大小 + 1 GiB；
- `delete_episodes`：仅测试模式、仅软件管理目录（`episodes/<id>`），含未完成批次时拒绝；先 rename 到 `.deleting-*` 再删库，失败回滚；
- **真实模式禁止导入和永久删除**。

---

## 14. 性能选项（`capture_options.py`）

只影响 App 层，不改上游采集参数、帧率、编码、时间戳和质量阈值。默认值：

| 选项 | 默认 | 含义 |
| --- | --- | --- |
| `preview_enabled` | False | 录制期间是否生成预览 JPEG |
| `joint_preview_enabled` | False | 是否处理关节预览 |
| `monitor_enabled` | False | 200 ms 周期监控；关闭时 `preview_enabled` 被强制关闭 |
| `ui_poll_enabled` | False | 采集期间界面轮询 |
| `poll_logs_enabled` | False | 高频正常日志 |
| `pause_history_reads` / `pause_history_ui` / `pause_session_scan` | True | 录制准备/录制/保存/检验期间暂停历史读取、历史界面重建、会话目录扫描 |

采集会话打开时不允许改这些选项；选项在会话 manifest 里固定。`Service.snapshot()` 在"历史暂停"时只返回轻量的 `_live_status()`，不读库、不扫目录。

---

## 15. vendored 依赖与补丁（`vendor/provenance.json`）

| 依赖 | 说明 |
| --- | --- |
| `prismax-sdk-python` | 基于 `9f013d8…`，本地修改了 `__init__`、`client`、`errors`、`upload`、`pyproject`、单测 |
| `teleop-data-collection-package` | 基于 `45f1c98…`，登记的 App 补丁： |

- `validation_profiles.py`：`yam_30hz` 平均帧率放宽到 28–32 Hz，`yam_60hz` 放宽到 58–62 Hz（严格 profile 和其他阈值不变）；
- `config.py`：可选显式 `robot_roles`，在解析快照中保存角色与端点；
- `quality.py`：校验显式 `robot_roles`，不改阈值与相机要求；
- `collector.py`：把配置的遥测角色传给保存后校验；新增 `defer_post_save_processing`（默认 false）：保存后只封存本地 pending，不发布也不质检；
- `video_pipeline.py`：发布/转码校验时传入遥测角色。

`desktop.py` 与 `collector_desktop/__init__.py` 会优先把 `vendor/teleop-data-collection-package` 放到 `sys.path` 最前，避免误用旁边旧版 checkout（旧版默认四臂）。`scripts/verify_build_inputs.py` / `snapshot_build_inputs.py` 用文件 SHA-256 保证构建输入与快照一致。

---

## 16. 构建与发布

- `scripts/build_desktop.py`：Nuitka 编译（核心 Python 不以 `.py` 形式分发，仅提高逆向成本，不保证保密），必须在目标 OS/CPU 上构建。
- `scripts/package_linux.py`：要求在 Linux 上；检查产物中没有 `.py`/`.pyc`；生成 `PrismaX-Collector-<ver>-linux-<arch>.tar.gz` 与 `.sha256`；附带 `start.sh`、`collect-diagnostics.sh`、`使用说明.txt`、第三方许可证、内置 xcb 运行库；打包前执行 `--self-test` 和 `--worker-launch-self-test`。
- `scripts/package_macos.py`、`package_patch.py` + `apply_update.py`：macOS 包与增量更新（`apply_update.py` 安装器带回滚，见 README/ docs 描述）。
- `.github/workflows/linux-package.yml`：手动触发，仅私有仓库、Ubuntu 24.04、Python 3.11；从 `vendor/` 恢复依赖快照 → 无硬件单测 → `desktop.py --self-test` → Qt 引用计数检查（`check_qt_references.py`，对应 PySide6 6.12.0 的 `bool_dealloc` 问题，所以运行库固定 **6.11.2**）→ 编译 → 对编译产物做自检、采集 worker 检查、窗口检查 → 打包上传。
- `--ui-smoke-test` / `--ui-stress-test`（CI 用）：在真实 Qt/pywebview 通道上做 2000 轮 `snapshot`/`capture_snapshot` 并发调用，以及 60 轮生命周期事件顺序校验，确认事件驱动传输可用。
- `diagnostics.py`：设置 `PRISMAX_DIAGNOSTICS_DIR` 才启用；滚动日志（2 MB × 3），字段白名单（`method/command/request_id/session/phase/...`），不记录桥接参数、YAML、Key、图像。

---

## 17. 对 QA 有用的观察

1. **"已保存"不等于"可上传"**：保存后 `qc='pending'`、`assets='pending'`；真正的发布/转码/质检发生在"检验"或"检验并上传"时。测试要覆盖这一段：H.264 直接发布与 HEVC 转码两条路径，以及转码中途崩溃后的重试。
2. **上传前会先关相机**：`upload()` 要求确认断开，worker 会被 close，且部分失败时**整批不创建上传**（需要重新选择通过的数据）。
3. **批次唯一性来自 6 个维度**：Key（account）、Job、Task、robot serial、mode，加上同一批次整体封存；任何一个不一致都会被拒绝，上限 500 条。
4. **创建结果不确定是显式状态**：超时或 5xx 不会自动重试，需要人工核对网站后手动解除。这是最容易引发重复上传的路径，值得单独设计用例。
5. **幂等点**：Episode ID 由 `uuid5(session, 序号)` 生成；`register_capture` 用 `INSERT OR IGNORE`；receipt 原子写。恢复流程不应产生重复或覆盖已有 QC/上传状态。
6. **磁盘与资源门槛**：录制前 < 2 GiB 拒绝；导入前需要 ≥ 文件大小 + 1 GiB。
7. **脱敏**：前端不应看到 `pxu_` Key、完整本机路径或签名 URL；非 `ValueError`/`UserFacingError` 的异常只显示通用文案。
8. **角色限制**：员工不能输入 API Key、不能改配置；管理员密码仅本地；这些是 UI 门禁而非系统安全。
9. **硬件相关项无法在 Mac 验证**：真实录制、遥测探测、相机预览都要求 Linux；`contracts.py` 里的 `CaptureAdapter` 只是预留协议，当前未实现。
10. **版本文案存在不一致**：`__version__` 与 `LINUX_README.txt` 为 0.3.0，而 `docs/DESKTOP_IMPLEMENTATION.md` 标题仍是 0.2.0，`README.md` 顶部写 0.2.8，这类文档与代码版本不一致需要在验收时留意。

---

## 18. 端到端流程小结

```text
管理员首次启动 → 设管理员密码 → 配 Key/序列号/保存目录/2或4臂/相机序列号/当前模式标定 → 保存配置
员工填姓名 → 选 Job/Task（可填细分任务）→ 选 30/60 Hz
→ 刷新机械臂遥测（只读，2 次读取需增长）→ 检测相机 → 连接预览（对位）
→ 连接相机并开始录制（先关预览，再起 QueuedEpisodeCollector，arming → recording）
→ 保存（Space/按钮）→ 已保存·待检验（可立即录下一条）/ 丢弃（Q）
→ 选择 Episode → "检验并上传" → 确认断开相机 → 发布/转码 → 哈希 + MCAP/视频质检
→ 通过的封存成批次 → create_upload_session → upload_session(并发 2) → uploaded
→ 云端状态到网站查看（本应用不判断云端是否接收）
```
