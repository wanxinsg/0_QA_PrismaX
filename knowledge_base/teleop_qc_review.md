
**Rubric version:** `teleop_demo_quality_v1`

**Scope:** Episode-level QC for robot teleoperation demonstrations

> **Core question:** Is this episode useful as a demonstration for the intended task? Score observable training value, not operator effort.

## 1. Outputs

Reviewers choose a **1–5 quality score**. The product maps that score to the dataset decision; teleop review should not need a separate Reject button.

Default mapping:

- **5 — Approve:** exemplary canonical demo.
- **4 — Approve:** good clean demo.
- **3 — Approve only if task succeeded and no hard reject applies:** usable but imperfect; note required.
- **2 — Reject from canonical dataset:** marginal/special-use only unless a collection explicitly retains recovery/failure/edge-case data.
- **1 — Reject:** failed, unsafe, corrupt, mislabeled, non-task, or unusable.

Approve/reject remains the dataset gate internally. The reviewer-facing control is the score: score **1** is the clear reject/unusable outcome, and score **2** is rejected from the canonical dataset unless special-use retention is explicitly active. If a hard reject applies, choose score 1 even if parts of the motion look smooth.

## 2. Review order

1. **Confirm reviewability:** required videos, primary camera, robot action/state data, start state, final state, task label, object, setup, and environment are present and plausible.
2. **Confirm task success:** final state is achieved by the robot, visible/verifiable, and within task tolerance.
3. **Check hard rejects:** if any apply, reject.
4. **Apply score caps:** use the lowest applicable cap.
5. **Assign score, tags, and note.**

If task/object/setup/environment is wrong, use the future **Reassign Task** path when available. Until then, reject and tag it rather than approving into the wrong task.

## 3. Hard rejects

Reject and usually score **1** for:

- Wrong task, object, setup, environment, or metadata mismatch.
- Duplicate, accidental, calibration/setup, or non-task footage.
- Failed or unverifiable final state.
- Human intervention, reset, or invalid scene manipulation.
- Unsafe human contact, hard collision, damage, self-collision, e-stop/protective stop, or force/joint/workspace-limit event.
- Missing, corrupt, frozen, desynced, duplicated, or truncated essential data.
- Critical visibility failure: object, gripper, contact, or final state cannot be verified.

## 4. Score caps

Apply the strictest cap:

- One clean retry: max **3**.
- Two or more retries: max **2**.
- Pause under 3 seconds: usually no cap.
- Pause 3–8 seconds during active manipulation: max **3**.
- Pause over 8 seconds, repeated stalls, or safety-critical pause: max **2** or reject if non-demonstrative/debug footage.
- Benign incidental contact: max **4**.
- Scrape/bump/quality-degrading contact: max **3**, or **2** if repeated.
- Unsafe contact/collision/fault/e-stop: reject, score **1**.
- Minor non-critical occlusion: max **4**.
- Critical but interpretable occlusion: max **3**.
- Critical action/final state not visible or verifiable: reject or score **1–2**.
- Missing nonessential camera with usable primary view: max **3–4**.
- Missing essential stream or severe desync: reject, score **1**.

## 5. Rubric

### 5 — Exemplary canonical demo

Approve. Use only when all are true:

- Task goal fully achieved.
- No hard reject and no cap.
- Motion is smooth, direct, efficient, intentional.
- No meaningful retry, reversal, stall, long pause, or indecision.
- Critical action and final state are clearly visible.
- Data streams are complete and synchronized.
- Strategy is canonical, repeatable, and suitable as a gold/reference example.

A 5 should be rare.

### 4 — Good clean demo

Approve. Use for successful demos with only minor imperfections:

- Small correction.
- Slight hesitation.
- Mild path inefficiency.
- Benign incidental contact.
- Minor non-critical visibility/data issue.

### 3 — Usable but imperfect

Approve only if the task succeeded and no hard reject applies. Use for successful demos with visible flaws:

- One retry.
- Multiple small corrections.
- Awkward or inefficient path.
- Mild stall.
- Mild quality-degrading contact.
- Partial but interpretable occlusion.
- Non-canonical but valid strategy.

One-sentence note required.

### 2 — Marginal / special-use only

Reject from canonical dataset. Use when there may be useful signal, but not as a normal positive demo:

- Partial or ambiguous success.
- Multiple retries.
- Repeated stalls.
- Major recovery.
- Near-collision or excessive force.
- Heavy occlusion.
- Recovery-heavy or idiosyncratic behavior.

