# Mac 上运行 `teleop-data-collection-software`（测试模式）步骤

> 状态：**待 review，以下命令均未执行**  
> 日期：2026-10-23（UTC+8）  
> 依据：`desktop.py`、`collector_desktop/service.py`、`access.py`、`desktop.html`、`desktop-ui.js`、`requirements-desktop*.txt`、`tests/test_desktop.py`。凡是标注"未验证"的是从代码推断，没有实际跑过。  
> 本机环境（已检查）：macOS arm64，Python 3.13.7，`/opt/homebrew/bin/ffmpeg` 和 `ffprobe` 已安装，仓库下还没有 `.venv`。

---

## 0. 推荐：用一次性启动脚本（已实际跑通）

脚本：`0_QA_TestFramework/sdk/data_collection/run_collector_test_mode.sh`

```bash
cd /Users/wanxin/PycharmProjects/WORK/Prismax/QA/0_QA_TestFramework/sdk/data_collection
./run_collector_test_mode.sh setup    # 建 venv、装依赖
./run_collector_test_mode.sh check    # 自检 + 后端单测（不联网）
./run_collector_test_mode.sh launch   # 写入测试模式并启动（默认命令）
./run_collector_test_mode.sh reset    # 删除测试数据（需输入 yes）
./run_collector_test_mode.sh info     # 打印当前配置
```

脚本做的事：

| 项 | 做法 |
| --- | --- |
| 不改仓库 | venv 与数据目录在 `~/.cache/prismax-collector-test/`；设置 `PYTHONDONTWRITEBYTECODE=1`，不生成 `__pycache__` |
| SDK | `requirements-desktop.txt` **不包含 `prismax`**，且同级没有 `../prismax-sdk-python`，所以用 `PYTHONPATH` 指向 `vendor/prismax-sdk-python`（带补丁的 0.3.2），不是 `sdk-vla-foundry` 原版 |
| 测试模式 | App 关闭时用 `Store.set_setting('run_mode','test')` 写入；会先对 `instance.lock` 加锁，已有实例在运行时拒绝写入 |
| 安全保护 | 拒绝使用默认真实数据目录 `~/Library/Application Support/PrismaX Collector`；仅限 macOS |
| 服务地址 | 不设 `PRISMAX_BASE_URL` 时用 SDK 默认：`https://app-prismax-data-pipeline-beta-1053158761087.us-west1.run.app`。需要别的环境请先 `export PRISMAX_BASE_URL=...` |

执行结果（2026-10-23，本机 macOS arm64 / Python 3.13.7）：

- `setup`：成功。
- `check`：`desktop.py --self-test` 输出 `{"sdk": "0.3.2", "platform": "Darwin", "assets": "ok", ...}`；`test_desktop.py` 共 33 个用例，32 通过、1 个跳过（`test_real_sdk_accepts_explicit_file_mapping`，原因是找不到同级的 `prismax-sdk-python` 目录）。其中 `test_mode_persists_but_skip_does_not` 通过，印证"测试模式会持久化、跳过状态不会"。
- `launch`：App 启动，SQLite 中 `run_mode = "test"`；teleop 仓库 `git status` 干净。

下面第 2–3 节是手动方式，等价于脚本里的步骤，仅作原理说明。**注意：第 3 节步骤 0 没有 SDK 这一步，手动执行时需自行设置 `PYTHONPATH=<仓库>/vendor/prismax-sdk-python`，否则 `import prismax` 会失败。**

---

## 1. 先说清楚测试模式能做什么

Mac 上**不能**录制：相机、遥测、录制子进程都要求 Linux（`capture_connect` 里 `platform.system() != 'Linux'` 直接拒绝）。测试模式只做一件事：

```text
导入已有的真实 Episode（1 个 MCAP + 3 个 MP4）
   → 复制到软件管理目录 → 本地检验 → 封存批次 → 用 SDK 上传
```

测试模式下的界面行为（`desktop-ui.js`）：

