# 2026-11-13 ~ 11-16 提交：Abaka 交付管线、PRIS-415 Egocentric Samples、PRIS-405 加固

> 分析日期：2026-11-16（UTC+8）
> 范围：`app-prismax-rp`（前端）、`app-prismax-rp-backend`（后端）、`prismax-marketing-rp`（官网），均在 `origin/testing`，已 fast-forward 拉到本地。
> 时间均为北京时间（UTC+8）。git 默认按作者时区显示（Aparna `-0800`，lanmanc `-0500`），与 `git log` 直接显示的钟点不同。
> 本文只测最终态，不回测中间步骤（`828637c`、`2bc5fe4` 等纯部署脚手架 commit 单独列出仅供参考）。

---

## 1. Commit 清单

### 1.1 app-prismax-rp（前端，5 个功能 commit）

| Commit | 时间 | 作者 | 说明 | 所属主线 |
| --- | --- | --- | --- | --- |
| `fbba192` | 11-13 14:26 | lanmanc | 新增 Abaka 交付状态与 Complete Order report | Abaka 交付 |
| `a75bdc9` | 11-14 07:21 | Aparna | PRIS-415：Egocentric Samples 主功能 | PRIS-415 |
| `fc3b6fa` | 11-14 10:23 | Aparna | PRIS-415：按文件夹批量下载 | PRIS-415 |
| `68644b1` | 11-14 10:36 | aparna-prismax | Merge PR #100（PRIS-415-egocentric-samples） | — |
| `8785135` | 11-14 18:38 | Aparna | PRIS-405：加固 Assign Episodes（前端分页与校验） | PRIS-405 |

### 1.2 app-prismax-rp-backend（后端，13 个功能 commit）

| Commit | 时间 | 作者 | 说明 | 所属主线 |
| --- | --- | --- | --- | --- |
| `2b6be6c` | 11-13 14:26 | lanmanc | Abaka 交付转换与可续报告（主提交）| Abaka 交付 |
| `e1fbc4c` | 11-13 14:53 | lanmanc | 通过现有后端触发器部署 Abaka worker | Abaka 交付 |
| `2bc5fe4` | 11-13 14:59 | lanmanc | Abaka converter Docker 安装 Linux 依赖 | Abaka 交付 |
| `828637c` | 11-13 15:24 | lanmanc | 队列管理与 Abaka 部署解耦 | Abaka 交付 |
| `5d53ba2` | 11-14 02:12 | lanmanc | 用上传记录创建时间（`upload_created_at`）作为 Abaka 参考日期 | Abaka 交付 |
| `311a63a` | 11-14 04:58 | lanmanc | 新增 BIO-NEW 题库索引（1711 正向 / 1084 反向） | Abaka 交付 |
| `b13595a` | 11-14 07:20 | Aparna | PRIS-415：后端 Egocentric Samples 主功能 | PRIS-415 |
| `d82508b` | 11-14 10:35 | aparna-prismax | Merge PR #93（PRIS-415-egocentric-samples）| — |
| `367e558` | 11-14 10:30 | Aparna | PRIS-415：misc 修复；文件数量上限调整为 10 | PRIS-415 |
| `950d833` | 11-14 11:46 | lanmanc | Verlet 交付共用 YAM4 设备包 | Abaka 交付 |
| `f036137` | 11-14 12:20 | lanmanc | BIO-NEW 任务用唯一候选名解析旧 ID | Abaka 交付 |
| `d7cff52` | 11-14 12:37 | lanmanc | 每段 MCAP 独立内参 + 共享 Verlet 外参 | Abaka 交付 |
| `22c1c2e` | 11-14 13:33 | lanmanc | 从显式机器引用补填夹爪标定 | Abaka 交付 |
| `32ddab5` | 11-14 18:46 | Aparna | PRIS-405：加固 Assign Episodes（后端分页与 validate 接口）| PRIS-405 |
| `ca731d7` | 11-16 04:14 | lanmanc | 从 Episode 实测范围推断缺失的 YAM 夹爪极限 | Abaka 交付 |

### 1.3 prismax-marketing-rp（官网，2 个功能 commit）

| Commit | 时间 | 作者 | 说明 | 所属主线 |
| --- | --- | --- | --- | --- |
| `93ff31a` | 11-14 07:19 | Aparna | PRIS-415：Egocentric Waitlist 表单主功能 | PRIS-415 |
| `ddc07ff` | 11-14 10:32 | Aparna | PRIS-415：UX 改善，支持分批添加和删除文件 | PRIS-415 |
| `ee75393` | 11-14 10:37 | aparna-prismax | Merge PR #28（PRIS-415-egocentric-samples） | — |

