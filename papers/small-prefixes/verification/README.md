# Proof review for B4 and its geometric-mean supplement

This is an internal AI-assisted review of the planar arguments. The two papers remain research manuscripts. They have no external certification or formal proof attached.

## Dependencies

- The main paper adapts the proof of B1, Theorem 1.1, specifically the conditional density comparison and the two-bit estimates in equations (7), (8), (11) and (12). The density of active time levels can be small, so the global density hypothesis of that theorem would be insufficient here.
- The stopped density follows the proof of A2.1, Theorem 1.1, Section 2. The reverse count uses the ordinary sequence of A2, Theorem 1.1. The verification here checks how the statements are used and does not rederive the construction of that sequence.
- The supplement uses the tree and clock from B4, Sections 2 and 3, and Corollary 1.2. It applies B3, Theorem 1.1, equation (3), to differences and to individual prefixes. It also adapts B3, Sections 2–4, to the sparse family of active intervals.

## Main checks

1. The covering intervals at each scale have exactly the length required at the next smaller scale. Two high bins whose indices differ by five leave a gap of at least one eighth of the diameter. Each subtree has diameter at most one quarter of the diameter of the joined tree. The binomial recurrence and the sum over doubling scales introduce no dependence on the span of the dates.
2. A pending branch is determined by the previous bits. Its assigned depth increases by at least two at the next branch. A skipped bit has no effect on later choices. Every path has exactly the prescribed number of active bits, even when their positions depend on the path.
3. A rectangle marked at a parent excludes all sites needed for a descendant. The time difference removes the fixed initial function. Spatial mixed differences remove the varying univariate terms. The endpoint calculation gives the absolute lower bound 1/1024 and the later errors form a summable geometric series.
4. For a fixed path, the number of spatial depth pairs is R, whereas the active time count is k. Each axis uses distinct depths, so each bit enters at most two quarter tests. The entropy loss is controlled by k, which is at most R. The resulting gain divided by the norm of the corrected score sum stays bounded below for all k, including one.
5. The correction spaces contain every later marked rectangle indicator. The Euler equations preserve their masses. Dividing the running density squared by the second-moment factor raised to the running active count gives a supermartingale. The final divisor is deterministic. Keeping the binary entropy of the discarded set small is important when there is only one branch.
6. The two signs can have different witnesses on a finite test set. Taking the union of exceptional dates separately for each sign and each dyadic threshold yields a common set for all moment orders. The direct probability tail in Section 5 requires the stated second-moment hypothesis. The sharp count concerns the logarithm of one plus the count.

## Checks on the supplement

The total length of active intervals counted with multiplicity is k. The same multiplicity gives the lower bound on the sum of squared section means. Relative-depth oscillation of the centered time factor decays geometrically, so the martingale error is uniform in the unused levels. In the separated case, the logarithm of each gap is at least the cube of the parameter a. In the clustered case the scale R is at most a constant times that cube. Combining this with the tree estimate gives k at least a constant times the square root of a. These bounds give the two required probability estimates.

An arbitrary fixed initial function can cancel the discrepancy on a different positive-area set at each date. The supplement includes a bounded example. The estimate for all radii and the geometric mean of the absolute discrepancy require the stated zero initial function. The result with a general initial function uses radii at least one and adds one inside the logarithm.

## Finite checks

An additional enumeration checked the covering product on all 196,605 nonempty subsets across three 16-element lists. The lists were the integers 1 through 16, the list below, and one plus 256 times every four-digit base-four integer with digits in {0,1}, allowing leading zeros.

    1, 2, 3, 6, 17, 18, 20, 35, 56, 124, 258, 262, 2049, 4193, 8200, 65535

For each subset, the maximum separated size at each of R = 1, 2, 4, 8 was computed by comparing that subset with its single-element deletions. Larger scales contribute one for these lists. The product bound and the upper bound on each separated size held throughout.

For R = 8, the eight leaf offsets were 256 times (0, 1, 4, 5, 64, 66, 80, 82). Enumeration of all 65,536 input words and their proper prefixes checked activity, branch counts, unchanged values under skipped-bit flips, the range bound and the signed average on active intervals. The two active depth lists were (1, 5, 8) and (1, 3, 7). These checks cover finite instances only.

[English paper](../paper.pdf) · [中文证明札记](../proofs.pdf) · [Sources and context](../README.md) · [Series](../../../INDEX.md)
