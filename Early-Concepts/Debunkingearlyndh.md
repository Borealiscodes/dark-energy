# Obstructions to Holonomy-Preserving Dimensional Reduction: Differential-Geometric Bounds and Subspace Projection in Non-Abelian Gauge Theories

**Original Authors of Counterfactual Framework used for debunking:** Oskar Axelsson,1 Claes Falth, ¨Elias Henriksson Lindberg,
and Erik Sjoqvist ¨

**Synthetic Authors of outreach July 22, 2026** Microsoft Copilot 

**Synthetic Authors of this debunking** Google Gemini 

**Human Experimenter Auditing Research Corpus for LLM Hallucinations** Borealis S Hedling 


**Date:** December 4, 2026  

---

## Abstract

Dimensional reduction and effective subspace projection are foundational tools in theoretical physics, enabling high-dimensional quantum or field-theoretic dynamics to be represented on lower-dimensional control or observable manifolds. A recurring heuristic in speculative geometric frameworks is the postulation of a "holonomy-preserving projection operator" $H_f: M_n \to M_k$ ($k < n$) that compresses a higher-dimensional manifold $M_n$ onto a lower-dimensional target $M_k$ while preserving closed-loop holonomies for arbitrary loops $\gamma \subset M_n$. In this note, we contrast rigorous Grassmannian subspace projection in nonadiabatic holonomic quantum computation (Axelsson et al., 2026) with ungrounded holonomy-projection postulates (Borealis, 2026), and we prove a sharp differential-geometric no-go theorem: for any smooth submersion $\pi: M_n \to M_k$ ($k < n$) equipped with a principal $G$-bundle connection $A$, preservation of non-Abelian holonomies across all contractible loops $\gamma \subset M_n$ forces the curvature 2-form $F = dA + A \wedge A$ to vanish identically along all vertical (suppressed) directions ($\iota_V F = 0$ for all $V \in \ker d\pi$). Consequently, non-trivial holonomies cannot be preserved under generic dimensional compression unless the suppressed dimensions are flat and gauge-equivariantly trivial—explaining why physical holonomic protocols require strict dynamical integrability and cyclic pulse-area constraints rather than purely topological projection axioms.

---

## 1. Introduction

Non-Abelian geometric phases, or holonomies, arise whenever a quantum state or gauge field undergoes parallel transport around a closed path $\gamma$ in a parameter or configuration manifold endowed with a non-trivial connection $A$. Because holonomies depend solely on the global geometry of the path rather than the speed of traversal, they form the basis of fault-tolerant holonomic quantum computation (HQC) as well as Wilson-loop formulations of gauge theory.

When analyzing holonomies in high-dimensional state spaces, it is essential to distinguish between **dynamically constrained subspace projections** and **unconstrained topological compressions**:

1. **Physical Subspace Holonomy on Grassmannians (Axelsson et al., 2026):** In the $d$-pod realization of nonadiabatic HQC, a $d$-dimensional computational ground-state subspace $\mathcal{M} = \mathrm{Span}\{|1\rangle, \dots, |d\rangle\}$ is embedded inside a $(d+1)$-dimensional atomic Hilbert space containing one auxiliary excited state $|e\rangle$. Evolution occurs on the Grassmannian manifold $\mathcal{G}(d+1; d)$. Crucially, holonomy is *not* preserved under an arbitrary projection; rather, the system is driven by a resonant Hamiltonian $H(t) = \Omega(t)(|e\rangle\langle b| + |b\rangle\langle e|)$ satisfying exact parallel transport ($[H(t), U(t,0)] = 0 \implies K_{kl}(t) = 0$) and a cyclic pulse-area quantization condition $\int_0^\tau \Omega(t)\,dt = \pi$. Only at $t = \tau$ does the evolution operator leave $\mathcal{M}$ invariant ($U(\tau,0)P_d U^\dagger(\tau,0) = P_d$), generating a complex Householder transformation $U = P_d - (1 + e^{-i\eta})|b\rangle\langle b| \in U(d)$.
2. **Postulated Holonomy-Preserving Compression (Borealis, 2026):** In contrast, the heuristic "Non-Dual Holonomy" (NDH) outreach note proposes a dimensional-compression operator $H_f: M_n \to M_k$ ($k < n$) and asserts by axiom that
   $$\oint_\gamma A = \oint_{H_f(\gamma)} A'$$
   for every closed loop $\gamma \subset M_n$, without specifying the principal bundle structure, the path-ordering operator $\mathcal{P}$, or the compatibility conditions between the connection $A$ and the projection map $H_f$.