四条主线：

- **PRIS-415 Egocentric Samples**（Aparna，三个 repo）
- **PRIS-405 Assign Episodes 加固**（Aparna，前端 + 后端）
- **Abaka 交付管线**（lanmanc，后端为主，前端 1 commit）

---

## 2. 部署前置

| 项 | 说明 |
| --- | --- |
| 迁移 `20261113_order_delivery_abaka.sql` | 新建 `data_order_delivery_batches` 表（Abaka 批量报告）和两个索引。**必须在部署 Abaka worker 和 Abaka 相关前端之前执行。** 脚本可重复执行（`CREATE TABLE IF NOT EXISTS`）。 |
| Abaka worker 镜像 | 独立 `Dockerfile.abaka`，基于 `python:3.12-slim`，安装 ffmpeg、libglib2.0、libgl1。Cloud Build 配置 `cloudbuild.order_delivery_abaka.yaml` 独立于 Luma。 |
| 部署顺序 | 先执行 SQL 迁移，再部署 Abaka worker，再部署前端。 |
| `UPSTREAM.json` | `abaka_converter/UPSTREAM.json` 记录源代码 SHA256，套件版本固定为 `2.5.6`，不会因前端操作自动升级。 |
| BIO-NEW 题库 | `bio_new_tasks.json.gz` 和 `bio_new_tasks.manifest.json` 随代码部署；更新需运行 `scripts/compile_bio_new_task_map.py`。 |
| `data_order_delivery_batches` 唯一约束 | `UNIQUE(bucket, prefix)`：同一目的地只能有一份 Order 报告，不会被另一个 Order 覆盖。 |

---

## 3. 主线 A：PRIS-415 Egocentric Samples（Aparna）

### 3.1 官网：Egocentric Waitlist 表单改版（`93ff31a` + `ddc07ff`）

#### 3.1.1 表单新增字段

| 字段 | 说明 |
| --- | --- |
| Country / Region | 下拉，从 `lib/countries.ts` 枚举（含国家代码 + 显示名） |
| Company | 文本，可选（新字段） |
| Recording Device | 单选：Smartphone / Action camera / AR/VR headset / Self-made 2–6 eye / No equipment yet |
| Wrist Camera | 是 / 否；选「Yes」时追加"Device type"文本框 |
| Scenarios | 自由文本（原 "setup"，不变） |
| Hours/Week | 下拉：Under 5 / 5–10 / 10–20 / 20+ |
| Data On Hand | 下拉：None / Under 10 h / 10–50 h / 50–200 h / 200+ h |
| Sample files（新） | 拖拽或点击上传，支持分批添加 / 单个删除，最多 10 个文件（`367e558` 调整） |

#### 3.1.2 文件上传逻辑

- 文件列表是增量添加，不替换。每次上传会合并到现有列表。
- 单个文件可点 × 删除，不影响其他文件。
- 拖拽区域：`dragover` 高亮边框；抬起还原。
- 拖拽区有隐藏 `<input type="file">`，点击和拖拽都通过它。
- 超过 10 个文件时行为需实测确认（截止到 10 还是报错？）。

#### 3.1.3 测试用例

| ID | 优先级 | 场景 | 步骤 | 预期 | Test Result |
| --- | --- | --- | --- | --- | --- |
| EGO-WL-001 | P0 | 完整表单提交 | 填写所有必填项，上传 2 个文件，提交 | 提交成功，后端收到所有字段（含文件） | ☐ Pass ☐ Fail ☐ Skip |
| EGO-WL-002 | P0 | 国家下拉 | 点开国家下拉，搜索 / 选择 | 显示可用的国家列表；选中后表单中有对应 ISO 代码 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-WL-003 | P0 | Recording Device 必选 | 不选 Recording Device，提交 | 表单阻止提交，标红该字段 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-WL-004 | P0 | Wrist Camera 追加字段 | 选 Yes | 展示"Device type"文本框 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-WL-005 | P0 | 分批上传文件 | 第一次选 2 个文件，第二次再选 3 个 | 文件列表累计 5 个，不替换 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-WL-006 | P0 | 删除单个文件 | 上传 3 个文件，删除第 2 个 | 仅第 2 个被移除，第 1、3 保留 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-WL-007 | P0 | 拖拽上传 | 把文件拖到虚线框内 | 文件添加到列表，拖拽区域样式正确（hover / active / 还原） | ☐ Pass ☐ Fail ☐ Skip |
| EGO-WL-008 | P1 | 超出 10 个文件 | 累计添加超过 10 个文件 | 有明确提示（报错或截断至 10），不静默丢失 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-WL-009 | P1 | Company 可选 | 不填 Company，提交 | 提交成功 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-WL-010 | P1 | 移动端布局 | 在手机宽度（<480px）打开表单 | 弹窗 max-width 560px，表单不溢出 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-WL-011 | P1 | 旧版数据回显 | 后端有旧版 `region`、`setup` 自由文本字段 | 在 Admin 管理页不报错，legacy 值以原始字符串显示 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-WL-012 | P2 | 无 Wrist Camera 时不提交 device | 选 No | `wrist_camera_device` 不出现在请求体 | ☐ Pass ☐ Fail ☐ Skip |