| 项 | 表现 |
| --- | --- |
| 显示 | "导入真实采集数据"面板、"跳过机械臂"按钮、"永久删除所选"按钮 |
| 隐藏 | 录制控制、录制要求、本次采集记录、恢复已保存数据 |
| 开始录制 | 禁用，提示"当前测试模式不支持真实录制" |

**重要：测试上传发送的是真实文件，连接的是真实账号。** 代码里没有"假上传"，也没有 dry-run（`DESKTOP_IMPLEMENTATION.md` 也写了 No real cloud upload was performed during development）。见第 6 节的风险提醒。

---

## 2. 一个必须先处理的问题：界面没有"测试模式"开关

- `service.run_mode` 默认是 `'real'`（`self.store.setting('run_mode', 'real')`）。
- `desktop.py` 的 `Bridge.invoke` 白名单里有 `set_run_mode`，但 `desktop-ui.js` 没有任何地方调用它，`desktop.html` 也没有对应控件。`desktop.py` 的注释也说明"模式开关已不再暴露在界面里"。
- 只有 Linux 启动时会被强制改回 `real`（`desktop.py` 第 181–183 行）；**Mac 不会被强制**，所以可以通过预先写入配置进入测试模式。

可选做法（推荐 A）：

| 方案 | 做法 | 说明 |
| --- | --- | --- |
| **A. 启动前写入 SQLite 设置（推荐）** | 用仓库自带的 `Store.set_setting('run_mode', 'test')` 写入，再正常启动 App | 与 `Service.set_run_mode` 持久化的内容一致（`store.set_setting('run_mode', mode)`）；不改任何代码。**未验证**，需要先在隔离目录试一次 |
| B. 临时改代码 | 在 `desktop.py` 里创建 `Service` 后调用 `service.set_run_mode('test')` | 会修改仓库文件，不推荐 |
| C. 用 `unittest` 的方式 | 参考 `tests/test_desktop.py`（直接调 `Service`，不开窗口） | 只能验证后端逻辑，没有界面 |

---

## 3. 步骤

### 步骤 0：准备（只需做一次）

```bash
cd /Users/wanxin/PycharmProjects/WORK/Prismax/PrismaXAI/teleop-data-collection-software

python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-desktop.txt
```

- `requirements-desktop.txt` 内容：`pywebview==6.2.1`、`keyring==25.7.0`、`requests==2.34.2`、`numpy>=1.26,<3`、`PyYAML==6.0.3`、`mcap-ros2-support==0.5.7`（`portal` 只在 Linux 安装）。
- `requirements-desktop-macos.lock` 是 macOS arm64 + Python 3.13 的构建/测试环境快照（含 Nuitka，共 29 行）。仅为跑测试，用不到它；`DESKTOP_IMPLEMENTATION.md` 里 Mac 用的是上面的 `requirements-desktop.txt`。
- ffmpeg/ffprobe 已在 `/opt/homebrew/bin`，不需要再装。启动器会把 `/opt/homebrew/bin` 和 `/usr/local/bin` 追加到 PATH。

### 步骤 1：用隔离数据目录，并先跑无云端的自检

隔离目录避免污染默认的 `~/Library/Application Support/PrismaX Collector`；同一数据目录只允许一个实例（`instance.lock`）。

```bash
export PRISMAX_COLLECTOR_DATA=/tmp/prismax-collector-test   # 不要放在共享/网络盘上

# 依赖、前端资源是否齐全；不开窗口，不联网
.venv/bin/python desktop.py --self-test

# 后端逻辑单测（使用测试替身，不写云端）
.venv/bin/python -m unittest discover -s tests -p 'test_desktop.py' -v

# 前端语法与录制状态机（需要 node）
node --check desktop-ui.js
node tests/recording.test.mjs
```

这些命令来自 `docs/DESKTOP_IMPLEMENTATION.md` 的 Development 一节，**未在本机验证**。

### 步骤 2：写入测试模式（对应第 2 节的方案 A）

必须在 App **关闭**时做，且使用与步骤 3 相同的 `PRISMAX_COLLECTOR_DATA`：

