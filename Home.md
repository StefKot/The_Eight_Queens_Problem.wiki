# This project solves the problem of eight queens.

The eight Queens problem is a well—known combinatorial problem of placing pieces on a chessboard. The original formulation: "Arrange 8 queens on a standard 64-cell chessboard so that none of them is under the other's fight." It is assumed that the queen beats all the cells located vertically, horizontally and both diagonals.

Generalization of the problem is to arrange queens in the same way on an arbitrary rectangular field, in particular, a square one with side $n$.

# Formulation
Strictly mathematically, the problem can be formulated in several ways, for example, as follows: "Fill a matrix of size $8 × 8$
with zeros and ones so that the sum of all elements of the matrix is equal to 8, while the sum of elements in any column, row or diagonal row of the matrix does not exceed one".

The final goal set for the problem solver can be formulated in several ways:
* To build any one solution to the problem.
* Analytically prove that the solution exists.
* Determine the number of solutions.
* Build all possible solutions.
* Create a computer program that finds all possible solutions to the problem. One of the typical tasks for programming search algorithms.
Sometimes the formulation of the problem requires finding ways to arrange $N$ queens on the board $N × N$ cells (note that for $1 < N < 4$ the problem has no solution).

# Features of the solution
The total number of possible arrangements of 8 queens on a 64-cell board is 4 426 165 368 = \frac{64!}{(8!(64 − 8)!}
( formula of combinations). The total number of possible locations satisfying the problem condition is 92. The set of these 92 arrangements is divided into 12 subsets (11 subsets of 8 arrangements and one of the four remaining ones), in each of which all the arrangements are obtained from each other by symmetry transformations: reflections from the vertical and horizontal axes, reflections from the diagonals of the board and rotations of 90, 180 and 270 degrees.

Modern computers already allow solving the problem (finding any or all solutions) by completely sorting through all possible placement options, but usually such a solution is considered incorrect: the problem solver is required to find an algorithm that would significantly reduce the amount of sorting. For example, it is obvious that there cannot be more than one queen on the same horizontal or vertical of the board, so the solution algorithm should not initially include in the search positions where two queens are on the same horizontal or vertical. Even such a simple rule can significantly reduce the number of possible locations: 
16
777
216
=
8
8
{\displaystyle 16\,777\,216=8^{8}} instead of 4,426,165,368. By generating permutations that are solutions to the problem of eight rooks, and then checking attacks on diagonals, you can reduce the number of possible locations to just 
40
320
=
8
!
{\displaystyle 40\,320=8!}. If, when generating positions, the diagonal attack condition is also taken into account, then the counting speed increases by an order of magnitude and the number of cycles for solving the problem will be 4022.

One of the typical algorithms for solving the problem is the use of a search with a return: the first queen is placed on the first horizontal, then each next one is placed on the next so that it is not beaten by previously installed queens. If there are no free fields at the next stage of setting, a step back occurs — the previously installed queen is rearranged