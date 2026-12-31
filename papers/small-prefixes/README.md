# B4 · Counting All Small-Discrepancy Prefixes of a Planar Sequence

Puniru · Working paper · v1.0 · [Series index](../../INDEX.md)

[English PDF](paper.pdf) · [TeX](paper.tex) · [中文证明札记](proofs.pdf) · [中文源码](proofs.tex) · [Technical supplements](supplement/)

[Proof checks and limitations](verification/) · [BibTeX](citation.bib)

## Statements and scope

Use $h=\log(2+N)$ and $\ell=\log(2+h)$. For ordinary points $E_N$ is the supremum of the absolute counting error on half-open boxes anchored at zero. Normalized star discrepancy is $E_N/N$.

For ordinary planar sequences, the maximum order of the logarithm of one plus the number of prefixes with $L^p$ discrepancy at most $B$ is $\max(B^{2/3},B/\sqrt{\max(1,p)})$ for large $B$. The supplement includes $p=0$ as the geometric mean.

Other papers used in the proof include [B1 · Empty Boxes for Arbitrary Real Weights and the Signed Small Ball Inequality in Dimension Three](https://github.com/Puniru01/discrepancy-distributions-and-haar/tree/v1.0/papers/empty-boxes), [A2 · Subgaussian Discrepancy at Every Prefix of One Planar Sequence](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0/papers/moments-cubature), [B3 · Characteristic Functions and Geometric Means of Discrepancy in Dimensions Two and Three](https://github.com/Puniru01/discrepancy-distributions-and-haar/tree/v1.0/papers/geometric-means). Compare [Tijdeman and Wagner](https://doi.org/10.1007/BF01540851). This is a global count over dates. The spatial norms integrate over anchors. The estimates do not prescribe the exceptional dates of an individual sequence.

## 二维序列在不同矩阶下的小偏差前缀计数

统计全部正整数前缀，在序列间取上确界。主文处理一阶至无穷阶，补充稿延拓至几何均值，并说明存在初始函数时的半径限制。 中文稿说明证明路线和核查要点。完整陈述、证明及补充引理见英文稿与配套材料。

OpenAI models working in Codex contributed substantially to the constructions, proofs, counterchecks, computations, translation and drafting. Puniru is the publication name. The accompanying notes describe internal, AI-assisted checks. No independent human peer review, formal proof or determination of priority is claimed.
