# Status of every claim

[MATCH](README.md) · [Project directory](projects/README.md) · [Dated source versions](HISTORY.md) · [Corrections](CORRECTIONS.md)

## Signed counts and starting lists for prescribed pairs in odd cyclic groups

[Paper](projects/cyclic-assignments/signed-counts.md)

| Claim | Grade | Where |
|---|---|---|
| Signed count at odd prime-power order with a fixed hole. Sharp precision after division by the labelling factorial. | P | [Theorem 1](projects/cyclic-assignments/signed-counts.md?plain=1#L29-L51) |
| Three or five uncovered vertices and at most two cyclic distances. An exact divisor criterion for every family of lists of size at least 2k − 1. | P | [Theorem 2](projects/cyclic-assignments/signed-counts.md?plain=1#L53-L63) |
| A signed difference identity localises a marked pair under a width condition, even when the total signed count can vanish. | P | [Theorem 8](projects/cyclic-assignments/signed-counts.md?plain=1#L361-L390) |
| A sufficient width condition for independent starting lists with more than two distances. | P | [Corollary 9](projects/cyclic-assignments/signed-counts.md?plain=1#L441-L453) |
| Lower bounds for labelled solutions under the signed-count or nonzero-coefficient hypotheses. | P | [Section 7](projects/cyclic-assignments/signed-counts.md?plain=1#L455-L498) |

With only one unused vertex, every ordinary solution has a translate avoiding two forbidden starts per label. This case follows immediately from [Graham’s preprint](https://hexagonmath.org/2612.11379v1). The paper distinguishes earlier sine-permanent congruences from the normalised precision in Theorem 1. Its signed-count proof and the test for three or five unused vertices are independent of Graham’s proof.

The two-distance criterion does not cover arbitrary numbers of distances. The sign of a labelled packing is defined relative to an ordering. Cancellation of the signed sum does not imply nonexistence.

This edition consists of written arguments. The independent AI review checked the proofs, the stated assumptions and the treatment of earlier work. Finite tests serve as illustrations.

Author [zh3nggg](https://github.com/zh3nggg) directed this project. GPT (OpenAI) assisted with the mathematical work, verification and writing. A separate AI reviewer examined the arguments. There has been no external human peer review.

| Grade | Meaning |
|---|---|
| **L** | A statement verified by the Lean 4 kernel with mathlib, using only the standard axioms of propositional extensionality, classical choice and quotient soundness. |
| **P** | A complete written proof read by an AI reviewer. The full claim has no machine certificate. |
| **C** | A written argument conditional on the inputs stated in the paper. |
