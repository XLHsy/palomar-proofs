# Eight Erdős results and a conditional theorem on perfect cuboids

The eight results concern consecutive distinct totients, a colouring of real sums, maximal Sidon sets, equal-degree paths, differences of Ramsey numbers, a graph sum-product counterexample, descending waves and clique subdivisions.

Formalizations by [znhjsnb](https://github.com/znhjsnb). XLHsy prepared this collection for Palomar with author approval. Each linked directory contains the original statement, proof and source metadata. The comparison checks only the specific variants listed here.

| Original project | Unchanged proof | Checked declaration |
|---|---|---|
| [erdos_1004](https://github.com/znhjsnb/palomar-proofs/tree/62b2eeac1984d8b767ee9cb8f4094c5ae02513b5/erdos_1004) | [`Erdos1004`](Solution/Erdos1004.lean) | `Erdos1004.erdos_1004.variants.le_of_isDistinctTotientRun` |
| [erdos_965](https://github.com/znhjsnb/palomar-proofs/tree/62b2eeac1984d8b767ee9cb8f4094c5ae02513b5/erdos_965) | [`Erdos965`](Solution/Erdos965.lean) | `Erdos965.erdos_965.variants.generalization` |
| [erdos_862](https://github.com/znhjsnb/palomar-proofs/tree/62b2eeac1984d8b767ee9cb8f4094c5ae02513b5/erdos_862) | [`Erdos862`](Solution/Erdos862.lean) | `Erdos862.erdos_862.variants.lower_bound` |
| [erdos_816](https://github.com/znhjsnb/palomar-proofs/tree/62b2eeac1984d8b767ee9cb8f4094c5ae02513b5/erdos_816) | [`Erdos816`](Solution/Erdos816.lean) | `Erdos816.erdos_816.variants.chen_ma` |
| [erdos_812](https://github.com/znhjsnb/palomar-proofs/tree/62b2eeac1984d8b767ee9cb8f4094c5ae02513b5/erdos_812) | [`Erdos812`](Solution/Erdos812.lean) | `Erdos812.erdos_812.variants.lower_bound` |
| [erdos_808](https://github.com/znhjsnb/palomar-proofs/tree/62b2eeac1984d8b767ee9cb8f4094c5ae02513b5/erdos_808) | [`Erdos808`](Solution/Erdos808.lean) | `Erdos808.erdos_808.variants.positive` |
| [erdos_781](https://github.com/znhjsnb/palomar-proofs/tree/62b2eeac1984d8b767ee9cb8f4094c5ae02513b5/erdos_781) | [`Erdos781`](Solution/Erdos781.lean) | `Erdos781.erdos_781.variants.brown_erdos_freedman` |
| [erdos_717](https://github.com/znhjsnb/palomar-proofs/tree/62b2eeac1984d8b767ee9cb8f4094c5ae02513b5/erdos_717) | [`Erdos717`](Solution/Erdos717.lean) | `Erdos717.erdos_717.variants.erdos_fajtlowicz` |
| [euler_brick](https://github.com/znhjsnb/palomar-proofs/tree/62b2eeac1984d8b767ee9cb8f4094c5ae02513b5/euler_brick) | [`EulerBrick`](Solution/EulerBrick.lean) | `EulerBrick.cuboid_perfect_euler_brick` |

## Scope

### Erdos Problem 1004: Bound on Consecutive Distinct Totient Runs

Lean 4 formalization of erdos_1004.variants.le_of_isDistinctTotientRun bounding the length of consecutive integers with distinct Euler totient values.

### Erdos Problem 965: Monochromatic k-Term Sumset Colouring on Uncountable Sets

There is a single two-colouring of the reals such that, for every integer k ≥ 2 and every uncountable subset A of the reals, the sums of k distinct elements of A take both colours.

### Erdos Problem 862: Exponential Lower Bound for Maximal Sidon Sets

Lean 4 formalization of the exponential lower bound for the number A_1(N) of maximal Sidon subsets of {1, ..., N}: for every epsilon > 0 and sufficiently large N, A_1(N) >= 2^((0.16 - epsilon) * N^(1/2)). The proof builds a family of Sidon seeds in {1, ..., N} extending to distinct maximal Sidon sets.

### Erdos Problem 816: Chen and Ma on Length-Three Paths with Equal-Degree Endpoints

For n ≥ 600, every simple graph on 2n+1 vertices with at least n^2+n edges contains a simple path of length three with equal-degree endpoints, except for graphs isomorphic to K_{n,n+1}.

### Erdos Problem 812: Diagonal Ramsey Difference Lower Bound

Lean 4 formalization proving R(n+1) - R(n) >= 4n - 8 for diagonal 2-color graph Ramsey numbers (n >= 2).

### Erdos Problem 808: Counterexample to Graph Sum-Product Lower Bound for Positive Integers

Lean 4 formalization disproving the strong Erdős-Szemerédi graph sum-product conjecture over positive integers (Erdos808.erdos_808.variants.positive). Using an Alon-Ruzsa-Solymosi style product-structured graph over positive integers, max(|A +_G A|, |A *_G A|) fails to reach |V|^(1 + c - epsilon) for suitable c, epsilon > 0.

### Erdos Problem 781: Brown-Erdos-Freedman Bounds on Monochromatic Descending Waves

Lean 4 formalization of the Brown-Erdős-Freedman theorem on monochromatic k-term descending waves: for every k >= 1, the 2-colouring threshold f(k) satisfies k^2 - k + 1 <= f(k) <= (k^3 - 4k + 9) / 3.

### Erdos Problem 717: Erdos-Fajtlowicz Clique Subdivision Lower Bound

Lean 4 formalization of the Erdos-Fajtlowicz bound comparing clique subdivision number and chromatic number.

### Conditional result on perfect cuboids

Sharipov's reduction proves that a perfect Euler brick cannot exist if all three Cuboid irreducibility conjectures hold. The corrected CuboidThree challenge docstring refers to the common gcd of the three distinct positive integers.

## Verification

Run `lake build` from the repository root. Palomar uses the root `comparator.json` to compare `Challenge.lean` with `Solution.lean`. Source notices and the Apache 2.0 license are retained.
