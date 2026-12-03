# ⏳ Barontini 2026 — Entropic-time equations (external reference)

_Status: Published Source Equations | Not Ripple Theory's Own Derivation_

Back: [[README]] · Layer: [[ENTROPIC_TIME_LAYER]] · Matrix: [[RESEARCH_CONVERGENCE_MATRIX]] · Audit: [[PHASE_07_FINAL_AUDIT]]

**Attribution:** Giovanni Barontini, *Testing the problem of time with cold atoms*, *Physical Review Research* **8**, L022047 (2026), DOI [10.1103/1h9j-df4k](https://doi.org/10.1103/1h9j-df4k); [arXiv:2509.07745v3, equations (1)–(6)](https://arxiv.org/html/2509.07745v3). Select equations below are reproduced with source equation numbers and the author's definitions, for comparison under the paper's CC BY 4.0 terms. **They are not original Ripple Theory mathematics.**

> **Read the actual variables before borrowing the metaphor.**

---

## 🔬 1. Partitioned Hamiltonian — source Eq. (1)

$$
\hat H=\hat H_{\mathrm{bright}}+\hat H_{\mathrm{dark}}+\hat H_{\mathrm{coupling}}.
$$

The full cold-atom system is treated as well isolated. Its observed bright sector exchanges atoms/entropy with the hidden dark sector. This “dark sector” is **not astrophysical dark matter or dark energy**.

An effective bright-sector description uses

$$
\hat H^{\mathrm{eff}}_{\mathrm{bright}}=\hat H_{\mathrm{bright}}-i\hbar\Gamma/2.
$$

This describes gain/loss relative to the partition, not a fundamentally nonconservative universe.

---

## 🧮 2. Bright-sector effective Hamiltonian — source Eq. (2)

$$
\begin{aligned}
\hat H^{\mathrm{eff}}_{\mathrm{bright}}
&=-\frac{\hbar^2}{2M}\nabla_X^2+\frac12 M\omega^2X^2\\
&\quad-\frac{\hbar^2}{2m}\left(\frac{\partial^2}{\partial R^2}+\frac2R\frac{\partial}{\partial R}\right)
+\frac12m\omega^2R^2+\frac{g}{\Sigma(X)^3}.
\end{aligned}
$$

`X`: condensate center-of-mass coordinate; `R`: hyperspherical radius; `Σ`: condensate RMS radius; `M(X)=N(X)m`; `N(X)`: number of bright-sector atoms; `ω`: trap frequency; `g`: mean-field interaction coefficient.

In the author's *analogue* correspondence, `X` plays the role of a massive scalar `φ` and `R` that of a scale factor `a`. Neither `X` nor `a` measures the physical size of our universe.

---

## ⌛ 3. Internal entropic time — source Eq. (3)

$$
\boxed{\tau(\lambda)=\frac{\sigma}{k_B}\int_{\lambda}\frac{dS}{d\phi}\,|d\phi|.}
$$

`S`: experimentally defined coarse-grained entropy of the bright sector; `φ`: clock coordinate (analogue `X`); `λ`: path through `φ`; `σ`: arbitrary entropic time unit; `k_B`: Boltzmann constant.

The expression orders experimental states on the selected trajectory. Its orientation/monotonicity depends on the entropy/clock evolution and sampling; it is **not automatically a universal time coordinate**. `σ` is a selected scale, not a new measured constant.

---

## ⚛️ 4. Constraint-like equation — source Eq. (4)

$$
-\frac{\hbar^2}{2M}\partial_\phi^2\psi(\phi,a)
+\left[\frac12M\omega^2\phi^2+H_{\mathrm{geom}}\right]\psi(\phi,a)=0.
$$

`H_geom` collects the geometric/radial terms in source Eq. (2). This is a stationary equation in the *analogue* reduced model, not an experimental derivation of the gravitational Wheeler–DeWitt equation.

---

## 🌊 5. Effective evolution — source Eqs. (5), (6)

After the approximations and branch selection stated by Barontini (including `M(φ)=αφ` and a Feshbach–Villars decomposition), the paper gives:

$$
i\hbar\partial_\tau\psi(\tau,a)
=(\partial_\tau\phi)\sqrt{\alpha^2\omega^2\phi^4+2\alpha\phi H_{\mathrm{geom}}}\,\psi(\tau,a).
$$

A Taylor expansion where the leading contribution dominates gives

$$
\boxed{i\hbar\partial_\tau\psi(\tau,a)
=\Phi(\tau)\psi(\tau,a)+\Lambda(\tau)H_{\mathrm{geom}}\psi(\tau,a).}
$$

With the paper's definitions

$$
\Phi=\alpha\omega\phi^2\partial_\tau\phi,
\qquad
\Lambda=(\partial_\phi S)^{-1}\frac{k_B}{\sigma\omega\phi}.
$$

`Φ` contributes a global phase; `Λ` is an entropy-dependent effective energy scale/pump. The approximation and singular/no-flow regimes matter. This is **not** a general derivation of cosmic time from entropy.

---

## 🔗 6. Direct comparison with Ripple Theory

| Subject | Barontini source model | Existing Ripple Theory equations | Gap to investigate |
| --- | --- | --- | --- |
| Time variable | Constructed internal `τ` along measured path | Assumed external-form parameter `T` | Derive an operational clock from `X_i,g_ij`, if possible |
| Entropy | Measured coarse-grained subsystem entropy `S` | Combinatorial/stochastic `S_B,S_G` | Specify a physically justified partition and ensemble |
| Dynamics | Reduced quantum effective Hamiltonian | Classical actions and network oscillators | No justified Hamiltonian-level mapping |
| Geometry | Analogue `a`, not cosmic scale factor | Candidate graphs/metrics, not physical space | Do not equate analogues with observed geometry |

Source-side equations are a comparison target, **not a plug-in replacement** for the model in [[01_FOUNDATIONS_AND_COSMOLOGY]] and [[03_06_TIME_ENTROPY_AND_STRUCTURE]].

## 🧪 7. Proposed Phase 08 work, not performed

1. Define subsystem coarse-graining for an explicit finite network and compute `S`.
2. Check when `τ[S,φ]` exists and is monotonic over a trajectory.
3. Compare results with known `T`-evolution and show turning-point behavior.
4. Check dimensions and zero entropy-flow limits.
5. Preserve null results as prominently as successes.

**No experimental replication, new proof, or numeric simulation has been performed by adding this note.**

[[ENTROPIC_TIME_LAYER]] · [[THEORY_LAYER]] · [[RESEARCH_GLOSSARY_AND_METHOD]] · [[PHASE_07_FINAL_AUDIT]]

Reality remains reality.
