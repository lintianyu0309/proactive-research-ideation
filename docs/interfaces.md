# 模块输入输出约定 v0.2

**适用范围**　主动式科研构想生成项目的首轮联调。沿用文档 3 的构想六要素、机会判据、四维评价和新证据驱动的修订规则。

## 1. 模块交接

| 环节 | 负责人 | 输入 | 输出 |
| --- | --- | --- | --- |
| 建立研究现状 | 成员一 | 任务 ID、研究问题、任务约束、起始论文证据 | 初版 `ResearchState` |
| 更新研究现状与机会 | 成员二 | 当前 `ResearchState`、新证据 | 最新 `ResearchState` 和本轮 `MemoryUpdate` |
| 生成候选 | 成员三 | 当前 `ResearchState`、通过判据的研究机会、任务约束 | 候选 `IdeaObject` 列表和主张—证据关联 |
| 评估与筛选 | 成员三 | 候选 `IdeaObject` 和主张—证据关联 | `evaluated_ideas`（含评价的构想列表）和 `adopted_idea_ids`（采纳集合） |
| 复评与修订 | 成员三 | 旧版 `IdeaObject`、最新 `ResearchState`、本轮 `MemoryUpdate` | 本轮复评记录，作出实际修订时交付新版 `IdeaObject`。复评记录同步给成员二。 |
| 集成与验证 | 成员四 | 案例及各模块输出 | 根据机会判定和复评信号调度，保存各轮输入、输出、版本和触发理由。 |

**触发顺序。** 文献跟踪或案例回放提供证据。成员二判断研究现状是否变化、是否发出复评请求。成员四按两条条件独立调度。T0 可根据起始研究现状中通过判据的机会生成候选。后续有通过判据的新增或实质变化的机会时，可再次启动生成。`trigger_review` 为 `true` 时，把同一任务中待复评的旧构想交给成员三。成员三判断具体影响并反馈结果。

## 2. 公共格式

- **任务与版本。** `task_id` 为稳定字符串，任务约束为字符串列表。研究现状和构想分别编号，版本为从 1 开始的整数。有实际变化时递增，旧版本保留。只追加复评记录时保留构想版本。前提、主张、预测做局部修订时沿用各自的 ID。
- **证据引用。** 论文证据用 `{paper_id, source}`，对应 `papers.json` 的论文 ID 和章节、段落或表格位置。证据条目保存原文链接与摘要，正式核验用 `excerpt` 留存可定位的原文片段或表格条目。实验和数据条件证据用 `{artifact_id, source}`，由证据索引解析到对应文件或链接、版本和结果位置。
- **证据关系。** 统一用 `supports`（支持）、`conflicts`（矛盾）、`refines`（细化）、`unrelated`（无关）。判断前检查模型、数据、实验设置和指标是否可比。未直接验证的主张标记为 `pending`，记录推理依据和待验证条件。
- **联调留痕。** JSON 使用 UTF-8，无内容的列表写 `[]`。先保存目标状态，再交付该轮更新。同一 `update_id` 对同一构想版本只处理一次。运行记录保存模型版本和参数。正式实验另记人工判定、评审者 ID 与各自的分数，供计算精确率、召回率和评分一致性。

## 3. 三个主要数据对象

### 3.1 ResearchState · 当前研究现状

| 字段 | 约定 |
| --- | --- |
| `task_id`、`version`、`research_questions` | 任务 ID、状态版本、研究问题列表。 |
| `methods`、`limitations`、`research_gaps` | 各为对象列表，每项含 `text` 与 `evidence_refs`。 |
| `findings` | 每项含 `finding_id`、`statement`、`conditions`（字符串列表）、`evidence_refs`。记录具体结论、适用条件和出处。 |
| `research_opportunities` | 每项含 `opportunity_id`、`type`、`question`、`status`（`open` 或 `closed`）、`evidence_refs`、`trigger_condition`、`failure_condition` 和 `check`。 |

`check` 记录 `trigger_met`、`failure_met` 和 `reason`。证据不足时对应字段用 `null`。机会为 `open`、`trigger_met` 为 `true` 且 `failure_met` 为 `false` 时进入生成。命中失败判据时退回并记录原因。

