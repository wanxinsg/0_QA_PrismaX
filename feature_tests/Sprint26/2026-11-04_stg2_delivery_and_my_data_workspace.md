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

---

<div style="color:#0b57d0">

## 六、11-05 追加：整个 Job 交付、My Data 整任务选择、组织 SDK Key

> 以下内容为本次追加，全部用蓝色字体标注。分析依据是各提交的代码和测试 diff，没有在环境里实际运行，用例的预期结果需要在 beta 上验证。
> 日期按美东时间（EST，UTC-5）划分。三个仓库均在各自 `origin/testing`。

| 仓库 | Commit | 时间（EST / 北京时间） | 作者 | Message |
| --- | --- | --- | --- | --- |
| backend | `849aa2d` | 11-04 19:28 / 11-05 08:28 | lanmanc | Queue entire linked jobs for resumable order delivery |
| 管理端 | `9ca3d03` | 11-04 19:28 / 11-05 08:28 | lanmanc | Select one whole job for order delivery across all pages |
| backend | `b7e85b3` | 11-05 01:44 / 11-05 14:44 | lanmanc | Retry failed episodes with saved snapshots in whole-job delivery |
| 管理端 | `8410e6b` | 11-05 01:44 / 11-05 14:44 | lanmanc | Clarify that whole-job delivery includes failed episode retries |
| 营销站 | `3968a39` | 11-05 12:45 / 11-06 01:45 | lanmanc | Enable organization SDK keys and select entire My Data tasks |
| backend | `d9f96c0` | 11-05 17:41 / 11-06 06:41 | lanmanc | Add compact My Data episode selection endpoint |
| 营销站 | `ef987d6` | 11-05 17:41 / 11-06 06:41 | lanmanc | Speed up task selection with compact episode IDs |

三条主线：

1. **整个 Job 交付**（`849aa2d` + `9ca3d03` + `b7e85b3` + `8410e6b`）。管理员在订单交付面板选一个 Job，一次提交，后端分批把整个 Job 的 Episode 排进交付队列，并对失败的 Episode 用原来的规则和目录重试。
2. **My Data 整任务选择**（`3968a39` + `d9f96c0` + `ef987d6`）。「Select task」勾选框一次拿到整个任务的所有 Episode ID。先是前端翻页收集，后来换成后端的精简接口 `/data/my-data/episode-selection`。
3. **组织 SDK Key**（`3968a39`）。组织成员不需要个人订阅就能在 Account 页创建下载 Key。

---

### 6.1 整个 Job 交付

#### 6.1.1 业务目标

以前管理员只能在 Episode 表里勾选当前页的 Episode 再点 `Run / retry selected`，一个 Job 有几百上千条时要翻页多次勾选，漏选、重复都很难发现。现在改成：选一个 Job，点 `Run selected job`，后端负责找出这个 Job 的所有 Episode 并分批入队。

#### 6.1.2 数据库（手动执行 `20261104_order_delivery_job_runs.sql`）

| 项 | 说明 |
| --- | --- |
| 新表 `data_order_delivery_job_runs` | 一行代表一次「整个 Job」提交。字段：`order_id`（外键，随订单级联删除）、`job_id`、`admin_id`、`bucket`、`prefix`、`last_episode_id`（游标，默认 0）、`max_episode_id`（提交时的高水位）、`status`（`preparing` / `finished` / `stopped`）、`queued` / `skipped` / `blocked` 计数、`reason`、`created_at`、`updated_at` |
| 唯一索引 | `(order_id, job_id) WHERE status='preparing'`：同一订单同一 Job 同时只能有一个准备中的 run |
| 工作队列索引 | `(updated_at, id) WHERE status='preparing'`，用来按最久未处理取 run |
| 历史索引 | `(order_id, job_id, id DESC)`，取某个 Job 最近一次 run |
| 迁移性质 | 只建空表，不选任何 Job，不扫描历史，不写桶。可重复执行（`IF NOT EXISTS`）。必须先于 worker 和管理端部署 |

#### 6.1.3 接口

| 接口 | 说明 |
| --- | --- |
| `POST /api/admin/orders/<order_ref>/order_delivery/job-runs`（用户管理服务） | 需要管理员；返回 202；转发到 worker 的 `/internal/orders/<id>/job-runs`；管理员 ID 取自认证身份，不信任请求头里的 `X-Order-Delivery-Admin-ID` |
| `POST /internal/orders/<id>/job-runs`（delivery worker） | body：`{job_id, target:{bucket, prefix}}`；调用 `start_job_run`；返回 202；**不做任何内联派发** |
| `GET .../order_delivery/episodes?job_id=` | 新增 `job_id` 过滤，只返回属于该 Job 的 Episode；Job 不属于该订单返回 409 `job_not_linked`；`job_id` 非法返回 400 |
| `GET .../order_delivery`（summary） | 新增 `jobs` 数组：订单下未删除的 Job（按 `job_id` 倒序），每个 Job 附带当前目的地下最近一次 run 的 `run_id`、`status`、`queued`、`skipped`、`blocked`、`reason`；没有 run 时这些为空 |
| `POST /dispatch`（已有的定时任务） | 现在先做 Job 准备，再派发普通待交付记录 |

#### 6.1.4 提交逻辑（`start_job_run`）