Retain only if the collection explicitly supports special-use recovery/failure/edge-case data.

### 1 — Unusable / failed

Reject. Use for task failure, wrong task/object/setup/environment, metadata mismatch, unsafe event, human reset/intervention, critical corrupt/missing data, unverifiable critical action/final state, or non-task footage.

## 6. Boundary rules

- **4 vs 5:** 5 means “show this to a new operator with no caveats.” Any issue tag or cap means 4 or lower.
- **3 vs 4:** 4 is minor imperfection; 3 is visible imperfection that needs explanation or prevents gold-example use.
- **2 vs 3:** 3 is a valid positive demo; 2 is recovery/ambiguous/defective and unsuitable for normal positive data.
- **Reject vs 2:** score 2 still rejects from the canonical dataset unless special-use retention is explicitly active.
- **Uncertain cases:** if success/safety cannot be verified, reject. If between adjacent scores, choose lower unless evidence supports higher. If no rule resolves it, tag `other_requires_adjudication`.

## 7. Notes and tags

Use the smallest tag set that explains the score.

Notes/comments are required for:

- All rejects.
- Scores **1–2**.
- Any approved **score 3**.
- Any approved score **1–3** under a special collection path.

Good note: “One regrasp at 00:11 after initial slip; final placement correct; no safety issue.”

Bad note: “Kind of bad.”

Recommended v1 tags:

`excellent_reference_demo`, `minor_correction`, `inefficient_path`, `long_pause_or_stall`, `major_recovery_or_retry`, `non_canonical_strategy`, `task_failed`, `partial_success`, `wrong_setup_or_object`, `human_intervention_or_reset`, `unsafe_contact_or_collision`, `benign_incidental_contact`, `near_joint_or_workspace_limit`, `object_occluded`, `camera_issue`, `frame_sync_or_integrity_issue`, `duration_too_short`, `duration_too_long`, `duplicate_or_non_task_footage`, `metadata_mismatch`, `other_requires_adjudication`.

## 8. Common examples

- **Clean canonical success:** approve, score **5**, tag `excellent_reference_demo`.
- **Small correction, otherwise clean:** approve, score **4**, tag `minor_correction`.
- **One retry then success:** approve, score **3**, tag `major_recovery_or_retry`; one retry caps at 3.
- **Drop and recovery:** reject from canonical, score **2**, unless special-use retention is active.
- **Task failed:** reject, score **1**, tag `task_failed`.
- **Critical occlusion:** reject if no other camera/telemetry resolves it; score **1–2**.
- **Missing side camera, primary camera OK:** approve if side view is nonessential; score **3–4**.
- **Benign brief table brush:** approve, max **4**.
- **Unsafe collision, human contact, damage, stop event:** reject, score **1**.
- **Human reset/intervention:** reject unless explicitly allowed by the task.
- **Wrong setup/object/task:** reject and tag; use **Reassign Task** path when available.

## 9. Calibration

Before rollout:

1. Select 50–100 historical episodes across tasks, scores, and edge cases.
2. Have 2–3 reviewers score independently.
3. Compare exact agreement, within-one agreement, approve/reject agreement, and score distributions.
4. Discuss disagreements after independent scoring.
5. Turn resolved disagreements into examples, caps, or clarified rules.

Maintain a gold library with:

- 3–5 examples per score.
- Borderline pairs: 2 vs 3, 3 vs 4, 4 vs 5, reject vs 2.
- Real disagreement cases.
- Task-specific examples.

Ongoing audits:

- Randomly second-review 5–10% of approved episodes.
- Always second-review score gaps of 2+ when operator self-score exists.
- Review new reviewers’ first batches.
- Consider second-review for all rejects, 1s, 2s, and candidate 5s until distributions stabilize.

Track exact score agreement, within-one agreement, approve/reject agreement, reviewer severity/leniency, and disagreements by task/tag. Escalate score gaps over 1 point.

## 10. Adjudication

1. Do not average large disagreements.
2. Adjudicator reviews independently.
3. Cite the rule or cap that resolves the case.
4. If no rule resolves it, update this guide and add the case to the gold library.
5. Record whether the cause was reviewer miss, ambiguous video, missing task spec, or unclear rubric.

## 11. Case-study template

Use this framework when Mateo provides example videos.

**Episode/video link:** TODO

**Episode ID:** TODO

**Task / collection:** TODO

**Rubric version:** `teleop_demo_quality_v1`

**Review timestamps:**

