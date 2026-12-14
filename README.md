# User Research Workbench · 用户研究工作台

[English](#english) · [简体中文](#简体中文)

## English

User Research Workbench is a Codex Skill for user researchers, product teams, and growth and operations teams. It turns a business question into a research plan, then connects interviews, surveys, and behavioral data to a decision the team can act on and verify.

Start with a brief, pick up an existing study, or use it for one task such as writing a screener, checking survey denominators, or diagnosing a retention drop. The Skill loads the relevant playbook and templates. Its outputs can include study plans, fieldwork materials, analyses, evidence ledgers, and decision briefs. It links findings to source passages or calculations and records counterexamples, evidence gaps, and what to test next.

### Where to use it

#### Study planning and user discovery

| Work situation | What the Skill can produce |
| --- | --- |
| A stakeholder asks for research ahead of a roadmap or IPD review | A decision brief with research questions, target segments, method choices, milestones, and the evidence needed at the review |
| You need to understand a market, competing products, or alternatives | A desk research plan, dated source list, and comparison of equivalent tasks, regions, versions, or rules |
| You want to identify target groups, use cases, unmet needs, or shopping journeys | A segmentation plan and a journey map with goals, workarounds, channel changes, and blockers. Platform studies can cover users, creators, and merchants |
| You need to recruit participants, pilot instruments, or coordinate a research vendor | Screeners, quotas, pilot checks, fieldwork schedule, and vendor deliverables and acceptance criteria |

#### Qualitative, usability, and survey work

| Work situation | What the Skill can produce |
| --- | --- |
| You are preparing interviews, contextual observation, diaries, or focus groups | Neutral moderator questions, prompts for specific past behavior, session plans, and note templates |
| You are testing a prototype, reviewing a live flow, or retesting a redesign | Usability tasks and success criteria, an assistance policy, issue severity, and a retest plan |
| You have a heuristic review or eye-tracking data | Interface observations and checks to validate with users, or an interpretation of gaze patterns linked to calibrated tasks and defined areas of interest |
| You have transcripts, support feedback, or usability notes to synthesize | A codebook, patterns across participants, counterexamples, and an evidence ledger linking claims to de-identified source passages |
| You need to design or pilot a questionnaire | Item wording, response options, branching and coding rules, a sampling plan, and pilot checks |
| You need to analyze survey responses | Deduplication and missingness checks, per-item denominators, segment crosstabs, and sensitivity or uncertainty reporting where the design supports it |

#### User operations, growth, and decision follow-up

| Work situation | What the Skill can produce |
| --- | --- |
| New users struggle to finish onboarding or reach their first meaningful action | A step-by-step activation funnel and targeted research with completers and users who drop off |
| Conversion moves after a release or varies across channels or devices | An event-quality and segment check, the largest drop-off, and candidate explanations to validate |
| Retention falls or you need to understand churn | Cohort and return-event definitions, retention estimates with complete windows, and research questions about why users stop returning |
| You are planning or reviewing a win-back effort | An audience and contact funnel from eligible users to delivery, opening, and return, with an appropriate comparison |
| You need to review a campaign or incentive | A baseline and outcome assessment that accounts for prior behavior and identifies what to measure next |
| You need to validate a change | A prototype test or experiment plan with assignment, exposure, primary outcome, guardrails, sample feasibility, and decision rules |
| You need to prepare a review or follow up on findings | An evidence-linked decision brief, prioritized actions, owner roles, and conditions for continuing, changing, or stopping |

The workflow maps to user research job responsibilities. See `docs/design-sources.md` in either archive for the role mapping.

### Worked example · Why do new creators stop before first publication?

An agent used the Skill to analyze a **120-creator funnel, 12 rows of in-product feedback, and four interview excerpts**. The team had to choose whether to test template discovery, fix submission permission feedback, or defer. All inputs are synthetic.

![Synthetic creator activation data. Editor-to-publish conversion was 32/58 without prior experience and 28/34 with prior experience. Five of nine survey respondents found templates hard to locate.](readme-assets/creator-activation.en.png)

| Finding | Decision implication |
| --- | --- |
| After editor entry, **32/58 (55.2%)** of creators without similar-tool experience published, compared with **28/34 (82.4%)** of experienced creators. The gap was **27.2 percentage points**. | Investigate the editor stage first. The funnel identifies where users drop off. |
| After accounting for a duplicate, a structural skip, and a missing answer, **5/9** usable answers reported difficulty finding templates. Two interviews described similar friction. | Compare two prototypes and record whether creators can find and start using a template unaided within two minutes. |
| One participant found a template and hit a permission error. Another published using a blank draft. | Reproduce permission errors in parallel and preserve blank-draft creation. Review both findings before deciding whether to roll out changes. |

The [English ZIP](user-research-workbench-en.zip) includes the full analysis, decision brief, and CSV evidence ledger under `examples/creator-activation/outputs/`. The case guide and original inputs are in `examples/creator-activation/`.

### Run it in Codex

1. Download the [English ZIP](user-research-workbench-en.zip) or the [Chinese ZIP](user-research-workbench-zh.zip). Unzip it and open the extracted project folder containing `.agents/skills/` in Codex.
2. Drag de-identified research files into the Codex chat, such as `user-events.csv`, `user-feedback.csv`, or interview notes. You can also put them in the project and name their relative paths in the prompt, such as `data/user-events.csv`. [Codex prompting guide](https://learn.chatgpt.com/docs/prompting)
3. Select `user-research-workbench` in the composer and send a prompt like the one below. In the CLI or IDE extension, type `$` to select the Skill. [Codex Skills docs](https://learn.chatgpt.com/docs/build-skills)

~~~text
Use $user-research-workbench to analyze the attached user-events.csv and user-feedback.csv.
Measure how many new users complete their first core action within seven days of sign-up.
Report the user counts and conversion rates at each step by sign-up channel, and show the largest drop-off.
Use the feedback to suggest possible reasons and flag evidence gaps.
Save the analysis and what to test next to research/onboarding/analysis.md.
~~~

#### Replay the bundled case

~~~text
Use $user-research-workbench to read examples/creator-activation/inputs/.
Recalculate the funnel and survey denominators, compare the interviews,
and recommend what to test first. Include counterexamples and a validation plan.
Save the analysis, decision brief, and evidence ledger to research/creator-activation/.
~~~

To install it elsewhere, copy the complete `.agents/skills/user-research-workbench/` folder from the extracted archive into the target project's or your user directory's `.agents/skills/`. Both archives use the same Skill name. Use the archive whose playbooks and templates you want to load.

Both archives include the Skill source, playbooks, templates, synthetic case materials, and the MIT license. The optional evidence audit uses Python, and the chart script uses Matplotlib.

---

## 简体中文

用户研究工作台是一套面向**用户研究、产品、增长和用户运营团队**的 Codex Skill。它把业务问题转成可执行的研究方案，再结合访谈、问卷和行为数据，写出能追溯证据、能安排验证的决策建议。

可以从一句需求开始做完整项目，也可以接手已有材料，只完成一项工作，例如写招募筛选题、核对问卷分母或诊断留存下滑。Skill 会按任务加载对应手册和模板，产出研究方案、现场工具、分析报告、证据台账或决策简报，并记录原文位置、计算口径、反例和有待验证的解释。

### 哪些工作可以用

#### 研究立项与用户洞察

| 工作场景 | Skill 可交付什么 |
| --- | --- |
| 业务方提出调研需求，产品路线图或 IPD 节点需要评审 | 明确业务选择、研究问题、目标人群、方法、排期和评审所需的证据 |
| 想了解市场趋势、竞品或用户现有的替代方案 | 桌面研究计划、带日期的来源清单、按同类任务与地区版本等口径对比 |
| 需要做人群细分、场景或需求挖掘、购物旅程 | 人群分层方案、用户旅程、替代做法、渠道切换与阻塞点。平台场景可区分用户、创作者和商家 |
| 要招募参与者、做预测试或对接研究供应商 | 筛选题、样本配额、预测试检查项、现场排期和供应商交付验收标准 |

#### 定性、可用性与问卷研究

| 工作场景 | Skill 可交付什么 |
| --- | --- |
| 准备深访、情境观察、日记研究或焦点小组 | 中性访谈提纲、回溯近期行为的追问、主持方案和记录表 |
| 测试原型、评估线上流程或复测改版 | 可用性任务卡、成功条件、协助规则、问题分级和复测方案 |
| 做启发式评估或已有眼动数据 | 界面问题与待验证影响，或结合已校准任务及兴趣区解读注视数据 |
| 有访谈转写、客服反馈或测试记录需要综合 | 编码表、人群间的共同点与差异、反例，以及能回查脱敏来源的证据台账 |
| 要设计和预测试问卷 | 题干与选项、跳题逻辑、编码规则、抽样方案和预测试清单 |
| 已有答卷需要清洗和分析 | 去重与缺失检查、逐题分母、分层交叉表，以及与抽样设计匹配的敏感性或不确定性说明 |

#### 用户运营、增长与决策跟进

| 工作场景 | Skill 可交付什么 |
| --- | --- |
| 新用户没完成引导，或迟迟未达成首次关键行为 | 激活漏斗、各步转化口径，以及面向完成和掉队用户的研究方案 |
| 改版后转化异常，或渠道、设备表现不一致 | 埋点和分层检查、主要掉点及待验证的解释 |
| 留存下降，或需要了解用户为什么不再回来 | 同期群与回访事件定义、基于完整观察窗口的留存结果及流失研究问题 |
| 要策划或复盘用户召回 | 从可触达到送达、打开和回访的分层漏斗，以及可比口径 |
| 要复盘活动或激励 | 活动前行为基线、结果对比、混杂因素和下一轮补数方案 |
| 要验证一个改动是否值得上线 | 原型测试或实验设计，包含分流、曝光、主指标、护栏、样本可行性与决策规则 |
| 要开产品或运营评审，或跟进研究落地 | 带证据的决策简报、行动优先级、责任角色和继续、调整或停止的回看条件 |

项目文档记录了用户研究岗位 JD 与工作流的对应关系，见压缩包中的 `docs/design-sources.md`。

### 案例实跑｜为什么新创作者没完成首次发布？

执行代理用 Skill 分析了 **120 位创作者的行为漏斗、12 行站内反馈和 4 份访谈摘录**。产品评审要决定先试测模板入口、修复提交权限反馈，还是暂缓。案例使用模拟数据。

![模拟案例的分组漏斗与问卷结果。无同类经验组进入编辑器后 32/58 完成发布，有经验组为 28/34。9 位有效答题者中有 5 位认为模板难找。](readme-assets/creator-activation.zh.png)

| Skill 发现了什么 | 这会怎样影响决策 |
| --- | --- |
| 进入编辑器后，无同类经验组 **32/58（55.2%）** 完成发布，有经验组为 **28/34（82.4%）**，相差 **27.2 个百分点**。 | 优先研究编辑阶段。漏斗能定位掉点，具体障碍需要验证。 |
| 剔除 1 条重复，再区分 1 条跳题和 1 条未答后，**5/9** 位有效答题者觉得模板难找。两份访谈记录了类似困难。 | 做一次双版本原型试测，记录用户能否在 2 分钟内无提示找到并开始使用模板。 |
| 一位受访者找到模板却在提交时遇到权限错误，另一位通过空白稿完成发布。 | 并行复现权限错误，保留空白创建路径。回看两项验证结果后再决定是否上线。 |

[中文 ZIP](user-research-workbench-zh.zip) 内 `examples/creator-activation/outputs/` 包含完整分析、决策简报和 CSV 证据台账。同一案例目录还附有原始模拟数据和复跑指南。

### 在 Codex 里使用

1. 下载 [中文 ZIP](user-research-workbench-zh.zip) 或 [英文 ZIP](user-research-workbench-en.zip)。解压后，用 Codex 打开包含 `.agents/skills/` 的项目目录。
2. 把脱敏后的用户行为明细（如 `用户行为.csv`）、用户反馈（如 `用户反馈.csv`）或访谈记录拖入 Codex 对话。也可以把文件放进项目，在指令中写明相对路径，例如 `data/用户行为.csv`。[Codex 提示词指南](https://learn.chatgpt.com/docs/prompting)
3. 在输入框选择 `user-research-workbench`，发送下面这样的指令。在 CLI 或 IDE 扩展中可输入 `$` 选择 Skill。[Codex Skills 文档](https://learn.chatgpt.com/docs/build-skills)

~~~text
请调用 $user-research-workbench，分析我刚拖入的「用户行为.csv」和「用户反馈.csv」。
统计新用户在注册后 7 天内首次完成核心操作的情况。
按注册渠道列出每一步的人数和转化率，找出最大的掉点。
结合用户反馈给出可能原因，标出还缺哪些证据。
把分析和下一步验证建议写到 research/onboarding/analysis.md。
~~~

#### 复跑随附案例

~~~text
用 $user-research-workbench 读取 examples/creator-activation/inputs/。
复算漏斗与问卷分母，结合访谈判断优先验证哪项改动，并写清反例和验证方案。
将分析报告、决策简报和证据台账保存到 research/creator-activation/。
~~~

在其他项目使用时，把解压后的 `.agents/skills/user-research-workbench/` 整个文件夹复制到项目或用户目录的 `.agents/skills/`。两个版本使用同一个 Skill 名称，按所需的手册与模板语言选择即可。

两个压缩包均包含 Skill 源码、手册、模板、模拟案例和 MIT 许可证。可选的证据台账校验使用 Python，重画图表使用 Matplotlib。
