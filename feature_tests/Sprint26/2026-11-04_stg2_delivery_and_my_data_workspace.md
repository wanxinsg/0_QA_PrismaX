# 2026-11-04 新增提交：Luma stg2 目录、My Data 工作区改版与自定义包名

> 分析日期：2026-11-04（UTC+8）
> 范围：`app-prismax-rp`、`app-prismax-rp-backend`、`prismax-marketing-rp`，均在各自 `origin/testing`，已 fast-forward 拉到本地。
> 提交作者时区为 `-0500`（lanmanc）和 `-0800`（Aparna），下表同时写北京时间。

| 仓库 | Commit | 时间（作者时区 / 北京时间） | 作者 | Message |
| --- | --- | --- | --- | --- |
| backend | `bc3c9b4` | 11-03 19:28 `-0500` / 11-04 08:28 | lanmanc | Reserve independent stg2 directories for new Luma deliveries |
| 管理端 | `c40ea30` | 11-03 19:28 `-0500` / 11-04 08:28 | lanmanc | Show saved delivery folder names and stg2 numbering |
| 营销站 | `3d9e441` | 11-03 20:17 `-0500` / 11-04 09:17 | lanmanc | Unify robotics data workspace layout and package access |
| 营销站 | `21964e6` | 11-03 18:27 `-0800` / 11-04 10:27 | Aparna Rangamani | PRIS-410: update blog post urls |
| 营销站 | `1c8459b` | 11-03 22:01 `-0500` / 11-04 11:01 | lanmanc | Fix My Data layout and pagination and allow custom package names |

三条主线：

1. **Luma 订单交付换成独立的 `stg2-NNNNNN` 目录**（`bc3c9b4` + `c40ea30`）。新交付走新命名和新计数器，老的数字目录不动。
2. **My Data / Browse 工作区改版**（`3d9e441` + `1c8459b`）。SDK、包、历史挪到 My Data 侧栏的浮层，月度配额挪到 Account 页，分页改成数字页码，包名可自定义。
3. **博客链接改版**（`21964e6`）。文章 URL 从 `article.html?slug=x` 改成 `/x`。

---

## 一、Luma 交付目录改为 stg2（backend `bc3c9b4`，管理端 `c40ea30`）

### 1.1 业务目标

Bayley 那边的旧写入端继续往桶里写纯数字目录（如 `120350/`）。本后端新写的目录一律用 `stg2-000001/` 起的独立命名空间，两边互不干扰。老记录原样保留，包括失败后重试，也不改名、不重新交付。

### 1.2 数据库（手动执行 `20261103_order_delivery_stg2.sql`）

| 变更 | 说明 |
| --- | --- |
| `data_organizations.order_delivery_stg2_next_episode_id` | `BIGINT NOT NULL DEFAULT 1`，且 `> 0`。stg2 的独立计数器。旧列 `order_delivery_next_episode_id` 保留不动 |
| `data_order_delivery.directory_scheme` | `TEXT NOT NULL DEFAULT 'numeric'`，只允许 `numeric` / `stg2`。老行和旧版本生产者的插入都默认 `numeric` |
| 唯一索引 | 新增 `(bucket, prefix, directory_scheme, destination_episode_id)`；删除旧的 `(bucket, prefix, destination_episode_id)` 唯一约束。所以数字 `1` 和 `stg2-000001` 可以共存 |
| 不变的约束 | `UNIQUE(order_key, episode_key, bucket, prefix)` 不变，同一订单同一 Episode 同一目的地不会因为命名切换而交付两次 |

脚本可重复执行：不会重置计数器，也不会改已有交付记录。

### 1.3 后端逻辑

```text
入队（enqueue）
  seed = 组织的 order_delivery_stg2_next_episode_id
  maximum = 同 bucket+prefix 下 directory_scheme='stg2' 的 MAX(destination_episode_id)   ← 只看 stg2
  assigned = max(seed, maximum+1)
  INSERT ... directory_scheme='stg2', destination_episode_id=assigned
  UPDATE 组织 stg2 计数器 = 最后一个 assigned + 1
```

