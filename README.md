# Disproof of Theorem 3.2(I) and Symmetric Classification for Fermat-Type Difference Equations (`arXiv:2502.02940`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4729](https://img.shields.io/badge/unsolved--science-PR%20%234729-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4729)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990798.svg)](https://doi.org/10.5281/zenodo.24990798)
[![Verify Lean 4](https://github.com/sntntHb/fermat-two-shift-classification-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/fermat-two-shift-classification-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization addressing **Section 3, Theorem 3.2(I)** (`\label{th5}`, lines 412–440; Case 3, lines 716–811) and **Open Problem 2** (line 405, originally Liu & Yang 2016) of `arXiv:2502.02940` (*On meromorphic solutions of certain Fermat-type difference and analogues equations*, `FORM-21034`).

## Main Results

1. **Complete Refutation of Theorem 3.2(I) and Case 3:** Theorem 3.2(I) of `arXiv:2502.02940` claims that every transcendental meromorphic/entire solution of $f(z+c_1)^2 + f(z+c_2)^2 = f(z)^2$ with hyper-order $\rho_2(f) < 1$ has finite order and constant shift ratios $f(z+c_1)/f(z)$ and $f(z+c_2)/f(z)$. For $c_1 = 1, c_2 = -1$, the explicit elementary transcendental entire function

$$
f(z) = e^{-\frac{i\pi}{6} z} + 2 e^{\frac{i\pi}{2} z} - 2 e^{\frac{7i\pi}{6} z}
$$

has order $\rho(f) = 1$, hyper-order $\rho_2(f) = 0 < 1$, and infinitely many simple zeros, solves $f(z+1)^2 + f(z-1)^2 = f(z)^2$ identically on $\mathbb{C}$, yet has a non-constant meromorphic shift ratio $f(z+1)/f(z)$ (algebraically certified by a nonzero determinant $-42 \neq 0$).
2. **Complete Bidirectional Classification for $c_2 = -c_1$ (Symmetric Case of Open Problem 2):** Every solution of $f(z+c)^2 + f(z-c)^2 = f(z)^2$ satisfies $f(z+3c)^2 = -f(z)^2$. Decomposing $f(z) = e^{-\frac{i\pi}{6c} z}(A_0(z) + B_1(z) + B_2(z))$ into the three shift-eigenvalue components gives the exact equivalence $f(z+c)^2 + f(z-c)^2 = f(z)^2 \iff B_1(z)^2 + 2 A_0(z) B_2(z) \equiv 0$.

*Scope note:* Completely disjoint from Section 2 / Theorem 2.1 (open PR `#1842`). General incommensurable shifts $(c_1, c_2)$ in Open Problem 2 remain open.

## Repository Contents

- [`FermatTwoShiftClassification.lean`](FermatTwoShiftClassification.lean) — Standalone pure Lean `4.36.0` formalization (1,405 lines, 11 exported theorems using only `[]`, `[propext]`, or `[propext, Quot.sound]` — zero `Classical.choice`).
- [`REPORT.md`](REPORT.md) — Complete mathematical proofs, gap analysis of Case 3, and prior-art audit.
- [`verify_all.py`](verify_all.py) — Portable stdlib-only verification script (hygiene, Lean 4 compilation and `#print axioms` audit, exact $\mathbb{Z}[\zeta_{12}]$ / Laurent polynomial identities, and complex-plane checks).

## Quick Verification

```bash
python verify_all.py
```

Expected result: exit code `0`, zero warnings, all 11 exported theorems verified with standard axioms only.