1. 设置 `lock_timeout=3s`、`statement_timeout=12s`，被锁住时快速失败，不让管理员请求卡住。
2. `_check_job_target` 依次检查，任何一项不满足都抛 409：
   - 订单行加锁（`FOR NO KEY UPDATE`）；Job 仍然链接在这个订单上且未删除，否则 `job_not_linked`；
   - 组织的 `order_delivery` 处于启用状态，否则 `disabled`（`Delivery is paused for this Organization.`）；
   - 订单状态是 `production` 或 `delivering`，否则 `ineligible`；
   - 提交的目的地等于订单当前目的地（订单覆盖值优先，否则取组织默认），否则 `destination_changed`。
3. 如果这个订单、这个 Job 已有 `preparing` 的 run：目的地相同就直接返回已有 `run_id`（`existing: true`）；目的地不同返回 409 `job_busy`。
4. 否则插入新 run，`max_episode_id` 取 `data_episodes` 全表当前最大 Episode ID。这是一个高水位，不扫描、不统计 Job 成员，所以大 Job 也能很快返回。
5. 写订单历史 `job_requested`（含 `job_id`、`run_id`、目的地）。

#### 6.1.5 分批准备逻辑（`prepare_job_batch`，由 `/dispatch` 驱动）

1. 取 `status='preparing'` 且最久没更新的一个 run（`FOR UPDATE SKIP LOCKED`），多个 dispatcher 同时跑不会抢同一个 run。
2. 重新执行 `_check_job_target`。每批都重新检查，所以 Job 被解除链接、订单状态变化、组织暂停、目的地变化，都会在下一批生效。
3. 取最多 100 个 Episode：属于这个 Job 的上传、`episode_id > last_episode_id`、`episode_id <= max_episode_id`、`created_at <= run.created_at`，按 `episode_id` 升序。所以**提交之后新上传的 Episode 不在本次 run 里**。
4. 调 `_reserve` 入队，同一个事务里更新游标 `last_episode_id`、累加计数、更新状态：满 100 条且还没到 `max_episode_id` 则继续 `preparing`，否则 `finished`。**游标和预订同事务提交**，中途失败一起回滚。
5. 准备过程抛出 `DeliveryError`（Job 解除链接、目的地变化等）：该 run 变为 `stopped`，写入 `reason`，不会把还没处理的 Episode 重定向到别处，已入队的保持原目的地。
6. 其他异常：整批回滚，游标不动，下一轮重试。
7. `/dispatch` 每次最多准备 5 批或 5 秒；准备抛异常只记日志，**仍然继续派发普通待交付记录**，不会饿死已有交付。

「Preparation complete」只代表入队完成，**不代表已复制**。复制小时数和成功数仍然以已验证的文件为准。

#### 6.1.6 每个 Episode 的处理规则（`_reserve`，Job 模式）

| 情况 | 结果 |
| --- | --- |
| Episode 不属于这个订单或这个 Job | `blocked`（`Episode is not associated with this Order.`） |
| Episode 有 `blocked_reason`（如 `QA_REJECTED`、未 `DERIVED_READY`） | `blocked`；即使它已有失败记录，也保持 `failed`，不重试 |
| 目标目的地已有记录且状态为 `pending` / `processing` / `succeeded` | `skipped`，不改任何字段（包括租约） |
| 目标目的地已有记录且状态为 `failed`（`b7e85b3` 新增） | **重试**：同一行改回 `pending`，`attempts=0`，清错误信息；`config`、`source`、`files`（含 `copy_started` 和已复制证据）、目录号和目录命名方案全部保持原样。Job 模式从不刷新规则，所以不会触发 `immutable_copy` |
| 没有记录 | 新建，分配 stg2 目录号，规则同普通入队（含每个上传者的 `source_profile` 映射） |
| 目的地是历史目的地且没有记录 | 409 `destination_changed` |
| 老的数字目录失败记录 | 重试后仍然写原来的数字目录（如 `120350/`） |

另外：Job 模式不再逐批写 `requested` 历史；每个 Episode 在同一次 run 里最多处理一次，所以失败重试后再次失败，不会被同一个 run 再入队（不会死循环）。需要换成最新的组织规则时，仍然要用单个 Episode 的 `Use latest Organization settings` 重试。

#### 6.1.7 管理端 UI（`OrderDeliveryPanel.js`）

| 位置 | 变化 |
| --- | --- |
| `Delivery selection` 下拉 | 选项为 `Individual episodes` 和 `JOB-<id> · <名字>`。只在查看当前目的地时出现（查看 Previous 目的地时隐藏），且订单有 Job 才显示 |
| 选中某个 Job | 请求 Episode 列表时带 `job_id`；隐藏勾选列（含「选择本页」复选框）、`Delivery status` 和 `Task` 筛选、`Retry rules`；显示 `Entire JOB-<id>` 和说明：`All eligible, not queued or failed episodes across every page. Failed episodes retry with their saved rules and directory.`；列表仍按 50 条分页，仅用于查看 |
| `Run selected job` 按钮 | 禁用条件：处理中、组织已暂停、没有该 Job 的 summary、该 Job 的 run 正在 `preparing`、当前目的地没有 bucket、正在编辑目的地。点击调用 `runOrderDeliveryJob(token, orderId, jobId, 当前目的地)`，**不带任何 Episode ID** |
| 提交后提示 | `JOB-48: accepted for background processing. You can close this page.`；如果已有准备中的 run 则是 `JOB-48: already preparing. You can close this page.` |
| 进度行（`role=status`） | `Preparing delivery` / `Preparation stopped` / `Preparation complete` + ` · N queued · N previously submitted · N ineligible`，有 `reason` 时追加原因 |
| 自动刷新 | 存在 `preparing` 的 Job，或有 pending / processing 的交付，每 10 秒刷新一次 |
| 状态重置 | 切换 Job 或切换目的地：清空页码、状态筛选、任务筛选、勾选和提示 |
| 空表 | `No episodes match these filters.` 的列数在 Job 视图为 4 列（没有勾选列） |