- `domain.directory_name(row)`：`stg2` → `stg2-{n:06d}`（超过 999999 不截断，如 `stg2-1000000`）；`numeric` → `str(n)`；其他值抛 `DeliveryError('directory_scheme')`。
- `object_prefix(row)`：`[prefix, directory_name(row)]` 拼成 `prefix/stg2-000001/`。
- `storage.inspect()`：只列 `<prefix>/stg2-` 开头的目录，数字目录、`stg2-bad`、嵌套目录都忽略。空命名空间时返回 `maximum_existing_id=None`、`suggested_next_episode_id=1`（以前是 `None`，要管理员手填）。
- `repository.episodes()`：每行新增 `destination_directory`（有交付记录才有），如 `120349` 或 `stg2-000001`。`destination_episode_id` 保留。
- `save_organization()`：种子号读写 stg2 计数器，不允许调小（409 `seed_conflict`）。
- 已有的 pending / processing / succeeded / failed 记录一律沿用原目录，包括带刷新规则的失败重试。
- 自动入队遇到同一订单、Episode、bucket、prefix 已有记录（不论新旧命名）都跳过。
- 手动重试沿用原记录，不会新建一个 stg2 目录。

### 1.4 Cloud Build 部署顺序（`cloudbuild.yaml`）

交付消费者（`deploy_order_delivery.sh`）现在排在 data-worker 生产者**之前**部署。原因：老的消费者不认识 stg2 目录；只要库里出现了 stg2 行，就不能回滚到 stg2 之前的消费者镜像。迁移 SQL 必须先手动执行。

### 1.5 管理端 UI（`OrderDeliveryPanel.js`）

| 位置 | 变化 |
| --- | --- |
| 组织块「Read highest ID from bucket」 | `directory_scheme==='stg2'` 时，提示显示 `Highest existing directory: stg2-103090`（补零 6 位）；`maximum_existing_id==null` 时显示 `No stg2 directories found. Suggested next ID: 1. Save to apply.` |
| 无建议值时 | 文案从 `No numeric directories found…` 改为 `No matching directories found. Enter the agreed starting ID before enabling.` |
| 组织块说明 | 新目录示例变为 `<bucket>/stg2-000001/cam_high.mp4`；加上 `Existing deliveries and retries keep their original directory.` |
| 订单块 Episode 表目录列 | 取 `destination_directory`，兜底 `destination_episode_id`，再兜底 `—` |

### 1.6 风险点

- 迁移没先跑就部署：新代码读不到 `order_delivery_stg2_next_episode_id`。
- 部署顺序被改：老消费者遇到 `stg2` 行会把目录当数字处理。
- 数字目录 `1/` 和 `stg2-000001/` 同桶共存，Bayley 数字目录不能被覆盖。
- 管理端和后端版本错配：旧管理端不显示 `destination_directory`，只显示数字；旧后端下新管理端的 `directory_scheme` 为空，会按数字文案显示。

### 1.7 测试用例

#### A. 数据库迁移

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| STG2-DB-001 | P0 | 迁移成功 | 在含老数据的库执行 `20261103_order_delivery_stg2.sql` | 两列都存在；`directory_scheme` 对老行是 `numeric`；组织 stg2 计数器为 1；旧计数器和老行不变 |
| STG2-DB-002 | P0 | 迁移可重复执行 | 在 stg2 已发过号（计数器为 2）后再执行一次 | 计数器仍为 2；已有交付行不变；不报错 |
| STG2-DB-003 | P0 | 数字 1 与 stg2 的 1 共存 | 老行 `numeric/1` 已存在，新入队一条 | 新行 `stg2/1` 插入成功，目录为 `1/` 与 `stg2-000001/` |
| STG2-DB-004 | P1 | 同 scheme 同号被拒 | 对同 bucket、prefix、scheme 再插入相同 `destination_episode_id` | 唯一索引报错 |
| STG2-DB-005 | P1 | 订单/Episode/目的地唯一性仍有效 | 对已交付过的 Episode，在同 bucket、prefix 再插入一行（任何 scheme） | 被 `(order_key, episode_key, bucket, prefix)` 约束拒绝 |
| STG2-DB-006 | P1 | 旧版本生产者兼容 | 用旧 INSERT（不带 `directory_scheme`）插入 | 成功，`directory_scheme='numeric'` |
| STG2-DB-007 | P2 | CHECK 约束 | 把 `directory_scheme` 设为 `abc`；把 stg2 计数器设为 0 | 都被拒绝 |

