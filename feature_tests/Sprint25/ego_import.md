# Ego 导入管线（testing）：完整数据流与业务逻辑

> 整理日期：2026-11-19（UTC+8）
> 目的：从 `2026-11-19_aparna_lanmanc_commits_test_plan.md` 抽取 Ego 主线，对照 `app_prismax_ego/` 与 `origin/testing` 终态代码，形成**独立**说明书。
> 范围：backend testing 环境上的 **internal_import** 管线；与官网 Waitlist / Admin Egocentric Samples（PRIS-415）**不是同一条链路**，勿混测。
>
> 终态事件路径：GCS `commits/.../_MANIFEST.json` finalize → **Eventarc** → Worker `/events`（`10322f2`）。中间曾短暂使用 GCS→Pub/Sub（`cefc80b`），已被替代。

---

## 1. 一句话定位

在既有 Prismax DB 与 testing compute runtime 上，为 Quark 中转站提供一条 **「注册 → GCS 直传视频 → commit marker → Eventarc 终态校验 → SHA 去重入库」** 的 Egocentric 内部导入管线。

- **阶段一**：只做导入与去重；`job_id` 恒为 `NULL`（尚未绑 Ego Jobs/Orders）
- **READY 语义**：ingestion 成功，**不是**客户验收、人工 QA 或可计费小时
- **时长**：以 **head** 相机 `duration_seconds` 为准，不把多路相机时长相加

---

## 2. 端到端架构

```
Quark VM SDK
  SA: quark-transfer-test@prismax.iam.gserviceaccount.com
        │  Bearer EGO_IMPORT_TOKEN
        │  + X-Prismax-Import-Identity (Google ID token)
        ▼
Cloud Run  prismax-ego-api-testing     EGO_ROLE=api
  POST /v1/ego/uploads                 注册 batch + episode 行
  POST .../episodes/{eid}/file         签发 GCS resumable session
  POST .../episodes/{eid}/commit       写不可变 _MANIFEST.json
  GET  /v1/ego/uploads[/{id}]          进度 / 汇总
        │
        ├─ DB: ego_data_* 四表（Cloud SQL）
        └─ 签发 session → 客户端直传
              ▼
GCS  thepinai-prismax-ego-testing-us-west2
  videos/{upload_id}/{episode_uuid}/…   视频对象
  commits/{upload_id}/{episode_uuid}/_MANIFEST.json
        │  object.v1.finalized
        ▼
Eventarc  prismax-ego-manifest-testing
        │  OIDC → Worker
        ▼
Cloud Run  prismax-ego-worker-testing  EGO_ROLE=worker
  POST /events                         租约 → 校验 CRC/size → 写 hashes → READY
```

**同一镜像、同一 Flask `app.py`**：用 `EGO_ROLE=api|worker` 分流路由与鉴权。Worker 角色下**仅** `/events` 可达，其它路由 404。

---

## 3. 关键代码与表

### 3.1 代码

| 路径 | 职责 |
| --- | --- |
| `app_prismax_ego/app.py` | HTTP：注册 / 进度 / file session / commit / Worker `/events` |
| `app_prismax_ego/core.py` | `prepare()` 请求校验、canonical / fingerprint |
| `app_prismax_ego/db.py` | Cloud SQL 连接、`refresh()` 汇总 upload 状态 |
| `app_prismax_ego/deploy.sh` | 桶 / 服务 / Secret / Eventarc（`--finish-events`） |
| `app_prismax_ego/public_ingress.sh` | Cloud Run 公共 ingress + `EGO_ID_AUDIENCES` / push principal |
| `app_prismax_ego/Dockerfile` | gunicorn `app:app` |
| `scripts/ego_testing.sh` + `cloudbuild.yaml` | testing trigger 可选构建部署（substitution 为空则跳过） |
| `app_prismax_data_pipeline/sql/20261118_ego_ingestion_v1.sql` | 四表迁移（**deploy 不执行**） |

### 3.2 四表（迁移契约）

