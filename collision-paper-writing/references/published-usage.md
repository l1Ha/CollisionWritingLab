# 已发表文献：同行怎样写冷碰撞与散射

四篇目的抽样，覆盖能量扫描实验、取向实验、反应选择性和模型计算。下列短搭配仅作定位；示范句用新写的占位模板，括号内容必须来自新稿证据。[阅读登记](<../../evidence/source-register.md>)注明读的是哪个 PDF 版本。不是期刊硬性结构或词频统计。

## 从术语、句子到段落

| ID | 从原文抽出的用法与出处 | 可迁移动作与中英示范 | 不可迁移的结论 |
|---|---|---|---|
| L01 | Henson，印刷 p.234 摘要：障碍是相对速度，方法用合束解决这项障碍，随后报告 `orbiting resonances`。 | `Merging the two beams reduces their relative velocity, allowing measurements at [collision energies].` 两束合束降低相对速度，从而测到 [碰撞能区间]。写“原来哪个变量到不了 → 新方法改变哪个量 → 实际读到了什么”，不是“新平台具有广泛潜力”。 | 把相对碰撞能写成束源温度；把 `merged-beam measurements` 说成所有低温实验的固定方法。 |
| L02 | Henson，p.236 Fig. 3：图注报分辨率并说明点与不确定度口径；p.237 区分亚势垒和垒上共振结构。 | `The peak in the ionization rate coefficient is assigned to [partial wave] by comparison with [diagnostic].` 通过与 [证据] 对比，将电离速率系数中的峰归属为 [分波]。另写归属是隧穿、量子反射，还是未定。 | 从一个峰推出唯一机制；把速率系数写成截面；把垒上量子反射统称为隧穿。 |
| L03 | Dulitz，本地 v2 p.4 Fig. 5、Table I：先给仅考虑自旋的预期，再给速率系数偏差，再提出轨道角动量投影选择；`can be explained if we assume` 挂在假设处。 | `Under [baseline assumption], the two channels would have [expected relation]. The measured rate coefficients instead [observed contrast]. Including [model ingredient] accounts for [specific discrepancy] within [stated model].` 在 [基准假设] 下呈 [预期关系]；测得的速率系数却呈 [差异]。纳入 [模型成分] 可以解释 [具体偏差]。 | 为解释而提出的假设写成独立实测；为“去防御”删除预期和实测不一致这一关键对比。 |
| L04 | Zou et al.，印刷 133401-3 Fig. 4(d) 与结论：区分可见取向差异、信号消失尺度和实验/模型可判定范围。 | `The difference between the two preparations is resolved above [range]. At [lower range], the difference is below [stated criterion].` 在 [区间] 可分辨两种制备的差异；在较低 [区间]，差异低于 [判据]。逐个核对图中趋势、拟合界限和仪器限制。 | 把不同语境的能标并成一个精确阈值；把未分辨写成严格为零。 |
| L05 | Zou et al.，133401-4–5 Fig. 5：先指出局部低值与能级接近，再 `tentatively assign`，最后说明尚需计算与测量。 | `The energy of the minimum is close to [level]. We tentatively assign it to [mechanism]; [specific test] would distinguish this assignment from [alternative, if supported].` 极小值能量接近 [能级]，暂归属为 [机制]；[具体检验] 可区分它与 [有依据的备选]。 | 把能量碰巧接近写成机制验证；凭空加入替代解释。 |
| L06 | Hickman et al.，印刷 p.1492：`within the rigid-rotor approximation` 在标题限定，正文把 `exact` 限于选定框架。 | `We solve the coupled equations within [approximation], using [specified potential and width].` 在 [近似] 下，采用 [具体势和宽度] 求解耦合方程。比较用相同输入；若势和宽度同时变化，不能把差异只归于传播算法。 | 把框架内求解写成无近似物理；沿用数值精度结论到另一个模型。 |
| L07 | Hickman et al.，p.1495：比较计算与实验的总截面后，再列潜在解释和未由该量决定的末态分布。 | `The integral cross section tests the total loss. State-resolved product measurements would test how this loss is partitioned among the exit channels.` 积分截面检验总损失；分态产物测量才检验各出口通道如何分配。 | 总量一致不验证分态分布；只有可观测量口径确实为总损失时才能这么写。 |

## 组织方式：按证据类型选，不机械照搬

- **能量扫描实验：**先说明如何改变相对碰撞能，再写实际观测量；给准直、分辨率或展宽是否改变峰位/峰形的关键条件。图注写曲线/数据来源、不确定度口径、归一化；正文说图回答的物理问题。对比 Henson Fig. 3 和 Zou Fig. 4。
- **对照检验机制：**明确基准预期与对照对象，再报告偏差方向和幅度，并把机制解释标明为推导、模型解释或待检验归属。Dulitz 把基准、偏差和假设放在同一段证据链，省去“不能声称……”的长串否定。
- **理论或数值方法：**先定适用框架，再声明实部/虚部输入、可观测量和计算精度检验。保留决定性输入和边界的简述；详细插值、装置或长推导可用主文引用指向方法、前篇或 SI。只引用查过的出处；“发表文这么排”不等于所有期刊都要求。

校对顺序：**量名与参考 → 实验/计算动词 → 对照种类 → 机制归属强度 → 章节职责**。不同论文用了相同词组，不代表它们量纲和解释相同。