#### 6.1.8 风险点

- 迁移没先跑就部署：summary 查 `data_order_delivery_job_runs` 会报错，整个交付面板打不开。
- `/dispatch` 的定时任务被停用：run 会一直停在 `preparing`，不会有任何 Episode 入队。
- 大 Job 要等多轮 dispatch 才能全部入队，页面上看到 `queued` 数字逐步增加是正常的。
- 提交后新上传的 Episode 不在本次 run 里，需要再提交一次（已处理的会被跳过）。
- 订单的目的地被改后，准备中的 run 会 `stopped`，已入队的不会被改写目的地。
- Job 模式重试 failed 不刷新规则；改了上传者映射后想让旧失败记录用新规则，必须单个 Episode 手动选 `Use latest Organization settings`。
- 版本错配：新管理端遇到旧后端（summary 没有 `jobs`）不会显示下拉；旧管理端遇到新后端则看不到整 Job 功能，不影响原有流程。

#### 6.1.9 测试用例

##### L. 数据库迁移

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| JOB-DB-001 | P0 | 迁移成功 | 在已有数据的库执行 `20261104_order_delivery_job_runs.sql` | 表和 3 个索引存在；表为空；没有选中任何 Job；没有新增交付记录；桶里没有写入 |
| JOB-DB-002 | P0 | 迁移可重复执行 | 有一条 run 之后再执行一次 | 不报错；已有 run 不变 |
| JOB-DB-003 | P1 | 同订单同 Job 只能一个 preparing | 手工再插入一条同 `order_id`、`job_id`、`status='preparing'` | 唯一索引报错；run 为 `finished` / `stopped` 后可以再插入 |
| JOB-DB-004 | P2 | 状态约束 | 把 `status` 设成 `abc` | 被 CHECK 拒绝 |
| JOB-DB-005 | P2 | 级联删除 | 删除订单 | 该订单的 run 一并删除 |

##### M. 提交接口

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| JOB-API-001 | P0 | 非管理员 | 用普通用户 token 调 `job-runs` | 403；没有转发到 worker |
| JOB-API-002 | P0 | 提交返回 202 且不内联派发 | 管理员提交 `{job_id:48, target}` | 返回 202 和 `run_id`；worker 没有调用 `prepare_job_batch` 或 dispatch |
| JOB-API-003 | P0 | 管理员身份取自认证 | 请求头里伪造 `X-Order-Delivery-Admin-ID: 999` | 转发和订单历史里的 `admin_id` 是认证用户，不是 999 |
| JOB-API-004 | P0 | 重复或并发提交 | 同一订单、Job、目的地并发提交 2 次 | 两个响应的 `run_id` 相同，一个 `existing:false`，一个 `existing:true`；表里只有 1 行 |
| JOB-API-005 | P0 | 另一个目的地仍在准备 | run 在 `preparing`，用不同 bucket 或 prefix 再提交同一个 Job | 409 `job_busy` |
| JOB-API-006 | P0 | Job 不属于订单 | 提交属于其他订单的 Job；提交已解除链接或已删除的 Job | 409 `job_not_linked`；不建 run |
| JOB-API-007 | P0 | 组织暂停或订单状态不对 | 组织 `enabled=false`；订单不在 `production` / `delivering` | 分别返回 409 `disabled`、`ineligible` |
| JOB-API-008 | P1 | 目的地与订单不一致 | 提交的 target 不是订单当前目的地（如界面停留时已被别人改了） | 409 `destination_changed`；不建 run |
| JOB-API-009 | P1 | 参数非法 | `job_id` 缺失、0、负数、非数字；target 没有 bucket | 400；不建 run |
| JOB-API-010 | P1 | 锁等待不卡死 | 让另一个事务长时间锁住订单或组织行后提交 | 约 3 秒内失败返回，不无限等待 |
| JOB-API-011 | P1 | 大 Job 提交速度 | 对成员数十万的 Job 提交 | 秒级返回（只取高水位，不扫描成员） |
| JOB-API-012 | P1 | 订单历史 | 提交成功后看订单历史 | 有 `job_requested`，含 `job_id`、`run_id`、`bucket`、`prefix` |