---

### 3.2 Admin 前端：EgocentricSamplesModal（`a75bdc9` + `fc3b6fa`）

#### 3.2.1 功能概览

- 在 `EgocentricWaitlistRequestsTable` 里，每行显示 `samples_count + samples_total_bytes`（如 `3 files · 2.4 MB`）；无文件夹路径时为空；有路径但计数为 `null` 时显示 `View samples`。
- 点击该文字打开 `EgocentricSamplesModal`，从接口 `GET /api/admin/marketing-egocentric-waitlist-requests/{id}/samples` 拉取文件列表。
- 文件列表：文件名 + 文件大小；每个文件名是可点击的 `download` 链接。
- 底部按钮：**Open folder in GCS console**（`console_url`）+ **Close**。
- **Download all to folder**（仅 Chrome/Edge 支持 File System Access API）：
  - 点击后弹出系统文件夹选择对话框，用户选择保存位置。
  - 在选中的父目录下创建子文件夹，名称规则：`{requestId}-{email前4位字母数字}`。
  - 显示进度 `Downloading 2/5…`；下载过程中点击 overlay 不关闭弹窗。
  - 完成后显示 `Saved N files to the "{folderName}" folder.`。
  - 下载前重新拉取 samples（刷新签名 URL，防止长时间打开后 URL 过期）。
  - 用户取消文件夹选择（AbortError）：静默忽略，不显示错误。
  - CORS 错误：显示 `Download was blocked. Check the bucket CORS settings allow this site.`。

#### 3.2.2 CSV 导出新增列

旧列：`Request ID, Email, Name, Region, Setup, Tasks, Hours/Week, Created At, IP Address, Location, User Email Sent At`

新列：`Request ID, Email, Name, Country / Region, Company, Recording Device, Wrist Camera, Wrist Camera Device, Scenarios, Hours/Week, Data On Hand, Sample Count, Sample Bytes, Sample Folder, Created At, IP Address, Location, User Email Sent At`

#### 3.2.3 测试用例

| ID | 优先级 | 场景 | 步骤 | 预期 | Test Result |
| --- | --- | --- | --- | --- | --- |
| EGO-AD-001 | P0 | 打开 Samples 弹窗 | 在 Egocentric Waitlist 表里点击 "3 files · 2.4 MB" | 弹窗打开，列出 3 个文件，每个文件显示名称和大小 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-002 | P0 | 空文件夹 | 请求有 `samples_folder_path` 但无文件 | 弹窗显示 "No files have been uploaded to this folder." | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-003 | P0 | 单文件下载链接 | 点文件名链接 | 触发浏览器下载该文件（`download` 属性），不跳转页面 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-004 | P0 | GCS console 链接 | 点 "Open folder in GCS console" | 新标签页打开 GCS 对应路径 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-005 | P0 | Download all（Chrome） | 点 "Download all to folder"，选择目标目录 | 创建子文件夹，逐一下载文件，显示进度，完成后提示 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-006 | P0 | Download all：用户取消 | 点 "Download all to folder" 后取消文件夹选择 | 弹窗保持，无错误提示，状态还原 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-007 | P1 | 下载中不可关闭 | 下载进行中，点击遮罩层 | 弹窗不关闭 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-008 | P1 | 下载刷新签名 URL | 打开弹窗超过 10 分钟后点 "Download all" | 重新拉取签名 URL，不用旧链接，下载成功 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-009 | P1 | CORS 失败 | 模拟桶 CORS 未配置 | 显示 `Download was blocked. Check the bucket CORS settings...` | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-010 | P1 | Firefox / Safari | 在不支持 File System Access API 的浏览器 | 不显示 "Download all to folder" 按钮；文件仍可单个下载 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-011 | P1 | 表格行 `samples_count=null` | 有文件夹但数量未同步 | 单元格显示 "View samples"，可点击 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-012 | P1 | CSV 导出列 | 点 "Export CSV" | 新列顺序和表头正确；旧版 `region`/`setup` 自由文本仍以原始字符串导出 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-013 | P1 | 文件夹命名 | email=`alice-123@example.com` | 子文件夹名为 `{id}-alic` | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-014 | P1 | 接口错误 | 后端返回 500 | 弹窗显示错误信息，不崩溃 | ☐ Pass ☐ Fail ☐ Skip |
| EGO-AD-015 | P2 | 文件大小格式 | 分别有 500 B、800 KB、1.5 GB 的文件 | 分别显示 `1 KB`、`800.0 KB`、`1.50 GB` | ☐ Pass ☐ Fail ☐ Skip |