#### B. 号码分配与入队

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| STG2-ENQ-001 | P0 | stg2 从 1 开始，旧计数器不动 | 组织旧计数器为 120353，有 4 条老交付（succeeded、pending、processing、failed，号 120349–120352）；入队新 Episode | 新行目录 `stg2-000001/`；`organization.next_episode_id` 变 2；旧计数器仍 120353 |
| STG2-ENQ-002 | P0 | 老记录不重发 | 对上述 4 个老 Episode 自动入队、再手动入队 | 全部 `skipped`；库里共 5 行 |
| STG2-ENQ-003 | P0 | 多个 Episode 号连续 | 一次入队 12 个新 Episode | `destination_episode_id` 为 1–12 |
| STG2-ENQ-004 | P0 | 失败不回退号 | 入队 2 条，让第 1 条失败，再入队新 Episode | 新 Episode 号接在后面，不复用失败号 |
| STG2-ENQ-005 | P1 | 同桶不同组织不重叠 | 两个组织配同一 bucket/prefix，交替入队 | 各号不重叠（advisory lock 与唯一索引） |
| STG2-ENQ-006 | P1 | 种子号大于已有最大号 | 计数器设 100，桶里记录最大 stg2 号为 5 | 新号从 100 起 |
| STG2-ENQ-007 | P1 | 种子号小于已有最大号 | 计数器设 1，库里同目的地 stg2 最大号 50 | 新号从 51 起，不覆盖 |
| STG2-ENQ-008 | P1 | 不同目的地各自取最大值 | 订单覆盖到另一 bucket 或 prefix，已有 stg2 号在原目的地 | 最大值只统计目标 bucket+prefix |
| STG2-ENQ-009 | P1 | 保存时不允许调小 | 计数器 10，保存 `next_episode_id=5` | 409 `seed_conflict` |
| STG2-ENQ-010 | P1 | 保存时不填 | 保存 `next_episode_id` 为空 | 沿用当前 stg2 计数器 |
| STG2-ENQ-011 | P2 | 种子缺失 | 把组织 bucket 设为空后入队 | 报错，不入队（原用例改为清空 bucket 触发） |
| STG2-ENQ-012 | P2 | 失败重试沿用原目录且不耗号 | 老数字记录 `failed`，带 `refresh_failed` 入队 | 复用原记录和 `120350/`；stg2 计数器不变；已部分复制的老记录在刷新规则时被拒绝 |

#### C. 目录命名与存储

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| STG2-STO-001 | P0 | 命名格式 | 数字 `103081`、stg2 号 1、stg2 号 1000000（prefix=`deliveries`） | `103081`；`stg2-000001`；`deliveries/stg2-1000000/`（不截断） |
| STG2-STO-002 | P0 | 未知 scheme | `directory_scheme='unknown'` | `DeliveryError('directory_scheme')` |
| STG2-STO-003 | P0 | 读桶只看 stg2 | 桶里有 `stg2-000100`、`stg2-000099`、`120999`、`stg2-bad`、`misc`、`nested/stg2-999999` | `maximum_existing_id=100`，建议 101 |
| STG2-STO-004 | P0 | 读桶尊重 prefix | prefix=`deliveries`；桶根有 `stg2-999999/`，`deliveries/` 下有 `120999/` | 返回 `max=None`、建议 1；再放 `deliveries/stg2-000002/` 后建议 3 |
| STG2-STO-005 | P0 | 读桶为空命名空间 | 桶里没有任何 stg2 目录 | `max=None`、建议 1（而不是 None） |
| STG2-STO-006 | P0 | stg2 部分复制后重试 | 复制中途第 3 个文件失败，再重试；同时桶里有 `1/cam_high.mp4`（Bayley 数据） | 重试写入 5 个文件，全部在 `stg2-000001/`；`1/cam_high.mp4` 内容不变 |
| STG2-STO-007 | P0 | 冲突不覆盖 | `stg2-000001/cam_high.mp4` 已有无关内容 | 报 `unrelated` 错误，不写任何文件 |
| STG2-STO-008 | P1 | 读桶只读 | 读桶后不保存，刷新页面 | 计数器不变 |