| 表 | 作用 |
| --- | --- |
| `ego_data_tasks` | 可选标准任务目录（与机器人 `data_tasks` 分离） |
| `ego_data_uploads` | 一个导入 batch：operator、幂等键、进度与汇总缓存 |
| `ego_data_episodes` | 一条原始录制：文件 JSONB、manifest 路径、租约、状态 |
| `ego_data_video_hashes` | **全局**视频 SHA-256 去重（跨 operator/project）；仅视频，不含 manifest |

依赖：`public.users(userid)`、`public.data_jobs(job_id)`（仅 FK 存在性；阶段一 `job_id` 不填）。

DB 账号权限：`users` **SELECT**；四表 **RW** + 相关 **SEQUENCE**。缺 grants 时管理员授权后重跑 `./deploy.sh`。

---

## 4. 业务流程（按时间序）

### 4.1 注册 batch — `POST /v1/ego/uploads`

1. `core.prepare()` 校验 payload（见 §5）
2. 校验 `operator_user_id` 对应 `users.userid` 且 `user_role=operator`
3. 幂等：`UNIQUE(user_id, idempotency_key)`  
   - 同 key + 同内容（`request_sha256`）→ 返回原 `upload_id`  
   - 同 key + 内容变 → **409**
4. 预检 SHA：已在 `ego_data_video_hashes` 的视频 → 该 episode 直接 `DUPLICATE_REJECTED`（不占 READY hours）
5. 一 TX 写入 upload + 全部 episode 行  
   - 视频前缀：`videos/{upload_id}/{episode_uuid}/`  
   - commit 路径：`commits/{upload_id}/{episode_uuid}/_MANIFEST.json`  
   - `uploader_principal` = `EGO_IMPORT_PRINCIPAL`  
   - `import_credential_id` = 非密钥标识（如 `internal-import-testing-v1`），**永不存 token 本身**

响应：`{"upload_id": int}`。

### 4.2 传文件 — `POST .../episodes/{eid}/file`

请求体：`relative_path`。

| 条件 | 结果 |
| --- | --- |
| episode 非 `UPLOADING` | `{"skip": true}` |
| 对象已存在且 CRC32C / size 一致 | `{"skip": true}` |
| 否则 | 返回 GCS resumable `session_url`（`if_generation_match=0`） |

客户端用 session **直传 GCS**；Importer SA **不需要**对桶的 IAM（靠 session）。  
可选 `POST .../progress`：更新 `uploaded_size_bytes`（≤ `total_size_bytes`）。

### 4.3 提交 episode — `POST .../episodes/{eid}/commit`

1. 向 GCS 写不可变 marker（`if_generation_match=0`；重复写 PreconditionFailed 可忽略）
2. **manifest v2**（`83d8487`）：marker 含 `version`、注册文件列表，以及 `manifest` = `original_manifest`
3. 仍兼容 v1 marker（无 original_manifest 字段）
4. DB：episode → `UPLOADED`；`refresh()` 刷新 upload 汇总

### 4.4 终态处理 — Worker `POST /events`

1. 解析事件（双格式）：  
   - **Eventarc CloudEvent**：`ce-type` + body `bucket` / `name` / `generation`  
   - **旧 Pub/Sub JSON**：兼容单测与过渡（`bucketId` / `objectId` / `eventType=OBJECT_FINALIZE`）
2. 过滤：bucket = `EGO_BUCKET`，路径匹配 `commits/{upload_id}/{uuid}/_MANIFEST.json`；否则 **204** ack
3. 未注册 manifest → **204** + warning log（不崩）
4. 已终态（READY / FAILED / DUPLICATE_REJECTED）→ **204**，不调 `finish`
5. 抢租约 **120s**；抢不到 → **503**（促 Eventarc/推送重试）
6. 读 marker generation；与 `commit_document(ep)` 比对
7. 校验每个视频 blob 的 size / CRC32C（相对注册值）
8. **一 TX**：插入全部 `ego_data_video_hashes` → 成功则 episode `READY`；任一 SHA 冲突则整集 hash 回滚 → `DUPLICATE_REJECTED`；校验失败 → `FAILED`（`processing_error`）
9. `refresh(upload_id)` 更新汇总