| 机会类型 | 触发条件 | 失败判据 |
| --- | --- | --- |
| `gap_filling` 空白填补 | 多篇文献共同指向一个未解问题 | 已有方案直接解决该问题 |
| `conflict_resolution` 矛盾消解 | 可比条件下，文献结论存在冲突 | 结论差异可由实验条件差异解释 |
| `analogical_transfer` 类比迁移 | 有已验证的来源机制，且能说明迁移所需条件 | 目标任务缺少关键成立条件 |

### 3.2 MemoryUpdate · 单次更新

| 字段 | 约定 |
| --- | --- |
| `task_id`、`update_id`、`event_type` | 任务、事件 ID 及事件类型。类型为 `new_paper`（新论文）、`experiment_result`（实验结果与预测不符）、`data_change`（数据条件变化）、`new_conflict`（发现新矛盾）。 |
| `from_state_version`、`to_state_version` | 指向更新前后的已保存状态。若研究现状未变，两个版本相同。 |
| `new_evidence` | 本轮新进入判定的证据引用。发现已有证据之间的新矛盾时，可以引用已有证据。 |
| `changed_knowledge` | 每项含 `finding_id`、`operation`（`add` 或 `update`）、`evidence_relation`、`evidence_refs`、`reason`。通过前后版本查看结论原文。 |
| `opportunity_changes` | 每项含 `opportunity_id`、`operation`（`add`、`update` 或 `close`）。以新状态中的机会内容为准。 |
| `trigger_review`、`trigger_reason` | 是否请求复评及理由。成员二说明此次变化为什么值得复评，成员三核对受影响的具体前提。 |

首轮通过 `new_paper` 验证 T0→T1。其余三种触发沿用本表和公共证据格式。

### 3.3 IdeaObject · 可评估和修订的构想

| 字段 | 约定 |
| --- | --- |
| `task_id`、`idea_id`、`idea_version`、`based_on_state_version`、`opportunity_id` | 关联任务、构想版本、依据的研究现状版本和研究机会。 |
| 六要素 | `research_question`、`core_claims`、`method`、`premises`、`testable_predictions`、`expected_contribution`。主张、前提和预测各用列表，每项有 `id` 和 `text`。主张用 `verification_status` 记录验证状态，待验证时为 `pending`。前提用 `status` 记录有效、失效或待定。预测另填 `metric`、`test_conditions`、`refutation_criterion`。 |
| `closest_work`、`risks`、`evidence` | 最近工作的证据引用、风险列表、证据对齐列表。每条对齐含 `target_id`、`evidence_ref`、`relation` 和 `reason`，说明直接或间接依据。 |
| `dependency_graph` | 前提→主张→预测的有向边列表，每条含 `from`、`to`、`type`。边类型为 `necessary`（必要依赖）或 `supporting`（一般支持）。 |
| `evaluation`、`revision_history` | 当前版本的评估记录和历次复评记录，见下文。未评分时 `evaluation` 为 `null`。 |

**评估与筛选。** `evaluation` 含 `scores`、`basic_checks_passed`、`needs_human_review`、`mechanism_group_id`、`decision` 和 `reason`。预实验四维等权。先检查主要依据是否可定位、与最近工作的差异是否清楚，以及验证方案能否执行。缺成立前提或可检验预测的候选退回补齐。有重大矛盾证据时先人工复核。结合基本要求与预先约定的评分标准，作出采纳（`adopt`）、修订后再评（`revise`）或淘汰（`reject`）的决定。同一任务的采纳集合按核心机制分组，同组只保留一个，并记录去重理由。`adopted_idea_ids` 指向 `evaluated_ideas` 中最终采纳的构想，版本随构想一同交付。

| `scores` 字段 | 1 分 | 3 分 | 5 分 |
| --- | --- | --- | --- |
| `novelty` 新颖性 | 与已有方法的核心机制重复 | 提出区别，仍需与最近工作核对 | 有可说明的机制差异，并指出对应的已有工作 |
| `evidence_support` 证据支撑度 | 关键依据缺少可定位证据 | 部分依据可定位，适用范围仍需核对 | 关键依据与适用范围可核对，待验证主张单独标记 |
| `testability` 可验证性 | 缺少可检验预测或指标 | 有指标，实验条件或证伪标准待补 | 有最小实验、指标、条件和证伪标准 |
| `feasibility` 可行性 | 关键数据或条件不可获得 | 部分条件待确认 | 数据、方法和条件可在项目周期内取得 |

**复评与修订。** 每轮在 `revision_history` 追加一条记录，写明以下内容。

