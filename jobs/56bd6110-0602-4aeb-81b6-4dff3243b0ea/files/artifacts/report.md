# Referee report | Golden spheres, icosians, the Leech lattice and companion claims

**Decision — major revision.** The strongest result survives scrutiny. For every nonzero triple of eight-component integer vectors the encoded quadratic form is at least four in the paper's units. I found no kernel escape. The title and abstract conflate several different arguments. There is no formal map from the polyhedra to the icosians, or from the Leech lattice to modular curves. The last computation can run independently of all preceding lattice results. The companion's mirror test is invalid even as a test of planar chirality.

## Evidence and scope

Line numbers count physical lines from one in these snapshots. PDF references use printed pages and named passages. **Replay** means accepted by Lean on these inputs. **Independent** denotes my calculations or deductions. **External** denotes results requiring literature. **Unverified** means evidence is insufficient here, without implying falsity.

|Key|Public source|
|---|---|
|P|[Paper 01](https://pds.ein.place/drop/launch-20261223/formal-publishing/paper-01-hexagon/main.tex)|
|M|[MonsterParade](https://pds.ein.place/drop/launch-20261223/einbow-shelf/papers/MonsterParade.lean)|
|C|[CheckMonsterParade](https://pds.ein.place/drop/launch-20261223/einbow-shelf/papers/CheckMonsterParade.lean)|
|T|[TwoSpheres](https://pds.ein.place/drop/launch-20261223/einbow-shelf/papers/TwoSpheres.lean)|
|H|[Stage3HingeKissing](https://pds.ein.place/drop/launch-20261223/einbow-shelf/papers/Stage3HingeKissing.lean)|
|S|[Stage4ShingledMonotile](https://pds.ein.place/drop/stage4-3d-monotile-studio/Stage4ShingledMonotile.lean)|
|I|[Invitation](https://pds.ein.place/drop/launch-20261223/INVITATION-TO-IMD.md)|
|R|[The Return, revision 2](https://pds.ein.place/drop/morningstar-hunt-launch-01/the-return/paper/The-Return.pdf)|

I 13–17, 29–31 requests reproducibility and describes a pinned corpus. The eight URLs alone supply no independent digest commitment. The following SHA-256 values identify the reviewed bytes. The census, wall and suppression claims lack specified statements here and receive no endorsement.

```text
1d7fb785a03ff35cbd3b77410f3ec471dae9d3605d73ddb09132a5a5b2a64091  main.tex
6166b0eaf6d82ba50c3db76ccb39ba6f36a5c96f09aad3a46386414ab90ebf93  MonsterParade.lean
69593191f4822cb949d6d29bd7a26e1f0840335148618f4ea7295ea84a0028a1  CheckMonsterParade.lean
99980c82019ac2fe2affeca2bd015666cee27890c871c42985782af7f3a15bc1  TwoSpheres.lean
19bb500f65e88ab580746863772edc54ffe95d1c1dcadc818cc7e36d58d60ac2  Stage3HingeKissing.lean
72db757b8f3c90f91cc2b9a0fcde4328d31e1c38c292e5cc49cfd68ebf2febac  Stage4ShingledMonotile.lean
ca97c46474fd81fbea01069d6e0e5ad6c1fcd5271907d6539f1ae0bf65e955e5  INVITATION-TO-IMD.md
1880f01819d8bcb0912d2ad6a0d1fdcf2445cdcd65c48ac85425aa1520ed3c30  The-Return.pdf
```

## 1. Proof & Kernel Hygiene Check

### Replay and trust boundary

I used the [official Lean 4.35.0 release](https://github.com/leanprover/lean4/releases/tag/v4.35.0), commit `eb6cafb7290e8bd5f2937522d8d804f58f02bafc`. I compiled each of M, T, H and S from source with `lean -o Name.olean Name.lean`, then ran `LEAN_PATH=. lean CheckMonsterParade.lean`. Separate importing clients issued `#print axioms` for every explicit theorem in its namespace, including nested AbGroup declarations. I also printed dependencies of copies of C's four proposition-valued definitions. All passed.

|File|Explicit theorems|No axioms|propext and Quot.sound only|Those two plus Classical.choice|
|---|---:|---:|---:|---:|
|M|38|0|2|36|
|T|9|5|1|3|
|H|9|6|1|2|
|S|2|0|0|2|
|C|1|0|0|1|

**Zero detected escapes.** After removing block and line comments I found zero occurrences of the tokens `sorry`, `admit`, `sorryAx`, `axiom`, `native_decide`, `implemented_by`, `unsafe`, `extern`, `ofReduceBool` or `ofReduceNat`. The dependency results are stronger evidence than a scan. All five P 161–165 entries use the three standard axioms. “Dependency-free” means stock Lean including implicit Init. C 1 imports M. This is ordinary kernel replay, with no independent verification of the compiler or kernel implementation.

**Control and reporting defect.** Changing only S 165's expected pair from (24,24) to (24,23) made Lean reject S 175 as false. P 148–176 describes a different harness, outside the supplied set. C 35–39 prints four main theorems and a witness, omitting M 606's evenness theorem as a direct query. I checked it separately. C 5, 8, 11, 30 generate `linter.defProp` warnings. C 18–28 proves a lower bound at one input. To witness attainment, assert equality to 16. Independently, the first basis element has norm 2 and its image has two components of norm 4 and one zero, giving exactly 4 after division by two.

### Paper 01 | statement audit

**Two spheres (P 37–38, 48, 64–82, 161).** M 90–111 constructs 8+16+96 points and a scaled copy. M 218–254 checks generator actions with exact halves and a spanning traversal. Identity is index 1 (M 92). The coverage and length conditions rule out a repeated or out-of-range destination. Associativity and unit cancellation in actual quaternions turn the traversal into a group-generation proof on paper. The abstract group identification and rotation lift are external. M 256–290 checks distinctness, norms, span witnesses in both directions and closure on basis inputs. M 148–167 reconstructs the input after divisibility checks. Extension by linearity is sound. The theorem at M 292–293 states a Boolean equality, without universal quantification over all quaternions of minimal norm.

**Independent exhaustion.** For integral norm coefficients in P 71, positivity gives −φ < b < 1/φ, hence b is −1 or 0. This alone counts no vectors. Integrality follows from closure under conjugation and products and the scalar intersection with the ring (the triangular basis M 124–132 forces both scalar coefficients in doubled coordinates even when imaginary coordinates vanish). Alternatively the enumeration below gives exactly 240. The two radii use the physical quaternion embedding. All 240 have the same rational lattice norm. P 70 should specify that twice the rational self-pairing equals the displayed sum, which vanishes only at zero.

**Gram matrices (P 78–82, 115–119, 162).** M 182–212 uses positive pivots and exact previous-pivot division. The update is the bordered-minor identity with initial divisor one. By induction the pivots are the leading determinants. This argument, Sylvester's criterion and identification of the rank-eight even unimodular form with E₈ are external to the Boolean tests. M 281–290 and 321–338 check divisibility before division, symmetry, even diagonals and specific pivot lists ending at one. The 24-vector list has checked length. A large diagonal alone would give no lower bound on arbitrary combinations.

**Bridge and inverse (P 87–111, 127).** The displayed intersection proof works. In a noncommutative ring hI and h̄I are **right** ideals generated by left multiplication. P 93 calls them left ideals. P 127 equates an ideal to a vector. Write w = x+y+z ∈ h̄I. M 633–639 gives a doubled coefficient witness in one direction. The reverse follows on paper from h h̄ = h̄ h = 2. M 314–319 checks constants, while M 446–469 supplies exact multiplication identities on the parametrized domain. Arbitrary doubled quaternions cannot safely be halved using integer division (M 64).

Here is the missing converse to P 107. Recover ha = x−z, hb = x−y and h̄c = y+z−x. The first two belong to hI by congruence, the third to h̄I since it is the sum minus 2x. Each preimage is unique by multiplication by the conjugate and cancellation of 2. Substitution recovers all three coordinates. Conversely the displayed parametrization gives the congruences and sum immediately. This proves the free parametrization on paper. M 596–605 and 664–681 provide forward identities without stating that equivalence.

**Universal result (P 123–129, 163–164).** M 113–121 uses eight unrestricted integers per block. M 488–563 proves positivity properties and the coefficient norm expansion. M 606–609 proves existence of an integer m with scaled pairing 8m. Nonnegativity requires the separate sum-of-squares result. M 704–707 really quantifies over all triples subject only to nonzero input. Since bcsNorm2 is twice the paper's block norm and leechInner4 is four times the lattice norm (M 305–311, 718–725), 16 is the correct cutoff. Zero output forces zero input by the inverse above. At lattice norm two the only unordered block patterns are (2,2,0) and (4,0,0). Differences with a zero component lie in hI, with norms divisible by four. In the second case the sum also belongs to h̄I, forcing divisibility of the norm by eight (M 641–651). This excludes both cases. P 59,119 correctly reserves the Leech identification for classification.

**Modular arithmetic (P 40, 57, 135–149, 165).** M 837–857 uses trial division through n−1 and primitive reduced forms with positive boundary tie breaks. For reduced forms 3a² ≤ |D| ≤ 388, so a ≤ 11 and the cap 12 suffices. M 859–882 supplies (0,0) for 2 and 3 by definition. For larger primes it encodes the prime-level genus and Riemann–Hurwitz formula g⁺ = (g+1−F/2)/2. The fixed-point input F is h(−4p) for p ≡ 1 mod 4, otherwise 2h(−p) or 4h(−p) for residues 7 or 3 mod 8 respectively. For example at 11 the only reduced primitive form of discriminant −11 is (1,1,3), giving g=1, F=4 and g⁺=0. Supply the fixed-point theorem and conductor-two class number formula explicitly. M 884–906 verifies defined outputs and two exact lists below 100, with no modular curves, proof of those formulas, Monster order or exclusion of larger primes. It inserts 196560 as a literal. The identities 98580+98304 and 1+196883 are arithmetic only.

### Companion certificates

**T 113–133, 135–242.** Six explicit meshes pass edge, radial, plane-distance, nonzero determinant and signed moment tests. Establish consistent orientation, closed embedded boundary and contact of perpendicular feet with triangles before interpreting plane equations as inscribed spheres. The triangular bipyramid already has two vertex radii (T 159–160). “Outer” should denote the maximum centered distance.

**Countercheck to P 48.** T 207–215 and 231–237 give squared inner radii 4φ²/[3(2+φ)] and φ⁴/3. The raw ratio is φ√(2+φ)/2, unequal to φ. Divide each inner radius by its own outer radius (2 and √(2+φ)) and the ratio becomes φ. Specify common outer radius and aligned centers. H 37–57 checks a dot-product identity on four sets of supplied values, including the normalized step. It neither derives the inputs uniquely from (1,−3) nor imports T.

**T 301–321, 375–393, 522–532, 553–602.** The penny counts are for three lists. The 17-point example has ten triangles, so its 27 edges against threshold 25 cannot refute a triangle-free bound. The height conclusion forces all offsets zero given the stated seam sums and three height differences in an abelian group. Zero offsets with equal heights satisfy the premises. The route check gives length/multiplicity pairs (8,4), (6,1), (10,4) in the specified graphs, reciprocity through tick 16 and nine distinct skews at tick 16. No all-time law follows. Likewise H 367–386 assumes z₀=0 and thirteen seam matches, yielding alternating values and a conditional height equality. Geometric realization of these constraints remains separate.

**H 99–113, 170–193, 195–289.** The byte calculation divides intermediate coefficients by two without a membership check. Justify it on the orbit by proving that multiplication preserves the integral basis and induces the claimed residue action. Two seed frames are checked for orthogonality. The orbit propagates one representative per node. The tests verify 120 double hits, a disjoint 1+120+135 partition, two distributions with fifteen blocks of sixteen, and a frame lookup on ordered pairs. No universal frame-size upper bound appears. H 251–253's commentary about joint multiplicities is stronger than the marginal counts alone. H 274–286 **defines** three contributions by products. Neither an incidence relation, a field of order 16, nor a map realizing a projective plane is constructed. A set of 273 labels with empty incidence also satisfies the cardinality equation. Describe a numerical factorization unless an incidence theorem is supplied.

**Independent shell check.** I recomputed the following with integer enumeration, without using the H orbit or its block formulas. For each block norm n enumerate eight integers in [−4,4] with sum of squares 2n by subtracting successive squares from the remaining budget. Interpret successive pairs (u,v) as doubled coordinates (u−v)+vφ. Solve the triangular system of M 124–132, discarding nonintegral solutions. Record the eight coefficient parities as a byte. The bound is exhaustive since 2n ≤ 16.

|n|vectors|multiplicity by occupied residue|
|---:|---:|---|
|2|240|120 × 2|
|4|2160|135 × 16|
|6|6720|120 × 56|
|8|17520|135 × 128 and one × 240|

Let A and B be the residues of h and h̄ times the norm-two vectors, adjoining zero in each case. I obtained 16 each with intersection {0}. These exhaust the two images modulo 2 since those images intersect trivially by P 100–104 and their sizes multiply to at most 256. For counts Nₙ(i) in each byte, set N₀(0)=1 and unoccupied entries to zero. For each ordered norm pattern (a,b,c) sum

`N_a(i) N_b(j) N_c(i XOR j XOR k)`

over all bytes i,j and over k in B subject to i XOR j and j XOR k belonging to A. This imposes the difference and sum conditions exactly since both ideals contain 2I. The ordered totals for (8,0,0), (6,2,0), (4,4,0), (4,2,2) were 240, 0, 3840, 61440. Multiplying by permutation counts 3,6,3,3 gives **196560**. This independent check supports the shell count without upgrading H's theorem type.

**S 22–53, 57–97.** Collision means some component of an aligned sum is positive. Flip reverses three entries. Both lock inequalities reduce to s₁ > s₀. The enumeration tests seven conditions at S 85–91, omitting the lock, then checks the lock only for the canonical profile. For instance (1,−1,0) passes that filter and fails the lock. Thus the “all 8” comment at S 76–77 needs correction. The length check gives four, without asserting the displayed list as a set. There is no solid, corner compatibility, treatment of shifted or tilted contacts, covering argument, rigidity theorem or exclusion of periodic tilings. S 68–69's global motion claim is unsupported.

**S 142–175.** Closure, fourteen unit steps and signed shoelace value 8A = 24+24√3 pass. Simplicity requires a separate intersection test. S 167 hardcodes a turn list. I recovered it from successive headings modulo 12, including wraparound. S 168–171 compares against negated reversal. Reflection negates turns and reversing traversal negates them again, so compare with plain reversal up to rotation. Indeed the given signed turns sum to 12 while negated reversal sums to −12. Even a square with turns (3,3,3,3) passes this purported asymmetry test. Independently none of the fourteen shifts of **plain** reversal match this word. Thus the particular marked walk survives the corrected test. For the unmarked outline handle the straight vertex by merging collinear edges and tracking lengths, or prove that the midpoint of the unique double edge is preserved. S 9 advertises penny clearance, absent from S 174.

### The Return | independent checks and unresolved evidence

* **R pp. 1–3, Proposition 1.** Correct for group homomorphisms. Tensoring a surjection with the rationals preserves surjectivity, impossible through dimension two. The paper properly avoids asserting a quotient. A finite binary encoding is compatible with the obstruction. The retained H+T=2S curve claim on p. 2 needs a common parametrization and aligned source arrays. I did not verify it.
* **R pp. 2, 7–8, [8].** Both Appendix B input hashes matched the [ladder](https://pds.ein.place/drop/monotile-scaffold/assets/Return-Ladder-001.json) and [shape](https://pds.ein.place/drop/monotile-scaffold/assets/CASPr.shape.json). The [matrix](https://pds.ein.place/drop/monotile-scaffold/assets/return-matrices.json) and [translation](https://pds.ein.place/drop/monotile-scaffold/assets/ladder-translations.json) hashes matched the [receipt](https://pds.ein.place/drop/monotile-scaffold/RANK-RECOMPUTE.json). I eliminated each row against normalized rational pivots, obtaining Spectre (0,3,4,4,4,4) and binary (0,2,2,2,2,2) on 8, 74, 619, 4948, 6000, 6000 rows respectively. Matrix line 4 records integer recovery with a 2×10⁻⁷ check. Exact elimination certifies the recovered rows. It cannot certify that decimal recovery preserved relations. Supply symbolic translations or a separation bound. The last two levels are sampled. Even earlier completeness needs a generation proof. With ten tiles in two groups, eight rows are consistent with differences to representatives, fewer than all unordered equivalent pairs (at least twenty). If that is the method, specify it and prove spanning by subtraction.
* **R pp. 3–4, Lemma 1 and Proposition 2.** The imaginary part kills b,d and the real part kills a,c by irrationality. The scaled inverse requires A ≡ b and C ≡ d modulo two. I enumerated all 2401 distinct scaled tuples. Using zero-based face order as serialized and zero-based point indices, I independently encoded and decoded the 54 records with CSP1, the raw digest, two index bytes and zigzag coefficients. All coefficients fit one varint byte. I got 54 distinct 42-byte strings and 15 distinct quadruples. Publish the face numbering and a test vector because object key order can change across readers. Canonical self-delimiting fields give injectivity on the bounded domain. The [negative controls](https://pds.ein.place/drop/monotile-scaffold/CODEC-RECEIPT.json) are author reports. I did not rerun their parser.
* **R pp. 4–6, [2].** The two-path examples compute correctly. A count of two does not preserve path identities. For arbitrary weights state the products along each route. [Perrone, introduction summarizing Theorem 4.3](https://arxiv.org/pdf/2612.30931#page=3) supports the reachability qualification. Clarify that off-diagonal zero is finite and distinguish a matrix with all entries finite from individual finite entries. No CASPr category is constructed. Appendix A follows conditionally from strict chirality and literal coexistence of mirror partners. The 172-index premise of [1] was not independently checked. The governance proposals are outside the proof.

## 2. Mathematical Novelty vs Classical Literature

1. **Conway–Sloane.** P 47, 66, 188–192 should cite [third edition, chapter 8, §2 especially §2.2](https://link.springer.com/book/10.1007/978-1-4757-6568-7) for the icosian and Turyn-type constructions. State the change of golden basis and normalization before assigning the exact functional c+d to that reference. I verified the chapter scope, without confirming a verbatim normalization. The contribution supported here is explicit proof engineering and a compact coefficient argument. There is no demonstrated priority for the lattice construction.
2. **Wilson (1986).** P 194–197 matches [Wilson's bibliography](https://webspace.maths.qmul.ac.uk/r.a.wilson/publications.html). His [later account, introduction and references 1 and 14](https://webspace.maths.qmul.ac.uk/r.a.wilson/pubs_files/octoLeech1.pdf) traces the icosian Leech model to Cohen and Tits in 1980. Add Tits, *Journal of Algebra* 63, 56–75. I could not confirm the exact sided congruence of P 107 in the 1986 article. Give a page and coordinate conversion or present it as the authors' formulation. The intersection identity uses only a central invertible sum and conjugate product two. Priority for this short argument remains unestablished.
3. **Ogg (1975).** [Exposé 7, closing corollary and subsequent order display](https://www.numdam.org/article/SDPP_1974-1975__16_1_A4_0.pdf) explicitly gives all primes through 31 and 41,47,59,71 and the supersingularity interpretation. P 137–142 agrees. This external result covers the unbounded assertion. Add the exposé number to P 199–202.
4. **FLM (1988) and Borcherds (1992).** P 204–213 concerns the construction of the moonshine module and the subsequent proof of the moonshine conjectures. Compare the [FLM construction announcement](https://doi.org/10.1073/pnas.81.10.3256) and [Borcherds, abstract and discussion of V](https://math.berkeley.edu/~reb/papers/monster/monster.pdf). These establish substantial structure beyond dimensions. M 892–897 supplies no product, group action, conformal vector or graded traces. I did not check the 1988 book page by page. P 59 and 149 alternate between a full vertex operator algebra and its weight-two space. Define the allowed geometric operations, equivalence and target structure. Treat “single-piece” and “intrinsic” as programme questions until precise. Existing Atkin–Lehner involutions already have a modular interpretation.
5. **Smith–Myers–Kaplan–Goodman-Strauss (2024).** Distinguish [the hat](https://arxiv.org/abs/2303.10798) from [the chiral paper](https://arxiv.org/abs/2305.17743). The latter distinguishes restricting motions for Tile(1,1) from enforcing strict chirality by modifying edges. S proposes a different local three-dimensional rule. Applying planar aperiodicity would first require a projection theorem for every allowed spatial tiling and an argument about vertical periods. Even periodic stacking of an aperiodic planar layer has a vertical period.
6. **Return modules and packing.** R p. 6 question 2 must address [Baake–Gähler–Mazáč–Sadun §4, equation (5) and Remark 7](https://arxiv.org/pdf/2411.15503#page=15), which already supplies a four-generator basis for the CASPr return module. Identify the map to the measured model and specify what substitution compatibility remains. P 59, 215–218 correctly treats [optimal packing and periodic uniqueness](https://annals.math.princeton.edu/2017/185-3/p08) as external. Neither follows just from rootlessness.

## 3. Publication Readiness Verdict for Hexagon / Zenodo / arXiv

These are editorial recommendations, without a determination of venue eligibility.

|Priority|Locations|Required action|
|---|---|---|
|HIGH|P 24, 37–40, 48, 52–59, 161–165|Revise abstract and table to separate normalized geometric examples, finite checks, universal coefficient theorems, and external classification and genus formulas. Remove any implication of a Leech-to-Ogg deduction.|
|HIGH|P 71–82, 93–107, 127, 135–142|Add shell exhaustion, the determinant argument, inverse parametrization and genus inputs. Fix ideal handedness and membership.|
|HIGH|H 248–286, S 68–94, 166–175|Withdraw projective incidence and global tiling implications. Correct the mirror predicate and test against symmetric controls. Scope the mechanical claims to registered seams.|
|HIGH|R pp. 2, 6–7 and matrix line 4|Qualify exactness at integer recovery, document translation generation and reconcile the infinite question with the published basis.|
|MEDIUM|P 148–184, C 18–39|Archive a versioned manifest, harness and output. Query all five table entries and add an equality witness. Replace the prospective DOI when available.|
|MEDIUM|P 47, 149, 188–213, R p. 4|Supply pinpoint references, precise novelty questions and interoperable address examples.|
|LOW|C 5, 8, 11, 30, S 9, 157–164|Use theorem declarations, synchronize the header and remove exploratory comments.|

**Hexagon** — return for major revision. A defensible paper centers on the universal coefficient proof. **Zenodo** — suitable for a versioned research snapshot now with this scope and known defects disclosed. Preserve the original and corrected versions separately. **arXiv** — revise before circulation as a theorem paper. Separate the computational notes from the conjectural geometry and retain the explicit limits on sampling. No assertion of first formalization or independent community review is warranted by this audit.
