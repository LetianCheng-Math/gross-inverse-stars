# The inverse problem for Gross's star theorem

**Letian Cheng** · Research draft · 20 December 2026

[Paper, 17 pages](paper.pdf) · [LaTeX source](paper.tex) · [Proof checks and related work](NOTES.md)

Start at a regular inverse of an entire function and continue it outwards along straight rays. Gross proved in 1918 that the directions on which this fails at finite distance have length zero. They also form an $F_\sigma$ set, a countable union of closed sets. [Kuramochi, 1963, p. 85](https://eprints.lib.hokudai.ac.jp/repo/huscap/all/56040/JFSHIU_17_N3-4_084-095.pdf#page=3) asked how much further the plane case restricts this set.

The manuscript gives a proposed exact converse. **Every null $F_\sigma$ is the full exceptional set of an inverse germ of an entire function whose derivative never vanishes.** On each exceptional ray the inverse escapes to infinity at the first obstruction.

## What else can be prescribed?

| Result | Statement | Pages |
| --- | --- | --- |
| Theorem A | Exact exceptional sets on the plane | 1, 9–11 |
| Theorem B | A logarithmic capacity criterion characterises the whole radial continuation domain. It transfers inverse stars from parabolic surfaces to locally univalent entire functions | 2–8 |
| Theorem C | Any positive lower semicontinuous radius function infinite almost everywhere can be realised after shortening it on a countable set of previously infinite rays | 2, 9–11 |
| Proposition 6 | All exceptional rays can stop at radius one with no additional exceptions exactly when their closed set is polar | 12 |
| Corollary 7 | Prescribed positive finite Hausdorff gauge measure, including the single iterated logarithm | 13 |
| Theorem D | One locally univalent entire function can realise any countable list of admissible proper stars at selected inverse germs, even over the same value | 13–17 |

For example, choose a countable dense set of directions and the middle-thirds Cantor set on a short arc. A single entire function can have two inverse germs at zero whose exceptional directions are exactly those two different sets. Their images in the source plane are disjoint.

## Status

These are unconditional mathematical arguments in a research draft. They await independent expert review. There is no formal verification or claim of certified priority.

The distinction between an example of large dimension and exact prescription matters here. See [Nadi](https://arxiv.org/abs/2609.29797), [Ferudun](https://eulersolve.org/papers/amr-022-1032/) and the [scope note](NOTES.md#prior-work). The simultaneous theorem concerns selected germs. Other inverse germs can occur.

## Build the PDF

Run `python build_pdf.py` with pdfLaTeX, TikZ, the TeX Gyre Termes fonts, pypdf and ReportLab installed. The script runs LaTeX twice and adds page numbers. The mathematics has no computational dependency.
