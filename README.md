# Discrepancy Distributions and Haar Inequalities

**AIM 536 · B · 偏差分布与 Haar 不等式**  
Puniru · Working papers · v1.0 · 31 December 2026

[All eight papers / 双语总索引](INDEX.md) · [Star Discrepancy of Sequences and Point Sets](https://github.com/Puniru01/aim-536-star-discrepancy/tree/v1.0) · [Citation](CITATION.cff) · [Changes](CHANGELOG.md)

The counterexample to the original sequence conjecture is due to [Wengiel §9.3, Corollary 9.11](https://arxiv.org/html/2611.24934v1#S9.SS3). These working papers investigate the attainable orders and related questions.

原序列猜想的反例归于 [Wengiel，推论 9.11](https://arxiv.org/html/2611.24934v1#S9.SS3)。本系列研究可达到的阶及其相关问题。

| Paper | English | 中文证明札记 | Checks |
|---|---|---|---|
| [B1](papers/empty-boxes/) | [Empty Boxes for Arbitrary Real Weights and the Signed Small Ball Inequality in Dimension Three](papers/empty-boxes/paper.pdf) | [三维空盒判据、任意实权下界与有号小球不等式](papers/empty-boxes/proofs.pdf) | [Review](papers/empty-boxes/verification/) |
| [B2](papers/distributional-bounds/) | [Distributional Lower Bounds for Discrepancy in Every Fixed Dimension](papers/distributional-bounds/paper.pdf) | [各固定维数中偏差的正比例分布下界](papers/distributional-bounds/proofs.pdf) | [Review](papers/distributional-bounds/verification/) |
| [B3](papers/geometric-means/) | [Characteristic Functions and Geometric Means of Discrepancy in Dimensions Two and Three](papers/geometric-means/paper.pdf) | [二维、三维偏差的特征函数与几何均值](papers/geometric-means/proofs.pdf) | [Review](papers/geometric-means/verification/) |
| [B4](papers/small-prefixes/) | [Counting All Small-Discrepancy Prefixes of a Planar Sequence](papers/small-prefixes/paper.pdf) | [二维序列在不同矩阶下的小偏差前缀计数](papers/small-prefixes/proofs.pdf) | [Review](papers/small-prefixes/verification/) |

Use $h=\log(2+N)$ and $\ell=\log(2+h)$. For ordinary points $E_N$ is the supremum of the absolute counting error on half-open boxes anchored at zero. Normalized star discrepancy is $E_N/N$.

## Reading guide

B1 derives a real-weight cubature bound and a signed Haar inequality from one criterion. Its Haar hypothesis concerns a positive fraction of the critical shell. B2 gives positive measure at a large discrepancy scale in every fixed dimension. B3 controls small values about every center, allowing logarithmic integration. Its full geometric-mean bounds concern dimensions two and three. B4 counts small prefixes across the whole sequence. Its [supplement](papers/small-prefixes/supplement/) treats geometric means.

B1 的有号 Haar 结论要求临界层有正比例大系数。B2 证明偏差达到相应量级的区域具有正比例。B3 控制任意中心附近的小值概率，进而处理几何均值。B4 统计整个序列中满足阈值的前缀总数。

## Status and reuse

OpenAI models working in Codex contributed substantially to the constructions, proofs, counterchecks, computations, translation and drafting. Puniru is the publication name. The accompanying notes describe internal, AI-assisted checks. No independent human peer review, formal proof or determination of priority is claimed.

构造、推导、计算、复核、翻译与写作均有 AI 实质参与。各篇附有内部复核范围和限制。尚无外部同行评审或形式化证明，未作首创性认定。

For exact statements and proofs, use the English manuscript together with its listed supplements and cited inputs. Each paper directory has a BibTeX record and a guide to the evidence. Cite the [v1.0 snapshot](https://github.com/Puniru01/discrepancy-distributions-and-haar/tree/v1.0) for this edition. See [rights and attribution](RIGHTS.md).

## Rebuilding and checking

The English files are standalone pdfLaTeX sources. Compile each twice in its own directory. Compile the Chinese notes twice with XeLaTeX, CTeX and the Fandol fonts. TeX Live 2019 was used for this edition. The commands for the two main files are

    pdflatex -no-shell-escape -halt-on-error paper.tex
    xelatex -no-shell-escape -halt-on-error proofs.tex

Use the chapter filename in place of paper.tex for each supplement. No shell escape or network access is required. Local TeX versions, fonts and timestamps can change PDF bytes. To check the distributed files before rebuilding, run the following from the repository root on a system with GNU coreutils.

    sha256sum -c SHA256SUMS

[SHA256SUMS](SHA256SUMS) covers every distributed file except itself. The manifest checks file integrity only.