- Start state: TODO
- Critical manipulation: TODO
- Error/retry/stall/contact: TODO
- Final state: TODO
- Telemetry/data-integrity note: TODO

**Official grading:**

- Decision: Approve / Reject / Special-use only
- Score: 1 / 2 / 3 / 4 / 5
- Reason tags: TODO
- Score caps: TODO
- Hard reject: Yes / No

**Rationale:** TODO: one paragraph citing observable evidence and rules.

**Common disagreement risk:** TODO: what reviewers may be tempted to score and why.

Suggested slots: score 5 canonical success; score 4 small correction; score 3 one retry; score 2 recovery-heavy; score 1 failed task; reject-vs-2 boundary; occlusion; benign-vs-unsafe contact; data integrity; wrong setup/object; human intervention; camera dropout; multi-object partial success; ambiguous tolerance.

## 12. Versioning

This guide is a living instrument. Track version, owner, date, summary of changes, reason for changes, affected examples, and whether old scores remain comparable. Do not silently change score meanings; if definitions change materially, update `rubric_version`.

**Changelog**

- `teleop_demo_quality_v1` — initial anchored 1–5 score, hard rejects, score caps, reason tags, calibration workflow, and case-study framework.

---

# 中文翻译

**评分标准版本：** `teleop_demo_quality_v1`

**适用范围：** 机器人遥操作演示的单回合（Episode）质量检查

> **核心问题：** 该回合是否能作为预期任务的有效演示？应根据可观察到的训练价值评分，而不是根据操作员付出的努力评分。

## 1. 输出结果

审核员选择 **1–5 分的质量评分**。产品会将该评分映射为数据集处理决定；遥操作审核不应再需要单独的“拒绝（Reject）”按钮。

默认映射：

- **5 — 通过：** 堪称典范的标准演示。
- **4 — 通过：** 良好、干净的演示。
- **3 — 仅当任务成功且不存在硬性拒绝条件时通过：** 可用但不完美；必须填写备注。
- **2 — 从标准数据集中拒绝：** 仅属边缘数据或特殊用途数据，除非某个采集项目明确保留恢复、失败或边缘案例数据。
- **1 — 拒绝：** 失败、不安全、数据损坏、标签错误、与任务无关或不可用。

在内部，“通过/拒绝”仍然是数据集准入门槛。面向审核员的控制项是评分：**1 分**明确表示拒绝/不可用；**2 分**表示从标准数据集中拒绝，除非已明确启用特殊用途保留规则。如果符合任何硬性拒绝条件，即使部分动作看起来很流畅，也应选择 1 分。

## 2. 审核顺序

1. **确认是否具备审核条件：** 所需视频、主摄像头、机器人动作/状态数据、初始状态、最终状态、任务标签、物体、布置和环境均存在且合理可信。
2. **确认任务是否成功：** 最终状态由机器人实现、可见/可验证，并且处于任务容差范围内。
3. **检查硬性拒绝条件：** 如符合任意一项，则拒绝。
4. **应用评分上限：** 采用所有适用上限中最低的一项。
5. **给出评分、标签和备注。**

如果任务、物体、布置或环境有误，在未来提供 **Reassign Task（重新分配任务）** 功能后，应使用该路径。在此之前，应拒绝该回合并添加标签，而不是将其错误地通过到不匹配的任务中。

## 3. 硬性拒绝条件

出现以下情况时应拒绝，且通常评为 **1 分**：

- 任务、物体、布置或环境错误，或元数据不匹配。
- 重复、意外录制、校准/布置过程或非任务影像。
- 最终状态失败或无法验证。
- 人为干预、重置或无效的场景操控。
- 与人发生不安全接触、严重碰撞、造成损坏、自碰撞、急停/保护性停止，或触发力、关节或工作空间限制事件。
- 关键数据缺失、损坏、画面冻结、不同步、重复或截断。
- 严重可见性问题：无法验证物体、夹爪、接触过程或最终状态。

## 4. 评分上限

采用最严格的上限：