---

## 5. 注册 payload 约束（`core.prepare`）

| 规则 | 值 |
| --- | --- |
| `upload_source` | 仅 `internal_import`（`sdk` 未开放） |
| `operator_user_id` | 正整数 |
| `idempotency_key` / batch key | 非空，≤128 |
| episodes | 1–2000；`episode_key` 唯一，≤256 |
| 同批 | `project` + `upload_type` 一致 |
| 每集视频 | ≤64 个；扩展名 `.mp4` / `.360`；文件名无路径分隔符 |
| manifest | URL basename 与 `relative_path` 一致；files 与 videos 一一对应 |
| 传感器 | `sensor_id` 唯一；**必须含 `head`**（时长参考） |
| SHA / CRC / size / duration | SHA 64 位 hex；CRC32C base64 4 字节；size 正整数；duration 有限正数 |
| 批内 SHA | 同一 episode 内不重复 |

失败统一 `Invalid` → HTTP **400** JSON `error`。

---

## 6. API 一览

| 方法 | 路径 | 角色 | 说明 |
| --- | --- | --- | --- |
| POST | `/v1/ego/uploads` | API | 注册 |
| GET | `/v1/ego/uploads/{id}` | API | upload + episodes 状态 |
| GET | `/v1/ego/uploads` | API | 可选 `operator_user_id`、`before` 分页；最多 100；含 `ready_hours` |
| POST | `/v1/ego/uploads/{id}/progress` | API | 上报已传字节 |
| POST | `.../episodes/{eid}/file` | API | resumable session 或 skip |
| POST | `.../episodes/{eid}/commit` | API | 写 marker + UPLOADED |
| POST | `/events` | Worker | Eventarc / 兼容 Pub/Sub 终态 |

所有 upload 查询带 `uploader_principal = EGO_IMPORT_PRINCIPAL`；非本 principal → **404**。

---

## 7. 鉴权

### 7.1 API（Importer → API）

1. `Authorization: Bearer <EGO_IMPORT_TOKEN>`（Secret `EGO_IMPORT_TOKEN_TESTING`，仅 API 挂载）
2. `X-Prismax-Import-Identity: Bearer <Google ID token>`  
   - RS256；audience ∈ `EGO_ID_AUDIENCES`（Cloud Run URL，可用 `|` 多值）  
   - `email == EGO_IMPORT_PRINCIPAL` 且 `email_verified=true`

### 7.2 Worker（Eventarc → Worker）

- `Authorization: Bearer <OIDC ID token>`  
- `email == EGO_PUSH_PRINCIPAL`（testing：`1053158761087-compute@developer.gserviceaccount.com`）

### 7.3 Cloud Run 层

- `--allow-unauthenticated` + `allUsers` 含 `roles/run.invoker`
- **真实门禁在应用层**（与 data pipeline testing 模式一致）
- JWKS 暂不可用 → **503**

| 失败 | HTTP |
| --- | --- |
| 缺/错 token 或 Identity | 401 / 403 |
| 非 operator | 400 Invalid operator |
| 幂等内容冲突 | 409 |
| Worker 错角色路由 | 404 |
| 租约占用 | 503 |

---

## 8. 状态机

### 8.1 Episode

```
UPLOADING → UPLOADED → PROCESSING → READY
                 │              ↘ FAILED
                 │              ↘ DUPLICATE_REJECTED
                 └─（注册预检 SHA 命中可直接 DUPLICATE_REJECTED）
```

| 状态 | 含义 |
| --- | --- |
| `UPLOADING` | 等待客户端传文件 / 未 commit |
| `UPLOADED` | marker 已写，等 Eventarc |
| `PROCESSING` | Worker 持有租约 |
| `READY` | 校验通过，hashes 已插入 |
| `DUPLICATE_REJECTED` | SHA 与已有 READY 视频冲突 |
| `FAILED` | 缺对象 / CRC·size 不一致 / manifest 不一致等 |