---

## 4. 主线 B：PRIS-405 Assign Episodes 加固（Aparna）

### 4.1 后端新增：validate 接口与分页（`32ddab5`）

#### 4.1.1 `POST /api/admin/orders/{id}/additional-episodes/validate`

- 读取接口，不写库，不受 Order 状态限制。
- 入参：`{"episode_ids": [...]}` 最多 500 条。
- 返回每个 `episode_id` 的 `status`：

| status | 含义 |
| --- | --- |
| `ok` | 可添加 |
| `not_found` | Episode 不存在 |
| `not_ready` | 不是 `DERIVED_READY` |
| `task_mismatch` | 不属于该 Order 的任何 Task |
| `robot_mismatch` | 机器人类型不匹配（Order 有 `robot_type_id`） |
| `already_in_order` | 已在该 Order 里 |

和 `POST .../additional-episodes` 的校验逻辑一致，但校验完立即返回，不实际添加。

#### 4.1.2 Episodes 列表分页

`GET /api/admin/orders/{id}/episodes` 新增可选参数：

| 参数 | 说明 |
| --- | --- |
| `limit` | 1–5000，分页大小 |
| `offset` | 偏移量，默认 0 |
| `fields=ids` | 只返回轻量字段：`episode_id`、`upload_id`、`job_id`、`task_id`、`duration_hours` |

带 `limit` 时响应包含 `episode_count`（总数）、`has_more`（bool）；第一页还带 `reported_episodes`。

不带任何参数时：保持原有行为，返回全部 Episode（不分页，含 `reported_episodes`）。

#### 4.2 前端：Episode 输入实时校验（`8785135`）

- 在 Admin Orders 详情的"Add episodes"输入框中，输入的 Episode ID 以 chip 形式显示，并实时调 validate 接口检查状态。
- `ok`：普通 chip 样式。
- 非 `ok`：红色 chip（`.invalidEpisodeChip`），带小字提示原因。
- 输入框旁有"Remove invalid"按钮，一次清除所有非 `ok` 的 chip。
- **Load more**：当 Order 有大量 Episode 时，列表底部显示 `Load more` 按钮和总数提示（`episodeLoadMore` 样式）。
- CSV 导出：导出"每个 Episode 的 CSV"时，若 Episode 数量超出首屏显示数，自动分页拉取所有页（`exportProgress` 状态在 CSV 准备期间禁用 CSV 按钮）。

### 4.3 测试用例

