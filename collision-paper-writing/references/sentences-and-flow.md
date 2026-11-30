# 句子、段落与论文结构

下列英文和中文为可适配的示范改写，不是论文引文；方括号为须从新稿证据补齐的变量。真实修订另见[案例库](<local-revisions.md>)。

## 句子：先落下主张，再给足限定

| ID · 用途 | 容易读岔的写法 | 可用英文 | 对应中文与边界 |
|---|---|---|---|
| S01 · 撤掉虚设反驳 | `We do not claim that the treatment is fully general.` | `We describe each entrance channel by a single adiabatic potential.` | 每个入射通道采用一条绝热势能曲线描述。仅在确为该模型时用；说明近似，而非为“普适性”辩解。 |
| S02 · 给出图中量 | `The curves are not absolute cross sections and should not be interpreted as such.` | `Each angular profile is scaled to its own maximum.` | 每条角分布曲线按各自峰值归一化。若同图另有绝对值，图注补一句区分；归一化是绘图变换，无绝对标定则还需在方法定义原始信号。 |
| S03 · 报直接比较 | `The node structure appears to potentially be less clear after averaging.` | `Collision-energy averaging makes the minima shallower, but they remain distinguishable over [range].` | 对碰撞能进行平均后，极小值变浅，但在 [范围] 内仍可分辨。两项结果均需图或度量支持；不能把这里的数值平均写成已完成实验。 |
| S04 · 报定量边界 | `The spectra are reproducible to [x]%.` | `At [energy], the normalized recoil-energy spectrum differs from the [reference energy] profile by [value] in total-variation distance.` | 在 [能量]，归一化反冲能谱与 [参考能量] 谱形间的总变差距离为 [数值]。交代参考与距离定义；不把积分距离误写为逐点相对误差。 |
| S05 · 保留真实对照 | `The pattern is not universal.` | `Near the assigned resonance, [partial wave] dominates the energy-integrated signal. At the nearby control energy, several partial waves contribute appreciably.` | 已指认共振附近，[分波] 主导出射能量积分信号；邻近对照能量上多个分波均有明显贡献。若未定量比较贡献，用更客观的结果描述。 |
| S06 · 限定模型推论 | `The emitted electron always conserves the nuclear partial wave.` | `With s-wave electron emission in this model, the nuclear partial wave is conserved during ionization.` | 该模型将发射电子处理为 s 波，电离前后的核分波相同。把前提留在推论旁；还须核对模型是否含额外角动量耦合。 |
| S07 · 证据支持机制 | `The high short-range density proves the origin of the angular pattern.` | `The increased short-range density supports enhanced ionization through the resonant partial wave. The angular pattern also depends on the exit-channel overlap and the relative partial-wave phases.` | 短程概率密度的增大支持共振分波增强电离的解释；角分布还取决于出射通道重叠和分波相对相位。第一个动词保留解释性质，第二句把另两项条件讲清楚。 |
| S08 · 如实交代局限 | `Our results do not imply experimental applicability.` | `Comparison with laboratory-frame images requires folding the center-of-mass angular distribution with the experimental velocity and detector response.` | 与实验室系图像比较时，需要计入速度分布和探测器响应。具体写已知缺项，别以清单替代真正计算；没做就不能写成已纳入。 |
| S09 · 说清收敛检查 | `Production results were robust to the grid.` | `Increasing the radial grid extent from [a] to [b] changed the peak position by [difference].` | 径向网格外边界从 [a] 增至 [b] 时，峰位改变 [差值]。这里是网格范围，不是网格间距；不要由一个量的稳定性推断全部量都收敛。 |
| S10 · 单个适度 hedge | `This could potentially suggest that X might explain the shoulder.` | `The shoulder is consistent with [mechanism]. The present spectra do not distinguish it from [supported alternative].` | 谱肩与 [机制] 相符。现有谱不能将其与 [有依据的替代机制] 区分。若没有真实竞争解释，第二句不用凭空补；若确有，保留必要的否定。 |
| S11 · 分清实测与预测 | `We observe the predicted ion angular distribution.` | `The calculation predicts [feature] in the center-of-mass ion angular distribution.` | 计算预测质心系离子角分布具有 [特征]。若写的是实验测量，另报测量对象与条件。 |
| S12 · 给出负结果 | `The signal changed little, suggesting that the effect is absent.` | `The difference remains below [resolution or tolerance] over [range].` | 在 [范围] 内，差异低于 [分辨率或容差]。低于可分辨限不是严格为零，也不是删掉负结果的理由。 |

