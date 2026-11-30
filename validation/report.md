# 实际写作验收报告

**发布判定：通过（v1.0.0，2026-11-30）。** 实验 A 第四轮定点回归、理论 B 第二轮回归与双语 C 新留出测试，均通过 G1–G5。门槛见[冻结协议](<protocol.md>)，输入见[事实卡](<test-cards.md>)，原样英文产出见[首轮提交稿](<round-1-drafts.md>)。测试检查当前 Skill 在给定事实卡上能否生成可读、忠实的论文段落，不比较使用/不使用 Skill 的平均效果，也不替代作者核查。

## 首轮发现与修改

| 案例 | 原稿实质性问题 | 已写入候选 Skill 的约束 |
|---|---|---|
| A 实验 | `each calculated resonance` 将原文单个共振的统计对照扩大到每一个计算共振。色线、子图、势能面的修饰关系也容易误读；He 体系的离子图不等于 He 离子图。 | 核对量词和作用域；写清观测与计算各自的对象、条件、读图量和分辨率处理所作用的谱。 |
| B 理论 | 用电子携带的宇称信息独自解释整个积分截面对角形式；它只解释单重与三重通道之间的交叉项，非相同的总自旋投影涉及旋转不变性。正文无引文且使用 `we`，署名只在附表。 | 把因果连接词与证据逐项对照；区别一种消项的物理原因和整个表达式的充分条件；引用要进入可独立使用的复述正文。 |

## 复测与新迁移

| 用例 | 警报或验收证据 | 状态 |
|---|---|---|
| A 第二轮 | [实际稿](<round-2-a.md>) 分清势能面用于计算，但把单个共振写作 `individual calculated resonances`，并擅改比较基准为量子计算权重。核对 Margulis 正式版 p.80 后增加[事实卡澄清](<round-3-a-clarification.md>)；原始卡未改。 | G1 不通过 |
| B 第二轮 | [实际稿](<round-2-b.md>) 限定积分/分子自旋基底，区分出口宇称与总对角形式；保留模型假设、比值方向、未定义极限及正文署名。核对 p.052809-4 式 (11)、(13)–(15)，以及 p.052809-7 图 6(f)（正文一处误标 6(e)，图注和纵轴确认是 (f)）。 | G1–G5 均通过 |
| A 第三轮 | [实际稿](<round-3-a.md>) 改对单个代表性共振和实测比较基准；但 `He ion images` 可误读为 He⁺ 图像，混淆碰撞体系与被探测离子。 | G1、G4 不通过；G2、G3、G5 通过 |
| A 第四轮 | [定点回归稿](<round-4-a.md>) 仅将成像对象明确为 `the H₂⁺ images in the He system`。对照印刷 p.79 中栏，约 100 m/s 是电子反冲校正前的模糊量。其他 A1–A7 内容保留，实测偏差与奇数转动态偏好分开，正文署名清楚。 | G1–G5 均通过 |
| C 新留出 | [事实卡](<transfer-card.md>) → [实际稿](<transfer-draft.md>)。核对 pp.333–335、图 2–4：测量方法与能区、0.7 K 的约十倍比较、两种缩放及 He*–D₂ 未观测到的预测峰均有对应证据。保留范围，不称 λ = 1.15 是唯一真实势。 | G1–G5 均通过 |

## 留出文献页码

- A：Margulis et al. (2023) 本地出版版（`ref_PI/Margulis et al. - 2023 - Tomography of Feshbach resonance states.pdf`），*Science* 380, 77–81，[DOI](https://doi.org/10.1126/science.adf9888)。PDF 1–5 对应印刷 77–81。A1、A6 见 p.80 图 4；A2 见 pp.80–81；A3、A4 见 pp.77、79 图 1 和 3；A5 见 pp.78–79 图 2B；A7 见 pp.79–80。
- B：Omiste et al. (2021) 本地出版版（`ref_PI/Omiste et al. - 2021 - Coherent-control mechanisms of Penning and associative ionization in cold He  ( 2 3 S ) − He  ( 2.pdf`），*Phys. Rev. A* 103, 052809，[DOI](https://doi.org/10.1103/PhysRevA.103.052809)。B1、B5 见 PDF 7–8，图 6(f)、式 (22)；B2、B6 见 PDF 4，§II C；B3、B4、B7 见 PDF 2–4、9–10，§§II A–B、式 (5)、附录 A。
- C：Lavert-Ofir et al. (2014) 本地出版版（`review/diatomic_PI_pdfs/01_H2_HD_D2/2014_Lavert_Ofir_Narevicius_Observation_of_isotope_effect_sub_Kelvin_NatChem.pdf`），*Nature Chemistry* 6, 332–335，[DOI](https://doi.org/10.1038/nchem.1857)。PDF 1–4 对应印刷 332–335。C1 见 pp.333、335；C2–C5 见 pp.334–335，图 3–4。

复测不覆盖旧稿。A、B 的复测是回归；C 是未用于建立范文规则的新迁移例。复核者与写作者是不同模型会话，不能替代独立人类同行或科学可重复性验证。