#### D. 管理端 UI

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| STG2-UI-001 | P0 | Episode 表显示实际目录 | 订单里有一条 stg2 交付和一条老数字交付 | 分别显示 `stg2-000001` 和 `103083` |
| STG2-UI-002 | P0 | 重试沿用 | 勾选第 1 条点 `Retry 1 episode` | 调用 `runOrderDelivery(token, 'ORD-10', [2], false, destination)` |
| STG2-UI-003 | P0 | 读桶文案 | 桶里最大 stg2 号 103090 | 提示 `Highest existing directory: stg2-103090`；输入框为 103091；未调用保存 |
| STG2-UI-004 | P0 | 空 stg2 命名空间 | 读桶返回 `max=null`、建议 1 | 提示 `No stg2 directories found. Suggested next ID: 1`；输入框为 1；说明里出现 `<bucket>/stg2-000001/cam_high.mp4`；未保存 |
| STG2-UI-005 | P1 | 无建议值 | 读桶两个值都为 null | 提示 `No matching directories found. Enter the agreed starting ID…` |
| STG2-UI-006 | P1 | 目录列兜底 | 行没有 `destination_directory`，有 `destination_episode_id` | 显示数字；两者都没有则显示 `—` |
| STG2-UI-007 | P1 | 说明文案 | 打开组织块 | 说明含 `Existing deliveries and retries keep their original directory.`；`directory_scheme` 不是 stg2 时示例为 `<bucket>/<ID>/cam_high.mp4` |
| STG2-UI-008 | P2 | 汇总数不变 | 同一目的地同时有数字和 stg2 记录 | 订单块汇总小时数和计数包含两种命名 |

#### E. 部署与端到端（beta）

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| STG2-E2E-001 | P0 | 部署顺序 | 看 `cloudbuild.yaml` | `deploy_order_delivery.sh` 步骤在 data-worker 步骤之前，且只出现一次 |
| STG2-E2E-002 | P0 | 单 Episode 真实交付 | 迁移后，在 Luma 订单选一条已批准的 DERIVED_READY Episode，点 `Run / retry selected (1)` | 桶里出现 `stg2-000001/` 下 5 个文件；成功小时数增加该 Episode 时长；表里目录列为 `stg2-000001` |
| STG2-E2E-003 | P0 | Bayley 并行写入 | 同时让 Bayley 往同桶写数字目录 | 互不影响；Read highest ID 不受数字目录影响 |
| STG2-E2E-004 | P1 | 不导入历史 | 配置组织、读桶 | 不会为桶里已有对象创建交付记录 |
| STG2-E2E-005 | P1 | 无自动回扫 | 配置新组织 | 不扫描早于 `ORDER_DELIVERY_AUTO_AFTER` 的 Episode |

---

## 二、My Data / Browse 工作区改版（营销站 `3d9e441`、`1c8459b`）

### 2.1 变化概览

| 区域 | 变化 |
| --- | --- |
| Browse（`RoboticDataWorkspace.js`，净删约 690 行） | 删掉自带的 Browser / SDK / History 下载页签、API Key 管理、下载进度等状态。只保留 `Add to My Data`。加到 My Data 后显示 `N episodes ready in My Data` 和 `Open My Data to download`。原「API access」入口改为 `onOpenMyData([], 'sdk')`，直接打开 My Data 的 SDK 面板。侧栏底部新增账号入口 `SidebarAccount` |
| My Data 工作区（`MyDataWorkspace.js`） | 去掉原来顶部「SDK download」按钮和内嵌面板，改成按钮 `Create package`。侧栏的 quota 卡片删除，替换为 `MyDataSdkDownloads`（Downloads & access）和 `SidebarAccount`。分类列表加 `role="region"`、可聚焦 |
| 新组件 `MyDataSdkDownloads.js`（重写） | 侧栏三个入口 SDK / Packages / History，点开后是浮层（`role="dialog"`）。支持点外面或按 Esc 关闭，焦点回到触发按钮 |
| 新组件 `myDataPackageSelection.mjs` | `collectPackageEpisodeIds` 翻完整个过滤结果的所有页，去掉 `QA_REJECTED` 和重复 ID |
| 新组件 `MonthlyUsage.tsx`（Account 页） | 月度配额卡：`已用 / 上限`、进度条、剩余数、重置时间（UTC）。下方三项统计显示 `—` 并说明暂不可用 |
| 页面布局 | 桌面端（≥761px）My Data 页高度固定 `100dvh`，侧栏和主区各自滚动；手机端仍是文档流 |
| 分页（`1c8459b`） | 原来 `Page X of Y` 改成最多 5 个页码按钮的窗口，当前页 `aria-current="page"`，窗口随当前页滑动，尾部对齐 |
| 包名（`1c8459b`） | Create 面板新增可选 `Package name (optional)`；留空沿用 `packageName`（当前任务名，或 `My Data`）；提交时 `trim()`；换 token 时清空 |