##### N. 分批准备与重试

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| JOB-RUN-001 | P0 | 一次覆盖整个 Job（跨页） | Job 有约 530 个 Episode：1 个 `QA_REJECTED`，1 个已 pending，1 个 failed，其余未入队；提交 | 所有可交付的 Episode 都有交付记录，`QA_REJECTED` 的没有；`queued + skipped + blocked` 等于 Job 的 Episode 总数；不依赖界面当前页 |
| JOB-RUN-002 | P0 | 分批与断点续跑 | 一次 `/dispatch` 后看 run；再反复或并发调用 `/dispatch` | 第一批后 `last_episode_id` 是第 100 个 Episode；多次、并发调用结果与顺序执行一致；没有 Episode 被预订两次；最终 `finished` |
| JOB-RUN-003 | P0 | 提交后新上传不包含 | 提交后再上传属于该 Job 的新 Episode，再让 run 跑完 | 新 Episode 没有交付记录；再提交一次后才会入队 |
| JOB-RUN-004 | P0 | 中断一致性 | 在预订完成、游标更新之前让 `_reserve` 之后抛异常 | 事务整体回滚：没有交付记录，`last_episode_id` 仍为 0；下一次 dispatch 正常处理完整的一批 |
| JOB-RUN-005 | P0 | 已处理的跳过 | 同 Job 里有 pending、processing、succeeded 的记录 | 全部 `skipped`；状态、`attempts`、租约都不变 |
| JOB-RUN-006 | P0 | failed 用原快照重试 | failed 记录带 `copy_started` 和已复制文件证据 | 同一行（`id` 不变）变 `pending`，`attempts=0`，错误信息清空；`config`、`source`、`files`、`destination_episode_id`、`directory_scheme` 与原来完全一致 |
| JOB-RUN-007 | P0 | 老数字目录的失败记录 | Bayley 老格式的 failed 记录（如 `120350`），提交所在 Job | 重试仍写 `120350/`，不新建 stg2 目录；stg2 计数器不增加 |
| JOB-RUN-008 | P0 | 不刷新规则 | 失败后改组织的上传者映射（如改为 `verlet_mp4`），再提交 Job | 旧失败记录的 `config.source_profile` 保持不变；Job 里新入队的 Episode 用新映射 |
| JOB-RUN-009 | P0 | 被拒绝的失败记录 | 失败记录对应的 Episode 之后被 QA 拒绝 | 保持 `failed`，计入 `blocked`，不重试 |
| JOB-RUN-010 | P0 | 同一次 run 不循环 | run 结束后让重试记录再失败，再触发 `prepare_job_batch` | 返回 False（没有可处理的 run）；记录保持 `failed`，没有被自动再入队 |
| JOB-RUN-011 | P0 | 目的地变化时停止 | 准备中修改订单或组织的目的地，再触发下一批 | run 变 `stopped`，`reason` 含 `Destination changed`；没有新入队；已入队的记录目的地不变 |
| JOB-RUN-012 | P0 | 其他停止条件 | 分别：Job 解除链接；订单改成不在 `production` / `delivering`；组织暂停 | run 变 `stopped`，`reason` 分别含 `no longer linked`、`Order must be in production or delivering`、`Delivery is paused`；没有新入队 |
| JOB-RUN-013 | P1 | 停止后重新提交 | `stopped` 之后恢复条件，再次提交 | 新建一个 run；summary 展示最近一次 run |
| JOB-RUN-014 | P1 | 目录号分配 | Job 里有多个新 Episode | 目录号从组织 stg2 计数器和桶内最大值中取较大者，连续递增；多个组织共用同一 bucket 并发时号不重叠 |
| JOB-RUN-015 | P1 | 历史记录 | Job 入队后看订单历史 | 只有 `job_requested`，没有逐批的 `requested` |
| JOB-RUN-016 | P1 | 只处理该 Job 的成员 | 订单里还有不属于该 Job 的 Episode、订单的额外 Episode | 这些 Episode 没有因本次 run 入队 |
| JOB-RUN-017 | P0 | 准备失败不影响普通交付 | `prepare_job_batch` 抛 `RuntimeError`，同时有 pending 记录 | `/dispatch` 仍返回 200，并派发 pending 记录；日志里有错误 |
| JOB-RUN-018 | P1 | dispatch 时间预算 | Job 很大时调用 `/dispatch` | 单次最多处理 5 批或 5 秒后就去派发 pending；下一轮继续 |
| JOB-RUN-019 | P1 | 多个 dispatcher | 两个 dispatcher 同时跑 | 不同 run 可以并行，同一个 run 不会被重复处理（`SKIP LOCKED`） |
| JOB-RUN-020 | P1 | 与单个 Episode 入队并发 | 同一订单上一边跑 Job，一边手动重试其中一个 Episode | 没有重复交付记录（`order_key, episode_key, bucket, prefix` 唯一），没有死锁 |

##### O. Episode 列表与 summary

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| JOB-LST-001 | P0 | 按 Job 过滤 | `episodes?job_id=48&limit=50` | `total` 等于 Job 成员数；返回的 Episode 都属于该 Job；状态包括 `not_queued`、`failed` 等 |
| JOB-LST-002 | P1 | Job 不属于订单 | 传其他订单的 `job_id` | 409 `job_not_linked` |
| JOB-LST-003 | P1 | 非法 `job_id` | `job_id=abc` 或 0 | 400 |
| JOB-LST-004 | P1 | summary 的 `jobs` | 订单有 2 个未删除、1 个已删除的 Job；其中一个有多次 run | 只列出未删除的 Job，按 `job_id` 倒序；有多次 run 的取最新一次；没有 run 的 `run_id` 为空；run 只按当前目的地匹配 |
| JOB-LST-005 | P2 | 与其他过滤组合 | `job_id` 同时带 `task_id` 或 `status` | 结果是交集 |

