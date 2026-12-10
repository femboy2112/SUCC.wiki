# Observational General Relativity

> *Status banner: everything on this page is **classical** geometry or **proved-local** within stated hypotheses. **No quantum gravity, no quantized metric, and no physical derivation of spacetime from arithmetic is claimed.** π normality and RH are untouched here and remain **OPEN**. The repository wins any disagreement.*

---

## Why a theory of observers grows a geometry

**In plain terms.** If an observer builds knowledge by interacting with a source along *paths*, then the natural questions are geometric: which paths are allowed, how do two paths compare, what bends them? The project found that the honest way to ask these questions is the language Einstein already built — curvature, geodesics, stress-energy — used as **classical mathematics**, not as a claim about physical reality.

**The bridge.** Start from the operational triangle (the author's "corner" picture) and ask for a metric whose curvature reproduces it. In two dimensions this is an exact identity:

```math
\sqrt{-g}\,R \;=\; -2\,\partial_a\partial_x \alpha,
```

a clean **PROVED-LOCAL** (SymPy-verified) corner-curvature relation. It says nothing yet about dynamics — it is a statement about shape.

**The precise statement.** Lifting to a dynamical theory, the project writes a **native Einstein–Hilbert action** in dual form and derives the metric equation, the cosmological term $`\Lambda=\kappa\lambda`$, and a trace-flux law. Its status is exact but **supplied by declaration**: the action is specialised, not *inferred* from the arithmetic. Honest label: **CLASSICAL + PROVED-LOCAL**, with the explicit caveat (in the source) that "the native carrier uniquely supplies this action" is **not** yet a theorem.

---

## Exact solutions, and a wormhole that is a theorem (of geometry)

**In plain terms.** Given the action, you can actually *solve* it and get spacetimes: a positive-energy exterior, and a two-sided bridge joining two regions — an Einstein–Rosen bridge.

**The bridge.** The native exterior metric

```math
ds^2 \;=\; -F\,dt^2 \;+\; \frac{D}{y^2 F}\,dy^2 \;+\; \beta y\,d\Omega^2
```

solves the Einstein–matter equations exactly: the tensor $`\mathrm{Ric}-\kappa\big(T-\tfrac12 T g\big)-\Lambda g`$ is the **zero matrix**, re-derived independently with exact symbolic algebra. The Einstein–Rosen bridge is a classical analytic two-sided extension on a declared domain.

**The precise statement — and the boundary.** These are **PROVED-LOCAL / CLASSICAL** results about *inverse-designed* geometries: the matter coefficients are chosen to make the equations hold. That is a legitimate **existence** construction, and the dossiers say so plainly. It is **not** a derivation of matter from the BBP source, **not** a uniqueness claim, and **not** a statement about stability or global evolution.

---

## What is honestly open

- The **map from the arithmetic source to a calibrated stress-energy** is not supplied; every stress here is a **separately declared classical field**.
- The sharp focusing/detector results (the moonshot's gravity route) are **CONDITIONAL** on a future-complete caustic-free ray and a uniform sensitivity constant that **no mechanism provides** — see [[The Talisman and the Epistemic Loop|The-Talisman-and-the-Epistemic-Loop]].
- One headline equivalence (finite-strength all-mode "normality equivalence") is a **CONDITIONAL criterion**, and its gravitational contrast is **not numerically resolved** — it rests on a paper identity, not a resolved computation.

*See also: [[The Gamma Operator and ER=EPR|The-Gamma-Operator-and-ER-EPR]] · [[What We Have and Have Not Proved|What-We-Have-and-Have-Not-Proved]].*
