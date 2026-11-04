# PRIS-348 Admin Uploads 标签页改造：逻辑分析与测试用例

> 分析日期：2026-10-26（UTC+8）  
> 范围：`app-prismax-rp`（`src/components/RoboticData/*`）、`app-prismax-rp-backend`（`app_prismax_data_pipeline/app.py`、`app_prismax_user_management/admin_download_email.py`）  
> 作者 Aparna Rangamani。分支 `PRIS-348-update-admin-data-download`（前端）/ `PRIS-348-update-admin-data-downloads`（后端），已合入各自 `origin/testing`。  
> 这次把 Robotic Data 管理页里的 **Uploads** 标签页做了一次大改：服务端筛选和排序、搜索 upload ID / episode ID、点击卡片打开 Episode 详情弹窗、预览改读 Derived 桶、Browser Download 改成“下载 Episode 的全部原始文件，失败的 Episode 也能下，没文件的跳过并提示”，并且在 Chrome / Edge 里可以按 Episode 分子文件夹保存。

| 仓库 | Commit | 时间（北京时间） | Message |
| --- | --- | --- | --- |
| 前端 | `b93e50c` | 2026-10-22 16:47 | PRIS-348: implement main functionality; add filters |
| 前端 | `9f763da` | 2026-10-23 06:28 | PRIS-348: save wip |
| 前端 | `a3cec72` | 2026-10-23 12:32 | PRIS-348: implement misc enhancements/fixes to admin data downloads |
| 前端 | `fb13564` | 2026-10-23 12:34 | PRIS-348: revert connect wallet header local dev change（只是回退 `ConnectWalletHeader.js` 的本地改动，测试无影响） |
| 前端 | `03675ef` | 2026-10-23 12:36 | Merge pull request #92（合入 testing） |
| 后端 | `b94d81c` | 2026-10-22 16:46 | PRIS-348: implement main changes for admin download tab |
| 后端 | `d1887d8` | 2026-10-23 06:32 | PRIS-348: make misc implementation fixes/enhancements |
| 后端 | `6ecf8ec` | 2026-10-23 12:35 | Merge pull request #87（合入 testing） |

---

## 1. 业务目标

管理员在 Robotic Data → **Uploads** 标签页浏览上传、定位 Upload / Episode、查看详情，选最多 30 个 Episode，邮件验证后下载原始文件。

主要变化：

- 筛选、搜索、排序改由服务端处理，翻页后结果也准确。
- Task 12 是测试数据，默认隐藏，勾选 `Include test uploads` 才显示。
- 预览改读 Derived 桶；`Assign Episodes to Orders` 标签仍读 Preview 桶。
- 卡片平时只显示封面图，鼠标悬停才播放视频。
- 失败（`DERIVED_VALIDATION_FAILED`）的 Episode 也能打开、勾选、下载。
- 下载 Episode 目录下的全部原始文件。

---

## 2. 前端行为

### 2.1 筛选、搜索、排序

| 项 | 行为 |
| --- | --- |
| `Include test uploads` | 默认关。取消勾选时自动移除已选的 task 12，Tasks 下拉也不再显示它 |
| `Failed only` | 只看校验失败的 Episode；此模式不请求预览，卡片为彩色底 |
| `Robot arm` / `Operators` / `Tasks` / `Jobs` | 多选下拉，可搜索。选 1 项显示该项名称，多项显示数量角标，可单个清空 |
| `Date` | `Today` / `Last 7 days` / `Last 30 days` / `This month` / `All time` / 自定义。按本地时区整天计算，结束为次日 0 点（不含）。自定义需 From ≤ To |
| `Reset filters (N)` | N = 四个多选已选项数 + Date。不重置那两个开关 |
| 搜索 | 占位符 `Search by upload ID or episode ID…`，防抖 250ms |
| 排序 | `Most recent` / `Oldest` / `File size` / `Episode count`，由服务端排序 |

任何筛选、搜索、排序变化都会收起已展开的 Upload，并从第一页重新加载（每页 24 个）。

### 2.2 卡片

- 有 Derived 视频：显示封面图，鼠标悬停才播放视频。
- 没有 Derived 视频、封面图或视频加载失败：显示彩色底。
- 点击卡片（或聚焦后按 `Enter` / `Space`）打开弹窗；点卡片里的复选框不打开弹窗。
- 失败视图的卡片也有复选框，可勾选。
- 预览每 60 个 Episode 一批请求。

### 2.3 Episode 详情弹窗

- 打开时并行请求 `derived-videos` 和 `detail`，互不影响。
- 相机区按 left → env/high → right 排列；没有视频显示 `No preview available`。
- 播放控制：播放 / 暂停、时间轴点击、键盘 `←` `→`（±5 秒）、`Home`、`End`；多路以第一路为准同步。
- 徽章：Episode ID、`Score`（无则 `-`）、时长；`MP4 ×N`、`MCAP ×1`。
- 信息区：Description、Overview（Objectives / Action / Variations / Notes）、Files（Kind / Name / Size / Bucket）。
- 底部 `Select for download` 按钮，选满 30 个或下载中时置灰。
- 可通过 ×、点遮罩、`Esc` 关闭。

### 2.4 Browser Download

- Chrome / Edge：点击后先弹文件夹选择器，每个 Episode 一个子文件夹；取消选择器则不进入验证。
- 其他浏览器：逐个普通下载。
- 验证码收件人：`Ja****`、`Ba***`、`Ch***`、`Ap***`、`Wa***`。
- 完成提示：`N files saved to "<文件夹>" in M episode folder(s).` 或 `N files sent to your browser…`，有跳过时追加 `Skipped episodes with no files: …`。
- 每个文件下载前检查链接是否过期（30 分钟）。

### 2.5 分享链接

在 `app.prismax.ai` 复制 `https://www.prismax.ai/robotic-data/<id>`，其他域名（含 localhost）一律复制 `https://beta-www.prismax.ai/robotic-data/<id>`。

---

## 3. 后端接口

所有接口都要求管理员 JWT：无 token 返回 401，非管理员返回 403。`admin=true` 参数不能代替 JWT。

### 3.1 新增