| ID | 优先级 | 场景 | 步骤 | 预期 | Test Result |
| --- | --- | --- | --- | --- | --- |
| VAL-001 | P0 | validate 接口：正常可添加 | 传入 `DERIVED_READY`、属于 Order、不在 Order 里的 Episode | `status: ok` | ☐ Pass ☐ Fail ☐ Skip |
| VAL-002 | P0 | validate 接口：已在 Order | 传入已在该 Order 里的 Episode | `already_in_order` | ☐ Pass ☐ Fail ☐ Skip |
| VAL-003 | P0 | validate 接口：不存在 | 传入不存在的 ID | `not_found` | ☐ Pass ☐ Fail ☐ Skip |
| VAL-004 | P0 | validate 接口：非就绪 | `status ≠ DERIVED_READY` | `not_ready` | ☐ Pass ☐ Fail ☐ Skip |
| VAL-005 | P0 | validate 接口：Task 不匹配 | 传入 Episode 的 Task 不属于该 Order | `task_mismatch` | ☐ Pass ☐ Fail ☐ Skip |
| VAL-006 | P0 | validate 接口：机器人不匹配 | Order 有 `robot_type_id`，Episode 机器人不同 | `robot_mismatch` | ☐ Pass ☐ Fail ☐ Skip |
| VAL-007 | P0 | validate 只读 | 调用后查 `data_order_additional_episodes` | 行数不变 | ☐ Pass ☐ Fail ☐ Skip |
| VAL-008 | P0 | validate 批量混合 | 一批里含 ok、not_found、already_in_order 各一条 | 返回 3 条各自的 status，互不影响 | ☐ Pass ☐ Fail ☐ Skip |
| VAL-009 | P1 | validate 参数校验 | 超过 500 条 | 400 | ☐ Pass ☐ Fail ☐ Skip |
| VAL-010 | P1 | validate 权限 | 普通用户 token 调用 | 401/403 | ☐ Pass ☐ Fail ☐ Skip |
| PG-001 | P0 | Episodes 列表分页 | 对拥有 200 条 Episode 的 Order 请求 `?limit=50` | 返回 50 条，`has_more=true`，`episode_count=200` | ☐ Pass ☐ Fail ☐ Skip |
| PG-002 | P0 | 最后一页 | `offset=180&limit=50` | 返回 20 条，`has_more=false` | ☐ Pass ☐ Fail ☐ Skip |
| PG-003 | P0 | 轻量模式 | `?limit=100&fields=ids` | 只返回 5 个轻量字段，无 `task_name`、`duration_seconds` 等详细字段 | ☐ Pass ☐ Fail ☐ Skip |
| PG-004 | P0 | 不传参数时不分页 | 不传 `limit`，Order 有 150 条 Episode | 返回全部 150 条，含 `reported_episodes` | ☐ Pass ☐ Fail ☐ Skip |
| PG-005 | P1 | `reported_episodes` 仅首页 | 带 `limit=50` 请求第 2 页（offset=50） | 第 2 页不带 `reported_episodes` | ☐ Pass ☐ Fail ☐ Skip |
| UI-VAL-001 | P0 | 前端输入红色 chip | 输入一个不存在的 Episode ID | Chip 变红色，显示 `not_found` 提示 | ☐ Pass ☐ Fail ☐ Skip |
| UI-VAL-002 | P0 | Remove invalid | 有 2 个红色 chip 和 1 个正常 chip，点"Remove invalid" | 2 个红色 chip 被移除，正常 chip 保留 | ☐ Pass ☐ Fail ☐ Skip |
| UI-VAL-003 | P0 | Load more | Order 超过首屏显示数量，滚到底部 | 显示"Load more"按钮，点击加载下一页 | ☐ Pass ☐ Fail ☐ Skip |
| UI-VAL-004 | P1 | CSV 导出大量 Episode | 对拥有 300+ 条 Episode 的 Order 点"Export CSV" | 自动加载所有页，CSV 包含全部 Episode；导出期间按钮 disabled | ☐ Pass ☐ Fail ☐ Skip |
| UI-VAL-005 | P1 | 添加提交时校验同步 | 有红色 chip 时点"Add Episodes" | 整批失败，提示和已有的 `episode_robot_mismatch` 行为一致 | ☐ Pass ☐ Fail ☐ Skip |

---

## 5. 主线 C：Abaka 交付管线（lanmanc）

Abaka 是继 Luma 之后第二套订单交付转换器，将 Verlet YAM4 机器人的原始数据（MCAP + 三路 MP4）转成 lerobot3 格式后，上传到客户的 GCS bucket。整条管线分为以下几个层次：

### 5.1 Abaka Converter 核心逻辑（`2b6be6c`）

#### 5.1.1 转换流程

```
原始 MCAP + MP4
  ↓ prepare_yam_t1：读 MCAP，生成内参、夹爪标定、关节归零
  ↓ build_packet：构建 lerobot3 数据包（data/、meta/、supplement/、validation/）
  ↓ convert_abaka：组合各段，生成 conversion_summary.json、episodes_meta.json
  ↓ package_delivery：SHA256 校验、上传到 GCS
```

#### 5.1.2 任务匹配（BIO-NEW 和非 BIO-NEW）

- **非 BIO-NEW**：从 `config/tasks.json` 精确匹配任务名，含同义词。
- **BIO-NEW**（`311a63a` + `f036137`）：当 MCAP `/task_info` 包含完整 BIO-NEW 编号，或 Order 快照 `task_id=131` / 名称含 "Biology Lab"，使用离线压缩题库 `bio_new_tasks.json.gz`（1,711 正向 / 1,084 反向）解析。
  - `f036137`：当同一 BIO-NEW 编号有多个候选任务时，使用名称唯一的候选，避免错误指派。旧 ID（前版本 ID）的解析逻辑也一并修正。

#### 5.1.3 设备与机器映射

