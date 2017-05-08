Checking the invariant can be done by searching for a solution to the invariant given the current state. If the invariant is x<5, we can check it in the state where x=2 by solving
x = 2 & x < 5 in Z3. If the predicate is satisfiable, the invariant holds.
If it is not satisfiable, e.g., in the state where x=6, the invariant is violated.