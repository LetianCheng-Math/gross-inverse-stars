# The inverse problem for Gross's star theorem

**Letian Cheng** · Research draft · Revision 3 · 20 December 2026

[Paper, 27 pages](paper.pdf) · [LaTeX source](paper.tex) · [Proof checks and revision notes](NOTES.md)

Start with a regular inverse branch at a point in the value plane. Continue it along each ray until the first obstruction. Gross proved in 1918 that, for a meromorphic function on the plane, the directions with a finite obstruction have length zero. They form an $F_\sigma$ set, a countable union of closed sets. [Kuramochi, 1963, p. 85](https://eprints.lib.hokudai.ac.jp/repo/huscap/all/56040/JFSHIU_17_N3-4_084-095.pdf#page=3) asked what further restrictions the plane imposes.

The manuscript proposes an exact converse. **Every null $F_\sigma$ occurs as the full exceptional set, even for an entire function whose derivative never vanishes.** In the construction the inverse escapes to infinity on each of those rays at its first obstruction.

## Two questions about the same star

One can prescribe the first obstruction on each ray and choose the continuation beyond the sides of the star. A different problem arises if the continuation is fixed in advance. [Stephenson, 1988](https://doi.org/10.1007/BFb0081266) asked which sets of directions give a surface conformally equivalent to the plane for his prescribed logarithmic attachments.

**Theorem E** gives a necessary and sufficient test using the complementary arcs of the set. Section 6.4 expresses the test as a limit of finite matrices and gives a two-sided estimate for the logarithm of the conformal radius. **Theorem F** makes the threshold explicit for symmetric Cantor sets with successive length ratios at most one quarter. If the intervals at level $n$ have length $\ell_n$ in radians and $\ell_0\le 1/8$, plane type is equivalent to divergence of

$$
\sum_{n\ge 0} 2^{-n} \log\!\big(1+\log(1/\ell_n)\big).
$$

For instance, lengths $\ell_n=\exp(-4\cdot 2^n)$ give a perfect set of logarithmic capacity zero. That star can occur for a locally univalent entire function. The fixed construction has disc type for the same star.

The [historical comparison](NOTES.md#attribution-and-limits) is important. [Volkovyskii's 1950 monograph](https://www.math.purdue.edu/~eremenko/dvi/volkovyski.pdf#page=67) gives a one-sided test and classical examples for a related model. The paper compares the two models and includes direct proofs of both countable examples. No priority is claimed for these examples or for the sufficient implication obtained from his theorem.

## Reading guide

| Result | Subject | Pages |
| --- | --- | --- |
| A | Exact exceptional sets in the plane | 1, 10–12 |
| B | A capacity criterion for whole inverse stars, with transfer from parabolic surfaces to locally univalent entire functions | 2, 4–10 |
| C | Countably many radius changes preserving either the exceptional set or the originally finite radii | 2, 10–12 |
| Proposition 6 and Corollary 7 | Equal radii and Hausdorff gauges arbitrarily close to length | 12–14 |
| D | Simultaneous realisation of countably many admissible proper stars by one locally univalent entire function | 2, 14–17 |
| E | Type and conformal radius from the complementary arcs, and a finite matrix formulation | 3, 17–22 |
| F | Two-sided estimates and the sharp series criterion for the symmetric Cantor family | 3, 22–25 |
| Proposition 13 and Section 8.1 | Volkovyskii's two countable examples revisited | 25–27 |

## Status

These are unconditional arguments in a research draft. Independent specialist review and priority checks remain important. No formal verification is claimed. See the [proof and revision notes](NOTES.md).

## Build the PDF

Run `python build_pdf.py` with pdfLaTeX, TikZ, the TeX Gyre Termes fonts, pypdf and ReportLab installed. The script runs LaTeX three times and adds page numbers. The mathematics has no computational dependency.
