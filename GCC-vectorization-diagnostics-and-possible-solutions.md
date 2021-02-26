* note: not vectorized: not enough data-refs in basic block.
* note: not vectorized: no grouped stores in basic block.
  * Split the loop into more loops with one line calculations using a temporary vector to store results.
  * Use inlined functions in a loop by themselves using a temporary vector to store results.

* note: not vectorized: control flow in loop.
  * Use tertiary operators instead id if-then-else clauses in loops
  * Use #pragma GCC ivdep on a loop where the outer loop index is referenced

* When in doubt google the message follow note and you will get lots of results discussing gcc auto-vectorization.