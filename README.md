# The inverse problem for Gross's star theorem

**Letian Cheng** · Research draft · Revision 2 · 20 December 2026

[Paper, 19 pages](paper.pdf) · [LaTeX source](paper.tex) · [Proof checks and revision notes](NOTES.md)

Start with a regular inverse branch at a point in the value plane. Continue it along each ray until the first obstruction. Gross proved in 1918 that, for a meromorphic function on the plane, the directions with a finite obstruction have length zero. They form an $F_\sigma$ set, a countable union of closed sets. [Kuramochi, 1963, p. 85](https://eprints.lib.hokudai.ac.jp/repo/huscap/all/56040/JFSHIU_17_N3-4_084-095.pdf#page=3) asked what further restrictions the plane imposes.

The manuscript proposes an exact converse. **Every null $F_\sigma$ occurs as the full exceptional set, even for an entire function whose derivative never vanishes.** In the construction the inverse escapes to infinity on each of those rays at its first obstruction.

## What else can be prescribed?

| Result | Statement | Pages |
| --- | --- | --- |
| Theorem A | Exact exceptional sets in the plane | 1, 9–11 |
| Theorem B | A capacity criterion for the entire radial continuation domain, including transfer from parabolic surfaces to locally univalent entire functions | 2–9 |
| Theorem C | Given a positive lower semicontinuous profile infinite almost everywhere, shorten countably many radii. One can preserve the exact exceptional set or, separately, preserve all finite radii and confine new exceptions to a specified dense set | 2, 9–11 |
| Proposition 6 | For a compact set, a common stopping radius and no additional exceptions are possible exactly when the set has logarithmic capacity zero | 12 |
| Corollary 7 | Positive finite measure of the full exceptional set for prescribed Hausdorff gauges arbitrarily close to length | 13 |
| Theorem D | A single locally univalent entire function can realise a countable list of admissible proper stars at selected inverse germs, even over the same value | 2, 13–16 |
| Proposition 9 | A perfect polar set gives disc type with Stephenson's fixed logarithmic attachments. The same inverse star can occur in the plane with different attachments | 17–19 |

For example, take the middle-thirds Cantor set on a short arc. It is realisable as the exact set of exceptional directions. Requiring every one of those rays to stop at distance one, while all other rays continue forever, makes it impossible. This is why the two versions of Theorem C require separate constructions.

## Status

The arguments use no conjectural inputs. This is a research draft awaiting independent specialist review. No formal verification or certified priority is claimed. The [revision notes](NOTES.md) explain the corrections to the [first version](https://github.com/LetianCheng-Math/gross-inverse-stars/tree/f2595c6ffb5363d10ddfb99ccb70c625ac576bc1), the scope of the appendix and the relationship to earlier work.

## Build the PDF

Run `python build_pdf.py` with pdfLaTeX, TikZ, the TeX Gyre Termes fonts, pypdf and ReportLab installed. The script runs LaTeX twice and adds page numbers. The mathematics has no computational dependency.