`READY` 约束（DB）：files 非空、有 duration + head sensor、manifest_generation、`sha256_status` 为 TRUSTED_INTERNAL/VERIFIED、租约已清等。

### 8.2 Upload 汇总（`db.refresh`）

| 条件 | upload.status |
| --- | --- |
| 全部 READY | `READY` |
| 全终态且至少 1 READY | `PARTIALLY_READY` |
| 全为 dup + failed | `FAILED` |
| 仍有 UPLOADING 等 | `UPLOADING` / 其它中间态 |

缓存字段：`ready_episode_count`、`duplicate_episode_count`、`failed_episode_count`、`ready_duration_seconds`（READY 集 duration 之和）。  
列表 API：`ready_hours = ready_duration_seconds / 3600`。

---

## 9. 去重、失败与重试

| 场景 | 行为 |
| --- | --- |
| 注册时 SHA 已存在 | episode `DUPLICATE_REJECTED`；可不传文件 |
| Finalize 并发撞车 | 先插入 hashes 者 READY；后者整集 hash 回滚 → `DUPLICATE_REJECTED`；已写 GCS 对象按 episode 前缀可查留存 |
| CRC32C / size 不符或缺对象 | `FAILED` + `processing_error` |
| marker ≠ 注册会话 | `Invalid` → FAILED |
| 瞬时 Worker 失败 | 503 / 事件重投；租约 120s 过期后可再抢 |
| 大文件中断 | SDK `--resume`；同 path 已一致则 `skip` |
| 重复 commit | 依赖已有 finalize；PreconditionFailed 忽略 |

**SHA 来源**：信任已鉴权 importer 计算的值（`sha256_status=TRUSTED_INTERNAL`）；独立再校验留给 `VERIFIED`。  
Hash 行表示**已接受 ingestion**；不因后续客户拒收而释放。

---

## 10. 客户端 / SDK（Windows Quark VM）

```powershell
py -m pip install ".[ego]"   # 或 wheel ≥ 0.4.0.dev2
$env:PRISMAX_EGO_URL = "https://prismax-ego-api-testing-....run.app"
# PRISMAX_EGO_IMPORT_TOKEN 由提示输入或 secret 注入
# VM metadata ID token → X-Prismax-Import-Identity

py -m prismax.ego --folder "...\batch001" --operator 123 --batch-key batch001 --wait
py -m prismax.ego --status 1
py -m prismax.ego --resume 1 --folder "...\batch001" --wait
py -m prismax.ego --summary --operator 123
```

约定：

- 每录制目录一个原始 `manifest.json` + 视频；本地文件名 = manifest URL basename
- 同一 operator / project / upload_type 可拼成一个 batch
- **先完成 Quark 下载再 import**
- 同账号 resume，复用断点；同 operator+batch key+内容 → 同 `upload_id`
- 冒烟请用**合成视频 / 唯一 SHA**（表内 SHA 全局唯一）

---

## 11. 部署（testing）

### 11.1 GCP 资源

| 资源 | 名称 |
| --- | --- |
| 项目 / 区域 | `thepinai` / `us-west2` |
| API | `prismax-ego-api-testing` |
| Worker | `prismax-ego-worker-testing` |
| Bucket | `thepinai-prismax-ego-testing-us-west2`（label `pipeline=ego-ingest-testing`） |
| Eventarc | `prismax-ego-manifest-testing`：`google.cloud.storage.object.v1.finalized` + bucket → Worker `/events` |
| Secret | `EGO_IMPORT_TOKEN_TESTING`（首次创建）；DB 复用 `PRISMAX_APP_DB_*` |
| Runtime SA | `1053158761087-compute@developer.gserviceaccount.com` |
| Importer SA | `quark-transfer-test@prismax.iam.gserviceaccount.com` |

### 11.2 环境变量