### 2.2 创建包的逻辑

```text
点击 Create package
  ├─ 有勾选 → selected_episode_ids = 勾选的 ID
  └─ 无勾选 → 按当前 task / robot / search / source 过滤，
              page_size=100、sort=episode_id asc，翻完所有页，
              排除 QA_REJECTED，去重
  ids 为空 → "No available episodes in this view. Rejected episodes cannot be packaged."
  POST /data/api-packages  {selected_episode_ids, name: 自定义名.trim() || packageName}
  返回缺 package_id → "Package creation could not be confirmed…"，不显示成功
  成功 → 切到 "Your packages" 页签，提示 "Package created · N episodes"，触发 onMyDataChanged
```

创建中按钮禁用，二次点击不会重复提交；换 `gatewayToken` 会取消进行中的创建，并清空包列表、历史、包名。

### 2.3 测试用例

#### F. My Data 侧栏与面板

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| MD-PNL-001 | P0 | 面板默认关闭且不请求 | 进入 My Data | 没有 `[role=dialog]`；没有 packages / history 请求 |
| MD-PNL-002 | P0 | SDK 面板三步 | 点侧栏 SDK | 三段代码：`pip install prismax`、`PRISMAX_DOWNLOAD_API_KEY="pxa_…"`、`prismax download pkg_your_package_id --output …`；未选包时提示 `Select or create a package…` |
| MD-PNL-003 | P0 | 选包后命令更新 | 在 Package 下拉选已有包 | 第三段命令里换成真实 `pkg_xxx` |
| MD-PNL-004 | P0 | Packages 页签 | 点 Packages | 有 Create 和 `Your packages (N)` 两个页签；方向键、Home、End 可切换 |
| MD-PNL-005 | P0 | Use 按钮 | 在 Your packages 里点某包的 Use | 切到 SDK 面板，命令里为该包 ID |
| MD-PNL-006 | P1 | 关闭 | 点 ×、点面板外、按 Esc | 面板都关闭；× 和 Esc 后焦点回到触发按钮；面板内点击不关闭 |
| MD-PNL-007 | P1 | 定位与遮挡 | 在窗口缩放、滚动时打开面板 | 浮层贴在侧栏右侧；不被播放器、表头遮挡；不超出窗口 |
| MD-PNL-008 | P1 | History | 点 History | 显示 `Download requests`、`Ready downloads` 真实合计；条目类型为 SDK / Browser / Manifest download；分页请求带 `page=2`；到末页下一页禁用 |
| MD-PNL-008b | P1 | History 记录不足一页 | 账号下历史记录少于 25 条 | `Page 1` 仍显示；`Previous` 和 `Next` 都禁用 |
| MD-PNL-009 | P1 | History 详情 | 展开一条 | 显示 `Download #id`、包 ID、错误信息（如有） |
| MD-PNL-010 | P1 | 加载失败 | 让 `/data/api-packages` 返回错误 | 面板内 `role=alert` 显示错误和 Refresh；点 Refresh 重新请求；会话过期时触发 `onSessionExpired` |
| MD-PNL-011 | P2 | SDK 里 Find your API key | 点链接 | 面板关闭并跳到 Account 页 |
| MD-PNL-012 | P2 | GitHub 链接 | 看 SDK 面板底部 | 新窗口打开，`rel=noopener noreferrer` |

