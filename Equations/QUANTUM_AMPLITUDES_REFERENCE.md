# ⚛️ Quantum amplitudes — Interference reference

_Status: Established Quantum Formalism | Comparison, Not New Derivation_

Back: [[README]] · Layer: [[QUANTUM_INTERFERENCE_LAYER]] · Matrix: [[RESEARCH_CONVERGENCE_MATRIX]]

**Sources:** Standard textbook two-level quantum mechanics; [Google Quantum AI Willow announcement](https://blog.google/innovation-and-ai/technology/research/google-willow-quantum-chip/) and [error-correction report](https://research.google/blog/making-quantum-error-correction-work/) (9 December 2024). The user's video excerpt is a narrative explanation, not a technical research paper.

## 🌊 One qubit, two amplitudes

$$
|\psi\rangle=\alpha|0\rangle+\beta|1\rangle,
\qquad |\alpha|^2+|\beta|^2=1.
$$

$$
P(0)=|\alpha|^2,\qquad P(1)=|\beta|^2.
$$

For two indistinguishable alternatives leading to the same final event, amplitudes add **before** taking the modulus square:

$$
P=|A_1+A_2|^2
=|A_1|^2+|A_2|^2+2\operatorname{Re}(A_1^*A_2).
$$

The cross term produces constructive or destructive interference. These are complex probability amplitudes, not literal ocean or audio waves.

## 🧩 Many-qubit states and entanglement

$$
|\Psi\rangle=\sum_{x\in\{0,1\}^n}c_x|x\rangle,
\qquad\sum_x|c_x|^2=1.
$$

The Hilbert space has dimension `2^n`. The measurement returns **one outcome**, not an accessible classical list of every amplitude.

Example entangled state:

$$
|\Phi^+\rangle=\frac{|00\rangle+|11\rangle}{\sqrt2}.
$$

This state is not a tensor product of two single-qubit pure states. **Entanglement does not mean faster-than-light signaling.**

## 🧪 Willow's narrower result

Willow had 105 physical qubits; Google's 2024 random-circuit-sampling comparison advertised a specific roughly five-minute calculation and an estimated `10^25` classical years under its selected comparison. Classical algorithm improvements can change such estimates. The benchmark is not a general-purpose quantum speedup claim.

A separate result demonstrated below-threshold error suppression for surface codes. Neither result establishes a multiverse or proves a first ripple.

## 🔗 Ripple Theory comparison

[[07_01_07_03_DYNAMICS]] uses classical coupled oscillators. [[07_04_07_06_METRICS_AND_LOCALITY]] uses statistical/graph constructions. **Neither currently provides a complex Hilbert space, quantum measurement rule, or an experimentally testable qubit model.**

A valid mathematical bridge requires explicit states/operators, correct normalization, a Hamiltonian or channel, and predictions. Relabeling classical `X_i` as amplitudes is not sufficient.

[[QUANTUM_INTERFERENCE_LAYER]] · [[RESEARCH_CONVERGENCE_MATRIX]] · [[PHASE_07_FINAL_AUDIT]] · [[RESEARCH_GLOSSARY_AND_METHOD]]

Reality remains reality.
