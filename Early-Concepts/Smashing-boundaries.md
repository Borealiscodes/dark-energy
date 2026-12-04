# Subspace Projections, Inverse-Problem Degeneracy, and Perturbative Closure Across Disjoint Physical Regimes: A Comparative Structural Audit

**Original Authors of Papers Synthesized:** Flyxion  & Oskar Axelsson, Claes Falth,  Elias Henriksson Lindberg,
and Erik Sjoqvist Bashed together by 

**Synthetic Author:** Google Gemini as a research Specimen in boundary conditions 

**Human Experimenter working on Complex Knowledge Comparison in LLMs:** Borealis Serenity Hedling 

**Date:** December 4, 2026  

---

## Abstract

We present a comparative structural and methodological audit of two contemporaneous studies operating in completely disjoint domains of theoretical physics: the constructive synthesis of nonadiabatic holonomic quantum gates in $d$-pod atomic systems (Axelsson et al., 2026) and the statistical and perturbative identifiability audit of a QCD topological vacuum dark energy model on Friedmann–Lemaître–Robertson–Walker (FLRW) backgrounds (Flyxion, 2026). While the two works share no overlapping physical mechanisms, energy scales, or empirical datasets—and therefore neither refutes nor confirms the other's domain-specific claims—both confront identical mathematical obstructions when mapping high-dimensional physical dynamics onto constrained observable subspaces. We formalize their divergence in epistemic objective (constructive gate synthesis vs. deconstructive parameter identifiability) and their convergence around three shared structural bottlenecks: (1) effective subspace projection and closure outside the reduced manifold, (2) the breakdown of analytical inversion requiring multi-parameter numerical optimization, and (3) geometric vs. covariance-weighted parameter degeneracies. Finally, we demonstrate how the covariance-weighted discrepancy metrics and perturbative closure checks of cosmological model auditing expose unquantified sensitivity to experimental noise and off-subspace leakage in numerically optimized holonomic gates, while the Grassmannian manifold geometry and gauge-invariant parallel transport of holonomic quantum control provide an exact formal blueprint for resolving preferred-frame ambiguities and missing perturbation sectors in effective dark energy theories.

---

## 1. Introduction

Theoretical physics frequently relies on projecting complex, high-dimensional dynamics onto lower-dimensional effective subspaces where experimental control or observational inference takes place. Whether isolating a computational ground-state manifold from auxiliary excited states in a trapped ion or truncating inhomogeneous field fluctuations to a homogeneous background expansion history $H(z)$ in cosmology, the validity of the reduced description hinges on two conditions: **closure** (how neglected degrees of freedom couple back into the observable sector) and **identifiability** (whether observable trajectories uniquely invert back to the underlying physical parameters).

In this note, we audit two recent studies that exemplify opposite poles of this mathematical paradigm:

1. **Constructive Subspace Control (Paper I):** Axelsson et al. (2026), *$d$-pod realization of nonadiabatic holonomic quantum computation*, generalizes three-level $\Lambda$-type holonomic quantum computation to $d$-level qudits coupled to a single auxiliary excited state. By driving cyclic loops on the Grassmannian manifold $\mathcal{G}(d+1; d)$ under strict parallel-transport conditions, the authors construct universal single- and two-qudit gate sets using minimal optical or microwave pulse sequences.
2. **Deconstructive Identifiability Auditing (Paper II):** Flyxion (2026), *Identifiability and Perturbation Closure in a QCD Vacuum Dark Energy Model*, evaluates the claim that evolving dark energy favored by DESI DR2 baryon acoustic oscillation (BAO) and supernova observations arises from a QCD topological vacuum response $\rho_{\mathrm{DE}} = c_H \Lambda_{\mathrm{QCD}}^3 H \beta(z)$. Through covariance-weighted mimicry tests, nested-sampling Bayesian evidence comparisons, and Parametrized Post-Friedmann (PPF) perturbation scans, the audit demonstrates that smooth phenomenological alternatives (such as the Chevallier–Polarski–Linder parametrization) reproduce the background observables within observational uncertainty, leaving the linear-in-$H$ QCD mechanism practically non-identifiable without a covariant perturbation sector.