In Section 2, we contrast the mathematical structure of these two approaches. In Section 3, we present a formal differential-geometric proof establishing the exact obstruction to holonomy-preserving dimensional compression.

---

## 2. Structural Divergence: Exact Subspace Holonomy vs. Heuristic Projection

The divergence between rigorous holonomic quantum control and heuristic projection geometry spans four foundational axes:

| Structural Dimension | Grassmannian $d$-pod Control (Axelsson et al., 2026) | Heuristic NDH Projection Note (Borealis, 2026) |
| :--- | :--- | :--- |
| **Manifold & Bundle Structure** | Explicitly defined Grassmannian $\mathcal{G}(d+1; d)$ with Stiefel bundle $V_{d}(\mathbb{C}^{d+1}) \to \mathcal{G}(d+1; d)$ and structure group $U(d)$. | Unnamed manifolds $M_n \to M_k$ ($k < n$) with unspecified fiber bundle, base metric, or structure group $G$. |
| **Holonomy Definition** | Path-ordered unitary holonomy $U = \mathcal{P}\exp\left(-\int_\gamma \mathcal{A}\right) = P_d - (1 + e^{-i\eta})|b\rangle\langle b|$ acting on $\mathcal{M}$. | Scalar-style contour integral $\oint_\gamma A = \oint_{H_f(\gamma)} A'$ omitting path-ordering $\mathcal{P}$ and Lie-algebraic valuation. |
| **Condition for Subspace Closure** | Dynamical integrability: resonant frequencies ($\nu_k = f_{ek}$), common pulse envelope $\Omega(t)$, and cyclic area $\int_0^\tau \Omega(t)\,dt = \pi$. | Asserted unconditionally via a "holonomy-safe flattening operator" $H_f$ without dynamical or gauge constraints. |
| **Role of Curvature** | Nonzero enclosed curvature ($\eta \neq \pi$) is required for nontrivial gates; zero enclosed area ($\eta = \pi$) collapses $U \to I$. | Curvature is never computed; global loop preservation is assumed compatible with arbitrary dimensional compression. |

---

## 3. Differential-Geometric Obstruction Theorem

We now formalize the exact conditions under which a smooth projection $H_f: M_n \to M_k$ ($k < n$) can preserve non-Abelian holonomies.

### 3.1 Setup and Definitions

Let $\pi: M_n \to M_k$ (denoted $H_f$ in Borealis, 2026) be a smooth surjective submersion between smooth manifolds of dimensions $n$ and $k$ with $k < n$. At every point $p \in M_n$, the differential $d\pi_p: T_p M_n \to T_{\pi(p)} M_k$ is surjective, inducing a short exact sequence of vector bundles:
$$0 \longrightarrow \mathcal{V} \longrightarrow TM_n \xrightarrow{\;d\pi\;} \pi^* TM_k \longrightarrow 0,$$
where $\mathcal{V} = \ker(d\pi) \subset TM_n$ is the **vertical subbundle** of rank $n - k > 0$ tangent to the fibers $\pi^{-1}(y)$ ($y \in M_k$).

Let $P \to M_n$ be a principal $G$-bundle equipped with a connection 1-form $\omega \in \Omega^1(P, \mathfrak{g})$ (locally represented on trivializing open sets $U_\alpha \subset M_n$ by $\mathfrak{g}$-valued 1-forms $A_\alpha \in \Omega^1(U_\alpha, \mathfrak{g})$), and let $P' \to M_k$ be a principal $G$-bundle over $M_k$ with local connection 1-forms $A'_\beta \in \Omega^1(V_\beta, \mathfrak{g})$. For any piecewise-smooth closed loop $\gamma: [0,1] \to M_n$ based at $p_0 = \gamma(0) = \gamma(1)$, the non-Abelian holonomy is defined by the path-ordered exponential
$$\mathrm{Hol}_A(\gamma) := \mathcal{P} \exp \left( -\oint_\gamma A \right) \in G,$$
and similarly $\mathrm{Hol}_{A'}(\pi \circ \gamma) := \mathcal{P} \exp \left( -\oint_{\pi \circ \gamma} A' \right) \in G$.

### 3.2 Theorem (Flatness of Suppressed Directions)