```bash
.venv/bin/python - <<'PY'
import os
from collector_desktop.store import Store
Store(os.environ['PRISMAX_COLLECTOR_DATA']).set_setting('run_mode', 'test')
print('run_mode ->', Store(os.environ['PRISMAX_COLLECTOR_DATA']).setting('run_mode'))
PY
```

预期输出：`run_mode -> test`。要还原时把 `'test'` 改成 `'real'`，或直接删掉整个测试数据目录。

### 步骤 3：启动 App

```bash
.venv/bin/python desktop.py
```

窗口标题应为 `PrismaX Collector · 0.3.0`。如果提示 `PrismaX Collector is already running for this data directory.`，说明有旧实例占着该目录，先关闭再启动。

### 步骤 4：首次登录（只能用管理员完成配置）

1. 弹出的身份窗口里设置**管理员密码**（8–256 位，仅保存在本地 SQLite，盐 + PBKDF2）。
2. 以管理员身份进入"采集工作台"。

为什么必须是管理员：`authorize()` 的员工白名单里**没有** `configure`、`skip_hardware`、`import_data`、`set_capture_mode`、`delete_episodes`，且 `choose('dataset')` 也要求管理员。员工只能 `connect`（且强制使用已保存的 Key）、`refresh_jobs`、`validate`、`upload`、`resume` 等。

> **界面编号说明（以 `operator-ui.js` 为准）**：页面加载后，"启动机械臂"被移进 01 里面，成为 01 的一个折叠子栏；Job/Task 是 **02**，相机预览与录制是 **03**。01、启动机械臂都是管理员专属，员工登录时整栏隐藏（`.employee-mode .admin-only{display:none}`）。登录弹窗默认是"员工入口"，要点左下角"管理员入口"再输密码。员工登录时会自动用 keyring 里保存的 Key 连接并显示"正在连接 PrismaX，获取工作和任务…"。以下步骤标题里的 02/03 编号沿用旧写法，请按本说明对应。

### 步骤 5：01 机械臂/相机配置（API 与机器人）

1. 填 **Upload API Key**（`pxu_` 开头），点"连接"。成功会调用 `prismax.list_jobs`，这是真实网络请求。"记住 API Key"默认勾选，会写入系统 keyring，不想落盘就取消勾选。
2. 填**机器人序列号**：必须是官网已登记在该账号下的序列号，否则上传时被拒（`ROBOT_NOT_REGISTERED`）。
3. 选**采集配置文件**（YAML）：
   - 需要包含 `capture_modes`，且 30/60 Hz 与要导入的数据一致，否则本地检验会按错误的 profile 判定；
   - 仓库里含 `capture_modes` 的候选：`vendor/teleop-data-collection-package/config.example.yaml`、`config.d405_640x480.production.yaml`、`config.d405_640x480.validation.yaml`、`config.d405_848x480.h264_final.yaml`、`config.d405_848x480.validation.yaml`；
   - 实际应使用采集这批数据时的那份 YAML（相机序列号、标定、codec 不同，检验结果会不同）。**用哪份需要你确认。**
4. 选**采集数据保存位置**（可选；默认在数据目录下）。
5. 点**保存配置**。

> 保存配置会把 `hardware` 状态重置为"未检查"，所以"跳过机械臂"要在保存配置**之后**点。

### 步骤 6：01 内的"启动机械臂"子栏 → "跳过机械臂"

点 **跳过机械臂**，按钮变成"已跳过机械臂"。该状态只存在内存中，**每次重启 App 都要重新点**。`import_data` 要求 `run_mode == 'test'` 且 `hardware.state == 'skipped'`，缺一个都会提示"请开启测试模式并跳过机械臂"。

### 步骤 7：02 工作（Job）/ 执行任务类别（Task）

1. 点"刷新 Job / Task"（真实请求）。
2. 选 Job、Task。
3. 选 **30 Hz / 60 Hz**，必须与要导入文件的实际帧率一致（界面也提示"请选择文件实际使用的帧率"）。

### 步骤 8：导入数据集

点 **选择数据集并导入 →**，选择包含已完成 Episode 的目录。支持的布局（`yam.discover`，按文件名显式配对，不做子串匹配）：