#### G. 创建包

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| MD-PKG-001 | P0 | 顶部按钮 | 点 `Create package` | 打开 Packages 面板并停在 Create 页签（即使上次停在 Your packages） |
| MD-PKG-002 | P0 | 勾选创建 | 勾选 2 条（11、12），点创建 | 按钮 `Create package (2 selected)`；POST 带 Bearer token，body `selected_episode_ids=[11,12]`；跳到 Your packages，新包在首位；`onMyDataChanged` 调一次 |
| MD-PKG-003 | P0 | 未勾选创建整个范围 | 在含 247 条的任务下直接点创建 | 按钮 `Create package (247 in current task)`；点击后立即禁用；只发一次 POST，ID 为所有页的合集 |
| MD-PKG-004 | P0 | 排除被拒绝和去重 | 范围内有 `QA_REJECTED` 和重复 ID | POST 里没有被拒绝的，ID 不重复 |
| MD-PKG-005 | P0 | 自定义包名 | 在 Package name 输入 `  My Test Pack  ` 后创建 | 请求 `name` 为 `My Test Pack`（去空格）；列表里显示该名字 |
| MD-PKG-006 | P0 | 留空包名 | 不填名字创建 | `name` 为当前任务名；未选任务时为 `My Data`；输入框占位符就是这个默认名 |
| MD-PKG-007 | P1 | 只有空格 | 包名只输入空格 | 视为空，使用默认名 |
| MD-PKG-008 | P1 | 创建中输入框 | 创建过程中 | 包名输入框和按钮禁用 |
| MD-PKG-009 | P1 | 换账号清空 | 输入包名后切换账号（token 变化） | 包名输入框清空；包列表、历史清空 |
| MD-PKG-010 | P0 | 范围为空 | 当前视图都是被拒绝的 | 按钮禁用或提示 `No available episodes in this view. Rejected episodes cannot be packaged.` |
| MD-PKG-011 | P0 | 后端报错 | 接口返回 `Researcher access required` | `role=alert` 显示；按钮恢复可点；Your packages 计数仍是 0；没有假包 |
| MD-PKG-012 | P0 | 成功响应异常 | 返回 success 但没有 `package_id` | 报 `could not be confirmed`；没有成功提示；没有假包 |
| MD-PKG-013 | P0 | 翻页失败 | 范围收集中第 2 页请求失败；或某页 data 为空但 has_next 为真 | 报错，不提交部分包 |
| MD-PKG-014 | P1 | 令牌刷新 | 创建进行中换成新 token | 旧请求被取消，按钮不卡死；之后用新 token（`Bearer refreshed`）重新提交一次 |
| MD-PKG-015 | P1 | 无订阅 | 无个人订阅的用户创建 | 按后端返回提示；不影响公司订单数据访问 |
| MD-PKG-016 | P2 | 超长包名 / 特殊字符 | 输入 200 字符、emoji、`<script>` | 不破坏页面；以文本显示；后端校验的错误能原样显示 |

#### H. My Data Episode 列表分页

> 位置：My Data 页面主区、Episode 表格底部的分页（`‹ 1 2 3 4 5 ›` 页码按钮，后面是 `41–50 of 12530` 这样的范围文案）。请求的是 `/data/my-data/episodes`。
> 不是侧栏 History 浮层里的 `Previous / Page N / Next`（每页固定 25 条，见 MD-PNL-008）。

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| MD-PAG-001 | P0 | 初始窗口 | 12530 条数据首页 | 页码 `1 2 3 4 5`，当前页 1 高亮，`aria-current=page` |
| MD-PAG-002 | P0 | 跳页 | 点 `Go to page 5` | 只发一次 `page=5` 请求；窗口变 `3 4 5 6 7`；范围文案 `41–50 of 12530`（页大小 10） |
| MD-PAG-003 | P0 | 上下页 | 点 ‹ / › | 第 1 页 ‹ 禁用；末页 › 禁用 |
| MD-PAG-004 | P1 | 末尾窗口 | 跳到最后一页 | 窗口为最后 5 页，不出现超过总页数的页码 |
| MD-PAG-005 | P1 | 总页数少于 5 | 过滤后只有 2 页 | 只显示 `1 2`；0 条时显示 `1`，范围 `0–0 of 0` |
| MD-PAG-006 | P1 | 缓存页不请求 | 返回已访问过的页 | 不再发请求（沿用原行为） |
| MD-PAG-007 | P1 | 排序、任务、页大小变化 | 在后面几页切换排序、任务或页大小 | 只请求第 1 页，页码窗口回到 `1…` |
| MD-PAG-008 | P2 | 键盘与读屏 | Tab 到分页 | 容器有 `Episode pagination` 导航标签，每个按钮有 `Go to page N` |