- 一次干净利落的重试：最高 **3 分**。
- 两次或更多次重试：最高 **2 分**。
- 暂停少于 3 秒：通常不设上限。
- 主动操作过程中暂停 3–8 秒：最高 **3 分**。
- 暂停超过 8 秒、反复停滞或涉及安全关键问题的暂停：最高 **2 分**；如果属于不具演示价值的影像或调试影像，则拒绝。
- 无害的偶然接触：最高 **4 分**。
- 刮擦、碰撞或降低质量的接触：最高 **3 分**；如果反复发生，则最高 **2 分**。
- 不安全接触、碰撞、故障或急停：拒绝，评为 **1 分**。
- 轻微且非关键的遮挡：最高 **4 分**。
- 关键但仍可理解的遮挡：最高 **3 分**。
- 关键动作或最终状态不可见或无法验证：拒绝或评为 **1–2 分**。
- 非必要摄像头缺失，但主视角可用：最高 **3–4 分**。
- 必要数据流缺失或严重不同步：拒绝，评为 **1 分**。

## 5. 评分标准

### 5 — 堪称典范的标准演示

通过。仅当以下条件全部满足时使用：

- 完全达成任务目标。
- 不符合任何硬性拒绝条件，且没有任何评分上限。
- 动作流畅、直接、高效且意图明确。
- 没有明显的重试、反向动作、停滞、长时间暂停或犹豫。
- 关键动作和最终状态清晰可见。
- 数据流完整且同步。
- 策略标准、可重复，适合作为黄金样例/参考样例。

5 分应当很少见。

### 4 — 良好、干净的演示

通过。适用于任务成功且仅存在轻微瑕疵的演示：

- 小幅修正。
- 轻微犹豫。
- 路径效率略低。
- 无害的偶然接触。
- 轻微且非关键的可见性/数据问题。

### 3 — 可用但不完美

仅当任务成功且不存在硬性拒绝条件时通过。适用于任务成功但存在明显缺陷的演示：

- 一次重试。
- 多次小幅修正。
- 路径别扭或效率较低。
- 轻微停滞。
- 对质量造成轻微影响的接触。
- 部分遮挡，但仍可理解。
- 非标准但有效的策略。

必须填写一句话备注。

### 2 — 边缘数据/仅限特殊用途

从标准数据集中拒绝。适用于可能仍包含有用信号，但不适合作为常规正向演示的情况：

- 部分成功或成功与否存在歧义。
- 多次重试。
- 反复停滞。
- 大幅度恢复操作。
- 险些发生碰撞或用力过大。
- 严重遮挡。
- 大量依赖恢复动作或高度特殊的行为。

仅当采集项目明确支持特殊用途的恢复、失败或边缘案例数据时才予以保留。

### 1 — 不可用/失败

拒绝。适用于任务失败，任务/物体/布置/环境错误，元数据不匹配，发生不安全事件，有人为重置/干预，关键数据损坏/缺失，关键动作/最终状态无法验证，或影像与任务无关的情况。

## 6. 边界判定规则

- **4 分与 5 分：** 5 分意味着“可以毫无保留地把这个演示展示给新操作员”。只要存在任何问题标签或评分上限，就只能评为 4 分或更低。
- **3 分与 4 分：** 4 分表示轻微瑕疵；3 分表示存在明显瑕疵，需要解释，或者因此不能作为黄金样例。
- **2 分与 3 分：** 3 分是有效的正向演示；2 分表示包含恢复动作、结果有歧义或存在缺陷，不适合作为常规正向数据。
- **拒绝与 2 分：** 除非已明确启用特殊用途保留规则，否则 2 分仍会从标准数据集中拒绝。
- **不确定的情况：** 如果无法验证成功与否或安全性，则拒绝。如果评分介于相邻两档之间，除非有证据支持较高分，否则选择较低分。如果没有规则能够解决，则添加 `other_requires_adjudication` 标签。

## 7. 备注和标签

使用能够解释评分的最小标签集合。

以下情况必须填写备注/评论：

- 所有被拒绝的回合。
- **1–2 分**的回合。
- 任何获批的 **3 分**回合。
- 通过特殊采集路径获批的任何 **1–3 分**回合。

好的备注：“00:11 初次滑脱后重新抓取一次；最终放置正确；无安全问题。”

不好的备注：“有点差。”

建议的 v1 标签：

`excellent_reference_demo`、`minor_correction`、`inefficient_path`、`long_pause_or_stall`、`major_recovery_or_retry`、`non_canonical_strategy`、`task_failed`、`partial_success`、`wrong_setup_or_object`、`human_intervention_or_reset`、`unsafe_contact_or_collision`、`benign_incidental_contact`、`near_joint_or_workspace_limit`、`object_occluded`、`camera_issue`、`frame_sync_or_integrity_issue`、`duration_too_short`、`duration_too_long`、`duplicate_or_non_task_footage`、`metadata_mismatch`、`other_requires_adjudication`。

## 8. 常见示例