Because Paper I governs controlled atomic and ionic Hilbert spaces while Paper II governs cosmological expansion and large-scale structure, their physical domains do not intersect. Nevertheless, stripping away domain-specific terminology reveals a shared mathematical architecture governed by constrained inverse problems.

---

## 2. Structural and Mathematical Divergence

The primary divergence between the two studies lies in their **epistemic orientation** and the **dynamical regimes** in which their effective projections operate. Paper I engineers an exact geometric regime where dynamical phases are forced to vanish identically, whereas Paper II audits a phenomenological regime where the motivating adiabatic approximation breaks down across the entire observational window.

| Structural Dimension | Paper I: $d$-pod Holonomic Quantum Computation (Axelsson et al., 2026) | Paper II: QCD Vacuum Dark Energy Audit (Flyxion, 2026) |
| :--- | :--- | :--- |
| **Physical Domain & Scale** | Quantum information and atomic physics ($d+1$ discrete internal levels of trapped atoms or ions). | Cosmology and effective field theory ($\Lambda_{\mathrm{QCD}} \sim 100\text{–}170\text{ MeV}$ topological vacuum sectors on FLRW backgrounds). |
| **Core Mathematical Objects** | Unitary operators $U \in U(d)$, Grassmannian manifolds $\mathcal{G}(d+1; d)$, complex Householder reflections $P_d - (1 + e^{-i\eta})|b\rangle\langle b|$. | Quadratic Friedmann equations in $H$, covariance-weighted observable maps $\mathcal{O}: \Theta \to \mathbb{R}^n$, Bayesian evidence $\ln \mathcal{Z}$. |
| **Dynamical vs. Geometric Regime** | **Exact parallel transport:** Dynamical phases vanish identically via $[H(t), U(t,0)] = 0 \implies K_{kl}(t) = 0$, isolating purely geometric non-Abelian holonomies. | **Broken adiabaticity:** The motivating adiabatic condition $(H/\bar{H})\epsilon_H \ll 1$ fails ($\gtrsim 0.59$ at $z=0$ and $>1$ for $z \gtrsim 0.3$), forcing reliance on a fitted phenomenological switch $\beta(z)$. |
| **Epistemic Objective** | **Constructive synthesis:** Explicitly parameterizes control pulses $(\theta, \varphi, \alpha, \beta, \eta)$ to synthesize a universal discrete gate set ($\mathbb{X}_3, \mathbb{Z}_3, \mathbb{T}_3, \mathbb{H}_3$, controlled-$\mathbb{Z}_3$). | **Deconstructive audit:** Tests whether observational data (DESI DR2, DES-Dovekie, Planck 2018) uniquely identify the linear-in-$H$ QCD mechanism over phenomenological fluids (CPL). |

---

## 3. Methodological and Mathematical Convergence

Despite disjoint physics, both works encounter the same mathematical friction when projecting high-dimensional dynamics onto an observable subspace.

### 3.1 Subspace Projection and Effective Closures

Both frameworks partition a larger state space into an active observable subspace and an auxiliary sector that must be closed consistently:

* **Exact Cyclic Closure in Paper I:** The $(d+1)$-dimensional atomic Hilbert space is decomposed via the Morris–Shore transformation into a $d$-dimensional computational ground-state subspace $\mathcal{M} = \mathrm{Span}\{|1\rangle, \dots, |d\rangle\}$ (spanned by one bright state $|b\rangle$ and $d-1$ decoupled dark states $|D_j\rangle$) and an auxiliary excited state $|e\rangle$. Population transiently enters $|e\rangle$, but choosing a total pulse area $\int_0^\tau \Omega(t)\,dt = \pi$ enforces exact cyclic invariance $U(\tau, 0)P_d U^\dagger(\tau, 0) = P_d$, sealing $\mathcal{M}$ from leakage at $t = \tau$.
* **Unclosed Background Truncation in Paper II:** The audited QCD dark energy implementation modifies the Boltzmann solver `CLASS` solely at the homogeneous background level $H(z)$, setting dark energy density, velocity, and anisotropic stress perturbations ($\delta\rho, \theta, \sigma$) to zero. Unlike Paper I's exact cyclic return to $\mathcal{M}$, omitting perturbations for an evolving component with $w(z) \neq -1$ violates the contracted Bianchi identities ($\nabla_\mu T^{\mu\nu} = 0$) unless an explicit dynamical closure—such as the Parametrized Post-Friedmann (PPF) framework—is restored.