| 服务 | 变量 |
| --- | --- |
| API | `EGO_ROLE=api`，`EGO_BUCKET`，`EGO_IMPORT_PRINCIPAL`，`EGO_CREDENTIAL_ID`，`EGO_ID_AUDIENCES`，`EGO_IMPORT_TOKEN`（secret），DB 四件套 |
| Worker | `EGO_ROLE=worker`，`EGO_BUCKET`，`EGO_PUSH_PRINCIPAL`，`EGO_ID_AUDIENCES`，DB 四件套（**无** import token） |

### 11.3 发布顺序

1. DBA 执行 `20261118_ego_ingestion_v1.sql`（可重复；不升级已有同名异结构表）
2. 确认 DB grants
3. `./deploy.sh`（或 Cloud Build：`_EGO_API_SERVICE` / `_EGO_WORKER_SERVICE` 非空）
4. `./deploy.sh --finish-events` 配置 / 校验 Eventarc（后续镜像发布复用 trigger）
5. 清理旧 GCS→Pub/Sub 通知（若残留），避免与 Eventarc **双触发**

Deploy **不**：跑迁移、改 secret policy（token 首次创建除外）、自动启用业务开关。

---

## 12. Commit 分类（相对 `d37e137` → `origin/testing`）

| Commit | 类型 | 说明 |
| --- | --- | --- |
| `b15031a` | **产品** | API/Worker、SQL、单测、初始 deploy |
| `6e802bd` | 部署 | SQL grants 后可 resume |
| `d869312` | 部署 | 复用既有 testing compute SA |
| `83d8487` | **产品** | manifest v2 + `original_manifest`；secret 检查延后到 Cloud Run |
| `876c34b` | 部署 | 镜像与事件配置分离 |
| `475ebfa` | 部署 | 构建对齐 data worker |
| `4303b98` | 部署 | 并入 backend testing trigger（可选） |
| `73f9cdd` | **产品** | JWT 验签 Identity / Worker Authorization |
| `cefc80b` | 部署（已替代） | GCS→Pub/Sub publisher |
| `10322f2` | **产品 + 部署** | Eventarc 终态；`/events` 双格式解析 |

QA 产品面优先：`b15031a` + `83d8487` + `73f9cdd` + `10322f2`。

---

## 13. 与 PRIS-415 Egocentric Samples 的边界

| Ego 导入（本文） | PRIS-415 Waitlist Samples |
| --- | --- |
| Quark VM → Ego API → 专用 GCS → Eventarc Worker | 官网表单上传 sample → marketing / Admin Samples 弹窗 |
| 表 `ego_data_*` | Waitlist / marketing 相关表与 Admin samples API |
| `internal_import` + operator userid | 公开 waitlist 申请人 |
| 全局视频 SHA 去重、READY hours | 文件列表展示 / 批量下载 |

两条链路可并行存在；测试数据与入口不要混用。

---

## 14. 本地与冒烟

```bash
# 单测（本目录）
cd app_prismax_ego
EGO_TEST_POSTGRES_URL=... python -m unittest discover -v

# SDK（SDK 仓库）
python -m unittest discover -s tests
```

云端冒烟建议：

1. 两段合成视频新 batch → READY + head 秒数 + supplier/operator
2. 同视频换 batch key → `DUPLICATE_REJECTED`，READY hours 不变
3. 原请求重放 → 同 `upload_id`
4. 大文件中断 → `--resume` → 最终 generation/CRC 正确
5. 鉴权负例：无 token / 错 Identity / 错 Worker SA

---

## 15. 相关路径索引

```
迁移     app-prismax-rp-backend/app_prismax_data_pipeline/sql/20261118_ego_ingestion_v1.sql
服务     app-prismax-rp-backend/app_prismax_ego/{app,core,db}.py
部署     app-prismax-rp-backend/app_prismax_ego/{deploy,public_ingress}.sh
说明     app-prismax-rp-backend/app_prismax_ego/README.md   # origin/testing 含 Eventarc
CI       app-prismax-rp-backend/scripts/ego_testing.sh
测试计划 0_QA_PrismaX/feature_tests/Sprint25/2026-11-19_aparna_lanmanc_commits_test_plan.md §4
```