## 段落：让每句话接得上

### F01 · 结果段：从共振归属到角图案

**教学习作，非源文。** 症状：先介绍每个面板，再把相移、节点、实验可能性塞进一个长句；看完仍分不清用什么指认共振。采用下面结构时，各句须有本稿证据。

> Elastic scattering identifies a shape resonance in the ℓ = [n] entrance partial wave at [energy]. At this energy, the ℓ = [n] contribution dominates the exit-energy-integrated ionization signal. The calculated ion angular profile then has minima near the zeros of [reference angular function]. At the nearby off-resonant energy, several partial waves contribute and the minima no longer follow that pattern.

> 弹性散射分析将 [能量] 处的结构归属为入射 ℓ = [n] 形状共振。在该能量，ℓ = [n] 分波主导出射能量积分后的电离信号。计算所得离子角分布的极小值靠近 [参考角函数] 的零点。在邻近离共振能量，多个分波均有贡献，极小值的位置不再遵循这一图样。

信息顺序：**独立归属 → 同能量下的分波贡献 → 角分布特征 → 同量的离共振对照**。角分布用于检验对应关系，不能倒过来当成唯一的共振归属证据。面板编号、绘图线型和归一化细节由图注交代。

### F02 · 段与段之间：由角分布进入机制

> The angular comparison links the minima to the independently assigned entrance partial wave. To explain why this wave dominates the ionization signal, we next examine its radial probability density in the region where the autoionization width is appreciable.

> 上述角分布对照表明，极小值的位置与独立指认的入射分波相对应。为解释该分波为何主导电离信号，下面考察自电离宽度不可忽略的径向区间内的概率密度。

只在过渡处回扣已经得到的结果，不重报节点数、峰能量和全套证据。下一段必须展示径向证据；如果只做了势垒示意，不能声称已比较概率密度。不要为了套“已知到新知”每句都以 `This` 开头；直接复现关键术语通常更明确。

### F03 · 方法段：按物理量定义组织，不照抄执行顺序

> We calculate [quantity] from [input/model]. Here, [symbol] denotes [physical meaning and unit]. For comparison with [observable], we integrate the calculated signal over [variables] and normalize it by [denominator]. We assess convergence by varying [control] and tracking [observable].

> 根据 [输入或模型] 计算 [物理量]，其中 [符号] 表示 [含义与单位]。为与 [观测量] 比较，对计算信号的 [变量] 积分，再以 [分母] 归一化。改变 [控制参数]，检查 [观测量] 的收敛性。

把规范化、数学含义和收敛对象写在这里。输入文件名、内部数组、临时调参过程放在内部记录；可复现所需的数值参数、算法和容差留在 Methods 或 SI。

### F04 · 全稿：章节各司其职

| 章节 | 同行期待读到什么 | 本领域常见错误与处理 |
|---|---|---|
| 标题与摘要 | 体系和物理问题；核心方法；最关键结果和适用条件 | 先报发现再说意义；预测别写成观测；别在摘要发明术语或罗列所有结果。 |
| 引言 | 已知现象 → 先例解决了什么 → 尚未回答的具体问题 → 本文怎样检验 | 按证据功能安排文献：如共振归属、短程损失与角分辨先例。别把已有观测手段包装成首创。 |
| 理论与方法 | 体系、通道/边界条件、模型输入、观测量定义、收敛和比较设计 | 相对或绝对、哪种能量、哪种归一化必须可查；长推导、势函数表和次级扫描可移 SI。 |
| 结果 | 问题 → 关键图/数值 → 对照 → 能支持的局部结论 | 先全局规律或代表例二选一，随后用独立归属、邻近对照或分辨率测试推进。面板清单放图注。 |
| 讨论 | 机制解释、与文献关系、适用边界、怎样检验 | 一个局限必须说清它影响哪个推论；实验响应检验和理论耦合扩展可分段。避免重复结果或对每句加免责声明。 |
| 结论 | 直接回答引言问题，给最有把握的贡献 | 不新增事实、不把同族模型的复现说成跨体系统计规律。 |
| 图注 / SI | 图注独立识别面板、变量、单位、参考系、归一化；SI 支撑复现和次级检验 | 只靠 SI 才知道图中是相对信号，属于正文/图注定义缺失；关键主张所需的决定性证据不能只藏在 SI。 |

结构验收：引言每个问题能在 Results 找到答案，Discussion 能指出答案的成立条件。删去任一段若不影响主张、证据、定义或过渡，该段很可能不必保留。结构是菜单，不是固定段数、占比或强制小标题。
