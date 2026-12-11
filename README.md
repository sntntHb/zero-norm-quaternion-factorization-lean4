# Zero-Norm Left Polynomial Factorization in Split & Dual Quaternions in Lean 4 (`arXiv:1803.06194`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4815](https://img.shields.io/badge/unsolved--science-PR_%234815-brightgreen)](https://github.com/Okidoki9903/unsolved-science/pull/4815)
[![Verify Lean 4](https://github.com/sntntHb/zero-norm-quaternion-factorization-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/zero-norm-quaternion-factorization-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25076072.svg)](https://doi.org/10.5281/zenodo.25076072)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) complete resolution of **Remark 2** (zero-norm left polynomials, $\nu(C) = 0$) from Zijia Li, Daniel F. Scharler, and Hans-Peter Schröcker, *Factorization results for left polynomials in some associative real algebras: State of the art, applications, and open questions* (`arXiv:1803.06194`, *J. Comput. Appl. Math.* 349, 2019, pp. 508–522; `FORM-21756`).

## Main Results

1. **Definition-2 Factorizability over Split Quaternions (`zero_norm_def2_factorization_iff`, `conjugate_annihilation_iff_right_ideal`, `zero_norm_def2_two_param_family`):** Over any Quadratic Factor Property (QFP) field $K$ ($\mathrm{char}\,K \neq 2$), a zero-norm $C \in \mathbb S_K[t]$ of degree $n \ge 1$ possesses a Definition-2 factorization $C = c_n(t - h_1)\cdots(t - h_n)$ if and only if $c_n^* C = 0$ if and only if $\forall k,\; c_k \in c_n \mathbb S_K$, and whenever it exists there is an explicit injective 2-parameter family $K \times K \to (\mathbb S_K)^n$.
2. **Exact Sandwich Factorization for All Zero-Norm Polynomials (`rank1_decomp_of_det_zero`, `zero_norm_sandwich_iff`, `zero_norm_universal_sandwich`, `no_mid_sandwich_t2_plus_1`):** Via Euclidean Bézout rank-1 decomposition $\Phi(C) = g \cdot u v^\top$ ($n = d_g + d_u + d_v$), a position $k$ sandwich factorization $(t - h_1)\cdots(t - h_k) \cdot c_n \cdot (t - h_{k+1})\cdots(t - h_n)$ exists if and only if $d_u \le k \le d_u + d_g$ and $g = g_1 g_2$ with $\deg g_1 = k - d_u$. Hence **every** nonzero zero-norm $C \in \mathbb S_K[t]$ has a sandwich factorization (at $k = d_u$), while $\Phi^{-1}(\mathrm{diag}(t^2 + 1, 0))$ has no $k = 1$ sandwich over any ordered field.
3. **Zero-Norm Dual Quaternion Polynomials (`dualQuat_zero_norm_iff`, `dualQuat_zero_norm_4n_family`):** Over any ordered field $K$, $C \in \mathbb{DH}_K[t]$ has $\nu(C) = 0$ if and only if $C = \varepsilon Q$ ($Q \in \mathbb H_K[t]$), and every quaternion factorization of $Q$ lifts to an explicit $4n$-parameter family over $\mathbb{DH}_K$.
4. **Sharpness of QFP (`sharpness_qfp_cubic_obstruction`):** Over any field $K$ ($\mathrm{char}\,K \neq 2$) with a monic cubic $f$ having no linear factor (e.g. $t^3 - 2$ over $\mathbb{Q}$), $\Phi^{-1}(\mathrm{diag}(f, 0))$ satisfies $\nu(C) = 0$ and $c_3^* C = 0$ yet has no Definition-2 factorization over $\mathbb S_K$.

*Scope note:* Completely disjoint from open PR `#3766` (projection factorization / lifting in dual algebras, Sec. 5.5) and open PR `#3317`.

## Files

- [`Form21756ZeroNorm.lean`](Form21756ZeroNorm.lean) — 3,519-line standalone pure Lean 4 (`Init`-only) formalization (all 12 main theorems audited to `[propext, Classical.choice, Quot.sound]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier checking all 6 test suites (algebra isomorphism, row peeling, sandwich factorizations, dual quaternion lifting, QFP sharpness, and Lean hygiene).
- [`REPORT.md`](REPORT.md) — full literature audit (through Dec 2026), proof overview, and axiom audit.

## Verification

```bash
lean Form21756ZeroNorm.lean
python3 verify_all.py
```
