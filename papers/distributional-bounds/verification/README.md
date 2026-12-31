# Proof review for B2

This internal AI-assisted review covers the distributional estimate, the local criteria and the alternative extension on finite products. It supplies a list of checks for readers. Independent external review and formal verification remain open.

## Checks on the projection construction

- The support restriction must hold for every nonempty set of averaged coordinates. For a new failure indexed by $K$ above $U_J$, taking the conditional average replaces $K$ by $K\cap J$. Dividing by the failure threshold gives $\eta^{|K\setminus J|}$. This verifies the estimate on each relevant section.
- The identity $E_TP=E_T$ for nonempty $T$ preserves the prescribed averages. The support invariant follows from $U_S\subseteq U_{S\setminus T}$ and invariance of the latter under averaging in $T$. The chosen value of $\eta$ gives a contraction factor at most $1/2$. Telescoping works in $L^2$.
- The exceptional-set estimate takes a maximal function over depths before summing over coordinate subsets. This keeps its constant independent of the largest depth.
- For a fixed axis, only the term indexed by the set with that axis deleted survives in the source average. It is independent of the new depth. The singleton case uses the difference from the constant one. These points justify the square sum over all depths.
- Orthogonality is used on the uncorrected tensor Haar blocks. The corrected functions can overlap and need no orthogonality. The common pointwise bound on the errors is essential when the family of shapes is large compared with the weight budget.

## Tests on the applications

The empty-box calculation allows repeated points and arbitrary signed weights. The reference volume coefficient stays equal to the number of sites. With the specified depth, occupied volume is at most one quarter and the absolute normalized pairing on every empty box is at least $4^{-d}/8$.

A product of an integrable function with an arbitrary $L^2$ correction need not be integrable. The proofs remove a small additional exceptional set before constructing the tests and clip the omitted-coordinate terms separately. This preserves the omitted coordinates and the values on the test support. Theorem 1.1 permits measurable summands finite almost everywhere. The weighted criterion in Section 5 uses integrability to define the original Haar coefficients.

## Checks on the finite alternative

The boundary signs give $\partial q_a+q_a\partial=I-p_a$, including for the empty face. A single filling is reused for each original subface. At most $s^2$ layers are needed for a product of $s$ axes. The bound on the number of terms guarantees a permitted fraction of at least one half at each draw. The norm estimate compares an unnormalized restricted input measure and the draws for its subfaces against product measure. This avoids division by the probability of availability. Passing to a fine grid preserves each tested Haar coefficient. The final clipping of the measurable summands is separate from grid approximation.

Both constructions use the same subset recursion and final pairing. An error in those shared steps could affect both. The theorem concerns a fixed dimension and a positive-measure level set. It gives no estimate for the negative logarithmic tail. The references to [Hinrichs](https://arxiv.org/abs/2610.33085v1) and [Wengiel](https://arxiv.org/abs/2611.24934v1) identify the comparison results and the source of proof techniques. The review makes no priority claim.

[English paper](../paper.pdf) · [中文证明札记](../proofs.pdf) · [Sources and context](../README.md) · [Series](../../../INDEX.md)