- **YAM4 设备包**（`950d833`）：未单独登记的 Verlet `machine_id` 统一映射到 `verlet_yam4` 设备包，使用 machine `57527d8e` / station `579c7b70` 作为默认值。单独登记的机器优先，非 Verlet 供应商不受影响。
- **相机标定**（`d7cff52`）：外参来自设备包（`verlet_yam4`），内参（focal length、畸变系数、图像尺寸）逐段从 MCAP `camera_info` 读取，不跨段共用内参。由 `profile.json` 的 `camera_calibration_policy=mcap_intrinsics_shared_extrinsics` 启用。
- **夹爪极限标定**（`22c1c2e` → `ca731d7` 迭代演进）：
  - `22c1c2e`：从 `sources.json` 显式机器引用补填缺失的 `gripper_limits`。
  - `ca731d7`（最终态）：去掉了 `sources.json` 中的硬编码极限值，改为在 preflight 的 MCAP 解码循环中实时收集每侧 leader/follower 的 min/max，以各侧**共同最小值**为 open、**共同最大值**为 closed。每段独立计算，不跨段共用。标记为 `approximate / episode_observed_range`，不声明为实测物理极限。
  - 仍会报错的情况：缺少数据流、非有限值、min=max（无法区分开关）。
  - 已有明确标定的 Episode 不受此逻辑影响。

#### 5.1.4 参考日期（`5d53ba2`）

- 使用 `data_uploads.created_at`（上传记录的创建时间）作为参考日期，存为 `upload_created_at`。
- 不使用 `uploaded_at` 或 `data_episodes.created_at`。
- 仅代表上传记录时间，不代表采集时间。

#### 5.1.5 SQL 迁移（`2b6be6c` 包含）

`data_order_delivery_batches`：存储 Complete Order 报告的批量任务。

- 字段：`id`、`organization_id`、`order_key`、`bucket`、`prefix`、`revision`、`members`（JSONB）、`config`（JSONB）、`files`（JSONB）、`status`（pending / processing / succeeded / failed）、`attempts`、`next_attempt_at`、`lease_token`、`error_stage`、`error_code`、`error_message`、时间戳。
- `UNIQUE(bucket, prefix)`：同一目的地只允许一个 Order 的报告。

### 5.2 Abaka 相关前端改动（`fbba192`）

#### 5.2.1 交付面板 Org 设置

| 变化 | 说明 |
| --- | --- |
| 标题 | `{Luma\|Abaka} · N rules applied`，根据 `config.profile` 切换 |
| Converter 自动选择 | 显示"Converter selected automatically for this Organization."，无下拉 |
| Verlet 邮箱框 | 仅 `profile !== 'abaka'` 时显示 |
| Abaka 信息行 | 显示 `Source: {abaka.source_profile}`，说明设备和任务定义随 converter 版本化 |
| 目录格式提示 | Abaka `stg2` 格式显示为 `<bucket>/stg2-000001/lerobot3/…`，Luma 显示 `cam_high.mp4` |
| `profile` 不回传 | 保存时不提交 `profile` 字段（服务端根据 Organization 自动设置），防止前端覆盖 |

#### 5.2.2 交付状态新 stage 标签

新增 `stageLabels`：

| stage key | 显示文字 |
| --- | --- |
| `metadata` | Episode metadata |
| `artifact_restore` | Restore saved output |
| `artifact_save` | Save validated output |
| `assemble` | Order validation |

#### 5.2.3 Episode 交付时长（Abaka）

Abaka 模式下，小时数使用 `validation.output_duration_seconds`（转换后输出时长），而非原始 `duration_seconds`。面板底部提示：`Abaka hours use the converted output duration.`

#### 5.2.4 Episode 行 Abaka 校验详情

每个 Episode 行新增可展开区域（`<details>`），仅当 `validation.kit_version` 存在时显示：

- 标题：`Customer kit: {result} · N warnings`
- 展开内容：kit 版本、每条 warning（id + detail）、`{bucket}/{directory}/validation/report.txt` 路径

#### 5.2.5 Complete Order report 区域

仅对 `profile === 'abaka'` 且未选 destinationView 时显示：

- 标题：`Complete Order report`
- 说明：此报告包含 Order 下所有当前合格的 Episode，不受当前页面 job/page 过滤影响；必须等所有 Episode 完成交付后再生成；后续添加的 Episode 需要重新生成。
- 按钮：`Generate complete Order report`，disabled 条件：忙 / 未启用 / 编辑目的地中 / `batch_report.status` 为 pending 或 processing。
- 进行中时：显示上次生成的 Episode 数，提示 `not confirmation of customer intake`；有 `outdated_kit` 警告时也展示。
- 生成成功后：显示 `Order report: N episodes. {Existing request reused. | Queued for background processing.}`
- 自动轮询：当 `batch_report.status` 为 pending/processing 时，每 10 秒刷新一次。

