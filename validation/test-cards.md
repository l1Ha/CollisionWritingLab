# 留出测试事实卡

测试写作材料，非语料。只使用卡内信息；不要阅读留出 PDF。写成有作者归属的学术复述，不冒充本项目新数据。卡内各项均须在同案例的成稿中覆盖；输出原生段落，不把证据编号塞进句内，另列简明主张—编号对应。

## A：实验，英文 Results 与 Discussion 各一段

来源署名用 Margulis et al. (2023)。参考总长度 220–310 英文词。

| ID | 可用事实 |
|---|---|
| A1 | 初始振动量子数 $v=1$；以稀有气体原子与转动基态分子离子的解离阈值为零，Ne–H₂⁺ 的平均共振能量为 $-28.9\pm3.6\ \mathrm{cm}^{-1}$，He–H₂⁺ 为 $-20.8\pm3.1\ \mathrm{cm}^{-1}$。不自行给 ± 指定误差类型。 |
| A2 | 统计模型对单个计算共振按总角动量与宇称允许的出口分波数加权。低末态 $j'$ 的衰变权重被低估，高 $j'$ 的被高估。 |
| A3 | 符合测量：电子动能标记 H₂⁺ 的初始振动分支 $v$；由离子得到的动能释放谱分辨游离离子的末态 $(v',j')$。释放动能由离子和中性原子分担；测的是产物衰变分布。 |
| A4 | 对离子图像做质量选择和飞行时间切片，角积分得速率分布。电子反冲校正前，He 体系离子图像被模糊约 $100\ \mathrm{m\,s}^{-1}$；不是校正后的分辨率。 |
| A5 | 对 Ne* + ortho-H₂ 的入口条件，将中性碰撞能量调至 $\ell=5$ 形状共振，优先选取总角动量 $J=4,5,6$ 的贡献。$\ell$ 不是 $J$。 |
| A6 | 图 4 将蓝色测量谱与经实验分辨率卷积的红色量子计算谱对比。He 用既有全组态相互作用势能面，Ne 用新得到的 CCSD(T)/aug-cc-pV5Z 势能面。A、B 面板是 Ne 的初始 $v=1,2$，C、D 是 He 的 $v=1,2$。 |
| A7 | 奇数末态 $j'$ 更常见。原作者归因于正、仲氢自旋异构体 3:1 的布居比；不能把布居比写成实际谱峰峰高比，也不能把奇偶偏好和 A2 的转动能量依赖混同。 |

## B：理论，英文摘要与 Methods 改写各一段

来源署名用 Omiste et al. (2021)。摘要 115–170 词；Methods 允许 80–150 词并可带一个公式。Methods 是针对下方练习底稿的改写；从卡片补上底稿缺的成立条件，不引入新物理。

| ID | 可用事实 |
|---|---|
| B1 | 旋转的 $\lvert1,1\rangle_A\lvert1,0\rangle_B$ 制备，碰撞能 $E/k_B=100\ \mu\mathrm K$ 下，计算的 $\sigma_{\mathrm{AI}}/\sigma_{\mathrm{PI}}$ 约为 0.165 至 0.22，最大值比最小值高约 33%。不是 33 个百分点，不是某一单独截面的增幅。 |
| B2 | 原子自旋制备的相对相位改变耦合分子自旋通道布居。积分截面在分子自旋基底为对角形式；电子带走与入口宇称有关的区别，使单重与三重路径的完整出口态可区分。 |
| B3 | 两个亚稳玻色 ${}^{4}\mathrm{He}^{*}(2\,{}^3S)$ 原子；散射计算。PI 产物是 He + He⁺ + e⁻，AI 是 He₂⁺ + e⁻。 |
| B4 | 转动原子近似：自旋随核间轴转动，不处理碰撞中的动态自旋重取向。不同总自旋态间的弱磁偶极–偶极耦合也忽略。 |
| B5 | $S=0,1$ 单重和三重态贡献自电离；在此模型中 $S=2$ 五重态自旋禁阻。未旋转的 $\lvert1,1\rangle_A\lvert1,1\rangle_B$ 只布居五重态，两截面计算值均为零，比值未定义。 |
| B6 | 两自旋 1 原子制备用 Clebsch–Gordan 系数耦合得到 $c_{S\bar M}$，其中 $S$ 为总自旋，$\bar M$ 为其投影；对每个产物 $X=\mathrm{AI},\mathrm{PI}$，$\sigma_X(E)=\sum_{S,\bar M}\lvert c_{S\bar M}\rvert^2\sigma_S^X(E)$。 |
| B7 | 入射光学势虚部 $-i\Gamma_t(R)/2$ 描述自电离；PI 出口为离子连续态，AI 出口为离子束缚态。 |

**待改 Methods（为测试新拟，并非原文）：**

> The procedure should be understood with the qualifications of the model kept in mind. For the purposes of this calculation, the rotating-atom approximation was used to let the spins follow the internuclear axis, and weak magnetic dipole–dipole coupling was neglected. We then used Clebsch–Gordan coefficients to express the atomic preparations in the molecular spin basis. The cross sections were obtained by weighting the spin-resolved results by the corresponding populations, within the scope of the assumptions already stated.
