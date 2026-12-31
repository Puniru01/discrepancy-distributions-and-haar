# AIM 536 · Working papers / 工作稿总索引

**Puniru · v1.0**

The counterexample to the original sequence conjecture is due to [Wengiel §9.3, Corollary 9.11](https://arxiv.org/html/2611.24934v1#S9.SS3). These working papers investigate the attainable orders and related questions.

原序列猜想的反例归于 [Wengiel，推论 9.11](https://arxiv.org/html/2611.24934v1#S9.SS3)。本系列研究可达到的阶及其相关问题。

Use $h=\log(2+N)$ and $\ell=\log(2+h)$. For ordinary points $E_N$ is the supremum of the absolute counting error on half-open boxes anchored at zero. Normalized star discrepancy is $E_N/N$.

OpenAI models working in Codex contributed substantially to the constructions, proofs, counterchecks, computations, translation and drafting. Puniru is the publication name. The accompanying notes describe internal, AI-assisted checks. No independent human peer review, formal proof or determination of priority is claimed.

构造、推导、计算、复核、翻译与写作均有 AI 实质参与。各篇附有内部复核范围和限制。尚无外部同行评审或形式化证明，未作首创性认定。

For the shortest route to the main upper bound start with **A1**. **B1** is a separate entry point for lower bounds. **A2** uses both. **B2** and **B3** can be read independently. **B4** uses A2, B1 and B3. For **A3** and **A4**, follow the chapter tables linked below.

主线上界先读 A1，实权下界先读 B1。两篇共同支撑 A2。B2 与 B3 可分别阅读。B4 的完整结论还用到 A2、B1、B3。A3、A4 的分章目录按所需引理组织。

## A · [Star Discrepancy of Sequences and Point Sets](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0) / 序列与有限点集的星偏差

### A1 · [Star Discrepancy of Planar Sequences and Three-Dimensional Point Sets](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0/papers/planar-sequences)

[English PDF](https://github.com/Puniru01/aim-536-star-discrepancy/blob/v1.0/papers/planar-sequences/paper.pdf) · [中文札记](https://github.com/Puniru01/aim-536-star-discrepancy/blob/v1.0/papers/planar-sequences/proofs.pdf) · [Checks](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0/papers/planar-sequences/verification)

We construct one sequence of distinct, equally weighted planar points with $E_N\lesssim h^{3/2}$ at every prefix and a three-dimensional set of each size with the same bound. Every planar sequence satisfies the matching lower bound infinitely often.

**二维序列与三维有限点集的星偏差**　同一条互异等权二维序列在每个前缀达到上界。三维有限点集可指定点数。序列的匹配下界只要求无穷多次。

### A2 · [Subgaussian Discrepancy at Every Prefix of One Planar Sequence](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0/papers/moments-cubature)

[English PDF](https://github.com/Puniru01/aim-536-star-discrepancy/blob/v1.0/papers/moments-cubature/paper.pdf) · [中文札记](https://github.com/Puniru01/aim-536-star-discrepancy/blob/v1.0/papers/moments-cubature/proofs.pdf) · [Checks](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0/papers/moments-cubature/verification) · [Supplements / 分章目录](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0/papers/moments-cubature/supplement)

The same sequence works for every prefix and every $1\le p\le\infty$ with spatial $L^p$ error at most $C h\sqrt{\min(p,h)}$. For the converse take the maximum over prefixes up to $N$. The time lift yields three-dimensional cubature bounds.

**二维序列的全前缀矩估计与三维数值积分**　一条序列同时控制所有前缀、所有矩阶。匹配下界取前缀最大值。三维求积的函数类、对偶指数和自适应信息模型见补充稿。

### A3 · [A Half-Power Saving for Star Discrepancy of Sequences in Every Fixed Dimension at Least Three](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0/papers/higher-dimensions)

[English PDF](https://github.com/Puniru01/aim-536-star-discrepancy/blob/v1.0/papers/higher-dimensions/paper.pdf) · [中文札记](https://github.com/Puniru01/aim-536-star-discrepancy/blob/v1.0/papers/higher-dimensions/proofs.pdf) · [Checks](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0/papers/higher-dimensions/verification) · [Supplements / 分章目录](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0/papers/higher-dimensions/supplement)

For each fixed $s\ge3$, the upper bound is $C_s h^{s-1/2}\ell^{A_s}$ in sequence dimension $s$ and set dimension $s+1$. The iterated logarithm remains.

**固定高维序列星偏差的上界**　固定维数的一般上界。未消除双对数因子，常数与幂次均可依赖维数。此版只收录一般结论。

### A4 · [A Quantitative Lower Bound for Four-Dimensional Star Discrepancy](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0/papers/four-dimensional-lower-bound)

[English PDF](https://github.com/Puniru01/aim-536-star-discrepancy/blob/v1.0/papers/four-dimensional-lower-bound/paper.pdf) · [中文札记](https://github.com/Puniru01/aim-536-star-discrepancy/blob/v1.0/papers/four-dimensional-lower-bound/proofs.pdf) · [Checks](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0/papers/four-dimensional-lower-bound/verification) · [Supplements / 分章目录](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0/papers/four-dimensional-lower-bound/supplement)

Every four-dimensional multiset has $E_N\gtrsim h^2/\ell^{191/144}$. Every three-dimensional sequence satisfies this on infinitely many distinct prefixes.

**四维星偏差下界与三维序列推论**　四维有限多重点集及三维序列无穷多次下界。191/144 是分母中双对数的幂。三维序列最佳阶仍有缺口。

## B · [Discrepancy Distributions and Haar Inequalities](https://github.com/Puniru01/discrepancy-distributions-and-haar/tree/v1.0) / 偏差分布与 Haar 不等式

### B1 · [Empty Boxes for Arbitrary Real Weights and the Signed Small Ball Inequality in Dimension Three](https://github.com/Puniru01/discrepancy-distributions-and-haar/tree/v1.0/papers/empty-boxes)

[English PDF](https://github.com/Puniru01/discrepancy-distributions-and-haar/blob/v1.0/papers/empty-boxes/paper.pdf) · [中文札记](https://github.com/Puniru01/discrepancy-distributions-and-haar/blob/v1.0/papers/empty-boxes/proofs.pdf) · [Checks](https://github.com/Puniru01/discrepancy-distributions-and-haar/tree/v1.0/papers/empty-boxes/verification)

In dimension three arbitrary real weights give normalized supremum error at least $c h^{3/2}/N$. The signed Haar result needs a fixed positive density of critical coefficients of magnitude at least one.

**三维空盒判据、任意实权下界与有号小球不等式**　任意实权求积下界与有号 Haar 结论共用空盒判据。后一结论要求临界层有固定正比例的大系数。

### B2 · [Distributional Lower Bounds for Discrepancy in Every Fixed Dimension](https://github.com/Puniru01/discrepancy-distributions-and-haar/tree/v1.0/papers/distributional-bounds)

[English PDF](https://github.com/Puniru01/discrepancy-distributions-and-haar/blob/v1.0/papers/distributional-bounds/paper.pdf) · [中文札记](https://github.com/Puniru01/discrepancy-distributions-and-haar/blob/v1.0/papers/distributional-bounds/proofs.pdf) · [Checks](https://github.com/Puniru01/discrepancy-distributions-and-haar/tree/v1.0/papers/distributional-bounds/verification)

For fixed $d\ge2$, the discrepancy exceeds a constant times $h^{(d-1)/2}$ in absolute value on a set of measure at least $c_d>0$. Real weights and measurable missing-coordinate additions are allowed.

**各固定维数中偏差的正比例分布下界**　在固定正比例的区域上达到相应量级，无需先假设矩上界。允许任意实权和缺少一个坐标的可测加项。

### B3 · [Characteristic Functions and Geometric Means of Discrepancy in Dimensions Two and Three](https://github.com/Puniru01/discrepancy-distributions-and-haar/tree/v1.0/papers/geometric-means)

[English PDF](https://github.com/Puniru01/discrepancy-distributions-and-haar/blob/v1.0/papers/geometric-means/paper.pdf) · [中文札记](https://github.com/Puniru01/discrepancy-distributions-and-haar/blob/v1.0/papers/geometric-means/proofs.pdf) · [Checks](https://github.com/Puniru01/discrepancy-distributions-and-haar/tree/v1.0/papers/geometric-means/verification)

Uniform small-value estimates about arbitrary centers imply a geometric-mean lower bound of order $h^{(d-1)/2}$ for $d=2,3$. For $d\ge4$ the bound here is only of order $h$.

**二维、三维偏差的特征函数与几何均值**　对任意平移中心控制小值概率。几何均值在二维、三维达到相应阶，四维起只给出部分下界。

### B4 · [Counting All Small-Discrepancy Prefixes of a Planar Sequence](https://github.com/Puniru01/discrepancy-distributions-and-haar/tree/v1.0/papers/small-prefixes)

[English PDF](https://github.com/Puniru01/discrepancy-distributions-and-haar/blob/v1.0/papers/small-prefixes/paper.pdf) · [中文札记](https://github.com/Puniru01/discrepancy-distributions-and-haar/blob/v1.0/papers/small-prefixes/proofs.pdf) · [Checks](https://github.com/Puniru01/discrepancy-distributions-and-haar/tree/v1.0/papers/small-prefixes/verification) · [Supplements / 分章目录](https://github.com/Puniru01/discrepancy-distributions-and-haar/tree/v1.0/papers/small-prefixes/supplement)

For ordinary planar sequences, the maximum order of the logarithm of one plus the number of prefixes with $L^p$ discrepancy at most $B$ is $\max(B^{2/3},B/\sqrt{\max(1,p)})$ for large $B$. The supplement includes $p=0$ as the geometric mean.

**二维序列在不同矩阶下的小偏差前缀计数**　统计全部正整数前缀，在序列间取上确界。主文处理一阶至无穷阶，补充稿延拓至几何均值，并说明存在初始函数时的半径限制。
