# Even Unimodular Lattice Obstructions for the Erdős–Moser Equation

**Authors:** Shubham Barmase & Gemini 4 Neon  
**Status:** Verified — Lean 4 (`v4.36.0`, `0 errors, 0 warnings, 0 sorry`, `LEAN_EXIT_CODE=0`)

## Main Theorem
> **Theorem:** Let $(m, k)$ ($k \ge 2$ even) be a nontrivial solution to the Erdős–Moser equation $1^k + 2^k + \dots + (m - 1)^k = m^k$, with $A_1 = \sum_{p \mid (m - 1)} \frac{1}{p} + \frac{1}{m - 1} \in \mathbb{Z}_{\ge 1}$.
> 1. **Mod-$8$ Dichotomy:** $m \equiv 0 \text{ or } 3 \pmod 8$.
> 2. **Generalized Moser Lattice:** When $m \equiv 0 \pmod 8$, $m - 1 = \prod_{i=1}^r p_i$ is odd squarefree and $G_{A_1}(m - 1) = A_1 \operatorname{diag}(p_1, \dots, p_r) - \mathbf{1}\mathbf{1}^T$ is a positive-definite integer lattice of determinant $A_1^{r - 1}$ (even whenever $A_1$ is odd).
> 3. **Even Unimodular Classification ($A_1 = 1$):** $G(m - 1)$ is an **even positive-definite unimodular lattice**, forcing $\omega(m - 1) \equiv 0 \pmod 8$, **$\omega(m - 1) \ge 16$** ($G(m - 1) \cong E_8 \oplus E_8$ or $D_{16}^+$ and $3 \mid (m - 1)$ at $r = 16$), and **$\omega(m - 1) \ge 32$** whenever $3 \nmid (m - 1)$.

## Repository Contents
- `erdos_moser_lattice.pdf` / `.tex` — 3-page manuscript.
- `ErdosMoserLattice.lean` — Zero-dependency Lean 4 (`v4.36.0`) formalization (7 theorems).
- `LICENSE` — MIT License.

## Reproduction
```bash
lean ErdosMoserLattice.lean
```
