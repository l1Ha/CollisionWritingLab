# 同行术语与常用搭配

语言选择随物理定义变化。以下是领域术语和建议译法，不是对已发表论文做过频次统计的榜单。引用范文须核对原文；缩写在摘要或正文首次出现时按期刊习惯独立定义。项目依据见下方，修订证据见[案例库](local-revisions.md)。

## 词：先分清是什么量

| ID | 英文 | 中文 | 同行需要分清什么 |
|---|---|---|---|
| T01 | Penning ionization (PI); associative ionization (AI) | 潘宁电离；缔合电离 | 根据产物区别解离的原子离子与束缚分子离子；明确稿件是否把 PI 狭义用于非缔合分支。AI 在正文中不指人工智能。 |
| T02 | entrance channel; exit channel | 入射通道；出射通道 | 给定电子态、阈值和角动量标签，不能把入射通道编号当成出射态。 |
| T03 | collision energy; electron kinetic energy; ion recoil energy | 碰撞能；电子动能；离子反冲能 | 明确能量零点、参考系和单位；不要笼统写 `energy`。 |
| T04 | local complex potential (LCP); optical potential | 局域复势；光学势 | 给出势的符号约定及虚部代表的损失范围；并非所有光学势都对应同一组通道。 |
| T05 | autoionization width; decay rate | 自电离宽度；衰减率 | 宽度 Γ 是能量；在相应模型约定下 Γ/ℏ 才是速率。入口 Γ(R)、共振极点宽度及谱峰半高全宽不得混称。 |
| T06 | shape resonance; centrifugal barrier | 形状共振；离心势垒 | 尖峰提示待指认的结构；共振归属应给独立散射分析或其他足够的证据。保留原稿采用的中译，但全篇一致。 |
| T07 | partial wave; partial-wave fraction | 分波；分波占比 | 指明入口还是出口、求和或积分范围、分母。分波占比不自动等于反应分支比。 |
| T08 | differential cross section (DCS); relative differential signal | 微分截面；相对微分信号 | 说明对立体角还是极角微分、是否积分掉其他变量、是否绝对标定。归一化形状不等于绝对截面。 |
| T09 | branching fraction; branching ratio | 分支分数；分支比 | 两者在文献中未必严格区分，公式应写出分母，例如相对总产率还是相对另一分支。 |
| T10 | unitarity deficit; flux-closure residual | 幺正亏损；通量闭合残差 | 前者是散射通量损失的量，后者是比较通量收支后的误差；解释参与比较的通道集合。`unitarity` 不译为“单重”。 |
| T11 | absorbing boundary; complex absorbing potential (CAP) | 吸收边界；复吸收势 | 数值边界吸收与模型中的物理自电离损失分开叙述、分别记账。 |
| T12 | threshold law; crossover energy scale | 阈值定律；过渡能标 | 区分对照理论定律与有限窗口的幂律拟合；注明拟合区间及用的量是截面还是速率系数。 |
| T13 | nodal pattern; angular minimum | 节点图样；角分布极小值 | 非零极小不必是数学意义上的节点；若与 Legendre 节点比较，交代其他分波、能量平均和模型前提。 |
| T14 | continuum-free; electron-integrated ion distribution | 无显式连续态；对电子自由度积分后的离子分布 | 前者是方法简写，不表示物理上没有连续态；后者指积分了什么，不能省略为“边缘分布”却不交代变量。 |
| T15 | center-of-mass frame; laboratory frame | 质心系；实验室系 | 与 VMI 等实验比较前核对参考系、速度投影和探测响应；二者不直接等价。 |

## 短语：用同行认识的动词和名词搭配

| ID | 推荐用法 | 中文表达 | 适用条件或常见错误 |
|---|---|---|---|
| P01 | `resolve the signal into entrance partial-wave contributions` | 将信号分解为各入射分波的贡献 | 只对实际可分解的量使用；相干角分布通常含交叉项。 |
| P02 | `tunnel through the centrifugal barrier` | 隧穿离心势垒 | 在讨论亚势垒分波内区可达性时用；别写成任何能量都“only by tunneling”。 |
| P03 | `assign the feature to an ℓ = [n] shape resonance` | 将这一结构归属为 ℓ = [n] 的形状共振 | 写出实际指认依据；不要把峰高或“很尖”本身当作证据。 |
| P04 | `track the resonance across collision energies` | 随碰撞能变化追踪共振特征 | 若比较的是不同分波的峰，改用 `follow the sequence of resonant peaks`，不要暗示同一个共振随扫描移动。 |
| P05 | `compare the spectra at the resonance and at a nearby off-resonant energy` | 比较共振与邻近离共振能量下的谱 | 是有信息的物理对照；说明怎么选控制点及是否保持其余条件一致。 |
| P06 | `normalize each profile to its peak value` | 将每条曲线分别除以各自峰值 | 峰归一化只比较形状，不支持强度比较；不同于面积归一化或共同尺度。 |
| P07 | `average the signal over the collision-energy distribution` | 对碰撞能分布加权平均信号 | 报权重、宽度及先平均还是先归一化；不等于对产物能量积分。 |
| P08 | `repeat the calculation with the same width function for both channels` | 两通道采用相同宽度函数重算 | 用于说清控制变量，比 `perform an ablation` 易读；只移除“宽度设定不同”这一因素。 |
| P09 | `identify a pole of the elastic S matrix` | 识别弹性 S 矩阵极点 | 只有做过极点分析才用；相移和 Wigner 时间延迟分别列为相应证据。 |
| P10 | `check convergence with respect to the radial grid and the partial-wave cutoff` | 检验径向网格与分波截断下的收敛性 | 报受检物理量和变化幅度；不用 `the production run is robust` 代替。 |
| P11 | `recover the threshold scaling over [range]` | 在 [范围] 内得到阈值标度 | `recover` 需要已知理论/基准；没有就写 `fit` 或 `follows [scaling] over [range]`。 |
| P12 | `broaden the incident wave packet in energy` | 加宽入射波包的能量带宽 | 区分波包本身的带宽与后处理用的积分窗口或仪器分辨率。 |
| P13 | `attribute the residual to [tested contribution]` | 将残差归因于 [已检验的贡献] | 若只见趋势，改为 `is consistent with` 并指出不可区分的解释。 |
| P14 | `include the detector response in the comparison` | 比较时纳入探测器响应 | 说明是角分辨率、速度响应还是接受度；未建模可写为实验比较的条件。 |
| P15 | `integrate over the unobserved electron variables` | 对未观测的电子变量积分 | 连续变量积分、离散指标求和；明确剩下的变量和测度。 |
| P16 | `the peak lies close to the elastic-resonance energy` | 峰位靠近弹性散射给出的共振能量 | 无法支持严格重合时别用 `coincides with`；可报告偏移和分辨率。 |

术语纠错参考学位论文审阅指南（`Thesis/v3/WRITING_REVIEW_GUIDE.md#L42-L75`）；领域搭配和口径对照参考写作手册（`AIGuide/PAPER_WRITING_PLAYBOOK.md#L51-L83`）和形状共振改稿记录（`Tunling/article/paragraph_flow_review.md#L47-L89`）。上表是综合建议，不把这些本地指南中的比例或禁词当作期刊规定。