### 5.3 测试用例

#### 5.3.1 Abaka 转换核心

| ID | 优先级 | 场景 | 步骤 | 预期 | Test Result |
| --- | --- | --- | --- | --- | --- |
| ABK-001 | P0 | SQL 迁移 | 执行 `20261113_order_delivery_abaka.sql`，重复执行 | 两次都成功；`data_order_delivery_batches` 存在且索引正确 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-002 | P0 | 基础转换（非 BIO-NEW 任务） | 对 Abaka Organization 的 Order 触发交付，Episode 属于已知 Task | 状态变 succeeded；`stg2-000001/lerobot3/` 下有完整 lerobot3 格式文件；`validation/report.txt` 可读 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-003 | P0 | BIO-NEW 任务匹配 | Episode MCAP 含 BIO-NEW 编号，或 Order task_id=131 | 题库中找到唯一匹配，转换成功，`task_config` 来自题库 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-004 | P0 | BIO-NEW 多候选消歧 | 构造旧 BIO-NEW 编号有 2 个候选（1 个唯一名、1 个重名） | 选唯一名的候选，不报歧义；若全部重名则报错 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-005 | P0 | 未知 Task | MCAP task_info 不匹配任何已知或 BIO-NEW 任务 | 该 Episode 交付失败，`error_stage=transform`，`error_code` 含可读原因 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-006 | P0 | YAM4 默认设备映射 | 上传者 machine_id 未单独登记 | 使用 `57527d8e`/`verlet_yam4` 默认包，`files.validation.device_mapping` 记录匹配方式 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-007 | P0 | 单独登记优先 | machine_id 有单独登记 | 使用登记值，不用默认包 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-008 | P0 | 相机内参逐段读取 | 两段 Episode 的 MCAP camera_info 不同 | 每段 `sensors.json` 内参不同，外参相同；不互相污染 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-009 | P0 | 夹爪极限：从实测范围推断 | 上传 MCAP 无 `gripper_limits`，有 leader/follower 关节数据 | 使用四路 min/max 推算极限；`gripper_calibration` 标记 `approximate / episode_observed_range`；转换成功 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-010 | P0 | 夹爪极限：已有标定不覆盖 | 上传 MCAP 有 `gripper_limits` | 使用 MCAP 中的标定，不触发推算 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-011 | P0 | 参考日期 | 交付成功后查 `episodes_meta.json` | `upload_created_at` 等于 `data_uploads.created_at`，不是 `uploaded_at` | ☐ Pass ☐ Fail ☐ Skip |
| ABK-012 | P0 | 唯一目的地约束 | 对同一 bucket+prefix 对两个 Order 生成报告 | 第二个报告的批量任务创建失败或覆盖时报错，不静默覆盖另一 Order 的报告 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-013 | P1 | 夹爪极限：min=max 报错 | 构造所有帧夹爪位置完全相同 | 该 Episode 交付失败，提示无法区分开闭极限 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-014 | P1 | 夹爪极限：缺少数据流 | MCAP 无夹爪 topic | 报错，不用 0/NaN 假数据 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-015 | P1 | Luma Organization 不受影响 | 对 Luma Organization 的 Order 交付 | 走 Luma 路径，不调用 Abaka converter，行为与本批改动前一致 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-016 | P1 | 重试不换资料 | 失败后修改 `config/tasks.json`，对失败任务触发原规则重试 | 使用失败时保存的 `config_hash`，不用新版任务定义 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-017 | P1 | MCAP 内参变化 | 同段 MCAP 中 `camera_info` 中途变化 | 报错，不用不一致的内参继续 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-018 | P2 | 大批量 Episode | 对 50 个 Episode 触发 Abaka 交付 | 全部完成，无 OOM，无超时 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-019 | P2 | 非 Verlet 供应商 | 上传者不是 Verlet（无 YAM4 匹配） | 不使用 YAM4 默认包，明确报错，不静默用错误设备包 | ☐ Pass ☐ Fail ☐ Skip |

#### 5.3.2 前端：Abaka 交付面板与 Complete Order report

