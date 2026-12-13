# Hadamard's conjecture

## Scope and status

A Hadamard matrix is an (n\times n) matrix (H\in\{\pm1\}^{n\times n}) with (HH^{\mathsf T}=nI_n). Hadamard's conjecture asserts existence for every (n) divisible by (4) (with orders (1,2) included separately).

The conjecture remains unresolved. Egan, Kotsireas, London and Ó Catháin ([arXiv:2610.27175](https://arxiv.org/abs/2610.27175)) verify recent constructions, list 95 orders (n\le10{,}000) with no known matrix, and identify (2396) as the smallest listed open order. Finite progress is not a general proof.

## Prior art

Sylvester's Kronecker construction and Paley's finite-field constructions give infinite families. Đoković–Kotsireas–Mattey–O'Keefe ([arXiv:2411.18897](https://arxiv.org/abs/2411.18897)) audit construction databases and record limitations of the Paley route. The 2026 survey verifies twelve formerly open orders below 2000 and sixteen further orders below 10,000 by exact (HH^{\mathsf T}) multiplication. No reviewed primary source claims a general proof or counterexample; modular Hadamard results and individual orders are weaker statements.

## Exact structural gap

The unresolved assertion is a construction at every order (4q), (q\ge1). The survey records the asymptotic frontier: known theorems give constants (a,b\ge0) such that every odd (q) has a Hadamard matrix at (2^tq) for all (t\ge a+b\log_2q). Hadamard's conjecture is the endpoint (a=2,b=0). Existing asymptotic theorems therefore leave a uniform seed/exponent gap.

## Research checkpoint

The next non-numeric target is a uniform construction theorem at (4q): prove that every odd (q) supplies a compatible difference-set, orthogonal-design, or Goethals–Seidel input, or develop a composition theorem reducing the required power of two without assuming that input. Any result must preserve all odd (q), not merely a finite list.

**Conclusion:** current primary sources confirm the named conjecture remains open; finite and asymptotic progress are recorded without claiming resolution.

## Pair tests for ordinary sign matrices

The Butson Towers construction manuscript gives explicit real Hadamard matrices at 49 orders new to the best of the author's knowledge and 17 infinite families. Its subsequent work on pair tests addresses a different question at every sufficiently large multiple of four. After a random choice of a fixed positive fraction of prescribed orthogonal columns, with probability exponentially close to one every sign filling that keeps them orthogonal to the other columns either gives a Hadamard matrix or fails on a fixed positive fraction of row pairs. This supplies a way to detect failure. [Construction manuscript](https://github.com/sashakolpakov/butson_towers/blob/hexagon-2611.01070-v4-code/manuscript/hadamard_7572_announcement.tex) · [Sign-matrix detection theorem](https://github.com/sashakolpakov/butson_towers/blob/57c07dde5f8bb3ad60d42250d11ec4b99c92f0ae/theory/proofs/ordinary_paley_pair_sampler.md)

One explicit filling makes the fraction of failed row pairs as small as any prescribed fixed positive constant and the fraction of failed column pairs at most a constant divided by the order. Every output of that filling is singular. A separate construction over the odd integers prescribes nearly one third of the rows and columns as orthogonal sign lines. A filling with pair failure tending to zero in that law would give Hadamard matrices with probability tending to one. Such a filling remains unknown. [Simultaneous sign-matrix bounds and rank](https://github.com/sashakolpakov/butson_towers/blob/57c07dde5f8bb3ad60d42250d11ec4b99c92f0ae/theory/proofs/paired_paley_panel_bounds.md) · [Odd-integer theorem](https://github.com/sashakolpakov/butson_towers/blob/57c07dde5f8bb3ad60d42250d11ec4b99c92f0ae/theory/proofs/large_paley_pair_sampler.md)

A deterministic test also lets one discard some nonzero inner products. For a sign square of order $`n\ge16`$ divisible by four, count an unordered row or column pair only if its inner product $s$ is nonzero and either $`4\mid s`$ or $`s^2<4n`$. Every non-Hadamard square has at least $n$ counted pairs across the two axes. If all rows have the same parity of their number of negative entries, and all columns also have a common parity, the test counts every nonorthogonal pair. A discount can occur only on an axis where both parities occur. If a sampler chooses the axis fairly and the pair uniformly, a counting probability strictly below $1/(n-1)$ certifies existence at that order. Finding a construction that meets this bound for all sufficiently large orders remains open. [Proof of the restricted pair test](https://github.com/sashakolpakov/butson_towers/blob/6c43d61ccc99f8d032387287f031348edf0d565f/theory/proofs/parity_pair_window.md)

Order 2396 and the all-order conjecture remain open. The earlier contribution to this campaign checked necessary quotient conditions for candidate constructions. The pair estimates above add no order to its list. [Order-2396 campaign](../../results/hadamard-2396/README.md) · [Quotient-profile contribution, PR #1175](https://github.com/1337isnot1337/solved-conjectures/pull/1175) · [Tracking issue #340](https://github.com/1337isnot1337/solved-conjectures/issues/340)