##### P. 管理端 UI

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| JOB-UI-001 | P0 | 下拉显示 | 打开有 Job 的订单；再打开没有 Job 的订单 | 前者显示 `Delivery selection`，选项为 `Individual episodes`、`JOB-48 · Lab`；后者不显示 |
| JOB-UI-002 | P0 | 选 Job 后的界面 | 选 `JOB-48` | 请求带 `job_id=48&limit=50`；没有勾选列和「选择本页」复选框；没有状态、任务筛选和 `Retry rules`；出现 `Entire JOB-48` 与说明文案（含 `Failed episodes retry with their saved rules and directory.`） |
| JOB-UI-003 | P0 | 提交 | 点 `Run selected job` | 调用 `runOrderDeliveryJob('token','ORD-10','48', 当前目的地)`；不调用 `runOrderDelivery`；提示 `JOB-48: accepted for background processing. You can close this page.` |
| JOB-UI-004 | P0 | 准备中状态 | summary 返回 `status:'preparing'`、`queued:98`、`skipped:1`、`blocked:1` | 显示 `Preparing delivery · 98 queued · 1 previously submitted · 1 ineligible`；按钮禁用；10 秒后自动刷新；变成 `finished` 后显示 `Preparation complete` 且按钮可用 |
| JOB-UI-005 | P1 | 已停止 | run 为 `stopped` 且有 `reason` | 显示 `Preparation stopped` 加原因 |
| JOB-UI-006 | P1 | 已在准备中 | 另一个管理员刚提交过同一 Job，你再点提交 | 提示 `JOB-48: already preparing. You can close this page.` |
| JOB-UI-007 | P1 | 按钮禁用条件 | 分别：组织 Paused；正在编辑目的地；目的地没有 bucket；选中的 Job 在 summary 里不存在 | `Run selected job` 都是禁用 |
| JOB-UI-008 | P1 | 切回 Individual episodes | 从 Job 视图切回 | 勾选列、筛选、`Retry rules` 恢复；选择、页码、提示都清空 |
| JOB-UI-009 | P1 | 切到 Previous 目的地 | 选 `Previous: <bucket>` | `Delivery selection` 下拉隐藏；Job 选择被清空；仍只允许重试 |
| JOB-UI-010 | P1 | Job 视图分页 | 总数大于 50 时点 `Next` / `Previous` | 只改变展示页；再提交时请求体里仍只有 `job_id` 和目的地，没有 Episode ID |
| JOB-UI-011 | P2 | 空结果 | Job 没有任何 Episode | 显示 `No episodes match these filters.`，单元格横跨 4 列，没有错位 |
| JOB-UI-012 | P2 | 单个重试仍可用 | Individual episodes 下选 failed 的 Episode，用 `Use latest Organization settings` 重试 | 原有行为不变（`copy_started` 之后仍被拒绝，提示 `immutable_copy`） |
| JOB-UI-013 | P2 | 旧后端兼容 | summary 里没有 `jobs` | 不显示下拉；其余功能正常；不报错 |

##### Q. 部署与端到端（beta）

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| JOB-E2E-001 | P0 | 部署顺序 | 先执行迁移 SQL，再部署 worker 和用户管理服务，最后部署管理端 | 交付面板能正常打开；`jobs` 为空数组或没有 run |
| JOB-E2E-002 | P0 | 小 Job 全流程 | 选一个 10 到 20 条的 Job 提交 | 页面进度从 `Preparing delivery` 变 `Preparation complete`；桶里出现对应的 `stg2-NNNNNN/` 目录；表里状态变 `succeeded`；成功小时数增加 |
| JOB-E2E-003 | P0 | 大 Job | 选 500 条以上的 Job 提交后关闭页面 | 后台继续分批入队；重新打开后 `queued` 数字在增长；最终总数与 Job 的可交付 Episode 数一致 |
| JOB-E2E-004 | P0 | 失败后整 Job 重试 | 造几条失败记录（如源文件缺失），修好后再提交同一 Job | 失败记录用原行、原目录重试；桶里不会多出新的目录号；成功后状态变 `succeeded` |
| JOB-E2E-005 | P1 | dispatch 定时任务 | 看 Cloud Scheduler 的 `/dispatch` 任务是启用状态 | 启用时 run 会推进；停用时 run 保持 `preparing`（用来确认依赖关系，测完要恢复） |
| JOB-E2E-006 | P1 | 与 Bayley 并行写入 | Job 交付期间 Bayley 仍往同桶写数字目录 | 互不影响（沿用 STG2-E2E-003） |

---

### 6.2 My Data 整任务选择（营销站 `3968a39`、`ef987d6`，backend `d9f96c0`）

#### 6.2.1 变化概览

| 阶段 | 做法 |
| --- | --- |
| `3968a39`（前端先上线） | 在 My Data 任务视图加 `Select task` 复选框；点击后按 `page_size=100` 翻页请求 `/data/my-data/episodes`，收集所有页的 Episode ID，并加入已选集合 |
| `d9f96c0`（backend） | 新增 `GET /data/my-data/episode-selection`，与 `/data/my-data/episodes` 是同一个视图函数，只是走精简分支 |
| `ef987d6`（前端换接口） | 全部改用 `episode-selection`，一次请求拿到整个任务的所有 ID。「没有勾选时点 Create package」用的也是这个函数，同样一次请求 |

#### 6.2.2 后端：`/data/my-data/episode-selection`