| 布局 | MCAP | 三路视频 |
| --- | --- | --- |
| 平铺 | `<id>.mcap` | `<id>_high.mp4`、`<id>_left.mp4`、`<id>_right.mp4` |
| 原 YAM | `<id>.mcap` | `videos/<id>/cam_high.mp4`、`cam_left.mp4`、`cam_right.mp4` |
| SDK 子目录 | `<id>.mcap` | `<id>/high.mp4`、`left.mp4`、`right.mp4` |
| 单 Episode 目录 | 目录内唯一一个 `.mcap` | 同目录或 `videos/` 下的 `cam_*.mp4` |

注意：
- 缺任意一路视频、同一 MCAP 匹配到多种布局、含符号链接或指向目录外的文件，都会**整体报错且不复制任何文件**。
- 以 `.` 开头的目录和 `videos_live` 会被跳过。
- 导入会复制到 `<数据位置>/episodes/<id>/`，复制前后核对源与目标 SHA-256；磁盘需 ≥ 文件大小 + 1 GiB；已导入过的相同内容会按内容哈希跳过（提示"重复文件已跳过"）。
- 源文件不会被修改或删除。
- 不能从软件自己的数据目录里再导入。

### 步骤 9：检验

切到"已采集数据"，勾选 Episode → **检验所选**。

- 逐条执行 `validate_mcap` + `validate_video_assets`；缺 `ffprobe` 时视频部分直接判失败。
- 状态变为"已通过"或"未通过"；点"检验详情"看每项要求值与实测值。
- 导入的数据 `assets` 已是 ready，所以不会再转码。
- 这只是**本地质检**，不代表云端验收。

### 步骤 10：上传（会写入真实云端，先确认第 6 节）

1. 勾选**同一 Job、Task、模式**、状态为已通过（或待检验）的 Episode，点 **检验并上传所选**，在弹窗里确认。
2. 过程：先对 pending 的做检验 → 全部通过才创建 Upload → 封存批次 → `create_upload_session` → 先落库 `upload_id` → `upload_session`（并发 2）。
3. 成功状态为"已上传"，提示"文件上传完成 · Upload <id>（不代表云端验收通过）"。
4. 到 `app.prismax.ai` 查看云端状态（界面里有链接）。
5. 在"上传记录"页确认批次状态与 Upload ID。

### 步骤 11：重启验证 / 清理

- 关闭 App 再启动（记得重新点"跳过机械臂"）：本地 Episode 和上传记录应从 SQLite 恢复。
- 想重复导入同一批数据：在"已采集数据"页用**永久删除所选**（仅测试模式；含未完成上传批次时会拒绝）。它只删软件管理的副本和记录，不删原始源文件和云端数据。
- 最后可以直接删除 `/tmp/prismax-collector-test` 清空所有本地记录（API Key 若勾选了"记住"，还在系统 keyring 里，需要另行处理）。

---

## 4. 预期的拒绝/提示（可当作负向用例）

| 操作 | 预期 |
| --- | --- |
| 未处于测试模式或没点"跳过机械臂"就点导入 | 提示"请开启测试模式并跳过机械臂" |
| 没连接 PrismaX 就导入 | 提示"请先连接 PrismaX" |
| 没保存序列号/配置就导入 | 展开第 01 项并提示先保存配置 |
| 员工身份点导入/保存配置 | 被 `authorize` 拒绝："请先登录；修改配置需要管理员密码" |
| 缺一路视频 | 报缺少哪一路，且尚未导入任何文件 |
| 选了不同 Job/Task/模式的 Episode 一起上传 | 提示"同一批次必须属于当前密钥、同一个 Job、Task、机器人和采集模式" |
| 超过 500 条 | 提示"单次最多 500 条 Episode，请分批上传" |
| 检验未通过的 Episode 混在上传里 | 不创建上传，提示选择通过的记录 |
| 点"开始录制" | 按钮禁用（测试模式不支持真实录制） |
| 在 Mac 上点"检测相机" | 提示相机检测与预览需要 Linux |

---

## 5. 常见问题排查