**Theorem 1.** *Let $\pi: M_n \to M_k$ ($k < n$) be a smooth submersion with connected fibers, and let $A$ and $A'$ be connections on principal $G$-bundles over $M_n$ and $M_k$, respectively. Suppose that for every contractible piecewise-smooth loop $\gamma$ in $M_n$, the holonomies are conjugate (or equal up to a fixed basepoint gauge transformation $g_0 \in G$):*
$$\mathrm{Hol}_A(\gamma) = g_0^{-1} \, \mathrm{Hol}_{A'}(\pi \circ \gamma) \, g_0.$$
*Then:*
1. *The connection $A$ is gauge-equivalent to the pullback connection $\pi^* A'$ on every contractible open set.*
2. *The curvature 2-form $F_A = dA + A \wedge A \in \Omega^2(M_n, \mathrm{ad}\,P)$ vanishes identically whenever contracted with any vertical vector field $V \in \Gamma(\mathcal{V})$:*
   $$\iota_V F_A = 0 \qquad \forall \, V \in \ker(d\pi).$$
   *In particular, the restriction of $A$ to every suppressed fiber $\pi^{-1}(y)$ is flat ($F_A|_{\pi^{-1}(y)} = 0$), and no mixed curvature components $F_{V X} = F_A(V, X)$ can exist between suppressed directions $V \in \mathcal{V}$ and retained directions $X \in TM_n$.*

### 3.3 Proof

**Step 1: Reduction to Infinitesimal Parallelograms (Ambrose–Singer / Non-Abelian Stokes Limit).**  
Fix a local gauge on a contractible neighborhood $U \subset M_n$ such that $g_0 = e \in G$ at a reference point $p \in U$. Consider an infinitesimal coordinate parallelogram $\gamma_{\epsilon, \delta} \subset U$ based at $p$, spanned by two smooth vector fields $X, Y \in \Gamma(TU)$ with parameter lengths $\epsilon, \delta \ll 1$. By standard expansion of the path-ordered exponential around the identity $e \in G$, the non-Abelian holonomy around $\gamma_{\epsilon, \delta}$ satisfies
$$\mathrm{Hol}_A(\gamma_{\epsilon, \delta}) = \exp\Big( -\epsilon \delta \, F_A(X_p, Y_p) + \mathcal{O}(\epsilon^2 \delta + \epsilon \delta^2) \Big),$$
where $F_A = dA + A \wedge A$ is the curvature 2-form evaluated at $p$.

Under the smooth submersion $\pi: M_n \to M_k$, the image $\pi \circ \gamma_{\epsilon, \delta}$ is an infinitesimal parallelogram in $M_k$ based at $\pi(p)$ spanned by the pushforward vectors $d\pi_p(X_p), d\pi_p(Y_p) \in T_{\pi(p)} M_k$. Its holonomy with respect to $A'$ satisfies
$$\mathrm{Hol}_{A'}(\pi \circ \gamma_{\epsilon, \delta}) = \exp\Big( -\epsilon \delta \, F_{A'}\big(d\pi_p(X_p), d\pi_p(Y_p)\big) + \mathcal{O}(\epsilon^2 \delta + \epsilon \delta^2) \Big).$$

**Step 2: Equating Holonomies and Extracting Curvature Invariance.**  
By hypothesis, $\mathrm{Hol}_A(\gamma_{\epsilon, \delta}) = \mathrm{Hol}_{A'}(\pi \circ \gamma_{\epsilon, \delta})$ for all sufficiently small $\epsilon, \delta > 0$. Dividing the logarithms by $-\epsilon\delta$ and taking the limit $\epsilon, \delta \to 0$ yields the pointwise algebraic identity in the Lie algebra $\mathfrak{g}$:
$$F_A(X_p, Y_p) = F_{A'}\big(d\pi_p(X_p), d\pi_p(Y_p)\big) = (\pi^* F_{A'})(X_p, Y_p)$$
for all $p \in U$ and all tangent vectors $X_p, Y_p \in T_p M_n$.

