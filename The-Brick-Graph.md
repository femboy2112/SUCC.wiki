# The Yoneda Brick-Graph: localizing π base-16 normality

**Frame.** This is a *design*, per the repo metatheory at `README.md:337`:
"**construct categorically, verify relationally, certify globally through lawful source
interfaces**," where "local witness availability, global compatibility, source realization,
and proof authority are **independent gates**." The plan below decomposes the π base-16
normality gate into a graph of small, individually-verifiable Yoneda/compatibility bricks on
*concrete, already-built SUCC objects*, then names the single gluing edge where the
difficulty is forced to re-manifest. **It relocates the open problem; it does not solve it.**
No brick claims or assumes $`o(N)`$, normality, or Weil positivity.

**The gate (OPEN, never promoted).** π base-16 normality $`\iff`$ for all $`h\neq 0`$,

$$
S_N(h)=\sum_{n\le N} e(h U_n)=o(N),\qquad e(x):=e^{2\pi i x},
$$

with the explicit source carrier $`U_0=0,\ U_{n+1}=16U_n+r(n+1)`$,
$`r(x)=\tfrac{4}{8x-7}-\tfrac{2}{8x-4}-\tfrac{1}{8x-3}-\tfrac{1}{8x-2}`$. This gate is
**UNPROVEN**. A modulus bound such as $`N-O(\log N)`$ (which normalizes to $`1`$) is **not** an
$`o(N)`$ / cancellation result.

**Seam discipline (PICTURE vs EARNED).** Per the provenance ledger's reading protocol
(Concepts 10–15, `scratchpad/provenance/ANALOGY_PROVENANCE_LEDGER.md`): the author's figures
("circle = self-adjoint line," "primes as phases," "quantum tunnel," "oily-macaroni") are a
**descriptive vocabulary (the brush)**, decoded to real objects below and marked where a vibe
would cross the firewall. Only the theorems with status labels are EARNED. Yoneda itself is a
**tautology**: it *recognizes* a natural iso once woven from the ambient presheaf threads; it
cannot *manufacture* one. The restricted/finite-horizon agreement is established; the full
equivalence **is** normality and is OPEN (Concept 14).

---

## ATOMS (concrete SUCC objects + the small theorem each carries)

### Atom A — Restricted divisibility representable (the finite probe horizon)
- **Object.** $`y_{J_B}(n)=\mathrm{Hom}_C(-,n)\big|_{J_B}`$, the representable presheaf on the
  divisibility poset $`C`$ restricted to a finite observer subcategory $`J_B=\lbrace 1,\dots,B\rbrace `$.
- **Small theorem (Y1, sharp first-distinguishability).**
  $`y_{J_B}(a)\cong y_{J_B}(b)\iff B\lt  D(a,b)`$, where
  $`D(a,b)=\min_{p: v_p(a)\neq v_p(b)} p^{ 1+\min(v_p a,v_p b)}`$. A finite observer's probe
  family cannot separate two targets below its horizon; the natural iso is exact *within* $`B`$
  and never promoted to global equivalence.
- **Status.** **ESTABLISHED** (CY-1, DEMONSTRATED). This brick models "the restricted Yoneda
  agreement is established, the full equivalence is OPEN."
- **File.** `provenance/origins/fuckingrh/research/2026-10-10/CATEGORICAL_YONEDA_RESOURCE_FRONTIER.md` (Thm Y1, §1).

### Atom B — Real circle-torsion Pontryagin brick (the real-place character)
- **Object.** The finite clock $`G_m=\mathbb Z/m\mathbb Z`$ with dual
  $`\widehat{G_m}=\mathrm{Hom}(G_m,\mathbb R/\mathbb Z)`$; state-projection $`\pi_{n,m}`$ and
  character-inclusion $`\iota_{m,n}`$ (reversed arrows) and the evaluation square
  $`\langle\pi_{n,m}(k),j\rangle_m=\langle k,\iota_{m,n}(j)\rangle_n`$ in $`\mathbb R/\mathbb Z`$.
- **Small theorem (Y6).** This is an exact, rational-exact, zero-free finite$`\to`$continuous
  (Pontryagin) coupling to the **real circle** $`\mathbb R/\mathbb Z`$ torsion; the evaluation
  square commutes on the nose; a wrong inclusion multiplier is caught by mutation tests.
- **Status.** **ESTABLISHED** for finite torsion duality; the lift to the Archimedean
  Schwartz/Mellin/Weil core is explicitly **UNVERIFIED**.
- **File.** `CATEGORICAL_YONEDA_RESOURCE_FRONTIER.md` (Thm Y6, §8). This brick is where the
  *real* character $`e(hx)`$ of the gate lives — a different locally compact group from Atom C.

