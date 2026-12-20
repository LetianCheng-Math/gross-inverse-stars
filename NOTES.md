# Scope, comparisons and proof checks

Research draft of 20 December 2026, revision 3. This document records internal mathematical checks. Independent specialist review is outstanding.

## What changed in revision 3

[Revision 2](https://github.com/LetianCheng-Math/gross-inverse-stars/tree/9ac02d364d4b65a9117df475c0fd54d0939236ae) treated a single perfect polar example in an appendix. Sections 6–8 now give an explicit criterion in the complementary arcs, a quantitative estimate for the conformal radius and a sharp criterion in the symmetric binary Cantor family. These sections do not enter the proofs of A–D. The former Proposition 9 has been subsumed by Section 7.3. The numbering of the earlier results has been preserved.

## Two different realisation problems

* In Proposition 6 one is free to choose how to extend beyond the star. For the profile with radius one on a compact set and infinity elsewhere, the condition is precisely vanishing logarithmic capacity.
* [Stephenson, 1988, pp. 337–338](https://doi.org/10.1007/BFb0081266) fixes a half of a logarithmic cover on each bank. Theorem E addresses the type of that particular surface. At an isolated direction both banks are used. The prescribed star convention for sets with interior is spelled out in Section 6.1. Gross already excludes positive length in plane type.
* Section 6.4 gives a test using a monotone sequence of finite positive definite matrices. The entries depend only on angular intervals. The divergent limit characterises plane type. A single large finite value cannot certify divergence.

## Attribution and limits

[Volkovyskii, 1950, no. 45, pp. 70–71](https://www.math.purdue.edu/~eremenko/dvi/volkovyski.pdf#page=67) studied the unit disc with a logarithmic end on each complementary arc. His Theorem 17 gives a sufficient divergence condition. His [nos. 113–114, pp. 164–165](https://www.math.purdue.edu/~eremenko/dvi/volkovyski.pdf#page=161) give plane and disc type examples from the two-sided and one-sided integer arrangements in a half-plane. These are classical results. Section 6.5 identifies his model up to quasiconformal equivalence with the fixed attachments for closed null sets with at least two points.

This changes the historical interpretation of the earlier appendix. The obstruction to sufficiency of zero capacity already occurs in the 1950 model. The countable examples and the divergent implication of the Cantor criterion should be credited accordingly. The contributions proposed here are the uniform comparison with the fixed sectors, the general quantitative trace and matrix criterion, and the matching bound in the Cantor family. The proof in Section 8 is included to verify the comparison in a case where adding directions changes disc type to plane type.

## Checks on the new proofs

1. **Uniformity in the gap angle.** Section 6.2 uses a slit strip with horizontal variable $u$. The stretch $A'$ may be small. The controlling quantities are $|A''/A'|$ for the shear and absolute comparability $A'\asymp 1$ for $u\le0$ on the slit. The square root cancels the double zero at the midpoint. The distortion bound holds for the full range $0<h\le 2\pi$.
2. **No missing boundary condition.** A compactly supported test on the surface can meet only finitely many exterior pieces. In the reverse construction the disc extension has zero trace on a neighbourhood of the missing set. Cutting it off there costs vanishing energy. All nonzero exterior extensions can also be truncated while preserving their traces. Matching on the open arcs suffices.
3. **The normalisation in (11).** Subtract the base Green function, extended by zero, from the Green function of the whole disc-type surface. The singularities cancel. Pairing with the difference gives $2\pi\log\rho_E$. This controls the exact dual norm of the circle mean. The comparison with the gap form has absolute constants, so the finite matrices determine the logarithm of the conformal radius up to such constants.
4. **Convergence at the critical scale.** In (14) the circle integral over all levels has bounded multiplicity because the second point belongs to a unique middle gap. In Lemma 12 the products of consecutive intervals have bounded overlap. Cauchy–Schwarz then costs one logarithm of line separation. Squaring that logarithm would lose the sharp threshold.
5. **Countable examples.** In (16) the first averaging operator has norm at most $1/\sqrt2$ and the second at most one. This gives a strict contraction on the finite sequences produced by compact tests. The two-sided integer example has matching boundary heights in the strip construction.
6. **What fails for general sets.** A log-log energy of probability measures characterises the symmetric family in Section 7.3. It cannot describe all compact sets, since both countable examples force that energy to be infinite while their conformal types differ. The general criterion is Theorem E.

## Changes since the first version

| Location in revision 1 | Issue | Revision 2 |
| --- | --- | --- |
| [Abstract](https://github.com/LetianCheng-Math/gross-inverse-stars/blob/f2595c6ffb5363d10ddfb99ccb70c625ac576bc1/paper.tex#L46-L52) | The summary omitted the proper-star restriction present in Theorem D. A whole-plane inverse would be an injective entire function and hence affine. | Both the abstract and Theorem D require proper stars for the simultaneous construction. |
| [Theorem A](https://github.com/LetianCheng-Math/gross-inverse-stars/blob/f2595c6ffb5363d10ddfb99ccb70c625ac576bc1/paper.tex#L74-L78) | Escape at a finite obstruction belongs to the constructed locally univalent realisation. For $f(z)=z^2-1$ the branch taking $0$ to $1$ tends to the finite critical point $0$ along the negative ray. | The escape assertion now refers explicitly to that realisation. |
| [Discussion of Theorems B and C](https://github.com/LetianCheng-Math/gross-inverse-stars/blob/f2595c6ffb5363d10ddfb99ccb70c625ac576bc1/paper.tex#L114-L128) | Allowing new exceptional rays does not imply exact prescription. The original proof of A used a separate construction. | Theorem C(i) now gives the stronger option of shortening only originally finite radii. Theorem C(ii) preserves all finite radii instead. The proof of A uses C(i). |

Revision 2 also added an example of surfaces of opposite types for the same inverse star.

## Checks on Theorems A–D in revision 3

1. **The two circles, pp. 2, 4–6.** The capacity test is on the boundary of a Riemann parameter disc. The directions are on the value circle. For necessity in Theorem B, one accessible limit alone would not justify reflection. Section 2 uses a regular inverse chart in a polar rectangle. Agreement at one point of a radial interval extends along the whole interval inside that rectangle. This gives an open set of angles. The connected tail of the approaching curve determines the side, and continuity excludes the central segment from the star.
2. **The analytic parametrisations, pp. 6–9.** Truncated energy minimisers produce a potential diverging uniformly at the compact polar set. Flux across a regular level is $2\pi$, giving (1) on the plane. In Lemma 4 one approximates the logarithm of the derivative, imposing the exact integral on each integer interval. Thus the derivative never vanishes, and the two endpoint limits of the real trace are preserved. The implicit function argument is applied to finitely many constraints at each stage.
3. **Type and exact endpoints, pp. 8–10.** Reversing boundary orientations provides a local projection chart at each seam. The height is proper because a bounded sublevel can meet only finitely many attached arcs. The angular contribution per half-plane is at most $4c^2/\pi$ and the radial one at most $5\pi c(N+c)/2$. Their sum over the arcs is $O(N)$ below height $N$. No approaching lift on a ray can enter a seam chart over its endpoint from the open disc, which projects locally to a strict half-neighbourhood of that line.
4. **The cuts, pp. 10–13.** A finite-energy access curve has bounded layer height. The spherical metric supplies a limit and the cusp metrics exclude every finite cut tip. This forces a straight side. In (7) only cells meeting a compact sublevel have to be small. If the limiting cell infimum were too small, the cell would meet such a sublevel for every sufficiently large index and hence shrink to its point. Lower semicontinuity rules this out, even for an infinite target radius.
5. **The strip and the countable chain, pp. 14–17.** Exact real integrals fix the traces up to their relative displacement. Equation (9) fixes that displacement. Independence is tested on the circle with attached segments using [finite-component rational approximation](https://msp.org/pjm/1968/26-3/pjm-v26-n3-p06-s.pdf#page=2), followed by Runge approximation with poles at zero and infinity. The two profiles have matching logarithmic tails. Each strip has uniformly bounded energy, and only finitely many strips are active at finite height. Every loop lies in a finite subchain after retracting the attached half-planes.

## Scope

Theorem D prescribes selected germs and permits other inverse germs. Disjointness concerns the branch images in the source plane. No restriction on growth order or on the full set of singular values is asserted.

## Prior work

- [Kuramochi, 1963, pp. 84–85](https://eprints.lib.hokudai.ac.jp/repo/huscap/all/56040/JFSHIU_17_N3-4_084-095.pdf#page=3) defines the radial continuation rule using regular inverse elements. He constructs separated unions of closed null sets on planar surfaces of null boundary, discusses general countable unions and leaves the simply connected case open. The last question on p. 85 explicitly asks about the complex plane.
- [Nagasaka, 1977](https://doi.org/10.14492/hokmj/1381758558) gives exact realisation on infinitely connected planar surfaces without a Green function, as described in [Nadi's introduction](https://arxiv.org/pdf/2609.29797#page=1). The proof here uses no realisation theorem from that paper.
- [Eremenko's question](https://www.math.purdue.edu/~eremenko/dvi/gross.pdf) and [updated list](https://www.math.purdue.edu/~eremenko/uns1.html) concern the possible size of the exceptional set. The list credits Sina Nadi with dimension one. [Nadi's preprint](https://arxiv.org/abs/2609.29797) already gives positive logarithmic capacity and positive Hausdorff measure for any specified power strictly between zero and one.
- [Ferudun, 2026](https://eulersolve.org/papers/amr-022-1032/) treats gauges $t[\log\log(e^e/t)]^q$ for $q>1$ on compact subsets, with escape at unit radius there. The posted scope explicitly excludes exact equality with the entire exceptional set, the endpoint $q=1$ and a full classification. Corollary 7 uses Theorem C and also accounts for all additional directions.
- [The earlier note on Fermant's principal star problem](https://github.com/LetianCheng-Math/fermant-scottish-book-189) concerns the size of discs contained in a star. It places obstructions on enough rays to bound an inradius. The present construction allows arbitrary null $F_\sigma$ sets, gives a criterion for the entire radius function and constructs a locally univalent projection on a single plane for a countable family.
- [Nagasaka, 1978, p. 123](https://projecteuclid.org/journals/hokkaido-mathematical-journal/volume-7/issue-1/On-the-Gross-property/10.14492/hokmj/1381758483.pdf#page=2) gives sufficient conditions for families of rays to have measure zero using a parabolic double or a polar boundary set. Theorem B treats exact realisation of a prescribed star.

## Search scope

The 20 December 2026 review listed 42,319 public branch heads across 76 repositories. The file-tree inventory covered 2,026 of those tips, including every listed head in 71 repositories. It included [MathNotSlop](https://github.com/alexlegeartis/MathNotSlop), [OpenAIAnthropicMathExtensions](https://github.com/WillyNilsson/OpenAIAnthropicMathExtensions), [We-Solve/research](https://github.com/We-Solve/research) and [openai/math](https://github.com/openai/math). For the five largest remaining collections we searched branch names and tip subjects and inspected selected trees. Text search included 33,665 distinct nonempty extractions, with previously indexed material reused. Code, issue, repository and commit searches were supplementary. Some broad result sets were sampled on the first page.

Two apparent Stephenson hits on non-default branches concern [disc-algebra functions](https://github.com/AlecKriebel/Math/blob/0100a185b3ae8ed23f63724584321b4e300a606f/unsolved_math_prioritization/attempts/2305065/public/FULL_PROOF.md) and [Blaschke products](https://github.com/AlecKriebel/Math/blob/d346678349c4d4c9c6e4e818e01701db0b07c7e8/unsolved_math_prioritization/attempts/2305066/public/PROOF.md). Nadi's [paper on implicit functions](https://arxiv.org/abs/2609.37451) uses an earlier construction from Stephenson for a different problem.

We did not locate an earlier complete statement matching the quantitative test in Theorem E or the matching estimate in Theorem F. The search did not inspect every file, earlier commit, unpublished manuscript or publication in all languages. It cannot establish priority.
