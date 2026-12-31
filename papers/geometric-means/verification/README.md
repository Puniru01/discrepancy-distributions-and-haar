# Proof review of characteristic functions and geometric means

**Scope.** This release-stage, AI-assisted review retraced the local expansion, the passage from local to global averages, the frequency choices and the dimension induction. No blocking mathematical gap was identified in those steps. The review is not a formal verification or external peer review.

## Checks

1. **Measurability and empty boxes.** The phase has modulus one even when the lower-dimensional additions are unbounded. The needed identities hold on almost every pair of sections by Fubini. A site outside the time interval cancels in the difference. For a site inside the interval but outside the spatial cell, the remaining step is constant on at least one spatial axis. After expanding the volume term there is exactly one full product of local coordinates, with coefficient proportional to $N2^{-n}$.

2. **Summing shape errors.** Each lifted dyadic difference of a test kernel pairs only with the matching difference of the tested function and has a summable sup norm. In three dimensions the localized factors can change with the rectangle. The one-axis tests are compared on the rectangle to tests of the *same* phase difference on the whole square. At fixed time depth, each spatial depth occurs just once on its axis. The squared errors therefore sum to $O(1+nw^2)$. The zero-order product is controlled by the two squared terms and the first-order centered terms cost $O(w\sqrt n+nw^2)$.

3. **Averaging paired times.** The mask for a given shape is constant on its spatial cells, so masking preserves the spatial Haar block. Orthogonality first in space and then in time gives the bound $\sqrt L$. The principal term in the local expansion retains the full complex cell average. After taking the two time averages the real part of the resulting kernel contains the squared modulus of the local time average divided by four. Its integrated value before the factor of four dominates the squared global characteristic function at every depth. The discarded cells cost at most $w\rho L$ before normalization.

4. **Frequency regimes.** Rounding the depth changes the target volume by at most a factor of two. The choice gives $w\sqrt L\ge c\sqrt{bR_d}$ with $b=\min(1,|\tau|)$. The high-frequency estimate uses at most $N+1$ first-coordinate intervals. The length factors sum by concavity, so no weight or total variation bound appears. The geometric mean of the two bounds gives exponent $1/8$ for the all-frequency statement in dimensions two and three.

5. **Further dimensions and logarithms.** Division of two sections by the difference of the last coordinates preserves the number of sites, allowing zero and arbitrarily large real weights. The diagonal is null and the singularity integrated in the induction has exponent less than one. Gaussian majorization and tail integration control the negative part of the normalized logarithm uniformly in the translation. Its positive part can have infinite integral.

## Limits

The log power in the geometric mean is $(d-1)/2$ for dimensions two and three and one for higher dimensions in this argument. The review does not establish optimal characteristic-function exponents or assess bibliographic priority.

[English paper](../paper.pdf) · [中文证明札记](../proofs.pdf) · [Sources and context](../README.md) · [Series](../../../INDEX.md)