| ID | 优先级 | 场景 | 步骤 | 预期 | Test Result |
| --- | --- | --- | --- | --- | --- |
| ABK-UI-001 | P0 | Org 设置面板：Abaka 组织 | 打开 Abaka 组织的 Order Delivery Org 设置 | 标题为 `Abaka · N rules applied`；无 Verlet 邮箱框；有 Source 提示 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-UI-002 | P0 | Org 设置面板：保存不回传 profile | 保存 Abaka 组织设置 | 请求体无 `profile` 字段；有 `abaka.source_profile` | ☐ Pass ☐ Fail ☐ Skip |
| ABK-UI-003 | P0 | Luma 组织不受影响 | 打开 Luma 组织的 Org 设置 | 标题为 `Luma · N rules applied`；Verlet 邮箱框正常显示 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-UI-004 | P0 | 目录格式提示 | Abaka stg2 组织 | 目录格式提示含 `lerobot3/`，不是 `cam_high.mp4` | ☐ Pass ☐ Fail ☐ Skip |
| ABK-UI-005 | P0 | 新 stage 标签 | Abaka Episode 在 `metadata` 阶段失败 | 显示 `Episode metadata: <错误信息>`，不显示 raw key | ☐ Pass ☐ Fail ☐ Skip |
| ABK-UI-006 | P0 | Abaka 时长 | Abaka Order 中已交付的 Episode | 小时数取自 `output_duration_seconds`（转换输出时长）；有 `Abaka hours use the converted output duration.` 提示 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-UI-007 | P0 | Episode kit 校验详情 | 点击 Abaka Episode 的校验详情展开 | 显示 kit 版本、warnings；底部显示 `{bucket}/{dir}/validation/report.txt` | ☐ Pass ☐ Fail ☐ Skip |
| ABK-UI-008 | P0 | Generate complete Order report | 所有 Episode 已 succeeded，点击按钮 | 按钮变 disabled；轮询；完成后显示 `Order report: N episodes.` | ☐ Pass ☐ Fail ☐ Skip |
| ABK-UI-009 | P0 | Report 防重复提交 | 报告 pending/processing 中，页面刷新 | 按钮 disabled；显示进行中状态，包含上次 Episode 数 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-UI-010 | P0 | 轮询触发 | `batch_report.status=pending` | 10 秒后自动刷新，更新状态 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-UI-011 | P1 | Luma Order 无 Report 区域 | 打开 Luma 组织的 Order 交付页 | 无 `Complete Order report` 区域 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-UI-012 | P1 | outdated_kit 警告 | `batch_report.validation.outdated_kit=true` | 页面显示 `not confirmation of customer intake` 相关告警 | ☐ Pass ☐ Fail ☐ Skip |
| ABK-UI-013 | P1 | stage 标签：4 个新 stage 完整覆盖 | 分别让各 stage 失败 | `artifact_restore`、`artifact_save`、`assemble`、`metadata` 都有正确中文/英文映射 | ☐ Pass ☐ Fail ☐ Skip |

---

## 6. 回归与冒烟建议

| 区域 | 冒烟项 |
| --- | --- |
| Egocentric Waitlist（官网） | 完整提交新版表单；旧链接 `/egocentric` 仍可访问 |
| Egocentric Admin | 打开 Samples 弹窗、单文件下载、CSV 导出列数核对 |
| Assign Episodes | 手动输入 Episode ID → chip + 实时校验 → 添加；有 Load more 时能正确分页 |
| Order Delivery（Luma） | 交付、重试、Job 整体提交、Read highest ID，所有已有功能行为不变 |
| Order Delivery（Abaka） | 组织设置保存；Abaka Episode 状态显示；Report 按钮可用性 |
| 权限 | validate 接口、Report 接口均需 Admin token |
| 旧浏览器兼容 | Firefox/Safari 下 EgocentricSamplesModal 无 Download all 按钮但其他功能正常 |

---

## 7. 已知问题与待确认项

1. **BIO-NEW 多候选全部重名时的处理**：`f036137` 处理唯一名的情况，若所有候选名称均重复，行为需实测确认（ABK-004）。
2. **非 Verlet 供应商使用 YAM4 默认映射的边界**：`950d833` 只针对 `verlet_mp4`，其他 `source_profile` 应不受影响（ABK-019）。
3. **夹爪极限推算：min=max 的 corner case**：当机器人从未移动夹爪时，min=max 会报错还是产生无意义极限？（ABK-013）
4. **EgocentricSamplesModal 文件数超 10 个的截断逻辑**：官网表单的 `max=10` 是在前端校验还是后端限制？（EGO-WL-008）
5. **data_order_delivery_batches 唯一约束**：当同一组织的两个 Order 目的地相同时，第二个 Report 请求的错误处理方式（ABK-012）。
6. **旧版 Luma 组织的 Org 设置保存**：`profile` 不回传后，`profile` 字段是由服务端自动维护还是保持现状？建议对已有 Luma 组织实测保存后 `profile` 是否正确（ABK-UI-003）。