### Atom C — BBP 2-adic odometer source clock (the specific source carrier)
- **Object.** $`U_n=\mathcal T^n(0)`$ with $`\mathcal T(y)=\Phi(\Phi^{-1}(y)+1)=16y+r(\Phi^{-1}(y)+1)`$
  and $`\Phi(x)=\sum_{s\ge 0}16^s r(x-s)`$ on $`\mathbb Z_2\cong\mathbb Z_{16}`$.
- **Small theorems (PAPER-PROVED).** (BW-1) $`C_{\rm past}=\Phi(0)=0`$ exactly in $`\mathbb Q_2`$,
  via 2-adic logarithms of roots of unity; (BW-2) $`\Phi(n)=U_n\ \forall n`$; (BW-3) every block
  of $`16^k`$ consecutive times hits each residue $`\bmod 16^k`$ exactly once, so **every fixed
  2-adic character cancels exactly over complete periods** (PC-8); $`v_2(U_n-U_m)=v_2(n-m)`$.
  The compatibility content: the orbit is the representable that cancels on the **2-adic**
  character group — and the source zero $`C_{\rm past}=0`$ *distinguishes the specific four-pole
  BBP source* from a near-twin (Concepts 12–13: generic clock $`\neq`$ specific source).
- **Status.** **RESTRICTED-ESTABLISHED** — exact, but **on the 2-adic character group only**.
  This is explicitly **not** the real-circle cancellation.
- **Files.** `research/2026-10-27/BBP_BINWINDOW_ZERO_BOUNDARY.md` (BW-1/2/3);
  `research/2026-10-27/POINTED_CIRCLE_SOLENOID_TWO_ADIC_CLOCK.md` (PC-7, PC-8).

### Atom D — Cut-chart seam gauge cocycle (the overlap/transition datum)
- **Object.** The solenoid cut seam $`(1,z)\sim(0,z+1)`$ on $`(\mathbb R\times\mathbb Z_{16})/\mathbb Z`$;
  the chart-defect coboundary $`c_{a,n+1}-c_{0,n+1}=d_{n+1}-16d_n`$ (PC-1/PC-2); the midpoint
  representation budget $`\le \pi|h|/(16M)`$ (PC-4).
- **Small theorem.** The **complete signed character $`e(hx_n)`$ is invariant under cut choice**
  (PC-3); the seam defect is an **exact coboundary** — trivial in cohomology. This is the
  Čech-style transition function: it certifies the bricks agree *on overlaps*.
- **Status.** **ESTABLISHED** (universal for affine circle maps) and explicitly labeled "**a
  gauge, not a free saving**": it supplies *no* signed cancellation (PC-4, §2 and §7.3).
- **File.** `POINTED_CIRCLE_SOLENOID_TWO_ADIC_CLOCK.md` (§2, PC-1..PC-4).

### Atom E — Oily–Farey golden-γ defect $`\Omega=\varphi^{-1}-\gamma`$ (ideal vs realized)
- **Object.** $`\Omega=\lambda-\gamma`$, $`\lambda=\varphi^{-1}=1/(1+\lambda)`$ the all-ones Gauss
  itinerary, realized as $`\Omega_N=x_N-E_N`$ on the shared Farey/Gauss continued-fraction
  carrier ($`E_N=H_N-\log(N+1)\to\gamma`$); Oily packet PGF $`G(z)=1/(2-z)^2`$ selecting
  $`q^*=\varphi^{-2}`$.
- **Small theorem.** The **same** recursive arithmetic triangulation supplies both the ideal
  coherent path $`\lambda`$ and the realized logarithmic correction $`\gamma`$; their difference is
  a well-defined constant with certified finite bounds
  $`|\Omega_N-\Omega|\lt \tfrac1{F_{N+1}F_{N+2}}+\tfrac1{2N}`$ ($`N=64`$ proves $`\Omega\gt 0`$).
- **Status.** **RESTRICTED-ESTABLISHED** (classical ingredients, proved finite bounds) — and
  explicitly **not canonical**: "the choice of golden reference is **not structural**"
  (`OILY_MACARONI_SOURCE_BRIDGE.md:189`); it does **not** identify a unique source from a
  finite prefix, and it does **not** pick out π. It decorates the graph with a defect constant;
  it does not force the gate.
- **Files.** `research/2026-10-27/FAREY_GAUSS_GOLDEN_GAMMA_GENESIS.md` (§2–4);
  `research/2026-10-26/OILY_MACARONI_SOURCE_BRIDGE.md`.

---

## EDGES (how the bricks would glue — the overlap/compatibility conditions)