#### I. 布局与账号

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| MD-LAY-001 | P0 | 桌面端不整页滚动 | 宽度 ≥761px，My Data 页 | 页面高度固定在视口；侧栏和主表格各自滚动；页面本身无滚动条 |
| MD-LAY-002 | P0 | 手机端 | 宽度 ≤760px | 恢复文档流，可整页滚动；预览区高度自适应 |
| MD-LAY-003 | P1 | 分类列表滚动 | 任务分类很多 | 列表内部滚动，可用键盘聚焦（有焦点环），滚动条可见 |
| MD-LAY-004 | P1 | 浮层层级 | 打开面板后同时有播放器预览 | 浮层在播放器和表头之上 |
| MD-LAY-005 | P1 | 侧栏账号入口 | 登录后看 My Data、Browse 侧栏底部 | 显示邮箱和头像；点击进入 Account；未登录显示 `Sign in to PrismaX` |
| MD-LAY-006 | P1 | 旧 quota 卡片已移除 | 看 My Data 侧栏 | 没有 `Monthly quota` 卡片 |

#### J. Account 页月度用量（`MonthlyUsage`）

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| ACC-USE-001 | P0 | 有限额订阅 | 有个人订阅、已用 120、上限 500 | 标题 `Monthly quota · <Plan> subscription`；`120 / 500`；进度条 24%；`380 new episodes remaining this month` |
| ACC-USE-002 | P0 | 无限量 | `unlimited_episode_download=true` 或上限为 null | 显示 `Unlimited`；进度条为 0 宽；文案 `Unlimited new episodes on your plan` |
| ACC-USE-003 | P0 | 无订阅 | 没有有效订阅 | 显示 `No active personal data subscription`，`— / —`，进度条 `aria-valuetext` 为 `No active personal subscription` |
| ACC-USE-004 | P1 | 重置时间 | `quota_period_end` 有效 | `Resets <日期> · HH:MM UTC · in N days`；时间已过显示 `due now`；日期无效则不显示该行 |
| ACC-USE-005 | P1 | 超额 | 已用大于上限 | 进度条封顶 100%；剩余为 0 |
| ACC-USE-006 | P1 | 加载失败 | 接口失败 | `role=alert` 显示错误和 Retry；点 Retry 重新请求 |
| ACC-USE-007 | P1 | 订阅变化刷新 | 订阅 `paid_through_at` 变化（如刚订阅成功） | 自动重新拉取 |
| ACC-USE-008 | P2 | 统计占位 | 看卡片下半 | `Episodes downloaded`、`Hours of data`、`Data transferred` 显示 `—` 并带 `not available` 标签；说明 `…not available yet.` |
| ACC-USE-009 | P2 | 公司订单说明 | 看卡片 | 有 `Your organization's Order episodes don't count against this quota.` |

#### K. Browse 联动与回归

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| BRW-001 | P0 | Add to My Data | 在 Browse 选若干 Episode 点 `Add to My Data` | 按钮显示 `Adding...`；成功后提示 `N episodes ready in My Data`，`X newly added · Y already there` |
| BRW-002 | P0 | 去 My Data 下载 | 点 `Open My Data to download` | 跳到 My Data 并选中这些 Episode，来源筛选被清掉，URL 去掉 `source`、`task_id` |
| BRW-003 | P0 | API access 入口 | 在 Browse 点 API access 入口 | 跳到 My Data 并直接打开 SDK 面板；选中集合为空 |
| BRW-004 | P0 | 配额 | 配额充足、不足、不可用三种 | 充足时显示 `N of M episodes remaining on your plan` 或 `Unlimited…`；不足时有提示且禁用添加；不可用时禁用添加 |
| BRW-005 | P1 | Browse 不再有下载页签 | 看 Browse 右侧 | 没有 Browser / SDK / History 下载页签和 API Key 管理区 |
| BRW-006 | P1 | 回到 My Data 刷新 | 从 Browse 返回时 My Data 已挂载 | 以重置后的筛选拉最新数据，不先发旧筛选请求 |
| BRW-007 | P1 | 无 My Data 权限 | 无权限用户 | 不渲染 My Data 工作区；Browse 的入口行为不变 |
| BRW-008 | P2 | 浏览器下载上限提示 | 勾选超过直接下载上限 | 原有 `Select at most N episodes for one browser download.` 提示仍在 |
| BRW-009 | P2 | 旧下载入口移除后的残留 | 全局搜 `Browser download`、`Download history`、`API key` 文案 | 在 Browse 下不再出现；`SubscriberApiKeys` 仍在 Account 页可用 |