- 返回：`{"success": true, "data": {"sources": {"<source_id>": [episode_id, ...]}, "total_count": N}}`。`source_id` 是 `self`（个人来源）或订单编号（如 `ORD-23`）。
- 访问范围：复用列表接口的可访问 Episode CTE，没有放宽可见性；筛选条件也复用同一段 SQL（本次抽成常量 `_MY_DATA_EPISODE_FILTER_SQL`，列表接口也改成用它）：`task_id`、`robot`、`search`、`source_ids`。
- 额外条件：排除 `QA_REJECTED`。
- 只查 ID 和来源，不查总数分页、下载历史和展示字段。
- `total_count` 等于所有来源下 ID 数量之和。

#### 6.2.3 前端：`Select task` 逻辑（`MyDataWorkspace.js`）

1. 只有选了具体任务（`taskId` 有值）才显示复选框。复选框现在在标题最左边，只有图标，没有文字；`Selecting…` 用 `role=status` 单独显示在标题行。
2. 选择范围 `selectionScope` = `gatewayToken`、`taskId`、`robot`、`search`、`selectedSources`、`catalogRevision`。范围变了：取消进行中的请求，清除「整任务已选」的标记。
3. 点击（未全选时）：发一次请求 → 用 `readEpisodeSelection` 校验 → 把 ID 并入已选集合（去重）→ 记住每个 ID 的来源（`episodeSourceByIdRef`，用于判断能否下载）。请求返回时范围已变，结果丢弃。
4. `readEpisodeSelection` 的校验：`sources` 必须是对象（不能是数组）；`total_count` 必须是非负整数；每个 ID 必须是正整数；同一个 ID 不能出现在多个来源；ID 总数必须等于 `total_count`。不满足就抛错（`Could not load all episodes…` / `Invalid episode selection…` / `Incomplete episode selection…`），不改变已选内容。
5. 再次点击（已全选）：只移除这个任务的 ID，手动勾选的其他 Episode 保留。
6. 复选框在加载中、正在选择、任务下没有 Episode 时禁用。
7. 已选集合换成 `Set`（`useMemo`），页面勾选状态判断变成 O(1)，大量已选时不再卡顿。
8. `Download selected` 的禁用判断先看数量上限（`DIRECT_DOWNLOAD_MAX_EPISODES`），再看来源是否允许下载。
9. 手机宽度下 `.tableTitle` 不再整体隐藏，改成可换行。

#### 6.2.4 风险点

- 前端（`ef987d6`）依赖新接口：前端先于 backend `d9f96c0` 上线，会得到 404，`Select task` 和「无勾选创建包」都会失败。**backend 先部署**。
- 接口返回的 ID 数量可能很大（8 万以上），要关注响应体大小和耗时。
- 服务端排除 `QA_REJECTED` 的时机是请求时；在请求和创建包之间被拒绝的 Episode 由后端创建包接口再次校验。
- 个人来源和订单来源里的同一个 Episode：同一 ID 只出现一次（前端校验会拒绝重复）。

#### 6.2.5 测试用例

##### R. 后端接口

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| SEL-API-001 | P0 | 返回全部 ID | `GET /data/my-data/episode-selection?source_ids=ORD-23` | `total_count` 等于该来源下的全部 Episode 数；`sources['ORD-23']` 包含所有 ID，没有分页截断 |
| SEL-API-002 | P0 | 过滤与列表一致 | 加 `task_id`、`robot=Arm+A`、`search=Pick`；换两个有权限的用户（如 42、43） | 返回集合与 `/data/my-data/episodes` 用同样参数翻完所有页得到的集合一致 |
| SEL-API-003 | P0 | 无权限来源 | `source_ids` 填其他订单、空值；用没有任何订单的用户 | `total_count` 为 0；不泄漏其他订单的 ID |
| SEL-API-004 | P0 | 个人来源 | `source_ids=self` | 返回 `{'self': [...]}`，只含个人库里的 Episode |
| SEL-API-005 | P0 | 排除 `QA_REJECTED` | 把一个 Episode 标成 `QA_REJECTED` 后调用 | 总数少 1；该 ID 不在任何来源里 |
| SEL-API-006 | P0 | 不指定来源 | 不传 `source_ids` | `self` 和订单来源都返回；同一个 Episode 只在一个来源里出现（不重复） |
| SEL-API-007 | P0 | 未登录或无权限 | 不带 token | 与列表接口一致的 401 / 403 |
| SEL-API-008 | P1 | 列表接口回归 | `/data/my-data/episodes` 的分页、总数、排序、过滤 | 与改动前一致（过滤 SQL 抽成了共享常量） |
| SEL-API-009 | P1 | 大数据量 | 8 万以上的任务 | 响应在可接受时间内返回；响应体只有 ID，没有展示字段 |
| SEL-API-010 | P2 | 数据一致 | 检查任一响应 | `total_count` 等于各来源 ID 数之和；没有重复 ID |