```
            Weyl functor-of-points (restricted)
        A ───────────────────────────────────── B
   finite probe                           real-place character  e(h·)
   horizon (Y1)                                  (Y6)  │
        │                                              │  ★ WALL EDGE ★
   resource budget  (D: π|h|/16M)            real ⟷ 2-adic mixed character
        │                                              │
        D ───────── chart coboundary ───────────────── C
   seam gauge        (solenoid transition:      2-adic odometer source clock
   (PC-1..4)          (1,z)~(0,z+1), PC-2)          (BW-1/2/3, PC-7/8)
                                                       │
                                            shared CF/Gauss carrier (#340)
                                                       │
                                                       E
                                           Oily–Farey defect Ω=φ⁻¹−γ
```

- **A — B (established finite agreement; OPEN extension).** Both are probe families
  $`\mathrm{Hom}(-,X)`$: A is the finite divisibility horizon, B the finite real-circle character
  horizon. They glue as two restrictions of the Weyl criterion read as a functor of points.
  Overlap condition = finite-horizon natural iso (**established**). The OPEN part is extending
  B's probe family from torsion/finite characters to **all** $`h\neq 0`$ — that extension *is*
  the gate.
- **C — D (established, trivial holonomy).** D is literally C's transition function between cut
  charts; the overlap datum is the coboundary PC-2, whose class in $`H^1`$ is **zero**. Glues
  cleanly, carries **no** cancellation.
- **D — A (established).** The midpoint budget $`\pi|h|/16M`$ is the resource bound on the finite
  observer A — a representation budget, explicitly **not** a signed saving.
- **C — E (established, choice-dependent).** C and E share the recursive continued-fraction /
  Gauss carrier (PR #340 "embeds Oily characters in the BBP logarithmic one-boundary",
  `FAREY:9`). E measures an ideal-vs-realized defect on that carrier but is a **choice**, so it
  cannot force the real cancellation.
- **B — C (the WALL EDGE).** The real-circle character brick B and the 2-adic source clock C
  must agree on the **same** orbit $`U_n`$. The overlap is the real$`\leftrightarrow`$2-adic
  *mixed-character* comparison. This edge does **not** glue for free — see below.

The gluing law is the repo's own (PR #27, `FAREY:9`, `LOCAL_GLOBAL_YONEDA_GLUE_2026-10-12.md`):
**local Čech/Yoneda bricks glue iff all overlap holonomy constraints vanish**; the exact finite
model is Proposition MC-2, $`\exists x:\delta x=t\iff [t]=0\in H^1(G;\mathbb F_2)\iff \bigoplus_{e\in\gamma}t_e=0`$ on every closed walk (`SUCC_META_GENERATIVE_CHOICE_DESCENT.md:199-222`).

---

## PREDICTED WALL

The **B — C gluing edge** — the Archimedean (real-circle) $`\leftrightarrow`$ 2-adic place
overlap — is where the Čech $`H^1`$ holonomy is predicted to **refuse to vanish**, and it is the
single step that must carry the irreducible $`o(N)`$ cancellation of the specific BBP source.
(See the one-paragraph statement in `predicted_wall`.)

---

## FIREWALL LEDGER (what this design is NOT allowed to claim)

- π base-16/base-3 normality **OPEN**; the gate $`\forall h\neq0,\ \sum_{n\le N}e(hU_n)=o(N)`$
  **UNPROVEN**. $`N-O(\log N)`$ is a modulus bound, **not** $`o(N)`$.
- **RH proved: NO.** Function-field RH is proven (Weil/Deligne, genuine Frobenius spectrum +
  intersection positivity); number-field RH is **not**; the analogy has **not** transferred
  (missing geometry over $`\mathrm{Spec} \mathbb Z`$). Connes' RH $`\iff`$ positivity is a
  **reformulation, not a proof**.
- Positive physical/semantic/Gram/spectral positivity is **not** completed Weil positivity.
  No brick constructs a positive Weil form (`SUCC_GAMMA_PRIME_PATH_GERMS.md:13`; CY-6 UNVERIFIED).
- 2-adic Haar equidistribution + isometry + matching leading BBP decay + zero seed does **not**
  imply real-circle normality — **REFUTED** with exact receipt PC-9 ($`U_n^*`$ has real average
  $`\to1`$). Borel measure-one normality is **not** progress; Champernowne/Copeland–Erdős are
  constructed-to-win, not natural constants.
- Yoneda is a **tautology** (recognizes, never manufactures); $`F_\infty`$ is terminal,
  ind-representable, **not finite-integer-representable** (`INFINITE_REALIZATION_LIMITS.md`) —
  the gap is exactly at the infinite probe. A diagram/analogy is **not** a theorem.
- Colimit / profinite / adelic completion is a limit **object**, not a completed infinite
  computation. "Quantum tunnel" is metaphor — ambient presheaf/coend leverage — **no** physical
  quantum mechanics, **no** speedup. No ζ nontrivial-zero positions as inputs.
- **Decomposition relocates the difficulty to the gluing; it does not reduce it.** The author's
  math is the brush (PICTURE), not lemmas; every seam above is marked.