| 现象 | 原因与处理 |
| --- | --- |
| 窗口里看不到"导入"面板和"跳过机械臂" | 没进入测试模式。确认步骤 2 的目录与步骤 3 的 `PRISMAX_COLLECTOR_DATA` 一致，且执行时 App 已关闭 |
| "已有实例在运行" | 数据目录被占用，关闭旧窗口或换一个 `PRISMAX_COLLECTOR_DATA` |
| 导入按钮是灰的 | `import` 在 `running` 或 `capture_open` 时禁用，且 `hardware.state != 'skipped'` 时禁用；重启后需重新点"跳过机械臂" |
| 检验全部失败且提示缺 ffprobe | 启动环境 PATH 里没有 ffprobe；从终端启动 `desktop.py` 一般可用，因为启动器会追加 Homebrew 路径 |
| 检验按钮点了没反应 | 有后台任务在运行（同一时间只允许一个），等待界面提示完成 |
| 上传提示 `ROBOT_NOT_REGISTERED` / `JOB_EXPIRED` / `JOB_CLOSED` 等 | 参见 `service._upload_error` 的归类；多为账号、序列号或 Job 状态问题，不是软件故障 |
| 创建上传超时 | 状态会变成"创建结果不确定"，**不要重复上传**，先去官网确认是否已生成 Upload，再决定是否"解除批次" |

---

## 6. 风险与 review 时需要你决定的事项

1. **云端写入**：测试上传是真实上传。建议用测试账号/测试 Job，机器人序列号也要是该账号下已登记的；先只做到"导入 + 检验"，确认无误再上传一个小批次（`MAC_TEST_CHECKLIST.md` 也是按这个顺序写的：先导入检验，再上传一个小批次）。
2. **用哪个账号/环境**：SDK 默认服务地址是 `https://app-prismax-data-pipeline-beta-1053158761087.us-west1.run.app`（`vendor/prismax-sdk-python/prismax/client.py`），可用 `PRISMAX_BASE_URL` 覆盖；但界面里"查看后续状态"的链接固定指向 `https://app.prismax.ai/data/upload`。QA 目录里的下载示例用的是 `beta-www.prismax.ai`。需要你确认：Key 属于哪个环境、SDK 应连哪个地址，避免 Key 和服务地址不匹配（会报 `AUTH_FAILED`）。
3. **测试数据**：需要一个包含完整 MCAP + 三路 MP4 的 Episode 目录，且要知道它是 30 Hz 还是 60 Hz。我没有在仓库里确认现成的可用样例（`0_QA_Assistance/mcap/` 里的 `*_telemetry.webui.mcap` 看起来是遥测文件，没有配套三路视频，不能直接当 Episode 用）。
4. **YAML 选择**：第 5 步的 YAML 用哪份，需要和采集数据的设备配置一致。
5. **步骤 2 的写法**：是否接受"启动前写 SQLite"这个做法，还是希望我改成别的方式（例如给测试用的一次性启动脚本）。我没有实际运行过，需要在隔离目录先试一次。
6. **`DESKTOP_IMPLEMENTATION.md` 与 `README.md` 的版本号不一致**（0.2.0 / 0.2.8，而代码是 0.3.0），按文档操作时以代码为准。

---

## 7. 一页速查

```bash
cd /Users/wanxin/PycharmProjects/WORK/Prismax/PrismaXAI/teleop-data-collection-software
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-desktop.txt
export PRISMAX_COLLECTOR_DATA=/tmp/prismax-collector-test

.venv/bin/python desktop.py --self-test                        # 自检
.venv/bin/python - <<'PY'                                      # 写入测试模式（App 关闭时）
import os
from collector_desktop.store import Store
Store(os.environ['PRISMAX_COLLECTOR_DATA']).set_setting('run_mode', 'test')
PY
.venv/bin/python desktop.py                                    # 启动
```

界面顺序：管理员登录（登录弹窗点"管理员入口"）→ 01 填 Key 并连接（序列号/YAML 用 `seed-config` 预置）→ 01 内"启动机械臂"点"跳过机械臂" → 02 选 Job/Task → 导入数据集 → 检验 → （确认后）上传 → 上传记录页查看。