##### S. 前端 `Select task`

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| SEL-UI-001 | P0 | 一次请求 | 选中任务后勾选 `Select entire task across all pages` | 只发 1 次 `/data/my-data/episode-selection`，参数含 `task_id`、`source_ids`（及 `robot`、`search`）；没有 `page_size=100` 的翻页请求；`Download selected (N)` 的 N 等于任务总数减去被拒绝的 |
| SEL-UI-002 | P0 | 排除被拒绝 | 任务里有 `QA_REJECTED` 的 Episode | 已选数量不含它；翻页后已选保持 |
| SEL-UI-003 | P0 | 取消勾选 | 先在别的任务手动勾选几条，再选整任务，再取消 | 只移除整任务的 ID，手动勾选的保留 |
| SEL-UI-004 | P0 | 范围变化 | 请求进行中切换任务、机器人、搜索词或来源 | 请求被取消；复选框回到未勾选；`Download selected` 显示 `(0)`；不会把旧范围的 ID 加进来 |
| SEL-UI-005 | P0 | 响应校验 | 构造异常响应：缺 `sources`、`sources` 是数组、`total_count` 与 ID 数不符、ID 为负数或非整数、同一 ID 出现在两个来源 | 提示错误；已选内容不变；复选框恢复可用，可以重试 |
| SEL-UI-006 | P0 | 接口失败 | 接口返回 403（`Task selection failed`）或 503 | 显示错误；已选内容不变；会话过期时走 `onSessionExpired` |
| SEL-UI-007 | P0 | 大任务 | 82586 条的任务 | 只发一次请求；不翻页；按钮显示 `82586`；页面不卡死 |
| SEL-UI-008 | P1 | 下载资格 | 整任务里同时有个人来源和订单来源的 Episode | 每个 ID 记住来源；来源不允许下载的不能下载；超过 `DIRECT_DOWNLOAD_MAX_EPISODES` 时 `Download selected` 禁用，并保留原有 `Browser download supports up to N episodes` 提示 |
| SEL-UI-009 | P1 | 创建包联动 | 没有勾选时点 `Create package` | 也只发 1 次 `episode-selection`（不再翻页）；POST 的 `selected_episode_ids` 是整个范围的 ID |
| SEL-UI-010 | P1 | 布局 | 看表格标题行 | 复选框在标题最左；`Selecting…` 显示在标题行；手机宽度（≤760px）标题行可换行，不再隐藏 |
| SEL-UI-011 | P1 | 无任务时 | 选 `All episodes` | 不显示 `Select task` |
| SEL-UI-012 | P1 | 禁用状态 | 列表加载中；正在选择；任务下 0 条 | 复选框禁用 |
| SEL-UI-013 | P2 | 与「选择本页」配合 | 整任务已选后，在表头取消本页；翻页勾选 | 勾选状态正确；大量已选时勾选和翻页不卡 |
| SEL-UI-014 | P2 | 与已选来源范围联动 | 来源筛选改成部分订单后再选整任务 | 只选这些来源下的 Episode |

---

### 6.3 组织 SDK Key（营销站 `3968a39`）

#### 6.3.1 变化

| 位置 | 变化 |
| --- | --- |
| `AccountPageClient.tsx` | 创建 Key 的条件从「有 `data_membership` 且计划不是 `discover` 且账单加载完」改成 `Boolean(organization) \|\| 个人 SDK 权限`。个人 SDK 权限指账单已加载，且计划是 `researcher` 或 `enterprise`。组织成员不再依赖个人订阅，账单接口失败也不影响组织成员 |
| 计划标签 | 有组织且没有个人 SDK 权限时显示 `Organization access`；否则显示计划名（如 `Researcher plan`）或 `No active plan` |
| 无权限提示 | `Organization access or an active Researcher or Enterprise membership is required to create a download key. Existing keys can still be revoked.` |
| SDK 面板 GitHub 链接 | 从 `prismax-ai/prismax-sdk` 改为 `https://github.com/PrismaXAI/sdk-vla-foundry` |

后端 `POST /data/api-keys` 本次没有改动，它本来就用 `_require_sdk_user`：有组织 SDK 访问或满足个人 SDK 计划才放行，否则 403。前端放宽后，两边条件要保持一致。组织来源的 Episode 是实时授权，不进入个人库，也不消耗个人月度配额（代码注释）。

#### 6.3.2 测试用例

##### T. Account 页创建 Key

| ID | 优先级 | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- | --- |
| ORG-KEY-001 | P0 | 组织 owner，无个人订阅 | 登录 owner 账号，打开 Account | `Create key` 可点；点击后弹出完整 `pxa_…` Key；计划标签 `Organization access` |
| ORG-KEY-002 | P0 | 组织成员（Discover） | 非 owner、个人计划 Discover | 同样可创建 |
| ORG-KEY-003 | P0 | 账单接口失败 | 让账单接口返回错误（组织 owner） | 仍可创建；不被账单错误挡住 |
| ORG-KEY-004 | P0 | 个人 Researcher / Enterprise | 无组织、有已付款订阅 | 可创建；标签为 `Researcher plan` / `Enterprise plan` |
| ORG-KEY-005 | P0 | 不允许的情形 | 个人 Discover；无组织无订阅；Researcher 但未付款 | `Create key` 禁用；显示上面的无权限提示 |
| ORG-KEY-006 | P0 | 前后端一致 | 上述每种用户真实调用 `POST /data/api-keys` | 允许的返回 201 和 Key；不允许的返回 403 |
| ORG-KEY-007 | P1 | 组织成员同时有个人 Researcher | 组织成员又订阅了 Researcher | 标签显示 `Researcher plan`，不显示 `Organization access` |
| ORG-KEY-008 | P1 | 吊销 | 没有创建权限的用户，名下有旧 Key | 仍可吊销 |
| ORG-KEY-009 | P1 | 组织接口失败 | 组织接口失败或用户不在任何组织 | 回退到个人订阅判断；不报错 |
| ORG-KEY-010 | P0 | SDK 实际下载 | 用组织成员创建的 Key 下载组织订单的 Package | 能下载；个人库和个人月度配额不增加 |
| ORG-KEY-011 | P1 | 组织权限被移除 | 用户被移出组织后用旧 Key 下载 | 组织来源的 Episode 不能再下载（实时授权） |
| ORG-KEY-012 | P2 | GitHub 链接 | 打开 My Data 的 SDK 面板 | 链接指向 `https://github.com/PrismaXAI/sdk-vla-foundry`，新窗口打开，`rel=noopener noreferrer` |