| 字段 | 约定 |
| --- | --- |
| `update_id`、`idea_id`、`from_idea_version`、`to_idea_version`、`reviewed_state_version` | 关联本轮事件和前后版本。 |
| `premise_checks` | 逐条记录 `premise_id`、新证据 `evidence_refs`、`relation`、`status_before`、`status_after` 和 `reason`。前提状态为 `valid`、`invalid`、`uncertain`。即使最终保留构想，也保存已检查前提的判断。 |
| `affected_node_ids`、`changes` | 前者列出受到影响的主张和预测 ID。后者按 `target`、`before`、`after` 记录实际改动。两份记录用于判断影响识别、过度修订和漏修订。 |
| `decision`、`evidence_refs`、`reason`、`open_questions` | 处理决定、触发证据、理由与待验证问题。决定为 `keep`（保留）、`pending`（待定）、`revise`（修订）、`split`（拆分）、`discard`（淘汰）。拆分时用 `derived_idea_ids` 记录新构想。 |

必要前提失效时，沿依赖边检查主张和预测是否还有成立依据。一般支持变弱时，优先调整证据说明或补充验证。适用范围收窄时，局部修订相关条件、主张或验证方案。成员二接收本轮记录，用于更新后续研究机会，并将待验证问题保留为待验证状态。

## 4. T0→T1 联调样例