| 接口 | 说明 |
| --- | --- |
| `GET /data/admin/upload-filter-options` | 返回 `robot_arms`、`operators`、`tasks`、`jobs`、`test_upload_task_id`（=12）。只统计非 `UPLOADED` / `UPLOADING` 的 Upload，不检查是否有就绪 Episode。操作员 label 优先邮箱，其次钱包缩写，最后 user_id；Job label 为 `JOB-<id>`，已删除的追加 ` (deleted)` |
| `POST /data/admin/episodes/derived-previews` | 入参 `episode_ids`，1 到 200 个正整数，否则 400。只返回 `DERIVED_READY` 的 Episode，每项含 `preview_video_url`、`preview_image_url`；没有 Derived 目录则两者为 `null` |
| `GET /data/admin/episodes/<id>/derived-videos` | 返回 `videos`（`slot`、`object_name`、`url`，按 env、left、right 排序）。Episode 不是 `DERIVED_READY` 或不存在返回 404 |
| `GET /data/admin/episodes/<id>/detail` | 返回 `qa_score`、`task`（9 个字段）、`files`（`kind`、`name`、`size_bytes`、`bucket`，不签名）。失败的 Episode 也能查；路径非法时 `files` 为空数组，仍返回 200 |

`files` 的顺序：`mcap` → `video_env` → `video_left` → `video_right` → 其他文件按名字排序。`kind` 还有 `video_additional`、`manifest`、`urdf`、`other`。

### 3.2 修改

**`GET /data/admin/downloadable-upload-groups`** 新增参数：

| 参数 | 规则 |
| --- | --- |
| `sort` | `recent`（默认）/ `oldest` / `size` / `episodes`，其他值 400。`size`、`episodes` 只统计当前视图的 Episode |
| `include_test_uploads` | 不传 = `true`；`false` 排除 task 12 |
| `product_names` / `operator_ids` | 逗号分隔，去重 |
| `job_ids` | 逗号分隔的正整数，否则 400 |
| `created_from` / `created_to` | ISO 8601，区间为 `[from, to)`；不带时区按 UTC；非法值 400 |
| `search` | 支持 `UPL-0004`、`upl 4`、`#4`、`ep 123`、`episode 123`、纯数字。`upl` 只匹配 upload，`ep` / `episode` 只匹配 episode，纯数字两者都匹配。命中 Episode 时该 Upload 只保留那个 Episode。无法识别返回空列表 |

多个条件之间是 AND，同一个多选内部是 OR。

**`POST /data/admin/downloads/ui`**：

| 项 | 以前 | 现在 |
| --- | --- | --- |
| 允许状态 | 仅 `DERIVED_READY`，受 Task 可见性限制 | 加上 `DERIVED_VALIDATION_FAILED`，不受 Task 可见性限制 |
| 文件范围 | MCAP + 3 路视频 | MCAP + 原始目录下所有文件，MCAP 固定命名 `<id>.mcap` |
| 缺失的 Episode | 整体报错 | 进入 `skipped_episode_ids`，其余照常下载 |
| 全部没文件 | 报错 | 400 `No downloadable files were found for the selected episodes.` |
| 路径非法 | 报错 | 任意一个非法，整个请求失败 |

请求体必须正好是 `selected_episode_ids`（1 到 30 个）、`challenge_id`（UUID）、`verification_code`（8 位数字）三个字段。链接有效期 30 分钟。

**`POST /data/downloadable-uploads/previews`、`GET /data/downloadable-episodes/<id>/preview-videos`**：管理员请求不再受 `is_displayed` 和 Task 可见性限制；公开预览和普通用户不变。

### 3.3 用户服务

`POST /data/admin/downloads/verification`（`admin_download_email.py`）：收件人新增 `aparna`、`wanxin`；去掉了 `DERIVED_READY` 的状态检查。

---

## 4. 已知口径和注意点

1. 筛选项不检查 Upload 里有没有就绪 Episode，选中后列表可能为空。
2. 日期按管理员本地时区计算，不同时区看到的“今天”不同。
3. 分享链接只有 `app.prismax.ai` 用正式站域名。
4. 不存在、状态不对的 Episode 现在被静默跳过，不再报错。
5. 验证码接口不再检查状态，非 Derived 状态的 Episode 也能拿到验证码，之后会在下载时被跳过。需确认是否预期。
6. 前后端验证码收件人加入了个人邮箱（含 `wanxin@solidcap.io`），需确认是否该进正式环境。
7. 旧测试 `failed episodes are not selectable for download` 与新行为矛盾却仍通过，失败视图的勾选需手工验证。
8. 前端 `RoboticData` 下 45 个自动化用例本地通过；后端 46 个用例本机缺依赖未运行。

---

## 5. 测试数据与环境

- 管理员账号（在 `admin_whitelist` 里，钱包登录），另备一个普通用户账号。
- 能收到验证码的收件人（`wanxin` 或其他）。
- 浏览器：Chrome（支持 `showDirectoryPicker`）和 Safari 或 Firefox（不支持）各一份。
- Uploads 数据（至少覆盖）：
  - 不同机械臂（至少 2 种 `product_name`，其中一种是 `YAM`）；
  - 不同操作员：有邮箱的、只有钱包地址的、什么都没有的；
  - 不同 Task，其中必须有 **task 12** 的 Upload；
  - 有 Job 的、没有 Job 的、Job 被软删除的；
  - 创建时间跨度：今天、3 天前、20 天前、上月；
  - 大小和 Episode 数明显不同的 Upload（便于验证排序）；
  - 超过 24 个 Upload（验证分页和 `Load more`）。
- Episode 数据：
  - `DERIVED_READY`，Derived 桶有 3 路视频 + 封面图；
  - `DERIVED_READY`，但 Derived 目录为空或不存在；
  - `DERIVED_VALIDATION_FAILED`（有 / 没有 Raw 文件）；
  - Raw 目录下有额外文件：额外的 mp4、`_MANIFEST.json`、`.urdf`、其他类型、子目录里的文件；
  - 有 `qa_score` 和没有的；`video_duration_hours` 有值和为空的；
  - Raw 目录没有任何文件的 Episode；
  - 路径非法的 Episode（构造 `raw_mcap_path` 超出 `raw/<upload_id>/`，仅限测试库）。
