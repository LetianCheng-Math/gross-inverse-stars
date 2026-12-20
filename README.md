# The inverse problem for Gross's star theorem

**Letian Cheng** · Research draft · Revision 4 · 20 December 2026

[Paper, 40 pages](paper.pdf) · [LaTeX source](paper.tex) · [Proof checks and revision notes](NOTES.md)

Start with a regular inverse branch at a point in the value plane. Continue it along each ray until the first obstruction. Gross proved in 1918 that, for a meromorphic function on the plane, the directions with a finite obstruction have length zero. They form an $F_\sigma$ set, a countable union of closed sets. [Kuramochi, 1963, p. 85](https://eprints.lib.hokudai.ac.jp/repo/huscap/all/56040/JFSHIU_17_N3-4_084-095.pdf#page=3) asked what further restrictions the plane imposes.

The manuscript proposes an exact converse. **Every null $F_\sigma$ occurs as the full exceptional set, even for an entire function whose derivative never vanishes.** In the construction the inverse escapes to infinity on each of those rays at its first obstruction.

## Two questions about the same star

One can prescribe the first obstruction on each ray and choose the continuation beyond the sides of the star. A different problem arises if the continuation is fixed in advance. [Stephenson, 1988](https://doi.org/10.1007/BFb0081266) asked which sets of directions give a surface conformally equivalent to the plane for his prescribed logarithmic attachments.

**Theorem E** gives a necessary and sufficient test using the complementary arcs of the set. Section 6.4 expresses the test as a limit of finite matrices and gives a two-sided estimate for the logarithm of the conformal radius. **Theorem F** makes the threshold explicit for symmetric Cantor sets with successive length ratios at most one quarter. If the intervals at level $n$ have length $\ell_n$ in radians and $\ell_0\le 1/8$, plane type is equivalent to divergence of

$$
\sum_{n\ge 0} 2^{-n} \log\!\big(1+\log(1/\ell_n)\big).
$$

For instance, lengths $\ell_n=\exp(-4\cdot 2^n)$ give a perfect set of logarithmic capacity zero. That star can occur for a locally univalent entire function. The fixed construction has disc type for the same star.

**Theorem G** eliminates the optimisation in Theorem E for proper closed sets with at least two points. Start on a complementary arc. In the logarithm of the distance ratio to its two endpoints, add an independent centred Cauchy variable of scale $\pi$ and switch to the opposite arc of the circle. Stop on hitting the closed set. The surface has plane type exactly when the expected number of visits to a fixed closed subarc of positive length inside the starting gap is infinite. Section 6.1 covers the conventions and degenerate cases.

## What is determined by lengths alone?

**Theorems I and J** fix any infinite list of positive gap lengths $d_i$ summing to $2\pi$. Put $r_k=2^{-k}$ and let $\rho_E$ denote the conformal radius of Stephenson's surface at the origin, infinite in plane type. Order the gaps at random by assigning each an independent uniform number in $(0,1)$. With absolute comparison constants,

$$
\inf_{\text{orders}}(1+\log\rho_E)
\asymp \mathbb E(1+\log\rho_E)
\asymp \sum_{k\ge0}\frac{r_k}{(k+1)\sum_i\min(d_i,r_k)}.
$$

Divergence forces plane type for every order. Convergence gives disc type with probability one. It can still leave a dense countable intersection of open sets of orders giving plane type. For instance, take two copies of each length $c e^{-n^2}$ for $n\ge1$, normalised to total length $2\pi$. Every arrangement has logarithmic capacity zero. There are perfect sets of both types with the same lengths of all angular neighbourhoods. See Corollary 19 and Section 12.

The [historical comparison](NOTES.md#attribution-and-limits) is important. [Volkovyskii's 1950 monograph](https://www.math.purdue.edu/~eremenko/dvi/volkovyski.pdf#page=67) gives a one-sided test and classical examples for a related model. The paper compares the two models and includes direct proofs of both countable examples. No priority is claimed for these examples or for the sufficient implication obtained from his theorem.

## Reading guide

| Result | Subject | Pages |
| --- | --- | --- |
| A | Exact exceptional sets in the plane | 1, 11–13 |
| B | A capacity criterion for the entire radial domain | 2, 5–11 |
| C | Countably many changes preserving either the exceptional set or the originally finite radii | 2, 11–13 |
| Proposition 6 and Corollary 7 | Equal radii and Hausdorff gauges arbitrarily close to length | 13–15 |
| D | Simultaneous realisation of countably many admissible proper stars | 2, 15–18 |
| E | Type, conformal radius and the increasing finite matrix test | 3, 18–23 |
| F | Sharp series criterion for symmetric Cantor sets | 3, 23–26 |
| Proposition 13 and Section 8.1 | Volkovyskii's two countable examples revisited | 26–28 |
| G | Return series, exact Green formula on the auxiliary surface and quasisymmetric invariance | 29–31 |
| H and Corollary 17 | A covering estimate, a converse under a one-sided mass bound and variable branching | 32–35 |
| I and Corollary 19 | Arbitrary lists of lengths and perfect polar sets of opposite types | 35–37 |
| J | Random orders, moment estimates and a sharp transition | 37–40 |

## Status

These are unconditional arguments in a research draft. Independent specialist review and priority checks remain important. No formal verification is claimed. See the [proof and revision notes](NOTES.md).

## Build the PDF

Run `python build_pdf.py` with pdfLaTeX, TikZ, the TeX Gyre Termes fonts, pypdf and ReportLab installed. The script runs LaTeX three times and adds page numbers. The mathematics has no computational dependency.