以下为人工构造的交接样例。T0 摘列新增字段，T1 给出本轮更新与复评记录。 [原案例与论文证据](https://github.com/lintianyu0309/proactive-research-ideation/tree/main/cases/tabular_sample_selection)

**T0 · 生成前检查机会，生成后交付评价。** 样例中的 `O1` 通过机会判据，产出 `idea_01`。候选评估为修订后再评，所以采纳集合为空。

```json
{
  "opportunity": {
    "opportunity_id": "O1",
    "type": "analogical_transfer",
    "question": "能否用少数类合成样本补足 TabPFN-2.5 的近邻参考集合？",
    "status": "open",
    "evidence_refs": [{"paper_id":"tabpfgen", "source":"Section 4.1, Class Balancing, Table 2"}, {"paper_id":"localpfn", "source":"Section 2.3, Figures 1–2"}],
    "trigger_condition": "已有表格补样机制，并能说明迁移到 TabPFN-2.5 近邻配置时的条件。",
    "failure_condition": "目标任务缺少生成或选择参考样本所需的带标签数据。",
    "check": {"trigger_met":true, "failure_met":false, "reason":"现有论文提供近邻选样与补样的依据。样例假定可获得带标签数据，补样收益仍待检验。"}
  },
  "evaluated_ideas": [
    {
      "idea_id": "idea_01",
      "idea_version": 1,
      "evaluation": {
        "scores": {"novelty":3, "evidence_support":3, "testability":5, "feasibility":3},
        "basic_checks_passed": false,
        "needs_human_review": false,
        "mechanism_group_id": "M1",
        "decision": "revise",
        "reason": "已定义测试指标和证伪标准，需补清与最接近工作的机制差异后再评。"
      }
    }
  ],
  "adopted_idea_ids": []
}
```

**T1 · 更新研究现状。** `F2` 原先记录「现有证据支持在 XGBoost 上尝试补样，迁移到 TabPFN-2.5 的收益待验证。」新版记录「T1 在所测 TabPFN-2.5 二分类设置中观察到补样的平均平衡准确率低于未纠正基线。固定参考样本数的近邻场景仍需单独验证。」`F1` 的 XGBoost 实验结论仍保留。模型和指标有差异，记录为细化适用条件。 [TabPFGen §4.1](https://arxiv.org/html/2406.05216v1#S4.SS1) · [T1 论文 §III-E](https://arxiv.org/html/2605.21742v1#S3.SS5)

```json
{
  "task_id": "tabular_sample_selection",
  "update_id": "update_T1",
  "event_type": "new_paper",
  "from_state_version": 1,
  "to_state_version": 2,
  "new_evidence": [{"paper_id":"class_imbalance_2026", "source":"Section III, Experimental Results & Analysis, Table I"}, {"paper_id":"class_imbalance_2026", "source":"Section III-E, Table II"}],
  "changed_knowledge": [
    {
      "finding_id": "F2",
      "operation": "update",
      "evidence_relation": "refines",
      "evidence_refs": [{"paper_id":"class_imbalance_2026", "source":"Section III, Experimental Results & Analysis, Table I"}, {"paper_id":"class_imbalance_2026", "source":"Section III-E, Table II"}],
      "reason": "新结果提供了原迁移判断缺少的 TabPFN-2.5 证据，并限定了其适用范围。"
    }
  ],
  "opportunity_changes": [{"opportunity_id":"O1", "operation":"update"}],
  "trigger_review": true,
  "trigger_reason": "新证据涉及已提出的合成补样迁移前提，需要检查已有构想。"
}
```

**T1 · 复评旧构想。** `P1` 仍待验证。本轮收窄 `C1` 的适用范围，修订 `Y1` 和相应方法。新版构想的 `evaluation` 先设为 `null`，等待重新评价。本轮记录同时反馈成员二。

```json
{
  "update_id": "update_T1",
  "idea_id": "idea_01",
  "from_idea_version": 1,
  "to_idea_version": 2,
  "reviewed_state_version": 2,
  "decision": "revise",
  "evidence_refs": [{"paper_id":"class_imbalance_2026", "source":"Section III-E, Table II"}],
  "affected_node_ids": ["C1", "Y1"],
  "changes": [
    {
      "target": "premises/P1",
      "before": {"id":"P1", "text":"TabPFGen 在 XGBoost 上表现出的补样收益，可能迁移到 TabPFN-2.5 的固定预算近邻配置。", "status":"uncertain"},
      "after": {"id":"P1", "text":"补样在固定预算近邻配置中的额外收益有待单独验证，适用范围限定为 TabPFN-2.5 的表格二分类。", "status":"uncertain"}
    },
    {
      "target": "core_claims/C1",
      "before": {"id":"C1", "text":"近邻和少数类合成样本可能互补，值得验证对少数类识别的影响。", "verification_status":"pending"},
      "after": {"id":"C1", "text":"近邻与合成样本能否互补，应在固定样本预算下检验其相对真实选样的额外收益。", "verification_status":"pending"}
    },
    {"target":"method", "before":"固定参考样本数，对比普通近邻与近邻加 TabPFGen 补样。", "after":"固定参考样本总数，对比普通近邻、在普通近邻上只调阈值、从候选池下采样多数类的真实选样、近邻加 TabPFGen 补样。记录样本配比。"},
    {
      "target": "testable_predictions/Y1",
      "before": {"id":"Y1", "text":"近邻加补样可提高少数类召回。", "metric":"少数类召回率", "test_conditions":"同一测试集、相同参考样本预算和判定阈值，与普通近邻比较。", "refutation_criterion":"少数类召回未高于普通近邻。"},
      "after": {
        "id": "Y1",
        "text": "固定样本预算下，近邻加补样比真实样本对照获得更高的少数类召回，同时满足预设误报率上限。",
        "metric": "少数类召回率、误报率",
        "test_conditions": "在同一测试集上使用固定样本总数，报告同一判定阈值下的选样对照，并另报告只调阈值的基线。",
        "refutation_criterion": "补样方法超过预设误报率上限，或在该上限内召回未超过满足同一上限的最佳真实样本对照。没有对照达到误报率要求时记为待定。"
      }
    }
  ],
  "reason": "新论文削弱直接迁移的依据。收窄主张范围并补充对照，用于验证近邻设置下的额外收益。",
  "open_questions": ["误报率上限和固定参考样本数由组员在实验前共同设定。"],
  "premise_checks": [
    {
      "premise_id": "P1",
      "relation": "refines",
      "status_before": "uncertain",
      "status_after": "uncertain",
      "evidence_refs": [{"paper_id":"class_imbalance_2026", "source":"Section III, Experimental Results & Analysis, Table I"}, {"paper_id":"class_imbalance_2026", "source":"Section III-E, Table II"}],
      "reason": "下游模型和指标不同。新结果削弱直接迁移依据，固定预算近邻配置下的收益仍待验证。"
    }
  ]
}
```

## 5. 设计参考

- 借鉴 IdeaScientist 的分阶段交付与可证伪预测格式。 [附录 A.2，表 3–6](https://arxiv.org/html/2610.04074v2)
- 借鉴 StatefulDiscovery 的状态、证据写入及状态变更记录。 [附录 G](https://aclanthology.org/2026.findings-emnlp.665.pdf)
- 借鉴 SciFact 的逐条主张与证据定位方式，关系类型沿用文档 3。 [Fact or Fiction: Verifying Scientific Claims](https://aclanthology.org/2020.emnlp-main.609/)