---

## 三、博客链接改版（营销站 `21964e6`，PRIS-410）

| 文件 | 变化 |
| --- | --- |
| `lib/latestPosts.mjs` | 卡片 `href` 从 `${BLOG_ORIGIN}/article.html?slug=${slug}` 变为 `${BLOG_ORIGIN}/${encodeURIComponent(slug)}` |
| `universityResearchContent.ts` | UPenn 条目从 `/blog/article.html?slug=prismax-upenn-grasp-research-community` 改为 `/blog/prismax-upenn-grasp-research-community` |
| `tests/blogDeployment.test.mjs`、`tests/latestPosts.test.mjs` | 期望值同步改为 `/blog/example`、`${BLOG_ORIGIN}/a-post` |

这个提交只改链接格式，需要博客站（`prismax-blog-rp`）确实能响应 `/<slug>` 路径，否则首页和大学研究页的卡片会 404。

### 测试用例

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| BLOG-001 | P0 | 首页最新文章链接 | 在营销站首页点各篇文章卡片 | 链接形如 `<BLOG_ORIGIN>/<slug>`，能打开文章，不 404 |
| BLOG-002 | P0 | UPenn 条目 | 打开大学研究页，点 `prismax-upenn-grasp-research-community` 卡片 | 跳到 `/blog/prismax-upenn-grasp-research-community`，文章正常显示 |
| BLOG-003 | P0 | 路径直开 | 在 beta 和生产环境直接访问 `/blog/<slug>` | 返回文章页（博客站有对应路由或重写规则） |
| BLOG-004 | P1 | 旧链接兼容 | 访问旧的 `/blog/article.html?slug=<slug>` | 仍能打开，或跳到新地址（外部分享过的旧链接不能失效） |
| BLOG-005 | P1 | slug 编码 | slug 含空格、`&`、中文 | 链接里被 `encodeURIComponent` 编码，打开后正确 |
| BLOG-006 | P2 | 单元测试 | 运行 `tests/latestPosts.test.mjs`、`tests/blogDeployment.test.mjs` | 全部通过 |

---

## 四、自动化测试情况

| 仓库 | 已有或新增测试 | 本次拉取后是否已运行 |
| --- | --- | --- |
| backend | `order_delivery/tests/test_repository.py`（新增 3 个：stg2 从 1 开始并保持旧交付、旧记录重试和刷新规则保持数字目录、数字 1 与 stg2 的 1 共存且迁移不重置）；`test_storage.py`（新增 4 个：stg2 部分重试、冲突拒绝、读桶尊重父目录和空命名空间、命名格式） | 未运行（需要测试库） |
| 管理端 | `OrderDeliveryPanel.test.js`（新增 2 个：显示 stg2 目录并保持旧目录、空 stg2 命名空间建议 1；改 1 个：读桶文案） | 未运行 |
| 营销站 | `myDataSdkDownloads.test.mjs`（重写，覆盖 MD-PNL、MD-PKG 的大部分用例）、`myDataRequests.test.mjs`（新增数字分页用例） | 未运行 |

上面表格中没有自动化覆盖、需要手测的：ACC-USE 全部、MD-LAY 全部、BRW 全部、BLOG-001 到 BLOG-005、STG2-E2E 全部，以及 MD-PKG-005 到 MD-PKG-007 的包名边界。

## 五、建议的测试顺序

1. beta 库先执行 `20261103_order_delivery_stg2.sql` 两次，核对 STG2-DB-001、STG2-DB-002。
2. 部署后端，确认 `cloudbuild.yaml` 里消费者先于生产者（STG2-E2E-001）。
3. 在 Luma 订单做单 Episode 交付（STG2-E2E-002），再核对管理端目录列和读桶文案（STG2-UI）。
4. 营销站按 F、G、H、I、J、K 的顺序过一遍，P0 优先。
5. 最后验证博客链接（BLOG-001 到 BLOG-004）。