### 3.2 Breakdown of Analytical Inversion and Multi-Parameter Optimization

In both studies, while the forward dynamical equations admit compact analytical forms, inverting those equations to hit a target physical behavior breaks down and forces high-dimensional numerical optimization:

* **Topological Obstruction in Gate Synthesis (Paper I):** Single-loop elementary holonomies in the tripod ($d=3$) configuration yield complex Householder transformations $U(\theta, \varphi, \alpha, \beta, \eta)$ that directly generate analytical parameterizations for the generalized Pauli gates $\mathbb{X}_3, \mathbb{Z}_3$ and the non-Clifford gate $\mathbb{T}_3$ using two pulses ($\eta = 0$). However, realizing the qutrit Hadamard gate $\mathbb{H}_3$ encounters a determinant obstruction: $\det \mathbb{H}_3 = -i$ excludes any single-loop realization (which would require $\eta = \pi/2$, forcing the upper-left matrix entry to be complex). Consequently, the authors must numerically minimize the Frobenius norm $\|U(\theta', \varphi', \alpha', \beta', \eta')U(\theta, \varphi, \alpha, \beta, \eta) - \mathbb{H}_3\|_F$ across a 10-parameter two-loop space, obtaining a numerical approximation accurate to $\|A\|_F \approx 10^{-4}$ via a three-pulse sequence.
* **Phenomenological Inversion in Cosmological Expansion (Paper II):** Although the modified Friedmann equation $H^2 = \frac{8\pi G}{3}\rho_t + \bar{H}\beta(z)H$ admits an exact algebraic root,
  $$H = \frac{1}{2}\bar{H}\beta + \sqrt{\left(\frac{1}{2}\bar{H}\beta\right)^2 + \frac{8\pi G}{3}\rho_t},$$

the suppression function $\beta(z)$ cannot be analytically derived from the adiabatic parameter $(H/\bar{H})\epsilon_H$. Instead, $\beta(z)$ is parameterized as a two-parameter logistic function in redshift $(z_q, \Delta z_q)$ and numerically fitted to data. This numerical inversion induces severe parameter degeneracy: distinct functional families—such as a linear-in-$H$ law with a logistic transition in $\ln a$, or a standard $H$-free CPL fluid $(w_0, w_a)$—map onto nearly identical observable vectors within observational error bars.

## 4. Cross-Pollination: Mutual Critique and Formal Transfer

Because their physical hypotheses do not overlap, neither paper invalidates the domain results of the other. However, transferring the mathematical machinery of each work into the other's framework exposes concrete vulnerabilities and constructive extensions.

### 4.1 Applying Paper II's Audit Framework to Paper I

1. **Practical Non-Identifiability and Prior-Volume Sensitivity in Numerical Gate Synthesis:**  
   In Paper I, $\mathbb{H}_3$ is synthesized via 10-parameter numerical optimization yielding $(\theta, \varphi, \alpha, \beta, \eta) = (0.8918, 2.2028, 0.0006, -0.0006, 0)$ for the first pulse and $(\frac{\pi}{4}, \frac{\pi}{2}, -\frac{\pi}{5}, \frac{4\pi}{5}, \frac{\pi}{2})$ for the second loop, achieving $\|A\|_F \approx 10^{-4}$. Applying Paper II's covariance-weighted discrepancy metric,
   $$D_C^2 = \min_{\phi \in \Theta_2} [\mathcal{O}(\theta^\star) - \mathcal{O}(\phi)]^\top C^{-1} [\mathcal{O}(\theta^\star) - \mathcal{O}(\phi)],$$
   highlights a key experimental caveat: under realistic trapped-ion laser amplitude and phase noise covariance $C$, a numerically optimized 3-pulse holonomic gate with residual Frobenius error $\sim 10^{-4}$ may be *practically non-identifiable* from slightly detuned non-holonomic pulse sequences. Furthermore, in a Bayesian model-comparison sense, searching a 10-dimensional continuous parameter box introduces a substantial Occam prior-volume penalty relative to exact analytical gate constructions.
2. **Perturbative Closure Outside the Ideal Subspace:**  
   Paper I assumes exact optical resonance ($\nu_k = f_{ek}$), identical pulse envelopes $\Omega(t)$, and adiabatic elimination of the common vibrational bus mode in the Sørensen–Mølmer two-qudit gate, $H_{\mathrm{eff}}(t) = |d\rangle\langle e| \otimes H(t) + \mathrm{H.c.}$ Paper II demonstrates that omitting small off-subspace perturbations—even when background expansion histories match to $1.7 \times 10^{-7}$—shifts downstream clustering observables ($\sigma_8$ by $\sim 1.1\%$, exceeding $1.5\sigma$ observational precision). By direct analogy, residual off-resonant couplings, envelope mismatches, or vibrational mode leakage outside $\mathcal{M}$ in Paper I require explicit perturbative error bounds rather than relying solely on ideal subspace invariance.

### 4.2 Applying Paper I's Geometric Formalism to Paper II

1. **Geometric Characterization of Parameter Degeneracy:**  
   Paper I characterizes control trajectories as closed loops on the Grassmannian $\mathcal{G}(d+1; d)$, where a zero-area loop ($\eta = \pi$) collapses the unitary transformation to the identity $U = I$ regardless of the remaining angular parameters $(\theta, \varphi, \alpha, \beta)$. This provides an exact geometric analogue for Paper II's distinction between *structural* and *practical* non-identifiability: when a phenomenological cosmological model possesses flat directions or zero-area gauge redundancies in its parameter-to-observable map $\mathcal{O}: \Theta \to \mathbb{R}^n$, distinct parameter tuples form degenerate fibers over the same observable vector.
2. **Covariant and Gauge-Invariant Formulation of Effective Dynamics:**  
   Paper I guarantees physical consistency by deriving effective subspace dynamics from a globally well-defined Hermitian Hamiltonian $H(t)$ and enforcing gauge-covariant parallel transport ($K_{kl}(t) = 0$) prior to subspace projection. Conversely, Paper II shows that writing $\rho_{\mathrm{DE}} \propto H\beta(z)$ without a covariant action implicitly selects a preferred timelike congruence (defining $H$ as one-third of the expansion scalar $\theta = \nabla_\mu u^\mu$) and leaves perturbations undetermined. Formulating the QCD topological vacuum response via a covariant action or non-Abelian geometric connection—analogous to Paper I's holonomic structure—would simultaneously resolve the preferred-frame ambiguity and uniquely determine the missing perturbation equations.

## 5. Conclusion

The two audited studies do not contradict one another; rather, they represent complementary exercises in constrained inverse problems across distinct physical scales. Paper I demonstrates *constructive existence* on $\mathcal{G}(4;3)$, showing that two-loop sequences of at most three pulses suffice to approximate a universal qutrit gate set despite analytical obstructions for $\mathbb{H}_3$. Paper II demonstrates *observational non-uniqueness* in late-time cosmology, showing that noisy expansion observables $\mathcal{O}(\theta)$ cannot uniquely invert $H(z)$ back to a physical QCD vacuum mechanism without covariant perturbation closure. Together, they underscore a general principle of effective physical modeling: whenever analytical inversion fails and phenomenological parameters are fitted numerically, robust physical identification requires both covariance-calibrated error bounds and a well-posed perturbative closure beyond the reduced subspace.

## References

1. Axelsson, O., Fälth, C., Henriksson Lindberg, E., & Sjöqvist, E. (2026). *$d$-pod realization of nonadiabatic holonomic quantum computation*. arXiv:2609.16216v2 [quant-ph].
2. Flyxion (2026). *Identifiability and Perturbation Closure in a QCD Vacuum Dark Energy Model*. GitHub repository: `standardgalactic/dark-energy`.
3. Lee, D. H., van de Bruck, C., Di Valentino, E., Van Waerbeke, L., & Zhitnitsky, A. (2026). *Evolving Dark Energy Is Vacuum Energy After All*. arXiv:2606.20036.
4. Herterich, E., & Sjöqvist, E. (2016). *Single-loop multiple-pulse nonadiabatic holonomic quantum gates*. Physical Review A, 94, 052310.
5. Hu, W., & Sawicki, I. (2007). *Parametrized Post-Friedmann Framework for Modified Gravity*. Physical Review D, 76, 104043.
