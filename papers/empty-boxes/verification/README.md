# Proof review of the three-dimensional empty-box criterion

**Scope.** This is a release-stage, AI-assisted mathematical reading of the argument, including a separate derivation of the local density comparisons and the summation of the tests. It is neither external peer review nor a formal verification. No blocking gap was identified in the checks below.

## Checks

1. **Choice of the forward density.** On a time cylinder the trial space is finite dimensional and the incoming density is positive almost everywhere. The weighted integral of the absolute value defines a norm there. The linear lower bound for log cosh proves coercivity. Differentiation gives the exact orthogonality needed to preserve the spatial tests on *each child*. Nested trial spaces give the stated box masses. Telescoping the time averages uses that conditioning the final density on the spatial point and the first $m$ bits leaves the remaining bits uniform.

2. **Entropy and marks.** The identity for the forward density has the relative entropy and the log cosh sum with the same sign. In the reverse step the quotient of consecutive partition functions gives a full second moment under the earlier law and a truncated one under the later law. Integrating the difference of two shifted hyperbolic tangents gives the normalization of the mark. Reflection about half the shift exchanges the two hyperbolic secants, so both mark coordinates have conditional entropy $\log(\sinh f/f)$ relative to the unshifted reference law. This cancels the corresponding spatial potential.

3. **The two local coordinates.** On a selected spatial rectangle, no rectangle of smaller or equal total depth can split both axes. The additive corrections therefore have zero mixed difference. A common base point exists by Fubini for the finitely many functions. The two changes of mark are translations at each spatial point. After removal of the mixed errors both densities give the same product law conditional on the translated mark. The log density error is at most $B$ before normalization and $2B$ afterwards. For large scales the current mark must be omitted, so only the tail bound is used.

4. **Irregular quarters.** With the other coordinate, the appropriate mark vector and the parent interval given, the translated mark is known. A small reference extreme-quarter probability forces the true conditional probability below $1/8$. The entropy charge is bounded away from zero by comparison with $1/4$. The next two bits overlap at most twice as the depth varies. The second coordinate uses the shifted vector and the distinct complementary depths. The entropy budget is applied separately for the two choices of starting index.

5. **Summation and size split.** A large mixed difference forces a large value at one corner, so the later truncated second moment suffices to discard the large-scale rectangles. For the others, the unnormalized density ratio gives exact conditional centering and the corner pairing. Only the *uncorrected* test needs to be known after two more bits. Its centered projections are orthogonal within each parity. The per-test correction after projection is $O_K(m^{-1/2})$ because of division by the local scale. This gives a norm of order $\sqrt m$ and a second-moment lower bound independent of the small entropy parameter.

6. **Applications.** For empty boxes the time integral kills atoms at either time endpoint. A spatial step cannot vary across two interior points unless its site is in the relevant interval. The volume contribution has coefficient $-M2^{-j}/4$ and a geometric tail, without a bound on the weights. For the Haar application the only term contributing a mixed difference on the critical box has exactly the specified three depths. Its separated-corner value is four times the coefficient.

## Limits

The Haar application uses a positive fraction of critical coefficients above a fixed threshold. The argument here does not supply the unrestricted real-coefficient inequality with a sum of absolute values on the left. The review concerns the proof and these applications, without a priority determination or a search for optimal constants.

[English paper](../paper.pdf) · [中文证明札记](../proofs.pdf) · [Sources and context](../README.md) · [Series](../../../INDEX.md)