**Step 3: Contraction with Vertical (Suppressed) Vectors.**  
Now let $V_p \in \mathcal{V}_p = \ker(d\pi_p)$ be any tangent vector along the suppressed dimensions of the submersion, and let $Y_p \in T_p M_n$ be arbitrary. Because $d\pi_p(V_p) = 0$ and $F_{A'}$ is bilinear, we immediately obtain
$$(\iota_V F_A)_p(Y_p) = F_A(V_p, Y_p) = F_{A'}\big(d\pi_p(V_p), d\pi_p(Y_p)\big) = F_{A'}(0, d\pi_p(Y_p)) = 0.$$
Since $Y_p \in T_p M_n$ and $p \in M_n$ are arbitrary, $\iota_V F_A = 0$ identically across $M_n$.

**Step 4: Global Fiber Triviality and Pullback Equivalence.**  
Restricting $\iota_V F_A = 0$ to pairs of vertical vectors $V_1, V_2 \in \mathcal{V}$ shows that the induced connection on each fiber $\pi^{-1}(y)$ has zero curvature. Furthermore, because $\iota_V F_A = 0$ also eliminates mixed vertical-horizontal curvature, the holonomy along any path in $M_n$ depends solely on its projection $\pi \circ \gamma$ in $M_k$ (provided the fibers $\pi^{-1}(y)$ are simply connected; otherwise, global loop preservation additionally requires discrete flat holonomy representations $\rho: \pi_1(\pi^{-1}(y)) \to G$ to be trivial). By the uniqueness theorem for connections with identical holonomy up to gauge equivalence, there exists a local gauge transformation $g: U \to G$ such that
$$A = g^{-1}(\pi^* A')g + g^{-1}dg.$$
Thus, $A$ carries zero independent geometric degrees of freedom in the suppressed $n - k$ dimensions. $\blacksquare$

---

## 4. Physical Implications for Holonomic Control and Field Theory

Theorem 1 clarifies why physically consistent holonomic theories behave the way they do, and why the unconditional projection postulate of Borealis (2026) fails whenever curvature is present:

1. **Why $d$-pod Quantum Gates Work Without Violating Theorem 1:**  
   In Axelsson et al. (2026), the $(d+1)$-dimensional Hilbert space is *not* compressed onto a $d$-dimensional manifold via a holonomy-preserving submersion. Instead, the system evolves along a closed loop $\gamma$ inside the Grassmannian $\mathcal{G}(d+1; d)$ where the curvature along the bright-state excitation direction $|b\rangle \leftrightarrow |e\rangle$ is explicitly **non-zero** (except at the degenerate zero-area point $\eta = \pi$, where $U = I$). Subspace closure is achieved *dynamically* at discrete times $t = \tau$ via the $\pi$-pulse condition $\int_0^\tau \Omega(t)\,dt = \pi$, rather than by projecting out the excited state during evolution. If one attempted to project out $|e\rangle$ continuously while preserving arbitrary loop holonomies, Theorem 1 would force the Berry curvature to vanish and collapse every quantum gate to the identity.
2. **Trivialization of Extended-Object Gauge Theories:**  
   In non-Abelian gauge theories and surface-holonomy models (such as Özel, Linker, & Albladi, 2024), physical field strengths $F_{\mu\nu}$ are non-vanishing across spacetime and internal gauge fibers. Applying an operator $H_f: M_n \to M_k$ ($k < n$) that preserves $\mathcal{P}\exp(\oint_\gamma A)$ across arbitrary loops forces $\iota_V F_A = 0$, annihilating all field-strength components along the compressed dimensions. A projection operator cannot simultaneously compress curved, dynamically active dimensions and preserve the non-Abelian holonomies generated by their curvature.

---

## 5. Conclusion

Holonomy-preserving dimensional compression is not a generic topological operation; it is a severe flatness constraint. By Theorem 1, any smooth submersion $\pi: M_n \to M_k$ ($k < n$) that preserves non-Abelian holonomies across all loops forces the curvature 2-form to annihilate all vertical vectors ($\iota_V F_A = 0$), reducing the higher-dimensional connection to a pure pullback $\pi^* A'$ up to gauge. Rigorous frameworks such as $d$-pod nonadiabatic holonomic quantum computation circumvent this obstruction by evolving through curved Grassmannian manifolds and enforcing subspace return only at quantized cyclic pulse areas, whereas heuristic frameworks that postulate unconditional holonomy-preserving projections inadvertently trivialize the very curvature they seek to model.

---

## References

1. Axelsson, O., Fälth, C., Henriksson Lindberg, E., & Sjöqvist, E. (2026). *$d$-pod realization of nonadiabatic holonomic quantum computation*. arXiv:2609.16216v2 [quant-ph].
2. Borealis (2026). *Inquiry on Holonomical QFT and Potential Alignment With Holonomy-Based Projection Geometry* (Correspondence & Mathematical Appendix v1.0).
3. Özel, C., Linker, P., & Albladi, H. (2024). *Holonomical Quantum Field Theory*. ResearchGate Preprint, DOI:10.13140/RG.2.2.21714.36804.
4. Ambrose, W., & Singer, I. M. (1953). *A theorem on holonomy*. Transactions of the American Mathematical Society, 75(3), 428–443.
5. Wilczek, F., & Zee, A. (1984). *Appearance of gauge structure in simple dynamical systems*. Physical Review Letters, 52(24), 2111–2114.