- 抓包工具：浏览器 DevTools Network，看各请求的参数和响应。
- 直接测接口用 admin JWT 和普通用户 JWT，`curl` 即可。

---

## 6. 测试用例

优先级：P0 必测 / P1 重要 / P2 补充。同样内容的 CSV 见 `PRIS-348_admin_uploads_tab_test_cases.csv`。

| ID | 模块 | 优先级 | 场景 | 前置条件 | 操作步骤 | 预期结果 |
| --- | --- | --- | --- | --- | --- | --- |
| UPL-ENT-001 | 入口 | P0 | 默认进入 Uploads | 管理员登录 | 打开 Robotic Data 管理页 | 默认在 `Uploads` 标签；顶部有 `Assign Episodes to Orders` 和 `Uploads` 两个标签，都带 `Admin` 标记；筛选栏、搜索框、排序下拉可见 |
| UPL-ENT-002 | 入口 | P1 | 下载中禁止切换标签 | 已勾选 Episode，Browser Download 进行中 | 尝试点 `Assign Episodes to Orders` | 该标签置灰不可点；下载结束后恢复 |
| UPL-FLT-001 | 筛选 | P0 | 默认隐藏测试上传 | 存在 task 12 的 Upload | 打开 `Uploads`，抓包 | 请求带 `include_test_uploads=false`；列表里没有 task 12 的 Upload；`Include test uploads` 未勾选 |
| UPL-FLT-002 | 筛选 | P0 | 勾选显示测试上传 | 同上 | 勾选 `Include test uploads` | 请求变为 `include_test_uploads=true`，从第一页重新加载，task 12 的 Upload 出现；已展开的 Upload 收起 |
| UPL-FLT-003 | 筛选 | P1 | Tasks 下拉隐藏测试 Task | 未勾选 `Include test uploads` | 打开 `Tasks` 下拉 | 列表里没有 task 12；勾选 `Include test uploads` 后出现 |
| UPL-FLT-004 | 筛选 | P1 | 取消勾选清除已选测试 Task | 已勾选测试上传，并在 `Tasks` 里选了 task 12 | 取消勾选 `Include test uploads` | `Tasks` 里的 task 12 被自动移除，筛选角标数量减少，列表重新加载 |
| UPL-FLT-005 | 筛选 | P0 | Failed only | 存在失败的 Episode | 勾选 `Failed only` | 请求带 `failed_only=true`；只显示失败 Episode 所在的 Upload 和 Episode；卡片是彩色底；不再发 derived-previews 请求；取消后恢复 |
| UPL-FLT-006 | 筛选 | P0 | Robot arm 多选 | 至少 2 种机械臂 | 打开 `Robot arm`，选 1 种，再多选 2 种 | 请求带 `product_names=A` 再变成 `A,B`；列表只含这些机械臂的 Upload；选 1 项时按钮显示该机械臂名，选 2 项显示名称为 `Robot arm` 且有数字角标 2 |
| UPL-FLT-007 | 筛选 | P0 | Operators 筛选和 label | 准备有邮箱、只有钱包、都没有的操作员 | 打开 `Operators` 下拉，选一个 | label：有邮箱显示邮箱，只有钱包显示 `前6位…后4位`，都没有显示 user_id；有 meta 时显示 user_id；列表按 label 字母序（忽略大小写）；选择后请求带 `operator_ids`，列表只含该操作员的 Upload |
| UPL-FLT-008 | 筛选 | P0 | Tasks 筛选 | 多个 Task | 选一个 Task | label 是 scenario（没有则 `Task <id>`），meta 是 `T-<id> · <environment>`；请求带 `task_ids`；列表只含该 Task |
| UPL-FLT-009 | 筛选 | P0 | Jobs 筛选 | 有 Job、有软删除的 Job | 打开 `Jobs` 下拉，选一个 | label `JOB-<id>`，软删除的带 ` (deleted)`，meta 是 Job 名；倒序；请求带 `job_ids`；列表只含该 Job 的 Upload |
| UPL-FLT-010 | 筛选 | P1 | 下拉内搜索 | 任一下拉有多项 | 在下拉搜索框输入 label、meta 或邮箱片段 | 选项按这三者模糊过滤（忽略大小写）；无匹配时显示 `No matches for "xxx"`；点搜索框内 × 清空；重新打开下拉时搜索框是空的 |
| UPL-FLT-011 | 筛选 | P1 | 空选项 | 某个筛选项没有数据（或选项接口失败） | 打开该下拉 | 显示 `No options available`，无报错 |
| UPL-FLT-012 | 筛选 | P1 | 下拉关闭方式 | 下拉已打开 | 按 `Esc`；再打开后点击页面其他位置；再打开另一个下拉 | 都能关闭；同一时间只有一个下拉打开 |
| UPL-FLT-013 | 筛选 | P1 | 清空单个筛选 | 某个多选已选 2 项 | 点触发按钮上的 ×；再选两项后点面板底部 `Clear selection (2)` | 两种方式都清空该筛选，角标消失，列表重新加载 |
| UPL-FLT-014 | 筛选 | P0 | Date 预设 | 数据分布在不同日期 | 依次选 `Today`、`Last 7 days`、`Last 30 days`、`This month`、`All time` | 请求的 `created_from` / `created_to` 分别是本地当天 0 点 / 次日 0 点、近 7 天（含今天）、近 30 天、本月 1 号到明天 0 点（转成 UTC 的 ISO 字符串）；`All time` 不带这两个参数；列表与日期相符；触发按钮显示预设名 |
| UPL-FLT-015 | 筛选 | P1 | Date 自定义 | 同上 | 选 `Custom range…`，From 大于 To；然后设置合法范围点 `Apply` | From > To 时 `Apply` 置灰；合法时关闭下拉，按钮显示 `Mon d – Mon d`；结束日期当天创建的 Upload 包含在内，次日的不包含 |
| UPL-FLT-016 | 筛选 | P2 | 清除 Date | 已选 Date | 点 Date 触发按钮上的 × | Date 被清除，请求不再带时间参数 |
| UPL-FLT-017 | 筛选 | P0 | 多条件组合 | 数据丰富 | 同时设置：机械臂、操作员、Task、Job、Date、`Failed only` | 请求带全部参数；结果满足所有条件（AND）；同一个多选里选多项是 OR |
| UPL-FLT-018 | 筛选 | P1 | Reset filters | 已选 2 个操作员 + 1 个 Task + Date | 查看按钮，点击 | 按钮显示 `Reset filters (4)`；点击后四个多选和 Date 清空，按钮消失，列表重新加载；`Include test uploads` 和 `Failed only` 保持不变 |
| UPL-FLT-019 | 筛选 | P1 | 筛选后从头加载 | 已展开某个 Upload，并翻到第二页 | 改任意一个筛选 | 展开状态清除；列表回到第一页（offset=0）；翻页再次可用 |
| UPL-FLT-020 | 筛选 | P2 | 选了无结果的筛选项 | 选一个其 Upload 里没有就绪 Episode 的选项 | 选中 | 列表为空，不报错（筛选项不检查是否有就绪 Episode，属已知口径） |
| UPL-SRCH-001 | 搜索 | P0 | 按 Upload ID | 已知 Upload 4 | 输入 `UPL-0004`、`upl 4`、`#4`、`4` | 前三种只匹配 Upload 4 整个卡片（含所有 Episode）；纯数字 `4` 还会匹配包含 Episode 4 的其他 Upload（只保留 Episode 4） |
| UPL-SRCH-002 | 搜索 | P0 | 按 Episode ID | 已知 Episode 123 所在 Upload | 输入 `ep 123`、`EP-123`、`episode 123` | 只返回包含该 Episode 的 Upload，卡片内**只显示 Episode 123**（Upload 里其他 Episode 不显示） |
| UPL-SRCH-003 | 搜索 | P1 | 前导零和大小写 | 同上 | 输入 `Ep-000123`、`EPISODE#0123` | 与 `ep 123` 结果一致 |
| UPL-SRCH-004 | 搜索 | P1 | 非 ID 文本 | 任意 | 输入 `abc`、`upload 5`、`ep` | 列表为空，`total_upload_count=0`，后端不查库，无报错 |
| UPL-SRCH-005 | 搜索 | P1 | 搜索不匹配失败视图 | Episode 123 是 `DERIVED_READY` | 勾选 `Failed only` 后搜 `ep 123` | 无结果（搜索只匹配当前视图的 Episode 状态）；取消 `Failed only` 后有结果 |
| UPL-SRCH-006 | 搜索 | P1 | 防抖 | 任意 | 快速连续输入 `1`、`12`、`123` | 停止输入约 250ms 后只发一次请求；占位符是 `Search by upload ID or episode ID…`，输入框有对应的 aria-label |
| UPL-SRCH-007 | 搜索 | P1 | 搜索叠加筛选 | 已选一个 Task | 搜一个不属于该 Task 的 Upload ID | 无结果（搜索与筛选是 AND） |
| UPL-SRCH-008 | 搜索 | P2 | 超长数字 | 任意 | 输入 19 位以上数字 | 不匹配（正则最多 18 位），返回空列表，无报错 |
| UPL-SORT-001 | 排序 | P0 | 四种排序 | 数据中 Upload 创建时间、大小、Episode 数各不相同 | 依次选 `Most recent`、`Oldest`、`File size`、`Episode count` | 请求带 `sort=recent/oldest/size/episodes`；`Most recent` 创建时间倒序，`Oldest` 正序；`File size` 按（MCAP+视频字节）倒序；`Episode count` 按 Episode 数倒序；相同值时按创建时间倒序再按 upload_id 倒序 |
| UPL-SORT-002 | 排序 | P0 | 排序作用于全集 | 超过 24 个 Upload | 选 `File size`，翻到第二页 | 排序对所有符合条件的 Upload 生效，而不是只对当前页；第二页的最大值不大于第一页的最小值 |
| UPL-SORT-003 | 排序 | P1 | 切换排序后重置 | 已翻到第二页并展开 Upload | 切换排序 | 回到第一页，展开状态清除 |
| UPL-SORT-004 | 排序 | P1 | 失败视图下的大小和数量 | 勾选 `Failed only` | 选 `File size`、`Episode count` | 只统计失败 Episode 的大小和数量，与卡片底部显示一致 |
| UPL-SORT-005 | 排序 | P2 | 无创建时间的 Upload | 构造 `created_at` 为空的 Upload（如能） | 选 `Most recent` 和 `Oldest` | 两种排序下无创建时间的都排在最后 |
| UPL-SORT-006 | 排序 | P1 | 筛选 + 排序 | 已设置筛选 | 切换排序 | 结果仍满足筛选条件，只是顺序变化 |
| UPL-CARD-001 | 卡片 | P0 | 封面图和悬停播放 | Episode 在 Derived 桶有视频和封面图 | 打开 `Uploads` 观察卡片，再鼠标悬停 | 平时只显示封面图（不加载视频）；悬停时出现 `<video>` 自动静音循环播放；鼠标移开后恢复封面图 |
| UPL-CARD-002 | 卡片 | P0 | 没有 Derived 视频 | Episode 的 Derived 目录为空 | 观察卡片 | 显示彩色底和播放图标；即使有封面图也不显示；悬停无视频 |
| UPL-CARD-003 | 卡片 | P1 | 封面图加载失败 | 封面图 URL 失效（如在 DevTools 里 block） | 刷新观察 | 该卡片退回彩色底，其他卡片不受影响 |
| UPL-CARD-004 | 卡片 | P1 | 视频加载失败 | 视频 URL 失效 | 悬停该卡片 | 该卡片退回彩色底，无报错弹窗 |
| UPL-CARD-005 | 卡片 | P1 | 预览加载骨架屏 | 网络限速 | 刷新页面 | 预览请求未返回时卡片显示骨架屏，返回后消失 |
| UPL-CARD-006 | 卡片 | P1 | 预览分批请求 | 展开一个有 60 个以上 Episode 的 Upload | 抓包 | `POST /data/admin/episodes/derived-previews` 每批最多 60 个 Episode ID；请求体是 `{"episode_ids": [...]}`；不重复请求已有预览的 Episode |
| UPL-CARD-007 | 卡片 | P0 | 点击卡片开弹窗 | 任一卡片 | 点击卡片空白处 | 打开该 Episode 的详情弹窗 |
| UPL-CARD-008 | 卡片 | P0 | 点复选框不开弹窗 | 同上 | 点卡片里的 `Select for download` 复选框 | 只切换勾选，不打开弹窗；选中后右侧 Browser Download 面板的计数增加 |
| UPL-CARD-009 | 卡片 | P1 | 键盘操作 | 同上 | Tab 聚焦卡片，按 `Enter`；关闭后再按 `Space`；Tab 到卡片里的复选框按 `Space` | 卡片上 `Enter` / `Space` 打开弹窗；焦点在复选框上时只切换勾选，不开弹窗；卡片有 aria-label `Open episode <id> details` |
| UPL-CARD-010 | 卡片 | P1 | 失败视图卡片 | 勾选 `Failed only` | 观察卡片 | 彩色底，没有 `No preview` 文案；卡片上有 `Select for download` 复选框；可点击打开弹窗 |
| UPL-CARD-011 | 卡片 | P1 | 不再区分前 4 个 | 某 Upload 有 10 个以上 Episode 并有封面图 | 展开并悬停第 6、第 8 个卡片 | 所有卡片行为一致（封面图 + 悬停播放），没有“只有前 4 个用视频”的差异 |
| UPL-CARD-012 | 卡片 | P1 | Assign Episodes 标签不受影响 | 有订单 | 切到 `Assign Episodes to Orders` 并展开一个任务 | 预览仍调用 `/data/downloadable-uploads/previews`（Preview 桶），行为与改动前一致，不调用 derived-previews |
| UPL-MOD-001 | 弹窗 | P0 | 弹窗基本内容 | `DERIVED_READY` Episode，3 路视频 | 点开卡片 | 标题是 Task scenario；副标题 `UPL-xxxx · N episodes in upload`；3 路相机按 left、env（或 high）、right 排列，各有标签；徽章 `Episode <id>`、`Score <x>`、时长；`MP4 ×3`、`MCAP ×1`；Description、Overview（Objectives / Action / Variations / Notes）、Files 都已填充 |
| UPL-MOD-002 | 弹窗 | P0 | 加载状态 | 网络限速 | 打开弹窗 | 相机区先显示 3 个占位；Score、Overview 显示 `…`，Description 显示 `Loading…`，Files 显示 `Loading files…`；返回后正确替换 |
| UPL-MOD-003 | 弹窗 | P0 | 没有 Derived 视频 | Episode 的 Derived 视频不存在或不是 `DERIVED_READY` | 打开弹窗 | 相机区显示 `No preview available`；没有时间轴和播放按钮；Score 没有则显示 `-`；其余信息正常 |
| UPL-MOD-004 | 弹窗 | P0 | 失败 Episode 弹窗 | `DERIVED_VALIDATION_FAILED` Episode | `Failed only` 下打开 | derived-videos 返回 404，显示 `No preview available`；detail 正常显示 Task、分数和文件列表；可点 `Select for download` |
| UPL-MOD-005 | 弹窗 | P1 | detail 失败 | 让 detail 接口返回 500 | 打开弹窗 | Files 区显示错误信息（`role=alert`），其他区域（相机、徽章）不受影响，`N available to download` 不显示；相机视频接口失败时只影响相机区 |
| UPL-MOD-006 | 弹窗 | P0 | Files 列表 | Raw 目录有额外 mp4、`_MANIFEST.json`、`.urdf`、其他文件、子目录文件 | 打开弹窗 | 顺序：`mcap`（名为 `<id>.mcap`）→ `video_env` → `video_left` → `video_right` → 其他按文件名字母序（忽略大小写）；kind 分别为 `video_additional`、`manifest`、`urdf`、`other`；`Name` 是目录内相对路径；`Size` 以 B / KiB / MiB / GiB 显示；`Bucket` 是桶名；标题旁 `N available to download` 与行数一致 |
| UPL-MOD-007 | 弹窗 | P1 | 没有文件 | Raw 目录为空或路径非法的 Episode | 打开弹窗 | 显示 `No downloadable files found.`，`0 available to download` |
| UPL-MOD-008 | 弹窗 | P1 | 播放控制 | 3 路视频 | 点暂停 / 播放；点时间轴；聚焦时间轴按 `←` `→` `Home` `End` | 暂停时中间出现播放按钮；三路视频同步暂停 / 播放；点击时间轴三路一起跳转；方向键前后 5 秒；`Home` 回 0；`End` 到结尾；时间显示 `m:ss`，超 1 小时显示 `h:mm:ss` |
| UPL-MOD-009 | 弹窗 | P2 | 多路同步 | 3 路视频 | 播放 30 秒以上，拖动后观察 | 另外两路与第一路偏差超过 0.35 秒会被拉回，画面基本同步 |
| UPL-MOD-010 | 弹窗 | P1 | 相机圆点 | 3 路视频 | 点第 2、3 个圆点；横向滑动相机区 | 滚动到对应相机，圆点高亮跟随；只有 1 路时不显示圆点 |
| UPL-MOD-011 | 弹窗 | P1 | Score 和时长格式 | 分别准备：分数 85、分数 85.25、无分数；时长为空 | 打开弹窗 | `Score 85`、`Score 85.3`（保留 1 位）、`Score -`；时长为空显示 `-`；相机区右下角时长与徽章一致 |
| UPL-MOD-012 | 弹窗 | P1 | Overview 格式 | Task 的 `objects` 为 `a;b;c`、`x,y`、空值 | 打开弹窗 | 分别显示 `a, b, c`、`x, y`、`-` |
| UPL-MOD-013 | 弹窗 | P1 | MP4 数量来源 | 一个 Episode 有 `video_count`，另一个没有 | 打开弹窗 | 有 `video_count` 时用它；没有时用 Files 里 `video*` 的个数 |
| UPL-MOD-014 | 弹窗 | P0 | Select for download | 弹窗打开 | 点 `Select for download`；再点一次 | 变为 `Selected for download` 并同步卡片复选框和右侧计数；再点取消；已选满 30 个时按钮置灰 |
| UPL-MOD-015 | 弹窗 | P1 | 关闭方式 | 弹窗打开 | 点 ×；重开后点遮罩；重开后按 `Esc` | 三种方式都能关闭；打开时背景不能滚动，关闭后恢复滚动 |
| UPL-MOD-016 | 弹窗 | P1 | 切换 Episode | 弹窗关闭 | 依次打开两个不同 Episode | 第二个弹窗不残留上一个的视频、分数、文件；播放状态和时间轴重置 |
| UPL-MOD-017 | 弹窗 | P2 | YAM 机型样式 | 一个 `product_name=YAM` 的 Episode | 打开弹窗 | 相机画面使用 YAM 专用样式，不变形 |
| UPL-MOD-018 | 弹窗 | P1 | 登录过期 | admin token 过期 | 打开弹窗 | 触发会话过期处理（提示重新登录），页面不崩溃 |
| UPL-DL-001 | 下载 | P0 | 无文件夹选择器的浏览器 | Safari 或 Firefox；选 2 个有文件的 Episode | 点 `Browser Download`，选收件人，输入验证码 | 不弹文件夹选择器；进度 `Downloading i/N: <download_name>`；完成显示 `N files sent to your browser. Check your browser downloads to confirm they were saved.`；浏览器下载栏有对应文件 |
| UPL-DL-002 | 下载 | P0 | 文件夹选择器 | Chrome；选 2 个 Episode | 点 `Browser Download` | 先弹出系统文件夹选择器；选定文件夹后弹验证码对话框；下载后文件夹下有 `<episode_id>/` 子目录，里面含 `<episode_id>.mcap`、视频、清单等；子目录里的文件保持相对路径；进度 `Downloading i/N: <episode_id>/<path>`；完成显示 `N files saved to "<文件夹名>" in M episode folders.`（只有 1 个时是 `folder`，无复数 s） |
| UPL-DL-003 | 下载 | P0 | 取消文件夹选择器 | Chrome | 点 `Browser Download`，在选择器里点取消 | 不弹验证码对话框；不发验证码请求；没有错误提示；可以重新点击 |
| UPL-DL-004 | 下载 | P1 | 选择器异常回退 | Chrome，选择受保护目录（如系统目录）导致选择器报错 | 点 `Browser Download` | 回退为普通浏览器下载（视频仍可下载），不阻塞流程 |
| UPL-DL-005 | 下载 | P0 | 全部原始文件 | Episode 的 Raw 目录有额外 mp4、`_MANIFEST.json`、`.urdf`、其他文件、子目录文件 | 下载并核对 | 所有文件都被下载（排除以 `/` 结尾的目录占位对象）；MCAP 叫 `<id>.mcap`，没有重复；文件内容大小与弹窗 Files 里一致 |
| UPL-DL-006 | 下载 | P0 | 下载失败 Episode | 选 1 个失败 Episode + 1 个正常 Episode | 完成验证并下载 | 失败 Episode 的文件也被下载；正常 Episode 不受影响 |
| UPL-DL-007 | 下载 | P0 | 没有文件的 Episode 被跳过 | 选 1 个有文件的 + 1 个 Raw 目录为空的 Episode | 完成验证并下载 | 下载成功；完成文案末尾追加 `Skipped episodes with no files: <id>.`；响应里 `skipped_episode_ids` 含该 ID |
| UPL-DL-008 | 下载 | P1 | 全部没文件 | 只选 Raw 目录为空的 Episode | 完成验证并下载 | 报错，提示 `No downloadable files were found for the selected episodes.`；没有文件下载 |
| UPL-DL-009 | 下载 | P1 | 30 个上限 | 选满 30 个 | 继续勾选第 31 个 | 第 31 个复选框置灰；弹窗里的 `Select for download` 也置灰；30 个可正常发起下载；取消 1 个后恢复；提示文案为 `Select up to 30 episodes. Verify by email to download. Links are valid for 30 minutes.` |
| UPL-DL-010 | 下载 | P1 | 链接过期 | 验证后停留 30 分钟以上，再触发（或将系统时间调快） | 下载 | 提示 `Download links expired. Select the remaining episodes and download again.`，已下载的文件保留 |
| UPL-DL-011 | 下载 | P1 | 单个文件下载失败 | 其中一个 URL 失效 | 下载 | 停在失败的文件并显示错误，不显示成功文案；之前已下载的文件保留 |
| UPL-DL-012 | 下载 | P1 | 取消下载 | 下载过程中 | 点取消或离开页面 | 请求被中止；后续文件不再下载；无成功文案 |
| UPL-DL-013 | 下载 | P2 | 子目录路径安全 | 文件夹模式，Raw 目录下有嵌套子目录 | 下载 | 嵌套目录在所选文件夹下按层级创建；`.` 和 `..` 路径段被忽略，不会写出所选文件夹之外 |
| UPL-DL-014 | 下载 | P2 | 下载历史 | 已完成下载 | 打开下载历史 | 历史里有本次记录，Episode 数与选择一致 |
| UPL-MAIL-001 | 邮件 | P0 | 新收件人 | 管理员登录，选了 Episode | 点 `Browser Download` 看收件人 | 收件人有 `Ja****`、`Ba***`、`Ch***`、`Ap***`、`Wa***` 5 项；选 `Wa***` 能发码，邮件发到对应邮箱，标题 `PrismaX admin download verification code` |
| UPL-MAIL-002 | 邮件 | P0 | 验证码流程 | 同上 | 发码，输入正确码 | 5 分钟内有效，只能用一次，成功后开始下载；错误码不会开始下载，对话框保持打开 |
| UPL-MAIL-003 | 邮件 | P1 | 切换收件人 | 已发出验证码 | 切换收件人 | 验证码输入被清空，已发的挑战失效；重新发送受 60 秒冷却限制 |
| UPL-MAIL-004 | 邮件 | P1 | 失败 Episode 可发码 | 选了失败 Episode | 发码并下载 | 发码接口不因 Episode 状态拒绝，能正常下载 |
| UPL-MAIL-005 | 邮件 | P1 | 非法收件人 | 管理员 JWT | 直接调验证码接口（用户服务 `PRISMAX_BACKEND_URL` 下的 `/data/admin/downloads/verification`）传不在白名单的 `recipient`、多余字段 | 400 `Select 1 to 30 episodes and a listed recipient.` 或 `Provide selected_episode_ids and recipient only.` |
| UPL-MAIL-006 | 邮件 | P1 | 不存在的 Episode ID | 管理员 JWT | 直接调发码接口传不存在的 ID | 400 `One or more selected episodes are not ready for download.` |
| UPL-MAIL-007 | 邮件 | P1 | 邮件发码接口只检查存在性 | 管理员 JWT，一个存在但状态非 Derived 的 Episode（如 `PENDING`） | 直接调发码接口，再尝试用码调 `downloads/ui` | 发码成功（已知口径，需确认是否预期）；`downloads/ui` 把该 Episode 放进 `skipped_episode_ids`，若没有其他文件则 400 |
| UPL-API-001 | 接口 | P0 | 权限 | 无 token / 普通用户 token / 已被移出 `admin_whitelist` 的管理员 token | 对 5 个新接口和 `downloads/ui` 各发一次 | 无 token 或 token 无效返回 401；普通用户、非白名单管理员返回 403 `admin access required`，不读库、不签名；普通用户带 `admin=true` 仍被拒绝 |
| UPL-API-002 | 接口 | P0 | filter-options 内容 | admin token | `GET /data/admin/upload-filter-options` | `test_upload_task_id=12`；`robot_arms`、`operators`、`tasks`、`jobs` 的 `value`、`label`、`meta`、`count` 与第 3.1 节一致；不含 `UPLOADED` / `UPLOADING` 状态的 Upload 的数据 |
| UPL-API-003 | 接口 | P0 | sort 校验 | admin token | `sort=size`、`SIZE`、`recent`；`sort=foo` | 前三种成功（大小写不敏感）；`foo` 返回 400 `sort must be one of: recent, oldest, size, episodes` |
| UPL-API-004 | 接口 | P0 | 参数校验 | admin token | 分别传：`job_ids=a`；`job_ids=0`；`job_ids=-1`；`created_from=yesterday`；`created_to=2026-13-40`；`include_test_uploads=maybe` | 依次 400：`job_ids must contain integers`、`job_ids must contain positive integers`、`job_ids must contain positive integers`、`created_from must be an ISO 8601 timestamp`、`created_to must be an ISO 8601 timestamp`、布尔值错误提示 |
| UPL-API-005 | 接口 | P0 | include_test_uploads 缺省 | admin token | 不带该参数；带 `true`；带 `false` | 不带和 `true` 都包含 task 12；`false` 排除 task 12。订单选 Episode 等老调用方（不带该参数）仍能看到所有 Task |
| UPL-API-006 | 接口 | P1 | 时间区间边界 | 有刚好等于边界时间的 Upload | `created_from`、`created_to` 等于某个 `created_at` | 等于 from 的包含；等于 to 的不包含；`Z` 结尾和带 `+08:00` 的写法结果正确；不带时区的当作 UTC |
| UPL-API-007 | 接口 | P1 | 多值参数写法 | admin token | `product_names=A,B`；`product_names=A&product_names=B`；重复值 `A,A` | 三种等价，重复值去重 |
| UPL-API-008 | 接口 | P0 | search 解析 | admin token | `search=UPL-0004`、`ep 5`、`episode#5`、`7`、`abc` | 结果与第 3.2 节一致：`UPL` 只匹配 upload，`ep`/`episode` 只匹配 episode，纯数字两者都匹配，`abc` 返回 `data=[]`、`pagination.total_upload_count=0`、`has_more=false` |
| UPL-API-009 | 接口 | P1 | 分页顺序 | 超过一页的数据 | 用 `sort=size`，用 `next_offset` 翻页 | 页间顺序连续；每页内顺序与排序一致，不被详情查询的顺序打乱；`has_more`、`next_offset` 正确 |
| UPL-API-010 | 接口 | P0 | derived-previews 参数 | admin token | `episode_ids` 缺失；`[]`；201 个；`[1,"2"]`；`[0]`；`[-1]`；`[true]` | 全部 400 `episode_ids must be 1 to 200 positive integers` |
| UPL-API-011 | 接口 | P0 | derived-previews 正常返回 | admin token，3 个 `DERIVED_READY` Episode | 请求 | 每项含 `episode_id`、`preview_video_url`、`preview_image_url`；去重排序；URL 是 Derived 桶的签名链接 |
| UPL-API-012 | 接口 | P1 | derived-previews 过滤状态 | 请求里混入 `DERIVED_VALIDATION_FAILED`、不存在的 ID | 请求 | 非 `DERIVED_READY` 的和不存在的不出现在结果里，不报错 |
| UPL-API-013 | 接口 | P1 | derived 目录兜底 | 一个 Episode 没有 `derived_video_folder_path` 但有 `raw_video_folder_path`；一个都没有 | 请求 | 前者用 `raw/` 替换为 `derived/` 的目录；后者两个 URL 都是 `null`，不抛错 |
| UPL-API-014 | 接口 | P1 | 无元数据时回退列目录 | Episode 没有视频元数据 | 请求 | 列出 Derived 目录，按 env、left、right 取第一路作为预览视频，封面图取目录下的预览封面 |
| UPL-API-015 | 接口 | P0 | derived-videos | admin token | 请求一个 `DERIVED_READY` 的；不存在的；失败的；没有 Derived 目录的 | 正常的返回 `videos` 按 env、left、right 排序，每项含 `slot`、`object_name`、`url`；不存在和失败的返回 404 `episode not found`；没有 Derived 目录返回空数组，不会列整个桶 |
| UPL-API-016 | 接口 | P0 | detail 内容 | admin token | 请求一个正常 Episode | 含 `episode_id`、`upload_id`、`qa_score`（没有为 `null`）、`task`（仅规定的 9 个字段）、`files`（`kind`、`name`、`size_bytes`、`bucket`），文件不含签名 URL；与下载接口的文件清单一致 |
| UPL-API-017 | 接口 | P1 | detail 对失败 / 不存在 | admin token | 请求失败 Episode；不存在的 ID | 失败的 Episode 返回 200 并有文件；不存在返回 404 `episode not found` |
| UPL-API-018 | 接口 | P1 | detail 路径安全 | 测试库里构造路径超出 `raw/<upload_id>/` 前缀或含 `..` 的 Episode | 请求 | 返回 200，`files=[]`，没有对前缀之外的路径发起存储请求 |
| UPL-API-019 | 接口 | P0 | downloads/ui 入参 | admin token | 请求体字段不是正好 `selected_episode_ids`、`challenge_id`、`verification_code`（多一个或少一个）；`selected_episode_ids` 为缺失 / 空 / 31 个 / 含 0、负数、字符串、布尔值；`verification_code` 不是 8 位数字；`challenge_id` 不是 UUID | 全部 400，不记录、不签名。字段不对：`A download verification code is required.`；Episode ID 不合法：`Select between 1 and 30 positive integer episode IDs.`；验证码或 challenge 格式不对：`Enter the 8-digit verification code.` |
| UPL-API-020 | 接口 | P0 | downloads/ui 文件清单 | 一个 Episode，目录下有 mcap、3 路视频、额外 mp4、manifest、urdf、其他文件 | 请求 | `files` 每项含 `kind`、`file_name`、`relative_path=<id>/<file_name>`、`download_name`、`url`、`size_bytes`；MCAP 的 `file_name` 为 `<id>.mcap`；顺序是 mcap → env → left → right → 其他；返回含 `skipped_episode_ids` |
| UPL-API-021 | 接口 | P0 | downloads/ui 状态和可见性 | 包含 `DERIVED_READY`、`DERIVED_VALIDATION_FAILED`、`PENDING`、不可见 Task 的 Episode | 请求 | `DERIVED_READY` 和失败的都返回文件（包括 Task 不可见的）；`PENDING`、不存在的进入 `skipped_episode_ids` |
| UPL-API-022 | 接口 | P0 | downloads/ui 路径安全 | 一个 Episode 路径非法，其余正常 | 请求 | 整个请求失败，提示 `One or more episodes have invalid raw file paths.`，没有存储调用、没有签名 |
| UPL-API-023 | 接口 | P1 | downloads/ui 签名参数 | 正常请求 | 查看返回的 URL | 有效期 30 分钟（`expires_at`）；Content-Disposition 为 attachment 且文件名与 `download_name` 一致；响应头 `Cache-Control: no-store` |
| UPL-API-024 | 接口 | P1 | downloads/ui 目录占位和 MCAP 重复 | Raw 目录里有以 `/` 结尾的占位对象，目录下也有 MCAP 本身 | 请求 | 占位对象不在清单里；MCAP 只出现一次 |
| UPL-API-025 | 接口 | P1 | 只有 MCAP | Episode 没有视频目录（`raw_video_folder_path` 为空） | 请求 | 只返回 MCAP 一个文件，不抛错 |
| UPL-API-026 | 接口 | P1 | 存储异常不泄露 | 构造存储访问失败 | 请求 | 返回通用错误，不暴露内部异常信息，审计记录失败 |
| UPL-API-027 | 接口 | P1 | 预览接口对管理员放开 | admin token；一个 Task 对当前环境不可见、`is_displayed=false` 的 Episode | `POST /data/downloadable-uploads/previews?admin=true`、`GET /data/downloadable-episodes/<id>/preview-videos?admin=true` | 管理员能拿到预览；同样请求不带 `admin` 或使用普通用户 token 时仍受可见性和 `is_displayed` 限制；`public=1` 的公开预览保持原有过滤；普通用户带 `admin=true` 被拒绝 |
| UPL-API-028 | 接口 | P2 | 大量 Episode 性能 | 一页 24 个 Upload、每个数十 Episode | 打开 `Uploads`，抓包计时 | 列表、预览请求均在可接受时间内返回，无超时；`size` / `episodes` 排序不明显变慢 |
| UPL-SHR-001 | 分享 | P1 | 正式站分享 | 在 `app.prismax.ai` 打开 | 点击某 Episode 的分享 | 剪贴板里是 `https://www.prismax.ai/robotic-data/<id>`，并有复制成功的提示 |
| UPL-SHR-002 | 分享 | P1 | 非正式站分享 | 在 `beta-app.prismax.ai`、`localhost` 等打开 | 点击分享 | 剪贴板里是 `https://beta-www.prismax.ai/robotic-data/<id>`；链接能打开对应 Episode 页面 |
| UPL-SHR-003 | 分享 | P2 | 剪贴板失败 | 浏览器禁止剪贴板权限 | 点击分享 | 有失败提示，不崩溃 |
| UPL-REG-001 | 回归 | P0 | Assign Episodes to Orders | 有订单 | 切到该标签：选订单、搜索、展开任务、勾选 Episode、确认分配 | 行为与改动前一致，请求仍走 `/data/admin/downloadable-task-groups`，不带 Uploads 的新参数；分配成功 |
| UPL-REG-002 | 回归 | P0 | 订单详情的 Episode 选择 | 订单 A | 在订单里选 Episode（依赖 `downloadable-upload-groups` 且不带 `include_test_uploads`） | 仍能看到所有 Task 的 Episode（包括 task 12），与改动前一致 |
| UPL-REG-003 | 回归 | P1 | 普通用户的预览和下载 | 普通用户账号 | 在用户端预览 / 下载（`/data/downloadable-uploads/previews`、`/preview-videos`） | 仍受 Task 可见性和 `is_displayed` 控制，行为未变 |
| UPL-REG-004 | 回归 | P1 | 已存在的 Browser Download | 管理员 | 选 `DERIVED_READY` 的普通 Episode，走完整验证码 + 下载 | 仍可正常下载，文件命名与结构符合新规则 |
| UPL-REG-005 | 回归 | P1 | 失败视图复选框（核对旧测试） | 失败 Episode，勾选 `Failed only` | 观察卡片，点复选框 | 复选框存在且可勾选，右侧 Browser Download 面板计数增加（旧测试 `failed episodes are not selectable for download` 与此矛盾，需以实际行为为准并反馈给开发） |
| UPL-REG-006 | 回归 | P2 | 选择在筛选间保持 | 已勾选若干 Episode | 切换筛选、排序、搜索 | 已选 Episode 保留在右侧面板（最多 30 个），不因列表刷新丢失 |
| UPL-REG-007 | 回归 | P2 | 登录过期 | admin token 过期 | 在 Uploads 页操作筛选 / 搜索 | 触发会话过期处理，页面不崩溃；filter-options 加载失败只记录日志，不弹错 |