- **干净、标准的成功演示：** 通过，评为 **5 分**，添加 `excellent_reference_demo` 标签。
- **小幅修正，除此之外表现干净：** 通过，评为 **4 分**，添加 `minor_correction` 标签。
- **重试一次后成功：** 通过，评为 **3 分**，添加 `major_recovery_or_retry` 标签；一次重试使评分上限为 3 分。
- **物体掉落后恢复：** 从标准数据集中拒绝，评为 **2 分**，除非已启用特殊用途保留规则。
- **任务失败：** 拒绝，评为 **1 分**，添加 `task_failed` 标签。
- **严重遮挡：** 如果没有其他摄像头或遥测数据可以消除疑问，则拒绝；评为 **1–2 分**。
- **侧面摄像头缺失，但主摄像头正常：** 如果侧面视角并非必要，则通过；评为 **3–4 分**。
- **短暂、无害地擦碰桌面：** 通过，最高 **4 分**。
- **不安全碰撞、与人接触、造成损坏或触发停止事件：** 拒绝，评为 **1 分**。
- **人为重置/干预：** 拒绝，除非任务明确允许。
- **布置/物体/任务错误：** 拒绝并添加标签；在功能可用时使用 **Reassign Task（重新分配任务）** 路径。

## 9. 校准

正式推广前：

1. 从不同任务、评分和边缘案例中选择 50–100 个历史回合。
2. 由 2–3 名审核员独立评分。
3. 比较完全一致率、分差不超过一分的一致率、通过/拒绝一致率以及评分分布。
4. 在独立评分完成后讨论分歧。
5. 将已解决的分歧转化为示例、评分上限或更清晰的规则。

维护一个黄金样例库，其中包括：

- 每个分数 3–5 个示例。
- 临界案例对：2 分与 3 分、3 分与 4 分、4 分与 5 分、拒绝与 2 分。
- 真实的分歧案例。
- 特定任务的示例。

持续审计：

- 随机抽取 5%–10% 的已通过回合进行二次审核。
- 如果存在操作员自评分，评分差距达到 2 分或以上时，必须进行二次审核。
- 审核新审核员的首批结果。
- 在评分分布稳定前，考虑对所有拒绝项、1 分项、2 分项和候选 5 分项进行二次审核。

跟踪完全一致率、分差不超过一分的一致率、通过/拒绝一致率、审核员的严厉/宽松程度，以及按任务/标签分类的分歧。评分差距超过 1 分时应升级处理。

## 10. 裁决

1. 对于较大的评分分歧，不要取平均值。
2. 裁决员应独立审核。
3. 引用能够解决该案例的规则或评分上限。
4. 如果没有规则能够解决，则更新本指南，并将该案例加入黄金样例库。
5. 记录原因属于审核员遗漏、视频存在歧义、任务规范缺失，还是评分标准不清晰。

## 11. 案例研究模板

Mateo 提供示例视频时，请使用此框架。

**回合/视频链接：** TODO

**回合 ID：** TODO

**任务/采集项目：** TODO

**评分标准版本：** `teleop_demo_quality_v1`

**审核时间戳：**

- 初始状态：TODO
- 关键操作：TODO
- 错误/重试/停滞/接触：TODO
- 最终状态：TODO
- 遥测/数据完整性备注：TODO

**正式评分：**

- 决定：通过/拒绝/仅限特殊用途
- 评分：1 / 2 / 3 / 4 / 5
- 原因标签：TODO
- 评分上限：TODO
- 硬性拒绝：是/否

**理由：** TODO：用一个段落引用可观察到的证据和规则。

**常见分歧风险：** TODO：审核员可能倾向于给出什么评分，以及原因。

建议案例位：5 分标准成功演示；4 分小幅修正；3 分一次重试；2 分大量恢复动作；1 分任务失败；拒绝与 2 分的边界；遮挡；无害接触与不安全接触；数据完整性；布置/物体错误；人为干预；摄像头数据中断；多物体任务部分成功；容差存在歧义。

## 12. 版本管理

本指南是一套持续更新的工具。应跟踪版本、负责人、日期、变更摘要、变更原因、受影响的示例，以及历史评分是否仍具可比性。不要在未作说明的情况下更改评分含义；如果定义发生实质性变化，请更新 `rubric_version`。

**变更日志**

- `teleop_demo_quality_v1` — 初始版本：包含有明确锚点的 1–5 分评分、硬性拒绝条件、评分上限、原因标签、校准流程和案例研究框架。
