# Prescribed data on cycles

[MATCH](../../README.md) · [Project directory](../README.md) · [Claims and grades](../../STATUS.md) · [Publication record](../../HISTORY.md)

**Which lists of distances, sums or colours can occur together?**

Put the vertices of a complete graph on a cyclic group. Pairwise disjointness and prescribed edge data give one family of constraints. Requiring all the edges to form one path adds a global condition.

## [Signed counts and starting lists for prescribed pairs in odd cyclic groups](signed-counts.md)

The same determinant coefficient controls two different questions. One asks how many labelled packings survive cancellation by sign. The other asks whether independent restrictions on the starting points can rule out every packing.

Take 45 seats and 20 pairs. Two pairs of distance 3 and eighteen of distance 5 can be placed even if each label forbids six starting seats of its own. Change a single distance from 3 to 5 and some lists become impossible. The divisor 5 detects the change.

With only one unused vertex, every ordinary solution has a translate avoiding two forbidden starts per label. This case follows immediately from [Graham’s preprint](https://hexagonmath.org/2612.11379v1). The paper distinguishes earlier sine-permanent congruences from the normalised precision in Theorem 1. Its signed-count proof and the test for three or five unused vertices are independent of Graham’s proof.

The two-distance criterion does not cover arbitrary numbers of distances. The sign of a labelled packing is defined relative to an ordering. Cancellation of the signed sum does not imply nonexistence.

This edition consists of written arguments. The independent AI review checked the proofs, the stated assumptions and the treatment of earlier work. Finite tests serve as illustrations.

[Read the proof](signed-counts.md)

## Differences and paths

Distinguish a near-perfect matching, a Hamiltonian path and a decomposition of several length lists. A condition on a sum of lists need not decide whether each individual list is possible.

## Sums and forbidden positions

Prescribe endpoint sums and keep different pairs disjoint, including any required reflected copies. Investigate how much prior deletion the construction can tolerate.

## Delay colourings

An edge may present a different colour at each endpoint. Ask when a compatible colouring can be found from local multiplicities and global constraints.

## Burning path forests

Here the problem is how fast fire can cover a disjoint union of paths. Packing segment lengths connects this question to complementary pairings. Its hypotheses and conclusions are separate from cyclic distance realisation.

## What to check

A vanishing signed count may be caused by cancellation even when a solution exists. Record the group order, the allowed multiplicities and any restrictions on the unused vertex.
