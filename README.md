# MATCH

**M**atchings, **A**dditive **T**echniques, **C**olourings and **H**amiltonian paths

If each pair is assigned a distance in advance, can the pairs be placed around a circle without sharing a seat? Related questions ask for paths, compatible colours or high-rank assignments.

**[Signed counts and starting lists for prescribed pairs in odd cyclic groups](projects/cyclic-assignments/signed-counts.md)**

On a circle with an odd number of positions, each label prescribes a pair of seats at a given distance. If three or five positions remain unused and there are at most two distances, a divisor test characterises exactly when every set of sufficiently large starting lists works. A separate theorem gives a sharp congruence for a signed count when the order is a power of an odd prime.

[Results at a glance](#results-at-a-glance) · [Project directory](projects/README.md) · [Claims and grades](STATUS.md) · [Publication record](HISTORY.md) · [Corrections](CORRECTIONS.md)

## Explore the research

<a href="https://zh3nggg.github.io/match-combinatorics/#research/lists"><img src="docs/research.svg" width="78%" alt="Open the three-dimensional research map"></a>

**[Research map](https://zh3nggg.github.io/match-combinatorics/#research/lists)** · [Text index](https://zh3nggg.github.io/match-combinatorics/#index) · [Offline HTML](https://github.com/zh3nggg/match-combinatorics/raw/refs/heads/main/docs/index.html)

Colour indicates status. Shape identifies recorded AI assistance. Choose a topic to see the argument and its sources. Unnamed points show relationships only. They make no claim to a result or to priority.

## Research projects

| Project | Central question |
|---|---|
| **[Prescribed data on cycles](projects/cyclic-assignments/guide.md)** | Which lists of distances, sums or colours can occur together? |
| **[Rank and the cost of exchange](projects/rank-and-cost/guide.md)** | How much rank can a constrained assignment attain, and what must it cost? |

## Results at a glance

In an odd cyclic group of order n, each of k labels prescribes the difference between two vertices. A starting list specifies which first vertices that label may use. A packing uses each vertex at most once.

| Topic | Result | Grade and source |
|---|---|---|
| Starting lists for two distances | With three or five unused vertices and at most two cyclic distances, a divisor test is necessary and sufficient for every family of lists of size at least 2k − 1. This size is sharp. | **P** · [Divisor test](projects/cyclic-assignments/signed-counts.md?plain=1#L53-L63) |
| Signed counts at prime powers | With one fixed hole at odd prime-power order, dividing the signed count by k! gives the product of the differences modulo an explicit power of the prime. Examples attain the stated precision. | **P** · [Congruence](projects/cyclic-assignments/signed-counts.md?plain=1#L29-L51) |
| Location of a marked pair | Under the width bound, differences of signed counts with a prescribed start detect a marked pair even when the total signed count can vanish. | **P** · [Identity](projects/cyclic-assignments/signed-counts.md?plain=1#L361-L390) |
| More than two distances | A sufficient width bound involving Euler’s totient guarantees a packing for every family of lists of size at least 2k − 1. | **P** · [Width bound](projects/cyclic-assignments/signed-counts.md?plain=1#L441-L453) |
| Number of labelled packings | Translation gives a lower bound with one uncovered vertex. With more holes, nonzero polynomial coefficients give further bounds for the stated starting lists. | **P** · [Counting](projects/cyclic-assignments/signed-counts.md?plain=1#L455-L498) |

## Verification

This edition consists of written arguments. The independent AI review checked the proofs, the stated assumptions and the treatment of earlier work. Finite tests serve as illustrations.

| Grade | Meaning |
|---|---|
| **L** | A statement verified by the Lean 4 kernel with mathlib, using only the standard axioms of propositional extensionality, classical choice and quotient soundness. |
| **P** | A complete written proof read by an AI reviewer. The full claim has no machine certificate. |
| **C** | A written argument conditional on the inputs stated in the paper. |

## How this was made

Author [zh3nggg](https://github.com/zh3nggg) directed this project. GPT (OpenAI) assisted with the mathematical work, verification and writing. A separate AI reviewer examined the arguments. There has been no external human peer review. Please report errors, overlooked references or simpler proofs in the [issue tracker](https://github.com/zh3nggg/match-combinatorics/issues). Changes to released results are recorded in [CORRECTIONS.md](CORRECTIONS.md).

## Licence

Code is available under Apache-2.0. Text and figures are available under CC BY 4.0. See [LICENSE](LICENSE).
