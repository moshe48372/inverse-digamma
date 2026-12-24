# An explicit formula for the inverse digamma function

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25610475.svg)](https://doi.org/10.5281/zenodo.25610475)

**Moshe Barak** (Independent) — [ORCID 0009-0002-5772-2058](https://orcid.org/0009-0002-5772-2058)

Preprint, December 2026. Version DOI: [10.5281/zenodo.25610476](https://doi.org/10.5281/zenodo.25610476) · Concept DOI (all versions): [10.5281/zenodo.25610475](https://doi.org/10.5281/zenodo.25610475)

## Abstract

The digamma function ψ(x), the derivative of log Γ(x), increases strictly from −∞ to ∞ on x > 0 and therefore has a unique inverse ψ⁻¹(y) for every real y. There is no closed form for this inverse. It is needed, for example, in Dirichlet and gamma maximum-likelihood estimation (Minka, 2000), where the standard approach starts from a crude initial guess and refines it with Newton iteration.

This paper gives an explicit formula x̂(y) = B(y) exp(v(1−v) R(v)), where B is a backbone with the exact asymptotics at both ends, v = B/(1+B), and R is a rational function in barycentric form with 15 support points, fitted with the AAA algorithm. The maximum relative error is 9.2×10⁻¹⁰ on a dense grid for x from 10⁻¹² to 10¹², with a grid-and-Lipschitz bound of the same order; a compact 12-point version achieves 3.9×10⁻⁸. By comparison, a two-branch starter has errors up to 35% and the backbone alone 2.2%. One Newton step from the explicit formula reaches 3.6×10⁻¹⁵. The formula is explicit and differentiable, and is suitable for automatic differentiation and GPU evaluation.

## Contents

- `inverse-digamma.pdf` — the preprint.
- `inverse-digamma.zip` — supplementary material (code and data).
- `CITATION.cff` — citation metadata.

## Related works

- *An explicit one-line approximation to the inverse trigamma function* — [doi:10.5281/zenodo.25584262](https://doi.org/10.5281/zenodo.25584262)
- *An explicit formula for the gamma shape parameter from the log-moment statistic* — [doi:10.5281/zenodo.25609032](https://doi.org/10.5281/zenodo.25609032)

## Citation

Barak, M. (2026). *An explicit formula for the inverse digamma function* (Version v1) [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.25610476

## AI disclosure

This work received substantial assistance from an AI system (Muse, by Meta), including literature review, fitting, verification, benchmarking, and drafting, under the author's direction. The author is responsible for the work.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
