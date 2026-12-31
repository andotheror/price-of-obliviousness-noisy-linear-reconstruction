# The Exact Price of Limited Adaptivity in Noisy Linear Reconstruction

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/the-price-of-obliviousness-in-noisy-linear-reconstruction.html) | [DOI](https://doi.org/10.5281/zenodo.25836713)

An unknown point x* ∈ ℝ^d is queried through unit linear functionals, each answered with adversarial error at most δ. Recent work determined the fully adaptive minimax error and left the nonadaptive game open. We characterize every fixed number of adaptive batches. If all queries in a batch are chosen in parallel, then for fixed d ≥ 2 and B ≥ 1 the optimal excess above the Jung limit J_d δ = √(2d/(d+1)) δ is OPT_d^(B)(T,δ) − J_d δ = Θ_{d,B}(δ T^(−2(2^B−1)/(d−1))). The exponents are therefore 2,6,14,30,…, divided by d−1. This is an exact round-query tradeoff, not only an upper interpolation. The upper bound uses local nets over every plausible simplex-edge direction. The lower bound maintains nested neighborhoods of a regular simplex and locally rotates each one to avoid an entire query batch. Both arguments obey the same uncertainty recurrence. For the nonadaptive endpoint, we also resolve the open exponential-budget regime in high dimension. If log(T)/d → α ∈ (0,∞), then OPT_d^na(T,δ)/δ → √(2/(1−e^(−2α))). Feedback strictly improves this limit at every finite positive exponential rate with just a constant number of batches. If L = log(T/d) diverges with L = o(d), the optimal errors with and without feedback are asymptotic to δ√(d/(2L)) and δ√(d/L) respectively.

Keywords: noisy linear reconstruction, adversarial noise, limited adaptivity, batch complexity, optimal recovery

[Supplementary material](supplement.zip)

First release: [paper](main_old_2026-08-13.pdf) and [timestamp](main_old_2026-08-13.pdf.ots).