---

### 6.4 对前文已有用例的影响

| 前文用例 | 影响 |
| --- | --- |
| MD-PKG-003（未勾选创建整个范围） | 现在是一次 `/data/my-data/episode-selection` 请求，不再翻所有页；POST 的 ID 仍是整个范围，用例的预期里「只发一次 POST」不变，但要加上「只发一次 `episode-selection`，没有翻页请求」 |
| MD-PKG-004（排除被拒绝和去重） | 现在由后端排除 `QA_REJECTED`，前端再校验不重复 |
| MD-PKG-013（翻页失败） | 现在对应「`episode-selection` 请求失败，或响应校验失败」，不再有部分页失败的情形 |
| MD-PNL-012（GitHub 链接） | 目标地址改为 `https://github.com/PrismaXAI/sdk-vla-foundry` |
| STG2-UI-001、STG2-UI-002 | 管理端新增 `Delivery selection`；选择 `Individual episodes`（默认）时行为与原来一致 |
| 本文 第五节「建议的测试顺序」 | 见 6.6 |

### 6.5 自动化测试情况

| 仓库 | 已有或新增测试 | 覆盖的用例 | 是否已运行 |
| --- | --- | --- | --- |
| backend（`test_repository.py`） | 新增 `test_job_selection_across_pages_and_resumable_batches`（跨页、分批、并发提交、并发准备、提交后新上传不含、其他订单 Job 被拒）、`test_job_scope_changes_stop_without_redirecting`（目的地变化、Job 解除链接）、`test_job_crash_rolls_back_cursor_and_reservations_together`（中断回滚）、`test_job_retry_keeps_failed_snapshots_and_does_not_repeat_within_run`（快照重试、跳过、不循环）；迁移 SQL 执行两次 | JOB-DB-001/002、JOB-API-004/005、JOB-RUN-001 到 012、JOB-LST-001/004 | 未运行（需要 `ORDER_DELIVERY_TEST_DATABASE_URL` 指向本地测试库） |
| backend（`test_worker_api.py`） | 新增 2 个：提交返回 202 且不内联派发；准备失败不影响普通派发 | JOB-API-002、JOB-RUN-017 | 未运行 |
| backend（`test_order_delivery_routes.py`） | 非管理员用例增加 `job-runs`；新增「只接受一个 Job，管理员身份取自认证」 | JOB-API-001、JOB-API-003 | 未运行 |
| backend（`test_my_data_catalog_integration.py`） | 新增 2 个：精简接口返回全部 ID 且访问和过滤与列表一致；排除 `QA_REJECTED` 并去重来源 | SEL-API-001 到 006 | 未运行（需要集成测试库） |
| 管理端（`OrderDeliveryPanel.test.js`） | 新增 2 个：选 Job 覆盖所有页且不提交当前页 Episode ID；准备中的 Job 显示进度并禁用重复提交；并加了说明文案断言 | JOB-UI-001 到 004 | 未运行 |
| 营销站（`accountSdkAccess.test.mjs`） | 新增，7 个场景：组织 owner、组织成员 Discover、账单故障、个人 Researcher 可创建；个人 Discover、无组织无订阅、未付款 Researcher 不可创建 | ORG-KEY-001 到 005 | 未运行 |
| 营销站（`myDataRequests.test.mjs`） | 改 1 个（选整任务用一次精简请求）；新增 82586 条任务只发一次请求 | SEL-UI-001、002、004、007、010 | 未运行 |
| 营销站（`myDataSelectionResponse.test.mjs`） | 新增 2 个：保留来源；残缺或异常响应不会只选一部分 | SEL-UI-005 | 未运行 |

没有自动化覆盖、需要手测的：JOB-API-006 到 012 中的大部分边界、JOB-RUN-013 到 016、JOB-RUN-018 到 020、JOB-LST-002/003/005、JOB-UI-005 到 013、JOB-E2E 全部、SEL-API-007 到 010、SEL-UI-003、006、008、009、011 到 014、ORG-KEY-006 到 012。

### 6.6 建议的测试顺序

1. beta 库执行 `20261104_order_delivery_job_runs.sql` 两次（JOB-DB-001、002）。
2. 部署 backend（delivery worker、用户管理服务、数据管道），再部署管理端和营销站。**数据管道要先于营销站**（SEL 依赖新接口）。
3. 管理端：选一个小 Job 提交（JOB-E2E-002），核对进度、目录和状态；再测失败重试（JOB-E2E-004）。
4. 再用大 Job 验证分批和关页面（JOB-E2E-003），同时观察 `/dispatch` 日志。
5. 营销站：先 SEL-API，再 SEL-UI（特别是大任务和范围切换），顺手回归 MD-PKG-003、004、013。
6. 最后测 Account 页的组织 Key（ORG-KEY-001 到 006），并用生成的 Key 做一次 SDK 下载（ORG-KEY-010）。

</div>
