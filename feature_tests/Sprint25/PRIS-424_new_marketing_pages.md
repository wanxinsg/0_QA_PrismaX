# PRIS-424：新营销页（Robotics Data / About / Pricing）

> 分析日期：2026-12-03（UTC+8）  
> 仓库：`PrismaXAI/prismax-marketing-rp`，分支 `testing`（HEAD `782c8e9`）  
> 范围：`93fc1cf`（含）→ 最新  
> 本文只测最终态；中间 commit 用于理解演进，不要求逐步回测。

---

## 1. Commit 清单

| Commit | 日期 | 作者 | 说明 | 是否有效功能 |
| --- | --- | --- | --- | --- |
| `93fc1cf` | 2026-12-01 | Aparna Rangamani | 新增 Robotics Data hub + teleop / egocentric / umi 子页及大量组件/素材 | ✅ |
| `7acc6cb` | 2026-12-01 | Aparna Rangamani | 新增 About；组件迁入 `components/tailwind/*`；引入 scoped Tailwind | ✅ |
| `f7fedd8` | 2026-12-02 | Aparna Rangamani | 新增 Pricing；PlanPicker / SpecTable / Request Access 入口；Header/Footer「View plans」指向 `/pricing` | ✅ |
| `6547e2c` | 2026-12-02 | Aparna Rangamani | Misc：Header 常驻实色底、去掉顶栏 Pricing 链接、Footer View Plans→`/pricing`、Enterprise 首页文案 10K→5K、About 展示 Volt Capital、Events 预览卡定位、title 空格 | ✅ |
| `782c8e9` | 2026-12-02 | aparna-prismax | Merge PR #30 `PRIS-424-new-marketing-pages` | merge |

主线：

1. **Robotics Data 产品页族**（hub + 3 个 modality 子页）
2. **About 公司页**
3. **Pricing 订阅定价页** + 全站「View plans」改道
4. **Misc 视觉/文案/导航打磨**（含首页回归点）

---

## 2. 部署前置

| 项 | 说明 |
| --- | --- |
| 部署版本 | marketing FE ≥ `782c8e9`（含 PR #30） |
| 后端依赖 | Contact Sales：`POST /api/contact-sales`；Request Access：`POST /api/marketing/request-access`；Pricing 动态价/额度依赖既有 subscriptions API（失败时用静态 fallback） |
| 静态资源 | `/assets/robotics-data/**`、`/assets/about/**`、`/assets/pricing/**`；部分视频在 GCS `prismax-marketing-prod/marketing/videos/**`（需公网可达） |
| Sitemap | `/about`、`/robotics-data`、`/robotics-data/teleoperation`、`/robotics-data/egocentric`、`/robotics-data/umi`、`/pricing` 已入 `sitemap.ts` |
| 无库迁移 | 纯前端营销页 |

**已知文案差异（记录，不阻塞发版除非产品确认）：**  
首页 Plans Enterprise 为 **Up to 5,000 hours**（`6547e2c`）；Pricing 页 CORE / FAQ 仍写 **up to 10K hours**。以产品最终口径为准，测试时分别断言所在页文案。

---

## 3. 逻辑分析（最终态）

### 3.1 路由与信息架构

| URL | 页面 | Title（断言用） |
| --- | --- | --- |
| `/robotics-data` | Robotics Data Overview | `Robotics Data \| Physical AI Training Data & Datasets \| PrismaX` |
| `/robotics-data/teleoperation` | Teleoperation | `Robot Teleoperation for Physical AI Data Collection \| PrismaX` |
| `/robotics-data/egocentric` | Egocentric | `Egocentric Data at Scale for Robotics & Physical AI \| PrismaX` |
| `/robotics-data/umi` | UMI | `UMI Data: Handheld-Gripper Demonstrations \| PrismaX` |
| `/about` | About | `Physical AI Data Collection & Robot Training \| PrismaX` |
| `/pricing` | Pricing | `Robot Training Data Subscription Pricing \| PrismaX` |

特殊「伪路由」（`PxButton` 不跳转页面，而是开弹窗）：

- `contact-sales` → Contact Sales modal  
- `request-access` → Request Access（可切换 Discover/Researcher）  
- `/#discover-plan` / `/#researcher-plan` → Request Access 预选对应 plan  

外部/站内深链：

- Browse the data → `/robotic-data`（新标签）
- VLA Foundry → `https://app.prismax.ai/`
- Calendar → `https://luma.com/prismax`
- Blog 文章 → `/blog/<slug>`

### 3.2 导航

**Desktop Header**

