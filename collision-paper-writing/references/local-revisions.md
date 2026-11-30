# 本项目修订案例

引文为短摘录，省略号表示截短。**版本对照**表示列出的文字确实在对应版本里；**日志记录**是日志所报的改动；**稿件用法**只有确认过的落稿；**审阅建议**不代表实施。旧稿中的数值、定义和模型只用来理解该案例。版本对照涉及新证据时，不能当作纯语言替换。

| ID · 状态 | 原写法 → 修改 / 用法 | 可迁移的做法 |
|---|---|---|
| R01 · 版本对照 | “exhibits seven distinct nodes” 形状共振 v40:224（`Tunling/article/main_v40.tex#L224`） → “exhibits seven pronounced angular minima” 形状共振正文:237（`Tunling/article/main.tex#L237`） | 曲线谷值不必为零，称极小值；理想参考函数的零点才称节点。 |
| R02 · 版本对照 | “provides a new observable for diagnosing an entrance-channel shape resonance” v31:40（`Tunling/article/main_v31.tex#L40`） → “may thus provide a complementary means of identifying the entrance partial wave associated with a shape resonance” v32:49（`Tunling/article/main_v32_figclean.tex#L49`） | 把贡献落在已有角分布能补充哪项信息：指认与共振相关的入射分波。独立识别共振仍由弹性散射分析承担。 |
| R03 · 版本对照 | “This spatial overlap establishes the dynamical origin …” v31:201（`Tunling/article/main_v31.tex#L201`） → “The entrance-channel wavefunction enhancement supports the interpretation …” v32:265（`Tunling/article/main_v32_figclean.tex#L265`） | 写出支持解释的具体证据；径向密度不能单独决定角分布，后者还依赖出射重叠与分波相干叠加。 |
| R04 · 版本对照 | “The PI amplitude … samples the entrance wave where … is large.” v31:201（`Tunling/article/main_v31.tex#L201`） → “The results above establish a correspondence … To clarify its physical origin, we now examine …” v32:255（`Tunling/article/main_v32_figclean.tex#L255`） | 机制段先回扣上段的分波与角分布关系，再提出为什么检查短程径向波函数。出场顺序比 `Moreover` 更能解决跳跃。 |
| R05 · 审阅建议；另有稿件用法 | “while our results are limited to single-surface calculations” → “within the single-surface model adopted here” 纯电离审阅记录:239（`PurePI/docs/archive_audits/DEFENSIVE_WRITING_AUDIT.md#L239`）。在用稿实际写的是 “Each channel is described by a single adiabatic potential.” 纯电离摘要:50（`PurePI/main_aip.tex#L50`） | 写明**每个通道**做了什么近似，读者不必从让步从句反猜。旧审阅的强动词频数及禁词要求不作为本 Skill 的判据。 |
| R06 · 历史版本对照 | “It is not the claim that spectra at all collision energies are identical, nor that different electronic channels share one universal spectrum.” 纯电离历史 v1:31（`PurePenningIonization/legacy/main_v1.tex#L31`） → “a working label for this channel-specific threshold spectral regime” 历史 v2:30（`PurePenningIonization/main_v2.tex#L30-L33`） | 先定义特定通道的阈值区间，再说归一化谱形趋稳而绝对强度随通道而异。定义替代连续否定；仓库旧称不当成领域规范。 |
| R07 · 历史版本对照，检验改变 | “the integrated adjacent-spectrum distance …” 历史 v1:80（`PurePenningIonization/legacy/main_v1.tex#L80`） → “We quantify convergence relative to the lowest-energy sampled reference” 历史 v2:257（`PurePenningIonization/main_v2.tex#L257-L275`） | 相邻点差异小与接近固定参考不是同一件事。报参考能量并保留其是有限样本、不是数学极限证明的边界。 |
| R08 · 历史日志与稿件用法，数值和度量均有变更 | 历史修订曾用 “shape reproducibility within 0.02%” 摘要修订记录:35（`PurePI/docs/archive_audits/ABSTRACT_REVISION_FINAL.md#L35-L45`）。在用稿明确写 “within 0.41% of their … references in total-variation distance” 纯电离摘要:50（`PurePI/main_aip.tex#L50`），正文:343（`PurePI/main_aip.tex#L343-L348`）给出定义。 | 百分数必须告诉同行比较的是哪两个分布、用什么距离；不要把积分距离说成逐点误差或实验重复性。不可互换两版本数字。 |
| R09 · 日志记录与稿件用法 | 修订记录删除重复的 “does not establish / not a statement / not a first-principles prediction” NATD 日志:64（`NATD/references/docs/revision_log.md#L63-L68`）。正文写 “The explicit continuum covers dissociative products in …” NATD 正文:485（`NATD/main.tex#L485`）。 | 声明显式连续态覆盖哪些解离产物和能窗，再解释它与模型总损失的差别。不把所有窗外差额都归为缔合产物。 |
| R10 · 稿件用法，非逐字改写 | 内部描述 `psi2_accum(E_exit, R)` 波包项目状态:9（`Pro_NATD/STATUS.md#L9-L11`）；正文 “We extract the energy-normalized partial-wave transition amplitude” NATD 正文:150（`NATD/main.tex#L150-L154`）。 | 数组是出口波函数的傅里叶累积；跃迁振幅是经渐近区匹配提取的结果。改成物理描述时必须补提取步骤，不能仅给数组换名。 |
| R11 · 日志记录 | “本章不从现有扫描推断任何线性关系、普适斜率或通道无关的分配系数” → “通道间的分配系数在本章按逐通道计算给出，不作跨通道的普适性外推” 论文修订日志:3190（`Thesis/v3/alog/alog_fix.md#L3190-L3196`）。 | 先说结果怎么得到；如果正面句已经明确逐通道，且上下文无外推误读，可省后半句。 |
| R12 · 日志记录 | “空固 / 体固” → “空间固定坐标系（空间固定系）”与“分子连体坐标系（连体系）” 论文术语修订:3539（`Thesis/v3/alog/alog_fix.md#L3537-L3541`）。 | 不使用组内简称作术语。读者首次出现即可辨明坐标系，随后可用已定义的简称。 |
| R13 · 代码依据的写作建议 | `asymptotic region energy after shift` Kr–Rb 代码:62（`Pro_Kr_Rb/src/BMOD_LinkPot_Mass.f90#L60-L65`） → 建议 “The energy zero for each radial potential is set at the outermost grid point.” | 代码减去的是网格末点势能；别写成已精确找到无限远阈值。建议未写入原稿。 |
| R14 · 审阅建议 | “contributions by multiple partial waves” → “contributions from multiple partial waves” 形状共振语言审阅:212（`Tunling/article/paragraph_flow_review.md#L212`）。 | `from` 明确贡献来源；先确认稿件说的是分波贡献还是不同分波之间的干涉。 |

## 段落级案例：引言与结果承担不同工作

形状共振逻辑审阅:37（`Tunling/article/paragraph_flow_review.md#L35-L45`）记录，引言先交代已发表的角分辨先例，再提出具体问题：角图样能否辨认**独立确定**的共振入射分波。结果把势函数及输入移回方法与 SI，依次给出全能区图样、代表性共振与邻近对照、能量平均和径向机制；讨论再分开实验检验和理论扩展。详见审阅总结:195（`Tunling/article/paragraph_flow_review.md#L193-L203`）。可复用的是每段的论证任务，不是它们的固定顺序。
