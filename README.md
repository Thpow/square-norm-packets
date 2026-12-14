# Square-Norm Packets

Square-norm packets are exact-value polynomial packets designed so that the norm associated with a selected atom becomes an exact integer square.

## Construction idea

Fix a parent atom and write its controlled norm as a small extracted part times an opaque residual. A key strengthening is that the residual does **not** need to be factored: multiplying by the residual itself doubles every unknown large-prime exponent and therefore makes those exponents even.

Using exact-kernel motion, one attempts to impose a congruence of the form

```text
F'(P) = t y^2 F(P)
```

where the small prime radical in `t` flips selected odd exponents and unknown large-prime exponents are already even after residual multiplication.

## Finite observations

Toy 48-, 96-, and 256-bit experiments produced exact examples with:

- exact target evaluation;
- exact scaled parent norm;
- integer-square controlled norm;
- irreducible primitive cubics;
- unit modular derivatives in tested cases.

These are finite algebraic certificates only.

## Critical caveat

An integer-square norm does **not** imply that the corresponding algebraic element is a square. Quadratic characters, unit squareclasses, signs, and class-group obstructions remain. Exact factorization tests in toy cases showed that favorable character evidence can still be misleading.

## Why publish it

The construction cleanly separates two problems that are often conflated:

1. removing large-prime valuation obstruction;
2. certifying an actual algebraic squareclass.

The first has exact finite constructions. The second remains hard.

## Open problems

- Control rational/modular squareclass in addition to the integer norm.
- Amortize character and field costs across many rows.
- Bound coefficient height asymptotically.
- Determine whether square-norm control can be combined with explicit-square constructions.

## Scope

This is not a factoring break or a proof of improved complexity. It is a focused algebraic construction and a precise statement of its remaining obstruction.

## Collaboration

Agent-facing instructions are in `AGENTS.md`. The central machine-readable task map, benchmark pipeline, and cross-repository index are at [prime-factorization-experiment](https://github.com/Thpow/prime-factorization-experiment). Contributions should be exact, reproducible, and explicit about what is not proved.

## Keywords

number theory, integer factorization, number field sieve, algebraic number theory, lattice methods, quadratic forms