- 链接：`Robotics Data`（dropdown）、`VLA Foundry`（`/#network`）、`Blog`、`Company`（dropdown）  
- **已移除** 顶栏独立 `Pricing` 项（`6547e2c`）  
- CTA：`View plans` → `/pricing`（不再是 `/#plans`）  
- Contact Sales / Login 仍在右侧  
- Header 背景：**任意滚动位置均为实色 `#f4f1ec`**（不再透明→玻璃渐变）

**Robotics Data dropdown**（`NavDropdown`）

- Hover / focus 打开；mouseleave **180ms** 后关；Escape / 点击外部关闭；选链后立即关闭  
- Lead：Overview → `/robotics-data`  
- By modality：Teleoperation / Egocentric / UMI  
- 当前路径落在菜单任一路上时，顶栏 Robotics Data 显示 active

**Company dropdown**

- About → `/about`；Careers；University research；Referral

**Mobile**

- 汉堡展开含上述链接；`View plans` → `/pricing`；Contact Sales 仍可开 modal

**Footer Access**

- `View Plans` → `/pricing`（代码标 `external: true`，验证是否新标签打开）  
- Resources 列**不再**单独列 Pricing  
- `Purchase Enterprise Data` 仍开 Contact Sales（`openContactSales(true)`）

### 3.3 Robotics Data Hub（`/robotics-data`）

结构：Hero（Talk to sales + Browse the data + ClipWall）→ 三 modality 卡片 → Scenes（6 场景 LazyVideo）→ Custom collection Steps（Scope→Set up→Collect→Deliver）→ Quality（深色 + 博客 Standards 链）→ FAQ accordion → CTA（Talk to sales / See pricing）。

交互要点：

- ClipWall：列滚动墙；部分 tile 有 hover/可见区视频  
- LazyVideo：进入视口再播  
- FAQ：同一时间最多一题展开；右侧海报随最近打开的题切换  
- Talk to sales → Contact Sales modal；See pricing → `/pricing`

### 3.4 Teleoperation（`/robotics-data/teleoperation`）

Hero TaskSurfer（任务封面 surfing）→ 定制能力说明 → CountUp 指标（34ms / 250Hz / 90s–3min / MCAP）→ SpecCards + SandArt → NetworkMap → Related reading → FAQ → CTA。

### 3.5 Egocentric（`/robotics-data/egocentric`）

Hero 拼贴视频 → EgoClipGallery（示例任务）→ AnnotatedFigure（热点 callout）→ FAQ → CTA。

### 3.6 UMI（`/robotics-data/umi`）

Coming-soon 定位：**无货架商品，仅 custom program**。BeamFan 观测/动作项 → RailCards「Why UMI」→ FAQ → Talk to sales CTA。Hub 卡片图片为 `umi-coming-soon.webp`。

### 3.7 About（`/about`）

Hero → **BackedBy 五 logo（含 Volt Capital）** → Who we are（Robotics Data / VLA Foundry 链）+ CycleRing → Milestones → Find us in person（EventsExplorer + Luma calendar）→ MemoryWall lightbox → FAQ → CTA「See open roles」→ `/careers#open-roles`。  
含 Organization JSON-LD。

### 3.8 Pricing（`/pricing`）

Hero「Compare plans」锚到 `#plans` → PlanPicker：

| Plan | 默认选中 | CTA | 行为 |
| --- | --- | --- | --- |
| Discover | 否 | Request access | Request Access，plan=discover |
| Researcher | **是**（featured） | Request access | Request Access，plan=researcher |
| Enterprise | 否 | Talk to sales | Contact Sales |

选中态通过 radio + CSS `:has()` 驱动 stage（catalog % 环、Episodes/Download 事实、CTA）。Discover/Researcher 价格与 episode 额度可由 API 覆盖，失败用 `$9` / `$89` 与 `100` / `1,500` fallback。  
下方 SpecTable（三列对照）→ FAQ → CTA（Request access 可切换 plan / Talk to sales）。

### 3.9 弹窗（跨页复用）

**Contact Sales** → `POST …/api/contact-sales`  
必填：`topic`, `first_name`, `last_name`, `email`, `phone`, `company`；可选 job_title / company_size / message。

**Request Access** → `POST …/api/marketing/request-access`  
Discover / Researcher；`choosePlan` 时表单内可切换。

### 3.10 SEO（本批已纳入实现）

| 能力 | 实现 |
| --- | --- |
| Meta | 6 页均经 `pageMetadata`：title / description / canonical / OG / Twitter |
| Sitemap | `sitemap.ts` 含 `/about`、`/robotics-data`(+3)、`/pricing` |
| 结构化数据 | 面包屑 `BreadcrumbList`；各页 FAQ → `FAQPage`；About → `Organization` |
| 可抓取正文 | Hero / 步骤 / FAQ 答案进 HTML（不只依赖客户端）；FAQ 注释写明供 FAQPage 复用 |
| 内链 | Header/Footer「View plans」→ `/pricing`；RD 子页 Related reading → Blog；About → RD / Careers |
| robots | 未改；新页落在 `/` allow 下，默认可抓 |

