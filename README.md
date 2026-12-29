# The Exact Price of Limited Adaptivity in Noisy Linear Reconstruction

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/the-price-of-obliviousness-in-noisy-linear-reconstruction.html) | [DOI](https://doi.org/10.5281/zenodo.25770172)

How much does feedback help when reconstructing a vector from linear measurements with bounded adversarial noise?

The earlier static analysis characterizes the cost of fixing all sensing directions in advance. This version gives matching upper and lower bounds for every fixed number B of adaptive batches in dimension d ≥ 2. With T queries and noise bounded by δ, the excess over the infinite-query error is of order δ T^(−2(2^B − 1)/(d − 1)). The proof tracks the directions of edges of a nearly regular simplex as responses arrive. In growing dimension, feedback improves the leading error by a factor of √2 when T/d diverges and log(T/d) grows sublinearly in d.

Keywords: adaptive sensing, noisy linear queries, minimax reconstruction, round complexity, spherical coverings

[Supplementary material](supplement.zip)

First release: [paper](main_old_2026-08-13.pdf) and [timestamp](main_old_2026-08-13.pdf.ots).
