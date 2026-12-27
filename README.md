# Survival analysis from first principles

Survival analysis models the **time until an event**: a customer leaving, a machine failing, a loan defaulting. Its particularity is censoring: for some individuals, the event has not happened yet when the study ends.

## Goal

I am working through Klein & Moeschberger, *Survival Analysis: Techniques for Censored and Truncated Data*. The book is applied and states many results without a complete proof, so I work in two steps:

1. **Prove**: write full proofs of the results as I go through the book, to know why each formula holds and under which assumptions.
2. **Code**: once the theory is solid, implement the methods in Python and apply them to real data.

This repository is currently at step 1.

## Start here

**[Mean residual life](theory/proofs/ch02_mrl.md)**: if a customer has already stayed $`x`$ months, how much longer will they stay on average? The proof uses Fubini-Tonelli and needs neither a density nor a finite mean.

## Progress

**Chapter 2: basic quantities** ([notes](theory/ch02_basic_quantities.md))

- [x] Survival function, hazard rate, cumulative hazard: definitions
- [x] Mean residual life: [full proof](theory/proofs/ch02_mrl.md)
- [ ] Quantiles and median
- [ ] Discrete case

**Code**

- [ ] Python implementation, after the theory