**对既有 SEO 的影响：** `/pricing` 为**新增** URL（非替换旧路径）；首页 `/#plans` 仍在，一般不需要 301。顶栏去掉独立 Pricing 文案入口，但 CTA/Footer 仍链到 `/pricing`。新页暂共用首页 OG 图。注意首页 Enterprise **5K** 与 Pricing FAQ **10K** 文案不一致，可能影响摘要可信度。

---

## 4. E2E 手动测试用例

> 前置：staging/testing 已部署 marketing ≥ `782c8e9`；桌面 + 手机（或 DevTools ≤820px）；可收信测试邮箱；Network 可看 API。  
> 建议顺序：TC-01 / TC-16（路由+SEO）→ TC-02~03（导航）→ TC-04~07（RD 各页）→ TC-08~09（About/Pricing）→ TC-10~12（弹窗）→ TC-13~15（回归）。

| ID | 场景 | 步骤 | 预期 |
| --- | --- | --- | --- |
| TC-01 | 新路由可达与 SEO title | 1. 分别打开 6 个新 URL<br>2. 看 document title / 面包屑<br>3. 打开 `/sitemap.xml` 确认含上述路径 | 均 200；title 与 §3.1 一致（管道两侧有空格）；sitemap 含 6 条新 URL |
| TC-02 | Desktop Robotics Data 菜单 | 1. Hover「Robotics Data」<br>2. 核对 Overview + 三 modality<br>3. 点 Teleoperation<br>4. 再开菜单按 Esc；点外部关闭<br>5. 在子页确认顶栏 Robotics Data active | 面板打开；四链正确；导航成功；Esc/外部可关；active 正确 |
| TC-03 | View plans 全站改道 | 1. Header CTA「View plans」<br>2. Mobile 菜单同按钮<br>3. Footer Access「View Plans」<br>4. 确认顶栏**无**独立 Pricing 链接<br>5. RD hub CTA「See pricing」 | 均到 `/pricing`（Footer 若新标签也落到该路径）；顶栏无 Pricing 项 |
| TC-04 | RD Hub 内容与跳转 | 1. Hero：Talk to sales / Browse the data<br>2. 点 Teleoperation / Egocentric / UMI 三卡<br>3. Scenes 见 Home/Kitchen/Industrial/Lab/Logistics/Office<br>4. Custom 四步文案<br>5. Quality 区「Standards for Data」链<br>6. FAQ 展开第 2 题再点第 1 题<br>7. 底栏 See pricing | Sales 开 modal；Browse 新标签 `/robotic-data`；三卡分别进子页；场景/步骤可见；博客链可用；FAQ 同时仅一开；进 `/pricing` |
| TC-05 | Teleoperation 交互 | 1. 打开 teleop 页<br>2. 观察 TaskSurfer / CountUp（滚入视口）<br>3. Spec 卡片与 NetworkMap 可见<br>4. Talk to sales / Browse 类 CTA | 页面完整无崩；数字动画或最终值正确；CTA 行为符合 §3.4 |
| TC-06 | Egocentric 交互 | 1. 打开 ego 页<br>2. Gallery 切换/滚动示例<br>3. AnnotatedFigure 热点展开 callout<br>4. Talk to sales | 示例与 callout 可读；modal 可开 |
| TC-07 | UMI coming-soon 定位 | 1. Hub UMI 卡图为 coming soon<br>2. 进 `/robotics-data/umi`<br>3. FAQ「Do you sell UMI off the shelf?」类问题（hub FAQ）与 UMI 页 FAQ<br>4. 仅 Talk to sales，无 Request access / 购买入口 | 强调 custom program；无货架购买路径；Sales modal 可用 |
| TC-08 | About | 1. Company → About<br>2. Backed by：a16z、Nvidia、**Volt Capital**、Stanford、MIT<br>3. Who we are：RD 进 `/robotics-data`；VLA Foundry 外链<br>4. Milestones 5 条时间线<br>5. Events / MemoryWall 点开大图可关<br>6. CTA → careers open roles | Volt 必须出现；内外链正确；lightbox 正常；到 `/careers#open-roles` |
| TC-09 | Pricing PlanPicker | 1. 打开 `/pricing`，默认 Researcher 选中<br>2. 点 Discover → stage 约 10% catalog、Request access<br>3. 点 Enterprise → Custom、Talk to sales、100% catalog<br>4. Spec 表三列对照<br>5. FAQ 一开一闭<br>6. Hero「Compare plans」滚到 `#plans`<br>7.（可选）断网刷新，价仍显示 fallback | 选中切换 stage/CTA；Spec/FAQ 正常；锚点定位正确；API 失败不白屏 |
| TC-10 | Contact Sales 表单 | 1. 任意「Talk to sales」打开<br>2. 空提交 → 必填报错<br>3. 填齐必填项提交<br>4. 关窗再开状态重置 | 校验文案出现；成功有确认态；Network `POST /api/contact-sales` 200；必填见 §3.9 |
| TC-11 | Request Access 表单 | 1. Pricing 选 Discover → Request access<br>2. 选 Researcher 再开<br>3. 底栏 Request access（可切换 plan）提交一封<br>4. 非法邮箱 / 空必填 | 预选 plan 正确；`choosePlan` 可切换；`POST /api/marketing/request-access` 成功；校验生效 |
| TC-12 | Header 实色与首页回归 | 1. 首页顶/滚后 Header 均为实色底（非透明）<br>2. Plans Enterprise 文案含 **5,000 hours**<br>3. Events 区桌面 hover 预览图跟手，靠右缘翻到左侧且不进 Header<br>4. `/#plans`、`/#network`、Blog、Login、原 Contact Sales 仍可用 | Header 行为符合 misc；5K 文案；预览不遮挡/不飞出；旧锚点与登录未坏 |
| TC-13 | Mobile 布局 | 1. ≤820px 打开 6 新页 + 首页<br>2. 汉堡：RD 子链、Company、View plans、Contact<br>3. Pricing 三 plan 可点选<br>4. FAQ / CTA 不横向溢出 | 无严重重叠/裁切；菜单可关；主 CTA 可达 |
| TC-14 | 媒体与性能冒烟 | 1. RD hub / teleop / ego 等视频海报先出<br>2. 断掉 GCS 视频后页面仍可滚动操作<br>3. 快速切换 6 页无白屏 | 海报兜底；无整页崩溃 |
| TC-15 | 旧站回归 | 1. `/`、`/blog`、`/careers`、`/university-research`、`/referrals`、`/robotic-data`、`/brand-kit`<br>2. Footer 其余列<br>3. Tailwind 新页样式不污染旧 CSS Module 页（抽查首页 Plans 卡样式） | 旧路由 200；样式无大面积错乱 |
| TC-16 | SEO 冒烟 | 1. 每页 View Source /「停用 JavaScript」后仍可见 H1、主段落、FAQ 问答文本<br>2. `<head>`：`canonical` 指向对应绝对 URL（prod=`prismax.ai`，beta=`beta-www.prismax.ai`）；有 `og:title` / `og:description` / `og:image`<br>3. 源码含 `application/ld+json`：`BreadcrumbList`；含 FAQ 的页有 `FAQPage`；About 有 `Organization`<br>4. `/robots.txt` 仍引用 sitemap；`/sitemap.xml` 含 6 新 URL 且无 noindex 异常<br>5. 站内可达：Header/Mobile/Footer「View plans」、RD「See pricing」、首页 Plans「Compare every plan…」均可到 `/pricing`<br>6. `/#plans` 仍打开首页定价锚点（旧链不 404） | 禁用 JS 仍可读核心文案；meta/canonical/JSON-LD 齐全且路径正确；sitemap/robots 正常；`/pricing` 有多入口；旧 `/#plans` 不失效 |

---

## 5. 建议执行优先级

| 优先级 | 用例 | 理由 |
| --- | --- | --- |
| P0 | TC-01, TC-02, TC-03, TC-09, TC-10, TC-11, TC-16 | 路由/导航改道/定价转化/SEO 冒烟 |
| P1 | TC-04, TC-07, TC-08, TC-12, TC-15 | 主内容、UMI 定位、About、首页回归 |
| P2 | TC-05, TC-06, TC-13, TC-14 | 富交互与移动端/媒体兜底 |

---

## 6. 断言锚点速查

| 页面 | 可用断言文案 |
| --- | --- |
| RD Hub | `Robotics demonstration data for physical AI training.`；`Teleoperation, egocentric, and UMI data.`；`Find the data your model needs.` |
| Teleop | `34` + `ms or less`；`250` + `Hz`；任务 surfing 封面 |
| Ego | 示例标题含 continuity / screw / carton |
| UMI | `UMI data for in-the-wild robot learning.`；`Why UMI` |
| About | `Building the service layer for physical AI.`；milestone `Jun 2025` Launch |
| Pricing | `Robotics data pricing`；plan 名 Discover / Researcher / Enterprise；默认 Researcher |
| Header CTA | `View plans` → path `/pricing` |
